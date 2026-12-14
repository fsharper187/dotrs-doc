[仕様トップ](../index.md) > [System.Net.Sockets](./index.md) > UdpSocket ｜ [このクラスのコード例一覧へ](../../examples/System.Net.Sockets/UdpSocket.md)

# UdpSocket

同期・非同期・キャンセルトークン対応・ブロードキャストおよび IPv4/IPv6 マルチキャストに対応した UDP データグラムソケットです。

* **名前空間：** `dotrs::System::Net::Sockets`（`dotrs::prelude::UdpSocket` でも再公開）
* **対応する .NET 11 型：** `System.Net.Sockets.UdpClient`
* **必要な Cargo Feature：** `net`
* **実装トレイト：** `core::fmt::Debug`（`local_addr` と `peer_addr` を出力）

```rust
pub struct UdpSocket { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **すべて `&self` ベースの送受信 API：** UDP はコネクションレスでメッセージ境界を保つため、全メソッドが `&mut self` ではなく `&self` を受け取ります。また [`try_clone`](#try_clone) により `'static` な非同期タスク間でも安全に同一ソケットハンドルを共有できます。
> * **明示的な呼び出し先制御（非接続 `*_to`/`*_from` と接続済み `send`/`recv`）：** `send_to` / `recv_from` / `peek_from` は宛先・送信元 [`SocketAddr`](../System.Net/types/IpAddresses.md) を毎回指定／取得し、[`connect`](#connect) で既定リモートを設定した後は `send` / `recv` / `peek` を使用します。受信データは呼び出し元が用意したスライス `&mut [u8]` へ直接書き込まれるため、受信ごとのヒープ割り当てを最小限に抑えます（非同期版はワーカー用一時バッファからコピーします）。
> * **タイムアウトのゼロ指定禁止：** [`set_read_timeout`](#set_read_timeout) / [`set_write_timeout`](#set_write_timeout) で `Some(Duration::ZERO)` を渡すと [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md) を返します。無期限待機へ戻すには `None` を指定します。
> * **IPv4/IPv6 マルチキャストおよび `SO_REUSEADDR` 明示指定：** `bind` とは別に [`bind_with_reuse_addr`](#bind_with_reuse_addr) を備え、マルチキャストグループへの参加・離脱・ループバック制御・TTL/ホップ数・送信インターフェース指定を単一の `UdpSocket` 型で完結できます。
> * **非破壊的なキャンセルトークン中断：** `*_with_token_async` 各メソッドは待機中にキャンセルされるとソケットを破壊せずに [`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md) を返し、キャンセル直後も同一ソケットで同期／非同期送受信を再開できます。

## メソッド一覧

### バインド・接続・複製・アドレス

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `bind` | `UdpClient(IPEndPoint)` | [`IoResult<Self>`](../System.IO/types/IoError.md) | 指定アドレスへバインドした UDP ソケットを作成します（ポート `0` で自動割当） | [例](../../examples/System.Net.Sockets/UdpSocket.md#bind) |
| `bind_with_reuse_addr` | `ExclusiveAddressUse` / `ReuseAddress` + `Bind` | [`IoResult<Self>`](../System.IO/types/IoError.md) | `SO_REUSEADDR` を明示指定して UDP ソケットをバインドします | [例](../../examples/System.Net.Sockets/UdpSocket.md#bind_with_reuse_addr) |
| `bind_async` | 独自拡張 | [`IoResult<Self>`](../System.IO/types/IoError.md) | 名前解決を含めて非同期で UDP ソケットを作成・バインドします | [例](../../examples/System.Net.Sockets/UdpSocket.md#bind_async) |
| `try_clone` | 独自拡張 | [`IoResult<Self>`](../System.IO/types/IoError.md) | 同一ソケットを指す共有ハンドルを複製します | [例](../../examples/System.Net.Sockets/UdpSocket.md#try_clone) |
| `connect` | `UdpClient.Connect` | [`IoResult<()>`](../System.IO/types/IoError.md) | UDP ソケットの既定リモートアドレスを設定します | [例](../../examples/System.Net.Sockets/UdpSocket.md#connect) |
| `connect_async` | 独自拡張 | [`IoResult<()>`](../System.IO/types/IoError.md) | 名前解決を含めて非同期で既定リモートアドレスを設定します | [例](../../examples/System.Net.Sockets/UdpSocket.md#connect_async) |
| `local_addr` | `Socket.LocalEndPoint` | [`IoResult<SocketAddr>`](../System.IO/types/IoError.md) | バインドされているローカルアドレスを取得します | [例](../../examples/System.Net.Sockets/UdpSocket.md#local_addr) |
| `peer_addr` | `Socket.RemoteEndPoint` | [`IoResult<SocketAddr>`](../System.IO/types/IoError.md) | `connect` で設定されたリモートアドレスを取得します | [例](../../examples/System.Net.Sockets/UdpSocket.md#peer_addr) |

### 同期送受信・覗き見

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `send_to` | `UdpClient.Send(ReadOnlySpan<byte>, IPEndPoint)` | [`IoResult<usize>`](../System.IO/types/IoError.md) | 指定した宛先へデータグラムを同期送信します | [例](../../examples/System.Net.Sockets/UdpSocket.md#send_to) |
| `recv_from` | `UdpClient.Receive` | [`IoResult<(usize, SocketAddr)>`](../System.IO/types/IoError.md) | データグラムと送信元アドレスを同期受信します | [例](../../examples/System.Net.Sockets/UdpSocket.md#recv_from) |
| `peek_from` | `Socket.ReceiveFrom(..., SocketFlags.Peek)` | [`IoResult<(usize, SocketAddr)>`](../System.IO/types/IoError.md) | 受信キューから消費せずにデータグラムと送信元アドレスを覗き見ます | [例](../../examples/System.Net.Sockets/UdpSocket.md#peek_from) |
| `send` | `UdpClient.Send(ReadOnlySpan<byte>)` | [`IoResult<usize>`](../System.IO/types/IoError.md) | `connect` 済みリモートアドレスへデータグラムを同期送信します | [例](../../examples/System.Net.Sockets/UdpSocket.md#send) |
| `recv` | `Socket.Receive`（接続済み） | [`IoResult<usize>`](../System.IO/types/IoError.md) | `connect` 済みリモートアドレスからデータグラムを同期受信します | [例](../../examples/System.Net.Sockets/UdpSocket.md#recv) |
| `peek` | `Socket.Receive(..., SocketFlags.Peek)` | [`IoResult<usize>`](../System.IO/types/IoError.md) | `connect` 済みリモートアドレスからのデータグラムを消費せずに覗き見ます | [例](../../examples/System.Net.Sockets/UdpSocket.md#peek) |

### 非同期・キャンセルトークン対応送受信

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `send_to_async` | `UdpClient.SendAsync(..., IPEndPoint)` | [`IoResult<usize>`](../System.IO/types/IoError.md) | 指定した宛先へデータグラムを非同期送信します | [例](../../examples/System.Net.Sockets/UdpSocket.md#send_to_async) |
| `send_to_with_token_async` | `UdpClient.SendAsync(..., CancellationToken)` | [`IoResult<usize>`](../System.IO/types/IoError.md) | キャンセルトークン監視付きで指定宛先へデータグラムを非同期送信します | [例](../../examples/System.Net.Sockets/UdpSocket.md#send_to_with_token_async) |
| `recv_from_async` | `UdpClient.ReceiveAsync` | [`IoResult<(usize, SocketAddr)>`](../System.IO/types/IoError.md) | データグラムと送信元アドレスを非同期受信します | [例](../../examples/System.Net.Sockets/UdpSocket.md#recv_from_async) |
| `recv_from_with_token_async` | `UdpClient.ReceiveAsync(CancellationToken)` | [`IoResult<(usize, SocketAddr)>`](../System.IO/types/IoError.md) | キャンセルトークン監視付きでデータグラムと送信元アドレスを非同期受信します | [例](../../examples/System.Net.Sockets/UdpSocket.md#recv_from_with_token_async) |
| `peek_from_async` | `Socket.ReceiveFromAsync(..., SocketFlags.Peek)` | [`IoResult<(usize, SocketAddr)>`](../System.IO/types/IoError.md) | 受信キューから消費せずにデータグラムと送信元アドレスを非同期で覗き見ます | [例](../../examples/System.Net.Sockets/UdpSocket.md#peek_from_async) |
| `send_async` | `UdpClient.SendAsync(ReadOnlyMemory<byte>)` | [`IoResult<usize>`](../System.IO/types/IoError.md) | `connect` 済みリモートアドレスへデータグラムを非同期送信します | [例](../../examples/System.Net.Sockets/UdpSocket.md#send_async) |
| `send_with_token_async` | `UdpClient.SendAsync(..., CancellationToken)` | [`IoResult<usize>`](../System.IO/types/IoError.md) | キャンセルトークン監視付きで `connect` 済み相手へ非同期送信します | [例](../../examples/System.Net.Sockets/UdpSocket.md#send_with_token_async) |
| `recv_async` | `Socket.ReceiveAsync` | [`IoResult<usize>`](../System.IO/types/IoError.md) | `connect` 済みリモートアドレスからデータグラムを非同期受信します | [例](../../examples/System.Net.Sockets/UdpSocket.md#recv_async) |
| `recv_with_token_async` | `Socket.ReceiveAsync(..., CancellationToken)` | [`IoResult<usize>`](../System.IO/types/IoError.md) | キャンセルトークン監視付きで `connect` 済み相手から非同期受信します | [例](../../examples/System.Net.Sockets/UdpSocket.md#recv_with_token_async) |
| `peek_async` | `Socket.ReceiveAsync(..., SocketFlags.Peek)` | [`IoResult<usize>`](../System.IO/types/IoError.md) | `connect` 済み相手からのデータグラムを消費せずに非同期で覗き見ます | [例](../../examples/System.Net.Sockets/UdpSocket.md#peek_async) |

### タイムアウト・基本オプション・エラー確認

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `set_read_timeout` | `Socket.ReceiveTimeout` | [`IoResult<()>`](../System.IO/types/IoError.md) | 受信タイムアウトを設定します（`None` で無期限） | [例](../../examples/System.Net.Sockets/UdpSocket.md#set_read_timeout) |
| `set_write_timeout` | `Socket.SendTimeout` | [`IoResult<()>`](../System.IO/types/IoError.md) | 送信タイムアウトを設定します（`None` で無期限） | [例](../../examples/System.Net.Sockets/UdpSocket.md#set_write_timeout) |
| `set_nonblocking` | `Socket.Blocking` | [`IoResult<()>`](../System.IO/types/IoError.md) | ソケットの非ブロッキングモードを切り替えます | [例](../../examples/System.Net.Sockets/UdpSocket.md#set_nonblocking) |
| `take_error` | `SocketOptionName.Error` | [`IoResult<Option<IoError>>`](../System.IO/types/IoError.md) | ソケットに保留されている OS エラーを取得・クリアします | [例](../../examples/System.Net.Sockets/UdpSocket.md#take_error) |
| `set_broadcast` | `UdpClient.EnableBroadcast`（setter） | [`IoResult<()>`](../System.IO/types/IoError.md) | ブロードキャスト送信の許可／禁止を設定します（`SO_BROADCAST`） | [例](../../examples/System.Net.Sockets/UdpSocket.md#set_broadcast) |
| `broadcast` | `UdpClient.EnableBroadcast`（getter） | [`IoResult<bool>`](../System.IO/types/IoError.md) | ブロードキャスト送信の許可状態を取得します | [例](../../examples/System.Net.Sockets/UdpSocket.md#broadcast) |
| `set_ttl` | `UdpClient.Ttl`（setter） | [`IoResult<()>`](../System.IO/types/IoError.md) | IP パケットの TTL（IPv6 の場合はユニキャストホップ数）を設定します | [例](../../examples/System.Net.Sockets/UdpSocket.md#set_ttl) |
| `ttl` | `UdpClient.Ttl`（getter） | [`IoResult<u32>`](../System.IO/types/IoError.md) | 現在の TTL（IPv6 の場合はユニキャストホップ数）を取得します | [例](../../examples/System.Net.Sockets/UdpSocket.md#ttl) |

### IPv4 / IPv6 マルチキャスト

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `set_multicast_loop_v4` | `UdpClient.MulticastLoopback`（setter） | [`IoResult<()>`](../System.IO/types/IoError.md) | IPv4 マルチキャストのローカルループバック有効／無効を設定します | [例](../../examples/System.Net.Sockets/UdpSocket.md#set_multicast_loop_v4) |
| `multicast_loop_v4` | `UdpClient.MulticastLoopback`（getter） | [`IoResult<bool>`](../System.IO/types/IoError.md) | IPv4 マルチキャストのローカルループバック設定を取得します | [例](../../examples/System.Net.Sockets/UdpSocket.md#multicast_loop_v4) |
| `set_multicast_ttl_v4` | `SocketOptionName.MulticastTimeToLive`（setter） | [`IoResult<()>`](../System.IO/types/IoError.md) | IPv4 マルチキャスト送信時の TTL を設定します | [例](../../examples/System.Net.Sockets/UdpSocket.md#set_multicast_ttl_v4) |
| `multicast_ttl_v4` | `SocketOptionName.MulticastTimeToLive`（getter） | [`IoResult<u32>`](../System.IO/types/IoError.md) | IPv4 マルチキャスト送信時の TTL を取得します | [例](../../examples/System.Net.Sockets/UdpSocket.md#multicast_ttl_v4) |
| `set_multicast_if_v4` | `SocketOptionName.MulticastInterface` | [`IoResult<()>`](../System.IO/types/IoError.md) | IPv4 マルチキャスト送信に使用する送信元インターフェースを指定します | [例](../../examples/System.Net.Sockets/UdpSocket.md#set_multicast_if_v4) |
| `join_multicast_v4` | `UdpClient.JoinMulticastGroup` | [`IoResult<()>`](../System.IO/types/IoError.md) | 指定インターフェースで IPv4 マルチキャストグループへ参加します | [例](../../examples/System.Net.Sockets/UdpSocket.md#join_multicast_v4) |
| `leave_multicast_v4` | `UdpClient.DropMulticastGroup` | [`IoResult<()>`](../System.IO/types/IoError.md) | 指定インターフェースから IPv4 マルチキャストグループを離脱します | [例](../../examples/System.Net.Sockets/UdpSocket.md#leave_multicast_v4) |
| `set_multicast_loop_v6` | `UdpClient.MulticastLoopback`（IPv6 setter） | [`IoResult<()>`](../System.IO/types/IoError.md) | IPv6 マルチキャストのローカルループバック有効／無効を設定します | [例](../../examples/System.Net.Sockets/UdpSocket.md#set_multicast_loop_v6) |
| `multicast_loop_v6` | `UdpClient.MulticastLoopback`（IPv6 getter） | [`IoResult<bool>`](../System.IO/types/IoError.md) | IPv6 マルチキャストのローカルループバック設定を取得します | [例](../../examples/System.Net.Sockets/UdpSocket.md#multicast_loop_v6) |
| `set_multicast_hops_v6` | `SocketOptionName.MulticastTimeToLive`（IPv6 setter） | [`IoResult<()>`](../System.IO/types/IoError.md) | IPv6 マルチキャスト送信時のホップリミットを設定します | [例](../../examples/System.Net.Sockets/UdpSocket.md#set_multicast_hops_v6) |
| `multicast_hops_v6` | `SocketOptionName.MulticastTimeToLive`（IPv6 getter） | [`IoResult<u32>`](../System.IO/types/IoError.md) | IPv6 マルチキャスト送信時のホップリミットを取得します | [例](../../examples/System.Net.Sockets/UdpSocket.md#multicast_hops_v6) |
| `set_multicast_if_v6` | `SocketOptionName.MulticastInterface`（IPv6） | [`IoResult<()>`](../System.IO/types/IoError.md) | IPv6 マルチキャスト送信に使用するインターフェースインデックスを指定します | [例](../../examples/System.Net.Sockets/UdpSocket.md#set_multicast_if_v6) |
| `join_multicast_v6` | `UdpClient.JoinMulticastGroup`（IPv6） | [`IoResult<()>`](../System.IO/types/IoError.md) | 指定インターフェースインデックスで IPv6 マルチキャストグループへ参加します | [例](../../examples/System.Net.Sockets/UdpSocket.md#join_multicast_v6) |
| `leave_multicast_v6` | `UdpClient.DropMulticastGroup`（IPv6） | [`IoResult<()>`](../System.IO/types/IoError.md) | 指定インターフェースインデックスから IPv6 マルチキャストグループを離脱します | [例](../../examples/System.Net.Sockets/UdpSocket.md#leave_multicast_v6) |

## メソッド詳細

### bind
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#bind)

```rust
pub fn bind(addrs: impl ToSocketAddrs) -> IoResult<Self>
```

指定されたアドレス候補へバインドした UDP ソケットを作成します（`SO_REUSEADDR` は無効）。候補が複数ある場合は先頭から順番に試行します。ポート `0` を指定すると空きポートが自動割当されます。

* **引数：**
  * `addrs: impl ToSocketAddrs` — バインドするローカルアドレス（[`ToSocketAddrs`](../System.Net/types/ToSocketAddrs.md) 実装型）
* **戻り値：** [`IoResult<UdpSocket>`](../System.IO/types/IoError.md)
* **エラー条件：** 候補アドレスが空の場合は [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)、ポート使用中時は [`IoErrorKind::AddrInUse`](../System.IO/types/IoError.md) を返します

### bind_with_reuse_addr
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#bind_with_reuse_addr)

```rust
pub fn bind_with_reuse_addr(addrs: impl ToSocketAddrs, reuse_addr: bool) -> IoResult<Self>
```

`SO_REUSEADDR` ソケットオプションを明示指定して UDP ソケットをバインドします。同一マルチキャストポートを複数プロセスや複数ソケットで共有する場合に `reuse_addr = true` を指定します。

* **引数：**
  * `addrs: impl ToSocketAddrs` — バインドするローカルアドレス
  * `reuse_addr: bool` — `SO_REUSEADDR` を有効にする場合は `true`
* **戻り値：** [`IoResult<UdpSocket>`](../System.IO/types/IoError.md)
* **エラー条件：** アドレス解決失敗または OS 側のバインドエラー時に [`IoError`](../System.IO/types/IoError.md) を返します

### bind_async
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#bind_async)

```rust
pub async fn bind_async(addrs: impl ToSocketAddrs) -> IoResult<Self>
```

名前解決を含めて `Task::run` 上で非同期に UDP ソケットを作成・バインドします（`SO_REUSEADDR = false`）。

* **引数：**
  * `addrs: impl ToSocketAddrs` — バインドするローカルアドレス
* **戻り値：** `impl Future<Output = ` [`IoResult<UdpSocket>`](../System.IO/types/IoError.md) `>`
* **エラー条件：** 解決失敗やバインド失敗時に [`IoError`](../System.IO/types/IoError.md) を返します

### try_clone
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#try_clone)

```rust
pub fn try_clone(&self) -> IoResult<Self>
```

同一の内部 UDP ソケットを参照する新しい `UdpSocket` ハンドルを返します。別スレッドや非同期タスクへ所有権付きハンドルを移動したい場合に使用します。

* **引数：** なし
* **戻り値：** [`IoResult<UdpSocket>`](../System.IO/types/IoError.md)（内部 `Arc` を複製するため常に `Ok(...)` を返します）

### connect
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#connect)

```rust
pub fn connect(&self, addrs: impl ToSocketAddrs) -> IoResult<()>
```

この UDP ソケットの既定リモートアドレスを設定します。呼び出し後は [`send`](#send) / [`recv`](#recv) / [`peek`](#peek) で相手先アドレスを指定せずに通信でき、設定先以外からのデータグラムは OS カーネルによりフィルタされます。

* **引数：**
  * `addrs: impl ToSocketAddrs` — 接続先リモートアドレス
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** 候補アドレスが空の場合は [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)、その他 OS エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### connect_async
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#connect_async)

```rust
pub async fn connect_async(&self, addrs: impl ToSocketAddrs) -> IoResult<()>
```

DNS 名前解決を含めて非同期で UDP ソケットの既定リモートアドレスを設定します。

* **引数：**
  * `addrs: impl ToSocketAddrs` — 接続先リモートアドレス
* **戻り値：** `impl Future<Output = ` [`IoResult<()>`](../System.IO/types/IoError.md) `>`
* **エラー条件：** 名前解決失敗または OS 側の `connect` 失敗時に [`IoError`](../System.IO/types/IoError.md) を返します

### local_addr
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#local_addr)

```rust
pub fn local_addr(&self) -> IoResult<SocketAddr>
```

このソケットがバインドされているローカル [`SocketAddr`](../System.Net/types/IpAddresses.md) を取得します。

* **引数：** なし
* **戻り値：** [`IoResult<SocketAddr>`](../System.IO/types/IoError.md)
* **エラー条件：** 取得失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### peer_addr
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#peer_addr)

```rust
pub fn peer_addr(&self) -> IoResult<SocketAddr>
```

[`connect`](#connect) または [`connect_async`](#connect_async) で設定されているリモート [`SocketAddr`](../System.Net/types/IpAddresses.md) を取得します。

* **引数：** なし
* **戻り値：** [`IoResult<SocketAddr>`](../System.IO/types/IoError.md)
* **エラー条件：** `connect` 未実施の場合は [`IoErrorKind::NotConnected`](../System.IO/types/IoError.md) 等の [`IoError`](../System.IO/types/IoError.md) を返します

### send_to
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#send_to)

```rust
pub fn send_to(&self, buf: &[u8], target: impl ToSocketAddrs) -> IoResult<usize>
```

指定された宛先 `target` へデータグラム `buf` を同期送信します。候補アドレスが複数ある場合は最初に送信成功した宛先で結果を返します。

* **引数：**
  * `buf: &[u8]` — 送信するデータグラムのバイト列
  * `target: impl ToSocketAddrs` — 送信先アドレス
* **戻り値：** 送信したバイト数 [`IoResult<usize>`](../System.IO/types/IoError.md)
* **エラー条件：** 宛先候補が空の場合は [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)、送信エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### recv_from
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#recv_from)

```rust
pub fn recv_from(&self, buf: &mut [u8]) -> IoResult<(usize, SocketAddr)>
```

受信した 1 つのデータグラムを `buf` へ格納し、受信バイト数と送信元 [`SocketAddr`](../System.Net/types/IpAddresses.md) のタプルを同期的に返します。

* **引数：**
  * `buf: &mut [u8]` — 受信データ格納先スライス
* **戻り値：** [`IoResult<(usize, SocketAddr)>`](../System.IO/types/IoError.md)
* **エラー条件：** 非ブロッキングで受信キュー空の場合は [`IoErrorKind::WouldBlock`](../System.IO/types/IoError.md)、タイムアウト時は [`IoErrorKind::TimedOut`](../System.IO/types/IoError.md) を返します

### peek_from
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#peek_from)

```rust
pub fn peek_from(&self, buf: &mut [u8]) -> IoResult<(usize, SocketAddr)>
```

受信キューからデータグラムを取り除かずに（`MSG_PEEK`）内容と送信元 [`SocketAddr`](../System.Net/types/IpAddresses.md) を覗き見ます。

* **引数：**
  * `buf: &mut [u8]` — 覗き見たデータを格納するスライス
* **戻り値：** [`IoResult<(usize, SocketAddr)>`](../System.IO/types/IoError.md)
* **境界挙動：** Windows でデータグラムが `buf.len()` を超える場合、覗き見結果として先頭 `buf.len()` バイトと送信元アドレスを返します
* **エラー条件：** 非ブロッキングでデータがない場合は [`IoErrorKind::WouldBlock`](../System.IO/types/IoError.md) を返します

### send
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#send)

```rust
pub fn send(&self, buf: &[u8]) -> IoResult<usize>
```

[`connect`](#connect) で設定されたリモートアドレスへデータグラム `buf` を同期送信します。

* **引数：**
  * `buf: &[u8]` — 送信するデータグラム
* **戻り値：** 送信バイト数 [`IoResult<usize>`](../System.IO/types/IoError.md)
* **エラー条件：** 未接続時や送信エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### recv
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#recv)

```rust
pub fn recv(&self, buf: &mut [u8]) -> IoResult<usize>
```

[`connect`](#connect) で設定されたリモートアドレスからデータグラムを同期受信します。

* **引数：**
  * `buf: &mut [u8]` — 受信データ格納先スライス
* **戻り値：** 受信バイト数 [`IoResult<usize>`](../System.IO/types/IoError.md)
* **エラー条件：** 未接続時、タイムアウト時、または非ブロッキングでデータなし時は [`IoError`](../System.IO/types/IoError.md) を返します

### peek
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#peek)

```rust
pub fn peek(&self, buf: &mut [u8]) -> IoResult<usize>
```

[`connect`](#connect) で設定されたリモートアドレスからのデータグラムを受信キューから消費せずに同期で覗き見ます。

* **引数：**
  * `buf: &mut [u8]` — 覗き見たデータを格納するスライス
* **戻り値：** 覗き見たバイト数 [`IoResult<usize>`](../System.IO/types/IoError.md)
* **エラー条件：** 非ブロッキングでデータがない場合は [`IoErrorKind::WouldBlock`](../System.IO/types/IoError.md) を返します

### send_to_async
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#send_to_async)

```rust
pub async fn send_to_async(&self, buf: &[u8], target: impl ToSocketAddrs) -> IoResult<usize>
```

指定された宛先 `target` へデータグラム `buf` を非同期送信します（名前解決もワーカースレッド上で実行します）。

* **引数：**
  * `buf: &[u8]` — 送信するバイト列
  * `target: impl ToSocketAddrs` — 送信先アドレス
* **戻り値：** `impl Future<Output = ` [`IoResult<usize>`](../System.IO/types/IoError.md) `>`
* **エラー条件：** 名前解決失敗または送信時の OS エラーを [`IoError`](../System.IO/types/IoError.md) として返します

### send_to_with_token_async
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#send_to_with_token_async)

```rust
pub async fn send_to_with_token_async(
    &self,
    buf: &[u8],
    target: impl ToSocketAddrs,
    token: &CancellationToken,
) -> IoResult<usize>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながら指定宛先へ非同期送信します。名前解決段階および送信待機段階の双方でキャンセルを検知して中断できます。

* **引数：**
  * `buf: &[u8]` — 送信するバイト列
  * `target: impl ToSocketAddrs` — 送信先アドレス
  * `token: &CancellationToken` — キャンセルトークン
* **戻り値：** `impl Future<Output = ` [`IoResult<usize>`](../System.IO/types/IoError.md) `>`
* **エラー条件：** キャンセル時は [`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md)、候補空時は [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md) を返します

### recv_from_async
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#recv_from_async)

```rust
pub async fn recv_from_async(&self, buf: &mut [u8]) -> IoResult<(usize, SocketAddr)>
```

データグラムと送信元 [`SocketAddr`](../System.Net/types/IpAddresses.md) をワーカースレッド上で非同期受信します。

* **引数：**
  * `buf: &mut [u8]` — 受信データ格納先スライス
* **戻り値：** `impl Future<Output = ` [`IoResult<(usize, SocketAddr)>`](../System.IO/types/IoError.md) `>`
* **エラー条件：** 受信サイズがバッファ長を超えた場合は [`IoErrorKind::InvalidData`](../System.IO/types/IoError.md)、その他 OS エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### recv_from_with_token_async
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#recv_from_with_token_async)

```rust
pub async fn recv_from_with_token_async(
    &self,
    buf: &mut [u8],
    token: &CancellationToken,
) -> IoResult<(usize, SocketAddr)>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながらデータグラムと送信元 [`SocketAddr`](../System.Net/types/IpAddresses.md) を非同期受信します。

* **引数：**
  * `buf: &mut [u8]` — 受信データ格納先スライス
  * `token: &CancellationToken` — キャンセルトークン
* **戻り値：** `impl Future<Output = ` [`IoResult<(usize, SocketAddr)>`](../System.IO/types/IoError.md) `>`
* **エラー条件：** トークンキャンセル時は [`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md)、バッファ長超過時は [`IoErrorKind::InvalidData`](../System.IO/types/IoError.md) を返します

### peek_from_async
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#peek_from_async)

```rust
pub async fn peek_from_async(&self, buf: &mut [u8]) -> IoResult<(usize, SocketAddr)>
```

受信キューから消費せずにデータグラムと送信元アドレスを非同期で覗き見ます。

* **引数：**
  * `buf: &mut [u8]` — 覗き見データ格納先スライス
* **戻り値：** `impl Future<Output = ` [`IoResult<(usize, SocketAddr)>`](../System.IO/types/IoError.md) `>`
* **エラー条件：** バッファ長超過時は [`IoErrorKind::InvalidData`](../System.IO/types/IoError.md)、その他 OS エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### send_async
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#send_async)

```rust
pub async fn send_async(&self, buf: &[u8]) -> IoResult<usize>
```

[`connect`](#connect) 済みリモートアドレスへデータグラムを非同期送信します。

* **引数：**
  * `buf: &[u8]` — 送信するバイト列
* **戻り値：** `impl Future<Output = ` [`IoResult<usize>`](../System.IO/types/IoError.md) `>`
* **エラー条件：** 未接続時や送信エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### send_with_token_async
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#send_with_token_async)

```rust
pub async fn send_with_token_async(
    &self,
    buf: &[u8],
    token: &CancellationToken,
) -> IoResult<usize>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながら [`connect`](#connect) 済みリモートアドレスへデータグラムを非同期送信します。

* **引数：**
  * `buf: &[u8]` — 送信するバイト列
  * `token: &CancellationToken` — キャンセルトークン
* **戻り値：** `impl Future<Output = ` [`IoResult<usize>`](../System.IO/types/IoError.md) `>`
* **エラー条件：** トークンキャンセル時は [`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md)、その他 OS エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### recv_async
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#recv_async)

```rust
pub async fn recv_async(&self, buf: &mut [u8]) -> IoResult<usize>
```

[`connect`](#connect) 済みリモートアドレスからデータグラムを非同期受信します。

* **引数：**
  * `buf: &mut [u8]` — 受信データ格納先スライス
* **戻り値：** `impl Future<Output = ` [`IoResult<usize>`](../System.IO/types/IoError.md) `>`
* **エラー条件：** バッファ長超過時は [`IoErrorKind::InvalidData`](../System.IO/types/IoError.md)、その他 OS エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### recv_with_token_async
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#recv_with_token_async)

```rust
pub async fn recv_with_token_async(
    &self,
    buf: &mut [u8],
    token: &CancellationToken,
) -> IoResult<usize>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながら [`connect`](#connect) 済みリモートアドレスからデータグラムを非同期受信します。

* **引数：**
  * `buf: &mut [u8]` — 受信データ格納先スライス
  * `token: &CancellationToken` — キャンセルトークン
* **戻り値：** `impl Future<Output = ` [`IoResult<usize>`](../System.IO/types/IoError.md) `>`
* **エラー条件：** トークンキャンセル時は [`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md)、バッファ長超過時は [`IoErrorKind::InvalidData`](../System.IO/types/IoError.md) を返します

### peek_async
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#peek_async)

```rust
pub async fn peek_async(&self, buf: &mut [u8]) -> IoResult<usize>
```

[`connect`](#connect) 済みリモートアドレスからのデータグラムを受信キューから消費せずに非同期で覗き見ます。

* **引数：**
  * `buf: &mut [u8]` — 覗き見データ格納先スライス
* **戻り値：** `impl Future<Output = ` [`IoResult<usize>`](../System.IO/types/IoError.md) `>`
* **エラー条件：** バッファ長超過時は [`IoErrorKind::InvalidData`](../System.IO/types/IoError.md)、その他 OS エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### set_read_timeout
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#set_read_timeout)

```rust
pub fn set_read_timeout(&self, dur: Option<Duration>) -> IoResult<()>
```

同期受信（`recv` / `recv_from` / `peek` / `peek_from`）のタイムアウトを設定します。`None` で無期限待機に戻ります。

* **引数：**
  * `dur: Option<Duration>` — タイムアウト時間（`Some(d)` は最小 `1 ms`、最大 `u32::MAX ms` へクランプ）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** `Some(d)` で `d.is_zero()` を渡した場合は [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md) を返します

### set_write_timeout
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#set_write_timeout)

```rust
pub fn set_write_timeout(&self, dur: Option<Duration>) -> IoResult<()>
```

同期送信（`send` / `send_to`）のタイムアウトを設定します。`None` で無期限待機に戻ります。

* **引数：**
  * `dur: Option<Duration>` — タイムアウト時間（`Some(d)` は最小 `1 ms`、最大 `u32::MAX ms` へクランプ）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** `Some(d)` で `d.is_zero()` を渡した場合は [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md) を返します

### set_nonblocking
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#set_nonblocking)

```rust
pub fn set_nonblocking(&self, nonblocking: bool) -> IoResult<()>
```

ソケットの非ブロッキングモードを切り替えます。非ブロッキング有効時は受信キューが空の状態で [`recv_from`](#recv_from) 等を呼ぶと即座に [`IoErrorKind::WouldBlock`](../System.IO/types/IoError.md) を返します。

* **引数：**
  * `nonblocking: bool` — 非ブロッキングを有効にする場合は `true`
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** OS 側の設定失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### take_error
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#take_error)

```rust
pub fn take_error(&self) -> IoResult<Option<IoError>>
```

ソケットに保留されている OS エラー（`SO_ERROR`）を取得してクリアします。

* **引数：** なし
* **戻り値：** [`IoResult<Option<IoError>>`](../System.IO/types/IoError.md)（保留エラーがなければ `Ok(None)`）
* **エラー条件：** `getsockopt` 失敗時は `Err(IoError)` を返します

### set_broadcast
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#set_broadcast)

```rust
pub fn set_broadcast(&self, broadcast: bool) -> IoResult<()>
```

IPv4 ブロードキャストアドレス（`255.255.255.255` 等）への送信許可（`SO_BROADCAST`）を設定します。

* **引数：**
  * `broadcast: bool` — 許可する場合は `true`
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** OS 側の `setsockopt` 失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### broadcast
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#broadcast)

```rust
pub fn broadcast(&self) -> IoResult<bool>
```

現在のブロードキャスト送信許可設定（`SO_BROADCAST`）を取得します。

* **引数：** なし
* **戻り値：** [`IoResult<bool>`](../System.IO/types/IoError.md)
* **エラー条件：** 取得失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### set_ttl
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#set_ttl)

```rust
pub fn set_ttl(&self, ttl: u32) -> IoResult<()>
```

ユニキャストパケットの TTL（IPv6 ソケットの場合は `IPV6_UNICAST_HOPS`）を設定します。

* **引数：**
  * `ttl: u32` — 設定する TTL / ホップ値
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** 不正値指定または OS エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### ttl
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#ttl)

```rust
pub fn ttl(&self) -> IoResult<u32>
```

現在のユニキャスト TTL（IPv6 の場合はホップ数）を取得します。

* **引数：** なし
* **戻り値：** [`IoResult<u32>`](../System.IO/types/IoError.md)
* **エラー条件：** 取得失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### set_multicast_loop_v4
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#set_multicast_loop_v4)

```rust
pub fn set_multicast_loop_v4(&self, on: bool) -> IoResult<()>
```

IPv4 マルチキャスト送信パケットをローカルホスト上の自ノード受信ソケットへループバック配送するかどうか（`IP_MULTICAST_LOOP`）を設定します。

* **引数：**
  * `on: bool` — ローカルループバックを有効にする場合は `true`
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** `setsockopt` 失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### multicast_loop_v4
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#multicast_loop_v4)

```rust
pub fn multicast_loop_v4(&self) -> IoResult<bool>
```

IPv4 マルチキャストのローカルループバック設定を取得します。

* **引数：** なし
* **戻り値：** [`IoResult<bool>`](../System.IO/types/IoError.md)
* **エラー条件：** 取得失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### set_multicast_ttl_v4
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#set_multicast_ttl_v4)

```rust
pub fn set_multicast_ttl_v4(&self, ttl: u32) -> IoResult<()>
```

IPv4 マルチキャストパケットの TTL（`IP_MULTICAST_TTL`）を設定します。通常、`0` は同一ホスト限定、`1` は同一サブネット限定になります。

* **引数：**
  * `ttl: u32` — 設定するマルチキャスト TTL
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** 不正値または OS エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### multicast_ttl_v4
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#multicast_ttl_v4)

```rust
pub fn multicast_ttl_v4(&self) -> IoResult<u32>
```

IPv4 マルチキャスト送信時の TTL を取得します。

* **引数：** なし
* **戻り値：** [`IoResult<u32>`](../System.IO/types/IoError.md)
* **エラー条件：** 取得失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### set_multicast_if_v4
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#set_multicast_if_v4)

```rust
pub fn set_multicast_if_v4(&self, interface: Ipv4Addr) -> IoResult<()>
```

IPv4 マルチキャストデータグラムの送信元として使用するローカルネットワークインターフェース（[`Ipv4Addr`](../System.Net/types/IpAddresses.md)）を指定します（`IP_MULTICAST_IF`）。

* **引数：**
  * `interface: Ipv4Addr` — 送信元インターフェースの IPv4 アドレス（既定は `Ipv4Addr::UNSPECIFIED`）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** 指定アドレスが有効なインターフェースに該当しない場合等は [`IoError`](../System.IO/types/IoError.md) を返します

### join_multicast_v4
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#join_multicast_v4)

```rust
pub fn join_multicast_v4(&self, multiaddr: Ipv4Addr, interface: Ipv4Addr) -> IoResult<()>
```

指定したローカルインターフェース `interface` 上で IPv4 マルチキャストグループ `multiaddr` へ参加します（`IP_ADD_MEMBERSHIP`）。

* **引数：**
  * `multiaddr: Ipv4Addr` — 参加するマルチキャストグループアドレス（`224.0.0.0/4`）
  * `interface: Ipv4Addr` — 参加するローカルインターフェースの IPv4 アドレス（任意インターフェースなら `Ipv4Addr::UNSPECIFIED`）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** アドレス不正やインターフェース未存在時は [`IoError`](../System.IO/types/IoError.md) を返します

### leave_multicast_v4
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#leave_multicast_v4)

```rust
pub fn leave_multicast_v4(&self, multiaddr: Ipv4Addr, interface: Ipv4Addr) -> IoResult<()>
```

指定したローカルインターフェース `interface` から IPv4 マルチキャストグループ `multiaddr` を離脱します（`IP_DROP_MEMBERSHIP`）。

* **引数：**
  * `multiaddr: Ipv4Addr` — 離脱するマルチキャストグループアドレス
  * `interface: Ipv4Addr` — 参加時に指定したローカルインターフェースの IPv4 アドレス
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** 未参加グループ等の場合は [`IoError`](../System.IO/types/IoError.md) を返します

### set_multicast_loop_v6
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#set_multicast_loop_v6)

```rust
pub fn set_multicast_loop_v6(&self, on: bool) -> IoResult<()>
```

IPv6 マルチキャスト送信パケットをローカルホスト上へループバック配送するかどうか（`IPV6_MULTICAST_LOOP`）を設定します。

* **引数：**
  * `on: bool` — 有効にする場合は `true`
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** `setsockopt` 失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### multicast_loop_v6
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#multicast_loop_v6)

```rust
pub fn multicast_loop_v6(&self) -> IoResult<bool>
```

IPv6 マルチキャストのローカルループバック設定を取得します。

* **引数：** なし
* **戻り値：** [`IoResult<bool>`](../System.IO/types/IoError.md)
* **エラー条件：** 取得失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### set_multicast_hops_v6
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#set_multicast_hops_v6)

```rust
pub fn set_multicast_hops_v6(&self, hops: u32) -> IoResult<()>
```

IPv6 マルチキャスト送信時のホップリミット（`IPV6_MULTICAST_HOPS`）を設定します。

* **引数：**
  * `hops: u32` — ホップリミット値
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** 不正値または OS エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### multicast_hops_v6
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#multicast_hops_v6)

```rust
pub fn multicast_hops_v6(&self) -> IoResult<u32>
```

IPv6 マルチキャスト送信時のホップリミットを取得します。

* **引数：** なし
* **戻り値：** [`IoResult<u32>`](../System.IO/types/IoError.md)
* **エラー条件：** 取得失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### set_multicast_if_v6
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#set_multicast_if_v6)

```rust
pub fn set_multicast_if_v6(&self, interface: u32) -> IoResult<()>
```

IPv6 マルチキャスト送信に使用するネットワークインターフェースインデックス（`IPV6_MULTICAST_IF`、`0` で OS 既定）を設定します。

* **引数：**
  * `interface: u32` — インターフェースインデックス
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** 無効なインターフェースインデックス等では [`IoError`](../System.IO/types/IoError.md) を返します

### join_multicast_v6
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#join_multicast_v6)

```rust
pub fn join_multicast_v6(&self, multiaddr: Ipv6Addr, interface: u32) -> IoResult<()>
```

指定したインターフェースインデックス上で IPv6 マルチキャストグループ `multiaddr` へ参加します（`IPV6_ADD_MEMBERSHIP`）。

* **引数：**
  * `multiaddr: Ipv6Addr` — 参加する IPv6 マルチキャストグループアドレス（[`Ipv6Addr`](../System.Net/types/IpAddresses.md)）
  * `interface: u32` — インターフェースインデックス（`0` で OS 既定インターフェース）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** アドレス不正や未対応インターフェース時は [`IoError`](../System.IO/types/IoError.md) を返します

### leave_multicast_v6
[コード例を見る](../../examples/System.Net.Sockets/UdpSocket.md#leave_multicast_v6)

```rust
pub fn leave_multicast_v6(&self, multiaddr: Ipv6Addr, interface: u32) -> IoResult<()>
```

指定したインターフェースインデックスから IPv6 マルチキャストグループ `multiaddr` を離脱します（`IPV6_DROP_MEMBERSHIP`）。

* **引数：**
  * `multiaddr: Ipv6Addr` — 離脱する IPv6 マルチキャストグループアドレス
  * `interface: u32` — 参加時に指定したインターフェースインデックス
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** 未参加グループ等の場合は [`IoError`](../System.IO/types/IoError.md) を返します
