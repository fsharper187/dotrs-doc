[仕様トップ](../../index.md) > [System.Net.WebSockets](../index.md) > ClientWebSocketOptions ｜ [この型のコード例一覧へ](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md)

# ClientWebSocketOptions

[`ClientWebSocket`](../ClientWebSocket.md) の接続確立・HTTP Upgrade ヘッダー・サブプロトコル交渉・フレーム上限・自動 `Pong`・プロキシ・TLS 設定を保持する構成オプション構造体です。

* **名前空間：** `dotrs::System::Net::WebSockets`（`dotrs::prelude::ClientWebSocketOptions` でも再公開）
* **対応する .NET 11 型：** `System.Net.WebSockets.ClientWebSocketOptions`
* **必要な Cargo Feature：** `ws`（`with_tls_config` および `danger_accept_invalid_certs` は追加で `tls` が必要）
* **導出・実装トレイト：** `Clone`, `Debug`, `Default`

```rust
#[derive(Clone, Debug)]
pub struct ClientWebSocketOptions { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **可変参照セッタと所有権ビルダーの両立：** `ClientWebSocket` インスタンス生成後に `.Options` プロパティを変更する .NET 方式ではなく、接続前に `ClientWebSocketOptions` を構築して [`ClientWebSocket::connect_with_options`](../ClientWebSocket.md#connect_with_options) 等へ渡す設計です。サブプロトコルとヘッダー設定では `&mut self` 版（`add_subprotocol` / `set_header`）と所有権チェーン版（`with_subprotocol` / `with_header`）の双方を提供しています。
> * **既定値：** 接続タイムアウトは `Some(Duration::from_secs(30))`、自動 `Pong` 応答は `true`、フレーム制限は [`WebSocketFrameOptions::new()`](./WebSocketFrameTypes.md#websocketframeoptions_new)（1 フレーム 4 MiB / 1 メッセージ 16 MiB）、プロキシ解決は無効（`Disabled`）です。
> * **予約ヘッダー上書き禁止とトークン検証：** `Host` / `Upgrade` / `Connection` / `Sec-WebSocket-Key` / `Sec-WebSocket-Version` / `Sec-WebSocket-Protocol` を `set_header` / `with_header` で設定しようとすると `HttpError::InvalidHeader` で拒否されます。また、`add_subprotocol` / `with_subprotocol` は HTTP トークン文字のみを許可し、重複登録を自動で排除します。
> * **タイムアウト指定の型：** .NET の `TimeSpan` ではなく、Rust 標準の `core::time::Duration`（`Option<Duration>`）を使用します（日時の考え方については [`TimeSpan`](../../System/TimeSpan.md) も参照）。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `ClientWebSocket.Options` 初期化 | `Self` | 既定値で新しい `ClientWebSocketOptions` を生成します | [例](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#new) |
| `add_subprotocol` | `AddSubProtocol` | [`HttpResult<&mut Self>`](../../System.Net.Http/types/HttpError.md) | 交渉するサブプロトコル（`Sec-WebSocket-Protocol`）を追加します | [例](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#add_subprotocol) |
| `with_subprotocol` | `AddSubProtocol`（ビルダー） | [`HttpResult<Self>`](../../System.Net.Http/types/HttpError.md) | 交渉するサブプロトコルを追加して自身を返します | [例](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_subprotocol) |
| `set_header` | `SetRequestHeader` | [`HttpResult<&mut Self>`](../../System.Net.Http/types/HttpError.md) | ハンドシェイク時のカスタム HTTP ヘッダーを設定します | [例](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#set_header) |
| `with_header` | `SetRequestHeader`（ビルダー） | [`HttpResult<Self>`](../../System.Net.Http/types/HttpError.md) | カスタム HTTP ヘッダーを設定して自身を返します | [例](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_header) |
| `with_connect_timeout` | `KeepAliveInterval` / 接続タイムアウト相当 | `Self` | TCP およびハンドシェイクの接続タイムアウトを設定します（`const fn`） | [例](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_connect_timeout) |
| `with_frame_options` | 独自拡張 | `Self` | WebSocket フレーム／メッセージの最大サイズ制限を設定します（`const fn`） | [例](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_frame_options) |
| `with_auto_pong` | 独自拡張 | `Self` | `Ping` 受信時の自動 `Pong` 応答の有効／無効を設定します（`const fn`） | [例](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_auto_pong) |
| `with_proxy` | `Proxy` | `Self` | 使用する HTTP `CONNECT` プロキシを明示設定します | [例](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_proxy) |
| `with_proxy_from_env` | `UseDefaultCredentials` / 環境プロキシ | `Self` | 環境変数（`HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY`）からのプロキシ解決を有効化します（`const fn`） | [例](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_proxy_from_env) |
| `with_tls_config` | `ClientCertificates` / `RemoteCertificateValidationCallback` 相当 | `Self` | `wss://` 接続で使用する TLS クライアント設定を指定します（`feature = "tls"`） | [例](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_tls_config) |
| `danger_accept_invalid_certs` | 証明書検証スキップ相当 | `Self` | `wss://` 接続で自己署名等の未信頼証明書を許可します（`feature = "tls"`） | [例](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#danger_accept_invalid_certs) |

## メソッド詳細

### new
[コード例を見る](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#new)

```rust
pub fn new() -> Self
```

既定設定で `ClientWebSocketOptions` を生成します。`Default::default()` と同等の挙動です。

* **引数：** なし
* **戻り値：** 既定値が設定された `ClientWebSocketOptions`（`connect_timeout = Some(30秒)`、`auto_pong = true`、フレーム上限 `4 MiB` / メッセージ上限 `16 MiB`、プロキシ無効）

### add_subprotocol
[コード例を見る](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#add_subprotocol)

```rust
pub fn add_subprotocol(&mut self, protocol: &str) -> HttpResult<&mut Self>
```

WebSocket Upgrade ハンドシェイクの `Sec-WebSocket-Protocol` ヘッダーでサーバーへ提示するサブプロトコル候補を追加します。同一トークンが既に登録されている場合は重複追加せず順序を維持します。

* **引数：**
  * `protocol: &str` — RFC 9110 トークン文字で構成されるサブプロトコル名（例: `"chat.v1"`）
* **戻り値：** [`HttpResult<&mut Self>`](../../System.Net.Http/types/HttpError.md)
* **エラー条件：** `protocol` が空文字列、空白・カンマ・改行などの非トークン文字を含む場合は [`HttpError::InvalidHeader`](../../System.Net.Http/types/HttpError.md) を返します

### with_subprotocol
[コード例を見る](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_subprotocol)

```rust
pub fn with_subprotocol(mut self, protocol: &str) -> HttpResult<Self>
```

[`add_subprotocol`](#add_subprotocol) を呼び出し、成功時に所有権付きの `Self` を返すビルダー形式のメソッドです。

* **引数：**
  * `protocol: &str` — 追加するサブプロトコル名
* **戻り値：** [`HttpResult<ClientWebSocketOptions>`](../../System.Net.Http/types/HttpError.md)
* **エラー条件：** `add_subprotocol` と同様に、不正なトークン形式の場合は [`HttpError::InvalidHeader`](../../System.Net.Http/types/HttpError.md) を返します

### set_header
[コード例を見る](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#set_header)

```rust
pub fn set_header(&mut self, name: &str, value: &str) -> HttpResult<&mut Self>
```

HTTP Upgrade リクエストに付与するカスタム HTTP ヘッダーを設定します（同一ヘッダー名が既存の場合は上書きされます）。

* **引数：**
  * `name: &str` — HTTP ヘッダー名
  * `value: &str` — HTTP ヘッダー値
* **戻り値：** [`HttpResult<&mut Self>`](../../System.Net.Http/types/HttpError.md)
* **エラー条件：**
  * WebSocket プロトコル予約ヘッダー（`Host`, `Upgrade`, `Connection`, `Sec-WebSocket-Key`, `Sec-WebSocket-Version`, `Sec-WebSocket-Protocol`：大文字小文字不問）を指定した場合：[`HttpError::InvalidHeader`](../../System.Net.Http/types/HttpError.md)
  * ヘッダー名・値に改行や制御文字等の不正文字が含まれる場合：[`HttpError::InvalidHeader`](../../System.Net.Http/types/HttpError.md)

### with_header
[コード例を見る](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_header)

```rust
pub fn with_header(mut self, name: &str, value: &str) -> HttpResult<Self>
```

[`set_header`](#set_header) を呼び出し、成功時に所有権付きの `Self` を返すビルダー形式のメソッドです。

* **引数：**
  * `name: &str` — HTTP ヘッダー名
  * `value: &str` — HTTP ヘッダー値
* **戻り値：** [`HttpResult<ClientWebSocketOptions>`](../../System.Net.Http/types/HttpError.md)
* **エラー条件：** `set_header` と同様に予約ヘッダーまたは不正ヘッダー文字に対して [`HttpError::InvalidHeader`](../../System.Net.Http/types/HttpError.md) を返します

### with_connect_timeout
[コード例を見る](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_connect_timeout)

```rust
pub const fn with_connect_timeout(mut self, timeout: Option<Duration>) -> Self
```

DNS 解決後の TCP 接続からプロキシ `CONNECT`・TLS ハンドシェイク・HTTP `101` Upgrade 応答完了までの全体デッドラインタイムアウトを設定します。ハンドシェイク完了後、ソケットの読み書きタイムアウトは `None`（無期限）へリセットされます。

* **引数：**
  * `timeout: Option<Duration>` — 接続タイムアウト時間（`None` で無期限）
* **戻り値：** 更新された `ClientWebSocketOptions`
* **境界挙動：** `Some(Duration::ZERO)` を指定して接続した場合、接続処理開始時に即座にタイムアウトエラー（`HttpError::Io` / `IoErrorKind::TimedOut`）となります

### with_frame_options
[コード例を見る](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_frame_options)

```rust
pub const fn with_frame_options(mut self, options: WebSocketFrameOptions) -> Self
```

内部で使用する [`WebSocketCodec`](../WebSocketCodec.md) のフレーム／メッセージ最大バイト数制限を設定します。

* **引数：**
  * `options: WebSocketFrameOptions` — フレームおよびメッセージサイズ上限設定（[`WebSocketFrameOptions`](./WebSocketFrameTypes.md) 参照）
* **戻り値：** 更新された `ClientWebSocketOptions`

### with_auto_pong
[コード例を見る](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_auto_pong)

```rust
pub const fn with_auto_pong(mut self, enabled: bool) -> Self
```

[`ClientWebSocket::receive`](../ClientWebSocket.md#receive) 系メソッドで `Ping` フレームを受信した際、同じペイロードで `Pong` を自動返信して次のメッセージ受信を継続するかどうかを設定します。

* **引数：**
  * `enabled: bool` — `true` で自動 `Pong` 返信（既定）、`false` で `WebSocketMessage::Ping` をそのまま呼び出し元へ返却
* **戻り値：** 更新された `ClientWebSocketOptions`

### with_proxy
[コード例を見る](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_proxy)

```rust
pub fn with_proxy(mut self, proxy: HttpProxy) -> Self
```

使用する HTTP `CONNECT` トンネルプロキシを明示的に設定します（環境変数からの自動解決より優先されます）。

* **引数：**
  * `proxy: HttpProxy` — [`HttpProxy`](../../System.Net.Http/types/HttpProxy.md) インスタンス（バイパス設定・Basic 認証情報を含む）
* **戻り値：** 更新された `ClientWebSocketOptions`
* **境界挙動：** `proxy` の `NO_PROXY` バイパス条件に宛先が一致する場合は直接接続されます。また、プロキシ使用時はプロキシ認証ヘッダーがターゲット WebSocket サーバーへ漏洩しないよう、Upgrade リクエストから `Proxy-Authorization` が自動で除外されます

### with_proxy_from_env
[コード例を見る](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_proxy_from_env)

```rust
pub const fn with_proxy_from_env(mut self, enabled: bool) -> Self
```

環境変数（`HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY` および小文字版）からのプロキシ自動解決を有効または無効にします。

* **引数：**
  * `enabled: bool` — `true` で環境変数からの解決を有効化、`false` で無効化（既定）
* **戻り値：** 更新された `ClientWebSocketOptions`

### with_tls_config
[コード例を見る](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#with_tls_config)

```rust
#[cfg(feature = "tls")]
pub fn with_tls_config(mut self, config: TlsClientConfig) -> Self
```

`wss://` 接続時に使用する TLS クライアント構成（カスタムルート CA 証明書・クライアント証明書 mTLS・プロトコルバージョン等）を設定します。

* **引数：**
  * `config: TlsClientConfig` — [`TlsClientConfig`](../../System.Net.Security/types/TlsClientConfig.md) インスタンス
* **戻り値：** 更新された `ClientWebSocketOptions`
* **境界挙動：** `feature = "tls"` が有効な場合のみコンパイルされます

### danger_accept_invalid_certs
[コード例を見る](../../../examples/System.Net.WebSockets/types/ClientWebSocketOptions.md#danger_accept_invalid_certs)

```rust
#[cfg(feature = "tls")]
pub fn danger_accept_invalid_certs(mut self, accept: bool) -> Self
```

`wss://` 接続時に自己署名証明書やホスト名不一致などの未信頼 TLS 証明書を検証エラーにせず受け入れるかどうかを設定します。テストおよびローカル開発環境専用です。

* **引数：**
  * `accept: bool` — `true` で証明書検証をバイパス、`false` で通常の厳格検証
* **戻り値：** 更新された `ClientWebSocketOptions`
* **境界挙動：** 本番環境での利用は中間者攻撃（MITM）に対して脆弱になるため避けてください。`feature = "tls"` が有効な場合のみコンパイルされます
