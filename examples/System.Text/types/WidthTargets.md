[サンプル集トップ](../../index.md) > [System.Text](../index.md) > WidthTargets ｜ [仕様リファレンスへ戻る](../../../docs/System.Text/types/WidthTargets.md)

# WidthTargets コード例

## contains

[仕様を見る](../../../docs/System.Text/types/WidthTargets.md#contains)

```rust
use dotrs::prelude::{String, WidthTargets};

fn check_flags() -> bool {
    let targets = WidthTargets::ALPHA | WidthTargets::SPACE;
    targets.contains(WidthTargets::UPPER_ALPHA | WidthTargets::LOWER_ALPHA)
        && !targets.contains(WidthTargets::DIGITS)
}
```

## union

[仕様を見る](../../../docs/System.Text/types/WidthTargets.md#union)

```rust
use dotrs::prelude::{String, WidthTargets};
use dotrs::System::Text::to_fullwidth_with;

const MY_TARGETS: WidthTargets = WidthTargets::UPPER_ALPHA.union(WidthTargets::DIGITS);

fn format_upper_and_digits(text: &str) -> String {
    to_fullwidth_with(text, MY_TARGETS)
}
```

## intersection

[仕様を見る](../../../docs/System.Text/types/WidthTargets.md#intersection)

```rust
use dotrs::prelude::{String, WidthTargets};

fn common_flags() -> WidthTargets {
    let a = WidthTargets::ASCII;
    let b = WidthTargets::ALPHANUMERIC | WidthTargets::KATAKANA;
    a.intersection(b) // WidthTargets::ALPHANUMERIC
}
```

## without

[仕様を見る](../../../docs/System.Text/types/WidthTargets.md#without)

```rust
use dotrs::prelude::{String, WidthTargets};
use dotrs::System::Text::to_halfwidth_with;

const ASCII_EXCEPT_SPACE: WidthTargets = WidthTargets::ASCII.without(WidthTargets::SPACE);

fn halfwidth_keep_full_space(text: &str) -> String {
    to_halfwidth_with(text, ASCII_EXCEPT_SPACE)
}
```

## is_empty

[仕様を見る](../../../docs/System.Text/types/WidthTargets.md#is_empty)

```rust
use dotrs::prelude::{String, WidthTargets};

fn check_empty() -> (bool, bool) {
    let none = WidthTargets::NONE;
    let cleared = WidthTargets::DIGITS - WidthTargets::DIGITS;
    (none.is_empty(), cleared.is_empty()) // (true, true)
}
```

## bits

[仕様を見る](../../../docs/System.Text/types/WidthTargets.md#bits)

```rust
use dotrs::prelude::{String, WidthTargets};

fn inspect_bits() -> u32 {
    let flags = WidthTargets::UPPER_ALPHA | WidthTargets::DIGITS;
    flags.bits() // 0b101 = 5
}
```
