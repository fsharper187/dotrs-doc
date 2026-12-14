[仕様トップ](../../index.md) > [System.Threading.Channels](../index.md) > ChannelErrors ｜ [この型のコード例一覧へ](../../../examples/System.Threading.Channels/types/ChannelErrors.md)

# ChannelErrors (`ChannelSendError<T>`, `ChannelRecvError`, 送受信 `Future` 群)

`dotrs::System::Threading::Channels` の送受信失敗を表すエラー型 [`ChannelSendError<T>`](#channelsenderrort) / [`ChannelRecvError`](#channelrecverror) と、[`ChannelSender<T>`](./ChannelSender.md) / [`ChannelReceiver<T>`](./ChannelReceiver.md) の非同期操作が返す 4 種の `Future` 型（[`SendFuture<'a, T>`](#sendfuturea-t)、[`CancellableSendFuture<'a, T>`](#cancellablesendfuturea-t)、[`RecvFuture<'a, T>`](#recvfuturea-t)、[`CancellableRecvFuture<'a, T>`](#cancellablerecvfuturea-t)）をまとめた型グループです。

* **名前空間：** `dotrs::System::Threading::Channels`（`dotrs::System::Threading::*` でも再公開）
* **対応する .NET 11 型：** `System.Threading.Channels.ChannelClosedException`（および `ValueTask` / `OperationCanceledException` 相当）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外を廃止し所有権返却付きのエラー列挙型を採用：** .NET ではクローズ済みチャネルへの書き込みやキャンセル時に `ChannelClosedException` / `OperationCanceledException` がスローされ書き込もうとした値は戻り値として回収できませんが、`dotrs` の [`ChannelSendError<T>`](#channelsenderrort) は `Full(T)`・`Closed(T)`・`Canceled(T)` のいずれの場合でも未送信の要素 `T` の所有権を保持して返却します。
> * **`Display` 実装に `T: Display` 境界を要求しない設計：** `ChannelSendError<T>` は `T` を表示せず固定の日本語メッセージを返すため、`T` が `Display` を実装していない構造体であってもエラー整形が可能です。
> * **`Unpin` + 安全な `Drop` リレーを持つ専用 `Future` 群：** `SendFuture<'a, T>`・`CancellableSendFuture<'a, T>`・`RecvFuture<'a, T>`・`CancellableRecvFuture<'a, T>` はすべて `Unpin` を実装し、`Task::when_any` や途中破棄時に `Drop` が待機スロットを確実に解除して次の待機タスクへ起床リレーを行います。

---

## 型定義・バリアント一覧

### `ChannelSendError<T>`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum ChannelSendError<T> {
    Full(T),
    Closed(T),
    Canceled(T),
}
```

チャネルへの送信失敗を表す列挙型です。失敗理由にかかわらず、送信できなかった値 `T` をバリアント内に保持します。

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：**
  * `impl<T> core::fmt::Display for ChannelSendError<T>`（`T` へのトレイト境界なし）
    * `Full(_)` → `"チャネルが満杯のため送信できません"`
    * `Closed(_)` → `"チャネルは既に閉じられています"`
    * `Canceled(_)` → `"チャネルへの送信がキャンセルされました"`
  * `impl<T: core::fmt::Debug> core::error::Error for ChannelSendError<T>`

#### ChannelSendError バリアント一覧

| バリアント | ペイロード | 意味 / 発生条件 |
| :--- | :--- | :--- |
| `Full` | `T` | `BoundedChannelFullMode::Wait` の有界チャネルが満杯のため `try_send` で即時送信できなかった |
| `Closed` | `T` | チャネルが既に閉じられているか、待機中に閉じられたため送信できなかった |
| `Canceled` | `T` | `send_with_token_async` で指定された [`CancellationToken`](../../System.Threading/types/CancellationToken.md) により送信が中断された |

---

### `ChannelRecvError`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum ChannelRecvError {
    Empty,
    Closed,
    Canceled,
}
```

チャネルからの受信失敗を表す列挙型です。

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：**
  * `impl core::fmt::Display for ChannelRecvError`
    * `Empty` → `"チャネルに受信可能な要素がありません"`
    * `Closed` → `"チャネルは既に閉じられています"`
    * `Canceled` → `"チャネルからの受信がキャンセルされました"`
  * `impl core::error::Error for ChannelRecvError`

#### ChannelRecvError バリアント一覧

| バリアント | ペイロード | 意味 / 発生条件 |
| :--- | :--- | :--- |
| `Empty` | なし | `try_recv` 呼び出し時にチャネルは開いているがバッファが空であった（非同期版では返らない） |
| `Closed` | なし | チャネルが閉じられており、かつバッファ内の残存要素もすべて読み切られた |
| `Canceled` | なし | `recv_with_token_async` で指定された [`CancellationToken`](../../System.Threading/types/CancellationToken.md) により受信が中断された |

---

### `SendFuture<'a, T>`

```rust
pub struct SendFuture<'a, T>(/* 内部フィールド非公開 */);
```

[`ChannelSender::send_async`](./ChannelSender.md#send_async) が返す非同期送信待機 `Future` です。

* **トレイト実装：**
  * `impl<T> Unpin for SendFuture<'_, T>`
  * `impl<T> core::future::Future for SendFuture<'_, T>`（`type Output = Result<(), ChannelSendError<T>>`）
  * `Drop` — 完了前に破棄された場合、待機キューから自身を除去し、既に起床リレーを受けていた場合は次の待機送信タスクへ起床をリレーします。

---

### `CancellableSendFuture<'a, T>`

```rust
pub struct CancellableSendFuture<'a, T>(/* 内部フィールド非公開 */);
```

[`ChannelSender::send_with_token_async`](./ChannelSender.md#send_with_token_async) が返すキャンセル対応非同期送信待機 `Future` です。

* **トレイト実装：**
  * `impl<T> Unpin for CancellableSendFuture<'_, T>`
  * `impl<T> core::future::Future for CancellableSendFuture<'_, T>`（`type Output = Result<(), ChannelSendError<T>>`）
  * `Drop` — 完了前に破棄された場合、待機キューから自身を除去し、必要に応じて次の待機送信タスクへ起床をリレーします。

---

### `RecvFuture<'a, T>`

```rust
pub struct RecvFuture<'a, T>(/* 内部フィールド非公開 */);
```

[`ChannelReceiver::recv_async`](./ChannelReceiver.md#recv_async) が返す非同期受信待機 `Future` です。

* **トレイト実装：**
  * `impl<T> Unpin for RecvFuture<'_, T>`
  * `impl<T> core::future::Future for RecvFuture<'_, T>`（`type Output = Result<T, ChannelRecvError>`）
  * `Drop` — 完了前に破棄された場合、待機キューから自身を除去し、既に起床リレーを受けていた場合は次の待機受信タスクへ起床をリレーします。

---

### `CancellableRecvFuture<'a, T>`

```rust
pub struct CancellableRecvFuture<'a, T>(/* 内部フィールド非公開 */);
```

[`ChannelReceiver::recv_with_token_async`](./ChannelReceiver.md#recv_with_token_async) が返すキャンセル対応非同期受信待機 `Future` です。

* **トレイト実装：**
  * `impl<T> Unpin for CancellableRecvFuture<'_, T>`
  * `impl<T> core::future::Future for CancellableRecvFuture<'_, T>`（`type Output = Result<T, ChannelRecvError>`）
  * `Drop` — 完了前に破棄された場合、待機キューから自身を除去し、必要に応じて次の待機受信タスクへ起床をリレーします。

---

## メソッド一覧

### `ChannelSendError<T>` のメソッド

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `into_inner` | 独自拡張 | `T` | エラーを消費して未送信の要素 `T` を取り出します | [例](../../../examples/System.Threading.Channels/types/ChannelErrors.md#channel_send_error_into_inner) |
| `as_ref` | 独自拡張 | `&T` | 未送信の要素への不変参照を返します（`const fn`） | [例](../../../examples/System.Threading.Channels/types/ChannelErrors.md#channel_send_error_as_ref) |
| `is_full` | 独自拡張 | `bool` | 満杯エラー（`Full`）であるかを判定します（`const fn`） | [例](../../../examples/System.Threading.Channels/types/ChannelErrors.md#channel_send_error_is_full) |
| `is_closed` | 独自拡張 | `bool` | クローズ済みエラー（`Closed`）であるかを判定します（`const fn`） | [例](../../../examples/System.Threading.Channels/types/ChannelErrors.md#channel_send_error_is_closed) |
| `is_canceled` | 独自拡張 | `bool` | キャンセルエラー（`Canceled`）であるかを判定します（`const fn`） | [例](../../../examples/System.Threading.Channels/types/ChannelErrors.md#channel_send_error_is_canceled) |

### `ChannelRecvError` のメソッド

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `is_empty` | 独自拡張 | `bool` | 空エラー（`Empty`）であるかを判定します（`const fn`） | [例](../../../examples/System.Threading.Channels/types/ChannelErrors.md#channel_recv_error_is_empty) |
| `is_closed` | 独自拡張 | `bool` | クローズ済みエラー（`Closed`）であるかを判定します（`const fn`） | [例](../../../examples/System.Threading.Channels/types/ChannelErrors.md#channel_recv_error_is_closed) |
| `is_canceled` | 独自拡張 | `bool` | キャンセルエラー（`Canceled`）であるかを判定します（`const fn`） | [例](../../../examples/System.Threading.Channels/types/ChannelErrors.md#channel_recv_error_is_canceled) |

---

## メソッド詳細

### channel_send_error_into_inner
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelErrors.md#channel_send_error_into_inner)

```rust
// ChannelSendError<T>
pub fn into_inner(self) -> T
```

`ChannelSendError<T>` を消費し、バリアント種別（`Full` / `Closed` / `Canceled`）を問わず保持していた未送信要素 `T` の所有権を取り出して返します。

* **引数：** なし
* **戻り値：** 送信できなかった元の要素 `T`

### channel_send_error_as_ref
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelErrors.md#channel_send_error_as_ref)

```rust
// ChannelSendError<T>
pub const fn as_ref(&self) -> &T
```

エラーを消費せずに、保持している未送信要素への不変参照を返します。`const` コンテキストでも呼び出せます。

* **引数：** なし
* **戻り値：** 未送信要素への参照 `&T`

### channel_send_error_is_full
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelErrors.md#channel_send_error_is_full)

```rust
// ChannelSendError<T>
pub const fn is_full(&self) -> bool
```

エラーが `ChannelSendError::Full(_)` であるかを返します。

* **引数：** なし
* **戻り値：** `Full` であれば `true`、それ以外は `false`

### channel_send_error_is_closed
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelErrors.md#channel_send_error_is_closed)

```rust
// ChannelSendError<T>
pub const fn is_closed(&self) -> bool
```

エラーが `ChannelSendError::Closed(_)` であるかを返します。

* **引数：** なし
* **戻り値：** `Closed` であれば `true`、それ以外は `false`

### channel_send_error_is_canceled
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelErrors.md#channel_send_error_is_canceled)

```rust
// ChannelSendError<T>
pub const fn is_canceled(&self) -> bool
```

エラーが `ChannelSendError::Canceled(_)` であるかを返します。

* **引数：** なし
* **戻り値：** `Canceled` であれば `true`、それ以外は `false`

### channel_recv_error_is_empty
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelErrors.md#channel_recv_error_is_empty)

```rust
// ChannelRecvError
pub const fn is_empty(&self) -> bool
```

エラーが `ChannelRecvError::Empty` であるかを返します。

* **引数：** なし
* **戻り値：** `Empty` であれば `true`、それ以外は `false`

### channel_recv_error_is_closed
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelErrors.md#channel_recv_error_is_closed)

```rust
// ChannelRecvError
pub const fn is_closed(&self) -> bool
```

エラーが `ChannelRecvError::Closed` であるかを返します。

* **引数：** なし
* **戻り値：** `Closed` であれば `true`、それ以外は `false`

### channel_recv_error_is_canceled
[コード例を見る](../../../examples/System.Threading.Channels/types/ChannelErrors.md#channel_recv_error_is_canceled)

```rust
// ChannelRecvError
pub const fn is_canceled(&self) -> bool
```

エラーが `ChannelRecvError::Canceled` であるかを返します。

* **引数：** なし
* **戻り値：** `Canceled` であれば `true`、それ以外は `false`
