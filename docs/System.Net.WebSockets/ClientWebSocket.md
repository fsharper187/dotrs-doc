[仕様トップ](../index.md) > [System.Net.WebSockets](./index.md) > ClientWebSocket ｜ [このクラスのコード例一覧へ](../../examples/System.Net.WebSockets/ClientWebSocket.md)

# ClientWebSocket

RFC 6455 準拠の同期・非同期 WebSocket クライアントです。`ws://`（平文 TCP）および `wss://`（TLS、`feature = "tls"` 必要）接続、HTTP `CONNECT` トンネルプロキシ、サブプロトコル交渉、`Ping` 受信時の自動 `Pong` 応答、[`CancellationToken`](../System.Threading/types/CancellationToken.md) による即時キャンセル、および双方向 Close ハンドシェイク／ハーフクローズ（`close_output`）をサポートしています。

* **名前空間：** `dotrs::System::Net::WebSockets`（`dotrs::prelude::ClientWebSocket` でも再公開）
* **対応する .NET 11 型：** `System.Net.WebSockets.ClientWebSocket`
* **必要な Cargo Feature：** `ws`（`wss://` 接続を利用する場合は追加で `tls` が必要）
* **実装トレイト：** `core::fmt::Debug`

```rust
pub struct ClientWebSocket { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **ファクトリ接続メソッド方式（未接続状態なし）：** .NET では `new ClientWebSocket()` 後に `Options` を設定して `ConnectAsync(Uri, CancellationToken)` を呼び出しますが、`dotrs` では接続前に [`ClientWebSocketOptions`](./types/ClientWebSocketOptions.md) を構築し、`ClientWebSocket::connect*` 静的メソッドで接続を確立したインスタンスを返します。そのため生成直後から [`state()`](#state) は [`WebSocketState::Open`](./types/WebSocketState.md) となります。
> * **メッセージ単位の高レベル送受信と自動 `Pong`：** .NET の `SendAsync` / `ReceiveAsync` は `ArraySegment<byte>` の断片単位でループ結合が必要ですが、`dotrs` では内部の [`WebSocketCodec`](./WebSocketCodec.md) がフラグメント結合と UTF-8 検証を自動実行し、[`send_text`](#send_text) / [`send_binary`](#send_binary) / [`receive`](#receive) で完結した [`WebSocketMessage`](./types/WebSocketMessage.md) 単位でやり取りします。また、既定（`auto_pong = true`）では `Ping` 受信時に自動で `Pong` を返して次のメッセージ受信を継続します。
> * **プロキシ・TLS・ALPN の厳格検証：** HTTP `CONNECT` プロキシ応答に余分な先行バイト列が含まれる場合は接続を拒否します（`HttpError::InvalidProtocol`）。また、`wss://` でサーバーが ALPN を交渉した場合は `"http/1.1"` であることを検証します（`h2` 等は拒否）。
> * **キャンセル／通信エラー時の状態遷移：** 送受信・Close 中に I/O エラー、プロトコル違反、またはキャンセルトークンによるキャンセルが発生すると、`state` は [`WebSocketState::Aborted`](./types/WebSocketState.md) へ遷移し、以降の送受信は `IoErrorKind::NotConnected` で拒否されます（なお、送信前のエンコード入力検証エラー `IoErrorKind::InvalidInput` のみ `state` を維持します）。

## メソッド一覧

### 接続確立（ハンドシェイク）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `connect` | `ConnectAsync`（同期版） | [`HttpResult<Self>`](../System.Net.Http/types/HttpError.md) | 既定オプションで `ws://` または `wss://` へ同期接続します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#connect) |
| `connect_with_options` | `ConnectAsync` + `Options`（同期版） | [`HttpResult<Self>`](../System.Net.Http/types/HttpError.md) | オプション指定付きで `ws://` または `wss://` へ同期接続します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#connect_with_options) |
| `connect_async` | `ConnectAsync` | [`HttpResult<Self>`](../System.Net.Http/types/HttpError.md) | 既定オプションで `ws://` または `wss://` へ非同期接続します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#connect_async) |
| `connect_with_options_async` | `ConnectAsync` + `Options` | [`HttpResult<Self>`](../System.Net.Http/types/HttpError.md) | オプション指定付きで `ws://` または `wss://` へ非同期接続します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#connect_with_options_async) |
| `connect_with_token_async` | `ConnectAsync(..., CancellationToken)` | [`HttpResult<Self>`](../System.Net.Http/types/HttpError.md) | キャンセルトークン監視付きで非同期接続します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#connect_with_token_async) |

