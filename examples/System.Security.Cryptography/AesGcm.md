[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > AesGcm ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/AesGcm.md)

# Aes128Gcm / Aes256Gcm コード例

## aes128gcm_new

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes128gcm_new)

```rust
use dotrs::prelude::{Aes128Gcm, CryptoResult, format};

fn example() -> CryptoResult<()> {
    let key = [0x11u8; Aes128Gcm::KEY_SIZE];
    let nonce = [0x22u8; Aes128Gcm::NONCE_SIZE];
    let cipher = Aes128Gcm::new(&key);
    let _dbg = format!("{cipher:?}"); // "Aes128Gcm([REDACTED])"

    let sealed = cipher.encrypt(&nonce, b"header", b"hello aes-128-gcm")?;
    let _plain = cipher.decrypt(&nonce, b"header", &sealed)?;
    Ok(())
}
```

## aes128gcm_from_key_slice

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes128gcm_from_key_slice)

```rust
use dotrs::prelude::{Aes128Gcm, CryptoErrorKind, CryptoResult, HkdfSha256};

fn example() -> CryptoResult<Aes128Gcm> {
    let key = HkdfSha256::derive_array::<16>(None, b"shared-secret", b"aes128-key")?;
    let cipher = Aes128Gcm::from_key_slice(key.as_ref())?;

    let _bad = matches!(
        Aes128Gcm::from_key_slice(&[0u8; 15]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidKeyLength)
    );
    Ok(cipher)
}
```

## aes128gcm_create_random

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes128gcm_create_random)

```rust
use dotrs::prelude::{Aes128Gcm, CryptoResult, Vec};

fn example() -> CryptoResult<Vec<u8>> {
    let cipher = Aes128Gcm::create_random()?;
    let nonce = Aes128Gcm::generate_nonce()?;
    cipher.encrypt(&nonce, b"aad", b"ephemeral-payload")
}
```

## aes128gcm_generate_key

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes128gcm_generate_key)

```rust
use dotrs::prelude::{Aes128Gcm, CryptoResult, Zeroizing};

fn example() -> CryptoResult<Zeroizing<[u8; 16]>> {
    let key = Aes128Gcm::generate_key()?;
    let _cipher = Aes128Gcm::new(&key);
    Ok(key)
}
```

## aes128gcm_generate_nonce

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes128gcm_generate_nonce)

```rust
use dotrs::prelude::{Aes128Gcm, CryptoResult};

fn example() -> CryptoResult<[u8; 12]> {
    Aes128Gcm::generate_nonce()
}
```

## aes128gcm_encrypt_in_place_detached

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes128gcm_encrypt_in_place_detached)

```rust
use dotrs::prelude::{Aes128Gcm, CryptoResult};

fn example() -> CryptoResult<([u8; 11], [u8; 16])> {
    let cipher = Aes128Gcm::create_random()?;
    let nonce = Aes128Gcm::generate_nonce()?;
    let mut buffer = *b"hello-world";
    let tag = cipher.encrypt_in_place_detached(&nonce, b"v1", &mut buffer)?;
    Ok((buffer, tag))
}
```

## aes128gcm_decrypt_in_place_detached

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes128gcm_decrypt_in_place_detached)

```rust
use dotrs::prelude::{Aes128Gcm, CryptoErrorKind, CryptoResult};

fn example() -> CryptoResult<()> {
    let cipher = Aes128Gcm::create_random()?;
    let nonce = Aes128Gcm::generate_nonce()?;
    let mut buffer = *b"secret-message";
    let tag = cipher.encrypt_in_place_detached(&nonce, b"aad", &mut buffer)?;

    // 正常復号
    cipher.decrypt_in_place_detached(&nonce, b"aad", &mut buffer, &tag)?;

    // タグ改ざん時はバッファ全体が 0x00 にゼロ消去される
    let mut tampered_tag = tag;
    if let Some(first) = tampered_tag.first_mut() {
        *first ^= 0x01;
    }
    let _err_is_auth = matches!(
        cipher
            .decrypt_in_place_detached(&nonce, b"aad", &mut buffer, &tampered_tag)
            .err()
            .map(|e| e.kind()),
        Some(CryptoErrorKind::AuthenticationFailed)
    );
    let _all_zero = buffer.iter().all(|&b| b == 0);
    Ok(())
}
```

## aes128gcm_encrypt

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes128gcm_encrypt)

```rust
use dotrs::prelude::{Aes128Gcm, CryptoResult, Vec};

fn example() -> CryptoResult<Vec<u8>> {
    let cipher = Aes128Gcm::new(&[0x33u8; 16]);
    let nonce = Aes128Gcm::generate_nonce()?;
    cipher.encrypt(&nonce, b"metadata", b"confidential payload")
}
```

## aes128gcm_decrypt

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes128gcm_decrypt)

