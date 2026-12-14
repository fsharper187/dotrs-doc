[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > Ed25519SigningKey ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/Ed25519SigningKey.md)

# Ed25519SigningKey コード例

`Ed25519SigningKey` の全 10 公開メソッドに対するコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

## create_random
[仕様を見る](../../docs/System.Security.Cryptography/Ed25519SigningKey.md#create_random)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<()> {
    let sk = Ed25519SigningKey::create_random()?;
    let vk = sk.verifying_key();
    let msg = b"random keypair signing";
    let sig = sk.sign(msg);
    vk.verify(msg, &sig)
}
```

## from_bytes
[仕様を見る](../../docs/System.Security.Cryptography/Ed25519SigningKey.md#from_bytes)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<()> {
    // RFC 8032 Test 1 の 32 バイト秘密シード
    let seed = [0x9du8; Ed25519SigningKey::SEED_SIZE];
    let sk = Ed25519SigningKey::from_bytes(&seed);
    let _dbg = format!("{sk:?}"); // "Ed25519SigningKey([REDACTED])"

    let sig = sk.sign(b"hello ed25519");
    sk.verifying_key().verify(b"hello ed25519", &sig)
}
```

## from_slice
[仕様を見る](../../docs/System.Security.Cryptography/Ed25519SigningKey.md#from_slice)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::CryptoErrorKind;

fn example(input_seed: &[u8]) -> CryptoResult<Ed25519SigningKey> {
    // 不正長（例: 31 バイト）はパニックせず InvalidPrivateKey を返す
    let _bad_len = matches!(
        Ed25519SigningKey::from_slice(&[0u8; 31]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidPrivateKey)
    );

    Ed25519SigningKey::from_slice(input_seed)
}
```

## to_bytes
[仕様を見る](../../docs/System.Security.Cryptography/Ed25519SigningKey.md#to_bytes)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<Zeroizing<[u8; 32]>> {
    let sk = Ed25519SigningKey::create_random()?;
    let seed: Zeroizing<[u8; 32]> = sk.to_bytes();
    Ok(seed)
}
```

## verifying_key
[仕様を見る](../../docs/System.Security.Cryptography/Ed25519SigningKey.md#verifying_key)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<[u8; 32]> {
    let sk = Ed25519SigningKey::create_random()?;
    let vk: Ed25519VerifyingKey = sk.verifying_key();
    Ok(vk.to_bytes())
}
```

## sign
[仕様を見る](../../docs/System.Security.Cryptography/Ed25519SigningKey.md#sign)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::Ed25519Signature;

fn example() -> CryptoResult<Ed25519Signature> {
    let sk = Ed25519SigningKey::create_random()?;
    let payload = b"authentic message";
    let sig: Ed25519Signature = sk.sign(payload);
    sk.verifying_key().verify(payload, &sig)?;
    Ok(sig)
}
```

## from_pkcs8_der
[仕様を見る](../../docs/System.Security.Cryptography/Ed25519SigningKey.md#from_pkcs8_der)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<()> {
    let sk = Ed25519SigningKey::create_random()?;
    let der = sk.to_pkcs8_der();
    let restored = Ed25519SigningKey::from_pkcs8_der(&der)?;

    let sig = restored.sign(b"der roundtrip");
    sk.verifying_key().verify(b"der roundtrip", &sig)
}
```

## from_pkcs8_pem
[仕様を見る](../../docs/System.Security.Cryptography/Ed25519SigningKey.md#from_pkcs8_pem)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<Ed25519SigningKey> {
    // RFC 8410 §10.3 Ed25519 PKCS#8 v1 PEM ベクタ
    let pem = "-----BEGIN PRIVATE KEY-----\n\
        MC4CAQAwBQYDK2VwBCIEINTuctv5E1hK1bbY8fdp+K06/nwoy/HU++CXqI9EdVhC\n\
        -----END PRIVATE KEY-----\n";
    Ed25519SigningKey::from_pkcs8_pem(pem)
}
```

## to_pkcs8_der
[仕様を見る](../../docs/System.Security.Cryptography/Ed25519SigningKey.md#to_pkcs8_der)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<Zeroizing<Vec<u8>>> {
    let sk = Ed25519SigningKey::create_random()?;
    let der: Zeroizing<Vec<u8>> = sk.to_pkcs8_der();
    Ok(der)
}
```

## to_pkcs8_pem
[仕様を見る](../../docs/System.Security.Cryptography/Ed25519SigningKey.md#to_pkcs8_pem)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<Zeroizing<String>> {
    let sk = Ed25519SigningKey::create_random()?;
    let pem: Zeroizing<String> = sk.to_pkcs8_pem();
    Ok(pem)
}
```
