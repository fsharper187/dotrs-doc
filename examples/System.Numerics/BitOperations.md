[サンプル集トップ](../index.md) > [System.Numerics](./index.md) > BitOperations ｜ [仕様リファレンスへ戻る](../../docs/System.Numerics/BitOperations.md)

# BitOperations コード例

全コード例は `#![no_std]` + `alloc` 環境および Cargo Feature `numerics` 有効化を前提としています。`BitOperations` は `dotrs::prelude` に含まれないため、明示的に `use dotrs::System::Numerics::BitOperations;` を行います。

## leading_zero_count_u32

[仕様を見る](../../docs/System.Numerics/BitOperations.md#leading_zero_count_u32)

```rust
use dotrs::System::Numerics::BitOperations;

const ZERO_LZ: i32 = BitOperations::leading_zero_count_u32(0);

fn run() {
    let _zero = ZERO_LZ; // 32
    let _one = BitOperations::leading_zero_count_u32(1); // 31
    let _max = BitOperations::leading_zero_count_u32(u32::MAX); // 0
}
```

## leading_zero_count_u64

[仕様を見る](../../docs/System.Numerics/BitOperations.md#leading_zero_count_u64)

```rust
use dotrs::System::Numerics::BitOperations;

const ZERO_LZ_64: i32 = BitOperations::leading_zero_count_u64(0);

fn run() {
    let _zero = ZERO_LZ_64; // 64
    let _one = BitOperations::leading_zero_count_u64(1); // 63
    let _high = BitOperations::leading_zero_count_u64(1u64 << 63); // 0
}
```

## leading_zero_count_usize

[仕様を見る](../../docs/System.Numerics/BitOperations.md#leading_zero_count_usize)

```rust
use dotrs::System::Numerics::BitOperations;

const ZERO_LZ_PTR: i32 = BitOperations::leading_zero_count_usize(0);

fn run() {
    let _zero = ZERO_LZ_PTR; // usize::BITS as i32（64 ビット環境で 64）
    let _max = BitOperations::leading_zero_count_usize(usize::MAX); // 0
    let _is_full_width = ZERO_LZ_PTR == usize::BITS as i32; // true
}
```

## trailing_zero_count_u32

[仕様を見る](../../docs/System.Numerics/BitOperations.md#trailing_zero_count_u32)

```rust
use dotrs::System::Numerics::BitOperations;

const TZ_HEX10: i32 = BitOperations::trailing_zero_count_u32(0x10);

fn run() {
    let _zero = BitOperations::trailing_zero_count_u32(0); // 32
    let _odd = BitOperations::trailing_zero_count_u32(7); // 0
    let _hex10 = TZ_HEX10; // 4
}
```

## trailing_zero_count_u64

[仕様を見る](../../docs/System.Numerics/BitOperations.md#trailing_zero_count_u64)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _zero = BitOperations::trailing_zero_count_u64(0); // 64
    let _msb = BitOperations::trailing_zero_count_u64(1u64 << 63); // 63
    let _val = BitOperations::trailing_zero_count_u64(0x100); // 8
}
```

## trailing_zero_count_usize

[仕様を見る](../../docs/System.Numerics/BitOperations.md#trailing_zero_count_usize)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _zero = BitOperations::trailing_zero_count_usize(0); // usize::BITS as i32
    let _eight = BitOperations::trailing_zero_count_usize(8); // 3
    let _one = BitOperations::trailing_zero_count_usize(1); // 0
}
```

## pop_count_u32

[仕様を見る](../../docs/System.Numerics/BitOperations.md#pop_count_u32)

```rust
use dotrs::System::Numerics::BitOperations;

const POP_32: i32 = BitOperations::pop_count_u32(0xA5A5_0F0F);

fn run() {
    let _bits = POP_32; // 16
    let _zero = BitOperations::pop_count_u32(0); // 0
    let _all = BitOperations::pop_count_u32(u32::MAX); // 32
}
```

## pop_count_u64

[仕様を見る](../../docs/System.Numerics/BitOperations.md#pop_count_u64)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _all = BitOperations::pop_count_u64(u64::MAX); // 64
    let _zero = BitOperations::pop_count_u64(0); // 0
    let _sample = BitOperations::pop_count_u64(0x0F0F_F0F0_0000_0001); // 17
}
```

## pop_count_usize

[仕様を見る](../../docs/System.Numerics/BitOperations.md#pop_count_usize)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _bits = BitOperations::pop_count_usize(0b10110); // 3
    let _zero = BitOperations::pop_count_usize(0); // 0
    let _all = BitOperations::pop_count_usize(usize::MAX); // usize::BITS as i32
}
```

## rotate_left_u32

[仕様を見る](../../docs/System.Numerics/BitOperations.md#rotate_left_u32)

```rust
use dotrs::System::Numerics::BitOperations;

const ROL_32: u32 = BitOperations::rotate_left_u32(0x8000_0001, 1);

fn run() {
    let _basic = ROL_32; // 0x0000_0003
    let _masked = BitOperations::rotate_left_u32(1, 33); // 2（33 & 31 == 1）
    let _negative = BitOperations::rotate_left_u32(1, -1); // 0x8000_0000（-1 & 31 == 31）
}
```

## rotate_left_u64

[仕様を見る](../../docs/System.Numerics/BitOperations.md#rotate_left_u64)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _masked = BitOperations::rotate_left_u64(1, 65); // 2（65 & 63 == 1）
    let _negative = BitOperations::rotate_left_u64(1, -1); // 1u64 << 63
    let _zero = BitOperations::rotate_left_u64(0x1234, 64); // 0x1234
}
```

## rotate_left_usize

[仕様を見る](../../docs/System.Numerics/BitOperations.md#rotate_left_usize)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _shifted = BitOperations::rotate_left_usize(1, 2); // 4
    let _full = BitOperations::rotate_left_usize(0b101, usize::BITS as i32); // 0b101
    let _wrap = BitOperations::rotate_left_usize(1, -1); // 1usize << (usize::BITS - 1)
}
```

## rotate_right_u32

[仕様を見る](../../docs/System.Numerics/BitOperations.md#rotate_right_u32)

```rust
use dotrs::System::Numerics::BitOperations;

const ROR_32: u32 = BitOperations::rotate_right_u32(0x8000_0001, 1);

fn run() {
    let _basic = ROR_32; // 0xC000_0000
    let _masked = BitOperations::rotate_right_u32(2, 33); // 1（33 & 31 == 1）
    let _negative = BitOperations::rotate_right_u32(0x8000_0000, -1); // 1
}
```

## rotate_right_u64

[仕様を見る](../../docs/System.Numerics/BitOperations.md#rotate_right_u64)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _wrap = BitOperations::rotate_right_u64(1, 1); // 1u64 << 63
    let _masked = BitOperations::rotate_right_u64(4, 65); // 2
    let _negative = BitOperations::rotate_right_u64(1u64 << 63, -1); // 1
}
```

## rotate_right_usize

[仕様を見る](../../docs/System.Numerics/BitOperations.md#rotate_right_usize)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _shifted = BitOperations::rotate_right_usize(4, 2); // 1
    let _wrap = BitOperations::rotate_right_usize(1, 1); // 1usize << (usize::BITS - 1)
    let _full = BitOperations::rotate_right_usize(0b110, usize::BITS as i32); // 0b110
}
```

## is_pow2_u32

[仕様を見る](../../docs/System.Numerics/BitOperations.md#is_pow2_u32)

```rust
use dotrs::System::Numerics::BitOperations;

const POW2_1024: bool = BitOperations::is_pow2_u32(1024);

fn run() {
    let _zero = BitOperations::is_pow2_u32(0); // false
    let _one = BitOperations::is_pow2_u32(1); // true
    let _k = POW2_1024; // true
    let _not = BitOperations::is_pow2_u32(1023); // false
}
```

## is_pow2_u64

[仕様を見る](../../docs/System.Numerics/BitOperations.md#is_pow2_u64)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _zero = BitOperations::is_pow2_u64(0); // false
    let _msb = BitOperations::is_pow2_u64(1u64 << 63); // true
    let _not = BitOperations::is_pow2_u64((1u64 << 40) + 1); // false
}
```

## is_pow2_usize

[仕様を見る](../../docs/System.Numerics/BitOperations.md#is_pow2_usize)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _zero = BitOperations::is_pow2_usize(0); // false
    let _one = BitOperations::is_pow2_usize(1); // true
    let _page = BitOperations::is_pow2_usize(4096); // true
    let _not = BitOperations::is_pow2_usize(4095); // false
}
```

## is_pow2_i32

[仕様を見る](../../docs/System.Numerics/BitOperations.md#is_pow2_i32)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _zero = BitOperations::is_pow2_i32(0); // false
    let _neg = BitOperations::is_pow2_i32(-8); // false
    let _min = BitOperations::is_pow2_i32(i32::MIN); // false
    let _pos = BitOperations::is_pow2_i32(1024); // true
}
```

## is_pow2_i64

[仕様を見る](../../docs/System.Numerics/BitOperations.md#is_pow2_i64)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _min = BitOperations::is_pow2_i64(i64::MIN); // false
    let _neg = BitOperations::is_pow2_i64(-1); // false
    let _big = BitOperations::is_pow2_i64(1i64 << 40); // true
}
```

## is_pow2_isize

[仕様を見る](../../docs/System.Numerics/BitOperations.md#is_pow2_isize)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _min = BitOperations::is_pow2_isize(isize::MIN); // false
    let _zero = BitOperations::is_pow2_isize(0); // false
    let _ok = BitOperations::is_pow2_isize(256); // true
}
```

## log2_u32

[仕様を見る](../../docs/System.Numerics/BitOperations.md#log2_u32)

```rust
use dotrs::System::Numerics::BitOperations;

const LOG2_1023: i32 = BitOperations::log2_u32(1023);

fn run() {
    let _zero = BitOperations::log2_u32(0); // 0（.NET 互換）
    let _one = BitOperations::log2_u32(1); // 0
    let _below = LOG2_1023; // 9
    let _exact = BitOperations::log2_u32(1024); // 10
    let _max = BitOperations::log2_u32(u32::MAX); // 31
}
```

## log2_u64

[仕様を見る](../../docs/System.Numerics/BitOperations.md#log2_u64)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _zero = BitOperations::log2_u64(0); // 0（.NET 互換）
    let _one = BitOperations::log2_u64(1); // 0
    let _max = BitOperations::log2_u64(u64::MAX); // 63
}
```

## log2_usize

[仕様を見る](../../docs/System.Numerics/BitOperations.md#log2_usize)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _zero = BitOperations::log2_usize(0); // 0（.NET 互換）
    let _eight = BitOperations::log2_usize(8); // 3
    let _max = BitOperations::log2_usize(usize::MAX); // (usize::BITS - 1) as i32
}
```

## round_up_to_power_of_2_u32

[仕様を見る](../../docs/System.Numerics/BitOperations.md#round_up_to_power_of_2_u32)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _zero = BitOperations::round_up_to_power_of_2_u32(0); // 0
    let _five = BitOperations::round_up_to_power_of_2_u32(5); // 8
    let _exact = BitOperations::round_up_to_power_of_2_u32(16); // 16
    let _wrap = BitOperations::round_up_to_power_of_2_u32((1u32 << 31) + 1); // 0（上限超過ラップ）
}
```

## checked_round_up_to_power_of_2_u32

[仕様を見る](../../docs/System.Numerics/BitOperations.md#checked_round_up_to_power_of_2_u32)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _zero = BitOperations::checked_round_up_to_power_of_2_u32(0); // Some(0)
    let _five = BitOperations::checked_round_up_to_power_of_2_u32(5); // Some(8)
    let _overflow = BitOperations::checked_round_up_to_power_of_2_u32((1u32 << 31) + 1); // None
}
```

## round_up_to_power_of_2_u64

[仕様を見る](../../docs/System.Numerics/BitOperations.md#round_up_to_power_of_2_u64)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _zero = BitOperations::round_up_to_power_of_2_u64(0); // 0
    let _nine = BitOperations::round_up_to_power_of_2_u64(9); // 16
    let _wrap = BitOperations::round_up_to_power_of_2_u64((1u64 << 63) + 1); // 0（上限超過ラップ）
}
```

## checked_round_up_to_power_of_2_u64

[仕様を見る](../../docs/System.Numerics/BitOperations.md#checked_round_up_to_power_of_2_u64)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _zero = BitOperations::checked_round_up_to_power_of_2_u64(0); // Some(0)
    let _nine = BitOperations::checked_round_up_to_power_of_2_u64(9); // Some(16)
    let _overflow = BitOperations::checked_round_up_to_power_of_2_u64((1u64 << 63) + 1); // None
}
```

## round_up_to_power_of_2_usize

[仕様を見る](../../docs/System.Numerics/BitOperations.md#round_up_to_power_of_2_usize)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _zero = BitOperations::round_up_to_power_of_2_usize(0); // 0
    let _buf = BitOperations::round_up_to_power_of_2_usize(1000); // 1024
    let max_pow2 = 1usize << (usize::BITS - 1);
    let _wrap = BitOperations::round_up_to_power_of_2_usize(max_pow2 + 1); // 0（上限超過ラップ）
}
```

## checked_round_up_to_power_of_2_usize

[仕様を見る](../../docs/System.Numerics/BitOperations.md#checked_round_up_to_power_of_2_usize)

```rust
use dotrs::System::Numerics::BitOperations;

fn run() {
    let _zero = BitOperations::checked_round_up_to_power_of_2_usize(0); // Some(0)
    let _buf = BitOperations::checked_round_up_to_power_of_2_usize(1000); // Some(1024)
    let max_pow2 = 1usize << (usize::BITS - 1);
    let _overflow = BitOperations::checked_round_up_to_power_of_2_usize(max_pow2 + 1); // None
}
```
