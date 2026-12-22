[サンプル集トップ](../index.md) > [System](./index.md) > MathF ｜ [仕様リファレンスへ戻る](../../docs/System/MathF.md)

# MathF コード例

`dotrs::System::MathF`（単精度浮動小数点数 `f32`）の全 56 メソッドの Panic-Free な実践コード例です。基本演算・丸め・平方根・FMA・IEEE 754 操作の 25 メソッドは `const` コンテキストでも利用できます。

## abs

[仕様を見る](../../docs/System/MathF.md#abs)

```rust
use dotrs::System::MathF;

const ABS_CONST: f32 = MathF::abs(-42.5);

fn run() {
    let _p = MathF::abs(-3.5); // 3.5
    let _z = MathF::abs(-0.0); // +0.0
    let _inf = MathF::abs(f32::NEG_INFINITY); // +Infinity
    let _c = ABS_CONST; // 42.5
}
```

## copysign

[仕様を見る](../../docs/System/MathF.md#copysign)

```rust
use dotrs::System::MathF;

fn run() {
    let _a = MathF::copysign(3.0, -0.0); // -3.0
    let _b = MathF::copysign(-3.0, 0.0); // 3.0
    let _c = MathF::copysign(5.5, -10.0); // -5.5
}
```

## copy_sign

[仕様を見る](../../docs/System/MathF.md#copy_sign)

```rust
use dotrs::System::MathF;

const SIGNED_MAG: f32 = MathF::copy_sign(3.0, -0.0);

fn run() {
    let _a = SIGNED_MAG; // -3.0
    let _b = MathF::copy_sign(-7.25, 1.0); // 7.25
}
```

## signum

[仕様を見る](../../docs/System/MathF.md#signum)

```rust
use dotrs::System::MathF;

fn run() {
    let _pos = MathF::signum(42.0); // 1.0
    let _neg = MathF::signum(-42.0); // -1.0
    let _pos_zero = MathF::signum(0.0); // 1.0
    let _neg_zero = MathF::signum(-0.0); // -1.0
    let _nan = MathF::signum(f32::NAN); // NaN
}
```

## trunc

[仕様を見る](../../docs/System/MathF.md#trunc)

```rust
use dotrs::System::MathF;

fn run() {
    let _a = MathF::trunc(2.9); // 2.0
    let _b = MathF::trunc(-2.9); // -2.0
    let _c = MathF::trunc(-0.5); // -0.0
    let _d = MathF::trunc(f32::INFINITY); // +Infinity
}
```

## floor

[仕様を見る](../../docs/System/MathF.md#floor)

```rust
use dotrs::System::MathF;

fn run() {
    let _a = MathF::floor(2.9); // 2.0
    let _b = MathF::floor(-2.1); // -3.0
    let _c = MathF::floor(-0.0); // -0.0
}
```

## ceil

[仕様を見る](../../docs/System/MathF.md#ceil)

```rust
use dotrs::System::MathF;

fn run() {
    let _a = MathF::ceil(2.1); // 3.0
    let _b = MathF::ceil(-0.5); // -0.0
    let _c = MathF::ceil(-2.9); // -2.0
}
```

## round

[仕様を見る](../../docs/System/MathF.md#round)

```rust
use dotrs::System::MathF;

const ROUND_HALF_EVEN: f32 = MathF::round(2.5);

fn run() {
    let just_below_half = f32::from_bits(0x3EFF_FFFF); // 0.49999997_f32
    let _r0 = MathF::round(0.5); // 0.0
    let _r1 = MathF::round(1.5); // 2.0
    let _r2 = ROUND_HALF_EVEN; // 2.0
    let _r3 = MathF::round(3.5); // 4.0
    let _no_double_round = MathF::round(just_below_half); // 0.0
}
```

## round_away_from_zero

[仕様を見る](../../docs/System/MathF.md#round_away_from_zero)

```rust
use dotrs::System::MathF;

fn run() {
    let _p = MathF::round_away_from_zero(2.5); // 3.0
    let _n = MathF::round_away_from_zero(-2.5); // -3.0
    let _h = MathF::round_away_from_zero(0.5); // 1.0
}
```

## round_with_mode

[仕様を見る](../../docs/System/MathF.md#round_with_mode)

```rust
use dotrs::System::{MathF, MidpointRounding};

fn run() {
    let _even = MathF::round_with_mode(2.5, MidpointRounding::ToEven); // 2.0
    let _away = MathF::round_with_mode(2.5, MidpointRounding::AwayFromZero); // 3.0
    let _zero = MathF::round_with_mode(-2.9, MidpointRounding::ToZero); // -2.0
    let _neg_inf = MathF::round_with_mode(-2.1, MidpointRounding::ToNegativeInfinity); // -3.0
    let _pos_inf = MathF::round_with_mode(2.1, MidpointRounding::ToPositiveInfinity); // 3.0
}
```

## fract

[仕様を見る](../../docs/System/MathF.md#fract)

```rust
use dotrs::System::MathF;

fn run() {
    let _p = MathF::fract(3.25); // 0.25
    let _n = MathF::fract(-3.25); // -0.25
    let _nan = MathF::fract(f32::INFINITY); // NaN
}
```

## sqrt

[仕様を見る](../../docs/System/MathF.md#sqrt)

```rust
use dotrs::System::MathF;

const CONST_SQRT_2: f32 = MathF::sqrt(2.0);

fn run() {
    let min_subnormal = f32::from_bits(1);
    let _eq = CONST_SQRT_2.to_bits() == MathF::SQRT_2.to_bits(); // true
    let _neg_zero = MathF::sqrt(-0.0); // -0.0
    let _nan = MathF::sqrt(-1.0); // NaN
    let _sub = MathF::sqrt(min_subnormal); // > 0.0
}
```

## fused_multiply_add

[仕様を見る](../../docs/System/MathF.md#fused_multiply_add)

```rust
use dotrs::System::MathF;

const FMA_CONST: f32 = MathF::fused_multiply_add(3.0, 4.0, 5.0);

fn run() {
    let sub = f32::from_bits(1);
    let _c = FMA_CONST; // 17.0
    let _sub_round = MathF::fused_multiply_add(sub, 1.5, 0.0); // f32::from_bits(2)
    let _neg_zero = MathF::fused_multiply_add(-0.0, 0.0, -0.0); // -0.0
    let _nan = MathF::fused_multiply_add(f32::INFINITY, 0.0, 5.0); // NaN
}
```

## fma

[仕様を見る](../../docs/System/MathF.md#fma)

```rust
use dotrs::System::MathF;

fn run() {
    let eps = f32::from_bits(0x3400_0000); // 2^-23
    let a = 1.0_f32 + eps;
    // (1 + eps)^2 - (1 + 2*eps) = eps^2 を桁落ちなく 0 ULP で回復
    let _exact = MathF::fma(a, a, -(1.0_f32 + 2.0_f32 * eps)); // f32::from_bits(0x2880_0000)
}
```

## bit_increment

[仕様を見る](../../docs/System/MathF.md#bit_increment)

```rust
use dotrs::System::MathF;

fn run() {
    let _sub = MathF::bit_increment(0.0); // f32::from_bits(1)
    let _inf = MathF::bit_increment(f32::MAX); // +Infinity
    let _same = MathF::bit_increment(f32::INFINITY); // +Infinity
}
```

## bit_decrement

[仕様を見る](../../docs/System/MathF.md#bit_decrement)

```rust
use dotrs::System::MathF;

fn run() {
    let _neg_sub = MathF::bit_decrement(0.0); // -f32::from_bits(1)
    let _neg_inf = MathF::bit_decrement(f32::MIN); // -Infinity
    let _max = MathF::bit_decrement(f32::INFINITY); // f32::MAX
}
```

## ilog_b

[仕様を見る](../../docs/System/MathF.md#ilog_b)

```rust
use dotrs::System::MathF;

const EXP_8: i32 = MathF::ilog_b(8.0);

fn run() {
    let sub = f32::from_bits(1);
    let _e8 = EXP_8; // 3
    let _e_sub = MathF::ilog_b(sub); // -149
    let _e_zero = MathF::ilog_b(-0.0); // i32::MIN
    let _e_inf = MathF::ilog_b(f32::INFINITY); // i32::MAX
}
```

## scale_b

[仕様を見る](../../docs/System/MathF.md#scale_b)

```rust
use dotrs::System::MathF;

const SCALED: f32 = MathF::scale_b(1.5, 3);

fn run() {
    let _v = SCALED; // 12.0
    let _sub = MathF::scale_b(1.0, -149); // f32::from_bits(1)
    let _ovf = MathF::scale_b(1.0, 200); // +Infinity
}
```

## ieee_remainder

[仕様を見る](../../docs/System/MathF.md#ieee_remainder)

```rust
use dotrs::System::MathF;

fn run() {
    let _r1 = MathF::ieee_remainder(3.0, 2.0); // -1.0
    let _r2 = MathF::ieee_remainder(-4.0, 2.0); // -0.0
    let _nan = MathF::ieee_remainder(5.0, 0.0); // NaN
}
```

## min

[仕様を見る](../../docs/System/MathF.md#min)

```rust
use dotrs::System::MathF;

fn run() {
    let _z = MathF::min(-0.0, 0.0); // -0.0
    let _v = MathF::min(3.5, -1.2); // -1.2
    let _nan = MathF::min(f32::NAN, 1.0); // NaN
}
```

## max

[仕様を見る](../../docs/System/MathF.md#max)

```rust
use dotrs::System::MathF;

fn run() {
    let _z = MathF::max(-0.0, 0.0); // +0.0
    let _v = MathF::max(3.5, -1.2); // 3.5
    let _nan = MathF::max(f32::NAN, 1.0); // NaN
}
```

## min_magnitude

[仕様を見る](../../docs/System/MathF.md#min_magnitude)

```rust
use dotrs::System::MathF;

fn run() {
    let _a = MathF::min_magnitude(-3.0, 2.0); // 2.0
    let _tie = MathF::min_magnitude(-2.0, 2.0); // -2.0
    let _nan = MathF::min_magnitude(1.0, f32::NAN); // NaN
}
```

## max_magnitude

[仕様を見る](../../docs/System/MathF.md#max_magnitude)

```rust
use dotrs::System::MathF;

fn run() {
    let _a = MathF::max_magnitude(-3.0, 2.0); // -3.0
    let _tie = MathF::max_magnitude(-2.0, 2.0); // 2.0
    let _nan = MathF::max_magnitude(1.0, f32::NAN); // NaN
}
```

## try_clamp

[仕様を見る](../../docs/System/MathF.md#try_clamp)

```rust
use dotrs::System::{MathErrorKind, MathF};

fn run() {
    let _ok = match MathF::try_clamp(9.0, 0.0, 3.0) {
        Ok(v) => v, // 3.0
        Err(_) => f32::NAN,
    };
    let _is_invalid = match MathF::try_clamp(1.0, 5.0, 2.0) {
        Ok(_) => false,
        Err(err) => err.kind() == MathErrorKind::InvalidRange, // true
    };
}
```

## clamp

[仕様を見る](../../docs/System/MathF.md#clamp)

```rust
use dotrs::System::MathF;

const CLAMPED: f32 = MathF::clamp(9.0, 0.0, 3.0);

fn run() {
    let _a = CLAMPED; // 3.0
    let _b = MathF::clamp(-2.0, 0.0, 3.0); // 0.0
    let _invalid = MathF::clamp(1.0, 5.0, 2.0); // NaN
}
```

## sin

[仕様を見る](../../docs/System/MathF.md#sin)

```rust
use dotrs::System::MathF;

fn run() {
    let _s = MathF::sin(1.0); // 約 0.84147096
    let _right = MathF::sin(MathF::FRAC_PI_2); // 1.0
    let _neg_zero = MathF::sin(-0.0); // -0.0
}
```

## cos

[仕様を見る](../../docs/System/MathF.md#cos)

```rust
use dotrs::System::MathF;

fn run() {
    let _c = MathF::cos(1.0); // 約 0.5403023
    let _zero = MathF::cos(0.0); // 1.0
    let _tau = MathF::cos(MathF::TAU); // 約 1.0
}
```

## tan

[仕様を見る](../../docs/System/MathF.md#tan)

```rust
use dotrs::System::MathF;

fn run() {
    let _t = MathF::tan(MathF::FRAC_PI_4); // 約 1.0
    let _neg_zero = MathF::tan(-0.0); // -0.0
    let _nan = MathF::tan(f32::INFINITY); // NaN
}
```

## sin_cos

[仕様を見る](../../docs/System/MathF.md#sin_cos)

```rust
use dotrs::System::MathF;

fn run() {
    let (_s, _c) = MathF::sin_cos(1.0); // (約 0.84147096, 約 0.5403023)
    let (_sz, _cz) = MathF::sin_cos(-0.0); // (-0.0, 1.0)
}
```

## sin_pi

[仕様を見る](../../docs/System/MathF.md#sin_pi)

```rust
use dotrs::System::MathF;

fn run() {
    let _z = MathF::sin_pi(-0.0); // -0.0
    let _half = MathF::sin_pi(0.5); // 1.0
    let _int = MathF::sin_pi(-2.0); // -0.0
}
```

## cos_pi

[仕様を見る](../../docs/System/MathF.md#cos_pi)

```rust
use dotrs::System::MathF;

fn run() {
    let _half = MathF::cos_pi(0.5); // +0.0（厳密）
    let _one = MathF::cos_pi(1.0); // -1.0
    let _zero = MathF::cos_pi(0.0); // 1.0
}
```

## tan_pi

[仕様を見る](../../docs/System/MathF.md#tan_pi)

```rust
use dotrs::System::MathF;

fn run() {
    let _neg_zero = MathF::tan_pi(-0.0); // -0.0
    let _pos_inf = MathF::tan_pi(0.5); // +Infinity
    let _neg_inf = MathF::tan_pi(1.5); // -Infinity
}
```

## asin

[仕様を見る](../../docs/System/MathF.md#asin)

```rust
use dotrs::System::MathF;

fn run() {
    let _a = MathF::asin(0.6);
    let _rt = MathF::sin(_a); // 約 0.6
    let _neg_zero = MathF::asin(-0.0); // -0.0
    let _nan = MathF::asin(1.5); // NaN
}
```

## acos

[仕様を見る](../../docs/System/MathF.md#acos)

```rust
use dotrs::System::MathF;

fn run() {
    let _a = MathF::acos(-0.6);
    let _rt = MathF::cos(_a); // 約 -0.6
    let _pi = MathF::acos(-1.0); // MathF::PI
}
```

## atan

[仕様を見る](../../docs/System/MathF.md#atan)

```rust
use dotrs::System::MathF;

fn run() {
    let _quarter = MathF::atan(1.0); // 約 MathF::FRAC_PI_4
    let _neg_zero = MathF::atan(-0.0); // -0.0
    let _half = MathF::atan(f32::INFINITY); // MathF::FRAC_PI_2
}
```

## atan2

[仕様を見る](../../docs/System/MathF.md#atan2)

```rust
use dotrs::System::MathF;

fn run() {
    let _q1 = MathF::atan2(1.0, 1.0); // 約 MathF::FRAC_PI_4
    let _neg_pi = MathF::atan2(-0.0, -0.0); // -MathF::PI
    let _pos_pi = MathF::atan2(0.0, -0.0); // +MathF::PI
}
```

## exp

[仕様を見る](../../docs/System/MathF.md#exp)

```rust
use dotrs::System::MathF;

fn run() {
    let _e = MathF::exp(1.0); // 約 MathF::E
    let _one = MathF::exp(0.0); // 1.0
    let _ovf = MathF::exp(100.0); // +Infinity
}
```

## exp2

[仕様を見る](../../docs/System/MathF.md#exp2)

```rust
use dotrs::System::MathF;

fn run() {
    let _v = MathF::exp2(8.0); // 256.0
    let _frac = MathF::exp2(MathF::LOG2_E); // 約 MathF::E
}
```

## exp10

[仕様を見る](../../docs/System/MathF.md#exp10)

```rust
use dotrs::System::MathF;

fn run() {
    let _v = MathF::exp10(4.0); // 10_000.0
    let _e = MathF::exp10(MathF::LOG10_E); // 約 MathF::E
}
```

## exp_m1

[仕様を見る](../../docs/System/MathF.md#exp_m1)

```rust
use dotrs::System::MathF;

fn run() {
    // 微小引数でも e^x - 1 の桁落ちを防止
    let _small = MathF::exp_m1(1e-5); // 約 1.000005e-5
    let _neg_zero = MathF::exp_m1(-0.0); // -0.0
}
```

## ln

[仕様を見る](../../docs/System/MathF.md#ln)

```rust
use dotrs::System::MathF;

fn run() {
    let _one = MathF::ln(MathF::E); // 約 1.0
    let _ln2 = MathF::ln(2.0); // 約 MathF::LN_2
    let _neg_inf = MathF::ln(0.0); // -Infinity
}
```

## log

[仕様を見る](../../docs/System/MathF.md#log)

```rust
use dotrs::System::MathF;

fn run() {
    let _one = MathF::log(MathF::E); // 約 1.0
    let _ln10 = MathF::log(10.0); // 約 MathF::LN_10
    let _nan = MathF::log(-1.0); // NaN
}
```

## log_with_base

[仕様を見る](../../docs/System/MathF.md#log_with_base)

```rust
use dotrs::System::MathF;

fn run() {
    let _v = MathF::log_with_base(27.0, 3.0); // 約 3.0
    let _neg_zero = MathF::log_with_base(1.0, 0.0); // -0.0
    let _pos_zero = MathF::log_with_base(1.0, f32::INFINITY); // +0.0
    let _nan = MathF::log_with_base(2.0, 1.0); // NaN
}
```

## ln_1p

[仕様を見る](../../docs/System/MathF.md#ln_1p)

```rust
use dotrs::System::MathF;

fn run() {
    // 微小引数でも ln(1 + x) の桁落ちを防止
    let _small = MathF::ln_1p(1e-5); // 約 9.99995e-6
    let _neg_zero = MathF::ln_1p(-0.0); // -0.0
    let _neg_inf = MathF::ln_1p(-1.0); // -Infinity
}
```

## log2

[仕様を見る](../../docs/System/MathF.md#log2)

```rust
use dotrs::System::MathF;

fn run() {
    let _v = MathF::log2(64.0); // 6.0
    let _e = MathF::log2(MathF::E); // 約 MathF::LOG2_E
}
```

## log10

[仕様を見る](../../docs/System/MathF.md#log10)

```rust
use dotrs::System::MathF;

fn run() {
    let _v = MathF::log10(1000.0); // 3.0
    let _e = MathF::log10(MathF::E); // 約 MathF::LOG10_E
}
```

## pow

[仕様を見る](../../docs/System/MathF.md#pow)

```rust
use dotrs::System::MathF;

fn run() {
    let _one = MathF::pow(1.0, f32::NAN); // 1.0
    let _neg = MathF::pow(-2.0, 3.0); // -8.0
    let _nan = MathF::pow(-2.0, 0.5); // NaN
}
```

## powi

[仕様を見る](../../docs/System/MathF.md#powi)

```rust
use dotrs::System::MathF;

fn run() {
    let _v = MathF::powi(2.0, -3); // 0.125
    let _zero_exp = MathF::powi(0.0, 0); // 1.0
    let _neg_cube = MathF::powi(-3.0, 3); // -27.0
}
```

## cbrt

[仕様を見る](../../docs/System/MathF.md#cbrt)

```rust
use dotrs::System::MathF;

fn run() {
    let _v = MathF::cbrt(-27.0); // 約 -3.0
    let _neg_zero = MathF::cbrt(-0.0); // -0.0
}
```

## hypot

[仕様を見る](../../docs/System/MathF.md#hypot)

```rust
use dotrs::System::MathF;

fn run() {
    let _tri = MathF::hypot(3.0, 4.0); // 約 5.0
    let _inf = MathF::hypot(f32::INFINITY, f32::NAN); // +Infinity
    let _big = MathF::hypot(f32::MAX * 0.5, f32::MAX * 0.5); // 有限値
}
```

## sinh

[仕様を見る](../../docs/System/MathF.md#sinh)

```rust
use dotrs::System::MathF;

fn run() {
    let _v = MathF::sinh(1.5);
    let _big = MathF::sinh(89.0); // 有限値（> 1e38）
    let _neg_zero = MathF::sinh(-0.0); // -0.0
}
```

## cosh

[仕様を見る](../../docs/System/MathF.md#cosh)

```rust
use dotrs::System::MathF;

fn run() {
    let _v = MathF::cosh(1.5);
    let _big = MathF::cosh(89.0); // 有限値（> 1e38）
    let _one = MathF::cosh(0.0); // 1.0
}
```

## tanh

[仕様を見る](../../docs/System/MathF.md#tanh)

```rust
use dotrs::System::MathF;

fn run() {
    let _v = MathF::tanh(0.5);
    let _sat = MathF::tanh(30.0); // 1.0
    let _neg_zero = MathF::tanh(-0.0); // -0.0
}
```

## asinh

[仕様を見る](../../docs/System/MathF.md#asinh)

```rust
use dotrs::System::MathF;

fn run() {
    let _rt = MathF::asinh(MathF::sinh(1.5)); // 約 1.5
    let _neg_zero = MathF::asinh(-0.0); // -0.0
}
```

## acosh

[仕様を見る](../../docs/System/MathF.md#acosh)

```rust
use dotrs::System::MathF;

fn run() {
    let _rt = MathF::acosh(MathF::cosh(1.5)); // 約 1.5
    let _zero = MathF::acosh(1.0); // 0.0
    let _nan = MathF::acosh(0.5); // NaN
}
```

## atanh

[仕様を見る](../../docs/System/MathF.md#atanh)

```rust
use dotrs::System::MathF;

fn run() {
    let _rt = MathF::atanh(MathF::tanh(0.5)); // 約 0.5
    let _neg_zero = MathF::atanh(-0.0); // -0.0
    let _inf = MathF::atanh(1.0); // +Infinity
}
```
