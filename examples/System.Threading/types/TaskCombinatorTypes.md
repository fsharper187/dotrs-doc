[サンプル集トップ](../../index.md) > [System.Threading](../index.md) > TaskCombinatorTypes ｜ [仕様リファレンスへ戻る](../../../docs/System.Threading/types/TaskCombinatorTypes.md)

# TaskCombinatorTypes コード例

[`TaskCombinatorTypes`](../../../docs/System.Threading/types/TaskCombinatorTypes.md) に収録された全 11 型の Panic-Free なコンパイル可能コード例です。

## timeouterror
[仕様を見る](../../../docs/System.Threading/types/TaskCombinatorTypes.md#timeouterror)

```rust
use dotrs::System::Threading::TimeoutError;
use dotrs::prelude::*;

fn timeout_to_io_error() -> (String, IoErrorKind) {
    let err = TimeoutError;
    let display = format!("{err}");
    let io_err: IoError = err.into();
    (display, io_err.kind())
}
```

## either2
[仕様を見る](../../../docs/System.Threading/types/TaskCombinatorTypes.md#either2)

```rust
use dotrs::System::Threading::Either2;

fn either2_example(choice: Either2<i32, &'static str>) -> i32 {
    match choice {
        Either2::First(num) => num,
        Either2::Second(text) => text.len() as i32,
    }
}
```

## runtask_future
[仕様を見る](../../../docs/System.Threading/types/TaskCombinatorTypes.md#runtask_future)

```rust
use dotrs::System::Threading::RunTask;
use dotrs::prelude::*;

fn runtask_example() -> i32 {
    let fut: RunTask<i32> = Task::run(|| 21 * 2);
    block_on(fut)
}
```

## delaytask_future
[仕様を見る](../../../docs/System.Threading/types/TaskCombinatorTypes.md#delaytask_future)

```rust
use dotrs::System::Threading::DelayTask;
use dotrs::prelude::*;

fn delaytask_example() {
    let fut: DelayTask = Task::delay(5);
    block_on(fut);
}
```

## cancellabledelaytask_future
[仕様を見る](../../../docs/System.Threading/types/TaskCombinatorTypes.md#cancellabledelaytask_future)

```rust
use dotrs::System::Threading::{CancellableDelayTask, OperationCanceledError};
use dotrs::prelude::*;

fn cancellabledelaytask_example() -> Result<(), OperationCanceledError> {
    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel();

    let fut: CancellableDelayTask = Task::delay_with_token(500, &token);
    block_on(fut)
}
```

## timeouttask_future
[仕様を見る](../../../docs/System.Threading/types/TaskCombinatorTypes.md#timeouttask_future)

```rust
use core::future::Future;
use core::pin::Pin;
use core::task::{Context, Poll, Waker};
use dotrs::System::Threading::{DelayTask, TimeoutError, TimeoutTask};
use dotrs::prelude::*;

fn timeouttask_example() -> Result<(), TimeoutError> {
    let mut fut: TimeoutTask<DelayTask> = Task::with_timeout_ms(200, Task::delay(5));
    // TimeoutTask は Unpin のため Pin::new で直接ポーリングできる
    let _first_poll = Pin::new(&mut fut).poll(&mut Context::from_waker(Waker::noop()));
    block_on(fut)
}
```

## whenall2_future
[仕様を見る](../../../docs/System.Threading/types/TaskCombinatorTypes.md#whenall2_future)

```rust
use dotrs::System::Threading::{DelayTask, RunTask, WhenAll2};
use dotrs::prelude::*;

fn whenall2_example() -> i32 {
    let fut: WhenAll2<RunTask<i32>, DelayTask> = Task::when_all(Task::run(|| 99), Task::delay(5));
    let (val, ()) = block_on(fut);
    val
}
```

## whenallvec_future
[仕様を見る](../../../docs/System.Threading/types/TaskCombinatorTypes.md#whenallvec_future)

```rust
use dotrs::System::Threading::{RunTask, WhenAllVec};
use dotrs::prelude::*;

fn whenallvec_example() -> Vec<i32> {
    let tasks: Vec<RunTask<i32>> = vec![Task::run(|| 1), Task::run(|| 2), Task::run(|| 3)];
    let fut: WhenAllVec<RunTask<i32>> = Task::when_all_vec(tasks);
    block_on(fut)
}
```

## whenany2_future
[仕様を見る](../../../docs/System.Threading/types/TaskCombinatorTypes.md#whenany2_future)

```rust
use dotrs::System::Threading::{DelayTask, Either2, WhenAny2};
use dotrs::prelude::*;

fn whenany2_example() -> bool {
    let fut: WhenAny2<DelayTask, DelayTask> = Task::when_any(Task::delay(5), Task::delay(1000));
    matches!(block_on(fut), Either2::First(()))
}
```

## whenanyvec_future
[仕様を見る](../../../docs/System.Threading/types/TaskCombinatorTypes.md#whenanyvec_future)

```rust
use dotrs::System::Threading::{DelayTask, WhenAnyVec};
use dotrs::prelude::*;

fn whenanyvec_example() -> Option<(usize, ())> {
    let fut: WhenAnyVec<DelayTask> = Task::when_any_vec(vec![Task::delay(500), Task::delay(5)]);
    block_on(fut)
}
```

## yieldnow_future
[仕様を見る](../../../docs/System.Threading/types/TaskCombinatorTypes.md#yieldnow_future)

```rust
use core::future::Future;
use core::pin::Pin;
use core::task::{Context, Poll, Waker};
use dotrs::System::Threading::YieldNow;
use dotrs::prelude::*;

fn yieldnow_example() -> (bool, bool) {
    let mut fut: YieldNow = Task::yield_now();
    let waker = Waker::noop();
    let mut cx = Context::from_waker(waker);

    let first_pending = matches!(Pin::new(&mut fut).poll(&mut cx), Poll::Pending);
    let second_ready = matches!(Pin::new(&mut fut).poll(&mut cx), Poll::Ready(()));
    (first_pending, second_ready)
}
```
