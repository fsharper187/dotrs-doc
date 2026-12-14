[サンプル集トップ](../../index.md) > [System.Net.WebSockets](../index.md) > WebSocketMessage ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.WebSockets/types/WebSocketMessage.md)

# WebSocketMessage コード例

`WebSocketMessage` の全 5 バリアントを `match` で処理し、`Ping` や `Close` を含む受信メッセージをハンドリングするコンパイル可能な Panic-Free コード例です（`feature = "ws"` が必要です）。

## basic_usage
[仕様を見る](../../../docs/System.Net.WebSockets/types/WebSocketMessage.md)

```rust
use dotrs::prelude::*;

fn handle_incoming_message(ws: &mut ClientWebSocket) -> IoResult<bool> {
    let msg = ws.receive()?;
    match msg {
        WebSocketMessage::Text(text) => {
            Console::write_line(&format!("Text: {text}"));
            Ok(true)
        }
        WebSocketMessage::Binary(bytes) => {
            Console::write_line(&format!("Binary: {} bytes", bytes.len()));
            Ok(true)
        }
        WebSocketMessage::Ping(payload) => {
            // auto_pong = false の場合にのみ受信されるため手動で Pong を返す
            ws.send_pong(&payload)?;
            Ok(true)
        }
        WebSocketMessage::Pong(payload) => {
            Console::write_line(&format!("Pong: {} bytes", payload.len()));
            Ok(true)
        }
        WebSocketMessage::Close(Some((status, reason))) => {
            Console::write_line(&format!("Close ({}): {reason}", status.as_u16()));
            Ok(false)
        }
        WebSocketMessage::Close(None) => {
            Console::write_line("Close (empty)");
            Ok(false)
        }
    }
}
```
