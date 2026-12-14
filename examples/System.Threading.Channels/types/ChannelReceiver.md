[サンプル集トップ](../../index.md) > [System.Threading.Channels](../index.md) > ChannelReceiver ｜ [仕様リファレンスへ戻る](../../../docs/System.Threading.Channels/types/ChannelReceiver.md)

# ChannelReceiver コード例

`ChannelReceiver<T>` の全 8 公開メソッドのコンパイル可能なコード例です。

## try_recv
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelReceiver.md#try_recv)

```rust
use dotrs::System::Threading::Channels::ChannelRecvError;
use dotrs::prelude::*;

fn try_recv_example() -> (Result<i32, ChannelRecvError>, Result<i32, ChannelRecvError>, Result<i32, ChannelRecvError>) {
    let (tx, rx) = Channel::create_unbounded::<i32>();
    let _ = tx.try_send(10);

    let first = rx.try_recv();
    let empty_now = rx.try_recv();
    drop(tx);
    let closed_now = rx.try_recv();

    (first, empty_now, closed_now)
}
```

## recv_async
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelReceiver.md#recv_async)

```rust
use dotrs::System::Threading::{Task, block_on};
use dotrs::prelude::*;

fn recv_async_example() -> Vec<i32> {
    let (tx, rx) = Channel::create_unbounded::<i32>();

    let producer = Task::run(move || {
        for v in [100, 200, 300] {
            let _ = tx.try_send(v);
        }
        // 最後の tx がドロップされるとチャネルは自動クローズされる
    });

    block_on(async move {
        let mut collected = Vec::new();
        while let Ok(v) = rx.recv_async().await {
            collected.push(v);
        }
        producer.await;
        collected
    })
}
```

## recv_with_token_async
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelReceiver.md#recv_with_token_async)

```rust
use dotrs::System::Threading::Channels::ChannelRecvError;
use dotrs::prelude::*;

fn recv_with_token_async_example() -> bool {
    let (_tx, rx) = Channel::create_unbounded::<i32>();
    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(10);

    matches!(
        block_on(rx.recv_with_token_async(&token)),
        Err(ChannelRecvError::Canceled)
    )
}
```

## close
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelReceiver.md#close)

```rust
use dotrs::System::Threading::Channels::ChannelSendError;
use dotrs::prelude::*;

fn close_example() -> (bool, Option<i32>, bool) {
    let (tx, rx) = Channel::create_unbounded::<i32>();
    let _ = tx.try_send(7);

    // 受信側からクローズしても、既に入っている 7 は取り出せる
    let newly_closed = rx.close();
    let item = rx.try_recv().ok();
    let tx_blocked = matches!(tx.try_send(8), Err(ChannelSendError::Closed(8)));

    (newly_closed, item, tx_blocked)
}
```

## is_closed
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelReceiver.md#is_closed)

```rust
use dotrs::prelude::*;

fn is_closed_example() -> (bool, bool) {
    let (tx, rx) = Channel::create_unbounded::<i32>();
    let before = rx.is_closed();
    drop(tx);
    let after_sender_drop = rx.is_closed();
    (before, after_sender_drop)
}
```

## len
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelReceiver.md#len)

```rust
use dotrs::prelude::*;

fn len_example() -> (usize, usize) {
    let (tx, rx) = Channel::create_unbounded::<i32>();
    let _ = tx.try_send(1);
    let _ = tx.try_send(2);
    let before_recv = rx.len();
    let _ = rx.try_recv();
    let after_recv = rx.len();
    (before_recv, after_recv)
}
```

## is_empty
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelReceiver.md#is_empty)

```rust
use dotrs::prelude::*;

fn is_empty_example() -> (bool, bool) {
    let (tx, rx) = Channel::create_unbounded::<i32>();
    let empty_before = rx.is_empty();
    let _ = tx.try_send(42);
    let empty_after = rx.is_empty();
    (empty_before, empty_after)
}
```

## capacity
[仕様を見る](../../../docs/System.Threading.Channels/types/ChannelReceiver.md#capacity)

```rust
use dotrs::prelude::*;

fn capacity_example() -> (Option<usize>, Option<usize>) {
    let (_utx, urx) = Channel::create_unbounded::<i32>();
    let (_btx, brx) = Channel::create_bounded::<i32>(16);
    (urx.capacity(), brx.capacity())
}
```
