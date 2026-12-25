[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > Blake2b ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/Blake2b.md)

# Blake2b コード例

`Blake2b` の全 15 公開メソッドに対するコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

## new
[仕様を見る](../../docs/System.Security.Cryptography/Blake2b.md#new)

```rust
use dotrs::System::Security::Cryptography::Blake2b;

fn example() -> bool {
    const H: Blake2b = Blake2b::new();
    H.output_len() == Blake2b::OUTPUT_SIZE && Blake2b::BLOCK_SIZE == 128
}
```

## create_with_output_len
[仕様を見る](../../docs/System.Security.Cryptography/Blake2b.md#create_with_output_len)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{Blake2b, CryptoResult};

fn example() -> CryptoResult<Vec<u8>> {
    let mut hasher = Blake2b::create_with_output_len(20)?;
    hasher.update(b"abc");
    Ok(hasher.finalize())
}
```

## create_keyed
[仕様を見る](../../docs/System.Security.Cryptography/Blake2b.md#create_keyed)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{Blake2b, CryptoResult};

fn example() -> CryptoResult<Vec<u8>> {
    let mut mac = Blake2b::create_keyed(b"blake2b-secret-key", 32)?;
    mac.update(b"message-body");
    Ok(mac.finalize())
}
```

## output_len
[仕様を見る](../../docs/System.Security.Cryptography/Blake2b.md#output_len)

```rust
use dotrs::System::Security::Cryptography::{Blake2b, CryptoResult};

fn example() -> CryptoResult<usize> {
    let hasher = Blake2b::create_with_output_len(48)?;
    Ok(hasher.output_len())
}
```

## update
[仕様を見る](../../docs/System.Security.Cryptography/Blake2b.md#update)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::Blake2b;

fn example() -> Vec<u8> {
    let mut hasher = Blake2b::new();
    hasher.update(b"chunk-1:");
    hasher.update(b"chunk-2");
    hasher.finalize()
}
```

## finalize
[仕様を見る](../../docs/System.Security.Cryptography/Blake2b.md#finalize)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::Blake2b;

fn example() -> Vec<u8> {
    let mut hasher = Blake2b::default();
    hasher.update(b"abc");
    hasher.finalize()
}
```

## finalize_into
[仕様を見る](../../docs/System.Security.Cryptography/Blake2b.md#finalize_into)

```rust
use dotrs::System::Security::Cryptography::{Blake2b, CryptoResult};

fn example() -> CryptoResult<[u8; 32]> {
    let mut hasher = Blake2b::create_with_output_len(32)?;
    hasher.update(b"abc");
    let mut out = [0u8; 32];
    hasher.finalize_into(&mut out)?;
    Ok(out)
}
```

## finalize_reset
[仕様を見る](../../docs/System.Security.Cryptography/Blake2b.md#finalize_reset)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{Blake2b, CryptoResult};

fn example() -> CryptoResult<(Vec<u8>, Vec<u8>)> {
    let mut mac = Blake2b::create_keyed(b"shared-key", 32)?;
    mac.update(b"msg-1");
    let t1 = mac.finalize_reset();
    mac.update(b"msg-2");
    let t2 = mac.finalize_reset();
    Ok((t1, t2))
}
```

## reset
[仕様を見る](../../docs/System.Security.Cryptography/Blake2b.md#reset)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{Blake2b, CryptoResult};

fn example() -> CryptoResult<Vec<u8>> {
    let mut mac = Blake2b::create_keyed(b"shared-key", 32)?;
    mac.update(b"discard");
    mac.reset();
    mac.update(b"accepted");
    Ok(mac.finalize())
}
```

## verify
[仕様を見る](../../docs/System.Security.Cryptography/Blake2b.md#verify)

```rust
use dotrs::System::Security::Cryptography::{Blake2b, CryptoResult};

fn example() -> CryptoResult<()> {
    let tag = Blake2b::mac(b"mac-key", b"payload", 32)?;
    let mut verifier = Blake2b::create_keyed(b"mac-key", 32)?;
    verifier.update(b"payload");
    verifier.verify(&tag)
}
```

## hash
[仕様を見る](../../docs/System.Security.Cryptography/Blake2b.md#hash)

```rust
use dotrs::System::Security::Cryptography::Blake2b;

fn example() -> [u8; 64] {
    Blake2b::hash(b"abc")
}
```

## hash_256
[仕様を見る](../../docs/System.Security.Cryptography/Blake2b.md#hash_256)

```rust
use dotrs::System::Security::Cryptography::Blake2b;

fn example() -> [u8; 32] {
    Blake2b::hash_256(b"abc")
}
```

## hash_with_output_len
[仕様を見る](../../docs/System.Security.Cryptography/Blake2b.md#hash_with_output_len)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{Blake2b, CryptoResult};

fn example() -> CryptoResult<Vec<u8>> {
    Blake2b::hash_with_output_len(b"abc", 40)
}
```

## mac
[仕様を見る](../../docs/System.Security.Cryptography/Blake2b.md#mac)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{Blake2b, CryptoResult};

fn example() -> CryptoResult<Vec<u8>> {
    Blake2b::mac(b"secret-key", b"data", 32)
}
```

## verify_tag
[仕様を見る](../../docs/System.Security.Cryptography/Blake2b.md#verify_tag)

```rust
use dotrs::System::Security::Cryptography::{Blake2b, CryptoResult};

fn example() -> CryptoResult<()> {
    let tag = Blake2b::mac(b"secret-key", b"data", 32)?;
    Blake2b::verify_tag(b"secret-key", b"data", &tag)
}
```
