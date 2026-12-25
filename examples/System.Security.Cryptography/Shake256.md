[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > Shake256 ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/Shake256.md)

# Shake256 コード例

`Shake256` の全 11 公開メソッドと定数に対するコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

## new
[仕様を見る](../../docs/System.Security.Cryptography/Shake256.md#new)

```rust
use dotrs::System::Security::Cryptography::Shake256;

fn new_shake256_example() -> bool {
    const XOF: Shake256 = Shake256::new();
    !XOF.is_squeezing() && Shake256::RATE == 136 && Shake256::BLOCK_SIZE == 136
}
```

## is_squeezing
[仕様を見る](../../docs/System.Security.Cryptography/Shake256.md#is_squeezing)

```rust
use dotrs::System::Security::Cryptography::Shake256;

fn phase_check_example() -> (bool, bool) {
    let mut xof = Shake256::new();
    let before = xof.is_squeezing();
    let mut out = [0u8; 32];
    xof.squeeze(&mut out);
    (before, xof.is_squeezing())
}
```

## update
[仕様を見る](../../docs/System.Security.Cryptography/Shake256.md#update)

```rust
use dotrs::System::Security::Cryptography::Shake256;

fn streaming_absorb_example() -> [u8; 64] {
    let mut xof = Shake256::new();
    xof.update(b"context:");
    xof.update(b"message");
    let mut out = [0u8; 64];
    xof.squeeze(&mut out);
    out
}
```

## try_update
[仕様を見る](../../docs/System.Security.Cryptography/Shake256.md#try_update)

```rust
use dotrs::System::Security::Cryptography::{CryptoErrorKind, CryptoResult, Shake256};

fn try_update_example() -> CryptoResult<bool> {
    let mut xof = Shake256::new();
    xof.try_update(b"valid")?;
    let mut out = [0u8; 32];
    xof.squeeze(&mut out);

    let rejected = match xof.try_update(b"after-squeeze") {
        Err(err) => err.kind() == CryptoErrorKind::InvalidParameter,
        Ok(()) => false,
    };
    Ok(rejected)
}
```

## squeeze
[仕様を見る](../../docs/System.Security.Cryptography/Shake256.md#squeeze)

```rust
use dotrs::System::Security::Cryptography::Shake256;

fn split_squeeze_example() -> ([u8; 32], [u8; 32]) {
    let mut xof = Shake256::new();
    xof.update(b"abc");
    let mut a = [0u8; 32];
    let mut b = [0u8; 32];
    xof.squeeze(&mut a);
    xof.squeeze(&mut b);
    (a, b)
}
```

## squeeze_to_vec
[仕様を見る](../../docs/System.Security.Cryptography/Shake256.md#squeeze_to_vec)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::Shake256;

fn squeeze_to_vec_example() -> (Vec<u8>, Vec<u8>) {
    let mut xof = Shake256::default();
    xof.update(b"seed-256");
    let s1 = xof.squeeze_to_vec(32);
    let s2 = xof.squeeze_to_vec(64);
    (s1, s2)
}
```

## finalize_boxed
[仕様を見る](../../docs/System.Security.Cryptography/Shake256.md#finalize_boxed)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::Shake256;

fn finalize_boxed_example() -> Vec<u8> {
    let mut xof = Shake256::new();
    xof.update(b"abc");
    xof.finalize_boxed(128)
}
```

## reset
[仕様を見る](../../docs/System.Security.Cryptography/Shake256.md#reset)

```rust
use dotrs::System::Security::Cryptography::Shake256;

fn reset_shake256_example() -> [u8; 64] {
    let mut xof = Shake256::new();
    xof.update(b"old-input");
    let mut scratch = [0u8; 16];
    xof.squeeze(&mut scratch);

    xof.reset();
    xof.update(b"abc");
    let mut out = [0u8; 64];
    xof.squeeze(&mut out);
    out
}
```

## hash
[仕様を見る](../../docs/System.Security.Cryptography/Shake256.md#hash)

```rust
use dotrs::System::Security::Cryptography::Shake256;

fn oneshot_fixed_example() -> [u8; 64] {
    Shake256::hash::<64>(b"abc")
}
```

## hash_into
[仕様を見る](../../docs/System.Security.Cryptography/Shake256.md#hash_into)

```rust
use dotrs::System::Security::Cryptography::Shake256;

fn oneshot_into_example() -> [u8; 64] {
    let mut buf = [0u8; 64];
    Shake256::hash_into(b"abc", &mut buf);
    buf
}
```

## hash_to_vec
[仕様を見る](../../docs/System.Security.Cryptography/Shake256.md#hash_to_vec)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::Shake256;

fn oneshot_vec_example() -> Vec<u8> {
    Shake256::hash_to_vec(b"abc", 256)
}
```
