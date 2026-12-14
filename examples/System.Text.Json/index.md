[サンプル集トップ](../index.md) > System.Text.Json ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Json/index.md)

# System.Text.Json コード例一覧

`dotrs::System::Text::Json` 名前空間の主役型・マクロ機能に対応するコンパイル可能なコード例ページ一覧です（要 `feature = "json"`、デフォルトで有効）。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `JsonSerializer` | [JsonSerializer](./JsonSerializer.md) | [仕様](../../docs/System.Text.Json/JsonSerializer.md) | 文字列/バイト列/同期・非同期ストリーム往復、オプション指定、NDJSON `write_line`、フィールド抽出ヘルパー |
| `JsonValue` | [JsonValue](./JsonValue.md) | [仕様](../../docs/System.Text.Json/JsonValue.md) | RFC 8259 / JSONC 解析、型判定・抽出、安全な `Index` 参照、RFC 6901 JSON Pointer、RFC 7396 Merge Patch |
| `JsonObject` | [JsonObject](./JsonObject.md) | [仕様](../../docs/System.Text.Json/JsonObject.md) | 挿入順序保持の追加・上書き・削除、大文字小文字を区別しない検索、イテレーション |
| `JsonWriter` | [JsonWriter](./JsonWriter.md) | [仕様](../../docs/System.Text.Json/JsonWriter.md) | 中間 DOM を使わない配列・オブジェクト・プリミティブの直接書き出し |
| `JsonLinesReader` | [JsonLinesReader](./JsonLinesReader.md) | [仕様](../../docs/System.Text.Json/JsonLinesReader.md) | 同期/非同期の NDJSON 逐次読み取り、行番号追跡、型付きデシリアライズ |
| `JsonMacros` | [JsonMacros](./JsonMacros.md) | [仕様](../../docs/System.Text.Json/JsonMacros.md) | `json!`、`impl_json_struct!`、`impl_json_enum!` による宣言的 JSON 構築と型マッピング |
