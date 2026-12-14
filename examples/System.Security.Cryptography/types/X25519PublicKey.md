[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > X25519PublicKey ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/X25519PublicKey.md)

# X25519PublicKey コード例

`X25519PublicKey` の全 7 公開メソッドに対するコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

## from_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/X25519PublicKey.md#from_bytes)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<bool> {
    let sk = X25519SecretKey::create_random()?;
    let raw: [u8; X25519PublicKey::KEY_SIZE] = sk.public_key().to_bytes();
    let pk = X25519PublicKey::from_bytes(raw);
    Ok(pk == sk.public_key())
}
```

## from_slice
[仕様を見る](../../../docs/System.Security.Cryptography/types/X25519PublicKey.md#from_slice)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::CryptoErrorKind;

fn example(raw_slice: &[u8]) -> CryptoResult<X25519PublicKey> {
    let _bad_len = matches!(
        X25519PublicKey::from_slice(&[0u8; 33]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidPublicKey)
    );

    X25519PublicKey::from_slice(raw_slice)
}
```

## to_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/X25519PublicKey.md#to_bytes)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<[u8; 32]> {
    let sk = X25519SecretKey::create_random()?;
    Ok(sk.public_key().to_bytes())
}
```

## from_spki_der
[仕様を見る](../../../docs/System.Security.Cryptography/types/X25519PublicKey.md#from_spki_der)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<bool> {
    let sk = X25519SecretKey::create_random()?;
    let pk = sk.public_key();
    let der = pk.to_spki_der();
    let restored = X25519PublicKey::from_spki_der(&der)?;
    Ok(restored == pk)
}
```

## from_spki_pem
[仕様を見る](../../../docs/System.Security.Cryptography/types/X25519PublicKey.md#from_spki_pem)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<X25519PublicKey> {
    // RFC 8410 §10.2 X25519 SPKI PEM ベクタ
    let spki_pem = "-----BEGIN PUBLIC KEY-----\n\
        MCowBQYDK2VuAyEAhSDwCYkwp1R0i33ctD73Wg2/Og0mOBr066SpjqqbTmo=\n\
        -----END PUBLIC KEY-----\n";
    X25519PublicKey::from_spki_pem(spki_pem)
}
```

## to_spki_der
[仕様を見る](../../../docs/System.Security.Cryptography/types/X25519PublicKey.md#to_spki_der)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<Vec<u8>> {
    let sk = X25519SecretKey::create_random()?;
    Ok(sk.public_key().to_spki_der())
}
```

## to_spki_pem
[仕様を見る](../../../docs/System.Security.Cryptography/types/X25519PublicKey.md#to_spki_pem)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<String> {
    let sk = X25519SecretKey::create_random()?;
    Ok(sk.public_key().to_spki_pem())
}
```
