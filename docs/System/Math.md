[仕様トップ](../index.md) > [System](./index.md) > Math ｜ [このクラスのコード例一覧へ](../../examples/System/Math.md)

# Math

`#![no_std]` 環境向けに純粋 Safe Rust（`#![forbid(unsafe_code)]`）のみで実装された、倍精度浮動小数点数（`f64`）向けの数学定数・基本演算・丸め・IEEE 754 ビット操作・整数補助・超越関数群です。単精度浮動小数点数（`f32`）向けは [`MathF`](./MathF.md) を使用してください。

* **名前空間：** `dotrs::System::Math`（`dotrs::prelude` には含まれないため `use dotrs::System::Math;` で明示的にインポートします）
* **対応する .NET 11 型：** `System.Math`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点・数値決定論設計**
> * **Pure Safe Rust・`libm` 非リンク・3 環境 0 ULP 決定論保証：** 外部クレートや C 標準ライブラリ（`libm` / CRT）を一切リンクせず、全演算を純粋 Safe Rust のビット演算・整数演算・倍精度拡張（`HiLo`）演算で実装しています。Windows（MSVC）・Linux（glibc）・Linux（musl）の 3 環境で OS の `libm` 差異を受けず、**0 ULP（ビット完全一致）**の決定論的結果を保証します。
> * **Payne-Hanek 区間縮小：** 三角関数（`sin` / `cos` / `sin_cos` / `tan`）は、`|x| <= π/4` で直接評価、`π/4 < |x| < 2^20` で多語分割 Cody-Waite 縮小、`|x| >= 2^20` で 1280 ビット精度の `2/π` ビットテーブルを用いた Payne-Hanek 法による区間縮小を行い、`±f64::MAX` まで破綻なく高精度に算出します。
> * **厳密ソフトウェア FMA：** `fused_multiply_add` / `fma` は 256 ビット符号なし整数（`U256`）と Guard / Round / Sticky ビットを用いた単一最近接偶数丸めによる 0 ULP 厳密ソフトウェア実装であり、`const fn` としてコンパイル時にも評価可能です。
> * **`const` / `const fn` 対応範囲：** 数学定数 10 件と基本演算・丸め・平方根・FMA・IEEE 754 操作・比較・クランプ・整数補助の全 32 メソッドは `const fn` です。三角関数・逆三角関数・指数・対数・べき乗・立方根・ノルム・双曲線・逆双曲線関数の全 31 メソッドは通常の `fn` です。
> * **`.NET 11` との主な API 相違点：**
>   * 定数は Rust 標準命名に合わせ、`.NET` の `PI` / `E` / `Tau` に加えて 7 件を含む全 10 件を提供します。
>   * `signum` は `i32` ではなく `f64` を返し、`+0.0 -> 1.0`・`-0.0 -> -1.0`・`NaN -> NaN` を返します（`.NET` の `Math.Sign(0.0) == 0` とは異なり、例外も送出しません）。
>   * `clamp` は `min > max` の場合に例外を投げず `f64::NAN` を返します。範囲違反をエラーとして検知したい場合は [`try_clamp`](#try_clamp) を使用してください。
>   * `div_rem_i32` / `div_rem_i64` / `div_rem_i128` は例外ではなく `Result<(T, T), MathError>` を返し、`lcm_u64` はオーバーフロー時に `None` を返します。
>   * `copy_sign`（`copysign` の `.NET` 互換別名）、`log`（`ln` の `.NET` 互換別名）、`fused_multiply_add`（`fma` の `.NET` 互換別名）を提供します。
>   * `round` / `round_away_from_zero` / `round_with_mode` は整数丸めのみを提供します。10 進固定小数点の桁指定丸めが必要な場合は [`Decimal::round`](./Decimal.md#round) / [`Decimal::round_with_mode`](./Decimal.md#round_with_mode) を使用してください。
>   * 整数型に対する `Abs` / `Min` / `Max` / `Clamp` オーバーロードは収録していません（Rust 標準の `abs` / `min` / `max` / `clamp` を使用してください）。

---

## 定義

```rust
pub struct Math;
```

## トレイト実装

`Math` は関連定数および関連関数のみを提供するユニット構造体であり、標準トレイト（`Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`, `Display` 等）は実装していません。

---

## 定数一覧

全 10 件の定数はすべて `f64` 型の `pub const` であり、`core::f64::consts` の同一定数とビット完全一致します。

| 定数 | 型 | 対応する .NET 11 定数 | 値 / 説明 |
| :--- | :--- | :--- | :--- |
| `Math::PI` | `f64` | `Math.PI` | 円周率 π（`core::f64::consts::PI`） |
| `Math::E` | `f64` | `Math.E` | ネイピア数 e（`core::f64::consts::E`） |
| `Math::TAU` | `f64` | `Math.Tau` | 全周角 2π（`core::f64::consts::TAU`） |
| `Math::FRAC_PI_2` | `f64` | 独自拡張 | π / 2（`core::f64::consts::FRAC_PI_2`） |
| `Math::FRAC_PI_4` | `f64` | 独自拡張 | π / 4（`core::f64::consts::FRAC_PI_4`） |
| `Math::LN_2` | `f64` | 独自拡張 | ln(2)（`core::f64::consts::LN_2`） |
| `Math::LN_10` | `f64` | 独自拡張 | ln(10)（`core::f64::consts::LN_10`） |
| `Math::LOG2_E` | `f64` | 独自拡張 | log2(e)（`core::f64::consts::LOG2_E`） |
| `Math::LOG10_E` | `f64` | 独自拡張 | log10(e)（`core::f64::consts::LOG10_E`） |
| `Math::SQRT_2` | `f64` | 独自拡張 | 2 の平方根（`core::f64::consts::SQRT_2`） |

---

## メソッド一覧

### 基本演算・符号・丸め・平方根（`const fn`：12 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `abs` | `Math.Abs(double)` | `f64` | 絶対値を返す（`-0.0` は `+0.0`） | [例](../../examples/System/Math.md#abs) |
| `copysign` | `Math.CopySign(double, double)` | `f64` | `x` の絶対値と `y` の符号を組み合わせる（v1.0 互換） | [例](../../examples/System/Math.md#copysign) |
| `copy_sign` | `Math.CopySign(double, double)` | `f64` | `x` の絶対値と `y` の符号を組み合わせる（`.NET` 別名） | [例](../../examples/System/Math.md#copy_sign) |
| `signum` | `Math.Sign(double)` 相当 | `f64` | 符号値（`1.0` / `-1.0` / `NaN`）を返す | [例](../../examples/System/Math.md#signum) |
| `trunc` | `Math.Truncate(double)` | `f64` | `0` 方向へ切り捨てた整数部を返す | [例](../../examples/System/Math.md#trunc) |
| `floor` | `Math.Floor(double)` | `f64` | 負の無限大方向へ切り下げた最大の整数を返す | [例](../../examples/System/Math.md#floor) |
| `ceil` | `Math.Ceiling(double)` | `f64` | 正の無限大方向へ切り上げた最小の整数を返す | [例](../../examples/System/Math.md#ceil) |
| `round` | `Math.Round(double)` | `f64` | 最近接偶数丸め（`ToEven`）を行う | [例](../../examples/System/Math.md#round) |
| `round_away_from_zero` | `Math.Round(double, AwayFromZero)` | `f64` | 四捨五入（`AwayFromZero`）を行う | [例](../../examples/System/Math.md#round_away_from_zero) |
| `round_with_mode` | `Math.Round(double, MidpointRounding)` | `f64` | 指定した丸めモードに従って整数へ丸める | [例](../../examples/System/Math.md#round_with_mode) |
| `fract` | 独自拡張（Rust `f64::fract` 相当） | `f64` | 小数部（`x - trunc(x)`）を返す | [例](../../examples/System/Math.md#fract) |
| `sqrt` | `Math.Sqrt(double)` | `f64` | IEEE 754 準拠（0.5 ULP 精度）で平方根を算出する | [例](../../examples/System/Math.md#sqrt) |

### FMA・IEEE 754 操作・比較・クランプ・整数補助（`const fn`：20 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `fused_multiply_add` | `Math.FusedMultiplyAdd(double, double, double)` | `f64` | 単一丸め（0 ULP 厳密）の `(x * y) + z` を返す | [例](../../examples/System/Math.md#fused_multiply_add) |
| `fma` | `Math.FusedMultiplyAdd(double, double, double)` | `f64` | 単一丸め積和演算 `fused_multiply_add` の短縮別名 | [例](../../examples/System/Math.md#fma) |
| `bit_increment` | `Math.BitIncrement(double)` | `f64` | `x` より大きい最小の表現可能な `f64` 値を返す | [例](../../examples/System/Math.md#bit_increment) |
| `bit_decrement` | `Math.BitDecrement(double)` | `f64` | `x` より小さい最大の表現可能な `f64` 値を返す | [例](../../examples/System/Math.md#bit_decrement) |
| `ilog_b` | `Math.ILogB(double)` | `i32` | 底 2 の整数指数部を返す（`.NET` 完全準拠） | [例](../../examples/System/Math.md#ilog_b) |
| `scale_b` | `Math.ScaleB(double, int)` | `f64` | `x * 2^n` を正確に計算して返す | [例](../../examples/System/Math.md#scale_b) |
| `ieee_remainder` | `Math.IEEERemainder(double, double)` | `f64` | IEEE 754 剰余 `x - n * y`（偶数丸め商）を返す | [例](../../examples/System/Math.md#ieee_remainder) |
| `min` | `Math.Min(double, double)` | `f64` | 2 値の最小値を返す（`NaN` 伝播・`-0.0 < +0.0`） | [例](../../examples/System/Math.md#min) |
| `max` | `Math.Max(double, double)` | `f64` | 2 値の最大値を返す（`NaN` 伝播・`+0.0 > -0.0`） | [例](../../examples/System/Math.md#max) |
| `min_magnitude` | `Math.MinMagnitude(double, double)` | `f64` | 絶対値が小さい方の値を返す | [例](../../examples/System/Math.md#min_magnitude) |
| `max_magnitude` | `Math.MaxMagnitude(double, double)` | `f64` | 絶対値が大きい方の値を返す | [例](../../examples/System/Math.md#max_magnitude) |
| `try_clamp` | `Math.Clamp(double, double, double)` 相当 | `Result<f64, MathError>` | `[min, max]` へ収める（`min > max` は `Err`） | [例](../../examples/System/Math.md#try_clamp) |
| `clamp` | `Math.Clamp(double, double, double)` 相当 | `f64` | `[min, max]` へ収める（`min > max` は `NaN`） | [例](../../examples/System/Math.md#clamp) |
| `div_rem_i32` | `Math.DivRem(int, int)` 相当 | `Result<(i32, i32), MathError>` | `i32` の商と剰余を返す（ゼロ除算・溢れは `Err`） | [例](../../examples/System/Math.md#div_rem_i32) |
| `div_rem_i64` | `Math.DivRem(long, long)` 相当 | `Result<(i64, i64), MathError>` | `i64` の商と剰余を返す（ゼロ除算・溢れは `Err`） | [例](../../examples/System/Math.md#div_rem_i64) |
| `div_rem_i128` | `Math.DivRem(Int128, Int128)` 相当 | `Result<(i128, i128), MathError>` | `i128` の商と剰余を返す（ゼロ除算・溢れは `Err`） | [例](../../examples/System/Math.md#div_rem_i128) |
| `big_mul` | `Math.BigMul(long, long)` | `i128` | 2 つの `i64` の完全積を `i128` で返す | [例](../../examples/System/Math.md#big_mul) |
| `big_mul_u64` | `Math.BigMul(ulong, ulong)` | `u128` | 2 つの `u64` の完全積を `u128` で返す | [例](../../examples/System/Math.md#big_mul_u64) |
| `gcd_u64` | 独自拡張 | `u64` | 2 つの `u64` の最大公約数（GCD）を返す | [例](../../examples/System/Math.md#gcd_u64) |
| `lcm_u64` | 独自拡張 | `Option<u64>` | 2 つの `u64` の最小公倍数（LCM）を返す | [例](../../examples/System/Math.md#lcm_u64) |

### 三角関数（`fn`：7 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `sin` | `Math.Sin(double)` | `f64` | 正弦 `sin(x)`（ラジアン）を返す | [例](../../examples/System/Math.md#sin) |
| `cos` | `Math.Cos(double)` | `f64` | 余弦 `cos(x)`（ラジアン）を返す | [例](../../examples/System/Math.md#cos) |
| `sin_cos` | `Math.SinCos(double)` | `(f64, f64)` | 正弦と余弦の組 `(sin(x), cos(x))` を返す | [例](../../examples/System/Math.md#sin_cos) |
| `tan` | `Math.Tan(double)` | `f64` | 正接 `tan(x)`（ラジアン）を返す | [例](../../examples/System/Math.md#tan) |
| `sin_pi` | `Math.SinPi(double)` | `f64` | `sin(x * π)` を返す（整数点で厳密に `±0.0`） | [例](../../examples/System/Math.md#sin_pi) |
| `cos_pi` | `Math.CosPi(double)` | `f64` | `cos(x * π)` を返す（半整数点で厳密に `+0.0`） | [例](../../examples/System/Math.md#cos_pi) |
| `tan_pi` | `Math.TanPi(double)` | `f64` | `tan(x * π)` を返す（IEEE 754 `tanPi` 準拠） | [例](../../examples/System/Math.md#tan_pi) |

### 逆三角関数（`fn`：4 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `asin` | `Math.Asin(double)` | `f64` | 逆正弦 `asin(x)`（`[-π/2, π/2]`）を返す | [例](../../examples/System/Math.md#asin) |
| `acos` | `Math.Acos(double)` | `f64` | 逆余弦 `acos(x)`（`[0, π]`）を返す | [例](../../examples/System/Math.md#acos) |
| `atan` | `Math.Atan(double)` | `f64` | 逆正接 `atan(x)`（`[-π/2, π/2]`）を返す | [例](../../examples/System/Math.md#atan) |
| `atan2` | `Math.Atan2(double, double)` | `f64` | 2 引数逆正接 `atan2(y, x)`（`[-π, π]`）を返す | [例](../../examples/System/Math.md#atan2) |

### 指数・対数関数（`fn`：10 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `exp` | `Math.Exp(double)` | `f64` | 指数関数 `e^x` を返す | [例](../../examples/System/Math.md#exp) |
| `exp2` | `Math.Exp2(double)`（`Double.Exp2`） | `f64` | 2 の累乗 `2^x` を返す（整数べきは 0 ULP） | [例](../../examples/System/Math.md#exp2) |
| `exp10` | `Math.Exp10(double)`（`Double.Exp10`） | `f64` | 10 の累乗 `10^x` を返す（`0..=22` 整数べきは 0 ULP） | [例](../../examples/System/Math.md#exp10) |
| `exp_m1` | `Double.ExpM1(double)` 相当 | `f64` | `e^x - 1` を微小引数で桁落ちなく返す | [例](../../examples/System/Math.md#exp_m1) |
| `ln` | `Math.Log(double)` | `f64` | 自然対数 `ln(x)` を返す | [例](../../examples/System/Math.md#ln) |
| `log` | `Math.Log(double)` | `f64` | 自然対数 `ln(x)` の `.NET` 互換別名 | [例](../../examples/System/Math.md#log) |
| `log_with_base` | `Math.Log(double, double)` | `f64` | 任意の底 `new_base` に対する対数を返す | [例](../../examples/System/Math.md#log_with_base) |
| `ln_1p` | `Double.Log1P(double)` 相当 | `f64` | `ln(1 + x)` を微小引数で桁落ちなく返す | [例](../../examples/System/Math.md#ln_1p) |
| `log2` | `Math.Log2(double)` | `f64` | 底 2 の対数 `log2(x)` を返す（2 のべき乗は 0 ULP） | [例](../../examples/System/Math.md#log2) |
| `log10` | `Math.Log10(double)` | `f64` | 底 10 の対数 `log10(x)` を返す（`10^n` 厳密べきは 0 ULP） | [例](../../examples/System/Math.md#log10) |

### べき乗・立方根・ノルム・双曲線・逆双曲線関数（`fn`：10 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `pow` | `Math.Pow(double, double)` | `f64` | べき乗 `x^y`（IEEE 754 / `.NET 11` 準拠）を返す | [例](../../examples/System/Math.md#pow) |
| `powi` | 独自拡張（Rust `f64::powi` 相当） | `f64` | 整数指数によるべき乗 `x^n` を返す | [例](../../examples/System/Math.md#powi) |
| `cbrt` | `Math.Cbrt(double)` | `f64` | 立方根 `cbrt(x)`（負数・サブノーマル対応）を返す | [例](../../examples/System/Math.md#cbrt) |
| `hypot` | `Double.Hypot(double, double)` 相当 | `f64` | ユークリッドノルム `sqrt(x^2 + y^2)` を返す | [例](../../examples/System/Math.md#hypot) |
| `sinh` | `Math.Sinh(double)` | `f64` | 双曲線正弦 `sinh(x)` を返す | [例](../../examples/System/Math.md#sinh) |
| `cosh` | `Math.Cosh(double)` | `f64` | 双曲線余弦 `cosh(x)` を返す | [例](../../examples/System/Math.md#cosh) |
| `tanh` | `Math.Tanh(double)` | `f64` | 双曲線正接 `tanh(x)` を返す | [例](../../examples/System/Math.md#tanh) |
| `asinh` | `Math.Asinh(double)` | `f64` | 逆双曲線正弦 `asinh(x)` を返す | [例](../../examples/System/Math.md#asinh) |
| `acosh` | `Math.Acosh(double)` | `f64` | 逆双曲線余弦 `acosh(x)` を返す | [例](../../examples/System/Math.md#acosh) |
| `atanh` | `Math.Atanh(double)` | `f64` | 逆双曲線正接 `atanh(x)` を返す | [例](../../examples/System/Math.md#atanh) |

---

## メソッド詳細

### abs

[コード例を見る](../../examples/System/Math.md#abs)

```rust
pub const fn abs(x: f64) -> f64
```

`x` の符号ビット（最上位ビット）をクリアして絶対値を返します。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
* **戻り値：** `x` の絶対値
* **エラー・境界挙動：** `-0.0` は `+0.0`、`-Infinity` は `+Infinity` になります。`NaN` は符号ビットが `0` の `NaN` を返します。

### copysign

[コード例を見る](../../examples/System/Math.md#copysign)

```rust
pub const fn copysign(x: f64, y: f64) -> f64
```

`x` の絶対値ビット列と `y` の符号ビットを組み合わせた `f64` を返します（v1.0 互換名。`.NET` 命名別名は [`copy_sign`](#copy_sign)）。

* **引数：**
  * `x: f64` — 絶対値（大きさ）を取り出す値
  * `y: f64` — 符号ビットを取り出す値
* **戻り値：** 大きさが `|x|`、符号ビットが `y` に一致する `f64`
* **エラー・境界挙動：** `y` が `-0.0` や負符号の `NaN` の場合も負符号ビットが転写されます（例：`copysign(3.0, -0.0)` は `-3.0`）。

### copy_sign

[コード例を見る](../../examples/System/Math.md#copy_sign)

```rust
pub const fn copy_sign(x: f64, y: f64) -> f64
```

`x` の絶対値と `y` の符号ビットを組み合わせた `f64` を返します。内部で [`copysign`](#copysign) を呼び出す `.NET` `CopySign` 命名互換の別名です。

* **引数：**
  * `x: f64` — 絶対値（大きさ）を取り出す値
  * `y: f64` — 符号ビットを取り出す値
* **戻り値：** 大きさが `|x|`、符号ビットが `y` に一致する `f64`
* **エラー・境界挙動：** `y` が `-0.0` や負符号の `NaN` の場合も負符号ビットが転写されます。

### signum

[コード例を見る](../../examples/System/Math.md#signum)

```rust
pub const fn signum(x: f64) -> f64
```

`x` の符号を表す倍精度浮動小数点数（`1.0` / `-1.0` / `NaN`）を返します。

* **引数：**
  * `x: f64` — 符号を判定する値
* **戻り値：** 符号に応じた `1.0`、`-1.0`、または `f64::NAN`
* **エラー・境界挙動：** `NaN` に対しては `f64::NAN`、`+0.0`・正の数・`+Infinity` に対しては `1.0`、`-0.0`・負の数・`-Infinity` に対しては `-1.0` を返します（`.NET` の `Math.Sign(0.0) == 0` とは異なります）。

### trunc

[コード例を見る](../../examples/System/Math.md#trunc)

```rust
pub const fn trunc(x: f64) -> f64
```

`0` 方向へ切り捨てた整数部を返します。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
* **戻り値：** `0` 方向へ切り捨てた整数値
* **エラー・境界挙動：** `|x| < 1.0`（`-0.5`・`+0.5`・`-0.0`・`+0.0` を含む）では `x` の符号を保持した `±0.0` を返します（例：`trunc(-0.5)` は `-0.0`）。`|x| >= 2^52`・`±Infinity`・`NaN` はそのまま `x` を返します。

### floor

[コード例を見る](../../examples/System/Math.md#floor)

```rust
pub const fn floor(x: f64) -> f64
```

負の無限大方向へ切り下げた最大の整数（`<= x`）を返します。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
* **戻り値：** `x` 以下の最大の整数値
* **エラー・境界挙動：** `+0.0`・`-0.0`・`±Infinity`・`NaN`・`|x| >= 2^52` はそのまま `x` を返します（`floor(-0.0)` は `-0.0`）。`-1.0 < x < 0.0` は `-1.0`、`0.0 < x < 1.0` は `+0.0` を返します。

### ceil

[コード例を見る](../../examples/System/Math.md#ceil)

```rust
pub const fn ceil(x: f64) -> f64
```

正の無限大方向へ切り上げた最小の整数（`>= x`）を返します。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
* **戻り値：** `x` 以上の最小の整数値
* **エラー・境界挙動：** `+0.0`・`-0.0`・`±Infinity`・`NaN`・`|x| >= 2^52` はそのまま `x` を返します。`-1.0 < x < 0.0` は `-0.0`、`0.0 < x < 1.0` は `1.0` を返します。

### round

[コード例を見る](../../examples/System/Math.md#round)

```rust
pub const fn round(x: f64) -> f64
```

最近接偶数丸め（[`MidpointRounding::ToEven`](./types/MidpointRounding.md)）で最も近い整数へ丸めます。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
* **戻り値：** 最近接偶数丸めされた整数値
* **エラー・境界挙動：** `0.5 -> 0.0`、`-0.5 -> -0.0`、`1.5 -> 2.0`、`2.5 -> 2.0`、`3.5 -> 4.0` となります。IEEE 754 ビット直接判定のため、`0.49999999999999994`（`0x3FDF_FFFF_FFFF_FFFF`）のような `0.5` の 1 ULP 手前の値でも二重丸めを起こさず `0.0`（負側は `-0.0`）を返します。`±Infinity`・`NaN`・`|x| >= 2^52` はそのまま `x` を返します。

### round_away_from_zero

[コード例を見る](../../examples/System/Math.md#round_away_from_zero)

```rust
pub const fn round_away_from_zero(x: f64) -> f64
```

四捨五入（[`MidpointRounding::AwayFromZero`](./types/MidpointRounding.md)）で最も近い整数へ丸めます。中間値は `0` から遠ざかる方向へ丸めます。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
* **戻り値：** 四捨五入された整数値
* **エラー・境界挙動：** `0.5 -> 1.0`、`-0.5 -> -1.0`、`2.5 -> 3.0`、`-2.5 -> -3.0` となります。`0.49999999999999994` は `0.0`、`-0.49999999999999994` は `-0.0` を返します。`±Infinity`・`NaN`・`|x| >= 2^52` はそのまま `x` を返します。

### round_with_mode

[コード例を見る](../../examples/System/Math.md#round_with_mode)

```rust
pub const fn round_with_mode(x: f64, mode: MidpointRounding) -> f64
```

指定した [`MidpointRounding`](./types/MidpointRounding.md) モードに従って `x` を整数へ丸めます。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
  * `mode: MidpointRounding` — 丸め規則（5 バリアント）
* **戻り値：** 指定規則で丸められた整数値
* **エラー・境界挙動：** `ToEven` は [`round`](#round)、`AwayFromZero` は [`round_away_from_zero`](#round_away_from_zero)、`ToZero` は [`trunc`](#trunc)、`ToNegativeInfinity` は [`floor`](#floor)、`ToPositiveInfinity` は [`ceil`](#ceil) へディスパッチされます。

### fract

[コード例を見る](../../examples/System/Math.md#fract)

```rust
pub const fn fract(x: f64) -> f64
```

`x` の小数部（`x - Math::trunc(x)`）を返します。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
* **戻り値：** `x` の小数部（例：`3.25 -> 0.25`, `-3.25 -> -0.25`）
* **エラー・境界挙動：** `NaN` はそのまま `x`（`NaN`）、`±Infinity` は `f64::NAN` を返します。`±0.0` の差分結果は `+0.0` となります。

### sqrt

[コード例を見る](../../examples/System/Math.md#sqrt)

```rust
pub const fn sqrt(x: f64) -> f64
```

IEEE 754 準拠（0.5 ULP 精度・最近接偶数丸め）で `x` の平方根を算出します。`u128` 整数シフト開平法による `const fn` 実装です。

* **引数：**
  * `x: f64` — 平方根を求める値
* **戻り値：** `x` の正の平方根
* **エラー・境界挙動：** `+0.0` は `+0.0`、`-0.0` は `-0.0` を返します。負の非ゼロ値（`-Infinity` を含む）は `f64::NAN`、`+Infinity` は `+Infinity`、`NaN` はそのまま `x` を返します。最小非正規化数 `f64::from_bits(1)` を含むサブノーマル数も正規化して正確に算出します。

### fused_multiply_add

[コード例を見る](../../examples/System/Math.md#fused_multiply_add)

```rust
pub const fn fused_multiply_add(x: f64, y: f64, z: f64) -> f64
```

256 ビット整数演算（`U256`）と Guard / Round / Sticky ビットによる単一最近接偶数丸めで、中間丸め誤差なしの積和演算 `(x * y) + z`（0 ULP 厳密）を返します。

* **引数：**
  * `x: f64` — 乗算の被乗数
  * `y: f64` — 乗算の乗数
  * `z: f64` — 加算される項
* **戻り値：** `(x * y) + z` の厳密値を 1 回だけ最近接偶数丸めした `f64`
* **エラー・境界挙動：** いずれかが `NaN` なら Quiet `NaN`（`0x7FF8_0000_0000_0000`）を返します。`±Infinity * ±0.0`、および積と `z` が異符号の無限大同士になる場合は `NaN` を返します。完全相殺時は `+0.0` を返し、乗積と `z` がともにゼロの場合は積の符号ビットと `z` の符号ビットの論理積を符号として返します（双方 `-0.0` の場合のみ `-0.0`）。サブノーマル境界も単一丸めで厳密に処理されます。

### fma

[コード例を見る](../../examples/System/Math.md#fma)

```rust
pub const fn fma(x: f64, y: f64, z: f64) -> f64
```

単一丸め積和演算 [`fused_multiply_add`](#fused_multiply_add) の短縮別名です。

* **引数：**
  * `x: f64` — 乗算の被乗数
  * `y: f64` — 乗算の乗数
  * `z: f64` — 加算される項
* **戻り値：** `(x * y) + z` の単一最近接偶数丸め結果（0 ULP 厳密）
* **エラー・境界挙動：** `NaN`・無限大・ゼロ積・完全相殺・サブノーマル境界の振る舞いは [`fused_multiply_add`](#fused_multiply_add) と完全一致します。

### bit_increment

[コード例を見る](../../examples/System/Math.md#bit_increment)

```rust
pub const fn bit_increment(x: f64) -> f64
```

`x` より大きい最小の表現可能な `f64` 値を返します（`.NET` `BitIncrement` 相当）。

* **引数：**
  * `x: f64` — 基準となる値
* **戻り値：** `x` の正方向隣の表現可能な `f64`
* **エラー・境界挙動：** `NaN` および `+Infinity` はそのまま `x` を返します。`+0.0` と `-0.0` はともに最小正非正規化数 `f64::from_bits(1)` を返します。`f64::MAX` は `+Infinity`、`-Infinity` は `f64::MIN` を返します。

### bit_decrement

[コード例を見る](../../examples/System/Math.md#bit_decrement)

```rust
pub const fn bit_decrement(x: f64) -> f64
```

`x` より小さい最大の表現可能な `f64` 値を返します（`.NET` `BitDecrement` 相当）。

* **引数：**
  * `x: f64` — 基準となる値
* **戻り値：** `x` の負方向隣の表現可能な `f64`
* **エラー・境界挙動：** `NaN` および `-Infinity` はそのまま `x` を返します。`+0.0` と `-0.0` はともに `-f64::from_bits(1)` を返します。`f64::MIN` は `-Infinity`、`+Infinity` は `f64::MAX` を返します。

### ilog_b

[コード例を見る](../../examples/System/Math.md#ilog_b)

```rust
pub const fn ilog_b(x: f64) -> i32
```

底 2 の整数指数部を返します（`.NET` `ILogB` 完全準拠）。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
* **戻り値：** 正規化された 2 進指数（`1.0 -> 0`, `8.0 -> 3`, `f64::from_bits(1) -> -1074`）
* **エラー・境界挙動：** `+0.0` と `-0.0` は `i32::MIN`、`NaN`・`+Infinity`・`-Infinity` は `i32::MAX` を返します。非正規化数は正規化後の指数を正確に返します。

### scale_b

[コード例を見る](../../examples/System/Math.md#scale_b)

```rust
pub const fn scale_b(x: f64, n: i32) -> f64
```

`x * 2^n` を IEEE 754 準拠（0 ULP 完全一致）で正確に計算して返します（`.NET` `ScaleB` 相当）。

* **引数：**
  * `x: f64` — 被乗数
  * `n: i32` — 2 の指数
* **戻り値：** `x * 2^n` を最近接偶数丸めした `f64`
* **エラー・境界挙動：** `±0.0`・`±Infinity`・`NaN` はそのまま `x` を返します。結果指数が `1023` を超える場合は `x` と同符号の `±Infinity` へオーバーフローし、`-1022` 未満のサブノーマル域では最近接偶数丸めを行い、さらに小さい場合は `x` と同符号の `±0.0` へアンダーフローします。

### ieee_remainder

[コード例を見る](../../examples/System/Math.md#ieee_remainder)

```rust
pub const fn ieee_remainder(x: f64, y: f64) -> f64
```

IEEE 754 剰余 `x - n * y`（`n` は `x / y` に最も近い整数、ちょうど中間時は偶数を選択）を 2 進長除算により厳密に返します。

* **引数：**
  * `x: f64` — 被除数
  * `y: f64` — 除数
* **戻り値：** 誤差 0 の厳密剰余（`|result| <= |y| / 2`）
* **エラー・境界挙動：** `x` が `±Infinity` または `NaN`、もしくは `y` が `NaN` または `±0.0` の場合は `f64::NAN` を返します。`y` が `±Infinity` または `x == ±0.0` の場合は `x` を返します。割り切れた場合のゼロ剰余は `x` の符号を保持します（例：`ieee_remainder(-4.0, 2.0)` は `-0.0`）。

### min

[コード例を見る](../../examples/System/Math.md#min)

```rust
pub const fn min(x: f64, y: f64) -> f64
```

2 つの `f64` のうち小さい方を返します。

* **引数：**
  * `x: f64` — 比較する 1 つ目の値
  * `y: f64` — 比較する 2 つ目の値
* **戻り値：** `x` と `y` の最小値
* **エラー・境界挙動：** 片方でも `NaN` の場合は `f64::NAN` を伝播します。`-0.0` と `+0.0` の比較では `-0.0` を返します。

### max

[コード例を見る](../../examples/System/Math.md#max)

```rust
pub const fn max(x: f64, y: f64) -> f64
```

2 つの `f64` のうち大きい方を返します。

* **引数：**
  * `x: f64` — 比較する 1 つ目の値
  * `y: f64` — 比較する 2 つ目の値
* **戻り値：** `x` と `y` の最大値
* **エラー・境界挙動：** 片方でも `NaN` の場合は `f64::NAN` を伝播します。`-0.0` と `+0.0` の比較では `+0.0` を返します。

### min_magnitude

[コード例を見る](../../examples/System/Math.md#min_magnitude)

```rust
pub const fn min_magnitude(x: f64, y: f64) -> f64
```

絶対値が小さい方の値を返します（`.NET` `MinMagnitude` 準拠）。

* **引数：**
  * `x: f64` — 比較する 1 つ目の値
  * `y: f64` — 比較する 2 つ目の値
* **戻り値：** 絶対値が小さい方の値
* **エラー・境界挙動：** 片方でも `NaN` の場合は `f64::NAN` を返します。絶対値が等しい場合は [`min`](#min) の規則に従い負側を優先します（例：`min_magnitude(-2.0, 2.0)` は `-2.0`、`min_magnitude(-0.0, 0.0)` は `-0.0`）。

### max_magnitude

[コード例を見る](../../examples/System/Math.md#max_magnitude)

```rust
pub const fn max_magnitude(x: f64, y: f64) -> f64
```

絶対値が大きい方の値を返します（`.NET` `MaxMagnitude` 準拠）。

* **引数：**
  * `x: f64` — 比較する 1 つ目の値
  * `y: f64` — 比較する 2 つ目の値
* **戻り値：** 絶対値が大きい方の値
* **エラー・境界挙動：** 片方でも `NaN` の場合は `f64::NAN` を返します。絶対値が等しい場合は [`max`](#max) の規則に従い正側を優先します（例：`max_magnitude(-2.0, 2.0)` は `2.0`、`max_magnitude(-0.0, 0.0)` は `+0.0`）。

### try_clamp

[コード例を見る](../../examples/System/Math.md#try_clamp)

```rust
pub const fn try_clamp(value: f64, min: f64, max: f64) -> Result<f64, MathError>
```

`value` を閉区間 `[min, max]` の範囲へ収めます。範囲が不正な場合は [`MathError`](./types/MathError.md) を返します。

* **引数：**
  * `value: f64` — 制限対象の値
  * `min: f64` — 下限値
  * `max: f64` — 上限値
* **戻り値：** 範囲制限された `Ok(f64)`、または範囲違反時の `Err(MathError)`
* **エラー・境界挙動：** `min > max` の場合は `MathErrorKind::InvalidRange`（メッセージ：`"clamp の最小値が最大値を上回っています"`）を返します。`min > max` が成立せず、`value`・`min`・`max` のいずれかが `NaN` の場合は `Ok(f64::NAN)` を返します。

### clamp

[コード例を見る](../../examples/System/Math.md#clamp)

```rust
pub const fn clamp(value: f64, min: f64, max: f64) -> f64
```

`value` を閉区間 `[min, max]` の範囲へ収めます。内部で [`try_clamp`](#try_clamp) を呼び出し、エラー時は `f64::NAN` を返します（Panic-Free）。

* **引数：**
  * `value: f64` — 制限対象の値
  * `min: f64` — 下限値
  * `max: f64` — 上限値
* **戻り値：** 範囲制限された `f64`
* **エラー・境界挙動：** `min > max` の場合、およびいずれかの引数が `NaN` の場合は `f64::NAN` を返します。

### div_rem_i32

[コード例を見る](../../examples/System/Math.md#div_rem_i32)

```rust
pub const fn div_rem_i32(a: i32, b: i32) -> Result<(i32, i32), MathError>
```

32 ビット符号付き整数の商と剰余 `(a / b, a % b)` を返します。

* **引数：**
  * `a: i32` — 被除数
  * `b: i32` — 除数
* **戻り値：** 成功時は `Ok((商, 剰余))`、失敗時は `Err(MathError)`
* **エラー・境界挙動：** `b == 0` の場合は `MathErrorKind::DivideByZero`（`"32ビット整数除算でゼロ除算が発生しました"`）、`a == i32::MIN && b == -1` の場合は `MathErrorKind::Overflow`（`"32ビット整数除算がオーバーフローしました"`）を返します。

### div_rem_i64

[コード例を見る](../../examples/System/Math.md#div_rem_i64)

```rust
pub const fn div_rem_i64(a: i64, b: i64) -> Result<(i64, i64), MathError>
```

64 ビット符号付き整数の商と剰余 `(a / b, a % b)` を返します。

* **引数：**
  * `a: i64` — 被除数
  * `b: i64` — 除数
* **戻り値：** 成功時は `Ok((商, 剰余))`、失敗時は `Err(MathError)`
* **エラー・境界挙動：** `b == 0` の場合は `MathErrorKind::DivideByZero`（`"64ビット整数除算でゼロ除算が発生しました"`）、`a == i64::MIN && b == -1` の場合は `MathErrorKind::Overflow`（`"64ビット整数除算がオーバーフローしました"`）を返します。

### div_rem_i128

[コード例を見る](../../examples/System/Math.md#div_rem_i128)

```rust
pub const fn div_rem_i128(a: i128, b: i128) -> Result<(i128, i128), MathError>
```

128 ビット符号付き整数の商と剰余 `(a / b, a % b)` を返します。

* **引数：**
  * `a: i128` — 被除数
  * `b: i128` — 除数
* **戻り値：** 成功時は `Ok((商, 剰余))`、失敗時は `Err(MathError)`
* **エラー・境界挙動：** `b == 0` の場合は `MathErrorKind::DivideByZero`（`"128ビット整数除算でゼロ除算が発生しました"`）、`a == i128::MIN && b == -1` の場合は `MathErrorKind::Overflow`（`"128ビット整数除算がオーバーフローしました"`）を返します。

### big_mul

[コード例を見る](../../examples/System/Math.md#big_mul)

```rust
pub const fn big_mul(a: i64, b: i64) -> i128
```

2 つの `i64` の完全積（オーバーフローなし）を `i128` として返します（`.NET` `BigMul` 相当）。

* **引数：**
  * `a: i64` — 被乗数
  * `b: i64` — 乗数
* **戻り値：** `(a as i128) * (b as i128)` の完全な 128 ビット符号付き積
* **エラー・境界挙動：** 全入力範囲（`i64::MIN * i64::MIN` を含む）でオーバーフローせず正確な結果を返します。

### big_mul_u64

[コード例を見る](../../examples/System/Math.md#big_mul_u64)

```rust
pub const fn big_mul_u64(a: u64, b: u64) -> u128
```

2 つの `u64` の完全積（オーバーフローなし）を `u128` として返します。

* **引数：**
  * `a: u64` — 被乗数
  * `b: u64` — 乗数
* **戻り値：** `(a as u128) * (b as u128)` の完全な 128 ビット符号なし積
* **エラー・境界挙動：** 全入力範囲（`u64::MAX * u64::MAX` を含む）でオーバーフローせず正確な結果を返します。

### gcd_u64

[コード例を見る](../../examples/System/Math.md#gcd_u64)

```rust
pub const fn gcd_u64(a: u64, b: u64) -> u64
```

ユークリッドの互除法で 2 つの `u64` の最大公約数（GCD）を返します。

* **引数：**
  * `a: u64` — 1 つ目の非負整数
  * `b: u64` — 2 つ目の非負整数
* **戻り値：** `a` と `b` の最大公約数
* **エラー・境界挙動：** `gcd_u64(0, 0)` は `0`、`gcd_u64(a, 0)` は `a`、`gcd_u64(0, b)` は `b` を返します。パニック・オーバーフローは発生しません。

### lcm_u64

[コード例を見る](../../examples/System/Math.md#lcm_u64)

```rust
pub const fn lcm_u64(a: u64, b: u64) -> Option<u64>
```

2 つの `u64` の最小公倍数（LCM）を返します。先に最大公約数で除算してから `checked_mul` を実行するため、不要な中間オーバーフローを回避します。

* **引数：**
  * `a: u64` — 1 つ目の非負整数
  * `b: u64` — 2 つ目の非負整数
* **戻り値：** `u64` に収まる場合は `Some(lcm)`、オーバーフロー時は `None`
* **エラー・境界挙動：** `a == 0 || b == 0` の場合は `Some(0)` を返します。最終積が `u64::MAX` を超える場合は `None` を返します。

### sin

[コード例を見る](../../examples/System/Math.md#sin)

```rust
pub fn sin(x: f64) -> f64
```

正弦 `sin(x)`（ラジアン）を倍精度拡張多項式と Cody-Waite / Payne-Hanek 区間縮小で返します。

* **引数：**
  * `x: f64` — ラジアン単位の角度
* **戻り値：** `[-1.0, 1.0]` の正弦値
* **エラー・境界挙動：** `NaN` および `±Infinity` は `f64::NAN` を返します。`+0.0` は `+0.0`、`-0.0` は `-0.0` を保持します。`±f64::MAX` までの大引数も Payne-Hanek 法で縮小します。

### cos

[コード例を見る](../../examples/System/Math.md#cos)

```rust
pub fn cos(x: f64) -> f64
```

余弦 `cos(x)`（ラジアン）を倍精度拡張多項式と Cody-Waite / Payne-Hanek 区間縮小で返します。

* **引数：**
  * `x: f64` — ラジアン単位の角度
* **戻り値：** `[-1.0, 1.0]` の余弦値
* **エラー・境界挙動：** `NaN` および `±Infinity` は `f64::NAN` を返します。`+0.0` および `-0.0` は `1.0` を返します。`±f64::MAX` までの大引数も Payne-Hanek 法で縮小します。

### sin_cos

[コード例を見る](../../examples/System/Math.md#sin_cos)

```rust
pub fn sin_cos(x: f64) -> (f64, f64)
```

区間縮小を共有して正弦と余弦の組 `(sin(x), cos(x))` を同時に返します（`.NET` `SinCos` 相当）。

* **引数：**
  * `x: f64` — ラジアン単位の角度
* **戻り値：** `(sin(x), cos(x))` のタプル
* **エラー・境界挙動：** `NaN` および `±Infinity` は `(f64::NAN, f64::NAN)` を返します。`±0.0` は `(x, 1.0)` を返します。

### tan

[コード例を見る](../../examples/System/Math.md#tan)

```rust
pub fn tan(x: f64) -> f64
```

正接 `tan(x)`（ラジアン）を倍精度拡張 `sin` / `cos` の商として返します。

* **引数：**
  * `x: f64` — ラジアン単位の角度
* **戻り値：** 正接値
* **エラー・境界挙動：** `NaN` および `±Infinity` は `f64::NAN` を返します。`+0.0` は `+0.0`、`-0.0` は `-0.0` を保持します。`±f64::MAX` までの大引数も Payne-Hanek 法で縮小します。

### sin_pi

[コード例を見る](../../examples/System/Math.md#sin_pi)

```rust
pub fn sin_pi(x: f64) -> f64
```

`sin(x * π)` を半回転単位の厳密縮小で返します（`.NET` `SinPi` 準拠）。

* **引数：**
  * `x: f64` — π の倍数で表した角度（`x = 1.0` で π ラジアン）
* **戻り値：** `[-1.0, 1.0]` の `sin(x * π)`
* **エラー・境界挙動：** `NaN` および `±Infinity` は `f64::NAN` を返します。整数点（`|x| >= 2^52` の大整数を含む）では `x` の符号を保持した厳密な `±0.0` を返します（例：`sin_pi(1.0)` は `+0.0`、`sin_pi(-1.0)` は `-0.0`）。

### cos_pi

[コード例を見る](../../examples/System/Math.md#cos_pi)

```rust
pub fn cos_pi(x: f64) -> f64
```

`cos(x * π)` を半回転単位の厳密縮小で返します（`.NET` `CosPi` 準拠）。

* **引数：**
  * `x: f64` — π の倍数で表した角度（`x = 0.5` で π / 2 ラジアン）
* **戻り値：** `[-1.0, 1.0]` の `cos(x * π)`
* **エラー・境界挙動：** `NaN` および `±Infinity` は `f64::NAN` を返します。`±0.0` は `1.0`、半整数点（`±0.5`, `±1.5`, ...）では厳密な `+0.0` を返します。`|x| >= 2^52` は偶数・奇数の整数として評価されます。

### tan_pi

[コード例を見る](../../examples/System/Math.md#tan_pi)

```rust
pub fn tan_pi(x: f64) -> f64
```

`tan(x * π)` を返します（IEEE 754 `tanPi` / `.NET` `TanPi` 準拠）。

* **引数：**
  * `x: f64` — π の倍数で表した角度
* **戻り値：** `tan(x * π)` の値
* **エラー・境界挙動：** `NaN` および `±Infinity` は `f64::NAN` を返します。`±0.0` は `x` を返します。厳密な半整数・整数境界では `q = round(2 * x) mod 4` に応じて、偶数象限（`0`）は `x` と同符号の `±0.0`（例：`tan_pi(2.0)` は `+0.0`）、`2` は `x` の反転符号の `±0.0`（例：`tan_pi(1.0)` は `-0.0`）、`1`（`0.5`, `-1.5` 等）は `+Infinity`、`3`（`1.5`, `-0.5` 等）は `-Infinity` を返します。

### asin

[コード例を見る](../../examples/System/Math.md#asin)

```rust
pub fn asin(x: f64) -> f64
```

逆正弦 `asin(x)` を倍精度拡張（`HiLo`）評価で返します。

* **引数：**
  * `x: f64` — `[-1.0, 1.0]` の入力値
* **戻り値：** `[-π/2, π/2]` のラジアン角度
* **エラー・境界挙動：** `NaN` および `|x| > 1.0` は `f64::NAN` を返します。`±0.0` は符号を保持した `x`、`±1.0` は `±Math::FRAC_PI_2` を返します。

### acos

[コード例を見る](../../examples/System/Math.md#acos)

```rust
pub fn acos(x: f64) -> f64
```

逆余弦 `acos(x)` を倍精度拡張（`HiLo`）評価で返します。

* **引数：**
  * `x: f64` — `[-1.0, 1.0]` の入力値
* **戻り値：** `[0, π]` のラジアン角度
* **エラー・境界挙動：** `NaN` および `|x| > 1.0` は `f64::NAN` を返します。`1.0` は `0.0`、`-1.0` は `Math::PI`、`±0.0` は `Math::FRAC_PI_2` を返します。

### atan

[コード例を見る](../../examples/System/Math.md#atan)

```rust
pub fn atan(x: f64) -> f64
```

逆正接 `atan(x)` を中心点分割と倍精度拡張（`HiLo`）テイラー展開で返します。

* **引数：**
  * `x: f64` — 任意の倍精度浮動小数点数
* **戻り値：** `[-π/2, π/2]` のラジアン角度
* **エラー・境界挙動：** `NaN` は `f64::NAN`、`±0.0` は符号を保持した `x`、`±Infinity` は `±Math::FRAC_PI_2` を返します。

### atan2

[コード例を見る](../../examples/System/Math.md#atan2)

```rust
pub fn atan2(y: f64, x: f64) -> f64
```

座標 `(x, y)` の偏角 `atan2(y, x)` を返します（IEEE 754 / `.NET 11` 完全準拠）。極大・極小の比率でもオーバーフローやアンダーフローを避けるよう正規化除算を行います。

* **引数：**
  * `y: f64` — 縦軸（y）座標
  * `x: f64` — 横軸（x）座標
* **戻り値：** `[-π, π]` のラジアン角度
* **エラー・境界挙動：**
  * `x` または `y` が `NaN` の場合は `f64::NAN`。
  * `y == ±0.0` の場合：`x` の符号ビットが負（`-0.0` を含む）なら `copysign(PI, y)`、正なら `y`（`atan2(0.0, 0.0) -> +0.0`, `atan2(-0.0, 0.0) -> -0.0`, `atan2(0.0, -0.0) -> +PI`, `atan2(-0.0, -0.0) -> -PI`）。
  * `x == ±0.0` かつ `y != 0.0` の場合：`y` の符号に応じて `±FRAC_PI_2`。
  * `y` と `x` がともに無限大の場合：`x` が正なら `±FRAC_PI_4`、負なら `±3 * FRAC_PI_4`（符号は `y` に一致）。
  * `y` のみ無限大の場合：`y` の符号に応じて `±FRAC_PI_2`。
  * `x` のみ無限大の場合：`x` が負なら `copysign(PI, y)`、正なら `copysign(0.0, y)`。

### exp

[コード例を見る](../../examples/System/Math.md#exp)

```rust
pub fn exp(x: f64) -> f64
```

自然指数関数 `e^x` を返します。半角縮小と倍精度拡張（`HiLo`）カーネルにより高精度に評価します。

* **引数：**
  * `x: f64` — 指数
* **戻り値：** `e^x`
* **エラー・境界挙動：** `NaN` は `f64::NAN`、`±0.0` は `1.0` を返します。`x > 710.5`（`+Infinity` を含む）は `+Infinity`、`x < -746.0`（`-Infinity` を含む）は `+0.0` を返します。

### exp2

[コード例を見る](../../examples/System/Math.md#exp2)

```rust
pub fn exp2(x: f64) -> f64
```

2 の累乗 `2^x` を返します。整数べきは [`scale_b`](#scale_b) と同じスケーリング経路で 0 ULP 完全一致となります。

* **引数：**
  * `x: f64` — 指数
* **戻り値：** `2^x`
* **エラー・境界挙動：** `NaN` は `f64::NAN`、`±0.0` は `1.0` を返します。`x >= 1024.0` は `+Infinity`、`x <= -1075.0` は `+0.0` を返します。

### exp10

[コード例を見る](../../examples/System/Math.md#exp10)

```rust
pub fn exp10(x: f64) -> f64
```

10 の累乗 `10^x` を返します。`1..=22` の整数べきは厳密積算により 0 ULP 完全一致となります。

* **引数：**
  * `x: f64` — 指数
* **戻り値：** `10^x`
* **エラー・境界挙動：** `NaN` は `f64::NAN`、`±0.0` は `1.0` を返します。`x > 308.254_715_559_916_75` は `+Infinity`、`x < -324.0` は `+0.0` を返します。

### exp_m1

[コード例を見る](../../examples/System/Math.md#exp_m1)

```rust
pub fn exp_m1(x: f64) -> f64
```

`e^x - 1` を計算します。`|x| < ln(2)/2`（約 `0.34657359`）では直接テイラー＋倍角公式で評価し、微小引数での桁落ちを回避します。

* **引数：**
  * `x: f64` — 指数
* **戻り値：** `e^x - 1`
* **エラー・境界挙動：** `NaN` は `f64::NAN`、`±0.0` は符号を保持した `x` を返します。`x > 709.782_712_893_384` は `+Infinity`、`x < -37.5` は `-1.0` を返します。

### ln

[コード例を見る](../../examples/System/Math.md#ln)

```rust
pub fn ln(x: f64) -> f64
```

自然対数 `ln(x)` を倍精度拡張（`HiLo`）の `atanh` 型級数で高精度に返します。

* **引数：**
  * `x: f64` — 正の倍精度浮動小数点数
* **戻り値：** 自然対数 `ln(x)`
* **エラー・境界挙動：** `NaN` または `x < 0.0` は `f64::NAN`、`±0.0` は `-Infinity`、`+Infinity` は `+Infinity`、`1.0` は `+0.0` を返します。

### log

[コード例を見る](../../examples/System/Math.md#log)

```rust
pub fn log(x: f64) -> f64
```

自然対数 `ln(x)` の `.NET` `Log` 命名互換の別名です。内部で [`ln`](#ln) を呼び出します。

* **引数：**
  * `x: f64` — 正の倍精度浮動小数点数
* **戻り値：** 自然対数 `ln(x)`
* **エラー・境界挙動：** `NaN`・負数・`±0.0`・`+Infinity`・`1.0` の境界挙動は [`ln`](#ln) と完全一致します。

### log_with_base

[コード例を見る](../../examples/System/Math.md#log_with_base)

```rust
pub fn log_with_base(x: f64, new_base: f64) -> f64
```

任意の底 `new_base` に対する `x` の対数を返します（`.NET 11` `Math.Log(x, newBase)` 準拠）。

* **引数：**
  * `x: f64` — 真数
  * `new_base: f64` — 対数の底
* **戻り値：** `new_base` を底とする `x` の対数
* **エラー・境界挙動：**
  * `x` または `new_base` が `NaN`、`new_base == 1.0`、`x < 0.0`、`new_base < 0.0` の場合は `f64::NAN`。
  * `x == 1.0` の場合：`new_base < 1.0`（`0.0` を含む）なら `-0.0`、`new_base > 1.0`（`+Infinity` を含む）なら `+0.0`。
  * `x == 0.0` の場合：`new_base == 0.0` または `+Infinity` なら `f64::NAN`、`new_base > 1.0` なら `-Infinity`、`0.0 < new_base < 1.0` なら `+Infinity`。
  * `x == +Infinity` の場合：`new_base == 0.0` または `+Infinity` なら `f64::NAN`、`new_base > 1.0` なら `+Infinity`、`0.0 < new_base < 1.0` なら `-Infinity`。
  * 有限の `x > 0.0`（`x != 1.0`）に対して `new_base == 0.0` または `+Infinity` の場合は `f64::NAN`。
  * `x == new_base` の場合は `1.0`。

### ln_1p

[コード例を見る](../../examples/System/Math.md#ln_1p)

```rust
pub fn ln_1p(x: f64) -> f64
```

`ln(1 + x)` を返します。`|x| < 0.25` では直接 `atanh` 型級数で評価し、微小引数での桁落ちを回避します。

* **引数：**
  * `x: f64` — `-1.0` 以上の倍精度浮動小数点数
* **戻り値：** `ln(1 + x)`
* **エラー・境界挙動：** `NaN` または `x < -1.0` は `f64::NAN`、`-1.0` は `-Infinity`、`±0.0` は符号を保持した `x`、`+Infinity` は `+Infinity` を返します。

### log2

[コード例を見る](../../examples/System/Math.md#log2)

```rust
pub fn log2(x: f64) -> f64
```

2 を底とする対数 `log2(x)` を返します。2 の整数べき乗（`2^k`）では厳密な指数 `k as f64` を返し 0 ULP 完全一致となります。

* **引数：**
  * `x: f64` — 正の倍精度浮動小数点数
* **戻り値：** `log2(x)`
* **エラー・境界挙動：** `NaN` または `x < 0.0` は `f64::NAN`、`±0.0` は `-Infinity`、`+Infinity` は `+Infinity` を返します。

### log10

[コード例を見る](../../examples/System/Math.md#log10)

```rust
pub fn log10(x: f64) -> f64
```

10 を底とする対数 `log10(x)` を返します。`10^1..=10^22` の厳密整数べきは 0 ULP 完全一致となります。

* **引数：**
  * `x: f64` — 正の倍精度浮動小数点数
* **戻り値：** `log10(x)`
* **エラー・境界挙動：** `NaN` または `x < 0.0` は `f64::NAN`、`±0.0` は `-Infinity`、`+Infinity` は `+Infinity`、`1.0` は `+0.0` を返します。

### pow

[コード例を見る](../../examples/System/Math.md#pow)

```rust
pub fn pow(x: f64, y: f64) -> f64
```

べき乗 `x^y` を返します（IEEE 754 / `.NET 11` 特殊値完全準拠）。`|x| == 2.0` かつ `|y| <= 2000.0` の整数指数は厳密スケーリング、`|y| <= 64.0` の整数指数は [`powi`](#powi) で高精度化します。

* **引数：**
  * `x: f64` — 底
  * `y: f64` — 指数
* **戻り値：** `x^y`
* **エラー・境界挙動：**
  * `y == ±0.0` または `x == 1.0` の場合は他方が `NaN` や `±Infinity` でも `1.0`。
  * 上記以外で `x` または `y` が `NaN` の場合は `f64::NAN`。
  * `x == ±0.0` の場合：`y < 0.0` では `x` が `-0.0` かつ `y` が奇整数のとき `-Infinity`（それ以外は `+Infinity`）、`y > 0.0` では `x` が `-0.0` かつ `y` が奇整数のとき `-0.0`（それ以外は `+0.0`）。
  * `y == ±Infinity` の場合：`|x| == 1.0` なら `1.0`、それ以外は `(|x| < 1.0) == (y < 0.0)` のとき `+Infinity`、そうでないとき `+0.0`。
  * `x == ±Infinity` の場合：`y < 0.0` では `x == -Infinity` かつ `y` が奇整数のとき `-0.0`（それ以外は `+0.0`）、`y > 0.0` では `x == -Infinity` かつ `y` が奇整数のとき `-Infinity`（それ以外は `+Infinity`）。
  * `x < 0.0` かつ `y` が非整数の場合は `f64::NAN`。なお `|y| >= 2^53` の有限値は偶整数として扱います。

### powi

[コード例を見る](../../examples/System/Math.md#powi)

```rust
pub fn powi(x: f64, n: i32) -> f64
```

整数指数 `n` に対するべき乗 `x^n` をバイナリ累乗法で返します。

* **引数：**
  * `x: f64` — 底
  * `n: i32` — 符号付き 32 ビット整数指数
* **戻り値：** `x^n`
* **エラー・境界挙動：** `n == 0` の場合は `x` が `NaN`・`0.0`・`±Infinity` でも常に `1.0` を返します。`n < 0` では `1.0 / x` に対して `n.unsigned_abs()` で反復するため、`n == i32::MIN` でもオーバーフローしません。

### cbrt

[コード例を見る](../../examples/System/Math.md#cbrt)

```rust
pub fn cbrt(x: f64) -> f64
```

立方根 `cbrt(x)` を Halley 反復法と倍精度拡張（`HiLo`）仕上げで返します。負数および非正規化数に対応しています。

* **引数：**
  * `x: f64` — 立方根を求める値
* **戻り値：** `x` の実立方根
* **エラー・境界挙動：** `NaN`・`±Infinity`・`±0.0` は符号を含めてそのまま `x` を返します。負数に対しては負の立方根を返し、最小非正規化数に対しても正の有限値を返します。

### hypot

[コード例を見る](../../examples/System/Math.md#hypot)

```rust
pub fn hypot(x: f64, y: f64) -> f64
```

2 次元ユークリッドノルム `sqrt(x^2 + y^2)` をスケーリングと倍精度拡張（`HiLo`）平方和で算出します。`f64::MAX * 0.5` や非正規化数でも中間オーバーフロー・アンダーフローを起こしません。

* **引数：**
  * `x: f64` — 1 つ目の成分
  * `y: f64` — 2 つ目の成分
* **戻り値：** `sqrt(x^2 + y^2)`
* **エラー・境界挙動：** IEEE 754 準拠で、片方が `±Infinity` の場合はもう片方が `NaN` でも `+Infinity` を返します。それ以外で片方が `NaN` の場合は `f64::NAN` を返します。片方が `±0.0` の場合はもう片方の絶対値を返します。

### sinh

[コード例を見る](../../examples/System/Math.md#sinh)

```rust
pub fn sinh(x: f64) -> f64
```

双曲線正弦 `sinh(x)` を返します。`|x| >= 22.0` では `exp(|x|) * 2^-1` のスケーリング計算を使い、`709.78 <= |x| <= 710.475_860_073_944` の大引数でも早期オーバーフローせず有限値を正確に返します。

* **引数：**
  * `x: f64` — 任意の倍精度浮動小数点数
* **戻り値：** `sinh(x)`
* **エラー・境界挙動：** `NaN`・`±Infinity`・`±0.0` は符号を含めてそのまま `x` を返します。`|x| > 710.475_860_073_944` では `x` と同符号の `±Infinity` を返します。

### cosh

[コード例を見る](../../examples/System/Math.md#cosh)

```rust
pub fn cosh(x: f64) -> f64
```

双曲線余弦 `cosh(x)` を返します。`|x| >= 22.0` では `exp(|x|) * 2^-1` のスケーリング計算を使い、`709.78 <= |x| <= 710.475_860_073_944` の大引数でも有限値を正確に返します。

* **引数：**
  * `x: f64` — 任意の倍精度浮動小数点数
* **戻り値：** `cosh(x)`（常に `1.0` 以上）
* **エラー・境界挙動：** `NaN` は `f64::NAN`、`±Infinity` および `|x| > 710.475_860_073_944` は `+Infinity`、`±0.0` は `1.0` を返します。

### tanh

[コード例を見る](../../examples/System/Math.md#tanh)

```rust
pub fn tanh(x: f64) -> f64
```

双曲線正接 `tanh(x)` を [`exp_m1`](#exp_m1) を用いて桁落ちなく返します。

* **引数：**
  * `x: f64` — 任意の倍精度浮動小数点数
* **戻り値：** `[-1.0, 1.0]` の `tanh(x)`
* **エラー・境界挙動：** `NaN` および `±0.0` は符号を含めてそのまま `x` を返します。`|x| >= 22.0`（`±Infinity` を含む）は `copysign(1.0, x)`（`±1.0`）を返します。

### asinh

[コード例を見る](../../examples/System/Math.md#asinh)

```rust
pub fn asinh(x: f64) -> f64
```

逆双曲線正弦 `asinh(x)` を返します。`|x|` の大きさに応じて 4 区間（`< 1e-8`, `< 2.0`, `<= 1e8`, `> 1e8`）の安定式を使い分け、桁落ちとオーバーフローを防止します。

* **引数：**
  * `x: f64` — 任意の倍精度浮動小数点数
* **戻り値：** `asinh(x)`
* **エラー・境界挙動：** `NaN`・`±Infinity`・`±0.0` は符号を含めてそのまま `x` を返します。

### acosh

[コード例を見る](../../examples/System/Math.md#acosh)

```rust
pub fn acosh(x: f64) -> f64
```

逆双曲線余弦 `acosh(x)` を返します。`1.0 < x < 2.0` では [`ln_1p`](#ln_1p)、`x > 1e8` では倍精度拡張 `ln(x) + ln(2)` を用いて桁落ちとオーバーフローを防止します。

* **引数：**
  * `x: f64` — `1.0` 以上の倍精度浮動小数点数
* **戻り値：** `0.0` 以上の `acosh(x)`
* **エラー・境界挙動：** `NaN` または `x < 1.0` は `f64::NAN`、`+Infinity` は `+Infinity`、`1.0` は `0.0` を返します。

### atanh

[コード例を見る](../../examples/System/Math.md#atanh)

```rust
pub fn atanh(x: f64) -> f64
```

逆双曲線正接 `atanh(x)` を `0.5 * ln_1p(2 * |x| / (1 - |x|))` で高精度に返します。

* **引数：**
  * `x: f64` — `(-1.0, 1.0)` の倍精度浮動小数点数（端点 `±1.0` を含む）
* **戻り値：** `atanh(x)`
* **エラー・境界挙動：** `NaN` および `±0.0` は符号を含めてそのまま `x` を返します。`|x| > 1.0` は `f64::NAN`、`1.0` は `+Infinity`、`-1.0` は `-Infinity` を返します。

---

## 関連型

* [`MathF`](./MathF.md) — 単精度浮動小数点数（`f32`）向け数学関数群
* [`MidpointRounding`](./types/MidpointRounding.md) — 丸め規則の列挙型
* [`MathError` / `MathErrorKind`](./types/MathError.md) — 数学演算エラー型
* [`Decimal`](./Decimal.md) — 10 進固定小数点の桁指定丸め
