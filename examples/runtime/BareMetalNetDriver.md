[サンプル集トップ](../index.md) > [runtime](./index.md) > BareMetalNetDriver ｜ [仕様リファレンスへ戻る](../../docs/runtime/BareMetalNetDriver.md)

# BareMetalNetDriver コード例

## tcp_connect

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#tcp_connect)

```rust
use core::net::SocketAddr;
use dotrs::runtime::{BareMetalNetDriver, RuntimeError, RuntimeErrorKind};

pub struct ConnectSampleDriver;

impl BareMetalNetDriver for ConnectSampleDriver {
    fn tcp_connect(&self, _addr: SocketAddr, _timeout_ms: Option<u64>) -> Result<u64, RuntimeError> {
        Err(RuntimeError::new(RuntimeErrorKind::ConnectionRefused))
    }
}
```

## tcp_read

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#tcp_read)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError, RuntimeErrorKind};

pub struct TcpReadDriver;

impl BareMetalNetDriver for TcpReadDriver {
    fn tcp_read(&self, handle: u64, buf: &mut [u8]) -> Result<usize, RuntimeError> {
        if handle != 1 {
            return Err(RuntimeError::new(RuntimeErrorKind::NotFound));
        }
        let mut n = 0usize;
        for (src, dst) in b"pong".iter().zip(buf.iter_mut()) {
            *dst = *src;
            n = n.saturating_add(1);
        }
        Ok(n)
    }
}
```

## tcp_write

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#tcp_write)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError, RuntimeErrorKind};

pub struct TcpWriteDriver;

impl BareMetalNetDriver for TcpWriteDriver {
    fn tcp_write(&self, handle: u64, buf: &[u8]) -> Result<usize, RuntimeError> {
        if handle == 1 {
            Ok(buf.len())
        } else {
            Err(RuntimeError::new(RuntimeErrorKind::NotFound))
        }
    }
}
```

## tcp_flush

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#tcp_flush)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct TcpFlushDriver;

impl BareMetalNetDriver for TcpFlushDriver {
    fn tcp_flush(&self, _handle: u64) -> Result<(), RuntimeError> {
        Ok(())
    }
}
```

## tcp_shutdown

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#tcp_shutdown)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct TcpShutdownDriver;

impl BareMetalNetDriver for TcpShutdownDriver {
    fn tcp_shutdown(&self, _handle: u64, _read: bool, _write: bool) -> Result<(), RuntimeError> {
        Ok(())
    }
}
```

## tcp_set_nodelay

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#tcp_set_nodelay)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct TcpNodelayDriver;

impl BareMetalNetDriver for TcpNodelayDriver {
    fn tcp_set_nodelay(&self, _handle: u64, _nodelay: bool) -> Result<(), RuntimeError> {
        Ok(())
    }
}
```

## tcp_set_nonblocking

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#tcp_set_nonblocking)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct TcpNonblockingDriver;

impl BareMetalNetDriver for TcpNonblockingDriver {
    fn tcp_set_nonblocking(&self, _handle: u64, _nonblocking: bool) -> Result<(), RuntimeError> {
        Ok(())
    }
}
```

## tcp_set_timeouts

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#tcp_set_timeouts)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct TcpTimeoutsDriver;

impl BareMetalNetDriver for TcpTimeoutsDriver {
    fn tcp_set_timeouts(
        &self,
        _handle: u64,
        _read_ms: Option<u64>,
        _write_ms: Option<u64>,
    ) -> Result<(), RuntimeError> {
        Ok(())
    }
}
```

## tcp_peer_addr

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#tcp_peer_addr)

```rust
use core::net::{IpAddr, Ipv4Addr, SocketAddr};
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct TcpPeerAddrDriver;

impl BareMetalNetDriver for TcpPeerAddrDriver {
    fn tcp_peer_addr(&self, _handle: u64) -> Result<SocketAddr, RuntimeError> {
        Ok(SocketAddr::new(IpAddr::V4(Ipv4Addr::LOCALHOST), 8080))
    }
}
```

## tcp_local_addr

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#tcp_local_addr)

```rust
use core::net::{IpAddr, Ipv4Addr, SocketAddr};
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct TcpLocalAddrDriver;

