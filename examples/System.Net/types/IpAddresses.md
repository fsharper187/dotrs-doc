[サンプル集トップ](../../index.md) > [System.Net](../index.md) > IpAddresses ｜ [仕様リファレンスへ戻る](../../../docs/System.Net/types/IpAddresses.md)

# IpAddresses コード例

`dotrs::System::Net` で再公開されている `core::net` の IP アドレスおよびソケットアドレス型群のコンパイル可能な Panic-Free コード例です。

## ipaddr
[仕様を見る](../../../docs/System.Net/types/IpAddresses.md#ipaddr)

```rust
use dotrs::System::Net::{AddrParseError, IpAddr, Ipv4Addr};

fn parse_and_inspect_ip(text: &str) -> Result<bool, AddrParseError> {
    let ip: IpAddr = text.parse()?;
    let canonical = ip.to_canonical();
    Ok(canonical.is_loopback() || canonical == IpAddr::V4(Ipv4Addr::LOCALHOST))
}
```

## ipv4addr
[仕様を見る](../../../docs/System.Net/types/IpAddresses.md#ipv4addr)

```rust
use dotrs::System::Net::Ipv4Addr;

fn inspect_ipv4() -> [u8; 4] {
    let addr = Ipv4Addr::new(192, 168, 1, 10);
    let _is_private = addr.is_private();
    let _is_loopback = Ipv4Addr::LOCALHOST.is_loopback();
    addr.octets()
}
```

## ipv6addr
[仕様を見る](../../../docs/System.Net/types/IpAddresses.md#ipv6addr)

```rust
use dotrs::System::Net::Ipv6Addr;

fn inspect_ipv6() -> [u16; 8] {
    let addr = Ipv6Addr::new(0x2001, 0x0db8, 0, 0, 0, 0, 0, 1);
    let _is_unspecified = Ipv6Addr::UNSPECIFIED.is_unspecified();
    let _mapped = addr.to_ipv4_mapped();
    addr.segments()
}
```

## socketaddr
[仕様を見る](../../../docs/System.Net/types/IpAddresses.md#socketaddr)

```rust
use dotrs::System::Net::{AddrParseError, IpAddr, Ipv4Addr, SocketAddr};

fn parse_endpoint(text: &str) -> Result<SocketAddr, AddrParseError> {
    let mut addr: SocketAddr = text.parse()?;
    if addr.port() == 0 {
        addr.set_port(8080);
    }
    Ok(addr)
}

fn build_loopback_endpoint(port: u16) -> SocketAddr {
    SocketAddr::new(IpAddr::V4(Ipv4Addr::LOCALHOST), port)
}
```

## socketaddrv4
[仕様を見る](../../../docs/System.Net/types/IpAddresses.md#socketaddrv4)

```rust
use dotrs::System::Net::{Ipv4Addr, SocketAddrV4};

fn build_v4_endpoint() -> SocketAddrV4 {
    let mut addr = SocketAddrV4::new(Ipv4Addr::LOCALHOST, 3000);
    addr.set_port(8080);
    addr
}
```

## socketaddrv6
[仕様を見る](../../../docs/System.Net/types/IpAddresses.md#socketaddrv6)

```rust
use dotrs::System::Net::{Ipv6Addr, SocketAddrV6};

fn build_v6_endpoint() -> SocketAddrV6 {
    let mut addr = SocketAddrV6::new(Ipv6Addr::LOCALHOST, 8443, 0, 0);
    addr.set_scope_id(1);
    addr
}
```

## addrparseerror
[仕様を見る](../../../docs/System.Net/types/IpAddresses.md#addrparseerror)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::{AddrParseError, SocketAddr};

fn try_parse_socket_addr(input: &str) -> Result<SocketAddr, String> {
    match input.parse::<SocketAddr>() {
        Ok(addr) => Ok(addr),
        Err(err) => {
            let _: AddrParseError = err;
            Err(format!("invalid address '{input}': {err}"))
        }
    }
}
```
