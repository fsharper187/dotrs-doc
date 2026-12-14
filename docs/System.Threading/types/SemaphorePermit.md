[仕様トップ](../../index.md) > [System.Threading](../index.md) > SemaphorePermit ｜ [この型のコード例一覧へ](../../../examples/System.Threading/types/SemaphorePermit.md)

# SemaphorePermit (`SemaphorePermit`, `OwnedSemaphorePermit`, `AcquireFuture`, `CancellableAcquireFuture`, `OwnedAcquireFuture`, `CancellableOwnedAcquireFuture`)

[`AsyncSemaphore`](../AsyncSemaphore.md) から取得する借用／所有権パーミット型（[`SemaphorePermit<'a>`](#semaphorepermit_forget)・[`OwnedSemaphorePermit`](#ownedsemaphorepermit_forget)）および、取得待機用の 4 種類の `Future` 型（[`AcquireFuture<'a>`](#acquirefuture_poll)・[`CancellableAcquireFuture<'a>`](#cancellableacquirefuture_poll)・[`OwnedAcquireFuture`](#ownedacquirefuture_poll)・[`CancellableOwnedAcquireFuture`](#cancellableownedacquirefuture_poll)）をまとめたリファレンスです。

* **名前空間：** `dotrs::System::Threading::{SemaphorePermit, OwnedSemaphorePermit, AcquireFuture, CancellableAcquireFuture, OwnedAcquireFuture, CancellableOwnedAcquireFuture}`
* **対応する .NET 11 型：** なし（`SemaphoreSlim.WaitAsync` と `Release` の対を RAII ガードと `Future` 型群に構造化した Rust 設計）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **RAII による自動返却と `forget()`：** パーミット型がドロップされると自動的に 1 パーミットが [`AsyncSemaphore`](../AsyncSemaphore.md) へ返却され、待機中タスクがあれば先頭から 1 つ起床させます。返却せずに消費し切りたい場合は [`SemaphorePermit::forget`](#semaphorepermit_forget) または [`OwnedSemaphorePermit::forget`](#ownedsemaphorepermit_forget) を呼び出します（`OwnedSemaphorePermit::forget` でも内部の `Arc<AsyncSemaphore>` 自体は通常通り解放されるためメモリリークしません）。
> * **待機中止時のパーミット損失防止：** 4 つの待機 `Future` 型すべてが `Drop` を実装しており、破棄時にキューから待機ノードを取り除きます。もしドロップ直前の競合で既にパーミットが付与（`granted`）されていた場合は、自動的に次の待機タスクまたは空きパーミットへ 1 パーミットを返却します。

---

## 収録型一覧

| 型 | 種別 | 生成元メソッド | 出力 / 用途 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| [`SemaphorePermit<'a>`](#semaphorepermit_forget) | RAII パーミット | [`AsyncSemaphore::try_acquire`](../AsyncSemaphore.md#try_acquire) / [`acquire_async`](../AsyncSemaphore.md#acquire_async) | 借用パーミット（`forget` / `Drop`） | [例](../../../examples/System.Threading/types/SemaphorePermit.md#semaphorepermit_forget) |
| [`OwnedSemaphorePermit`](#ownedsemaphorepermit_forget) | 所有権 RAII パーミット | [`AsyncSemaphore::try_acquire_owned`](../AsyncSemaphore.md#try_acquire_owned) / [`acquire_owned_async`](../AsyncSemaphore.md#acquire_owned_async) | `Arc` 所有権付きパーミット（`forget` / `Drop`） | [例](../../../examples/System.Threading/types/SemaphorePermit.md#ownedsemaphorepermit_forget) |
| [`AcquireFuture<'a>`](#acquirefuture_poll) | `Future` 構造体 | [`AsyncSemaphore::acquire_async`](../AsyncSemaphore.md#acquire_async) | `Output = SemaphorePermit<'a>` | [例](../../../examples/System.Threading/types/SemaphorePermit.md#acquirefuture_poll) |
| [`CancellableAcquireFuture<'a>`](#cancellableacquirefuture_poll) | `Future` 構造体 | [`AsyncSemaphore::acquire_with_token_async`](../AsyncSemaphore.md#acquire_with_token_async) | `Output = Result<SemaphorePermit<'a>, OperationCanceledError>` | [例](../../../examples/System.Threading/types/SemaphorePermit.md#cancellableacquirefuture_poll) |
| [`OwnedAcquireFuture`](#ownedacquirefuture_poll) | `Future` 構造体 | [`AsyncSemaphore::acquire_owned_async`](../AsyncSemaphore.md#acquire_owned_async) | `Output = OwnedSemaphorePermit` | [例](../../../examples/System.Threading/types/SemaphorePermit.md#ownedacquirefuture_poll) |
| [`CancellableOwnedAcquireFuture`](#cancellableownedacquirefuture_poll) | `Future` 構造体 | [`AsyncSemaphore::acquire_owned_with_token_async`](../AsyncSemaphore.md#acquire_owned_with_token_async) | `Output = Result<OwnedSemaphorePermit, OperationCanceledError>` | [例](../../../examples/System.Threading/types/SemaphorePermit.md#cancellableownedacquirefuture_poll) |

---

## 型・メソッド詳細

### semaphorepermit_forget
[コード例を見る](../../../examples/System.Threading/types/SemaphorePermit.md#semaphorepermit_forget)

```rust
pub struct SemaphorePermit<'a> { /* 内部フィールド非公開 */ }

impl SemaphorePermit<'_> {
    pub fn forget(mut self)
}
```

[`AsyncSemaphore`](../AsyncSemaphore.md) への借用参照を保持する RAII パーミットです。通常はスコープ終了（`Drop`）時に 1 パーミットを自動返却しますが、`forget(self)` を呼び出すと自動返却を無効化してパーミットを消費したままにします。

* **引数：** `self`（所有権消費）
* **戻り値：** なし
* **実装トレイト：** `Drop`（`active` 時に 1 パーミット返却）、`core::fmt::Debug`（`SemaphorePermit { active: ... }`）、`Send` / `Sync`（自動導出）

### ownedsemaphorepermit_forget
[コード例を見る](../../../examples/System.Threading/types/SemaphorePermit.md#ownedsemaphorepermit_forget)

```rust
pub struct OwnedSemaphorePermit { /* 内部フィールド非公開 */ }

impl OwnedSemaphorePermit {
    pub fn forget(mut self)
}
```

`Arc<AsyncSemaphore>` の所有権を保持するため `'static` なタスクやスレッドへ持ち込める RAII パーミットです。通常は `Drop` 時に 1 パーミットを返却しますが、`forget(self)` を呼び出すとパーミットを消費したままにし、保持していた `Arc<AsyncSemaphore>` の参照カウントのみを通常通り解放します。

* **引数：** `self`（所有権消費）
* **戻り値：** なし
* **実装トレイト：** `Drop`（`active` 時に 1 パーミット返却）、`core::fmt::Debug`（`OwnedSemaphorePermit { active: ... }`）、`Send` / `Sync`（自動導出）

### acquirefuture_poll
[コード例を見る](../../../examples/System.Threading/types/SemaphorePermit.md#acquirefuture_poll)

```rust
pub struct AcquireFuture<'a> { /* 内部フィールド非公開 */ }

impl Unpin for AcquireFuture<'_> {}
impl Drop for AcquireFuture<'_> { /* 待機ノードを安全に中止・回収 */ }

impl<'a> Future for AcquireFuture<'a> {
    type Output = SemaphorePermit<'a>;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

[`AsyncSemaphore::acquire_async`](../AsyncSemaphore.md#acquire_async) が返す借用パーミット待機用 `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：** パーミット獲得時は `Poll::Ready(SemaphorePermit<'a>)`、不足時は FIFO キューへ登録して `Poll::Pending`
* **実装トレイト：** `Future<Output = SemaphorePermit<'a>>`、`Unpin`、`Drop`

### cancellableacquirefuture_poll
[コード例を見る](../../../examples/System.Threading/types/SemaphorePermit.md#cancellableacquirefuture_poll)

```rust
pub struct CancellableAcquireFuture<'a> { /* 内部フィールド非公開 */ }

impl Unpin for CancellableAcquireFuture<'_> {}
impl Drop for CancellableAcquireFuture<'_> { /* 待機ノードを安全に中止・回収 */ }

impl<'a> Future for CancellableAcquireFuture<'a> {
    type Output = Result<SemaphorePermit<'a>, OperationCanceledError>;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

[`AsyncSemaphore::acquire_with_token_async`](../AsyncSemaphore.md#acquire_with_token_async) が返すキャンセル対応の借用パーミット待機用 `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：** 獲得時は `Poll::Ready(Ok(SemaphorePermit<'a>))`、キャンセル時は [`Poll::Ready(Err(OperationCanceledError))`](./OperationCanceledError.md#operationcancelederror_usage)、待機時は `Poll::Pending`
* **境界挙動：** ポーリング前後でトークンのキャンセル状態を確認し、キャンセル検出時は待機ノードを中止（既付与時は返却）して即時復帰します。
* **実装トレイト：** `Future<Output = Result<SemaphorePermit<'a>, OperationCanceledError>>`、`Unpin`、`Drop`

### ownedacquirefuture_poll
[コード例を見る](../../../examples/System.Threading/types/SemaphorePermit.md#ownedacquirefuture_poll)

```rust
pub struct OwnedAcquireFuture { /* 内部フィールド非公開 */ }

impl Unpin for OwnedAcquireFuture {}
impl Drop for OwnedAcquireFuture { /* 待機ノードを安全に中止・回収 */ }

impl Future for OwnedAcquireFuture {
    type Output = OwnedSemaphorePermit;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

[`AsyncSemaphore::acquire_owned_async`](../AsyncSemaphore.md#acquire_owned_async) が返す `Arc` 所有権付きパーミット待機用 `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：** パーミット獲得時は `Poll::Ready(OwnedSemaphorePermit)`、不足時は `Poll::Pending`
* **実装トレイト：** `Future<Output = OwnedSemaphorePermit>`、`Unpin`、`Drop`

### cancellableownedacquirefuture_poll
[コード例を見る](../../../examples/System.Threading/types/SemaphorePermit.md#cancellableownedacquirefuture_poll)

```rust
pub struct CancellableOwnedAcquireFuture { /* 内部フィールド非公開 */ }

impl Unpin for CancellableOwnedAcquireFuture {}
impl Drop for CancellableOwnedAcquireFuture { /* 待機ノードを安全に中止・回収 */ }

impl Future for CancellableOwnedAcquireFuture {
    type Output = Result<OwnedSemaphorePermit, OperationCanceledError>;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

[`AsyncSemaphore::acquire_owned_with_token_async`](../AsyncSemaphore.md#acquire_owned_with_token_async) が返すキャンセル対応・所有権付きパーミット待機用 `Future` です。

* **引数：** `self: Pin<&mut Self>`, `cx: &mut Context<'_>`
* **戻り値：** 獲得時は `Poll::Ready(Ok(OwnedSemaphorePermit))`、キャンセル時は [`Poll::Ready(Err(OperationCanceledError))`](./OperationCanceledError.md#operationcancelederror_usage)、待機時は `Poll::Pending`
* **境界挙動：** キャンセル発生時や完了前ドロップ時は `abort_waiter` により待機ノード（および既付与パーミット）が確実に解放・回収されます。
* **実装トレイト：** `Future<Output = Result<OwnedSemaphorePermit, OperationCanceledError>>`、`Unpin`、`Drop`
