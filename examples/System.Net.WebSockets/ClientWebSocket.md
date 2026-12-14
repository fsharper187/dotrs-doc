[サンプル集トップ](../index.md) > [System.Net.WebSockets](./index.md) > ClientWebSocket ｜ [仕様リファレンスへ戻る](../../docs/System.Net.WebSockets/ClientWebSocket.md)

# ClientWebSocket コード例

`ClientWebSocket` の全 28 公開メソッドに対応するコンパイル可能な Panic-Free コード例です（`feature = "ws"` が必要です）。

## connect
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#connect)

```rust
use dotrs::prelude::*;

fn connect_sync_echo() -> HttpResult<ClientWebSocket> {
    ClientWebSocket::connect("ws://127.0.0.1:8080/ws")
}
```

## connect_with_options
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#connect_with_options)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn connect_sync_with_subprotocol() -> HttpResult<ClientWebSocket> {
    let opts = ClientWebSocketOptions::new()
        .with_subprotocol("chat.v1")?
        .with_header("X-Client", "dotrs")?
        .with_connect_timeout(Some(Duration::from_secs(10)));
    ClientWebSocket::connect_with_options("ws://127.0.0.1:8080/chat", &opts)
}
```

## connect_async
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#connect_async)

```rust
use dotrs::prelude::*;

async fn connect_async_default() -> HttpResult<ClientWebSocket> {
    ClientWebSocket::connect_async("ws://127.0.0.1:8080/ws").await
}
```

## connect_with_options_async
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#connect_with_options_async)

```rust
use dotrs::prelude::*;

async fn connect_wss_with_options(ca_pem: &[u8]) -> Result<ClientWebSocket, String> {
    let tls_cfg = TlsClientConfig::new()
        .add_root_certificate_pem(ca_pem)
        .map_err(|e| format!("TLS 設定失敗: {e}"))?;
    let opts = ClientWebSocketOptions::new()
        .with_subprotocol("chat.v1")
        .map_err(|e| format!("サブプロトコル設定失敗: {e}"))?
        .with_tls_config(tls_cfg);

    ClientWebSocket::connect_with_options_async("wss://localhost:8443/ws", &opts)
        .await
        .map_err(|e| format!("接続失敗: {e}"))
}
```

## connect_with_token_async
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#connect_with_token_async)

```rust
use dotrs::prelude::*;

async fn connect_with_timeout_cancel() -> HttpResult<ClientWebSocket> {
    let cts = CancellationTokenSource::new();
    cts.cancel_after_ms(3000);
    let token = cts.token();
    let opts = ClientWebSocketOptions::new();

    ClientWebSocket::connect_with_token_async("ws://127.0.0.1:8080/ws", &opts, &token).await
}
```

## state
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#state)

```rust
use dotrs::prelude::*;

fn is_open(ws: &ClientWebSocket) -> bool {
    ws.state() == WebSocketState::Open
}
```

## subprotocol
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#subprotocol)

```rust
use dotrs::prelude::*;

fn print_negotiated_subprotocol(ws: &ClientWebSocket) {
    match ws.subprotocol() {
        Some(proto) => Console::write_line(&format!("合意サブプロトコル: {proto}")),
        None => Console::write_line("サブプロトコル未指定"),
    }
}
```

## close_status
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#close_status)

```rust
use dotrs::prelude::*;

fn read_close_code(ws: &ClientWebSocket) -> Option<u16> {
    ws.close_status().map(|st| st.as_u16())
}
```

## close_status_description
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#close_status_description)

```rust
use dotrs::prelude::*;

fn read_close_reason(ws: &ClientWebSocket) -> &str {
    ws.close_status_description().unwrap_or("")
}
```

## response_headers
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#response_headers)

```rust
use dotrs::prelude::*;

fn get_server_banner<'a>(ws: &'a ClientWebSocket) -> Option<&'a str> {
    ws.response_headers().get("X-Server")
}
```

## send_text
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#send_text)

```rust
use dotrs::prelude::*;

fn send_greeting_sync(ws: &mut ClientWebSocket) -> IoResult<()> {
    ws.send_text("こんにちは WebSocket！")
}
```

## send_text_async
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#send_text_async)

```rust
use dotrs::prelude::*;

async fn send_greeting_async(ws: &mut ClientWebSocket) -> IoResult<()> {
    ws.send_text_async("非同期テキスト送信").await
}
```

## send_text_with_token_async
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#send_text_with_token_async)

```rust
use dotrs::prelude::*;

async fn send_text_cancellable(
    ws: &mut ClientWebSocket,
    token: &CancellationToken,
) -> IoResult<()> {
    ws.send_text_with_token_async("キャンセル監視付き送信", token).await
}
```

## send_binary
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#send_binary)

```rust
use dotrs::prelude::*;

fn send_payload_sync(ws: &mut ClientWebSocket, payload: &[u8]) -> IoResult<()> {
    ws.send_binary(payload)
}
```

## send_binary_async
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#send_binary_async)

```rust
use dotrs::prelude::*;

