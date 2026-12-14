[サンプル集トップ](../../index.md) > [System](../index.md) > KeyModifiers ｜ [仕様リファレンスへ戻る](../../../docs/System/types/KeyModifiers.md)

# KeyModifiers コード例

## contains

[仕様を見る](../../../docs/System/types/KeyModifiers.md#contains)

```rust
use dotrs::prelude::*;
use dotrs::System::KeyModifiers;

fn check_modifier_combo(mods: KeyModifiers) {
    let ctrl_shift = KeyModifiers::CONTROL | KeyModifiers::SHIFT;
    if mods.contains(ctrl_shift) {
        Console::write_line("Ctrl + Shift の同時押しです");
    } else if mods.contains(KeyModifiers::ALT) {
        Console::write_line("Alt 修飾が含まれています");
    }
}
```

## is_empty

[仕様を見る](../../../docs/System/types/KeyModifiers.md#is_empty)

```rust
use dotrs::prelude::*;
use dotrs::System::{KeyEvent, KeyModifiers};

fn handle_plain_key_only(ev: KeyEvent) {
    if ev.modifiers.is_empty() {
        Console::write_line(&format!("修飾なしキー: {:?}", ev.code));
    } else {
        let mut combined = ev.modifiers;
        combined &= KeyModifiers::SHIFT | KeyModifiers::CONTROL | KeyModifiers::ALT;
        Console::write_line(&format!("修飾付きビット: {}", combined.bits()));
    }
}
```

## bits

[仕様を見る](../../../docs/System/types/KeyModifiers.md#bits)

```rust
use dotrs::prelude::*;
use dotrs::System::KeyModifiers;

fn inspect_modifier_bits() {
    let mut mods = KeyModifiers::NONE;
    mods |= KeyModifiers::SHIFT;
    mods |= KeyModifiers::CONTROL;
    Console::write_line(&format!("bits = 0b{:03b}", mods.bits()));
}
```
