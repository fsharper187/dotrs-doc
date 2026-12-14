[サンプル集トップ](../index.md) > [System.Threading](./index.md) > AsyncSemaphore ｜ [仕様リファレンスへ戻る](../../docs/System.Threading/AsyncSemaphore.md)

# AsyncSemaphore コード例

[`AsyncSemaphore`](../../docs/System.Threading/AsyncSemaphore.md) の全公開メソッドの Panic-Free なコンパイル可能コード例です。

## new
[仕様を見る](../../docs/System.Threading/AsyncSemaphore.md#new)

```rust
use dotrs::prelude::*;

static STATIC_SEM: AsyncSemaphore = AsyncSemaphore::new(2);

fn new_example() -> usize {
    STATIC_SEM.available_permits()
}
```

## available_permits
[仕様を見る](../../docs/System.Threading/AsyncSemaphore.md#available_permits)

```rust
use dotrs::prelude::*;

fn available_permits_example() -> (usize, usize, usize) {
    let sem = AsyncSemaphore::new(3);
    let initial = sem.available_permits();
    let permit = sem.try_acquire();
    let during = sem.available_permits();
    drop(permit);
    let restored = sem.available_permits();
    (initial, during, restored)
}
```

## add_permits
[仕様を見る](../../docs/System.Threading/AsyncSemaphore.md#add_permits)

```rust
use dotrs::prelude::*;

fn add_permits_example() -> usize {
    let sem = AsyncSemaphore::new(0);
    // 初期 0 個に対して 2 個追加すると取得可能数が 2 になる
    sem.add_permits(2);
    sem.available_permits()
}
```

## try_acquire
[仕様を見る](../../docs/System.Threading/AsyncSemaphore.md#try_acquire)

```rust
use dotrs::prelude::*;

fn try_acquire_example() -> (bool, bool) {
    let sem = AsyncSemaphore::new(1);
    let permit = sem.try_acquire();
    let got_first = permit.is_some();
    // 枯渇中は None を返す
    let exhausted = sem.try_acquire().is_none();
    drop(permit);
    (got_first, exhausted)
}
```

## try_acquire_owned
[仕様を見る](../../docs/System.Threading/AsyncSemaphore.md#try_acquire_owned)

```rust
use dotrs::System::Threading::OwnedSemaphorePermit;
use dotrs::prelude::*;

fn try_acquire_owned_example() -> Option<usize> {
    let sem = Arc::new(AsyncSemaphore::new(2));
    let owned: OwnedSemaphorePermit = sem.try_acquire_owned()?;
    // forget() を呼ぶと Drop 時に返却せず消費したままにする
    owned.forget();
    Some(sem.available_permits())
}
```

## acquire_async
[仕様を見る](../../docs/System.Threading/AsyncSemaphore.md#acquire_async)

```rust
use dotrs::prelude::*;

fn acquire_async_example() -> usize {
    let sem = AsyncSemaphore::new(1);
    block_on(async {
        let permit = sem.acquire_async().await;
        let inside = sem.available_permits();
        drop(permit);
        inside
    })
}
```

## acquire_with_token_async
[仕様を見る](../../docs/System.Threading/AsyncSemaphore.md#acquire_with_token_async)

```rust
use dotrs::System::Threading::OperationCanceledError;
use dotrs::prelude::*;

fn acquire_with_token_async_example() -> Option<bool> {
    let sem = AsyncSemaphore::new(1);
    let _held = sem.try_acquire()?;

    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(10);

    let res = block_on(sem.acquire_with_token_async(&token));
    Some(matches!(res, Err(OperationCanceledError)))
}
```

## acquire_owned_async
[仕様を見る](../../docs/System.Threading/AsyncSemaphore.md#acquire_owned_async)

```rust
use core::sync::atomic::{AtomicUsize, Ordering};
use dotrs::prelude::*;

fn acquire_owned_async_example() -> usize {
    let sem = Arc::new(AsyncSemaphore::new(2));
    let active = Arc::new(AtomicUsize::new(0));
    let max_seen = Arc::new(AtomicUsize::new(0));
    let mut tasks = Vec::new();

    for _ in 0..6 {
        let s = Arc::clone(&sem);
        let a = Arc::clone(&active);
        let m = Arc::clone(&max_seen);
        tasks.push(async move {
            let _permit = s.acquire_owned_async().await;
            let cur = a.fetch_add(1, Ordering::SeqCst) + 1;
            let _ = m.fetch_max(cur, Ordering::SeqCst);
            Task::delay(10).await;
            a.fetch_sub(1, Ordering::SeqCst);
        });
    }

    block_on(Task::when_all_vec(tasks));
    max_seen.load(Ordering::SeqCst)
}
```

## acquire_owned_with_token_async
[仕様を見る](../../docs/System.Threading/AsyncSemaphore.md#acquire_owned_with_token_async)

```rust
use dotrs::System::Threading::OperationCanceledError;
use dotrs::prelude::*;

fn acquire_owned_with_token_async_example() -> Option<bool> {
    let sem = Arc::new(AsyncSemaphore::new(1));
    let _held = sem.try_acquire_owned()?;

    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(10);

    let res = block_on(Arc::clone(&sem).acquire_owned_with_token_async(&token));
    Some(matches!(res, Err(OperationCanceledError)))
}
```
