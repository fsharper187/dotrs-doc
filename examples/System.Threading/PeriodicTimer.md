[サンプル集トップ](../index.md) > [System.Threading](./index.md) > PeriodicTimer ｜ [仕様リファレンスへ戻る](../../docs/System.Threading/PeriodicTimer.md)

# PeriodicTimer コード例

[`PeriodicTimer`](../../docs/System.Threading/PeriodicTimer.md) の全公開メソッドの Panic-Free なコンパイル可能コード例です。

## create
[仕様を見る](../../docs/System.Threading/PeriodicTimer.md#create)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn create_example() -> Option<Duration> {
    // 0 マイクロ秒換算の間隔はパニックせず None を返す
    if PeriodicTimer::create(Duration::from_nanos(500)).is_some() {
        return None;
    }

    let timer = PeriodicTimer::create(Duration::from_millis(25))?;
    Some(timer.period())
}
```

## from_millis
[仕様を見る](../../docs/System.Threading/PeriodicTimer.md#from_millis)

```rust
use dotrs::prelude::*;

fn from_millis_example() -> Option<u32> {
    let mut timer = PeriodicTimer::from_millis(10)?;
    let mut ticks = 0u32;

    block_on(async {
        while ticks < 3 && timer.wait_for_next_tick_async().await {
            ticks += 1;
        }
    });

    Some(ticks)
}
```

## period
[仕様を見る](../../docs/System.Threading/PeriodicTimer.md#period)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn period_example() -> Option<bool> {
    let timer = PeriodicTimer::from_millis(50)?;
    Some(timer.period() == Duration::from_millis(50))
}
```

## wait_for_next_tick_async
[仕様を見る](../../docs/System.Threading/PeriodicTimer.md#wait_for_next_tick_async)

```rust
use dotrs::prelude::*;

fn wait_for_next_tick_async_example() -> Option<usize> {
    let mut timer = PeriodicTimer::from_millis(10)?;
    let mut count = 0usize;

    block_on(async {
        while timer.wait_for_next_tick_async().await {
            count += 1;
            if count >= 4 {
                timer.close();
            }
        }
    });

    Some(count)
}
```

## wait_for_next_tick_with_token_async
[仕様を見る](../../docs/System.Threading/PeriodicTimer.md#wait_for_next_tick_with_token_async)

```rust
use dotrs::System::Threading::OperationCanceledError;
use dotrs::prelude::*;

fn wait_with_token_example() -> Option<Result<bool, OperationCanceledError>> {
    let mut timer = PeriodicTimer::from_millis(100)?;
    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(10);

    let res = block_on(timer.wait_for_next_tick_with_token_async(&token));
    Some(res)
}
```

## reset
[仕様を見る](../../docs/System.Threading/PeriodicTimer.md#reset)

```rust
use dotrs::prelude::*;

fn reset_example() -> Option<bool> {
    let mut timer = PeriodicTimer::from_millis(15)?;

    block_on(async {
        let first = timer.wait_for_next_tick_async().await;
        // 位相を現在時刻から 1 周期後にリセットする
        timer.reset();
        let second = timer.wait_for_next_tick_async().await;
        Some(first && second)
    })
}
```

## close
[仕様を見る](../../docs/System.Threading/PeriodicTimer.md#close)

```rust
use dotrs::prelude::*;

fn close_example() -> Option<bool> {
    let mut timer = PeriodicTimer::from_millis(50)?;
    timer.close();

    // close 後の待機はブロックせず即座に false を返す
    let ticked = block_on(timer.wait_for_next_tick_async());
    Some(!ticked)
}
```

## is_closed
[仕様を見る](../../docs/System.Threading/PeriodicTimer.md#is_closed)

```rust
use dotrs::prelude::*;

fn is_closed_example() -> Option<(bool, bool)> {
    let timer = PeriodicTimer::from_millis(20)?;
    let before = timer.is_closed();
    timer.close();
    let after = timer.is_closed();
    Some((before, after))
}
```
