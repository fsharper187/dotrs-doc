[仕様トップ](../index.md) > [System.Diagnostics](./index.md) > Stopwatch ｜ [このクラスのコード例一覧へ](../../examples/System.Diagnostics/Stopwatch.md)

# Stopwatch

ナノ秒分解能のモノトニッククロックを用いて経過時間を計測する高精度タイマーです。インスタンスによる開始・一時停止・再開・リセット計測と、インスタンスを生成しない静的タイムスタンプ比較の両方を提供します。

* **名前空間：** `dotrs::System::Diagnostics`（`dotrs::prelude::Stopwatch` でも再公開）
* **対応する .NET 11 型：** `System.Diagnostics.Stopwatch`
* **必要な Cargo Feature：** なし（常時有効）
* **導出トレイト：** `Clone`, `Debug`, `Default`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **分解能は全環境で 1 ナノ秒固定：** `Stopwatch::FREQUENCY` は OS に依存せず `1_000_000_000`（1 秒 = 10 億ティック）固定です。
> * **タイムスタンプと経過時間の型：** `get_timestamp` は `i64` ではなく符号なし `u64`（ナノ秒）を返します。インスタンスの経過時間取得も `ElapsedTicks` に代わり `elapsed_nanos`（`u64`）・`elapsed_micros`（`i64`）・`elapsed_millis`（`i64`）・`elapsed`（[`TimeSpan`](../System/TimeSpan.md)）を提供します。
> * **2 点間比較の `const fn` 化と安全減算：** `Stopwatch::GetElapsedTime(long, long)` に相当する `get_elapsed_time_between` は `const fn` として実装されており、`i128` の飽和減算（`saturating_sub`）を行うため、逆順のタイムスタンプを渡してもパニックせず負の `TimeSpan` を返します。
> * **ゼロ確保の累積加算：** `stop` および `elapsed_nanos` は `saturating_add` / `saturating_sub` で計算するため、オーバーフローによるパニックは発生しません。

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `FREQUENCY` | `i64` | `1_000_000_000`（`get_timestamp` が返すタイムスタンプの 1 秒あたりのティック数＝ナノ秒単位） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new Stopwatch()` | `Self` | 停止状態の新しい `Stopwatch` を生成します（`const fn`） | [例](../../examples/System.Diagnostics/Stopwatch.md#new) |
| `get_timestamp` | `Stopwatch.GetTimestamp()` | `u64` | 現在のモノトニックタイムスタンプ（ナノ秒）を取得します | [例](../../examples/System.Diagnostics/Stopwatch.md#get_timestamp) |
| `get_elapsed_time` | `Stopwatch.GetElapsedTime(long)` | `TimeSpan` | 指定した開始タイムスタンプから現在までの経過時間を返します | [例](../../examples/System.Diagnostics/Stopwatch.md#get_elapsed_time) |
| `get_elapsed_time_between` | `Stopwatch.GetElapsedTime(long, long)` | `TimeSpan` | 2 つのタイムスタンプ間の経過時間を返します（`const fn`） | [例](../../examples/System.Diagnostics/Stopwatch.md#get_elapsed_time_between) |
| `start_new` | `Stopwatch.StartNew()` | `Self` | インスタンスを生成して即座に計測を開始します | [例](../../examples/System.Diagnostics/Stopwatch.md#start_new) |
| `start` | `Stopwatch.Start()` | `()` | 計測を開始または再開します | [例](../../examples/System.Diagnostics/Stopwatch.md#start) |
| `stop` | `Stopwatch.Stop()` | `()` | 計測を一時停止し、それまでの経過時間を累積します | [例](../../examples/System.Diagnostics/Stopwatch.md#stop) |
| `reset` | `Stopwatch.Reset()` | `()` | 計測を停止し、累積経過時間を 0 に戻します | [例](../../examples/System.Diagnostics/Stopwatch.md#reset) |
| `restart` | `Stopwatch.Restart()` | `()` | 累積経過時間を 0 に戻して即座に計測を再開します | [例](../../examples/System.Diagnostics/Stopwatch.md#restart) |
| `is_running` | `Stopwatch.IsRunning` | `bool` | タイマーが現在計測中であるかを返します（`const fn`） | [例](../../examples/System.Diagnostics/Stopwatch.md#is_running) |
| `elapsed_nanos` | `Stopwatch.ElapsedTicks` 相当 | `u64` | 累積された合計経過時間をナノ秒で返します | [例](../../examples/System.Diagnostics/Stopwatch.md#elapsed_nanos) |
| `elapsed_micros` | 独自拡張 | `i64` | 累積された合計経過時間をマイクロ秒で返します | [例](../../examples/System.Diagnostics/Stopwatch.md#elapsed_micros) |
| `elapsed_millis` | `Stopwatch.ElapsedMilliseconds` | `i64` | 累積された合計経過時間をミリ秒で返します | [例](../../examples/System.Diagnostics/Stopwatch.md#elapsed_millis) |
| `elapsed` | `Stopwatch.Elapsed` | `TimeSpan` | 累積された合計経過時間を [`TimeSpan`](../System/TimeSpan.md) で返します | [例](../../examples/System.Diagnostics/Stopwatch.md#elapsed) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Diagnostics/Stopwatch.md#new)

```rust
pub const fn new() -> Self
```

累積経過時間 `0`・停止状態の `Stopwatch` を生成します。`const fn` であるため、静的変数や定数コンテキストでも初期化できます。`Default::default()` も同じ初期値を返します。

* **引数：** なし
* **戻り値：** 停止状態の `Stopwatch`

### get_timestamp
[コード例を見る](../../examples/System.Diagnostics/Stopwatch.md#get_timestamp)

```rust
pub fn get_timestamp() -> u64
```

OS のモノトニッククロックから現在のタイムスタンプをナノ秒単位で取得します。ヒープ確保を一切行わないため、ホットパスでのゼロアロケーション計測に適しています。

* **引数：** なし
* **戻り値：** ナノ秒単位のモノトニックタイムスタンプ（`u64`）

### get_elapsed_time
[コード例を見る](../../examples/System.Diagnostics/Stopwatch.md#get_elapsed_time)

```rust
pub fn get_elapsed_time(starting_timestamp: u64) -> TimeSpan
```

`get_timestamp` で取得した過去のタイムスタンプ `starting_timestamp` から現在時刻までの経過時間を [`TimeSpan`](../System/TimeSpan.md) として返します。内部では `get_elapsed_time_between(starting_timestamp, Self::get_timestamp())` を呼び出します。

* **引数：** `starting_timestamp` — 計測開始時に `get_timestamp` で取得したタイムスタンプ
* **戻り値：** 経過時間を表す [`TimeSpan`](../System/TimeSpan.md)

### get_elapsed_time_between
[コード例を見る](../../examples/System.Diagnostics/Stopwatch.md#get_elapsed_time_between)

```rust
pub const fn get_elapsed_time_between(
    starting_timestamp: u64,
    ending_timestamp: u64,
) -> TimeSpan
```

2 つのタイムスタンプ間の経過時間を [`TimeSpan`](../System/TimeSpan.md) として計算します。`const fn` であり、`i128` へ変換して `saturating_sub` で差分を計算します。

* **引数：**
  * `starting_timestamp` — 開始タイムスタンプ
  * `ending_timestamp` — 終了タイムスタンプ
* **戻り値：** 2 点間の差分を表す [`TimeSpan`](../System/TimeSpan.md)
* **境界挙動：** `ending_timestamp == starting_timestamp` の場合は `TimeSpan::ZERO` を返し、`ending_timestamp < starting_timestamp` の場合は負の [`TimeSpan`](../System/TimeSpan.md) を返します。

### start_new
[コード例を見る](../../examples/System.Diagnostics/Stopwatch.md#start_new)

```rust
pub fn start_new() -> Self
```

新しい `Stopwatch` インスタンスを生成すると同時に計測を開始して返します。`Stopwatch::new()` の直後に `start()` を呼ぶ操作と同等です。

* **引数：** なし
* **戻り値：** 計測中の `Stopwatch` インスタンス

### start
[コード例を見る](../../examples/System.Diagnostics/Stopwatch.md#start)

```rust
pub fn start(&mut self)
```

タイマーが停止中であれば計測を開始（または前回の停止位置から累積を維持したまま再開）します。既に計測中の場合は何も変更しません（べき等）。

* **引数：** なし
* **戻り値：** なし

### stop
[コード例を見る](../../examples/System.Diagnostics/Stopwatch.md#stop)

```rust
pub fn stop(&mut self)
```

タイマーが計測中であれば停止し、直近の `start` / `start_new` / `restart` からの経過時間を内部の累積時間へ飽和加算（`saturating_add`）します。既に停止中の場合は何も変更しません。

* **引数：** なし
* **戻り値：** なし

### reset
[コード例を見る](../../examples/System.Diagnostics/Stopwatch.md#reset)

```rust
pub fn reset(&mut self)
```

計測を停止し、内部の累積経過時間を `0` ナノ秒へ初期化します。

* **引数：** なし
* **戻り値：** なし

### restart
[コード例を見る](../../examples/System.Diagnostics/Stopwatch.md#restart)

```rust
pub fn restart(&mut self)
```

内部の累積経過時間を `0` ナノ秒へ初期化し、即座に現在時刻から計測を開始します。

* **引数：** なし
* **戻り値：** なし

### is_running
[コード例を見る](../../examples/System.Diagnostics/Stopwatch.md#is_running)

```rust
pub const fn is_running(&self) -> bool
```

タイマーが現在計測中であるかを判定します。

* **引数：** なし
* **戻り値：** 計測中であれば `true`、停止中であれば `false`

### elapsed_nanos
[コード例を見る](../../examples/System.Diagnostics/Stopwatch.md#elapsed_nanos)

```rust
pub fn elapsed_nanos(&self) -> u64
```

タイマーに累積されている合計経過時間をナノ秒で返します。計測中であれば累積時間に加えて開始時刻から現在までの差分を飽和加算した値を返します。

* **引数：** なし
* **戻り値：** 合計経過時間（ナノ秒、`u64`）

### elapsed_micros
[コード例を見る](../../examples/System.Diagnostics/Stopwatch.md#elapsed_micros)

```rust
pub fn elapsed_micros(&self) -> i64
```

`elapsed_nanos()` を `1_000` で除算してマイクロ秒単位の `i64` として返します（端数切り捨て）。

* **引数：** なし
* **戻り値：** 合計経過時間（マイクロ秒、`i64`）

### elapsed_millis
[コード例を見る](../../examples/System.Diagnostics/Stopwatch.md#elapsed_millis)

```rust
pub fn elapsed_millis(&self) -> i64
```

`elapsed_nanos()` を `1_000_000` で除算してミリ秒単位の `i64` として返します（端数切り捨て）。

* **引数：** なし
* **戻り値：** 合計経過時間（ミリ秒、`i64`）

### elapsed
[コード例を見る](../../examples/System.Diagnostics/Stopwatch.md#elapsed)

```rust
pub fn elapsed(&self) -> TimeSpan
```

`elapsed_nanos()` から [`TimeSpan`](../System/TimeSpan.md) を生成して返します。

* **引数：** なし
* **戻り値：** 合計経過時間を表す [`TimeSpan`](../System/TimeSpan.md)
