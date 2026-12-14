[サンプル集トップ](../../index.md) > [System.Threading](../index.md) > MutexGuard ｜ [仕様リファレンスへ戻る](../../../docs/System.Threading/types/MutexGuard.md)

# MutexGuard コード例

[`MutexGuard<'a, T>`](../../../docs/System.Threading/types/MutexGuard.md) の基本的な取得・更新・`Drop` 解放および [`Condvar`](../../../docs/System.Threading/Condvar.md) での利用例です。

## basic_usage
[仕様を見る](../../../docs/System.Threading/types/MutexGuard.md)

```rust
use core::time::Duration;
use dotrs::System::Threading::{Condvar, Mutex, MutexGuard};
use dotrs::prelude::*;

fn guard_deref_and_condvar_example() -> bool {
    let lock = Mutex::new(Vec::<i32>::new());
    let cvar = Condvar::new();

    // スコープ内で MutexGuard を通じて可変アクセスし、スコープ終了時に自動解放される
    {
        let mut guard: MutexGuard<'_, Vec<i32>> = lock.lock();
        guard.push(10);
        guard.push(20);
    }

    // Condvar::wait_timeout はガードの所有権を受け取り、再取得したガードを返す
    let guard = lock.lock();
    let (guard, wait_res) = cvar.wait_timeout(guard, Duration::from_millis(1));
    let sum: i32 = guard.iter().sum();

    wait_res.timed_out() && sum == 30
}
```
