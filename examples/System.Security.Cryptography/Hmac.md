[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > Hmac ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/Hmac.md)

# HmacSha256 / HmacSha384 / HmacSha512 / HmacSha1 コード例

## hmacsha256_new

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha256_new)

```rust
use dotrs::prelude::{HmacSha256, format};

fn example() {
    let mut mac = HmacSha256::new(b"my-secret-signing-key");
    let _dbg = format!("{mac:?}"); // "HmacSha256([REDACTED])"
    mac.update(b"payload");
    let _tag: [u8; HmacSha256::TAG_SIZE] = mac.finalize();
}
```

## hmacsha256_update

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha256_update)

```rust
use dotrs::prelude::HmacSha256;

fn example() -> [u8; 32] {
    let mut mac = HmacSha256::new(b"streaming-key");
    mac.update(b"header:");
    mac.update(b"body:");
    mac.update(b"footer");
    mac.finalize()
}
```

## hmacsha256_finalize

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha256_finalize)

```rust
use dotrs::prelude::HmacSha256;

fn example() -> [u8; 32] {
    let mut mac = HmacSha256::new(b"Jefe");
    mac.update(b"what do ya want for nothing?");
    mac.finalize()
}
```

## hmacsha256_finalize_reset

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha256_finalize_reset)

```rust
use dotrs::prelude::HmacSha256;

fn example() -> ([u8; 32], [u8; 32]) {
    let mut mac = HmacSha256::new(b"shared-key");
    mac.update(b"message-1");
    let tag1 = mac.finalize_reset();

    mac.update(b"message-2");
    let tag2 = mac.finalize_reset();
    (tag1, tag2)
}
```

## hmacsha256_reset

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha256_reset)

```rust
use dotrs::prelude::HmacSha256;

fn example() -> [u8; 32] {
    let mut mac = HmacSha256::new(b"shared-key");
    mac.update(b"aborted-draft");
    mac.reset();
    mac.update(b"valid-message");
    mac.finalize()
}
```

## hmacsha256_verify

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha256_verify)

```rust
use dotrs::prelude::{CryptoResult, HmacSha256};

fn example() -> CryptoResult<()> {
    let expected = HmacSha256::mac(b"api-secret", b"part1|part2");
    let mut verifier = HmacSha256::new(b"api-secret");
    verifier.update(b"part1|");
    verifier.update(b"part2");
    verifier.verify(&expected)
}
```

## hmacsha256_mac

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha256_mac)

```rust
use dotrs::prelude::HmacSha256;

fn example() -> [u8; 32] {
    HmacSha256::mac(b"Jefe", b"what do ya want for nothing?")
}
```

## hmacsha256_verify_tag

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha256_verify_tag)

```rust
use dotrs::prelude::{CryptoErrorKind, CryptoResult, HmacSha256};

fn example() -> CryptoResult<bool> {
    let key = b"webhook-secret";
    let body = b"{\"event\":\"paid\"}";
    let tag = HmacSha256::mac(key, body);

    HmacSha256::verify_tag(key, body, &tag)?;

    let bad = match HmacSha256::verify_tag(key, body, &[0u8; 31]) {
        Err(err) => err.kind() == CryptoErrorKind::AuthenticationFailed,
        Ok(()) => false,
    };
    Ok(bad)
}
```

## hmacsha384_new

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha384_new)

```rust
use dotrs::System::Security::Cryptography::HmacSha384;

fn example() -> [u8; HmacSha384::TAG_SIZE] {
    let mut mac = HmacSha384::new(b"sha384-secret-key");
    mac.update(b"data");
    mac.finalize()
}
```

## hmacsha384_update

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha384_update)

```rust
use dotrs::System::Security::Cryptography::HmacSha384;

fn example() -> [u8; 48] {
    let mut mac = HmacSha384::new(b"key-384");
    mac.update(b"chunk-a");
    mac.update(b"chunk-b");
    mac.finalize()
}
```

## hmacsha384_finalize

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha384_finalize)

```rust
use dotrs::System::Security::Cryptography::HmacSha384;

fn example() -> [u8; 48] {
    let mut mac = HmacSha384::new(b"key-384");
    mac.update(b"Hi There");
    mac.finalize()
}
```

## hmacsha384_finalize_reset

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha384_finalize_reset)

```rust
use dotrs::System::Security::Cryptography::HmacSha384;

fn example() -> ([u8; 48], [u8; 48]) {
    let mut mac = HmacSha384::new(b"key-384");
    mac.update(b"record-1");
    let t1 = mac.finalize_reset();
    mac.update(b"record-2");
    let t2 = mac.finalize_reset();
    (t1, t2)
}
```

## hmacsha384_reset

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha384_reset)

```rust
use dotrs::System::Security::Cryptography::HmacSha384;

fn example() -> [u8; 48] {
    let mut mac = HmacSha384::new(b"key-384");
    mac.update(b"stale-bytes");
    mac.reset();
    mac.update(b"clean-bytes");
    mac.finalize()
}
```

## hmacsha384_verify

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha384_verify)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::HmacSha384;

fn example() -> CryptoResult<()> {
    let tag = HmacSha384::mac(b"key-384", b"authenticated-msg");
    let mut mac = HmacSha384::new(b"key-384");
    mac.update(b"authenticated-msg");
    mac.verify(&tag)
}
```

## hmacsha384_mac

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha384_mac)

```rust
use dotrs::System::Security::Cryptography::HmacSha384;

