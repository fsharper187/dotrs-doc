[サンプル集トップ](../index.md) > [System.Threading](./index.md) > CancellationTokenSource ｜ [仕様リファレンスへ戻る](../../docs/System.Threading/CancellationTokenSource.md)

# CancellationTokenSource コード例

[`CancellationTokenSource`](../../docs/System.Threading/CancellationTokenSource.md) の全公開メソッドの Panic-Free なコンパイル可能コード例です。

## new
[仕様を見る](../../docs/System.Threading/CancellationTokenSource.md#new)

```rust
use dotrs::prelude::*;

fn new_example() -> bool {
    let cts = CancellationTokenSource::new();
    let default_cts = CancellationTokenSource::default();
    !cts.is_cancellation_requested() && !default_cts.is_cancellation_requested()
}
```

## create_linked
[仕様を見る](../../docs/System.Threading/CancellationTokenSource.md#create_linked)

```rust
use dotrs::prelude::*;

fn create_linked_example() -> (bool, bool, bool) {
    let parent1 = CancellationTokenSource::new();
    let parent2 = CancellationTokenSource::new();
    let tokens = [parent1.token(), parent2.token(), CancellationToken::none()];

    let linked = CancellationTokenSource::create_linked(&tokens);
    let before = linked.is_cancellation_requested();

    // 親の一方をキャンセルすると子へ伝播する（もう一方の親には影響しない）
    parent2.cancel();
    let child_cancelled = linked.is_cancellation_requested();
    let parent1_alive = !parent1.is_cancellation_requested();

    (before, child_cancelled, parent1_alive)
}
```

## create_linked2
[仕様を見る](../../docs/System.Threading/CancellationTokenSource.md#create_linked2)

```rust
use dotrs::prelude::*;

fn create_linked2_example() -> (bool, bool) {
    let first = CancellationTokenSource::new();
    let second = CancellationTokenSource::new();
    let linked = CancellationTokenSource::create_linked2(&first.token(), &second.token());

    // 子のキャンセルは親へ逆伝播しない
    linked.cancel();
    let child_cancelled = linked.is_cancellation_requested();
    let parents_alive = !first.is_cancellation_requested() && !second.is_cancellation_requested();

    (child_cancelled, parents_alive)
}
```

## token
[仕様を見る](../../docs/System.Threading/CancellationTokenSource.md#token)

```rust
use dotrs::System::Threading::OperationCanceledError;
use dotrs::prelude::*;

fn token_example() -> Result<(), OperationCanceledError> {
    let cts = CancellationTokenSource::new();
    let token: CancellationToken = cts.token();
    token.check()?;
    cts.cancel();
    token.check()
}
```

## is_cancellation_requested
[仕様を見る](../../docs/System.Threading/CancellationTokenSource.md#is_cancellation_requested)

```rust
use dotrs::prelude::*;

fn is_cancellation_requested_example() -> (bool, bool) {
    let cts = CancellationTokenSource::new();
    let before = cts.is_cancellation_requested();
    cts.cancel();
    let after = cts.is_cancellation_requested();
    (before, after)
}
```

## cancel
[仕様を見る](../../docs/System.Threading/CancellationTokenSource.md#cancel)

```rust
use dotrs::prelude::*;

fn cancel_example() -> bool {
    let cts = CancellationTokenSource::new();
    let token = cts.token();

    let worker = Task::run(move || {
        dotrs::System::Threading::sleep_ms(10);
        cts.cancel();
    });

    block_on(Task::when_all(token.cancelled(), worker));
    token.is_cancellation_requested()
}
```

## cancel_after_ms
[仕様を見る](../../examples/System.Threading/CancellationTokenSource.md#cancel_after_ms)

```rust
use dotrs::System::Threading::OperationCanceledError;
use dotrs::prelude::*;

fn cancel_after_ms_example() -> Result<(), OperationCanceledError> {
    let cts = CancellationTokenSource::new();
    let token = cts.token();

    // 15 ミリ秒後に自動でキャンセルを発行する
    cts.cancel_after_ms(15);

    block_on(Task::delay_with_token(1000, &token))
}
```
