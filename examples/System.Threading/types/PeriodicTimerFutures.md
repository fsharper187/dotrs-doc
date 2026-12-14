[サンプル集トップ](../../index.md) > [System.Threading](../index.md) > PeriodicTimerFutures ｜ [仕様リファレンスへ戻る](../../../docs/System.Threading/types/PeriodicTimerFutures.md)

# PeriodicTimerFutures コード例

[`NextTickFuture<'a>`](../../../docs/System.Threading/types/PeriodicTimerFutures.md#nexttickfuture_poll) および [`CancellableNextTickFuture<'a>`](../../../docs/System.Threading/types/PeriodicTimerFutures.md#cancellablenexttickfuture_poll) の Panic-Free なコンパイル可能コード例です。

## nexttickfuture_poll
[仕様を見る](../../../docs/System.Threading/types/PeriodicTimerFutures.md#nexttickfuture_poll)

```rust
use dotrs::System::Threading::NextTickFuture;
use dotrs::prelude::*;

fn nexttickfuture_example() -> Option<(bool, bool)> {
    let mut timer = PeriodicTimer::from_millis(10)?;
    let fut: NextTickFuture<'_> = timer.wait_for_next_tick_async();
    let ticked = block_on(fut);

    timer.close();
    let after_close = block_on(timer.wait_for_next_tick_async());
    Some((ticked, after_close))
}
```

## cancellablenexttickfuture_poll
[仕様を見る](../../../docs/System.Threading/types/PeriodicTimerFutures.md#cancellablenexttickfuture_poll)

```rust
use dotrs::System::Threading::{CancellableNextTickFuture, OperationCanceledError};
use dotrs::prelude::*;

fn cancellablenexttickfuture_example() -> Option<bool> {
    let mut timer = PeriodicTimer::from_millis(100)?;
    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(10);

    let fut: CancellableNextTickFuture<'_> = timer.wait_for_next_tick_with_token_async(&token);
    let res = block_on(fut);
    Some(matches!(res, Err(OperationCanceledError)))
}
```
