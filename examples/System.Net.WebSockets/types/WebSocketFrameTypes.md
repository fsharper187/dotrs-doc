[サンプル集トップ](../../index.md) > [System.Net.WebSockets](../index.md) > WebSocketFrameTypes ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.WebSockets/types/WebSocketFrameTypes.md)

# WebSocketFrameTypes コード例

`WebSocketFrameOptions`・`WebSocketOpcode`・`WebSocketRole` のコンパイル可能な Panic-Free コード例です（`feature = "ws"` が必要です）。

## websocketframeoptions_new
[仕様を見る](../../../docs/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketframeoptions_new)

```rust
use dotrs::System::Net::WebSockets::{WebSocketCodec, WebSocketFrameOptions, WebSocketRole};

fn build_default_codec() -> WebSocketCodec {
    let opts = WebSocketFrameOptions::new();
    WebSocketCodec::with_options(WebSocketRole::Client, opts)
}
```

## websocketframeoptions_with_max_frame_payload_bytes
[仕様を見る](../../../docs/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketframeoptions_with_max_frame_payload_bytes)

```rust
use dotrs::System::Net::WebSockets::WebSocketFrameOptions;

fn limit_frame_size() -> WebSocketFrameOptions {
    WebSocketFrameOptions::new().with_max_frame_payload_bytes(64 * 1024)
}
```

## websocketframeoptions_with_max_message_bytes
[仕様を見る](../../../docs/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketframeoptions_with_max_message_bytes)

```rust
use dotrs::System::Net::WebSockets::WebSocketFrameOptions;

fn limit_frame_and_message_size() -> WebSocketFrameOptions {
    WebSocketFrameOptions::new()
        .with_max_frame_payload_bytes(64 * 1024)
        .with_max_message_bytes(512 * 1024)
}
```

## websocketopcode_from_u8
[仕様を見る](../../../docs/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketopcode_from_u8)

```rust
use dotrs::System::Net::WebSockets::WebSocketOpcode;

fn parse_first_header_byte(b0: u8) -> Option<WebSocketOpcode> {
    WebSocketOpcode::from_u8(b0 & 0x0F)
}
```

## websocketopcode_as_u8
[仕様を見る](../../../docs/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketopcode_as_u8)

```rust
use dotrs::System::Net::WebSockets::WebSocketOpcode;

fn build_final_frame_header_byte(opcode: WebSocketOpcode) -> u8 {
    0x80 | opcode.as_u8()
}
```

## websocketopcode_is_control
[仕様を見る](../../../docs/System.Net.WebSockets/types/WebSocketFrameTypes.md#websocketopcode_is_control)

```rust
use dotrs::System::Net::WebSockets::WebSocketOpcode;

fn validate_fin_flag(fin: bool, opcode: WebSocketOpcode) -> bool {
    // RFC 6455: コントロールフレームは必ず FIN = true でなければならない
    !opcode.is_control() || fin
}
```

## basic_usage
[仕様を見る](../../../docs/System.Net.WebSockets/types/WebSocketFrameTypes.md)

```rust
use dotrs::System::Net::WebSockets::{WebSocketCodec, WebSocketFrameOptions, WebSocketRole};

fn create_codecs_for_both_sides() -> (WebSocketCodec, WebSocketCodec) {
    let opts = WebSocketFrameOptions::new()
        .with_max_frame_payload_bytes(1024 * 1024)
        .with_max_message_bytes(4 * 1024 * 1024);
    let client_codec = WebSocketCodec::with_options(WebSocketRole::Client, opts);
    let server_codec = WebSocketCodec::with_options(WebSocketRole::Server, opts);
    (client_codec, server_codec)
}
```