### 状態・ハンドシェイク情報参照

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `state` | `State` | [`WebSocketState`](./types/WebSocketState.md) | 現在の WebSocket 接続状態を返します（`const fn`） | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#state) |
| `subprotocol` | `SubProtocol` | `Option<&str>` | サーバーと合意したサブプロトコルを返します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#subprotocol) |
| `close_status` | `CloseStatus` | [`Option<WebSocketCloseStatus>`](./types/WebSocketCloseStatus.md) | 受信した Close フレームのステータスコードを返します（`const fn`） | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#close_status) |
| `close_status_description` | `CloseStatusDescription` | `Option<&str>` | 受信した Close フレームの理由文字列を返します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#close_status_description) |
| `response_headers` | 独自拡張 | [`&HttpHeaders`](../System.Net.Http/HttpHeaders.md) | HTTP `101 Switching Protocols` 応答のヘッダー一覧を返します（`const fn`） | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#response_headers) |

### メッセージ・コントロールフレーム送信

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `send_text` | `SendAsync`（Text・同期版） | [`IoResult<()>`](../System.IO/types/IoError.md) | UTF-8 テキストメッセージを同期送信します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_text) |
| `send_text_async` | `SendAsync`（Text） | [`IoResult<()>`](../System.IO/types/IoError.md) | UTF-8 テキストメッセージを非同期送信します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_text_async) |
| `send_text_with_token_async` | `SendAsync`（Text + Token） | [`IoResult<()>`](../System.IO/types/IoError.md) | キャンセルトークン監視付きで UTF-8 テキストを非同期送信します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_text_with_token_async) |
| `send_binary` | `SendAsync`（Binary・同期版） | [`IoResult<()>`](../System.IO/types/IoError.md) | バイナリメッセージを同期送信します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_binary) |
| `send_binary_async` | `SendAsync`（Binary） | [`IoResult<()>`](../System.IO/types/IoError.md) | バイナリメッセージを非同期送信します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_binary_async) |
| `send_binary_with_token_async` | `SendAsync`（Binary + Token） | [`IoResult<()>`](../System.IO/types/IoError.md) | キャンセルトークン監視付きでバイナリを非同期送信します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_binary_with_token_async) |
| `send_ping` | 独自拡張 | [`IoResult<()>`](../System.IO/types/IoError.md) | `Ping` コントロールフレームを同期送信します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_ping) |
| `send_ping_async` | 独自拡張 | [`IoResult<()>`](../System.IO/types/IoError.md) | `Ping` コントロールフレームを非同期送信します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_ping_async) |
| `send_pong` | 独自拡張 | [`IoResult<()>`](../System.IO/types/IoError.md) | `Pong` コントロールフレームを同期送信します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_pong) |
| `send_pong_async` | 独自拡張 | [`IoResult<()>`](../System.IO/types/IoError.md) | `Pong` コントロールフレームを非同期送信します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_pong_async) |

