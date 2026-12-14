[サンプル集トップ](../index.md) > [System.Net.Sockets](./index.md) > UdpSocket ｜ [仕様リファレンスへ戻る](../../docs/System.Net.Sockets/UdpSocket.md)

# UdpSocket コード例

`UdpSocket` の全 46 公開メソッドの Panic-Free なコード例です（`feature = "net"` が必要です）。

## bind
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#bind)

```rust
use dotrs::prelude::*;

fn bind_udp_ephemeral() -> IoResult<u16> {
    let sock = UdpSocket::bind("127.0.0.1:0")?;
    Ok(sock.local_addr()?.port())
}
```

## bind_with_reuse_addr
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#bind_with_reuse_addr)

```rust
use dotrs::prelude::*;

fn bind_udp_reusable() -> IoResult<UdpSocket> {
    UdpSocket::bind_with_reuse_addr("0.0.0.0:0", true)
}
```

## bind_async
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#bind_async)

```rust
use dotrs::prelude::*;

async fn bind_udp_async() -> IoResult<u16> {
    let sock = UdpSocket::bind_async("127.0.0.1:0").await?;
    Ok(sock.local_addr()?.port())
}
```

## try_clone
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#try_clone)

```rust
use dotrs::prelude::*;

fn clone_udp_socket() -> IoResult<(u16, u16)> {
    let sock = UdpSocket::bind("127.0.0.1:0")?;
    let cloned = sock.try_clone()?;
    Ok((sock.local_addr()?.port(), cloned.local_addr()?.port()))
}
```

## connect
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#connect)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

fn connect_udp_peer(sock: &UdpSocket, peer: SocketAddr) -> IoResult<()> {
    sock.connect(peer)
}
```

## connect_async
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#connect_async)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

async fn connect_udp_peer_async(sock: &UdpSocket, peer: SocketAddr) -> IoResult<()> {
    sock.connect_async(peer).await
}
```

## local_addr
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#local_addr)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

fn get_udp_local_addr() -> IoResult<SocketAddr> {
    let sock = UdpSocket::bind("127.0.0.1:0")?;
    sock.local_addr()
}
```

## peer_addr
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#peer_addr)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

fn get_udp_peer_addr(peer: SocketAddr) -> IoResult<SocketAddr> {
    let sock = UdpSocket::bind("127.0.0.1:0")?;
    sock.connect(peer)?;
    sock.peer_addr()
}
```

## send_to
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#send_to)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

fn send_datagram(sender: &UdpSocket, target: SocketAddr, msg: &[u8]) -> IoResult<usize> {
    sender.send_to(msg, target)
}
```

## recv_from
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#recv_from)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

fn recv_datagram(receiver: &UdpSocket) -> IoResult<(Vec<u8>, SocketAddr)> {
    let mut buf = [0u8; 256];
    let (n, peer) = receiver.recv_from(&mut buf)?;
    Ok((buf.get(..n).unwrap_or(&[]).to_vec(), peer))
}
```

## peek_from
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#peek_from)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

fn peek_datagram(receiver: &UdpSocket) -> IoResult<(usize, SocketAddr)> {
    let mut buf = [0u8; 256];
    receiver.peek_from(&mut buf)
}
```

## send
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#send)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

fn send_connected(sock: &UdpSocket, peer: SocketAddr) -> IoResult<usize> {
    sock.connect(peer)?;
    sock.send(b"HELLO-UDP")
}
```

## recv
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#recv)

```rust
use dotrs::prelude::*;

fn recv_connected(sock: &UdpSocket) -> IoResult<Vec<u8>> {
    let mut buf = [0u8; 256];
    let n = sock.recv(&mut buf)?;
    Ok(buf.get(..n).unwrap_or(&[]).to_vec())
}
```

## peek
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#peek)

```rust
use dotrs::prelude::*;

fn peek_connected(sock: &UdpSocket) -> IoResult<usize> {
    let mut buf = [0u8; 256];
    sock.peek(&mut buf)
}
```

## send_to_async
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#send_to_async)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

async fn send_datagram_async(sender: &UdpSocket, target: SocketAddr) -> IoResult<usize> {
    sender.send_to_async(b"ASYNC-UDP", target).await
}
```

## send_to_with_token_async
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#send_to_with_token_async)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

async fn send_to_cancellable(
    sender: &UdpSocket,
    target: SocketAddr,
    token: &CancellationToken,
) -> IoResult<usize> {
    sender
        .send_to_with_token_async(b"TOKEN-UDP", target, token)
        .await
}
```

## recv_from_async
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#recv_from_async)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

