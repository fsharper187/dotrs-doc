[サンプル集トップ](../index.md) > [System](./index.md) > Math ｜ [仕様リファレンスへ戻る](../../docs/System/Math.md)

# Math コード例

倍精度浮動小数点数（`f64`）向け数学関数群 `dotrs::System::Math` の全 63 メソッドのコード例です。単精度（`f32`）の例は [`MathF`](./MathF.md) を参照してください。

## abs

[仕様を見る](../../docs/System/Math.md#abs)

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

## copysign

[仕様を見る](../../docs/System/Math.md#copysign)

```rust
use dotrs::System::Math;

const NEG_THREE: f64 = Math::copysign(3.0, -0.0);

fn run() {
    let _a = NEG_THREE; // -3.0
    let _b = Math::copysign(-3.0, 0.0); // 3.0
    let _c = Math::copysign(5.5, -10.0); // -5.5
}
```

## copy_sign

[仕様を見る](../../docs/System/Math.md#copy_sign)

```rust
use dotrs::System::Math;

fn run() {
    let _a = Math::copy_sign(3.0, -0.0); // -3.0
    let _b = Math::copy_sign(-5.0, 0.0); // 5.0
    let _c = Math::copy_sign(2.5, -1.0); // -2.5
}
```

## signum

[仕様を見る](../../docs/System/Math.md#signum)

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

## trunc

[仕様を見る](../../docs/System/Math.md#trunc)

```rust
use dotrs::System::Math;

fn run() {
    let _a = Math::trunc(2.9); // 2.0
    let _b = Math::trunc(-2.9); // -2.0
    let _c = Math::trunc(-0.5); // -0.0
    let _d = Math::trunc(f64::INFINITY); // +Infinity
}
```

## floor

[仕様を見る](../../docs/System/Math.md#floor)

```rust
use dotrs::System::Math;

fn run() {
    let _a = Math::floor(2.9); // 2.0
    let _b = Math::floor(-2.1); // -3.0
    let _c = Math::floor(-0.0); // -0.0
}
```

## ceil

[仕様を見る](../../docs/System/Math.md#ceil)

```rust
use dotrs::System::Math;

fn run() {
    let _a = Math::ceil(2.1); // 3.0
    let _b = Math::ceil(-0.5); // -0.0
    let _c = Math::ceil(-2.9); // -2.0
}
```

## round

[仕様を見る](../../docs/System/Math.md#round)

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

## round_away_from_zero

[仕様を見る](../../docs/System/Math.md#round_away_from_zero)

```rust
use dotrs::System::Math;

fn run() {
    let _a = Math::round_away_from_zero(0.5); // 1.0
    let _b = Math::round_away_from_zero(-0.5); // -1.0
    let _c = Math::round_away_from_zero(2.5); // 3.0
    let _d = Math::round_away_from_zero(-2.5); // -3.0
}
```

## round_with_mode

[仕様を見る](../../docs/System/Math.md#round_with_mode)

```rust
use dotrs::System::{Math, MidpointRounding};

fn run() {
    let _a = Math::round_with_mode(2.5, MidpointRounding::ToEven); // 2.0
    let _b = Math::round_with_mode(2.5, MidpointRounding::AwayFromZero); // 3.0
    let _c = Math::round_with_mode(2.5, MidpointRounding::ToZero); // 2.0
    let _d = Math::round_with_mode(-2.5, MidpointRounding::ToNegativeInfinity); // -3.0
    let _e = Math::round_with_mode(2.1, MidpointRounding::ToPositiveInfinity); // 3.0
}
```

## fract

[仕様を見る](../../docs/System/Math.md#fract)

```rust
use dotrs::System::Math;

fn run() {
    let _pos = Math::fract(3.25); // 0.25
    let _neg = Math::fract(-3.25); // -0.25
    let _inf = Math::fract(f64::INFINITY); // NaN
}
```

## sqrt

[仕様を見る](../../docs/System/Math.md#sqrt)

```rust
use dotrs::System::Math;

const SQRT_2: f64 = Math::sqrt(2.0);

fn run() {
    let _s2 = SQRT_2; // Math::SQRT_2 とビット一致
    let _s9 = Math::sqrt(9.0); // 3.0
    let _neg = Math::sqrt(-1.0); // NaN
    let _subnormal = Math::sqrt(f64::from_bits(1)); // 2^-537
}
```

## fused_multiply_add

[仕様を見る](../../docs/System/Math.md#fused_multiply_add)

```rust
use dotrs::System::Math;

const EXACT_BASIC: f64 = Math::fused_multiply_add(2.0, 3.0, 4.0);

fn run() {
    let eps = f64::from_bits(0x3CB0_0000_0000_0000); // 2^-52
    let a = 1.0 + eps;
    let _basic = EXACT_BASIC; // 10.0
    let _exact_tail = Math::fused_multiply_add(a, a, -(1.0 + 2.0 * eps)); // 2^-104
    let _nan = Math::fused_multiply_add(f64::INFINITY, 0.0, 1.0); // NaN
}
```

## fma

[仕様を見る](../../docs/System/Math.md#fma)

```rust
use dotrs::System::Math;

fn run() {
    let eps = f64::from_bits(0x3CB0_0000_0000_0000); // 2^-52
    let a = 1.0 + eps;
    let _exact_rem = Math::fma(a, a, -(1.0 + 2.0 * eps)); // 2^-104 (0 ULP)

    let min_sub = f64::from_bits(1);
    let _sub_even = Math::fma(min_sub, 0.5, min_sub); // f64::from_bits(2)
    let _cancel = Math::fma(3.0, 2.0, -6.0); // +0.0
}
```

## bit_increment

[仕様を見る](../../docs/System/Math.md#bit_increment)

```rust
use dotrs::System::Math;

fn run() {
    let _from_zero = Math::bit_increment(0.0); // f64::from_bits(1)
    let _from_neg_zero = Math::bit_increment(-0.0); // f64::from_bits(1)
    let _from_max = Math::bit_increment(f64::MAX); // +Infinity
    let _from_neg_inf = Math::bit_increment(f64::NEG_INFINITY); // f64::MIN
}
```

## bit_decrement

[仕様を見る](../../docs/System/Math.md#bit_decrement)

```rust
use dotrs::System::Math;

fn run() {
    let _from_zero = Math::bit_decrement(0.0); // -f64::from_bits(1)
    let _from_neg_zero = Math::bit_decrement(-0.0); // -f64::from_bits(1)
    let _from_min = Math::bit_decrement(f64::MIN); // -Infinity
    let _from_pos_inf = Math::bit_decrement(f64::INFINITY); // f64::MAX
}
```

## ilog_b

[仕様を見る](../../docs/System/Math.md#ilog_b)

```rust
use dotrs::System::Math;

fn run() {
    let _one = Math::ilog_b(1.0); // 0
    let _eight = Math::ilog_b(8.0); // 3
    let _min_sub = Math::ilog_b(f64::from_bits(1)); // -1074
    let _zero = Math::ilog_b(0.0); // i32::MIN
    let _inf = Math::ilog_b(f64::INFINITY); // i32::MAX
    let _nan = Math::ilog_b(f64::NAN); // i32::MAX
}
```

## scale_b

[仕様を見る](../../docs/System/Math.md#scale_b)

```rust
use dotrs::System::Math;

const SCALED: f64 = Math::scale_b(1.5, 4);

fn run() {
    let _s = SCALED; // 24.0
    let _min_sub = Math::scale_b(1.0, -1074); // f64::from_bits(1)
    let _neg_zero = Math::scale_b(-0.0, 100); // -0.0
    let _ovf = Math::scale_b(1.0, 2000); // +Infinity
}
```

## ieee_remainder

[仕様を見る](../../docs/System/Math.md#ieee_remainder)

```rust
use dotrs::System::Math;

fn run() {
    let _r1 = Math::ieee_remainder(3.0, 2.0); // -1.0 (商 2 に丸め)
    let _r2 = Math::ieee_remainder(5.0, 2.0); // 1.0 (商 2 に丸め)
    let _r3 = Math::ieee_remainder(0.5, 1.0); // 0.5 (商 0 は偶数)
    let _r4 = Math::ieee_remainder(1.5, 1.0); // -0.5 (商 2 は偶数)
    let _nz = Math::ieee_remainder(-4.0, 2.0); // -0.0
    let _nan = Math::ieee_remainder(2.0, 0.0); // NaN
}
```

## min

[仕様を見る](../../docs/System/Math.md#min)

```rust
use dotrs::System::Math;

fn run() {
    let _a = Math::min(3.5, 2.0); // 2.0
    let _z = Math::min(-0.0, 0.0); // -0.0
    let _nan = Math::min(1.0, f64::NAN); // NaN
}
```

## max

[仕様を見る](../../docs/System/Math.md#max)

```rust
use dotrs::System::Math;

fn run() {
    let _a = Math::max(3.5, 2.0); // 3.5
    let _z = Math::max(-0.0, 0.0); // +0.0
    let _nan = Math::max(f64::NAN, 1.0); // NaN
}
```

## min_magnitude

[仕様を見る](../../docs/System/Math.md#min_magnitude)

```rust
use dotrs::System::Math;

fn run() {
    let _a = Math::min_magnitude(-1.0, 2.0); // -1.0
    let _b = Math::min_magnitude(-2.0, 2.0); // -2.0 (同絶対値時は負を優先)
    let _nan = Math::min_magnitude(1.0, f64::NAN); // NaN
}
```

## max_magnitude

[仕様を見る](../../docs/System/Math.md#max_magnitude)

```rust
use dotrs::System::Math;

fn run() {
    let _a = Math::max_magnitude(-3.0, 2.0); // -3.0
    let _b = Math::max_magnitude(-2.0, 2.0); // 2.0 (同絶対値時は正を優先)
    let _nan = Math::max_magnitude(f64::NAN, 2.0); // NaN
}
```

## try_clamp

[仕様を見る](../../docs/System/Math.md#try_clamp)

```rust
use dotrs::System::{Math, MathError, MathErrorKind};

fn clamp_safe(value: f64, min: f64, max: f64) -> Result<f64, MathError> {
    Math::try_clamp(value, min, max)
}

fn run() {
    if let Ok(v) = clamp_safe(5.0, 0.0, 3.0) {
        let _clamped = v; // 3.0
    }
    if let Err(err) = clamp_safe(1.0, 5.0, 2.0) {
        let _is_invalid = err.kind() == MathErrorKind::InvalidRange; // true
    }
}
```

## clamp

[仕様を見る](../../docs/System/Math.md#clamp)

```rust
use dotrs::System::Math;

fn run() {
    let _hi = Math::clamp(5.0, 0.0, 3.0); // 3.0
    let _lo = Math::clamp(-1.0, 0.0, 3.0); // 0.0
    let _in_range = Math::clamp(1.5, 0.0, 3.0); // 1.5
    let _bad_range = Math::clamp(1.0, 5.0, 2.0); // NaN
}
```

## div_rem_i32

[仕様を見る](../../docs/System/Math.md#div_rem_i32)

```rust
use dotrs::System::{Math, MathErrorKind};

fn run() {
    if let Ok((q, r)) = Math::div_rem_i32(7, 3) {
        let _pair = (q, r); // (2, 1)
    }
    if let Err(err) = Math::div_rem_i32(7, 0) {
        let _is_zero = err.kind() == MathErrorKind::DivideByZero; // true
    }
    if let Err(err) = Math::div_rem_i32(i32::MIN, -1) {
        let _is_ovf = err.kind() == MathErrorKind::Overflow; // true
    }
}
```

## div_rem_i64

[仕様を見る](../../docs/System/Math.md#div_rem_i64)

```rust
use dotrs::System::{Math, MathError};

fn run() -> Result<(), MathError> {
    let (q, r) = Math::div_rem_i64(-100, 30)?;
    let _pair = (q, r); // (-3, -10)

    if let Err(err) = Math::div_rem_i64(i64::MIN, -1) {
        let _msg = err.message(); // "64ビット整数除算がオーバーフローしました"
    }
    Ok(())
}
```

## div_rem_i128

[仕様を見る](../../docs/System/Math.md#div_rem_i128)

```rust
use dotrs::System::{Math, MathErrorKind};

fn run() {
    if let Ok((q, r)) = Math::div_rem_i128(1000, 7) {
        let _pair = (q, r); // (142, 6)
    }
    if let Err(err) = Math::div_rem_i128(i128::MIN, -1) {
        let _is_ovf = err.kind() == MathErrorKind::Overflow; // true
    }
}
```

## big_mul

[仕様を見る](../../docs/System/Math.md#big_mul)

```rust
use dotrs::System::Math;

const WIDE_PROD: i128 = Math::big_mul(i64::MAX, 2);

fn run() {
    let _p = WIDE_PROD; // (i64::MAX as i128) * 2
    let _min_sq = Math::big_mul(i64::MIN, i64::MIN);
}
```

## big_mul_u64

[仕様を見る](../../docs/System/Math.md#big_mul_u64)

```rust
use dotrs::System::Math;

const MAX_SQ: u128 = Math::big_mul_u64(u64::MAX, u64::MAX);

fn run() {
    let _p = MAX_SQ; // u64::MAX * u64::MAX をオーバーフローなしで保持
    let _q = Math::big_mul_u64(1_000_000_000_000, 2_000_000_000_000);
}
```

## gcd_u64

[仕様を見る](../../docs/System/Math.md#gcd_u64)

```rust
use dotrs::System::Math;

const GCD_VAL: u64 = Math::gcd_u64(48, 18);

fn run() {
    let _g = GCD_VAL; // 6
    let _z = Math::gcd_u64(0, 15); // 15
    let _zz = Math::gcd_u64(0, 0); // 0
}
```

## lcm_u64

[仕様を見る](../../docs/System/Math.md#lcm_u64)

```rust
use dotrs::System::Math;

fn run() {
    if let Some(v) = Math::lcm_u64(12, 18) {
        let _lcm = v; // 36
    }
    let _zero = Math::lcm_u64(0, 25); // Some(0)
    let _overflow = Math::lcm_u64(u64::MAX, u64::MAX - 1); // None
}
```

## sin

[仕様を見る](../../docs/System/Math.md#sin)

```rust
use dotrs::System::Math;

fn run() {
    let _s = Math::sin(Math::PI / 6.0); // 約 0.5
    let _nz = Math::sin(-0.0); // -0.0
    let _large = Math::sin(1e22); // Payne-Hanek 区間縮小により高精度
    let _nan = Math::sin(f64::INFINITY); // NaN
}
```

## cos

[仕様を見る](../../docs/System/Math.md#cos)

```rust
use dotrs::System::Math;

fn run() {
    let _c = Math::cos(Math::PI / 3.0); // 約 0.5
    let _zero = Math::cos(0.0); // 1.0
    let _large = Math::cos(1e22); // Payne-Hanek 区間縮小により高精度
    let _nan = Math::cos(f64::INFINITY); // NaN
}
```

## sin_cos

[仕様を見る](../../docs/System/Math.md#sin_cos)

```rust
use dotrs::System::Math;

fn run() {
    let (s, c) = Math::sin_cos(Math::FRAC_PI_4);
    let _unit = s * s + c * c; // 約 1.0

    let (ls, lc) = Math::sin_cos(f64::MAX);
    let _large_unit = ls * ls + lc * lc; // 約 1.0
}
```

## tan

[仕様を見る](../../docs/System/Math.md#tan)

```rust
use dotrs::System::Math;

fn run() {
    let _t = Math::tan(Math::FRAC_PI_4); // 約 1.0
    let _nz = Math::tan(-0.0); // -0.0
    let _nan = Math::tan(f64::INFINITY); // NaN
}
```

## sin_pi

[仕様を見る](../../docs/System/Math.md#sin_pi)

```rust
use dotrs::System::Math;

fn run() {
    let _half = Math::sin_pi(0.5); // 1.0
    let _one = Math::sin_pi(1.0); // +0.0 (厳密)
    let _neg_one = Math::sin_pi(-1.0); // -0.0 (厳密)
    let _nz = Math::sin_pi(-0.0); // -0.0
}
```

## cos_pi

[仕様を見る](../../docs/System/Math.md#cos_pi)

```rust
use dotrs::System::Math;

fn run() {
    let _zero = Math::cos_pi(0.0); // 1.0
    let _half = Math::cos_pi(0.5); // +0.0 (厳密)
    let _one = Math::cos_pi(1.0); // -1.0
    let _nan = Math::cos_pi(f64::INFINITY); // NaN
}
```

## tan_pi

[仕様を見る](../../docs/System/Math.md#tan_pi)

```rust
use dotrs::System::Math;

fn run() {
    let _pos_inf = Math::tan_pi(0.5); // +Infinity
    let _neg_inf = Math::tan_pi(1.5); // -Infinity
    let _neg_zero = Math::tan_pi(1.0); // -0.0
    let _pos_zero = Math::tan_pi(2.0); // +0.0
}
```

## asin

[仕様を見る](../../docs/System/Math.md#asin)

```rust
use dotrs::System::Math;

fn run() {
    let _a = Math::asin(0.5); // 約 π/6
    let _one = Math::asin(1.0); // Math::FRAC_PI_2
    let _nz = Math::asin(-0.0); // -0.0
    let _out = Math::asin(1.1); // NaN
}
```

## acos

[仕様を見る](../../docs/System/Math.md#acos)

```rust
use dotrs::System::Math;

fn run() {
    let _one = Math::acos(1.0); // 0.0
    let _neg_one = Math::acos(-1.0); // Math::PI
    let _zero = Math::acos(0.0); // Math::FRAC_PI_2
    let _out = Math::acos(-1.1); // NaN
}
```

## atan

[仕様を見る](../../docs/System/Math.md#atan)

```rust
use dotrs::System::Math;

fn run() {
    let _a = Math::atan(1.0); // 約 Math::FRAC_PI_4
    let _nz = Math::atan(-0.0); // -0.0
    let _pos_inf = Math::atan(f64::INFINITY); // Math::FRAC_PI_2
    let _neg_inf = Math::atan(f64::NEG_INFINITY); // -Math::FRAC_PI_2
}
```

## atan2

[仕様を見る](../../docs/System/Math.md#atan2)

```rust
use dotrs::System::Math;

fn run() {
    let _q1 = Math::atan2(1.0, 1.0); // 約 Math::FRAC_PI_4
    let _zz = Math::atan2(0.0, 0.0); // +0.0
    let _nz_z = Math::atan2(-0.0, 0.0); // -0.0
    let _z_nz = Math::atan2(0.0, -0.0); // Math::PI
    let _nz_nz = Math::atan2(-0.0, -0.0); // -Math::PI
    let _inf = Math::atan2(f64::INFINITY, f64::NEG_INFINITY); // 約 3 * Math::FRAC_PI_4
}
```

## exp

[仕様を見る](../../docs/System/Math.md#exp)

```rust
use dotrs::System::Math;

fn run() {
    let _zero = Math::exp(0.0); // 1.0
    let _one = Math::exp(1.0); // 約 Math::E
    let _ovf = Math::exp(1000.0); // +Infinity
    let _udf = Math::exp(-1000.0); // +0.0
}
```

## exp2

[仕様を見る](../../docs/System/Math.md#exp2)

```rust
use dotrs::System::Math;

fn run() {
    let _k = Math::exp2(10.0); // 1024.0 (0 ULP)
    let _frac = Math::exp2(-10.0); // 1.0 / 1024.0 (0 ULP)
    let _ovf = Math::exp2(1024.0); // +Infinity
    let _udf = Math::exp2(-1075.0); // +0.0
}
```

## exp10

[仕様を見る](../../docs/System/Math.md#exp10)

```rust
use dotrs::System::Math;

fn run() {
    let _million = Math::exp10(6.0); // 1_000_000.0 (0 ULP)
    let _e22 = Math::exp10(22.0); // 1e22 (0 ULP)
    let _ovf = Math::exp10(309.0); // +Infinity
}
```

## exp_m1

[仕様を見る](../../docs/System/Math.md#exp_m1)

```rust
use dotrs::System::Math;

fn run() {
    let _tiny = Math::exp_m1(1e-12); // 桁落ちなく高精度
    let _nz = Math::exp_m1(-0.0); // -0.0
    let _neg_large = Math::exp_m1(-100.0); // -1.0
}
```

## ln

[仕様を見る](../../docs/System/Math.md#ln)

```rust
use dotrs::System::Math;

fn run() {
    let _e = Math::ln(Math::E); // 約 1.0
    let _one = Math::ln(1.0); // +0.0
    let _zero = Math::ln(0.0); // -Infinity
    let _neg = Math::ln(-1.0); // NaN
}
```

## log

[仕様を見る](../../docs/System/Math.md#log)

```rust
use dotrs::System::Math;

fn run() {
    let _e = Math::log(Math::E); // 約 1.0 (Math::ln の互換別名)
    let _zero = Math::log(0.0); // -Infinity
    let _neg = Math::log(-2.0); // NaN
}
```

## log_with_base

[仕様を見る](../../docs/System/Math.md#log_with_base)

```rust
use dotrs::System::Math;

fn run() {
    let _b2 = Math::log_with_base(8.0, 2.0); // 3.0
    let _same = Math::log_with_base(5.0, 5.0); // 1.0
    let _one_small = Math::log_with_base(1.0, 0.5); // -0.0
    let _one_inf = Math::log_with_base(1.0, f64::INFINITY); // +0.0
    let _zero_gt1 = Math::log_with_base(0.0, 2.0); // -Infinity
    let _invalid = Math::log_with_base(10.0, 1.0); // NaN
}
```

## ln_1p

[仕様を見る](../../docs/System/Math.md#ln_1p)

```rust
use dotrs::System::Math;

fn run() {
    let _tiny = Math::ln_1p(1e-12); // 桁落ちなく高精度
    let _nz = Math::ln_1p(-0.0); // -0.0
    let _neg_one = Math::ln_1p(-1.0); // -Infinity
    let _out = Math::ln_1p(-2.0); // NaN
}
```

## log2

[仕様を見る](../../docs/System/Math.md#log2)

```rust
use dotrs::System::Math;

fn run() {
    let _p = Math::log2(1024.0); // 10.0 (0 ULP)
    let _zero = Math::log2(0.0); // -Infinity
    let _neg = Math::log2(-1.0); // NaN
}
```

## log10

[仕様を見る](../../docs/System/Math.md#log10)

```rust
use dotrs::System::Math;

fn run() {
    let _p = Math::log10(1e15); // 15.0 (0 ULP)
    let _one = Math::log10(1.0); // +0.0
    let _zero = Math::log10(0.0); // -Infinity
    let _neg = Math::log10(-1.0); // NaN
}
```

## pow

[仕様を見る](../../docs/System/Math.md#pow)

```rust
use dotrs::System::Math;

fn run() {
    let _one_nan = Math::pow(1.0, f64::NAN); // 1.0
    let _nan_zero = Math::pow(f64::NAN, 0.0); // 1.0
    let _neg_odd = Math::pow(-2.0, 3.0); // -8.0
    let _neg_even = Math::pow(-2.0, 4.0); // 16.0
    let _neg_frac = Math::pow(-2.0, 2.5); // NaN
    let _nz_neg_odd = Math::pow(-0.0, -3.0); // -Infinity
    let _gen = Math::pow(3.5, 2.7); // 約 29.4431
}
```

## powi

[仕様を見る](../../docs/System/Math.md#powi)

```rust
use dotrs::System::Math;

fn run() {
    let _inv = Math::powi(2.0, -3); // 0.125
    let _zero = Math::powi(f64::NAN, 0); // 1.0
    let _cube = Math::powi(-3.0, 3); // -27.0
}
```

## cbrt

[仕様を見る](../../docs/System/Math.md#cbrt)

```rust
use dotrs::System::Math;

fn run() {
    let _pos = Math::cbrt(27.0); // 約 3.0
    let _neg = Math::cbrt(-8.0); // 約 -2.0
    let _nz = Math::cbrt(-0.0); // -0.0
    let _sub = Math::cbrt(f64::from_bits(1)); // 正の有限値
}
```

## hypot

[仕様を見る](../../docs/System/Math.md#hypot)

```rust
use dotrs::System::Math;

fn run() {
    let _pyth = Math::hypot(3.0, 4.0); // 約 5.0
    let _huge = Math::hypot(f64::MAX * 0.5, f64::MAX * 0.5); // オーバーフローなし
    let _inf_nan = Math::hypot(f64::INFINITY, f64::NAN); // +Infinity
}
```

## sinh

[仕様を見る](../../docs/System/Math.md#sinh)

```rust
use dotrs::System::Math;

fn run() {
    let _nz = Math::sinh(-0.0); // -0.0
    let _big = Math::sinh(710.0); // 有限値 (早期オーバーフロー回避)
    let _ovf = Math::sinh(710.5); // +Infinity
}
```

## cosh

[仕様を見る](../../docs/System/Math.md#cosh)

```rust
use dotrs::System::Math;

fn run() {
    let _zero = Math::cosh(0.0); // 1.0
    let _big = Math::cosh(710.0); // 有限値 (早期オーバーフロー回避)
    let _ovf = Math::cosh(710.5); // +Infinity
}
```

## tanh

[仕様を見る](../../docs/System/Math.md#tanh)

```rust
use dotrs::System::Math;

fn run() {
    let _nz = Math::tanh(-0.0); // -0.0
    let _mid = Math::tanh(0.75);
    let _sat = Math::tanh(100.0); // 1.0
}
```

## asinh

[仕様を見る](../../docs/System/Math.md#asinh)

```rust
use dotrs::System::Math;

fn run() {
    let _nz = Math::asinh(-0.0); // -0.0
    let _rt = Math::asinh(Math::sinh(2.5)); // 約 2.5
    let _huge = Math::asinh(1e12);
}
```

## acosh

[仕様を見る](../../docs/System/Math.md#acosh)

```rust
use dotrs::System::Math;

fn run() {
    let _one = Math::acosh(1.0); // 0.0
    let _rt = Math::acosh(Math::cosh(2.5)); // 約 2.5
    let _out = Math::acosh(0.5); // NaN
}
```

## atanh

[仕様を見る](../../docs/System/Math.md#atanh)

```rust
use dotrs::System::Math;

fn run() {
    let _nz = Math::atanh(-0.0); // -0.0
    let _rt = Math::atanh(Math::tanh(0.75)); // 約 0.75
    let _pos_inf = Math::atanh(1.0); // +Infinity
    let _neg_inf = Math::atanh(-1.0); // -Infinity
    let _out = Math::atanh(1.5); // NaN
}
```
