[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > HmacSha3 ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/HmacSha3.md)

# HmacSha3_256 / HmacSha3_384 / HmacSha3_512 コード例

## hmacsha3_256_new
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_new)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_256;

fn example() -> [u8; HmacSha3_256::TAG_SIZE] {
    let mut mac = HmacSha3_256::new(b"sha3-256-secret");
    mac.update(b"payload");
    mac.finalize()
}
```

## hmacsha3_256_update
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_update)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_256;

fn example() -> [u8; 32] {
    let mut mac = HmacSha3_256::new(b"key-256");
    mac.update(b"header:");
    mac.update(b"body");
    mac.finalize()
}
```

## hmacsha3_256_finalize
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_finalize)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_256;

fn example() -> [u8; 32] {
    let mut mac = HmacSha3_256::new(b"Jefe");
    mac.update(b"what do ya want for nothing?");
    mac.finalize()
}
```

## hmacsha3_256_finalize_reset
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_finalize_reset)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_256;

fn example() -> ([u8; 32], [u8; 32]) {
    let mut mac = HmacSha3_256::new(b"shared-key");
    mac.update(b"msg-1");
    let t1 = mac.finalize_reset();
    mac.update(b"msg-2");
    let t2 = mac.finalize_reset();
    (t1, t2)
}
```

## hmacsha3_256_reset
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_reset)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_256;

fn example() -> [u8; 32] {
    let mut mac = HmacSha3_256::new(b"shared-key");
    mac.update(b"draft");
    mac.reset();
    mac.update(b"final");
    mac.finalize()
}
```

## hmacsha3_256_verify
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_verify)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, HmacSha3_256};

fn example() -> CryptoResult<()> {
    let expected = HmacSha3_256::mac(b"key-256", b"part1|part2");
    let mut verifier = HmacSha3_256::new(b"key-256");
    verifier.update(b"part1|");
    verifier.update(b"part2");
    verifier.verify(&expected)
}
```

## hmacsha3_256_mac
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_mac)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_256;

fn example() -> [u8; 32] {
    HmacSha3_256::mac(b"key-256", b"authenticated-message")
}
```

## hmacsha3_256_verify_tag
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_verify_tag)

```rust
use dotrs::System::Security::Cryptography::{CryptoErrorKind, CryptoResult, HmacSha3_256};

fn example() -> CryptoResult<bool> {
    let tag = HmacSha3_256::mac(b"key-256", b"data");
    HmacSha3_256::verify_tag(b"key-256", b"data", &tag)?;
    let rejected = match HmacSha3_256::verify_tag(b"key-256", b"data", &[0u8; 32]) {
        Err(e) => e.kind() == CryptoErrorKind::AuthenticationFailed,
        Ok(()) => false,
    };
    Ok(rejected)
}
```

## hmacsha3_384_new
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_new)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_384;

fn example() -> [u8; HmacSha3_384::TAG_SIZE] {
    let mut mac = HmacSha3_384::new(b"sha3-384-secret");
    mac.update(b"payload");
    mac.finalize()
}
```

## hmacsha3_384_update
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_update)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_384;

fn example() -> [u8; 48] {
    let mut mac = HmacSha3_384::new(b"key-384");
    mac.update(b"part-a");
    mac.update(b"part-b");
    mac.finalize()
}
```

## hmacsha3_384_finalize
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_finalize)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_384;

fn example() -> [u8; 48] {
    let mut mac = HmacSha3_384::new(b"key-384");
    mac.update(b"message");
    mac.finalize()
}
```

## hmacsha3_384_finalize_reset
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_finalize_reset)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_384;

fn example() -> ([u8; 48], [u8; 48]) {
    let mut mac = HmacSha3_384::new(b"key-384");
    mac.update(b"rec-1");
    let t1 = mac.finalize_reset();
    mac.update(b"rec-2");
    let t2 = mac.finalize_reset();
    (t1, t2)
}
```

## hmacsha3_384_reset
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_reset)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_384;

fn example() -> [u8; 48] {
    let mut mac = HmacSha3_384::new(b"key-384");
    mac.update(b"stale");
    mac.reset();
    mac.update(b"fresh");
    mac.finalize()
}
```

## hmacsha3_384_verify
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_verify)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, HmacSha3_384};

fn example() -> CryptoResult<()> {
    let tag = HmacSha3_384::mac(b"key-384", b"data");
    let mut mac = HmacSha3_384::new(b"key-384");
    mac.update(b"data");
    mac.verify(&tag)
}
```

## hmacsha3_384_mac
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_mac)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_384;

fn example() -> [u8; 48] {
    HmacSha3_384::mac(b"key-384", b"data")
}
```

## hmacsha3_384_verify_tag
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_verify_tag)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, HmacSha3_384};

fn example() -> CryptoResult<()> {
    let tag = HmacSha3_384::mac(b"key-384", b"data");
    HmacSha3_384::verify_tag(b"key-384", b"data", &tag)
}
```

## hmacsha3_512_new
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_new)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_512;

fn example() -> [u8; HmacSha3_512::TAG_SIZE] {
    let mut mac = HmacSha3_512::new(b"sha3-512-secret");
    mac.update(b"payload");
    mac.finalize()
}
```

## hmacsha3_512_update
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_update)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_512;

fn example() -> [u8; 64] {
    let mut mac = HmacSha3_512::new(b"key-512");
    mac.update(b"frame-1");
    mac.update(b"frame-2");
    mac.finalize()
}
```

## hmacsha3_512_finalize
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_finalize)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_512;

fn example() -> [u8; 64] {
    let mut mac = HmacSha3_512::new(b"key-512");
    mac.update(b"message");
    mac.finalize()
}
```

## hmacsha3_512_finalize_reset
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_finalize_reset)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_512;

fn example() -> ([u8; 64], [u8; 64]) {
    let mut mac = HmacSha3_512::new(b"key-512");
    mac.update(b"m1");
    let t1 = mac.finalize_reset();
    mac.update(b"m2");
    let t2 = mac.finalize_reset();
    (t1, t2)
}
```

## hmacsha3_512_reset
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_reset)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_512;

fn example() -> [u8; 64] {
    let mut mac = HmacSha3_512::new(b"key-512");
    mac.update(b"discarded");
    mac.reset();
    mac.update(b"accepted");
    mac.finalize()
}
```

## hmacsha3_512_verify
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_verify)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, HmacSha3_512};

fn example() -> CryptoResult<()> {
    let tag = HmacSha3_512::mac(b"key-512", b"data");
    let mut mac = HmacSha3_512::new(b"key-512");
    mac.update(b"data");
    mac.verify(&tag)
}
```

## hmacsha3_512_mac
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_mac)

```rust
use dotrs::System::Security::Cryptography::HmacSha3_512;

fn example() -> [u8; 64] {
    HmacSha3_512::mac(b"key-512", b"data")
}
```

## hmacsha3_512_verify_tag
[仕様を見る](../../docs/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_verify_tag)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, HmacSha3_512};

fn example() -> CryptoResult<()> {
    let tag = HmacSha3_512::mac(b"key-512", b"data");
    HmacSha3_512::verify_tag(b"key-512", b"data", &tag)
}
```