async fn send_payload_async(ws: &mut ClientWebSocket, payload: &[u8]) -> IoResult<()> {
    ws.send_binary_async(payload).await
}
```

## send_binary_with_token_async
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#send_binary_with_token_async)

```rust
use dotrs::prelude::*;

async fn send_payload_cancellable(
    ws: &mut ClientWebSocket,
    payload: &[u8],
    token: &CancellationToken,
) -> IoResult<()> {
    ws.send_binary_with_token_async(payload, token).await
}
```

## send_ping
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#send_ping)

```rust
use dotrs::prelude::*;

fn send_heartbeat_sync(ws: &mut ClientWebSocket) -> IoResult<()> {
    ws.send_ping(b"hb")
}
```

## send_ping_async
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#send_ping_async)

```rust
use dotrs::prelude::*;

async fn send_heartbeat_async(ws: &mut ClientWebSocket) -> IoResult<()> {
    ws.send_ping_async(b"hb").await
}
```

## send_pong
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#send_pong)

```rust
use dotrs::prelude::*;

fn reply_pong_sync(ws: &mut ClientWebSocket, ping_payload: &[u8]) -> IoResult<()> {
    ws.send_pong(ping_payload)
}
```

## send_pong_async
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#send_pong_async)

```rust
use dotrs::prelude::*;

async fn reply_pong_async(ws: &mut ClientWebSocket, ping_payload: &[u8]) -> IoResult<()> {
    ws.send_pong_async(ping_payload).await
}
```

## receive
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#receive)

```rust
use dotrs::prelude::*;

fn receive_until_close_sync(ws: &mut ClientWebSocket) -> IoResult<()> {
    loop {
        match ws.receive()? {
            WebSocketMessage::Text(text) => Console::write_line(&text),
            WebSocketMessage::Binary(data) => {
                Console::write_line(&format!("binary len={}", data.len()));
            }
            WebSocketMessage::Ping(p) => ws.send_pong(&p)?,
            WebSocketMessage::Pong(_) => {}
            WebSocketMessage::Close(_) => {
                ws.close(WebSocketCloseStatus::NormalClosure, "ack")?;
                break;
            }
        }
    }
    Ok(())
}
```

## receive_async
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#receive_async)

```rust
use dotrs::prelude::*;

async fn receive_one_text_async(ws: &mut ClientWebSocket) -> IoResult<Option<String>> {
    match ws.receive_async().await? {
        WebSocketMessage::Text(text) => Ok(Some(text)),
        _ => Ok(None),
    }
}
```

## receive_with_token_async
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#receive_with_token_async)

```rust
use dotrs::prelude::*;

async fn receive_with_timeout(ws: &mut ClientWebSocket) -> IoResult<WebSocketMessage> {
    let cts = CancellationTokenSource::new();
    cts.cancel_after_ms(5000);
    let token = cts.token();
    ws.receive_with_token_async(&token).await
}
```

## close
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#close)

```rust
use dotrs::prelude::*;

fn close_sync(ws: &mut ClientWebSocket) -> IoResult<()> {
    ws.close(WebSocketCloseStatus::NormalClosure, "bye")
}
```

## close_async
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#close_async)

```rust
use dotrs::prelude::*;

async fn close_gracefully_async(ws: &mut ClientWebSocket) -> IoResult<()> {
    ws.close_async(WebSocketCloseStatus::NormalClosure, "bye").await
}
```

## close_with_token_async
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#close_with_token_async)

```rust
use dotrs::prelude::*;

async fn close_with_deadline(ws: &mut ClientWebSocket) -> IoResult<()> {
    let cts = CancellationTokenSource::new();
    cts.cancel_after_ms(2000);
    let token = cts.token();
    ws.close_with_token_async(WebSocketCloseStatus::NormalClosure, "bye", &token)
        .await
}
```

## close_output
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#close_output)

```rust
use dotrs::prelude::*;

fn half_close_and_drain_sync(ws: &mut ClientWebSocket) -> IoResult<Vec<WebSocketMessage>> {
    ws.close_output(WebSocketCloseStatus::NormalClosure, "done-sending")?;
    let mut tail = Vec::new();
    loop {
        let msg = ws.receive()?;
        let is_close = matches!(msg, WebSocketMessage::Close(_));
        tail.push(msg);
        if is_close {
            break;
        }
    }
    Ok(tail)
}
```

## close_output_async
[仕様を見る](../../docs/System.Net.WebSockets/ClientWebSocket.md#close_output_async)

```rust
use dotrs::prelude::*;

async fn half_close_and_drain_async(ws: &mut ClientWebSocket) -> IoResult<Vec<WebSocketMessage>> {
    ws.close_output_async(WebSocketCloseStatus::NormalClosure, "done-sending")
        .await?;
    let mut tail = Vec::new();
    loop {
        let msg = ws.receive_async().await?;
        let is_close = matches!(msg, WebSocketMessage::Close(_));
        tail.push(msg);
        if is_close {
            break;
        }
    }
    Ok(tail)
}
```
