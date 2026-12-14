[サンプル集トップ](../index.md) > [System.IO.Hashing](./index.md) > Crc32 ｜ [仕様リファレンスへ戻る](../../docs/System.IO.Hashing/Crc32.md)

# Crc32 コード例

## new

[仕様を見る](../../docs/System.IO.Hashing/Crc32.md#new)

```rust
use dotrs::System::IO::Hashing::Crc32;

const EMPTY_CRC: u32 = Crc32::new().finalize();

fn run() {
    let mut hasher = Crc32::new();
    hasher.update(b"dotrs");
    let _crc = hasher.finalize();
    let _empty = EMPTY_CRC; // 0x0000_0000
}
```

## with_initial

[仕様を見る](../../docs/System.IO.Hashing/Crc32.md#with_initial)

```rust
use dotrs::System::IO::Hashing::Crc32;

fn chain_crc() -> (u32, u32) {
    let mut first = Crc32::new();
    first.update(b"1234");
    let mid = first.finalize();

    let mut second = Crc32::with_initial(mid);
    second.update(b"56789");
    let chained = second.finalize();

    let oneshot = Crc32::hash_to_u32(b"123456789");
    (chained, oneshot) // どちらも 0xCBF4_3926
}
```

## update

[仕様を見る](../../docs/System.IO.Hashing/Crc32.md#update)

```rust
use dotrs::System::IO::Hashing::Crc32;

fn stream_chunks(chunks: &[&[u8]]) -> u32 {
    let mut hasher = Crc32::default();
    for chunk in chunks {
        hasher.update(chunk);
    }
    hasher.finalize()
}
```

## reset

[仕様を見る](../../docs/System.IO.Hashing/Crc32.md#reset)

```rust
use dotrs::System::IO::Hashing::Crc32;

fn reuse_hasher() -> (u32, u32) {
    let mut hasher = Crc32::new();
    hasher.update(b"first-payload");
    let crc1 = hasher.finalize();

    hasher.reset();
    hasher.update(b"123456789");
    let crc2 = hasher.finalize(); // 0xCBF4_3926
    (crc1, crc2)
}
```

## current_hash_u32

[仕様を見る](../../docs/System.IO.Hashing/Crc32.md#current_hash_u32)

```rust
use dotrs::System::IO::Hashing::Crc32;

fn inspect_progress() -> (u32, u32) {
    let mut hasher = Crc32::new();
    hasher.update(b"1234");
    let partial = hasher.current_hash_u32();

    hasher.update(b"56789");
    let total = hasher.finalize();
    (partial, total)
}
```

## finalize

[仕様を見る](../../docs/System.IO.Hashing/Crc32.md#finalize)

```rust
use dotrs::System::IO::Hashing::Crc32;

fn finish_crc() -> u32 {
    let mut hasher = Crc32::new();
    hasher.update(b"123456789");
    hasher.finalize() // 0xCBF4_3926
}
```

## finalize_le_bytes

[仕様を見る](../../docs/System.IO.Hashing/Crc32.md#finalize_le_bytes)

```rust
use dotrs::System::IO::Hashing::Crc32;

fn finish_le() -> [u8; 4] {
    let mut hasher = Crc32::new();
    hasher.update(b"123456789");
    hasher.finalize_le_bytes() // [0x26, 0x39, 0xF4, 0xCB]
}
```

## finalize_be_bytes

[仕様を見る](../../docs/System.IO.Hashing/Crc32.md#finalize_be_bytes)

```rust
use dotrs::System::IO::Hashing::Crc32;

fn finish_be() -> [u8; 4] {
    let mut hasher = Crc32::new();
    hasher.update(b"123456789");
    hasher.finalize_be_bytes() // [0xCB, 0xF4, 0x39, 0x26]
}
```

## hash_to_u32

[仕様を見る](../../docs/System.IO.Hashing/Crc32.md#hash_to_u32)

```rust
use dotrs::System::IO::Hashing::Crc32;

fn quick_u32() -> u32 {
    Crc32::hash_to_u32(b"123456789") // 0xCBF4_3926
}
```

## hash_le_bytes

[仕様を見る](../../docs/System.IO.Hashing/Crc32.md#hash_le_bytes)

```rust
use dotrs::System::IO::Hashing::Crc32;

fn quick_le() -> [u8; 4] {
    Crc32::hash_le_bytes(b"123456789") // [0x26, 0x39, 0xF4, 0xCB]
}
```

## hash_be_bytes

[仕様を見る](../../docs/System.IO.Hashing/Crc32.md#hash_be_bytes)

```rust
use dotrs::System::IO::Hashing::Crc32;

fn quick_be() -> [u8; 4] {
    Crc32::hash_be_bytes(b"123456789") // [0xCB, 0xF4, 0x39, 0x26]
}
```
