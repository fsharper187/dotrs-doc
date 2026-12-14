[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > Ed25519Signature ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/Ed25519Signature.md)

# Ed25519Signature コード例

`Ed25519Signature` の全 3 公開メソッドに対するコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

## from_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/Ed25519Signature.md#from_bytes)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::Ed25519Signature;

fn example() -> CryptoResult<bool> {
    let sk = Ed25519SigningKey::create_random()?;
    let sig = sk.sign(b"message");
    let raw: [u8; Ed25519Signature::SIGNATURE_SIZE] = sig.to_bytes();

    let restored = Ed25519Signature::from_bytes(&raw);
    Ok(restored == sig)
}
```

## from_slice
[仕様を見る](../../../docs/System.Security.Cryptography/types/Ed25519Signature.md#from_slice)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::{CryptoErrorKind, Ed25519Signature};

fn example(sig_bytes: &[u8]) -> CryptoResult<Ed25519Signature> {
    let _bad_len = matches!(
        Ed25519Signature::from_slice(&[0u8; 63]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidSignature)
    );

    Ed25519Signature::from_slice(sig_bytes)
}
```

## to_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/Ed25519Signature.md#to_bytes)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::Ed25519Signature;

fn example() -> CryptoResult<[u8; 64]> {
    let sk = Ed25519SigningKey::create_random()?;
    let sig: Ed25519Signature = sk.sign(b"serialize me");
    Ok(sig.to_bytes())
}
```
