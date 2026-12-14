[サンプル集トップ](../../index.md) > [System.Threading.Channels](../index.md) > ChannelErrors ｜ [仕様リファレンスへ戻る](../../../docs/System.Threading.Channels/types/ChannelErrors.md)

# ChannelErrors コード例

`ChannelSendError<T>`、`ChannelRecvError`、および各送受信 `Future` 型のコンパイル可能なコード例です。

## channel_send_error_into_inner
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelErrors.md#channel_send_error_into_inner)

```rust
use dotrs::System::Threading::Channels::ChannelSendError;
use dotrs::prelude::*;

fn channel_send_error_into_inner_example() -> String {
    let (tx, _rx) = Channel::create_bounded::<String>(1);
    let _ = tx.try_send(String::from("first"));

    match tx.try_send(String::from("retry-payload")) {
        Ok(()) => String::from("sent"),
        Err(err) => err.into_inner(),
    }
}
```

## channel_send_error_as_ref
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelErrors.md#channel_send_error_as_ref)

```rust
use dotrs::System::Threading::Channels::ChannelSendError;

fn channel_send_error_as_ref_example() -> usize {
    let err = ChannelSendError::Closed(String::from("payload"));
    let len = err.as_ref().len();
    let _owned = err.into_inner();
    len
}
```

## channel_send_error_is_full
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelErrors.md#channel_send_error_is_full)

```rust
use dotrs::System::Threading::Channels::ChannelSendError;
use dotrs::prelude::*;

fn channel_send_error_is_full_example() -> bool {
    let (tx, _rx) = Channel::create_bounded::<i32>(1);
    let _ = tx.try_send(1);
    match tx.try_send(2) {
        Err(err) => err.is_full() && !err.is_closed() && !err.is_canceled(),
        Ok(()) => false,
    }
}
```

## channel_send_error_is_closed
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelErrors.md#channel_send_error_is_closed)

```rust
use dotrs::System::Threading::Channels::ChannelSendError;
use dotrs::prelude::*;

fn channel_send_error_is_closed_example() -> bool {
    let (tx, rx) = Channel::create_unbounded::<i32>();
    drop(rx);
    match tx.try_send(1) {
        Err(err) => err.is_closed(),
        Ok(()) => false,
    }
}
```

## channel_send_error_is_canceled
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelErrors.md#channel_send_error_is_canceled)

```rust
use dotrs::System::Threading::Channels::ChannelSendError;

fn channel_send_error_is_canceled_example() -> bool {
    let err = ChannelSendError::Canceled(42);
    err.is_canceled() && err.as_ref() == &42
}
```

## channel_recv_error_is_empty
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelErrors.md#channel_recv_error_is_empty)

```rust
use dotrs::System::Threading::Channels::ChannelRecvError;
use dotrs::prelude::*;

fn channel_recv_error_is_empty_example() -> bool {
    let (_tx, rx) = Channel::create_unbounded::<i32>();
    match rx.try_recv() {
        Err(err) => err.is_empty(),
        Ok(_) => false,
    }
}
```

## channel_recv_error_is_closed
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelErrors.md#channel_recv_error_is_closed)

```rust
use dotrs::System::Threading::Channels::ChannelRecvError;
use dotrs::prelude::*;

fn channel_recv_error_is_closed_example() -> bool {
    let (tx, rx) = Channel::create_unbounded::<i32>();
    drop(tx);
    match rx.try_recv() {
        Err(err) => err.is_closed(),
        Ok(_) => false,
    }
}
```

## channel_recv_error_is_canceled
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelErrors.md#channel_recv_error_is_canceled)

```rust
use dotrs::System::Threading::Channels::ChannelRecvError;
use dotrs::prelude::*;

fn channel_recv_error_is_canceled_example() -> bool {
    let (_tx, rx) = Channel::create_unbounded::<i32>();
    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel();

    match block_on(rx.recv_with_token_async(&token)) {
        Err(err) => err.is_canceled(),
        Ok(_) => false,
    }
}
```

## basic_usage
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelErrors.md)

```rust
use dotrs::System::Threading::Channels::{
    CancellableRecvFuture, CancellableSendFuture, ChannelReceiver, ChannelRecvError,
    ChannelSendError, ChannelSender, RecvFuture, SendFuture,
};
use dotrs::System::Threading::{Either2, Task, block_on};
use dotrs::prelude::*;

fn basic_usage_example() -> String {
    let (tx, rx) = Channel::create_bounded::<i32>(1);
    let _ = tx.try_send(10);

    // SendFuture / RecvFuture は Unpin を実装しており、when_any 等で敗者ドロップしても安全
    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(10);

    let send_fut: CancellableSendFuture<'_, i32> = tx.send_with_token_async(20, &token);
    let recv_fut: CancellableRecvFuture<'_, i32> = rx.recv_with_token_async(&token);
    let _plain_send: fn(&ChannelSender<i32>) -> SendFuture<'_, i32> = |s| s.send_async(0);
    let _plain_recv: fn(&ChannelReceiver<i32>) -> RecvFuture<'_, i32> = |r| r.recv_async();

    let race = block_on(Task::when_any(send_fut, async move {
        let first = rx.try_recv();
        let next = recv_fut.await;
        (first, next)
    }));

    match race {
        Either2::First(Ok(())) => String::from("send completed first"),
        Either2::First(Err(ChannelSendError::Canceled(v))) => {
            format!("send canceled, recovered={v}")
        }
        Either2::First(Err(err)) => format!("send error: {err}"),
        Either2::Second((first, Err(ChannelRecvError::Canceled))) => {
            format!("first={first:?}, next=canceled")
        }
        Either2::Second((first, next)) => format!("first={first:?}, next={next:?}"),
    }
}
```
