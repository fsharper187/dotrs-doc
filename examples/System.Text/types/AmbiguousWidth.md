[サンプル集トップ](../../index.md) > [System.Text](../index.md) > AmbiguousWidth ｜ [仕様リファレンスへ戻る](../../../docs/System.Text/types/AmbiguousWidth.md)

# AmbiguousWidth コード例

## basic_usage

[仕様を見る](../../../docs/System.Text/types/AmbiguousWidth.md)

```rust
use dotrs::prelude::AmbiguousWidth;
use dotrs::System::Text::{display_width_with, truncate_by_width};

fn layout_columns(text: &str, cjk_terminal: bool) -> (usize, &str) {
    let mode = if cjk_terminal {
        AmbiguousWidth::Wide
    } else {
        AmbiguousWidth::default() // Narrow
    };

    let width = display_width_with(text, mode);
    let fitted = truncate_by_width(text, 4, mode);
    (width, fitted)
}
```
