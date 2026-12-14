[仕様トップ](../index.md) > [System.Text.Json](./index.md) > JsonMacros ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Json/JsonMacros.md)

# JsonMacros

`json!`・`impl_json_struct!`・`impl_json_enum!` の 3 つの宣言的マクロ（`macro_rules!`）をまとめたページです。手続的マクロ（`proc-macro`）を一切使わずに高速なコンパイル時間を維持したまま、JSON リテラルからの [`JsonValue`](./JsonValue.md) 構築、構造体と JSON オブジェクトの双方向変換、およびユニット列挙型と JSON 文字列の双方向変換を実現します。

* **名前空間：** `dotrs::System::Text::Json`（`dotrs::*` ルートおよび `dotrs::prelude::*` でも再公開）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張：コンパイル時宣言的マクロ群）
* **必要な Cargo Feature：** `json`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **リフレクションおよび `proc-macro` 不要の静的シリアライズ生成：** .NET の `System.Text.Json` は実行時リフレクションまたは Source Generator と `[JsonPropertyName]` 等の属性を組み合わせて型をバインドしますが、`dotrs` では外部クレート依存ゼロ・高速ビルドを維持するため、`impl_json_struct!` と `impl_json_enum!` の宣言的マクロで [`JsonSerialize`](./types/JsonTraits.md) / [`JsonDeserialize`](./types/JsonTraits.md) 実装を直接展開します。
> * **3 通りのインポート経路：** これら 3 つのマクロは `dotrs::System::Text::Json::*` に加えて、クレートルート（`dotrs::json!`・`dotrs::impl_json_struct!`・`dotrs::impl_json_enum!`）および `dotrs::prelude::*` のいずれからでも利用できます。
> * **キー名リネーム・キー不在時既定値のインライン指定：** `impl_json_struct!` では `field => "wireName": Type = default_expr` の構文により、JSON 側のプロパティ名マッピングと、入力 JSON にキーが存在しない場合（キー不在時）の遅延評価される既定値を 1 行で記述できます。
> * **大文字・小文字無視および `null` フィールド除外の自動連動：** `impl_json_struct!` と `impl_json_enum!` が生成する実装は、[`JsonOptions`](./types/JsonOptions.md) の `property_name_case_insensitive` と `ignore_null_fields` を自動的に尊重します。

## マクロ一覧

