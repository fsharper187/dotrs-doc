[仕様トップ](../index.md) > [System.Net.Sockets](./index.md) > TcpStream ｜ [このクラスのコード例一覧へ](../../examples/System.Net.Sockets/TcpStream.md)

# TcpStream

同期・非同期・キャンセルトークン対応の TCP 接続ストリームです。[`Read`](../System.IO/types/Read.md)・[`Write`](../System.IO/types/Write.md)・[`AsyncRead`](../System.IO/types/AsyncRead.md)・[`AsyncWrite`](../System.IO/types/AsyncWrite.md) の各入出力トレイトを実装しており、[`BufReader`](../System.IO/BufReader.md) や [`BufWriter`](../System.IO/BufWriter.md)、[`TlsStream`](../System.Net.Security/TlsStream.md) 等の基盤ストリームとしてそのまま利用できます。

* **名前空間：** `dotrs::System::Net::Sockets`（`dotrs::prelude::TcpStream` でも再公開）
* **対応する .NET 11 型：** `System.Net.Sockets.TcpClient` および `System.Net.Sockets.NetworkStream`
* **必要な Cargo Feature：** `net`
* **実装トレイト：** `core::fmt::Debug`, [`Read`](../System.IO/types/Read.md), [`Write`](../System.IO/types/Write.md), [`AsyncRead`](../System.IO/types/AsyncRead.md), [`AsyncWrite`](../System.IO/types/AsyncWrite.md)

```rust
pub struct TcpStream { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`TcpClient` と `NetworkStream` の単一型統合：** .NET では接続管理の `TcpClient` と読み書き用の `NetworkStream`（`GetStream()`）が分かれていますが、`dotrs` では単一の `TcpStream` が接続確立・オプション設定・同期/非同期 I/O を一貫して提供します。
> * **全二重通信のための `try_clone` 分離：** [`AsyncRead`](../System.IO/types/AsyncRead.md) と [`AsyncWrite`](../System.IO/types/AsyncWrite.md) は `&mut self` を要求するため、読み取りタスクと書き込みタスクを別々に走らせる場合は [`try_clone`](#try_clone) で同一ソケットの共有ハンドルを複製します。一方、[`read_with_token_async`](#read_with_token_async) と [`write_with_token_async`](#write_with_token_async) は `&self` を取るため、複製なしでも共有参照から呼び出せます。
> * **タイムアウト指定の型と 0 拒否：** .NET ではミリ秒 `int` や [`TimeSpan`](../System/TimeSpan.md) で設定しますが、`dotrs` の [`connect_timeout`](#connect_timeout)・[`set_read_timeout`](#set_read_timeout)・[`set_write_timeout`](#set_write_timeout)・[`set_keepalive_time`](#set_keepalive_time) は `core::time::Duration` を受け取り、ゼロ時間（`Duration::ZERO`）を渡した場合は曖昧な即時失敗を防ぐため [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md) を返します（無期限待機へ戻す場合は `set_*_timeout(None)` を使用します）。
> * **キャンセルトークン対応の非破壊中断：** `connect_with_token_async` / `read_with_token_async` / `write_with_token_async` はキャンセル発生時に OS ソケットを破損させず [`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md) を返します。

## 実装トレイト一覧

| トレイト | 提供メソッド / 備考 |
| :--- | :--- |
| [`Read`](../System.IO/types/Read.md) | `read`（およびデフォルト実装 `read_exact`, `read_to_end`, `read_to_string`, `take`） |
| [`Write`](../System.IO/types/Write.md) | `write`, `flush`（およびデフォルト実装 `write_all`） |
| [`AsyncRead`](../System.IO/types/AsyncRead.md) | `read_async`（およびデフォルト実装 `read_exact_async`, `read_to_end_async`, `read_to_string_async`） |
| [`AsyncWrite`](../System.IO/types/AsyncWrite.md) | `write_async`, `flush_async`（およびデフォルト実装 `write_all_async`） |

## メソッド一覧

