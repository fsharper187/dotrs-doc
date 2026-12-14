[仕様トップ](../../index.md) > [System.Text.Json](../index.md) > JsonValueKind ｜ [この型のコード例一覧へ](../../../examples/System.Text.Json/types/JsonValueKind.md)

# JsonValueKind

[`JsonValue`](../JsonValue.md) が保持している JSON データの種別を表す列挙型です。[`JsonValue::kind`](../JsonValue.md#kind) の戻り値として取得します。

* **名前空間：** `dotrs::System::Text::Json`（`dotrs::prelude::JsonValueKind` でも再公開）
* **対応する .NET 11 型：** `System.Text.Json.JsonValueKind`
* **必要な Cargo Feature：** `json`（デフォルト有効）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`True` / `False` を `Bool` へ統合：** .NET 11 の `JsonValueKind` では真偽値が `True` と `False` の 2 バリアントに分かれていますが、`dotrs` では Rust の `bool` 型と自然に対応づけるため単一の `Bool` バリアントに統合しています（真偽値の判定は [`JsonValue::as_bool`](../JsonValue.md#as_bool) で行います）。
> * **`Undefined` バリアントの廃止：** `dotrs` では [`JsonValue`](../JsonValue.md) が常に 6 種の有効な JSON 値のいずれかを保持し、存在しないプロパティへの安全な添字アクセス時も `&JsonValue::Null` へフォールバックするため、`Undefined` バリアントは存在しません。

## 定義

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum JsonValueKind {
    Null,
    Bool,
    Number,
    String,
    Array,
    Object,
}
```

## バリアント一覧

| バリアント | 対応する `JsonValue` バリアント | 対応する .NET 11 `JsonValueKind` | 説明 |
| :--- | :--- | :--- | :--- |
| `Null` | `JsonValue::Null` | `Null` | JSON `null` 値 |
| `Bool` | `JsonValue::Bool(bool)` | `True` / `False` | JSON 真偽値（`true` または `false`） |
| `Number` | `JsonValue::Number(JsonNumber)` | `Number` | JSON 数値（[`JsonNumber`](./JsonNumber.md)） |
| `String` | `JsonValue::String(String)` | `String` | JSON 文字列 |
| `Array` | `JsonValue::Array(Vec<JsonValue>)` | `Array` | JSON 配列 |
| `Object` | `JsonValue::Object(JsonObject)` | `Object` | JSON オブジェクト（[`JsonObject`](../JsonObject.md)） |

## トレイト実装

* `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`

## 関連 API

* [`JsonValue::kind`](../JsonValue.md#kind)
* [`JsonValue::is_null`](../JsonValue.md#is_null) / [`is_bool`](../JsonValue.md#is_bool) / [`is_number`](../JsonValue.md#is_number) / [`is_string`](../JsonValue.md#is_string) / [`is_array`](../JsonValue.md#is_array) / [`is_object`](../JsonValue.md#is_object)
