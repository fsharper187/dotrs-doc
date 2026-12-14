[仕様トップ](../index.md) > System.Net.WebSockets ｜ [この名前空間のコード例一覧へ](../../examples/System.Net.WebSockets/index.md)

# System.Net.WebSockets

`dotrs::System::Net::WebSockets` は、RFC 6455 準拠の同期・非同期 WebSocket クライアント（[`ClientWebSocket`](./ClientWebSocket.md)）と、100% Sans-I/O でクライアント／サーバー双方向に使用できるフレームコーデックおよびハンドシェイク鍵・マスク補助関数群（[`WebSocketCodec`](./WebSocketCodec.md) ほか）を提供する名前空間です。

* **必要な Cargo Feature：** `ws`（`dotrs` クレートで `ws` を有効にすると自動的に `net` および `dotrs-net/ws` が有効になります。`wss://` による TLS 暗号化接続を利用する場合は追加で `tls` フィーチャーが必要です）
* **prelude 再公開：** `use dotrs::prelude::*;` により `feature = "ws"` 有効時に `ClientWebSocket`, `ClientWebSocketOptions`, `WebSocketCloseStatus`, `WebSocketMessage`, `WebSocketState` がインポートされます。`WebSocketCodec`, `WebSocketFrameOptions`, `WebSocketOpcode`, `WebSocketRole`, `generate_websocket_key`, `compute_websocket_accept`, `verify_websocket_accept`, `apply_mask` は `dotrs::System::Net::WebSockets` から明示的にインポートして使用します。

> [!NOTE]
> 接続設定オプション（`ClientWebSocketOptions`）、接続状態（`WebSocketState`）、メッセージ表現（`WebSocketMessage`）、Close ステータスコード（`WebSocketCloseStatus`）、フレーム設定／オペコード／ロール（`WebSocketFrameOptions`, `WebSocketOpcode`, `WebSocketRole`）などの補助型は、[`ClientWebSocket`](./ClientWebSocket.md) および [`WebSocketCodec`](./WebSocketCodec.md) のページ内リンクから参照できます。

## 収録型一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [ClientWebSocket](./ClientWebSocket.md) | `dotrs::System::Net::WebSockets::ClientWebSocket` | `System.Net.WebSockets.ClientWebSocket` | `ws`（`wss://` は追加で `tls`） | `ws://` / `wss://`・HTTP `CONNECT` プロキシ・サブプロトコル交渉・自動 `Pong`・キャンセルトークンに対応した同期／非同期 WebSocket クライアント |
| [WebSocketCodec](./WebSocketCodec.md) | `dotrs::System::Net::WebSockets::{WebSocketCodec, generate_websocket_key, compute_websocket_accept, verify_websocket_accept, apply_mask}` | 独自拡張（RFC 6455 Sans-I/O コーデック＆補助関数群） | `ws` | クライアント／サーバー共用・OOM 保護付きの RFC 6455 フレームエンコーダ／デコーダ、ハンドシェイク鍵計算、XOR マスク処理関数群 |
