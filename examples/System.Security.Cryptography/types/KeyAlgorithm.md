[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > KeyAlgorithm ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/KeyAlgorithm.md)

# KeyAlgorithm コード例

`KeyAlgorithm` を用いて [`PrivateKey`](../PrivateKey.md) や [`PublicKey`](../PublicKey.md) のアルゴリズム種別を判別する Panic-Free コード例です（`feature = "crypto"` が必要です）。

## basic_usage
[仕様を見る](../../../docs/System.Security.Cryptography/types/KeyAlgorithm.md)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::KeyAlgorithm;

fn describe_public_key_algorithm(spki_pem: &str) -> CryptoResult<&'static str> {
    let key = PublicKey::from_spki_pem(spki_pem)?;
    let name = match key.algorithm() {
        KeyAlgorithm::P256 => "NIST P-256",
        KeyAlgorithm::Secp256k1 => "secp256k1",
        KeyAlgorithm::Ed25519 => "Ed25519",
        KeyAlgorithm::X25519 => "X25519",
    };
    Ok(name)
}
```
