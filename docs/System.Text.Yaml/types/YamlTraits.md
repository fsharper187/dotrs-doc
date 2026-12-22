[仕様トップ](../../index.md) > [System.Text.Yaml](../index.md) > YamlTraits ｜ [この型のコード例一覧へ](../../../examples/System.Text.Yaml/types/YamlTraits.md)

# YamlTraits

`YamlValue` と任意の Rust 型との相互変換を担う [`FromYaml`](#fromyaml)・[`ToYaml`](#toyaml) トレイト、および構造体デコード時の必須／任意／未知キー検証とフルキーパス付きエラー生成を支援する [`YamlMappingDecoder<'a>`](#yamlmappingdecodera) の仕様リファレンスです。

* **名前空間：** `dotrs::System::Text::Yaml`（`dotrs::prelude` には非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自機能。型変換トレイトおよびデコード補助型）
* **必要な Cargo Feature：** `yaml`（`dotrs` の `yaml` Feature により `fs` および `dotrs-yaml/fs` が自動で有効化されます）

> [!NOTE]
> **設計方針・`.NET 11` との相違点・境界制約**
> * **リフレクション非依存の静的ディスパッチ：** 実行時リフレクションではなく `FromYaml` / `ToYaml` トレイトで変換を解決します。ユーザー定義構造体では `YamlMappingDecoder<'a>` と組み合わせて手動実装します。文字列との一括変換には [`from_str`](../YamlFunctions.md#from_str)・[`to_yaml_string`](../YamlFunctions.md#to_yaml_string) 等を使用します。
> * **`u64` / `usize` / `Option<T>` の双方対応：** TOML と異なり、YAML では `YamlValue::UnsignedInteger(u64)` と `YamlValue::Null` が存在するため、`u64` / `usize` / `Option<T>` のいずれも `FromYaml` と `ToYaml` の両方を実装しています。`u64::to_yaml` / `usize::to_yaml` は `YamlValue::from` を通じ、`i64::MAX` 以下を `Integer`、超過値を `UnsignedInteger` へ格納します。
> * **符号なし整数の負値エラー種別：** `u64::from_yaml` は `value.as_u64()` を用いるため、負の `Integer` や非数値が渡された場合は `YamlErrorKind::TypeMismatch` を返します。`u8` / `u16` / `u32` / `usize` の `from_yaml` は先に `u64::from_yaml` を呼ぶため、負値は `TypeMismatch`、`u64` として取得成功後に型上限を超えた場合のみ `ValueOutOfRange` を返します。
> * **`&str` は `ToYaml` のみ実装：** 借用ライフタイムをまたいで `&str` を復元できないため、`FromYaml` は `String` のみに実装されています。また、`ToYaml` は `&T` に対するブランケット実装を持たず、`&str` のみに直接実装されています。
> * **数値型の暗黙変換なし：** 整数と浮動小数点は厳格に区別され、`Integer` / `UnsignedInteger` を `f64` / `f32` へ、または `Float` を整数型へデコードすると `TypeMismatch` になります。`f32::from_yaml` は `f64::from_yaml(value)? as f32` で変換するため、オーバーフローをエラーにはしません。
> * **日時型の柔軟な復元：** 日時 6 型（`YamlDateTime` / `OffsetDateTime` / `UtcDateTime` / `JstDateTime` / `DateOnly` / `TimeOnly`）の `FromYaml` はすべて `value.parse_datetime()` を呼ぶため、既定の `YamlSchema::Core` で文字列として読み込まれた RFC 3339 / YAML Timestamp 形式の `String` からも直接復元できます。
> * **フルキーパスの自動伝播：** `YamlMappingDecoder::submapping` が親キーの `path_prefix` を子デコーダへ自動継承し、`Vec<T>::from_yaml` が 0 始まりの要素添字を前置し、`OrderedDictionary` / `Dictionary` / `BTreeMap` の各 `from_yaml` がキー文字列を前置します。これにより、深い入れ子失敗でも `services.web.ports.0` のようなフルキーパスが `YamlError::key_path()` に自動生成されます。

## FromYaml

```rust
pub trait FromYaml: Sized {
    /// `YamlValue` から値を復元します。
    fn from_yaml(value: &YamlValue) -> YamlResult<Self>;
}
```

`YamlValue` から任意の Rust 型へデコードするためのトレイトです。

* **スーパートレイト：** `Sized`
* **必須メソッド：** `from_yaml`
* **デフォルト実装メソッド：** なし
* **標準実装型数：** 27 型（[一覧表](#fromyaml-標準実装型一覧27-型)）

## ToYaml

```rust
pub trait ToYaml {
    /// 値を `YamlValue` へ変換します。
    fn to_yaml(&self) -> YamlValue;
}
```

任意の Rust 型を `YamlValue` へ変換するためのトレイトです。

* **スーパートレイト：** なし
* **必須メソッド：** `to_yaml`
* **デフォルト実装メソッド：** なし
* **標準実装型数：** 28 型（[一覧表](#toyaml-標準実装型一覧28-型)）

## `YamlMappingDecoder<'a>`

```rust
pub struct YamlMappingDecoder<'a> {
    map: &'a YamlMapping,      // 非公開
    visited: BTreeSet<&'a str>, // 非公開
    path_prefix: Vec<String>,   // 非公開
}
```

構造体デコード用のマッピング補助デコーダです。取得した文字列キーを内部集合 `visited` に記録し、最後に `finish_strict(self)` を呼ぶことで未知の文字列キーおよび非文字列キーを `YamlErrorKind::UnknownKey` として検出します。子デコーダ生成時は `path_prefix` を自動継承してフルキーパス付きエラーを生成します。すべてのフィールドは非公開です。

* **実装トレイト一覧：** `Clone` / `Copy` / `Debug` / `Default` / `PartialEq` / `Eq` などの標準トレイトは実装されていません（`visited` の状態を消費して厳格検証するため `finish_strict(self)` は所有権を受け取ります）。

## メソッド一覧

| 要素 | 所属 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_yaml` | `FromYaml` | `YamlResult<Self>` | `YamlValue` から値を復元します（必須メソッド） | [例](../../../examples/System.Text.Yaml/types/YamlTraits.md#fromyaml_from_yaml) |
| `to_yaml` | `ToYaml` | `YamlValue` | 値を `YamlValue` へ変換します（必須メソッド） | [例](../../../examples/System.Text.Yaml/types/YamlTraits.md#toyaml_to_yaml) |
| `from_value` | `YamlMappingDecoder<'a>` | `YamlResult<Self>` | `YamlValue` がマッピングであることを検証してデコーダを生成します | [例](../../../examples/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_from_value) |
| `new` | `YamlMappingDecoder<'a>` | `Self` | 既存の `&'a YamlMapping` からデコーダを生成します | [例](../../../examples/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_new) |
| `require` | `YamlMappingDecoder<'a>` | `YamlResult<T>` | 必須フィールドを取得・変換します（欠落時は `KeyNotFound`、失敗時はフルパス付与） | [例](../../../examples/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_require) |
| `optional` | `YamlMappingDecoder<'a>` | `YamlResult<Option<T>>` | 任意フィールドを取得・変換します（不在または `Null` は `Ok(None)`） | [例](../../../examples/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_optional) |
| `optional_or` | `YamlMappingDecoder<'a>` | `YamlResult<T>` | 任意フィールドを取得し、不在または `Null` の場合は既定値を返します | [例](../../../examples/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_optional_or) |
| `submapping` | `YamlMappingDecoder<'a>` | `YamlResult<YamlMappingDecoder<'a>>` | 子マッピング専用デコーダを取得します（親キーパスを自動継承） | [例](../../../examples/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_submapping) |
| `finish_strict` | `YamlMappingDecoder<'a>` | `YamlResult<()>` | 未読の未知キー・非文字列キーが残っていないか厳格検査します | [例](../../../examples/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_finish_strict) |

## FromYaml 標準実装型一覧（27 型）

| # | 型 | 期待する `YamlValue` | 変換仕様・エラー条件 |
| ---: | :--- | :--- | :--- |
| 1 | `YamlValue` | 任意 | `value.clone()` をそのまま返します |
| 2 | `YamlMapping` | `Mapping` | `value.as_mapping().cloned()`。非マッピング時は `TypeMismatch` |
| 3 | `bool` | `Boolean` | `value.as_bool()`。非真偽値時は `TypeMismatch` |
| 4 | `String` | `String` | `value.as_str().map(String::from)`。非文字列時は `TypeMismatch` |
| 5 | `i64` | `Integer` / `UnsignedInteger`（`<= i64::MAX`） | `value.as_i64()`。非整数または `i64::MAX` 超過 `UnsignedInteger` 時は `TypeMismatch` |
| 6 | `u64` | `UnsignedInteger` / 非負 `Integer` | `value.as_u64()`。非整数または負の `Integer` 時は `TypeMismatch` |
| 7 | `i8` | `Integer` / `UnsignedInteger`（`<= i64::MAX`） | `i64::from_yaml` 後 `i8::try_from`。範囲外時は `ValueOutOfRange`、非整数時は `TypeMismatch` |
| 8 | `i16` | `Integer` / `UnsignedInteger`（`<= i64::MAX`） | `i64::from_yaml` 後 `i16::try_from`。範囲外時は `ValueOutOfRange`、非整数時は `TypeMismatch` |
| 9 | `i32` | `Integer` / `UnsignedInteger`（`<= i64::MAX`） | `i64::from_yaml` 後 `i32::try_from`。範囲外時は `ValueOutOfRange`、非整数時は `TypeMismatch` |
| 10 | `isize` | `Integer` / `UnsignedInteger`（`<= i64::MAX`） | `i64::from_yaml` 後 `isize::try_from`。範囲外時は `ValueOutOfRange`、非整数時は `TypeMismatch` |
| 11 | `u8` | `UnsignedInteger` / 非負 `Integer` | `u64::from_yaml` 後 `u8::try_from`。上限超過時は `ValueOutOfRange`、負値・非整数時は `TypeMismatch` |
| 12 | `u16` | `UnsignedInteger` / 非負 `Integer` | `u64::from_yaml` 後 `u16::try_from`。上限超過時は `ValueOutOfRange`、負値・非整数時は `TypeMismatch` |
| 13 | `u32` | `UnsignedInteger` / 非負 `Integer` | `u64::from_yaml` 後 `u32::try_from`。上限超過時は `ValueOutOfRange`、負値・非整数時は `TypeMismatch` |
| 14 | `usize` | `UnsignedInteger` / 非負 `Integer` | `u64::from_yaml` 後 `usize::try_from`。上限超過時は `ValueOutOfRange`、負値・非整数時は `TypeMismatch` |
| 15 | `f64` | `Float` | `value.as_f64()`。非浮動小数点（整数を含む）時は `TypeMismatch` |
| 16 | `f32` | `Float` | `f64::from_yaml(value)? as f32`。非浮動小数点時は `TypeMismatch`（範囲外は丸め／無限大化） |
| 17 | `YamlDateTime` | `DateTime` / 日時形式 `String` | `value.parse_datetime()`。別種別は `TypeMismatch`、書式／実カレンダー違反は `InvalidDateTime` |
| 18 | `dotrs::System::OffsetDateTime` | `DateTime` / 日時形式 `String` | `value.parse_datetime()?.to_offset_date_time()`。オフセット無しは `TypeMismatch`、年 `1..=9999` またはオフセット `-14:00..=+14:00` 外は `ValueOutOfRange` |
| 19 | `dotrs::System::UtcDateTime` | `DateTime` / 日時形式 `String` | `value.parse_datetime()?.to_utc_date_time()`（`to_offset_date_time()?.to_utc()` へ委譲） |
| 20 | `dotrs::System::JstDateTime` | `DateTime` / 日時形式 `String` | `value.parse_datetime()?.to_jst_date_time()`（`to_offset_date_time()?.to_jst()` へ委譲） |
| 21 | `dotrs::System::DateOnly` | `DateTime` / 日時形式 `String` | `value.parse_datetime()?.to_date_only()`（`LocalDate` 必須。別バリアントは `TypeMismatch`、年 `1..=9999` 外は `ValueOutOfRange`） |
| 22 | `dotrs::System::TimeOnly` | `DateTime` / 日時形式 `String` | `value.parse_datetime()?.to_time_only()`（`LocalTime` 必須。別バリアントは `TypeMismatch`） |
| 23 | `Option<T>`（`T: FromYaml`） | `Null` または `T` の期待型 | `value.is_null()` なら `Ok(None)`、それ以外は `T::from_yaml(value).map(Some)` |
| 24 | `Vec<T>`（`T: FromYaml`） | `Sequence` | 各要素へ `T::from_yaml` を適用し、失敗時は `0` 始まり添字を `prepend_key_segment` で前置。非シーケンス時は `TypeMismatch` |
| 25 | `OrderedDictionary<String, T>`（`dotrs::System::Collections`、`T: FromYaml`） | `Mapping`（全キー文字列） | 定義順を維持して変換。非マッピング・非文字列キーは `TypeMismatch`、値失敗時はキーを前置 |
| 26 | `Dictionary<String, T>`（`dotrs::System::Collections`、`T: FromYaml`） | `Mapping`（全キー文字列） | 文字列キー必須でハッシュ辞書へ変換。非マッピング・非文字列キーは `TypeMismatch`、値失敗時はキーを前置 |
| 27 | `BTreeMap<String, T>`（`alloc::collections`、`T: FromYaml`） | `Mapping`（全キー文字列） | 文字列キー必須で順序付き二分木マップへ変換。非マッピング・非文字列キーは `TypeMismatch`、値失敗時はキーを前置 |

## ToYaml 標準実装型一覧（28 型）

| # | 型 | 出力する `YamlValue` | 変換仕様 |
| ---: | :--- | :--- | :--- |
| 1 | `YamlValue` | 任意 | `self.clone()` をそのまま返します |
| 2 | `YamlMapping` | `Mapping` | `YamlValue::Mapping(self.clone())` |
| 3 | `bool` | `Boolean` | `YamlValue::Boolean(*self)` |
| 4 | `String` | `String` | `YamlValue::String(self.clone())` |
| 5 | `&str` | `String` | `YamlValue::String(String::from(*self))`（`FromYaml` は非実装） |
| 6 | `i64` | `Integer` | `YamlValue::Integer(*self)` |
| 7 | `u64` | `Integer` / `UnsignedInteger` | `YamlValue::from(*self)`（`<= i64::MAX` なら `Integer`、超過なら `UnsignedInteger`） |
| 8 | `i8` | `Integer` | `YamlValue::Integer(*self as i64)` |
| 9 | `i16` | `Integer` | `YamlValue::Integer(*self as i64)` |
| 10 | `i32` | `Integer` | `YamlValue::Integer(*self as i64)` |
| 11 | `isize` | `Integer` | `YamlValue::Integer(*self as i64)` |
| 12 | `u8` | `Integer` | `YamlValue::from(*self as u64)`（常に `Integer`） |
| 13 | `u16` | `Integer` | `YamlValue::from(*self as u64)`（常に `Integer`） |
| 14 | `u32` | `Integer` | `YamlValue::from(*self as u64)`（常に `Integer`） |
| 15 | `usize` | `Integer` / `UnsignedInteger` | `YamlValue::from(*self as u64)`（`<= i64::MAX` なら `Integer`、超過なら `UnsignedInteger`） |
| 16 | `f64` | `Float` | `YamlValue::Float(*self)` |
| 17 | `f32` | `Float` | `YamlValue::Float(*self as f64)` |
| 18 | `YamlDateTime` | `DateTime` | `YamlValue::DateTime(*self)` |
| 19 | `dotrs::System::OffsetDateTime` | `DateTime` | `YamlValue::DateTime(YamlDateTime::from(*self))` |
| 20 | `dotrs::System::UtcDateTime` | `DateTime` | `YamlValue::DateTime(YamlDateTime::from(*self))` |
| 21 | `dotrs::System::JstDateTime` | `DateTime` | `YamlValue::DateTime(YamlDateTime::from(*self))` |
| 22 | `dotrs::System::DateOnly` | `DateTime` | `YamlValue::DateTime(YamlDateTime::from(*self))` |
| 23 | `dotrs::System::TimeOnly` | `DateTime` | `YamlValue::DateTime(YamlDateTime::from(*self))` |
| 24 | `Option<T>`（`T: ToYaml`） | `T` の出力または `Null` | `Some(v)` は `v.to_yaml()`、`None` は `YamlValue::Null` |
| 25 | `Vec<T>`（`T: ToYaml`） | `Sequence` | `YamlValue::Sequence(self.iter().map(T::to_yaml).collect())` |
| 26 | `OrderedDictionary<String, T>`（`dotrs::System::Collections`、`T: ToYaml`） | `Mapping` | 挿入順を保持して各 `(k, v)` を格納した `YamlMapping` を返します |
| 27 | `Dictionary<String, T>`（`dotrs::System::Collections`、`T: ToYaml`） | `Mapping` | 格納されている各 `(k, v)` を `YamlMapping` へ挿入して返します（順序はハッシュ辞書順） |
| 28 | `BTreeMap<String, T>`（`alloc::collections`、`T: ToYaml`） | `Mapping` | キー昇順で各 `(k, v)` を格納した `YamlMapping` を返します |

## メソッド詳細

### fromyaml_from_yaml
[コード例を見る](../../../examples/System.Text.Yaml/types/YamlTraits.md#fromyaml_from_yaml)

```rust
fn from_yaml(value: &YamlValue) -> YamlResult<Self>
```

`YamlValue` から型 `Self` を復元します。`from_str` / `from_str_with_options` および `YamlMappingDecoder::require` / `optional` / `optional_or` から呼び出されます。

* **引数：**
  * `value: &YamlValue` — 変換元の YAML 値
* **戻り値：** 復元された値 `Ok(Self)`
* **エラー・境界挙動：**
  * 値の種別不一致・負値の符号なし整数変換・非文字列マップキー・日時バリアント不一致は `YamlErrorKind::TypeMismatch`、整数範囲超過・日時年／オフセット範囲外は `ValueOutOfRange`、日時文字列違反は `InvalidDateTime`、構造体の必須キー欠落は `KeyNotFound`、未知キー残存は `UnknownKey` を返します。

### toyaml_to_yaml
[コード例を見る](../../../examples/System.Text.Yaml/types/YamlTraits.md#toyaml_to_yaml)

```rust
fn to_yaml(&self) -> YamlValue
```

自身の値を `YamlValue` へ変換します。`to_yaml_string` / `to_yaml_string_with_options` から呼び出されます。

* **引数：** なし（`&self`）
* **戻り値：** 変換後の `YamlValue`
* **エラー・境界挙動：**
  * 失敗を返さないシグネチャです。任意フィールドをキー省略で出力したい場合は、構造体の `ToYaml` 実装内で `if let Some(v) = &self.field { let _ = map.insert("field", v.to_yaml()); }` のように分岐します（`Option::to_yaml` は `None` を `YamlValue::Null` として出力します）。

### yamlmappingdecoder_from_value
[コード例を見る](../../../examples/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_from_value)

```rust
pub fn from_value(value: &'a YamlValue) -> YamlResult<Self>
```

`value` が `YamlValue::Mapping` であることを検証したうえで、`YamlMappingDecoder::new` を呼び出してデコーダを生成します。

* **引数：**
  * `value: &'a YamlValue` — デコード対象の YAML 値（マッピング期待）
* **戻り値：** 初期化済みデコーダ `Ok(YamlMappingDecoder<'a>)`
* **エラー・境界挙動：**
  * `value` がマッピング以外の場合、実際の種別名（日本語）を含む `YamlErrorKind::TypeMismatch` を返します。

### yamlmappingdecoder_new
[コード例を見る](../../../examples/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_new)

```rust
pub fn new(map: &'a YamlMapping) -> Self
```

既存の `&'a YamlMapping` に対するデコーダを、既読キー集合および `path_prefix` が空の状態で生成します。

* **引数：**
  * `map: &'a YamlMapping` — デコード元のマッピング参照
* **戻り値：** 初期化済み `YamlMappingDecoder<'a>`
* **エラー・境界挙動：**
  * 失敗しません。

### yamlmappingdecoder_require
[コード例を見る](../../../examples/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_require)

```rust
pub fn require<T: FromYaml>(&mut self, key: &str) -> YamlResult<T>
```

指定した `key` を既読として記録し、マッピングから値を取得して `T::from_yaml` でデコードします。

* **引数：**
  * `key: &str` — 取得する必須フィールドのキー名
* **戻り値：** デコードされた値 `Ok(T)`
* **エラー・境界挙動：**
  * `key` がマッピング内に存在しない場合、`path_prefix` と整形済み `key` を連結した `key_path` を持つ `YamlErrorKind::KeyNotFound` を返します。
  * `T::from_yaml` が失敗した場合、`e.prepend_key_segment(key)` の先頭へさらに `path_prefix` の全祖先セグメントを連結して返します。

### yamlmappingdecoder_optional
[コード例を見る](../../../examples/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_optional)

```rust
pub fn optional<T: FromYaml>(&mut self, key: &str) -> YamlResult<Option<T>>
```

指定した `key` を既読として記録し、キーが存在しない場合または値が `YamlValue::Null` である場合は `Ok(None)` を返します。それ以外の場合は `T::from_yaml` で変換した `Ok(Some(v))` を返します。

* **引数：**
  * `key: &str` — 取得する任意フィールドのキー名
* **戻り値：** キー不在または `Null` 時は `Ok(None)`、存在かつ非 `Null` で変換成功時は `Ok(Some(T))`
* **エラー・境界挙動：**
  * キーが存在し、かつ値が非 `Null` で `T::from_yaml` が失敗した場合、`Ok(None)` に丸め込まず `path_prefix`＋`key` セグメント付きの `Err` を返します。

### yamlmappingdecoder_optional_or
[コード例を見る](../../../examples/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_optional_or)

```rust
pub fn optional_or<T: FromYaml>(&mut self, key: &str, default: T) -> YamlResult<T>
```

`self.optional(key)?` を呼び出し、キー不在または `YamlValue::Null` による `None` の場合に `default` を返します。`default` は呼び出し前に正格評価されます。

* **引数：**
  * `key: &str` — 取得する任意フィールドのキー名
  * `default: T` — キー不在または `Null` 時に返す既定値
* **戻り値：** 変換された値または `default` を格納した `Ok(T)`
* **エラー・境界挙動：**
  * キーが存在し、かつ値が非 `Null` で変換に失敗した場合は `default` を返さずに `path_prefix`＋`key` セグメント付きの `Err` を返します。

### yamlmappingdecoder_submapping
[コード例を見る](../../../examples/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_submapping)

```rust
pub fn submapping(&mut self, key: &str) -> YamlResult<YamlMappingDecoder<'a>>
```

指定した `key` を既読として記録し、その値がマッピングであることを検証したうえで、親デコーダの `path_prefix` に `key` を追加継承した子マッピング専用デコーダを返します。

* **引数：**
  * `key: &str` — 取得する必須サブマッピングのキー名
* **戻り値：** 親キーパス継承済みの子デコーダ `Ok(YamlMappingDecoder<'a>)`
* **エラー・境界挙動：**
  * `key` が存在しない場合、`path_prefix`＋`key` パス付きの `YamlErrorKind::KeyNotFound` を返します。
  * `key` の値がマッピング以外の場合、`path_prefix`＋`key` パス付きの `YamlErrorKind::TypeMismatch` を返します。
  * 返却された子デコーダで発生したエラーには `path_prefix`（親キー列と `key`）が自動的に前置されます。

### yamlmappingdecoder_finish_strict
[コード例を見る](../../../examples/System.Text.Yaml/types/YamlTraits.md#yamlmappingdecoder_finish_strict)

```rust
pub fn finish_strict(self) -> YamlResult<()>
```

デコーダを消費し、対象マッピングの定義順に従って `visited` に含まれない未読の文字列キー、または非文字列キーが残っていないかを厳格検査します。

* **引数：** なし（`self` を消費）
* **戻り値：** 全エントリが既読の文字列キーであれば `Ok(())`
* **エラー・境界挙動：**
  * 未読の文字列キーが見つかった場合、定義順で最初の未知キーを整形し、`path_prefix` を前置した `key_path` 付きの `YamlErrorKind::UnknownKey` を返します。
  * 非文字列キー（数値・真偽値・シーケンス・マッピング等）が見つかった場合、キー種別の日本語名を含む `YamlErrorKind::UnknownKey` を返します（`path_prefix` がある場合は親パスを `key_path` として付与します）。
