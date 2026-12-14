[サンプル集トップ](../index.md) > [System.Net.WebSockets](./index.md) > WebSocketCodec ｜ [仕様リファレンスへ戻る](../../docs/System.Net.WebSockets/WebSocketCodec.md)

# WebSocketCodec コード例

`WebSocketCodec` の全メソッドおよびハンドシェイク鍵／マスク補助関数群のコンパイル可能な Panic-Free コード例です（`feature = "ws"` が必要です）。

## new
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#new)

```rust
use dotrs::System::Net::WebSockets::{WebSocketCodec, WebSocketRole};

fn create_codecs() -> (WebSocketCodec, WebSocketCodec) {
    let client = WebSocketCodec::new(WebSocketRole::Client);
    let server = WebSocketCodec::new(WebSocketRole::Server);
    (client, server)
}
```

## with_options
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#with_options)

```rust
use dotrs::System::Net::WebSockets::{WebSocketCodec, WebSocketFrameOptions, WebSocketRole};

fn create_restricted_server_codec() -> WebSocketCodec {
    let opts = WebSocketFrameOptions::new()
        .with_max_frame_payload_bytes(64 * 1024)
        .with_max_message_bytes(256 * 1024);
    WebSocketCodec::with_options(WebSocketRole::Server, opts)
}
```

## with_initial_buffer
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#with_initial_buffer)

```rust
use dotrs::System::Net::WebSockets::{WebSocketCodec, WebSocketFrameOptions, WebSocketRole};
use dotrs::prelude::*;

fn resume_after_http_upgrade(read_ahead_bytes: Vec<u8>) -> IoResult<Option<WebSocketMessage>> {
    let mut codec = WebSocketCodec::with_initial_buffer(
        WebSocketRole::Client,
        WebSocketFrameOptions::new(),
        read_ahead_bytes,
    );
    codec.try_decode_message()
}
```

## role
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#role)

```rust
use dotrs::System::Net::WebSockets::{WebSocketCodec, WebSocketRole};

fn is_server_codec(codec: &WebSocketCodec) -> bool {
    codec.role() == WebSocketRole::Server
}
```

## options
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#options)

```rust
use dotrs::System::Net::WebSockets::WebSocketCodec;

fn current_max_message_limit(codec: &WebSocketCodec) -> usize {
    codec.options().max_message_bytes
}
```

## buffered_len
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#buffered_len)

```rust
use dotrs::System::Net::WebSockets::{WebSocketCodec, WebSocketRole};
use dotrs::prelude::*;

fn check_remaining_bytes(codec: &mut WebSocketCodec, chunk: &[u8]) -> IoResult<usize> {
    codec.push_bytes(chunk)?;
    let _ = codec.try_decode_message()?;
    Ok(codec.buffered_len())
}
```

## encode_frame
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#encode_frame)

```rust
use dotrs::System::Net::WebSockets::{WebSocketCodec, WebSocketOpcode, WebSocketRole};
use dotrs::prelude::*;

fn encode_fragmented_text(codec: &WebSocketCodec) -> IoResult<Vec<u8>> {
    let mut wire = Vec::new();
    // 日本語 3 バイト文字の途中バイト位置でも分割可能（受信側結合後に UTF-8 検証される）
    let full = "WebSocket分割送信テスト".as_bytes();
    let mid = full.len() / 2;
    if let (Some(first), Some(second)) = (full.get(..mid), full.get(mid..)) {
        codec.encode_frame(false, WebSocketOpcode::Text, first, &mut wire)?;
        codec.encode_frame(true, WebSocketOpcode::Continuation, second, &mut wire)?;
    }
    Ok(wire)
}
```

## encode_text
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#encode_text)

```rust
use dotrs::System::Net::WebSockets::{WebSocketCodec, WebSocketRole};
use dotrs::prelude::*;

fn build_text_frame(text: &str) -> IoResult<Vec<u8>> {
    let codec = WebSocketCodec::new(WebSocketRole::Client);
    let mut wire = Vec::new();
    codec.encode_text(text, &mut wire)?;
    Ok(wire)
}
```

## encode_binary
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#encode_binary)

```rust
use dotrs::System::Net::WebSockets::{WebSocketCodec, WebSocketRole};
use dotrs::prelude::*;

fn build_binary_frame(payload: &[u8]) -> IoResult<Vec<u8>> {
    let codec = WebSocketCodec::new(WebSocketRole::Server);
    let mut wire = Vec::new();
    codec.encode_binary(payload, &mut wire)?;
    Ok(wire)
}
```

