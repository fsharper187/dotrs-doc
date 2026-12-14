[サンプル集トップ](../../index.md) > [System.Threading](../index.md) > CancellationToken ｜ [仕様リファレンスへ戻る](../../../docs/System.Threading/types/CancellationToken.md)

# CancellationToken コード例

[`CancellationToken`](../../../docs/System.Threading/types/CancellationToken.md) の全公開メソッドの Panic-Free なコンパイル可能コード例です。

## none
[仕様を見る](../../../docs/System.Threading/types/CancellationToken.md#none)

```rust
use dotrs::prelude::*;

fn none_example() -> bool {
    let token = CancellationToken::none();
    !token.can_be_canceled() && !token.is_cancellation_requested()
}
```

## can_be_canceled
[仕様を見る](../../../docs/System.Threading/types/CancellationToken.md#can_be_canceled)

```rust
use dotrs::prelude::*;

fn can_be_canceled_example() -> (bool, bool) {
    let empty = CancellationToken::default();
    let cts = CancellationTokenSource::new();
    let active = cts.token();

    (empty.can_be_canceled(), active.can_be_canceled())
}
```

## is_cancellation_requested
[仕様を見る](../../../docs/System.Threading/types/CancellationToken.md#is_cancellation_requested)

```rust
use dotrs::prelude::*;

fn is_cancellation_requested_example() -> (bool, bool) {
    let cts = CancellationTokenSource::new();
    let token = cts.token();

    let before = token.is_cancellation_requested();
    cts.cancel();
    let after = token.is_cancellation_requested();

    (before, after)
}
```

## check
[仕様を見る](../../../docs/System.Threading/types/CancellationToken.md#check)

```rust
use dotrs::System::Threading::OperationCanceledError;
use dotrs::prelude::*;

fn step_work(token: &CancellationToken) -> Result<u32, OperationCanceledError> {
    let mut total = 0u32;
    for i in 1..=5 {
        token.check()?;
        total += i;
    }
    Ok(total)
}

fn check_example() -> (Result<u32, OperationCanceledError>, Result<u32, OperationCanceledError>) {
    let cts = CancellationTokenSource::new();
    let ok_res = step_work(&cts.token());

    cts.cancel();
    let cancel_res = step_work(&cts.token());

    (ok_res, cancel_res)
}
```

## cancelled
[仕様を見る](../../../docs/System.Threading/types/CancellationToken.md#cancelled)

```rust
use dotrs::System::Threading::Either2;
use dotrs::prelude::*;

fn cancelled_example() -> bool {
    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(10);

    let outcome = block_on(Task::when_any(token.cancelled(), Task::delay(1000)));
    matches!(outcome, Either2::First(()))
}
```
