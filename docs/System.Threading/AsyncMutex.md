[仕様トップ](../index.md) > [System.Threading](./index.md) > AsyncMutex ｜ [このクラスのコード例一覧へ](../../examples/System.Threading/AsyncMutex.md)

# AsyncMutex

`.await` ポイントを跨いで安全に保持できる `#![forbid(unsafe_code)]` の非同期排他ロック `AsyncMutex<T>` です。内部で容量 1 の [`AsyncSemaphore`](./AsyncSemaphore.md) と `dotrs_pal::ExclusiveSlot<T>` を組み合わせることで、ロック待機中のスレッドをブロッキングせず非同期タスクとして待機させ、取得した [`AsyncMutexGuard<'_, T>`](./types/AsyncMutexGuard.md#asyncmutexguard_usage) を別タスクや別スレッドへ移動しても安全に排他アクセスを維持します。

* **名前空間：** `dotrs::System::Threading::AsyncMutex`（`dotrs::prelude::AsyncMutex` でも再公開）
* **対応する .NET 11 型：** なし（dotrs 独自拡張。非同期排他ロックとして `SemaphoreSlim(1, 1)` で代用する用途に相当）
* **必要な Cargo Feature：** なし（常時有効）
* **ジェネリック型定義：** `pub struct AsyncMutex<T>`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`.await` 跨ぎの排他保証（データ所有型 RAII）：** 同期版 [`Mutex<T>`](./Mutex.md) は OS のスレッド所有型ロックであるため `.await` を跨いでガードを保持すると同一スレッド別タスクでのデッドロックや別スレッド解放エラーの危険がありますが、`AsyncMutex<T>` はタスク単位のセマフォ＋`Send` 対応スロットガードを用いるため、ロックを保持したまま `Task::delay(...).await` 等を実行できます。
> * **完全 `const fn` 構築と Poison なし：** [`AsyncMutex::new`](#new) は `const fn` であり、`static` 変数としてそのまま宣言できます。また `panic = "abort"` 前提のため Poison 状態は存在しません。
> * **キャンセル対応待機と所有権解放順序：** [`lock_with_token_async`](#lock_with_token_async) によりロック待機中およびスロット取得待ち中のキャンセルに対応します。取得した [`AsyncMutexGuard<'_, T>`](./types/AsyncMutexGuard.md#asyncmutexguard_usage) がドロップされる際は、先に内部スロット（`ExclusiveSlotGuard`）を解放してから待機タスクへパーミット（`SemaphorePermit`）を返却するため、後続タスクの起床競合を起こしません。
> * **非再帰・非ブロッキング `Debug`：** 非再帰ロックであるため、同一タスク内でガードを保持したまま再度 [`lock_async`](#lock_async) を `.await` するとデッドロックします。`Debug` 出力時は [`try_lock`](#try_lock) を行い、ロック中ならブロックせず `AsyncMutex { data: <locked> }` を出力します。

---

## トレイト実装一覧

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `Send` | `T: Send` | `AsyncMutex<T>` の所有権を別スレッドへ移動できます |
| `Sync` | `T: Send` | `&AsyncMutex<T>` を複数スレッド・複数非同期タスク間で共有できます（`T: Sync` は不要） |
| `Default` | `T: Default` | `AsyncMutex::new(T::default())` を返します |
| `From<T>` | 無条件 | `AsyncMutex::new(value)` により値から変換します |
| `core::fmt::Debug` | `T: fmt::Debug` | `try_lock()` が成功すれば内部値を、ロック中なら `<locked>` を表示します |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | なし（`new SemaphoreSlim(1, 1)` 相当） | `Self` | 初期値を持つ未ロック状態の `AsyncMutex<T>` を生成します（`const fn`） | [例](../../examples/System.Threading/AsyncMutex.md#new) |
| `try_lock` | `Wait(0)` 相当 | [`Option<AsyncMutexGuard<'_, T>>`](./types/AsyncMutexGuard.md#asyncmutexguard_usage) | 待機せずに即座に非同期排他ロックの取得を試みます | [例](../../examples/System.Threading/AsyncMutex.md#try_lock) |
| `lock_async` | `WaitAsync()` 相当 | [`AsyncMutexLockFuture<'_, T>`](./types/AsyncMutexGuard.md#asyncmutexlockfuture_poll) | 排他ロックを取得するまで非同期で待機します | [例](../../examples/System.Threading/AsyncMutex.md#lock_async) |
| `lock_with_token_async` | `WaitAsync(CancellationToken)` 相当 | [`CancellableAsyncMutexLockFuture<'_, T>`](./types/AsyncMutexGuard.md#cancellableasyncmutexlockfuture_poll) | キャンセル監視付きで排他ロックを取得するまで非同期で待機します | [例](../../examples/System.Threading/AsyncMutex.md#lock_with_token_async) |
| `get_mut` | なし（Rust 固有） | `&mut T` | 排他可変借用（`&mut self`）下でロックなしに内部データへ可変アクセスします | [例](../../examples/System.Threading/AsyncMutex.md#get_mut) |
| `into_inner` | なし（Rust 固有） | `T` | `AsyncMutex<T>` を消費して内部の所有権を取り出します | [例](../../examples/System.Threading/AsyncMutex.md#into_inner) |

---

## メソッド詳細

### new
[コード例を見る](../../examples/System.Threading/AsyncMutex.md#new)

```rust
pub const fn new(value: T) -> Self
```

指定された初期値 `value` を格納した未ロック状態の `AsyncMutex<T>` を生成します。`const fn` であるため、`static` 変数としてそのまま定義できます。

* **引数：**
  * `value: T` — 保護対象の初期値
* **戻り値：** 未ロック状態の `AsyncMutex<T>`

### try_lock
[コード例を見る](../../examples/System.Threading/AsyncMutex.md#try_lock)

```rust
pub fn try_lock(&self) -> Option<AsyncMutexGuard<'_, T>>
```

待機せずに即座に排他ロックの取得を試みます。他のタスクやスレッドがロックを保持していない場合のみ [`Some(AsyncMutexGuard<'_, T>)`](./types/AsyncMutexGuard.md#asyncmutexguard_usage) を返し、競合している場合は即座に `None` を返します。

* **引数：** なし
* **戻り値：** 取得できた場合は `Some(AsyncMutexGuard<'_, T>)`、競合時は `None`
* **境界挙動：** 内部でパーミット取得とスロット進入の双方を確認し、どちらかが取得できなければ即座に `None` を返します（パーミットだけ消費したままにしません）。

### lock_async
[コード例を見る](../../examples/System.Threading/AsyncMutex.md#lock_async)

```rust
pub fn lock_async(&self) -> AsyncMutexLockFuture<'_, T>
```

排他ロックを取得できるまで他の非同期タスクの進行を妨げずに待機し、[`AsyncMutexGuard<'_, T>`](./types/AsyncMutexGuard.md#asyncmutexguard_usage) を返す [`AsyncMutexLockFuture<'_, T>`](./types/AsyncMutexGuard.md#asyncmutexlockfuture_poll) を返します。

* **引数：** なし
* **戻り値：** 完了時に [`AsyncMutexGuard<'_, T>`](./types/AsyncMutexGuard.md#asyncmutexguard_usage) を出力する `Future`
* **境界挙動：** 待機順序は内部 [`AsyncSemaphore`](./AsyncSemaphore.md) の FIFO キューに従います。待機中に `Future` がドロップされた場合（`Task::when_any` での敗者破棄やタイムアウト打ち切り等）も、既にパーミットを受け取っていた場合の引き継ぎを含め安全にクリーンアップされます。

### lock_with_token_async
[コード例を見る](../../examples/System.Threading/AsyncMutex.md#lock_with_token_async)

```rust
pub fn lock_with_token_async<'a>(
    &'a self,
    token: &'a CancellationToken,
) -> CancellableAsyncMutexLockFuture<'a, T>
```

[`CancellationToken`](./types/CancellationToken.md) によるキャンセル監視付きで排他ロックの取得を非同期待機する [`CancellableAsyncMutexLockFuture<'a, T>`](./types/AsyncMutexGuard.md#cancellableasyncmutexlockfuture_poll) を返します。

* **引数：**
  * `token: &'a CancellationToken` — キャンセル通知を監視するトークン
* **戻り値：** 取得成功時は `Ok(AsyncMutexGuard<'a, T>)`、キャンセル時は [`Err(OperationCanceledError)`](./types/OperationCanceledError.md) を出力する `Future`
* **境界挙動：** パーミット待機中だけでなく、パーミット取得後にスロット確認を行うタイミングでもキャンセル状態をチェックし、キャンセル発生時は取得済みパーミットを即座に返却したうえで `Err(OperationCanceledError)` を返します。

### get_mut
[コード例を見る](../../examples/System.Threading/AsyncMutex.md#get_mut)

```rust
pub fn get_mut(&mut self) -> &mut T
```

`&mut self` の排他借用下において、ランタイムロックや `.await` を行わずに内部データ `T` への可変参照を直接取得します。

* **引数：** なし
* **戻り値：** 内部値への可変参照 `&mut T`

### into_inner
[コード例を見る](../../examples/System.Threading/AsyncMutex.md#into_inner)

```rust
pub fn into_inner(self) -> T
```

`AsyncMutex<T>` を消費し、保護されていた内部値 `T` の所有権を取り出します。

* **引数：** なし
* **戻り値：** 格納されていた値 `T`
