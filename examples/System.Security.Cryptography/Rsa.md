[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > Rsa ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/Rsa.md)

# Rsa コード例

`Rsa` の全 32 公開メソッドに対するコンパイル可能な Panic-Free コード例です（`feature = "rsa"` が必要です）。

## generate
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#generate)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa};

fn example() -> CryptoResult<Rsa> {
    Rsa::generate(2048)
}
```

## from_parameters
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#from_parameters)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa};

fn example() -> CryptoResult<Rsa> {
    let key = Rsa::generate(2048)?;
    let pub_params = key.export_parameters(false)?;
    Rsa::from_parameters(&pub_params)
}
```

## key_size_bits
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#key_size_bits)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa};

fn example() -> CryptoResult<usize> {
    let key = Rsa::generate(2048)?;
    Ok(key.key_size_bits())
}
```

## modulus_byte_len
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#modulus_byte_len)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa};

fn example() -> CryptoResult<usize> {
    let key = Rsa::generate(2048)?;
    Ok(key.modulus_byte_len())
}
```

## has_private_key
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#has_private_key)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa};

fn example() -> CryptoResult<(bool, bool)> {
    let full = Rsa::generate(2048)?;
    let pub_only = Rsa::from_spki_der(&full.to_spki_der())?;
    Ok((full.has_private_key(), pub_only.has_private_key()))
}
```

## export_parameters
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#export_parameters)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa, RsaParameters};

fn example(key: &Rsa) -> CryptoResult<(RsaParameters, RsaParameters)> {
    let public_only = key.export_parameters(false)?;
    let with_private = key.export_parameters(true)?;
    Ok((public_only, with_private))
}
```

## from_pkcs1_public_der
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#from_pkcs1_public_der)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa};

fn example(der: &[u8]) -> CryptoResult<Rsa> {
    Rsa::from_pkcs1_public_der(der)
}
```

## from_pkcs1_public_pem
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#from_pkcs1_public_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa};

fn example(pem: &str) -> CryptoResult<Rsa> {
    Rsa::from_pkcs1_public_pem(pem)
}
```

## from_spki_der
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#from_spki_der)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa};

fn example(der: &[u8]) -> CryptoResult<Rsa> {
    Rsa::from_spki_der(der)
}
```

## from_spki_pem
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#from_spki_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa};

fn example(pem: &str) -> CryptoResult<Rsa> {
    Rsa::from_spki_pem(pem)
}
```

## from_pkcs1_private_der
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#from_pkcs1_private_der)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa};

fn example(der: &[u8]) -> CryptoResult<Rsa> {
    Rsa::from_pkcs1_private_der(der)
}
```

## from_pkcs1_private_pem
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#from_pkcs1_private_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa};

fn example(pem: &str) -> CryptoResult<Rsa> {
    Rsa::from_pkcs1_private_pem(pem)
}
```

## from_pkcs8_der
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#from_pkcs8_der)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa};

fn example(der: &[u8]) -> CryptoResult<Rsa> {
    Rsa::from_pkcs8_der(der)
}
```

## from_pkcs8_pem
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#from_pkcs8_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa};

fn example(pem: &str) -> CryptoResult<Rsa> {
    Rsa::from_pkcs8_pem(pem)
}
```

## from_pem
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#from_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa};

fn example(pem: &str) -> CryptoResult<Rsa> {
    Rsa::from_pem(pem)
}
```

## to_pkcs1_public_der
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#to_pkcs1_public_der)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::Rsa;

fn example(key: &Rsa) -> Vec<u8> {
    key.to_pkcs1_public_der()
}
```

## to_pkcs1_public_pem
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#to_pkcs1_public_pem)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::Rsa;

fn example(key: &Rsa) -> String {
    key.to_pkcs1_public_pem()
}
```

## to_spki_der
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#to_spki_der)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::Rsa;

fn example(key: &Rsa) -> Vec<u8> {
    key.to_spki_der()
}
```

## to_spki_pem
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#to_spki_pem)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::Rsa;

fn example(key: &Rsa) -> String {
    key.to_spki_pem()
}
```

## to_pkcs1_private_der
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#to_pkcs1_private_der)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa, Zeroizing};

fn example(key: &Rsa) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.to_pkcs1_private_der()
}
```

