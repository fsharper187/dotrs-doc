[サンプル集トップ](../../index.md) > [System](../index.md) > KeyCode ｜ [仕様リファレンスへ戻る](../../../docs/System/types/KeyCode.md)

# KeyCode コード例

## basic_usage

[仕様を見る](../../../docs/System/types/KeyCode.md)

```rust
use dotrs::prelude::*;
use dotrs::System::{KeyCode, KeyEvent};

fn describe_key_event(ev: KeyEvent) {
    match ev.code {
        KeyCode::Char(ch) => Console::write_line(&format!("文字キー: '{ch}'")),
        KeyCode::Enter => Console::write_line("Enter キー"),
        KeyCode::Escape => Console::write_line("Escape キー"),
        KeyCode::Backspace => Console::write_line("Backspace キー"),
        KeyCode::Tab => Console::write_line("Tab キー"),
        KeyCode::BackTab => Console::write_line("Shift+Tab (BackTab)"),
        KeyCode::Delete => Console::write_line("Delete キー"),
        KeyCode::Insert => Console::write_line("Insert キー"),
        KeyCode::Home | KeyCode::End => Console::write_line("Home / End キー"),
        KeyCode::PageUp | KeyCode::PageDown => Console::write_line("PageUp / PageDown キー"),
        KeyCode::Up | KeyCode::Down | KeyCode::Left | KeyCode::Right => {
            Console::write_line(&format!("矢印キー: {:?}", ev.code));
        }
        KeyCode::F(n) => Console::write_line(&format!("ファンクションキー F{n}")),
    }
}
```
