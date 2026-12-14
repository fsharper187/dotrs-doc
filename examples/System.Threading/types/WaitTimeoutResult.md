[サンプル集トップ](../../index.md) > [System.Threading](../index.md) > WaitTimeoutResult ｜ [仕様リファレンスへ戻る](../../../docs/System.Threading/types/WaitTimeoutResult.md)

# WaitTimeoutResult コード例

[`WaitTimeoutResult`](../../../docs/System.Threading/types/WaitTimeoutResult.md) の公開メソッドの Panic-Free なコンパイル可能コード例です。

## timed_out
[仕様を見る](../../../docs/System.Threading/types/WaitTimeoutResult.md#timed_out)

```rust
use core::time::Duration;
use dotrs::System::Threading::{Condvar, Mutex, WaitTimeoutResult};

fn check_wait_timeout_result() -> bool {
    let lock = Mutex::new(false);
    let cvar = Condvar::new();

    let guard = lock.lock();
    let (guard, res): (_, WaitTimeoutResult) = cvar.wait_timeout(guard, Duration::from_millis(5));
    drop(guard);

    res.timed_out()
}
```
