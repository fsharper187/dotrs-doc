[サンプル集トップ](../index.md) > [System.Net.Security](./index.md) > TlsCertificate ｜ [仕様リファレンスへ戻る](../../docs/System.Net.Security/TlsCertificate.md)

# TlsCertificate コード例

`TlsCertificate` の全 6 公開メソッドの Panic-Free なコード例です（`feature = "tls"` が必要です）。

## create_self_signed
[仕様を見る](../../docs/System.Net.Security/TlsCertificate.md#create_self_signed)

```rust
use dotrs::prelude::*;

fn create_local_cert() -> IoResult<TlsCertificate> {
    TlsCertificate::create_self_signed("CN=localhost")
}
```

## from_pem
[仕様を見る](../../docs/System.Net.Security/TlsCertificate.md#from_pem)

```rust
use dotrs::prelude::*;

fn load_cert_from_pem(cert_chain_pem: &str, private_key_pem: &str) -> IoResult<TlsCertificate> {
    TlsCertificate::from_pem(cert_chain_pem, private_key_pem)
}
```

## from_pfx
[仕様を見る](../../docs/System.Net.Security/TlsCertificate.md#from_pfx)

```rust
use dotrs::prelude::*;

fn load_cert_from_pfx(pfx_bytes: &[u8], password: &str) -> IoResult<TlsCertificate> {
    TlsCertificate::from_pfx(pfx_bytes, password)
}
```

## to_cert_pem
[仕様を見る](../../docs/System.Net.Security/TlsCertificate.md#to_cert_pem)

```rust
use dotrs::prelude::*;

fn build_client_trusting_self_signed(server_cert: &TlsCertificate) -> IoResult<TlsClientConfig> {
    let public_cert_pem = server_cert.to_cert_pem()?;
    TlsClientConfig::new().add_root_certificate_pem(&public_cert_pem)
}
```

## export_pem
[仕様を見る](../../docs/System.Net.Security/TlsCertificate.md#export_pem)

```rust
use dotrs::prelude::*;

fn roundtrip_pem_bundle() -> IoResult<TlsCertificate> {
    let original = TlsCertificate::create_self_signed("CN=localhost")?;
    let (cert_pem, key_pem) = original.export_pem()?;
    TlsCertificate::from_pem(&cert_pem, &key_pem)
}
```

## export_pfx
[仕様を見る](../../docs/System.Net.Security/TlsCertificate.md#export_pfx)

```rust
use dotrs::prelude::*;

fn roundtrip_pfx_bundle(password: &str) -> IoResult<TlsCertificate> {
    let original = TlsCertificate::create_self_signed("CN=localhost")?;
    let pfx_bytes = original.export_pfx(password)?;
    TlsCertificate::from_pfx(&pfx_bytes, password)
}
```
