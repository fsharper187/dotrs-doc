[サンプル集トップ](../index.md) > [System.Net.Sockets](./index.md) > TcpStream ｜ [仕様リファレンスへ戻る](../../docs/System.Net.Sockets/TcpStream.md)

# TcpStream コード例

`TcpStream` の全 30 公開メソッド（固有メソッド 24 件・トレイト実装メソッド 6 件）の Panic-Free なコード例です（`feature = "net"` が必要です）。

## connect
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#connect)

```rust
use dotrs::prelude::*;

fn connect_sync_example(port: u16) -> IoResult<TcpStream> {
    TcpStream::connect(("127.0.0.1", port))
}
```

## connect_timeout
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#connect_timeout)

```rust
use core::time::Duration;
use dotrs::System::Net::{Ipv4Addr, SocketAddr};
use dotrs::prelude::*;

fn connect_with_timeout_example(port: u16) -> IoResult<TcpStream> {
    let addr = SocketAddr::from((Ipv4Addr::LOCALHOST, port));
    TcpStream::connect_timeout(&addr, Duration::from_millis(500))
}
```

## connect_async
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#connect_async)

```rust
use dotrs::prelude::*;

async fn connect_async_example(port: u16) -> IoResult<TcpStream> {
    TcpStream::connect_async(("127.0.0.1", port)).await
}
```

## connect_with_token_async
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#connect_with_token_async)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

async fn connect_cancellable_example(
    addr: SocketAddr,
    token: &CancellationToken,
) -> IoResult<Option<TcpStream>> {
    match TcpStream::connect_with_token_async(addr, token).await {
        Ok(stream) => Ok(Some(stream)),
        Err(err) if err.kind() == IoErrorKind::OperationCanceled => Ok(None),
        Err(err) => Err(err),
    }
}
```

## connect_timeout_async
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#connect_timeout_async)

```rust
use core::time::Duration;
use dotrs::System::Net::{Ipv4Addr, SocketAddr};
use dotrs::prelude::*;

async fn connect_timeout_async_example(port: u16) -> IoResult<TcpStream> {
    let addr = SocketAddr::from((Ipv4Addr::LOCALHOST, port));
    TcpStream::connect_timeout_async(addr, Duration::from_millis(200)).await
}
```

## try_clone
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#try_clone)

```rust
use dotrs::System::Net::Sockets::Shutdown;
use dotrs::prelude::*;

async fn full_duplex_clone(mut stream: TcpStream) -> IoResult<String> {
    let mut writer = stream.try_clone()?;
    writer.write_all_async(b"PING").await?;
    writer.shutdown(Shutdown::Write)?;

    let mut reply = String::new();
    stream.read_to_string_async(&mut reply).await?;
    Ok(reply)
}
```

## local_addr
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#local_addr)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

fn inspect_local_addr(stream: &TcpStream) -> IoResult<SocketAddr> {
    stream.local_addr()
}
```

## peer_addr
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#peer_addr)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

fn inspect_peer_addr(stream: &TcpStream) -> IoResult<SocketAddr> {
    stream.peer_addr()
}
```

## shutdown
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#shutdown)

```rust
use dotrs::System::Net::Sockets::Shutdown;
use dotrs::prelude::*;

fn finish_writing(stream: &mut TcpStream) -> IoResult<Vec<u8>> {
    stream.write_all(b"GET / HTTP/1.0\r\n\r\n")?;
    stream.shutdown(Shutdown::Write)?;
    let mut out = Vec::new();
    stream.read_to_end(&mut out)?;
    Ok(out)
}
```

## peek
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#peek)

```rust
use dotrs::prelude::*;

fn peek_header_prefix(stream: &mut TcpStream) -> IoResult<(usize, usize)> {
    let mut preview = [0u8; 4];
    let peeked = stream.peek(&mut preview)?;

    let mut actual = [0u8; 4];
    let consumed = stream.read(&mut actual)?;
    Ok((peeked, consumed))
}
```

## peek_async
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#peek_async)

```rust
use dotrs::prelude::*;

async fn peek_async_example(stream: &TcpStream) -> IoResult<Vec<u8>> {
    let mut buf = [0u8; 16];
    let n = stream.peek_async(&mut buf).await?;
    Ok(buf.get(..n).unwrap_or(&[]).to_vec())
}
```

## read_with_token_async
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#read_with_token_async)

```rust
use dotrs::prelude::*;

async fn read_with_deadline(stream: &TcpStream) -> IoResult<Option<Vec<u8>>> {
    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(50);

    let mut buf = [0u8; 64];
    match stream.read_with_token_async(&mut buf, &token).await {
        Ok(n) => Ok(Some(buf.get(..n).unwrap_or(&[]).to_vec())),
        Err(err) if err.kind() == IoErrorKind::OperationCanceled => Ok(None),
        Err(err) => Err(err),
    }
}
```

## write_with_token_async
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#write_with_token_async)

```rust
use dotrs::prelude::*;

