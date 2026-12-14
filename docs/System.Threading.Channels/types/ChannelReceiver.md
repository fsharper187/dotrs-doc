[仕様トップ](../../index.md) > [System.Threading.Channels](../index.md) > ChannelReceiver ｜ [この型のコード例一覧へ](../../../examples/System.Threading.Channels/types/ChannelReceiver.md)

# ChannelReceiver (`ChannelReceiver<T>`)

MPMC 非同期チャネルの受信側エンドポイントを表す型です。[`Channel::create_unbounded`](../Channel.md#create_unbounded)、[`Channel::create_bounded`](../Channel.md#create_bounded)、[`Channel::create_bounded_with_options`](../Channel.md#create_bounded_with_options) の返り値として生成され、`Clone` によって複数の消費者タスクやスレッドへ安全に複製して共有できます。

* **名前空間：** `dotrs::System::Threading::Channels`（`dotrs::System::Threading::ChannelReceiver` でも再公開）
* **対応する .NET 11 型：** `System.Threading.Channels.ChannelReader<T>`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **戻り値による明確な状態分岐：** .NET の `TryRead(out T)` / `ReadAsync()`（要素未達かつ完了時に例外送出）に代えて、[`try_recv`](#try_recv) と [`recv_async`](#recv_async) / [`recv_with_token_async`](#recv_with_token_async) のすべてが `Result<T, ChannelRecvError>` を返します。受信側では `while let Ok(item) = rx.recv_async().await` のような簡潔なループでクローズまでの全要素を取り切れます。
> * **全受信者ドロップ時の即時クローズと残存要素破棄：** 最後の `ChannelReceiver<T>` がドロップされた時点でチャネルは即座にクローズされ、バッファに残っていた未読要素もロック解放後に即時ドロップされます。これにより、`ChannelSender` 側が生存している間のメモリ滞留を防ぎます。
> * **クローズ後も残存要素を先に読み切る保証：** `ChannelSender` 側の `close()` または全送信者ドロップによってクローズされた場合でも、バッファに要素が残っている間は `try_recv` / `recv_async` が先に `Ok(item)` を返し、バッファが空になってから [`ChannelRecvError::Closed`](./ChannelErrors.md) を返します。
> * **待機中止時の起床リレー：** `recv_async` / `recv_with_token_async` が起床通知を受け取った直後かつ再 `poll` 前にドロップされた場合でも、バッファに受信可能要素が残っていれば次の待機受信タスクへ起床通知をリレーします。

## 型定義・トレイト実装

```rust
pub struct ChannelReceiver<T> { /* 内部フィールド非公開 */ }
```

* **トレイト実装：**
  * `impl<T> Clone for ChannelReceiver<T>` — 内部の受信者参照カウントを 1 増やして複製します（`saturating_add(1)`）。
  * `impl<T> core::fmt::Debug for ChannelReceiver<T>` — `ChannelReceiver { len, capacity, closed }` の形式で現在の状態を表示します。
  * `impl<T> Drop for ChannelReceiver<T>` — 受信者参照カウントを 1 減らし、`0` になった時点で即座にチャネルをクローズし、残存バッファ要素をロック外でドロップしたうえで待機中の全タスクを起床します。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `try_recv` | `ChannelReader<T>.TryRead(out T)` | `Result<T, ChannelRecvError>` | 待機せずに即時受信を試みます | [例](../../../examples/System.Threading.Channels/types/ChannelReceiver.md#try_recv) |
| `recv_async` | `ChannelReader<T>.ReadAsync()` | `RecvFuture<'_, T>` | 要素が届くか閉じられるまで非同期で待機して受信します | [例](../../../examples/System.Threading.Channels/types/ChannelReceiver.md#recv_async) |
| `recv_with_token_async` | `ChannelReader<T>.ReadAsync(CancellationToken)` | `CancellableRecvFuture<'_, T>` | キャンセル監視付きで非同期受信します | [例](../../../examples/System.Threading.Channels/types/ChannelReceiver.md#recv_with_token_async) |
| `close` | 独自拡張 | `bool` | チャネルを明示的にクローズします | [例](../../../examples/System.Threading.Channels/types/ChannelReceiver.md#close) |
| `is_closed` | `ChannelReader<T>.Completion.IsCompleted` 相当 | `bool` | チャネルが既に閉じられているかを返します | [例](../../../examples/System.Threading.Channels/types/ChannelReceiver.md#is_closed) |
| `len` | `ChannelReader<T>.Count` 相当 | `usize` | バッファ内の待機要素数を返します | [例](../../../examples/System.Threading.Channels/types/ChannelReceiver.md#len) |
| `is_empty` | 独自拡張 | `bool` | バッファが空であるかを返します | [例](../../../examples/System.Threading.Channels/types/ChannelReceiver.md#is_empty) |
| `capacity` | 独自拡張 | `Option<usize>` | 有界容量（無界時は `None`）を返します | [例](../../../examples/System.Threading.Channels/types/ChannelReceiver.md#capacity) |

## メソッド詳細

### try_recv
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelReceiver.md#try_recv)

```rust
pub fn try_recv(&self) -> Result<T, ChannelRecvError>
```

待機せずにチャネルの先頭から要素の即時受信を試みます。

バッファから 1 要素を取り出した場合、待機中の受信タスクや送信タスク（満杯で待機中の送信側を含む）を必要に応じて起床します。

* **引数：** なし
* **戻り値：** 要素を取り出せた場合は `Ok(item)`、取り出せない場合は `Err(ChannelRecvError)`
* **エラー条件：**
  * [`ChannelRecvError::Empty`](./ChannelErrors.md) — チャネルは開いているがバッファが空の場合
  * [`ChannelRecvError::Closed`](./ChannelErrors.md) — チャネルが閉じられており、バッファも空の場合

### recv_async
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelReceiver.md#recv_async)

```rust
pub fn recv_async(&self) -> RecvFuture<'_, T>
```

チャネルから 1 要素を受信するまで非同期で待機する [`RecvFuture<'_, T>`](./ChannelErrors.md) を返します。

バッファに既に要素がある場合は待機せず即座に `Ok(item)` を返します。バッファが空でチャネルが閉じられている場合は `Err(ChannelRecvError::Closed)` を返します。

* **引数：** なし
* **戻り値：** `.await` 時に `Result<T, ChannelRecvError>` を出力する [`RecvFuture<'_, T>`](./ChannelErrors.md)
* **エラー条件：**
  * [`ChannelRecvError::Closed`](./ChannelErrors.md) — 受信時点でバッファが空かつチャネルが閉じられている場合、または待機中に閉じられた場合

### recv_with_token_async
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelReceiver.md#recv_with_token_async)

```rust
pub fn recv_with_token_async<'a>(
    &'a self,
    token: &'a CancellationToken,
) -> CancellableRecvFuture<'a, T>
```

[`CancellationToken`](../../System.Threading/types/CancellationToken.md) によるキャンセル監視付きで要素を非同期受信する [`CancellableRecvFuture<'a, T>`](./ChannelErrors.md) を返します。

* **引数：**
  * `token: &'a CancellationToken` — キャンセル状態を監視するトークンへの参照
* **戻り値：** `.await` 時に `Result<T, ChannelRecvError>` を出力する [`CancellableRecvFuture<'a, T>`](./ChannelErrors.md)
* **エラー条件：**
  * [`ChannelRecvError::Canceled`](./ChannelErrors.md) — `poll` 開始時点で既にトークンがキャンセル済み、または待機中にキャンセルされた場合
  * [`ChannelRecvError::Closed`](./ChannelErrors.md) — バッファが空かつチャネルが閉じられている場合
* **境界挙動：** `poll` 開始時点で既に `token` がキャンセル済みの場合、バッファに要素が残っていても受信を行わず `Err(ChannelRecvError::Canceled)` を返します

### close
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelReceiver.md#close)

```rust
pub fn close(&self) -> bool
```

受信側からチャネルを明示的にクローズし、送信待ちおよび受信待ちのすべてのタスクを起床します。既にバッファに入っている要素は引き続き [`try_recv`](#try_recv) や [`recv_async`](#recv_async) で受信できます。

* **引数：** なし
* **戻り値：** この呼び出しによって初めてクローズされた場合は `true`、既に閉じられていた場合は `false`

### is_closed
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelReceiver.md#is_closed)

```rust
pub fn is_closed(&self) -> bool
```

チャネルが既にクローズされているかを返します。送信側の `close()`、全送信者のドロップ、または受信側での `close()` により `true` になります。

* **引数：** なし
* **戻り値：** チャネルが閉じられていれば `true`、開いていれば `false`

### len
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelReceiver.md#len)

```rust
pub fn len(&self) -> usize
```

現在チャネルの内部バッファ内に待機している未受信要素の数を返します。

* **引数：** なし
* **戻り値：** バッファ内の現在要素数

### is_empty
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelReceiver.md#is_empty)

```rust
pub fn is_empty(&self) -> bool
```

現在チャネルの内部バッファが空であるかを返します。

* **引数：** なし
* **戻り値：** バッファが空であれば `true`、1 要素以上残っていれば `false`

### capacity
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelReceiver.md#capacity)

```rust
pub fn capacity(&self) -> Option<usize>
```

有界チャネルに設定された最大容量を返します。無界チャネルの場合は `None` を返します。

* **引数：** なし
* **戻り値：** 有界チャネルの場合は `Some(cap)`（最小 `1`）、無界チャネルの場合は `None`
