[仕様トップ](../index.md) > [runtime](./index.md) > BareMetalNetDriver ｜ [このトレイトのコード例一覧へ](../../examples/runtime/BareMetalNetDriver.md)

# BareMetalNetDriver

ベアメタル（`x86_64-unknown-none`）や UEFI（`x86_64-unknown-uefi`）環境、独自 OS 向けに TCP ストリーム・TCP リスナー・UDP ソケット・DNS 解決・ローカル IP 探索を `dotrs` のネットワーク層（`System::Net` / `System::Net::Sockets` / `Http` 等）へ接続するためのオブジェクト安全トレイトです。

* **名前空間：** `dotrs::runtime`
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** なし（常時有効。`standalone-runtime` の有効／無効を問わず全 5 ターゲットで公開）

> [!NOTE]
> **設計上の重要ポイント**
> * **オブジェクト安全性（dyn 互換）の保証：** [`try_register_net_driver`](./Runtime.md#try_register_net_driver) へ `&'static dyn BareMetalNetDriver` として登録できるよう、関連定数やジェネリックメソッドを持たない設計です。
> * **デフォルト実装の挙動：** `*_flush`, `*_set_nodelay`, `*_set_nonblocking`, `*_set_timeouts`, `*_set_broadcast`, `*_close` の各制御・解放メソッドは既定で `Ok(())` を返し、その他のメソッドは既定で `Err(`[`RuntimeErrorKind::UnsupportedPlatform`](./types/RuntimeError.md)`)` を返します。
> * **TLS 非依存：** OS ネイティブ TLS ライブラリ（`secur32` / `libssl` 等）は `uefi` / `none` へリンクされないため、`TlsStream` は未登録時・登録時を問わず安全に `Err` を返します。

## メソッド一覧

### TCP Stream

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :---: |
| `tcp_connect(&self, addr, timeout_ms)` | `Result<u64, RuntimeError>` | 指定アドレスへ TCP 接続しハンドルを返す | [例](../../examples/runtime/BareMetalNetDriver.md#tcp_connect) |
| `tcp_read(&self, handle, buf)` | `Result<usize, RuntimeError>` | TCP ストリームから受信 | [例](../../examples/runtime/BareMetalNetDriver.md#tcp_read) |
| `tcp_write(&self, handle, buf)` | `Result<usize, RuntimeError>` | TCP ストリームへ送信 | [例](../../examples/runtime/BareMetalNetDriver.md#tcp_write) |
| `tcp_flush(&self, handle)` | `Result<(), RuntimeError>` | 送信バッファをフラッシュ（既定：`Ok(())`） | [例](../../examples/runtime/BareMetalNetDriver.md#tcp_flush) |
| `tcp_shutdown(&self, handle, read, write)` | `Result<(), RuntimeError>` | 読込／書込方向の片方向または双方向を閉じる | [例](../../examples/runtime/BareMetalNetDriver.md#tcp_shutdown) |
| `tcp_set_nodelay(&self, handle, nodelay)` | `Result<(), RuntimeError>` | `TCP_NODELAY` を設定（既定：`Ok(())`） | [例](../../examples/runtime/BareMetalNetDriver.md#tcp_set_nodelay) |
| `tcp_set_nonblocking(&self, handle, nonblocking)` | `Result<(), RuntimeError>` | ノンブロッキングモードを設定（既定：`Ok(())`） | [例](../../examples/runtime/BareMetalNetDriver.md#tcp_set_nonblocking) |
| `tcp_set_timeouts(&self, handle, read_ms, write_ms)` | `Result<(), RuntimeError>` | 送受信タイムアウト（ms）を設定（既定：`Ok(())`） | [例](../../examples/runtime/BareMetalNetDriver.md#tcp_set_timeouts) |
| `tcp_peer_addr(&self, handle)` | `Result<SocketAddr, RuntimeError>` | 接続先ピアアドレスを取得 | [例](../../examples/runtime/BareMetalNetDriver.md#tcp_peer_addr) |
| `tcp_local_addr(&self, handle)` | `Result<SocketAddr, RuntimeError>` | ローカルエンドポイントを取得 | [例](../../examples/runtime/BareMetalNetDriver.md#tcp_local_addr) |
| `tcp_close(&self, handle)` | `Result<(), RuntimeError>` | TCP ストリームハンドルを解放（既定：`Ok(())`） | [例](../../examples/runtime/BareMetalNetDriver.md#tcp_close) |

### TCP Listener

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :---: |
| `tcp_bind(&self, addr)` | `Result<u64, RuntimeError>` | 指定アドレスで TCP リスナーを待ち受け開始 | [例](../../examples/runtime/BareMetalNetDriver.md#tcp_bind) |
| `tcp_accept(&self, listener)` | `Result<(u64, SocketAddr), RuntimeError>` | 着信接続を受理し `(ハンドル, 接続元)` を返す | [例](../../examples/runtime/BareMetalNetDriver.md#tcp_accept) |
| `tcp_listener_set_nonblocking(&self, listener, nonblocking)` | `Result<(), RuntimeError>` | リスナーのノンブロッキング設定（既定：`Ok(())`） | [例](../../examples/runtime/BareMetalNetDriver.md#tcp_listener_set_nonblocking) |
| `tcp_listener_local_addr(&self, listener)` | `Result<SocketAddr, RuntimeError>` | リスナーの待ち受けアドレスを取得 | [例](../../examples/runtime/BareMetalNetDriver.md#tcp_listener_local_addr) |
| `tcp_listener_close(&self, listener)` | `Result<(), RuntimeError>` | リスナーハンドルを解放（既定：`Ok(())`） | [例](../../examples/runtime/BareMetalNetDriver.md#tcp_listener_close) |

### UDP Socket

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :---: |
| `udp_bind(&self, addr)` | `Result<u64, RuntimeError>` | 指定アドレスに UDP ソケットをバインド | [例](../../examples/runtime/BareMetalNetDriver.md#udp_bind) |
| `udp_send_to(&self, handle, buf, target)` | `Result<usize, RuntimeError>` | 指定宛先へ UDP データグラムを送信 | [例](../../examples/runtime/BareMetalNetDriver.md#udp_send_to) |
| `udp_recv_from(&self, handle, buf)` | `Result<(usize, SocketAddr), RuntimeError>` | UDP データグラムを受信し送信元アドレスも返す | [例](../../examples/runtime/BareMetalNetDriver.md#udp_recv_from) |
| `udp_connect(&self, handle, addr)` | `Result<(), RuntimeError>` | UDP ソケットの既定接続先を設定 | [例](../../examples/runtime/BareMetalNetDriver.md#udp_connect) |
| `udp_send(&self, handle, buf)` | `Result<usize, RuntimeError>` | 接続済み UDP ソケットへ送信 | [例](../../examples/runtime/BareMetalNetDriver.md#udp_send) |
| `udp_recv(&self, handle, buf)` | `Result<usize, RuntimeError>` | 接続済み UDP ソケットから受信 | [例](../../examples/runtime/BareMetalNetDriver.md#udp_recv) |
| `udp_set_broadcast(&self, handle, on)` | `Result<(), RuntimeError>` | ブロードキャスト送信許可を設定（既定：`Ok(())`） | [例](../../examples/runtime/BareMetalNetDriver.md#udp_set_broadcast) |
| `udp_set_nonblocking(&self, handle, nonblocking)` | `Result<(), RuntimeError>` | ノンブロッキング設定（既定：`Ok(())`） | [例](../../examples/runtime/BareMetalNetDriver.md#udp_set_nonblocking) |
| `udp_set_timeouts(&self, handle, read_ms, write_ms)` | `Result<(), RuntimeError>` | 送受信タイムアウト（ms）を設定（既定：`Ok(())`） | [例](../../examples/runtime/BareMetalNetDriver.md#udp_set_timeouts) |
| `udp_local_addr(&self, handle)` | `Result<SocketAddr, RuntimeError>` | UDP ソケットのローカルアドレスを取得 | [例](../../examples/runtime/BareMetalNetDriver.md#udp_local_addr) |
| `udp_close(&self, handle)` | `Result<(), RuntimeError>` | UDP ソケットハンドルを解放（既定：`Ok(())`） | [例](../../examples/runtime/BareMetalNetDriver.md#udp_close) |

### DNS ＆ ローカル IP

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :---: |
| `resolve_host(&self, host, out)` | `Result<usize, RuntimeError>` | ホスト名を IP アドレス列へ解決し格納件数を返す | [例](../../examples/runtime/BareMetalNetDriver.md#resolve_host) |
| `local_ip_for(&self, remote)` | `Result<IpAddr, RuntimeError>` | 指定宛先への送信元ローカル IP アドレスを返す | [例](../../examples/runtime/BareMetalNetDriver.md#local_ip_for) |

## メソッド詳細

### tcp_connect

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#tcp_connect)

```rust
fn tcp_connect(&self, _addr: SocketAddr, _timeout_ms: Option<u64>) -> Result<u64, RuntimeError>
```

指定されたリモート `SocketAddr` へ TCP 接続を確立し、ソケットハンドルを返します。既定実装は `Err(RuntimeErrorKind::UnsupportedPlatform)`。

### tcp_read

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#tcp_read)

```rust
fn tcp_read(&self, _handle: u64, _buf: &mut [u8]) -> Result<usize, RuntimeError>
```

接続済み TCP ハンドルから受信バイトを `buf` へ格納し、受信長を返します（EOF 時は `Ok(0)`）。既定実装は `Err(UnsupportedPlatform)`。

### tcp_write

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#tcp_write)

```rust
fn tcp_write(&self, _handle: u64, _buf: &[u8]) -> Result<usize, RuntimeError>
```

接続済み TCP ハンドルへ `buf` を送信し、実際に書き込まれたバイト数を返します。既定実装は `Err(UnsupportedPlatform)`。

### tcp_flush

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#tcp_flush)

```rust
fn tcp_flush(&self, _handle: u64) -> Result<(), RuntimeError>
```

TCP 送信バッファをフラッシュします。既定実装は `Ok(())`。

### tcp_shutdown

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#tcp_shutdown)

```rust
fn tcp_shutdown(&self, _handle: u64, _read: bool, _write: bool) -> Result<(), RuntimeError>
```

TCP ストリームの受信（`read`）／送信（`write`）方向を停止します。既定実装は `Err(UnsupportedPlatform)`。

### tcp_set_nodelay

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#tcp_set_nodelay)

```rust
fn tcp_set_nodelay(&self, _handle: u64, _nodelay: bool) -> Result<(), RuntimeError>
```

Nagle アルゴリズムの無効化設定（`TCP_NODELAY`）を切り替えます。既定実装は `Ok(())`。

### tcp_set_nonblocking

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#tcp_set_nonblocking)

```rust
fn tcp_set_nonblocking(&self, _handle: u64, _nonblocking: bool) -> Result<(), RuntimeError>
```

TCP ストリームのノンブロッキングモードを設定します。既定実装は `Ok(())`。

### tcp_set_timeouts

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#tcp_set_timeouts)

```rust
fn tcp_set_timeouts(
    &self,
    _handle: u64,
    _read_ms: Option<u64>,
    _write_ms: Option<u64>,
) -> Result<(), RuntimeError>
```

TCP 読み取り／書き込みのタイムアウト（ミリ秒、`None` で無期限）を設定します。既定実装は `Ok(())`。

### tcp_peer_addr

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#tcp_peer_addr)

```rust
fn tcp_peer_addr(&self, _handle: u64) -> Result<SocketAddr, RuntimeError>
```

接続先ピアの `SocketAddr` を返します。既定実装は `Err(UnsupportedPlatform)`。

### tcp_local_addr

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#tcp_local_addr)

```rust
fn tcp_local_addr(&self, _handle: u64) -> Result<SocketAddr, RuntimeError>
```

TCP ストリームに割り当てられたローカル `SocketAddr` を返します。既定実装は `Err(UnsupportedPlatform)`。

### tcp_close

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#tcp_close)

```rust
fn tcp_close(&self, _handle: u64) -> Result<(), RuntimeError>
```

TCP ストリームハンドルを閉じて資源を解放します。既定実装は `Ok(())`。

### tcp_bind

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#tcp_bind)

```rust
fn tcp_bind(&self, _addr: SocketAddr) -> Result<u64, RuntimeError>
```

指定アドレスで待ち受け TCP リスナーを作成し、リスナーハンドルを返します。既定実装は `Err(UnsupportedPlatform)`。

### tcp_accept

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#tcp_accept)

```rust
fn tcp_accept(&self, _listener: u64) -> Result<(u64, SocketAddr), RuntimeError>
```

リスナーへ到着した接続を 1 件受理し、`(接続ハンドル, 接続元 SocketAddr)` を返します。既定実装は `Err(UnsupportedPlatform)`。

### tcp_listener_set_nonblocking

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#tcp_listener_set_nonblocking)

```rust
fn tcp_listener_set_nonblocking(&self, _listener: u64, _nonblocking: bool) -> Result<(), RuntimeError>
```

TCP リスナーのノンブロッキングモードを設定します。既定実装は `Ok(())`。

### tcp_listener_local_addr

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#tcp_listener_local_addr)

```rust
fn tcp_listener_local_addr(&self, _listener: u64) -> Result<SocketAddr, RuntimeError>
```

TCP リスナーのローカル待ち受けアドレスを返します。既定実装は `Err(UnsupportedPlatform)`。

### tcp_listener_close

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#tcp_listener_close)

```rust
fn tcp_listener_close(&self, _listener: u64) -> Result<(), RuntimeError>
```

TCP リスナーハンドルを閉じて資源を解放します。既定実装は `Ok(())`。

### udp_bind

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#udp_bind)

```rust
fn udp_bind(&self, _addr: SocketAddr) -> Result<u64, RuntimeError>
```

指定アドレスへ UDP ソケットをバインドし、ハンドルを返します。既定実装は `Err(UnsupportedPlatform)`。

### udp_send_to

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#udp_send_to)

```rust
fn udp_send_to(&self, _handle: u64, _buf: &[u8], _target: SocketAddr) -> Result<usize, RuntimeError>
```

`target` へ UDP データグラムを送信し、送信バイト数を返します。既定実装は `Err(UnsupportedPlatform)`。

### udp_recv_from

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#udp_recv_from)

```rust
fn udp_recv_from(&self, _handle: u64, _buf: &mut [u8]) -> Result<(usize, SocketAddr), RuntimeError>
```

UDP データグラムを `buf` へ受信し、`(受信バイト数, 送信元 SocketAddr)` を返します。既定実装は `Err(UnsupportedPlatform)`。

### udp_connect

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#udp_connect)

```rust
fn udp_connect(&self, _handle: u64, _addr: SocketAddr) -> Result<(), RuntimeError>
```

UDP ソケットに既定リモートアドレスを設定します。既定実装は `Err(UnsupportedPlatform)`。

### udp_send

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#udp_send)

```rust
fn udp_send(&self, _handle: u64, _buf: &[u8]) -> Result<usize, RuntimeError>
```

`udp_connect` で設定された相手へ UDP データグラムを送信します。既定実装は `Err(UnsupportedPlatform)`。

### udp_recv

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#udp_recv)

```rust
fn udp_recv(&self, _handle: u64, _buf: &mut [u8]) -> Result<usize, RuntimeError>
```

`udp_connect` 済みの相手から UDP データグラムを受信します。既定実装は `Err(UnsupportedPlatform)`。

### udp_set_broadcast

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#udp_set_broadcast)

```rust
fn udp_set_broadcast(&self, _handle: u64, _on: bool) -> Result<(), RuntimeError>
```

UDP ブロードキャスト送信の許可／禁止を設定します。既定実装は `Ok(())`。

### udp_set_nonblocking

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#udp_set_nonblocking)

```rust
fn udp_set_nonblocking(&self, _handle: u64, _nonblocking: bool) -> Result<(), RuntimeError>
```

UDP ソケットのノンブロッキングモードを設定します。既定実装は `Ok(())`。

### udp_set_timeouts

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#udp_set_timeouts)

```rust
fn udp_set_timeouts(
    &self,
    _handle: u64,
    _read_ms: Option<u64>,
    _write_ms: Option<u64>,
) -> Result<(), RuntimeError>
```

UDP 読み取り／書き込みのタイムアウト（ミリ秒）を設定します。既定実装は `Ok(())`。

### udp_local_addr

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#udp_local_addr)

```rust
fn udp_local_addr(&self, _handle: u64) -> Result<SocketAddr, RuntimeError>
```

UDP ソケットのローカル `SocketAddr` を返します。既定実装は `Err(UnsupportedPlatform)`。

### udp_close

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#udp_close)

```rust
fn udp_close(&self, _handle: u64) -> Result<(), RuntimeError>
```

UDP ソケットハンドルを閉じて資源を解放します。既定実装は `Ok(())`。

### resolve_host

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#resolve_host)

```rust
fn resolve_host(&self, _host: &str, _out: &mut [IpAddr]) -> Result<usize, RuntimeError>
```

ホスト名 `host` を名前解決し、見つかった IP アドレスを `out` に先頭から格納して件数を返します。既定実装は `Err(UnsupportedPlatform)`。

### local_ip_for

[コード例を見る](../../examples/runtime/BareMetalNetDriver.md#local_ip_for)

```rust
fn local_ip_for(&self, _remote: SocketAddr) -> Result<IpAddr, RuntimeError>
```

指定された宛先 `remote` と通信する際に使用される送信元ローカル IP アドレスを返します。既定実装は `Err(UnsupportedPlatform)`。
