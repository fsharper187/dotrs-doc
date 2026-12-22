[仕様トップ](../../index.md) > [System.Text.Toml](../index.md) > TomlTraits ｜ [この型のコード例一覧へ](../../../examples/System.Text.Toml/types/TomlTraits.md)

# TomlTraits

`TomlValue` と任意の Rust 型との相互変換を担う [`FromToml`](#fromtoml)・[`ToToml`](#totoml) トレイト、および構造体デコード時の必須／任意／未知キー検証とドットパスエラー生成を支援する [`TomlTableDecoder<'a>`](#tomltabledecodera) の仕様リファレンスです。

* **名前空間：** `dotrs::System::Text::Toml`（`dotrs::prelude` には非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自機能。型変換トレイトおよびデコード補助型）
* **必要な Cargo Feature：** `toml`（`dotrs` の `toml` Feature により `fs` および `dotrs-toml/fs` が自動で有効化されます）

> [!NOTE]
> **設計方針・`.NET 11` との相違点・境界制約**
> * **リフレクション非依存の静的ディスパッチ：** 実行時リフレクションではなく `FromToml` / `ToToml` トレイトで変換を解決します。ユーザー定義構造体では `TomlTableDecoder<'a>` と組み合わせて手動実装します。文字列・ストリーム・ファイルからの一括変換には [`from_str`](../TomlFunctions.md#from_str)・[`to_toml_string`](../TomlFunctions.md#to_toml_string) 等を使用します。
> * **`u64` / `usize` が `ToToml` 非実装である理由：** TOML 仕様の整数モデル（`TomlValue::Integer(i64)`）は符号付き 64 ビット範囲（`i64::MIN..=i64::MAX`）のみを表現でき、`u64` / `usize` には `i64::MAX` を超える値が存在します。`ToToml::to_toml(&self) -> TomlValue` は失敗を返さないシグネチャであるため、静かなラップアラウンドやパニックによる切り捨てを防ぐ目的で意図的に非実装としています（`i64` に収まることを検証したうえで呼び出し側が `i64` へ変換して格納します）。なお、`FromToml` では負の整数を `TomlErrorKind::ValueOutOfRange` で弾く安全な変換が実装されています。
> * **`Option<T>` が `ToToml` 非実装である理由：** TOML 仕様には `null` リテラルが存在せず、単一の `TomlValue` を返す `ToToml::to_toml` では「キー自体を出力しない」という表現ができません。構造体の `ToToml` 実装内では `if let Some(val) = &self.field { table.insert("field", val.to_toml()); }` のようにキーの有無で表現します。`FromToml` 側では `T::from_toml(value).map(Some)` として実装されており、キー不在の扱いは [`TomlTableDecoder::optional`](#tomltabledecoder_optional) で制御します。
> * **`&str` は `ToToml` のみ実装：** 借用ライフタイムをまたいで `&str` を復元できないため `FromToml` は `String` のみに実装されています。また、`ToToml` は `&T` に対するブランケット実装を持たず、`&str` のみに直接実装されています。
> * **数値型の暗黙変換なし：** 整数と浮動小数点は厳格に区別され、`TomlValue::Integer` を `f64` / `f32` へ、または `TomlValue::Float` を整数型へデコードすると `TomlErrorKind::TypeMismatch` になります。また `f32::from_toml` は `f64::from_toml(value)? as f32` による変換を行うため、オーバーフローをエラーにはしません。
> * **ネストエラーのドットパス伝播：** `OrderedDictionary<String, T>::from_toml` は値変換失敗時に該当キーを `prepend_key_segment` で前置しますが、`Vec<T>::from_toml` は配列インデックスを前置しません。`TomlTableDecoder::subtable` も取得自体の失敗には親キーを前置しますが、返された子デコーダの操作失敗時は呼び出し側で `.map_err(|e| e.prepend_key_segment("親キー"))` を付けてください。

## FromToml

```rust
pub trait FromToml: Sized {
    /// `TomlValue` から値を復元します。
    fn from_toml(value: &TomlValue) -> TomlResult<Self>;
}
```

`TomlValue` から任意の Rust 型へデコードするためのトレイトです。

* **スーパートレイト：** `Sized`
* **必須メソッド：** `from_toml`
* **デフォルト実装メソッド：** なし
* **標準実装型数：** 25 型（[一覧表](#fromtoml-標準実装型一覧25-型)）

## ToToml

```rust
pub trait ToToml {
    /// 値を `TomlValue` へ変換します。
    fn to_toml(&self) -> TomlValue;
}
```

任意の Rust 型を `TomlValue` へ変換するためのトレイトです。

* **スーパートレイト：** なし
* **必須メソッド：** `to_toml`
* **デフォルト実装メソッド：** なし
* **標準実装型数：** 23 型（[一覧表](#totoml-標準実装型一覧23-型)）

## `TomlTableDecoder<'a>`

```rust
pub struct TomlTableDecoder<'a> {
    table: &'a TomlTable,     // 非公開
    visited: BTreeSet<&'a str>, // 非公開
}
```

構造体デコード用のテーブル補助デコーダです。取得したキーを内部集合 `visited` に記録し、最後に `finish_strict(self)` を呼ぶことで構造体に定義されていない未知のキーを `TomlErrorKind::UnknownKey` として検出します。すべてのフィールドは非公開です。

* **実装トレイト一覧：** `Clone` / `Copy` / `Debug` / `Default` / `PartialEq` / `Eq` などの標準トレイトは実装されていません（`visited` の状態を消費して検証するため `finish_strict(self)` は所有権を受け取ります）。

## メソッド一覧

| 要素 | 所属 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_toml` | `FromToml` | `TomlResult<Self>` | `TomlValue` から値を復元します（必須メソッド） | [例](../../../examples/System.Text.Toml/types/TomlTraits.md#fromtoml_from_toml) |
| `to_toml` | `ToToml` | `TomlValue` | 値を `TomlValue` へ変換します（必須メソッド） | [例](../../../examples/System.Text.Toml/types/TomlTraits.md#totoml_to_toml) |
| `from_value` | `TomlTableDecoder<'a>` | `TomlResult<Self>` | `TomlValue` がテーブルであることを検証してデコーダを生成します | [例](../../../examples/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_from_value) |
| `new` | `TomlTableDecoder<'a>` | `Self` | 既存の `&'a TomlTable` からデコーダを生成します | [例](../../../examples/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_new) |
| `require` | `TomlTableDecoder<'a>` | `TomlResult<T>` | 必須フィールドを取得・変換します（不在時は `KeyNotFound`） | [例](../../../examples/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_require) |
| `optional` | `TomlTableDecoder<'a>` | `TomlResult<Option<T>>` | 任意フィールドを取得・変換します（不在時は `Ok(None)`） | [例](../../../examples/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_optional) |
| `optional_or` | `TomlTableDecoder<'a>` | `TomlResult<T>` | 任意フィールドを取得し、不在時は `default` を返します | [例](../../../examples/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_optional_or) |
| `subtable` | `TomlTableDecoder<'a>` | `TomlResult<TomlTableDecoder<'a>>` | 必須子テーブル専用のデコーダを返します | [例](../../../examples/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_subtable) |
| `finish_strict` | `TomlTableDecoder<'a>` | `TomlResult<()>` | 未読の未知キーが残っていないか厳格検証します | [例](../../../examples/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_finish_strict) |

## FromToml 標準実装型一覧（25 型）

| # | 型 | 期待する `TomlValue` | 変換仕様・エラー条件 |
| ---: | :--- | :--- | :--- |
| 1 | `TomlValue` | 任意 | `value.clone()` をそのまま返します |
| 2 | `TomlTable` | `Table` | `value.as_table().cloned()`。非テーブル時は `TypeMismatch` |
| 3 | `bool` | `Boolean` | `value.as_bool()`。非真偽値時は `TypeMismatch` |
| 4 | `String` | `String` | `value.as_str().map(String::from)`。非文字列時は `TypeMismatch` |
| 5 | `i8` | `Integer` | `i64` から `i8::try_from`。範囲超過時は `ValueOutOfRange`、非整数時は `TypeMismatch` |
| 6 | `i16` | `Integer` | `i64` から `i16::try_from`。範囲超過時は `ValueOutOfRange`、非整数時は `TypeMismatch` |
| 7 | `i32` | `Integer` | `i64` から `i32::try_from`。範囲超過時は `ValueOutOfRange`、非整数時は `TypeMismatch` |
| 8 | `i64` | `Integer` | `value.as_integer()`。非整数時は `TypeMismatch` |
| 9 | `isize` | `Integer` | `i64` から `isize::try_from`。範囲超過時は `ValueOutOfRange`、非整数時は `TypeMismatch` |
| 10 | `u8` | `Integer` | `i64` から `u8::try_from`。範囲外時は `ValueOutOfRange`、非整数時は `TypeMismatch` |
| 11 | `u16` | `Integer` | `i64` から `u16::try_from`。範囲外時は `ValueOutOfRange`、非整数時は `TypeMismatch` |
| 12 | `u32` | `Integer` | `i64` から `u32::try_from`。範囲外時は `ValueOutOfRange`、非整数時は `TypeMismatch` |
| 13 | `u64` | `Integer` | `i64` から `u64::try_from`。負の整数時は `ValueOutOfRange`（`負の整数は u64 へ変換できません`）、非整数時は `TypeMismatch` |
| 14 | `usize` | `Integer` | `i64` から `usize::try_from`。範囲外時は `ValueOutOfRange`、非整数時は `TypeMismatch` |
| 15 | `f32` | `Float` | `f64::from_toml(value)? as f32`。非浮動小数点時は `TypeMismatch`（範囲外は丸め／無限大化） |
| 16 | `f64` | `Float` | `value.as_float()`。非浮動小数点時は `TypeMismatch` |
| 17 | `TomlDateTime` | `DateTime` | `value.as_datetime().copied()`。非日時時は `TypeMismatch` |
| 18 | `dotrs::System::OffsetDateTime` | `DateTime` | `TomlDateTime::from_toml(value)?.to_offset_date_time()` へ委譲 |
| 19 | `dotrs::System::UtcDateTime` | `DateTime` | `TomlDateTime::from_toml(value)?.to_utc_date_time()` へ委譲 |
| 20 | `dotrs::System::JstDateTime` | `DateTime` | `TomlDateTime::from_toml(value)?.to_jst_date_time()` へ委譲 |
| 21 | `dotrs::System::DateOnly` | `DateTime` | `TomlDateTime::from_toml(value)?.to_date_only()` へ委譲 |
| 22 | `dotrs::System::TimeOnly` | `DateTime` | `TomlDateTime::from_toml(value)?.to_time_only()` へ委譲 |
| 23 | `Vec<T>`（`T: FromToml`） | `Array` | 各要素へ `T::from_toml` を適用（インデックス前置なし）。非配列時は `TypeMismatch` |
| 24 | `Option<T>`（`T: FromToml`） | `T` の期待型 | `T::from_toml(value).map(Some)`（キー不在は呼び出し側の `TomlTableDecoder::optional` が `Ok(None)` として処理） |
| 25 | `OrderedDictionary<String, T>`（`dotrs::System::Collections`、`T: FromToml`） | `Table` | キー定義順を維持して各値へ `T::from_toml` を適用。失敗時は該当キーを `prepend_key_segment` で前置。非テーブル時は `TypeMismatch` |

## ToToml 標準実装型一覧（23 型）

| # | 型 | 出力する `TomlValue` | 変換仕様 |
| ---: | :--- | :--- | :--- |
| 1 | `TomlValue` | 任意 | `self.clone()` をそのまま返します |
| 2 | `TomlTable` | `Table` | `TomlValue::Table(self.clone())` |
| 3 | `bool` | `Boolean` | `TomlValue::Boolean(*self)` |
| 4 | `String` | `String` | `TomlValue::String(self.clone())` |
| 5 | `&str` | `String` | `TomlValue::String(String::from(*self))`（`FromToml` は非実装） |
| 6 | `i8` | `Integer` | `TomlValue::Integer(*self as i64)` |
| 7 | `i16` | `Integer` | `TomlValue::Integer(*self as i64)` |
| 8 | `i32` | `Integer` | `TomlValue::Integer(*self as i64)` |
| 9 | `i64` | `Integer` | `TomlValue::Integer(*self)` |
| 10 | `isize` | `Integer` | `TomlValue::Integer(*self as i64)` |
| 11 | `u8` | `Integer` | `TomlValue::Integer(*self as i64)` |
| 12 | `u16` | `Integer` | `TomlValue::Integer(*self as i64)` |
| 13 | `u32` | `Integer` | `TomlValue::Integer(*self as i64)` |
| 14 | `f32` | `Float` | `TomlValue::Float(*self as f64)` |
| 15 | `f64` | `Float` | `TomlValue::Float(*self)` |
| 16 | `TomlDateTime` | `DateTime` | `TomlValue::DateTime(*self)` |
| 17 | `dotrs::System::OffsetDateTime` | `DateTime` | `TomlValue::DateTime(TomlDateTime::from(*self))` |
| 18 | `dotrs::System::UtcDateTime` | `DateTime` | `TomlValue::DateTime(TomlDateTime::from(*self))` |
| 19 | `dotrs::System::JstDateTime` | `DateTime` | `TomlValue::DateTime(TomlDateTime::from(*self))` |
| 20 | `dotrs::System::DateOnly` | `DateTime` | `TomlValue::DateTime(TomlDateTime::from(*self))` |
| 21 | `dotrs::System::TimeOnly` | `DateTime` | `TomlValue::DateTime(TomlDateTime::from(*self))` |
| 22 | `Vec<T>`（`T: ToToml`） | `Array` | `self.iter().map(T::to_toml).collect()` |
| 23 | `OrderedDictionary<String, T>`（`dotrs::System::Collections`、`T: ToToml`） | `Table` | キー定義順を維持して各値を `v.to_toml()` で格納した `TomlTable` を返します |

### `ToToml` 非実装型と代替手段

| 型 | `FromToml` | `ToToml` | 非実装理由と代替手段 |
| :--- | :---: | :---: | :--- |
| `u64` | 対応 | 非対応 | TOML 整数は `i64` のみであり、`to_toml` はエラーを返せないため切り捨て・ラップアラウンドを防止。`i64::try_from(v)` で範囲確認したうえで格納してください |
| `usize` | 対応 | 非対応 | 64 ビット環境では `i64::MAX` を超過する可能性があるため非実装。`i64::try_from(v)` で範囲確認したうえで格納してください |
| `Option<T>` | 対応 | 非対応 | TOML に `null` リテラルが存在せず、単一値で「キー省略」を表現できないため非実装。構造体の `ToToml` 実装で `if let Some(v) = &self.field { table.insert("field", v.to_toml()); }` を使用してください |

## メソッド詳細

### fromtoml_from_toml
[コード例を見る](../../../examples/System.Text.Toml/types/TomlTraits.md#fromtoml_from_toml)

```rust
fn from_toml(value: &TomlValue) -> TomlResult<Self>
```

`TomlValue` から型 `Self` を復元します。`from_str` / `from_str_with` / `read_from_reader*` / `read_from_file*` および `TomlTableDecoder::require` / `optional` / `optional_or` から呼び出されます。

* **引数：**
  * `value: &TomlValue` — 変換元の TOML 値
* **戻り値：** 復元された値 `Ok(Self)`
* **エラー・境界挙動：**
  * 値の種別が期待と一致しない場合は `TomlErrorKind::TypeMismatch`、整数範囲超過時は `ValueOutOfRange`、日時変換失敗時は `InvalidDateTime` または `ValueOutOfRange`、構造体の必須キー欠落時は `KeyNotFound`、未知キー残存時は `UnknownKey` を返します。

### totoml_to_toml
[コード例を見る](../../../examples/System.Text.Toml/types/TomlTraits.md#totoml_to_toml)

```rust
fn to_toml(&self) -> TomlValue
```

自身の値を `TomlValue` へ変換します。`to_toml_string` / `write_to_writer` / `write_to_file` からルート値として利用する場合は、`TomlValue::Table` を返す必要があります（それ以外を返すと `TypeMismatch` になります）。

* **引数：** なし（`&self`）
* **戻り値：** 変換後の `TomlValue`
* **エラー・境界挙動：**
  * 失敗を返さないシグネチャです。`u64` / `usize` / `Option<T>` など表現不能または省略が必要な型は構造体の `ToToml` 実装側で明示的に制御してください。

### tomltabledecoder_from_value
[コード例を見る](../../../examples/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_from_value)

```rust
pub fn from_value(value: &'a TomlValue) -> TomlResult<Self>
```

`value` が `TomlValue::Table` であることを検査したうえで、`TomlTableDecoder::new` を呼び出して新しいデコーダを生成します。

* **引数：**
  * `value: &'a TomlValue` — デコード対象の TOML 値（テーブル期待）
* **戻り値：** 初期化済みデコーダ `Ok(TomlTableDecoder<'a>)`
* **エラー・境界挙動：**
  * `value` がテーブル以外の場合、実際の種別名（日本語）を含む `TomlErrorKind::TypeMismatch` を返します。

### tomltabledecoder_new
[コード例を見る](../../../examples/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_new)

```rust
pub fn new(table: &'a TomlTable) -> Self
```

既存の `&'a TomlTable` に対するデコーダを、既読キー集合が空の状態で生成します。

* **引数：**
  * `table: &'a TomlTable` — デコード元のテーブル参照
* **戻り値：** 初期化済み `TomlTableDecoder<'a>`
* **エラー・境界挙動：**
  * 失敗しません。

### tomltabledecoder_require
[コード例を見る](../../../examples/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_require)

```rust
pub fn require<T: FromToml>(&mut self, key: &str) -> TomlResult<T>
```

指定した `key` を既読として記録したうえで値を取得し、`T::from_toml` でデコードします。

* **引数：**
  * `key: &str` — 取得する必須フィールドのキー名（非クォートの実キー文字列）
* **戻り値：** デコードされた値 `Ok(T)`
* **エラー・境界挙動：**
  * `key` がテーブルに存在しない場合、クォート整形されたキーパス付きの `TomlErrorKind::KeyNotFound` を返します。
  * `T::from_toml` が失敗した場合、`e.prepend_key_segment(key)` で現在のキーセグメントを先頭へ連結して返します。

### tomltabledecoder_optional
[コード例を見る](../../../examples/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_optional)

```rust
pub fn optional<T: FromToml>(&mut self, key: &str) -> TomlResult<Option<T>>
```

指定した `key` を既読として記録し、キーが存在しない場合は `Ok(None)`、存在する場合は `T::from_toml` で変換した `Ok(Some(v))` を返します。

* **引数：**
  * `key: &str` — 取得する任意フィールドのキー名
* **戻り値：** キー不在時は `Ok(None)`、存在かつ変換成功時は `Ok(Some(T))`
* **エラー・境界挙動：**
  * キーが存在するにもかかわらず型不一致や範囲外で `T::from_toml` が失敗した場合、`Ok(None)` へ丸め込まず `e.prepend_key_segment(key)` 付きの `Err` を返します。

### tomltabledecoder_optional_or
[コード例を見る](../../../examples/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_optional_or)

```rust
pub fn optional_or<T: FromToml>(&mut self, key: &str, default: T) -> TomlResult<T>
```

`self.optional(key)?` を呼び出し、キーが存在しない（`None`）場合に `default` を返します。`default` は呼び出し前に正格評価されます。

* **引数：**
  * `key: &str` — 取得する任意フィールドのキー名
  * `default: T` — キー不在時に返す既定値
* **戻り値：** 変換された値または `default` を格納した `Ok(T)`
* **エラー・境界挙動：**
  * キーが存在し、かつ値の変換に失敗した場合は `default` を返さずに `key` セグメント付きの `Err` を返します。

### tomltabledecoder_subtable
[コード例を見る](../../../examples/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_subtable)

```rust
pub fn subtable(&mut self, key: &str) -> TomlResult<TomlTableDecoder<'a>>
```

指定した `key` を既読として記録し、その値がテーブルであることを確認して子テーブル専用の `TomlTableDecoder<'a>` を返します。

* **引数：**
  * `key: &str` — 取得する必須サブテーブルのキー名
* **戻り値：** 子テーブル用デコーダ `Ok(TomlTableDecoder<'a>)`
* **エラー・境界挙動：**
  * `key` が存在しない場合、キーパス付きの `TomlErrorKind::KeyNotFound` を返します。
  * `key` の値がテーブル以外の場合、`e.prepend_key_segment(key)` 付きの `TomlErrorKind::TypeMismatch` を返します。
  * 返却された子デコーダ上での `require` / `optional` / `finish_strict` が失敗した場合、親キーセグメントは自動付与されないため、呼び出し側で `.map_err(|e| e.prepend_key_segment(key))` を適用してください。

### tomltabledecoder_finish_strict
[コード例を見る](../../../examples/System.Text.Toml/types/TomlTraits.md#tomltabledecoder_finish_strict)

```rust
pub fn finish_strict(self) -> TomlResult<()>
```

デコーダを消費し、対象テーブルの定義順に従って `visited` に含まれない未読キーが残っていないかを検査します。

* **引数：** なし（`self` を消費）
* **戻り値：** 全キーが既読であれば `Ok(())`
* **エラー・境界挙動：**
  * 未読の未知キーが 1 件以上存在する場合、定義順で最初に見つかったキーの整形済みパスを付与した `TomlErrorKind::UnknownKey` を返します。
