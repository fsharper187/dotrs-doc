[サンプル集トップ](../../index.md) > [System.Net.WebSockets](../index.md) > WebSocketCloseStatus ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.WebSockets/types/WebSocketCloseStatus.md)

# WebSocketCloseStatus コード例

`WebSocketCloseStatus` の各メソッドを使用するコンパイル可能な Panic-Free コード例です（`feature = "ws"` が必要です）。

## from_u16
[仕様を見る](../../../docs/System.Net.WebSockets/types/WebSocketCloseStatus.md#from_u16)

```rust
use dotrs::prelude::*;

fn parse_close_code(code: u16) -> WebSocketCloseStatus {
    match WebSocketCloseStatus::from_u16(code) {
        WebSocketCloseStatus::NormalClosure => WebSocketCloseStatus::NormalClosure,
        WebSocketCloseStatus::Custom(c) if c >= 4000 => WebSocketCloseStatus::Custom(c),
        other => other,
    }
}
```

## as_u16
[仕様を見る](../../../docs/System.Net.WebSockets/types/WebSocketCloseStatus.md#as_u16)

```rust
use dotrs::prelude::*;

fn format_close_status(status: WebSocketCloseStatus) -> String {
    let code: u16 = status.as_u16();
    format!("WebSocket Close Code: {code}")
}
```

## is_valid_wire_code
[仕様を見る](../../../docs/System.Net.WebSockets/types/WebSocketCloseStatus.md#is_valid_wire_code)

```rust
use dotrs::prelude::*;

fn check_raw_close_code(raw: u16) -> bool {
    // 1000..=1003, 1007..=1011, 3000..=4999 のみ true（1005 や 1006 は false）
    WebSocketCloseStatus::is_valid_wire_code(raw)
}
```

## is_valid_on_wire
[仕様を見る](../../../docs/System.Net.WebSockets/types/WebSocketCloseStatus.md#is_valid_on_wire)

```rust
use dotrs::prelude::*;

fn select_sendable_status(status: WebSocketCloseStatus) -> WebSocketCloseStatus {
    if status.is_valid_on_wire() {
        status
    } else {
        WebSocketCloseStatus::NormalClosure
    }
}
```
