[サンプル集トップ](../../index.md) > [System.Threading](../index.md) > OperationCanceledError ｜ [仕様リファレンスへ戻る](../../../docs/System.Threading/types/OperationCanceledError.md)

# OperationCanceledError コード例

[`OperationCanceledError`](../../../docs/System.Threading/types/OperationCanceledError.md#operationcancelederror_usage) および [`CancelledFuture`](../../../docs/System.Threading/types/OperationCanceledError.md#cancelledfuture_poll) の Panic-Free なコンパイル可能コード例です。

## operationcancelederror_usage
[仕様を見る](../../../docs/System.Threading/types/OperationCanceledError.md#operationcancelederror_usage)

```rust
use dotrs::System::Threading::OperationCanceledError;
use dotrs::prelude::*;

fn cancel_to_io_result(token: &CancellationToken) -> IoResult<()> {
    // OperationCanceledError は ? 演算子で IoError (IoErrorKind::OperationCanceled) へ変換できる
    token.check()?;
    Ok(())
}

fn operationcancelederror_example() -> (String, IoErrorKind) {
    let cts = CancellationTokenSource::new();
    cts.cancel();

    let display = format!("{}", OperationCanceledError);
    let kind = match cancel_to_io_result(&cts.token()) {
        Ok(()) => IoErrorKind::Other,
        Err(err) => err.kind(),
    };

    (display, kind)
}
```

## cancelledfuture_poll
[仕様を見る](../../../docs/System.Threading/types/OperationCanceledError.md#cancelledfuture_poll)

```rust
use dotrs::System::Threading::CancelledFuture;
use dotrs::prelude::*;

fn cancelledfuture_example() -> bool {
    let cts = CancellationTokenSource::new();
    let token = cts.token();

    let fut: CancelledFuture = token.cancelled();
    cts.cancel_after_ms(10);

    block_on(fut);
    token.is_cancellation_requested()
}
```
