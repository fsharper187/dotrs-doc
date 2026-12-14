[サンプル集トップ](../../index.md) > [System](../index.md) > KeyEvent ｜ [仕様リファレンスへ戻る](../../../docs/System/types/KeyEvent.md)

# KeyEvent コード例

## new

[仕様を見る](../../../docs/System/types/KeyEvent.md#new)

```rust
use dotrs::prelude::*;
use dotrs::System::{KeyCode, KeyEvent, KeyModifiers};

const QUIT_SHORTCUT: KeyEvent = KeyEvent::new(KeyCode::Char('q'), KeyModifiers::CONTROL);

fn match_key_event(ev: KeyEvent) {
    if ev == QUIT_SHORTCUT {
        Console::write_line("Ctrl+Q が入力されました");
    }
}
```

## parse_ansi_sequence

[仕様を見る](../../../docs/System/types/KeyEvent.md#parse_ansi_sequence)

```rust
use dotrs::prelude::*;
use dotrs::System::KeyEvent;

fn decode_all_ansi_events(mut input: &[u8]) {
    while !input.is_empty() {
        let Some((ev, consumed)) = KeyEvent::parse_ansi_sequence(input) else {
            Console::write_line("不完全または未対応の入力シーケンスです");
            break;
        };
        Console::write_line(&format!(
            "code={:?}, modifiers={:?}, bytes={consumed}",
            ev.code, ev.modifiers
        ));
        let Some(rest) = input.get(consumed..) else {
            break;
        };
        input = rest;
    }
}
```