async fn recv_datagram_async(receiver: &UdpSocket) -> IoResult<(Vec<u8>, SocketAddr)> {
    let mut buf = [0u8; 256];
    let (n, peer) = receiver.recv_from_async(&mut buf).await?;
    Ok((buf.get(..n).unwrap_or(&[]).to_vec(), peer))
}
```

## recv_from_with_token_async
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#recv_from_with_token_async)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

async fn recv_from_with_timeout_token(
    receiver: &UdpSocket,
) -> IoResult<Option<(Vec<u8>, SocketAddr)>> {
    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(50);

    let mut buf = [0u8; 256];
    match receiver.recv_from_with_token_async(&mut buf, &token).await {
        Ok((n, peer)) => Ok(Some((buf.get(..n).unwrap_or(&[]).to_vec(), peer))),
        Err(err) if err.kind() == IoErrorKind::OperationCanceled => Ok(None),
        Err(err) => Err(err),
    }
}
```

## peek_from_async
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#peek_from_async)

```rust
use dotrs::System::Net::SocketAddr;
use dotrs::prelude::*;

async fn peek_datagram_async(receiver: &UdpSocket) -> IoResult<(usize, SocketAddr)> {
    let mut buf = [0u8; 256];
    receiver.peek_from_async(&mut buf).await
}
```

## send_async
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#send_async)

```rust
use dotrs::prelude::*;

async fn send_connected_async(sock: &UdpSocket) -> IoResult<usize> {
    sock.send_async(b"CONNECTED-ASYNC").await
}
```

## send_with_token_async
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#send_with_token_async)

```rust
use dotrs::prelude::*;

async fn send_connected_with_token(
    sock: &UdpSocket,
    token: &CancellationToken,
) -> IoResult<usize> {
    sock.send_with_token_async(b"UDP-CONN-TOKEN", token).await
}
```

## recv_async
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#recv_async)

```rust
use dotrs::prelude::*;

async fn recv_connected_async(sock: &UdpSocket) -> IoResult<Vec<u8>> {
    let mut buf = [0u8; 256];
    let n = sock.recv_async(&mut buf).await?;
    Ok(buf.get(..n).unwrap_or(&[]).to_vec())
}
```

## recv_with_token_async
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#recv_with_token_async)

```rust
use dotrs::prelude::*;

async fn recv_connected_with_token(
    sock: &UdpSocket,
    token: &CancellationToken,
) -> IoResult<Option<Vec<u8>>> {
    let mut buf = [0u8; 256];
    match sock.recv_with_token_async(&mut buf, token).await {
        Ok(n) => Ok(Some(buf.get(..n).unwrap_or(&[]).to_vec())),
        Err(err) if err.kind() == IoErrorKind::OperationCanceled => Ok(None),
        Err(err) => Err(err),
    }
}
```

## peek_async
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#peek_async)

```rust
use dotrs::prelude::*;

async fn peek_connected_async(sock: &UdpSocket) -> IoResult<usize> {
    let mut buf = [0u8; 256];
    sock.peek_async(&mut buf).await
}
```

## set_read_timeout
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#set_read_timeout)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn configure_udp_read_timeout(sock: &UdpSocket) -> IoResult<()> {
    sock.set_read_timeout(Some(Duration::from_secs(2)))?;
    sock.set_read_timeout(None)
}
```

## set_write_timeout
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#set_write_timeout)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn configure_udp_write_timeout(sock: &UdpSocket) -> IoResult<()> {
    sock.set_write_timeout(Some(Duration::from_secs(2)))?;
    sock.set_write_timeout(None)
}
```

## set_nonblocking
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#set_nonblocking)

```rust
use dotrs::prelude::*;

fn poll_udp_once(sock: &UdpSocket) -> IoResult<Option<usize>> {
    sock.set_nonblocking(true)?;
    let mut buf = [0u8; 64];
    let res = match sock.recv_from(&mut buf) {
        Ok((n, _peer)) => Ok(Some(n)),
        Err(err) if err.kind() == IoErrorKind::WouldBlock => Ok(None),
        Err(err) => Err(err),
    };
    let _ = sock.set_nonblocking(false);
    res
}
```

## take_error
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#take_error)

```rust
use dotrs::prelude::*;

fn check_udp_pending_error(sock: &UdpSocket) -> IoResult<bool> {
    Ok(sock.take_error()?.is_some())
}
```

## set_broadcast
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#set_broadcast)

```rust
use dotrs::prelude::*;

fn enable_broadcast(sock: &UdpSocket) -> IoResult<()> {
    sock.set_broadcast(true)
}
```

## broadcast
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#broadcast)

```rust
use dotrs::prelude::*;

fn is_broadcast_enabled() -> IoResult<bool> {
    let sock = UdpSocket::bind("0.0.0.0:0")?;
    sock.set_broadcast(true)?;
    sock.broadcast()
}
```

## set_ttl
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#set_ttl)

```rust
use dotrs::prelude::*;

fn set_udp_ttl() -> IoResult<()> {
    let sock = UdpSocket::bind("127.0.0.1:0")?;
    sock.set_ttl(32)
}
```

## ttl
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#ttl)

```rust
use dotrs::prelude::*;

fn get_udp_ttl() -> IoResult<u32> {
    let sock = UdpSocket::bind("127.0.0.1:0")?;
    sock.set_ttl(32)?;
    sock.ttl()
}
```

