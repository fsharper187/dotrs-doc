[サンプル集トップ](../index.md) > [System.Diagnostics](./index.md) > ShutdownSignal ｜ [仕様リファレンスへ戻る](../../docs/System.Diagnostics/ShutdownSignal.md)

# ShutdownSignal コード例

`ShutdownSignal` の全 8 公開メソッドのコンパイル可能なコード例です。

## install
[仕様を見る](../../docs/System.Diagnostics/ShutdownSignal.md#install)

```rust
use dotrs::prelude::*;

fn install_example() -> IoResult<()> {
    ShutdownSignal::install()?;
    ShutdownSignal::install()?;
    Ok(())
}
```

## is_requested
[仕様を見る](../../docs/System.Diagnostics/ShutdownSignal.md#is_requested)

```rust
use dotrs::prelude::*;

fn is_requested_example() -> bool {
    if ShutdownSignal::is_requested() {
        return true;
    }
    false
}
```

## trigger
[仕様を見る](../../docs/System.Diagnostics/ShutdownSignal.md#trigger)

```rust
use dotrs::prelude::*;

fn trigger_example() -> bool {
    ShutdownSignal::trigger();
    ShutdownSignal::is_requested()
}
```

## wait
[仕様を見る](../../docs/System.Diagnostics/ShutdownSignal.md#wait)

```rust
use dotrs::prelude::*;
use dotrs::System::Threading;

fn wait_example() -> IoResult<()> {
    let _worker = Threading::spawn_thread(|| {
        Threading::sleep(TimeSpan::from_millis(20));
        ShutdownSignal::trigger();
    });
    ShutdownSignal::wait()
}
```

## wait_timeout
[仕様を見る](../../docs/System.Diagnostics/ShutdownSignal.md#wait_timeout)

```rust
use dotrs::prelude::*;

fn wait_timeout_example() -> IoResult<bool> {
    let signaled = ShutdownSignal::wait_timeout(TimeSpan::from_millis(10))?;
    Ok(signaled)
}
```

## wait_async
[仕様を見る](../../docs/System.Diagnostics/ShutdownSignal.md#wait_async)

```rust
use dotrs::prelude::*;

async fn wait_async_example() -> IoResult<()> {
    ShutdownSignal::wait_async().await
}
```

## wait_with_token_async
[仕様を見る](../../docs/System.Diagnostics/ShutdownSignal.md#wait_with_token_async)

```rust
use dotrs::prelude::*;

async fn wait_with_token_async_example() -> bool {
    let cts = CancellationTokenSource::new();
    cts.cancel_after_ms(15);
    match ShutdownSignal::wait_with_token_async(&cts.token()).await {
        Ok(()) => true,
        Err(err) => err.kind() == IoErrorKind::OperationCanceled,
    }
}
```

## cancellation_token
[仕様を見る](../../docs/System.Diagnostics/ShutdownSignal.md#cancellation_token)

```rust
use dotrs::prelude::*;

async fn cancellation_token_example() -> IoResult<()> {
    let shutdown_token = ShutdownSignal::cancellation_token()?;
    let linked = CancellationTokenSource::create_linked(&[shutdown_token]);
    let linked_token = linked.token();

    ShutdownSignal::trigger();
    linked_token.cancelled().await;
    Ok(())
}
```
