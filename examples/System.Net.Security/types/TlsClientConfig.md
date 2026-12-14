[サンプル集トップ](../../index.md) > [System.Net.Security](../index.md) > TlsClientConfig ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Security/types/TlsClientConfig.md)

# TlsClientConfig コード例

`TlsClientConfig` の全 6 公開メソッドの Panic-Free なコード例です（`feature = "tls"` が必要です）。

## new
[仕様を見る](../../../docs/System.Net.Security/types/TlsClientConfig.md#new)

```rust
use dotrs::prelude::*;

fn default_client_config() -> TlsClientConfig {
    TlsClientConfig::new()
}
```

## danger_accept_invalid_certs
[仕様を見る](../../../docs/System.Net.Security/types/TlsClientConfig.md#danger_accept_invalid_certs)

```rust
use dotrs::prelude::*;

fn local_test_config() -> TlsClientConfig {
    TlsClientConfig::new().danger_accept_invalid_certs(true)
}
```

## with_protocols
[仕様を見る](../../../docs/System.Net.Security/types/TlsClientConfig.md#with_protocols)

```rust
use dotrs::prelude::*;

fn tls13_only_client_config() -> TlsClientConfig {
    TlsClientConfig::new().with_protocols(SslProtocols::Tls13)
}
```

## with_client_certificate
[仕様を見る](../../../docs/System.Net.Security/types/TlsClientConfig.md#with_client_certificate)

```rust
use dotrs::prelude::*;

fn mtls_client_config(client_cert: TlsCertificate) -> TlsClientConfig {
    TlsClientConfig::new().with_client_certificate(client_cert)
}
```

## add_root_certificate_pem
[仕様を見る](../../../docs/System.Net.Security/types/TlsClientConfig.md#add_root_certificate_pem)

```rust
use dotrs::prelude::*;

fn trust_custom_ca_config(ca_pem: &str) -> IoResult<TlsClientConfig> {
    TlsClientConfig::new().add_root_certificate_pem(ca_pem)
}
```

## with_alpn_protocols
[仕様を見る](../../../docs/System.Net.Security/types/TlsClientConfig.md#with_alpn_protocols)

```rust
use dotrs::prelude::*;

fn http2_alpn_client_config() -> IoResult<TlsClientConfig> {
    TlsClientConfig::new().with_alpn_protocols(&["h2", "http/1.1"])
}
```
