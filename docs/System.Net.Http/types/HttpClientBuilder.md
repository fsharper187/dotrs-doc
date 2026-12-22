[仕様トップ](../../index.md) > [System.Net.Http](../index.md) > HttpClientBuilder ｜ [この型のコード例一覧へ](../../../examples/System.Net.Http/types/HttpClientBuilder.md)

# HttpClientBuilder

[`HttpClient`](../HttpClient.md) の不変構成（ベース URI・既定ヘッダー・タイムアウト・Keep-Alive 接続プール・リダイレクト・TLS・HTTP/1.1 制限・展開デコーダ・プロキシ・リトライポリシー）を流暢なメソッドチェーンで構築するビルダー構造体です。

* **名前空間：** `dotrs::System::Net::Http`（`dotrs::prelude::HttpClientBuilder` でも再公開）
* **対応する .NET 11 型：** `System.Net.Http.SocketsHttpHandler` + `System.Net.Http.HttpClient` の設定構成に相当
* **必要な Cargo Feature：** `net`（`tls_config`・`danger_accept_invalid_certs` は `tls` Feature が必要）

```rust
#[derive(Clone, Debug)]
pub struct HttpClientBuilder { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **生成後の設定不変（Immutable Configuration）：** .NET の `HttpClient` / `SocketsHttpHandler` はプロパティアサインによる事後変更が可能ですが、`dotrs` では `HttpClientBuilder` 上で設定を確定し、[`build`](#build) で `Arc` 共有の不変構成を持つ [`HttpClient`](../HttpClient.md) を生成します。
> * **既定の環境変数プロキシ無効化：** .NET の `HttpClient` は既定で環境変数のプロキシ設定を参照しますが、`dotrs` では意図しないプロキシ経由通信を防ぐため既定でプロキシ無効（`ProxySelection::Disabled`）となっており、環境変数を使用する場合は明示的に [`proxy_from_env(true)`](#proxy_from_env) を呼び出します。
> * **安全なタイムアウト・リダイレクト・プール既定値：** 既定値としてリクエスト全体タイムアウト `100` 秒、接続タイムアウト `30` 秒、Keep-Alive 有効、サーバーあたり最大 `8` 接続、接続寿命 `120` 秒、アイドルタイムアウト `90` 秒、自動リダイレクト有効（最大 `10` 回）、自動展開有効、リトライ無効が設定されています。

---

## 実装トレイト一覧

| トレイト | 挙動・仕様 |
| :--- | :--- |
| `Clone` | 設定中のビルダー状態（登録済みデコーダファクトリ含む）を複製します |
| `Debug` | 設定されている各オプションをデバッグ出力します |
| `Default` | [`HttpClientBuilder::new()`](#new) と同じ既定設定のビルダーを生成します |

---

## メソッド一覧

### 生成・ビルド・基本設定

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new SocketsHttpHandler()` | `Self` | 標準の既定値でビルダーを生成します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#new) |
| `base_address` | `HttpClient.BaseAddress` | [`HttpResult<Self>`](./HttpError.md) | 文字列 URI を検証してベースアドレスを設定します | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#base_address) |
| `base_uri` | `HttpClient.BaseAddress` | [`HttpResult<Self>`](./HttpError.md) | 解析済み [`Uri`](../../System/Uri.md) でベースアドレスを設定します | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#base_uri) |
| `default_header` | `DefaultRequestHeaders`（置換） | [`HttpResult<Self>`](./HttpError.md) | 全リクエストへ自動付与する既定ヘッダーを設定します | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#default_header) |
| `try_add_default_header` | `DefaultRequestHeaders.TryAddWithoutValidation` 相当 | [`HttpResult<Self>`](./HttpError.md) | 全リクエストへ自動付与する複数値既定ヘッダーを追加します | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#try_add_default_header) |
| `user_agent` | `DefaultRequestHeaders.UserAgent` | [`HttpResult<Self>`](./HttpError.md) | 既定の `User-Agent` ヘッダーを設定します | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#user_agent) |
| `build` | `new HttpClient(handler)` | [`HttpClient`](../HttpClient.md) | 設定を確定し新しい [`HttpClient`](../HttpClient.md) を生成します | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#build) |

