[サンプル集トップ](../index.md) > System.Net.Http ｜ [仕様リファレンスへ戻る](../../docs/System.Net.Http/index.md)

# System.Net.Http コード例一覧

`dotrs::System::Net::Http` 名前空間の主役機能および補助型に対応するコンパイル可能な Panic-Free コード例ページ一覧です（要 `feature = "net"`、HTTPS は `tls`、JSON 連携は `json`）。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `HttpClient` | [HttpClient](./HttpClient.md) | [仕様](../../docs/System.Net.Http/HttpClient.md) | 同期 / 非同期 / キャンセル対応送受信、Keep-Alive プール制御、ストリーミング受信、JSON ヘルパー |
| `HttpRequestMessage` | [HttpRequestMessage](./HttpRequestMessage.md) | [仕様](../../docs/System.Net.Http/HttpRequestMessage.md) | メソッド別構築、Basic/Bearer 認証、インメモリ/ストリーム/マルチパート/JSON ボディ設定 |
| `HttpResponseMessage` | [HttpResponseMessage](./HttpResponseMessage.md) | [仕様](../../docs/System.Net.Http/HttpResponseMessage.md) | ステータス確認（`ensure_success_status_code`）、ヘッダー・バイト列・UTF-8 文字列・JSON 読み取り |
| `HttpHeaders` | [HttpHeaders](./HttpHeaders.md) | [仕様](../../docs/System.Net.Http/HttpHeaders.md) | 複数値追加（`try_add`）・上書き（`set`）、`Content-Length`/`chunked`/`Keep-Alive` 判定、認証ヘッダー生成 |
| `HttpContent` | [HttpContent](./HttpContent.md) | [仕様](../../docs/System.Net.Http/HttpContent.md) | `bytes`/`text`/`json`/`form_url_encoded` 生成、UTF-8 変換、フォーム解析・JSON シリアライズ/デシリアライズ |
| `MultipartFormDataContent` | [MultipartFormDataContent](./MultipartFormDataContent.md) | [仕様](../../docs/System.Net.Http/MultipartFormDataContent.md) | CSPRNG バウンダリ生成、テキスト・ファイル・`StreamContent` 追加、`HttpContent`/`StreamContent` 変換 |
| `Http1WireIo` | [Http1WireIo](./Http1WireIo.md) | [仕様](../../docs/System.Net.Http/Http1WireIo.md) | 任意ストリーム上での HTTP/1.1 リクエスト・レスポンスヘッダおよびボディの同期/非同期送受信 |

## 補助型のコード例

* [`HttpClientBuilder`](./types/HttpClientBuilder.md) — ベースアドレス・既定ヘッダー・タイムアウト・接続プール・TLS・自動展開・プロキシ・リトライの構築
* [`HttpResponseStream`](./types/HttpResponseStream.md) — ヘッダ先行取得、同期/非同期/キャンセル対応ストリーム読み取りと自動プール返却
