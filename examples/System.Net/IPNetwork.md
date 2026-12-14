[サンプル集トップ](../index.md) > [System.Net](./index.md) > IPNetwork ｜ [仕様リファレンスへ戻る](../../docs/System.Net/IPNetwork.md)

# IPNetwork コード例

`dotrs::System::Net::IPNetwork` の全公開メソッドに対応するコンパイル可能な Panic-Free コード例です。

## create
[仕様を見る](../../docs/System.Net/IPNetwork.md#create)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::{IpAddr, Ipv4Addr};

fn create_subnet(ip: IpAddr, prefix_len: u8) -> Result<IPNetwork, IpNetworkError> {
    // ホストビットは自動的にゼロへ正規化されます
    IPNetwork::create(ip, prefix_len)
}

fn demo_create() -> Result<IPNetwork, IpNetworkError> {
    let host_ip = IpAddr::V4(Ipv4Addr::new(192, 168, 1, 45));
    create_subnet(host_ip, 24)
}
```

## create_v4
[仕様を見る](../../docs/System.Net/IPNetwork.md#create_v4)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::Ipv4Addr;

fn create_v4_lan() -> Result<IPNetwork, IpNetworkError> {
    let net = IPNetwork::create_v4(Ipv4Addr::new(10, 20, 30, 99), 16)?;
    // 正規化結果は 10.20.0.0/16 になります
    Console::write_line(&format!("{net}"));
    Ok(net)
}
```

## create_v6
[仕様を見る](../../docs/System.Net/IPNetwork.md#create_v6)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::Ipv6Addr;

fn create_v6_prefix() -> Result<IPNetwork, IpNetworkError> {
    let addr = Ipv6Addr::new(0x2001, 0x0db8, 0xabcd, 0x0001, 0, 0, 0, 1);
    IPNetwork::create_v6(addr, 32)
}
```

## parse
[仕様を見る](../../docs/System.Net/IPNetwork.md#parse)

```rust
use dotrs::prelude::*;

fn parse_cidr_safely(input: &str) -> Result<IPNetwork, IpNetworkError> {
    // FromStr ("192.168.1.45/24".parse::<IPNetwork>()) も同様に利用できます
    IPNetwork::parse(input)
}

fn describe_parse_result(input: &str) -> String {
    match input.parse::<IPNetwork>() {
        Ok(net) => format!("normalized: {net}"),
        Err(err) => format!("invalid CIDR: {err}"),
    }
}
```

## network_address
[仕様を見る](../../docs/System.Net/IPNetwork.md#network_address)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::IpAddr;

fn get_start_ip(cidr: &str) -> Result<IpAddr, IpNetworkError> {
    let net = IPNetwork::parse(cidr)?;
    Ok(net.network_address())
}
```

## base_address
[仕様を見る](../../docs/System.Net/IPNetwork.md#base_address)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::IpAddr;

fn get_base_ip(cidr: &str) -> Result<IpAddr, IpNetworkError> {
    let net = IPNetwork::parse(cidr)?;
    // network_address() と同一の先頭アドレスを返します
    Ok(net.base_address())
}
```

## prefix_length
[仕様を見る](../../docs/System.Net/IPNetwork.md#prefix_length)

```rust
use dotrs::prelude::*;

fn inspect_prefix(net: &IPNetwork) -> u8 {
    net.prefix_length()
}
```

## is_ipv4
[仕様を見る](../../docs/System.Net/IPNetwork.md#is_ipv4)

```rust
use dotrs::prelude::*;

fn label_v4(net: &IPNetwork) -> &'static str {
    if net.is_ipv4() { "IPv4" } else { "non-IPv4" }
}
```

## is_ipv6
[仕様を見る](../../docs/System.Net/IPNetwork.md#is_ipv6)

```rust
use dotrs::prelude::*;

fn label_v6(net: &IPNetwork) -> &'static str {
    if net.is_ipv6() { "IPv6" } else { "non-IPv6" }
}
```

## netmask_v4
[仕様を見る](../../docs/System.Net/IPNetwork.md#netmask_v4)

```rust
use dotrs::prelude::*;

fn print_v4_netmask(cidr: &str) -> Result<(), IpNetworkError> {
    let net = IPNetwork::parse(cidr)?;
    match net.netmask_v4() {
        Some(mask) => Console::write_line(&format!("netmask: {mask}")),
        None => Console::write_line("IPv6 network has no IPv4 netmask"),
    }
    Ok(())
}
```

## broadcast_v4
[仕様を見る](../../docs/System.Net/IPNetwork.md#broadcast_v4)

```rust
use dotrs::prelude::*;

fn print_v4_broadcast(cidr: &str) -> Result<(), IpNetworkError> {
    let net = IPNetwork::parse(cidr)?;
    if let Some(bcast) = net.broadcast_v4() {
        Console::write_line(&format!("broadcast: {bcast}"));
    }
    Ok(())
}
```

## last_address
[仕様を見る](../../docs/System.Net/IPNetwork.md#last_address)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::IpAddr;

fn get_range(cidr: &str) -> Result<(IpAddr, IpAddr), IpNetworkError> {
    let net = IPNetwork::parse(cidr)?;
    Ok((net.network_address(), net.last_address()))
}
```

## contains
[仕様を見る](../../docs/System.Net/IPNetwork.md#contains)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::{IpAddr, Ipv4Addr};

fn is_in_office_lan(candidate: IpAddr) -> Result<bool, IpNetworkError> {
    let lan = IPNetwork::parse("192.168.10.0/24")?;
    // IpAddr::V6 を渡した場合は常に false を返します
    Ok(lan.contains(candidate))
}

fn check_sample_ip() -> Result<bool, IpNetworkError> {
    is_in_office_lan(IpAddr::V4(Ipv4Addr::new(192, 168, 10, 42)))
}
```

## contains_network
[仕様を見る](../../docs/System.Net/IPNetwork.md#contains_network)

```rust
use dotrs::prelude::*;

fn is_subnet_allowed(parent_cidr: &str, child_cidr: &str) -> Result<bool, IpNetworkError> {
    let parent = IPNetwork::parse(parent_cidr)?;
    let child = IPNetwork::parse(child_cidr)?;
    // 例: 10.0.0.0/8 は 10.20.0.0/16 を包含し、同一ネットワーク同士も true になります
    Ok(parent.contains_network(&child))
}
```
