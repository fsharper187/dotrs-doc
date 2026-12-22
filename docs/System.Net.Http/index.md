[仕様トップ](../index.md) > System.Net.Http ｜ [この名前空間のコード例一覧へ](../../examples/System.Net.Http/index.md)

# System.Net.Http

`dotrs::System::Net::Http` は、HTTP/1.1 ベースの同期・非同期 HTTP クライアント、リクエスト／レスポンスメッセージ、大文字小文字を区別しないヘッダーコレクション、各種リクエストボディ表現（インメモリ・ストリーミング・`multipart/form-data`）、および低レベル HTTP/1.1 ワイヤ I/O 関数群を提供する名前空間です。

* **必要な Cargo Feature：** `net`
  * HTTPS 通信（`https://`）や TLS 設定を利用する場合は `tls` Feature（`net` を含みます）を有効にしてください。
  * JSON 送受信ヘルパー（`from_json` / `get_json` / `post_json` 等）を利用する場合は `json` Feature を有効にしてください。
  * `compression` Feature を併用する場合は、[`HttpCompression`](../System.IO.Compression/HttpCompression.md)（`HttpClientBuilderCompressionExt` 等）で `gzip` / `deflate` / `zstd` の自動展開を一括登録できます。
* **prelude 再公開：** `net` Feature 有効時、`use dotrs::prelude::*;` により `ContentDecoder`, `HttpClient`, `HttpClientBuilder`, `HttpContent`, `HttpError`, `HttpHeaders`, `HttpMethod`, `HttpProxy`, `HttpRequestMessage`, `HttpResponseMessage`, `HttpResponseStream`, `HttpResult`, `HttpRetryPolicy`, `HttpStatusCode`, `HttpVersion`, `MultipartFormDataContent`, `StreamContent` がインポートされます。`Http1Options`, `BodyFraming`, `HttpRequestHead`, `HttpResponseHead`, `HeaderValues`, `ContentDecoderFactory`, および HTTP/1.1 ワイヤ I/O 関数群は `use dotrs::System::Net::Http::*;` 等でインポートしてください。

> [!NOTE]
> **補助型およびプロトコル補助データについて**
> ビルド設定（`HttpClientBuilder`）、ストリーミング応答（`HttpResponseStream`）、ストリーミング送信ボディ（`StreamContent`）、プロキシ設定（`HttpProxy`）、リトライポリシー（`HttpRetryPolicy`）、展開デコーダ（`ContentDecoder` / `ContentDecoderFactory`）、メソッド・ステータスコード・バージョン・エラー・ヘッダー値イテレータ・HTTP/1.1 フレーミング型（`HttpMethod`, `HttpStatusCode`, `HttpVersion`, `HttpError`, `HttpResult`, `HeaderValues`, `Http1Options`, `BodyFraming`, `HttpRequestHead`, `HttpResponseHead`）の詳細は、各主役ページ内のリンク先から参照できます。

## 主役型 / 機能一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [HttpClient](./HttpClient.md) | `dotrs::System::Net::Http::HttpClient` | `System.Net.Http.HttpClient` | `net`（HTTPS は `tls`、JSON は `json`） | Keep-Alive 接続プール・自動リダイレクト・プロキシ・リトライ・自動展開を備えた同期/非同期 HTTP クライアント |
| [HttpRequestMessage](./HttpRequestMessage.md) | `dotrs::System::Net::Http::HttpRequestMessage` | `System.Net.Http.HttpRequestMessage` | `net`（JSON は `json`） | メソッド・URI・HTTP バージョン・ヘッダー・インメモリ/ストリーム/マルチパートボディを保持するリクエストメッセージ |
| [HttpResponseMessage](./HttpResponseMessage.md) | `dotrs::System::Net::Http::HttpResponseMessage` | `System.Net.Http.HttpResponseMessage` | `net`（JSON は `json`） | ステータスコード・理由句・ヘッダー・一括受信済みボディを保持し、成功判定や JSON 解析を行うレスポンスメッセージ |
| [HttpHeaders](./HttpHeaders.md) | `dotrs::System::Net::Http::HttpHeaders` | `System.Net.Http.Headers.HttpHeaders` | `net` | 挿入順序と複数値を保持し、ASCII 大文字小文字非区別・CRLF 検証付きで操作する HTTP ヘッダーコレクション |
| [HttpContent](./HttpContent.md) | `dotrs::System::Net::Http::HttpContent` | `System.Net.Http.HttpContent` / `StringContent` / `ByteArrayContent` / `FormUrlEncodedContent` / `JsonContent` | `net`（JSON は `json`） | バイト列・UTF-8 文字列・フォーム URL エンコード・JSON を統一的に扱うインメモリボディ値型 |
| [MultipartFormDataContent](./MultipartFormDataContent.md) | `dotrs::System::Net::Http::MultipartFormDataContent` | `System.Net.Http.MultipartFormDataContent` | `net` | テキスト・バイナリ・`StreamContent` 混在の `multipart/form-data` ボディを安全に構築するコンテナ |
| [Http1WireIo](./Http1WireIo.md) | `dotrs::System::Net::Http::{read_request_head*, read_response*, write_request*, write_response_head*}` | なし（dotrs 独自拡張） | `net` | 任意の `Read`/`Write`/`AsyncRead`/`AsyncWrite` 上で HTTP/1.1 リクエスト・レスポンスを送受信する低レベル関数群 |
