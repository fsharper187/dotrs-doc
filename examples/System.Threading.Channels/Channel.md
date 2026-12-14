[サンプル集トップ](../index.md) > [System.Threading.Channels](./index.md) > Channel ｜ [仕様リファレンスへ戻る](../../docs/System.Threading.Channels/Channel.md)

# Channel コード例

`Channel` の全 3 公開メソッドのコンパイル可能なコード例です。

## create_unbounded
[仕様を見る](../../docs/System.Threading.Channels/Channel.md#create_unbounded)

```rust
use dotrs::System::Threading::{Task, block_on};
use dotrs::prelude::*;

fn create_unbounded_example() -> Vec<i32> {
    let (tx, rx) = Channel::create_unbounded::<i32>();
    let tx_clone = tx.clone();

    let producer1 = Task::run(move || {
        let _ = tx.try_send(10);
    });
    let producer2 = Task::run(move || {
        let _ = tx_clone.try_send(20);
    });

    block_on(async move {
        Task::when_all(producer1, producer2).await;
        let mut items = Vec::new();
        while let Ok(v) = rx.recv_async().await {
            items.push(v);
        }
        items
    })
}
```

## create_bounded
[仕様を見る](../../docs/System.Threading.Channels/Channel.md#create_bounded)

```rust
use dotrs::System::Threading::{Task, block_on};
use dotrs::prelude::*;

fn create_bounded_example() -> (Option<usize>, Option<i32>) {
    let (tx, rx) = Channel::create_bounded::<i32>(2);
    let cap = tx.capacity();

    let _ = tx.try_send(1);
    let _ = tx.try_send(2);

    // 満杯状態で send_async を行い、別タスクからの受信で空きができてから完了する
    let (send_res, first) = block_on(Task::when_all(tx.send_async(3), async move {
        Task::delay(10).await;
        rx.recv_async().await
    }));

    let sent_ok = send_res.is_ok();
    let _ = sent_ok;
    (cap, first.ok())
}
```

## create_bounded_with_options
[仕様を見る](../../docs/System.Threading.Channels/Channel.md#create_bounded_with_options)

```rust
use dotrs::System::Threading::Channels::{BoundedChannelFullMode, BoundedChannelOptions};
use dotrs::prelude::*;

fn create_bounded_with_options_example() -> Vec<i32> {
    let options = BoundedChannelOptions::new(2).with_full_mode(BoundedChannelFullMode::DropOldest);
    let (tx, rx) = Channel::create_bounded_with_options::<i32>(options);

    // 容量 2 に 3 件送信すると最古の 1 が破棄され、[2, 3] が残る
    let _ = tx.try_send(1);
    let _ = tx.try_send(2);
    let _ = tx.try_send(3);

    let mut out = Vec::new();
    while let Ok(v) = rx.try_recv() {
        out.push(v);
    }
    out
}
```
