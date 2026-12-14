[サンプル集トップ](../../index.md) > [System.Threading](../index.md) > ThreadHandle ｜ [仕様リファレンスへ戻る](../../../docs/System.Threading/types/ThreadHandle.md)

# ThreadHandle コード例

[`ThreadHandle`](../../../docs/System.Threading/types/ThreadHandle.md) の公開メソッドの Panic-Free なコンパイル可能コード例です。

## join
[仕様を見る](../../../docs/System.Threading/types/ThreadHandle.md#join)

```rust
use dotrs::System::Threading::{Mutex, ThreadHandle, spawn_thread};
use dotrs::prelude::*;

fn join_multiple_threads() -> (bool, usize) {
    let completed = Arc::new(Mutex::new(0usize));
    let mut handles: Vec<ThreadHandle> = Vec::new();

    for _ in 0..3 {
        let counter = Arc::clone(&completed);
        if let Some(handle) = spawn_thread(move || {
            let mut guard = counter.lock();
            *guard += 1;
        }) {
            handles.push(handle);
        }
    }

    let all_joined = handles.into_iter().all(|handle| handle.join());
    (all_joined, *completed.lock())
}
```
