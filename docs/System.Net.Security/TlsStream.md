[仕様トップ](../index.md) > [System.Net.Security](./index.md) > TlsStream ｜ [このクラスのコード例一覧へ](../../examples/System.Net.Security/TlsStream.md)

# TlsStream

OS 標準 TLS（Windows Schannel / Linux OpenSSL）を用いて任意の基盤ストリーム `S` 上で TLS 暗号化通信を行うストリーム型です。既定の型引数は `S = TcpStream` であり、同期（[`Read`](../System.IO/types/Read.md)・[`Write`](../System.IO/types/Write.md)）および非同期（[`AsyncRead`](../System.IO/types/AsyncRead.md)・[`AsyncWrite`](../System.IO/types/AsyncWrite.md)）の両方の入出力トレイトを実装しています。

* **名前空間：** `dotrs::System::Net::Security`（`dotrs::prelude::TlsStream` でも再公開）
* **対応する .NET 11 型：** `System.Net.Security.SslStream`
* **必要な Cargo Feature：** `tls`（`net` を含む）
* **実装トレイト：** `core::fmt::Debug`（`S: Debug` の場合）、[`Read`](../System.IO/types/Read.md)（`S: Read + Write`）、[`Write`](../System.IO/types/Write.md)（`S: Read + Write`）、[`AsyncRead`](../System.IO/types/AsyncRead.md)（`S: AsyncRead + AsyncWrite`）、[`AsyncWrite`](../System.IO/types/AsyncWrite.md)（`S: AsyncRead + AsyncWrite`）

