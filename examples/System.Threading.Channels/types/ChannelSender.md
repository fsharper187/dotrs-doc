[サンプル集トップ](../../index.md) > [System.Threading.Channels](../index.md) > ChannelSender ｜ [仕様リファレンスへ戻る](../../../docs/System.Threading.Channels/types/ChannelSender.md)

# ChannelSender コード例

`ChannelSender<T>` の全 8 公開メソッドのコンパイル可能なコード例です。

## try_send
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelSender.md#try_send)

```rust
use dotrs::System::Threading::Channels::ChannelSendError;
use dotrs::prelude::*;

fn try_send_example() -> Result<String, &'static str> {
    let (tx, rx) = Channel::create_bounded::<String>(1);
    let _ = tx.try_send(String::from("first"));

    // 満杯時は未送信の String をそのまま回収できる
    let recovered = match tx.try_send(String::from("second")) {
        Ok(()) => String::from("sent"),
        Err(ChannelSendError::Full(item)) => item,
        Err(ChannelSendError::Closed(item)) => item,
        Err(ChannelSendError::Canceled(item)) => item,
    };

    let _ = rx.try_recv();
    Ok(recovered)
}
```

## send_async
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelSender.md#send_async)

```rust
use dotrs::System::Threading::{Task, block_on};
use dotrs::prelude::*;

fn send_async_example() -> bool {
    let (tx, rx) = Channel::create_bounded::<i32>(1);
    let _ = tx.try_send(10);

    let (send_res, recv_res) = block_on(Task::when_all(tx.send_async(20), async move {
        Task::delay(10).await;
        let a = rx.recv_async().await;
        let b = rx.recv_async().await;
        (a, b)
    }));

    send_res.is_ok() && recv_res == (Ok(10), Ok(20))
}
```

## send_with_token_async
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelSender.md#send_with_token_async)

```rust
use dotrs::System::Threading::Channels::ChannelSendError;
use dotrs::prelude::*;

fn send_with_token_async_example() -> Option<String> {
    let (tx, _rx) = Channel::create_bounded::<String>(1);
    let _ = tx.try_send(String::from("occupied"));

    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(10);

    match block_on(tx.send_with_token_async(String::from("unsent"), &token)) {
        Ok(()) => None,
        Err(ChannelSendError::Canceled(item)) => Some(item),
        Err(err) => Some(err.into_inner()),
    }
}
```

## close
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelSender.md#close)

```rust
use dotrs::System::Threading::Channels::ChannelSendError;
use dotrs::prelude::*;

fn close_example() -> (bool, bool, bool) {
    let (tx, rx) = Channel::create_unbounded::<i32>();
    let _ = tx.try_send(42);

    let first_close = tx.close();
    let second_close = tx.close();
    let send_after_close = matches!(tx.try_send(99), Err(ChannelSendError::Closed(99)));
    let remaining = rx.try_recv().ok();
    let _ = remaining;

    (first_close, !second_close, send_after_close)
}
```

## is_closed
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelSender.md#is_closed)

```rust
use dotrs::prelude::*;

fn is_closed_example() -> (bool, bool) {
    let (tx, rx) = Channel::create_unbounded::<i32>();
    let before = tx.is_closed();
    drop(rx);
    let after_receiver_drop = tx.is_closed();
    (before, after_receiver_drop)
}
```

## len
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelSender.md#len)

```rust
use dotrs::prelude::*;

fn len_example() -> usize {
    let (tx, _rx) = Channel::create_unbounded::<i32>();
    let _ = tx.try_send(1);
    let _ = tx.try_send(2);
    let _ = tx.try_send(3);
    tx.len()
}
```

## is_empty
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelSender.md#is_empty)

```rust
use dotrs::prelude::*;

fn is_empty_example() -> (bool, bool) {
    let (tx, rx) = Channel::create_unbounded::<i32>();
    let empty_initial = tx.is_empty();
    let _ = tx.try_send(1);
    let empty_after_send = tx.is_empty();
    let _ = rx.try_recv();
    (empty_initial, empty_after_send)
}
```

## capacity
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelSender.md#capacity)

```rust
use dotrs::prelude::*;

fn capacity_example() -> (Option<usize>, Option<usize>, Option<usize>) {
    let (utx, _urx) = Channel::create_unbounded::<i32>();
    let (btx, _brx) = Channel::create_bounded::<i32>(8);
    let (ztx, _zrx) = Channel::create_bounded::<i32>(0);
    (utx.capacity(), btx.capacity(), ztx.capacity())
}
```