## encode_ping
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#encode_ping)

```rust
use dotrs::System::Net::WebSockets::{WebSocketCodec, WebSocketRole};
use dotrs::prelude::*;

fn build_ping_frame() -> IoResult<Vec<u8>> {
    let codec = WebSocketCodec::new(WebSocketRole::Client);
    let mut wire = Vec::new();
    codec.encode_ping(b"heartbeat", &mut wire)?;
    Ok(wire)
}
```

## encode_pong
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#encode_pong)

```rust
use dotrs::System::Net::WebSockets::{WebSocketCodec, WebSocketRole};
use dotrs::prelude::*;

fn build_pong_frame(ping_payload: &[u8]) -> IoResult<Vec<u8>> {
    let codec = WebSocketCodec::new(WebSocketRole::Server);
    let mut wire = Vec::new();
    codec.encode_pong(ping_payload, &mut wire)?;
    Ok(wire)
}
```

## encode_close
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#encode_close)

```rust
use dotrs::System::Net::WebSockets::{WebSocketCodec, WebSocketRole};
use dotrs::prelude::*;

fn build_close_frames() -> IoResult<Vec<u8>> {
    let codec = WebSocketCodec::new(WebSocketRole::Client);
    let mut wire = Vec::new();
    codec.encode_close(Some((WebSocketCloseStatus::NormalClosure, "bye")), &mut wire)?;
    Ok(wire)
}
```

## push_bytes
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#push_bytes)

```rust
use dotrs::System::Net::WebSockets::{WebSocketCodec, WebSocketRole};
use dotrs::prelude::*;

fn feed_stream_chunk(codec: &mut WebSocketCodec, stream: &mut impl Read) -> IoResult<usize> {
    let mut buf = [0u8; 4096];
    let n = stream.read(&mut buf)?;
    if let Some(received) = buf.get(..n) {
        codec.push_bytes(received)?;
    }
    Ok(n)
}
```

## try_decode_message
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#try_decode_message)

```rust
use dotrs::System::Net::WebSockets::{WebSocketCodec, WebSocketRole};
use dotrs::prelude::*;

fn roundtrip_client_to_server() -> IoResult<Vec<WebSocketMessage>> {
    let client = WebSocketCodec::new(WebSocketRole::Client);
    let mut wire = Vec::new();
    client.encode_text("こんにちは", &mut wire)?;
    client.encode_binary(&[1, 2, 3, 4], &mut wire)?;

    let mut server = WebSocketCodec::new(WebSocketRole::Server);
    server.push_bytes(&wire)?;

    let mut messages = Vec::new();
    while let Some(msg) = server.try_decode_message()? {
        messages.push(msg);
    }
    Ok(messages)
}
```

## generate_websocket_key
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#generate_websocket_key)

```rust
use dotrs::System::Net::WebSockets::generate_websocket_key;
use dotrs::prelude::*;

fn create_client_handshake_key() -> IoResult<String> {
    generate_websocket_key()
}
```

## compute_websocket_accept
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#compute_websocket_accept)

```rust
use dotrs::System::Net::WebSockets::compute_websocket_accept;
use dotrs::prelude::*;

fn build_server_accept_header(client_key: &str) -> String {
    compute_websocket_accept(client_key)
}
```

## verify_websocket_accept
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#verify_websocket_accept)

```rust
use dotrs::System::Net::WebSockets::{
    compute_websocket_accept, generate_websocket_key, verify_websocket_accept,
};
use dotrs::prelude::*;

fn verify_handshake() -> IoResult<bool> {
    let key = generate_websocket_key()?;
    let accept = compute_websocket_accept(&key);
    Ok(verify_websocket_accept(&key, &accept))
}
```

## apply_mask
[仕様を見る](../../docs/System.Net.WebSockets/WebSocketCodec.md#apply_mask)

```rust
use dotrs::System::Net::WebSockets::apply_mask;

fn roundtrip_mask_inplace() -> bool {
    let mask_key = [0x12, 0x34, 0x56, 0x78];
    let original = *b"hello-websocket";
    let mut buf = original;

    // 1 回目の適用でマスク化し、同じ鍵での再適用で元の平文に戻る
    apply_mask(&mut buf, mask_key);
    let masked_differs = buf != original;
    apply_mask(&mut buf, mask_key);
    masked_differs && buf == original
}
```
