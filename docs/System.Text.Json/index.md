[仕様トップ](../index.md) > System.Text.Json ｜ [この名前空間のコード例一覧へ](../../examples/System.Text.Json/index.md)

# System.Text.Json

`dotrs::System::Text::Json` は、RFC 8259 準拠の厳格な JSON 解析・シリアライズ・ストリーム入出力・NDJSON（JSON Lines）処理を提供する名前空間です。.NET の `System.Text.Json` 名前空間に対応し、外部クレート依存ゼロの `#![no_std]` 環境で、`Result` ベースの Panic-Free エラーハンドリングと 64 ビット整数精度を損なわない数値表現を提供します。

* **必要な Cargo Feature：** `json`（デフォルト feature に含まれます）
  * `dotrs` を `default-features = false` で利用する場合は、`Cargo.toml` で `features = ["json"]` を有効にしてください。
* **prelude 再公開：** `json` feature 有効時、`use dotrs::prelude::*;` により `System::Text::Json` 配下の全公開型・関数・マクロ（`json!`, `impl_json_struct!`, `impl_json_enum!`）がインポートされます。

## 収録型一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [JsonSerializer](./JsonSerializer.md) | `dotrs::System::Text::Json::JsonSerializer` | `System.Text.Json.JsonSerializer` | `json` | 文字列・バイト列・同期/非同期ストリーム・NDJSON 1 行単位のシリアライズ/デシリアライズ統括型 |
| [JsonValue](./JsonValue.md) | `dotrs::System::Text::Json::JsonValue` | `System.Text.Json.JsonElement` / `JsonNode` / `JsonDocument` | `json` | 動的 JSON 値を表す判別共用体。RFC 8259 解析、RFC 6901 JSON Pointer、RFC 7396 Merge Patch に対応 |
| [JsonObject](./JsonObject.md) | `dotrs::System::Text::Json::JsonObject` | `System.Text.Json.Nodes.JsonObject` | `json` | 挿入順序を保持する JSON オブジェクト（キー/値の可変マップ） |
| [JsonWriter](./JsonWriter.md) | `dotrs::System::Text::Json::JsonWriter` | `System.Text.Json.Utf8JsonWriter` | `json` | 中間 DOM を経由せず UTF-8 JSON テキストを直接構築するストリーミングライター |
| [JsonLinesReader](./JsonLinesReader.md) | `dotrs::System::Text::Json::JsonLinesReader<R>` | なし（dotrs 独自拡張） | `json` | BOM 除去・空行スキップ・行番号付きエラー報告を備えた同期/非同期 NDJSON リーダー |
| [JsonMacros](./JsonMacros.md) | `dotrs::System::Text::Json::{json!, impl_json_struct!, impl_json_enum!}` | なし（ソースジェネレータ代替マクロ群） | `json` | リテラル構文による `JsonValue` 構築、構造体・列挙型へのシリアライズ自動実装マクロ |
