[サンプル集トップ](../index.md) > [System.Threading](./index.md) > AsyncMutex ｜ [仕様リファレンスへ戻る](../../docs/System.Threading/AsyncMutex.md)

# AsyncMutex コード例

[`AsyncMutex<T>`](../../docs/System.Threading/AsyncMutex.md) の全公開メソッドの Panic-Free なコンパイル可能コード例です。

## new
[仕様を見る](../../docs/System.Threading/AsyncMutex.md#new)

```rust
use dotrs::prelude::*;

static STATIC_ASYNC_STATE: AsyncMutex<u32> = AsyncMutex::new(10);

fn new_example() -> Option<u32> {
    let guard = STATIC_ASYNC_STATE.try_lock()?;
    Some(*guard)
}
```

## try_lock
[仕様を見る](../../docs/System.Threading/AsyncMutex.md#try_lock)

```rust
use dotrs::prelude::*;

fn try_lock_example() -> (bool, Option<i32>) {
    let mtx = AsyncMutex::new(50i32);

    let held = mtx.try_lock();
    // すでにロック保持中のため try_lock は None を返す
    let contended = mtx.try_lock().is_none();
    drop(held);

    let updated = mtx.try_lock().map(|mut guard| {
        *guard += 7;
        *guard
    });

    (contended, updated)
}
```

## lock_async
[仕様を見る](../../docs/System.Threading/AsyncMutex.md#lock_async)

```rust
use dotrs::prelude::*;

fn lock_async_example() -> u32 {
    let mtx = Arc::new(AsyncMutex::new(0u32));
    let mut tasks = Vec::new();

    for _ in 0..4 {
        let shared = Arc::clone(&mtx);
        tasks.push(async move {
            // .await を跨いで排他ロックガードを保持しても安全に直列化される
            let mut guard = shared.lock_async().await;
            let current = *guard;
            Task::delay(5).await;
            *guard = current + 1;
        });
    }

    block_on(Task::when_all_vec(tasks));
    *block_on(mtx.lock_async())
}
```

## lock_with_token_async
[仕様を見る](../../docs/System.Threading/AsyncMutex.md#lock_with_token_async)

```rust
use dotrs::System::Threading::OperationCanceledError;
use dotrs::prelude::*;

fn lock_with_token_async_example() -> Option<bool> {
    let mtx = AsyncMutex::new(100u32);
    let _held = mtx.try_lock()?;

    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(10);

    let res = block_on(mtx.lock_with_token_async(&token));
    Some(matches!(res, Err(OperationCanceledError)))
}
```

## get_mut
[仕様を見る](../../docs/System.Threading/AsyncMutex.md#get_mut)

```rust
use dotrs::prelude::*;

fn get_mut_example() -> u32 {
    let mut mtx = AsyncMutex::new(100u32);
    *mtx.get_mut() += 23;
    mtx.into_inner()
}
```

## into_inner
[仕様を見る](../../docs/System.Threading/AsyncMutex.md#into_inner)

```rust
use dotrs::prelude::*;

fn into_inner_example() -> String {
    let mut mtx = AsyncMutex::from(String::from("async"));
    mtx.get_mut().push_str("-mutex");
    mtx.into_inner()
}
```
