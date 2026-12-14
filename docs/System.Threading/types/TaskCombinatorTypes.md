[仕様トップ](../../index.md) > [System.Threading](../index.md) > TaskCombinatorTypes ｜ [この型のコード例一覧へ](../../../examples/System.Threading/types/TaskCombinatorTypes.md)

# TaskCombinatorTypes (`TimeoutError`, `Either2`, `RunTask`, `DelayTask`, `CancellableDelayTask`, `TimeoutTask`, `WhenAll2`, `WhenAllVec`, `WhenAny2`, `WhenAnyVec`, `YieldNow`)

[`Task`](../Task.md) の各静的メソッドが返す `Future` 型群と、その結果・エラー表現として使われる補助型（[`TimeoutError`](#timeouterror)、[`Either2`](#either2)）をまとめたリファレンスです。

* **名前空間：** `dotrs::System::Threading::{TimeoutError, Either2, RunTask, DelayTask, CancellableDelayTask, TimeoutTask, WhenAll2, WhenAllVec, WhenAny2, WhenAnyVec, YieldNow}`
* **対応する .NET 11 型：** `System.TimeoutException`（`TimeoutError`）、`Task` / `Task<T>`（各種 `Future`）、`Either` 相当（`Either2`）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **型ごとの専用具象 `Future`（ゼロ動的ディスパッチ）：** .NET では `Task` / `Task<T>` の単一参照型へ集約されますが、`dotrs` では用途ごとに独立した状態機械 `Future` 型を返し、必要な型パラメータのみを保持します（内部でサブタスクをピン固定する `TimeoutTask` / `WhenAll*` / `WhenAny*` は `Unpin` を実装しているため、`Pin::new(&mut fut)` で直接ポーリングできます）。
> * **ドロップによるタイマー予約と敗者タスクの自動解放：** `DelayTask` / `CancellableDelayTask` は `Drop` 実装でタイマーキュー上の待機を中止状態へ移行し、`TimeoutTask` / `WhenAny2` / `WhenAnyVec` は勝者・タイムアウト確定時に敗者側 `Future` を即座にドロップします。
> * **値エラー `TimeoutError` と `IoError` 変換：** `TimeoutError` は 0 バイトの `Copy` 値型であり、[`IoError`](../../System.IO/types/IoError.md) へ `From<TimeoutError>`（`IoErrorKind::TimedOut`）で変換できます。

---

## 収録型一覧

| 型 | 種別 | 生成元メソッド | 出力 / 用途 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| [`TimeoutError`](#timeouterror) | ユニット構造体 | [`Task::with_timeout`](../Task.md#with_timeout) / [`with_timeout_ms`](../Task.md#with_timeout_ms) | タイムアウト超過エラー | [例](../../../examples/System.Threading/types/TaskCombinatorTypes.md#timeouterror) |
| [`Either2<A, B>`](#either2) | 列挙型 | [`Task::when_any`](../Task.md#when_any) | 2 択の勝者結果 (`First` / `Second`) | [例](../../../examples/System.Threading/types/TaskCombinatorTypes.md#either2) |
| [`RunTask<T>`](#runtask_future) | `Future` 構造体 | [`Task::run`](../Task.md#run) / [`try_run`](../Task.md#try_run) | `Output = T` | [例](../../../examples/System.Threading/types/TaskCombinatorTypes.md#runtask_future) |
| [`DelayTask`](#delaytask_future) | `Future` 構造体 | [`Task::delay`](../Task.md#delay) | `Output = ()` | [例](../../../examples/System.Threading/types/TaskCombinatorTypes.md#delaytask_future) |
| [`CancellableDelayTask`](#cancellabledelaytask_future) | `Future` 構造体 | [`Task::delay_with_token`](../Task.md#delay_with_token) | `Output = Result<(), OperationCanceledError>` | [例](../../../examples/System.Threading/types/TaskCombinatorTypes.md#cancellabledelaytask_future) |
| [`TimeoutTask<F>`](#timeouttask_future) | `Future` 構造体 | [`Task::with_timeout`](../Task.md#with_timeout) / [`with_timeout_ms`](../Task.md#with_timeout_ms) | `Output = Result<F::Output, TimeoutError>` | [例](../../../examples/System.Threading/types/TaskCombinatorTypes.md#timeouttask_future) |
| [`WhenAll2<F1, F2>`](#whenall2_future) | `Future` 構造体 | [`Task::when_all`](../Task.md#when_all) | `Output = (F1::Output, F2::Output)` | [例](../../../examples/System.Threading/types/TaskCombinatorTypes.md#whenall2_future) |
| [`WhenAllVec<F>`](#whenallvec_future) | `Future` 構造体 | [`Task::when_all_vec`](../Task.md#when_all_vec) | `Output = Vec<F::Output>` | [例](../../../examples/System.Threading/types/TaskCombinatorTypes.md#whenallvec_future) |
| [`WhenAny2<F1, F2>`](#whenany2_future) | `Future` 構造体 | [`Task::when_any`](../Task.md#when_any) | `Output = Either2<F1::Output, F2::Output>` | [例](../../../examples/System.Threading/types/TaskCombinatorTypes.md#whenany2_future) |
| [`WhenAnyVec<F>`](#whenanyvec_future) | `Future` 構造体 | [`Task::when_any_vec`](../Task.md#when_any_vec) | `Output = Option<(usize, F::Output)>` | [例](../../../examples/System.Threading/types/TaskCombinatorTypes.md#whenanyvec_future) |
| [`YieldNow`](#yieldnow_future) | `Future` 構造体 | [`Task::yield_now`](../Task.md#yield_now) | `Output = ()` | [例](../../../examples/System.Threading/types/TaskCombinatorTypes.md#yieldnow_future) |

---

## 型・メソッド詳細

### timeouterror
[コード例を見る](../../../examples/System.Threading/types/TaskCombinatorTypes.md#timeouterror)

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct TimeoutError;
```

[`Task::with_timeout`](../Task.md#with_timeout) または [`Task::with_timeout_ms`](../Task.md#with_timeout_ms) で指定期限内に処理が完了しなかったことを表すエラー型です。固有の公開メソッドはありません。

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `Debug` / `Clone` / `Copy` / `PartialEq` / `Eq` | 無条件 | 値比較・軽量コピーが可能です |
| `core::fmt::Display` | 無条件 | `"操作がタイムアウトしました"` を出力します |
| `core::error::Error` | 無条件 | 標準 `Error` トレイトを実装します |
| `From<TimeoutError>`（[`IoError`](../../System.IO/types/IoError.md) 側実装） | 無条件 | `IoErrorKind::TimedOut` の [`IoError`](../../System.IO/types/IoError.md) へ変換します |

### either2
[コード例を見る](../../../examples/System.Threading/types/TaskCombinatorTypes.md#either2)

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Either2<A, B> {
    First(A),
    Second(B),
}
```

[`Task::when_any`](../Task.md#when_any)（[`WhenAny2<F1, F2>`](#whenany2_future)）が完了した際、どちらの `Future` が先着したかを示す 2 択の列挙型です。

| バリアント | ペイロード | 意味 |
| :--- | :--- | :--- |
| `First(A)` | `A`（`F1::Output`） | 1 つ目に渡した `Future` が最初に完了したことを表します |
| `Second(B)` | `B`（`F2::Output`） | 2 つ目に渡した `Future` が最初に完了したことを表します |

* **実装トレイト：** `Debug`, `Clone`, `Copy`, `PartialEq`, `Eq`（それぞれの型パラメータ条件に従う）。

### runtask_future
[コード例を見る](../../../examples/System.Threading/types/TaskCombinatorTypes.md#runtask_future)

```rust
pub struct RunTask<T> { /* 内部フィールド非公開 */ }

impl<T> Future for RunTask<T> {
    type Output = T;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

[`Task::run`](../Task.md#run) および [`Task::try_run`](../Task.md#try_run) が返す、別スレッド（またはフォールバック時は呼び出し元スレッド）で実行されたジョブの完了を待つ `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：** ジョブ結果が格納済みであれば `Poll::Ready(T)`、実行中であれば `Waker` を登録して `Poll::Pending`
* **実装トレイト：** `Future<Output = T>`、`Unpin`（自動導出）、`Send` / `Sync`（`T: Send` 時自動導出）

### delaytask_future
[コード例を見る](../../../examples/System.Threading/types/TaskCombinatorTypes.md#delaytask_future)

```rust
pub struct DelayTask { /* 内部フィールド非公開 */ }

impl Future for DelayTask {
    type Output = ();

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

[`Task::delay`](../Task.md#delay) が返す非同期タイマー待機用 `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：** 期限到達時に `Poll::Ready(())`、未到達時はタイマーキューへ待機登録して `Poll::Pending`
* **境界挙動：** `Drop` 実装により、完了前にドロップされると内部状態を中止（`aborted = true`）し `Waker` を解放します。
* **実装トレイト：** `Future<Output = ()>`、`Drop`、`Unpin` / `Send` / `Sync`（自動導出）

### cancellabledelaytask_future
[コード例を見る](../../../examples/System.Threading/types/TaskCombinatorTypes.md#cancellabledelaytask_future)

```rust
pub struct CancellableDelayTask { /* 内部フィールド非公開 */ }

impl Future for CancellableDelayTask {
    type Output = Result<(), OperationCanceledError>;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

[`Task::delay_with_token`](../Task.md#delay_with_token) が返すキャンセル対応タイマー待機用 `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：** キャンセル検出時は [`Poll::Ready(Err(OperationCanceledError))`](./OperationCanceledError.md#operationcancelederror_usage)、待機完了時は `Poll::Ready(Ok(()))`、待機継続時は `Poll::Pending`
* **境界挙動：** 毎回ポーリング冒頭でトークンへの `Waker` 登録とキャンセル状態検査を行い、キャンセル済みの場合はタイマー満了を待たず即時復帰します。`Drop` 時はタイマー状態を中止して `Waker` を解放します。
* **実装トレイト：** `Future<Output = Result<(), OperationCanceledError>>`、`Drop`、`Unpin` / `Send` / `Sync`（自動導出）

### timeouttask_future
[コード例を見る](../../../examples/System.Threading/types/TaskCombinatorTypes.md#timeouttask_future)

```rust
pub struct TimeoutTask<F: Future> { /* 内部フィールド非公開 */ }

impl<F: Future> Unpin for TimeoutTask<F> {}

impl<F: Future> Future for TimeoutTask<F> {
    type Output = Result<F::Output, TimeoutError>;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

[`Task::with_timeout`](../Task.md#with_timeout) および [`Task::with_timeout_ms`](../Task.md#with_timeout_ms) が返すタイムアウト監視付き `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：** 対象 `F` が期限内に完了した場合は `Poll::Ready(Ok(val))`、タイムアウト期限を超過した場合は [`Poll::Ready(Err(TimeoutError))`](#timeouterror)
* **境界挙動：** `F` と `DelayTask` の両方をポーリングする際、常に `F` を先に検査します。完了・タイムアウトのいずれかが確定した時点で、双方の内部フィールドを `None` にして即時ドロップします。
* **実装トレイト：** `Future<Output = Result<F::Output, TimeoutError>>`、`Unpin`

### whenall2_future
[コード例を見る](../../../examples/System.Threading/types/TaskCombinatorTypes.md#whenall2_future)

```rust
pub struct WhenAll2<F1: Future, F2: Future> { /* 内部フィールド非公開 */ }

impl<F1: Future, F2: Future> Unpin for WhenAll2<F1, F2> {}

impl<F1: Future, F2: Future> Future for WhenAll2<F1, F2> {
    type Output = (F1::Output, F2::Output);

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

[`Task::when_all`](../Task.md#when_all) が返す 2 つの異種 `Future` を並行駆動する `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：** 双方の完了時に `Poll::Ready((out1, out2))`、片方でも未完了なら `Poll::Pending`
* **境界挙動：** 片方が完了した時点でその `Future` を即座にドロップし、出力値のみをもう片方の完了まで保持します。
* **実装トレイト：** `Future<Output = (F1::Output, F2::Output)>`、`Unpin`

### whenallvec_future
[コード例を見る](../../../examples/System.Threading/types/TaskCombinatorTypes.md#whenallvec_future)

```rust
pub struct WhenAllVec<F: Future> { /* 内部フィールド非公開 */ }

impl<F: Future> Unpin for WhenAllVec<F> {}

impl<F: Future> Future for WhenAllVec<F> {
    type Output = Vec<F::Output>;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

[`Task::when_all_vec`](../Task.md#when_all_vec) が返す、複数の同型 `Future` を並行駆動し入力順で全結果を収集する `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：** 全要素が完了した時点で元の入力順と一致する `Poll::Ready(Vec<F::Output>)`
* **境界挙動：** 完了したスロットから順に `Future` を解放して結果値のみ保持し、全完了時に 1 つの `Vec<F::Output>` へ取り出します。入力ベクタが空の場合は初回ポーリングで `Poll::Ready(Vec::new())` を返します。
* **実装トレイト：** `Future<Output = Vec<F::Output>>`、`Unpin`

### whenany2_future
[コード例を見る](../../../examples/System.Threading/types/TaskCombinatorTypes.md#whenany2_future)

```rust
pub struct WhenAny2<F1: Future, F2: Future> { /* 内部フィールド非公開 */ }

impl<F1: Future, F2: Future> Unpin for WhenAny2<F1, F2> {}

impl<F1: Future, F2: Future> Future for WhenAny2<F1, F2> {
    type Output = Either2<F1::Output, F2::Output>;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

[`Task::when_any`](../Task.md#when_any) が返す 2 つの `Future` の先着完了を待つ `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：** 1 つ目が先に完了すれば [`Poll::Ready(Either2::First(val))`](#either2)、2 つ目が先に完了すれば [`Poll::Ready(Either2::Second(val))`](#either2)
* **境界挙動：** 勝者が確定した瞬間に、残る敗者 `Future` も含めて双方の内部スロットを `None` にして即時ドロップします。
* **実装トレイト：** `Future<Output = Either2<F1::Output, F2::Output>>`、`Unpin`

### whenanyvec_future
[コード例を見る](../../../examples/System.Threading/types/TaskCombinatorTypes.md#whenanyvec_future)

```rust
pub struct WhenAnyVec<F: Future> { /* 内部フィールド非公開 */ }

impl<F: Future> Unpin for WhenAnyVec<F> {}

impl<F: Future> Future for WhenAnyVec<F> {
    type Output = Option<(usize, F::Output)>;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

[`Task::when_any_vec`](../Task.md#when_any_vec) が返す、複数の同型 `Future` の最速完了を待つ `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：** 空ベクタの場合は `Poll::Ready(None)`、いずれかが完了した場合は先頭から最初に完了した要素のインデックスと値を含む `Poll::Ready(Some((idx, val)))`
* **境界挙動：** 勝者確定時に内部の `Vec` を `clear()` するため、未完了の敗者 `Future` はすべて即座にドロップされます。
* **実装トレイト：** `Future<Output = Option<(usize, F::Output)>>`、`Unpin`

### yieldnow_future
[コード例を見る](../../../examples/System.Threading/types/TaskCombinatorTypes.md#yieldnow_future)

```rust
pub struct YieldNow { /* 内部フィールド非公開 */ }

impl Future for YieldNow {
    type Output = ();

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

[`Task::yield_now`](../Task.md#yield_now) が返す、エグゼキュータへ 1 回だけ実行権を譲る `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：** 初回 `poll` では `cx.waker().wake_by_ref()` を呼んで `Poll::Pending` を返し、2 回目の `poll` で `Poll::Ready(())` を返します。
* **実装トレイト：** `Future<Output = ()>`、`Unpin` / `Send` / `Sync`（自動導出）
