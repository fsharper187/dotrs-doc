[サンプル集トップ](../index.md) > [System.Net.Sockets](./index.md) > LocalIpDiscovery ｜ [仕様リファレンスへ戻る](../../docs/System.Net.Sockets/LocalIpDiscovery.md)

# LocalIpDiscovery コード例

`local_ip_for`, `primary_local_ip`, `primary_local_ipv4`, `primary_local_ipv6` の Panic-Free なコード例です（`feature = "net"` が必要です）。

## local_ip_for
[仕様を見る](../../docs/System.Net.Sockets/LocalIpDiscovery.md#local_ip_for)

```rust
use dotrs::System::Net::Sockets::local_ip_for;
use dotrs::System::Net::{IpAddr, Ipv4Addr, SocketAddr};
use dotrs::prelude::*;

fn resolve_loopback_source() -> IoResult<IpAddr> {
    let target = SocketAddr::from((Ipv4Addr::LOCALHOST, 0));
    local_ip_for(&target)
}
```

## primary_local_ip
[仕様を見る](../../docs/System.Net.Sockets/LocalIpDiscovery.md#primary_local_ip)

```rust
use dotrs::System::Net::Sockets::primary_local_ip;
use dotrs::System::Net::IpAddr;
use dotrs::prelude::*;

fn detect_primary_ip() -> Option<IpAddr> {
    match primary_local_ip() {
        Ok(ip) if !ip.is_unspecified() => Some(ip),
        Ok(_) | Err(_) => None,
    }
}
```

## primary_local_ipv4
[仕様を見る](../../docs/System.Net.Sockets/LocalIpDiscovery.md#primary_local_ipv4)

```rust
use dotrs::System::Net::Sockets::primary_local_ipv4;
use dotrs::System::Net::Ipv4Addr;
use dotrs::prelude::*;

fn detect_primary_v4() -> IoResult<Ipv4Addr> {
    primary_local_ipv4()
}
```

## primary_local_ipv6
[仕様を見る](../../docs/System.Net.Sockets/LocalIpDiscovery.md#primary_local_ipv6)

```rust
use dotrs::System::Net::Sockets::primary_local_ipv6;
use dotrs::System::Net::Ipv6Addr;

fn detect_primary_v6_or_loopback() -> Ipv6Addr {
    match primary_local_ipv6() {
        Ok(ip) => ip,
        Err(_) => Ipv6Addr::LOCALHOST,
    }
}
```