fn example() -> [u8; 48] {
    HmacSha384::mac(b"key-384", b"authenticated-msg")
}
```

## hmacsha384_verify_tag

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha384_verify_tag)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::HmacSha384;

fn example() -> CryptoResult<()> {
    let tag = HmacSha384::mac(b"key-384", b"authenticated-msg");
    HmacSha384::verify_tag(b"key-384", b"authenticated-msg", &tag)
}
```

## hmacsha512_new

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha512_new)

```rust
use dotrs::prelude::HmacSha512;

fn example() -> [u8; HmacSha512::TAG_SIZE] {
    let mut mac = HmacSha512::new(b"sha512-secret-key");
    mac.update(b"data");
    mac.finalize()
}
```

## hmacsha512_update

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha512_update)

```rust
use dotrs::prelude::HmacSha512;

fn example() -> [u8; 64] {
    let mut mac = HmacSha512::new(b"key-512");
    mac.update(b"first-block");
    mac.update(b"second-block");
    mac.finalize()
}
```

## hmacsha512_finalize

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha512_finalize)

```rust
use dotrs::prelude::HmacSha512;

fn example() -> [u8; 64] {
    let mut mac = HmacSha512::new(b"key-512");
    mac.update(b"payload");
    mac.finalize()
}
```

## hmacsha512_finalize_reset

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha512_finalize_reset)

```rust
use dotrs::prelude::HmacSha512;

fn example() -> ([u8; 64], [u8; 64]) {
    let mut mac = HmacSha512::new(b"key-512");
    mac.update(b"frame-0");
    let t0 = mac.finalize_reset();
    mac.update(b"frame-1");
    let t1 = mac.finalize_reset();
    (t0, t1)
}
```

## hmacsha512_reset

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha512_reset)

```rust
use dotrs::prelude::HmacSha512;

fn example() -> [u8; 64] {
    let mut mac = HmacSha512::new(b"key-512");
    mac.update(b"discarded");
    mac.reset();
    mac.update(b"accepted");
    mac.finalize()
}
```

## hmacsha512_verify

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha512_verify)

```rust
use dotrs::prelude::{CryptoResult, HmacSha512};

fn example() -> CryptoResult<()> {
    let tag = HmacSha512::mac(b"key-512", b"message");
    let mut mac = HmacSha512::new(b"key-512");
    mac.update(b"message");
    mac.verify(&tag)
}
```

## hmacsha512_mac

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha512_mac)

```rust
use dotrs::prelude::HmacSha512;

fn example() -> [u8; 64] {
    HmacSha512::mac(b"key-512", b"message")
}
```

## hmacsha512_verify_tag

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha512_verify_tag)

```rust
use dotrs::prelude::{CryptoResult, HmacSha512};

fn example() -> CryptoResult<()> {
    let tag = HmacSha512::mac(b"key-512", b"message");
    HmacSha512::verify_tag(b"key-512", b"message", &tag)
}
```

## hmacsha1_new

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha1_new)

```rust
use dotrs::System::Security::Cryptography::HmacSha1;

// レガシープロトコル（TOTP/HOTP 等）互換用途限定
fn example() -> [u8; HmacSha1::TAG_SIZE] {
    let mut mac = HmacSha1::new(b"legacy-totp-secret");
    mac.update(&[0, 0, 0, 0, 0, 0, 0, 1]);
    mac.finalize()
}
```

## hmacsha1_update

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha1_update)

```rust
use dotrs::System::Security::Cryptography::HmacSha1;

fn example() -> [u8; 20] {
    let mut mac = HmacSha1::new(b"legacy-key");
    mac.update(b"part1");
    mac.update(b"part2");
    mac.finalize()
}
```

## hmacsha1_finalize

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha1_finalize)

```rust
use dotrs::System::Security::Cryptography::HmacSha1;

fn example() -> [u8; 20] {
    let mut mac = HmacSha1::new(b"Jefe");
    mac.update(b"what do ya want for nothing?");
    mac.finalize()
}
```

## hmacsha1_finalize_reset

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha1_finalize_reset)

```rust
use dotrs::System::Security::Cryptography::HmacSha1;

fn example() -> ([u8; 20], [u8; 20]) {
    let mut mac = HmacSha1::new(b"legacy-key");
    mac.update(b"msg-a");
    let a = mac.finalize_reset();
    mac.update(b"msg-b");
    let b = mac.finalize_reset();
    (a, b)
}
```

## hmacsha1_reset

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha1_reset)

```rust
use dotrs::System::Security::Cryptography::HmacSha1;

fn example() -> [u8; 20] {
    let mut mac = HmacSha1::new(b"legacy-key");
    mac.update(b"wrong");
    mac.reset();
    mac.update(b"right");
    mac.finalize()
}
```

## hmacsha1_verify

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha1_verify)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::HmacSha1;

fn example() -> CryptoResult<()> {
    let tag = HmacSha1::mac(b"legacy-key", b"legacy-msg");
    let mut mac = HmacSha1::new(b"legacy-key");
    mac.update(b"legacy-msg");
    mac.verify(&tag)
}
```

## hmacsha1_mac

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha1_mac)

```rust
use dotrs::System::Security::Cryptography::HmacSha1;

fn example() -> [u8; 20] {
    HmacSha1::mac(b"legacy-key", b"legacy-msg")
}
```

## hmacsha1_verify_tag

[仕様を見る](../../docs/System.Security.Cryptography/Hmac.md#hmacsha1_verify_tag)

```rust
use dotrs::prelude::CryptoResult;
use dotrs::System::Security::Cryptography::HmacSha1;

fn example() -> CryptoResult<()> {
    let tag = HmacSha1::mac(b"legacy-key", b"legacy-msg");
    HmacSha1::verify_tag(b"legacy-key", b"legacy-msg", &tag)
}
```
