[サンプル集トップ](../index.md) > [System.Threading](./index.md) > Thread ｜ [仕様リファレンスへ戻る](../../docs/System.Threading/Thread.md)

# Thread コード例

[`spawn_thread`](../../docs/System.Threading/Thread.md#spawn_thread)・[`current_thread_id`](../../docs/System.Threading/Thread.md#current_thread_id)・[`sleep`](../../docs/System.Threading/Thread.md#sleep)・[`sleep_ms`](../../docs/System.Threading/Thread.md#sleep_ms) の Panic-Free なコンパイル可能コード例です。

## spawn_thread
[仕様を見る](../../docs/System.Threading/Thread.md#spawn_thread)

```rust
use dotrs::System::Threading::{Mutex, spawn_thread};
use dotrs::prelude::*;

fn spawn_and_join_example() -> bool {
    let result = Arc::new(Mutex::new(0i32));
    let shared = Arc::clone(&result);

    let Some(handle) = spawn_thread(move || {
        let mut guard = shared.lock();
        *guard = 42;
    }) else {
        return false;
    };

    let joined = handle.join();
    joined && *result.lock() == 42
}
```

## current_thread_id
[仕様を見る](../../docs/System.Threading/Thread.md#current_thread_id)

```rust
use dotrs::System::Threading::{Mutex, current_thread_id, spawn_thread};
use dotrs::prelude::*;

fn compare_thread_ids() -> bool {
    let main_tid = current_thread_id();
    let worker_tid = Arc::new(Mutex::new(0u64));
    let shared = Arc::clone(&worker_tid);

    if let Some(handle) = spawn_thread(move || {
        *shared.lock() = current_thread_id();
    }) {
        let joined = handle.join();
        let child_tid = *worker_tid.lock();
        return joined && main_tid != 0 && child_tid != 0 && main_tid != child_tid;
    }

    false
}
```

## sleep
[仕様を見る](../../docs/System.Threading/Thread.md#sleep)

```rust
use dotrs::System::Threading::sleep;
use dotrs::prelude::*;

fn sleep_with_timespan() {
    // 負値やゼロは待機せず即座に戻る
    sleep(TimeSpan::from_millis(-10));
    sleep(TimeSpan::ZERO);

    // 25 ミリ秒だけスレッドを休止する
    sleep(TimeSpan::from_millis(25));
}
```

## sleep_ms
[仕様を見る](../../docs/System.Threading/Thread.md#sleep_ms)

```rust
use dotrs::System::Threading::sleep_ms;

fn sleep_millis_example() {
    // 現在のスレッドを 10 ミリ秒休止する
    sleep_ms(10);
}
```
