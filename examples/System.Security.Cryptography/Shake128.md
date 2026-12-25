[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > Shake128 ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/Shake128.md)

# Shake128 コード例

`Shake128` の全 11 公開メソッドと定数に対するコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

## new
[仕様を見る](../../docs/System.Security.Cryptography/Shake128.md#new)

```rust
use dotrs::System::Security::Cryptography::Shake128;

fn new_shake128_example() -> bool {
    const XOF: Shake128 = Shake128::new();
    !XOF.is_squeezing() && Shake128::RATE == 168 && Shake128::BLOCK_SIZE == 168
}
```

## is_squeezing
[仕様を見る](../../docs/System.Security.Cryptography/Shake128.md#is_squeezing)

```rust
use dotrs::System::Security::Cryptography::Shake128;

fn phase_check_example() -> (bool, bool) {
    let mut xof = Shake128::new();
    let before = xof.is_squeezing();
    let mut out = [0u8; 16];
    xof.squeeze(&mut out);
    let after = xof.is_squeezing();
    (before, after)
}
```

## update
[仕様を見る](../../docs/System.Security.Cryptography/Shake128.md#update)

```rust
use dotrs::System::Security::Cryptography::Shake128;

fn streaming_absorb_example() -> [u8; 32] {
    let mut xof = Shake128::new();
    xof.update(b"seed-part-1");
    xof.update(b"seed-part-2");
    let mut out = [0u8; 32];
    xof.squeeze(&mut out);
    out
}
```

## try_update
[仕様を見る](../../docs/System.Security.Cryptography/Shake128.md#try_update)

```rust
use dotrs::System::Security::Cryptography::{CryptoErrorKind, CryptoResult, Shake128};

fn try_update_example() -> CryptoResult<bool> {
    let mut xof = Shake128::new();
    xof.try_update(b"valid-input")?;
    let mut out = [0u8; 16];
    xof.squeeze(&mut out);

    // squeeze 開始後の try_update は InvalidParameter を返す
    let rejected = match xof.try_update(b"too-late") {
        Err(err) => err.kind() == CryptoErrorKind::InvalidParameter,
        Ok(()) => false,
    };
    Ok(rejected)
}
```

## squeeze
[仕様を見る](../../docs/System.Security.Cryptography/Shake128.md#squeeze)

```rust
use dotrs::System::Security::Cryptography::Shake128;

fn split_squeeze_example() -> ([u8; 16], [u8; 24]) {
    let mut xof = Shake128::new();
    xof.update(b"abc");
    let mut first = [0u8; 16];
    let mut second = [0u8; 24];
    xof.squeeze(&mut first);
    xof.squeeze(&mut second);
    (first, second)
}
```

## squeeze_to_vec
[仕様を見る](../../docs/System.Security.Cryptography/Shake128.md#squeeze_to_vec)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::Shake128;

fn squeeze_to_vec_example() -> (Vec<u8>, Vec<u8>) {
    let mut xof = Shake128::default();
    xof.update(b"stream-seed");
    let head = xof.squeeze_to_vec(12);
    let tail = xof.squeeze_to_vec(20);
    (head, tail)
}
```

## finalize_boxed
[仕様を見る](../../docs/System.Security.Cryptography/Shake128.md#finalize_boxed)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::Shake128;

fn finalize_boxed_example() -> Vec<u8> {
    let mut xof = Shake128::new();
    xof.update(b"abc");
    xof.finalize_boxed(64)
}
```

## reset
[仕様を見る](../../docs/System.Security.Cryptography/Shake128.md#reset)

```rust
use dotrs::System::Security::Cryptography::Shake128;

fn reset_shake128_example() -> [u8; 32] {
    let mut xof = Shake128::new();
    xof.update(b"temp");
    let mut scratch = [0u8; 8];
    xof.squeeze(&mut scratch);

    xof.reset();
    xof.update(b"abc");
    let mut out = [0u8; 32];
    xof.squeeze(&mut out);
    out
}
```

## hash
[仕様を見る](../../docs/System.Security.Cryptography/Shake128.md#hash)

```rust
use dotrs::System::Security::Cryptography::Shake128;

fn oneshot_fixed_example() -> [u8; 32] {
    Shake128::hash::<32>(b"abc")
}
```

## hash_into
[仕様を見る](../../docs/System.Security.Cryptography/Shake128.md#hash_into)

```rust
use dotrs::System::Security::Cryptography::Shake128;

fn oneshot_into_example() -> [u8; 48] {
    let mut buf = [0u8; 48];
    Shake128::hash_into(b"abc", &mut buf);
    buf
}
```

## hash_to_vec
[仕様を見る](../../docs/System.Security.Cryptography/Shake128.md#hash_to_vec)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::Shake128;

fn oneshot_vec_example() -> Vec<u8> {
    Shake128::hash_to_vec(b"abc", 200)
}
```
