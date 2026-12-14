[サンプル集トップ](../index.md) > [System.Net](./index.md) > Dns ｜ [仕様リファレンスへ戻る](../../docs/System.Net/Dns.md)

# Dns コード例

`dotrs::System::Net::Dns` の全公開メソッドに対応するコンパイル可能な Panic-Free コード例です。

## lookup_host
[仕様を見る](../../docs/System.Net/Dns.md#lookup_host)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::{Dns, SocketAddr};

fn resolve_endpoints(host: &str, port: u16) -> IoResult<Vec<SocketAddr>> {
    // 空文字の場合は IoErrorKind::InvalidInput、IP リテラルは即座に返却されます
    let addrs = Dns::lookup_host(host, port)?;
    if let Some(first) = addrs.first() {
        Console::write_line(&format!("first endpoint: {first}"));
    }
    Ok(addrs)
}

fn demo_lookup_host() -> IoResult<()> {
    let _local = resolve_endpoints("localhost", 8080)?;
    let _v6_literal = resolve_endpoints("[::1]", 443)?;
    Ok(())
}
```

## lookup_host_async
[仕様を見る](../../docs/System.Net/Dns.md#lookup_host_async)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::{Dns, SocketAddr};

async fn resolve_endpoints_async(host: &str, port: u16) -> IoResult<Vec<SocketAddr>> {
    let addrs = Dns::lookup_host_async(host, port).await?;
    for addr in &addrs {
        Console::write_line(&format!("resolved async: {addr}"));
    }
    Ok(addrs)
}
```

## get_host_addresses
[仕様を見る](../../docs/System.Net/Dns.md#get_host_addresses)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::{Dns, IpAddr};

fn list_unique_ips(host: &str) -> IoResult<Vec<IpAddr>> {
    let ips = Dns::get_host_addresses(host)?;
    for ip in &ips {
        let family = if ip.is_ipv4() { "IPv4" } else { "IPv6" };
        Console::write_line(&format!("{family}: {ip}"));
    }
    Ok(ips)
}

fn handle_empty_host_safely() {
    if let Err(err) = Dns::get_host_addresses("") {
        if err.kind() == IoErrorKind::InvalidInput {
            Console::write_line("empty host rejected without panic");
        }
    }
}
```

## get_host_addresses_async
[仕様を見る](../../docs/System.Net/Dns.md#get_host_addresses_async)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::{Dns, IpAddr};

async fn find_first_ipv4(host: &str) -> IoResult<Option<IpAddr>> {
    let ips = Dns::get_host_addresses_async(host).await?;
    Ok(ips.into_iter().find(|ip| ip.is_ipv4()))
}
```
