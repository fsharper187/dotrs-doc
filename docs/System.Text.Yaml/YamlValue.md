[仕様トップ](../index.md) > [System.Text.Yaml](./index.md) > YamlValue ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Yaml/YamlValue.md)

# YamlValue

YAML 1.2.2 の第 1 層動的値モデルを表す判別共用体（`enum`）です。`Null`・`Boolean`・`Integer`・`UnsignedInteger`・`Float`・`String`・`DateTime`・`Sequence`・`Mapping`・`Tagged` の全 10 バリアントを保持し、`const fn` を含む型判定・境界安全な型抽出・キー／インデックス／ドットパスによる探索・更新・削除・非再帰ワークスタックによる構造的等価比較を提供します。

* **名前空間：** `dotrs::System::Text::Yaml`（`dotrs::prelude` 非収録のため、明示的な `use dotrs::System::Text::Yaml::YamlValue;` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自型。参考：`System.Text.Json.Nodes.JsonNode` に相当する YAML 向け動的値型）
* **必要な Cargo Feature：** `yaml`（デフォルト有効・`offline` にも収録。`dotrs` では `yaml` 有効時に `fs` および `dotrs-yaml/fs` も自動的に有効化）
* **導出・実装トレイト：** `Clone`, `Debug`, `PartialEq`（手動実装）, `From<T>`（全 22 実装）, `FromYaml`, `ToYaml`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **`.NET 11` 非標準の独自型：** `.NET 11` には標準の YAML 名前空間・型が存在しないため、`dotrs` 独自の第 1 層 YAML 値モデルとして提供しています。
> * **`PartialEq`（`==`）と [`structural_eq`](#structural_eq) の違い：** どちらも**非再帰ワークスタック**で実装されており深いネストでのスタックオーバーフローを防いでいますが、比較規則が異なります。
>   * `PartialEq` は `Float(NaN) == Float(NaN)` が `false`（IEEE 754 準拠、`+0.0 == -0.0` は `true`）であり、`Integer` と `UnsignedInteger` は別バリアントとして常に `false` を返します。`Mapping` はキー順序非依存ですが `PartialEq` による線形探索（`find`）で比較します。
>   * [`structural_eq`](#structural_eq) は `Float(NaN)` 同士を `true`（`+0.0` と `-0.0` も `true`）、非負の `Integer(i)` と `UnsignedInteger(u)` が同値なら `true` と判定します。`Mapping` はキー順序非依存かつ `get_by_key`（文字列キー O(1) 辞書検索・非文字列キー `structural_eq` 比較）で比較します。なお `Integer(1)` と `Float(1.0)` はどちらでも `false` です。
> * **YAML 1.2.2 Core Schema と整数境界：** パース時は `NO` / `yes` / `on` / `0123` / `10:30` / 裸の日付 `2026-12-21` をすべて `String` として保持します（ノルウェー問題防止）。整数は `i64::MIN..=i64::MAX` を `Integer(i64)`、`i64::MAX + 1..=u64::MAX` を `UnsignedInteger(u64)` として格納し、`u64::MAX` を超える値や `i64::MIN` 未満の値はエラーとなります。[`as_i64`](#as_i64) / [`as_u64`](#as_u64) は値が表現範囲内であれば `Integer` と `UnsignedInteger` を相互に透過変換します。
> * **Panic-Free 設計と非実装トレイト：** `Float(f64)` を内包するため `Eq`・`Hash` は非実装です。また `Default`・`Display`・`Copy`・`core::ops::Index` も実装していません（YAML 文字列化は `Yaml::to_string` 等を使用）。要素参照には必ず `Option` または `YamlResult` を返す [`get`](#get) / [`get_index`](#get_index) / [`get_path`](#get_path) 等を使用してください。
> * **`Tagged` のヒープ隔離：** カスタムタグ付き値は `Tagged(Box<YamlTagged>)` に格納し、`YamlValue` 本体のメモリサイズを抑えています。
> * **`const fn` の範囲：** [`kind`](#kind)、全 10 種の `is_*`、[`as_bool`](#as_bool)、[`as_i64`](#as_i64)、[`as_u64`](#as_u64)、[`as_f64`](#as_f64)、[`as_datetime`](#as_datetime)、[`as_mapping`](#as_mapping) の計 17 メソッドが `const fn` としてコンパイル時評価に対応しています。
> * **探索パス構文の統一規則：** [`get_path`](#get_path) 系・[`set_path`](#set_path)・[`remove_path`](#remove_path) はドット `.` 区切り、バックスラッシュ `\` エスケープ、および `"..."` / `'...'` クォートセグメントに対応します（詳細は [`get_path`](#get_path) を参照）。クォートなし空セグメントや末尾ドット等の不正パスでは、`get_path*` 系は `None` を返し、`set_path` / `remove_path` は `YamlErrorKind::InvalidPath` を返します。

## 定義とバリアント一覧

```rust
#[derive(Clone, Debug)]
pub enum YamlValue {
    Null,
    Boolean(bool),
    Integer(i64),
    UnsignedInteger(u64),
    Float(f64),
    String(String),
    DateTime(YamlDateTime),
    Sequence(Vec<YamlValue>),
    Mapping(YamlMapping),
    Tagged(Box<YamlTagged>),
}
```

| バリアント | ペイロード型 | 対応する [`YamlValueKind`](./types/YamlValueTypes.md#yamlvaluekind) | 説明 |
| :--- | :--- | :--- | :--- |
| `Null` | なし | `YamlValueKind::Null` | Null 値（`null` / `Null` / `NULL` / `~` / 空値） |
| `Boolean` | `bool` | `YamlValueKind::Boolean` | 真偽値（`true` / `false`） |
| `Integer` | `i64` | `YamlValueKind::Integer` | 64 ビット符号付き整数（`i64::MIN..=i64::MAX`） |
| `UnsignedInteger` | `u64` | `YamlValueKind::UnsignedInteger` | `i64::MAX` を超える 64 ビット符号なし整数（手動構築時は任意の `u64`） |
| `Float` | `f64` | `YamlValueKind::Float` | IEEE 754 倍精度浮動小数点数（`+0.0` / `-0.0` / `±inf` / `NaN` を保持） |
| `String` | `String` | `YamlValueKind::String` | UTF-8 文字列 |
| `DateTime` | [`YamlDateTime`](./YamlDateTime.md) | `YamlValueKind::DateTime` | RFC 3339 / YAML Timestamp 日時 4 種 |
| `Sequence` | `Vec<YamlValue>` | `YamlValueKind::Sequence` | 異種混合を許容する順序付き YAML シーケンス |
| `Mapping` | [`YamlMapping`](./YamlMapping.md) | `YamlValueKind::Mapping` | 挿入順保持・文字列キー O(1) 検索・複合キー対応マッピング |
| `Tagged` | `Box<`[`YamlTagged`](./types/YamlValueTypes.md#yamltagged)`>` | `YamlValueKind::Tagged` | カスタムタグ文字列と内包 YAML 値の組 |

## 実装トレイト一覧

[変換例を見る](../../examples/System.Text.Yaml/YamlValue.md#from_conversions)

### 標準・独自トレイト

| トレイト | 実装種別 | 動作概要 |
| :--- | :--- | :--- |
| `Clone` | 導出（`#[derive]`） | 全 10 バリアントを再帰的に複製 |
| `Debug` | 導出（`#[derive]`） | バリアント名とペイロードをデバッグ出力 |
| `PartialEq` | 手動実装 | 非再帰ワークスタック比較（`Float(NaN)` 同士は `false`、`+0.0 == -0.0` は `true`、`Integer` と `UnsignedInteger` は不一致、`Mapping` はキー順序非依存の `PartialEq` 検索比較、`Tagged` は `tag` と `value` が一致） |
| `FromYaml` | 独自実装 | `from_yaml(value: &YamlValue) -> YamlResult<Self>` により `Ok(value.clone())` を返す |
| `ToYaml` | 独自実装 | `to_yaml(&self) -> YamlValue` により `self.clone()` を返す |

### `From` 変換トレイト（全 22 実装）

`Into<YamlValue>` は `core` のブランケット実装により自動的に利用でき、[`set_path`](#set_path) や [`YamlMapping::insert`](./YamlMapping.md#insert) の値引数にそのまま渡せます。`usize` / `isize` / `i128` / `u128` に対する `From` 実装は提供していません。

| 実装 | 変換先バリアント | 変換処理 |
| :--- | :--- | :--- |
| `From<bool>` | `YamlValue::Boolean` | `Self::Boolean(v)` |
| `From<i8>` | `YamlValue::Integer` | `Self::Integer(v as i64)` |
| `From<i16>` | `YamlValue::Integer` | `Self::Integer(v as i64)` |
| `From<i32>` | `YamlValue::Integer` | `Self::Integer(v as i64)` |
| `From<i64>` | `YamlValue::Integer` | `Self::Integer(v)` |
| `From<u8>` | `YamlValue::Integer` | `Self::Integer(v as i64)` |
| `From<u16>` | `YamlValue::Integer` | `Self::Integer(v as i64)` |
| `From<u32>` | `YamlValue::Integer` | `Self::Integer(v as i64)` |
| `From<u64>` | `Integer` または `UnsignedInteger` | `v <= i64::MAX as u64` なら `Self::Integer(v as i64)`、それ以外は `Self::UnsignedInteger(v)` |
| `From<f32>` | `YamlValue::Float` | `Self::Float(v as f64)` |
| `From<f64>` | `YamlValue::Float` | `Self::Float(v)` |
| `From<&str>` | `YamlValue::String` | `Self::String(String::from(v))` |
| `From<String>` | `YamlValue::String` | `Self::String(v)` |
| `From<YamlDateTime>` | `YamlValue::DateTime` | `Self::DateTime(v)` |
| `From<OffsetDateTime>` | `YamlValue::DateTime` | `Self::DateTime(YamlDateTime::from(v))`（オフセット 0 は `Z`、それ以外は `Custom`） |
| `From<UtcDateTime>` | `YamlValue::DateTime` | `Self::DateTime(YamlDateTime::from(v))`（オフセット `Z` 付き `OffsetDateTime`） |
| `From<JstDateTime>` | `YamlValue::DateTime` | `Self::DateTime(YamlDateTime::from(v))`（`+09:00` 付き `OffsetDateTime`） |
| `From<DateOnly>` | `YamlValue::DateTime` | `Self::DateTime(YamlDateTime::from(v))`（`LocalDate`） |
| `From<TimeOnly>` | `YamlValue::DateTime` | `Self::DateTime(YamlDateTime::from(v))`（`LocalTime`） |
| `From<Vec<YamlValue>>` | `YamlValue::Sequence` | `Self::Sequence(v)` |
| `From<YamlMapping>` | `YamlValue::Mapping` | `Self::Mapping(v)` |
| `From<YamlTagged>` | `YamlValue::Tagged` | `Self::Tagged(Box::new(v))` |

※ [`OffsetDateTime`](../System/OffsetDateTime.md) / [`UtcDateTime`](../System/UtcDateTime.md) / [`JstDateTime`](../System/JstDateTime.md) / [`DateOnly`](../System/DateOnly.md) / [`TimeOnly`](../System/TimeOnly.md) はいずれも `dotrs::System::*` の型です。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `kind` | 独自拡張 | [`YamlValueKind`](./types/YamlValueTypes.md#yamlvaluekind) | 値の種類識別子を返します（`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#kind) |
| `structural_eq` | 独自拡張 | `bool` | 非再帰ワークスタックによる構造的等価比較を行います | [例](../../examples/System.Text.Yaml/YamlValue.md#structural_eq) |
| `is_null` | 独自拡張 | `bool` | `Null` 値かを判定します（`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#is_null) |
| `is_bool` | 独自拡張 | `bool` | `Boolean` 値かを判定します（`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#is_bool) |
| `is_integer` | 独自拡張 | `bool` | `Integer` 値かを判定します（`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#is_integer) |
| `is_u64` | 独自拡張 | `bool` | `UnsignedInteger` 値かを判定します（`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#is_u64) |
| `is_float` | 独自拡張 | `bool` | `Float` 値かを判定します（`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#is_float) |
| `is_str` | 独自拡張 | `bool` | `String` 値かを判定します（`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#is_str) |
| `is_datetime` | 独自拡張 | `bool` | `DateTime` 値かを判定します（`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#is_datetime) |
| `is_sequence` | 独自拡張 | `bool` | `Sequence` 値かを判定します（`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#is_sequence) |
| `is_mapping` | 独自拡張 | `bool` | `Mapping` 値かを判定します（`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#is_mapping) |
| `is_tagged` | 独自拡張 | `bool` | `Tagged` 値かを判定します（`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#is_tagged) |
| `as_str` | 独自拡張 | `Option<&str>` | 文字列参照として取得します | [例](../../examples/System.Text.Yaml/YamlValue.md#as_str) |
| `as_bool` | 独自拡張 | `Option<bool>` | 真偽値として取得します（`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#as_bool) |
| `as_i64` | 独自拡張 | `Option<i64>` | `i64` として取得します（`UnsignedInteger` が範囲内なら透過変換、`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#as_i64) |
| `as_u64` | 独自拡張 | `Option<u64>` | `u64` として取得します（`Integer` が非負なら透過変換、`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#as_u64) |
| `as_f64` | 独自拡張 | `Option<f64>` | 浮動小数点値として取得します（`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#as_f64) |
| `as_datetime` | 独自拡張 | `Option<&YamlDateTime>` | 日時参照として取得します（`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#as_datetime) |
| `parse_datetime` | 独自拡張 | `YamlResult<YamlDateTime>` | `DateTime` または日時形式 `String` から `YamlDateTime` を取得します | [例](../../examples/System.Text.Yaml/YamlValue.md#parse_datetime) |
| `as_sequence` | 独自拡張 | `Option<&[YamlValue]>` | シーケンススライス参照として取得します | [例](../../examples/System.Text.Yaml/YamlValue.md#as_sequence) |
| `as_sequence_mut` | 独自拡張 | `Option<&mut Vec<YamlValue>>` | シーケンス可変参照として取得します | [例](../../examples/System.Text.Yaml/YamlValue.md#as_sequence_mut) |
| `as_mapping` | 独自拡張 | `Option<&YamlMapping>` | マッピング参照として取得します（`const fn`） | [例](../../examples/System.Text.Yaml/YamlValue.md#as_mapping) |
| `as_mapping_mut` | 独自拡張 | `Option<&mut YamlMapping>` | マッピング可変参照として取得します | [例](../../examples/System.Text.Yaml/YamlValue.md#as_mapping_mut) |
| `as_tagged` | 独自拡張 | `Option<&YamlTagged>` | タグ付き値参照として取得します | [例](../../examples/System.Text.Yaml/YamlValue.md#as_tagged) |
| `as_tagged_mut` | 独自拡張 | `Option<&mut YamlTagged>` | タグ付き値可変参照として取得します | [例](../../examples/System.Text.Yaml/YamlValue.md#as_tagged_mut) |
| `get` | 独自拡張 | `Option<&YamlValue>` | マッピング値の場合に文字列キーで子要素を参照します | [例](../../examples/System.Text.Yaml/YamlValue.md#get) |
| `get_index` | 独自拡張 | `Option<&YamlValue>` | シーケンス値の場合にインデックスで要素を境界安全に参照します | [例](../../examples/System.Text.Yaml/YamlValue.md#get_index) |
| `get_path` | 独自拡張 | `Option<&YamlValue>` | ドット＋配列インデックスパスで値を参照します | [例](../../examples/System.Text.Yaml/YamlValue.md#get_path) |
| `get_path_mut` | 独自拡張 | `Option<&mut YamlValue>` | ドット＋配列インデックスパスで可変参照を取得します | [例](../../examples/System.Text.Yaml/YamlValue.md#get_path_mut) |
| `get_path_segments` | 独自拡張 | `Option<&YamlValue>` | 明示セグメント配列で値を参照します | [例](../../examples/System.Text.Yaml/YamlValue.md#get_path_segments) |
| `get_path_str` | 独自拡張 | `Option<&str>` | パスから `&str` 値を取得します | [例](../../examples/System.Text.Yaml/YamlValue.md#get_path_str) |
| `get_path_i64` | 独自拡張 | `Option<i64>` | パスから `i64` 値を取得します | [例](../../examples/System.Text.Yaml/YamlValue.md#get_path_i64) |
| `get_path_u64` | 独自拡張 | `Option<u64>` | パスから `u64` 値を取得します | [例](../../examples/System.Text.Yaml/YamlValue.md#get_path_u64) |
| `get_path_f64` | 独自拡張 | `Option<f64>` | パスから `f64` 値を取得します | [例](../../examples/System.Text.Yaml/YamlValue.md#get_path_f64) |
| `get_path_bool` | 独自拡張 | `Option<bool>` | パスから `bool` 値を取得します | [例](../../examples/System.Text.Yaml/YamlValue.md#get_path_bool) |
| `get_path_datetime` | 独自拡張 | `Option<&YamlDateTime>` | パスから `YamlDateTime` 参照を取得します | [例](../../examples/System.Text.Yaml/YamlValue.md#get_path_datetime) |
| `get_path_sequence` | 独自拡張 | `Option<&[YamlValue]>` | パスからシーケンス参照を取得します | [例](../../examples/System.Text.Yaml/YamlValue.md#get_path_sequence) |
| `get_path_mapping` | 独自拡張 | `Option<&YamlMapping>` | パスからマッピング参照を取得します | [例](../../examples/System.Text.Yaml/YamlValue.md#get_path_mapping) |
| `set_path` | 独自拡張 | `YamlResult<()>` | パスに値を設定します（途中の未定義マッピングを自動生成） | [例](../../examples/System.Text.Yaml/YamlValue.md#set_path) |
| `remove_path` | 独自拡張 | `YamlResult<Option<YamlValue>>` | パスのキーまたは配列要素を削除して返します | [例](../../examples/System.Text.Yaml/YamlValue.md#remove_path) |

## メソッド詳細

### kind
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#kind)

```rust
pub const fn kind(&self) -> YamlValueKind
```

現在保持しているバリアントに対応する [`YamlValueKind`](./types/YamlValueTypes.md#yamlvaluekind) を返します。

* **引数：** なし
* **戻り値：** 10 種のいずれかの `YamlValueKind`
* **エラー・境界挙動：** エラー・パニックは発生しません。`const` コンテキストでも利用できます。

### structural_eq
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#structural_eq)

```rust
pub fn structural_eq(&self, other: &Self) -> bool
```

非再帰ワークスタックを使用して 2 つの `YamlValue` を構造的に等価比較します。シリアライズ・再パースの往復検証や `NaN` を含む値の同一性判定に適しています。

* **引数：**
  * `other: &Self` — 比較対象の `YamlValue` 参照
* **戻り値：** 構造的に等価であれば `true`、異なれば `false`
* **エラー・境界挙動：**
  * `Float` 同士では、`NaN` と `NaN` を `true`、`+0.0` と `-0.0` を `true` と判定します。
  * `Integer(a)` と `UnsignedInteger(b)` は、`a >= 0 && (a as u64) == b` を満たす場合に `true` を返します（左右の順序を問いません）。
  * `Integer` / `UnsignedInteger` と `Float` は別バリアントのため `false` を返します。
  * `Sequence` は長さが一致し、かつ全要素が順序どおり一致する場合に `true` となります。
  * `Mapping` は要素数が一致し、キー順序に依存せず各キーを `b.get_by_key(ak)` で探索して値同士が一致する場合に `true` となります。
  * `Tagged` は `tag` 文字列が一致し、かつ内包 `value` 同士が一致する場合に `true` となります。
  * `DateTime` は `YamlDateTime` の `PartialEq` で比較します。
  * 再帰呼び出しを使わずヒープ上のワークスタックで比較するため、深い階層構造でもコールスタックを使い尽くしません。

### is_null
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#is_null)

```rust
pub const fn is_null(&self) -> bool
```

値が `YamlValue::Null` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `Null` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`const` コンテキストでも利用できます。

### is_bool
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#is_bool)

```rust
pub const fn is_bool(&self) -> bool
```

値が `YamlValue::Boolean` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `Boolean` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`const` コンテキストでも利用できます。

### is_integer
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#is_integer)

```rust
pub const fn is_integer(&self) -> bool
```

値が `YamlValue::Integer` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `Integer` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** `UnsignedInteger` バリアントに対しては `false` を返します（範囲内の符号なし整数も含めて `i64` として扱いたい場合は [`as_i64`](#as_i64) を使用）。`const` コンテキストでも利用できます。

### is_u64
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#is_u64)

```rust
pub const fn is_u64(&self) -> bool
```

値が `YamlValue::UnsignedInteger` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `UnsignedInteger` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** `Integer` バリアント（非負値を含む）に対しては `false` を返します。非負整数全般を `u64` として取得したい場合は [`as_u64`](#as_u64) を使用してください。`const` コンテキストでも利用できます。

### is_float
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#is_float)

```rust
pub const fn is_float(&self) -> bool
```

値が `YamlValue::Float` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `Float` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`const` コンテキストでも利用できます。

### is_str
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#is_str)

```rust
pub const fn is_str(&self) -> bool
```

値が `YamlValue::String` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `String` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`const` コンテキストでも利用できます。

### is_datetime
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#is_datetime)

```rust
pub const fn is_datetime(&self) -> bool
```

値が `YamlValue::DateTime` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `DateTime` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** 日時形式の `String` バリアントに対しては `false` を返します（文字列も含めて日時解析する場合は [`parse_datetime`](#parse_datetime) を使用）。`const` コンテキストでも利用できます。

### is_sequence
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#is_sequence)

```rust
pub const fn is_sequence(&self) -> bool
```

値が `YamlValue::Sequence` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `Sequence` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`const` コンテキストでも利用できます。

### is_mapping
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#is_mapping)

```rust
pub const fn is_mapping(&self) -> bool
```

値が `YamlValue::Mapping` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `Mapping` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`const` コンテキストでも利用できます。

### is_tagged
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#is_tagged)

```rust
pub const fn is_tagged(&self) -> bool
```

値が `YamlValue::Tagged` バリアントかどうかを判定します。

* **引数：** なし
* **戻り値：** `Tagged` であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`const` コンテキストでも利用できます。

### as_str
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#as_str)

```rust
pub fn as_str(&self) -> Option<&str>
```

値が `YamlValue::String` の場合に内部文字列スライスへの参照を返します。

* **引数：** なし
* **戻り値：** `String` バリアントであれば `Some(&str)`、それ以外は `None`
* **エラー・境界挙動：** 型が異なる場合はパニックせず `None` を返します。

### as_bool
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#as_bool)

```rust
pub const fn as_bool(&self) -> Option<bool>
```

値が `YamlValue::Boolean` の場合に真偽値をコピーして返します。

* **引数：** なし
* **戻り値：** `Boolean` バリアントであれば `Some(bool)`、それ以外は `None`
* **エラー・境界挙動：** 型が異なる場合は `None` を返します。`const` コンテキストでも利用できます。

### as_i64
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#as_i64)

```rust
pub const fn as_i64(&self) -> Option<i64>
```

値を `i64` として取得します。`Integer` はそのまま返し、`UnsignedInteger` が `i64::MAX` 以下（`<= i64::MAX as u64`）の場合は `i64` へ透過変換して返します。

* **引数：** なし
* **戻り値：** 表現可能な整数であれば `Some(i64)`、`i64::MAX` を超える `UnsignedInteger` やその他のバリアントでは `None`
* **エラー・境界挙動：** `Float` や `String` からの暗黙変換は行いません。`const` コンテキストでも利用できます。

### as_u64
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#as_u64)

```rust
pub const fn as_u64(&self) -> Option<u64>
```

値を `u64` として取得します。`UnsignedInteger` はそのまま返し、`Integer` が非負（`>= 0`）の場合は `u64` へ透過変換して返します。

* **引数：** なし
* **戻り値：** 表現可能な非負整数であれば `Some(u64)`、負の `Integer` やその他のバリアントでは `None`
* **エラー・境界挙動：** `Float` や `String` からの暗黙変換は行いません。`const` コンテキストでも利用できます。

### as_f64
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#as_f64)

```rust
pub const fn as_f64(&self) -> Option<f64>
```

値が `YamlValue::Float` の場合に倍精度浮動小数点値をコピーして返します。

* **引数：** なし
* **戻り値：** `Float` バリアントであれば `Some(f64)`（`NaN` や `±inf` をそのまま保持）、それ以外は `None`
* **エラー・境界挙動：** `Integer` / `UnsignedInteger` からの暗黙変換は行わず `None` を返します。`const` コンテキストでも利用できます。

### as_datetime
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#as_datetime)

```rust
pub const fn as_datetime(&self) -> Option<&YamlDateTime>
```

値が `YamlValue::DateTime` の場合に内部の [`YamlDateTime`](./YamlDateTime.md) への不変参照を返します。

* **引数：** なし
* **戻り値：** `DateTime` バリアントであれば `Some(&YamlDateTime)`、それ以外は `None`
* **エラー・境界挙動：** `String` バリアントの日時文字列は解析せず `None` を返します（文字列も含める場合は [`parse_datetime`](#parse_datetime) を使用）。`const` コンテキストでも利用できます。

### parse_datetime
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#parse_datetime)

```rust
pub fn parse_datetime(&self) -> YamlResult<YamlDateTime>
```

`DateTime` バリアントまたは RFC 3339 / YAML Timestamp 形式の `String` バリアントから [`YamlDateTime`](./YamlDateTime.md) を取得します。Core Schema では裸の日付・時刻が `String` として読み込まれるため、型を問わず日時へ変換したい場合に便利です。

* **引数：** なし
* **戻り値：** 変換に成功すれば `Ok(YamlDateTime)`
* **エラー・境界挙動：**
  * `DateTime(dt)` は `Ok(*dt)` をそのまま返します。
  * `String(s)` は `YamlDateTime::parse(s)` を呼び出し、形式が不正な場合は `YamlErrorKind::InvalidDateTime` を返します。
  * 上記以外のバリアントでは `YamlErrorKind::TypeMismatch`（`"日時または日時文字列が期待されましたが <種別名> が指定されました"`）を返します。

### as_sequence
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#as_sequence)

```rust
pub fn as_sequence(&self) -> Option<&[YamlValue]>
```

値が `YamlValue::Sequence` の場合に要素スライスへの不変参照を返します。

* **引数：** なし
* **戻り値：** `Sequence` バリアントであれば `Some(&[YamlValue])`、それ以外は `None`
* **エラー・境界挙動：** 要素参照時は直接添字ではなく `.first()` や `.get(i)` を使用してください。型が異なる場合は `None` を返します。

### as_sequence_mut
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#as_sequence_mut)

```rust
pub fn as_sequence_mut(&mut self) -> Option<&mut Vec<YamlValue>>
```

値が `YamlValue::Sequence` の場合に内部の `Vec<YamlValue>` への可変参照を返します。要素の追加・削除・書き換えに利用できます。

* **引数：** なし
* **戻り値：** `Sequence` バリアントであれば `Some(&mut Vec<YamlValue>)`、それ以外は `None`
* **エラー・境界挙動：** 型が異なる場合は `None` を返します。

### as_mapping
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#as_mapping)

```rust
pub const fn as_mapping(&self) -> Option<&YamlMapping>
```

値が `YamlValue::Mapping` の場合に内部の [`YamlMapping`](./YamlMapping.md) への不変参照を返します。

* **引数：** なし
* **戻り値：** `Mapping` バリアントであれば `Some(&YamlMapping)`、それ以外は `None`
* **エラー・境界挙動：** 型が異なる場合は `None` を返します。`const` コンテキストでも利用できます。

### as_mapping_mut
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#as_mapping_mut)

```rust
pub fn as_mapping_mut(&mut self) -> Option<&mut YamlMapping>
```

値が `YamlValue::Mapping` の場合に内部の [`YamlMapping`](./YamlMapping.md) への可変参照を返します。

* **引数：** なし
* **戻り値：** `Mapping` バリアントであれば `Some(&mut YamlMapping)`、それ以外は `None`
* **エラー・境界挙動：** 型が異なる場合は `None` を返します。

### as_tagged
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#as_tagged)

```rust
pub fn as_tagged(&self) -> Option<&YamlTagged>
```

値が `YamlValue::Tagged` の場合に内部の [`YamlTagged`](./types/YamlValueTypes.md#yamltagged) への不変参照を返します。

* **引数：** なし
* **戻り値：** `Tagged` バリアントであれば `Some(&YamlTagged)`、それ以外は `None`
* **エラー・境界挙動：** 型が異なる場合は `None` を返します。

### as_tagged_mut
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#as_tagged_mut)

```rust
pub fn as_tagged_mut(&mut self) -> Option<&mut YamlTagged>
```

値が `YamlValue::Tagged` の場合に内部の [`YamlTagged`](./types/YamlValueTypes.md#yamltagged) への可変参照を返します。`tag` や `value` フィールドを直接変更できます。

* **引数：** なし
* **戻り値：** `Tagged` バリアントであれば `Some(&mut YamlTagged)`、それ以外は `None`
* **エラー・境界挙動：** 型が異なる場合は `None` を返します。

### get
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#get)

```rust
pub fn get(&self, key: &str) -> Option<&YamlValue>
```

値が `YamlValue::Mapping` の場合に文字列キー `key` に対応する子要素への不変参照を返します。内部では `self.as_mapping().and_then(|m| m.get(key))` を実行します。

* **引数：**
  * `key: &str` — 検索する直接の文字列キー名（ドット区切りとしては解釈しません）
* **戻り値：** `Mapping` かつ該当キーが存在すれば `Some(&YamlValue)`、それ以外は `None`
* **エラー・境界挙動：** 非マッピング値や不在キーの場合はパニックせず `None` を返します。非文字列キーや複合キーの参照には [`YamlMapping::get_by_key`](./YamlMapping.md#get_by_key) を使用してください。

### get_index
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#get_index)

```rust
pub fn get_index(&self, index: usize) -> Option<&YamlValue>
```

値が `YamlValue::Sequence` の場合にインデックス `index` の要素を境界安全に参照します。内部では `self.as_sequence().and_then(|s| s.get(index))` を実行します。

* **引数：**
  * `index: usize` — 0 始まりの要素インデックス
* **戻り値：** `Sequence` かつ `index` が範囲内であれば `Some(&YamlValue)`、それ以外は `None`
* **エラー・境界挙動：** 非シーケンス値や範囲外インデックスの場合はパニックせず `None` を返します。

### get_path
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#get_path)

```rust
pub fn get_path(&self, path: &str) -> Option<&YamlValue>
```

ドット区切りと配列インデックスを組み合わせた探索パスで子孫値への不変参照を返します。探索パスは以下の構文を受理します。

* ドット区切り（例：`"servers.0.host"`）
* バックスラッシュエスケープ（例：`"a\\.b.c"` → セグメント `["a.b", "c"]`）
* クォートセグメント（例：`"servers.\"api.v1\".'host.name'"`。ダブルクォート内のみ `\` エスケープが有効で、シングルクォート内は `\` も通常文字）
* シーケンス要素のインデックス指定（非空の ASCII 数字のみで構成され `usize` に収まるセグメント）

* **引数：**
  * `path: &str` — 探索パス文字列
* **戻り値：** パスが有効で、全中間ノードが `Mapping` または `Sequence` であり、末尾要素が存在すれば `Some(&YamlValue)`、それ以外は `None`
* **エラー・境界挙動：** 空文字列・非クォートの空セグメント（`".a"`, `"a..b"`）・末尾ドット（`"a."`）・未完結エスケープ・未閉じ引用符・セグメント間の不正文字などの構文エラーは `None` として返されます。途中に `Tagged` やスカラー値がある場合も `None` です。

### get_path_mut
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#get_path_mut)

```rust
pub fn get_path_mut(&mut self, path: &str) -> Option<&mut YamlValue>
```

[`get_path`](#get_path) と同じ探索パス構文で子孫値への可変参照を取得します。

* **引数：**
  * `path: &str` — 探索パス文字列
* **戻り値：** パスが有効かつ対象要素が存在すれば `Some(&mut YamlValue)`、それ以外は `None`
* **エラー・境界挙動：** 構文エラー・存在しないキー・範囲外インデックス・途中ノードが非コレクション（`Tagged` やスカラー値を含む）の場合はいずれも `None` を返します。

### get_path_segments
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#get_path_segments)

```rust
pub fn get_path_segments(&self, segments: &[&str]) -> Option<&YamlValue>
```

事前分割されたセグメント配列で子孫値を参照します。パス文字列のパースやエスケープ処理を介さないため、ドット `.`・バックスラッシュ `\`・引用符を含むキーを安全に探索できます。

* **引数：**
  * `segments: &[&str]` — 探索するキーまたは配列インデックス文字列のスライス
* **戻り値：** 全セグメントの解決に成功すれば `Some(&YamlValue)`、それ以外は `None`
* **エラー・境界挙動：** `segments` が空スライス `&[]` の場合は `Some(self)` を返します。途中に `Tagged` やスカラー値がある場合、キー不在、非数字インデックス、範囲外インデックスの場合は `None` を返します。

### get_path_str
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#get_path_str)

```rust
pub fn get_path_str(&self, path: &str) -> Option<&str>
```

指定パスから `&str` 値を取得します。内部では `self.get_path(path).and_then(YamlValue::as_str)` を実行します。

* **引数：**
  * `path: &str` — 探索パス文字列（構文は [`get_path`](#get_path) と同一）
* **戻り値：** 対象が `String` バリアントであれば `Some(&str)`、それ以外は `None`
* **エラー・境界挙動：** パス構文エラー・要素不在・型不一致時はすべて `None` を返します。

### get_path_i64
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#get_path_i64)

```rust
pub fn get_path_i64(&self, path: &str) -> Option<i64>
```

指定パスから `i64` 値を取得します。内部では `self.get_path(path).and_then(YamlValue::as_i64)` を実行し、`i64::MAX` 以下の `UnsignedInteger` も透過変換します。

* **引数：**
  * `path: &str` — 探索パス文字列（構文は [`get_path`](#get_path) と同一）
* **戻り値：** 対象が `i64` で表現可能な整数であれば `Some(i64)`、それ以外は `None`
* **エラー・境界挙動：** パス構文エラー・要素不在・`i64::MAX` を超える `UnsignedInteger`・型不一致時はすべて `None` を返します。

### get_path_u64
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#get_path_u64)

```rust
pub fn get_path_u64(&self, path: &str) -> Option<u64>
```

指定パスから `u64` 値を取得します。内部では `self.get_path(path).and_then(YamlValue::as_u64)` を実行し、非負の `Integer` も透過変換します。

* **引数：**
  * `path: &str` — 探索パス文字列（構文は [`get_path`](#get_path) と同一）
* **戻り値：** 対象が `u64` で表現可能な非負整数であれば `Some(u64)`、それ以外は `None`
* **エラー・境界挙動：** パス構文エラー・要素不在・負の `Integer`・型不一致時はすべて `None` を返します。

### get_path_f64
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#get_path_f64)

```rust
pub fn get_path_f64(&self, path: &str) -> Option<f64>
```

指定パスから `f64` 値を取得します。内部では `self.get_path(path).and_then(YamlValue::as_f64)` を実行します。

* **引数：**
  * `path: &str` — 探索パス文字列（構文は [`get_path`](#get_path) と同一）
* **戻り値：** 対象が `Float` バリアントであれば `Some(f64)`（`NaN` や `±inf` を保持）、それ以外は `None`
* **エラー・境界挙動：** パス構文エラー・要素不在・型不一致（整数値を含む）時はすべて `None` を返します。

### get_path_bool
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#get_path_bool)

```rust
pub fn get_path_bool(&self, path: &str) -> Option<bool>
```

指定パスから `bool` 値を取得します。内部では `self.get_path(path).and_then(YamlValue::as_bool)` を実行します。

* **引数：**
  * `path: &str` — 探索パス文字列（構文は [`get_path`](#get_path) と同一）
* **戻り値：** 対象が `Boolean` バリアントであれば `Some(bool)`、それ以外は `None`
* **エラー・境界挙動：** パス構文エラー・要素不在・型不一致時はすべて `None` を返します。

### get_path_datetime
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#get_path_datetime)

```rust
pub fn get_path_datetime(&self, path: &str) -> Option<&YamlDateTime>
```

指定パスから [`YamlDateTime`](./YamlDateTime.md) 参照を取得します。内部では `self.get_path(path).and_then(YamlValue::as_datetime)` を実行します。

* **引数：**
  * `path: &str` — 探索パス文字列（構文は [`get_path`](#get_path) と同一）
* **戻り値：** 対象が `DateTime` バリアントであれば `Some(&YamlDateTime)`、それ以外は `None`
* **エラー・境界挙動：** パス構文エラー・要素不在・型不一致（日時形式の `String` を含む）時はすべて `None` を返します。

### get_path_sequence
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#get_path_sequence)

```rust
pub fn get_path_sequence(&self, path: &str) -> Option<&[YamlValue]>
```

指定パスからシーケンススライス参照を取得します。内部では `self.get_path(path).and_then(YamlValue::as_sequence)` を実行します。

* **引数：**
  * `path: &str` — 探索パス文字列（構文は [`get_path`](#get_path) と同一）
* **戻り値：** 対象が `Sequence` バリアントであれば `Some(&[YamlValue])`、それ以外は `None`
* **エラー・境界挙動：** パス構文エラー・要素不在・型不一致時はすべて `None` を返します。

### get_path_mapping
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#get_path_mapping)

```rust
pub fn get_path_mapping(&self, path: &str) -> Option<&YamlMapping>
```

指定パスから [`YamlMapping`](./YamlMapping.md) 参照を取得します。内部では `self.get_path(path).and_then(YamlValue::as_mapping)` を実行します。

* **引数：**
  * `path: &str` — 探索パス文字列（構文は [`get_path`](#get_path) と同一）
* **戻り値：** 対象が `Mapping` バリアントであれば `Some(&YamlMapping)`、それ以外は `None`
* **エラー・境界挙動：** パス構文エラー・要素不在・型不一致時はすべて `None` を返します。

### set_path
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#set_path)

```rust
pub fn set_path(&mut self, path: &str, value: impl Into<YamlValue>) -> YamlResult<()>
```

探索パスで指定された位置に値を設定します。途中の `Mapping` に未定義キーがある場合は、空の `YamlMapping` を自動生成して掘り進みます。

* **引数：**
  * `path: &str` — 設定先の探索パス文字列（構文は [`get_path`](#get_path) と同一）
  * `value: impl Into<YamlValue>` — 設定する値（`From` 実装済みの型をそのまま渡せます）
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * パス構文が不正な場合は `YamlErrorKind::InvalidPath` を返します。
  * 途中または末尾が `Sequence` でセグメントが非負整数（ASCII 数字列）でない場合は `YamlErrorKind::InvalidPath` を返します。
  * `Sequence` のインデックスが範囲外の場合は `YamlErrorKind::KeyNotFound` を返します（新規要素の自動拡張は行わず、既存要素の上書きのみを行います）。
  * 途中または末尾のノードが `Mapping` でも `Sequence` でもない（`Null`・スカラー値・`DateTime`・`Tagged`）場合は `YamlErrorKind::TypeMismatch` を返します。
  * 既存 `Mapping` キーの上書き時は元のキー定義順を保持します。

### remove_path
[コード例を見る](../../examples/System.Text.Yaml/YamlValue.md#remove_path)

```rust
pub fn remove_path(&mut self, path: &str) -> YamlResult<Option<YamlValue>>
```

探索パスで指定された `Mapping` キーまたは `Sequence` 要素を削除し、削除された値を返します。

* **引数：**
  * `path: &str` — 削除対象の探索パス文字列（構文は [`get_path`](#get_path) と同一）
* **戻り値：**
  * 削除に成功した場合：`Ok(Some(removed_value))`
  * パス構文は有効だが対象が存在しない場合：`Ok(None)`
* **エラー・境界挙動：**
  * パス構文が不正な場合にのみ `YamlErrorKind::InvalidPath` を返します。
  * 途中または末尾が非コレクション（`Null`・スカラー値・`DateTime`・`Tagged`）、キー不在、非整数セグメント、シーケンスインデックス範囲外の場合はエラーとせず `Ok(None)` を返します。
  * `Mapping` からの削除では残りのキー定義順を保持し、`Sequence` からの削除では後続要素を前詰めします。

## 関連 API

* [`YamlValueKind` / `YamlTagged`](./types/YamlValueTypes.md)
* [`YamlMapping`](./YamlMapping.md)（マッピング側の `get_path` 系 13 メソッドを含む）
* [`YamlDateTime`](./YamlDateTime.md)
* [`YamlError` / `YamlErrorKind`](./types/YamlError.md)