| マクロ | 対応する .NET 11 API | 生成・返却される要素 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `json!` | `JsonObject` / `JsonArray` リテラル初期化相当 | `JsonValue` | JSON リテラル構文から `JsonValue` を構築します | [例](../../examples/System.Text.Json/JsonMacros.md#json) |
| `impl_json_struct!` | `JsonSerializer` 構造体バインディング相当 | `JsonSerialize`, `JsonDeserialize` 実装 | ユーザー定義構造体に JSON 双方向変換を実装します | [例](../../examples/System.Text.Json/JsonMacros.md#impl_json_struct) |
| `impl_json_enum!` | `JsonStringEnumConverter` 相当 | `JsonSerialize`, `JsonDeserialize`, `From<Enum> for JsonValue` 実装 | ユニット列挙型に JSON 文字列変換を実装します | [例](../../examples/System.Text.Json/JsonMacros.md#impl_json_enum) |

## マクロ詳細

### json
[コード例を見る](../../examples/System.Text.Json/JsonMacros.md#json)

```rust
#[macro_export]
macro_rules! json {
    (null) => { ... };
    ([]) => { ... };
    ([ $($tt:tt)+ ]) => { ... };
    ({}) => { ... };
    ({ $($tt:tt)+ }) => { ... };
    ($other:expr) => { ... };
}
```

JSON に近いリテラル記法から直接 [`JsonValue`](./JsonValue.md) を構築します。配列要素やオブジェクトの値には任意深度のネストした配列 `[ ... ]`・オブジェクト `{ ... }`・`null` リテラル・および `JsonValue::from(expr)` が可能な任意の Rust 式（数値、真偽値、文字列スライス、`String`、変数、`impl_json_enum!` を適用した列挙型など）を混在させられます。

* **構文パターン：**
  * `json!(null)` — `JsonValue::Null` を生成します。
  * `json!([])` / `json!([elem1, elem2, ...])` — `JsonValue::Array` を生成します（末尾カンマ許容）。
  * `json!({})` / `json!({ "key1": val1, "key2": val2, ... })` — 挿入順序を保持する `JsonValue::Object`（[`JsonObject`](./JsonObject.md)）を生成します（末尾カンマ許容）。キーには文字列リテラルのほか `Into<String>` を満たすトークンツリーを指定できます。
  * `json!(expr)` — `JsonValue::from(expr)` によりスカラー値や変換可能型を `JsonValue` へ変換します。
* **戻り値：** 構築された `JsonValue`
* **境界挙動：**
  * 配列・オブジェクトともに末尾カンマ（trailing comma）を記述してもコンパイルエラーになりません。
  * 内部で `$crate::__json_private::Vec` を参照するため、呼び出し側のスコープに `Vec` をインポートしていなくても動作します。

### impl_json_struct
[コード例を見る](../../examples/System.Text.Json/JsonMacros.md#impl_json_struct)

```rust
#[macro_export]
macro_rules! impl_json_struct {
    ($ty:ty { $( $field:ident $(=> $wire_name:literal)? : $fty:ty $(= $default:expr)? ),* $(,)? }) => { ... };
}
```

任意の構造体 `$ty` に対して [`JsonSerialize`](./types/JsonTraits.md) と [`JsonDeserialize`](./types/JsonTraits.md) を一括実装します。構造体のフィールド名と JSON 側のプロパティ名を切り離してマッピングしたり、入力 JSON にキーが含まれていない場合の既定値式を指定したりできます。

* **構文要素：**
  * `$ty:ty` — 実装対象の構造体型（例: `ServerConfig`）
  * `$field:ident` — Rust 構造体側のフィールド識別子
  * `=> $wire_name:literal`（任意） — JSON 側のプロパティ名文字列リテラル（`.NET` の `[JsonPropertyName("...")]` 相当）。指定しない場合は `stringify!($field)` がそのままキー名として使われます。
  * `: $fty:ty` — フィールドの Rust 型（`JsonSerialize` および `JsonDeserialize` 実装型）
  * `= $default:expr`（任意） — JSON オブジェクトに該当キーが存在しない場合に評価される既定値式。キーが不在のときにのみ遅延評価されます。
* **生成される実装の挙動：**
  * **`JsonSerialize::serialize_json`：** [`JsonWriter::begin_object`](./JsonWriter.md#begin_object) を呼び出し、定義順に [`JsonWriter::write_object_field`](./JsonWriter.md#write_object_field) で各フィールドを出力したあと `end_object` で閉じます。`JsonOptions::ignore_null_fields` が `true` の場合、`is_json_null()` が `true` のフィールド（`None` 等）は出力から除外されます。
  * **`JsonDeserialize::from_json_value_with_options`：**
    * 入力値がオブジェクトでない場合は [`JsonError::type_mismatch("object")`](./types/JsonError.md#jsonerror_type_mismatch) を返します。
    * `= $default` が指定されていないフィールドは [`extract_object_field_with_options`](./types/JsonTraits.md#extract_object_field_with_options) で取得します。キーが存在しない場合、`Option<T>` のように `missing_field_value()` が `Some(...)` を返す型であればその既定値（`None`）になり、必須フィールドであれば [`JsonError::missing_field`](./types/JsonError.md#jsonerror_missing_field) を返します。
    * `= $default` が指定されているフィールドは [`extract_object_field_or_else`](./types/JsonTraits.md#extract_object_field_or_else) で取得し、キー不在時にのみ `$default` を評価して設定します（キーが存在し `null` 等が入っていた場合は `$fty` としてのデシリアライズを試みます）。
    * `options.property_name_case_insensitive` が `true` の場合は ASCII 大文字・小文字を区別せずにキーを探索します。

### impl_json_enum
[コード例を見る](../../examples/System.Text.Json/JsonMacros.md#impl_json_enum)

```rust
#[macro_export]
macro_rules! impl_json_enum {
    ($ty:ty { $( $variant:ident $(=> $wire_name:literal)? ),+ $(,)? }) => { ... };
}
```

ペイロードを持たないユニット列挙型 `$ty`（1 つ以上のバリアントを持つ `enum`）に対して、[`JsonSerialize`](./types/JsonTraits.md)・[`JsonDeserialize`](./types/JsonTraits.md)・および `core::convert::From<$ty> for JsonValue` の 3 つのトレイトを一括実装します。

* **構文要素：**
  * `$ty:ty` — 実装対象のユニット列挙型（例: `JobStatus`）
  * `$variant:ident` — 列挙型のバリアント識別子
  * `=> $wire_name:literal`（任意） — JSON 文字列として読み書きする表現。指定しない場合は `stringify!($variant)`（バリアント名そのまま）が使用されます。
* **生成される実装の挙動：**
  * **`JsonSerialize::serialize_json`：** 各バリアントに対応する文字列を `writer.write_str(...)` で JSON 文字列として書き出します。
  * **`JsonDeserialize::from_json_value_with_options`：**
    * 入力値が JSON 文字列でない場合は [`JsonError::type_mismatch("enum string")`](./types/JsonError.md#jsonerror_type_mismatch) を返します。
    * まず各バリアントのワイヤ文字列との完全一致を検査し、一致しない場合かつ `options.property_name_case_insensitive` が `true` の場合に限り `eq_ignore_ascii_case` による大文字・小文字無視比較を行います。
    * いずれのバリアントにも一致しない場合は [`JsonError::invalid_value`](./types/JsonError.md#jsonerror_invalid_value) を返します。
  * **`From<$ty> for JsonValue`：** 列挙型値を `JsonValue::String` へ直接変換できるため、[`json!`](#json) マクロのオブジェクト値・配列要素へそのまま埋め込めます。
