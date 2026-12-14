[仕様トップ](../index.md) > [System.Net.Sockets](./index.md) > TcpListener ｜ [このクラスのコード例一覧へ](../../examples/System.Net.Sockets/TcpListener.md)

# TcpListener

TCP サーバーの待受ソケットを管理し、同期・非同期・キャンセルトークン監視付きの接続受け入れ（`accept` / `accept_async` / `accept_with_token_async`）および着信イテレータ（`incoming`）を提供する型 `TcpListener` です。

* **名前空間：** `dotrs::System::Net::Sockets`（`dotrs::prelude::TcpListener` でも再公開）
* **対応する .NET 11 型：** `System.Net.Sockets.TcpListener`
* **必要な Cargo Feature：** `net`
* **実装トレイト：** `core::fmt::Debug`（`local_addr` を出力）

```rust
pub struct TcpListener { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **生成と同時の待受開始：** .NET の `TcpListener` はコンストラクタ生成後に `Start()` を呼ぶ 2 段階手順ですが、`dotrs` では `TcpListener::bind` / `bind_with_reuse_addr` / `bind_async` の時点でソケット作成・`SO_REUSEADDR` 設定・`bind`・`listen`（バックログ `128`）をすべて完了します。
> * **柔軟なアドレス指定 (`ToSocketAddrs`)：** `IPAddress` とポート番号の組だけでなく、`"127.0.0.1:0"`、`("127.0.0.1", 8080)`、`SocketAddr` 等の [`ToSocketAddrs`](../System.Net/types/ToSocketAddrs.md) 実装型をそのまま渡せます。複数候補がある場合は接続待受に成功するまで順番に試行します。
> * **OS ごとの既定 `SO_REUSEADDR` 挙動と明示制御：** `bind` / `bind_async` では Linux 側で `SO_REUSEADDR = true`、Windows 側で `SO_REUSEADDR = false` が既定適用されます。環境を問わず明示的に制御したい場合は [`bind_with_reuse_addr`](#bind_with_reuse_addr) を使用してください。
> * **非破壊的な `accept_with_token_async` キャンセル：** キャンセル発生時は内部のキャンセル機構（`SocketCancel`）で待受中のポーリングを中断し、リスナーソケットを破壊せずに [`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md) を返します。そのため、キャンセル直後でも同一の `TcpListener` で再度の `accept` / `accept_async` が安全に継続できます。
> * **`Arc` ベースの `try_clone` 共有：** `try_clone()` は OS ソケットハンドルを複製せず `Arc` 参照カウントを増やす形で安全に共有ハンドルを返します。すべてのクローンがドロップされた時点で OS ソケットがクローズされます。

## メソッド一覧

