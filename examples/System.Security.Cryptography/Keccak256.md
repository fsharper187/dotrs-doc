[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > Keccak256 ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/Keccak256.md)

# Keccak256 コード例

`Keccak256` の全 6 公開メソッドと定数に対するコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

## new
[仕様を見る](../../docs/System.Security.Cryptography/Keccak256.md#new)

```rust
use dotrs::System::Security::Cryptography::Keccak256;

fn new_keccak256_example() -> bool {
    const INITIAL: Keccak256 = Keccak256::new();
    let digest = INITIAL.finalize();
    digest.len() == Keccak256::OUTPUT_SIZE && Keccak256::BLOCK_SIZE == 136
}
```

## update
[仕様を見る](../../docs/System.Security.Cryptography/Keccak256.md#update)

```rust
use dotrs::System::Security::Cryptography::Keccak256;

fn streaming_keccak256_example() -> [u8; 32] {
    let mut hasher = Keccak256::new();
    hasher.update(b"transfer(");
    hasher.update(b"address,uint256)");
    hasher.finalize()
}
```

## finalize
[仕様を見る](../../docs/System.Security.Cryptography/Keccak256.md#finalize)

```rust
use dotrs::System::Security::Cryptography::{Keccak256, Sha3_256};

fn differs_from_fips202_sha3() -> bool {
    let mut keccak = Keccak256::new();
    keccak.update(b"abc");
    let k = keccak.finalize();
    let s = Sha3_256::hash(b"abc");
    k != s
}
```

## finalize_reset
[仕様を見る](../../docs/System.Security.Cryptography/Keccak256.md#finalize_reset)

```rust
use dotrs::System::Security::Cryptography::Keccak256;

fn reuse_keccak256_example() -> ([u8; 32], [u8; 32]) {
    let mut hasher = Keccak256::default();
    hasher.update(b"tx-1");
    let d1 = hasher.finalize_reset();

    hasher.update(b"tx-2");
    let d2 = hasher.finalize_reset();
    (d1, d2)
}
```

## reset
[仕様を見る](../../docs/System.Security.Cryptography/Keccak256.md#reset)

```rust
use dotrs::System::Security::Cryptography::Keccak256;

fn reset_keccak256_example() -> [u8; 32] {
    let mut hasher = Keccak256::new();
    hasher.update(b"draft");
    hasher.reset();
    hasher.update(b"abc");
    hasher.finalize()
}
```

## hash
[仕様を見る](../../docs/System.Security.Cryptography/Keccak256.md#hash)

```rust
use dotrs::prelude::Convert;
use dotrs::System::Security::Cryptography::Keccak256;

fn function_selector_hex() -> dotrs::prelude::String {
    let digest = Keccak256::hash(b"transfer(address,uint256)");
    Convert::to_hex_string_lower(&digest)
}
```
