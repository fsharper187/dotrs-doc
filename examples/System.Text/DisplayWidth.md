[サンプル集トップ](../index.md) > [System.Text](./index.md) > DisplayWidth ｜ [仕様リファレンスへ戻る](../../docs/System.Text/DisplayWidth.md)

# DisplayWidth コード例

## char_width

[仕様を見る](../../docs/System.Text/DisplayWidth.md#char_width)

```rust
use dotrs::System::Text::char_width;

fn check_chars() -> (usize, usize, usize, usize) {
    (
        char_width('A'),        // 1
        char_width('あ'),       // 2
        char_width('\u{3099}'), // 0 (結合濁点)
        char_width('○'),       // 1 (既定は Narrow)
    )
}
```

## char_width_cjk

[仕様を見る](../../docs/System.Text/DisplayWidth.md#char_width_cjk)

```rust
use dotrs::System::Text::char_width_cjk;

fn check_cjk_chars() -> (usize, usize, usize) {
    (
        char_width_cjk('○'), // 2
        char_width_cjk('①'), // 2
        char_width_cjk('─'), // 2
    )
}
```

## char_width_with

[仕様を見る](../../docs/System.Text/DisplayWidth.md#char_width_with)

```rust
use dotrs::prelude::AmbiguousWidth;
use dotrs::System::Text::char_width_with;

fn check_with_mode() -> (usize, usize) {
    let narrow = char_width_with('☆', AmbiguousWidth::Narrow); // 1
    let wide = char_width_with('☆', AmbiguousWidth::Wide);     // 2
    (narrow, wide)
}
```

## display_width

[仕様を見る](../../docs/System.Text/DisplayWidth.md#display_width)

```rust
use dotrs::System::Text::display_width;

fn measure_text() -> usize {
    display_width("ｱｲｳ全角ABC") // 3 + 4 + 3 = 10
}
```

## display_width_cjk

[仕様を見る](../../docs/System.Text/DisplayWidth.md#display_width_cjk)

```rust
use dotrs::System::Text::display_width_cjk;

fn measure_cjk_text() -> usize {
    display_width_cjk("○×△") // 6
}
```

## display_width_with

[仕様を見る](../../docs/System.Text/DisplayWidth.md#display_width_with)

```rust
use dotrs::prelude::AmbiguousWidth;
use dotrs::System::Text::display_width_with;

fn measure_combining() -> usize {
    display_width_with("か\u{3099}き\u{0301}!", AmbiguousWidth::Narrow) // 5
}
```

## truncate_by_width

[仕様を見る](../../docs/System.Text/DisplayWidth.md#truncate_by_width)

```rust
use dotrs::prelude::AmbiguousWidth;
use dotrs::System::Text::truncate_by_width;

fn fit_columns() -> (&'static str, &'static str, &'static str) {
    let s1 = truncate_by_width("あいう", 5, AmbiguousWidth::Narrow);       // "あい" (4列)
    let s2 = truncate_by_width("か\u{3099}き", 2, AmbiguousWidth::Narrow); // "か\u{3099}"
    let s3 = truncate_by_width("○△", 2, AmbiguousWidth::Wide);          // "○"
    (s1, s2, s3)
}
```
