[仕様トップ](../../index.md) > [System.Threading](../index.md) > PeriodicTimerFutures ｜ [この型のコード例一覧へ](../../../examples/System.Threading/types/PeriodicTimerFutures.md)

# PeriodicTimerFutures (`NextTickFuture`, `CancellableNextTickFuture`)

[`PeriodicTimer`](../PeriodicTimer.md) の非同期待機メソッドが返す 2 種類の `Future` 型です。[`PeriodicTimer::wait_for_next_tick_async`](../PeriodicTimer.md#wait_for_next_tick_async) が [`NextTickFuture<'a>`](#nexttickfuture_poll) を、[`PeriodicTimer::wait_for_next_tick_with_token_async`](../PeriodicTimer.md#wait_for_next_tick_with_token_async) が [`CancellableNextTickFuture<'a>`](#cancellablenexttickfuture_poll) を返します。

* **名前空間：** `dotrs::System::Threading::{NextTickFuture, CancellableNextTickFuture}`
* **対応する .NET 11 型：** なし（`PeriodicTimer.WaitForNextTickAsync` が返す `ValueTask<bool>` に相当する借用 `Future`）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **借用ライフタイム `'a` と `Unpin`：** 両型とも `&'a mut PeriodicTimer` を借用して保持するため、1 つのタイマー上で同時に複数の待機 `Future` を生成できません。一方、ともに `Unpin` を実装しているため、`Pin::new(&mut fut)` で安全に手動ポーリングや再利用ができます。
> * **ドロップ時のタイマー予約解除 (`Drop`)：** `Task::when_any` やタイムアウト等で完了前にドロップされた場合、`Drop` 実装が内部の待機タイマー（`DelayState`）の `aborted` フラグを立てて `pending_delay` スロットを清掃します。

---

## 収録型一覧

| 型 | 生成元メソッド | 出力型 (`Output`) | コード例 |
| :--- | :--- | :--- | :--- |
| [`NextTickFuture<'a>`](#nexttickfuture_poll) | [`PeriodicTimer::wait_for_next_tick_async`](../PeriodicTimer.md#wait_for_next_tick_async) | `bool` | [例](../../../examples/System.Threading/types/PeriodicTimerFutures.md#nexttickfuture_poll) |
| [`CancellableNextTickFuture<'a>`](#cancellablenexttickfuture_poll) | [`PeriodicTimer::wait_for_next_tick_with_token_async`](../PeriodicTimer.md#wait_for_next_tick_with_token_async) | [`Result<bool, OperationCanceledError>`](./OperationCanceledError.md#operationcancelederror_usage) | [例](../../../examples/System.Threading/types/PeriodicTimerFutures.md#cancellablenexttickfuture_poll) |

---

## 型・メソッド詳細

### nexttickfuture_poll
[コード例を見る](../../../examples/System.Threading/types/PeriodicTimerFutures.md#nexttickfuture_poll)

```rust
pub struct NextTickFuture<'a> { /* 内部フィールド非公開 */ }

impl Unpin for NextTickFuture<'_> {}
impl Drop for NextTickFuture<'_> { /* 待機予約を清掃 */ }

impl Future for NextTickFuture<'_> {
    type Output = bool;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

次のティック目標時刻の到来、または [`PeriodicTimer::close`](../PeriodicTimer.md#close) による終了を待機する `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：**
  * `Poll::Ready(true)` — 次のティック時刻に到達した場合（次回目標時刻は自動で進められます）
  * `Poll::Ready(false)` — タイマーが [`close`](../PeriodicTimer.md#close) された場合
  * `Poll::Pending` — 目標時刻に未到達で待機を継続する場合
* **実装トレイト：** `Future<Output = bool>`、`Unpin`、`Drop`

### cancellablenexttickfuture_poll
[コード例を見る](../../../examples/System.Threading/types/PeriodicTimerFutures.md#cancellablenexttickfuture_poll)

```rust
pub struct CancellableNextTickFuture<'a> { /* 内部フィールド非公開 */ }

impl Unpin for CancellableNextTickFuture<'_> {}
impl Drop for CancellableNextTickFuture<'_> { /* 待機予約を清掃 */ }

impl Future for CancellableNextTickFuture<'_> {
    type Output = Result<bool, OperationCanceledError>;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

[`CancellationToken`](./CancellationToken.md) によるキャンセル監視付きで次のティックを待機する `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：**
  * `Poll::Ready(Ok(true))` — 次のティック時刻に到達した場合
  * `Poll::Ready(Ok(false))` — タイマーが [`close`](../PeriodicTimer.md#close) された場合
  * [`Poll::Ready(Err(OperationCanceledError))`](./OperationCanceledError.md#operationcancelederror_usage) — トークンがキャンセルされた場合（待機中タイマー予約は即座に清掃されます）
  * `Poll::Pending` — ティック時刻にもキャンセルにも未到達の場合
* **境界挙動：** ポーリング前後双方でキャンセル要求を確認するため、ティック待機中にキャンセルが発火した場合も即座に `Err(OperationCanceledError)` へ遷移します。
* **実装トレイト：** `Future<Output = Result<bool, OperationCanceledError>>`、`Unpin`、`Drop`