### 接続確立・複製・アドレス・シャットダウン

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `connect` | `TcpClient(hostname, port)` | [`IoResult<Self>`](../System.IO/types/IoError.md) | 指定アドレス候補へ順番に同期接続します | [例](../../examples/System.Net.Sockets/TcpStream.md#connect) |
| `connect_timeout` | `Socket.Connect` + タイムアウト | [`IoResult<Self>`](../System.IO/types/IoError.md) | タイムアウト付きで単一 [`SocketAddr`](../System.Net/types/IpAddresses.md) へ同期接続します | [例](../../examples/System.Net.Sockets/TcpStream.md#connect_timeout) |
| `connect_async` | `TcpClient.ConnectAsync` | [`IoResult<Self>`](../System.IO/types/IoError.md) | DNS 名前解決を含めて非同期で接続を確立します | [例](../../examples/System.Net.Sockets/TcpStream.md#connect_async) |
| `connect_with_token_async` | `TcpClient.ConnectAsync(..., CancellationToken)` | [`IoResult<Self>`](../System.IO/types/IoError.md) | キャンセルトークン監視付きで非同期接続を確立します | [例](../../examples/System.Net.Sockets/TcpStream.md#connect_with_token_async) |
| `connect_timeout_async` | 独自拡張 | [`IoResult<Self>`](../System.IO/types/IoError.md) | タイムアウト付きで非同期 TCP 接続を確立します | [例](../../examples/System.Net.Sockets/TcpStream.md#connect_timeout_async) |
| `try_clone` | 独自拡張 | [`IoResult<Self>`](../System.IO/types/IoError.md) | 同一ソケットを指す共有ハンドルを複製します | [例](../../examples/System.Net.Sockets/TcpStream.md#try_clone) |
| `local_addr` | `Socket.LocalEndPoint` | [`IoResult<SocketAddr>`](../System.IO/types/IoError.md) | ローカル側エンドポイントアドレスを取得します | [例](../../examples/System.Net.Sockets/TcpStream.md#local_addr) |
| `peer_addr` | `Socket.RemoteEndPoint` | [`IoResult<SocketAddr>`](../System.IO/types/IoError.md) | 接続先リモートエンドポイントアドレスを取得します | [例](../../examples/System.Net.Sockets/TcpStream.md#peer_addr) |
| `shutdown` | `Socket.Shutdown` | [`IoResult<()>`](../System.IO/types/IoError.md) | 読み取り側・書き込み側・または両方向をシャットダウンします | [例](../../examples/System.Net.Sockets/TcpStream.md#shutdown) |

### 覗き見・キャンセルトークン対応送受信

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `peek` | `Socket.Receive(..., SocketFlags.Peek)` | [`IoResult<usize>`](../System.IO/types/IoError.md) | 受信バッファからデータを消費せずに先頭を覗き見ます（同期） | [例](../../examples/System.Net.Sockets/TcpStream.md#peek) |
| `peek_async` | `Socket.ReceiveAsync(..., SocketFlags.Peek)` | [`IoResult<usize>`](../System.IO/types/IoError.md) | 受信バッファからデータを消費せずに先頭を覗き見ます（非同期） | [例](../../examples/System.Net.Sockets/TcpStream.md#peek_async) |
| `read_with_token_async` | `NetworkStream.ReadAsync(..., CancellationToken)` | [`IoResult<usize>`](../System.IO/types/IoError.md) | キャンセルトークン監視付きでデータを非同期受信します | [例](../../examples/System.Net.Sockets/TcpStream.md#read_with_token_async) |
| `write_with_token_async` | `NetworkStream.WriteAsync(..., CancellationToken)` | [`IoResult<usize>`](../System.IO/types/IoError.md) | キャンセルトークン監視付きでデータを非同期送信します | [例](../../examples/System.Net.Sockets/TcpStream.md#write_with_token_async) |

### ソケットオプション・状態確認

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `set_nodelay` | `TcpClient.NoDelay`（setter） | [`IoResult<()>`](../System.IO/types/IoError.md) | Nagle アルゴリズムの無効化（`TCP_NODELAY`）を設定します | [例](../../examples/System.Net.Sockets/TcpStream.md#set_nodelay) |
| `nodelay` | `TcpClient.NoDelay`（getter） | [`IoResult<bool>`](../System.IO/types/IoError.md) | 現在の `TCP_NODELAY` 設定を取得します | [例](../../examples/System.Net.Sockets/TcpStream.md#nodelay) |
| `set_ttl` | `Socket.Ttl`（setter） | [`IoResult<()>`](../System.IO/types/IoError.md) | IP パケットの TTL（IPv6 はホップリミット）を設定します | [例](../../examples/System.Net.Sockets/TcpStream.md#set_ttl) |
| `ttl` | `Socket.Ttl`（getter） | [`IoResult<u32>`](../System.IO/types/IoError.md) | 現在の TTL（IPv6 はホップリミット）を取得します | [例](../../examples/System.Net.Sockets/TcpStream.md#ttl) |
| `set_keepalive` | `SocketOptionName.KeepAlive`（setter） | [`IoResult<()>`](../System.IO/types/IoError.md) | TCP Keep-Alive の有効／無効を設定します | [例](../../examples/System.Net.Sockets/TcpStream.md#set_keepalive) |
| `keepalive` | `SocketOptionName.KeepAlive`（getter） | [`IoResult<bool>`](../System.IO/types/IoError.md) | TCP Keep-Alive の現在設定を取得します | [例](../../examples/System.Net.Sockets/TcpStream.md#keepalive) |
| `set_keepalive_time` | `SocketOptionName.TcpKeepAliveTime` | [`IoResult<()>`](../System.IO/types/IoError.md) | Keep-Alive を有効化し、初回送信までのアイドル時間を設定します | [例](../../examples/System.Net.Sockets/TcpStream.md#set_keepalive_time) |
| `set_nonblocking` | `Socket.Blocking`（setter） | [`IoResult<()>`](../System.IO/types/IoError.md) | ソケットの非ブロッキングモードを切り替えます | [例](../../examples/System.Net.Sockets/TcpStream.md#set_nonblocking) |
| `set_read_timeout` | `Socket.ReceiveTimeout` | [`IoResult<()>`](../System.IO/types/IoError.md) | 受信タイムアウトを設定します（`None` で無期限） | [例](../../examples/System.Net.Sockets/TcpStream.md#set_read_timeout) |
| `set_write_timeout` | `Socket.SendTimeout` | [`IoResult<()>`](../System.IO/types/IoError.md) | 送信タイムアウトを設定します（`None` で無期限） | [例](../../examples/System.Net.Sockets/TcpStream.md#set_write_timeout) |
| `take_error` | `SocketOptionName.Error` | [`IoResult<Option<IoError>>`](../System.IO/types/IoError.md) | ソケットに保留されている OS エラー（`SO_ERROR`）を取得・クリアします | [例](../../examples/System.Net.Sockets/TcpStream.md#take_error) |

### トレイト実装メソッド

| メソッド | 実装トレイト | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read` | [`Read`](../System.IO/types/Read.md) | [`IoResult<usize>`](../System.IO/types/IoError.md) | ソケットから同期でバイト列を読み取ります | [例](../../examples/System.Net.Sockets/TcpStream.md#read) |
| `write` | [`Write`](../System.IO/types/Write.md) | [`IoResult<usize>`](../System.IO/types/IoError.md) | ソケットへ同期でバイト列を書き込みます | [例](../../examples/System.Net.Sockets/TcpStream.md#write) |
| `flush` | [`Write`](../System.IO/types/Write.md) | [`IoResult<()>`](../System.IO/types/IoError.md) | 書き込みバッファをフラッシュします（TCP では即座に `Ok(())`） | [例](../../examples/System.Net.Sockets/TcpStream.md#flush) |
| `read_async` | [`AsyncRead`](../System.IO/types/AsyncRead.md) | [`IoResult<usize>`](../System.IO/types/IoError.md) | ワーカースレッド上で非同期読み取りを行います | [例](../../examples/System.Net.Sockets/TcpStream.md#read_async) |
| `write_async` | [`AsyncWrite`](../System.IO/types/AsyncWrite.md) | [`IoResult<usize>`](../System.IO/types/IoError.md) | ワーカースレッド上で非同期書き込みを行います | [例](../../examples/System.Net.Sockets/TcpStream.md#write_async) |
| `flush_async` | [`AsyncWrite`](../System.IO/types/AsyncWrite.md) | [`IoResult<()>`](../System.IO/types/IoError.md) | 非同期フラッシュを行います（TCP では即座に `Ok(())`） | [例](../../examples/System.Net.Sockets/TcpStream.md#flush_async) |

## メソッド詳細

### connect
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#connect)

```rust
pub fn connect(addrs: impl ToSocketAddrs) -> IoResult<Self>
```

指定された宛先（[`ToSocketAddrs`](../System.Net/types/ToSocketAddrs.md) 実装型）を解決し、得られた [`SocketAddr`](../System.Net/types/IpAddresses.md) 候補に対して先頭から順番に同期 TCP 接続を試行します。最初に接続が確立した時点で `TcpStream` を返します。

* **引数：**
  * `addrs: impl ToSocketAddrs` — 接続先アドレス（`"host:port"`, `("host", port)`, `SocketAddr` 等）
* **戻り値：** [`IoResult<TcpStream>`](../System.IO/types/IoError.md)
* **エラー条件：** 候補アドレス一覧が空の場合は [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)、すべての候補で接続に失敗した場合は最後の OS エラー（[`IoErrorKind::ConnectionRefused`](../System.IO/types/IoError.md) 等）を返します

### connect_timeout
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#connect_timeout)

```rust
pub fn connect_timeout(addr: &SocketAddr, timeout: Duration) -> IoResult<Self>
```

指定した単一の [`SocketAddr`](../System.Net/types/IpAddresses.md) に対して、最大待機時間 `timeout` を指定して同期 TCP 接続を行います。`timeout` はミリ秒精度（最小 `1 ms`、最大 `u64::MAX ms`）へ丸められて処理されます。

* **引数：**
  * `addr: &SocketAddr` — 接続先の単一ソケットアドレス
  * `timeout: Duration` — 接続確立までの最大待機時間
* **戻り値：** [`IoResult<TcpStream>`](../System.IO/types/IoError.md)
* **エラー条件：**
  * `timeout.is_zero()` の場合：[`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)
  * 指定時間内に接続が完了しなかった場合：[`IoErrorKind::TimedOut`](../System.IO/types/IoError.md)
  * 接続拒否等：[`IoErrorKind::ConnectionRefused`](../System.IO/types/IoError.md) 等

### connect_async
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#connect_async)

```rust
pub async fn connect_async(addrs: impl ToSocketAddrs) -> IoResult<Self>
```

[`ToSocketAddrs`](../System.Net/types/ToSocketAddrs.md) から解決プランを構築し、DNS 名前解決と TCP 接続試行を `Task::run` 上のワーカースレッドで非同期実行します。

* **引数：**
  * `addrs: impl ToSocketAddrs` — 接続先アドレス
* **戻り値：** `impl Future<Output = ` [`IoResult<TcpStream>`](../System.IO/types/IoError.md) `>`
* **エラー条件：** アドレス形式不正、名前解決失敗（[`IoErrorKind::HostNotFound`](../System.IO/types/IoError.md) 等）、または接続失敗時に [`IoError`](../System.IO/types/IoError.md) を返します

### connect_with_token_async
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#connect_with_token_async)

```rust
pub async fn connect_with_token_async(
    addrs: impl ToSocketAddrs,
    token: &CancellationToken,
) -> IoResult<Self>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながら非同期で DNS 名前解決および TCP 接続を行います。DNS 解決待機中とソケット接続待機中のどちらのフェーズでもキャンセル要求を検知して中断できます。

* **引数：**
  * `addrs: impl ToSocketAddrs` — 接続先アドレス
  * `token: &CancellationToken` — 接続処理を中断するためのキャンセルトークン
* **戻り値：** `impl Future<Output = ` [`IoResult<TcpStream>`](../System.IO/types/IoError.md) `>`
* **境界挙動：** 呼び出し時点で既にキャンセル済みの場合、または候補リストが空の場合は即座にエラー（[`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md) / [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)）を返します
* **エラー条件：** キャンセル時は [`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md)、それ以外は名前解決または接続時の OS エラーを返します

### connect_timeout_async
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#connect_timeout_async)

```rust
pub async fn connect_timeout_async(addr: SocketAddr, timeout: Duration) -> IoResult<Self>
```

[`connect_timeout`](#connect_timeout) を `Task::run` 上で非同期実行します。

* **引数：**
  * `addr: SocketAddr` — 接続先の単一ソケットアドレス
  * `timeout: Duration` — 最大待機時間
* **戻り値：** `impl Future<Output = ` [`IoResult<TcpStream>`](../System.IO/types/IoError.md) `>`
* **エラー条件：** `timeout.is_zero()` の場合は [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)、タイムアウト時は [`IoErrorKind::TimedOut`](../System.IO/types/IoError.md) を返します

### try_clone
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#try_clone)

```rust
pub fn try_clone(&self) -> IoResult<Self>
```

同一の TCP ソケットを参照する新しい `TcpStream` ハンドルを返します。読み取り用タスクと書き込み用タスクでそれぞれ `&mut TcpStream` を所有して全二重通信を行いたい場合に利用します。

* **引数：** なし
* **戻り値：** [`IoResult<TcpStream>`](../System.IO/types/IoError.md)（内部の `Arc` を複製するため常に `Ok(...)` を返します）

### local_addr
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#local_addr)

```rust
pub fn local_addr(&self) -> IoResult<SocketAddr>
```

この TCP ソケットのローカル側エンドポイント（ローカル IP とポート番号）を取得します。

* **引数：** なし
* **戻り値：** [`IoResult<SocketAddr>`](../System.IO/types/IoError.md)
* **エラー条件：** OS からの取得失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### peer_addr
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#peer_addr)

```rust
pub fn peer_addr(&self) -> IoResult<SocketAddr>
```

接続先リモートエンドポイントの [`SocketAddr`](../System.Net/types/IpAddresses.md) を取得します。

* **引数：** なし
* **戻り値：** [`IoResult<SocketAddr>`](../System.IO/types/IoError.md)
* **エラー条件：** 未接続やソケットエラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### shutdown
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#shutdown)

```rust
pub fn shutdown(&self, how: Shutdown) -> IoResult<()>
```

[`Shutdown`](./types/Shutdown.md) で指定された方向（`Read` / `Write` / `Both`）の通信をシャットダウンします。特に `Shutdown::Write` は送信完了を相手へ FIN（EOF）として通知しつつ、応答の受信を継続する半閉鎖パターンに有用です。

* **引数：**
  * `how: Shutdown` — シャットダウン方向（[`Shutdown`](./types/Shutdown.md)）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** 接続が既に切断されている場合や OS エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### peek
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#peek)

```rust
pub fn peek(&self, buf: &mut [u8]) -> IoResult<usize>
```

OS の受信バッファからデータを取り除かずに（`MSG_PEEK`）先頭データを `buf` へコピーし、読み取ったバイト数を返します。次回の `read` / `peek` でも同じバイト列が引き続き参照できます。

* **引数：**
  * `buf: &mut [u8]` — 覗き見たデータを格納するバッファ
* **戻り値：** 覗き見たバイト数 [`IoResult<usize>`](../System.IO/types/IoError.md)
* **エラー条件：** 非ブロッキングで受信データがない場合は [`IoErrorKind::WouldBlock`](../System.IO/types/IoError.md) を返します

### peek_async
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#peek_async)

```rust
pub async fn peek_async(&self, buf: &mut [u8]) -> IoResult<usize>
```

[`peek`](#peek) をワーカースレッド上で非同期実行します。

* **引数：**
  * `buf: &mut [u8]` — 覗き見たデータを格納するバッファ
* **戻り値：** `impl Future<Output = ` [`IoResult<usize>`](../System.IO/types/IoError.md) `>`
* **境界挙動：** `buf.is_empty()` の場合はワーカーを起動せず即座に `Ok(0)` を返します
* **エラー条件：** 覗き見結果がバッファ長を超過した場合は [`IoErrorKind::InvalidData`](../System.IO/types/IoError.md)、その他 OS エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### read_with_token_async
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#read_with_token_async)

```rust
pub async fn read_with_token_async(
    &self,
    buf: &mut [u8],
    token: &CancellationToken,
) -> IoResult<usize>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながら非同期で受信データを `buf` へ読み込みます。受信待機中にトークンがキャンセルされるとソケットを壊さず即座に待機を中断します。

* **引数：**
  * `buf: &mut [u8]` — 受信データ格納先スライス
  * `token: &CancellationToken` — 受信待機を中断するためのキャンセルトークン
* **戻り値：** `impl Future<Output = ` [`IoResult<usize>`](../System.IO/types/IoError.md) `>`
* **境界挙動：**
  * 呼び出し時に既にキャンセル済みの場合：ワーカーを起動せず [`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md) を返します
  * `buf.is_empty()` の場合（未キャンセル時）：即座に `Ok(0)` を返します
* **エラー条件：** トークンキャンセル時は [`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md)、受信サイズがバッファ長を超えた場合は [`IoErrorKind::InvalidData`](../System.IO/types/IoError.md) を返します

### write_with_token_async
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#write_with_token_async)

```rust
pub async fn write_with_token_async(
    &self,
    buf: &[u8],
    token: &CancellationToken,
) -> IoResult<usize>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) を監視しながら非同期で `buf` のバイト列を送信します。

* **引数：**
  * `buf: &[u8]` — 送信するバイト列
  * `token: &CancellationToken` — 送信待機を中断するためのキャンセルトークン
* **戻り値：** `impl Future<Output = ` [`IoResult<usize>`](../System.IO/types/IoError.md) `>`
* **境界挙動：**
  * 呼び出し時に既にキャンセル済みの場合：[`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md) を返します
  * `buf.is_empty()` の場合（未キャンセル時）：即座に `Ok(0)` を返します
* **エラー条件：** トークンキャンセル時は [`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md)、その他 OS エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### set_nodelay
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#set_nodelay)

```rust
pub fn set_nodelay(&self, nodelay: bool) -> IoResult<()>
```

`TCP_NODELAY` ソケットオプションを設定します。`true` を設定すると Nagle アルゴリズムが無効化され、小さなパケットを遅延なく即時送信します。

* **引数：**
  * `nodelay: bool` — Nagle アルゴリズムを無効化する場合は `true`
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** OS 側の `setsockopt` 失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### nodelay
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#nodelay)

```rust
pub fn nodelay(&self) -> IoResult<bool>
```

現在の `TCP_NODELAY` 設定を取得します。

* **引数：** なし
* **戻り値：** [`IoResult<bool>`](../System.IO/types/IoError.md)
* **エラー条件：** OS からの取得失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### set_ttl
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#set_ttl)

```rust
pub fn set_ttl(&self, ttl: u32) -> IoResult<()>
```

このソケットから送信される IP パケットの TTL（IPv6 ソケットの場合はホップリミット）を設定します。

* **引数：**
  * `ttl: u32` — 設定する TTL 値
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** 不正値指定や OS エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### ttl
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#ttl)

```rust
pub fn ttl(&self) -> IoResult<u32>
```

現在の TTL（IPv6 ソケットの場合はホップリミット）を取得します。

* **引数：** なし
* **戻り値：** [`IoResult<u32>`](../System.IO/types/IoError.md)
* **エラー条件：** OS からの取得失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### set_keepalive
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#set_keepalive)

```rust
pub fn set_keepalive(&self, keepalive: bool) -> IoResult<()>
```

TCP Keep-Alive（`SO_KEEPALIVE`）の有効／無効を設定します。

* **引数：**
  * `keepalive: bool` — 有効にする場合は `true`
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** OS 側の `setsockopt` 失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### keepalive
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#keepalive)

```rust
pub fn keepalive(&self) -> IoResult<bool>
```

現在の TCP Keep-Alive（`SO_KEEPALIVE`）設定を取得します。

* **引数：** なし
* **戻り値：** [`IoResult<bool>`](../System.IO/types/IoError.md)
* **エラー条件：** OS からの取得失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### set_keepalive_time
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#set_keepalive_time)

```rust
pub fn set_keepalive_time(&self, idle: Duration) -> IoResult<()>
```

TCP Keep-Alive を自動的に有効化（`SO_KEEPALIVE = true`）したうえで、最初の Keep-Alive プローブ送信までのアイドル待機時間 `idle` と再送間隔（`idle_ms.min(1000).max(1)` ms）を設定します。

* **引数：**
  * `idle: Duration` — 無通信状態からプローブ送信開始までの待機時間
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **境界挙動：** Linux では秒単位（切り上げ、範囲 `1..=32767` 秒）の `TCP_KEEPIDLE` / `TCP_KEEPINTVL` として設定され、Windows ではミリ秒単位の `SIO_KEEPALIVE_VALS` として設定されます
* **エラー条件：** `idle.is_zero()` の場合は [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)、その他 OS エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### set_nonblocking
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#set_nonblocking)

```rust
pub fn set_nonblocking(&self, nonblocking: bool) -> IoResult<()>
```

ソケットの非ブロッキングモードを切り替えます。非ブロッキングモード中に送受信データが準備できていない場合、`read` / `write` / `peek` は [`IoErrorKind::WouldBlock`](../System.IO/types/IoError.md) を返します。

* **引数：**
  * `nonblocking: bool` — 非ブロッキングモードを有効にする場合は `true`
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** OS 側の設定変更失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### set_read_timeout
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#set_read_timeout)

```rust
pub fn set_read_timeout(&self, dur: Option<Duration>) -> IoResult<()>
```

同期読み取り（`read` / `peek`）のタイムアウト時間を設定します。`None` を渡すと無期限待機へ戻ります。

* **引数：**
  * `dur: Option<Duration>` — タイムアウト時間（`Some(d)` は最小 `1 ms`、最大 `u32::MAX ms` へクランプ）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** `Some(d)` で `d.is_zero()` を渡した場合は [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)、OS 側の設定失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### set_write_timeout
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#set_write_timeout)

```rust
pub fn set_write_timeout(&self, dur: Option<Duration>) -> IoResult<()>
```

同期書き込み（`write`）のタイムアウト時間を設定します。`None` を渡すと無期限待機へ戻ります。

* **引数：**
  * `dur: Option<Duration>` — タイムアウト時間（`Some(d)` は最小 `1 ms`、最大 `u32::MAX ms` へクランプ）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** `Some(d)` で `d.is_zero()` を渡した場合は [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md)、OS 側の設定失敗時は [`IoError`](../System.IO/types/IoError.md) を返します

### take_error
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#take_error)

```rust
pub fn take_error(&self) -> IoResult<Option<IoError>>
```

ソケットに保留されている OS エラー（`SO_ERROR`）を取得し、ソケット側の保留エラー状態をクリアします。保留エラーが存在しない場合は `Ok(None)` を返します。

* **引数：** なし
* **戻り値：** [`IoResult<Option<IoError>>`](../System.IO/types/IoError.md)
* **エラー条件：** `getsockopt` 呼び出し自体が失敗した場合は `Err(IoError)` を返します

### read
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#read)

```rust
fn read(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

[`Read::read`](../System.IO/types/Read.md#read) の実装です。ソケットから利用可能なバイト列を同期読み取りし、読み取ったバイト数を返します。相手側が送信を終了（EOF）した場合は `Ok(0)` を返します。

* **引数：**
  * `buf: &mut [u8]` — 読み取ったバイト列を格納するバッファ
* **戻り値：** 読み取ったバイト数 [`IoResult<usize>`](../System.IO/types/IoError.md)
* **エラー条件：** タイムアウト時は [`IoErrorKind::TimedOut`](../System.IO/types/IoError.md)、非ブロッキングでデータなし時は [`IoErrorKind::WouldBlock`](../System.IO/types/IoError.md)、接続リセット時は [`IoErrorKind::ConnectionReset`](../System.IO/types/IoError.md) 等を返します

### write
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#write)

```rust
fn write(&mut self, buf: &[u8]) -> IoResult<usize>
```

[`Write::write`](../System.IO/types/Write.md#write) の実装です。`buf` の先頭からソケットへ同期書き込みを行い、実際に書き込まれたバイト数を返します。全量を確実に送信するにはトレイトのデフォルト実装 [`write_all`](../System.IO/types/Write.md#write_all) を使用してください。

* **引数：**
  * `buf: &[u8]` — 送信するバイト列
* **戻り値：** 書き込まれたバイト数 [`IoResult<usize>`](../System.IO/types/IoError.md)
* **エラー条件：** 相手側クローズ後の送信時は [`IoErrorKind::BrokenPipe`](../System.IO/types/IoError.md) 等の [`IoError`](../System.IO/types/IoError.md) を返します

### flush
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#flush)

```rust
fn flush(&mut self) -> IoResult<()>
```

[`Write::flush`](../System.IO/types/Write.md#flush) の実装です。`TcpStream` 自身はユーザー空間の書き込みバッファを持たないため、常に即座に `Ok(())` を返します。

* **引数：** なし
* **戻り値：** 常に `Ok(())`

### read_async
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#read_async)

```rust
async fn read_async(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

[`AsyncRead::read_async`](../System.IO/types/AsyncRead.md#read_async) の実装です。`Task::run` 上のワーカースレッドで非同期読み取りを実行します。

* **引数：**
  * `buf: &mut [u8]` — 受信データ格納先スライス
* **戻り値：** `impl Future<Output = ` [`IoResult<usize>`](../System.IO/types/IoError.md) `>`
* **境界挙動：** `buf.is_empty()` の場合はワーカーを起動せず即座に `Ok(0)` を返します
* **エラー条件：** 受信サイズがバッファ長を超過した場合は [`IoErrorKind::InvalidData`](../System.IO/types/IoError.md)、その他 OS エラー時は [`IoError`](../System.IO/types/IoError.md) を返します

### write_async
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#write_async)

```rust
async fn write_async(&mut self, buf: &[u8]) -> IoResult<usize>
```

[`AsyncWrite::write_async`](../System.IO/types/AsyncWrite.md#write_async) の実装です。`Task::run` 上のワーカースレッドで非同期書き込みを実行します。全量を確実に送信するには [`write_all_async`](../System.IO/types/AsyncWrite.md#write_all_async) を使用してください。

* **引数：**
  * `buf: &[u8]` — 送信するバイト列
* **戻り値：** `impl Future<Output = ` [`IoResult<usize>`](../System.IO/types/IoError.md) `>`
* **境界挙動：** `buf.is_empty()` の場合はワーカーを起動せず即座に `Ok(0)` を返します
* **エラー条件：** 送信時の OS エラーを [`IoError`](../System.IO/types/IoError.md) として返します

### flush_async
[コード例を見る](../../examples/System.Net.Sockets/TcpStream.md#flush_async)

```rust
async fn flush_async(&mut self) -> IoResult<()>
```

[`AsyncWrite::flush_async`](../System.IO/types/AsyncWrite.md#flush_async) の実装です。`TcpStream` 自身はユーザー空間の書き込みバッファを持たないため、常に `Ok(())` を返します。

* **引数：** なし
* **戻り値：** `impl Future<Output = ` [`IoResult<()>`](../System.IO/types/IoError.md) `>`（常に `Ok(())`）
