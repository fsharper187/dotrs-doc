[仕様トップ](../index.md) > [System.Threading](./index.md) > Mutex ｜ [このクラスのコード例一覧へ](../../examples/System.Threading/Mutex.md)

# Mutex

複数スレッド間で共有データへの排他的アクセスを保護する同期ミューテックス `Mutex<T>` です。Windows では `SRWLOCK`、Linux では `AtomicU32` + `futex` システムコールを直接利用し、標準ライブラリ非依存の軽量な排他制御を実現します。

* **名前空間：** `dotrs::System::Threading::Mutex`（`dotrs::prelude::Mutex` でも再公開）
* **対応する .NET 11 型：** `System.Threading.Mutex` / `System.Threading.Lock`
* **必要な Cargo Feature：** なし（常時有効）
* **ジェネリック型定義：** `pub struct Mutex<T>`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **データ所有型 RAII ロック（Poison なし）：** .NET の `Mutex` / `Lock` は保護対象データを分離して保持し、呼び出し側で `WaitOne` / `ReleaseMutex` や `EnterScope` を管理しますが、`dotrs` の `Mutex<T>` は保護値 `T` を内部に保持し、[`lock`](#lock) / [`try_lock`](#try_lock) が返す [`MutexGuard<'_, T>`](./types/MutexGuard.md) のスコープ終了（`Drop`）で自動解放されます。
> * **`LockResult` / Poison の廃止：** `dotrs` は `panic = "abort"` を前提としているため、`std::sync::Mutex` のようなポイズニング（`PoisonError`）は発生しません。[`lock`](#lock) は `Result` を返さず直接 [`MutexGuard<'_, T>`](./types/MutexGuard.md) を返します。
> * **完全 `const fn` 構築と非再帰性：** [`Mutex::new`](#new) は `const fn` であり、`static` 変数としてそのまま定義できます。一方で OS の `SRWLOCK` / `futex` ベースであるため非再帰（non-reentrant）であり、同一スレッドが保持中に再度 [`lock`](#lock) を呼ぶとデッドロックします（.NET の `Monitor` / `Lock` のような再帰カウントはありません）。
> * **プロセス跨ぎ名前付きミューテックス非対応：** .NET の名前付きシステムワイド `Mutex` には対応せず、同一プロセス内のスレッド間同期専用です。

---

## トレイト実装一覧

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `Send` | `T: Send` | 別スレッドへ `Mutex<T>` の所有権を移動できます |
| `Sync` | `T: Send` | `&Mutex<T>` を複数スレッド間で安全に共有できます（`T: Sync` は不要です） |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new Lock()` / `new Mutex()` | `Self` | 初期値を格納した未ロック状態の `Mutex<T>` を生成します（`const fn`） | [例](../../examples/System.Threading/Mutex.md#new) |
| `lock` | `Lock.EnterScope()` / `WaitOne()` | [`MutexGuard<'_, T>`](./types/MutexGuard.md) | ロックを取得できるまで待機し、RAII ガードを返します | [例](../../examples/System.Threading/Mutex.md#lock) |
| `try_lock` | `Lock.TryEnter()` / `WaitOne(0)` | [`Option<MutexGuard<'_, T>>`](./types/MutexGuard.md) | 待機せずに即座にロック取得を試みます | [例](../../examples/System.Threading/Mutex.md#try_lock) |

---

## メソッド詳細

### new
[コード例を見る](../../examples/System.Threading/Mutex.md#new)

```rust
pub const fn new(value: T) -> Self
```

指定された値 `value` を保持する未ロック状態の `Mutex<T>` を生成します。`const fn` であるため、`static` 変数や定数式内でも直接初期化できます。

* **引数：**
  * `value: T` — ミューテックスで保護する初期値
* **戻り値：** 未ロック状態の `Mutex<T>`

### lock
[コード例を見る](../../examples/System.Threading/Mutex.md#lock)

```rust
pub fn lock(&self) -> MutexGuard<'_, T>
```

現在のスレッドが排他ロックを取得できるまで待機し、内部データ `T` への読み書きアクセスを提供する RAII ガード [`MutexGuard<'_, T>`](./types/MutexGuard.md) を返します。返却されたガードがスコープを抜けてドロップされると自動的にロックが解放されます。

* **引数：** なし
* **戻り値：** 排他アクセス権を持つ [`MutexGuard<'_, T>`](./types/MutexGuard.md)
* **境界挙動：** 非再帰ロックであるため、現在のスレッドが既にこの `Mutex` の [`MutexGuard`](./types/MutexGuard.md) を保持している状態で再度 `lock()` を呼び出すとデッドロックします。また、[`Condvar::wait`](./Condvar.md#wait) / [`Condvar::wait_timeout`](./Condvar.md#wait_timeout) に渡すガードとして使用できます。

### try_lock
[コード例を見る](../../examples/System.Threading/Mutex.md#try_lock)

```rust
pub fn try_lock(&self) -> Option<MutexGuard<'_, T>>
```

ロックが現在どのスレッドにも保持されていない場合のみ即座にロックを取得して `Some(MutexGuard<'_, T>)` を返します。既に他のスレッド（または同一スレッド）が保持している場合はブロックせず即座に `None` を返します。

* **引数：** なし
* **戻り値：** 取得できた場合は `Some(MutexGuard<'_, T>)`、競合時は `None`
