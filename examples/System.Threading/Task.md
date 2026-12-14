[サンプル集トップ](../index.md) > [System.Threading](./index.md) > Task ｜ [仕様リファレンスへ戻る](../../docs/System.Threading/Task.md)

# Task コード例

[`block_on`](../../docs/System.Threading/Task.md#block_on) および [`Task`](../../docs/System.Threading/Task.md) の全公開メソッドの Panic-Free なコンパイル可能コード例です。

## block_on
[仕様を見る](../../docs/System.Threading/Task.md#block_on)

```rust
use dotrs::prelude::*;

async fn compute_sum(a: i32, b: i32) -> i32 {
    Task::delay(5).await;
    a + b
}

fn block_on_example() -> i32 {
    block_on(compute_sum(19, 23))
}
```

## try_run
[仕様を見る](../../docs/System.Threading/Task.md#try_run)

```rust
use dotrs::prelude::*;

fn try_run_example() -> Option<i32> {
    let task = Task::try_run(|| 7 * 8)?;
    Some(block_on(task))
}
```

## run
[仕様を見る](../../docs/System.Threading/Task.md#run)

```rust
use dotrs::prelude::*;

fn run_example() -> i32 {
    block_on(async {
        let work = Task::run(|| {
            let mut acc = 0i32;
            for i in 1..=10 {
                acc += i;
            }
            acc
        });
        work.await
    })
}
```

## yield_now
[仕様を見る](../../docs/System.Threading/Task.md#yield_now)

```rust
use dotrs::prelude::*;

fn yield_now_example() -> Vec<u8> {
    let trace = Arc::new(Mutex::new(Vec::new()));
    let t1 = Arc::clone(&trace);
    let t2 = Arc::clone(&trace);

    block_on(Task::when_all(
        async move {
            t1.lock().push(1);
            Task::yield_now().await;
            t1.lock().push(3);
        },
        async move {
            t2.lock().push(2);
            Task::yield_now().await;
            t2.lock().push(4);
        },
    ));

    trace.lock().clone()
}
```

## with_timeout
[仕様を見る](../../docs/System.Threading/Task.md#with_timeout)

```rust
use core::time::Duration;
use dotrs::System::Threading::TimeoutError;
use dotrs::prelude::*;

fn with_timeout_example() -> (Result<i32, TimeoutError>, Result<i32, TimeoutError>) {
    block_on(async {
        let fast = Task::with_timeout(Duration::from_millis(200), async {
            Task::delay(5).await;
            100
        })
        .await;

        let slow = Task::with_timeout(Duration::from_millis(10), async {
            Task::delay(500).await;
            200
        })
        .await;

        (fast, slow)
    })
}
```

## with_timeout_ms
[仕様を見る](../../docs/System.Threading/Task.md#with_timeout_ms)

```rust
use dotrs::System::Threading::TimeoutError;
use dotrs::prelude::*;

fn with_timeout_ms_example() -> Result<i32, TimeoutError> {
    block_on(Task::with_timeout_ms(0, async {
        // 初回 poll で即座に完了できるため 0ms でも Ok(77) が返る
        77
    }))
}
```

## delay
[仕様を見る](../../docs/System.Threading/Task.md#delay)

```rust
use dotrs::prelude::*;

fn delay_example() {
    block_on(async {
        // 0ms は即座に完了する
        Task::delay(0).await;
        // 15ms 非同期で待機する
        Task::delay(15).await;
    });
}
```

## delay_with_token
[仕様を見る](../../docs/System.Threading/Task.md#delay_with_token)

```rust
use dotrs::System::Threading::OperationCanceledError;
use dotrs::prelude::*;

fn delay_with_token_example() -> Result<(), OperationCanceledError> {
    let cts = CancellationTokenSource::new();
    let token = cts.token();
    cts.cancel_after_ms(10);

    // 1000ms の待機が 10ms 後のキャンセルで中断され Err(OperationCanceledError) を返す
    block_on(Task::delay_with_token(1000, &token))
}
```

## when_all
[仕様を見る](../../docs/System.Threading/Task.md#when_all)

```rust
use dotrs::prelude::*;

fn when_all_example() -> (i32, &'static str) {
    block_on(Task::when_all(
        async {
            Task::delay(10).await;
            42
        },
        async {
            Task::delay(5).await;
            "done"
        },
    ))
}
```

## when_all_vec
[仕様を見る](../../docs/System.Threading/Task.md#when_all_vec)

```rust
use dotrs::prelude::*;

fn when_all_vec_example() -> Vec<i32> {
    let futures = vec![
        Task::run(|| 10),
        Task::run(|| 20),
        Task::run(|| 30),
    ];

    // 完了順にかかわらず入力順 [10, 20, 30] で結果が返る
    block_on(Task::when_all_vec(futures))
}
```

## when_any
[仕様を見る](../../docs/System.Threading/Task.md#when_any)

```rust
use dotrs::System::Threading::Either2;
use dotrs::prelude::*;

fn when_any_example() -> &'static str {
    let winner = block_on(Task::when_any(
        async {
            Task::delay(500).await;
            100i32
        },
        async {
            Task::delay(10).await;
            "second-won"
        },
    ));

    match winner {
        Either2::First(_) => "first",
        Either2::Second(msg) => msg,
    }
}
```

## when_any_vec
[仕様を見る](../../docs/System.Threading/Task.md#when_any_vec)

```rust
use dotrs::prelude::*;

fn when_any_vec_example() -> Option<(usize, i32)> {
    let futures = vec![
        async {
            Task::delay(500).await;
            1
        },
        async {
            Task::delay(10).await;
            2
        },
        async {
            Task::delay(500).await;
            3
        },
    ];

    // インデックス 1 のタスクが最初に完了し Some((1, 2)) を返す（敗者は即座に破棄）
    block_on(Task::when_any_vec(futures))
}
```
