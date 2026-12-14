[仕様トップ](../../index.md) > [System.Threading](../index.md) > OperationCanceledError ｜ [この型のコード例一覧へ](../../../examples/System.Threading/types/OperationCanceledError.md)

# OperationCanceledError (`OperationCanceledError`, `CancelledFuture`)

キャンセルトークンに関連するエラー型 [`OperationCanceledError`](#operationcancelederror_usage) と、[`CancellationToken::cancelled`](./CancellationToken.md#cancelled) が返す待機用 `Future` 型 [`CancelledFuture`](#cancelledfuture_poll) をまとめた補助型ページです。

* **名前空間：** `dotrs::System::Threading::{OperationCanceledError, CancelledFuture}`
* **対応する .NET 11 型：** `System.OperationCanceledException`（`OperationCanceledError`）／待機ハンドル相当（`CancelledFuture`）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **ゼロサイズ値エラー型：** .NET の `OperationCanceledException` は例外クラスとしてスタックトレースやメッセージ文字列をヒープ確保しますが、`dotrs` の `OperationCanceledError` は 0 バイトのユニット構造体であり、`Copy`・`PartialEq`・`Eq` を備えヒープ割り当てゼロで `Result` 伝播できます。
> * **`IoError` への自動変換：** `dotrs::System::IO::IoError` は `From<OperationCanceledError>` を実装しているため、`IoResult<T>` を返す I/O 非同期処理や関数内でキャンセル対応 API（`delay_with_token` や `token.check()`）を `?` 演算子でそのまま連鎖できます（`IoErrorKind::OperationCanceled` へ変換されます）。

---

## 収録型一覧

| 型 | 種別 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| [`OperationCanceledError`](#operationcancelederror_usage) | ユニット構造体 | 操作がキャンセルされたことを表すエラー型 | [例](../../../examples/System.Threading/types/OperationCanceledError.md#operationcancelederror_usage) |
| [`CancelledFuture`](#cancelledfuture_poll) | `Future` 構造体 | `CancellationToken::cancelled()` が返すキャンセル待機 `Future` | [例](../../../examples/System.Threading/types/OperationCanceledError.md#cancelledfuture_poll) |

---

## 型・メソッド詳細

### operationcancelederror_usage
[コード例を見る](../../../examples/System.Threading/types/OperationCanceledError.md#operationcancelederror_usage)

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct OperationCanceledError;
```

非同期操作やトークン検査（[`CancellationToken::check`](./CancellationToken.md#check)、[`Task::delay_with_token`](../Task.md#delay_with_token)、[`PeriodicTimer::wait_for_next_tick_with_token_async`](../PeriodicTimer.md#wait_for_next_tick_with_token_async)、[`AsyncMutex::lock_with_token_async`](../AsyncMutex.md#lock_with_token_async)、[`AsyncSemaphore::acquire_with_token_async`](../AsyncSemaphore.md#acquire_with_token_async) 等）がキャンセルにより中断されたことを表すエラー型です。固有の公開メソッドはありません。

#### トレイト実装一覧 (`OperationCanceledError`)

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `Debug` / `Clone` / `Copy` / `PartialEq` / `Eq` | 無条件 | 値比較・軽量コピーが可能です |
| `core::fmt::Display` | 無条件 | `"操作はキャンセルされました"` を出力します |
| `core::error::Error` | 無条件 | 標準 `Error` トレイトとしてエラー連鎖に参加できます |
| `From<OperationCanceledError>`（[`IoError`](../../System.IO/types/IoError.md) 側実装） | 無条件 | `IoErrorKind::OperationCanceled` の [`IoError`](../../System.IO/types/IoError.md) へ変換します |

### cancelledfuture_poll
[コード例を見る](../../../examples/System.Threading/types/OperationCanceledError.md#cancelledfuture_poll)

```rust
pub struct CancelledFuture { /* 内部フィールド非公開 */ }
```

[`CancellationToken::cancelled`](./CancellationToken.md#cancelled) によって生成され、対象の [`CancellationToken`](./CancellationToken.md) がキャンセル状態になるまで非同期で待機する `Future` です。

```rust
impl Future for CancelledFuture {
    type Output = ();

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>
}
```

* **引数：**
  * `self: Pin<&mut Self>` — `CancelledFuture` への固定可変参照
  * `cx: &mut Context<'_>` — エグゼキュータから渡されるタスクコンテキスト（内部で `cx.waker()` を登録）
* **戻り値：** キャンセル要求済みであれば `Poll::Ready(())`、未キャンセルであれば `Waker` を重複登録防止付きで登録して `Poll::Pending`
* **境界挙動：** [`CancellationToken::none()`](./CancellationToken.md#none) から作られた `CancelledFuture` は `Waker` 登録先を持たないため常に `Poll::Pending` を返します。

#### トレイト実装一覧 (`CancelledFuture`)

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `core::future::Future` (`Output = ()`) | 無条件 | トークンのキャンセル時に `()` で完了します |
| `Send` / `Sync`（自動導出） | 無条件 | 内部に [`CancellationToken`](./CancellationToken.md) のみを保持するためスレッド間で移動・共有可能です |
