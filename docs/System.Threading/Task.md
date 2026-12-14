[仕様トップ](../index.md) > [System.Threading](./index.md) > Task ｜ [このクラスのコード例一覧へ](../../examples/System.Threading/Task.md)

# Task (`Task`, `block_on`)

ルートの非同期処理（`Future`）を現在のスレッドで駆動して完了まで待機する [`block_on`](#block_on) 関数と、ワーカースレッドプールへのジョブ投入・非同期タイマー待機・タイムアウト・複数タスクの並行合成（`when_all` / `when_any`）・協調的イールドを提供する `Task` ユーティリティです。

* **名前空間：** `dotrs::System::Threading::{Task, block_on}`（`dotrs::prelude::{Task, block_on}` でも再公開）
* **対応する .NET 11 型：** `System.Threading.Tasks.Task`（および `task.GetAwaiter().GetResult()`）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **明示的なルート駆動関数 `block_on`：** .NET のように暗黙の `SynchronizationContext` やスレッドプール上でトップレベル `async Task Main` が自動実行されるのではなく、同期コードから非同期世界へ入る際は [`block_on`](#block_on)（または `#[no_std]` バイナリ用の [`dotrs::async_entry!`](../runtime/index.md)）で `Future` をポーリング駆動します。
> * **Rust ゼロコスト `Future` モデル：** `Task` 自体はインスタンスを持たないユニット構造体（`pub struct Task;`）であり、各メソッドは状態機械（`Future`）を返します。返却された `Future` は `.await` または [`block_on`](#block_on) 等でポーリングされるまで進みません（`Task::run` / `Task::try_run` のみ呼び出し時点でワーカースレッドプールへジョブ投入を行います）。
> * **敗者即時ドロップによる構造化キャンセル：** [`when_any`](#when_any) / [`when_any_vec`](#when_any_vec) および [`with_timeout`](#with_timeout) / [`with_timeout_ms`](#with_timeout_ms) は、勝者確定または期限超過の瞬間に未完了の敗者 `Future` を即座にドロップしてリソースやタイマー予約を解放します。
> * **フォールバック付きワーカースレッド投入：** [`Task::run`](#run) は共有ワーカースレッドプール（最大スレッド数 `(CPU 数 * 8).clamp(32, 256)`、アイドル 5 秒で自動回収）へ処理を逃がします。OS 制限等でワーカーを 1 本も起動できない場合でもパニックせず呼び出し元スレッドで同期実行へフォールバックします（失敗を検知したい場合は `Option` を返す [`Task::try_run`](#try_run) を使用してください）。

---

## 型定義 (`Task`)

```rust
pub struct Task;
```

関連する戻り値 `Future`・結果型・エラー型（[`RunTask`](./types/TaskCombinatorTypes.md#runtask_future)、[`DelayTask`](./types/TaskCombinatorTypes.md#delaytask_future)、[`CancellableDelayTask`](./types/TaskCombinatorTypes.md#cancellabledelaytask_future)、[`TimeoutTask`](./types/TaskCombinatorTypes.md#timeouttask_future)、[`WhenAll2`](./types/TaskCombinatorTypes.md#whenall2_future)、[`WhenAllVec`](./types/TaskCombinatorTypes.md#whenallvec_future)、[`WhenAny2`](./types/TaskCombinatorTypes.md#whenany2_future)、[`WhenAnyVec`](./types/TaskCombinatorTypes.md#whenanyvec_future)、[`YieldNow`](./types/TaskCombinatorTypes.md#yieldnow_future)、[`TimeoutError`](./types/TaskCombinatorTypes.md#timeouterror)、[`Either2`](./types/TaskCombinatorTypes.md#either2)）は [`TaskCombinatorTypes`](./types/TaskCombinatorTypes.md) にまとめられています。

---

## メソッド / 関数一覧

| 関数 / メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `block_on` | `task.GetAwaiter().GetResult()` | `F::Output` | ルート `Future` を完了するまで現在のスレッドで駆動します | [例](../../examples/System.Threading/Task.md#block_on) |
| `Task::try_run` | `Task.Run(Func<T>)`（失敗検知版） | [`Option<RunTask<T>>`](./types/TaskCombinatorTypes.md#runtask_future) | 共有ワーカースレッドプールへ処理を投入し、投入不能時は `None` を返します | [例](../../examples/System.Threading/Task.md#try_run) |
| `Task::run` | `Task.Run(Func<T>)` | [`RunTask<T>`](./types/TaskCombinatorTypes.md#runtask_future) | 共有ワーカースレッドプールへ処理を投入します（投入不能時は同期フォールバック） | [例](../../examples/System.Threading/Task.md#run) |
| `Task::yield_now` | `Task.Yield()` | [`YieldNow`](./types/TaskCombinatorTypes.md#yieldnow_future) | 現在のタスクの実行権を一時的にエグゼキュータへ譲ります | [例](../../examples/System.Threading/Task.md#yield_now) |
| `Task::with_timeout` | `Task.WaitAsync(TimeSpan)` | [`TimeoutTask<F>`](./types/TaskCombinatorTypes.md#timeouttask_future) | 指定 `Duration` 内に `future` が完了しない場合 `Err(TimeoutError)` で打ち切ります | [例](../../examples/System.Threading/Task.md#with_timeout) |
| `Task::with_timeout_ms` | `Task.WaitAsync(TimeSpan.FromMilliseconds(...))` | [`TimeoutTask<F>`](./types/TaskCombinatorTypes.md#timeouttask_future) | 指定ミリ秒内に `future` が完了しない場合 `Err(TimeoutError)` で打ち切ります | [例](../../examples/System.Threading/Task.md#with_timeout_ms) |
| `Task::delay` | `Task.Delay(int)` | [`DelayTask`](./types/TaskCombinatorTypes.md#delaytask_future) | 指定ミリ秒だけ非同期で待機します | [例](../../examples/System.Threading/Task.md#delay) |
| `Task::delay_with_token` | `Task.Delay(int, CancellationToken)` | [`CancellableDelayTask`](./types/TaskCombinatorTypes.md#cancellabledelaytask_future) | キャンセル監視付きで指定ミリ秒だけ非同期で待機します | [例](../../examples/System.Threading/Task.md#delay_with_token) |
| `Task::when_all` | `Task.WhenAll(t1, t2)` | [`WhenAll2<F1, F2>`](./types/TaskCombinatorTypes.md#whenall2_future) | 2 つの `Future` を並行駆動し、両方の結果をタプルで返します | [例](../../examples/System.Threading/Task.md#when_all) |
| `Task::when_all_vec` | `Task.WhenAll(IEnumerable<Task<T>>)` | [`WhenAllVec<F>`](./types/TaskCombinatorTypes.md#whenallvec_future) | 複数の同型 `Future` を並行駆動し、元の入力順で全結果を収集します | [例](../../examples/System.Threading/Task.md#when_all_vec) |
| `Task::when_any` | `Task.WhenAny(t1, t2)` | [`WhenAny2<F1, F2>`](./types/TaskCombinatorTypes.md#whenany2_future) | 2 つの `Future` を並行駆動し、先着結果を `Either2` で返します（敗者は即時破棄） | [例](../../examples/System.Threading/Task.md#when_any) |
| `Task::when_any_vec` | `Task.WhenAny(IEnumerable<Task<T>>)` | [`WhenAnyVec<F>`](./types/TaskCombinatorTypes.md#whenanyvec_future) | 複数の同型 `Future` を並行駆動し、先着の `Some((index, output))` を返します | [例](../../examples/System.Threading/Task.md#when_any_vec) |

---

## メソッド詳細

### block_on
[コード例を見る](../../examples/System.Threading/Task.md#block_on)

```rust
pub fn block_on<F: Future>(future: F) -> F::Output
```

ルートの非同期処理 `future` を `Box::pin` でヒープ固定し、完了するまで現在のスレッドでポーリング駆動します。`Future` が `Poll::Pending` を返した場合は内部の [`Mutex`](./Mutex.md) + [`Condvar`](./Condvar.md) ベースの `Waker` シグナルで現在のスレッドを効率的に休止させ、起床通知を受けて再ポーリングします。

* **引数：**
  * `future: F` — 完了まで駆動する `Future`
* **戻り値：** `future` が完了時に返した `F::Output`
* **境界挙動：**
  * [`Task::run`](#run) の内部から別の `block_on` を入れ子で呼び出すことも可能です。
  * 渡した `future` 内でどの `Waker` も起きないまま永久に `Poll::Pending` を返す場合、呼び出し元スレッドは永続的にブロックします。

### try_run
[コード例を見る](../../examples/System.Threading/Task.md#try_run)

```rust
pub fn try_run<F, T>(f: F) -> Option<RunTask<T>>
where
    F: FnOnce() -> T + Send + 'static,
    T: Send + 'static,
```

重い CPU 計算やブロッキング I/O 処理を共有ワーカースレッドプールへ投入し、結果を `.await` できる [`RunTask<T>`](./types/TaskCombinatorTypes.md#runtask_future) を返します。

* **引数：**
  * `f: F` — ワーカースレッド上で実行するクロージャ（`FnOnce() -> T + Send + 'static`）
* **戻り値：** プールへの投入が受け付けられた場合は `Some(RunTask<T>)`、生存ワーカーが `0` でかつ OS スレッドの新規起動に失敗した場合は `None`
* **境界挙動：**
  * 呼び出し時点で即座にジョブキューへ投入され、ワーカープール内のアイドルスレッドが再開されるか新規ワーカーが起動されます（上限 `(processor_count * 8).clamp(32, 256)`、アイドルタイムアウト 5 秒）。
  * 返された [`RunTask<T>`](./types/TaskCombinatorTypes.md#runtask_future) をドロップした場合でもワーカージョブ自体は完了まで実行されます。

### run
[コード例を見る](../../examples/System.Threading/Task.md#run)

```rust
pub fn run<F, T>(f: F) -> RunTask<T>
where
    F: FnOnce() -> T + Send + 'static,
    T: Send + 'static,
```

重い計算やブロッキング処理を共有ワーカースレッドプールへ投入し、完了を `.await` できる [`RunTask<T>`](./types/TaskCombinatorTypes.md#runtask_future) を返します。

* **引数：**
  * `f: F` — 実行するクロージャ（`FnOnce() -> T + Send + 'static`）
* **戻り値：** 実行結果 `T` を受け取れる [`RunTask<T>`](./types/TaskCombinatorTypes.md#runtask_future)
* **境界挙動：**
  * 生存ワーカーが `0` で新規ワーカースレッドの起動に失敗した場合でも、パニックせず呼び出し元スレッド上で `f()` を同期実行して結果を格納した状態の [`RunTask<T>`](./types/TaskCombinatorTypes.md#runtask_future) を返します。

### yield_now
[コード例を見る](../../examples/System.Threading/Task.md#yield_now)

```rust
pub fn yield_now() -> YieldNow
```

現在のタスクの実行権を一時的にエグゼキュータへ譲り、[`when_all`](#when_all) などで並行動作している別タスクへポーリング機会を渡すための [`YieldNow`](./types/TaskCombinatorTypes.md#yieldnow_future) を返します。

* **引数：** なし
* **戻り値：** 初回 `poll` で自身を `wake_by_ref()` して `Poll::Pending` を返し、2 回目の `poll` で `Poll::Ready(())` を返す [`YieldNow`](./types/TaskCombinatorTypes.md#yieldnow_future)

### with_timeout
[コード例を見る](../../examples/System.Threading/Task.md#with_timeout)

```rust
pub fn with_timeout<F: Future>(timeout: core::time::Duration, future: F) -> TimeoutTask<F>
```

指定した `core::time::Duration` 内に `future` が完了しない場合、`Err(TimeoutError)` を返して打ち切る [`TimeoutTask<F>`](./types/TaskCombinatorTypes.md#timeouttask_future) を返します。

* **引数：**
  * `timeout: core::time::Duration` — 許容する最大待機時間
  * `future: F` — タイムアウト監視対象の `Future`
* **戻り値：** 期限内に完了すれば `Ok(F::Output)`、超過時は [`Err(TimeoutError)`](./types/TaskCombinatorTypes.md#timeouterror) を返す [`TimeoutTask<F>`](./types/TaskCombinatorTypes.md#timeouttask_future)
* **境界挙動：**
  * ポーリング時は対象 `future` をタイマーよりも先に評価するため、`timeout == Duration::ZERO` であっても `future` が初回ポーリングで即座に完了できる場合は `Ok(output)` が優先されます。
  * タイムアウト確定時または `future` 完了時に、他方の内部状態は即座にドロップされます。

### with_timeout_ms
[コード例を見る](../../examples/System.Threading/Task.md#with_timeout_ms)

```rust
pub fn with_timeout_ms<F: Future>(millis: u32, future: F) -> TimeoutTask<F>
```

指定したミリ秒数 `millis` 以内に `future` が完了しない場合、`Err(TimeoutError)` を返して打ち切る [`TimeoutTask<F>`](./types/TaskCombinatorTypes.md#timeouttask_future) を返します。内部では `Task::delay(millis)` をタイムアウトタイマーとして使用します。

* **引数：**
  * `millis: u32` — 許容する最大待機時間（ミリ秒）
  * `future: F` — タイムアウト監視対象の `Future`
* **戻り値：** 期限内に完了すれば `Ok(F::Output)`、超過時は [`Err(TimeoutError)`](./types/TaskCombinatorTypes.md#timeouterror) を返す [`TimeoutTask<F>`](./types/TaskCombinatorTypes.md#timeouttask_future)
* **境界挙動：** `millis == 0` でも `future` が初回ポーリングで即座に完了する場合は `Ok(output)` が返されます。

### delay
[コード例を見る](../../examples/System.Threading/Task.md#delay)

```rust
pub fn delay(millis: u32) -> DelayTask
```

現在のスレッドをブロックせずに、指定ミリ秒数だけ非同期で待機する [`DelayTask`](./types/TaskCombinatorTypes.md#delaytask_future) を返します。

* **引数：**
  * `millis: u32` — 待機時間（ミリ秒）
* **戻り値：** 待機完了時に `()` を出力する [`DelayTask`](./types/TaskCombinatorTypes.md#delaytask_future)
* **境界挙動：**
  * `millis == 0` の場合は即座に完了済み状態として構築され、初回ポーリングで `Poll::Ready(())` を返します。
  * 専用のバックグラウンドタイマースレッド（`BinaryHeap` ベース）で期限を管理し、万が一タイマースレッドが起動できない環境でも小刻みなスリープ＋再起床により安全に待機を完了します。
  * [`DelayTask`](./types/TaskCombinatorTypes.md#delaytask_future) が完了前にドロップされると待機予約は中止（`aborted`）扱いになります。

### delay_with_token
[コード例を見る](../../examples/System.Threading/Task.md#delay_with_token)

```rust
pub fn delay_with_token(millis: u32, token: &CancellationToken) -> CancellableDelayTask
```

[`CancellationToken`](./types/CancellationToken.md) によるキャンセル監視付きで指定ミリ秒だけ非同期待機する [`CancellableDelayTask`](./types/TaskCombinatorTypes.md#cancellabledelaytask_future) を返します。

* **引数：**
  * `millis: u32` — 待機時間（ミリ秒）
  * `token: &CancellationToken` — キャンセル通知を監視するトークン（内部へクローン保持されます）
* **戻り値：** 満了時は `Ok(())`、キャンセルされた場合は [`Err(OperationCanceledError)`](./types/OperationCanceledError.md) を返す [`CancellableDelayTask`](./types/TaskCombinatorTypes.md#cancellabledelaytask_future)
* **境界挙動：** すでにキャンセル済みの `token` を渡した場合（または待機中にキャンセルされた場合）は、`millis` の経過を待たず `Poll::Ready(Err(OperationCanceledError))` で即座に復帰します。

### when_all
[コード例を見る](../../examples/System.Threading/Task.md#when_all)

```rust
pub fn when_all<F1, F2>(f1: F1, f2: F2) -> WhenAll2<F1, F2>
where
    F1: Future,
    F2: Future,
```

型が異なっていてもよい 2 つの `Future` を並行して駆動し、両方が完了した時点で結果をタプル `(F1::Output, F2::Output)` として返す [`WhenAll2<F1, F2>`](./types/TaskCombinatorTypes.md#whenall2_future) を返します。

* **引数：**
  * `f1: F1` — 1 つ目の `Future`
  * `f2: F2` — 2 つ目の `Future`
* **戻り値：** 両方の完了結果をタプルで返す [`WhenAll2<F1, F2>`](./types/TaskCombinatorTypes.md#whenall2_future)
* **境界挙動：** 先に完了した側の `Future` はその時点で即座にドロップされ、出力値のみがもう一方の完了まで保持されます。

### when_all_vec
[コード例を見る](../../examples/System.Threading/Task.md#when_all_vec)

```rust
pub fn when_all_vec<F: Future>(futures: Vec<F>) -> WhenAllVec<F>
```

同じ型の複数の `Future` を並行して駆動し、すべてが完了した時点で元の入力ベクタと同じ順序の `Vec<F::Output>` を返す [`WhenAllVec<F>`](./types/TaskCombinatorTypes.md#whenallvec_future) を返します。

* **引数：**
  * `futures: Vec<F>` — 並行実行する `Future` のベクタ
* **戻り値：** 入力順の完了結果ベクタ `Vec<F::Output>` を出力する [`WhenAllVec<F>`](./types/TaskCombinatorTypes.md#whenallvec_future)
* **境界挙動：** 空の `Vec` を渡した場合は即座に空の `Vec` で完了します。完了した個々の `Future` は他の完了を待たずに順次ドロップされます。

### when_any
[コード例を見る](../../examples/System.Threading/Task.md#when_any)

```rust
pub fn when_any<F1, F2>(f1: F1, f2: F2) -> WhenAny2<F1, F2>
where
    F1: Future,
    F2: Future,
```

型が異なっていてもよい 2 つの `Future` を並行して駆動し、最初に完了した結果を [`Either2<F1::Output, F2::Output>`](./types/TaskCombinatorTypes.md#either2) で返す [`WhenAny2<F1, F2>`](./types/TaskCombinatorTypes.md#whenany2_future) を返します。

* **引数：**
  * `f1: F1` — 1 つ目の `Future`
  * `f2: F2` — 2 つ目の `Future`
* **戻り値：** 先着側を示す [`Either2::First`](./types/TaskCombinatorTypes.md#either2) または [`Either2::Second`](./types/TaskCombinatorTypes.md#either2) を返す [`WhenAny2<F1, F2>`](./types/TaskCombinatorTypes.md#whenany2_future)
* **境界挙動：**
  * 同一ポーリング内で両方が同時に完了可能な場合は `f1`（`Either2::First`）が優先されます。
  * 勝者が確定した瞬間に、未完了の敗者 `Future` は即座にドロップされます。

### when_any_vec
[コード例を見る](../../examples/System.Threading/Task.md#when_any_vec)

```rust
pub fn when_any_vec<F: Future>(futures: Vec<F>) -> WhenAnyVec<F>
```

同じ型の複数の `Future` を並行して駆動し、最初に完了した要素の `(index, output)` を返す [`WhenAnyVec<F>`](./types/TaskCombinatorTypes.md#whenanyvec_future) を返します。

* **引数：**
  * `futures: Vec<F>` — 競争させる `Future` のベクタ
* **戻り値：** 最初に完了した要素の入力インデックスと結果を含む `Some((usize, F::Output))`、または入力ベクタが空の場合は `None` を出力する [`WhenAnyVec<F>`](./types/TaskCombinatorTypes.md#whenanyvec_future)
* **境界挙動：**
  * 空の `Vec` を渡した場合は即座に `None` を返します。
  * 同一ポーリング内で複数要素が同時に完了可能な場合はインデックスが小さい要素が優先され、勝者確定と同時に残りの敗者 `Future` はすべて即座にドロップされます。
