[サンプル集トップ](../../index.md) > [System.Threading](../index.md) > RwLockGuards ｜ [仕様リファレンスへ戻る](../../../docs/System.Threading/types/RwLockGuards.md)

# RwLockGuards コード例

[`RwLockReadGuard<'a, T>`](../../../docs/System.Threading/types/RwLockGuards.md) および [`RwLockWriteGuard<'a, T>`](../../../docs/System.Threading/types/RwLockGuards.md) の Panic-Free なコンパイル可能コード例です。

## rwlockreadguard_usage
[仕様を見る](../../../docs/System.Threading/types/RwLockGuards.md)

```rust
use dotrs::System::Threading::RwLockReadGuard;
use dotrs::prelude::*;

fn read_guard_usage() -> (usize, String) {
    let lock = RwLock::new(String::from("dotrs"));

    // 同一スコープ内で複数の共有読み取りガードを同時に保持できる
    let r1: RwLockReadGuard<'_, String> = lock.read();
    let r2: RwLockReadGuard<'_, String> = lock.read();

    let len = r1.len();
    let formatted = format!("{:?}", r2);
    (len, formatted)
}
```

## rwlockwriteguard_usage
[仕様を見る](../../../docs/System.Threading/types/RwLockGuards.md)

```rust
use dotrs::System::Threading::RwLockWriteGuard;
use dotrs::prelude::*;

fn write_guard_usage() -> i32 {
    let lock = RwLock::new(10i32);

    {
        let mut w: RwLockWriteGuard<'_, i32> = lock.write();
        // DerefMut 経由で内部値を更新し、スコープ終了で自動解放される
        *w += 32;
    }

    *lock.read()
}
```
