[サンプル集トップ](../index.md) > [System](./index.md) > Random ｜ [仕様リファレンスへ戻る](../../docs/System/Random.md)

# Random コード例

## new

[仕様を見る](../../docs/System/Random.md#new)

```rust
use dotrs::prelude::*;

fn generate_random_with_os_seed() {
    let mut rng = Random::new();
    let sample = rng.next_i32(1, 7);
    Console::write_line(&format!("サイコロ出目: {sample}"));
}
```

## from_seed

[仕様を見る](../../docs/System/Random.md#from_seed)

```rust
use dotrs::prelude::*;

fn reproducible_sequence() -> bool {
    let mut a = Random::from_seed(20261201);
    let mut b = Random::from_seed(20261201);
    let same = a.next_u64() == b.next_u64() && a.next_u64() == b.next_u64();
    Console::write_line(&format!("同一シード再現: {same}"));
    same
}
```

## next_u64

[仕様を見る](../../docs/System/Random.md#next_u64)

```rust
use dotrs::prelude::*;

fn draw_u64_values() {
    let mut rng = Random::from_seed(42);
    let v1 = rng.next_u64();
    let v2 = rng.next_u64();
    Console::write_line(&format!("u64: {v1:#018x}, {v2:#018x}"));
}
```

## next_u32

[仕様を見る](../../docs/System/Random.md#next_u32)

```rust
use dotrs::prelude::*;

fn draw_u32_values() {
    let mut rng = Random::from_seed(42);
    let v = rng.next_u32();
    Console::write_line(&format!("u32: {v:#010x}"));
}
```

## try_next_i64

[仕様を見る](../../docs/System/Random.md#try_next_i64)

```rust
use dotrs::prelude::*;

fn checked_i64_range() {
    let mut rng = Random::from_seed(100);
    if let Some(val) = rng.try_next_i64(-10, 10) {
        Console::write_line(&format!("範囲内乱数: {val}"));
    }
    if rng.try_next_i64(10, 10).is_none() {
        Console::write_line("min >= max_exclusive は None を返します");
    }
}
```

## try_next_i32

[仕様を見る](../../docs/System/Random.md#try_next_i32)

```rust
use dotrs::prelude::*;

fn checked_i32_range() {
    let mut rng = Random::from_seed(100);
    match rng.try_next_i32(0, 100) {
        Some(v) => Console::write_line(&format!("0..100: {v}")),
        None => Console::write_line("範囲不正"),
    }
    let invalid = rng.try_next_i32(20, 10);
    Console::write_line(&format!("不正範囲結果: {invalid:?}"));
}
```

## next_i64

[仕様を見る](../../docs/System/Random.md#next_i64)

```rust
use dotrs::prelude::*;

fn draw_i64_range() {
    let mut rng = Random::from_seed(7);
    let v = rng.next_i64(1_000, 2_000);
    let fallback = rng.next_i64(10, 5);
    Console::write_line(&format!("range={v}, fallback={fallback}"));
}
```

## next_i32

[仕様を見る](../../docs/System/Random.md#next_i32)

```rust
use dotrs::prelude::*;

fn draw_i32_range() {
    let mut rng = Random::from_seed(7);
    let v = rng.next_i32(10, 20);
    let fallback = rng.next_i32(10, 5);
    Console::write_line(&format!("range={v}, fallback={fallback}"));
}
```

## next_f64

[仕様を見る](../../docs/System/Random.md#next_f64)

```rust
use dotrs::prelude::*;

fn draw_unit_floats() {
    let mut rng = Random::from_seed(99);
    let f = rng.next_f64();
    Console::write_line(&format!("[0.0, 1.0): {f:.6}"));
}
```

## fill_bytes

[仕様を見る](../../docs/System/Random.md#fill_bytes)

```rust
use dotrs::prelude::*;

fn fill_pseudo_random_buffer() {
    let mut rng = Random::from_seed(555);
    let mut buf = [0u8; 16];
    rng.fill_bytes(&mut buf);
    Console::write_line(&format!("hex: {}", Convert::to_hex_string_lower(&buf)));
}
```

## fill_secure_bytes

[仕様を見る](../../docs/System/Random.md#fill_secure_bytes)

```rust
use dotrs::prelude::*;

fn fill_cryptographic_buffer() -> Option<[u8; 32]> {
    let mut key = [0u8; 32];
    if Random::fill_secure_bytes(&mut key) {
        Console::write_line("OS 暗号乱数の取得に成功しました");
        Some(key)
    } else {
        Console::write_line("OS 暗号乱数の取得に失敗しました");
        None
    }
}
```

## shuffle

[仕様を見る](../../docs/System/Random.md#shuffle)

```rust
use dotrs::prelude::*;

fn shuffle_deck() {
    let mut rng = Random::from_seed(805);
    let mut items = [1, 2, 3, 4, 5, 6];
    rng.shuffle(&mut items);
    Console::write_line(&format!("シャッフル結果: {items:?}"));
}
```

## choose

[仕様を見る](../../docs/System/Random.md#choose)

```rust
use dotrs::prelude::*;

fn pick_random_item() {
    let mut rng = Random::from_seed(805);
    let colors = ["red", "green", "blue"];
    if let Some(picked) = rng.choose(&colors) {
        Console::write_line(&format!("選択された色: {picked}"));
    }
}
```

## choose_mut

[仕様を見る](../../docs/System/Random.md#choose_mut)

```rust
use dotrs::prelude::*;

fn mutate_random_slot() {
    let mut rng = Random::from_seed(805);
    let mut scores = [10, 20, 30];
    if let Some(slot) = rng.choose_mut(&mut scores) {
        *slot += 100;
    }
    Console::write_line(&format!("更新後: {scores:?}"));
}
```

## get_hex_string

[仕様を見る](../../docs/System/Random.md#get_hex_string)

```rust
use dotrs::prelude::*;

fn generate_hex_labels() {
    let mut rng = Random::from_seed(805);
    let lower = rng.get_hex_string(16, true);
    let odd_upper = rng.get_hex_string(15, false);
    Console::write_line(&format!("lower={lower}, odd_upper={odd_upper}"));
}
```

## create_secure_hex_string

[仕様を見る](../../docs/System/Random.md#create_secure_hex_string)

```rust
use dotrs::prelude::*;

fn issue_secure_token() -> IoResult<String> {
    let token = Random::create_secure_hex_string(32, true)?;
    Console::write_line(&format!("生成トークン: {token}"));
    Ok(token)
}
```

## get_string

[仕様を見る](../../docs/System/Random.md#get_string)

```rust
use dotrs::prelude::*;

fn generate_pin_code() {
    let mut rng = Random::from_seed(805);
    let digits = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9'];
    if let Some(pin) = rng.get_string(&digits, 6) {
        Console::write_line(&format!("PIN: {pin}"));
    }
    let invalid = rng.get_string(&[], 4);
    Console::write_line(&format!("空文字集合(len>0): {invalid:?}"));
}
```
