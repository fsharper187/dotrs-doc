[仕様トップ](../index.md) > [System.Threading.Channels](./index.md) > Channel ｜ [このクラスのコード例一覧へ](../../examples/System.Threading.Channels/Channel.md)

# Channel

無界（容量無制限）および有界（容量上限付き）の MPMC（Multiple-Producer Multiple-Consumer）非同期チャネルを生成するファクトリ型です。各ファクトリメソッドは送信側エンドポイント [`ChannelSender<T>`](./types/ChannelSender.md) と受信側エンドポイント [`ChannelReceiver<T>`](./types/ChannelReceiver.md) のタプルを返します。

* **名前空間：** `dotrs::System::Threading::Channels`（`dotrs::System::Threading::Channel` および `dotrs::prelude::Channel` でも再公開）
* **対応する .NET 11 型：** `System.Threading.Channels.Channel`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **送信端と受信端の型分離と `Clone` による MPMC 共有：** .NET の `Channel<T>` は `Reader` と `Writer` をプロパティとして保持する単一オブジェクトですが、`dotrs` では最初から所有権を [`ChannelSender<T>`](./types/ChannelSender.md) と [`ChannelReceiver<T>`](./types/ChannelReceiver.md) のタプルとして分離して返します。各端点は `Clone` 可能であり、複数の送信者・受信者タスクへ安全に配布できます。
> * **ドロップ連動による自動クローズ：** すべての [`ChannelSender<T>`](./types/ChannelSender.md) がドロップされるとチャネルは自動的にクローズされ（バッファ残存要素は受信側で読み切り可能）、すべての [`ChannelReceiver<T>`](./types/ChannelReceiver.md) がドロップされると即座にクローズされて未読のバッファ要素も解放されます。
> * **容量 `0` 指定時の Panic-Free クランプ：** .NET の `Channel.CreateBounded<T>(0)` は `ArgumentOutOfRangeException` を送出しますが、`dotrs` の `create_bounded(0)` および `create_bounded_with_options` はパニックもエラー返却もせず最小容量 `1` に安全にクランプします。
> * **非ジェネリック制御コアによる単相化肥大の抑制：** チャネル待機キューや参照カウント管理を型パラメータ `<T>` に依存しない内部制御コアへ集約しており、異なる要素型で `Channel` を多用してもバイナリサイズの肥大化を抑えます。
> * **単一生産者・単一消費者最適化フラグの非搭載：** .NET の `SingleReader` / `SingleWriter` オプションは設けず、すべて MPMC セーフな実装に統一しています。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create_unbounded` | `Channel.CreateUnbounded<T>()` | `(ChannelSender<T>, ChannelReceiver<T>)` | 容量制限のない無界 MPMC チャネルを生成します | [例](../../examples/System.Threading.Channels/Channel.md#create_unbounded) |
| `create_bounded` | `Channel.CreateBounded<T>(int)` | `(ChannelSender<T>, ChannelReceiver<T>)` | 指定容量（`Wait` モード）の有界 MPMC チャネルを生成します | [例](../../examples/System.Threading.Channels/Channel.md#create_bounded) |
| `create_bounded_with_options` | `Channel.CreateBounded<T>(BoundedChannelOptions)` | `(ChannelSender<T>, ChannelReceiver<T>)` | 満杯時の振る舞いポリシーを指定して有界 MPMC チャネルを生成します | [例](../../examples/System.Threading.Channels/Channel.md#create_bounded_with_options) |

## メソッド詳細

### create_unbounded
[コード例を見る](../../examples/System.Threading.Channels/Channel.md#create_unbounded)

```rust
pub fn create_unbounded<T>() -> (ChannelSender<T>, ChannelReceiver<T>)
```

容量上限を持たない無界 MPMC 非同期チャネルを生成し、送信端 [`ChannelSender<T>`](./types/ChannelSender.md) と受信端 [`ChannelReceiver<T>`](./types/ChannelReceiver.md) のペアを返します。

無界チャネルでは送信側が満杯でブロックすることはなく、チャネルが閉じられていない限り `try_send` および `send_async` は即座に完了します（[`ChannelSender::capacity`](./types/ChannelSender.md#capacity) は `None` を返します）。

* **引数：** なし
* **戻り値：** 送信端と受信端のタプル `(ChannelSender<T>, ChannelReceiver<T>)`

### create_bounded
[コード例を見る](../../examples/System.Threading.Channels/Channel.md#create_bounded)

```rust
pub fn create_bounded<T>(capacity: usize) -> (ChannelSender<T>, ChannelReceiver<T>)
```

指定した最大容量 `capacity` と既定ポリシー [`BoundedChannelFullMode::Wait`](./types/BoundedChannelOptions.md) を用いて有界 MPMC 非同期チャネルを生成します。内部的には `Channel::create_bounded_with_options(BoundedChannelOptions::new(capacity))` を呼び出します。

バッファが `capacity` に達した状態では、`try_send` は [`ChannelSendError::Full`](./types/ChannelErrors.md) を返し、`send_async` / `send_with_token_async` は空きができるかチャネルが閉じられるまで非同期で待機します。

* **引数：**
  * `capacity: usize` — チャネルが同時に保持できる最大要素数
* **戻り値：** 送信端と受信端のタプル `(ChannelSender<T>, ChannelReceiver<T>)`
* **境界挙動：** `capacity == 0` を指定した場合でもパニックせず、最小容量 `1` にクランプされます（`capacity()` は `Some(1)` を返します）

### create_bounded_with_options
[コード例を見る](../../examples/System.Threading.Channels/Channel.md#create_bounded_with_options)

```rust
pub fn create_bounded_with_options<T>(
    options: BoundedChannelOptions,
) -> (ChannelSender<T>, ChannelReceiver<T>)
```

容量と満杯時ポリシーを保持する [`BoundedChannelOptions`](./types/BoundedChannelOptions.md) を指定して有界 MPMC 非同期チャネルを生成します。

[`BoundedChannelFullMode`](./types/BoundedChannelOptions.md) に応じて満杯時の送信挙動が切り替わります。`Wait` は空き待機（`try_send` は `Full`）、`DropOldest` は先頭要素破棄、`DropNewest` は末尾要素破棄、`DropWrite` は新規要素の即時破棄を行います。

* **引数：**
  * `options: BoundedChannelOptions` — 容量と満杯時ポリシーを指定するオプション構造体
* **戻り値：** 送信端と受信端のタプル `(ChannelSender<T>, ChannelReceiver<T>)`
* **境界挙動：** 構造体リテラル等で `options.capacity` に `0` を設定して渡した場合でも、生成時に最小容量 `1` にクランプされます