impl BareMetalNetDriver for TcpLocalAddrDriver {
    fn tcp_local_addr(&self, _handle: u64) -> Result<SocketAddr, RuntimeError> {
        Ok(SocketAddr::new(IpAddr::V4(Ipv4Addr::LOCALHOST), 50000))
    }
}
```

## tcp_close

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#tcp_close)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct TcpCloseDriver;

impl BareMetalNetDriver for TcpCloseDriver {
    fn tcp_close(&self, _handle: u64) -> Result<(), RuntimeError> {
        Ok(())
    }
}
```

## tcp_bind

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#tcp_bind)

```rust
use core::net::SocketAddr;
use dotrs::runtime::{BareMetalNetDriver, RuntimeError, RuntimeErrorKind};

pub struct TcpBindDriver;

impl BareMetalNetDriver for TcpBindDriver {
    fn tcp_bind(&self, addr: SocketAddr) -> Result<u64, RuntimeError> {
        if addr.port() == 0 {
            Err(RuntimeError::new(RuntimeErrorKind::InvalidInput))
        } else {
            Ok(10)
        }
    }
}
```

## tcp_accept

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#tcp_accept)

```rust
use core::net::SocketAddr;
use dotrs::runtime::{BareMetalNetDriver, RuntimeError, RuntimeErrorKind};

pub struct TcpAcceptDriver;

impl BareMetalNetDriver for TcpAcceptDriver {
    fn tcp_accept(&self, _listener: u64) -> Result<(u64, SocketAddr), RuntimeError> {
        Err(RuntimeError::new(RuntimeErrorKind::WouldBlock))
    }
}
```

## tcp_listener_set_nonblocking

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#tcp_listener_set_nonblocking)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct TcpListenerNonblockingDriver;

impl BareMetalNetDriver for TcpListenerNonblockingDriver {
    fn tcp_listener_set_nonblocking(
        &self,
        _listener: u64,
        _nonblocking: bool,
    ) -> Result<(), RuntimeError> {
        Ok(())
    }
}
```

## tcp_listener_local_addr

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#tcp_listener_local_addr)

```rust
use core::net::{IpAddr, Ipv4Addr, SocketAddr};
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct TcpListenerLocalAddrDriver;

impl BareMetalNetDriver for TcpListenerLocalAddrDriver {
    fn tcp_listener_local_addr(&self, _listener: u64) -> Result<SocketAddr, RuntimeError> {
        Ok(SocketAddr::new(IpAddr::V4(Ipv4Addr::LOCALHOST), 8080))
    }
}
```

## tcp_listener_close

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#tcp_listener_close)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct TcpListenerCloseDriver;

impl BareMetalNetDriver for TcpListenerCloseDriver {
    fn tcp_listener_close(&self, _listener: u64) -> Result<(), RuntimeError> {
        Ok(())
    }
}
```

## udp_bind

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#udp_bind)

```rust
use core::net::SocketAddr;
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct UdpBindDriver;

impl BareMetalNetDriver for UdpBindDriver {
    fn udp_bind(&self, _addr: SocketAddr) -> Result<u64, RuntimeError> {
        Ok(20)
    }
}
```

## udp_send_to

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#udp_send_to)

```rust
use core::net::SocketAddr;
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct UdpSendToDriver;

impl BareMetalNetDriver for UdpSendToDriver {
    fn udp_send_to(
        &self,
        _handle: u64,
        buf: &[u8],
        _target: SocketAddr,
    ) -> Result<usize, RuntimeError> {
        Ok(buf.len())
    }
}
```

## udp_recv_from

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#udp_recv_from)

```rust
use core::net::SocketAddr;
use dotrs::runtime::{BareMetalNetDriver, RuntimeError, RuntimeErrorKind};

pub struct UdpRecvFromDriver;

impl BareMetalNetDriver for UdpRecvFromDriver {
    fn udp_recv_from(
        &self,
        _handle: u64,
        _buf: &mut [u8],
    ) -> Result<(usize, SocketAddr), RuntimeError> {
        Err(RuntimeError::new(RuntimeErrorKind::WouldBlock))
    }
}
```

