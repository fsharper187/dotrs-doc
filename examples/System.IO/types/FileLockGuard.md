[サンプル集トップ](../../index.md) > [System.IO](../index.md) > FileLockGuard ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/FileLockGuard.md)

# FileLockGuard コード例

`FileLockGuard` の明示的解放（`unlock`）およびスコープ終了による自動解放の Panic-Free なコード例です（`feature = "fs"` が必要です）。

## unlock
[仕様を見る](../../../docs/System.IO/types/FileLockGuard.md#unlock)

```rust
use dotrs::System::IO::FileLockGuard;
use dotrs::prelude::*;

fn lock_and_explicit_unlock(path: Path<'_>) -> IoResult<()> {
    let mut file = File::open_rw(path)?;
    let guard: FileLockGuard = file.lock_exclusive()?;
    file.write_all(b"LOCKED_WRITE")?;
    file.sync_all()?;
    // エラーを検知したい場合は明示的に unlock() を呼ぶ
    guard.unlock()?;
    Ok(())
}

fn lock_with_raii_scope(path: Path<'_>) -> IoResult<bool> {
    let f1 = File::open_rw(path)?;
    let f2 = File::open_rw(path)?;
    {
        let _guard = f1.lock_shared()?;
        // 共有ロック同士は同時取得可能、排他ロックは競合し Ok(None)
        let ex_blocked = f2.try_lock_exclusive()?.is_none();
        if !ex_blocked {
            return Ok(false);
        }
    } // ここで _guard が Drop され共有ロックが自動解放される
    let acquired = f2.try_lock_exclusive()?.is_some();
    Ok(acquired)
}
```
