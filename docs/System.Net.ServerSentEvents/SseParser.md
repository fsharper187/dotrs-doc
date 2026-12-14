[仕様トップ](../index.md) > [System.Net.ServerSentEvents](./index.md) > SseParser ｜ [このクラスのコード例一覧へ](../../examples/System.Net.ServerSentEvents/SseParser.md)

# SseParser

受信した任意のバイト列チャンクを増分解析し、確定した Server-Sent Events (SSE) を内部 FIFO キューへ蓄積するプッシュ型の状態機械パーサーです。1 バイトずつチャンク分割された入力、UTF-8 BOM の除去、CRLF / CR / LF 改行の混在、および WHATWG SSE 仕様に基づく各種フィールド規則を忠実に処理します。

* **名前空間：** `dotrs::System::Net::ServerSentEvents`（`dotrs::prelude::SseParser` でも再公開）
* **対応する .NET 11 型：** `System.Net.ServerSentEvents.SseParser`
* **必要な Cargo Feature：** `net`
* **実装トレイト：** `core::fmt::Debug`, `Default`（[`SseParser::new()`](#new) を呼び出します）

```rust
pub struct SseParser { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **I/O 非依存のプッシュ型バイト列パーサー：** `SseParser` 自体はストリーム I/O を持たず、[`push_bytes`](#push_bytes) でチャンクを供給し、[`pop_event`](#pop_event) で確定イベントを取り出し、EOF 到達時に [`finish`](#finish) を呼び出す設計です。ストリームから直接読み出す場合は [`SseReader`](./SseReader.md) を利用してください。
> * **WHATWG SSE 仕様の厳密準拠：**
>   * ストリーム先頭の UTF-8 BOM（`0xEF, 0xBB, 0xBF`）をチャンク跨ぎを含めて検出し 1 回だけ除去します。
>   * 改行コード（`\r\n`, `\r`, `\n`）を `\r` のチャンク境界跨ぎを含めて正規化します。
>   * `:` で始まるコメント行と未知フィールドは無視します。
>   * `field: value` では最初の `:` の直後にある半角スペース `' '` を最大 1 文字だけ除去し、2 文字目以降の空白はデータとして保持します。`:` が無い行はフィールド名＝行全体、値＝`""` として解釈します。
>   * `data:` フィールドが複数回出現した場合は `'\n'` で連結し、空行到達時に `data:` が 1 回以上設定されていた場合のみイベントを発火します（`data:` 無しの空行では発火せず、`event:` の状態も次イベントへ漏洩させません）。
>   * `id:` に NUL 文字（`\0`）を含む場合は無視し、空値 `id:` の場合は `Some("")` へリセットします。
>   * `retry:` が空でなく全文字 ASCII 数字かつ `u64` に収まる場合のみ `reconnection_time` をミリ秒単位で更新します。
>   * 空行到達前に EOF（[`finish`](#finish)）へ達した未確定行・未確定イベントは破棄します。
> * **厳密な UTF-8 検証と OOM 防御：** 置換文字への置き換えを行わず不正 UTF-8 バイト列に対して即座に [`IoErrorKind::InvalidUtf8`](../System.IO/types/IoError.md) を返し、[`SseOptions`](./types/SseOptions.md) の制限超過時には内部の進行中バッファをクリアしたうえで [`IoErrorKind::InvalidData`](../System.IO/types/IoError.md) を返します。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `SseParser.Create` 相当 | `Self` | 既定の [`SseOptions`](./types/SseOptions.md) で新しいパーサーを生成します（`const fn`） | [例](../../examples/System.Net.ServerSentEvents/SseParser.md#new) |
| `with_options` | 独自拡張 | `Self` | 指定した [`SseOptions`](./types/SseOptions.md) で新しいパーサーを生成します（`const fn`） | [例](../../examples/System.Net.ServerSentEvents/SseParser.md#with_options) |
| `push_bytes` | 独自拡張（チャンク供給） | [`IoResult<()>`](../System.IO/types/IoError.md) | バイト列チャンクを増分解析し確定イベントをキューへ追加します | [例](../../examples/System.Net.ServerSentEvents/SseParser.md#push_bytes) |
| `finish` | 独自拡張（EOF 確定） | [`IoResult<()>`](../System.IO/types/IoError.md) | ストリーム終端を通知し未確定行・イベントを仕様通りに破棄します | [例](../../examples/System.Net.ServerSentEvents/SseParser.md#finish) |
| `pop_event` | `SseParser.Enumerate`（1 件取り出し） | [`Option<SseEvent>`](./types/SseEvent.md) | 解析完了済みイベントを FIFO 順で 1 件取り出します | [例](../../examples/System.Net.ServerSentEvents/SseParser.md#pop_event) |
| `last_event_id` | `SseParser.LastEventId` | `Option<&str>` | 最後に有効な `id:` フィールドで更新された `Last-Event-ID` を返します | [例](../../examples/System.Net.ServerSentEvents/SseParser.md#last_event_id) |
| `reconnection_time` | `SseParser.ReconnectionInterval` | `Option<Duration>` | 最後に有効な `retry:` フィールドで更新された再接続待機時間を返します（`const fn`） | [例](../../examples/System.Net.ServerSentEvents/SseParser.md#reconnection_time) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Net.ServerSentEvents/SseParser.md#new)

```rust
pub const fn new() -> Self
```

既定の [`SseOptions::new()`](./types/SseOptions.md#new)（1 行最大 256 KiB、1 イベントデータ最大 4 MiB）を使用して新しい `SseParser` を生成します。

* **引数：** なし
* **戻り値：** `SseParser`

### with_options
[コード例を見る](../../examples/System.Net.ServerSentEvents/SseParser.md#with_options)

```rust
pub const fn with_options(options: SseOptions) -> Self
```

メモリ保護上限を指定した [`SseOptions`](./types/SseOptions.md) で新しい `SseParser` を生成します。

* **引数：**
  * `options: SseOptions` — 1 行および 1 イベントデータの上限設定
* **戻り値：** `SseParser`

### push_bytes
[コード例を見る](../../examples/System.Net.ServerSentEvents/SseParser.md#push_bytes)

```rust
pub fn push_bytes(&mut self, chunk: &[u8]) -> IoResult<()>
```

受信したバイト列チャンク `chunk` を増分解析し、空行の検出により確定した [`SseEvent`](./types/SseEvent.md) を内部キューへ追加します。マルチバイト UTF-8 文字や `\r\n` 改行、先頭 UTF-8 BOM が複数回の `push_bytes` 呼び出しにまたがって分断されていても正しく復元します。

* **引数：**
  * `chunk: &[u8]` — ネットワーク等から受信した生バイト列チャンク
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：**
  * 1 行のバイト長が `options.max_line_bytes` を超えた場合：進行中の状態とバッファをクリアして [`IoErrorKind::InvalidData`](../System.IO/types/IoError.md)
  * 1 イベント内の蓄積データサイズが `options.max_event_data_bytes` を超えた場合：進行中の状態とバッファをクリアして [`IoErrorKind::InvalidData`](../System.IO/types/IoError.md)
  * 確定した行に有効でない UTF-8 バイト列が含まれる場合：進行中の状態とバッファをクリアして [`IoErrorKind::InvalidUtf8`](../System.IO/types/IoError.md)

### finish
[コード例を見る](../../examples/System.Net.ServerSentEvents/SseParser.md#finish)

```rust
pub fn finish(&mut self) -> IoResult<()>
```

ストリームの終端（EOF）到達を通知します。先頭 1〜2 バイトだけ受信して判定待ちだった BOM バッファを確定させ、未確定行に不正な UTF-8 シーケンスが残っていないかを検証したうえで、WHATWG SSE 仕様に従い最後の空行前に残っていた未確定の行・イベント状態を破棄します（すでに空行で確定済みかつキュー内に残っているイベントは破棄されません）。

* **引数：** なし（`&mut self`）
* **戻り値：** [`IoResult<()>`](../System.IO/types/IoError.md)
* **エラー条件：** EOF 時点で未確定の行バッファに不正な UTF-8 バイト列が残っている場合は [`IoErrorKind::InvalidUtf8`](../System.IO/types/IoError.md) を返します

### pop_event
[コード例を見る](../../examples/System.Net.ServerSentEvents/SseParser.md#pop_event)

```rust
pub fn pop_event(&mut self) -> Option<SseEvent>
```

[`push_bytes`](#push_bytes) によって確定し内部キューへ蓄積されている [`SseEvent`](./types/SseEvent.md) を、受信順（FIFO）に 1 件取り出します。

* **引数：** なし（`&mut self`）
* **戻り値：** `Option<SseEvent>`（キューが空の場合は `None`）

### last_event_id
[コード例を見る](../../examples/System.Net.ServerSentEvents/SseParser.md#last_event_id)

```rust
pub fn last_event_id(&self) -> Option<&str>
```

パーサーがこれまでに受信した有効な `id:` フィールド（NUL 文字を含まないもの）によって設定された最新の `Last-Event-ID` を返します。SSE 再接続時の `Last-Event-ID` HTTP リクエストヘッダ構築に利用できます。

* **引数：** なし（`&self`）
* **戻り値：** `Option<&str>`（一度も有効な `id:` を受信していない場合は `None`、`id:` で空値が設定された場合は `Some("")`）

### reconnection_time
[コード例を見る](../../examples/System.Net.ServerSentEvents/SseParser.md#reconnection_time)

```rust
pub const fn reconnection_time(&self) -> Option<Duration>
```

パーサーがこれまでに受信した有効な `retry:` フィールド（ASCII 数字のみで構成され `u64` に変換可能なミリ秒値）によって更新された最新の再接続待機時間を返します。

* **引数：** なし（`&self`）
* **戻り値：** `Option<core::time::Duration>`（有効な `retry:` 未受信時は `None`）
