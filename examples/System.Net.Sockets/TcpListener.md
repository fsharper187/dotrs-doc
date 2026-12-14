[サンプル集トップ](../index.md) > [System.Net.Sockets](./index.md) > TcpListener ｜ [仕様リファレンスへ戻る](../../docs/System.Net.Sockets/TcpListener.md)

# TcpListener コード例

`TcpListener` の全 12 公開メソッドのコンパイル可能な Panic-Free コード例です（`feature = "net"` が必要です）。

## bind
[仕様を見る](../../docs/System.Net.Sockets/TcpListener.md#bind)

```rust
use dotrs::prelude::*;

fn bind_ephemeral_port() -> IoResult<u16> {
    let listener = TcpListener::bind("127.0.0.1:0")?;
    Ok(listener.local_addr()?.port())
}
```

## bind_with_reuse_addr
[仕様を見る](../../docs/System.Net.Sockets/TcpListener.md#bind_with_reuse_addr)

```rust
use dotrs::prelude::*;

fn bind_with_reuse_example() -> IoResult<TcpListener> {
    TcpListener::bind_with_reuse_addr(("127.0.0.1", 0), true)
}
```

## bind_async
[仕様を見る](../../docs/System.Net.Sockets/TcpListener.md#bind_async)

```rust
use dotrs::prelude::*;

async fn bind_async_example() -> IoResult<u16> {
    let listener = TcpListener::bind_async("127.0.0.1:0").await?;
    Ok(listener.local_addr()?.port())
}
```

## accept
[仕様を見る](../../docs/System.Net.Sockets/TcpListener.md#accept)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

fn accept_once_sync(listener: &TcpListener) -> IoResult<SocketAddr> {
    let (mut stream, peer) = listener.accept()?;
    stream.write_all(b"WELCOME\n")?;
    Ok(peer)
}
```

## accept_async
[仕様を見る](../../docs/System.Net.Sockets/TcpListener.md#accept_async)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

async fn accept_once_async(listener: &TcpListener) -> IoResult<SocketAddr> {
    let (mut stream, peer) = listener.accept_async().await?;
    stream.write_all_async(b"ASYNC_WELCOME\n").await?;
    Ok(peer)
}
```

## accept_with_token_async
[仕様を見る](../../docs/System.Net.Sockets/TcpListener.md#accept_with_token_async)

```rust
use dotrs::prelude::*;

async fn accept_with_shutdown_token(listener: &TcpListener) -> IoResult<bool> {
    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(30);

    match listener.accept_with_token_async(&token).await {
        Ok((mut stream, _peer)) => {
            stream.write_all_async(b"OK").await?;
            Ok(true)
        }
        Err(err) if err.kind() == IoErrorKind::OperationCanceled => Ok(false),
        Err(err) => Err(err),
    }
}
```

## local_addr
[仕様を見る](../../docs/System.Net.Sockets/TcpListener.md#local_addr)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

fn get_listener_addr() -> IoResult<SocketAddr> {
    let listener = TcpListener::bind("127.0.0.1:0")?;
    listener.local_addr()
}
```

## set_ttl
[仕様を見る](../../docs/System.Net.Sockets/TcpListener.md#set_ttl)

```rust
use dotrs::prelude::*;

fn configure_listener_ttl() -> IoResult<()> {
    let listener = TcpListener::bind("127.0.0.1:0")?;
    listener.set_ttl(64)
}
```

## ttl
[仕様を見る](../../docs/System.Net.Sockets/TcpListener.md#ttl)

```rust
use dotrs::prelude::*;

fn read_listener_ttl() -> IoResult<u32> {
    let listener = TcpListener::bind("127.0.0.1:0")?;
    listener.set_ttl(48)?;
    listener.ttl()
}
```

## set_nonblocking
[仕様を見る](../../docs/System.Net.Sockets/TcpListener.md#set_nonblocking)

```rust
use dotrs::prelude::*;

fn poll_nonblocking_accept(listener: &TcpListener) -> IoResult<Option<TcpStream>> {
    listener.set_nonblocking(true)?;
    let res = match listener.accept() {
        Ok((stream, _)) => Ok(Some(stream)),
        Err(err) if err.kind() == IoErrorKind::WouldBlock => Ok(None),
        Err(err) => Err(err),
    };
    let _ = listener.set_nonblocking(false);
    res
}
```

## try_clone
[仕様を見る](../../docs/System.Net.Sockets/TcpListener.md#try_clone)

```rust
use dotrs::prelude::*;

fn clone_listener_handle() -> IoResult<(u16, u16)> {
    let listener = TcpListener::bind("127.0.0.1:0")?;
    let cloned = listener.try_clone()?;
    Ok((listener.local_addr()?.port(), cloned.local_addr()?.port()))
}
```

## incoming
[仕様を見る](../../docs/System.Net.Sockets/TcpListener.md#incoming)

```rust
use dotrs::prelude::*;

fn serve_first_n_clients(listener: &TcpListener, limit: usize) -> IoResult<()> {
    for stream_res in listener.incoming().take(limit) {
        let mut stream = stream_res?;
        stream.write_all(b"PONG\n")?;
    }
    Ok(())
}
```
