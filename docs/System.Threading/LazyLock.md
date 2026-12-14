[仕様トップ](../index.md) > [System.Threading](./index.md) > LazyLock ｜ [このクラスのコード例一覧へ](../../examples/System.Threading/LazyLock.md)

# LazyLock

初回アクセス時に 1 回だけ初期化クロージャ／関数を実行し、以降のアクセスではその計算済み値を共有参照として返す遅延評価スレッド安全セル `LazyLock<T, F>` です。[`OnceLock<T>`](./OnceLock.md) と [`Mutex<Option<F>>`](./Mutex.md) を組み合わせることで、環境をキャプチャするクロージャを保持したまま `static` や複数スレッド間での安全な遅延初期化を実現します。

* **名前空間：** `dotrs::System::Threading::LazyLock`（`dotrs::prelude::LazyLock` でも再公開）
* **対応する .NET 11 型：** `System.Lazy<T>`
* **必要な Cargo Feature：** なし（常時有効）
* **ジェネリック型定義：** `pub struct LazyLock<T, F = fn() -> T>`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **Rust 標準 `Deref` による透過的アクセス：** .NET の `Lazy<T>` は `.Value` プロパティを通じて値を取り出しますが、`dotrs` の `LazyLock<T, F>` は `Deref<Target = T>` を実装しているため、`*lazy` や `lazy.method()` のように直接 `T` として参照できます。
> * **強制初期化と非強制参照の関連関数（`this: &Self` 形式）：** `T` 自体のメソッド名と衝突しないよう、[`LazyLock::force(&cell)`](#force) および [`LazyLock::get(&cell)`](#get) は `&self` メソッドではなく関連関数として定義されています。
> * **キャプチャ付きクロージャ対応と `const fn` 構築：** [`LazyLock::new`](#new) は `const fn` であり、`fn() -> T` の関数ポインタを使えばそのまま `static` 変数として宣言できます。また、`Arc<LazyLock<T, F>>` 等と組み合わせれば外部変数を `move` キャプチャした `FnOnce() -> T` クロージャもそのまま遅延評価できます。
> * **Poison なし・確実な 1 回評価：** `F: FnOnce() -> T` の初期化関数は [`Mutex<Option<F>>`](./Mutex.md) から `take()` されて厳密に 1 回だけ呼び出されます。`panic = "abort"` 前提のため、.NET の `LazyThreadSafetyMode.ExecutionAndPublication` の例外キャッシュに相当する Poison 状態はありません。

---

## トレイト実装一覧

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `Deref` (`Target = T`) | `F: FnOnce() -> T` | 内部で [`LazyLock::force(self)`](#force) を呼び出し、初期化済みの `&T` を返します |
| `Default` | `T: Default`（`F = fn() -> T`） | `LazyLock::new(T::default)` により `T::default()` を遅延実行するセルを返します |
| `core::fmt::Debug` | `T: fmt::Debug` | 初期化済みなら `LazyLock { value: v }`、未初期化なら強制初期化せず `LazyLock { value: <uninit> }` を出力します |
| `Send` / `Sync`（自動導出） | `T: Send + Sync`, `F: Send` | 内部の `OnceLock<T>` と `Mutex<Option<F>>` に基づき自動導出されます |

---

## メソッド一覧

| 関数 / メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new Lazy<T>(Func<T>)` | `Self` | 初期化関数を保持する未初期化状態の `LazyLock` を生成します（`const fn`） | [例](../../examples/System.Threading/LazyLock.md#new) |
| `force` | `Lazy<T>.Value` | `&T` | 未初期化であれば初期化を実行し、内部値への共有参照を返します | [例](../../examples/System.Threading/LazyLock.md#force) |
| `get` | `Lazy<T>.IsValueCreated` 相当 | `Option<&T>` | 初期化を強制せず、既に初期化済みの場合のみ共有参照を返します | [例](../../examples/System.Threading/LazyLock.md#get) |

---

## メソッド詳細

### new
[コード例を見る](../../examples/System.Threading/LazyLock.md#new)

```rust
pub const fn new(f: F) -> Self
```

指定された初期化関数またはクロージャ `f` を保持する未初期化状態の `LazyLock<T, F>` を生成します。この時点では `f` は呼び出されません。`const fn` であるため、`fn() -> T` 型の関数ポインタ等を渡して `static` 変数を定義できます。

* **引数：**
  * `f: F` — 初回アクセス時に 1 回だけ評価される初期化関数／クロージャ
* **戻り値：** 未初期化状態の `LazyLock<T, F>`

### force
[コード例を見る](../../examples/System.Threading/LazyLock.md#force)

```rust
pub fn force(this: &Self) -> &T
```

`this` が未初期化であれば保持している初期化関数 `f` を 1 回だけ実行して結果を格納し、内部値への共有参照 `&T` を返します。既に初期化済みであれば即座に `&T` を返します。`Deref::deref` も内部で `Self::force(self)` を呼び出します。

* **引数：**
  * `this: &Self` — 対象の `LazyLock` への共有参照
* **戻り値：** 初期化された内部値への共有参照 `&T`
* **境界挙動：** 複数スレッドから同時に呼ばれた場合、初期化関数は厳密に 1 回だけ実行され、他のスレッドは初期化完了を待機したうえで同一の値への参照を受け取ります。初期化関数内部から同じ `LazyLock` へ再帰的にアクセスするとデッドロックします。

### get
[コード例を見る](../../examples/System.Threading/LazyLock.md#get)

```rust
pub fn get(this: &Self) -> Option<&T>
```

遅延初期化を強制せずに現在の状態を調べ、既に初期化が完了している場合のみ `Some(&T)` を返します。未初期化または初期化処理の実行中であれば `None` を返します。

* **引数：**
  * `this: &Self` — 対象の `LazyLock` への共有参照
* **戻り値：** 初期化済みであれば `Some(&T)`、未初期化であれば `None`