## set_multicast_loop_v4
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#set_multicast_loop_v4)

```rust
use dotrs::prelude::*;

fn enable_mcast_loop_v4(sock: &UdpSocket) -> IoResult<()> {
    sock.set_multicast_loop_v4(true)
}
```

## multicast_loop_v4
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#multicast_loop_v4)

```rust
use dotrs::prelude::*;

fn check_mcast_loop_v4() -> IoResult<bool> {
    let sock = UdpSocket::bind("127.0.0.1:0")?;
    sock.set_multicast_loop_v4(true)?;
    sock.multicast_loop_v4()
}
```

## set_multicast_ttl_v4
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#set_multicast_ttl_v4)

```rust
use dotrs::prelude::*;

fn set_mcast_ttl_v4(sock: &UdpSocket) -> IoResult<()> {
    sock.set_multicast_ttl_v4(2)
}
```

## multicast_ttl_v4
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#multicast_ttl_v4)

```rust
use dotrs::prelude::*;

fn get_mcast_ttl_v4() -> IoResult<u32> {
    let sock = UdpSocket::bind("127.0.0.1:0")?;
    sock.set_multicast_ttl_v4(2)?;
    sock.multicast_ttl_v4()
}
```

## set_multicast_if_v4
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#set_multicast_if_v4)

```rust
use dotrs::System::Net::Ipv4Addr;
use dotrs::prelude::*;

fn select_mcast_if_v4(sock: &UdpSocket) -> IoResult<()> {
    sock.set_multicast_if_v4(Ipv4Addr::LOCALHOST)
}
```

## join_multicast_v4
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#join_multicast_v4)

```rust
use dotrs::System::Net::Ipv4Addr;
use dotrs::prelude::*;

fn join_v4_group() -> IoResult<UdpSocket> {
    let sock = UdpSocket::bind_with_reuse_addr("0.0.0.0:0", true)?;
    let group = Ipv4Addr::new(239, 255, 42, 99);
    sock.join_multicast_v4(group, Ipv4Addr::LOCALHOST)?;
    Ok(sock)
}
```

## leave_multicast_v4
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#leave_multicast_v4)

```rust
use dotrs::System::Net::Ipv4Addr;
use dotrs::prelude::*;

fn leave_v4_group(sock: &UdpSocket) -> IoResult<()> {
    let group = Ipv4Addr::new(239, 255, 42, 99);
    sock.leave_multicast_v4(group, Ipv4Addr::LOCALHOST)
}
```

## set_multicast_loop_v6
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#set_multicast_loop_v6)

```rust
use dotrs::prelude::*;

fn enable_mcast_loop_v6(sock: &UdpSocket) -> IoResult<()> {
    sock.set_multicast_loop_v6(true)
}
```

## multicast_loop_v6
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#multicast_loop_v6)

```rust
use dotrs::prelude::*;

fn check_mcast_loop_v6() -> IoResult<bool> {
    let sock = UdpSocket::bind("[::1]:0")?;
    sock.set_multicast_loop_v6(true)?;
    sock.multicast_loop_v6()
}
```

## set_multicast_hops_v6
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#set_multicast_hops_v6)

```rust
use dotrs::prelude::*;

fn set_mcast_hops_v6(sock: &UdpSocket) -> IoResult<()> {
    sock.set_multicast_hops_v6(3)
}
```

## multicast_hops_v6
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#multicast_hops_v6)

```rust
use dotrs::prelude::*;

fn get_mcast_hops_v6() -> IoResult<u32> {
    let sock = UdpSocket::bind("[::1]:0")?;
    sock.set_multicast_hops_v6(3)?;
    sock.multicast_hops_v6()
}
```

## set_multicast_if_v6
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#set_multicast_if_v6)

```rust
use dotrs::prelude::*;

fn select_mcast_if_v6(sock: &UdpSocket) -> IoResult<()> {
    sock.set_multicast_if_v6(0)
}
```

## join_multicast_v6
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#join_multicast_v6)

```rust
use dotrs::System::Net::Ipv6Addr;
use dotrs::prelude::*;

fn join_v6_group() -> IoResult<UdpSocket> {
    let sock = UdpSocket::bind_with_reuse_addr("[::]:0", true)?;
    let group = Ipv6Addr::new(0xff02, 0, 0, 0, 0, 0, 0, 0x1234);
    sock.join_multicast_v6(group, 0)?;
    Ok(sock)
}
```

## leave_multicast_v6
[仕様を見る](../../docs/System.Net.Sockets/UdpSocket.md#leave_multicast_v6)

```rust
use dotrs::System::Net::Ipv6Addr;
use dotrs::prelude::*;

fn leave_v6_group(sock: &UdpSocket) -> IoResult<()> {
    let group = Ipv6Addr::new(0xff02, 0, 0, 0, 0, 0, 0, 0x1234);
    sock.leave_multicast_v6(group, 0)
}
```
