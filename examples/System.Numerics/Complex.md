[サンプル集トップ](../index.md) > [System.Numerics](./index.md) > Complex ｜ [仕様リファレンスへ戻る](../../docs/System.Numerics/Complex.md)

# Complex コード例

倍精度複素数型 `dotrs::System::Numerics::Complex`（Cargo Feature：`numerics`、`dotrs::prelude` 非収録）の全 27 メソッドおよび定数・演算子トレイトの Panic-Free な実践コード例です。

## new

[仕様を見る](../../docs/System.Numerics/Complex.md#new)

```rust
use dotrs::System::Numerics::Complex;

const Z_CONST: Complex = Complex::new(3.0, -4.0);

fn run() {
    let mut z = Complex::new(1.5, 2.5);
    z.real = 2.0; // 公開フィールドのため直接読み書き可能
    let _sum = z.real + z.imaginary; // 4.5
    let _c = Z_CONST; // 3.0 - 4.0i
}
```

## from_polar_coordinates

[仕様を見る](../../docs/System.Numerics/Complex.md#from_polar_coordinates)

```rust
use dotrs::System::Math;
use dotrs::System::Numerics::Complex;

fn run() {
    let angle = Math::atan2(4.0, 3.0);
    let z = Complex::from_polar_coordinates(5.0, angle);
    // 約 3.0 + 4.0i
    let _pair = (z.real, z.imaginary);
}
```

## abs

[仕様を見る](../../docs/System.Numerics/Complex.md#abs)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(3.0, 4.0);
    let _len = z.abs(); // 5.0

    // Math::hypot 経由のため極大成分でもオーバーフローしない
    let huge = Complex::new(3e200, 4e200);
    let _huge_len = huge.abs(); // 約 5e200
}
```

## magnitude

[仕様を見る](../../docs/System.Numerics/Complex.md#magnitude)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(3.0, 4.0);
    let _mag = z.magnitude(); // 5.0（z.abs() と同値）
}
```

## phase

[仕様を見る](../../docs/System.Numerics/Complex.md#phase)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(1.0, 1.0);
    let _rad = z.phase(); // 約 π / 4

    let neg = Complex::new(-1.0, 0.0);
    let _pi = neg.phase(); // π
}
```

## conjugate

[仕様を見る](../../docs/System.Numerics/Complex.md#conjugate)

```rust
use dotrs::System::Numerics::Complex;

const CONJ_CONST: Complex = Complex::new(3.0, 4.0).conjugate();

fn run() {
    let _c = CONJ_CONST; // 3.0 - 4.0i
    let z = Complex::new(2.0, -5.0);
    let _conj = z.conjugate(); // 2.0 + 5.0i
}
```

## reciprocal

[仕様を見る](../../docs/System.Numerics/Complex.md#reciprocal)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(3.0, 4.0);
    let inv = z.reciprocal(); // 0.12 - 0.16i
    let _prod = inv * z; // 約 1.0 + 0.0i

    // ゼロの逆数は例外を出さず INFINITY を返す（.NET 11 準拠）
    let _zero_inv = Complex::ZERO.reciprocal(); // Complex::INFINITY
}
```

## is_finite

[仕様を見る](../../docs/System.Numerics/Complex.md#is_finite)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let _ok = Complex::new(3.0, 4.0).is_finite(); // true
    let _inf = Complex::INFINITY.is_finite(); // false
    let _mixed = Complex::new(1.0, f64::NAN).is_finite(); // false
}
```

## is_infinite

[仕様を見る](../../docs/System.Numerics/Complex.md#is_infinite)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let _inf = Complex::INFINITY.is_infinite(); // true
    let _half_inf = Complex::new(f64::INFINITY, f64::NAN).is_infinite(); // true
    let _fin = Complex::ONE.is_infinite(); // false
}
```

## is_nan

[仕様を見る](../../docs/System.Numerics/Complex.md#is_nan)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let _nan = Complex::NAN.is_nan(); // true
    let _part_nan = Complex::new(1.0, f64::NAN).is_nan(); // true

    // いずれかが無限大なら、もう一方が NaN でも false（.NET 11 準拠）
    let _inf_nan = Complex::new(f64::INFINITY, f64::NAN).is_nan(); // false
}
```

## sqrt

[仕様を見る](../../docs/System.Numerics/Complex.md#sqrt)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(0.6, -0.8);
    let root = z.sqrt();
    let _roundtrip = root * root; // 約 0.6 - 0.8i

    // 負の実数（虚部の符号 ±0.0 を保持）
    let _pos_i = Complex::new(-4.0, 0.0).sqrt(); // 0.0 + 2.0i
    let _neg_i = Complex::new(-4.0, -0.0).sqrt(); // 0.0 - 2.0i
}
```

## exp

[仕様を見る](../../docs/System.Numerics/Complex.md#exp)

```rust
use dotrs::System::Math;
use dotrs::System::Numerics::Complex;

fn run() {
    // オイラーの公式 e^(iθ) = cos(θ) + i sin(θ)
    let theta = 1.23456_f64;
    let _euler = Complex::new(0.0, theta).exp();

    // オイラーの等式 e^(iπ) = -1
    let _minus_one = Complex::new(0.0, Math::PI).exp();
}
```

## ln

[仕様を見る](../../docs/System.Numerics/Complex.md#ln)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(0.6, -0.8);
    let _roundtrip = z.ln().exp(); // 約 0.6 - 0.8i
    let _zero_ln = Complex::ZERO.ln(); // (-Infinity, 0.0)
}
```

## log

[仕様を見る](../../docs/System.Numerics/Complex.md#log)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(2.0, 3.0);
    let _a = z.log(); // z.ln() の .NET 互換別名
}
```

## log_with_base

[仕様を見る](../../docs/System.Numerics/Complex.md#log_with_base)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(8.0, 0.0);
    let _log2 = z.log_with_base(2.0); // 約 3.0 + 0.0i
}
```

## log10

[仕様を見る](../../docs/System.Numerics/Complex.md#log10)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(100.0, 0.0);
    let _res = z.log10(); // 約 2.0 + 0.0i
}
```

## pow

[仕様を見る](../../docs/System.Numerics/Complex.md#pow)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(0.6, -0.8);
    let _sq = z.pow(Complex::new(2.0, 0.0)); // 約 z * z
    let _zero_pow_zero = Complex::ZERO.pow(Complex::ZERO); // Complex::ONE
    let _zero_pow_neg = Complex::ZERO.pow(Complex::new(-1.0, 0.0)); // Complex::ZERO
}
```

## pow_f64

[仕様を見る](../../docs/System.Numerics/Complex.md#pow_f64)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(0.6, -0.8);
    let _cube = z.pow_f64(3.0); // 約 z * z * z
}
```

## sin

[仕様を見る](../../docs/System.Numerics/Complex.md#sin)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(0.6, -0.8);
    let _s = z.sin();
}
```

## cos

[仕様を見る](../../docs/System.Numerics/Complex.md#cos)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(0.6, -0.8);
    let _c = z.cos();
    let _id = z.sin() * z.sin() + _c * _c; // 約 1.0 + 0.0i
}
```

## tan

[仕様を見る](../../docs/System.Numerics/Complex.md#tan)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(0.6, -0.8);
    let _t = z.tan(); // 約 z.sin() / z.cos()

    // |imaginary| > 20.0 ではオーバーフローを避け飽和値を返す
    let _sat = Complex::new(1.0, 30.0).tan(); // 0.0 + 1.0i
}
```

## sinh

[仕様を見る](../../docs/System.Numerics/Complex.md#sinh)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(0.6, -0.8);
    let _sh = z.sinh();
}
```

## cosh

[仕様を見る](../../docs/System.Numerics/Complex.md#cosh)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(0.6, -0.8);
    let _ch = z.cosh();
    let _id = _ch * _ch - z.sinh() * z.sinh(); // 約 1.0 + 0.0i
}
```

## tanh

[仕様を見る](../../docs/System.Numerics/Complex.md#tanh)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(0.6, -0.8);
    let _th = z.tanh(); // 約 z.sinh() / z.cosh()

    // |real| > 20.0 ではオーバーフローを避け飽和値を返す
    let _sat = Complex::new(-30.0, 1.0).tanh(); // -1.0 + 0.0i
}
```

## asin

[仕様を見る](../../docs/System.Numerics/Complex.md#asin)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(1.5, 2.25);
    let _roundtrip = z.asin().sin(); // 約 1.5 + 2.25i

    // Hull-Fairgrieve-Tang 法により大引数でもオーバーフローしない
    let _big = Complex::new(1e50, 1e50).asin(); // 実部は約 π / 4
}
```

## acos

[仕様を見る](../../docs/System.Numerics/Complex.md#acos)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(1.5, 2.25);
    let _roundtrip = z.acos().cos(); // 約 1.5 + 2.25i
}
```

## atan

[仕様を見る](../../docs/System.Numerics/Complex.md#atan)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let z = Complex::new(0.6, -0.8);
    let _roundtrip = z.atan().tan(); // 約 0.6 - 0.8i
}
```

## operators

[仕様を見る](../../docs/System.Numerics/Complex.md#operators)

```rust
use dotrs::System::Numerics::Complex;

fn run() {
    let mut a = Complex::new(3.0, 4.0);
    let b = Complex::new(1.0, -2.0);

    // 複素数同士の四則・単項マイナス
    let _add = a + b; // 4.0 + 2.0i
    let _sub = a - b; // 2.0 + 6.0i
    let _mul = a * b; // 11.0 - 2.0i
    let _div = (a * b) / b; // 約 3.0 + 4.0i
    let _neg = -a; // -3.0 - 4.0i

    // f64 との双方向演算
    let _mixed1 = 2.0 + a * 3.0 - 1.0; // 10.0 + 12.0i
    let _mixed2 = 10.0 - a; // 7.0 - 4.0i
    let _mixed3 = a / 2.0; // 1.5 + 2.0i
    let _mixed4 = 1.0 / a; // 0.12 - 0.16i

    // 複合代入（右辺は Complex のみ）
    a += b;
    a -= b;
    a *= Complex::ONE;
    a /= Complex::ONE;

    // 指数スケーリング付き Smith 法による極大・極小指数の除算
    let _huge_q = Complex::new(1e250, 2e250) / Complex::new(2e250, -1e250); // 約 i
    let _tiny_q = Complex::new(1e-250, 2e-250) / Complex::new(2e-250, -1e-250); // 約 i
    let _consts = (
        Complex::ZERO,
        Complex::ONE,
        Complex::IMAGINARY_ONE,
        Complex::NAN,
        Complex::INFINITY,
    );
    let _ = a;
}
```
