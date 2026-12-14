[仕様トップ](../../index.md) > [System.Threading](../index.md) > CancellationToken ｜ [この型のコード例一覧へ](../../../examples/System.Threading/types/CancellationToken.md)

# CancellationToken

[`CancellationTokenSource::token`](../CancellationTokenSource.md#token) から発行され、非同期処理や同期ループへ渡してキャンセル要求の有無を監視するためのトークンです。[`is_cancellation_requested`](#is_cancellation_requested) によるポーリング確認、[`check`](#check) と `?` 演算子を組み合わせた早期リターン、および [`cancelled`](#cancelled) による非同期待機を提供します。

* **名前空間：** `dotrs::System::Threading::CancellationToken`（`dotrs::prelude::CancellationToken` でも再公開）
* **対応する .NET 11 型：** `System.Threading.CancellationToken`
* **必要な Cargo Feature：** なし（常時有効）

```rust
#[derive(Clone)]
pub struct CancellationToken { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外送出ではなく `Result` 返却：** .NET の `ThrowIfCancellationRequested()` に相当する処理として、[`check`](#check) は例外を送出せず `Result<(), OperationCanceledError>` を返します。関数の戻り値型に合わせて `?` 演算子でそのまま伝播できます。
> * **`CancellationToken::none()` によるゼロアロケーション表現：** .NET の `CancellationToken.None` に相当する [`CancellationToken::none()`](#none) は内部に `Option<Arc<...>>` の `None` を保持するため、ヒープ割り当てやロックを行わずに構築・複製できます。
> * **コールバック登録 (`Register`) の代わりに `Future` 待機 (`cancelled()`)：** .NET の `Register(Action)` コールバック登録の代わりに、[`cancelled`](#cancelled) が返す [`CancelledFuture`](./OperationCanceledError.md#cancelledfuture_poll) を `Task::when_any` 等と組み合わせて非同期にキャンセルを待機できます。

---

## トレイト実装一覧

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `Clone` | 無条件 | 同じキャンセル状態を監視するトークンを軽量に複製します |
| `Default` | 無条件 | [`CancellationToken::none()`](#none)（決してキャンセルされない空トークン）を返します |
| `Send` / `Sync`（自動導出） | 無条件 | 内部状態が `Option<Arc<Mutex<CancellationState>>>` のため、スレッド間で安全に移動・共有できます |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `none` | `CancellationToken.None` | `Self` | 決してキャンセルされない空のトークンを返します | [例](../../../examples/System.Threading/types/CancellationToken.md#none) |
| `can_be_canceled` | `CanBeCanceled` | `bool` | このトークンがキャンセル状態へ遷移し得るかを返します | [例](../../../examples/System.Threading/types/CancellationToken.md#can_be_canceled) |
| `is_cancellation_requested` | `IsCancellationRequested` | `bool` | キャンセルが要求されているかを返します | [例](../../../examples/System.Threading/types/CancellationToken.md#is_cancellation_requested) |
| `check` | `ThrowIfCancellationRequested()` | [`Result<(), OperationCanceledError>`](./OperationCanceledError.md#operationcancelederror_usage) | キャンセル済みなら `Err(OperationCanceledError)` を返します | [例](../../../examples/System.Threading/types/CancellationToken.md#check) |
| `cancelled` | `WaitHandle` / `Register` 相当 | [`CancelledFuture`](./OperationCanceledError.md#cancelledfuture_poll) | キャンセルされるまで非同期で待機する `Future` を返します | [例](../../../examples/System.Threading/types/CancellationToken.md#cancelled) |

---

## メソッド詳細

### none
[コード例を見る](../../../examples/System.Threading/types/CancellationToken.md#none)

```rust
pub fn none() -> Self
```

決してキャンセルされない空の `CancellationToken` を返します。キャンセル機能を必要としない呼び出し元からトークン引数を受け取る API へ渡す際の標準値として使用します。

* **引数：** なし
* **戻り値：** 内部状態を持たない `CancellationToken`

### can_be_canceled
[コード例を見る](../../../examples/System.Threading/types/CancellationToken.md#can_be_canceled)

```rust
pub fn can_be_canceled(&self) -> bool
```

このトークンが [`CancellationTokenSource`](../CancellationTokenSource.md) に紐づいており、キャンセルされ得る状態にあるかを返します。

* **引数：** なし
* **戻り値：** [`CancellationTokenSource::token`](../CancellationTokenSource.md#token) 等から生成されたトークンであれば `true`、[`CancellationToken::none()`](#none) または `Default::default()` の場合は `false`

### is_cancellation_requested
[コード例を見る](../../../examples/System.Threading/types/CancellationToken.md#is_cancellation_requested)

```rust
pub fn is_cancellation_requested(&self) -> bool
```

紐づく [`CancellationTokenSource`](../CancellationTokenSource.md) に対してキャンセル要求が出されているかを返します。

* **引数：** なし
* **戻り値：** キャンセル済みであれば `true`、未キャンセルまたは [`CancellationToken::none()`](#none) であれば `false`

### check
[コード例を見る](../../../examples/System.Threading/types/CancellationToken.md#check)

```rust
pub fn check(&self) -> Result<(), OperationCanceledError>
```

キャンセル済みであるかを検査し、キャンセル要求が出されている場合は [`Err(OperationCanceledError)`](./OperationCanceledError.md#operationcancelederror_usage) を、未キャンセルであれば `Ok(())` を返します。

* **引数：** なし
* **戻り値：** 未キャンセル時は `Ok(())`、キャンセル済み時は `Err(OperationCanceledError)`
* **境界挙動：** [`IoError`](../../System.IO/types/IoError.md) へ `From<OperationCanceledError>` で変換できるため、`IoResult<T>` を返す関数内でも `token.check()?;` のようにそのまま利用できます。

### cancelled
[コード例を見る](../../../examples/System.Threading/types/CancellationToken.md#cancelled)

```rust
pub fn cancelled(&self) -> CancelledFuture
```

このトークンがキャンセルされるまで非同期で待機する [`CancelledFuture`](./OperationCanceledError.md#cancelledfuture_poll) を返します。

* **引数：** なし
* **戻り値：** キャンセル完了時に `()` を出力する [`CancelledFuture`](./OperationCanceledError.md#cancelledfuture_poll)
* **境界挙動：**
  * すでにキャンセル済みのトークンに対して呼び出した場合、初回ポーリングで即座に `Poll::Ready(())` を返します。
  * [`CancellationToken::none()`](#none) に対して呼び出した場合、ポーリングしても永久に `Poll::Pending` を返すため、`Task::when_any` 等のタイムアウト／競合組み合わせと併用してください。
