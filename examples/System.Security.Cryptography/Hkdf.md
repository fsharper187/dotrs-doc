[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > Hkdf ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/Hkdf.md)

# HkdfSha256 / HkdfSha384 / HkdfSha512 コード例

## hkdfsha256_extract

[仕様を見る](../../docs/System.Security.Cryptography/Hkdf.md#hkdfsha256_extract)

```rust
use dotrs::prelude::{HkdfSha256, Zeroizing};

fn example() {
    let ikm = [0x0bu8; 22];
    let salt = b"application-salt";

    // ソルトあり（Zeroizing<[u8; 32]> として返却される）
    let _prk_with_salt: Zeroizing<[u8; HkdfSha256::PRK_SIZE]> =
        HkdfSha256::extract(Some(salt), &ikm);

    // ソルトなし（None と Some(&[]) は等価で 32 バイトのゼロ列が使われる）
    let prk_none = HkdfSha256::extract(None, &ikm);
    let prk_empty = HkdfSha256::extract(Some(&[]), &ikm);
    let _same = prk_none.as_ref() == prk_empty.as_ref();
}
```

## hkdfsha256_expand

[仕様を見る](../../docs/System.Security.Cryptography/Hkdf.md#hkdfsha256_expand)

```rust
use dotrs::prelude::{CryptoErrorKind, CryptoResult, HkdfSha256};

fn example() -> CryptoResult<()> {
    let prk = HkdfSha256::extract(Some(b"salt"), b"shared-secret");

    // 同一の PRK から用途（info）ごとに独立した鍵を拡張
    let mut enc_key = [0u8; 32];
    let mut mac_key = [0u8; 32];
    HkdfSha256::expand(prk.as_ref(), b"aes-key", &mut enc_key)?;
    HkdfSha256::expand(prk.as_ref(), b"hmac-key", &mut mac_key)?;

    // PRK が 32 バイト未満の場合は InvalidKeyLength となり出力バッファはゼロ化される
    let mut out = [0xAAu8; 16];
    let _short_err = matches!(
        HkdfSha256::expand(&[0u8; 31], b"info", &mut out).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidKeyLength)
    );
    Ok(())
}
```

## hkdfsha256_derive_key

[仕様を見る](../../docs/System.Security.Cryptography/Hkdf.md#hkdfsha256_derive_key)

```rust
use dotrs::prelude::{CryptoResult, HkdfSha256};

fn example() -> CryptoResult<[u8; 42]> {
    let mut okm = [0u8; 42];
    HkdfSha256::derive_key(Some(b"salt"), b"ikm-material", b"context-info", &mut okm)?;
    Ok(okm)
}
```

## hkdfsha256_derive_array

[仕様を見る](../../docs/System.Security.Cryptography/Hkdf.md#hkdfsha256_derive_array)

```rust
use dotrs::prelude::{CryptoResult, HkdfSha256, Zeroizing};

fn example() -> CryptoResult<Zeroizing<[u8; 32]>> {
    HkdfSha256::derive_array::<32>(Some(b"session-salt"), b"ecdh-shared-secret", b"v1/traffic")
}
```

## hkdfsha384_extract

[仕様を見る](../../docs/System.Security.Cryptography/Hkdf.md#hkdfsha384_extract)

```rust
use dotrs::prelude::Zeroizing;
use dotrs::System::Security::Cryptography::HkdfSha384;

fn example() -> Zeroizing<[u8; HkdfSha384::PRK_SIZE]> {
    HkdfSha384::extract(Some(b"salt-384"), b"ikm-384")
}
```

## hkdfsha384_expand

[仕様を見る](../../docs/System.Security.Cryptography/Hkdf.md#hkdfsha384_expand)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::HkdfSha384;

fn example() -> CryptoResult<[u8; 64]> {
    let prk = HkdfSha384::extract(Some(b"salt-384"), b"ikm-384");
    let mut okm = [0u8; 64];
    HkdfSha384::expand(prk.as_ref(), b"tls13-derived", &mut okm)?;
    Ok(okm)
}
```

## hkdfsha384_derive_key

[仕様を見る](../../docs/System.Security.Cryptography/Hkdf.md#hkdfsha384_derive_key)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::HkdfSha384;

fn example() -> CryptoResult<[u8; 48]> {
    let mut okm = [0u8; 48];
    HkdfSha384::derive_key(None, b"ikm-384", b"info-384", &mut okm)?;
    Ok(okm)
}
```

## hkdfsha384_derive_array

[仕様を見る](../../docs/System.Security.Cryptography/Hkdf.md#hkdfsha384_derive_array)

```rust
use dotrs::prelude::{CryptoResult, Zeroizing};
use dotrs::System::Security::Cryptography::HkdfSha384;

fn example() -> CryptoResult<Zeroizing<[u8; 48]>> {
    HkdfSha384::derive_array::<48>(Some(b"salt-384"), b"ikm-384", b"info-384")
}
```

## hkdfsha512_extract

[仕様を見る](../../docs/System.Security.Cryptography/Hkdf.md#hkdfsha512_extract)

```rust
use dotrs::prelude::Zeroizing;
use dotrs::System::Security::Cryptography::HkdfSha512;

fn example() -> Zeroizing<[u8; HkdfSha512::PRK_SIZE]> {
    HkdfSha512::extract(Some(b"salt-512"), b"ikm-512")
}
```

## hkdfsha512_expand

[仕様を見る](../../docs/System.Security.Cryptography/Hkdf.md#hkdfsha512_expand)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::HkdfSha512;

fn example() -> CryptoResult<[u8; 96]> {
    let prk = HkdfSha512::extract(None, b"ikm-512");
    let mut okm = [0u8; 96];
    HkdfSha512::expand(prk.as_ref(), b"export-key", &mut okm)?;
    Ok(okm)
}
```

## hkdfsha512_derive_key

[仕様を見る](../../docs/System.Security.Cryptography/Hkdf.md#hkdfsha512_derive_key)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::HkdfSha512;

fn example() -> CryptoResult<[u8; 64]> {
    let mut okm = [0u8; 64];
    HkdfSha512::derive_key(Some(b"salt-512"), b"ikm-512", b"info-512", &mut okm)?;
    Ok(okm)
}
```

## hkdfsha512_derive_array

[仕様を見る](../../docs/System.Security.Cryptography/Hkdf.md#hkdfsha512_derive_array)

```rust
use dotrs::prelude::{CryptoResult, Zeroizing};
use dotrs::System::Security::Cryptography::HkdfSha512;

fn example() -> CryptoResult<Zeroizing<[u8; 64]>> {
    HkdfSha512::derive_array::<64>(None, b"ikm-512", b"info-512")
}
```