### メッセージ受信・クローズ

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `receive` | `ReceiveAsync`（同期版） | [`IoResult<WebSocketMessage>`](../System.IO/types/IoError.md) | 次の完結したメッセージを同期受信します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#receive) |
| `receive_async` | `ReceiveAsync` | [`IoResult<WebSocketMessage>`](../System.IO/types/IoError.md) | 次の完結したメッセージを非同期受信します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#receive_async) |
| `receive_with_token_async` | `ReceiveAsync(..., CancellationToken)` | [`IoResult<WebSocketMessage>`](../System.IO/types/IoError.md) | キャンセルトークン監視付きで次のメッセージを非同期受信します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#receive_with_token_async) |
| `close` | `CloseAsync`（同期版） | [`IoResult<()>`](../System.IO/types/IoError.md) | 双方向 Close ハンドシェイクを同期完了します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#close) |
| `close_async` | `CloseAsync` | [`IoResult<()>`](../System.IO/types/IoError.md) | 双方向 Close ハンドシェイクを非同期完了します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#close_async) |
| `close_with_token_async` | `CloseAsync(..., CancellationToken)` | [`IoResult<()>`](../System.IO/types/IoError.md) | キャンセルトークン監視付きで双方向 Close を非同期完了します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#close_with_token_async) |
| `close_output` | `CloseOutputAsync`（同期版） | [`IoResult<()>`](../System.IO/types/IoError.md) | 送信側の Close フレームのみを同期送出します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#close_output) |
| `close_output_async` | `CloseOutputAsync` | [`IoResult<()>`](../System.IO/types/IoError.md) | 送信側の Close フレームのみを非同期送出します | [例](../../examples/System.Net.WebSockets/ClientWebSocket.md#close_output_async) |

---

## メソッド詳細

### connect
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#connect)

```rust
pub fn connect(uri: &str) -> HttpResult<Self>
```

既定の [`ClientWebSocketOptions::new()`](./types/ClientWebSocketOptions.md#new) を使用して `ws://` または `wss://` エンドポイントへ同期接続し、HTTP `101 Switching Protocols` ハンドシェイクを完了します。内部的には [`connect_with_options`](#connect_with_options) を呼び出します。

* **引数：**
  * `uri: &str` — 接続先 WebSocket URI（例: `"ws://127.0.0.1:8080/chat"`、`"wss://example.com/ws"`。[`Uri`](../System/Uri.md) 規則で解析）
* **戻り値：** [`HttpResult<ClientWebSocket>`](../System.Net.Http/types/HttpError.md)
* **エラー条件：**
  * `uri` の構文不正：[`HttpError::InvalidUri`](../System.Net.Http/types/HttpError.md)
  * `ws` / `wss` 以外のスキーム、または `feature = "tls"` 無効状態で `wss://` を指定した場合：[`HttpError::UnsupportedScheme`](../System.Net.Http/types/HttpError.md)
  * DNS 解決・TCP 接続・TLS ハンドシェイク・タイムアウト（既定 30 秒）失敗：[`HttpError::Io`](../System.Net.Http/types/HttpError.md)
  * サーバーが `101 Switching Protocols` 以外のステータスコードを返した場合：[`HttpError::StatusCode`](../System.Net.Http/types/HttpError.md)
  * `Upgrade` / `Connection` / `Sec-WebSocket-Accept` / `Sec-WebSocket-Extensions` / `Sec-WebSocket-Protocol` の検証失敗：[`HttpError::InvalidProtocol`](../System.Net.Http/types/HttpError.md)

### connect_with_options
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#connect_with_options)

```rust
pub fn connect_with_options(
    uri: &str,
    options: &ClientWebSocketOptions,
) -> HttpResult<Self>
```

指定した [`ClientWebSocketOptions`](./types/ClientWebSocketOptions.md)（サブプロトコル、カスタムヘッダー、タイムアウト、フレーム制限、`auto_pong`、プロキシ、TLS 設定）を用いて `ws://` または `wss://` へ同期接続します。HTTP `101` 応答と同一パケットで到着したサーバーの初期プッシュフレーム先読みバイト列も内部 [`WebSocketCodec`](./WebSocketCodec.md) へ引き継がれます。

* **引数：**
  * `uri: &str` — 接続先 WebSocket URI
  * `options: &ClientWebSocketOptions` — 接続オプション
* **戻り値：** [`HttpResult<ClientWebSocket>`](../System.Net.Http/types/HttpError.md)
* **エラー条件：** [`connect`](#connect) と同一のハンドシェイクエラーに加え、プロキシ `CONNECT` 応答の非 2xx ステータス（`HttpError::StatusCode`）や先行バイト混入（`HttpError::InvalidProtocol`）、TLS の非 `http/1.1` ALPN（`HttpError::InvalidProtocol`）を返します

### connect_async
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#connect_async)

```rust
pub async fn connect_async(uri: &str) -> HttpResult<Self>
```

既定の [`ClientWebSocketOptions::new()`](./types/ClientWebSocketOptions.md#new) を使用して `ws://` または `wss://` へ非同期接続します。

* **引数：**
  * `uri: &str` — 接続先 WebSocket URI
* **戻り値：** [`HttpResult<ClientWebSocket>`](../System.Net.Http/types/HttpError.md)
* **エラー条件：** [`connect`](#connect) と同じ条件でエラーを返します

### connect_with_options_async
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#connect_with_options_async)

```rust
pub async fn connect_with_options_async(
    uri: &str,
    options: &ClientWebSocketOptions,
) -> HttpResult<Self>
```

指定した [`ClientWebSocketOptions`](./types/ClientWebSocketOptions.md) を用いて `ws://` または `wss://` へ非同期接続します。

* **引数：**
  * `uri: &str` — 接続先 WebSocket URI
  * `options: &ClientWebSocketOptions` — 接続オプション
* **戻り値：** [`HttpResult<ClientWebSocket>`](../System.Net.Http/types/HttpError.md)
* **エラー条件：** [`connect_with_options`](#connect_with_options) と同じ条件でエラーを返します

### connect_with_token_async
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#connect_with_token_async)

```rust
pub async fn connect_with_token_async(
    uri: &str,
    options: &ClientWebSocketOptions,
    token: &CancellationToken,
) -> HttpResult<Self>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながら、DNS 名前解決・TCP 接続・プロキシ `CONNECT`・TLS ハンドシェイク・HTTP Upgrade を非同期実行します。

* **引数：**
  * `uri: &str` — 接続先 WebSocket URI
  * `options: &ClientWebSocketOptions` — 接続オプション
  * `token: &CancellationToken` — キャンセル監視用トークン
* **戻り値：** [`HttpResult<ClientWebSocket>`](../System.Net.Http/types/HttpError.md)
* **エラー条件：** [`connect_with_options`](#connect_with_options) のエラーに加え、`token` が事前または処理中にキャンセルされた場合は [`HttpError::Io`](../System.Net.Http/types/HttpError.md)（`IoErrorKind::OperationCanceled`、`err.is_canceled() == true`）を返します

### state
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#state)

```rust
pub const fn state(&self) -> WebSocketState
```

現在の WebSocket 接続状態を返します。

* **引数：** なし
* **戻り値：** [`WebSocketState`](./types/WebSocketState.md)

### subprotocol
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#subprotocol)

```rust
pub fn subprotocol(&self) -> Option<&str>
```

ハンドシェイクの `101 Switching Protocols` 応答でサーバーと合意したサブプロトコル名（`Sec-WebSocket-Protocol`）を返します。

* **引数：** なし
* **戻り値：** 合意された場合は `Some(&str)`、サブプロトコル未使用または未返却の場合は `None`

### close_status
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#close_status)

```rust
pub const fn close_status(&self) -> Option<WebSocketCloseStatus>
```

相手側から Close フレームを受信した際に記録されたステータスコードを返します。

* **引数：** なし
* **戻り値：** Close フレーム未受信時は `None`、受信済み時は [`Some(WebSocketCloseStatus)`](./types/WebSocketCloseStatus.md)（相手側が空ペイロードの Close フレームを送ってきた場合は `Some(WebSocketCloseStatus::Empty)`）

### close_status_description
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#close_status_description)

```rust
pub fn close_status_description(&self) -> Option<&str>
```

相手側から受信した Close フレームに含まれていた UTF-8 理由文字列を返します。

* **引数：** なし
* **戻り値：** 理由文字列付き Close フレームを受信した場合は `Some(&str)`（空文字列の場合は `Some("")`）、未受信または空 Close フレーム受信時は `None`

### response_headers
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#response_headers)

```rust
pub const fn response_headers(&self) -> &HttpHeaders
```

ハンドシェイク完了時の HTTP `101 Switching Protocols` 応答に含まれていたレスポンスヘッダー群への参照を返します。

* **引数：** なし
* **戻り値：** [`&HttpHeaders`](../System.Net.Http/HttpHeaders.md)

### send_text
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_text)

```rust
pub fn send_text(&mut self, text: &str) -> IoResult<()>
```

UTF-8 文字列 `text` をマスク付き単一テキストフレームとして同期送信し、ソケットをフラッシュします。

* **引数：**
  * `text: &str` — 送信する UTF-8 テキスト
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：**
  * `state` が `Open` または `CloseReceived` 以外の場合：[`IoErrorKind::NotConnected`](../System.IO/types/IoError.md)
  * 書き込み／フラッシュに失敗した場合：OS または TLS の [`IoError`](../System.IO/types/IoError.md) を返し、`state` を `Aborted` へ遷移させます

### send_text_async
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_text_async)

```rust
pub async fn send_text_async(&mut self, text: &str) -> IoResult<()>
```

UTF-8 文字列 `text` をマスク付き単一テキストフレームとして非同期送信します。

* **引数：**
  * `text: &str` — 送信する UTF-8 テキスト
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** [`send_text`](#send_text) と同じ条件でエラーを返します

### send_text_with_token_async
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_text_with_token_async)

```rust
pub async fn send_text_with_token_async(
    &mut self,
    text: &str,
    token: &CancellationToken,
) -> IoResult<()>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながら UTF-8 文字列 `text` を非同期送信します。

* **引数：**
  * `text: &str` — 送信する UTF-8 テキスト
  * `token: &CancellationToken` — キャンセル監視用トークン
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** [`send_text`](#send_text) のエラーに加え、`token` キャンセル時は [`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md) を返し、`state` を `Aborted` へ遷移させます

### send_binary
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_binary)

```rust
pub fn send_binary(&mut self, data: &[u8]) -> IoResult<()>
```

任意のバイナリデータ `data` をマスク付き単一バイナリフレームとして同期送信し、ソケットをフラッシュします。

* **引数：**
  * `data: &[u8]` — 送信するバイナリスライス
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** [`send_text`](#send_text) と同じ条件でエラーを返します

### send_binary_async
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_binary_async)

```rust
pub async fn send_binary_async(&mut self, data: &[u8]) -> IoResult<()>
```

任意のバイナリデータ `data` をマスク付き単一バイナリフレームとして非同期送信します。

* **引数：**
  * `data: &[u8]` — 送信するバイナリスライス
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** [`send_text`](#send_text) と同じ条件でエラーを返します

### send_binary_with_token_async
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_binary_with_token_async)

```rust
pub async fn send_binary_with_token_async(
    &mut self,
    data: &[u8],
    token: &CancellationToken,
) -> IoResult<()>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながらバイナリデータ `data` を非同期送信します。

* **引数：**
  * `data: &[u8]` — 送信するバイナリスライス
  * `token: &CancellationToken` — キャンセル監視用トークン
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** [`send_text_with_token_async`](#send_text_with_token_async) と同じ条件でエラーを返します

### send_ping
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_ping)

```rust
pub fn send_ping(&mut self, payload: &[u8]) -> IoResult<()>
```

`Ping` コントロールフレームを同期送信します。

* **引数：**
  * `payload: &[u8]` — アプリケーションデータ（0〜125 バイト）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：**
  * `payload.len() > 125` の場合：[`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)
  * `state` が送信不可または I/O 失敗時：[`send_text`](#send_text) と同様

### send_ping_async
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_ping_async)

```rust
pub async fn send_ping_async(&mut self, payload: &[u8]) -> IoResult<()>
```

`Ping` コントロールフレームを非同期送信します。

* **引数：**
  * `payload: &[u8]` — アプリケーションデータ（0〜125 バイト）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** [`send_ping`](#send_ping) と同じ条件でエラーを返します

### send_pong
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_pong)

```rust
pub fn send_pong(&mut self, payload: &[u8]) -> IoResult<()>
```

`Pong` コントロールフレームを同期送信します。`ClientWebSocketOptions::with_auto_pong(false)` を指定して `Ping` を手動応答したい場合や、単方向ハートビートとして `Pong` を送信したい場合に使用します。

* **引数：**
  * `payload: &[u8]` — アプリケーションデータ（0〜125 バイト。受信した `Ping` への応答では同一ペイロードをエコーします）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** [`send_ping`](#send_ping) と同じ条件でエラーを返します

### send_pong_async
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#send_pong_async)

```rust
pub async fn send_pong_async(&mut self, payload: &[u8]) -> IoResult<()>
```

`Pong` コントロールフレームを非同期送信します。

* **引数：**
  * `payload: &[u8]` — アプリケーションデータ（0〜125 バイト）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** [`send_ping`](#send_ping) と同じ条件でエラーを返します

### receive
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#receive)

```rust
pub fn receive(&mut self) -> IoResult<WebSocketMessage>
```

次の完結した [`WebSocketMessage`](./types/WebSocketMessage.md) を同期受信します。`auto_pong` が有効（既定）な状態で `Ping` フレームを受信した場合、送信可能状態（`Open` または `CloseReceived`）であれば同一ペイロードの `Pong` を自動送信し、次のメッセージ受信を継続します。`Close` フレームを受信した場合は [`close_status`](#close_status) と [`close_status_description`](#close_status_description) を記録し、`state` を `CloseSent -> Closed` または `Open -> CloseReceived` へ遷移させて `WebSocketMessage::Close(...)` を返します（`Closed` 遷移時はベストエフォートの TLS シャットダウンも実行します）。

* **引数：** なし
* **戻り値：** [`IoResult<WebSocketMessage>`](../System.IO/types/IoError.md)
* **エラー条件：**
  * `state` が `Open` または `CloseSent` 以外の場合：[`IoErrorKind::NotConnected`](../System.IO/types/IoError.md)
  * `Close` フレーム受信前に接続が EOF（0 バイト読み取り）で切断された場合：[`IoErrorKind::UnexpectedEof`](../System.IO/types/IoError.md)（`state` は `Aborted` へ遷移）
  * プロトコル違反・フレーム上限超過・不正 UTF-8・その他 I/O エラー時：[`IoErrorKind::InvalidData`](../System.IO/types/IoError.md) / [`IoErrorKind::InvalidUtf8`](../System.IO/types/IoError.md) 等を返し、`state` を `Aborted` へ遷移させます

### receive_async
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#receive_async)

```rust
pub async fn receive_async(&mut self) -> IoResult<WebSocketMessage>
```

次の完結した [`WebSocketMessage`](./types/WebSocketMessage.md) を非同期受信します（`auto_pong` や `Close` 受信時の状態遷移は [`receive`](#receive) と同一です）。

* **引数：** なし
* **戻り値：** [`IoResult<WebSocketMessage>`](../System.IO/types/IoError.md)
* **エラー条件：** [`receive`](#receive) と同じ条件でエラーを返します

### receive_with_token_async
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#receive_with_token_async)

```rust
pub async fn receive_with_token_async(
    &mut self,
    token: &CancellationToken,
) -> IoResult<WebSocketMessage>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながら次の [`WebSocketMessage`](./types/WebSocketMessage.md) を非同期受信します。

* **引数：**
  * `token: &CancellationToken` — キャンセル監視用トークン
* **戻り値：** [`IoResult<WebSocketMessage>`](../System.IO/types/IoError.md)
* **エラー条件：** [`receive`](#receive) のエラーに加え、`token` キャンセル時は [`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md) を返し、`state` を `Aborted` へ遷移させます

### close
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#close)

```rust
pub fn close(&mut self, status: WebSocketCloseStatus, description: &str) -> IoResult<()>
```

双方向 WebSocket Close ハンドシェイクを同期完了します。すでに `Closed` の場合は即座に `Ok(())` を返します。`Open` の場合は Close フレームを送出して `CloseSent` へ遷移し、相手側からの Close フレーム（または未解析残余バイトなしの Clean EOF）を受け取るまで後続フレームをドレインして `Closed` へ遷移します。`CloseReceived`（相手側が先に Close 済み）の場合は自側の Close フレームを送出して即座に `Closed`（および TLS シャットダウン）へ遷移します。

* **引数：**
  * `status: WebSocketCloseStatus` — 送信する Close ステータスコード（`WebSocketCloseStatus::Empty` かつ `description` が空文字の場合はペイロード 0 バイトの空 Close フレームとして送信されます）
  * `description: &str` — UTF-8 理由文字列（ステータス 2 バイトとの合計で `125` バイト以下、すなわち `description.len() <= 123`）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：**
  * `state` が `Connecting` または `Aborted` の場合：[`IoErrorKind::NotConnected`](../System.IO/types/IoError.md)
  * 無効な Close ステータスコードまたは `description` が `123` バイト超過の場合：[`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)
  * ドレイン中の通信エラーや途中フレームでの予期しない EOF 時：エラーを返し、`state` を `Aborted` へ遷移させます

### close_async
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#close_async)

```rust
pub async fn close_async(
    &mut self,
    status: WebSocketCloseStatus,
    description: &str,
) -> IoResult<()>
```

双方向 WebSocket Close ハンドシェイクを非同期完了します。状態遷移およびエラー挙動は [`close`](#close) と同一です。

* **引数：**
  * `status: WebSocketCloseStatus` — Close ステータスコード
  * `description: &str` — UTF-8 理由文字列
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** [`close`](#close) と同じ条件でエラーを返します

### close_with_token_async
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#close_with_token_async)

```rust
pub async fn close_with_token_async(
    &mut self,
    status: WebSocketCloseStatus,
    description: &str,
    token: &CancellationToken,
) -> IoResult<()>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながら双方向 Close ハンドシェイクを非同期完了します。相手側の Close 応答が返らない場合にタイムアウト等で待機を中断する用途に適しています。

* **引数：**
  * `status: WebSocketCloseStatus` — Close ステータスコード
  * `description: &str` — UTF-8 理由文字列
  * `token: &CancellationToken` — キャンセル監視用トークン
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** [`close`](#close) のエラーに加え、`token` キャンセル時は [`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md) を返し、`state` を `Aborted` へ遷移させます

### close_output
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#close_output)

```rust
pub fn close_output(&mut self, status: WebSocketCloseStatus, description: &str) -> IoResult<()>
```

自側（送信方向）の Close フレームのみを同期送出し、相手側 Close フレームの到着を待たずに戻ります（ハーフクローズ）。`Open` から呼び出した場合は `state` が `CloseSent` へ遷移するため、以降の送信は不可となりますが、相手側が Close を返すまでの残余メッセージは引き続き [`receive`](#receive) 等で受信できます。すでに相手側から Close 受信済み（`CloseReceived`）の場合は `Closed` へ遷移し、TLS シャットダウンを実行します。

* **引数：**
  * `status: WebSocketCloseStatus` — Close ステータスコード
  * `description: &str` — UTF-8 理由文字列
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：**
  * `state` が `Open` または `CloseReceived` 以外の場合：[`IoErrorKind::NotConnected`](../System.IO/types/IoError.md)
  * 無効な Close ステータスコードや理由文字列長超過時：[`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)
  * 書き込み失敗時：[`IoError`](../System.IO/types/IoError.md) を返し、`state` を `Aborted` へ遷移させます

### close_output_async
[コード例を見る](../../examples/System.Net.WebSockets/ClientWebSocket.md#close_output_async)

```rust
pub async fn close_output_async(
    &mut self,
    status: WebSocketCloseStatus,
    description: &str,
) -> IoResult<()>
```

自側（送信方向）の Close フレームのみを非同期送出します。状態遷移およびエラー挙動は [`close_output`](#close_output) と同一です。

* **引数：**
  * `status: WebSocketCloseStatus` — Close ステータスコード
  * `description: &str` — UTF-8 理由文字列
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** [`close_output`](#close_output) と同じ条件でエラーを返します
