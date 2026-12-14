[サンプル集トップ](../index.md) > [System.IO.Hashing](./index.md) > XxHash64 ｜ [仕様リファレンスへ戻る](../../docs/System.IO.Hashing/XxHash64.md)

# XxHash64 コード例

## new

[仕様を見る](../../docs/System.IO.Hashing/XxHash64.md#new)

```rust
use dotrs::System::IO::Hashing::XxHash64;

fn run() {
    let mut hasher = XxHash64::new();
    hasher.update(b"abc");
    let _digest = hasher.finalize(); // 0x44BC_2CF5_AD77_0999
}
```

## with_seed

[仕様を見る](../../docs/System.IO.Hashing/XxHash64.md#with_seed)

```rust
use dotrs::System::IO::Hashing::XxHash64;

fn seeded_hash() -> u64 {
    let mut hasher = XxHash64::with_seed(0x9E37_79B1);
    hasher.update(b"");
    hasher.finalize() // 0xAC75_FDA2_929B_17EF
}
```

## update

[仕様を見る](../../docs/System.IO.Hashing/XxHash64.md#update)

```rust
use dotrs::System::IO::Hashing::XxHash64;

fn streaming_hash(data: &[u8]) -> u64 {
    let mut hasher = XxHash64::new();
    for chunk in data.chunks(7) {
        hasher.update(chunk);
    }
    hasher.finalize()
}
```

## reset

[仕様を見る](../../docs/System.IO.Hashing/XxHash64.md#reset)

```rust
use dotrs::System::IO::Hashing::XxHash64;

fn reuse_with_same_seed() -> (u64, u64) {
    let mut hasher = XxHash64::with_seed(0xCAFE_BABE);
    hasher.update(b"first-message");
    let h1 = hasher.current_hash_u64();

    // シード 0xCAFE_BABE を維持したままリセット
    hasher.reset();
    hasher.update(b"second-message");
    let h2 = hasher.finalize();
    (h1, h2)
}
```

## reset_with_seed

[仕様を見る](../../docs/System.IO.Hashing/XxHash64.md#reset_with_seed)

```rust
use dotrs::System::IO::Hashing::XxHash64;

fn switch_seed() -> u64 {
    let mut hasher = XxHash64::with_seed(42);
    hasher.update(b"old");

    hasher.reset_with_seed(0);
    hasher.update(b"abc");
    hasher.finalize() // 0x44BC_2CF5_AD77_0999
}
```

## current_hash_u64

[仕様を見る](../../docs/System.IO.Hashing/XxHash64.md#current_hash_u64)

```rust
use dotrs::System::IO::Hashing::XxHash64;

fn inspect_intermediate() -> (u64, u64) {
    let mut hasher = XxHash64::new();
    hasher.update(b"hello ");
    let mid = hasher.current_hash_u64();

    hasher.update(b"world");
    let full = hasher.finalize(); // 0x45AB_6734_B21E_6968
    (mid, full)
}
```

## finalize

[仕様を見る](../../docs/System.IO.Hashing/XxHash64.md#finalize)

```rust
use dotrs::System::IO::Hashing::XxHash64;

fn compute_u64() -> u64 {
    let mut hasher = XxHash64::default();
    hasher.update(b"The quick brown fox jumps over the lazy dog");
    hasher.finalize() // 0x0B24_2D36_1FDA_71BC
}
```

## finalize_le_bytes

[仕様を見る](../../docs/System.IO.Hashing/XxHash64.md#finalize_le_bytes)

```rust
use dotrs::System::IO::Hashing::XxHash64;

fn compute_le() -> [u8; 8] {
    let mut hasher = XxHash64::new();
    hasher.update(b"abc");
    hasher.finalize_le_bytes()
}
```

## finalize_be_bytes

[仕様を見る](../../docs/System.IO.Hashing/XxHash64.md#finalize_be_bytes)

```rust
use dotrs::System::IO::Hashing::XxHash64;

fn compute_be() -> [u8; 8] {
    let mut hasher = XxHash64::new();
    hasher.update(b"abc");
    hasher.finalize_be_bytes()
}
```

## hash_to_u64

[仕様を見る](../../docs/System.IO.Hashing/XxHash64.md#hash_to_u64)

```rust
use dotrs::System::IO::Hashing::XxHash64;

fn quick_hash() -> u64 {
    XxHash64::hash_to_u64(b"hello world") // 0x45AB_6734_B21E_6968
}
```

## hash_with_seed_to_u64

[仕様を見る](../../docs/System.IO.Hashing/XxHash64.md#hash_with_seed_to_u64)

```rust
use dotrs::System::IO::Hashing::XxHash64;

fn quick_seeded_hash() -> u64 {
    XxHash64::hash_with_seed_to_u64(b"", 0x9E37_79B1) // 0xAC75_FDA2_929B_17EF
}
```
