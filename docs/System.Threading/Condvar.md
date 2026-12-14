[仕様トップ](../index.md) > [System.Threading](./index.md) > Condvar ｜ [このクラスのコード例一覧へ](../../examples/System.Threading/Condvar.md)

# Condvar

[`Mutex<T>`](./Mutex.md) と組み合わせて、条件が満たされるまでスレッドを効率的に待機させ、別スレッドからの通知で起床させる条件変数（Condition Variable）です。Windows では `CONDITION_VARIABLE`、Linux では `AtomicU32` シーケンス番号と `futex` を用いて実装されています。

* **名前空間：** `dotrs::System::Threading::Condvar`
* **対応する .NET 11 型：** `System.Threading.Monitor`（`Wait` / `Pulse` / `PulseAll`）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **独立したプリミティブ型：** .NET の `Monitor.Wait` / `Monitor.Pulse` は任意のオブジェクトロックに組み込まれていますが、`dotrs` では [`Mutex<T>`](./Mutex.md) とは独立した `Condvar` 構造体として提供されます。[`wait`](#wait) / [`wait_timeout`](#wait_timeout) に [`MutexGuard<'a, T>`](./types/MutexGuard.md) の所有権を渡すことで、ロック解放・待機・再取得を不可分に行います。
> * **Poison なしのシグネチャ：** `panic = "abort"` 前提のため、`std::sync::Condvar` の `LockResult` ラッパは存在せず、[`wait`](#wait) は直接 [`MutexGuard<'a, T>`](./types/MutexGuard.md) を、[`wait_timeout`](#wait_timeout) は `(MutexGuard<'a, T>, WaitTimeoutResult)` を返します。
> * **疑似起床（Spurious Wakeup）への備え：** OS レベルの条件変数や `futex` は通知なしに起床する可能性があるため、[`wait`](#wait) / [`wait_timeout`](#wait_timeout) は必ず共有状態の述語を確認する `while` ループ内で呼び出してください。
> * **完全 `const fn` 構築：** [`Condvar::new`](#new) は `const fn` であり、`static` 変数としてそのまま配置できます。

---

## トレイト実装一覧

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `Send` | 無条件 | 別スレッドへ `Condvar` を移動できます |
| `Sync` | 無条件 | `&Condvar` を複数スレッド間で共有し通知・待機を行えます |
| `Default` | 無条件 | [`Condvar::new()`](#new) と同等の初期インスタンスを返します |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 新しい `Condvar` を生成します（`const fn`） | [例](../../examples/System.Threading/Condvar.md#new) |
| `wait` | `Monitor.Wait(object)` | [`MutexGuard<'a, T>`](./types/MutexGuard.md) | 通知を受けるまで待機し、再取得したガードを返します | [例](../../examples/System.Threading/Condvar.md#wait) |
| `wait_timeout` | `Monitor.Wait(object, TimeSpan)` | `(`[`MutexGuard<'a, T>`](./types/MutexGuard.md)`, `[`WaitTimeoutResult`](./types/WaitTimeoutResult.md)`)` | 最大待機時間付きで通知を待機します | [例](../../examples/System.Threading/Condvar.md#wait_timeout) |
| `notify_one` | `Monitor.Pulse(object)` | `()` | 待機中のスレッドを 1 つ起床させます | [例](../../examples/System.Threading/Condvar.md#notify_one) |
| `notify_all` | `Monitor.PulseAll(object)` | `()` | 待機中のすべてのスレッドを起床させます | [例](../../examples/System.Threading/Condvar.md#notify_all) |

---

## メソッド詳細

### new
[コード例を見る](../../examples/System.Threading/Condvar.md#new)

```rust
pub const fn new() -> Self
```

新しい `Condvar` を生成します。`const fn` であるため、`static` 変数としても初期化できます。

* **引数：** なし
* **戻り値：** 初期化された `Condvar`

### wait
[コード例を見る](../../examples/System.Threading/Condvar.md#wait)

```rust
pub fn wait<'a, T>(&self, guard: MutexGuard<'a, T>) -> MutexGuard<'a, T>
```

現在のスレッドが保持している [`MutexGuard<'a, T>`](./types/MutexGuard.md) のロックを一時解放し、他のスレッドから [`notify_one`](#notify_one) または [`notify_all`](#notify_all) が呼ばれるまで待機します。起床時には同じ [`Mutex<T>`](./Mutex.md) のロックを自動的に再取得してからガードを返します。

* **引数：**
  * `guard: MutexGuard<'a, T>` — 待機中に解放し、復帰時に再取得するミューテックスガード
* **戻り値：** ロック再取得済みの [`MutexGuard<'a, T>`](./types/MutexGuard.md)
* **境界挙動：** 疑似起床（spurious wakeup）や通知タイミングの競合が発生し得るため、単独で 1 回だけ呼ぶのではなく、`while !ready { guard = cvar.wait(guard); }` のように状態条件のループ内で使用してください。

### wait_timeout
[コード例を見る](../../examples/System.Threading/Condvar.md#wait_timeout)

```rust
pub fn wait_timeout<'a, T>(
    &self,
    guard: MutexGuard<'a, T>,
    timeout: core::time::Duration,
) -> (MutexGuard<'a, T>, WaitTimeoutResult)
```

指定した最大待機時間 `timeout` を上限として通知を待機します。通知を受けて起床した場合もタイムアウトした場合も、必ず元の [`Mutex<T>`](./Mutex.md) のロックを再取得した状態でガードと [`WaitTimeoutResult`](./types/WaitTimeoutResult.md) のタプルを返します。

* **引数：**
  * `guard: MutexGuard<'a, T>` — 待機中に解放し、復帰時に再取得するミューテックスガード
  * `timeout: core::time::Duration` — 最大待機時間
* **戻り値：** `(再取得された MutexGuard<'a, T>, WaitTimeoutResult)`。[`WaitTimeoutResult::timed_out()`](./types/WaitTimeoutResult.md#timed_out) が `true` であればタイムアウトによる復帰、`false` であれば通知またはその他の起床を示します。
* **プラットフォーム別の挙動：**
  * **Windows：** `timeout.is_zero()` の場合は待機時間 `0` ms で `SleepConditionVariableSRW` を 1 回呼び出します。正の時間では単調増加クロックで経過時間を計測しつつ `0xFFFF_FFFE` ms 上限で分割待機し、`INFINITE` 化を防ぎます。
  * **Linux：** 待機前のシーケンス番号変化を確認しながら `FUTEX_WAIT_PRIVATE` で待機し、`EINTR` や `i64::MAX` 秒を超える長時間タイムアウトも安全に継続待機します。

### notify_one
[コード例を見る](../../examples/System.Threading/Condvar.md#notify_one)

```rust
pub fn notify_one(&self)
```

この `Condvar` で待機中のスレッドのうち 1 つを起床させます。待機中のスレッドが存在しない場合は何もしません（通知が後から来る待機に対して累積はされません）。

* **引数：** なし
* **戻り値：** なし

### notify_all
[コード例を見る](../../examples/System.Threading/Condvar.md#notify_all)

```rust
pub fn notify_all(&self)
```

この `Condvar` で待機中のすべてのスレッドを起床させます。待機中のスレッドが存在しない場合は何もしません。

* **引数：** なし
* **戻り値：** なし
