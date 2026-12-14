[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > PublicKey ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/PublicKey.md)

# PublicKey / PEM ユーティリティ関数群 コード例

`PublicKey` の全 5 公開メソッドおよび `encode_pem` / `decode_pem` / `encode_pem_secret` / `decode_pem_secret` に対するコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

## algorithm
[仕様を見る](../../docs/System.Security.Cryptography/PublicKey.md#algorithm)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::KeyAlgorithm;

fn example() -> CryptoResult<KeyAlgorithm> {
    let sk = Ed25519SigningKey::create_random()?;
    let unified = PublicKey::Ed25519(sk.verifying_key());
    Ok(unified.algorithm())
}
```

## from_spki_der
[仕様を見る](../../docs/System.Security.Cryptography/PublicKey.md#from_spki_der)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::KeyAlgorithm;

fn example() -> CryptoResult<KeyAlgorithm> {
    let sk = P256SigningKey::create_random()?;
    let der = sk.verifying_key().to_spki_der();
    let parsed = PublicKey::from_spki_der(&der)?;
    Ok(parsed.algorithm())
}
```

## from_spki_pem
[仕様を見る](../../docs/System.Security.Cryptography/PublicKey.md#from_spki_pem)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::KeyAlgorithm;

fn example() -> CryptoResult<KeyAlgorithm> {
    // RFC 8410 §10.2 X25519 SPKI PEM ベクタ
    let spki_pem = "-----BEGIN PUBLIC KEY-----\n\
        MCowBQYDK2VuAyEAhSDwCYkwp1R0i33ctD73Wg2/Og0mOBr066SpjqqbTmo=\n\
        -----END PUBLIC KEY-----\n";
    let key = PublicKey::from_spki_pem(spki_pem)?;
    Ok(key.algorithm())
}
```

## to_spki_der
[仕様を見る](../../docs/System.Security.Cryptography/PublicKey.md#to_spki_der)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<Vec<u8>> {
    let sk = X25519SecretKey::create_random()?;
    let pk = PublicKey::X25519(sk.public_key());
    Ok(pk.to_spki_der())
}
```

## to_spki_pem
[仕様を見る](../../docs/System.Security.Cryptography/PublicKey.md#to_spki_pem)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<String> {
    let sk = Ed25519SigningKey::create_random()?;
    let pk = PublicKey::Ed25519(sk.verifying_key());
    Ok(pk.to_spki_pem())
}
```

## encode_pem
[仕様を見る](../../docs/System.Security.Cryptography/PublicKey.md#encode_pem)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::encode_pem;

fn example() -> CryptoResult<String> {
    let sk = Ed25519SigningKey::create_random()?;
    let spki_der = sk.verifying_key().to_spki_der();
    Ok(encode_pem("PUBLIC KEY", &spki_der))
}
```

## decode_pem
[仕様を見る](../../docs/System.Security.Cryptography/PublicKey.md#decode_pem)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::{CryptoErrorKind, decode_pem};

fn example(pem_text: &str) -> CryptoResult<(String, Vec<u8>)> {
    // 不正 PEM（ラベル不一致）は InvalidPem を返す
    let bad_pem = "-----BEGIN PUBLIC KEY-----\nMCow\n-----END PRIVATE KEY-----\n";
    let _mismatch = matches!(
        decode_pem(bad_pem).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidPem)
    );

    decode_pem(pem_text)
}
```

## encode_pem_secret
[仕様を見る](../../docs/System.Security.Cryptography/PublicKey.md#encode_pem_secret)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::encode_pem_secret;

fn example() -> CryptoResult<Zeroizing<String>> {
    let sk = X25519SecretKey::create_random()?;
    let pkcs8_der = sk.to_pkcs8_der();
    Ok(encode_pem_secret("PRIVATE KEY", &pkcs8_der))
}
```

## decode_pem_secret
[仕様を見る](../../docs/System.Security.Cryptography/PublicKey.md#decode_pem_secret)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::decode_pem_secret;

fn example() -> CryptoResult<(String, Zeroizing<Vec<u8>>)> {
    let sk = Ed25519SigningKey::create_random()?;
    let pem = sk.to_pkcs8_pem();
    decode_pem_secret(&pem)
}
```