async fn write_with_token_example(
    stream: &TcpStream,
    payload: &[u8],
    token: &CancellationToken,
) -> IoResult<usize> {
    stream.write_with_token_async(payload, token).await
}
```

## set_nodelay
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#set_nodelay)

```rust
use dotrs::prelude::*;

fn enable_low_latency(stream: &TcpStream) -> IoResult<()> {
    stream.set_nodelay(true)
}
```

## nodelay
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#nodelay)

```rust
use dotrs::prelude::*;

fn check_nodelay(stream: &TcpStream) -> IoResult<bool> {
    stream.set_nodelay(true)?;
    stream.nodelay()
}
```

## set_ttl
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#set_ttl)

```rust
use dotrs::prelude::*;

fn update_stream_ttl(stream: &TcpStream) -> IoResult<()> {
    stream.set_ttl(48)
}
```

## ttl
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#ttl)

```rust
use dotrs::prelude::*;

fn read_stream_ttl(stream: &TcpStream) -> IoResult<u32> {
    stream.set_ttl(48)?;
    stream.ttl()
}
```

## set_keepalive
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#set_keepalive)

```rust
use dotrs::prelude::*;

fn toggle_keepalive(stream: &TcpStream, enabled: bool) -> IoResult<()> {
    stream.set_keepalive(enabled)
}
```

## keepalive
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#keepalive)

```rust
use dotrs::prelude::*;

fn is_keepalive_enabled(stream: &TcpStream) -> IoResult<bool> {
    stream.set_keepalive(true)?;
    stream.keepalive()
}
```

## set_keepalive_time
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#set_keepalive_time)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn configure_keepalive_idle(stream: &TcpStream) -> IoResult<bool> {
    stream.set_keepalive_time(Duration::from_secs(15))?;
    stream.keepalive()
}
```

## set_nonblocking
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#set_nonblocking)

```rust
use dotrs::prelude::*;

fn try_read_nonblocking(stream: &mut TcpStream) -> IoResult<Option<usize>> {
    stream.set_nonblocking(true)?;
    let mut buf = [0u8; 32];
    let res = match stream.read(&mut buf) {
        Ok(n) => Ok(Some(n)),
        Err(err) if err.kind() == IoErrorKind::WouldBlock => Ok(None),
        Err(err) => Err(err),
    };
    let _ = stream.set_nonblocking(false);
    res
}
```

## set_read_timeout
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#set_read_timeout)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn configure_read_timeout(stream: &TcpStream) -> IoResult<()> {
    stream.set_read_timeout(Some(Duration::from_secs(5)))?;
    stream.set_read_timeout(None)
}
```

## set_write_timeout
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#set_write_timeout)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn configure_write_timeout(stream: &TcpStream) -> IoResult<()> {
    stream.set_write_timeout(Some(Duration::from_secs(5)))?;
    stream.set_write_timeout(None)
}
```

## take_error
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#take_error)

```rust
use dotrs::prelude::*;

fn has_pending_socket_error(stream: &TcpStream) -> IoResult<bool> {
    let err = stream.take_error()?;
    Ok(err.is_some())
}
```

## read
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#read)

```rust
use dotrs::prelude::*;

fn read_chunk(stream: &mut TcpStream) -> IoResult<Vec<u8>> {
    let mut buf = [0u8; 128];
    let n = stream.read(&mut buf)?;
    Ok(buf.get(..n).unwrap_or(&[]).to_vec())
}
```

## write
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#write)

```rust
use dotrs::prelude::*;

fn write_chunk(stream: &mut TcpStream, data: &[u8]) -> IoResult<usize> {
    stream.write(data)
}
```

## flush
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#flush)

```rust
use dotrs::prelude::*;

fn write_and_flush(stream: &mut TcpStream, msg: &[u8]) -> IoResult<()> {
    stream.write_all(msg)?;
    stream.flush()
}
```

## read_async
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#read_async)

```rust
use dotrs::prelude::*;

async fn read_async_chunk(stream: &mut TcpStream) -> IoResult<Vec<u8>> {
    let mut buf = [0u8; 128];
    let n = stream.read_async(&mut buf).await?;
    Ok(buf.get(..n).unwrap_or(&[]).to_vec())
}
```

## write_async
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#write_async)

```rust
use dotrs::prelude::*;

async fn write_async_chunk(stream: &mut TcpStream, data: &[u8]) -> IoResult<usize> {
    stream.write_async(data).await
}
```

## flush_async
[仕様を見る](../../docs/System.Net.Sockets/TcpStream.md#flush_async)

```rust
use dotrs::prelude::*;

async fn write_and_flush_async(stream: &mut TcpStream, msg: &[u8]) -> IoResult<()> {
    stream.write_all_async(msg).await?;
    stream.flush_async().await
}
```
