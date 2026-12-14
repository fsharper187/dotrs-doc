[サンプル集トップ](../index.md) > [System.Threading](./index.md) > Condvar ｜ [仕様リファレンスへ戻る](../../docs/System.Threading/Condvar.md)

# Condvar コード例

[`Condvar`](../../docs/System.Threading/Condvar.md) の全公開メソッドの Panic-Free なコンパイル可能コード例です。

## new
[仕様を見る](../../docs/System.Threading/Condvar.md#new)

```rust
use dotrs::System::Threading::{Condvar, Mutex};

static READY_FLAG: Mutex<bool> = Mutex::new(false);
static READY_CVAR: Condvar = Condvar::new();

fn reset_ready() {
    *READY_FLAG.lock() = false;
    READY_CVAR.notify_all();
}
```

## wait
[仕様を見る](../../docs/System.Threading/Condvar.md#wait)

```rust
use dotrs::System::Threading::{Condvar, Mutex, sleep_ms, spawn_thread};
use dotrs::prelude::*;

fn wait_for_signal_example() -> bool {
    let pair = Arc::new((Mutex::new(false), Condvar::new()));
    let worker_pair = Arc::clone(&pair);

    let handle = spawn_thread(move || {
        sleep_ms(10);
        let (lock, cvar) = &*worker_pair;
        let mut ready = lock.lock();
        *ready = true;
        cvar.notify_one();
    });

    let (lock, cvar) = &*pair;
    let mut ready = lock.lock();
    while !*ready {
        ready = cvar.wait(ready);
    }

    let joined = handle.is_some_and(|h| h.join());
    joined && *ready
}
```

## wait_timeout
[仕様を見る](../../docs/System.Threading/Condvar.md#wait_timeout)

```rust
use core::time::Duration;
use dotrs::System::Threading::{Condvar, Mutex};
use dotrs::prelude::*;

fn wait_timeout_example() -> bool {
    let pair = Arc::new((Mutex::new(false), Condvar::new()));
    let (lock, cvar) = &*pair;

    let guard = lock.lock();
    let (guard, result) = cvar.wait_timeout(guard, Duration::from_millis(10));

    // 誰も notify していないためタイムアウトして戻る
    !*guard && result.timed_out()
}
```

## notify_one
[仕様を見る](../../docs/System.Threading/Condvar.md#notify_one)

```rust
use dotrs::System::Threading::{Condvar, Mutex, spawn_thread};
use dotrs::prelude::*;

fn producer_notify_one_example() -> Option<i32> {
    let queue = Arc::new((Mutex::new(None::<i32>), Condvar::new()));
    let producer_ref = Arc::clone(&queue);

    let handle = spawn_thread(move || {
        let (lock, cvar) = &*producer_ref;
        let mut slot = lock.lock();
        *slot = Some(99);
        cvar.notify_one();
    });

    let (lock, cvar) = &*queue;
    let mut slot = lock.lock();
    while slot.is_none() {
        slot = cvar.wait(slot);
    }

    let value = *slot;
    drop(slot);
    if let Some(h) = handle {
        let _ = h.join();
    }
    value
}
```

## notify_all
[仕様を見る](../../docs/System.Threading/Condvar.md#notify_all)

```rust
use dotrs::System::Threading::{Condvar, Mutex, spawn_thread};
use dotrs::prelude::*;

fn broadcast_start_example() -> usize {
    let gate = Arc::new((Mutex::new(false), Condvar::new()));
    let done = Arc::new(Mutex::new(0usize));
    let mut handles = Vec::new();

    for _ in 0..3 {
        let g = Arc::clone(&gate);
        let d = Arc::clone(&done);
        if let Some(h) = spawn_thread(move || {
            let (lock, cvar) = &*g;
            let mut started = lock.lock();
            while !*started {
                started = cvar.wait(started);
            }
            drop(started);
            *d.lock() += 1;
        }) {
            handles.push(h);
        }
    }

    {
        let (lock, cvar) = &*gate;
        let mut started = lock.lock();
        *started = true;
        cvar.notify_all();
    }

    for h in handles {
        let _ = h.join();
    }
    *done.lock()
}
```
