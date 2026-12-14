[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > P256VerifyingKey ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/P256VerifyingKey.md)

# P256VerifyingKey コード例

## from_sec1_bytes

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256VerifyingKey.md#from_sec1_bytes)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey, P256VerifyingKey};
use dotrs::System::Security::Cryptography::CryptoErrorKind;

fn example() -> CryptoResult<()> {
    let sk = P256SigningKey::create_random()?;
    let vk = sk.verifying_key();

    let from_comp = P256VerifyingKey::from_sec1_bytes(&vk.to_compressed_bytes())?;
    let from_uncomp = P256VerifyingKey::from_sec1_bytes(&vk.to_uncompressed_bytes())?;
    let _matched = from_comp == vk && from_uncomp == vk;

    // 無限遠点 0x00 や不正長バイト列は InvalidPublicKey で拒否される
    let _rejected = matches!(
        P256VerifyingKey::from_sec1_bytes(&[0x00]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidPublicKey)
    );
    Ok(())
}
```

## to_compressed_bytes

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256VerifyingKey.md#to_compressed_bytes)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey};

fn example() -> CryptoResult<[u8; 33]> {
    let sk = P256SigningKey::create_random()?;
    let vk = sk.verifying_key();
    Ok(vk.to_compressed_bytes())
}
```

## to_uncompressed_bytes

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256VerifyingKey.md#to_uncompressed_bytes)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey};

fn example() -> CryptoResult<[u8; 65]> {
    let sk = P256SigningKey::create_random()?;
    let vk = sk.verifying_key();
    Ok(vk.to_uncompressed_bytes())
}
```

## to_sec1_bytes

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256VerifyingKey.md#to_sec1_bytes)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey, P256VerifyingKey};

fn example() -> CryptoResult<()> {
    let sk = P256SigningKey::create_random()?;
    let vk = sk.verifying_key();

    let comp = vk.to_sec1_bytes(true);
    let uncomp = vk.to_sec1_bytes(false);
    let _lens_ok = comp.len() == 33 && uncomp.len() == 65;
    let _restored = P256VerifyingKey::from_sec1_bytes(&comp)?;
    Ok(())
}
```

## verify

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256VerifyingKey.md#verify)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey};
use dotrs::System::Security::Cryptography::CryptoErrorKind;

fn example() -> CryptoResult<()> {
    let sk = P256SigningKey::create_random()?;
    let vk = sk.verifying_key();
    let sig = sk.sign(b"verified-message");

    vk.verify(b"verified-message", &sig)?;

    let _tampered_rejected = matches!(
        vk.verify(b"tampered-message", &sig).err().map(|e| e.kind()),
        Some(CryptoErrorKind::SignatureVerificationFailed)
    );
    Ok(())
}
```

## verify_prehashed

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256VerifyingKey.md#verify_prehashed)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey, Sha256};

fn example() -> CryptoResult<()> {
    let sk = P256SigningKey::create_random()?;
    let vk = sk.verifying_key();
    let digest = Sha256::hash(b"prehashed-data");
    let sig = sk.sign_prehashed(&digest);

    vk.verify_prehashed(&digest, &sig)
}
```

## verify_der

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256VerifyingKey.md#verify_der)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey};

fn example() -> CryptoResult<()> {
    let sk = P256SigningKey::create_random()?;
    let vk = sk.verifying_key();
    let der_sig = sk.sign(b"der-signed-message").to_der();

    vk.verify_der(b"der-signed-message", &der_sig)
}
```

## verify_prehashed_der

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256VerifyingKey.md#verify_prehashed_der)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey, Sha256};

fn example() -> CryptoResult<()> {
    let sk = P256SigningKey::create_random()?;
    let vk = sk.verifying_key();
    let digest = Sha256::hash(b"der-prehashed-message");
    let der_sig = sk.sign_prehashed(&digest).to_der();

    vk.verify_prehashed_der(&digest, &der_sig)
}
```

## from_spki_der

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256VerifyingKey.md#from_spki_der)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey, P256VerifyingKey};

fn example() -> CryptoResult<()> {
    let vk = P256SigningKey::create_random()?.verifying_key();
    let spki_der = vk.to_spki_der();
    let restored = P256VerifyingKey::from_spki_der(&spki_der)?;
    let _matched = restored == vk;
    Ok(())
}
```

## from_spki_pem

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256VerifyingKey.md#from_spki_pem)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey, P256VerifyingKey};

fn example() -> CryptoResult<()> {
    let vk = P256SigningKey::create_random()?.verifying_key();
    let spki_pem = vk.to_spki_pem();
    let restored = P256VerifyingKey::from_spki_pem(&spki_pem)?;
    let _matched = restored == vk;
    Ok(())
}
```

## to_spki_der

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256VerifyingKey.md#to_spki_der)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey, Vec};

fn example() -> CryptoResult<Vec<u8>> {
    let vk = P256SigningKey::create_random()?.verifying_key();
    Ok(vk.to_spki_der())
}
```

## to_spki_pem

[仕様を見る](../../../docs/System.Security.Cryptography/types/P256VerifyingKey.md#to_spki_pem)

```rust
use dotrs::prelude::{CryptoResult, P256SigningKey, String};

fn example() -> CryptoResult<String> {
    let vk = P256SigningKey::create_random()?.verifying_key();
    let pem = vk.to_spki_pem();
    let _has_header = pem.starts_with("-----BEGIN PUBLIC KEY-----");
    Ok(pem)
}
```
