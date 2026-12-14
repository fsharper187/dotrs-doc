[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > Ripemd160 ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/Ripemd160.md)

# Ripemd160 コード例

`Ripemd160` の全 6 公開メソッドと定数に対するコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

## new
[仕様を見る](../../docs/System.Security.Cryptography/Ripemd160.md#new)

```rust
use dotrs::System::Security::Cryptography::Ripemd160;

fn new_ripemd160_example() -> bool {
    const INITIAL: Ripemd160 = Ripemd160::new();
    let digest = INITIAL.finalize();
    digest.len() == Ripemd160::OUTPUT_SIZE && Ripemd160::BLOCK_SIZE == 64
}
```

## update
[仕様を見る](../../docs/System.Security.Cryptography/Ripemd160.md#update)

```rust
use dotrs::System::Security::Cryptography::Ripemd160;

fn streaming_update_example() -> [u8; 20] {
    let mut hasher = Ripemd160::new();
    hasher.update(b"message ");
    hasher.update(b"digest");
    hasher.finalize()
}
```

## finalize
[仕様を見る](../../docs/System.Security.Cryptography/Ripemd160.md#finalize)

```rust
use dotrs::System::Security::Cryptography::Ripemd160;

fn finalize_with_clone_branch() -> ([u8; 20], [u8; 20]) {
    let mut base = Ripemd160::new();
    base.update(b"ab");

    let mut branch = base.clone();
    base.update(b"c");
    branch.update(b"d");

    (base.finalize(), branch.finalize())
}
```

## finalize_reset
[仕様を見る](../../docs/System.Security.Cryptography/Ripemd160.md#finalize_reset)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::Ripemd160;

fn reuse_hasher_example() -> (String, String) {
    let mut hasher = Ripemd160::default();

    hasher.update(b"abc");
    let first = Convert::to_hex_string_lower(&hasher.finalize_reset());

    hasher.update(b"");
    let second = Convert::to_hex_string_lower(&hasher.finalize_reset());

    (first, second)
}
```

## reset
[仕様を見る](../../docs/System.Security.Cryptography/Ripemd160.md#reset)

```rust
use dotrs::System::Security::Cryptography::Ripemd160;

fn discard_partial_input() -> [u8; 20] {
    let mut hasher = Ripemd160::new();
    hasher.update(b"discarded-input");

    hasher.reset();
    hasher.update(b"abc");
    hasher.finalize()
}
```

## hash
[仕様を見る](../../docs/System.Security.Cryptography/Ripemd160.md#hash)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::Ripemd160;

// HASH160 = Ripemd160(Sha256(pubkey)) の計算例
fn compute_hash160_hex(pubkey_hex: &str) -> Result<String, ConvertError> {
    let pubkey_bytes = Convert::from_hex(pubkey_hex)?;
    let sha_digest = Sha256::hash(&pubkey_bytes);
    let hash160 = Ripemd160::hash(&sha_digest);
    Ok(Convert::to_hex_string_lower(&hash160))
}
```
