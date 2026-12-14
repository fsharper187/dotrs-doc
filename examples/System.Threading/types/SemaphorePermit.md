[サンプル集トップ](../../index.md) > [System.Threading](../index.md) > SemaphorePermit ｜ [仕様リファレンスへ戻る](../../../docs/System.Threading/types/SemaphorePermit.md)

# SemaphorePermit コード例

[`SemaphorePermit`](../../../docs/System.Threading/types/SemaphorePermit.md#semaphorepermit_forget)・[`OwnedSemaphorePermit`](../../../docs/System.Threading/types/SemaphorePermit.md#ownedsemaphorepermit_forget)・4 種の待機 `Future` の Panic-Free なコンパイル可能コード例です。

## semaphorepermit_forget
[仕様を見る](../../../docs/System.Threading/types/SemaphorePermit.md#semaphorepermit_forget)

```rust
use dotrs::System::Threading::SemaphorePermit;
use dotrs::prelude::*;

fn semaphorepermit_example() -> Option<usize> {
    let sem = AsyncSemaphore::new(2);
    let permit: SemaphorePermit<'_> = sem.try_acquire()?;
    // forget すると Drop 時にパーミットが自動返却されず残り 1 のままになる
    permit.forget();
    Some(sem.available_permits())
}
```

## ownedsemaphorepermit_forget
[仕様を見る](../../../docs/System.Threading/types/SemaphorePermit.md#ownedsemaphorepermit_forget)

```rust
use dotrs::System::Threading::OwnedSemaphorePermit;
use dotrs::prelude::*;

fn ownedsemaphorepermit_example() -> Option<(usize, usize)> {
    let sem = Arc::new(AsyncSemaphore::new(2));
    let permit: OwnedSemaphorePermit = sem.try_acquire_owned()?;
    permit.forget();
    // Arc の強参照カウントは 1 に戻る（リークしない）
    Some((Arc::strong_count(&sem), sem.available_permits()))
}
```

## acquirefuture_poll
[仕様を見る](../../../docs/System.Threading/types/SemaphorePermit.md#acquirefuture_poll)

```rust
use dotrs::System::Threading::AcquireFuture;
use dotrs::prelude::*;

fn acquirefuture_example() -> usize {
    let sem = AsyncSemaphore::new(1);
    let fut: AcquireFuture<'_> = sem.acquire_async();
    let permit = block_on(fut);
    let during = sem.available_permits();
    drop(permit);
    during
}
```

## cancellableacquirefuture_poll
[仕様を見る](../../../docs/System.Threading/types/SemaphorePermit.md#cancellableacquirefuture_poll)

```rust
use dotrs::System::Threading::{CancellableAcquireFuture, OperationCanceledError};
use dotrs::prelude::*;

fn cancellableacquirefuture_example() -> Option<bool> {
    let sem = AsyncSemaphore::new(1);
    let _held = sem.try_acquire()?;

    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(10);

    let fut: CancellableAcquireFuture<'_> = sem.acquire_with_token_async(&token);
    let res = block_on(fut);
    Some(matches!(res, Err(OperationCanceledError)))
}
```

## ownedacquirefuture_poll
[仕様を見る](../../../docs/System.Threading/types/SemaphorePermit.md#ownedacquirefuture_poll)

```rust
use dotrs::System::Threading::OwnedAcquireFuture;
use dotrs::prelude::*;

fn ownedacquirefuture_example() -> usize {
    let sem = Arc::new(AsyncSemaphore::new(1));
    let fut: OwnedAcquireFuture = Arc::clone(&sem).acquire_owned_async();
    let permit = block_on(fut);
    drop(permit);
    sem.available_permits()
}
```

## cancellableownedacquirefuture_poll
[仕様を見る](../../../docs/System.Threading/types/SemaphorePermit.md#cancellableownedacquirefuture_poll)

```rust
use dotrs::System::Threading::{CancellableOwnedAcquireFuture, OperationCanceledError};
use dotrs::prelude::*;

fn cancellableownedacquirefuture_example() -> Option<bool> {
    let sem = Arc::new(AsyncSemaphore::new(1));
    let _held = sem.try_acquire_owned()?;

    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(10);

    let fut: CancellableOwnedAcquireFuture = Arc::clone(&sem).acquire_owned_with_token_async(&token);
    let res = block_on(fut);
    Some(matches!(res, Err(OperationCanceledError)))
}
```