### タイムアウト・接続プール・リダイレクト

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `timeout` | `HttpClient.Timeout` | `Self` | リクエスト全体のタイムアウト時間（既定 `100s`）を設定します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#timeout) |
| `no_timeout` | `Timeout.InfiniteTimeSpan` | `Self` | リクエスト全体のタイムアウトを無制限にします（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#no_timeout) |
| `connect_timeout` | `SocketsHttpHandler.ConnectTimeout` | `Self` | TCP 接続確立のタイムアウト時間（既定 `30s`）を設定します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#connect_timeout) |
| `no_connect_timeout` | `ConnectTimeout = Infinite` | `Self` | TCP 接続確立の個別タイムアウトを解除します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#no_connect_timeout) |
| `keep_alive` | `ConnectionLease` / Keep-Alive 制御 | `Self` | Keep-Alive 接続再利用の有効・無効（既定 `true`）を設定します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#keep_alive) |
| `max_connections_per_server` | `MaxConnectionsPerServer` | `Self` | 接続先ごとの最大アイドル保持接続数（既定 `8`）を設定します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#max_connections_per_server) |
| `pooled_connection_lifetime` | `PooledConnectionLifetime` | `Self` | プール内接続の最大寿命（既定 `120s`）を設定します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#pooled_connection_lifetime) |
| `pooled_connection_idle_timeout` | `PooledConnectionIdleTimeout` | `Self` | プール内アイドル接続の最大待機時間（既定 `90s`）を設定します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#pooled_connection_idle_timeout) |
| `allow_auto_redirect` | `AllowAutoRedirect` | `Self` | 3xx 応答時の自動リダイレクト有効・無効（既定 `true`）を設定します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#allow_auto_redirect) |
| `max_automatic_redirections` | `MaxAutomaticRedirections` | `Self` | 自動リダイレクトの最大追跡回数（既定 `10`）を設定します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#max_automatic_redirections) |

