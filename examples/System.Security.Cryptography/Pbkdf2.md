[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > Pbkdf2 ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/Pbkdf2.md)

# Pbkdf2 コード例

## pbkdf2_hmac_sha256

[仕様を見る](../../docs/System.Security.Cryptography/Pbkdf2.md#pbkdf2_hmac_sha256)

```rust
use dotrs::prelude::{CryptoErrorKind, CryptoResult, RandomNumberGenerator, Zeroizing};
use dotrs::System::Security::Cryptography::Pbkdf2;

fn example() -> CryptoResult<Zeroizing<[u8; 32]>> {
    let salt = RandomNumberGenerator::get_array::<16>()?;
    let mut derived_key = Zeroizing::new([0u8; 32]);
    Pbkdf2::pbkdf2_hmac_sha256(b"correct-horse-battery-staple", &salt, 10_000, derived_key.as_mut())?;

    // iterations == 0 や空バッファはエラーとなり、バッファはゼロ化される
    let mut scratch = [0xAAu8; 32];
    let _invalid_iter = matches!(
        Pbkdf2::pbkdf2_hmac_sha256(b"pw", &salt, 0, &mut scratch)
            .err()
            .map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidParameter)
    );
    Ok(derived_key)
}
```

## pbkdf2_hmac_sha384

[仕様を見る](../../docs/System.Security.Cryptography/Pbkdf2.md#pbkdf2_hmac_sha384)

```rust
use dotrs::prelude::{CryptoResult, Zeroizing};
use dotrs::System::Security::Cryptography::Pbkdf2;

fn example() -> CryptoResult<Zeroizing<[u8; 48]>> {
    let mut derived = Zeroizing::new([0u8; 48]);
    Pbkdf2::pbkdf2_hmac_sha384(b"passphrase", b"unique-salt-384", 4_096, derived.as_mut())?;
    Ok(derived)
}
```

## pbkdf2_hmac_sha512

[仕様を見る](../../docs/System.Security.Cryptography/Pbkdf2.md#pbkdf2_hmac_sha512)

```rust
use dotrs::prelude::{CryptoResult, Zeroizing};
use dotrs::System::Security::Cryptography::Pbkdf2;

fn example() -> CryptoResult<Zeroizing<[u8; 64]>> {
    let mut derived = Zeroizing::new([0u8; 64]);
    Pbkdf2::pbkdf2_hmac_sha512(b"passphrase", b"unique-salt-512", 4_096, derived.as_mut())?;
    Ok(derived)
}
```

## pbkdf2_hmac_sha1

[仕様を見る](../../docs/System.Security.Cryptography/Pbkdf2.md#pbkdf2_hmac_sha1)

```rust
use dotrs::prelude::{CryptoResult, Zeroizing};
use dotrs::System::Security::Cryptography::Pbkdf2;

// レガシー形式（WPA2 / 旧形式 PKCS#12 等）互換用途限定
fn example() -> CryptoResult<Zeroizing<[u8; 20]>> {
    let mut derived = Zeroizing::new([0u8; 20]);
    Pbkdf2::pbkdf2_hmac_sha1(b"password", b"salt", 4_096, derived.as_mut())?;
    Ok(derived)
}
```
