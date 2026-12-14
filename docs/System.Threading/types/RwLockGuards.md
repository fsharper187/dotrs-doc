[仕様トップ](../../index.md) > [System.Threading](../index.md) > RwLockGuards ｜ [この型のコード例一覧へ](../../../examples/System.Threading/types/RwLockGuards.md)

# RwLockGuards (`RwLockReadGuard`, `RwLockWriteGuard`)

[`RwLock<T>`](../RwLock.md) のロック取得メソッドが返す 2 種類の RAII ガード型です。[`RwLock::read`](../RwLock.md#read) / [`RwLock::try_read`](../RwLock.md#try_read) が共有読み取り用の `RwLockReadGuard<'a, T>` を、[`RwLock::write`](../RwLock.md#write) / [`RwLock::try_write`](../RwLock.md#try_write) が排他書き込み用の `RwLockWriteGuard<'a, T>` を返します。

* **名前空間：** `dotrs::System::Threading::{RwLockReadGuard, RwLockWriteGuard}`
* **対応する .NET 11 型：** なし（`ReaderWriterLockSlim` の `EnterReadLock` / `ExitReadLock` および `EnterWriteLock` / `ExitWriteLock` を安全な RAII ガードへ置換した Rust 設計）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **スコープ終了時の確実な解放：** .NET の `ReaderWriterLockSlim` では `try ... finally` で明示的に `ExitReadLock` / `ExitWriteLock` を呼ぶ必要がありますが、`dotrs` ではガードの `Drop` 実装により例外や早期 `return` 時も含め必ずロックが解放されます。
> * **両ガードとも `!Send` かつ `T: Sync` 時に `Sync`：** 内部に `PhantomData<*mut ()>` を保持しており、取得したスレッドとは別のスレッドへガードの所有権を移動する（`Send`）ことはコンパイル時に禁止されています（OS の読み書きロックを別スレッドで解放する未定義動作を防止するため）。
> * **固有メソッドなし：** 両ガードとも固有の公開メソッドを持たず、`Deref` / `DerefMut` / `Drop` / `Debug` のトレイト実装を通じて利用します。

---

## 型定義一覧

### `RwLockReadGuard<'a, T>`

[`RwLock::read`](../RwLock.md#read) および [`RwLock::try_read`](../RwLock.md#try_read) が返す共有読み取りガードです。複数スレッドが同時に保持でき、内部データ `T` への不変参照 `&T` のみを提供します。

[使用例を見る](../../../examples/System.Threading/types/RwLockGuards.md#rwlockreadguard_usage)

```rust
pub struct RwLockReadGuard<'a, T> { /* 内部フィールド非公開 */ }
```

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `Sync` | `T: Sync` | 共有読み取りガードへの参照 `&RwLockReadGuard<'a, T>` を他スレッドと共有できます（`Send` は非実装） |
| `Deref` (`Target = T`) | 無条件 | 保護されているデータへの不変参照 `&T` を返します |
| `Drop` | 無条件 | 共有読み取りロックを解放します（Windows：`ReleaseSRWLockShared`、Linux：`pthread_rwlock_unlock`） |
| `core::fmt::Debug` | `T: fmt::Debug` | 内部値 `&**self` の `Debug` 表現をそのまま出力します |

### `RwLockWriteGuard<'a, T>`

[`RwLock::write`](../RwLock.md#write) および [`RwLock::try_write`](../RwLock.md#try_write) が返す排他書き込みガードです。同時に 1 スレッドのみが保持でき、内部データ `T` への不変参照 `&T` および可変参照 `&mut T` の双方を提供します。

[使用例を見る](../../../examples/System.Threading/types/RwLockGuards.md#rwlockwriteguard_usage)

```rust
pub struct RwLockWriteGuard<'a, T> { /* 内部フィールド非公開 */ }
```

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `Sync` | `T: Sync` | 排他書き込みガードへの参照を他スレッドと共有できます（`Send` は非実装） |
| `Deref` (`Target = T`) | 無条件 | 保護されているデータへの不変参照 `&T` を返します |
| `DerefMut` | 無条件 | 保護されているデータへの排他可変参照 `&mut T` を返します |
| `Drop` | 無条件 | 排他書き込みロックを解放します（Windows：`ReleaseSRWLockExclusive`、Linux：`pthread_rwlock_unlock`） |
| `core::fmt::Debug` | `T: fmt::Debug` | 内部値 `&**self` の `Debug` 表現をそのまま出力します |
