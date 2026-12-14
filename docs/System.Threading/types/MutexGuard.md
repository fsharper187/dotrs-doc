[仕様トップ](../../index.md) > [System.Threading](../index.md) > MutexGuard ｜ [この型のコード例一覧へ](../../../examples/System.Threading/types/MutexGuard.md)

# MutexGuard

[`Mutex::lock`](../Mutex.md#lock) または [`Mutex::try_lock`](../Mutex.md#try_lock) によって排他ロックが取得されたことを表す RAII ガード型 `MutexGuard<'a, T>` です。`Deref` / `DerefMut` による内部データ `T` への安全な読み書きアクセスを提供し、スコープ終了（`Drop`）時にロックを自動解放します。

* **名前空間：** `dotrs::System::Threading::MutexGuard`
* **対応する .NET 11 型：** `System.Threading.Lock.Scope`（`using (lockObj.EnterScope())` で得られる `ref struct` スコープガードに相当）
* **必要な Cargo Feature：** なし（常時有効）

```rust
pub struct MutexGuard<'a, T> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **ライフタイム `'a` による静的借用保護：** .NET の `Lock.Scope` とは異なり、保護データ `T` への参照が元の [`Mutex<T>`](../Mutex.md) のライフタイム `'a` に結び付けられるため、ロックを解放した後に内部参照へアクセスするダングリングバグをコンパイル時に防げます。
> * **`Condvar` 待機との連携：** [`Condvar::wait`](../Condvar.md#wait) および [`Condvar::wait_timeout`](../Condvar.md#wait_timeout) に `MutexGuard<'a, T>` の所有権を渡すことで、待機中のロック一時解放と起床時のロック再取得を安全に実行できます。
> * **固有メソッド・`Debug` 実装なし：** すべてのデータ操作は `Deref` / `DerefMut` 経由で行います。`core::fmt::Debug` は実装されていません（`T` を表示したい場合は `&*guard` を渡してください）。

---

## トレイト実装一覧

`MutexGuard<'a, T>` に固有の公開メソッドはありません。以下のトレイト実装を通じて利用します。

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `Deref` (`Target = T`) | 無条件 | 保護されているデータへの共有参照 `&T` を返します |
| `DerefMut` | 無条件 | 保護されているデータへの排他可変参照 `&mut T` を返します |
| `Drop` | 無条件 | 保持している OS ロックを解放します（Windows：`ReleaseSRWLockExclusive`、Linux：`futex` 状態解放および待機スレッド起床） |
