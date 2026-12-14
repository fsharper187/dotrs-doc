[仕様トップ](../index.md) > [System.Threading](./index.md) > CancellationTokenSource ｜ [このクラスのコード例一覧へ](../../examples/System.Threading/CancellationTokenSource.md)

# CancellationTokenSource

非同期処理に対するキャンセル通知の発行元（制御側）です。[`token`](#token) メソッドで監視側の [`CancellationToken`](./types/CancellationToken.md) を取り出してタスクへ渡し、[`cancel`](#cancel) または [`cancel_after_ms`](#cancel_after_ms) で一斉にキャンセルを通知します。さらに [`create_linked`](#create_linked) / [`create_linked2`](#create_linked2) により、複数の親トークンに連動する階層的なキャンセル構成も構築できます。

* **名前空間：** `dotrs::System::Threading::CancellationTokenSource`（`dotrs::prelude::CancellationTokenSource` でも再公開）
* **対応する .NET 11 型：** `System.Threading.CancellationTokenSource`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **親トークン連動のメモリ安全管理：** [`create_linked`](#create_linked) / [`create_linked2`](#create_linked2) は親の内部状態に `Weak` 参照として子ソースを登録します。親が生きている間に子がドロップされた場合も、子側へ強参照リークを残さず、子登録数が 16 件を超えたタイミングで無効な `Weak` エントリを自動圧縮（`retain`）します。
> * **単方向伝播・複数トークン対応：** 親トークンのいずれかがキャンセルされると子ソースへ即座に伝播して全待機 `Waker` を起床させますが、子ソースの [`cancel`](#cancel) は親トークンへ逆伝播しません。[`CancellationToken::none()`](./types/CancellationToken.md#none) を混在させて渡した場合も安全に無視されます。
> * **遅延キャンセルの `u32` ミリ秒指定：** .NET の `CancelAfter(TimeSpan)` / `Dispose` 相当に対し、`dotrs` では [`cancel_after_ms`](#cancel_after_ms) を提供し、`Arc` 参照カウントにより明示的 `Dispose` なしで安全に破棄できます。タイマー予約は `Weak` 保持のため、ソースが先にドロップされてもリソースリークしません。

---

## トレイト実装一覧

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `Default` | 無条件 | [`CancellationTokenSource::new()`](#new) と同じ未キャンセル状態のソースを生成します |
| `Send` / `Sync`（自動導出） | 無条件 | 内部状態が `Arc<Mutex<CancellationState>>` のため、スレッド間で安全に移動・共有できます |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new CancellationTokenSource()` | `Self` | 未キャンセル状態の新しいソースを生成します | [例](../../examples/System.Threading/CancellationTokenSource.md#new) |
| `create_linked` | `CreateLinkedTokenSource(params CancellationToken[])` | `Self` | 複数の親トークンのいずれかがキャンセルされると連動キャンセルするソースを生成します | [例](../../examples/System.Threading/CancellationTokenSource.md#create_linked) |
| `create_linked2` | `CreateLinkedTokenSource(t1, t2)` | `Self` | 2 つの親トークンのいずれかがキャンセルされると連動キャンセルするソースを生成します | [例](../../examples/System.Threading/CancellationTokenSource.md#create_linked2) |
| `token` | `Token` | [`CancellationToken`](./types/CancellationToken.md) | 監視側タスクへ渡すキャンセルトークンを取得します | [例](../../examples/System.Threading/CancellationTokenSource.md#token) |
| `is_cancellation_requested` | `IsCancellationRequested` | `bool` | すでにキャンセル要求が出されているかを返します | [例](../../examples/System.Threading/CancellationTokenSource.md#is_cancellation_requested) |
| `cancel` | `Cancel()` | `()` | 即座にキャンセルを要求し、待機中の全タスクと連動子ソースを起床・伝播します | [例](../../examples/System.Threading/CancellationTokenSource.md#cancel) |
| `cancel_after_ms` | `CancelAfter(int)` | `()` | 指定ミリ秒後に自動でキャンセルを発行します（`0` は即時キャンセル） | [例](../../examples/System.Threading/CancellationTokenSource.md#cancel_after_ms) |

---

## メソッド詳細

### new
[コード例を見る](../../examples/System.Threading/CancellationTokenSource.md#new)

```rust
pub fn new() -> Self
```

未キャンセル状態の新しい `CancellationTokenSource` を生成します。

* **引数：** なし
* **戻り値：** 新しい `CancellationTokenSource`

### create_linked
[コード例を見る](../../examples/System.Threading/CancellationTokenSource.md#create_linked)

```rust
pub fn create_linked(tokens: &[CancellationToken]) -> Self
```

複数の親 [`CancellationToken`](./types/CancellationToken.md) のスライスを受け取り、そのいずれかがキャンセルされたときに連動してキャンセルされる新しい `CancellationTokenSource` を生成します。

* **引数：**
  * `tokens: &[CancellationToken]` — 連動元となる親トークンのスライス
* **戻り値：** 親トークン群にリンクされた新しい `CancellationTokenSource`
* **境界挙動：**
  * 引数の中にすでにキャンセル済みのトークンが含まれていた場合、生成時点で即座にキャンセル済み状態の `CancellationTokenSource` を返します。
  * 登録処理中に別のスレッドから親がキャンセルされた場合も競合を見逃さず子ソースを即座にキャンセルします。
  * [`CancellationToken::none()`](./types/CancellationToken.md#none) はキャンセル不能のため登録をスキップします。空スライス `&[]` を渡した場合は通常の未リンクソースと同等に動作します。

### create_linked2
[コード例を見る](../../examples/System.Threading/CancellationTokenSource.md#create_linked2)

```rust
pub fn create_linked2(first: &CancellationToken, second: &CancellationToken) -> Self
```

2 つの親 [`CancellationToken`](./types/CancellationToken.md) のいずれかがキャンセルされたときに連動してキャンセルされる新しい `CancellationTokenSource` を生成します。内部では `Self::create_linked(&[first.clone(), second.clone()])` を呼び出します。

* **引数：**
  * `first: &CancellationToken` — 1 つ目の親トークン
  * `second: &CancellationToken` — 2 つ目の親トークン
* **戻り値：** 2 つの親トークンにリンクされた新しい `CancellationTokenSource`

### token
[コード例を見る](../../examples/System.Threading/CancellationTokenSource.md#token)

```rust
pub fn token(&self) -> CancellationToken
```

このソースに紐づく監視用の [`CancellationToken`](./types/CancellationToken.md) を生成して返します。

* **引数：** なし
* **戻り値：** 同じ内部状態を共有する [`CancellationToken`](./types/CancellationToken.md)

### is_cancellation_requested
[コード例を見る](../../examples/System.Threading/CancellationTokenSource.md#is_cancellation_requested)

```rust
pub fn is_cancellation_requested(&self) -> bool
```

このソースに対してすでにキャンセル要求が出されているかを返します。

* **引数：** なし
* **戻り値：** キャンセル済みであれば `true`、未キャンセルであれば `false`

### cancel
[コード例を見る](../../examples/System.Threading/CancellationTokenSource.md#cancel)

```rust
pub fn cancel(&self)
```

即座にキャンセルを要求し、待機中のすべてのタスクの `Waker` を起床させるとともに、[`create_linked`](#create_linked) / [`create_linked2`](#create_linked2) で接続された子孫ソースへも非再帰（イテレーティブ）にキャンセルを伝播します。

* **引数：** なし
* **戻り値：** なし
* **境界挙動：** 複数回呼び出しても冪等であり、2 回目以降は何も行いません。また `Waker` の起床処理は内部ロックを解放した状態で実行されるため、コールバック内での再入によるデッドロックを起こしません。

### cancel_after_ms
[コード例を見る](../../examples/System.Threading/CancellationTokenSource.md#cancel_after_ms)

```rust
pub fn cancel_after_ms(&self, millis: u32)
```

指定されたミリ秒数 `millis` の経過後に自動で [`cancel`](#cancel) を発行するようタイマースケジューラへ予約します。

* **引数：**
  * `millis: u32` — 自動キャンセルまでの遅延時間（ミリ秒）
* **戻り値：** なし
* **境界挙動：**
  * `millis == 0` の場合はタイマー予約を行わず即座に [`cancel`](#cancel) を実行します。
  * タイマーキューへは `Weak` 参照で登録されるため、発火前に `CancellationTokenSource` および関連する全 [`CancellationToken`](./types/CancellationToken.md) がドロップされた場合は発火時に安全にスキップされます。
