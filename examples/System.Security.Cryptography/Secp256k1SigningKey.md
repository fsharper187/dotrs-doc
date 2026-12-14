[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > Secp256k1SigningKey ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md)

# Secp256k1SigningKey / secp256k1_ecdh コード例

## create_random

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#create_random)

```rust
use dotrs::prelude::{CryptoResult, format};
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<()> {
    let sk = Secp256k1SigningKey::create_random()?;
    let _dbg = format!("{sk:?}"); // "Secp256k1SigningKey([REDACTED])"
    let _vk = sk.verifying_key();
    Ok(())
}
```

## from_bytes

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#from_bytes)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::{CryptoErrorKind, Secp256k1SigningKey};

fn example() -> CryptoResult<Secp256k1SigningKey> {
    let mut raw = [0u8; 32];
    if let Some(last) = raw.get_mut(31) {
        *last = 1;
    }
    let sk = Secp256k1SigningKey::from_bytes(&raw)?;

    // 0 および群位数 n 以上は InvalidPrivateKey で拒否される
    let _zero_rejected = matches!(
        Secp256k1SigningKey::from_bytes(&[0u8; 32]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidPrivateKey)
    );
    Ok(sk)
}
```

## from_slice

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#from_slice)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::{CryptoErrorKind, Secp256k1SigningKey};

fn example() -> CryptoResult<Secp256k1SigningKey> {
    let raw_slice: &[u8] = &[
        0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
        0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
        0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
        0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x02,
    ];
    let sk = Secp256k1SigningKey::from_slice(raw_slice)?;

    let _bad_len = matches!(
        Secp256k1SigningKey::from_slice(&[1u8; 31]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidPrivateKey)
    );
    Ok(sk)
}
```

## to_bytes

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#to_bytes)

```rust
use dotrs::prelude::{CryptoResult, Zeroizing};
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<Zeroizing<[u8; 32]>> {
    let sk = Secp256k1SigningKey::create_random()?;
    let secret_bytes = sk.to_bytes();
    let _restored = Secp256k1SigningKey::from_bytes(&secret_bytes)?;
    Ok(secret_bytes)
}
```

## verifying_key

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#verifying_key)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::{Secp256k1SigningKey, Secp256k1VerifyingKey};

fn example() -> CryptoResult<Secp256k1VerifyingKey> {
    let sk = Secp256k1SigningKey::create_random()?;
    Ok(sk.verifying_key())
}
```

## sign

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#sign)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<()> {
    let sk = Secp256k1SigningKey::create_random()?;
    let vk = sk.verifying_key();

    // RFC 6979 決定論的署名かつ BIP-62 Low-S 正規化済み
    let sig1 = sk.sign(b"tx-payload");
    let sig2 = sk.sign(b"tx-payload");
    let _same = sig1 == sig2 && sig1.is_low_s();

    vk.verify(b"tx-payload", &sig1)?;
    Ok(())
}
```

## sign_prehashed

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#sign_prehashed)

```rust
use dotrs::prelude::{CryptoResult, Sha256};
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<()> {
    let sk = Secp256k1SigningKey::create_random()?;
    let vk = sk.verifying_key();
    let digest = Sha256::hash(b"prehashed-secp256k1");

    let sig = sk.sign_prehashed(&digest);
    vk.verify_prehashed(&digest, &sig)?;
    Ok(())
}
```

## diffie_hellman

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#diffie_hellman)

```rust
use dotrs::prelude::{CryptoResult, HkdfSha256, Zeroizing};
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<Zeroizing<[u8; 32]>> {
    let alice_sk = Secp256k1SigningKey::create_random()?;
    let bob_sk = Secp256k1SigningKey::create_random()?;

    let shared_ab = alice_sk.diffie_hellman(&bob_sk.verifying_key())?;
    let shared_ba = bob_sk.diffie_hellman(&alice_sk.verifying_key())?;
    let _matched = *shared_ab == *shared_ba;

    HkdfSha256::derive_array::<32>(None, shared_ab.as_ref(), b"secp256k1-ecdh-key")
}
```

## from_pkcs8_der

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#from_pkcs8_der)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<()> {
    let sk = Secp256k1SigningKey::create_random()?;
    let der = sk.to_pkcs8_der();
    let restored = Secp256k1SigningKey::from_pkcs8_der(&der)?;
    let _same = *sk.to_bytes() == *restored.to_bytes();
    Ok(())
}
```

## from_pkcs8_pem

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#from_pkcs8_pem)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<()> {
    let sk = Secp256k1SigningKey::create_random()?;
    let pem = sk.to_pkcs8_pem();
    let restored = Secp256k1SigningKey::from_pkcs8_pem(&pem)?;
    let _same = *sk.to_bytes() == *restored.to_bytes();
    Ok(())
}
```

## to_pkcs8_der

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#to_pkcs8_der)

```rust
use dotrs::prelude::{CryptoResult, Vec, Zeroizing};
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<Zeroizing<Vec<u8>>> {
    let sk = Secp256k1SigningKey::create_random()?;
    Ok(sk.to_pkcs8_der())
}
```

## to_pkcs8_pem

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#to_pkcs8_pem)

```rust
use dotrs::prelude::{CryptoResult, String, Zeroizing};
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<Zeroizing<String>> {
    let sk = Secp256k1SigningKey::create_random()?;
    let pem = sk.to_pkcs8_pem();
    let _has_header = pem.starts_with("-----BEGIN PRIVATE KEY-----");
    Ok(pem)
}
```

## from_sec1_der

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#from_sec1_der)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<()> {
    let sk = Secp256k1SigningKey::create_random()?;
    let der = sk.to_sec1_der();
    let restored = Secp256k1SigningKey::from_sec1_der(&der)?;
    let _same = *sk.to_bytes() == *restored.to_bytes();
    Ok(())
}
```

## from_sec1_pem

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#from_sec1_pem)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<()> {
    let sk = Secp256k1SigningKey::create_random()?;
    let pem = sk.to_sec1_pem();
    let restored = Secp256k1SigningKey::from_sec1_pem(&pem)?;
    let _same = *sk.to_bytes() == *restored.to_bytes();
    Ok(())
}
```

## to_sec1_der

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#to_sec1_der)

```rust
use dotrs::prelude::{CryptoResult, Vec, Zeroizing};
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<Zeroizing<Vec<u8>>> {
    let sk = Secp256k1SigningKey::create_random()?;
    Ok(sk.to_sec1_der())
}
```

## to_sec1_pem

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#to_sec1_pem)

```rust
use dotrs::prelude::{CryptoResult, String, Zeroizing};
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<Zeroizing<String>> {
    let sk = Secp256k1SigningKey::create_random()?;
    let pem = sk.to_sec1_pem();
    let _has_header = pem.starts_with("-----BEGIN EC PRIVATE KEY-----");
    Ok(pem)
}
```

## secp256k1_ecdh

[仕様を見る](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md#secp256k1_ecdh)

```rust
use dotrs::prelude::{CryptoResult, Zeroizing};
use dotrs::System::Security::Cryptography::{Secp256k1SigningKey, secp256k1_ecdh};

fn example() -> CryptoResult<Zeroizing<[u8; 32]>> {
    let alice_sk = Secp256k1SigningKey::create_random()?;
    let bob_sk = Secp256k1SigningKey::create_random()?;

    let shared_ab = secp256k1_ecdh(&alice_sk, &bob_sk.verifying_key())?;
    let shared_ba = secp256k1_ecdh(&bob_sk, &alice_sk.verifying_key())?;
    let _equal = *shared_ab == *shared_ba;
    Ok(shared_ab)
}
```
