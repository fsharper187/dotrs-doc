[サンプル集トップ](../../index.md) > [System.Threading](../index.md) > AsyncMutexGuard ｜ [仕様リファレンスへ戻る](../../../docs/System.Threading/types/AsyncMutexGuard.md)

# AsyncMutexGuard コード例

[`AsyncMutexGuard<'a, T>`](../../../docs/System.Threading/types/AsyncMutexGuard.md#asyncmutexguard_usage)・[`AsyncMutexLockFuture<'a, T>`](../../../docs/System.Threading/types/AsyncMutexGuard.md#asyncmutexlockfuture_poll)・[`CancellableAsyncMutexLockFuture<'a, T>`](../../../docs/System.Threading/types/AsyncMutexGuard.md#cancellableasyncmutexlockfuture_poll) の Panic-Free なコンパイル可能コード例です。

## asyncmutexguard_usage
[仕様を見る](../../../docs/System.Threading/types/AsyncMutexGuard.md#asyncmutexguard_usage)

```rust
use dotrs::System::Threading::AsyncMutexGuard;
use dotrs::prelude::*;

fn asyncmutexguard_example() -> (String, usize) {
    let mtx = AsyncMutex::new(String::from("hello"));
    block_on(async {
        let mut guard: AsyncMutexGuard<'_, String> = mtx.lock_async().await;
        Task::delay(5).await;
        guard.push_str("-world");
        let debug_text = format!("{:?}", guard);
        let len = guard.len();
        (debug_text, len)
    })
}
```

## asyncmutexlockfuture_poll
[仕様を見る](../../../docs/System.Threading/types/AsyncMutexGuard.md#asyncmutexlockfuture_poll)

```rust
use dotrs::System::Threading::AsyncMutexLockFuture;
use dotrs::prelude::*;

fn asyncmutexlockfuture_example() -> u32 {
    let mtx = AsyncMutex::new(10u32);
    let fut: AsyncMutexLockFuture<'_, u32> = mtx.lock_async();
    let mut guard = block_on(fut);
    *guard += 5;
    *guard
}
```

## cancellableasyncmutexlockfuture_poll
[仕様を見る](../../../docs/System.Threading/types/AsyncMutexGuard.md#cancellableasyncmutexlockfuture_poll)

```rust
use dotrs::System::Threading::{CancellableAsyncMutexLockFuture, OperationCanceledError};
use dotrs::prelude::*;

fn cancellableasyncmutexlockfuture_example() -> Option<bool> {
    let mtx = AsyncMutex::new(0u32);
    let _held = mtx.try_lock()?;

    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(10);

    let fut: CancellableAsyncMutexLockFuture<'_, u32> = mtx.lock_with_token_async(&token);
    let res = block_on(fut);
    Some(matches!(res, Err(OperationCanceledError)))
}
```
