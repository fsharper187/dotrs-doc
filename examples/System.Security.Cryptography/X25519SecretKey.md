[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > X25519SecretKey ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/X25519SecretKey.md)

# X25519SecretKey / x25519_diffie_hellman コード例

`X25519SecretKey` の全 10 公開メソッドおよび `x25519_diffie_hellman` に対するコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

## create_random
[仕様を見る](../../docs/System.Security.Cryptography/X25519SecretKey.md#create_random)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<bool> {
    let alice = X25519SecretKey::create_random()?;
    let bob = X25519SecretKey::create_random()?;

    let shared_a = alice.diffie_hellman(&bob.public_key())?;
    let shared_b = bob.diffie_hellman(&alice.public_key())?;
    Ok(*shared_a == *shared_b)
}
```

## from_bytes
[仕様を見る](../../docs/System.Security.Cryptography/X25519SecretKey.md#from_bytes)

```rust
use dotrs::prelude::*;

fn example() -> (X25519PublicKey, String) {
    let raw = [0x77u8; X25519SecretKey::KEY_SIZE];
    let sk = X25519SecretKey::from_bytes(raw);
    let dbg = format!("{sk:?}"); // "X25519SecretKey([REDACTED])"
    (sk.public_key(), dbg)
}
```

## from_slice
[仕様を見る](../../docs/System.Security.Cryptography/X25519SecretKey.md#from_slice)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::CryptoErrorKind;

fn example(raw_slice: &[u8]) -> CryptoResult<X25519SecretKey> {
    let _bad_len = matches!(
        X25519SecretKey::from_slice(&[0u8; 31]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidPrivateKey)
    );

    X25519SecretKey::from_slice(raw_slice)
}
```

## to_bytes
[仕様を見る](../../docs/System.Security.Cryptography/X25519SecretKey.md#to_bytes)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<Zeroizing<[u8; 32]>> {
    let sk = X25519SecretKey::create_random()?;
    Ok(sk.to_bytes())
}
```

## public_key
[仕様を見る](../../docs/System.Security.Cryptography/X25519SecretKey.md#public_key)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<[u8; 32]> {
    let sk = X25519SecretKey::create_random()?;
    let pk: X25519PublicKey = sk.public_key();
    Ok(pk.to_bytes())
}
```

## diffie_hellman
[仕様を見る](../../docs/System.Security.Cryptography/X25519SecretKey.md#diffie_hellman)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::CryptoErrorKind;

fn example() -> CryptoResult<Zeroizing<[u8; 32]>> {
    let alice = X25519SecretKey::create_random()?;
    let bob = X25519SecretKey::create_random()?;

    // 低位数点（オールゼロ等）は InvalidPublicKey で拒否される
    let low_order = X25519PublicKey::from_bytes([0u8; 32]);
    let _low_rejected = matches!(
        alice.diffie_hellman(&low_order).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidPublicKey)
    );

    let shared = alice.diffie_hellman(&bob.public_key())?;
    // HKDF-SHA256 で対称鍵を導出して利用する例
    HkdfSha256::derive_array::<32>(None, &*shared, b"x25519-session-key")
}
```

## from_pkcs8_der
[仕様を見る](../../docs/System.Security.Cryptography/X25519SecretKey.md#from_pkcs8_der)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<bool> {
    let sk = X25519SecretKey::create_random()?;
    let der = sk.to_pkcs8_der();
    let restored = X25519SecretKey::from_pkcs8_der(&der)?;
    Ok(*restored.to_bytes() == *sk.to_bytes())
}
```

## from_pkcs8_pem
[仕様を見る](../../docs/System.Security.Cryptography/X25519SecretKey.md#from_pkcs8_pem)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<X25519SecretKey> {
    // RFC 8410 §10.2 X25519 PKCS#8 PEM ベクタ
    let pem = "-----BEGIN PRIVATE KEY-----\n\
        MC4CAQAwBQYDK2VuBCIEIHcHbQpzGKV9PBbBclGyZkXfTC+H68CZKrF3+6UduSwq\n\
        -----END PRIVATE KEY-----\n";
    X25519SecretKey::from_pkcs8_pem(pem)
}
```

## to_pkcs8_der
[仕様を見る](../../docs/System.Security.Cryptography/X25519SecretKey.md#to_pkcs8_der)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<Zeroizing<Vec<u8>>> {
    let sk = X25519SecretKey::create_random()?;
    Ok(sk.to_pkcs8_der())
}
```

## to_pkcs8_pem
[仕様を見る](../../docs/System.Security.Cryptography/X25519SecretKey.md#to_pkcs8_pem)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<Zeroizing<String>> {
    let sk = X25519SecretKey::create_random()?;
    Ok(sk.to_pkcs8_pem())
}
```

## x25519_diffie_hellman
[仕様を見る](../../docs/System.Security.Cryptography/X25519SecretKey.md#x25519_diffie_hellman)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::x25519_diffie_hellman;

fn example() -> CryptoResult<bool> {
    let alice = X25519SecretKey::create_random()?;
    let bob = X25519SecretKey::create_random()?;

    let s1 = x25519_diffie_hellman(&alice, &bob.public_key())?;
    let s2 = x25519_diffie_hellman(&bob, &alice.public_key())?;
    Ok(*s1 == *s2)
}
```