## to_pkcs1_private_pem
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#to_pkcs1_private_pem)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa, Zeroizing};

fn example(key: &Rsa) -> CryptoResult<Zeroizing<String>> {
    key.to_pkcs1_private_pem()
}
```

## to_pkcs8_der
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#to_pkcs8_der)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa, Zeroizing};

fn example(key: &Rsa) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.to_pkcs8_der()
}
```

## to_pkcs8_pem
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#to_pkcs8_pem)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa, Zeroizing};

fn example(key: &Rsa) -> CryptoResult<Zeroizing<String>> {
    key.to_pkcs8_pem()
}
```

## encrypt
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#encrypt)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa, RsaEncryptionPadding};

fn example(key: &Rsa) -> CryptoResult<Vec<u8>> {
    key.encrypt(b"session-key-material", RsaEncryptionPadding::oaep_sha256())
}
```

## encrypt_oaep_with_seed
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#encrypt_oaep_with_seed)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa, RsaHashAlgorithm};

fn example(key: &Rsa) -> CryptoResult<Vec<u8>> {
    let seed = [0x42u8; 32];
    key.encrypt_oaep_with_seed(b"kat-msg", RsaHashAlgorithm::Sha256, b"", &seed)
}
```

## decrypt
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#decrypt)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa, RsaEncryptionPadding};

fn example(key: &Rsa, ct: &[u8]) -> CryptoResult<Vec<u8>> {
    key.decrypt(ct, RsaEncryptionPadding::oaep_sha256())
}
```

## sign_data
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#sign_data)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{
    CryptoResult, Rsa, RsaHashAlgorithm, RsaSignaturePadding,
};

fn example(key: &Rsa) -> CryptoResult<Vec<u8>> {
    key.sign_data(b"hello rsa", RsaHashAlgorithm::Sha256, RsaSignaturePadding::pss())
}
```

## sign_hash
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#sign_hash)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{
    CryptoResult, Rsa, RsaHashAlgorithm, RsaSignaturePadding, Sha256,
};

fn example(key: &Rsa) -> CryptoResult<Vec<u8>> {
    let digest = Sha256::hash(b"hello rsa");
    key.sign_hash(&digest, RsaHashAlgorithm::Sha256, RsaSignaturePadding::pkcs1())
}
```

## sign_pss_with_salt
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#sign_pss_with_salt)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa, RsaHashAlgorithm};

fn example(key: &Rsa) -> CryptoResult<Vec<u8>> {
    let salt = [0x11u8; 32];
    key.sign_pss_with_salt(b"deterministic-pss", RsaHashAlgorithm::Sha256, &salt)
}
```

## sign_hash_pss_with_salt
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#sign_hash_pss_with_salt)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa, RsaHashAlgorithm, Sha256};

fn example(key: &Rsa) -> CryptoResult<Vec<u8>> {
    let digest = Sha256::hash(b"deterministic-pss");
    let salt = [0x22u8; 32];
    key.sign_hash_pss_with_salt(&digest, RsaHashAlgorithm::Sha256, &salt)
}
```

## verify_data
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#verify_data)

```rust
use dotrs::System::Security::Cryptography::{
    CryptoResult, Rsa, RsaHashAlgorithm, RsaSignaturePadding,
};

fn example(key: &Rsa) -> CryptoResult<bool> {
    let sig = key.sign_data(
        b"verify-me",
        RsaHashAlgorithm::Sha3_256,
        RsaSignaturePadding::pkcs1(),
    )?;
    key.verify_data(
        b"verify-me",
        &sig,
        RsaHashAlgorithm::Sha3_256,
        RsaSignaturePadding::pkcs1(),
    )
}
```

## verify_hash
[仕様を見る](../../docs/System.Security.Cryptography/Rsa.md#verify_hash)

```rust
use dotrs::System::Security::Cryptography::{
    CryptoResult, Rsa, RsaHashAlgorithm, RsaSignaturePadding, Sha256,
};

fn example(key: &Rsa, sig: &[u8]) -> CryptoResult<bool> {
    let digest = Sha256::hash(b"verify-me");
    key.verify_hash(&digest, sig, RsaHashAlgorithm::Sha256, RsaSignaturePadding::pss())
}
```
