[サンプル集トップ](../../index.md) > [System](../index.md) > MidpointRounding ｜ [仕様リファレンスへ戻る](../../../docs/System/types/MidpointRounding.md)

# MidpointRounding コード例

## basic_usage

[仕様を見る](../../../docs/System/types/MidpointRounding.md)

```rust
use dotrs::prelude::*;
use dotrs::System::{Math, MathF};

fn round_examples() -> Option<()> {
    let pos_half = Decimal::try_parse("2.5")?;
    let neg_half = Decimal::try_parse("-2.5")?;

    // Decimal での 5 種類の丸めモード比較
    let _d_even = pos_half.round_with_mode(0, MidpointRounding::ToEven); // 2
    let _d_away = pos_half.round_with_mode(0, MidpointRounding::AwayFromZero); // 3
    let _d_zero = neg_half.round_with_mode(0, MidpointRounding::ToZero); // -2
    let _d_floor = neg_half.round_with_mode(0, MidpointRounding::ToNegativeInfinity); // -3
    let _d_ceil = pos_half.round_with_mode(0, MidpointRounding::ToPositiveInfinity); // 3

    // Decimal 除算での丸め指定
    let two = Decimal::TWO;
    let three = Decimal::from_i64(3);
    let _div_trunc = two.checked_div_with_rounding(three, MidpointRounding::ToZero)?;

    // Default は ToEven
    let default_mode = MidpointRounding::default();

    // Math / MathF での利用
    let _f64_rounded = Math::round_with_mode(2.5, default_mode); // 2.0
    let _f32_rounded = MathF::round_with_mode(-2.5, MidpointRounding::AwayFromZero); // -3.0

    Some(())
}
```
