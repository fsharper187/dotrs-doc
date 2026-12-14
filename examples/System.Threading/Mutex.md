[サンプル集トップ](../index.md) > [System.Threading](./index.md) > Mutex ｜ [仕様リファレンスへ戻る](../../docs/System.Threading/Mutex.md)

# Mutex コード例

[`Mutex<T>`](../../docs/System.Threading/Mutex.md) の全公開メソッドの Panic-Free なコンパイル可能コード例です。

## new
[仕様を見る](../../docs/System.Threading/Mutex.md#new)

```rust
use dotrs::prelude::*;

static GLOBAL_COUNTER: Mutex<u64> = Mutex::new(0);

fn static_mutex_example() -> u64 {
    let mut guard = GLOBAL_COUNTER.lock();
    *guard += 1;
    *guard
}
```

## lock
[仕様を見る](../../docs/System.Threading/Mutex.md#lock)

```rust
use dotrs::System::Threading::spawn_thread;
use dotrs::prelude::*;

fn concurrent_increment_example() -> u32 {
    let counter = Arc::new(Mutex::new(0u32));
    let mut handles = Vec::new();

    for _ in 0..4 {
        let shared = Arc::clone(&counter);
        if let Some(h) = spawn_thread(move || {
            let mut guard = shared.lock();
            *guard += 10;
        }) {
            handles.push(h);
        }
    }

    for h in handles {
        let _ = h.join();
    }

    *counter.lock()
}
```

## try_lock
[仕様を見る](../../docs/System.Threading/Mutex.md#try_lock)

```rust
use dotrs::prelude::*;

fn try_lock_example() -> (bool, Option<i32>) {
    let mtx = Mutex::new(100i32);

    let first_guard = mtx.lock();
    // すでにロック保持中のため try_lock はブロックせず None を返す
    let contended = mtx.try_lock().is_none();
    drop(first_guard);

    // 解放後は try_lock で即座に取得できる
    let updated = mtx.try_lock().map(|mut g| {
        *g += 23;
        *g
    });

    (contended, updated)
}
```
