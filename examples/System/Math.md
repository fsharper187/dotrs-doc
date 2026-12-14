[サンプル集トップ](../index.md) > [System](./index.md) > Math ｜ [仕様リファレンスへ戻る](../../docs/System/Math.md)

# Math / MathF コード例

## math_abs

[仕様を見る](../../docs/System/Math.md#math_abs)

```rust
use dotrs::System::Math;

const ABS_CONST: f64 = Math::abs(-42.5);

fn run() {
    let _p = Math::abs(-3.5); // 3.5
    let _z = Math::abs(-0.0); // +0.0
    let _inf = Math::abs(f64::NEG_INFINITY); // +Infinity
    let _c = ABS_CONST; // 42.5
}
```

## math_copysign

[仕様を見る](../../docs/System/Math.md#math_copysign)

```rust
use dotrs::System::Math;

fn run() {
    let _a = Math::copysign(3.0, -0.0); // -3.0
    let _b = Math::copysign(-3.0, 0.0); // 3.0
    let _c = Math::copysign(5.5, -10.0); // -5.5
}
```

## math_signum

[仕様を見る](../../docs/System/Math.md#math_signum)

```rust
use dotrs::System::Math;

fn run() {
    let _pos = Math::signum(42.0); // 1.0
    let _neg = Math::signum(-42.0); // -1.0
    let _pos_zero = Math::signum(0.0); // 1.0
    let _neg_zero = Math::signum(-0.0); // -1.0
    let _nan = Math::signum(f64::NAN); // NaN
}
```

## math_trunc

[仕様を見る](../../docs/System/Math.md#math_trunc)

```rust
use dotrs::System::Math;

fn run() {
    let _a = Math::trunc(2.9); // 2.0
    let _b = Math::trunc(-2.9); // -2.0
    let _c = Math::trunc(-0.5); // -0.0
    let _d = Math::trunc(f64::INFINITY); // +Infinity
}
```

## math_floor

[仕様を見る](../../docs/System/Math.md#math_floor)

```rust
use dotrs::System::Math;

fn run() {
    let _a = Math::floor(2.9); // 2.0
    let _b = Math::floor(-2.1); // -3.0
    let _c = Math::floor(-0.0); // -0.0
}
```

## math_ceil

[仕様を見る](../../docs/System/Math.md#math_ceil)

```rust
use dotrs::System::Math;

fn run() {
    let _a = Math::ceil(2.1); // 3.0
    let _b = Math::ceil(-0.5); // -0.0
    let _c = Math::ceil(-2.9); // -2.0
}
```

## math_round

[仕様を見る](../../docs/System/Math.md#math_round)

```rust
use dotrs::System::Math;

const ROUND_HALF_EVEN: f64 = Math::round(2.5);

fn run() {
    let just_below_half = f64::from_bits(0x3FDF_FFFF_FFFF_FFFF); // 0.49999999999999994
    let _r0 = Math::round(0.5); // 0.0
    let _r1 = Math::round(1.5); // 2.0
    let _r2 = ROUND_HALF_EVEN; // 2.0
    let _r3 = Math::round(3.5); // 4.0
    let _no_double_round = Math::round(just_below_half); // 0.0
}
```

## math_round_away_from_zero

[仕様を見る](../../docs/System/Math.md#math_round_away_from_zero)

```rust
use dotrs::System::Math;

fn run() {
    let _a = Math::round_away_from_zero(0.5); // 1.0
    let _b = Math::round_away_from_zero(-0.5); // -1.0
    let _c = Math::round_away_from_zero(2.5); // 3.0
    let _d = Math::round_away_from_zero(-2.5); // -3.0
}
```

## math_round_with_mode

[仕様を見る](../../docs/System/Math.md#math_round_with_mode)

```rust
use dotrs::prelude::MidpointRounding;
use dotrs::System::Math;

fn run() {
    let _a = Math::round_with_mode(2.5, MidpointRounding::ToEven); // 2.0
    let _b = Math::round_with_mode(2.5, MidpointRounding::AwayFromZero); // 3.0
    let _c = Math::round_with_mode(2.5, MidpointRounding::ToZero); // 2.0
    let _d = Math::round_with_mode(-2.5, MidpointRounding::ToNegativeInfinity); // -3.0
    let _e = Math::round_with_mode(2.1, MidpointRounding::ToPositiveInfinity); // 3.0
}
```

## math_fract

[仕様を見る](../../docs/System/Math.md#math_fract)

```rust
use dotrs::System::Math;

fn run() {
    let _pos = Math::fract(3.25); // 0.25
    let _neg = Math::fract(-3.25); // -0.25
    let _inf = Math::fract(f64::INFINITY); // NaN
}
```

## math_sqrt

[仕様を見る](../../docs/System/Math.md#math_sqrt)

```rust
use dotrs::System::Math;

const SQRT_2: f64 = Math::sqrt(2.0);

fn run() {
    let _s2 = SQRT_2; // Math::SQRT_2 とビット一致
    let _s9 = Math::sqrt(9.0); // 3.0
    let _neg = Math::sqrt(-1.0); // NaN
    let _subnormal = Math::sqrt(1.0e-310);
}
```

## mathf_abs

[仕様を見る](../../docs/System/Math.md#mathf_abs)

```rust
use dotrs::System::MathF;

fn run() {
    let _a = MathF::abs(-3.5_f32); // 3.5
    let _z = MathF::abs(-0.0_f32); // +0.0
}
```

## mathf_copysign

[仕様を見る](../../docs/System/Math.md#mathf_copysign)

```rust
use dotrs::System::MathF;

fn run() {
    let _a = MathF::copysign(3.0_f32, -0.0_f32); // -3.0
    let _b = MathF::copysign(-3.0_f32, 0.0_f32); // 3.0
}
```

## mathf_signum

[仕様を見る](../../docs/System/Math.md#mathf_signum)

```rust
use dotrs::System::MathF;

fn run() {
    let _pos = MathF::signum(0.0_f32); // 1.0
    let _neg = MathF::signum(-0.0_f32); // -1.0
    let _nan = MathF::signum(f32::NAN); // NaN
}
```

## mathf_trunc

[仕様を見る](../../docs/System/Math.md#mathf_trunc)

```rust
use dotrs::System::MathF;

fn run() {
    let _a = MathF::trunc(2.9_f32); // 2.0
    let _b = MathF::trunc(-0.5_f32); // -0.0
}
```

## mathf_floor

[仕様を見る](../../docs/System/Math.md#mathf_floor)

```rust
use dotrs::System::MathF;

fn run() {
    let _a = MathF::floor(2.9_f32); // 2.0
    let _b = MathF::floor(-1.25_f32); // -2.0
}
```

## mathf_ceil

[仕様を見る](../../docs/System/Math.md#mathf_ceil)

```rust
use dotrs::System::MathF;

fn run() {
    let _a = MathF::ceil(2.1_f32); // 3.0
    let _b = MathF::ceil(-0.5_f32); // -0.0
}
```

## mathf_round

[仕様を見る](../../docs/System/Math.md#mathf_round)

```rust
use dotrs::System::MathF;

fn run() {
    let just_below_half = f32::from_bits(0x3EFF_FFFF); // 0.49999997f32
    let _a = MathF::round(2.5_f32); // 2.0
    let _b = MathF::round(3.5_f32); // 4.0
    let _c = MathF::round(just_below_half); // 0.0
}
```

## mathf_round_away_from_zero

[仕様を見る](../../docs/System/Math.md#mathf_round_away_from_zero)

```rust
use dotrs::System::MathF;

fn run() {
    let _a = MathF::round_away_from_zero(2.5_f32); // 3.0
    let _b = MathF::round_away_from_zero(-2.5_f32); // -3.0
}
```

## mathf_round_with_mode

[仕様を見る](../../docs/System/Math.md#mathf_round_with_mode)

```rust
use dotrs::prelude::MidpointRounding;
use dotrs::System::MathF;

fn run() {
    let _a = MathF::round_with_mode(2.5_f32, MidpointRounding::AwayFromZero); // 3.0
    let _b = MathF::round_with_mode(-2.5_f32, MidpointRounding::ToZero); // -2.0
}
```

## mathf_fract

[仕様を見る](../../docs/System/Math.md#mathf_fract)

```rust
use dotrs::System::MathF;

fn run() {
    let _pos = MathF::fract(3.25_f32); // 0.25
    let _neg = MathF::fract(-3.25_f32); // -0.25
}
```

## mathf_sqrt

[仕様を見る](../../docs/System/Math.md#mathf_sqrt)

```rust
use dotrs::System::MathF;

const SQRT_2_F32: f32 = MathF::sqrt(2.0_f32);

fn run() {
    let _s2 = SQRT_2_F32; // MathF::SQRT_2 とビット一致
    let _neg = MathF::sqrt(-1.0_f32); // NaN
    let _subnormal = MathF::sqrt(f32::from_bits(1));
}
```
