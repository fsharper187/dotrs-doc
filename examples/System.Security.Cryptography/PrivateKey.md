[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > PrivateKey ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/PrivateKey.md)

# PrivateKey コード例

`PrivateKey` の全 9 公開メソッドに対するコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

## algorithm
[仕様を見る](../../docs/System.Security.Cryptography/PrivateKey.md#algorithm)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::KeyAlgorithm;

fn example() -> CryptoResult<KeyAlgorithm> {
    let sk = Ed25519SigningKey::create_random()?;
    let unified = PrivateKey::Ed25519(sk);
    Ok(unified.algorithm())
}
```

## public_key
[仕様を見る](../../docs/System.Security.Cryptography/PrivateKey.md#public_key)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<PublicKey> {
    let sk = X25519SecretKey::create_random()?;
    let unified = PrivateKey::X25519(sk);
    let pub_key: PublicKey = unified.public_key();
    Ok(pub_key)
}
```

## from_pkcs8_der
[仕様を見る](../../docs/System.Security.Cryptography/PrivateKey.md#from_pkcs8_der)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::KeyAlgorithm;

fn example() -> CryptoResult<KeyAlgorithm> {
    let sk = P256SigningKey::create_random()?;
    let der = sk.to_pkcs8_der();
    let parsed = PrivateKey::from_pkcs8_der(&der)?;
    Ok(parsed.algorithm())
}
```

## from_pkcs8_pem
[仕様を見る](../../docs/System.Security.Cryptography/PrivateKey.md#from_pkcs8_pem)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::KeyAlgorithm;

fn example() -> CryptoResult<KeyAlgorithm> {
    // RFC 8410 Ed25519 PKCS#8 PEM ベクタ
    let pem = "-----BEGIN PRIVATE KEY-----\n\
        MC4CAQAwBQYDK2VwBCIEINTuctv5E1hK1bbY8fdp+K06/nwoy/HU++CXqI9EdVhC\n\
        -----END PRIVATE KEY-----\n";
    let key = PrivateKey::from_pkcs8_pem(pem)?;
    Ok(key.algorithm())
}
```

## from_sec1_der
[仕様を見る](../../docs/System.Security.Cryptography/PrivateKey.md#from_sec1_der)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<PublicKey> {
    let sk = P256SigningKey::create_random()?;
    let sec1_der = sk.to_sec1_der();
    let parsed = PrivateKey::from_sec1_der(&sec1_der)?;
    Ok(parsed.public_key())
}
```

## from_sec1_pem
[仕様を見る](../../docs/System.Security.Cryptography/PrivateKey.md#from_sec1_pem)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<PublicKey> {
    let sk = Secp256k1SigningKey::create_random()?;
    let sec1_pem = sk.to_sec1_pem();
    let parsed = PrivateKey::from_sec1_pem(&sec1_pem)?;
    Ok(parsed.public_key())
}
```

## from_pem
[仕様を見る](../../docs/System.Security.Cryptography/PrivateKey.md#from_pem)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::CryptoErrorKind;

fn example(pem_text: &str) -> CryptoResult<()> {
    // ENCRYPTED PRIVATE KEY は UnsupportedAlgorithm で拒否される
    let encrypted = "-----BEGIN ENCRYPTED PRIVATE KEY-----\nAAAA\n-----END ENCRYPTED PRIVATE KEY-----\n";
    let _enc_unsupported = matches!(
        PrivateKey::from_pem(encrypted).err().map(|e| e.kind()),
        Some(CryptoErrorKind::UnsupportedAlgorithm)
    );

    let key = PrivateKey::from_pem(pem_text)?;
    match key {
        PrivateKey::Ed25519(ed) => {
            let _sig = ed.sign(b"hello");
        }
        PrivateKey::P256(p256) => {
            let _sig = p256.sign(b"hello");
        }
        PrivateKey::Secp256k1(k1) => {
            let _sig = k1.sign(b"hello");
        }
        PrivateKey::X25519(x) => {
            let _pk = x.public_key();
        }
    }
    Ok(())
}
```

## to_pkcs8_der
[仕様を見る](../../docs/System.Security.Cryptography/PrivateKey.md#to_pkcs8_der)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<Zeroizing<Vec<u8>>> {
    let sk = Ed25519SigningKey::create_random()?;
    let key = PrivateKey::Ed25519(sk);
    Ok(key.to_pkcs8_der())
}
```

## to_pkcs8_pem
[仕様を見る](../../docs/System.Security.Cryptography/PrivateKey.md#to_pkcs8_pem)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<Zeroizing<String>> {
    let sk = X25519SecretKey::create_random()?;
    let key = PrivateKey::X25519(sk);
    Ok(key.to_pkcs8_pem())
}
```
