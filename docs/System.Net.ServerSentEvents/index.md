[仕様トップ](../index.md) > System.Net.ServerSentEvents ｜ [この名前空間のコード例一覧へ](../../examples/System.Net.ServerSentEvents/index.md)

# System.Net.ServerSentEvents

`dotrs::System::Net::ServerSentEvents` は、WHATWG Server-Sent Events (SSE) 仕様に準拠したストリーミングイベントリーダー [`SseReader`](./SseReader.md) と、チャンク境界跨ぎ・改行揺れ（CRLF / CR / LF）・UTF-8 BOM 除去・OOM 防御上限を備えた増分バイト列パーサー [`SseParser`](./SseParser.md) を提供する名前空間です。

* **必要な Cargo Feature：** `net`（`SseEvent` の JSON 解析メソッドを使う場合は加えて `json` Feature が必要です）
* **prelude 再公開：** `use dotrs::prelude::*;` により `feature = "net"` 有効時に `SseEvent`, `SseParser`, `SseReader` がインポートされます。`SseOptions` は `dotrs::System::Net::ServerSentEvents::SseOptions` から明示的にインポートして使用します。

> [!NOTE]
> 受信イベント型（`SseEvent`）および行長・データ長上限設定（`SseOptions`）の補助型は、[`SseReader`](./SseReader.md) および [`SseParser`](./SseParser.md) の各ページ内リンクから参照できます。

## 収録型一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [SseReader](./SseReader.md) | `dotrs::System::Net::ServerSentEvents::SseReader` | `System.Net.ServerSentEvents.SseParser<T>`（ストリーム読み出し統合） | `net` | 同期 `Read`・非同期 `AsyncRead`・`HttpResponseStream`（キャンセルトークン対応）から `SseEvent` を逐次取得するリーダー |
| [SseParser](./SseParser.md) | `dotrs::System::Net::ServerSentEvents::SseParser` | `System.Net.ServerSentEvents.SseParser`（増分解析コア） | `net` | 任意のバイト列チャンクを増分解析し、確定した SSE イベントを FIFO キューへ蓄積するプッシュ型パーサー |
