[仕様トップ](../../index.md) > [System.Threading.Channels](../index.md) > BoundedChannelOptions ｜ [この型のコード例一覧へ](../../../examples/System.Threading.Channels/types/BoundedChannelOptions.md)

# BoundedChannelOptions (`BoundedChannelOptions`, `BoundedChannelFullMode`)

[`Channel::create_bounded_with_options`](../Channel.md#create_bounded_with_options) で有界チャネルを生成する際に指定する設定構造体 [`BoundedChannelOptions`](#boundedchanneloptions) と、満杯時の振る舞いを表す列挙型 [`BoundedChannelFullMode`](#boundedchannelfullmode) です。

* **名前空間：** `dotrs::System::Threading::Channels`（`dotrs::System::Threading::{BoundedChannelOptions, BoundedChannelFullMode}` でも再公開）
* **対応する .NET 11 型：** `System.Threading.Channels.BoundedChannelOptions`, `System.Threading.Channels.BoundedChannelFullMode`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`Copy` 値型かつ完全 `const fn` 構築：** .NET の `BoundedChannelOptions` は参照型クラスであり `Capacity <= 0` のときに `ArgumentOutOfRangeException` を送出しますが、`dotrs` では `Copy` 対応の軽量構造体として定義されており、`new` と `with_full_mode` の双方が `const fn` です。
> * **容量 `0` の Panic-Free クランプ：** `BoundedChannelOptions::new(0)` はパニックせず `capacity` を `1` にクランプします。構造体リテラルで `capacity: 0` を直接指定した場合も [`Channel::create_bounded_with_options`](../Channel.md#create_bounded_with_options) 側で `1` にクランプされます。
> * **非対象オプションの除外：** .NET の `SingleReader` / `SingleWriter` / `AllowSynchronousContinuations` は設けず、全チャネルで統一された MPMC 安全実装とロック外起床を採用しています。

---

## 型定義・フィールド・バリアント一覧

### `BoundedChannelOptions`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct BoundedChannelOptions {
    pub capacity: usize,
    pub full_mode: BoundedChannelFullMode,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

#### フィールド一覧

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `capacity` | `usize` | 保持可能な最大要素数（`new(0)` 指定時およびチャネル生成時は最小 `1` にクランプ） |
| `full_mode` | [`BoundedChannelFullMode`](#boundedchannelfullmode) | バッファ満杯時の送信側振る舞いポリシー（`new` の既定値は `Wait`） |

---

### `BoundedChannelFullMode`

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub enum BoundedChannelFullMode {
    #[default]
    Wait,
    DropNewest,
    DropOldest,
    DropWrite,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`

#### バリアント一覧

| バリアント | 既定 (`#[default]`) | 満杯時の `try_send` 結果 | 満杯時の `send_async` 結果 | 動作詳細 |
| :--- | :---: | :--- | :--- | :--- |
| `Wait` | はい | `Err(ChannelSendError::Full(item))` | 空きができるかクローズまで待機 | 既存の要素を破棄せずバックプレッシャを掛けます |
| `DropNewest` | いいえ | `Ok(())` | 即時完了 `Ok(())` | キュー末尾（最新）の既存要素をロック外で破棄し、新しい要素を末尾へ追加します |
| `DropOldest` | いいえ | `Ok(())` | 即時完了 `Ok(())` | キュー先頭（最古）の既存要素をロック外で破棄し、新しい要素を末尾へ追加します |
| `DropWrite` | いいえ | `Ok(())` | 即時完了 `Ok(())` | 新しく送信しようとした要素自体をロック外で即座に破棄し、成功扱いにします |

---

## メソッド一覧

`BoundedChannelOptions` が提供する公開メソッド一覧です（`BoundedChannelFullMode` に固有メソッドはありません）。

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new BoundedChannelOptions(int)` | `Self` | 指定容量と既定ポリシー `Wait` で生成します（`const fn`） | [例](../../../examples/System.Threading.Channels/types/BoundedChannelOptions.md#bounded_channel_options_new) |
| `with_full_mode` | `BoundedChannelOptions.FullMode` セッター相当 | `Self` | 満杯時の振る舞いポリシーを設定したオプションを返します（`const fn`） | [例](../../../examples/System.Threading.Channels/types/BoundedChannelOptions.md#bounded_channel_options_with_full_mode) |

## メソッド詳細

### bounded_channel_options_new
[コード例を見る](../../../examples/System.Threading.Channels/types/BoundedChannelOptions.md#bounded_channel_options_new)

```rust
// BoundedChannelOptions
pub const fn new(capacity: usize) -> Self
```

指定した容量 `capacity` と既定の満杯ポリシー `BoundedChannelFullMode::Wait` で `BoundedChannelOptions` を生成します。

* **引数：**
  * `capacity: usize` — 有界チャネルの最大保持要素数
* **戻り値：** 構築された `BoundedChannelOptions`
* **境界挙動：** `capacity == 0` を指定した場合でもパニックせず、`capacity` フィールドは `1` にクランプされます

### bounded_channel_options_with_full_mode
[コード例を見る](../../../examples/System.Threading.Channels/types/BoundedChannelOptions.md#bounded_channel_options_with_full_mode)

```rust
// BoundedChannelOptions
pub const fn with_full_mode(mut self, mode: BoundedChannelFullMode) -> Self
```

既存の `BoundedChannelOptions` の `full_mode` を指定した `mode` に差し替えて返します。`new` と組み合わせて `const` コンテキストで宣言できます。

* **引数：**
  * `mode: BoundedChannelFullMode` — 設定する満杯時ポリシー
* **戻り値：** `full_mode` が更新された `BoundedChannelOptions`
