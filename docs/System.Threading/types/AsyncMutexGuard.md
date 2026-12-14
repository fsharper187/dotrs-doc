[仕様トップ](../../index.md) > [System.Threading](../index.md) > AsyncMutexGuard ｜ [この型のコード例一覧へ](../../../examples/System.Threading/types/AsyncMutexGuard.md)

# AsyncMutexGuard (`AsyncMutexGuard`, `AsyncMutexLockFuture`, `CancellableAsyncMutexLockFuture`)

[`AsyncMutex<T>`](../AsyncMutex.md) のロック取得が返す RAII ガード型 [`AsyncMutexGuard<'a, T>`](#asyncmutexguard_usage) と、非同期ロック待機用の 2 種類の `Future` 型（[`AsyncMutexLockFuture<'a, T>`](#asyncmutexlockfuture_poll)・[`CancellableAsyncMutexLockFuture<'a, T>`](#cancellableasyncmutexlockfuture_poll)）をまとめたリファレンスです。

* **名前空間：** `dotrs::System::Threading::{AsyncMutexGuard, AsyncMutexLockFuture, CancellableAsyncMutexLockFuture}`
* **対応する .NET 11 型：** なし（dotrs 独自拡張）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`.await` を跨げる `Send` 対応ガード：** 同期版 [`MutexGuard<'a, T>`](./MutexGuard.md) とは異なり、`AsyncMutexGuard<'a, T>` は `T: Send` であれば `Send` を実装します。そのため `async fn` 内でガードを保持したまま `Task::delay(...).await` 等の別 `.await` ポイントを跨ぎ、別のワーカースレッドでタスクが再開されても安全にロックを保持・解放できます。
> * **安全なドロップ順序保証：** `AsyncMutexGuard` は内部フィールドの宣言順により、ドロップ時にまず `ExclusiveSlotGuard`（データ占有フラグ）を解放し、その直後に [`SemaphorePermit`](./SemaphorePermit.md#semaphorepermit_forget) をドロップして次の待機タスクを起床させます。これにより起床直後の次タスクがスロット取得に失敗する無駄な競合を防ぎます。

---

## 収録型一覧

| 型 | 種別 | 生成元メソッド | 出力 / 用途 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| [`AsyncMutexGuard<'a, T>`](#asyncmutexguard_usage) | RAII ガード | [`AsyncMutex::try_lock`](../AsyncMutex.md#try_lock) / `lock*_async` 完了値 | 排他アクセスガード（`Deref` / `DerefMut`） | [例](../../../examples/System.Threading/types/AsyncMutexGuard.md#asyncmutexguard_usage) |
| [`AsyncMutexLockFuture<'a, T>`](#asyncmutexlockfuture_poll) | `Future` 構造体 | [`AsyncMutex::lock_async`](../AsyncMutex.md#lock_async) | `Output = AsyncMutexGuard<'a, T>` | [例](../../../examples/System.Threading/types/AsyncMutexGuard.md#asyncmutexlockfuture_poll) |
| [`CancellableAsyncMutexLockFuture<'a, T>`](#cancellableasyncmutexlockfuture_poll) | `Future` 構造体 | [`AsyncMutex::lock_with_token_async`](../AsyncMutex.md#lock_with_token_async) | `Output = Result<AsyncMutexGuard<'a, T>, OperationCanceledError>` | [例](../../../examples/System.Threading/types/AsyncMutexGuard.md#cancellableasyncmutexlockfuture_poll) |

---

## 型・メソッド詳細

### asyncmutexguard_usage
[コード例を見る](../../../examples/System.Threading/types/AsyncMutexGuard.md#asyncmutexguard_usage)

```rust
pub struct AsyncMutexGuard<'a, T> { /* 内部フィールド非公開 */ }
```

[`AsyncMutex<T>`](../AsyncMutex.md) の排他ロックを保持していることを表す RAII ガードです。固有の公開メソッドはなく、`Deref` / `DerefMut` を通じて保護値 `T` へアクセスします。

#### トレイト実装一覧 (`AsyncMutexGuard<'a, T>`)

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `Deref` (`Target = T`) | 無条件 | 保護されているデータへの共有参照 `&T` を返します |
| `DerefMut` | 無条件 | 保護されているデータへの排他可変参照 `&mut T` を返します |
| `core::fmt::Debug` | `T: fmt::Debug` | 内部値 `&**self` の `Debug` 表現をそのまま出力します |
| `Drop`（フィールド自動ドロップ） | 無条件 | 先にデータ占有スロットを解放し、続けて内部 [`SemaphorePermit`](./SemaphorePermit.md#semaphorepermit_forget) を返却して次待機タスクを起床させます |
| `Send` / `Sync`（自動導出） | `T: Send` / `T: Sync` | `.await` を跨いで別スレッドへ移動・共有可能です |

### asyncmutexlockfuture_poll
[コード例を見る](../../../examples/System.Threading/types/AsyncMutexGuard.md#asyncmutexlockfuture_poll)

```rust
pub struct AsyncMutexLockFuture<'a, T> { /* 内部フィールド非公開 */ }

impl<T> Unpin for AsyncMutexLockFuture<'_, T> {}

impl<'a, T> Future for AsyncMutexLockFuture<'a, T> {
    type Output = AsyncMutexGuard<'a, T>;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

[`AsyncMutex::lock_async`](../AsyncMutex.md#lock_async) が返す非同期ロック待機 `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：** 内部セマフォのパーミットと排他スロットの両方を獲得できた時点で `Poll::Ready(AsyncMutexGuard<'a, T>)`、未獲得時は `Poll::Pending`
* **境界挙動：** パーミットは取得できたもののスロットが極短時間の遷移中で占有されていた場合は `cx.waker().wake_by_ref()` を呼んで `Poll::Pending` を返し、次回のポーリングで確実に再試行します。
* **実装トレイト：** `Future<Output = AsyncMutexGuard<'a, T>>`、`Unpin`

### cancellableasyncmutexlockfuture_poll
[コード例を見る](../../../examples/System.Threading/types/AsyncMutexGuard.md#cancellableasyncmutexlockfuture_poll)

```rust
pub struct CancellableAsyncMutexLockFuture<'a, T> { /* 内部フィールド非公開 */ }

impl<T> Unpin for CancellableAsyncMutexLockFuture<'_, T> {}

impl<'a, T> Future for CancellableAsyncMutexLockFuture<'a, T> {
    type Output = Result<AsyncMutexGuard<'a, T>, OperationCanceledError>;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

[`AsyncMutex::lock_with_token_async`](../AsyncMutex.md#lock_with_token_async) が返すキャンセル対応ロック待機 `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：** ロック取得成功時は `Poll::Ready(Ok(AsyncMutexGuard<'a, T>))`、トークンによるキャンセル時は [`Poll::Ready(Err(OperationCanceledError))`](./OperationCanceledError.md#operationcancelederror_usage)、待機継続時は `Poll::Pending`
* **境界挙動：** パーミット取得後のスロット進入待ちフェーズでキャンセルされた場合は、一時保持していた `permit` を `None` に落として即座にパーミットを返却してから `Err(OperationCanceledError)` を返します。
* **実装トレイト：** `Future<Output = Result<AsyncMutexGuard<'a, T>, OperationCanceledError>>`、`Unpin`
