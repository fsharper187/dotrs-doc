[仕様トップ](../index.md) > [System.Threading](./index.md) > PeriodicTimer ｜ [このクラスのコード例一覧へ](../../examples/System.Threading/PeriodicTimer.md)

# PeriodicTimer

時間ドリフトや処理遅延後のバースト発火を抑えながら、一定間隔で非同期ティックを刻む定期タイマーです。毎ティックの待機は [`wait_for_next_tick_async`](#wait_for_next_tick_async)（またはキャンセル対応の [`wait_for_next_tick_with_token_async`](#wait_for_next_tick_with_token_async)）で `.await` し、不要になったら [`close`](#close) で安全に終了できます。

* **名前空間：** `dotrs::System::Threading::PeriodicTimer`（`dotrs::prelude::PeriodicTimer` でも再公開）
* **対応する .NET 11 型：** `System.Threading.PeriodicTimer`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **Panic-Free な生成 (`Option<Self>`)：** .NET の `new PeriodicTimer(TimeSpan)` は `0` 以下で `ArgumentOutOfRangeException` を送出しますが、`dotrs` では [`create`](#create) および [`from_millis`](#from_millis) がマイクロ秒換算 `0` のときにパニックせず `None` を返します（`u64::MAX` を超える極端に長い `Duration` は `u64::MAX` マイクロ秒に飽和します）。
> * **遅延後のバースト発火防止：** 呼び出し側の処理が遅延して複数周期分を跨いだ場合でも、[`PeriodicTimer`](./PeriodicTimer.md) は過去の未消化ティックを連打せず、`now + period` へ次回目標時刻を再設定して単一ティックのみ返却します。
> * **`&mut self` による単一待機者の静的保証：** .NET では同一タイマーへの同時 `WaitForNextTickAsync` 呼び出しがランタイムエラー（または未定義動作）になりますが、`dotrs` では [`wait_for_next_tick_async`](#wait_for_next_tick_async) が `&mut self` を取るため同時 2 重待機をコンパイル時に防止します。一方で [`close`](#close) と [`is_closed`](#is_closed) は `&self` を取るため、別タスクやシグナルハンドラからいつでも安全に停止指示を出せます。
> * **`Dispose` の代替としての `close(&self)` と `Drop`：** タイマーの終了通知は [`close`](#close) で明示的に行います（待機中のタスクがあれば即座に起床して `false` を返します）。

---

## トレイト実装一覧

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `core::fmt::Debug` | 無条件 | `PeriodicTimer { period: ..., closed: ... }` 形式で現在状態を出力します |
| `Send` / `Sync`（自動導出） | 無条件 | 内部共有状態が [`Mutex`](./Mutex.md) で保護されているためスレッド間で移動・共有可能です |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create` | `new PeriodicTimer(TimeSpan)` | `Option<Self>` | 指定 `Duration` 間隔のタイマーを生成します（`0` マイクロ秒時は `None`） | [例](../../examples/System.Threading/PeriodicTimer.md#create) |
| `from_millis` | `new PeriodicTimer(TimeSpan.FromMilliseconds(...))` | `Option<Self>` | ミリ秒指定でタイマーを生成します（`0` 時は `None`） | [例](../../examples/System.Threading/PeriodicTimer.md#from_millis) |
| `period` | `Period` | `Duration` | 設定されているティック間隔を返します（`const fn`） | [例](../../examples/System.Threading/PeriodicTimer.md#period) |
| `wait_for_next_tick_async` | `WaitForNextTickAsync()` | [`NextTickFuture<'_>`](./types/PeriodicTimerFutures.md#nexttickfuture_poll) | 次のティック時刻まで非同期で待機します | [例](../../examples/System.Threading/PeriodicTimer.md#wait_for_next_tick_async) |
| `wait_for_next_tick_with_token_async` | `WaitForNextTickAsync(CancellationToken)` | [`CancellableNextTickFuture<'_>`](./types/PeriodicTimerFutures.md#cancellablenexttickfuture_poll) | キャンセル監視付きで次のティック時刻まで非同期で待機します | [例](../../examples/System.Threading/PeriodicTimer.md#wait_for_next_tick_with_token_async) |
| `reset` | なし（dotrs 独自拡張） | `()` | 次回ティック目標時刻を現在時刻から 1 周期後へ再設定します | [例](../../examples/System.Threading/PeriodicTimer.md#reset) |
| `close` | `Dispose()` | `()` | タイマーを終了し、待機中タスクを即座に起床させます | [例](../../examples/System.Threading/PeriodicTimer.md#close) |
| `is_closed` | なし（dotrs 独自拡張） | `bool` | タイマーが既に閉じられているかを返します | [例](../../examples/System.Threading/PeriodicTimer.md#is_closed) |

---

## メソッド詳細

### create
[コード例を見る](../../examples/System.Threading/PeriodicTimer.md#create)

```rust
pub fn create(period: Duration) -> Option<Self>
```

指定された時間間隔 `period` ごとにティックを発火する新しい `PeriodicTimer` を生成します。最初のティック目標時刻は生成時点の現在時刻から `period` 後になります。

* **引数：**
  * `period: Duration` — ティック間隔
* **戻り値：** マイクロ秒換算で `1` 以上なら `Some(PeriodicTimer)`、`0`（例：`Duration::ZERO` や `Duration::from_nanos(500)`）の場合は `None`
* **境界挙動：** `period.as_micros()` が `u64::MAX` を超える場合は `u64::MAX` マイクロ秒として扱われます。

### from_millis
[コード例を見る](../../examples/System.Threading/PeriodicTimer.md#from_millis)

```rust
pub fn from_millis(millis: u64) -> Option<Self>
```

ミリ秒単位で間隔を指定して `PeriodicTimer` を生成するコンビニエンスコンストラクタです。内部で `Self::create(Duration::from_millis(millis))` を呼び出します。

* **引数：**
  * `millis: u64` — ティック間隔（ミリ秒）
* **戻り値：** `millis > 0` の場合は `Some(PeriodicTimer)`、`millis == 0` の場合は `None`

### period
[コード例を見る](../../examples/System.Threading/PeriodicTimer.md#period)

```rust
pub const fn period(&self) -> Duration
```

このタイマーに設定されているティック間隔 `Duration` を返します。

* **引数：** なし
* **戻り値：** 構築時に指定された `Duration`

### wait_for_next_tick_async
[コード例を見る](../../examples/System.Threading/PeriodicTimer.md#wait_for_next_tick_async)

```rust
pub fn wait_for_next_tick_async(&mut self) -> NextTickFuture<'_>
```

次のティック目標時刻が到来する（または [`close`](#close) が呼ばれる）まで非同期で待機する [`NextTickFuture<'_>`](./types/PeriodicTimerFutures.md#nexttickfuture_poll) を返します。

* **引数：** なし
* **戻り値：** ティック到来時は `true`、タイマーが閉じられている場合は `false` を出力する [`NextTickFuture<'_>`](./types/PeriodicTimerFutures.md#nexttickfuture_poll)
* **境界挙動：**
  * 呼び出し時点で前回目標時刻をすでに大きく過ぎている場合は待機せず即座に `true` を返し、次回目標時刻を現在時刻から `period` 後へ進めてバースト発火を抑止します。
  * 待機中に返却 `Future` がドロップされた場合（`Task::when_any` での敗者破棄など）は内部のタイマー予約を即座に取り消します。

### wait_for_next_tick_with_token_async
[コード例を見る](../../examples/System.Threading/PeriodicTimer.md#wait_for_next_tick_with_token_async)

```rust
pub fn wait_for_next_tick_with_token_async<'a>(
    &'a mut self,
    token: &'a CancellationToken,
) -> CancellableNextTickFuture<'a>
```

[`CancellationToken`](./types/CancellationToken.md) によるキャンセル監視付きで次のティックを待機する [`CancellableNextTickFuture<'a>`](./types/PeriodicTimerFutures.md#cancellablenexttickfuture_poll) を返します。

* **引数：**
  * `token: &'a CancellationToken` — キャンセル通知を監視するトークン
* **戻り値：** ティック到来時は `Ok(true)`、タイマークローズ時は `Ok(false)`、トークンによるキャンセル時は [`Err(OperationCanceledError)`](./types/OperationCanceledError.md) を出力する [`CancellableNextTickFuture<'a>`](./types/PeriodicTimerFutures.md#cancellablenexttickfuture_poll)
* **境界挙動：** すでにキャンセル済みの `token` が渡された場合、ティック時刻の到来を待たず即座に `Err(OperationCanceledError)` で完了します。

### reset
[コード例を見る](../../examples/System.Threading/PeriodicTimer.md#reset)

```rust
pub fn reset(&mut self)
```

次のティック目標時刻を、呼び出し時点の現在時刻から 1 周期（`period`）後へ再設定します。処理の一時停止後などに位相を揃え直したい場合に使用します。

* **引数：** なし
* **戻り値：** なし

### close
[コード例を見る](../../examples/System.Threading/PeriodicTimer.md#close)

```rust
pub fn close(&self)
```

タイマーをクローズ状態へ遷移させ、現在 [`wait_for_next_tick_async`](#wait_for_next_tick_async) 等で待機中のタスクがあれば即座に起床させます。以降、すべての待機は即座に `false`（またはキャンセル未発生なら `Ok(false)`）を返します。

* **引数：** なし
* **戻り値：** なし
* **境界挙動：** `&self` を取るため、`Arc<PeriodicTimer>` を直接使うパターンだけでなく、他のタイマー制御タスクや別スレッドから安全に呼び出せます（複数回呼んでも冪等です）。

### is_closed
[コード例を見る](../../examples/System.Threading/PeriodicTimer.md#is_closed)

```rust
pub fn is_closed(&self) -> bool
```

このタイマーが [`close`](#close) によって既に閉じられているかを返します。

* **引数：** なし
* **戻り値：** クローズ済みなら `true`、稼働中なら `false`