## udp_connect

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#udp_connect)

```rust
use core::net::SocketAddr;
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct UdpConnectDriver;

impl BareMetalNetDriver for UdpConnectDriver {
    fn udp_connect(&self, _handle: u64, _addr: SocketAddr) -> Result<(), RuntimeError> {
        Ok(())
    }
}
```

## udp_send

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#udp_send)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct UdpSendDriver;

impl BareMetalNetDriver for UdpSendDriver {
    fn udp_send(&self, _handle: u64, buf: &[u8]) -> Result<usize, RuntimeError> {
        Ok(buf.len())
    }
}
```

## udp_recv

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#udp_recv)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError, RuntimeErrorKind};

pub struct UdpRecvDriver;

impl BareMetalNetDriver for UdpRecvDriver {
    fn udp_recv(&self, _handle: u64, _buf: &mut [u8]) -> Result<usize, RuntimeError> {
        Err(RuntimeError::new(RuntimeErrorKind::WouldBlock))
    }
}
```

## udp_set_broadcast

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#udp_set_broadcast)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct UdpBroadcastDriver;

impl BareMetalNetDriver for UdpBroadcastDriver {
    fn udp_set_broadcast(&self, _handle: u64, _on: bool) -> Result<(), RuntimeError> {
        Ok(())
    }
}
```

## udp_set_nonblocking

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#udp_set_nonblocking)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct UdpNonblockingDriver;

impl BareMetalNetDriver for UdpNonblockingDriver {
    fn udp_set_nonblocking(&self, _handle: u64, _nonblocking: bool) -> Result<(), RuntimeError> {
        Ok(())
    }
}
```

## udp_set_timeouts

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#udp_set_timeouts)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct UdpTimeoutsDriver;

impl BareMetalNetDriver for UdpTimeoutsDriver {
    fn udp_set_timeouts(
        &self,
        _handle: u64,
        _read_ms: Option<u64>,
        _write_ms: Option<u64>,
    ) -> Result<(), RuntimeError> {
        Ok(())
    }
}
```

## udp_local_addr

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#udp_local_addr)

```rust
use core::net::{IpAddr, Ipv4Addr, SocketAddr};
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct UdpLocalAddrDriver;

impl BareMetalNetDriver for UdpLocalAddrDriver {
    fn udp_local_addr(&self, _handle: u64) -> Result<SocketAddr, RuntimeError> {
        Ok(SocketAddr::new(IpAddr::V4(Ipv4Addr::LOCALHOST), 50001))
    }
}
```

## udp_close

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#udp_close)

```rust
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct UdpCloseDriver;

impl BareMetalNetDriver for UdpCloseDriver {
    fn udp_close(&self, _handle: u64) -> Result<(), RuntimeError> {
        Ok(())
    }
}
```

## resolve_host

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#resolve_host)

```rust
use core::net::{IpAddr, Ipv4Addr};
use dotrs::runtime::{BareMetalNetDriver, RuntimeError, RuntimeErrorKind};

pub struct ResolveHostDriver;

impl BareMetalNetDriver for ResolveHostDriver {
    fn resolve_host(&self, host: &str, out: &mut [IpAddr]) -> Result<usize, RuntimeError> {
        if host != "localhost" {
            return Err(RuntimeError::new(RuntimeErrorKind::NotFound));
        }
        if let Some(slot) = out.first_mut() {
            *slot = IpAddr::V4(Ipv4Addr::LOCALHOST);
            Ok(1)
        } else {
            Ok(0)
        }
    }
}
```

## local_ip_for

[仕様を見る](../../docs/runtime/BareMetalNetDriver.md#local_ip_for)

```rust
use core::net::{IpAddr, Ipv4Addr, SocketAddr};
use dotrs::runtime::{BareMetalNetDriver, RuntimeError};

pub struct LocalIpForDriver;

impl BareMetalNetDriver for LocalIpForDriver {
    fn local_ip_for(&self, _remote: SocketAddr) -> Result<IpAddr, RuntimeError> {
        Ok(IpAddr::V4(Ipv4Addr::LOCALHOST))
    }
}
```
