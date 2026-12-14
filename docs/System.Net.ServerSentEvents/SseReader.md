[仕様トップ](../index.md) > [System.Net.ServerSentEvents](./index.md) > SseReader ｜ [このクラスのコード例一覧へ](../../examples/System.Net.ServerSentEvents/SseReader.md)

# SseReader

同期ストリーム（[`Read`](../System.IO/types/Read.md)）、非同期ストリーム（[`AsyncRead`](../System.IO/types/AsyncRead.md)）、およびキャンセル対応 HTTP レスポンスストリーム（`HttpResponseStream`）から [`SseEvent`](./types/SseEvent.md) を 1 件ずつ逐次読み出すリーダー型です。内部に [`SseParser`](./SseParser.md) を保持しており、1 回のチャンク読み取りに複数イベントが含まれていた場合でも内部キューから順番に取り出して返却します。

* **名前空間：** `dotrs::System::Net::ServerSentEvents`（`dotrs::prelude::SseReader` でも再公開）
* **対応する .NET 11 型：** `System.Net.ServerSentEvents.SseParser<T>`（ストリーム列挙 API）
* **必要な Cargo Feature：** `net`
* **導出トレイト：** `Debug`（`R: fmt::Debug` の場合）

```rust
#[derive(Debug)]
pub struct SseReader<R> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **同期・非同期・キャンセル付き HTTP の統合：** .NET 9/11 の `SseParser` は主に `Stream` 上の `EnumerateAsync` / `Enumerate` を提供しますが、`dotrs` ではジェネリックパラメータ `R` のトレイト境界に応じて [`next_event`](#next_event)（`R: Read`）、[`next_event_async`](#next_event_async)（`R: AsyncRead`）、および [`next_event_with_token_async`](#next_event_with_token_async)（`R = HttpResponseStream`）の 3 通りを単一の `SseReader<R>` 型で提供します。
> * **文字データ固定＋JSON 連携：** .NET の `SseParser<T>` のように構築時にカスタムアイテムデコーダを渡すのではなく、パーサー側は常に [`SseEvent`](./types/SseEvent.md)（UTF-8 `data()`）を返し、必要に応じて `SseEvent::parse_json` / `SseEvent::deserialize_json`（`feature = "json"`）で構造体へデシリアライズする設計です。
> * **OOM 防御のための上限設定：** 既定で 1 行最大 256 KiB・1 イベントデータ最大 4 MiB の保護上限を持ち、[`with_options`](#with_options) で [`SseOptions`](./types/SseOptions.md) を指定して調整できます。
> * **EOF 後の冪等性：** ストリーム終端到達後は内部で EOF フラグと `SseParser::finish()` を処理し、2 回目以降の呼び出しでも再読み取りを行わず安定して `Ok(None)` を返します。

## メソッド一覧

### 構築・状態参照・解体（`impl<R> SseReader<R>`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `SseParser.Create(stream)` | `Self` | 既定の [`SseOptions`](./types/SseOptions.md) で `SseReader` を生成します（`const fn`） | [例](../../examples/System.Net.ServerSentEvents/SseReader.md#new) |
| `with_options` | 独自拡張 | `Self` | 指定した [`SseOptions`](./types/SseOptions.md) で `SseReader` を生成します（`const fn`） | [例](../../examples/System.Net.ServerSentEvents/SseReader.md#with_options) |
| `parser` | `SseParser.LastEventId` / `ReconnectionInterval` 参照元 | [`&SseParser`](./SseParser.md) | 内部パーサーへの不変参照を返します（`const fn`） | [例](../../examples/System.Net.ServerSentEvents/SseReader.md#parser) |
| `into_inner` | 独自拡張 | `R` | `SseReader` を消費して内部リーダー `R` を取り出します | [例](../../examples/System.Net.ServerSentEvents/SseReader.md#into_inner) |

### イベント読み出し（`Read` / `AsyncRead` / `HttpResponseStream`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `next_event` | `SseParser.Enumerate`（1 件取得相当） | [`IoResult<Option<SseEvent>>`](../System.IO/types/IoError.md) | 同期ストリームから次の [`SseEvent`](./types/SseEvent.md) を 1 件読み出します | [例](../../examples/System.Net.ServerSentEvents/SseReader.md#next_event) |
| `next_event_async` | `SseParser.EnumerateAsync`（1 件取得相当） | [`IoResult<Option<SseEvent>>`](../System.IO/types/IoError.md) | 非同期ストリームから次の [`SseEvent`](./types/SseEvent.md) を 1 件読み出します | [例](../../examples/System.Net.ServerSentEvents/SseReader.md#next_event_async) |
| `next_event_with_token_async` | `SseParser.EnumerateAsync(CancellationToken)` | [`IoResult<Option<SseEvent>>`](../System.IO/types/IoError.md) | [`CancellationToken`](../System.Threading/types/CancellationToken.md) 監視付きで `HttpResponseStream` から 1 件読み出します | [例](../../examples/System.Net.ServerSentEvents/SseReader.md#next_event_with_token_async) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Net.ServerSentEvents/SseReader.md#new)

```rust
pub const fn new(reader: R) -> Self
```

既定の上限設定（[`SseOptions::new()`](./types/SseOptions.md#new)：1 行最大 256 KiB、1 イベントデータ最大 4 MiB）で `SseReader<R>` を生成します。

* **引数：**
  * `reader: R` — 読み取り元となるストリーム（`Read`、`AsyncRead`、または `HttpResponseStream`）
* **戻り値：** `SseReader<R>`

### with_options
[コード例を見る](../../examples/System.Net.ServerSentEvents/SseReader.md#with_options)

```rust
pub const fn with_options(reader: R, options: SseOptions) -> Self
```

1 行および 1 イベントデータの最大バイト長を指定した [`SseOptions`](./types/SseOptions.md) で `SseReader<R>` を生成します。

* **引数：**
  * `reader: R` — 読み取り元となるストリーム
  * `options: SseOptions` — メモリ保護上限設定
* **戻り値：** `SseReader<R>`

### parser
[コード例を見る](../../examples/System.Net.ServerSentEvents/SseReader.md#parser)

```rust
pub const fn parser(&self) -> &SseParser
```

内部で保持している [`SseParser`](./SseParser.md) への不変参照を返します。現在までに確定した最新の [`last_event_id`](./SseParser.md#last_event_id) や [`reconnection_time`](./SseParser.md#reconnection_time)（例：コメント行や空イベントではない `id:` / `retry:` のみ更新された場合など）をストリーム途中や終了後に参照する際に利用できます。

* **引数：** なし（`&self`）
* **戻り値：** [`&SseParser`](./SseParser.md)

### into_inner
[コード例を見る](../../examples/System.Net.ServerSentEvents/SseReader.md#into_inner)

```rust
pub fn into_inner(self) -> R
```

`SseReader<R>` を消費し、内部に保持していたストリーム `R` の所有権を取り出します。内部パーサーに未取り出しのイベントや未確定行が残っている場合は破棄されます。

* **引数：** なし（`self`）
* **戻り値：** `R`

### next_event
[コード例を見る](../../examples/System.Net.ServerSentEvents/SseReader.md#next_event)

```rust
impl<R: Read> SseReader<R> {
    pub fn next_event(&mut self) -> IoResult<Option<SseEvent>>
}
```

同期ストリーム（`R: Read`）から 4,096 バイト単位でデータを読み進め、次の [`SseEvent`](./types/SseEvent.md) が 1 件確定した時点で即座に返却します。すでに内部キューへ複数のイベントが蓄積されている場合は、下位ストリームの `read()` を呼ばずにキュー先頭から順番に返却します。

* **引数：** なし（`&mut self`）
* **戻り値：** [`IoResult<Option<SseEvent>>`](../System.IO/types/IoError.md)（イベント取得時は `Ok(Some(event))`、ストリーム EOF 到達時は `Ok(None)`）
* **エラー条件：**
  * 不正な UTF-8 バイト列が含まれていた場合：[`IoErrorKind::InvalidUtf8`](../System.IO/types/IoError.md)
  * `SseOptions` の行長・データ長上限超過または下位 `read` が不正長を返した場合：[`IoErrorKind::InvalidData`](../System.IO/types/IoError.md)
  * 基盤ストリームの読み取りエラー：下位 `Read::read` が返した `IoError`

### next_event_async
[コード例を見る](../../examples/System.Net.ServerSentEvents/SseReader.md#next_event_async)

```rust
impl<R: AsyncRead> SseReader<R> {
    pub async fn next_event_async(&mut self) -> IoResult<Option<SseEvent>>
}
```

非同期ストリーム（`R: AsyncRead`）から 4,096 バイト単位で非同期読み取りを行い、次の [`SseEvent`](./types/SseEvent.md) を 1 件返却します。内部キュー優先・EOF 処理・エラー種別は [`next_event`](#next_event) と同一です。

* **引数：** なし（`&mut self`）
* **戻り値：** [`IoResult<Option<SseEvent>>`](../System.IO/types/IoError.md)
* **エラー条件：** [`next_event`](#next_event) と同様

### next_event_with_token_async
[コード例を見る](../../examples/System.Net.ServerSentEvents/SseReader.md#next_event_with_token_async)

```rust
impl SseReader<HttpResponseStream> {
    pub async fn next_event_with_token_async(
        &mut self,
        token: &CancellationToken,
    ) -> IoResult<Option<SseEvent>>
}
```

`HttpResponseStream` から [`CancellationToken`](../System.Threading/types/CancellationToken.md) の監視付きで非同期に次の [`SseEvent`](./types/SseEvent.md) を読み出します。内部にすでに解析済みイベントがキューされている場合は即座に返却し、ネットワーク待ちに入った状態でトークンがキャンセルされると `HttpResponseStream::read_with_token_async` 経由で速やかに [`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md) を返して中断します。

* **引数：**
  * `token: &CancellationToken` — 待機中断を監視するキャンセルトークン
* **戻り値：** [`IoResult<Option<SseEvent>>`](../System.IO/types/IoError.md)（イベント取得時は `Ok(Some(event))`、EOF 時または正常終了時は `Ok(None)`）
* **エラー条件：**
  * 待機中に `token` がキャンセルされた場合：[`IoErrorKind::OperationCanceled`](../System.IO/types/IoError.md)
  * その他のパース・UTF-8・HTTP ストリーム読み取りエラーは [`next_event`](#next_event) と同様