### TLS・プロトコル制限・自動展開・プロキシ・リトライ

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `tls_config` | `SslOptions`（要 `tls`） | `Self` | HTTPS 通信で使用する [`TlsClientConfig`](../../System.Net.Security/types/TlsClientConfig.md) を指定します | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#tls_config) |
| `danger_accept_invalid_certs` | `RemoteCertificateValidationCallback` 相当（要 `tls`） | `Self` | 未信頼サーバー証明書の許可を設定します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#danger_accept_invalid_certs) |
| `http1_options` | `MaxResponseHeadersLength` 等 | `Self` | [`Http1Options`](./Http1Framing.md) を設定します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#http1_options) |
| `register_content_decoder` | `AutomaticDecompression` 拡張 | [`HttpResult<Self>`](./HttpError.md) | `Content-Encoding` 展開用の [`ContentDecoder`](./ContentDecoder.md) ファクトリを登録します | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#register_content_decoder) |
| `auto_decompress` | `AutomaticDecompression` 制御 | `Self` | レスポンス自動展開と `Accept-Encoding` 自動付与（既定 `true`）を制御します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#auto_decompress) |
| `proxy` | `SocketsHttpHandler.Proxy` | `Self` | 明示的な [`HttpProxy`](./HttpProxy.md) 設定を適用します | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#proxy) |
| `no_proxy` | `UseProxy = false` | `Self` | プロキシを無効化します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#no_proxy) |
| `proxy_from_env` | `UseProxy = true`（環境変数） | `Self` | 環境変数からのプロキシ自動解決（既定 `false`）を切り替えます（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#proxy_from_env) |
| `retry_policy` | 独自拡張（回復性ハンドラ相当） | `Self` | [`HttpRetryPolicy`](./HttpRetryPolicy.md) を設定します（`const fn`） | [例](../../../examples/System.Net.Http/types/HttpClientBuilder.md#retry_policy) |

---

## メソッド詳細

### new
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#new)

```rust
pub const fn new() -> Self
```

標準の安全な既定値で構成された `HttpClientBuilder` を生成します。`const` コンテキストでも呼び出せます。

* **引数：** なし
* **戻り値：** 既定設定の `HttpClientBuilder`

### base_address
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#base_address)

```rust
pub fn base_address(mut self, uri: &str) -> HttpResult<Self>
```

相対 URI 解決の基準となるベースアドレスを文字列から設定します。

* **引数：**
  * `uri: &str` — `http://` または `https://` で始まる絶対 URI 文字列
* **戻り値：** [`HttpResult<Self>`](./HttpError.md)
* **エラー条件：** URI 解析に失敗した場合は [`HttpError::InvalidUri`](./HttpError.md)、`http` / `https` 以外のスキームの場合は [`HttpError::UnsupportedScheme`](./HttpError.md) を返します。

### base_uri
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#base_uri)

```rust
pub fn base_uri(mut self, uri: Uri) -> HttpResult<Self>
```

解析済みの [`Uri`](../../System/Uri.md) をベースアドレスとして設定します。

* **引数：**
  * `uri: Uri` — `http` または `https` スキームの [`Uri`](../../System/Uri.md)
* **戻り値：** [`HttpResult<Self>`](./HttpError.md)
* **エラー条件：** `uri` が `http` / `https` 以外の場合は [`HttpError::UnsupportedScheme`](./HttpError.md) を返します。

### default_header
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#default_header)

```rust
pub fn default_header(mut self, name: &str, value: &str) -> HttpResult<Self>
```

全リクエストへ既定で付与するヘッダーを [`HttpHeaders::set`](../HttpHeaders.md#set) で設定します（同名ヘッダーは上書きされます）。リクエスト側に同名のヘッダーが既に指定されている場合はリクエスト側が優先されます。

* **引数：**
  * `name: &str` — ヘッダー名
  * `value: &str` — ヘッダー値
* **戻り値：** [`HttpResult<Self>`](./HttpError.md)
* **エラー条件：** ヘッダー名・値が不正な場合は [`HttpError::InvalidHeader`](./HttpError.md) を返します。

### try_add_default_header
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#try_add_default_header)

```rust
pub fn try_add_default_header(mut self, name: &str, value: &str) -> HttpResult<Self>
```

全リクエストへ既定で付与するヘッダーを [`HttpHeaders::try_add`](../HttpHeaders.md#try_add) で末尾に追加します（複数値ヘッダー向け）。リクエスト側に同名ヘッダーが既に存在しない場合のみ適用されます。

* **引数：**
  * `name: &str` — ヘッダー名
  * `value: &str` — ヘッダー値
* **戻り値：** [`HttpResult<Self>`](./HttpError.md)
* **エラー条件：** ヘッダー名・値が不正な場合は [`HttpError::InvalidHeader`](./HttpError.md) を返します。

### user_agent
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#user_agent)

```rust
pub fn user_agent(self, value: &str) -> HttpResult<Self>
```

既定の `User-Agent` ヘッダーを設定します（`self.default_header("User-Agent", value)` のショートカットです）。

* **引数：**
  * `value: &str` — `User-Agent` 文字列
* **戻り値：** [`HttpResult<Self>`](./HttpError.md)
* **エラー条件：** 値に制御文字等が含まれる場合は [`HttpError::InvalidHeader`](./HttpError.md) を返します。

### timeout
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#timeout)

```rust
pub const fn timeout(mut self, timeout: Duration) -> Self
```

1 回のクライアント呼び出し（リトライ・リダイレクト追跡を含む全体）に対するタイムアウト時間（既定 `100` 秒）を設定します。

* **引数：**
  * `timeout: Duration` — リクエスト全体のタイムアウト時間
* **戻り値：** 更新された `HttpClientBuilder`

### no_timeout
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#no_timeout)

```rust
pub const fn no_timeout(mut self) -> Self
```

リクエスト全体のタイムアウト制限を解除（`None`）します。

* **引数：** なし
* **戻り値：** 更新された `HttpClientBuilder`

### connect_timeout
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#connect_timeout)

```rust
pub const fn connect_timeout(mut self, timeout: Duration) -> Self
```

TCP 接続確立 1 回あたりのタイムアウト時間（既定 `30` 秒）を設定します。

* **引数：**
  * `timeout: Duration` — 接続確立タイムアウト時間
* **戻り値：** 更新された `HttpClientBuilder`

### no_connect_timeout
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#no_connect_timeout)

```rust
pub const fn no_connect_timeout(mut self) -> Self
```

TCP 接続確立の個別タイムアウト制限を解除（`None`）します（リクエスト全体タイムアウトが有効な場合はそちらが適用されます）。

* **引数：** なし
* **戻り値：** 更新された `HttpClientBuilder`

### keep_alive
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#keep_alive)

```rust
pub const fn keep_alive(mut self, enabled: bool) -> Self
```

HTTP/1.1 Keep-Alive による TCP / TLS 接続プールの再利用を行うかどうかを設定します（既定 `true`）。`false` にすると各リクエストで `Connection: close` を要求し、接続をプールへ返却しません。

* **引数：**
  * `enabled: bool` — 再利用を有効にする場合は `true`
* **戻り値：** 更新された `HttpClientBuilder`

### max_connections_per_server
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#max_connections_per_server)

```rust
pub const fn max_connections_per_server(mut self, max: usize) -> Self
```

接続先キー（スキーム・ホスト・ポート・プロキシ構成単位）ごとにプールへ保持する最大アイドル接続数を設定します（既定 `8`）。`0` を指定するとアイドル接続をプールに保持しません。

* **引数：**
  * `max: usize` — サーバーごとの最大アイドル保持接続数
* **戻り値：** 更新された `HttpClientBuilder`

### pooled_connection_lifetime
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#pooled_connection_lifetime)

```rust
pub const fn pooled_connection_lifetime(mut self, lifetime: Option<Duration>) -> Self
```

DNS 変更への追従等のため、確立から指定期間を超えた接続を再利用対象から除外する最大寿命を設定します（既定 `Some(120s)`）。`None` を指定すると寿命による期限切れを行いません。

* **引数：**
  * `lifetime: Option<Duration>` — プール内接続の最大寿命
* **戻り値：** 更新された `HttpClientBuilder`

### pooled_connection_idle_timeout
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#pooled_connection_idle_timeout)

```rust
pub const fn pooled_connection_idle_timeout(mut self, idle_timeout: Option<Duration>) -> Self
```

プール内で未使用のまま指定時間を経過した接続を破棄するアイドルタイムアウト時間を設定します（既定 `Some(90s)`）。`None` を指定するとアイドル経過による破棄を行いません。

* **引数：**
  * `idle_timeout: Option<Duration>` — 最大アイドル待機時間
* **戻り値：** 更新された `HttpClientBuilder`

### allow_auto_redirect
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#allow_auto_redirect)

```rust
pub const fn allow_auto_redirect(mut self, allow: bool) -> Self
```

`301`・`302`・`303`・`307`・`308` 応答（`Location` ヘッダー付き）を受信した際に自動でリダイレクト先を追跡するかを設定します（既定 `true`）。

* **引数：**
  * `allow: bool` — 自動追跡する場合は `true`
* **戻り値：** 更新された `HttpClientBuilder`

### max_automatic_redirections
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#max_automatic_redirections)

```rust
pub const fn max_automatic_redirections(mut self, max: usize) -> Self
```

1 回の送信で許可する自動リダイレクトの最大追跡回数（既定 `10` 回）を設定します。この回数を超えてリダイレクト応答を受けた場合は [`HttpError::TooManyRedirects`](./HttpError.md) を返します。

* **引数：**
  * `max: usize` — 最大リダイレクト追跡回数
* **戻り値：** 更新された `HttpClientBuilder`

### tls_config
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#tls_config)

```rust
#[cfg(feature = "tls")]
pub fn tls_config(mut self, config: TlsClientConfig) -> Self
```

HTTPS 接続で使用する [`TlsClientConfig`](../../System.Net.Security/types/TlsClientConfig.md)（ルート証明書・クライアント証明書等）を設定します。

* **必要な Feature：** `tls`
* **引数：**
  * `config: TlsClientConfig` — TLS クライアント設定
* **戻り値：** 更新された `HttpClientBuilder`

### danger_accept_invalid_certs
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#danger_accept_invalid_certs)

```rust
#[cfg(feature = "tls")]
pub const fn danger_accept_invalid_certs(mut self, accept: bool) -> Self
```

内部の `TlsClientConfig` に対して、自己署名証明書などの未信頼サーバー証明書検証をスキップするかどうかを設定します（テスト・開発用途向け）。

* **必要な Feature：** `tls`
* **引数：**
  * `accept: bool` — 証明書検証を無効化する場合は `true`、検証を有効にする場合は `false`
* **戻り値：** 更新された `HttpClientBuilder`

### http1_options
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#http1_options)

```rust
pub const fn http1_options(mut self, options: Http1Options) -> Self
```

HTTP/1.1 レスポンスの最大ヘッダー長・最大ボディ長（展開後ボディの上限ガードにも適用）を指定する [`Http1Options`](./Http1Framing.md) を設定します。

* **引数：**
  * `options: Http1Options` — HTTP/1.1 制限設定
* **戻り値：** 更新された `HttpClientBuilder`

### register_content_decoder
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#register_content_decoder)

```rust
pub fn register_content_decoder<F>(
    mut self,
    encoding: &str,
    factory: F,
) -> HttpResult<Self>
where
    F: Fn() -> IoResult<Box<dyn ContentDecoder>> + Send + Sync + 'static,
```

指定した `Content-Encoding` 名（例：`"gzip"`, `"zstd"`）に対応する [`ContentDecoder`](./ContentDecoder.md) ファクトリを登録します。同じエンコーディング名（ASCII 大文字・小文字非区別）を再登録すると上書きされます。既定の `HttpClientBuilder::new()` ではデコーダは未登録ですが、`compression` Feature 併用時は [`HttpClientBuilderCompressionExt::register_compression_decoders`](../../System.IO.Compression/HttpCompression.md#httpclientbuildercompressionext_register_compression_decoders) または [`register_all_decoders`](../../System.IO.Compression/HttpCompression.md#register_all_decoders) で `"gzip"`, `"deflate"`, `"zstd"` を一括登録できます。

* **引数：**
  * `encoding: &str` — エンコーディング名（RFC 9110 トークン文字のみ、`identity` は上書き登録不可）
  * `factory: F` — リクエストごとに新しいデコーダインスタンスを生成するファクトリクロージャ
* **戻り値：** [`HttpResult<Self>`](./HttpError.md)
* **エラー条件：** `encoding` が空文字・トークン外文字を含む場合、または `"identity"`（大文字・小文字問わず）を指定した場合は [`HttpError::InvalidHeader`](./HttpError.md) を返します。

### auto_decompress
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#auto_decompress)

```rust
pub const fn auto_decompress(mut self, enabled: bool) -> Self
```

登録済み [`ContentDecoder`](./ContentDecoder.md) を使ったレスポンスの自動展開およびリクエスト時の `Accept-Encoding` ヘッダー自動付与を有効・無効にします（既定 `true`）。`false` にすると受信ボディを圧縮済みの生バイト列のまま保持します。なお既定の `new()` ではデコーダが未登録のため、自動展開を働かせるには [`register_content_decoder`](#register_content_decoder) で個別登録するか、`compression` Feature 併用時に [`HttpClientBuilderCompressionExt::register_compression_decoders`](../../System.IO.Compression/HttpCompression.md#httpclientbuildercompressionext_register_compression_decoders) / [`register_all_decoders`](../../System.IO.Compression/HttpCompression.md#register_all_decoders) で `"gzip"`, `"deflate"`, `"zstd"` を一括登録してください。

* **引数：**
  * `enabled: bool` — 自動展開を有効にする場合は `true`
* **戻り値：** 更新された `HttpClientBuilder`
* **境界挙動：** 有効時でもリクエストに `Accept-Encoding` または `Range` ヘッダーが明示されている場合は `Accept-Encoding` を自動上書きしません。

### proxy
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#proxy)

```rust
pub fn proxy(mut self, proxy: HttpProxy) -> Self
```

明示的な [`HttpProxy`](./HttpProxy.md) 設定を適用します（環境変数解決は無効化されます）。

* **引数：**
  * `proxy: HttpProxy` — 使用するプロキシ設定
* **戻り値：** 更新された `HttpClientBuilder`

### no_proxy
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#no_proxy)

```rust
pub const fn no_proxy(mut self) -> Self
```

プロキシを使用しない設定（`ProxySelection::Disabled`）へ明示的に切り替えます。

* **引数：** なし
* **戻り値：** 更新された `HttpClientBuilder`

### proxy_from_env
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#proxy_from_env)

```rust
pub const fn proxy_from_env(mut self, enabled: bool) -> Self
```

プロセス環境変数（`HTTPS_PROXY` / `HTTP_PROXY` / `ALL_PROXY` / `NO_PROXY` および小文字版）からのプロキシ自動解決を有効または無効にします（既定 `false`）。

* **引数：**
  * `enabled: bool` — 環境変数解決を有効にする場合は `true`、無効にする場合は `false`
* **戻り値：** 更新された `HttpClientBuilder`

### retry_policy
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#retry_policy)

```rust
pub const fn retry_policy(mut self, policy: HttpRetryPolicy) -> Self
```

一時的な接続障害や `408`・`429`・`502`・`503`・`504` 応答に対する再試行ポリシー [`HttpRetryPolicy`](./HttpRetryPolicy.md) を設定します（既定 [`HttpRetryPolicy::none()`](./HttpRetryPolicy.md)）。

* **引数：**
  * `policy: HttpRetryPolicy` — リトライポリシー
* **戻り値：** 更新された `HttpClientBuilder`

### build
[コード例を見る](../../../examples/System.Net.Http/types/HttpClientBuilder.md#build)

```rust
pub fn build(self) -> HttpClient
```

ビルダーに積まれた設定と空の接続プールを `Arc` で包み、不変設定の [`HttpClient`](../HttpClient.md) インスタンスを生成します。

* **引数：** なし
* **戻り値：** [`HttpClient`](../HttpClient.md)
