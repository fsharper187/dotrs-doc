[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > Ed25519VerifyingKey ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/Ed25519VerifyingKey.md)

# Ed25519VerifyingKey コード例

`Ed25519VerifyingKey` の全 8 公開メソッドに対するコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

## from_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/Ed25519VerifyingKey.md#from_bytes)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::CryptoErrorKind;

fn example() -> CryptoResult<Ed25519VerifyingKey> {
    let sk = Ed25519SigningKey::create_random()?;
    let raw: [u8; 32] = sk.verifying_key().to_bytes();

    // 低位数点（例: オールゼロは位数 4 の不正な点）は InvalidPublicKey で拒否される
    let _low_order_rejected = matches!(
        Ed25519VerifyingKey::from_bytes(&[0u8; 32]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidPublicKey)
    );

    Ed25519VerifyingKey::from_bytes(&raw)
}
```

## from_slice
[仕様を見る](../../../docs/System.Security.Cryptography/types/Ed25519VerifyingKey.md#from_slice)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::CryptoErrorKind;

fn example(raw_slice: &[u8]) -> CryptoResult<Ed25519VerifyingKey> {
    let _len_err = matches!(
        Ed25519VerifyingKey::from_slice(&[0u8; 31]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidPublicKey)
    );

    Ed25519VerifyingKey::from_slice(raw_slice)
}
```

## to_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/Ed25519VerifyingKey.md#to_bytes)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<[u8; Ed25519VerifyingKey::PUBLIC_KEY_SIZE]> {
    let sk = Ed25519SigningKey::create_random()?;
    let vk = sk.verifying_key();
    Ok(vk.to_bytes())
}
```

## verify
[仕様を見る](../../../docs/System.Security.Cryptography/types/Ed25519VerifyingKey.md#verify)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::CryptoErrorKind;

fn example() -> CryptoResult<()> {
    let sk = Ed25519SigningKey::create_random()?;
    let vk = sk.verifying_key();
    let msg = b"signed payload";
    let sig = sk.sign(msg);

    // 正常検証
    vk.verify(msg, &sig)?;

    // メッセージ改ざん時は SignatureVerificationFailed
    let _tampered = matches!(
        vk.verify(b"tampered payload", &sig).err().map(|e| e.kind()),
        Some(CryptoErrorKind::SignatureVerificationFailed)
    );
    Ok(())
}
```

## from_spki_der
[仕様を見る](../../../docs/System.Security.Cryptography/types/Ed25519VerifyingKey.md#from_spki_der)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<bool> {
    let sk = Ed25519SigningKey::create_random()?;
    let vk = sk.verifying_key();
    let der = vk.to_spki_der();
    let restored = Ed25519VerifyingKey::from_spki_der(&der)?;
    Ok(restored == vk)
}
```

## from_spki_pem
[仕様を見る](../../../docs/System.Security.Cryptography/types/Ed25519VerifyingKey.md#from_spki_pem)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<Ed25519VerifyingKey> {
    // RFC 8410 §10.1 Ed25519 SPKI PEM ベクタ
    let spki_pem = "-----BEGIN PUBLIC KEY-----\n\
        MCowBQYDK2VwAyEAGb9ECWmEzf6FQbrBZ9w7lshQhqowtrbLDFw4rXAxZuE=\n\
        -----END PUBLIC KEY-----\n";
    Ed25519VerifyingKey::from_spki_pem(spki_pem)
}
```

## to_spki_der
[仕様を見る](../../../docs/System.Security.Cryptography/types/Ed25519VerifyingKey.md#to_spki_der)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<Vec<u8>> {
    let sk = Ed25519SigningKey::create_random()?;
    Ok(sk.verifying_key().to_spki_der())
}
```

## to_spki_pem
[仕様を見る](../../../docs/System.Security.Cryptography/types/Ed25519VerifyingKey.md#to_spki_pem)

```rust
use dotrs::prelude::*;

fn example() -> CryptoResult<String> {
    let sk = Ed25519SigningKey::create_random()?;
    Ok(sk.verifying_key().to_spki_pem())
}
```
