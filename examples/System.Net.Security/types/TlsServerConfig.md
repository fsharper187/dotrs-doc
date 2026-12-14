[サンプル集トップ](../../index.md) > [System.Net.Security](../index.md) > TlsServerConfig ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Security/types/TlsServerConfig.md)

# TlsServerConfig コード例

`TlsServerConfig` の全 8 公開メソッドの Panic-Free なコード例です（`feature = "tls"` が必要です）。

## from_certificate
[仕様を見る](../../../docs/System.Net.Security/types/TlsServerConfig.md#from_certificate)

```rust
use dotrs::prelude::*;

fn server_from_existing_cert(cert: TlsCertificate) -> TlsServerConfig {
    TlsServerConfig::from_certificate(cert)
}
```

## from_pem
[仕様を見る](../../../docs/System.Net.Security/types/TlsServerConfig.md#from_pem)

```rust
use dotrs::prelude::*;

fn server_from_pem(cert_chain_pem: &str, private_key_pem: &str) -> IoResult<TlsServerConfig> {
    TlsServerConfig::from_pem(cert_chain_pem, private_key_pem)
}
```

## from_pfx
[仕様を見る](../../../docs/System.Net.Security/types/TlsServerConfig.md#from_pfx)

```rust
use dotrs::prelude::*;

fn server_from_pfx(pfx_bytes: &[u8], password: &str) -> IoResult<TlsServerConfig> {
    TlsServerConfig::from_pfx(pfx_bytes, password)
}
```

## self_signed
[仕様を見る](../../../docs/System.Net.Security/types/TlsServerConfig.md#self_signed)

```rust
use dotrs::prelude::*;

fn server_self_signed() -> IoResult<TlsServerConfig> {
    TlsServerConfig::self_signed("CN=localhost")
}
```

## with_protocols
[仕様を見る](../../../docs/System.Net.Security/types/TlsServerConfig.md#with_protocols)

```rust
use dotrs::prelude::*;

fn server_tls12_or_13(cert: TlsCertificate) -> TlsServerConfig {
    TlsServerConfig::from_certificate(cert).with_protocols(SslProtocols::Tls12Or13)
}
```

## with_client_auth
[仕様を見る](../../../docs/System.Net.Security/types/TlsServerConfig.md#with_client_auth)

```rust
use dotrs::prelude::*;

fn server_require_client_cert(cert: TlsCertificate) -> TlsServerConfig {
    TlsServerConfig::from_certificate(cert).with_client_auth(ClientAuthPolicy::Required)
}
```

## add_client_ca_pem
[仕様を見る](../../../docs/System.Net.Security/types/TlsServerConfig.md#add_client_ca_pem)

```rust
use dotrs::prelude::*;

fn mtls_server_config(server_cert: TlsCertificate, client_ca_pem: &str) -> IoResult<TlsServerConfig> {
    TlsServerConfig::from_certificate(server_cert)
        .with_client_auth(ClientAuthPolicy::Required)
        .add_client_ca_pem(client_ca_pem)
}
```

## with_alpn_protocols
[仕様を見る](../../../docs/System.Net.Security/types/TlsServerConfig.md#with_alpn_protocols)

```rust
use dotrs::prelude::*;

fn alpn_server_config(server_cert: TlsCertificate) -> IoResult<TlsServerConfig> {
    TlsServerConfig::from_certificate(server_cert).with_alpn_protocols(&["h2", "http/1.1"])
}
```
