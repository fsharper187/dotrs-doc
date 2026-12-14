[仕様トップ](../index.md) > [System.Threading](./index.md) > RwLock ｜ [このクラスのコード例一覧へ](../../examples/System.Threading/RwLock.md)

# RwLock

複数のスレッドによる同時読み取り（共有ロック）と、単一スレッドによる排他書き込み（排他ロック）を両立する読み書きロック `RwLock<T>` です。Windows では `SRWLOCK`、Linux では `pthread_rwlock_t` を直接ラップしており、Poison なし・Panic-Free で動作します。

* **名前空間：** `dotrs::System::Threading::RwLock`（`dotrs::prelude::RwLock` でも再公開）
* **対応する .NET 11 型：** `System.Threading.ReaderWriterLockSlim`
* **必要な Cargo Feature：** なし（常時有効）
* **ジェネリック型定義：** `pub struct RwLock<T>`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **データ所有型 RAII ロック（Poison なし）：** .NET の `ReaderWriterLockSlim` はロック状態のみを管理し `EnterReadLock` / `ExitReadLock` を手動対で呼び出しますが、`dotrs` の `RwLock<T>` は保護データ `T` を内包し、[`RwLockReadGuard<'_, T>`](./types/RwLockGuards.md)（不変借用）および [`RwLockWriteGuard<'_, T>`](./types/RwLockGuards.md)（可変借用）の `Drop` により確実に解放されます。また `panic = "abort"` 前提のため Poison 状態は存在しません。
> * **ロックアップグレードと再帰ロックの非対応：** .NET の `EnterUpgradeableReadLock` や `LockRecursionPolicy.SupportsRecursion` に相当する機能はありません。同一スレッドが読み取りロックを保持したまま [`write`](#write) を呼ぶ、あるいは書き込みロック保持中に再度 [`read`](#read) / [`write`](#write) を呼ぶとデッドロック（Linux では `pthread_rwlock_*` がエラー返却時にプロセス終了コード `101` で終了）する可能性があります。
> * **完全 `const fn` 構築と非ブロッキングの `Debug` 表示：** [`RwLock::new`](#new) は `const fn` であり `static` 変数として定義できます。`Debug` 出力時は [`try_read`](#try_read) を試み、他スレッドが書き込みロック保持中の場合はブロックせず `RwLock { data: <locked> }` を出力します。

---

## トレイト実装一覧

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `Send` | `T: Send` | `RwLock<T>` の所有権を別スレッドへ移動できます |
| `Sync` | `T: Send + Sync` | `&RwLock<T>` を複数スレッド間で共有できます（複数リーダー同時参照のため `T: Sync` が必要） |
| `Default` | `T: Default` | `RwLock::new(T::default())` を返します |
| `From<T>` | 無条件 | `RwLock::new(value)` により値から変換します |
| `core::fmt::Debug` | `T: fmt::Debug` | `try_read()` が成功すれば内部値を、競合中なら `<locked>` を表示します |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new ReaderWriterLockSlim()` | `Self` | 初期値を格納した新しい `RwLock<T>` を生成します（`const fn`） | [例](../../examples/System.Threading/RwLock.md#new) |
| `read` | `EnterReadLock()` | [`RwLockReadGuard<'_, T>`](./types/RwLockGuards.md) | 共有読み取りロックを取得できるまで待機します | [例](../../examples/System.Threading/RwLock.md#read) |
| `try_read` | `TryEnterReadLock(0)` | [`Option<RwLockReadGuard<'_, T>>`](./types/RwLockGuards.md) | 待機せずに共有読み取りロックの取得を試みます | [例](../../examples/System.Threading/RwLock.md#try_read) |
| `write` | `EnterWriteLock()` | [`RwLockWriteGuard<'_, T>`](./types/RwLockGuards.md) | 排他書き込みロックを取得できるまで待機します | [例](../../examples/System.Threading/RwLock.md#write) |
| `try_write` | `TryEnterWriteLock(0)` | [`Option<RwLockWriteGuard<'_, T>>`](./types/RwLockGuards.md) | 待機せずに排他書き込みロックの取得を試みます | [例](../../examples/System.Threading/RwLock.md#try_write) |
| `get_mut` | 独自拡張 | `&mut T` | 排他借用下でロック操作なしに内部データへの可変参照を返します | [例](../../examples/System.Threading/RwLock.md#get_mut) |
| `into_inner` | 独自拡張 | `T` | ロックを消費して内部データの所有権を取り出します | [例](../../examples/System.Threading/RwLock.md#into_inner) |

---

## メソッド詳細

### new
[コード例を見る](../../examples/System.Threading/RwLock.md#new)

```rust
pub const fn new(value: T) -> Self
```

指定された初期値 `value` を保持する未ロック状態の `RwLock<T>` を生成します。`const fn` であるため、`static` 変数や定数式内でも初期化できます。

* **引数：**
  * `value: T` — 読み書きロックで保護する初期値
* **戻り値：** 未ロック状態の `RwLock<T>`

### read
[コード例を見る](../../examples/System.Threading/RwLock.md#read)

```rust
pub fn read(&self) -> RwLockReadGuard<'_, T>
```

共有読み取りロックを取得し、取得できるまで現在のスレッドをブロックします。他のスレッドが書き込みロックを保持していない限り、複数のスレッドが同時に読み取りロックを取得できます。

* **引数：** なし
* **戻り値：** 不変参照アクセスを提供する [`RwLockReadGuard<'_, T>`](./types/RwLockGuards.md)
* **境界挙動：** 同一スレッドが書き込みロックを保持している状態で呼び出すとデッドロック（Linux では `pthread_rwlock_rdlock` エラー時に終了コード `101`）になります。また、読み取り側が別スレッドに書き込みロック取得を待たせている間に再帰的に `read()` を呼ぶと、ライター優先実装の OS ではデッドロックする可能性があります。

### try_read
[コード例を見る](../../examples/System.Threading/RwLock.md#try_read)

```rust
pub fn try_read(&self) -> Option<RwLockReadGuard<'_, T>>
```

共有読み取りロックを待機せずに即座に取得します。他スレッドが書き込みロックを保持している等により即座に取得できない場合は `None` を返します。

* **引数：** なし
* **戻り値：** 取得できた場合は `Some(RwLockReadGuard<'_, T>)`、取得できない場合は `None`

### write
[コード例を見る](../../examples/System.Threading/RwLock.md#write)

```rust
pub fn write(&self) -> RwLockWriteGuard<'_, T>
```

排他書き込みロックを取得し、すべての既存の読み取りロック・書き込みロックが解放されるまで現在のスレッドをブロックします。

* **引数：** なし
* **戻り値：** 可変参照アクセスを提供する [`RwLockWriteGuard<'_, T>`](./types/RwLockGuards.md)
* **境界挙動：** 同一スレッドがすでに読み取りロックまたは書き込みロックを保持している状態で呼び出すとデッドロック（Linux では `pthread_rwlock_wrlock` エラー時に終了コード `101`）になります。

### try_write
[コード例を見る](../../examples/System.Threading/RwLock.md#try_write)

```rust
pub fn try_write(&self) -> Option<RwLockWriteGuard<'_, T>>
```

排他書き込みロックを待機せずに即座に取得します。他の読み取りロックまたは書き込みロックが存在する場合はブロックせず `None` を返します。

* **引数：** なし
* **戻り値：** 取得できた場合は `Some(RwLockWriteGuard<'_, T>)`、競合時は `None`

### get_mut
[コード例を見る](../../examples/System.Threading/RwLock.md#get_mut)

```rust
pub fn get_mut(&mut self) -> &mut T
```

`&mut self`（Rust コンパイラが保証する排他借用）の下で、OS ロック取得のオーバーヘッドなしに内部データへの可変参照 `&mut T` を取得します。

* **引数：** なし
* **戻り値：** 保護されているデータへの可変参照 `&mut T`

### into_inner
[コード例を見る](../../examples/System.Threading/RwLock.md#into_inner)

```rust
pub fn into_inner(self) -> T
```

`RwLock<T>` 自体の所有権を消費・破棄し、内部に保持されていた値 `T` の所有権を取り出して返します。

* **引数：** なし
* **戻り値：** 内部に保持されていた値 `T`
