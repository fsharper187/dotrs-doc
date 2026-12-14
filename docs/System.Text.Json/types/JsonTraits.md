[仕様トップ](../../index.md) > [System.Text.Json](../index.md) > JsonTraits ｜ [この型のコード例一覧へ](../../../examples/System.Text.Json/types/JsonTraits.md)

# JsonTraits

JSON のシリアライズ・デシリアライズを担う中核トレイト [`JsonSerialize`](#jsonserialize)・[`JsonDeserialize`](#jsondeserialize)、およびオブジェクトプロパティ抽出ヘルパー関数群（[`extract_object_field`](#extract_object_field)・[`extract_object_field_with_options`](#extract_object_field_with_options)・[`extract_object_field_or_else`](#extract_object_field_or_else)）をまとめたページです。

* **名前空間：** `dotrs::System::Text::Json`（`dotrs::prelude::*` でも再公開）
* **対応する .NET 11 型：** `JsonConverter<T>` / `JsonSerializer` 内部シリアライズ基盤相当
* **必要な Cargo Feature：** `json`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **リフレクションに頼らないトレイトベース設計：** .NET の `System.Text.Json` は実行時リフレクションや `JsonConverter<T>` 登録を用いて任意の型を変換しますが、`dotrs` では Rust の型システムに合わせて `JsonSerialize` と `JsonDeserialize` の 2 つのトレイトに標準型実装および [`impl_json_struct!`](../JsonMacros.md#impl_json_struct) / [`impl_json_enum!`](../JsonMacros.md#impl_json_enum) を統合しています。
> * **`is_json_null` と `missing_field_value` による `Option<T>` 統合：** `JsonSerialize::is_json_null` により [`JsonOptions::ignore_null_fields`](./JsonOptions.md#with_ignore_null_fields) 有効時のオブジェクトフィールド除外を制御でき、`JsonDeserialize::missing_field_value` により入力 JSON にキーが存在しない場合でも `Option<T>` を `Some(None)` として扱えます。
> * **`JsonOptions` の再帰的伝播：** コンテナ型（`Box<T>`, `Arc<T>`, `Option<T>`, `Vec<T>`, `VecDeque<T>`, `HashSet<T>`, `BTreeSet<T>`, `Dictionary<String, V>`, `BTreeMap<String, V>`, `OrderedDictionary<String, V>`, 2〜4 要素タプル）は `from_json_value_with_options` をオーバーライドしており、[`property_name_case_insensitive`](./JsonOptions.md#with_property_name_case_insensitive) などのオプションがネストした子要素まで確実に伝播します。
> * **豊富な標準ライブラリ型の標準対応：** `Guid`・`Version`・`SemVer`・`TimeSpan`・日時 4 型・`Path`/`PathBuf`・`OrderedDictionary`・2〜4 要素タプルまで標準でシリアライズ／デシリアライズ可能です。

## JsonSerialize

```rust
pub trait JsonSerialize {
    fn serialize_json(&self, writer: &mut JsonWriter) -> JsonResult<()>;

    fn is_json_null(&self) -> bool {
        false
    }

    fn to_json_value(&self) -> JsonResult<JsonValue> {
        let s = JsonSerializer::serialize(self)?;
        JsonValue::parse(&s)
    }
}
```

型を [`JsonWriter`](../JsonWriter.md) 経由で JSON テキストへ書き出すためのトレイトです。

* **必須メソッド：** `serialize_json`
* **デフォルト実装メソッド：** `is_json_null`, `to_json_value`

## JsonDeserialize

```rust
pub trait JsonDeserialize: Sized {
    fn from_json_value(value: &JsonValue) -> JsonResult<Self>;

    fn from_json_value_with_options(value: &JsonValue, _options: &JsonOptions) -> JsonResult<Self> {
        Self::from_json_value(value)
    }

    fn missing_field_value() -> Option<Self> {
        None
    }
}
```

解析済みの [`JsonValue`](../JsonValue.md) から対象型 `Self` を復元するためのトレイトです。

* **必須メソッド：** `from_json_value`
* **デフォルト実装メソッド：** `from_json_value_with_options`, `missing_field_value`

## メソッド・関数一覧

| 要素 | 所属 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `jsonserialize_serialize_json` | `JsonSerialize` | `JsonResult<()>` | `JsonWriter` へ JSON 表現を書き出します（必須メソッド） | [例](../../../examples/System.Text.Json/types/JsonTraits.md#jsonserialize_serialize_json) |
| `jsonserialize_is_json_null` | `JsonSerialize` | `bool` | `ignore_null_fields` 有効時に出力から除外すべき `null` 値かを返します | [例](../../../examples/System.Text.Json/types/JsonTraits.md#jsonserialize_is_json_null) |
| `jsonserialize_to_json_value` | `JsonSerialize` | `JsonResult<JsonValue>` | 自身を `JsonValue` ツリーへ変換します | [例](../../../examples/System.Text.Json/types/JsonTraits.md#jsonserialize_to_json_value) |
| `jsondeserialize_from_json_value` | `JsonDeserialize` | `JsonResult<Self>` | 既定オプションで `JsonValue` から自身を復元します（必須メソッド） | [例](../../../examples/System.Text.Json/types/JsonTraits.md#jsondeserialize_from_json_value) |
| `jsondeserialize_from_json_value_with_options` | `JsonDeserialize` | `JsonResult<Self>` | `JsonOptions` を考慮して `JsonValue` から自身を復元します | [例](../../../examples/System.Text.Json/types/JsonTraits.md#jsondeserialize_from_json_value_with_options) |
| `jsondeserialize_missing_field_value` | `JsonDeserialize` | `Option<Self>` | JSON オブジェクトにキーが存在しない場合の既定値を返します | [例](../../../examples/System.Text.Json/types/JsonTraits.md#jsondeserialize_missing_field_value) |
| `extract_object_field` | モジュール関数 | `JsonResult<T>` | 既定オプションで `JsonObject` から指定フィールドを取得・変換します | [例](../../../examples/System.Text.Json/types/JsonTraits.md#extract_object_field) |
| `extract_object_field_with_options` | モジュール関数 | `JsonResult<T>` | `JsonOptions` を考慮して `JsonObject` から指定フィールドを取得・変換します | [例](../../../examples/System.Text.Json/types/JsonTraits.md#extract_object_field_with_options) |
| `extract_object_field_or_else` | モジュール関数 | `JsonResult<T>` | キー不在時に `default_fn` を用いてフィールドを取得・変換します | [例](../../../examples/System.Text.Json/types/JsonTraits.md#extract_object_field_or_else) |

## 標準実装型一覧

`dotrs` 自体が標準で `JsonSerialize` / `JsonDeserialize` / `From<T> for JsonValue` を提供している型の一覧です。

| 型 | `JsonSerialize` | `JsonDeserialize` | `From<T> for JsonValue` | 変換仕様・備考 |
| :--- | :---: | :---: | :---: | :--- |
| `&T`（`T: JsonSerialize + ?Sized`） | 対応 | 非対応 | 非対応 | `serialize_json` / `is_json_null` を参照先へ委譲 |
| `Box<T>` / `Arc<T>` | 対応 | 対応 | 非対応 | 参照先・内包型へ委譲（`options` を伝播） |
| `JsonValue` | 対応 | 対応 | 自身 | `is_json_null` は `self.is_null()`、`to_json_value` はクローン返却 |
| `JsonObject` | 対応 | 対応 | 対応 | 挿入順序を維持してオブジェクト読み書き |
| `JsonNumber` | 対応 | 対応 | 対応 | `u64` / `i64` / 有限 `f64` を損失なく読み書き |
| `bool` | 対応 | 対応 | 対応 | `true` / `false` |
| `i8`, `i16`, `i32`, `i64`, `isize` | 対応 | 対応 | 整数各種 | 復元時は `as_i64` + `try_from` で範囲検査（範囲外は `InvalidValue`） |
| `u8`, `u16`, `u32`, `u64`, `usize` | 対応 | 対応 | 整数各種 | 復元時は `as_u64` + `try_from` で範囲検査（範囲外は `InvalidValue`） |
| `f32` | 対応 | 対応 | 対応 | 復元時は `as_f64` から `f32` へ変換し非有限（オーバーフロー）を `InvalidValue` で拒否 |
| `f64` | 対応 | 対応 | 対応 | 書き出し時は非有限数を `NonFiniteNumber` で拒否 |
| `str` | 対応 | 非対応 | `&str` で対応 | 文字列リテラルとして出力 |
| `String` | 対応 | 対応 | 対応 | UTF-8 文字列として読み書き |
| `char` | 対応 | 対応 | 非対応 | 1 文字の JSON 文字列として読み書き（空または 2 文字以上は `InvalidValue`） |
| `Guid` | 対応 | 対応 | 非対応 | 小文字ハイフン区切り 36 文字の文字列として読み書き（`Guid::try_parse`） |
| `UtcDateTime` | 対応 | 対応 | 非対応 | ISO 8601 UTC 文字列（`to_iso8601` / `parse_iso8601`） |
| `DateOnly` | 対応 | 対応 | 対応 | ISO 8601 日付文字列（`to_iso8601` / `try_parse`） |
| `TimeOnly` | 対応 | 対応 | 対応 | ISO 8601 時刻文字列（`to_iso8601` / `try_parse`） |
| `JstDateTime` | 対応 | 対応 | 対応 | ISO 8601 JST 文字列（復元時は `parse_iso8601` または `parse_local_jst` を受理） |
| `OffsetDateTime` | 対応 | 対応 | 対応 | ISO 8601 オフセット付き日時文字列（`to_iso8601` / `parse_iso8601`） |
| `TimeSpan` | 対応 | 対応 | 対応 | `Display` 形式文字列（`TimeSpan::try_parse`） |
| `Version` | 対応 | 対応 | 対応 | `Display` 形式文字列（`Version::try_parse`） |
| `SemVer` | 対応 | 対応 | 対応 | `Display` 形式文字列（`SemVer::try_parse`） |
| `Path<'_>` | 対応 | 非対応 | 対応 | パス文字列として出力 |
| `PathBuf` | 対応 | 対応 | 対応 | パス文字列として読み書き |
| `Option<T>` | 対応 | 対応 | 非対応 | `None` は `null`、`is_json_null` は `None` で `true`・`Some(v)` で委譲、`missing_field_value` は `Some(None)` |
| `[T]` / `[T; N]` | 対応 | 非対応 | 非対応 | JSON 配列として出力 |
| `Vec<T>` / `VecDeque<T>` | 対応 | 対応 | `Vec<T>` で対応 | JSON 配列として読み書き（`options` を各要素へ伝播） |
| `HashSet<T>` / `BTreeSet<T>` | 対応 | 対応 | 非対応 | JSON 配列として読み書き（`options` を各要素へ伝播） |
| `Dictionary<String, V>` / `BTreeMap<String, V>` | 対応 | 対応 | 非対応 | JSON オブジェクトとして読み書き（`options` を各値へ伝播） |
| `OrderedDictionary<String, V>` | 対応 | 対応 | 対応 | 挿入順序を保持する JSON オブジェクトとして読み書き（`options` を各値へ伝播） |
| `(A, B)`, `(A, B, C)`, `(A, B, C, D)` | 対応 | 対応 | 対応 | 固定長 2〜4 要素 JSON 配列として読み書き（要素数不一致は `InvalidValue`、`options` 伝播） |

## メソッド・関数詳細

### jsonserialize_serialize_json
[コード例を見る](../../../examples/System.Text.Json/types/JsonTraits.md#jsonserialize_serialize_json)

```rust
fn serialize_json(&self, writer: &mut JsonWriter) -> JsonResult<()>
```

`self` の JSON 表現を [`JsonWriter`](../JsonWriter.md) へ直接書き込みます。オブジェクトや配列を出力する場合は `begin_object` / `write_object_field` / `end_object` または `begin_array` / `write_array_element` / `end_array` を対にして呼び出します。

* **引数：**
  * `writer: &mut JsonWriter` — 出力先の JSON ライター
* **戻り値：** 書き込み成功時は `Ok(())`
* **エラー条件：**
  * 非有限浮動小数点数や子要素の変換エラーが発生した場合、その [`JsonError`](./JsonError.md) を返します。

### jsonserialize_is_json_null
[コード例を見る](../../../examples/System.Text.Json/types/JsonTraits.md#jsonserialize_is_json_null)

```rust
fn is_json_null(&self) -> bool
```

[`JsonOptions::ignore_null_fields`](./JsonOptions.md#with_ignore_null_fields) が有効なとき、[`JsonWriter::write_object_field`](../JsonWriter.md#write_object_field) がこのフィールドを出力から除外すべき `null` 値であるかを判定します。既定実装は `false` を返し、`JsonValue`（`Null` の場合）・`Option<T>`（`None` の場合、または `Some(v)` の `v.is_json_null()`）・`&T` / `Box<T>` / `Arc<T>`（参照先へ委譲）でオーバーライドされています。

* **引数：** なし
* **戻り値：** `null` として扱うべき値であれば `true`、それ以外は `false`

### jsonserialize_to_json_value
[コード例を見る](../../../examples/System.Text.Json/types/JsonTraits.md#jsonserialize_to_json_value)

```rust
fn to_json_value(&self) -> JsonResult<JsonValue>
```

`self` を [`JsonValue`](../JsonValue.md) ツリーへ変換します。既定実装では `JsonSerializer::serialize(self)` で JSON 文字列へ変換したうえで `JsonValue::parse` で再解析します（`JsonValue` 自身ではクローンを返す最適化実装になっています）。

* **引数：** なし
* **戻り値：** 変換結果の `Ok(JsonValue)`
* **エラー条件：**
  * シリアライズ時に非有限数などのエラーが発生した場合、`Err(JsonError)` を返します。

### jsondeserialize_from_json_value
[コード例を見る](../../../examples/System.Text.Json/types/JsonTraits.md#jsondeserialize_from_json_value)

```rust
fn from_json_value(value: &JsonValue) -> JsonResult<Self>
```

既定の [`JsonOptions`](./JsonOptions.md) のもとで、解析済みの [`JsonValue`](../JsonValue.md) から `Self` を構築します。

* **引数：**
  * `value: &JsonValue` — 変換元の JSON 値
* **戻り値：** 復元された `Ok(Self)`
* **エラー条件：**
  * JSON の型が期待と異なる場合は `JsonErrorKind::TypeMismatch`、必須プロパティ欠落時は `MissingField`、値形式・範囲不正時は `InvalidValue` を返します。

### jsondeserialize_from_json_value_with_options
[コード例を見る](../../../examples/System.Text.Json/types/JsonTraits.md#jsondeserialize_from_json_value_with_options)

```rust
fn from_json_value_with_options(value: &JsonValue, _options: &JsonOptions) -> JsonResult<Self>
```

[`JsonOptions`](./JsonOptions.md) を参照しながら [`JsonValue`](../JsonValue.md) から `Self` を復元します。既定実装は `Self::from_json_value(value)` へフォールバックし、コンテナ型や [`impl_json_struct!`](../JsonMacros.md#impl_json_struct) / [`impl_json_enum!`](../JsonMacros.md#impl_json_enum) 生成実装では `options` を参照および子要素へ伝播します。

* **引数：**
  * `value: &JsonValue` — 変換元の JSON 値
  * `options: &JsonOptions` — 大文字・小文字無視などのデシリアライズ設定
* **戻り値：** 復元された `Ok(Self)`
* **エラー条件：**
  * `from_json_value` と同様の型不一致・欠落・値不正時に `Err(JsonError)` を返します。

### jsondeserialize_missing_field_value
[コード例を見る](../../../examples/System.Text.Json/types/JsonTraits.md#jsondeserialize_missing_field_value)

```rust
fn missing_field_value() -> Option<Self>
```

[`extract_object_field`](#extract_object_field) や [`extract_object_field_with_options`](#extract_object_field_with_options) で対象のキーが JSON オブジェクト内に存在しなかった場合に採用できる既定値を返します。既定実装は `None`（キーが存在しない場合は必須エラーにする）を返し、`Option<T>` では `Some(None)` を返すため、入力 JSON に任意項目が存在しない場合でもエラーになりません。

* **引数：** なし
* **戻り値：** キー不在時に代替値を使用する場合は `Some(Self)`、必須キーとしてエラーにする場合は `None`

### extract_object_field
[コード例を見る](../../../examples/System.Text.Json/types/JsonTraits.md#extract_object_field)

```rust
pub fn extract_object_field<T: JsonDeserialize>(
    obj: &JsonObject,
    field: &'static str,
) -> JsonResult<T>
```

既定設定（`JsonOptions::new()`）で [`JsonObject`](../JsonObject.md) から `field` キーを検索し、値が見つかれば `T::from_json_value_with_options` で変換して返します。キーが存在しない場合は `T::missing_field_value()` を試し、それも `None` であれば `JsonError::missing_field(field)` を返します。

* **引数：**
  * `obj: &JsonObject` — 検索対象の JSON オブジェクト
  * `field: &'static str` — 取得するプロパティ名
* **戻り値：** 変換された `Ok(T)`
* **エラー条件：**
  * キーが存在せず `T::missing_field_value()` が `None` の場合、[`JsonErrorKind::MissingField`](./JsonError.md) を返します。
  * 値の変換に失敗した場合、対応する `JsonError` を返します。

### extract_object_field_with_options
[コード例を見る](../../../examples/System.Text.Json/types/JsonTraits.md#extract_object_field_with_options)

```rust
pub fn extract_object_field_with_options<T: JsonDeserialize>(
    obj: &JsonObject,
    field: &'static str,
    options: &JsonOptions,
) -> JsonResult<T>
```

[`JsonOptions`](./JsonOptions.md) を考慮して [`JsonObject`](../JsonObject.md) から `field` キーを検索し、型 `T` へ変換します。`options.property_name_case_insensitive` が `true` の場合は、まず完全一致（`obj.get(field)`）を試し、見つからなければ ASCII 大文字・小文字を区別しない検索（`obj.get_ignore_case(field)`）にフォールバックします。

* **引数：**
  * `obj: &JsonObject` — 検索対象の JSON オブジェクト
  * `field: &'static str` — 取得するプロパティ名
  * `options: &JsonOptions` — キー名照合および子要素変換に用いるオプション
* **戻り値：** 変換された `Ok(T)`
* **エラー条件：**
  * キーが存在せず `T::missing_field_value()` が `None` の場合、`JsonErrorKind::MissingField` を返します。
  * 値の変換に失敗した場合、対応する `JsonError` を返します。

### extract_object_field_or_else
[コード例を見る](../../../examples/System.Text.Json/types/JsonTraits.md#extract_object_field_or_else)

```rust
pub fn extract_object_field_or_else<T: JsonDeserialize, F: FnOnce() -> T>(
    obj: &JsonObject,
    field: &'static str,
    options: &JsonOptions,
    default_fn: F,
) -> JsonResult<T>
```

[`JsonOptions`](./JsonOptions.md) を考慮して [`JsonObject`](../JsonObject.md) から `field` キーを検索し、見つかった場合は `T::from_json_value_with_options` で変換して返します。キーが存在しない場合は `missing_field_value()` や `MissingField` エラーではなく、`default_fn()` を遅延評価した値を `Ok(...)` として返します（[`impl_json_struct!`](../JsonMacros.md#impl_json_struct) の `= default_expr` 指定時にも内部使用されます）。

* **引数：**
  * `obj: &JsonObject` — 検索対象の JSON オブジェクト
  * `field: &'static str` — 取得するプロパティ名
  * `options: &JsonOptions` — キー名照合および子要素変換に用いるオプション
  * `default_fn: F` — キー不在時に既定値を生成するクロージャ
* **戻り値：** 変換された値または `default_fn()` の結果 `Ok(T)`
* **エラー条件：**
  * キーは存在するが値が型 `T` へ変換できない場合（例: `u32` 期待に対して `null` や文字列が入っている場合）は `default_fn` を呼ばずに `Err(JsonError)` を返します。
