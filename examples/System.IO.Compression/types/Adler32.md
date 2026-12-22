[サンプル集トップ](../../index.md) > [System.IO.Compression](../index.md) > Adler32 ｜ [仕様リファレンスへ戻る](../../../docs/System.IO.Compression/types/Adler32.md)

# Adler32 コード例

`Adler32` の全 7 公開メソッドの `#![no_std]` + `alloc` 対応 Panic-Free コード例です。

## new
[仕様を見る](../../../docs/System.IO.Compression/types/Adler32.md#new)

```rust
use dotrs::System::IO::Compression::Adler32;

fn new_example() -> u32 {
    const INITIAL: Adler32 = Adler32::new();
    let default_hasher = Adler32::default();
    let _same = INITIAL == default_hasher;
    INITIAL.finalize() // 1
}
```

## with_initial
[仕様を見る](../../../docs/System.IO.Compression/types/Adler32.md#with_initial)

```rust
use dotrs::System::IO::Compression::Adler32;

fn with_initial_example() -> u32 {
    let mut part1 = Adler32::new();
    part1.update(b"Wiki");
    let mid = part1.current_hash_u32();

    // 途中値から残りチャンクの計算を再開する
    let mut part2 = Adler32::with_initial(mid);
    part2.update(b"pedia");
    part2.finalize() // 0x11E6_0398
}
```

## update
[仕様を見る](../../../docs/System.IO.Compression/types/Adler32.md#update)

```rust
use dotrs::System::IO::Compression::Adler32;

fn update_example() -> u32 {
    let mut hasher = Adler32::new();
    hasher.update(b"Wiki");
    hasher.update(b"");
    hasher.update(b"pedia");
    hasher.finalize() // 0x11E6_0398
}
```

## reset
[仕様を見る](../../../docs/System.IO.Compression/types/Adler32.md#reset)

```rust
use dotrs::System::IO::Compression::Adler32;

fn reset_example() -> (u32, u32) {
    let mut hasher = Adler32::new();
    hasher.update(b"Wikipedia");
    let first = hasher.current_hash_u32(); // 0x11E6_0398

    hasher.reset();
    let after_reset = hasher.current_hash_u32(); // 1
    (first, after_reset)
}
```

## current_hash_u32
[仕様を見る](../../../docs/System.IO.Compression/types/Adler32.md#current_hash_u32)

```rust
use dotrs::System::IO::Compression::Adler32;

fn current_hash_u32_example() -> (u32, u32) {
    let mut hasher = Adler32::new();
    hasher.update(b"Wiki");
    let intermediate = hasher.current_hash_u32();

    // current_hash_u32 は状態を消費しないため続けて更新できる
    hasher.update(b"pedia");
    let completed = hasher.current_hash_u32(); // 0x11E6_0398
    (intermediate, completed)
}
```

## finalize
[仕様を見る](../../../docs/System.IO.Compression/types/Adler32.md#finalize)

```rust
use dotrs::System::IO::Compression::Adler32;

fn finalize_example() -> u32 {
    let mut hasher = Adler32::new();
    hasher.update(b"Wikipedia");
    hasher.finalize() // 0x11E6_0398
}
```

## hash_to_u32
[仕様を見る](../../../docs/System.IO.Compression/types/Adler32.md#hash_to_u32)

```rust
use dotrs::System::IO::Compression::Adler32;

fn hash_to_u32_example() -> (u32, u32) {
    let empty = Adler32::hash_to_u32(b""); // 1
    let wiki = Adler32::hash_to_u32(b"Wikipedia"); // 0x11E6_0398
    (empty, wiki)
}
```
