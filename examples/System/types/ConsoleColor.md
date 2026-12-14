[サンプル集トップ](../../index.md) > [System](../index.md) > ConsoleColor ｜ [仕様リファレンスへ戻る](../../../docs/System/types/ConsoleColor.md)

# ConsoleColor コード例

## write_fg_ansi

[仕様を見る](../../../docs/System/types/ConsoleColor.md#write_fg_ansi)

```rust
use dotrs::prelude::*;

fn build_colored_label(text: &str) -> String {
    let mut out = String::new();
    ConsoleColor::BrightCyan.write_fg_ansi(&mut out);
    out.push_str(text);
    ConsoleColor::Default.write_fg_ansi(&mut out);
    out
}
```

## write_bg_ansi

[仕様を見る](../../../docs/System/types/ConsoleColor.md#write_bg_ansi)

```rust
use dotrs::prelude::*;

fn build_rgb_background_banner(text: &str) -> String {
    let mut out = String::new();
    ConsoleColor::Rgb(12, 34, 56).write_bg_ansi(&mut out);
    ConsoleColor::Ansi256(208).write_fg_ansi(&mut out);
    out.push_str(text);
    out.push_str("\x1b[0m");
    out
}
```
