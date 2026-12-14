[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > P256Signature ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/P256Signature.md)

# P256Signature コード例

## from_bytes

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256Signature.md#from_bytes)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey};
use dotrs::System::Security::Cryptography::{CryptoErrorKind, P256Signature};

fn example() -> CryptoResult<P256Signature> {
    let sk = P256SigningKey::create_random()?;
    let raw64 = sk.sign(b"msg").to_bytes();
    let sig = P256Signature::from_bytes(&raw64)?;

    // r = 0 は InvalidSignature で拒否される
    let mut invalid = [0u8; 64];
    if let Some(last) = invalid.get_mut(63) {
        *last = 1;
    }
    let _rejected = matches!(
        P256Signature::from_bytes(&invalid).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidSignature)
    );
    Ok(sig)
}
```

## from_slice

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256Signature.md#from_slice)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey};
use dotrs::System::Security::Cryptography::{CryptoErrorKind, P256Signature};

fn example() -> CryptoResult<P256Signature> {
    let sk = P256SigningKey::create_random()?;
    let raw = sk.sign(b"slice-test").to_bytes();
    let sig = P256Signature::from_slice(&raw)?;

    let _bad_len = matches!(
        P256Signature::from_slice(&[1u8; 63]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidSignature)
    );
    Ok(sig)
}
```

## to_bytes

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256Signature.md#to_bytes)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey};

fn example() -> CryptoResult<[u8; 64]> {
    let sk = P256SigningKey::create_random()?;
    let sig = sk.sign(b"ieee-p1363");
    Ok(sig.to_bytes())
}
```

## from_der

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256Signature.md#from_der)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey};
use dotrs::System::Security::Cryptography::{CryptoErrorKind, P256Signature};

fn example() -> CryptoResult<P256Signature> {
    let sk = P256SigningKey::create_random()?;
    let sig = sk.sign(b"der-roundtrip");
    let der = sig.to_der();
    let parsed = P256Signature::from_der(&der)?;
    let _matched = parsed == sig;

    // 余剰バイト・冗長ゼロ・空スライス等は InvalidSignature で拒否される
    let _empty_rejected = matches!(
        P256Signature::from_der(&[]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidSignature)
    );
    Ok(parsed)
}
```

## to_der

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256Signature.md#to_der)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey, Vec};

fn example() -> CryptoResult<Vec<u8>> {
    let sk = P256SigningKey::create_random()?;
    let sig = sk.sign(b"x509-payload");
    Ok(sig.to_der())
}
```

## r_bytes

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256Signature.md#r_bytes)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey};

fn example() -> CryptoResult<[u8; 32]> {
    let sk = P256SigningKey::create_random()?;
    let sig = sk.sign(b"r-component");
    Ok(sig.r_bytes())
}
```

## s_bytes

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256Signature.md#s_bytes)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey};

fn example() -> CryptoResult<[u8; 32]> {
    let sk = P256SigningKey::create_random()?;
    let sig = sk.sign(b"s-component");
    Ok(sig.s_bytes())
}
```

## is_low_s

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256Signature.md#is_low_s)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey};

fn example() -> CryptoResult<bool> {
    let sk = P256SigningKey::create_random()?;
    let sig = sk.sign(b"low-s-check");
    Ok(sig.is_low_s()) // P256SigningKey::sign は常に true を返す
}
```

## normalize_s

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256Signature.md#normalize_s)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey};
use dotrs::System::Security::Cryptography::P256Signature;

fn example(external_sig_bytes: &[u8; 64]) -> CryptoResult<()> {
    let sk = P256SigningKey::create_random()?;
    let vk = sk.verifying_key();

    let sig = P256Signature::from_bytes(external_sig_bytes)?;
    let normalized = sig.normalize_s();
    let _is_low = normalized.is_low_s();

    // 正規化後も同じ公開鍵で検証可能（実際のメッセージに対応する署名の場合）
    let _ = vk;
    Ok(())
}
```
