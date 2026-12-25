[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > AesCbc ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/AesCbc.md)

# AesCbc コード例

`AesCbc` の全 19 公開メソッドに対するコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

## new_128
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#new_128)

```rust
use dotrs::System::Security::Cryptography::AesCbc;

fn example() -> usize {
    let cipher = AesCbc::new_128(&[0x11u8; 16]);
    cipher.key_size()
}
```

## new_192
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#new_192)

```rust
use dotrs::System::Security::Cryptography::AesCbc;

fn example() -> usize {
    let cipher = AesCbc::new_192(&[0x22u8; 24]);
    cipher.key_size()
}
```

## new_256
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#new_256)

```rust
use dotrs::System::Security::Cryptography::AesCbc;

fn example() -> usize {
    let cipher = AesCbc::new_256(&[0x33u8; 32]);
    cipher.key_size()
}
```

## from_key_slice
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#from_key_slice)

```rust
use dotrs::System::Security::Cryptography::{AesCbc, CryptoResult};

fn example(key: &[u8]) -> CryptoResult<AesCbc> {
    AesCbc::from_key_slice(key)
}
```

## create
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#create)

```rust
use dotrs::System::Security::Cryptography::{AesCbc, CryptoResult};

fn example() -> CryptoResult<usize> {
    let cipher = AesCbc::create(&[0x44u8; 24])?;
    Ok(cipher.key_size())
}
```

## generate_iv
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#generate_iv)

```rust
use dotrs::System::Security::Cryptography::{AesCbc, CryptoResult};

fn example() -> CryptoResult<[u8; 16]> {
    AesCbc::generate_iv()
}
```

## key_size
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#key_size)

```rust
use dotrs::System::Security::Cryptography::AesCbc;

fn example() -> (usize, usize, usize) {
    (
        AesCbc::new_128(&[0u8; 16]).key_size(),
        AesCbc::new_192(&[0u8; 24]).key_size(),
        AesCbc::new_256(&[0u8; 32]).key_size(),
    )
}
```

## encrypt
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#encrypt)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{AesCbc, CryptoResult};

fn example() -> CryptoResult<(Vec<u8>, Vec<u8>)> {
    let cipher = AesCbc::new_256(&[0x01u8; 32]);
    let iv = AesCbc::generate_iv()?;
    let ct = cipher.encrypt(&iv, b"hello aes-cbc")?;
    let pt = cipher.decrypt(&iv, &ct)?;
    Ok((ct, pt))
}
```

## decrypt
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#decrypt)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{AesCbc, CryptoResult};

fn example(key: &[u8; 16], iv: &[u8; 16], ct: &[u8]) -> CryptoResult<Vec<u8>> {
    let cipher = AesCbc::new_128(key);
    cipher.decrypt(iv, ct)
}
```

## encrypt_pkcs7
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#encrypt_pkcs7)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{AesCbc, CryptoResult};

fn example() -> CryptoResult<Vec<u8>> {
    let cipher = AesCbc::new_128(&[0xAAu8; 16]);
    let iv = AesCbc::generate_iv()?;
    cipher.encrypt_pkcs7(&iv, b"pkcs7-message")
}
```

## decrypt_pkcs7
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#decrypt_pkcs7)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{AesCbc, CryptoErrorKind, CryptoResult};

fn example() -> CryptoResult<(Vec<u8>, bool)> {
    let cipher = AesCbc::new_128(&[0xAAu8; 16]);
    let iv = AesCbc::generate_iv()?;
    let mut ct = cipher.encrypt_pkcs7(&iv, b"secret")?;
    let pt = cipher.decrypt_pkcs7(&iv, &ct)?;

    // 末尾バイトを反転して定数時間パディング検証エラーを確認
    if let Some(last) = ct.last_mut() {
        *last ^= 0xFF;
    }
    let rejected = match cipher.decrypt_pkcs7(&iv, &ct) {
        Err(e) => e.kind() == CryptoErrorKind::InvalidParameter,
        Ok(_) => false,
    };
    Ok((pt, rejected))
}
```

## encrypt_no_padding
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#encrypt_no_padding)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{AesCbc, CryptoResult};

fn example() -> CryptoResult<Vec<u8>> {
    let cipher = AesCbc::new_192(&[0x55u8; 24]);
    let iv = [0u8; 16];
    cipher.encrypt_no_padding(&iv, &[0x42u8; 32])
}
```

## encrypt_no_padding_in_place
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#encrypt_no_padding_in_place)

```rust
use dotrs::System::Security::Cryptography::{AesCbc, CryptoResult};

fn example() -> CryptoResult<[u8; 32]> {
    let cipher = AesCbc::new_256(&[0x10u8; 32]);
    let iv = [0x20u8; 16];
    let mut buf = [0x30u8; 32];
    cipher.encrypt_no_padding_in_place(&iv, &mut buf)?;
    Ok(buf)
}
```

## decrypt_no_padding
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#decrypt_no_padding)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{AesCbc, CryptoResult};

fn example() -> CryptoResult<Vec<u8>> {
    let cipher = AesCbc::new_192(&[0x55u8; 24]);
    let iv = [0u8; 16];
    let ct = cipher.encrypt_no_padding(&iv, &[0x42u8; 32])?;
    cipher.decrypt_no_padding(&iv, &ct)
}
```

## decrypt_no_padding_in_place
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#decrypt_no_padding_in_place)

```rust
use dotrs::System::Security::Cryptography::{AesCbc, CryptoResult};

fn example() -> CryptoResult<[u8; 32]> {
    let cipher = AesCbc::new_256(&[0x10u8; 32]);
    let iv = [0x20u8; 16];
    let mut buf = [0x30u8; 32];
    cipher.encrypt_no_padding_in_place(&iv, &mut buf)?;
    cipher.decrypt_no_padding_in_place(&iv, &mut buf)?;
    Ok(buf)
}
```

## encrypt_cbc_pkcs7
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#encrypt_cbc_pkcs7)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{AesCbc, CryptoResult};

fn example() -> CryptoResult<Vec<u8>> {
    let iv = AesCbc::generate_iv()?;
    AesCbc::encrypt_cbc_pkcs7(&[0x01u8; 32], &iv, b"oneshot-cbc")
}
```

## decrypt_cbc_pkcs7
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#decrypt_cbc_pkcs7)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{AesCbc, CryptoResult};

fn example() -> CryptoResult<Vec<u8>> {
    let iv = AesCbc::generate_iv()?;
    let ct = AesCbc::encrypt_cbc_pkcs7(&[0x01u8; 32], &iv, b"oneshot-cbc")?;
    AesCbc::decrypt_cbc_pkcs7(&[0x01u8; 32], &iv, &ct)
}
```

## encrypt_cbc_no_padding
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#encrypt_cbc_no_padding)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{AesCbc, CryptoResult};

fn example() -> CryptoResult<Vec<u8>> {
    let iv = [0u8; 16];
    AesCbc::encrypt_cbc_no_padding(&[0x01u8; 16], &iv, b"0123456789abcdef")
}
```

## decrypt_cbc_no_padding
[仕様を見る](../../docs/System.Security.Cryptography/AesCbc.md#decrypt_cbc_no_padding)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{AesCbc, CryptoResult};

fn example() -> CryptoResult<Vec<u8>> {
    let iv = [0u8; 16];
    let ct = AesCbc::encrypt_cbc_no_padding(&[0x01u8; 16], &iv, b"0123456789abcdef")?;
    AesCbc::decrypt_cbc_no_padding(&[0x01u8; 16], &iv, &ct)
}
```
