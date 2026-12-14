[サンプル集トップ](../../index.md) > [System.Net](../index.md) > IpNetworkError ｜ [仕様リファレンスへ戻る](../../../docs/System.Net/types/IpNetworkError.md)

# IpNetworkError コード例

`dotrs::System::Net::IpNetworkError` のコンパイル可能な Panic-Free コード例です。

## basic_usage
[仕様を見る](../../../docs/System.Net/types/IpNetworkError.md)

```rust
use dotrs::prelude::*;

fn classify_cidr_error(input: &str) -> &'static str {
    match IPNetwork::parse(input) {
        Ok(_) => "valid",
        Err(IpNetworkError::Empty) => "empty input",
        Err(IpNetworkError::MissingPrefixLength) => "missing '/N' prefix length",
        Err(IpNetworkError::InvalidAddress) => "invalid IP address",
        Err(IpNetworkError::InvalidPrefixLength) => "invalid or out-of-range prefix length",
    }
}

fn format_cidr_error(input: &str) -> String {
    match IPNetwork::parse(input) {
        Ok(net) => format!("parsed: {net}"),
        Err(err) => format!("CIDR error: {err}"),
    }
}
```
