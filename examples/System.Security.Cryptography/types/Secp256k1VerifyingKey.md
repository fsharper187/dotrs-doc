[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > Secp256k1VerifyingKey ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/Secp256k1VerifyingKey.md)

# Secp256k1VerifyingKey コード例

## from_sec1_bytes

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#from_sec1_bytes)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::{
    CryptoErrorKind, Secp256k1SigningKey, Secp256k1VerifyingKey,
};

fn example() -> CryptoResult<()> {
    let sk = Secp256k1SigningKey::create_random()?;
    let vk = sk.verifying_key();

    let from_comp = Secp256k1VerifyingKey::from_sec1_bytes(&vk.to_compressed_bytes())?;
    let from_uncomp = Secp256k1VerifyingKey::from_sec1_bytes(&vk.to_uncompressed_bytes())?;
    let _matched = from_comp == vk && from_uncomp == vk;

    let _rejected = matches!(
        Secp256k1VerifyingKey::from_sec1_bytes(&[0x00]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidPublicKey)
    );
    Ok(())
}
```

## to_compressed_bytes

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#to_compressed_bytes)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<[u8; 33]> {
    let sk = Secp256k1SigningKey::create_random()?;
    Ok(sk.verifying_key().to_compressed_bytes())
}
```

## to_uncompressed_bytes

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#to_uncompressed_bytes)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<[u8; 65]> {
    let sk = Secp256k1SigningKey::create_random()?;
    Ok(sk.verifying_key().to_uncompressed_bytes())
}
```

## to_sec1_bytes

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#to_sec1_bytes)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::{Secp256k1SigningKey, Secp256k1VerifyingKey};

fn example() -> CryptoResult<()> {
    let vk = Secp256k1SigningKey::create_random()?.verifying_key();
    let comp = vk.to_sec1_bytes(true);
    let uncomp = vk.to_sec1_bytes(false);
    let _lens_ok = comp.len() == 33 && uncomp.len() == 65;
    let _restored = Secp256k1VerifyingKey::from_sec1_bytes(&comp)?;
    Ok(())
}
```

## verify

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#verify)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::{
    CryptoErrorKind, Secp256k1Signature, Secp256k1SigningKey,
};

fn example() -> CryptoResult<()> {
    let sk = Secp256k1SigningKey::create_random()?;
    let vk = sk.verifying_key();
    let der_sig = sk.sign(b"secp256k1-msg").to_der();

    // DER 署名の場合は Secp256k1Signature::from_der を介して検証する
    let sig = Secp256k1Signature::from_der(&der_sig)?;
    vk.verify(b"secp256k1-msg", &sig)?;

    let _tampered_rejected = matches!(
        vk.verify(b"other-msg", &sig).err().map(|e| e.kind()),
        Some(CryptoErrorKind::SignatureVerificationFailed)
    );
    Ok(())
}
```

## verify_prehashed

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#verify_prehashed)

```rust
use dotrs::prelude::{CryptoResult, Sha256};
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<()> {
    let sk = Secp256k1SigningKey::create_random()?;
    let vk = sk.verifying_key();
    let digest = Sha256::hash(b"prehashed-secp256k1-msg");
    let sig = sk.sign_prehashed(&digest);

    vk.verify_prehashed(&digest, &sig)
}
```

## from_spki_der

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#from_spki_der)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::{Secp256k1SigningKey, Secp256k1VerifyingKey};

fn example() -> CryptoResult<()> {
    let vk = Secp256k1SigningKey::create_random()?.verifying_key();
    let der = vk.to_spki_der();
    let restored = Secp256k1VerifyingKey::from_spki_der(&der)?;
    let _matched = restored == vk;
    Ok(())
}
```

## from_spki_pem

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#from_spki_pem)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::{Secp256k1SigningKey, Secp256k1VerifyingKey};

fn example() -> CryptoResult<()> {
    let vk = Secp256k1SigningKey::create_random()?.verifying_key();
    let pem = vk.to_spki_pem();
    let restored = Secp256k1VerifyingKey::from_spki_pem(&pem)?;
    let _matched = restored == vk;
    Ok(())
}
```

## to_spki_der

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#to_spki_der)

```rust
use dotrs::prelude::{CryptoResult, Vec};
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<Vec<u8>> {
    let vk = Secp256k1SigningKey::create_random()?.verifying_key();
    Ok(vk.to_spki_der())
}
```

## to_spki_pem

[仕様を見る](../../../docs/System.Security.Cryptography/types/Secp256k1VerifyingKey.md#to_spki_pem)

```rust
use dotrs::prelude::{CryptoResult, String};
use dotrs::System::Security::Cryptography::Secp256k1SigningKey;

fn example() -> CryptoResult<String> {
    let vk = Secp256k1SigningKey::create_random()?.verifying_key();
    let pem = vk.to_spki_pem();
    let _has_header = pem.starts_with("-----BEGIN PUBLIC KEY-----");
    Ok(pem)
}
```