### 待受開始（バインド）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `bind` | `TcpListener` + `Start()` | [`IoResult<Self>`](../System.IO/types/IoError.md) | 指定アドレスで待受を開始します（ポート `0` 指定で空きポート自動割当） | [例](../../examples/System.Net.Sockets/TcpListener.md#bind) |
| `bind_with_reuse_addr` | `ExclusiveAddressUse` / `ReuseAddress` + `Start()` | [`IoResult<Self>`](../System.IO/types/IoError.md) | `SO_REUSEADDR` オプションを明示指定して待受を開始します | [例](../../examples/System.Net.Sockets/TcpListener.md#bind_with_reuse_addr) |
| `bind_async` | 独自拡張 | [`IoResult<Self>`](../System.IO/types/IoError.md) | 名前解決を含めて非同期ワーカースレッド上で待受を開始します | [例](../../examples/System.Net.Sockets/TcpListener.md#bind_async) |

### 接続受け入れ・イテレータ

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `accept` | `AcceptTcpClient` / `AcceptSocket` | [`IoResult<(TcpStream, SocketAddr)>`](../System.IO/types/IoError.md) | クライアントからの接続を 1 件同期で受け入れます | [例](../../examples/System.Net.Sockets/TcpListener.md#accept) |
| `accept_async` | `AcceptTcpClientAsync` | [`IoResult<(TcpStream, SocketAddr)>`](../System.IO/types/IoError.md) | クライアントからの接続を 1 件非同期で受け入れます | [例](../../examples/System.Net.Sockets/TcpListener.md#accept_async) |
| `accept_with_token_async` | `AcceptTcpClientAsync(CancellationToken)` | [`IoResult<(TcpStream, SocketAddr)>`](../System.IO/types/IoError.md) | キャンセルトークン監視付きでクライアント接続を非同期受け入れします | [例](../../examples/System.Net.Sockets/TcpListener.md#accept_with_token_async) |
| `incoming` | 独自拡張 | [`Incoming<'_>`](./types/Incoming.md) | 着信接続から [`TcpStream`](./TcpStream.md) を順次取り出すイテレータを返します | [例](../../examples/System.Net.Sockets/TcpListener.md#incoming) |

### アドレス取得・オプション・ハンドル複製

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `local_addr` | `LocalEndpoint` | [`IoResult<SocketAddr>`](../System.IO/types/IoError.md) | リスナーがバインドされているローカルアドレスとポートを取得します | [例](../../examples/System.Net.Sockets/TcpListener.md#local_addr) |
| `set_ttl` | `Ttl`（setter） | [`IoResult<()>`](../System.IO/types/IoError.md) | リスナーソケットの TTL（IPv6 の場合はホップリミット）を設定します | [例](../../examples/System.Net.Sockets/TcpListener.md#set_ttl) |
| `ttl` | `Ttl`（getter） | [`IoResult<u32>`](../System.IO/types/IoError.md) | リスナーソケットの TTL（IPv6 の場合はホップリミット）を取得します | [例](../../examples/System.Net.Sockets/TcpListener.md#ttl) |
| `set_nonblocking` | `Blocking`（setter） | [`IoResult<()>`](../System.IO/types/IoError.md) | リスナーソケットの非ブロッキングモードを設定します | [例](../../examples/System.Net.Sockets/TcpListener.md#set_nonblocking) |
| `try_clone` | 独自拡張 | [`IoResult<Self>`](../System.IO/types/IoError.md) | 同一リスナーソケットを指す共有ハンドルを複製します | [例](../../examples/System.Net.Sockets/TcpListener.md#try_clone) |

## メソッド詳細

### bind
[コード例を見る](../../examples/System.Net.Sockets/TcpListener.md#bind)

```rust
pub fn bind(addrs: impl ToSocketAddrs) -> IoResult<Self>
```

指定されたアドレス候補で TCP 待受を開始します。候補が複数ある場合は先頭から順番にバインド・リッスン（バックログ `128`）を試み、最初に成功したソケットを返します。ポート番号に `0` を指定すると OS により空きエフェメラルポートが自動割当されます。

* **引数：**
  * `addrs: impl ToSocketAddrs` — 待受するローカルアドレス（[`ToSocketAddrs`](../System.Net/types/ToSocketAddrs.md) 実装型）
* **戻り値：** [`IoResult<TcpListener>`](../System.IO/types/IoError.md)
* **エラー条件：** 候補アドレスが空の場合は [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)、ポート使用中時は [`IoErrorKind::AddrInUse`](../System.IO/types/IoError.md)、権限不足時は [`IoErrorKind::PermissionDenied`](../System.IO/types/IoError.md) を返します

### bind_with_reuse_addr
[コード例を見る](../../examples/System.Net.Sockets/TcpListener.md#bind_with_reuse_addr)

```rust
pub fn bind_with_reuse_addr(addrs: impl ToSocketAddrs, reuse_addr: bool) -> IoResult<Self>
```

`SO_REUSEADDR` ソケットオプションの有効／無効を明示指定して TCP 待受を開始します。サーバー再起動直後に `TIME_WAIT` 状態のポートを再バインドしたい場合（`true`）や、同一ポートの重複バインドを厳格に拒否したい場合（`false`）に使用します。

* **引数：**
  * `addrs: impl ToSocketAddrs` — 待受するローカルアドレス
  * `reuse_addr: bool` — `true` で `SO_REUSEADDR` を有効化、`false` で設定せずにバインド
* **戻り値：** [`IoResult<TcpListener>`](../System.IO/types/IoError.md)
* **エラー条件：** アドレス解決失敗または OS の `setsockopt` / `bind` / `listen` エラー時に [`IoError`](../System.IO/types/IoError.md) を返します

### bind_async
[コード例を見る](../../examples/System.Net.Sockets/TcpListener.md#bind_async)

```rust
pub async fn bind_async(addrs: impl ToSocketAddrs) -> IoResult<Self>
```

[`ToSocketAddrs`](../System.Net/types/ToSocketAddrs.md) から解決プランを構築し、ホスト名の DNS 名前解決と待受ソケット作成を `Task::run` 上のワーカースレッドで非同期実行します。

* **引数：**
  * `addrs: impl ToSocketAddrs` — 待受するローカルアドレス
* **戻り値：** `impl Future<Output = ` [`IoResult<TcpListener>`](../System.IO/types/IoError.md) `>`
* **エラー条件：** アドレス形式不正、名前解決失敗、またはバインド失敗時に [`IoError`](../System.IO/types/IoError.md) を返します

### accept
[コード例を見る](../../examples/System.Net.Sockets/TcpListener.md#accept)

```rust
pub fn accept(&self) -> IoResult<(TcpStream, SocketAddr)>
```

クライアントからの着信接続を 1 件同期的に待機して受け入れ、通信用 [`TcpStream`](./TcpStream.md) と接続元クライアントの [`SocketAddr`](../System.Net/types/IpAddresses.md) のタプルを返します。

* **引数：** なし
* **戻り値：** [`IoResult<(TcpStream, SocketAddr)>`](../System.IO/types/IoError.md)
* **エラー条件：** 非ブロッキングモードで着信キューが空の場合は [`IoErrorKind::WouldBlock`](../System.IO/types/IoError.md)、その他 OS エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### accept_async
[コード例を見る](../../examples/System.Net.Sockets/TcpListener.md#accept_async)

```rust
pub async fn accept_async(&self) -> IoResult<(TcpStream, SocketAddr)>
```

クライアントからの着信接続を 1 件、非同期ワーカースレッド（`Task::run`）上で待機して受け入れます。

* **引数：** なし
* **戻り値：** `impl Future<Output = ` [`IoResult<(TcpStream, SocketAddr)>`](../System.IO/types/IoError.md) `>`
* **エラー条件：** 受け入れ時の OS エラーを [`IoError`](../System.IO/types/IoError.md) として返します

### accept_with_token_async
[コード例を見る](../../examples/System.Net.Sockets/TcpListener.md#accept_with_token_async)

```rust
pub async fn accept_with_token_async(
    &self,
    token: &CancellationToken,
) -> IoResult<(TcpStream, SocketAddr)>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながらクライアントからの着信接続を非同期で受け入れます。サーバーのグレースフルシャットダウン時に待機中の accept ループを即座に終了させたい場合に適しています。

* **引数：**
  * `token: &CancellationToken` — 待機を中断するためのキャンセルトークン
* **戻り値：** `impl Future<Output = ` [`IoResult<(TcpStream, SocketAddr)>`](../System.IO/types/IoError.md) `>`
* **境界挙動：** 呼び出し時点で既に `token.is_cancellation_requested()` が `true` の場合はソケット操作を行わず即座に `Err(OperationCanceled)` を返します
* **エラー条件：** トークンがキャンセルされた場合は [`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md)、その他ソケットエラー時は対応する [`IoError`](../System.IO/types/IoError.md) を返します

### local_addr
[コード例を見る](../../examples/System.Net.Sockets/TcpListener.md#local_addr)

```rust
pub fn local_addr(&self) -> IoResult<SocketAddr>
```

リスナーソケットが実際にバインドされているローカル [`SocketAddr`](../System.Net/types/IpAddresses.md) を取得します。ポート `0` で [`bind`](#bind) した後に OS が割り当てたポート番号を知るために使用します。

* **引数：** なし
* **戻り値：** [`IoResult<SocketAddr>`](../System.IO/types/IoError.md)
* **エラー条件：** `getsockname` 失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### set_ttl
[コード例を見る](../../examples/System.Net.Sockets/TcpListener.md#set_ttl)

```rust
pub fn set_ttl(&self, ttl: u32) -> IoResult<()>
```

リスナーソケットの IPv4 TTL（IPv6 ソケットの場合は `IPV6_UNICAST_HOPS` ホップリミット）を設定します。このリスナーから受け入れたソケットにも既定値として引き継がれます。

* **引数：**
  * `ttl: u32` — 設定する TTL / ホップリミット値
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** `i32` 範囲超過時や不正値指定時は [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md) 等の [`IoError`](../System.IO/types/IoError.md) を返します

### ttl
[コード例を見る](../../examples/System.Net.Sockets/TcpListener.md#ttl)

```rust
pub fn ttl(&self) -> IoResult<u32>
```

リスナーソケットに現在設定されている TTL（IPv6 の場合はホップリミット）を取得します。

* **引数：** なし
* **戻り値：** [`IoResult<u32>`](../System.IO/types/IoError.md)
* **エラー条件：** OS からの取得失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### set_nonblocking
[コード例を見る](../../examples/System.Net.Sockets/TcpListener.md#set_nonblocking)

```rust
pub fn set_nonblocking(&self, nonblocking: bool) -> IoResult<()>
```

リスナーソケットを非ブロッキングモード（`true`）またはブロッキングモード（`false`）に切り替えます。非ブロッキングモード中に接続待機キューが空の場合、[`accept`](#accept) はブロックせず [`IoErrorKind::WouldBlock`](../System.IO/types/IoError.md) を返します。

* **引数：**
  * `nonblocking: bool` — 非ブロッキングモードを有効にする場合は `true`
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** OS 側のソケットモード変更失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### try_clone
[コード例を見る](../../examples/System.Net.Sockets/TcpListener.md#try_clone)

```rust
pub fn try_clone(&self) -> IoResult<Self>
```

同一の内部リスナーソケットを参照する新しい `TcpListener` ハンドルを作成します。複数スレッド／複数タスクで同一リスナーから並行して `accept` したい場合に使用します。

* **引数：** なし
* **戻り値：** [`IoResult<TcpListener>`](../System.IO/types/IoError.md)（内部で `Arc` を複製するため常に `Ok(...)` を返します）

### incoming
[コード例を見る](../../examples/System.Net.Sockets/TcpListener.md#incoming)

```rust
pub fn incoming(&self) -> Incoming<'_>
```

着信したクライアント接続から [`TcpStream`](./TcpStream.md) を順次取り出すイテレータ [`Incoming<'_>`](./types/Incoming.md) を返します。

* **引数：** なし
* **戻り値：** [`Incoming<'_>`](./types/Incoming.md)
