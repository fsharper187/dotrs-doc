[サンプル集トップ](../../index.md) > [System.Net](../index.md) > ToSocketAddrs ｜ [仕様リファレンスへ戻る](../../../docs/System.Net/types/ToSocketAddrs.md)

# ToSocketAddrs コード例

`dotrs::System::Net::ToSocketAddrs` および `AddrTarget` のコンパイル可能な Panic-Free コード例です。

## tosocketaddrs_to_addr_target
[仕様を見る](../../../docs/System.Net/types/ToSocketAddrs.md#tosocketaddrs_to_addr_target)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::{AddrTarget, Ipv4Addr, ToSocketAddrs};

fn inspect_target<A: ToSocketAddrs + ?Sized>(addr: &A) -> IoResult<String> {
    match addr.to_addr_target()? {
        AddrTarget::Ready(addrs) => {
            let summary = match addrs.first() {
                Some(first) => format!("ready ({} entries, first: {first})", addrs.len()),
                None => String::from("ready (0 entries)"),
            };
            Ok(summary)
        }
        AddrTarget::Lookup { host, port } => Ok(format!("deferred lookup: {host}:{port}")),
    }
}

fn demo_addr_targets() -> IoResult<()> {
    let _r1 = inspect_target(&(Ipv4Addr::LOCALHOST, 8080))?;
    let _r2 = inspect_target("[::1]:8443")?;
    let _r3 = inspect_target(&("localhost", 443))?;
    Ok(())
}
```

## tosocketaddrs_to_socket_addrs
[仕様を見る](../../../docs/System.Net/types/ToSocketAddrs.md#tosocketaddrs_to_socket_addrs)

```rust
use dotrs::prelude::*;
use dotrs::System::Net::{SocketAddr, ToSocketAddrs};

fn resolve_any<A: ToSocketAddrs + ?Sized>(target: &A) -> IoResult<Vec<SocketAddr>> {
    target.to_socket_addrs()
}

fn demo_to_socket_addrs() -> IoResult<()> {
    let from_str = resolve_any("127.0.0.1:8080")?;
    let from_tuple = resolve_any(&("localhost", 80))?;
    let empty_slice: &[SocketAddr] = &[];
    if let Err(err) = empty_slice.to_socket_addrs() {
        if err.kind() == IoErrorKind::InvalidInput {
            Console::write_line("empty slice rejected safely");
        }
    }
    Console::write_line(&format!(
        "resolved counts: {} / {}",
        from_str.len(),
        from_tuple.len()
    ));
    Ok(())
}
```
