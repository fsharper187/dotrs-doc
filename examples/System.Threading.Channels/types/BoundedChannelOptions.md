[サンプル集トップ](../../index.md) > [System.Threading.Channels](../index.md) > BoundedChannelOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.Threading.Channels/types/BoundedChannelOptions.md)

# BoundedChannelOptions コード例

`BoundedChannelOptions` および `BoundedChannelFullMode` のコンパイル可能なコード例です。

## bounded_channel_options_new
[仕様を見る](../../../docs/System.Threading.Channels/types/BoundedChannelOptions.md#bounded_channel_options_new)

```rust
use dotrs::System::Threading::Channels::{BoundedChannelFullMode, BoundedChannelOptions};

fn bounded_channel_options_new_example() -> (usize, usize, BoundedChannelFullMode) {
    const NORMAL: BoundedChannelOptions = BoundedChannelOptions::new(16);
    const CLAMPED: BoundedChannelOptions = BoundedChannelOptions::new(0);
    (NORMAL.capacity, CLAMPED.capacity, NORMAL.full_mode)
}
```

## bounded_channel_options_with_full_mode
[仕様を見る](../../../docs/System.Threading.Channels/types/BoundedChannelOptions.md#bounded_channel_options_with_full_mode)

```rust
use dotrs::System::Threading::Channels::{BoundedChannelFullMode, BoundedChannelOptions};
use dotrs::prelude::*;

fn bounded_channel_options_with_full_mode_example() -> Vec<i32> {
    const OPTS: BoundedChannelOptions =
        BoundedChannelOptions::new(2).with_full_mode(BoundedChannelFullMode::DropNewest);

    let (tx, rx) = Channel::create_bounded_with_options::<i32>(OPTS);
    let _ = tx.try_send(1);
    let _ = tx.try_send(2);
    let _ = tx.try_send(3);

    // DropNewest のため末尾の 2 が破棄され、[1, 3] が受信される
    let mut items = Vec::new();
    while let Ok(v) = rx.try_recv() {
        items.push(v);
    }
    items
}
```

## basic_usage
[仕様を見る](../../../docs/System.Threading.Channels/types/BoundedChannelOptions.md)

```rust
use dotrs::System::Threading::Channels::{BoundedChannelFullMode, BoundedChannelOptions};
use dotrs::prelude::*;

fn collect_after_overflow(mode: BoundedChannelFullMode) -> Vec<i32> {
    let opts = BoundedChannelOptions::new(2).with_full_mode(mode);
    let (tx, rx) = Channel::create_bounded_with_options::<i32>(opts);
    let _ = tx.try_send(10);
    let _ = tx.try_send(20);
    let _ = tx.try_send(30);

    let mut out = Vec::new();
    while let Ok(v) = rx.try_recv() {
        out.push(v);
    }
    out
}

fn basic_usage_example() -> (Vec<i32>, Vec<i32>, Vec<i32>, Vec<i32>) {
    // Wait: [10, 20]（30 は Full エラー）
    // DropOldest: [20, 30]
    // DropNewest: [10, 30]
    // DropWrite: [10, 20]（30 自体を破棄）
    (
        collect_after_overflow(BoundedChannelFullMode::default()),
        collect_after_overflow(BoundedChannelFullMode::DropOldest),
        collect_after_overflow(BoundedChannelFullMode::DropNewest),
        collect_after_overflow(BoundedChannelFullMode::DropWrite),
    )
}
```
