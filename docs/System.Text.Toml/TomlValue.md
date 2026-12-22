[仕様トップ](../index.md) > [System.Text.Toml](./index.md) > TomlValue ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Toml/TomlValue.md)

# TomlValue

TOML v1.0 / v1.1 の第 1 層動的値モデルを表す判別共用体（`enum`）です。7 種類の TOML 値バリアントを直接保持し、`const fn` を含む型判定・安全な型抽出・テーブル子キー/ドットパス参照・構造的等価比較を提供します。

* **名前空間：** `dotrs::System::Text::Toml`（`dotrs::prelude` 非収録のため、明示的な `use dotrs::System::Text::Toml::TomlValue;` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自型。参考：`System.Text.Json.Nodes.JsonNode` に相当する TOML 向け動的値型）
* **必要な Cargo Feature：** `toml`（デフォルト有効。`dotrs` では `toml` 有効時に `fs` および `dotrs-toml/fs` も自動的に有効化）
* **導出トレイト：** `Clone`, `Debug`, `PartialEq`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`.NET 11` 非標準の独自型：** `.NET 11` には標準の TOML 名前空間・型がないため、`dotrs` 独自の第 1 層値モデルとして提供しています。
> * **`PartialEq`（`==`）と [`structural_eq`](#structural_eq) の違い：** 導出 `PartialEq` は IEEE 754 準拠のため `Float(NaN) == Float(NaN)` が `false` になります。シリアライズ往復検証など `NaN` 同士を等価とみなしたい場合は [`structural_eq`](#structural_eq) を使用してください（`+0.0` と `-0.0` も `true`、`Integer(1)` と `Float(1.0)` はどちらでも `false` です）。
> * **`Eq`・`Hash`・`Default`・`Index` は非実装：** `Float(f64)` を内包するため `Eq` および `Hash` は非実装です。また Panic-Free 設計として `core::ops::Index` は実装しておらず、子要素参照には `Option` を返す [`get`](#get) / [`get_path`](#get_path) / [`as_array`](#as_array) 等を使用します。
> * **`From` 実装の数値型境界：** TOML の整数は符号付き 64 ビット（`i64`）のみであるため、桁あふれの可能性がある `u64` / `usize` / `isize` に対する `From` 実装はあえて提供していません。`From<f32>` / `From<f64>` は TOML 仕様が `nan` / `±inf` を許可するため非有限値もそのまま `TomlValue::Float` に格納します。
> * **`const fn` の範囲：** [`kind`](#kind)、[`as_integer`](#as_integer)、[`as_float`](#as_float)、[`as_bool`](#as_bool)、[`as_datetime`](#as_datetime)、[`as_table`](#as_table) および全 7 種の `is_*`（計 13 メソッド）が `const fn` としてコンパイル時評価に対応しています。

## 定義とバリアント一覧

```rust
#[derive(Clone, Debug, PartialEq)]
pub enum TomlValue {
    String(String),
    Integer(i64),
    Float(f64),
    Boolean(bool),
    DateTime(TomlDateTime),
    Array(Vec<TomlValue>),
    Table(TomlTable),
}
```

| バリアント | ペイロード型 | 対応する [`TomlValueKind`](./types/TomlValueKind.md) | 説明 |
| :--- | :--- | :--- | :--- |
| `String` | `String` | `TomlValueKind::String` | UTF-8 文字列 |
| `Integer` | `i64` | `TomlValueKind::Integer` | 64 ビット符号付き整数（`i64::MIN..=i64::MAX`） |
| `Float` | `f64` | `TomlValueKind::Float` | IEEE 754 倍精度浮動小数点数（`+0.0` / `-0.0` / `±inf` / `nan` を保持） |
| `Boolean` | `bool` | `TomlValueKind::Boolean` | 真偽値（`true` / `false`） |
| `DateTime` | `TomlDateTime` | `TomlValueKind::DateTime` | RFC 3339 準拠の TOML 日時 4 種（オフセット付き日時・ローカル日時・ローカル日付・ローカル時刻） |
| `Array` | `Vec<TomlValue>` | `TomlValueKind::Array` | 異種混合を許容する順序付き TOML 配列 |
| `Table` | [`TomlTable`](./TomlTable.md) | `TomlValueKind::Table` | キー定義順を保持する TOML テーブル |

## 実装トレイト一覧

[変換例を見る](../../examples/System.Text.Toml/TomlValue.md#from_conversions)

### 導出トレイト

| トレイト | 実装種別 | 動作概要 |
| :--- | :--- | :--- |
| `Clone` | 導出（`#[derive]`） | 全バリアントを再帰的に複製 |
| `Debug` | 導出（`#[derive]`） | バリアント名とペイロードをデバッグ出力 |
| `PartialEq` | 導出（`#[derive]`） | バリアントとペイロードの等価比較（`Float(NaN)` 同士は `false`、`Table` はキー順序非依存） |

### `From` 変換トレイト（全 20 実装）

`Into<TomlValue>` は `core` のブランケット実装により自動的に利用でき、[`TomlTable::insert`](./TomlTable.md#insert) / [`try_insert`](./TomlTable.md#try_insert) / [`set_path`](./TomlTable.md#set_path) の値引数にそのまま渡せます。

| 実装 | 変換先バリアント | 変換処理 |
| :--- | :--- | :--- |
| `From<bool>` | `TomlValue::Boolean` | `Self::Boolean(v)` |
| `From<i8>` | `TomlValue::Integer` | `Self::Integer(v as i64)` |
| `From<i16>` | `TomlValue::Integer` | `Self::Integer(v as i64)` |
| `From<i32>` | `TomlValue::Integer` | `Self::Integer(v as i64)` |
| `From<i64>` | `TomlValue::Integer` | `Self::Integer(v)` |
| `From<u8>` | `TomlValue::Integer` | `Self::Integer(v as i64)` |
| `From<u16>` | `TomlValue::Integer` | `Self::Integer(v as i64)` |
| `From<u32>` | `TomlValue::Integer` | `Self::Integer(v as i64)` |
| `From<f32>` | `TomlValue::Float` | `Self::Float(v as f64)` |
| `From<f64>` | `TomlValue::Float` | `Self::Float(v)` |
| `From<&str>` | `TomlValue::String` | `Self::String(String::from(v))` |
| `From<String>` | `TomlValue::String` | `Self::String(v)` |
| `From<TomlDateTime>` | `TomlValue::DateTime` | `Self::DateTime(v)` |
| `From<OffsetDateTime>` | `TomlValue::DateTime` | `Self::DateTime(TomlDateTime::from(v))`（`OffsetDateTime` へ変換） |
| `From<UtcDateTime>` | `TomlValue::DateTime` | `Self::DateTime(TomlDateTime::from(v))`（オフセット `Z` 付き `OffsetDateTime` へ変換） |
| `From<JstDateTime>` | `TomlValue::DateTime` | `Self::DateTime(TomlDateTime::from(v))`（`+09:00` 付き `OffsetDateTime` へ変換） |
| `From<DateOnly>` | `TomlValue::DateTime` | `Self::DateTime(TomlDateTime::from(v))`（`LocalDate` へ変換） |
| `From<TimeOnly>` | `TomlValue::DateTime` | `Self::DateTime(TomlDateTime::from(v))`（`LocalTime` へ変換） |
| `From<TomlTable>` | `TomlValue::Table` | `Self::Table(v)` |
| `From<Vec<TomlValue>>` | `TomlValue::Array` | `Self::Array(v)` |

※ `OffsetDateTime` / `UtcDateTime` / `JstDateTime` / `DateOnly` / `TimeOnly` はいずれも `dotrs::System::*` の型です。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `kind` | 独自拡張 | [`TomlValueKind`](./types/TomlValueKind.md) | 値の種類識別子を返します（`const fn`） | [例](../../examples/System.Text.Toml/TomlValue.md#kind) |
| `structural_eq` | 独自拡張 | `bool` | `NaN == NaN`・テーブル順序非依存の構造的等価比較を行います | [例](../../examples/System.Text.Toml/TomlValue.md#structural_eq) |
| `as_str` | 独自拡張 | `Option<&str>` | 文字列参照として取得します | [例](../../examples/System.Text.Toml/TomlValue.md#as_str) |
| `as_integer` | 独自拡張 | `Option<i64>` | 64 ビット整数値として取得します（`const fn`） | [例](../../examples/System.Text.Toml/TomlValue.md#as_integer) |
| `as_float` | 独自拡張 | `Option<f64>` | 倍精度浮動小数点値として取得します（`const fn`） | [例](../../examples/System.Text.Toml/TomlValue.md#as_float) |
| `as_bool` | 独自拡張 | `Option<bool>` | 真偽値として取得します（`const fn`） | [例](../../examples/System.Text.Toml/TomlValue.md#as_bool) |
| `as_datetime` | 独自拡張 | `Option<&TomlDateTime>` | 日時参照として取得します（`const fn`） | [例](../../examples/System.Text.Toml/TomlValue.md#as_datetime) |
| `as_array` | 独自拡張 | `Option<&[TomlValue]>` | 配列スライス参照として取得します | [例](../../examples/System.Text.Toml/TomlValue.md#as_array) |
| `as_array_mut` | 独自拡張 | `Option<&mut Vec<TomlValue>>` | 配列の可変参照として取得します | [例](../../examples/System.Text.Toml/TomlValue.md#as_array_mut) |
| `as_table` | 独自拡張 | `Option<&TomlTable>` | テーブル参照として取得します（`const fn`） | [例](../../examples/System.Text.Toml/TomlValue.md#as_table) |
| `as_table_mut` | 独自拡張 | `Option<&mut TomlTable>` | テーブルの可変参照として取得します | [例](../../examples/System.Text.Toml/TomlValue.md#as_table_mut) |
| `is_str` | 独自拡張 | `bool` | `String` バリアントかを判定します（`const fn`） | [例](../../examples/System.Text.Toml/TomlValue.md#is_str) |
| `is_integer` | 独自拡張 | `bool` | `Integer` バリアントかを判定します（`const fn`） | [例](../../examples/System.Text.Toml/TomlValue.md#is_integer) |
| `is_float` | 独自拡張 | `bool` | `Float` バリアントかを判定します（`const fn`） | [例](../../examples/System.Text.Toml/TomlValue.md#is_float) |
| `is_bool` | 独自拡張 | `bool` | `Boolean` バリアントかを判定します（`const fn`） | [例](../../examples/System.Text.Toml/TomlValue.md#is_bool) |
| `is_datetime` | 独自拡張 | `bool` | `DateTime` バリアントかを判定します（`const fn`） | [例](../../examples/System.Text.Toml/TomlValue.md#is_datetime) |
| `is_array` | 独自拡張 | `bool` | `Array` バリアントかを判定します（`const fn`） | [例](../../examples/System.Text.Toml/TomlValue.md#is_array) |
| `is_table` | 独自拡張 | `bool` | `Table` バリアントかを判定します（`const fn`） | [例](../../examples/System.Text.Toml/TomlValue.md#is_table) |
| `get` | 独自拡張 | `Option<&TomlValue>` | テーブル値の場合に子キーを参照します | [例](../../examples/System.Text.Toml/TomlValue.md#get) |
| `get_path` | 独自拡張 | `Option<&TomlValue>` | テーブル値の場合にクォート対応ドットパスで参照します | [例](../../examples/System.Text.Toml/TomlValue.md#get_path) |

## メソッド詳細

### kind
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#kind)

```rust
pub const fn kind(&self) -> TomlValueKind
```

現在保持しているバリアントに対応する [`TomlValueKind`](./types/TomlValueKind.md) を返します。

* **引数：** なし
* **戻り値：** `String` / `Integer` / `Float` / `Boolean` / `DateTime` / `Array` / `Table` のいずれかの `TomlValueKind`
* **エラー・境界挙動：** エラー・パニックは発生しません。`const` コンテキストでも利用できます。

### structural_eq
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#structural_eq)

```rust
pub fn structural_eq(&self, other: &Self) -> bool
```

2 つの `TomlValue` を構造的に等価比較します。シリアライズ・再パース後の往復検証など、`NaN` を含む値の同一性判定に適しています。

* **引数：**
  * `other: &Self` — 比較対象の `TomlValue` 参照
* **戻り値：** 構造的に等価であれば `true`、異なれば `false`
* **エラー・境界挙動：**
  * `Float` 同士では、`NaN` と `NaN`（符号ビットの違いを含む）を `true`、`+0.0` と `-0.0` を `true` として扱います。
  * `Integer(1)` と `Float(1.0)` は別バリアントのため `false` を返します。
  * `Array` は長さが一致し、かつ全要素が順序どおり `structural_eq` を満たす場合に `true` となります。
  * `Table` は [`TomlTable::structural_eq`](./TomlTable.md#structural_eq) に委譲し、キー定義順に依存しないキー集合と各値の `structural_eq` で比較します。
  * `DateTime` は `TomlDateTime` の `PartialEq`（RFC 3339 構成要素の一致）で比較します。

### as_str
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#as_str)

```rust
pub fn as_str(&self) -> Option<&str>
```

値が `TomlValue::String` の場合に内部文字列へのスライス参照を返します。

* **引数：** なし
* **戻り値：** `String` バリアントであれば `Some(&str)`、それ以外は `None`
* **エラー・境界挙動：** 型が異なる場合はパニックせず `None` を返します。

### as_integer
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#as_integer)

```rust
pub const fn as_integer(&self) -> Option<i64>
```

値が `TomlValue::Integer` の場合に 64 ビット符号付き整数値をコピーして返します。

* **引数：** なし
* **戻り値：** `Integer` バリアントであれば `Some(i64)`、それ以外は `None`
* **エラー・境界挙動：** `Float` バリアントに対しては暗黙変換せず `None` を返します。`const` コンテキストでも利用できます。

### as_float
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#as_float)

```rust
pub const fn as_float(&self) -> Option<f64>
```

値が `TomlValue::Float` の場合に倍精度浮動小数点値をコピーして返します。

* **引数：** なし
* **戻り値：** `Float` バリアントであれば `Some(f64)`（`NaN` や `±inf` をそのまま保持）、それ以外は `None`
* **エラー・境界挙動：** `Integer` バリアントに対しては暗黙変換せず `None` を返します。`const` コンテキストでも利用できます。

### as_bool
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#as_bool)

```rust
pub const fn as_bool(&self) -> Option<bool>
```

値が `TomlValue::Boolean` の場合に真偽値をコピーして返します。

* **引数：** なし
* **戻り値：** `Boolean` バリアントであれば `Some(bool)`、それ以外は `None`
* **エラー・境界挙動：** 型が異なる場合は `None` を返します。`const` コンテキストでも利用できます。

### as_datetime
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#as_datetime)

```rust
pub const fn as_datetime(&self) -> Option<&TomlDateTime>
```

値が `TomlValue::DateTime` の場合に内部の `TomlDateTime` への不変参照を返します。

* **引数：** なし
* **戻り値：** `DateTime` バリアントであれば `Some(&TomlDateTime)`、それ以外は `None`
* **エラー・境界挙動：** 型が異なる場合は `None` を返します。`const` コンテキストでも利用できます。

### as_array
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#as_array)

```rust
pub fn as_array(&self) -> Option<&[TomlValue]>
```

値が `TomlValue::Array` の場合に要素スライスへの不変参照を返します。

* **引数：** なし
* **戻り値：** `Array` バリアントであれば `Some(&[TomlValue])`、それ以外は `None`
* **エラー・境界挙動：** 要素参照時は直接添字ではなく `.first()` や `.get(i)` を使用してください。型が異なる場合は `None` を返します。

### as_array_mut
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#as_array_mut)

```rust
pub fn as_array_mut(&mut self) -> Option<&mut Vec<TomlValue>>
```

値が `TomlValue::Array` の場合に内部の `Vec<TomlValue>` への可変参照を返します。要素の追加・削除・書き換えに利用できます。

* **引数：** なし
* **戻り値：** `Array` バリアントであれば `Some(&mut Vec<TomlValue>)`、それ以外は `None`
* **エラー・境界挙動：** 型が異なる場合は `None` を返します。

### as_table
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#as_table)

```rust
pub const fn as_table(&self) -> Option<&TomlTable>
```

値が `TomlValue::Table` の場合に内部の [`TomlTable`](./TomlTable.md) への不変参照を返します。

* **引数：** なし
* **戻り値：** `Table` バリアントであれば `Some(&TomlTable)`、それ以外は `None`
* **エラー・境界挙動：** 型が異なる場合は `None` を返します。`const` コンテキストでも利用できます。

### as_table_mut
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#as_table_mut)

```rust
pub fn as_table_mut(&mut self) -> Option<&mut TomlTable>
```

値が `TomlValue::Table` の場合に内部の [`TomlTable`](./TomlTable.md) への可変参照を返します。

* **引数：** なし
* **戻り値：** `Table` バリアントであれば `Some(&mut TomlTable)`、それ以外は `None`
* **エラー・境界挙動：** 型が異なる場合は `None` を返します。

### is_str
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#is_str)

```rust
pub const fn is_str(&self) -> bool
```

値が `TomlValue::String` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `String` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`const` コンテキストでも利用できます。

### is_integer
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#is_integer)

```rust
pub const fn is_integer(&self) -> bool
```

値が `TomlValue::Integer` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `Integer` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`const` コンテキストでも利用できます。

### is_float
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#is_float)

```rust
pub const fn is_float(&self) -> bool
```

値が `TomlValue::Float` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `Float` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`const` コンテキストでも利用できます。

### is_bool
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#is_bool)

```rust
pub const fn is_bool(&self) -> bool
```

値が `TomlValue::Boolean` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `Boolean` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`const` コンテキストでも利用できます。

### is_datetime
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#is_datetime)

```rust
pub const fn is_datetime(&self) -> bool
```

値が `TomlValue::DateTime` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `DateTime` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`const` コンテキストでも利用できます。

### is_array
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#is_array)

```rust
pub const fn is_array(&self) -> bool
```

値が `TomlValue::Array` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `Array` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`const` コンテキストでも利用できます。

### is_table
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#is_table)

```rust
pub const fn is_table(&self) -> bool
```

値が `TomlValue::Table` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `Table` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`const` コンテキストでも利用できます。

### get
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#get)

```rust
pub fn get(&self, key: &str) -> Option<&TomlValue>
```

値が `TomlValue::Table` の場合に、指定キー `key` に対応する子値への不変参照を返します。内部では `self.as_table().and_then(|t| t.get(key))` を実行します。

* **引数：**
  * `key: &str` — 検索する直接の子キー名（ドット区切りとしては解釈しません）
* **戻り値：** `Table` かつキーが存在すれば `Some(&TomlValue)`、それ以外は `None`
* **エラー・境界挙動：** 自身が `Table` 以外のバリアントの場合や、キーが存在しない場合はパニックせず `None` を返します。

### get_path
[コード例を見る](../../examples/System.Text.Toml/TomlValue.md#get_path)

```rust
pub fn get_path(&self, dotted_path: &str) -> Option<&TomlValue>
```

値が `TomlValue::Table` の場合に、クォート対応ドットパス（例：`server."api.v1".'host name'`）で子孫値への不変参照を返します。内部では `self.as_table().and_then(|t| t.get_path(dotted_path))` を実行します。

* **引数：**
  * `dotted_path: &str` — 裸キー（ASCII 英数字・`_`・`-`）、基本文字列クォート（`"..."`）、または生文字列クォート（`'...'`）を `.` で連結したドットパス
* **戻り値：** `Table` かつパス上の全中間要素が `Table` で末尾キーが存在すれば `Some(&TomlValue)`、それ以外は `None`
* **エラー・境界挙動：** 自身が非 `Table` の場合、ドットパス構文が不正な場合（空文字列・未閉じクォート・不正エスケープ・禁止制御文字等）、または途中に非 `Table` 値や不在キーがある場合はいずれも `None` を返します。エラー種別の詳細が必要な場合は [`TomlTable::set_path`](./TomlTable.md#set_path) / [`remove_path`](./TomlTable.md#remove_path) の挙動も参照してください。
