[仕様トップ](../index.md) > [System.Threading](./index.md) > OnceLock ｜ [このクラスのコード例一覧へ](../../examples/System.Threading/OnceLock.md)

# OnceLock

最大 1 回だけスレッド安全に値を初期化・格納できる同期セル `OnceLock<T>` です。`AtomicU8` の状態遷移（未初期化・初期化中・初期化済み）と内部の [`Mutex<()>`](./Mutex.md) + [`Condvar`](./Condvar.md) による待機機構を組み合わせ、複数スレッドからの同時初期化競合を 1 回に調停します。

* **名前空間：** `dotrs::System::Threading::OnceLock`（`dotrs::prelude::OnceLock` でも再公開）
* **対応する .NET 11 型：** `System.Threading.LazyInitializer`（および 1 回限り初期化の `System.Lazy<T>` の値保持部分）
* **必要な Cargo Feature：** なし（常時有効）
* **ジェネリック型定義：** `pub struct OnceLock<T>`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **Poison なしの失敗時リカバリ：** [`get_or_try_init`](#get_or_try_init) に渡した初期化クロージャが `Err(err)` を返した場合、`OnceLock` は Poison 状態にはならず即座に未初期化状態へ戻り、待機中スレッドを 1 つ起床させます（`notify_one`）。後続のスレッドや再呼び出しで初期化をリトライできます。
> * **完全 `const fn` 構築とゼロロック高速読み取り：** [`OnceLock::new`](#new) は `const fn` であり `static` 変数に配置できます。初期化完了後の [`get`](#get) 呼び出しは `Ordering::Acquire` のアトミックロードのみで完了し、ミューテックスを取得しません。
> * **Rust 借用規則に基づく `take` / `into_inner` / `get_mut`：** セル自体への排他所有権（`&mut self` または `self`）がある場合に限り、初期化済みの値を取り出して未初期化状態へ戻す [`take`](#take) や、セルを消費する [`into_inner`](#into_inner)、ロックなし可変参照 [`get_mut`](#get_mut) を利用できます。

---

## トレイト実装一覧

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `Send` | `T: Send` | 別スレッドへ `OnceLock<T>` の所有権を移動できます |
| `Sync` | `T: Send + Sync` | `&OnceLock<T>` を複数スレッド間で共有できます |
| `Drop` | 無条件 | セルが初期化済み状態の場合、格納されている `T` をドロップします |
| `Default` | 無条件 | [`OnceLock::new()`](#new) と同じ未初期化セルを返します |
| `From<T>` | 無条件 | `value` を格納した初期化済み `OnceLock<T>` を生成します |
| `Clone` | `T: Clone` | 初期化済みなら `v.clone()` を格納した新セルを、未初期化なら空セルを返します |
| `PartialEq` | `T: PartialEq` | `self.get() == other.get()` により等価判定します |
| `Eq` | `T: Eq` | `PartialEq` に準拠する同値関係を実装します |
| `core::fmt::Debug` | `T: fmt::Debug` | `OnceLock(Some(...))` または `OnceLock(None)` として出力します |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 未初期化状態の `OnceLock<T>` を生成します（`const fn`） | [例](../../examples/System.Threading/OnceLock.md#new) |
| `get` | 独自拡張 | `Option<&T>` | 初期化済みであれば内部値への共有参照を返します | [例](../../examples/System.Threading/OnceLock.md#get) |
| `get_mut` | 独自拡張 | `Option<&mut T>` | 排他借用下で初期化済み値への可変参照を返します | [例](../../examples/System.Threading/OnceLock.md#get_mut) |
| `set` | 独自拡張 | `Result<(), T>` | 未初期化なら値を格納し、初期化済みなら引数を返却します | [例](../../examples/System.Threading/OnceLock.md#set) |
| `get_or_init` | `LazyInitializer.EnsureInitialized<T>(ref T, Func<T>)` | `&T` | 未初期化時に 1 回だけ初期化関数を実行して参照を返します | [例](../../examples/System.Threading/OnceLock.md#get_or_init) |
| `get_or_try_init` | 独自拡張 | `Result<&T, E>` | 失敗し得る初期化関数を実行し、失敗時は未初期化へ戻します | [例](../../examples/System.Threading/OnceLock.md#get_or_try_init) |
| `take` | 独自拡張 | `Option<T>` | 排他借用下で値を取り出し未初期化状態へ戻します | [例](../../examples/System.Threading/OnceLock.md#take) |
| `into_inner` | 独自拡張 | `Option<T>` | セルを消費し初期化済みの値があれば所有権を返します | [例](../../examples/System.Threading/OnceLock.md#into_inner) |

---

## メソッド詳細

### new
[コード例を見る](../../examples/System.Threading/OnceLock.md#new)

```rust
pub const fn new() -> Self
```

未初期化状態の `OnceLock<T>` を生成します。`const fn` であるため、`static` 変数としてそのまま宣言できます。

* **引数：** なし
* **戻り値：** 未初期化状態の `OnceLock<T>`

### get
[コード例を見る](../../examples/System.Threading/OnceLock.md#get)

```rust
pub fn get(&self) -> Option<&T>
```

既に値が格納されていれば内部値への共有参照 `Some(&T)` を返し、まだ未初期化または別スレッドが初期化実行中であれば `None` を返します。ブロックは発生しません。

* **引数：** なし
* **戻り値：** 初期化済みなら `Some(&T)`、そうでなければ `None`

### get_mut
[コード例を見る](../../examples/System.Threading/OnceLock.md#get_mut)

```rust
pub fn get_mut(&mut self) -> Option<&mut T>
```

`&mut self`（排他借用）の下で、初期化済みの内部値への可変参照 `Some(&mut T)` を返します。未初期化の場合は `None` を返します。

* **引数：** なし
* **戻り値：** 初期化済みなら `Some(&mut T)`、未初期化なら `None`

### set
[コード例を見る](../../examples/System.Threading/OnceLock.md#set)

```rust
pub fn set(&self, value: T) -> Result<(), T>
```

セルが未初期化であれば `value` を格納して `Ok(())` を返します。別スレッドの競合を含め既に初期化済みであった場合は、格納を行わず渡された `value` をそのまま `Err(value)` として呼び出し元へ返却します。

* **引数：**
  * `value: T` — 格納する値
* **戻り値：** 新規格納に成功した場合は `Ok(())`、既に値が格納されていた場合は `Err(value)`
* **境界挙動：** 別スレッドが [`get_or_init`](#get_or_init) 等で初期化処理を実行中の場合、その初期化が完了するまで待機したうえで、完了結果に応じて `Ok(())` または `Err(value)` を返します。

### get_or_init
[コード例を見る](../../examples/System.Threading/OnceLock.md#get_or_init)

```rust
pub fn get_or_init<F: FnOnce() -> T>(&self, f: F) -> &T
```

既に初期化済みであれば即座に内部値への参照 `&T` を返します。未初期化の場合は初期化関数 `f` を 1 回だけ実行して値を格納し、その参照を返します。別スレッドが同時に初期化を行っている場合は完了まで待機し、その初期化結果を共有参照として返します。

* **引数：**
  * `f: F` — 未初期化時のみ 1 回実行される初期化クロージャ（`FnOnce() -> T`）
* **戻り値：** 初期化済み内部値への共有参照 `&T`
* **境界挙動：** 初期化関数 `f` の内部から同じ `OnceLock` に対して再入的に `get_or_init` / `get_or_try_init` / `set` を呼び出すとデッドロックします。

### get_or_try_init
[コード例を見る](../../examples/System.Threading/OnceLock.md#get_or_try_init)

```rust
pub fn get_or_try_init<F, E>(&self, f: F) -> Result<&T, E>
where
    F: FnOnce() -> Result<T, E>,
```

既に初期化済みであれば `Ok(&T)` を返します。未初期化であれば初期化関数 `f` を実行し、`Ok(val)` を返した場合は値を格納して待機中の他スレッドすべてを起床させたうえで `Ok(&T)` を返します。`Err(err)` を返した場合は Poison 状態にはせず未初期化状態へ戻し、待機中スレッドを 1 つ起床させたうえで `Err(err)` を返します。

* **引数：**
  * `f: F` — 失敗し得る初期化クロージャ（`FnOnce() -> Result<T, E>`）
* **戻り値：** 初期化に成功または既に初期化済みの場合は `Ok(&T)`、`f` が失敗した場合は `Err(err)`
* **エラー条件：** `f()` が `Err(err)` を返した場合、セルは未初期化状態へ復帰し、後続の呼び出しで再度初期化を試行できます。

### take
[コード例を見る](../../examples/System.Threading/OnceLock.md#take)

```rust
pub fn take(&mut self) -> Option<T>
```

`&mut self`（排他借用）の下で格納済みの値を取り出して所有権を返し、セルを未初期化状態へ戻します。未初期化の場合は `None` を返します。

* **引数：** なし
* **戻り値：** 値が存在した場合は `Some(T)`、未初期化だった場合は `None`

### into_inner
[コード例を見る](../../examples/System.Threading/OnceLock.md#into_inner)

```rust
pub fn into_inner(mut self) -> Option<T>
```

`OnceLock<T>` の所有権を消費し、初期化済みの値が格納されていれば `Some(T)` を、未初期化であれば `None` を返します。

* **引数：** なし
* **戻り値：** 値が存在した場合は `Some(T)`、未初期化だった場合は `None`
