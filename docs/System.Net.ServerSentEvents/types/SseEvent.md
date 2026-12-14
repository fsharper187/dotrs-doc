[仕様トップ](../../index.md) > [System.Net.ServerSentEvents](../index.md) > SseEvent ｜ [この型のコード例一覧へ](../../../examples/System.Net.ServerSentEvents/types/SseEvent.md)

# SseEvent

Server-Sent Events (SSE) ストリームから受信・確定した 1 件のイベントを表す型です。イベント種別（`event:`）、改行結合済みのデータ本体（`data:`）、確定時点の `Last-Event-ID`（`id:`）、および再接続待機時間（`retry:`）を保持し、`json` Feature 有効時には JSON ペイロードの直接解析・型変換メソッドも提供します。

* **名前空間：** `dotrs::System::Net::ServerSentEvents`（`dotrs::prelude::SseEvent` でも再公開）
* **対応する .NET 11 型：** `System.Net.ServerSentEvents.SseItem<string>`
* **必要な Cargo Feature：** `net`（[`parse_json`](#parse_json) と [`deserialize_json`](#deserialize_json) は加えて `json` が必要）
* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct SseEvent { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **非ジェネリック UTF-8 固定データと JSON 連携メソッド：** .NET の `SseItem<T>` はパーサー側の変換デリゲート結果 `T` を保持しますが、`dotrs` の `SseEvent` は常に UTF-8 文字列 `data()` を保持し、JSON ベースのストリーミング API（LLM チャンク応答等）向けに [`parse_json`](#parse_json) と [`deserialize_json`](#deserialize_json) をメソッドとして備えています。
> * **`event:` 未指定時の自動既定値：** WHATWG SSE 仕様に従い、`event:` フィールドが未指定または空だった場合は [`event_type()`](#event_type) が `"message"` を返します。
> * **スナップショット化された `last_event_id` と `retry`：** イベントが確定した（空行に到達した）時点でパーサーに記録されていた `last_event_id` と `reconnection_time` がそのまま各 `SseEvent` にスナップショット保持されます。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `event_type` | `SseItem.EventType` | `&str` | イベント種別（`event:` 未指定時は `"message"`）を返します | [例](../../../examples/System.Net.ServerSentEvents/types/SseEvent.md#event_type) |
| `data` | `SseItem.Data` | `&str` | 複数行 `data:` を `\n` で結合したイベントデータ本体を返します | [例](../../../examples/System.Net.ServerSentEvents/types/SseEvent.md#data) |
| `last_event_id` | `SseItem.EventId` | `Option<&str>` | イベント確定時点の `Last-Event-ID` を返します | [例](../../../examples/System.Net.ServerSentEvents/types/SseEvent.md#last_event_id) |
| `retry` | `SseItem.ReconnectionInterval` | `Option<Duration>` | サーバーから指定された再接続待機時間を返します（`const fn`） | [例](../../../examples/System.Net.ServerSentEvents/types/SseEvent.md#retry) |
| `parse_json` | 独自拡張（`feature = "json"`） | [`Result<JsonValue, JsonError>`](../../System.Text.Json/types/JsonError.md) | `data()` を動的 [`JsonValue`](../../System.Text.Json/JsonValue.md) として解析します | [例](../../../examples/System.Net.ServerSentEvents/types/SseEvent.md#parse_json) |
| `deserialize_json` | 独自拡張（`feature = "json"`） | [`Result<T, JsonError>`](../../System.Text.Json/types/JsonError.md) | `data()` を任意の [`JsonDeserialize`](../../System.Text.Json/types/JsonTraits.md#jsondeserialize) 実装型 `T` へ変換します | [例](../../../examples/System.Net.ServerSentEvents/types/SseEvent.md#deserialize_json) |

## メソッド詳細

### event_type
[コード例を見る](../../../examples/System.Net.ServerSentEvents/types/SseEvent.md#event_type)

```rust
pub fn event_type(&self) -> &str
```

このイベントの種別文字列（`event:` フィールドの値）を返します。`event:` フィールドが指定されていないイベント（または空文字列でリセットされた場合）では、WHATWG SSE 仕様に基づき `"message"` を返します。

* **引数：** なし（`&self`）
* **戻り値：** `&str`

### data
[コード例を見る](../../../examples/System.Net.ServerSentEvents/types/SseEvent.md#data)

```rust
pub fn data(&self) -> &str
```

このイベントのデータ本体を返します。1 つのイベントブロック内に複数の `data:` 行が含まれていた場合は、各行の値が `'\n'` で結合された文字列になります。空の `data:` 行のみが送信された場合は空文字列 `""` を返します。

* **引数：** なし（`&self`）
* **戻り値：** `&str`

### last_event_id
[コード例を見る](../../../examples/System.Net.ServerSentEvents/types/SseEvent.md#last_event_id)

```rust
pub fn last_event_id(&self) -> Option<&str>
```

このイベントが確定した時点で有効だった `Last-Event-ID`（`id:` フィールドの値）を返します。

* **引数：** なし（`&self`）
* **戻り値：** `Option<&str>`（一度も `id:` が設定されていない場合は `None`、空の `id:` でリセットされた後は `Some("")`）

### retry
[コード例を見る](../../../examples/System.Net.ServerSentEvents/types/SseEvent.md#retry)

```rust
pub const fn retry(&self) -> Option<Duration>
```

サーバーから有効な `retry:` フィールド（ミリ秒単位の非負整数）が通知されていた場合、その再接続待機時間を返します。

* **引数：** なし（`&self`）
* **戻り値：** `Option<core::time::Duration>`

### parse_json
[コード例を見る](../../../examples/System.Net.ServerSentEvents/types/SseEvent.md#parse_json)

```rust
#[cfg(feature = "json")]
pub fn parse_json(&self) -> Result<JsonValue, JsonError>
```

`data()` の文字列を RFC 8259 JSON として解析し、動的値 [`JsonValue`](../../System.Text.Json/JsonValue.md) を返します。`json` Feature が有効な場合のみコンパイルされます。

* **引数：** なし（`&self`）
* **戻り値：** [`Result<JsonValue, JsonError>`](../../System.Text.Json/types/JsonError.md)
* **エラー条件：** `data()` が有効な JSON でない場合（例：`"[DONE]"` 等の非 JSON センチネル文字列を含む場合）に [`JsonError`](../../System.Text.Json/types/JsonError.md) を返します

### deserialize_json
[コード例を見る](../../../examples/System.Net.ServerSentEvents/types/SseEvent.md#deserialize_json)

```rust
#[cfg(feature = "json")]
pub fn deserialize_json<T: JsonDeserialize>(&self) -> Result<T, JsonError>
```

`data()` の JSON テキストを [`JsonSerializer::deserialize`](../../System.Text.Json/JsonSerializer.md#deserialize) を通じて任意の型 `T: JsonDeserialize` へデシリアライズします。`json` Feature が有効な場合のみコンパイルされます。

* **引数：** なし（`&self`）
* **戻り値：** [`Result<T, JsonError>`](../../System.Text.Json/types/JsonError.md)
* **エラー条件：** `data()` が JSON 構文エラーまたは `T` のスキーマと一致しない場合に [`JsonError`](../../System.Text.Json/types/JsonError.md) を返します
