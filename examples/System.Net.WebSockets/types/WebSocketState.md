[サンプル集トップ](../../index.md) > [System.Net.WebSockets](../index.md) > WebSocketState ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.WebSockets/types/WebSocketState.md)

# WebSocketState コード例

`WebSocketState` を用いて [`ClientWebSocket`](../../../docs/System.Net.WebSockets/ClientWebSocket.md) の送受信可否や終了状態を判定するコンパイル可能な Panic-Free コード例です（`feature = "ws"` が必要です）。

## basic_usage
[仕様を見る](../../../docs/System.Net.WebSockets/types/WebSocketState.md)

```rust
use dotrs::prelude::*;

fn describe_ws_state(ws: &ClientWebSocket) -> &'static str {
    match ws.state() {
        WebSocketState::Connecting => "接続確立中",
        WebSocketState::Open => "双方向通信可能",
        WebSocketState::CloseSent => "送信側クローズ済み（受信継続中）",
        WebSocketState::CloseReceived => "相手側クローズ受信済み（送信可能）",
        WebSocketState::Closed => "正常クローズ完了",
        WebSocketState::Aborted => "エラーまたはキャンセルにより中断",
    }
}

fn can_send_or_receive(ws: &ClientWebSocket) -> (bool, bool) {
    let can_send = matches!(ws.state(), WebSocketState::Open | WebSocketState::CloseReceived);
    let can_recv = matches!(ws.state(), WebSocketState::Open | WebSocketState::CloseSent);
    (can_send, can_recv)
}
```
