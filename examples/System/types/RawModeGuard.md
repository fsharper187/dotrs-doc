[サンプル集トップ](../../index.md) > [System](../index.md) > RawModeGuard ｜ [仕様リファレンスへ戻る](../../../docs/System/types/RawModeGuard.md)

# RawModeGuard コード例

## basic_usage

[仕様を見る](../../../docs/System/types/RawModeGuard.md)

```rust
use dotrs::prelude::*;
use dotrs::System::{KeyCode, KeyModifiers, RawModeGuard};

fn read_until_escape_in_raw_mode() -> IoResult<()> {
    if !Console::is_stdin_terminal() {
        Console::write_line("対話端末ではないため Raw モードをスキップします");
        return Ok(());
    }

    // ガードを保持している間のみ Raw モードが維持され、関数終了時に自動復元されます
    let _guard: RawModeGuard = Console::enable_raw_mode()?;
    loop {
        if let Some(ev) = Console::poll_key(TimeSpan::from_millis(200))? {
            if ev.code == KeyCode::Escape {
                break;
            }
            if ev.code == KeyCode::Char('c') && ev.modifiers.contains(KeyModifiers::CONTROL) {
                break;
            }
            Console::write_line(&format!("key={:?}, mods={:?}", ev.code, ev.modifiers));
        }
    }
    Ok(())
}
```
