[仕様トップ](../index.md) > [System.Net.Http](./index.md) > HttpClient ｜ [このクラスのコード例一覧へ](../../examples/System.Net.Http/HttpClient.md)

# HttpClient

HTTP/1.1 Keep-Alive 接続プール・自動リダイレクト追跡・プロキシ中継（平文 HTTP 絶対形式および HTTPS `CONNECT` トンネリング）・最小リトライポリシー・`Content-Encoding` 自動展開・キャンセルトークン中断を備えた、同期／非同期両対応の HTTP クライアントです。

* **名前空間：** `dotrs::System::Net::Http`（`dotrs::prelude::HttpClient` でも再公開）
* **対応する .NET 11 型：** `System.Net.Http.HttpClient`
* **必要な Cargo Feature：** `net`（`https://` 通信は `tls`、JSON メソッド群は `json` Feature が必要。`compression` 併用時は [`System::IO::Compression`](../System.IO.Compression/HttpCompression.md) の標準デコーダを一括登録できます）

```rust
#[derive(Clone)]
pub struct HttpClient { /* 内部状態は Arc<ClientInner> で共有 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **インスタンスごとの独立プールと軽量 `Clone`：** `HttpClient::new()` または [`HttpClientBuilder::build`](./types/HttpClientBuilder.md#build) ごとに独立した接続プールを 1 つ保持します。`.clone()` は同一設定・同一接続プールへの `Arc` 参照を共有し、すべてのクローンがスコープを抜けた時点でプール内のソケットが自動解放されます。
> * **事後変更不可・ビルダー構築：** `BaseAddress`・`DefaultRequestHeaders`・`Timeout` 等を生成後に書き換える代わりに、[`HttpClient::builder()`](#builder)（[`HttpClientBuilder`](./types/HttpClientBuilder.md)）で不変設定を構築します。
> * **同期・非同期・キャンセラブル・ストリーミングの明示分離：** 同期メソッド（`get`, `send` 等）、非同期メソッド（`get_async`, `send_async` 等）、`CancellationToken` 対応版（`*_with_token_async`）、およびヘッダ受信直後にボディを逐次読み取るストリーミング版（`send_streaming*`, `get_stream*`）を明確に提供します。
> * **リダイレクト時の認証情報保護とボディ再送制御：** 異なるオリジン（スキーム・ホスト・ポートのいずれかが異なる場合）へのリダイレクト時には `Authorization`・`Cookie`・`Proxy-Authorization` を自動除去します。`303`（`GET`/`HEAD` 以外）や `POST` に対する `301`/`302` は `GET` へ変換してボディと関連ヘッダーを破棄し、`307`/`308` 等のボディ維持リダイレクトで再送不可の [`StreamContent`](./types/StreamContent.md) が設定されている場合は [`HttpError::InvalidProtocol`](./types/HttpError.md) を返します。
> * **非 2xx ステータス時の挙動の違い：** `get` / `post` / `put` / `patch` / `delete` / `head` / `*_as_json*` / `send*` / `send_streaming*` は 4xx・5xx 応答でも `Ok(HttpResponseMessage)`（または `Ok(HttpResponseStream)`）を返します。一方、`get_bytes*` / `get_string*` / `get_json*` / `post_json*` / `put_json*` / `patch_json*` / `get_stream*` は内部で `ensure_success_status_code()` を呼び出し、非 2xx 時に [`HttpError::StatusCode`](./types/HttpError.md) を返します。

---

## 実装トレイト一覧

| トレイト | 挙動・仕様 |
| :--- | :--- |
| `Clone` | 設定と接続プールを共有するハンドルを `Arc::clone` で軽量複製します |
| `Default` | [`HttpClient::new()`](#new) と同じ標準設定のクライアントを生成します |
| `Debug` | `base_address`・`timeout`・`keep_alive`・`auto_decompress`・現在のアイドル接続数を出力します |

---

## メソッド一覧

### 生成・設定参照・プール管理・URI 解決

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new HttpClient()` | `Self` | 標準の安全な設定で `HttpClient` を生成します | [例](../../examples/System.Net.Http/HttpClient.md#new) |
| `builder` | `new SocketsHttpHandler()` 相当 | [`HttpClientBuilder`](./types/HttpClientBuilder.md) | 詳細設定用ビルダーを返します（`const fn`） | [例](../../examples/System.Net.Http/HttpClient.md#builder) |
| `base_address` | `BaseAddress` | `Option<&Uri>` | 設定されているベース [`Uri`](../System/Uri.md) を返します | [例](../../examples/System.Net.Http/HttpClient.md#base_address) |
| `default_request_headers` | `DefaultRequestHeaders` | [`&HttpHeaders`](./HttpHeaders.md) | 設定されている既定リクエストヘッダーを返します | [例](../../examples/System.Net.Http/HttpClient.md#default_request_headers) |
| `timeout` | `Timeout` | `Option<Duration>` | リクエスト全体のタイムアウト設定を返します | [例](../../examples/System.Net.Http/HttpClient.md#timeout) |
| `idle_connection_count` | 独自拡張 | `usize` | 期限切れを整理したうえでプール内の有効アイドル接続数を返します | [例](../../examples/System.Net.Http/HttpClient.md#idle_connection_count) |
| `clear_idle_connections` | 独自拡張 | `()` | プール内の全アイドル接続を即座に閉じて破棄します | [例](../../examples/System.Net.Http/HttpClient.md#clear_idle_connections) |
| `resolve_uri` | `BaseAddress` 解決相当 | [`HttpResult<Uri>`](./types/HttpError.md) | `base_address` を考慮して URI 文字列を絶対 [`Uri`](../System/Uri.md) へ解決します | [例](../../examples/System.Net.Http/HttpClient.md#resolve_uri) |
| `new_request` | 独自拡張 | [`HttpResult<HttpRequestMessage>`](./types/HttpError.md) | `base_address` 解決済みの [`HttpRequestMessage`](./HttpRequestMessage.md) を生成します | [例](../../examples/System.Net.Http/HttpClient.md#new_request) |

### 同期 API（一括受信・JSON ヘルパー）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `send` | `Send` | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | リクエストを同期送信しレスポンスを返します | [例](../../examples/System.Net.Http/HttpClient.md#send) |
| `get` | `Send(GET)` | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | GET リクエストを同期送信します | [例](../../examples/System.Net.Http/HttpClient.md#get) |
| `get_bytes` | `GetByteArrayAsync` 同期版 | [`HttpResult<Vec<u8>>`](./types/HttpError.md) | GET 後に 2xx を確認しバイト列を返します | [例](../../examples/System.Net.Http/HttpClient.md#get_bytes) |
| `get_string` | `GetStringAsync` 同期版 | [`HttpResult<String>`](./types/HttpError.md) | GET 後に 2xx を確認し UTF-8 文字列を返します | [例](../../examples/System.Net.Http/HttpClient.md#get_string) |
| `post` | `PostAsync` 同期版 | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | [`HttpContent`](./HttpContent.md) 付き POST を同期送信します | [例](../../examples/System.Net.Http/HttpClient.md#post) |
| `put` | `PutAsync` 同期版 | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | [`HttpContent`](./HttpContent.md) 付き PUT を同期送信します | [例](../../examples/System.Net.Http/HttpClient.md#put) |
| `patch` | `PatchAsync` 同期版 | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | [`HttpContent`](./HttpContent.md) 付き PATCH を同期送信します | [例](../../examples/System.Net.Http/HttpClient.md#patch) |
| `delete` | `DeleteAsync` 同期版 | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | DELETE リクエストを同期送信します | [例](../../examples/System.Net.Http/HttpClient.md#delete) |
| `head` | `Send(HEAD)` | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | HEAD リクエストを同期送信します | [例](../../examples/System.Net.Http/HttpClient.md#head) |
| `get_json` | `GetFromJsonAsync` 同期版（要 `json`） | [`HttpResult<T>`](./types/HttpError.md) | GET 後に 2xx を確認し JSON を型 `T` へ復元します | [例](../../examples/System.Net.Http/HttpClient.md#get_json) |
| `post_as_json` | `PostAsJsonAsync` 同期版（要 `json`） | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | 値を JSON として POST 送信しレスポンスを返します | [例](../../examples/System.Net.Http/HttpClient.md#post_as_json) |
| `post_json` | 独自拡張（要 `json`） | [`HttpResult<Res>`](./types/HttpError.md) | JSON POST 後に 2xx を確認し応答 JSON を `Res` へ復元します | [例](../../examples/System.Net.Http/HttpClient.md#post_json) |
| `put_as_json` | `PutAsJsonAsync` 同期版（要 `json`） | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | 値を JSON として PUT 送信しレスポンスを返します | [例](../../examples/System.Net.Http/HttpClient.md#put_as_json) |
| `put_json` | 独自拡張（要 `json`） | [`HttpResult<Res>`](./types/HttpError.md) | JSON PUT 後に 2xx を確認し応答 JSON を `Res` へ復元します | [例](../../examples/System.Net.Http/HttpClient.md#put_json) |
| `patch_as_json` | `PatchAsJsonAsync` 同期版（要 `json`） | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | 値を JSON として PATCH 送信しレスポンスを返します | [例](../../examples/System.Net.Http/HttpClient.md#patch_as_json) |
| `patch_json` | 独自拡張（要 `json`） | [`HttpResult<Res>`](./types/HttpError.md) | JSON PATCH 後に 2xx を確認し応答 JSON を `Res` へ復元します | [例](../../examples/System.Net.Http/HttpClient.md#patch_json) |

### 非同期 API ＆ キャンセラブル API（一括受信・JSON ヘルパー）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `send_async` | `SendAsync` | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | リクエストを非同期送信します | [例](../../examples/System.Net.Http/HttpClient.md#send_async) |
| `send_with_token_async` | `SendAsync(..., CancellationToken)` | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | キャンセル監視付きでリクエストを非同期送信します | [例](../../examples/System.Net.Http/HttpClient.md#send_with_token_async) |
| `get_async` | `GetAsync` | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | GET を非同期送信します | [例](../../examples/System.Net.Http/HttpClient.md#get_async) |
| `get_with_token_async` | `GetAsync(..., CancellationToken)` | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | キャンセル監視付きで GET を非同期送信します | [例](../../examples/System.Net.Http/HttpClient.md#get_with_token_async) |
| `get_bytes_async` | `GetByteArrayAsync` | [`HttpResult<Vec<u8>>`](./types/HttpError.md) | GET 後に 2xx を確認しバイト列を非同期取得します | [例](../../examples/System.Net.Http/HttpClient.md#get_bytes_async) |
| `get_bytes_with_token_async` | `GetByteArrayAsync(..., CancellationToken)` 相当 | [`HttpResult<Vec<u8>>`](./types/HttpError.md) | キャンセル監視付きでバイト列を非同期取得します | [例](../../examples/System.Net.Http/HttpClient.md#get_bytes_with_token_async) |
| `get_string_async` | `GetStringAsync` | [`HttpResult<String>`](./types/HttpError.md) | GET 後に 2xx を確認し UTF-8 文字列を非同期取得します | [例](../../examples/System.Net.Http/HttpClient.md#get_string_async) |
| `get_string_with_token_async` | `GetStringAsync(..., CancellationToken)` 相当 | [`HttpResult<String>`](./types/HttpError.md) | キャンセル監視付きで UTF-8 文字列を非同期取得します | [例](../../examples/System.Net.Http/HttpClient.md#get_string_with_token_async) |
| `post_async` | `PostAsync` | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | [`HttpContent`](./HttpContent.md) 付き POST を非同期送信します | [例](../../examples/System.Net.Http/HttpClient.md#post_async) |
| `post_with_token_async` | `PostAsync(..., CancellationToken)` | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | キャンセル監視付きで POST を非同期送信します | [例](../../examples/System.Net.Http/HttpClient.md#post_with_token_async) |
| `put_async` | `PutAsync` | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | [`HttpContent`](./HttpContent.md) 付き PUT を非同期送信します | [例](../../examples/System.Net.Http/HttpClient.md#put_async) |
| `patch_async` | `PatchAsync` | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | [`HttpContent`](./HttpContent.md) 付き PATCH を非同期送信します | [例](../../examples/System.Net.Http/HttpClient.md#patch_async) |
| `delete_async` | `DeleteAsync` | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | DELETE を非同期送信します | [例](../../examples/System.Net.Http/HttpClient.md#delete_async) |
| `head_async` | `SendAsync(HEAD)` | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | HEAD を非同期送信します | [例](../../examples/System.Net.Http/HttpClient.md#head_async) |
| `get_json_async` | `GetFromJsonAsync`（要 `json`） | [`HttpResult<T>`](./types/HttpError.md) | GET 後に 2xx を確認し JSON を型 `T` へ非同期復元します | [例](../../examples/System.Net.Http/HttpClient.md#get_json_async) |
| `post_as_json_async` | `PostAsJsonAsync`（要 `json`） | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | 値を JSON として非同期 POST 送信します | [例](../../examples/System.Net.Http/HttpClient.md#post_as_json_async) |
| `post_json_async` | 独自拡張（要 `json`） | [`HttpResult<Res>`](./types/HttpError.md) | JSON 非同期 POST 後に 2xx を確認し `Res` へ復元します | [例](../../examples/System.Net.Http/HttpClient.md#post_json_async) |
| `put_as_json_async` | `PutAsJsonAsync`（要 `json`） | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | 値を JSON として非同期 PUT 送信します | [例](../../examples/System.Net.Http/HttpClient.md#put_as_json_async) |
| `put_json_async` | 独自拡張（要 `json`） | [`HttpResult<Res>`](./types/HttpError.md) | JSON 非同期 PUT 後に 2xx を確認し `Res` へ復元します | [例](../../examples/System.Net.Http/HttpClient.md#put_json_async) |
| `patch_as_json_async` | `PatchAsJsonAsync`（要 `json`） | [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) | 値を JSON として非同期 PATCH 送信します | [例](../../examples/System.Net.Http/HttpClient.md#patch_as_json_async) |
| `patch_json_async` | 独自拡張（要 `json`） | [`HttpResult<Res>`](./types/HttpError.md) | JSON 非同期 PATCH 後に 2xx を確認し `Res` へ復元します | [例](../../examples/System.Net.Http/HttpClient.md#patch_json_async) |

### ストリーミング受信 API

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `send_streaming` | `Send(..., ResponseHeadersRead)` | [`HttpResult<HttpResponseStream>`](./types/HttpError.md) | ヘッダ受信直後の [`HttpResponseStream`](./types/HttpResponseStream.md) を同期返却します | [例](../../examples/System.Net.Http/HttpClient.md#send_streaming) |
| `send_streaming_async` | `SendAsync(..., ResponseHeadersRead)` | [`HttpResult<HttpResponseStream>`](./types/HttpError.md) | ヘッダ受信直後の [`HttpResponseStream`](./types/HttpResponseStream.md) を非同期返却します | [例](../../examples/System.Net.Http/HttpClient.md#send_streaming_async) |
| `send_streaming_with_token_async` | `SendAsync(..., ResponseHeadersRead, token)` | [`HttpResult<HttpResponseStream>`](./types/HttpError.md) | キャンセル監視付きで [`HttpResponseStream`](./types/HttpResponseStream.md) を非同期返却します | [例](../../examples/System.Net.Http/HttpClient.md#send_streaming_with_token_async) |
| `get_stream` | `GetStreamAsync` 同期版相当 | [`HttpResult<HttpResponseStream>`](./types/HttpError.md) | GET で 2xx 確認後に [`HttpResponseStream`](./types/HttpResponseStream.md) を同期返却します | [例](../../examples/System.Net.Http/HttpClient.md#get_stream) |
| `get_stream_async` | `GetStreamAsync` 相当 | [`HttpResult<HttpResponseStream>`](./types/HttpError.md) | GET で 2xx 確認後に [`HttpResponseStream`](./types/HttpResponseStream.md) を非同期返却します | [例](../../examples/System.Net.Http/HttpClient.md#get_stream_async) |
| `get_stream_with_token_async` | `GetStreamAsync(..., token)` 相当 | [`HttpResult<HttpResponseStream>`](./types/HttpError.md) | キャンセル監視付き GET で 2xx 確認後に [`HttpResponseStream`](./types/HttpResponseStream.md) を返します | [例](../../examples/System.Net.Http/HttpClient.md#get_stream_with_token_async) |

---

## メソッド詳細

### new
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#new)

```rust
pub fn new() -> Self
```

標準の安全な設定（`HttpClientBuilder::new().build()`）と独立した接続プールを持つ `HttpClient` を生成します。

* **引数：** なし
* **戻り値：** 新しい `HttpClient`

### builder
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#builder)

```rust
pub const fn builder() -> HttpClientBuilder
```

ベース URI・タイムアウト・接続プール・TLS・自動展開・プロキシ・リトライ等を設定するための [`HttpClientBuilder`](./types/HttpClientBuilder.md) を返します。

* **引数：** なし
* **戻り値：** 既定状態の [`HttpClientBuilder`](./types/HttpClientBuilder.md)

### base_address
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#base_address)

```rust
pub fn base_address(&self) -> Option<&Uri>
```

[`HttpClientBuilder::base_address`](./types/HttpClientBuilder.md#base_address) または [`base_uri`](./types/HttpClientBuilder.md#base_uri) で設定されたベース [`Uri`](../System/Uri.md) への参照を返します。

* **引数：** なし
* **戻り値：** 設定されている場合は `Some(&Uri)`、未設定時は `None`

### default_request_headers
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#default_request_headers)

```rust
pub fn default_request_headers(&self) -> &HttpHeaders
```

すべてのリクエスト送信時に既定値として適用される [`HttpHeaders`](./HttpHeaders.md) への不変参照を返します。

* **引数：** なし
* **戻り値：** `&HttpHeaders`

### timeout
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#timeout)

```rust
pub fn timeout(&self) -> Option<Duration>
```

設定されているリクエスト全体のタイムアウト時間（既定は `Some(Duration::from_secs(100))`）を返します。

* **引数：** なし
* **戻り値：** 無制限時は `None`、制限時は `Some(Duration)`

### idle_connection_count
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#idle_connection_count)

```rust
pub fn idle_connection_count(&self) -> usize
```

現在この `HttpClient` インスタンスの接続プール内に保持されている有効なアイドル接続数を返します。呼び出し時に最大寿命またはアイドルタイムアウトを超過した接続は自動的に整理・削除されます。

* **引数：** なし
* **戻り値：** 有効なアイドル接続総数（`usize`）

### clear_idle_connections
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#clear_idle_connections)

```rust
pub fn clear_idle_connections(&self)
```

`HttpClient` インスタンス自体は有効なまま、接続プール内で待機中のすべてのアイドル接続を即座に破棄（クローズ）します。

* **引数：** なし
* **戻り値：** なし

### resolve_uri
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#resolve_uri)

```rust
pub fn resolve_uri(&self, uri: &str) -> HttpResult<Uri>
```

`base_address` が設定されている場合は [`Uri::resolve`](../System/Uri.md#resolve) を用いて相対参照（または絶対 URI）を解決し、未設定の場合は [`Uri::parse`](../System/Uri.md#parse) で絶対 URI として解析します。

* **引数：**
  * `uri: &str` — 解決対象の URI 文字列（相対パスまたは絶対 URI）
* **戻り値：** [`HttpResult<Uri>`](./types/HttpError.md)
* **エラー条件：** URI 解析に失敗した場合は [`HttpError::InvalidUri`](./types/HttpError.md)、解決後のスキームが `http` / `https` 以外の場合は [`HttpError::UnsupportedScheme`](./types/HttpError.md) を返します。

### new_request
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#new_request)

```rust
pub fn new_request(&self, method: HttpMethod, uri: &str) -> HttpResult<HttpRequestMessage>
```

[`resolve_uri`](#resolve_uri) で解決した [`Uri`](../System/Uri.md) と指定された [`HttpMethod`](./types/HttpMethod.md) から新しい [`HttpRequestMessage`](./HttpRequestMessage.md) を生成します。

* **引数：**
  * `method: HttpMethod` — HTTP メソッド
  * `uri: &str` — 対象 URI（`base_address` に対する相対指定可）
* **戻り値：** [`HttpResult<HttpRequestMessage>`](./types/HttpError.md)
* **エラー条件：** [`resolve_uri`](#resolve_uri) と同一です。

### send
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#send)

```rust
pub fn send(&self, mut request: HttpRequestMessage) -> HttpResult<HttpResponseMessage>
```

[`HttpRequestMessage`](./HttpRequestMessage.md) を同期送信し、既定ヘッダー適用・接続プール再利用・リトライ・リダイレクト追跡・レスポンス自動展開を実行したうえで [`HttpResponseMessage`](./HttpResponseMessage.md) を返します。

* **引数：**
  * `request: HttpRequestMessage` — 送信するリクエストメッセージ
* **戻り値：** [`HttpResult<HttpResponseMessage>`](./types/HttpError.md)
* **境界挙動・エラー条件：**
  * HTTPS プロキシの `CONNECT` トンネル確立が非 2xx 応答（`407 Proxy Authentication Required` 等）で拒否された場合は、リダイレクトやプール返却を行わずそのプロキシ応答をそのまま `Ok(response)` として返します。
  * プール再利用接続で送信またはヘッダ受信開始時にサーバー側切断が発生した場合は、1 回のみ新規接続を張り直して再送します（`StreamContent` が再利用不可かつ既に消費済みの場合を除く）。
  * タイムアウト超過時は `HttpError::Io(IoErrorKind::TimedOut)`、リダイレクト上限超過時は [`HttpError::TooManyRedirects`](./types/HttpError.md)、その他プロトコル／ヘッダー／展開サイズ超過／I/O 障害時は該当 [`HttpError`](./types/HttpError.md) を返します。

### get
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#get)

```rust
pub fn get(&self, uri: &str) -> HttpResult<HttpResponseMessage>
```

指定 URI へ `GET` リクエストを同期送信し、[`HttpResponseMessage`](./HttpResponseMessage.md) を返します（4xx / 5xx も `Ok` として返します）。

* **引数：**
  * `uri: &str` — 対象 URI（`base_address` に対する相対指定可）
* **戻り値：** [`HttpResult<HttpResponseMessage>`](./types/HttpError.md)
* **エラー条件：** URI 解決失敗・通信障害・プロトコルエラー等は [`HttpError`](./types/HttpError.md) を返します。

### get_bytes
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#get_bytes)

```rust
pub fn get_bytes(&self, uri: &str) -> HttpResult<Vec<u8>>
```

`GET` を同期実行し、[`ensure_success_status_code`](./HttpResponseMessage.md#ensure_success_status_code) で 200〜299 を確認したうえでボディのバイト列を返します。

* **引数：**
  * `uri: &str` — 対象 URI
* **戻り値：** [`HttpResult<Vec<u8>>`](./types/HttpError.md)
* **エラー条件：** 非 2xx ステータスの場合は [`HttpError::StatusCode`](./types/HttpError.md)、通信障害時は該当 [`HttpError`](./types/HttpError.md) を返します。

### get_string
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#get_string)

```rust
pub fn get_string(&self, uri: &str) -> HttpResult<String>
```

`GET` を同期実行し、200〜299 を確認したうえでボディを UTF-8 `String` として返します。

* **引数：**
  * `uri: &str` — 対象 URI
* **戻り値：** [`HttpResult<String>`](./types/HttpError.md)
* **エラー条件：** 非 2xx 時は [`HttpError::StatusCode`](./types/HttpError.md)、UTF-8 不正時は [`HttpError::InvalidUtf8`](./types/HttpError.md) を返します。

### post
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#post)

```rust
pub fn post(&self, uri: &str, content: HttpContent) -> HttpResult<HttpResponseMessage>
```

指定 URI へ [`HttpContent`](./HttpContent.md) を伴う `POST` リクエストを同期送信します。

* **引数：**
  * `uri: &str` — 対象 URI
  * `content: HttpContent` — 送信ボディ
* **戻り値：** [`HttpResult<HttpResponseMessage>`](./types/HttpError.md)
* **エラー条件：** [`send`](#send) と同一です。

### put
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#put)

```rust
pub fn put(&self, uri: &str, content: HttpContent) -> HttpResult<HttpResponseMessage>
```

指定 URI へ [`HttpContent`](./HttpContent.md) を伴う `PUT` リクエストを同期送信します。

* **引数：**
  * `uri: &str` — 対象 URI
  * `content: HttpContent` — 送信ボディ
* **戻り値：** [`HttpResult<HttpResponseMessage>`](./types/HttpError.md)
* **エラー条件：** [`send`](#send) と同一です。

### patch
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#patch)

```rust
pub fn patch(&self, uri: &str, content: HttpContent) -> HttpResult<HttpResponseMessage>
```

指定 URI へ [`HttpContent`](./HttpContent.md) を伴う `PATCH` リクエストを同期送信します。

* **引数：**
  * `uri: &str` — 対象 URI
  * `content: HttpContent` — 送信ボディ
* **戻り値：** [`HttpResult<HttpResponseMessage>`](./types/HttpError.md)
* **エラー条件：** [`send`](#send) と同一です。

### delete
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#delete)

```rust
pub fn delete(&self, uri: &str) -> HttpResult<HttpResponseMessage>
```

指定 URI へ `DELETE` リクエストを同期送信します。

* **引数：**
  * `uri: &str` — 対象 URI
* **戻り値：** [`HttpResult<HttpResponseMessage>`](./types/HttpError.md)
* **エラー条件：** [`send`](#send) と同一です。

### head
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#head)

```rust
pub fn head(&self, uri: &str) -> HttpResult<HttpResponseMessage>
```

指定 URI へ `HEAD` リクエストを同期送信します。サーバーから `Content-Length` が返されてもボディは読み取らず空として扱います。

* **引数：**
  * `uri: &str` — 対象 URI
* **戻り値：** [`HttpResult<HttpResponseMessage>`](./types/HttpError.md)
* **エラー条件：** [`send`](#send) と同一です。

### get_json
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#get_json)

```rust
#[cfg(feature = "json")]
pub fn get_json<T: JsonDeserialize>(&self, uri: &str) -> HttpResult<T>
```

`GET` を同期実行し、200〜299 を確認したうえでレスポンスボディを型 `T` へデシリアライズして返します。

* **必要な Feature：** `json`
* **引数：**
  * `uri: &str` — 対象 URI
* **戻り値：** [`HttpResult<T>`](./types/HttpError.md)
* **エラー条件：** 非 2xx 時は [`HttpError::StatusCode`](./types/HttpError.md)、JSON 解析失敗時は [`HttpError::Json`](./types/HttpError.md) を返します。

### post_as_json
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#post_as_json)

```rust
#[cfg(feature = "json")]
pub fn post_as_json<T: JsonSerialize + ?Sized>(
    &self,
    uri: &str,
    value: &T,
) -> HttpResult<HttpResponseMessage>
```

`value` を [`HttpContent::from_json`](./HttpContent.md#from_json) でシリアライズして `POST` 同期送信し、[`HttpResponseMessage`](./HttpResponseMessage.md) を返します（非 2xx も `Ok` で返ります）。

* **必要な Feature：** `json`
* **引数：**
  * `uri: &str` — 対象 URI
  * `value: &T` — JSON 直列化するリクエストデータ
* **戻り値：** [`HttpResult<HttpResponseMessage>`](./types/HttpError.md)
* **エラー条件：** 直列化失敗時は [`HttpError::Json`](./types/HttpError.md)、送信時エラーは [`send`](#send) と同一です。

### post_json
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#post_json)

```rust
#[cfg(feature = "json")]
pub fn post_json<Req: JsonSerialize + ?Sized, Res: JsonDeserialize>(
    &self,
    uri: &str,
    value: &Req,
) -> HttpResult<Res>
```

`value` を JSON として `POST` 同期送信し、200〜299 ステータス確認後にレスポンス JSON を型 `Res` へデシリアライズして返します。

* **必要な Feature：** `json`
* **引数：**
  * `uri: &str` — 対象 URI
  * `value: &Req` — 送信するリクエストデータ
* **戻り値：** [`HttpResult<Res>`](./types/HttpError.md)
* **エラー条件：** 直列化・デシリアライズ失敗時は [`HttpError::Json`](./types/HttpError.md)、非 2xx 時は [`HttpError::StatusCode`](./types/HttpError.md) を返します。

### put_as_json
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#put_as_json)

```rust
#[cfg(feature = "json")]
pub fn put_as_json<T: JsonSerialize + ?Sized>(
    &self,
    uri: &str,
    value: &T,
) -> HttpResult<HttpResponseMessage>
```

`value` を JSON として `PUT` 同期送信し、[`HttpResponseMessage`](./HttpResponseMessage.md) を返します。

* **必要な Feature：** `json`
* **引数：**
  * `uri: &str` — 対象 URI
  * `value: &T` — 送信するリクエストデータ
* **戻り値：** [`HttpResult<HttpResponseMessage>`](./types/HttpError.md)
* **エラー条件：** [`post_as_json`](#post_as_json) と同一です。

### put_json
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#put_json)

```rust
#[cfg(feature = "json")]
pub fn put_json<Req: JsonSerialize + ?Sized, Res: JsonDeserialize>(
    &self,
    uri: &str,
    value: &Req,
) -> HttpResult<Res>
```

`value` を JSON として `PUT` 同期送信し、200〜299 確認後にレスポンス JSON を型 `Res` へデシリアライズして返します。

* **必要な Feature：** `json`
* **引数：**
  * `uri: &str` — 対象 URI
  * `value: &Req` — 送信するリクエストデータ
* **戻り値：** [`HttpResult<Res>`](./types/HttpError.md)
* **エラー条件：** [`post_json`](#post_json) と同一です。

### patch_as_json
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#patch_as_json)

```rust
#[cfg(feature = "json")]
pub fn patch_as_json<T: JsonSerialize + ?Sized>(
    &self,
    uri: &str,
    value: &T,
) -> HttpResult<HttpResponseMessage>
```

`value` を JSON として `PATCH` 同期送信し、[`HttpResponseMessage`](./HttpResponseMessage.md) を返します。

* **必要な Feature：** `json`
* **引数：**
  * `uri: &str` — 対象 URI
  * `value: &T` — 送信するリクエストデータ
* **戻り値：** [`HttpResult<HttpResponseMessage>`](./types/HttpError.md)
* **エラー条件：** [`post_as_json`](#post_as_json) と同一です。

### patch_json
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#patch_json)

```rust
#[cfg(feature = "json")]
pub fn patch_json<Req: JsonSerialize + ?Sized, Res: JsonDeserialize>(
    &self,
    uri: &str,
    value: &Req,
) -> HttpResult<Res>
```

`value` を JSON として `PATCH` 同期送信し、200〜299 確認後にレスポンス JSON を型 `Res` へデシリアライズして返します。

* **必要な Feature：** `json`
* **引数：**
  * `uri: &str` — 対象 URI
  * `value: &Req` — 送信するリクエストデータ
* **戻り値：** [`HttpResult<Res>`](./types/HttpError.md)
* **エラー条件：** [`post_json`](#post_json) と同一です。

### send_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#send_async)

```rust
pub async fn send_async(&self, request: HttpRequestMessage) -> HttpResult<HttpResponseMessage>
```

[`HttpRequestMessage`](./HttpRequestMessage.md) を非同期送信し、[`HttpResponseMessage`](./HttpResponseMessage.md) を返します。

* **引数：**
  * `request: HttpRequestMessage` — 送信するリクエスト
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) `>`
* **エラー条件：** [`send`](#send) と同一です。

### send_with_token_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#send_with_token_async)

```rust
pub async fn send_with_token_async(
    &self,
    mut request: HttpRequestMessage,
    token: &CancellationToken,
) -> HttpResult<HttpResponseMessage>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながら [`HttpRequestMessage`](./HttpRequestMessage.md) を非同期送信します。DNS 解決・TCP 接続・TLS ハンドシェイク・送受信・リトライのバックオフ待機のいずれのフェーズでもキャンセル要求を検知して即座に中断します。

* **引数：**
  * `request: HttpRequestMessage` — 送信するリクエスト
  * `token: &CancellationToken` — 中断監視用のキャンセルトークン
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) `>`
* **エラー条件：** キャンセル要求時は `HttpError::canceled()`（`err.is_canceled() == true`、内部 `IoErrorKind::OperationCanceled`）を返します。その他のエラー条件は [`send`](#send) と同一です。

### get_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#get_async)

```rust
pub async fn get_async(&self, uri: &str) -> HttpResult<HttpResponseMessage>
```

指定 URI へ `GET` リクエストを非同期送信します。

* **引数：**
  * `uri: &str` — 対象 URI
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) `>`

### get_with_token_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#get_with_token_async)

```rust
pub async fn get_with_token_async(
    &self,
    uri: &str,
    token: &CancellationToken,
) -> HttpResult<HttpResponseMessage>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) 監視付きで `GET` を非同期送信します。呼び出し時点でキャンセル済みの場合は URI 解決前に即座にキャンセルエラーを返します。

* **引数：**
  * `uri: &str` — 対象 URI
  * `token: &CancellationToken` — キャンセルトークン
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) `>`

### get_bytes_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#get_bytes_async)

```rust
pub async fn get_bytes_async(&self, uri: &str) -> HttpResult<Vec<u8>>
```

`GET` を非同期実行し、200〜299 確認後にボディのバイト列を返します。

* **引数：**
  * `uri: &str` — 対象 URI
* **戻り値：** `impl Future<Output = ` [`HttpResult<Vec<u8>>`](./types/HttpError.md) `>`

### get_bytes_with_token_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#get_bytes_with_token_async)

```rust
pub async fn get_bytes_with_token_async(
    &self,
    uri: &str,
    token: &CancellationToken,
) -> HttpResult<Vec<u8>>
```

キャンセル監視付きで `GET` を非同期実行し、200〜299 確認後にバイト列を返します。

* **引数：**
  * `uri: &str` — 対象 URI
  * `token: &CancellationToken` — キャンセルトークン
* **戻り値：** `impl Future<Output = ` [`HttpResult<Vec<u8>>`](./types/HttpError.md) `>`

### get_string_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#get_string_async)

```rust
pub async fn get_string_async(&self, uri: &str) -> HttpResult<String>
```

`GET` を非同期実行し、200〜299 確認後にボディの UTF-8 文字列を返します。

* **引数：**
  * `uri: &str` — 対象 URI
* **戻り値：** `impl Future<Output = ` [`HttpResult<String>`](./types/HttpError.md) `>`

### get_string_with_token_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#get_string_with_token_async)

```rust
pub async fn get_string_with_token_async(
    &self,
    uri: &str,
    token: &CancellationToken,
) -> HttpResult<String>
```

キャンセル監視付きで `GET` を非同期実行し、200〜299 確認後に UTF-8 文字列を返します。

* **引数：**
  * `uri: &str` — 対象 URI
  * `token: &CancellationToken` — キャンセルトークン
* **戻り値：** `impl Future<Output = ` [`HttpResult<String>`](./types/HttpError.md) `>`

### post_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#post_async)

```rust
pub async fn post_async(
    &self,
    uri: &str,
    content: HttpContent,
) -> HttpResult<HttpResponseMessage>
```

指定 URI へ [`HttpContent`](./HttpContent.md) を伴う `POST` リクエストを非同期送信します。

* **引数：**
  * `uri: &str` — 対象 URI
  * `content: HttpContent` — 送信ボディ
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) `>`

### post_with_token_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#post_with_token_async)

```rust
pub async fn post_with_token_async(
    &self,
    uri: &str,
    content: HttpContent,
    token: &CancellationToken,
) -> HttpResult<HttpResponseMessage>
```

キャンセル監視付きで [`HttpContent`](./HttpContent.md) を伴う `POST` リクエストを非同期送信します。

* **引数：**
  * `uri: &str` — 対象 URI
  * `content: HttpContent` — 送信ボディ
  * `token: &CancellationToken` — キャンセルトークン
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) `>`

### put_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#put_async)

```rust
pub async fn put_async(
    &self,
    uri: &str,
    content: HttpContent,
) -> HttpResult<HttpResponseMessage>
```

指定 URI へ [`HttpContent`](./HttpContent.md) を伴う `PUT` リクエストを非同期送信します。

* **引数：**
  * `uri: &str` — 対象 URI
  * `content: HttpContent` — 送信ボディ
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) `>`

### patch_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#patch_async)

```rust
pub async fn patch_async(
    &self,
    uri: &str,
    content: HttpContent,
) -> HttpResult<HttpResponseMessage>
```

指定 URI へ [`HttpContent`](./HttpContent.md) を伴う `PATCH` リクエストを非同期送信します。

* **引数：**
  * `uri: &str` — 対象 URI
  * `content: HttpContent` — 送信ボディ
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) `>`

### delete_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#delete_async)

```rust
pub async fn delete_async(&self, uri: &str) -> HttpResult<HttpResponseMessage>
```

指定 URI へ `DELETE` リクエストを非同期送信します。

* **引数：**
  * `uri: &str` — 対象 URI
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) `>`

### head_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#head_async)

```rust
pub async fn head_async(&self, uri: &str) -> HttpResult<HttpResponseMessage>
```

指定 URI へ `HEAD` リクエストを非同期送信します。

* **引数：**
  * `uri: &str` — 対象 URI
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) `>`

### get_json_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#get_json_async)

```rust
#[cfg(feature = "json")]
pub async fn get_json_async<T: JsonDeserialize>(&self, uri: &str) -> HttpResult<T>
```

`GET` を非同期実行し、200〜299 確認後にレスポンス JSON を型 `T` へデシリアライズして返します。

* **必要な Feature：** `json`
* **引数：**
  * `uri: &str` — 対象 URI
* **戻り値：** `impl Future<Output = ` [`HttpResult<T>`](./types/HttpError.md) `>`

### post_as_json_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#post_as_json_async)

```rust
#[cfg(feature = "json")]
pub async fn post_as_json_async<T: JsonSerialize + ?Sized>(
    &self,
    uri: &str,
    value: &T,
) -> HttpResult<HttpResponseMessage>
```

`value` を JSON として非同期 `POST` 送信し、[`HttpResponseMessage`](./HttpResponseMessage.md) を返します。

* **必要な Feature：** `json`
* **引数：**
  * `uri: &str` — 対象 URI
  * `value: &T` — 送信するデータ
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) `>`

### post_json_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#post_json_async)

```rust
#[cfg(feature = "json")]
pub async fn post_json_async<Req: JsonSerialize + ?Sized, Res: JsonDeserialize>(
    &self,
    uri: &str,
    value: &Req,
) -> HttpResult<Res>
```

`value` を JSON として非同期 `POST` 送信し、200〜299 確認後にレスポンス JSON を型 `Res` へデシリアライズして返します。

* **必要な Feature：** `json`
* **引数：**
  * `uri: &str` — 対象 URI
  * `value: &Req` — 送信するデータ
* **戻り値：** `impl Future<Output = ` [`HttpResult<Res>`](./types/HttpError.md) `>`

### put_as_json_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#put_as_json_async)

```rust
#[cfg(feature = "json")]
pub async fn put_as_json_async<T: JsonSerialize + ?Sized>(
    &self,
    uri: &str,
    value: &T,
) -> HttpResult<HttpResponseMessage>
```

`value` を JSON として非同期 `PUT` 送信し、[`HttpResponseMessage`](./HttpResponseMessage.md) を返します。

* **必要な Feature：** `json`
* **引数：**
  * `uri: &str` — 対象 URI
  * `value: &T` — 送信するデータ
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) `>`

### put_json_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#put_json_async)

```rust
#[cfg(feature = "json")]
pub async fn put_json_async<Req: JsonSerialize + ?Sized, Res: JsonDeserialize>(
    &self,
    uri: &str,
    value: &Req,
) -> HttpResult<Res>
```

`value` を JSON として非同期 `PUT` 送信し、200〜299 確認後にレスポンス JSON を型 `Res` へデシリアライズして返します。

* **必要な Feature：** `json`
* **引数：**
  * `uri: &str` — 対象 URI
  * `value: &Req` — 送信するデータ
* **戻り値：** `impl Future<Output = ` [`HttpResult<Res>`](./types/HttpError.md) `>`

### patch_as_json_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#patch_as_json_async)

```rust
#[cfg(feature = "json")]
pub async fn patch_as_json_async<T: JsonSerialize + ?Sized>(
    &self,
    uri: &str,
    value: &T,
) -> HttpResult<HttpResponseMessage>
```

`value` を JSON として非同期 `PATCH` 送信し、[`HttpResponseMessage`](./HttpResponseMessage.md) を返します。

* **必要な Feature：** `json`
* **引数：**
  * `uri: &str` — 対象 URI
  * `value: &T` — 送信するデータ
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseMessage>`](./types/HttpError.md) `>`

### patch_json_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#patch_json_async)

```rust
#[cfg(feature = "json")]
pub async fn patch_json_async<Req: JsonSerialize + ?Sized, Res: JsonDeserialize>(
    &self,
    uri: &str,
    value: &Req,
) -> HttpResult<Res>
```

`value` を JSON として非同期 `PATCH` 送信し、200〜299 確認後にレスポンス JSON を型 `Res` へデシリアライズして返します。

* **必要な Feature：** `json`
* **引数：**
  * `uri: &str` — 対象 URI
  * `value: &Req` — 送信するデータ
* **戻り値：** `impl Future<Output = ` [`HttpResult<Res>`](./types/HttpError.md) `>`

### send_streaming
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#send_streaming)

```rust
pub fn send_streaming(&self, mut request: HttpRequestMessage) -> HttpResult<HttpResponseStream>
```

リクエストを同期送信し、レスポンスヘッダの受信（リダイレクト追跡・リトライ含む）が完了した直後にボディ未読状態の [`HttpResponseStream`](./types/HttpResponseStream.md) を返します。リダイレクト応答の中間ボディは 16 KiB 以下の固定長かつ Keep-Alive 時のみドレインして接続再利用し、それ以外は新しい接続で追跡します。

* **引数：**
  * `request: HttpRequestMessage` — 送信するリクエストメッセージ
* **戻り値：** [`HttpResult<HttpResponseStream>`](./types/HttpError.md)
* **エラー条件：** [`send`](#send) と同一です（非 2xx 応答自体はエラーにせず `Ok(HttpResponseStream)` を返します）。

### send_streaming_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#send_streaming_async)

```rust
pub async fn send_streaming_async(
    &self,
    request: HttpRequestMessage,
) -> HttpResult<HttpResponseStream>
```

[`send_streaming`](#send_streaming) の非同期版です。ヘッダ受信完了直後に [`HttpResponseStream`](./types/HttpResponseStream.md) を返します。

* **引数：**
  * `request: HttpRequestMessage` — 送信するリクエストメッセージ
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseStream>`](./types/HttpError.md) `>`

### send_streaming_with_token_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#send_streaming_with_token_async)

```rust
pub async fn send_streaming_with_token_async(
    &self,
    mut request: HttpRequestMessage,
    token: &CancellationToken,
) -> HttpResult<HttpResponseStream>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) 監視付きでリクエストを非同期送信し、ヘッダ受信直後の [`HttpResponseStream`](./types/HttpResponseStream.md) を返します。返却されたストリームのボディ読み取り中断には [`HttpResponseStream::read_with_token_async`](./types/HttpResponseStream.md#read_with_token_async) を使用してください。

* **引数：**
  * `request: HttpRequestMessage` — 送信するリクエストメッセージ
  * `token: &CancellationToken` — 送信〜ヘッダ受信フェーズを中断するキャンセルトークン
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseStream>`](./types/HttpError.md) `>`

### get_stream
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#get_stream)

```rust
pub fn get_stream(&self, uri: &str) -> HttpResult<HttpResponseStream>
```

指定 URI へ `GET` を同期送信し、200〜299 ステータスを確認したうえで [`HttpResponseStream`](./types/HttpResponseStream.md) を返します。

* **引数：**
  * `uri: &str` — 対象 URI
* **戻り値：** [`HttpResult<HttpResponseStream>`](./types/HttpError.md)
* **エラー条件：** 非 2xx ステータスの場合は [`HttpError::StatusCode`](./types/HttpError.md) を返します。

### get_stream_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#get_stream_async)

```rust
pub async fn get_stream_async(&self, uri: &str) -> HttpResult<HttpResponseStream>
```

指定 URI へ `GET` を非同期送信し、200〜299 ステータスを確認したうえで [`HttpResponseStream`](./types/HttpResponseStream.md) を返します。

* **引数：**
  * `uri: &str` — 対象 URI
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseStream>`](./types/HttpError.md) `>`
* **エラー条件：** 非 2xx ステータスの場合は [`HttpError::StatusCode`](./types/HttpError.md) を返します。

### get_stream_with_token_async
[コード例を見る](../../examples/System.Net.Http/HttpClient.md#get_stream_with_token_async)

```rust
pub async fn get_stream_with_token_async(
    &self,
    uri: &str,
    token: &CancellationToken,
) -> HttpResult<HttpResponseStream>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) 監視付きで `GET` を非同期送信し、200〜299 確認後に [`HttpResponseStream`](./types/HttpResponseStream.md) を返します。

* **引数：**
  * `uri: &str` — 対象 URI
  * `token: &CancellationToken` — キャンセルトークン
* **戻り値：** `impl Future<Output = ` [`HttpResult<HttpResponseStream>`](./types/HttpError.md) `>`
* **エラー条件：** キャンセル時は `HttpError::canceled()`、非 2xx 時は [`HttpError::StatusCode`](./types/HttpError.md) を返します。