```rust
pub struct TlsStream<S = TcpStream> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **静的メソッドによるハンドシェイク後の構築：** .NET の `SslStream` は未認証状態でインスタンス化してから `AuthenticateAsClient` / `AuthenticateAsServer` を呼び出しますが、`dotrs` の `TlsStream<S>` は [`connect`](#connect) / [`connect_with_config`](#connect_with_config) / [`accept`](#accept)（および各 `*_async`）がハンドシェイクを完了してから `TlsStream<S>` を返すため、未認証のまま読み書きしてしまう状態を型レベルで防止します。
> * **設定・認証結果の分離：** クライアント認証設定は [`TlsClientConfig`](./types/TlsClientConfig.md)、サーバー認証設定は [`TlsServerConfig`](./types/TlsServerConfig.md) として独立しており、外部からのホスト名検証（SNI）は既定で有効化されます。`TlsStream` 自体は `negotiated_protocol`・`negotiated_alpn`・`peer_certificate_present` による交渉結果の参照と、基盤ストリームアクセス（`get_ref` / `get_mut` / `into_inner`）を提供します。
> * **明示的な TLS シャットダウン（`shutdown_tls` / `shutdown_tls_async`）：** .NET の `ShutdownAsync()` に相当する `close_notify` アラート送信を [`shutdown_tls`](#shutdown_tls) / [`shutdown_tls_async`](#shutdown_tls_async) として提供します。送信後は二重送信を無視して `Ok(())` を返し、以降の書き込み系呼び出し（`write` / `write_async`）は [`IoErrorKind::NotConnected`](../System.IO/types/IoError.md) を返します。
> * **`S: Read + Write` および `S: AsyncRead + AsyncWrite` 制約：** TLS ハンドシェイク・再ネゴシエーション・暗号化読み取りの双方で送受信が発生するため、同期トレイト実装には `S: Read + Write`、非同期トレイト実装には `S: AsyncRead + AsyncWrite` を要求します。

## 実装トレイト一覧

| トレイト | 条件 | 提供メソッド / 備考 |
| :--- | :--- | :--- |
| `core::fmt::Debug` | `S: fmt::Debug` | `stream`, `protocol`, `read_closed`, `write_closed` を出力します |
| [`Read`](../System.IO/types/Read.md) | `S: Read + Write` | `read`（およびデフォルト実装 `read_exact`, `read_to_end`, `read_to_string`, `take`） |
| [`Write`](../System.IO/types/Write.md) | `S: Read + Write` | `write`, `flush`（およびデフォルト実装 `write_all`） |
| [`AsyncRead`](../System.IO/types/AsyncRead.md) | `S: AsyncRead + AsyncWrite` | `read_async`（およびデフォルト実装 `read_exact_async`, `read_to_end_async`, `read_to_string_async`） |
| [`AsyncWrite`](../System.IO/types/AsyncWrite.md) | `S: AsyncRead + AsyncWrite` | `write_async`, `flush_async`（およびデフォルト実装 `write_all_async`） |

## メソッド一覧

### セッション状態確認・内部ストリーム操作（`impl<S> TlsStream<S>`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `negotiated_protocol` | `SslStream.SslProtocol` | `Option<SslProtocols>` | 確立された TLS プロトコルバージョンを返します | [例](../../examples/System.Net.Security/TlsStream.md#negotiated_protocol) |
| `negotiated_alpn` | `SslStream.NegotiatedApplicationProtocol` | `Option<&[u8]>` | ネゴシエートされた ALPN 識別子をバイトスライスで返します | [例](../../examples/System.Net.Security/TlsStream.md#negotiated_alpn) |
| `negotiated_alpn_str` | `SslStream.NegotiatedApplicationProtocol`（文字列化） | `Option<&str>` | ネゴシエートされた ALPN 識別子を UTF-8 文字列として返します | [例](../../examples/System.Net.Security/TlsStream.md#negotiated_alpn_str) |
| `peer_certificate_present` | `SslStream.RemoteCertificate != null` | `bool` | ピアから証明書が提示され検証済みかを返します | [例](../../examples/System.Net.Security/TlsStream.md#peer_certificate_present) |
| `get_ref` | `SslStream.InnerStream` | `&S` | 基盤ストリームへの不変参照を返します（`const fn`） | [例](../../examples/System.Net.Security/TlsStream.md#get_ref) |
| `get_mut` | `SslStream.InnerStream` | `&mut S` | 基盤ストリームへの可変参照を返します | [例](../../examples/System.Net.Security/TlsStream.md#get_mut) |
| `into_inner` | `SslStream` 解体相当 | `S` | `TlsStream` を消費して基盤ストリームを取り出します | [例](../../examples/System.Net.Security/TlsStream.md#into_inner) |

### 同期接続・待受・シャットダウン（`impl<S: Read + Write> TlsStream<S>`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `connect` | `SslStream.AuthenticateAsClient(string)` | [`IoResult<Self>`](../System.IO/types/IoError.md) | 既定設定（OS ルート証明書＋SNI 検証有効）でクライアントハンドシェイクを実行します | [例](../../examples/System.Net.Security/TlsStream.md#connect) |
| `connect_with_config` | `SslStream.AuthenticateAsClient(SslClientAuthenticationOptions)` | [`IoResult<Self>`](../System.IO/types/IoError.md) | [`TlsClientConfig`](./types/TlsClientConfig.md) を指定してクライアントハンドシェイクを実行します | [例](../../examples/System.Net.Security/TlsStream.md#connect_with_config) |
| `accept` | `SslStream.AuthenticateAsServer(SslServerAuthenticationOptions)` | [`IoResult<Self>`](../System.IO/types/IoError.md) | [`TlsServerConfig`](./types/TlsServerConfig.md) を用いてサーバー側ハンドシェイクを受け入れます | [例](../../examples/System.Net.Security/TlsStream.md#accept) |
| `shutdown_tls` | `SslStream.ShutdownAsync`（同期相当） | [`IoResult<()>`](../System.IO/types/IoError.md) | TLS `close_notify` アラートを送信して書き込み側セッションを終了します | [例](../../examples/System.Net.Security/TlsStream.md#shutdown_tls) |

### 非同期接続・待受・シャットダウン（`impl<S: AsyncRead + AsyncWrite> TlsStream<S>`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `connect_async` | `SslStream.AuthenticateAsClientAsync(string)` | [`IoResult<Self>`](../System.IO/types/IoError.md) | 既定設定で非同期 TLS クライアントハンドシェイクを実行します | [例](../../examples/System.Net.Security/TlsStream.md#connect_async) |
| `connect_with_config_async` | `SslStream.AuthenticateAsClientAsync(SslClientAuthenticationOptions)` | [`IoResult<Self>`](../System.IO/types/IoError.md) | [`TlsClientConfig`](./types/TlsClientConfig.md) を指定して非同期クライアントハンドシェイクを実行します | [例](../../examples/System.Net.Security/TlsStream.md#connect_with_config_async) |
| `accept_async` | `SslStream.AuthenticateAsServerAsync(SslServerAuthenticationOptions)` | [`IoResult<Self>`](../System.IO/types/IoError.md) | [`TlsServerConfig`](./types/TlsServerConfig.md) を用いて非同期サーバー側ハンドシェイクを受け入れます | [例](../../examples/System.Net.Security/TlsStream.md#accept_async) |
| `shutdown_tls_async` | `SslStream.ShutdownAsync` | [`IoResult<()>`](../System.IO/types/IoError.md) | 非同期で TLS `close_notify` アラートを送信して書き込み側セッションを終了します | [例](../../examples/System.Net.Security/TlsStream.md#shutdown_tls_async) |

### トレイト実装メソッド

| メソッド | 実装トレイト | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read` | [`Read`](../System.IO/types/Read.md) | [`IoResult<usize>`](../System.IO/types/IoError.md) | TLS レコードを復号して平文バイト列を同期読み取りします | [例](../../examples/System.Net.Security/TlsStream.md#read) |
| `write` | [`Write`](../System.IO/types/Write.md) | [`IoResult<usize>`](../System.IO/types/IoError.md) | 平文バイト列を TLS レコードへ暗号化して同期送信します | [例](../../examples/System.Net.Security/TlsStream.md#write) |
| `flush` | [`Write`](../System.IO/types/Write.md) | [`IoResult<()>`](../System.IO/types/IoError.md) | 基盤ストリーム `S` の出力バッファをフラッシュします | [例](../../examples/System.Net.Security/TlsStream.md#flush) |
| `read_async` | [`AsyncRead`](../System.IO/types/AsyncRead.md) | [`IoResult<usize>`](../System.IO/types/IoError.md) | TLS レコードを復号して平文バイト列を非同期読み取りします | [例](../../examples/System.Net.Security/TlsStream.md#read_async) |
| `write_async` | [`AsyncWrite`](../System.IO/types/AsyncWrite.md) | [`IoResult<usize>`](../System.IO/types/IoError.md) | 平文バイト列を TLS レコードへ暗号化して非同期送信します | [例](../../examples/System.Net.Security/TlsStream.md#write_async) |
| `flush_async` | [`AsyncWrite`](../System.IO/types/AsyncWrite.md) | [`IoResult<()>`](../System.IO/types/IoError.md) | 基盤ストリーム `S` の出力バッファを非同期フラッシュします | [例](../../examples/System.Net.Security/TlsStream.md#flush_async) |

## メソッド詳細

### negotiated_protocol
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#negotiated_protocol)

```rust
pub fn negotiated_protocol(&self) -> Option<SslProtocols>
```

現在の TLS セッションでネゴシエートされ確立されたプロトコルバージョン（[`SslProtocols`](./types/SslProtocols.md)）を返します。

* **引数：** なし（`&self`）
* **戻り値：** `Option<SslProtocols>`（TLS 1.3 の場合は `Some(SslProtocols::Tls13)`、TLS 1.2 の場合は `Some(SslProtocols::Tls12)`、OS から対応フラグを取得できない場合は `None`）

### negotiated_alpn
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#negotiated_alpn)

```rust
pub fn negotiated_alpn(&self) -> Option<&[u8]>
```

ハンドシェイク中に合意された ALPN（Application-Layer Protocol Negotiation）プロトコル識別子（例：`b"h2"`、`b"http/1.1"`）をバイトスライスとして返します。

* **引数：** なし（`&self`）
* **戻り値：** `Option<&[u8]>`（ALPN がネゴシエートされなかった場合は `None`）

### negotiated_alpn_str
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#negotiated_alpn_str)

```rust
pub fn negotiated_alpn_str(&self) -> Option<&str>
```

[`negotiated_alpn`](#negotiated_alpn) の結果を UTF-8 文字列スライスとして返します。

* **引数：** なし（`&self`）
* **戻り値：** `Option<&str>`（ALPN 未ネゴシエート時または識別子が有効な UTF-8 でない場合は `None`）

### peer_certificate_present
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#peer_certificate_present)

```rust
pub fn peer_certificate_present(&self) -> bool
```

接続相手（クライアント側接続時はサーバー、サーバー側待受時はクライアント）から証明書が提示され、セッション上で存在・検証されているかを返します。

* **引数：** なし（`&self`）
* **戻り値：** `bool`（ピア証明書が提示されている場合は `true`、mTLS でクライアントが証明書未提示かつ [`ClientAuthPolicy::Optional`](./types/ClientAuthPolicy.md) 等で許容された場合は `false`）

### get_ref
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#get_ref)

```rust
pub const fn get_ref(&self) -> &S
```

ラップしている基盤ストリーム `S` への不変参照を返します。ピアアドレスの照会（[`TcpStream::peer_addr`](../System.Net.Sockets/TcpStream.md#peer_addr)）などに利用できます。

* **引数：** なし（`&self`）
* **戻り値：** `&S`

### get_mut
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#get_mut)

```rust
pub fn get_mut(&mut self) -> &mut S
```

ラップしている基盤ストリーム `S` への可変参照を返します。TLS 暗号化状態をバイパスして直接バイト列を書き込むと TLS フレーミングが破損するため、ソケットタイムアウト等の設定用途に限定して使用してください。

* **引数：** なし（`&mut self`）
* **戻り値：** `&mut S`

### into_inner
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#into_inner)

```rust
pub fn into_inner(self) -> S
```

`TlsStream<S>` を消費し、内部に保持していた基盤ストリーム `S` の所有権を取り出します。内部に未読の復号済み／暗号化済みバッファが残っている場合は破棄されます。

* **引数：** なし（`self`）
* **戻り値：** `S`

### connect
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#connect)

```rust
pub fn connect(stream: S, server_name: &str) -> IoResult<Self>
```

既定の [`TlsClientConfig::new()`](./types/TlsClientConfig.md#new) を用いて、既存の同期ストリーム `stream` 上で TLS クライアントハンドシェイクを実行します。OS 信頼ルート証明書ストアによる検証および `server_name` に対する SNI・ホスト名検証が有効です。内部で [`connect_with_config`](#connect_with_config) を呼び出します。

* **引数：**
  * `stream: S` — 接続済みの基盤ストリーム（`S: Read + Write`）
  * `server_name: &str` — 接続先サーバーのホスト名（SNI および証明書ホスト名検証に使用）
* **戻り値：** [`IoResult<TlsStream<S>>`](../System.IO/types/IoError.md)
* **エラー条件：**
  * 証明書検証失敗（信頼されていないルート・期限切れ・ホスト名不一致）・ALPN 交渉失敗・認証失敗時：[`IoErrorKind::AuthenticationFailed`](../System.IO/types/IoError.md)
  * 不正な TLS レコード・暗号スイート不一致時：[`IoErrorKind::InvalidData`](../System.IO/types/IoError.md)
  * ハンドシェイク途中のピア切断時：[`IoErrorKind::UnexpectedEof`](../System.IO/types/IoError.md)
  * 基盤ストリームの I/O 失敗時：対応する OS 起因の [`IoError`](../System.IO/types/IoError.md)

### connect_with_config
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#connect_with_config)

```rust
pub fn connect_with_config(
    mut stream: S,
    server_name: &str,
    config: &TlsClientConfig,
) -> IoResult<Self>
```

指定された [`TlsClientConfig`](./types/TlsClientConfig.md) を用いて、既存の同期ストリーム `stream` 上で TLS クライアントハンドシェイクを実行します。カスタムルート CA の追加、クライアント証明書（mTLS）、プロトコルバージョン制限、ALPN 提示、検証無効化などを適用できます。

* **引数：**
  * `stream: S` — 接続済みの基盤ストリーム（`S: Read + Write`）
  * `server_name: &str` — 接続先サーバーのホスト名（SNI に使用）
  * `config: &TlsClientConfig` — クライアント TLS 設定
* **戻り値：** [`IoResult<TlsStream<S>>`](../System.IO/types/IoError.md)
* **エラー条件：** [`connect`](#connect) と同様（`AuthenticationFailed`, `InvalidData`, `UnexpectedEof`, または基盤ストリームの I/O エラー）

### accept
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#accept)

```rust
pub fn accept(mut stream: S, config: &TlsServerConfig) -> IoResult<Self>
```

サーバー側として、着信した同期ストリーム `stream` 上でクライアントからの TLS ハンドシェイクを受け入れます。[`TlsServerConfig`](./types/TlsServerConfig.md) に設定されたサーバー証明書・プロトコル制限・mTLS クライアント認証ポリシー・ALPN 優先リストに従って交渉します。

* **引数：**
  * `stream: S` — クライアントから受け入れた基盤ストリーム（`S: Read + Write`）
  * `config: &TlsServerConfig` — サーバー証明書と検証ポリシーを含む TLS 設定
* **戻り値：** [`IoResult<TlsStream<S>>`](../System.IO/types/IoError.md)
* **エラー条件：**
  * クライアント証明書未提示／検証失敗（[`ClientAuthPolicy::Required`](./types/ClientAuthPolicy.md) 時等）や ALPN 不一致時：[`IoErrorKind::AuthenticationFailed`](../System.IO/types/IoError.md)
  * 不正なハンドシェイクメッセージ時：[`IoErrorKind::InvalidData`](../System.IO/types/IoError.md)
  * ハンドシェイク途中の切断時：[`IoErrorKind::UnexpectedEof`](../System.IO/types/IoError.md)

### shutdown_tls
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#shutdown_tls)

```rust
pub fn shutdown_tls(&mut self) -> IoResult<()>
```

TLS `close_notify` アラートトークンを生成して基盤ストリームへ送信しフラッシュすることで、暗号化セッションの送信側を正常終了します。既に終了済みの場合は何も送信せず `Ok(())` を返します。

* **引数：** なし（`&mut self`）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **境界挙動・エラー条件：**
  * 2 回目以降の呼び出しは冪等に `Ok(())` を返します
  * 呼び出し後、[`write`](#write) / [`write_async`](#write_async) は [`IoErrorKind::NotConnected`](../System.IO/types/IoError.md) を返します
  * シャットダウントークン構築失敗または基盤ストリームへの書き込み失敗時は対応する `IoError` を返します

### connect_async
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#connect_async)

```rust
pub async fn connect_async(stream: S, server_name: &str) -> IoResult<Self>
```

既定の [`TlsClientConfig::new()`](./types/TlsClientConfig.md#new) を用いて、既存の非同期ストリーム `stream` 上で非同期 TLS クライアントハンドシェイクを実行します。内部で [`connect_with_config_async`](#connect_with_config_async) を呼び出します。

* **引数：**
  * `stream: S` — 接続済みの非同期基盤ストリーム（`S: AsyncRead + AsyncWrite`）
  * `server_name: &str` — 接続先サーバーのホスト名（SNI および証明書検証に使用）
* **戻り値：** [`IoResult<TlsStream<S>>`](../System.IO/types/IoError.md)
* **エラー条件：** [`connect`](#connect) と同様

### connect_with_config_async
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#connect_with_config_async)

```rust
pub async fn connect_with_config_async(
    mut stream: S,
    server_name: &str,
    config: &TlsClientConfig,
) -> IoResult<Self>
```

指定された [`TlsClientConfig`](./types/TlsClientConfig.md) を用いて、既存の非同期ストリーム `stream` 上で非同期 TLS クライアントハンドシェイクを実行します。

* **引数：**
  * `stream: S` — 接続済みの非同期基盤ストリーム（`S: AsyncRead + AsyncWrite`）
  * `server_name: &str` — 接続先サーバーのホスト名（SNI に使用）
  * `config: &TlsClientConfig` — クライアント TLS 設定
* **戻り値：** [`IoResult<TlsStream<S>>`](../System.IO/types/IoError.md)
* **エラー条件：** [`connect`](#connect) と同様

### accept_async
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#accept_async)

```rust
pub async fn accept_async(mut stream: S, config: &TlsServerConfig) -> IoResult<Self>
```

サーバー側として、着信した非同期ストリーム `stream` 上でクライアントからの TLS ハンドシェイクを非同期に受け入れます。

* **引数：**
  * `stream: S` — クライアントから受け入れた非同期基盤ストリーム（`S: AsyncRead + AsyncWrite`）
  * `config: &TlsServerConfig` — サーバー TLS 設定
* **戻り値：** [`IoResult<TlsStream<S>>`](../System.IO/types/IoError.md)
* **エラー条件：** [`accept`](#accept) と同様

### shutdown_tls_async
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#shutdown_tls_async)

```rust
pub async fn shutdown_tls_async(&mut self) -> IoResult<()>
```

非同期で TLS `close_notify` アラートを基盤ストリームへ送信しフラッシュして、暗号化セッションの送信側を正常終了します。既に終了済みの場合は何も送信せず `Ok(())` を返します。

* **引数：** なし（`&mut self`）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **境界挙動・エラー条件：** [`shutdown_tls`](#shutdown_tls) と同様

### read
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#read)

```rust
impl<S: Read + Write> Read for TlsStream<S> {
    fn read(&mut self, buf: &mut [u8]) -> IoResult<usize>
}
```

基盤ストリームから TLS レコードを受信・復号し、平文データを `buf` へ同期読み取りします。内部で復号済みバッファに残データがある場合は下位 I/O を行わずに即座に返却し、TLS 再ネゴシエーション要求を受信した場合は自動的にハンドシェイクを再駆動します。

* **引数：**
  * `buf: &mut [u8]` — 復号済み平文データの格納先バッファ
* **戻り値：** [`IoResult<usize>`](../System.IO/types/IoError.md)（読み取ったバイト数。ピアからの `close_notify` 受信またはレコード境界での EOF 到達時は `Ok(0)`）
* **境界挙動・エラー条件：**
  * `buf.is_empty()` の場合は I/O を行わず即座に `Ok(0)` を返します
  * 未処理の暗号化データの途中で基盤ストリームが `Ok(0)`（EOF）を返した場合は [`IoErrorKind::UnexpectedEof`](../System.IO/types/IoError.md) を返します
  * 復号・検証エラー（改ざん等）時は [`IoErrorKind::InvalidData`](../System.IO/types/IoError.md) 等を返します

### write
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#write)

```rust
impl<S: Read + Write> Write for TlsStream<S> {
    fn write(&mut self, buf: &[u8]) -> IoResult<usize>
}
```

`buf` の先頭から 1 回の TLS レコード暗号化で消費されたバイト数分を暗号化し、基盤ストリームへ `write_all` で同期送信します。TLS 最大レコードサイズを超える大きなデータを全量書き込む場合は [`Write::write_all`](../System.IO/types/Write.md#write_all) を使用してください。

* **引数：**
  * `buf: &[u8]` — 送信する平文データスライス
* **戻り値：** [`IoResult<usize>`](../System.IO/types/IoError.md)（暗号化して送信した平文バイト数）
* **境界挙動・エラー条件：**
  * `buf.is_empty()` の場合は `Ok(0)` を返します
  * [`shutdown_tls`](#shutdown_tls) 呼び出し済み（`write_closed == true`）の場合は [`IoErrorKind::NotConnected`](../System.IO/types/IoError.md) を返します

### flush
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#flush)

```rust
impl<S: Read + Write> Write for TlsStream<S> {
    fn flush(&mut self) -> IoResult<()>
}
```

基盤ストリーム `S` の `flush()` を呼び出し、保留中の送信データをフラッシュします。

* **引数：** なし（`&mut self`）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)

### read_async
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#read_async)

```rust
impl<S: AsyncRead + AsyncWrite> AsyncRead for TlsStream<S> {
    async fn read_async(&mut self, buf: &mut [u8]) -> IoResult<usize>
}
```

基盤ストリームから TLS レコードを非同期受信・復号し、平文データを `buf` へ読み取ります。[`read`](#read) と同様に内部バッファの再利用・TLS 再ネゴシエーション自動処理・`close_notify` 検知を行います。

* **引数：**
  * `buf: &mut [u8]` — 復号済み平文データの格納先バッファ
* **戻り値：** [`IoResult<usize>`](../System.IO/types/IoError.md)（読み取ったバイト数。正常終端時は `Ok(0)`）
* **境界挙動・エラー条件：** [`read`](#read) と同様

### write_async
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#write_async)

```rust
impl<S: AsyncRead + AsyncWrite> AsyncWrite for TlsStream<S> {
    async fn write_async(&mut self, buf: &[u8]) -> IoResult<usize>
}
```

`buf` の平文データを TLS レコードへ暗号化し、基盤ストリームへ `write_all_async` で非同期送信します。全量を確実に書き込む場合は [`AsyncWrite::write_all_async`](../System.IO/types/AsyncWrite.md#write_all_async) を使用してください。

* **引数：**
  * `buf: &[u8]` — 送信する平文データスライス
* **戻り値：** [`IoResult<usize>`](../System.IO/types/IoError.md)（暗号化して送信した平文バイト数）
* **境界挙動・エラー条件：** [`write`](#write) と同様（`shutdown_tls_async` 後は [`IoErrorKind::NotConnected`](../System.IO/types/IoError.md)）

### flush_async
[コード例を見る](../../examples/System.Net.Security/TlsStream.md#flush_async)

```rust
impl<S: AsyncRead + AsyncWrite> AsyncWrite for TlsStream<S> {
    async fn flush_async(&mut self) -> IoResult<()>
}
```

基盤ストリーム `S` の `flush_async().await` を呼び出して非同期フラッシュを行います。

* **引数：** なし（`&mut self`）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
