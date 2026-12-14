[サンプル集トップ](../../index.md) > [System.Net.Security](../index.md) > ClientAuthPolicy ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Security/types/ClientAuthPolicy.md)

# ClientAuthPolicy コード例

`ClientAuthPolicy` を用いて mTLS の要求ポリシーを切り替える Panic-Free なコード例です（`feature = "tls"` が必要です）。

## basic_usage
[仕様を見る](../../../docs/System.Net.Security/types/ClientAuthPolicy.md)

```rust
use dotrs::prelude::*;

fn build_mtls_server_configs(
    server_cert: TlsCertificate,
    client_ca_pem: &str,
) -> IoResult<(TlsServerConfig, TlsServerConfig)> {
    let required_cfg = TlsServerConfig::from_certificate(server_cert.clone())
        .with_client_auth(ClientAuthPolicy::Required)
        .add_client_ca_pem(client_ca_pem)?;

    let optional_cfg = TlsServerConfig::from_certificate(server_cert)
        .with_client_auth(ClientAuthPolicy::Optional)
        .add_client_ca_pem(client_ca_pem)?;

    Ok((required_cfg, optional_cfg))
}
```
