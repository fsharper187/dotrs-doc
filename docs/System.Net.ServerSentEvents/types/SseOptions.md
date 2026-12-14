[仕様トップ](../../index.md) > [System.Net.ServerSentEvents](../index.md) > SseOptions ｜ [この型のコード例一覧へ](../../../examples/System.Net.ServerSentEvents/types/SseOptions.md)

# SseOptions

[`SseParser`](../SseParser.md) および [`SseReader`](../SseReader.md) のメモリ保護上限（1 行あたりの最大バイト長と 1 イベントあたりの最大蓄積データバイト長）を指定する設定構造体です。悪意ある巨大行や改行の無い無限ストリームによるメモリ枯渇（OOM）を防止します。

* **名前空間：** `dotrs::System::Net::ServerSentEvents`
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** `net`
* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `Default`（[`SseOptions::new()`](#new) を呼び出します）, `PartialEq`, `Eq`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct SseOptions {
    pub max_line_bytes: usize,
    pub max_event_data_bytes: usize,
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **組み込み OOM 防御上限：** 既定値として 1 行あたり `256 KiB`（`262_144` バイト）、1 イベントあたりの `data` 蓄積量 `4 MiB`（`4_194_304` バイト）が強制されます。
> * **フィールド直アクセスと `const fn` ビルダーの両立：** 両フィールドとも公開されているため構造体リテラルや直接代入による変更も可能であり、同時に `const fn` ビルダーメソッド [`with_max_line_bytes`](#with_max_line_bytes) / [`with_max_event_data_bytes`](#with_max_event_data_bytes) で定数式として構築することもできます。

## フィールド一覧

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `max_line_bytes` | `usize` | `262_144`（256 KiB） | 1 行（改行文字を除く行バッファ長）あたりの許容最大バイト長。超過するとパーサーは進行中のバッファを破棄し `IoErrorKind::InvalidData` を返します |
| `max_event_data_bytes` | `usize` | `4_194_304`（4 MiB） | 1 イベント内に複数行 `data:` を結合した文字列の最大許容バイト長（行間の `'\n'` を含む）。超過するとパーサーは進行中のバッファを破棄し `IoErrorKind::InvalidData` を返します |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 既定値（1 行 256 KiB・1 イベントデータ 4 MiB）で生成します（`const fn`） | [例](../../../examples/System.Net.ServerSentEvents/types/SseOptions.md#new) |
| `with_max_line_bytes` | 独自拡張 | `Self` | 1 行あたりの最大バイト長を設定します（`const fn`） | [例](../../../examples/System.Net.ServerSentEvents/types/SseOptions.md#with_max_line_bytes) |
| `with_max_event_data_bytes` | 独自拡張 | `Self` | 1 イベントあたり蓄積できる `data` の最大バイト長を設定します（`const fn`） | [例](../../../examples/System.Net.ServerSentEvents/types/SseOptions.md#with_max_event_data_bytes) |

## メソッド詳細

### new
[コード例を見る](../../../examples/System.Net.ServerSentEvents/types/SseOptions.md#new)

```rust
pub const fn new() -> Self
```

既定値（`max_line_bytes = 256 * 1024`、`max_event_data_bytes = 4 * 1024 * 1024`）で `SseOptions` を生成します。

* **引数：** なし
* **戻り値：** `SseOptions`

### with_max_line_bytes
[コード例を見る](../../../examples/System.Net.ServerSentEvents/types/SseOptions.md#with_max_line_bytes)

```rust
pub const fn with_max_line_bytes(mut self, max_bytes: usize) -> Self
```

1 行あたりの最大許容バイト長（`max_line_bytes`）を更新した新しい `SseOptions` を返します。

* **引数：**
  * `max_bytes: usize` — 1 行の最大バイト数
* **戻り値：** 更新された `SseOptions`

### with_max_event_data_bytes
[コード例を見る](../../../examples/System.Net.ServerSentEvents/types/SseOptions.md#with_max_event_data_bytes)

```rust
pub const fn with_max_event_data_bytes(mut self, max_bytes: usize) -> Self
```

1 イベントあたりに蓄積可能な `data` の最大許容バイト長（`max_event_data_bytes`）を更新した新しい `SseOptions` を返します。複数行 `data:` の結合時に挿入される改行文字 `'\n'` もサイズ計算に含まれます。

* **引数：**
  * `max_bytes: usize` — 1 イベントデータの最大バイト数
* **戻り値：** 更新された `SseOptions`