```rust
use dotrs::prelude::{Aes128Gcm, CryptoErrorKind, CryptoResult, Vec};

fn example() -> CryptoResult<Vec<u8>> {
    let cipher = Aes128Gcm::new(&[0x33u8; 16]);
    let nonce = Aes128Gcm::generate_nonce()?;
    let sealed = cipher.encrypt(&nonce, b"metadata", b"confidential payload")?;

    // 16 バイト未満の入力は InvalidTagLength
    let _short_err = matches!(
        cipher.decrypt(&nonce, b"metadata", &[0u8; 15]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidTagLength)
    );

    cipher.decrypt(&nonce, b"metadata", &sealed)
}
```

## aes256gcm_new

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes256gcm_new)

```rust
use dotrs::prelude::{Aes256Gcm, CryptoResult, format};

fn example() -> CryptoResult<()> {
    let key = [0x44u8; Aes256Gcm::KEY_SIZE];
    let nonce = [0x55u8; Aes256Gcm::NONCE_SIZE];
    let cipher = Aes256Gcm::new(&key);
    let _dbg = format!("{cipher:?}"); // "Aes256Gcm([REDACTED])"

    let sealed = cipher.encrypt(&nonce, b"aad", b"aes-256-gcm data")?;
    let _plain = cipher.decrypt(&nonce, b"aad", &sealed)?;
    Ok(())
}
```

## aes256gcm_from_key_slice

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes256gcm_from_key_slice)

```rust
use dotrs::prelude::{Aes256Gcm, CryptoErrorKind, CryptoResult, HkdfSha256};

fn example() -> CryptoResult<Aes256Gcm> {
    let key = HkdfSha256::derive_array::<32>(None, b"ikm", b"aes256-key")?;
    let cipher = Aes256Gcm::from_key_slice(key.as_ref())?;

    let _bad = matches!(
        Aes256Gcm::from_key_slice(&[0u8; 16]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidKeyLength)
    );
    Ok(cipher)
}
```

## aes256gcm_create_random

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes256gcm_create_random)

```rust
use dotrs::prelude::{Aes256Gcm, CryptoResult, Vec};

fn example() -> CryptoResult<Vec<u8>> {
    let cipher = Aes256Gcm::create_random()?;
    let nonce = Aes256Gcm::generate_nonce()?;
    cipher.encrypt(&nonce, &[], b"session-token")
}
```

## aes256gcm_generate_key

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes256gcm_generate_key)

```rust
use dotrs::prelude::{Aes256Gcm, CryptoResult, Zeroizing};

fn example() -> CryptoResult<Zeroizing<[u8; 32]>> {
    Aes256Gcm::generate_key()
}
```

## aes256gcm_generate_nonce

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes256gcm_generate_nonce)

```rust
use dotrs::prelude::{Aes256Gcm, CryptoResult};

fn example() -> CryptoResult<[u8; 12]> {
    Aes256Gcm::generate_nonce()
}
```

## aes256gcm_encrypt_in_place_detached

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes256gcm_encrypt_in_place_detached)

```rust
use dotrs::prelude::{Aes256Gcm, CryptoResult};

fn example() -> CryptoResult<([u8; 12], [u8; 16])> {
    let cipher = Aes256Gcm::create_random()?;
    let nonce = Aes256Gcm::generate_nonce()?;
    let mut buf = *b"in-place-msg";
    let tag = cipher.encrypt_in_place_detached(&nonce, b"aad", &mut buf)?;
    Ok((buf, tag))
}
```

## aes256gcm_decrypt_in_place_detached

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes256gcm_decrypt_in_place_detached)

```rust
use dotrs::prelude::{Aes256Gcm, CryptoResult};

fn example() -> CryptoResult<[u8; 12]> {
    let cipher = Aes256Gcm::create_random()?;
    let nonce = Aes256Gcm::generate_nonce()?;
    let mut buf = *b"in-place-msg";
    let tag = cipher.encrypt_in_place_detached(&nonce, b"aad", &mut buf)?;
    cipher.decrypt_in_place_detached(&nonce, b"aad", &mut buf, &tag)?;
    Ok(buf)
}
```

## aes256gcm_encrypt

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes256gcm_encrypt)

```rust
use dotrs::prelude::{Aes256Gcm, CryptoResult, Vec};

fn example() -> CryptoResult<Vec<u8>> {
    let cipher = Aes256Gcm::create_random()?;
    let nonce = Aes256Gcm::generate_nonce()?;
    cipher.encrypt(&nonce, b"record-header", b"encrypted-body")
}
```

## aes256gcm_decrypt

[仕様を見る](../../docs/System.Security.Cryptography/AesGcm.md#aes256gcm_decrypt)

```rust
use dotrs::prelude::{Aes256Gcm, CryptoResult, Vec};

fn example() -> CryptoResult<Vec<u8>> {
    let cipher = Aes256Gcm::create_random()?;
    let nonce = Aes256Gcm::generate_nonce()?;
    let sealed = cipher.encrypt(&nonce, b"record-header", b"encrypted-body")?;
    cipher.decrypt(&nonce, b"record-header", &sealed)
}
```
