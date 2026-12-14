[仕様トップ](../../index.md) > [System.Threading.Channels](../index.md) > ChannelSender ｜ [この型のコード例一覧へ](../../../examples/System.Threading.Channels/types/ChannelSender.md)

# ChannelSender (`ChannelSender<T>`)

MPMC 非同期チャネルの送信側エンドポイントを表す型です。[`Channel::create_unbounded`](../Channel.md#create_unbounded)、[`Channel::create_bounded`](../Channel.md#create_bounded)、[`Channel::create_bounded_with_options`](../Channel.md#create_bounded_with_options) の返り値として生成され、`Clone` によって複数の生産者タスクやスレッドへ安全に複製して共有できます。

* **名前空間：** `dotrs::System::Threading::Channels`（`dotrs::System::Threading::ChannelSender` でも再公開）
* **対応する .NET 11 型：** `System.Threading.Channels.ChannelWriter<T>`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **送信失敗時に未送信の値 `T` の所有権を返却：** .NET の `TryWrite` は `bool`、`WriteAsync` は `ValueTask` を返し失敗時（またはキャンセル時）に値を失いますが、`dotrs` では `Result<(), ChannelSendError<T>>` を返し、[`ChannelSendError<T>`](./ChannelErrors.md) の `Full(T)`・`Closed(T)`・`Canceled(T)` 経由で未送信の値を呼び出し元へ返却します。
> * **全送信者ドロップによる自動クローズ：** .NET では明示的に `Complete()` / `TryComplete()` を呼ぶ必要がありますが、`dotrs` では最後の `ChannelSender<T>` がドロップされた時点で自動的にチャネルがクローズされ、待機中の受信タスクを起床します（明示的な [`close`](#close) も併用可能）。
> * **全受信者ドロップ時の即時クローズと解放：** すべての [`ChannelReceiver<T>`](./ChannelReceiver.md) がドロップされると即座にクローズ扱いとなり、以降の送信は [`ChannelSendError::Closed`](./ChannelErrors.md) を返します。
> * **ロック外での安全ドロップ：** 破棄される要素 `T` や起床する `Waker` はチャネル内部の `Mutex` ロックを解放してから処理されるため、`T` の `Drop` 実装内から同じチャネルの `len()` や `is_closed()` を呼んでもデッドロックしません。
> * **待機中止時の起床リレー：** `send_async` / `send_with_token_async` が待機中や起床直後にドロップされても、空きがある場合は次の待機送信タスクへ起床通知をリレーします。

## 型定義・トレイト実装

```rust
pub struct ChannelSender<T> { /* 内部フィールド非公開 */ }
```

* **トレイト実装：**
  * `impl<T> Clone for ChannelSender<T>` — 内部の送信者参照カウントを 1 増やして複製します（`saturating_add(1)`）。
  * `impl<T> core::fmt::Debug for ChannelSender<T>` — `ChannelSender { len, capacity, closed }` の形式で現在の状態を表示します。
  * `impl<T> Drop for ChannelSender<T>` — 送信者参照カウントを 1 減らし、`0` になった時点で未クローズであればチャネルをクローズして待機中の全タスクを起床します。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `try_send` | `ChannelWriter<T>.TryWrite(T)` | `Result<(), ChannelSendError<T>>` | 待機せずに即時送信を試みます | [例](../../../examples/System.Threading.Channels/types/ChannelSender.md#try_send) |
| `send_async` | `ChannelWriter<T>.WriteAsync(T)` | `SendFuture<'_, T>` | 空きができるまで非同期で待機して送信します | [例](../../../examples/System.Threading.Channels/types/ChannelSender.md#send_async) |
| `send_with_token_async` | `ChannelWriter<T>.WriteAsync(T, CancellationToken)` | `CancellableSendFuture<'_, T>` | キャンセル監視付きで非同期送信します | [例](../../../examples/System.Threading.Channels/types/ChannelSender.md#send_with_token_async) |
| `close` | `ChannelWriter<T>.TryComplete()` | `bool` | チャネルを明示的にクローズします | [例](../../../examples/System.Threading.Channels/types/ChannelSender.md#close) |
| `is_closed` | `ChannelReader<T>.Completion.IsCompleted` 相当 | `bool` | チャネルが既に閉じられているかを返します | [例](../../../examples/System.Threading.Channels/types/ChannelSender.md#is_closed) |
| `len` | `ChannelReader<T>.Count` 相当 | `usize` | バッファ内の待機要素数を返します | [例](../../../examples/System.Threading.Channels/types/ChannelSender.md#len) |
| `is_empty` | 独自拡張 | `bool` | バッファが空であるかを返します | [例](../../../examples/System.Threading.Channels/types/ChannelSender.md#is_empty) |
| `capacity` | 独自拡張 | `Option<usize>` | 有界容量（無界時は `None`）を返します | [例](../../../examples/System.Threading.Channels/types/ChannelSender.md#capacity) |

## メソッド詳細

### try_send
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelSender.md#try_send)

```rust
pub fn try_send(&self, item: T) -> Result<(), ChannelSendError<T>>
```

待機せずにチャネルへ要素 `item` を即時送信します。

無界チャネルおよび空きがある有界チャネルでは末尾へ要素を追加して待機中の受信タスクを 1 つ起床します。満杯の有界チャネルでは [`BoundedChannelFullMode`](./BoundedChannelOptions.md) に従って動作し、`Wait` 時は `Err(ChannelSendError::Full(item))`、`DropOldest` / `DropNewest` / `DropWrite` 時は各破棄ルールを適用して `Ok(())` を返します。

* **引数：**
  * `item: T` — 送信する要素
* **戻り値：** 送信成功（または `DropWrite` による正常破棄）時は `Ok(())`、失敗時は未送信要素を保持した `Err(ChannelSendError<T>)`
* **エラー条件：**
  * [`ChannelSendError::Closed(item)`](./ChannelErrors.md) — チャネルが既に閉じられている場合
  * [`ChannelSendError::Full(item)`](./ChannelErrors.md) — `BoundedChannelFullMode::Wait` の有界チャネルが満杯の場合

### send_async
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelSender.md#send_async)

```rust
pub fn send_async(&self, item: T) -> SendFuture<'_, T>
```

要素 `item` をチャネルへ非同期で送信する [`SendFuture<'_, T>`](./ChannelErrors.md) を返します。

チャネルに空きがある場合、無界チャネルの場合、または `DropOldest` / `DropNewest` / `DropWrite` モードの場合は最初の `poll` で即座に完了します。`Wait` モードの有界チャネルが満杯の場合は、受信によって空きができるかチャネルが閉じられるまで非同期で待機します。

* **引数：**
  * `item: T` — 送信する要素
* **戻り値：** `.await` 時に `Result<(), ChannelSendError<T>>` を出力する [`SendFuture<'_, T>`](./ChannelErrors.md)
* **エラー条件：**
  * [`ChannelSendError::Closed(item)`](./ChannelErrors.md) — 送信開始時または待機中にチャネルが閉じられた場合

### send_with_token_async
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelSender.md#send_with_token_async)

```rust
pub fn send_with_token_async<'a>(
    &'a self,
    item: T,
    token: &'a CancellationToken,
) -> CancellableSendFuture<'a, T>
```

[`CancellationToken`](../../System.Threading/types/CancellationToken.md) によるキャンセル監視付きで要素 `item` を非同期送信する [`CancellableSendFuture<'a, T>`](./ChannelErrors.md) を返します。

送信待機中にトークンがキャンセルされると即座に待機を解除し、送信できなかった要素の所有権を `Err(ChannelSendError::Canceled(item))` として返却します。

* **引数：**
  * `item: T` — 送信する要素
  * `token: &'a CancellationToken` — キャンセル状態を監視するトークンへの参照
* **戻り値：** `.await` 時に `Result<(), ChannelSendError<T>>` を出力する [`CancellableSendFuture<'a, T>`](./ChannelErrors.md)
* **エラー条件：**
  * [`ChannelSendError::Canceled(item)`](./ChannelErrors.md) — `poll` 開始時点で既にトークンがキャンセル済み、または待機中にキャンセルされた場合
  * [`ChannelSendError::Closed(item)`](./ChannelErrors.md) — 送信開始時または待機中にチャネルが閉じられた場合
* **境界挙動：** `poll` 開始時点で既に `token` がキャンセル済みの場合、バッファに空きがあっても送信を行わず `Err(ChannelSendError::Canceled(item))` を返します

### close
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelSender.md#close)

```rust
pub fn close(&self) -> bool
```

チャネルを明示的にクローズし、送信待ちおよび受信待ちのすべてのタスクを起床します。

クローズ後も、バッファ内に残っている要素は受信側 [`ChannelReceiver<T>`](./ChannelReceiver.md) から引き続き取り出すことができます。クローズ後の新規送信はすべて `ChannelSendError::Closed` になります。

* **引数：** なし
* **戻り値：** この呼び出しによって初めてクローズされた場合は `true`、既に閉じられていた場合は `false`

### is_closed
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelSender.md#is_closed)

```rust
pub fn is_closed(&self) -> bool
```

チャネルが既にクローズされているかを返します。明示的な `close()` に加え、全送信者または全受信者のドロップによる自動クローズも反映されます。

* **引数：** なし
* **戻り値：** チャネルが閉じられていれば `true`、開いていれば `false`

### len
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelSender.md#len)

```rust
pub fn len(&self) -> usize
```

現在チャネルの内部バッファ内に待機している未受信要素の数を返します。

* **引数：** なし
* **戻り値：** バッファ内の現在要素数

### is_empty
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelSender.md#is_empty)

```rust
pub fn is_empty(&self) -> bool
```

現在チャネルの内部バッファが空であるかを返します。

* **引数：** なし
* **戻り値：** バッファが空であれば `true`、1 要素以上残っていれば `false`

### capacity
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelSender.md#capacity)

```rust
pub fn capacity(&self) -> Option<usize>
```

有界チャネルに設定された最大容量を返します。無界チャネルの場合は `None` を返します。

* **引数：** なし
* **戻り値：** 有界チャネルの場合は `Some(cap)`（最小 `1`）、無界チャネルの場合は `None`
