[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > ChaCha20Poly1305 ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/ChaCha20Poly1305.md)

# ChaCha20Poly1305 コード例

## new

[仕様を見る](../../docs/System.Security.Cryptography/ChaCha20Poly1305.md#new)

```rust
use dotrs::prelude::{ChaCha20Poly1305, CryptoResult, format};

fn example() -> CryptoResult<()> {
    let key = [0x42u8; ChaCha20Poly1305::KEY_SIZE];
    let nonce = [0x24u8; ChaCha20Poly1305::NONCE_SIZE];
    let cipher = ChaCha20Poly1305::new(&key);
    let _dbg = format!("{cipher:?}"); // "ChaCha20Poly1305([REDACTED])"

    let sealed = cipher.encrypt(&nonce, b"aad", b"hello chacha20-poly1305")?;
    let _plain = cipher.decrypt(&nonce, b"aad", &sealed)?;
    Ok(())
}
```

## from_key_slice

[仕様を見る](../../docs/System.Security.Cryptography/ChaCha20Poly1305.md#from_key_slice)

```rust
use dotrs::prelude::{ChaCha20Poly1305, CryptoErrorKind, CryptoResult, HkdfSha256};

fn example() -> CryptoResult<ChaCha20Poly1305> {
    let key = HkdfSha256::derive_array::<32>(Some(b"salt"), b"shared-secret", b"chacha-key")?;
    let cipher = ChaCha20Poly1305::from_key_slice(key.as_ref())?;

    let _bad = matches!(
        ChaCha20Poly1305::from_key_slice(&[0u8; 31]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidKeyLength)
    );
    Ok(cipher)
}
```

## create_random

[仕様を見る](../../docs/System.Security.Cryptography/ChaCha20Poly1305.md#create_random)

```rust
use dotrs::prelude::{ChaCha20Poly1305, CryptoResult, Vec};

fn example() -> CryptoResult<Vec<u8>> {
    let cipher = ChaCha20Poly1305::create_random()?;
    let nonce = ChaCha20Poly1305::generate_nonce()?;
    cipher.encrypt(&nonce, b"frame-aad", b"session-data")
}
```

## generate_key

[仕様を見る](../../docs/System.Security.Cryptography/ChaCha20Poly1305.md#generate_key)

```rust
use dotrs::prelude::{ChaCha20Poly1305, CryptoResult, Zeroizing};

fn example() -> CryptoResult<Zeroizing<[u8; 32]>> {
    let key = ChaCha20Poly1305::generate_key()?;
    let _cipher = ChaCha20Poly1305::new(&key);
    Ok(key)
}
```

## generate_nonce

[仕様を見る](../../docs/System.Security.Cryptography/ChaCha20Poly1305.md#generate_nonce)

```rust
use dotrs::prelude::{ChaCha20Poly1305, CryptoResult};

fn example() -> CryptoResult<[u8; 12]> {
    ChaCha20Poly1305::generate_nonce()
}
```

## encrypt_in_place_detached

[仕様を見る](../../docs/System.Security.Cryptography/ChaCha20Poly1305.md#encrypt_in_place_detached)

```rust
use dotrs::prelude::{ChaCha20Poly1305, CryptoResult};

fn example() -> CryptoResult<([u8; 12], [u8; 16])> {
    let cipher = ChaCha20Poly1305::create_random()?;
    let nonce = ChaCha20Poly1305::generate_nonce()?;
    let mut buffer = *b"packet-bytes";
    let tag = cipher.encrypt_in_place_detached(&nonce, b"hdr", &mut buffer)?;
    Ok((buffer, tag))
}
```

## decrypt_in_place_detached

[仕様を見る](../../docs/System.Security.Cryptography/ChaCha20Poly1305.md#decrypt_in_place_detached)

```rust
use dotrs::prelude::{ChaCha20Poly1305, CryptoErrorKind, CryptoResult};

fn example() -> CryptoResult<()> {
    let cipher = ChaCha20Poly1305::create_random()?;
    let nonce = ChaCha20Poly1305::generate_nonce()?;
    let mut buffer = *b"authenticated-data";
    let tag = cipher.encrypt_in_place_detached(&nonce, b"hdr", &mut buffer)?;

    // 正常復号
    cipher.decrypt_in_place_detached(&nonce, b"hdr", &mut buffer, &tag)?;

    // 暗号文またはタグの改ざん時は AuthenticationFailed を返し、バッファ全体を 0x00 で消去する
    let mut bad_tag = tag;
    if let Some(last) = bad_tag.last_mut() {
        *last ^= 0x80;
    }
    let _failed = matches!(
        cipher
            .decrypt_in_place_detached(&nonce, b"hdr", &mut buffer, &bad_tag)
            .err()
            .map(|e| e.kind()),
        Some(CryptoErrorKind::AuthenticationFailed)
    );
    let _zeroized = buffer.iter().all(|&b| b == 0);
    Ok(())
}
```

## encrypt

[仕様を見る](../../docs/System.Security.Cryptography/ChaCha20Poly1305.md#encrypt)

```rust
use dotrs::prelude::{ChaCha20Poly1305, CryptoResult, Vec};

fn example() -> CryptoResult<Vec<u8>> {
    let cipher = ChaCha20Poly1305::create_random()?;
    let nonce = ChaCha20Poly1305::generate_nonce()?;
    cipher.encrypt(&nonce, b"associated-data", b"plaintext-message")
}
```

## decrypt

[仕様を見る](../../docs/System.Security.Cryptography/ChaCha20Poly1305.md#decrypt)

```rust
use dotrs::prelude::{ChaCha20Poly1305, CryptoErrorKind, CryptoResult, Vec};

fn example() -> CryptoResult<Vec<u8>> {
    let cipher = ChaCha20Poly1305::create_random()?;
    let nonce = ChaCha20Poly1305::generate_nonce()?;
    let sealed = cipher.encrypt(&nonce, b"associated-data", b"plaintext-message")?;

    // 16 バイト未満の入力は InvalidTagLength
    let _short_err = matches!(
        cipher.decrypt(&nonce, b"associated-data", &[]).err().map(|e| e.kind()),
        Some(CryptoErrorKind::InvalidTagLength)
    );

    cipher.decrypt(&nonce, b"associated-data", &sealed)
}
```
