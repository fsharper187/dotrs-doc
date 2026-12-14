[仕様トップ](../index.md) > [System.Threading](./index.md) > AsyncSemaphore ｜ [このクラスのコード例一覧へ](../../examples/System.Threading/AsyncSemaphore.md)

# AsyncSemaphore

非同期タスク間で同時実行数（パーミット数）を制限するための軽量セマフォ `AsyncSemaphore` です。初期パーミット数を指定して構築し、借用型パーミット（[`acquire_async`](#acquire_async) / [`try_acquire`](#try_acquire)）または `Arc` 所有権型パーミット（[`acquire_owned_async`](#acquire_owned_async) / [`try_acquire_owned`](#try_acquire_owned)）を取得して同時実行数を制御します。

* **名前空間：** `dotrs::System::Threading::AsyncSemaphore`（`dotrs::prelude::AsyncSemaphore` でも再公開）
* **対応する .NET 11 型：** `System.Threading.SemaphoreSlim`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **RAII パーミット型による返却漏れ防止：** .NET の `SemaphoreSlim` は `WaitAsync()` 後に `try ... finally` で `Release()` を手動呼び出ししますが、`dotrs` では取得結果が RAII ガード（[`SemaphorePermit<'_>`](./types/SemaphorePermit.md#semaphorepermit_forget) または [`OwnedSemaphorePermit`](./types/SemaphorePermit.md#ownedsemaphorepermit_forget)）として返されるため、スコープ終了（`Drop`）時に自動で 1 パーミットが返却されます。返却を抑止して消費したままにしたい場合は `permit.forget()` を使用します。
> * **FIFO 起床保証とキャンセル時のパーミット保護：** 待機中タスクは `VecDeque` による FIFO 順で起床されます。待機中に `Future` がドロップまたはキャンセルされた場合、すでにパーミットが付与（`granted`）されていたときは自動的に次タスクまたは空きパーミットへ再配分するため、パーミットが失われません。
> * **完全 `const fn` 構築と `maxCount` 制限なし：** [`AsyncSemaphore::new`](#new) は `const fn` であり `static` 変数として定義できます。`SemaphoreSlim` の `maxCount` 上限例外に相当する制限はなく、[`add_permits`](#add_permits) による加算は `usize::MAX` への飽和加算（`saturating_add`）で Panic-Free に動作します。
> * **借用版と `Arc` 所有権版の分離：** ライフタイム借用が可能な場合は [`acquire_async`](#acquire_async)、`'static` な独立タスク等へパーミットを持ち込む場合は `Arc<AsyncSemaphore>` を消費する [`acquire_owned_async`](#acquire_owned_async) を選択できます。

---

## トレイト実装一覧

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `core::fmt::Debug` | 無条件 | `AsyncSemaphore { available_permits: ... }` 形式で現在の空きパーミット数を出力します |
| `Send` / `Sync`（自動導出） | 無条件 | 内部状態が [`Mutex`](./Mutex.md) で保護されているためスレッド・非同期タスク間で安全に共有できます |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new SemaphoreSlim(initialCount)` | `Self` | 初期パーミット数を指定して `AsyncSemaphore` を生成します（`const fn`） | [例](../../examples/System.Threading/AsyncSemaphore.md#new) |
| `available_permits` | `CurrentCount` | `usize` | 現在即座に取得可能なパーミット数を返します | [例](../../examples/System.Threading/AsyncSemaphore.md#available_permits) |
| `add_permits` | `Release(int)` | `()` | 指定数のパーミットを追加し、待機中タスクを FIFO 順で起床させます | [例](../../examples/System.Threading/AsyncSemaphore.md#add_permits) |
| `try_acquire` | `Wait(0)` 相当 | [`Option<SemaphorePermit<'_>>`](./types/SemaphorePermit.md#semaphorepermit_forget) | 待機せずに借用パーミットの取得を試みます | [例](../../examples/System.Threading/AsyncSemaphore.md#try_acquire) |
| `try_acquire_owned` | `Wait(0)` 相当（所有権版） | [`Option<OwnedSemaphorePermit>`](./types/SemaphorePermit.md#ownedsemaphorepermit_forget) | 待機せずに `Arc` 所有権付きパーミットの取得を試みます | [例](../../examples/System.Threading/AsyncSemaphore.md#try_acquire_owned) |
| `acquire_async` | `WaitAsync()` | [`AcquireFuture<'_>`](./types/SemaphorePermit.md#acquirefuture_poll) | 借用パーミットを 1 つ取得するまで非同期で待機します | [例](../../examples/System.Threading/AsyncSemaphore.md#acquire_async) |
| `acquire_with_token_async` | `WaitAsync(CancellationToken)` | [`CancellableAcquireFuture<'_>`](./types/SemaphorePermit.md#cancellableacquirefuture_poll) | キャンセル監視付きで借用パーミットを取得するまで非同期で待機します | [例](../../examples/System.Threading/AsyncSemaphore.md#acquire_with_token_async) |
| `acquire_owned_async` | `WaitAsync()`（所有権版） | [`OwnedAcquireFuture`](./types/SemaphorePermit.md#ownedacquirefuture_poll) | `Arc` 所有権付きパーミットを 1 つ取得するまで非同期で待機します | [例](../../examples/System.Threading/AsyncSemaphore.md#acquire_owned_async) |
| `acquire_owned_with_token_async` | `WaitAsync(CancellationToken)`（所有権版） | [`CancellableOwnedAcquireFuture`](./types/SemaphorePermit.md#cancellableownedacquirefuture_poll) | キャンセル監視付きで所有権付きパーミットを取得するまで非同期で待機します | [例](../../examples/System.Threading/AsyncSemaphore.md#acquire_owned_with_token_async) |

---

## メソッド詳細

### new
[コード例を見る](../../examples/System.Threading/AsyncSemaphore.md#new)

```rust
pub const fn new(initial_permits: usize) -> Self
```

指定された初期パーミット数 `initial_permits` を持つ `AsyncSemaphore` を生成します。`const fn` のため `static` 変数にも配置できます。

* **引数：**
  * `initial_permits: usize` — 初期時点で取得可能なパーミット数（`0` も指定可能）
* **戻り値：** 新しい `AsyncSemaphore`

### available_permits
[コード例を見る](../../examples/System.Threading/AsyncSemaphore.md#available_permits)

```rust
pub fn available_permits(&self) -> usize
```

現在の時点で待機せずに即座に取得可能な空きパーミット数を返します。

* **引数：** なし
* **戻り値：** 空きパーミット数（`usize`）

### add_permits
[コード例を見る](../../examples/System.Threading/AsyncSemaphore.md#add_permits)

```rust
pub fn add_permits(&self, n: usize)
```

`n` 個のパーミットをセマフォに追加し、待機中のタスクがあれば先頭（FIFO 順）から最大 `n` 個起床させます。

* **引数：**
  * `n: usize` — 追加するパーミット数
* **戻り値：** なし
* **境界挙動：**
  * `n == 0` の場合は何もせず即座に戻ります。
  * 待機中のキャンセル済みノードはスキップされ、有効な待機タスクに不足する余剰分のみが `available_permits()` へ `saturating_add` で加算されます。
  * `Waker` の起動は内部ミューテックスを解放した後に行われるため、起床先が同一セマフォへ再入してもデッドロックしません。

### try_acquire
[コード例を見る](../../examples/System.Threading/AsyncSemaphore.md#try_acquire)

```rust
pub fn try_acquire(&self) -> Option<SemaphorePermit<'_>>
```

ブロックや `.await` を行わずに 1 つの借用パーミット [`SemaphorePermit<'_>`](./types/SemaphorePermit.md#semaphorepermit_forget) の取得を試みます。

* **引数：** なし
* **戻り値：** 空きパーミットが `1` 以上あった場合は消費して `Some(SemaphorePermit<'_>)`、不足時は `None`

### try_acquire_owned
[コード例を見る](../../examples/System.Threading/AsyncSemaphore.md#try_acquire_owned)

```rust
pub fn try_acquire_owned(self: &Arc<Self>) -> Option<OwnedSemaphorePermit>
```

`&Arc<AsyncSemaphore>` から待機せずに所有権付きパーミット [`OwnedSemaphorePermit`](./types/SemaphorePermit.md#ownedsemaphorepermit_forget) の取得を試みます。

* **引数：**
  * `self: &Arc<Self>` — 共有されたセマフォへの `Arc` 参照
* **戻り値：** 空きパーミットが `1` 以上あった場合は `Arc::clone(self)` を保持する `Some(OwnedSemaphorePermit)`、不足時は `None`

### acquire_async
[コード例を見る](../../examples/System.Threading/AsyncSemaphore.md#acquire_async)

```rust
pub fn acquire_async(&self) -> AcquireFuture<'_>
```

1 つの借用パーミットを取得できるまで非同期で待機する [`AcquireFuture<'_>`](./types/SemaphorePermit.md#acquirefuture_poll) を返します。

* **引数：** なし
* **戻り値：** 完了時に [`SemaphorePermit<'_>`](./types/SemaphorePermit.md#semaphorepermit_forget) を出力する `Future`
* **境界挙動：** 待機中に `Future` がドロップされた場合は待機ノードが除去（または既に付与済みだったパーミットを即座に返却）されます。

### acquire_with_token_async
[コード例を見る](../../examples/System.Threading/AsyncSemaphore.md#acquire_with_token_async)

```rust
pub fn acquire_with_token_async<'a>(
    &'a self,
    token: &'a CancellationToken,
) -> CancellableAcquireFuture<'a>
```

[`CancellationToken`](./types/CancellationToken.md) によるキャンセル監視付きで 1 つの借用パーミットを非同期待機する [`CancellableAcquireFuture<'a>`](./types/SemaphorePermit.md#cancellableacquirefuture_poll) を返します。

* **引数：**
  * `token: &'a CancellationToken` — キャンセル通知を監視するトークン
* **戻り値：** 取得成功時は `Ok(SemaphorePermit<'a>)`、キャンセル時は [`Err(OperationCanceledError)`](./types/OperationCanceledError.md) を出力する `Future`
* **境界挙動：** ポーリング時にすでにキャンセルされていた場合、または待機中にキャンセルされた場合は、待機ノードを取り消したうえで `Err(OperationCanceledError)` を返します。

### acquire_owned_async
[コード例を見る](../../examples/System.Threading/AsyncSemaphore.md#acquire_owned_async)

```rust
pub fn acquire_owned_async(self: Arc<Self>) -> OwnedAcquireFuture
```

`Arc<AsyncSemaphore>` の所有権を取り込み、ライフタイム借用に縛られない [`OwnedSemaphorePermit`](./types/SemaphorePermit.md#ownedsemaphorepermit_forget) を取得するまで非同期で待機する [`OwnedAcquireFuture`](./types/SemaphorePermit.md#ownedacquirefuture_poll) を返します。

* **引数：**
  * `self: Arc<Self>` — セマフォの所有権ハンドル
* **戻り値：** 完了時に [`OwnedSemaphorePermit`](./types/SemaphorePermit.md#ownedsemaphorepermit_forget) を出力する `Future`

### acquire_owned_with_token_async
[コード例を見る](../../examples/System.Threading/AsyncSemaphore.md#acquire_owned_with_token_async)

```rust
pub fn acquire_owned_with_token_async(
    self: Arc<Self>,
    token: &CancellationToken,
) -> CancellableOwnedAcquireFuture
```

[`CancellationToken`](./types/CancellationToken.md) によるキャンセル監視付きで所有権付きパーミットを非同期待機する [`CancellableOwnedAcquireFuture`](./types/SemaphorePermit.md#cancellableownedacquirefuture_poll) を返します。

* **引数：**
  * `self: Arc<Self>` — セマフォの所有権ハンドル
  * `token: &CancellationToken` — キャンセル通知を監視するトークン（内部へクローン保持されます）
* **戻り値：** 取得成功時は `Ok(OwnedSemaphorePermit)`、キャンセル時は [`Err(OperationCanceledError)`](./types/OperationCanceledError.md) を出力する `Future`
