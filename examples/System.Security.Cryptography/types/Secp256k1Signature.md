[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > Secp256k1Signature ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/Secp256k1Signature.md)

# Secp256k1Signature コード例

## from_bytes

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1Signature.md#from_bytes)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::{
    CryptoErrorKind, Secp256k1Signature, Secp256k1SigningKey,
};

fn example() -> CryptoResult<Secp256k1Signature> {
    let sk = Secp256k1SigningKey::create_random()?;
    let raw64 = sk.sign(b"msg").to_bytes();
    let sig = Secp256k1Signature::from_bytes(&raw64)?;

    let mut invalid = [0u8; 64];
    if let Some(last) = invalid.get_mut(63) {
        *last = 1;
    }
    let _rejected = matches!(
        Secp256k1Signature::from_bytes(&invalid).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidSignature)
    );
    Ok(sig)
}
```

## from_slice

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1Signature.md#from_slice)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::{
    CryptoErrorKind, Secp256k1Signature, Secp256k1SigningKey,
};

fn example() -> CryptoResult<Secp256k1Signature> {
    let sk = Secp256k1SigningKey::create_random()?;
    let raw = sk.sign(b"slice-test").to_bytes();
    let sig = Secp256k1Signature::from_slice(&raw)?;

    let _bad_len = matches!(
        Secp256k1Signature::from_slice(&[1u8; 63]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidSignature)
    );
    Ok(sig)
}
```

## to_bytes

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1Signature.md#to_bytes)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<[u8; 64]> {
    let sk = Secp256k1SigningKey::create_random()?;
    Ok(sk.sign(b"compact-64").to_bytes())
}
```

## from_der

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1Signature.md#from_der)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::{
    CryptoErrorKind, Secp256k1Signature, Secp256k1SigningKey,
};

fn example() -> CryptoResult<Secp256k1Signature> {
    let sk = Secp256k1SigningKey::create_random()?;
    let sig = sk.sign(b"bip66-der");
    let der = sig.to_der();
    let parsed = Secp256k1Signature::from_der(&der)?;
    let _matched = parsed == sig;

    let _empty_rejected = matches!(
        Secp256k1Signature::from_der(&[]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidSignature)
    );
    Ok(parsed)
}
```

## to_der

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1Signature.md#to_der)

```rust
use dotrs::prelude::{CryptoResult, Vec};
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<Vec<u8>> {
    let sk = Secp256k1SigningKey::create_random()?;
    Ok(sk.sign(b"der-output").to_der())
}
```

## r_bytes

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1Signature.md#r_bytes)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<[u8; 32]> {
    let sk = Secp256k1SigningKey::create_random()?;
    Ok(sk.sign(b"r-component").r_bytes())
}
```

## s_bytes

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1Signature.md#s_bytes)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<[u8; 32]> {
    let sk = Secp256k1SigningKey::create_random()?;
    Ok(sk.sign(b"s-component").s_bytes())
}
```

## is_low_s

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1Signature.md#is_low_s)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<bool> {
    let sk = Secp256k1SigningKey::create_random()?;
    let sig = sk.sign(b"low-s-check");
    Ok(sig.is_low_s()) // Secp256k1SigningKey::sign は常に true を返す
}
```

## normalize_s

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1Signature.md#normalize_s)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::{
    Secp256k1Signature, Secp256k1VerifyingKey,
};

fn example(
    vk: &Secp256k1VerifyingKey,
    msg: &[u8],
    external_der: &[u8],
) -> CryptoResult<()> {
    // 外部生成の High-S 署名を BIP-62 Low-S へ正規化してから検証する
    let sig = Secp256k1Signature::from_der(external_der)?;
    let low_sig = if sig.is_low_s() { sig } else { sig.normalize_s() };
    vk.verify(msg, &low_sig)
}
```
