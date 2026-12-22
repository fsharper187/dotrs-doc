[仕様トップ](../index.md) > [System](./index.md) > MathF ｜ [このクラスのコード例一覧へ](../../examples/System/MathF.md)

# MathF

`#![no_std]` 環境向けに純粋 Safe Rust（`#![forbid(unsafe_code)]`）で実装された、単精度浮動小数点数（`f32`）向けの定数・初等関数・超越関数・IEEE 754 操作フルセットです。OS 付属の `libm` を一切リンクせず、全 10 定数と全 56 メソッド（基本・IEEE 754 操作の 25 `const fn` ＋ 三角・逆三角・指数・対数・べき乗・双曲線関数の 31 実行時関数）を提供します。

* **名前空間：** `dotrs::System::MathF`（`dotrs::prelude` には含まれないため、`dotrs::System::MathF` を明示的に `use` します）
* **対応する .NET 11 型：** `System.MathF`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点・設計方針**
> * **`libm` 非リンク・Pure Safe Rust・3 環境 0 ULP 決定論保証：** 外部クレートや C 標準ライブラリ（`libm`）に一切依存せず、Windows / Linux (glibc) / Linux (musl) の全環境でビット列まで同一の決定論的結果（環境間 0 ULP 差）を返します。
> * **厳密ソフトウェア FMA：** `fused_multiply_add` / `fma` はハードウェア FMA 命令の有無に依存しない `u128` 整数演算と単一最近接偶数丸めによる 0 ULP 厳密ソフトウェア実装であり、`const` コンテキストでも評価できます。
> * **`const fn` と実行時関数の区分：** 基本演算・丸め・平方根・FMA・IEEE 754 操作の **25 メソッド**は `pub const fn` としてコンパイル時定数式でも評価可能です。三角・逆三角・指数・対数・べき乗・立方根・ノルム・双曲線・逆双曲線の **31 メソッド**は実行時関数（`pub fn`）であり、内部で `f64` 中間高精度実装（[`Math`](./Math.md)）を経由して `f32` へ丸めます（`pow`・`sin_pi`・`cos_pi`・`tan_pi`・`atan2`・`hypot`・`log_with_base` の特殊値・符号規則も IEEE 754 / .NET 11 準拠）。
> * **定数名の拡充：** .NET 11 の `System.MathF` が持つ `PI` / `E` / `Tau` の 3 種に加え、Rust の `core::f32::consts` 命名規約に沿った全 10 定数を提供します。
> * **Panic-Free 契約：** `signum` は `i32`（`0` 返却・`NaN` で例外）ではなく `f32` を返し（`+0.0 -> 1.0`, `-0.0 -> -1.0`, `NaN -> NaN`）、`clamp` は `min > max` 時に例外を送出せず `f32::NAN` を返します（検証が必要な場合は `Result<f32, MathError>` を返す `try_clamp` を使用してください）。
> * **丸め関数と別名：** `round` 系は小数桁数指定なしの整数丸めのみ提供します（固定小数点の桁指定丸めは [`Decimal::round`](./Decimal.md#round) / [`Decimal::round_with_mode`](./Decimal.md#round_with_mode) を使用してください）。また互換性のために `copysign` / `copy_sign`、`fma` / `fused_multiply_add`、`ln` / `log` の各別名ペアを提供します。
> * **非収録項目：** 整数オーバーロードや `ScaleB` 以外のジェネリック数値インターフェース（`INumber` 等）、`f64` 向け整数補助（`div_rem_*`, `big_mul*`, `gcd_u64`, `lcm_u64`）は `MathF` には含まれません（`f64` 版および整数補助は [`Math`](./Math.md) を参照してください）。

---

## 構造体定義とトレイト実装

```rust
pub struct MathF;
```

* インスタンス状態を持たないユニット構造体です。全定数・全メソッドは `MathF::...` 形式で呼び出す関連定数・関連関数です。
* **標準トレイト実装：** なし（`Clone` / `Copy` / `Debug` / `Default` 等は未実装）。
* **関連補助型：**
  * [`MidpointRounding`](./types/MidpointRounding.md) — `round_with_mode` の丸め規則指定
  * [`MathError`](./types/MathError.md) — `try_clamp` が返すエラー型（種別は `MathErrorKind`）

---

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `MathF::PI` | `f32` | 単精度円周率 $\pi$（`core::f32::consts::PI`、約 `3.14159`） |
| `MathF::E` | `f32` | 単精度ネイピア数 $e$（`core::f32::consts::E`、約 `2.71828`） |
| `MathF::TAU` | `f32` | 単精度全周角 $2\pi$（`core::f32::consts::TAU`、約 `6.28319`） |
| `MathF::FRAC_PI_2` | `f32` | 単精度 $\pi / 2$（`core::f32::consts::FRAC_PI_2`、約 `1.57080`） |
| `MathF::FRAC_PI_4` | `f32` | 単精度 $\pi / 4$（`core::f32::consts::FRAC_PI_4`、約 `0.78540`） |
| `MathF::LN_2` | `f32` | 単精度 $\ln 2$（`core::f32::consts::LN_2`、約 `0.69315`） |
| `MathF::LN_10` | `f32` | 単精度 $\ln 10$（`core::f32::consts::LN_10`、約 `2.30259`） |
| `MathF::LOG2_E` | `f32` | 単精度 $\log_2 e$（`core::f32::consts::LOG2_E`、約 `1.44270`） |
| `MathF::LOG10_E` | `f32` | 単精度 $\log_{10} e$（`core::f32::consts::LOG10_E`、約 `0.43429`） |
| `MathF::SQRT_2` | `f32` | 単精度 $\sqrt{2}$（`core::f32::consts::SQRT_2`、約 `1.41421`） |

---

## メソッド一覧

### 基本演算・丸め・平方根・FMA・IEEE 754 操作（`const fn`・25 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `MathF::abs` | `MathF.Abs(float)` | `f32` | 絶対値を返す（`-0.0` は `+0.0`） | [例](../../examples/System/MathF.md#abs) |
| `MathF::copysign` | `MathF.CopySign(float, float)` | `f32` | `x` の絶対値と `y` の符号を組み合わせる（v1.0 互換） | [例](../../examples/System/MathF.md#copysign) |
| `MathF::copy_sign` | `MathF.CopySign(float, float)` | `f32` | `copysign` の `.NET` `CopySign` 別名 | [例](../../examples/System/MathF.md#copy_sign) |
| `MathF::signum` | `MathF.Sign(float)` 相当 | `f32` | 符号値（`1.0` / `-1.0` / `NaN`）を返す | [例](../../examples/System/MathF.md#signum) |
| `MathF::trunc` | `MathF.Truncate(float)` | `f32` | `0` 方向へ切り捨てた整数部を返す | [例](../../examples/System/MathF.md#trunc) |
| `MathF::floor` | `MathF.Floor(float)` | `f32` | 負の無限大方向へ切り下げた整数を返す | [例](../../examples/System/MathF.md#floor) |
| `MathF::ceil` | `MathF.Ceiling(float)` | `f32` | 正の無限大方向へ切り上げた整数を返す | [例](../../examples/System/MathF.md#ceil) |
| `MathF::round` | `MathF.Round(float)` | `f32` | 最近接偶数丸め（`ToEven`）を行う | [例](../../examples/System/MathF.md#round) |
| `MathF::round_away_from_zero` | `MathF.Round(float, MidpointRounding.AwayFromZero)` | `f32` | 四捨五入（`AwayFromZero`）を行う | [例](../../examples/System/MathF.md#round_away_from_zero) |
| `MathF::round_with_mode` | `MathF.Round(float, MidpointRounding)` | `f32` | 指定した丸めモードで整数へ丸める | [例](../../examples/System/MathF.md#round_with_mode) |
| `MathF::fract` | なし（Rust `f32::fract` 相当） | `f32` | 小数部（`x - trunc(x)`）を返す | [例](../../examples/System/MathF.md#fract) |
| `MathF::sqrt` | `MathF.Sqrt(float)` | `f32` | IEEE 754 準拠（0.5 ULP）で平方根を求める | [例](../../examples/System/MathF.md#sqrt) |
| `MathF::fused_multiply_add` | `MathF.FusedMultiplyAdd(float, float, float)` | `f32` | 単一丸め（0 ULP 厳密）の積和演算 `(x * y) + z` を返す | [例](../../examples/System/MathF.md#fused_multiply_add) |
| `MathF::fma` | `MathF.FusedMultiplyAdd(float, float, float)` | `f32` | `fused_multiply_add` の短縮別名 | [例](../../examples/System/MathF.md#fma) |
| `MathF::bit_increment` | `MathF.BitIncrement(float)` | `f32` | `x` より大きい最小の表現可能な `f32` 値を返す | [例](../../examples/System/MathF.md#bit_increment) |
| `MathF::bit_decrement` | `MathF.BitDecrement(float)` | `f32` | `x` より小さい最大の表現可能な `f32` 値を返す | [例](../../examples/System/MathF.md#bit_decrement) |
| `MathF::ilog_b` | `MathF.ILogB(float)` | `i32` | 底 2 の整数指数部を返す | [例](../../examples/System/MathF.md#ilog_b) |
| `MathF::scale_b` | `MathF.ScaleB(float, int)` | `f32` | `x * 2^n` を正確に計算して返す | [例](../../examples/System/MathF.md#scale_b) |
| `MathF::ieee_remainder` | `MathF.IEEERemainder(float, float)` | `f32` | IEEE 754 剰余を 0 ULP 完全一致で返す | [例](../../examples/System/MathF.md#ieee_remainder) |
| `MathF::min` | `MathF.Min(float, float)` | `f32` | 2 値の最小値を返す（`NaN` 伝播・`-0.0` 優先） | [例](../../examples/System/MathF.md#min) |
| `MathF::max` | `MathF.Max(float, float)` | `f32` | 2 値の最大値を返す（`NaN` 伝播・`+0.0` 優先） | [例](../../examples/System/MathF.md#max) |
| `MathF::min_magnitude` | `MathF.MinMagnitude(float, float)` | `f32` | 絶対値が小さい方の値を返す | [例](../../examples/System/MathF.md#min_magnitude) |
| `MathF::max_magnitude` | `MathF.MaxMagnitude(float, float)` | `f32` | 絶対値が大きい方の値を返す | [例](../../examples/System/MathF.md#max_magnitude) |
| `MathF::try_clamp` | `MathF.Clamp(float, float, float)` 相当（`Result` 版） | `Result<f32, MathError>` | `[min, max]` へ収める（`min > max` 時は `Err`） | [例](../../examples/System/MathF.md#try_clamp) |
| `MathF::clamp` | `MathF.Clamp(float, float, float)` | `f32` | `[min, max]` へ収める（`min > max` 時は `NaN`） | [例](../../examples/System/MathF.md#clamp) |

### 三角・逆三角・指数・対数・べき乗・双曲線関数（実行時 `fn`・31 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `MathF::sin` | `MathF.Sin(float)` | `f32` | 正弦 `sin(x)`（ラジアン、`<= 1 ULP`）を返す | [例](../../examples/System/MathF.md#sin) |
| `MathF::cos` | `MathF.Cos(float)` | `f32` | 余弦 `cos(x)`（ラジアン）を返す | [例](../../examples/System/MathF.md#cos) |
| `MathF::tan` | `MathF.Tan(float)` | `f32` | 正接 `tan(x)`（ラジアン）を返す | [例](../../examples/System/MathF.md#tan) |
| `MathF::sin_cos` | `MathF.SinCos(float)` | `(f32, f32)` | `(sin(x), cos(x))` の組を返す | [例](../../examples/System/MathF.md#sin_cos) |
| `MathF::sin_pi` | `MathF.SinPi(float)` | `f32` | `sin(x * π)` を返す | [例](../../examples/System/MathF.md#sin_pi) |
| `MathF::cos_pi` | `MathF.CosPi(float)` | `f32` | `cos(x * π)` を返す | [例](../../examples/System/MathF.md#cos_pi) |
| `MathF::tan_pi` | `MathF.TanPi(float)` | `f32` | `tan(x * π)` を返す | [例](../../examples/System/MathF.md#tan_pi) |
| `MathF::asin` | `MathF.Asin(float)` | `f32` | 逆正弦 `asin(x)`（`[-π/2, π/2]`）を返す | [例](../../examples/System/MathF.md#asin) |
| `MathF::acos` | `MathF.Acos(float)` | `f32` | 逆余弦 `acos(x)`（`[0, π]`）を返す | [例](../../examples/System/MathF.md#acos) |
| `MathF::atan` | `MathF.Atan(float)` | `f32` | 逆正接 `atan(x)`（`[-π/2, π/2]`）を返す | [例](../../examples/System/MathF.md#atan) |
| `MathF::atan2` | `MathF.Atan2(float, float)` | `f32` | 2 引数逆正接 `atan2(y, x)`（`[-π, π]`）を返す | [例](../../examples/System/MathF.md#atan2) |
| `MathF::exp` | `MathF.Exp(float)` | `f32` | 指数関数 `e^x` を返す | [例](../../examples/System/MathF.md#exp) |
| `MathF::exp2` | なし（Rust `f32::exp2` / `MathF.Pow(2, x)` 相当） | `f32` | 2 の累乗 `2^x` を返す | [例](../../examples/System/MathF.md#exp2) |
| `MathF::exp10` | なし（dotrs 独自拡張 / `MathF.Pow(10, x)` 相当） | `f32` | 10 の累乗 `10^x` を返す | [例](../../examples/System/MathF.md#exp10) |
| `MathF::exp_m1` | なし（Rust `f32::exp_m1` 相当） | `f32` | `e^x - 1` を微小引数で桁落ちなく返す | [例](../../examples/System/MathF.md#exp_m1) |
| `MathF::ln` | `MathF.Log(float)` | `f32` | 自然対数 `ln(x)` を返す | [例](../../examples/System/MathF.md#ln) |
| `MathF::log` | `MathF.Log(float)` | `f32` | 自然対数 `ln(x)` の `.NET` `Log` 互換別名 | [例](../../examples/System/MathF.md#log) |
| `MathF::log_with_base` | `MathF.Log(float, float)` | `f32` | 任意の底 `new_base` に対する対数を返す | [例](../../examples/System/MathF.md#log_with_base) |
| `MathF::ln_1p` | なし（Rust `f32::ln_1p` 相当） | `f32` | `ln(1 + x)` を微小引数で桁落ちなく返す | [例](../../examples/System/MathF.md#ln_1p) |
| `MathF::log2` | `MathF.Log2(float)` | `f32` | 2 を底とする対数 `log2(x)` を返す | [例](../../examples/System/MathF.md#log2) |
| `MathF::log10` | `MathF.Log10(float)` | `f32` | 10 を底とする対数 `log10(x)` を返す | [例](../../examples/System/MathF.md#log10) |
| `MathF::pow` | `MathF.Pow(float, float)` | `f32` | べき乗 `x^y` を返す | [例](../../examples/System/MathF.md#pow) |
| `MathF::powi` | なし（Rust `f32::powi` 相当） | `f32` | 整数指数によるべき乗 `x^n` を返す | [例](../../examples/System/MathF.md#powi) |
| `MathF::cbrt` | `MathF.Cbrt(float)` | `f32` | 立方根 `cbrt(x)` を返す | [例](../../examples/System/MathF.md#cbrt) |
| `MathF::hypot` | なし（Rust `f32::hypot` 相当） | `f32` | ユークリッドノルム `sqrt(x^2 + y^2)` を返す | [例](../../examples/System/MathF.md#hypot) |
| `MathF::sinh` | `MathF.Sinh(float)` | `f32` | 双曲線正弦 `sinh(x)` を返す | [例](../../examples/System/MathF.md#sinh) |
| `MathF::cosh` | `MathF.Cosh(float)` | `f32` | 双曲線余弦 `cosh(x)` を返す | [例](../../examples/System/MathF.md#cosh) |
| `MathF::tanh` | `MathF.Tanh(float)` | `f32` | 双曲線正接 `tanh(x)` を返す | [例](../../examples/System/MathF.md#tanh) |
| `MathF::asinh` | `MathF.Asinh(float)` | `f32` | 逆双曲線正弦 `asinh(x)` を返す | [例](../../examples/System/MathF.md#asinh) |
| `MathF::acosh` | `MathF.Acosh(float)` | `f32` | 逆双曲線余弦 `acosh(x)` を返す | [例](../../examples/System/MathF.md#acosh) |
| `MathF::atanh` | `MathF.Atanh(float)` | `f32` | 逆双曲線正接 `atanh(x)` を返す | [例](../../examples/System/MathF.md#atanh) |

---

## メソッド詳細

### abs

[コード例を見る](../../examples/System/MathF.md#abs)

```rust
pub const fn abs(x: f32) -> f32
```

`x` の符号ビット（最上位ビット）をクリアして絶対値を返します。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
* **戻り値：** `x` の絶対値
* **境界挙動：** `-0.0_f32` は `+0.0_f32`、`-Infinity` は `+Infinity`、負符号付き `NaN` は符号ビット `0` の `NaN` になります。

### copysign

[コード例を見る](../../examples/System/MathF.md#copysign)

```rust
pub const fn copysign(x: f32, y: f32) -> f32
```

`x` の絶対値ビット列と `y` の符号ビットを組み合わせた `f32` を返します（v1.0 互換名）。

* **引数：**
  * `x: f32` — 絶対値（大きさ）を取り出す値
  * `y: f32` — 符号ビットを取り出す値
* **戻り値：** 大きさが `|x|`、符号が `y` に一致する `f32`
* **境界挙動：** `y` が `-0.0_f32` や負の `NaN` の場合も負符号ビットが転写されます（例：`copysign(3.0, -0.0) == -3.0`）。

### copy_sign

[コード例を見る](../../examples/System/MathF.md#copy_sign)

```rust
pub const fn copy_sign(x: f32, y: f32) -> f32
```

`x` の絶対値と `y` の符号を組み合わせた値を返します（`.NET` `CopySign` 互換別名）。内部で `Self::copysign(x, y)` を呼び出します。

* **引数：**
  * `x: f32` — 絶対値を取り出す値
  * `y: f32` — 符号ビットを取り出す値
* **戻り値：** 大きさが `|x|`、符号が `y` に一致する `f32`
* **境界挙動：** [`copysign`](#copysign) と同一です。

### signum

[コード例を見る](../../examples/System/MathF.md#signum)

```rust
pub const fn signum(x: f32) -> f32
```

`x` の符号を表す単精度浮動小数点数（`1.0_f32` / `-1.0_f32` / `NaN`）を返します。

* **引数：**
  * `x: f32` — 符号を判定する値
* **戻り値：** 符号に応じた `1.0_f32`、`-1.0_f32`、または `f32::NAN`
* **境界挙動：**
  * `x` が `NaN` の場合は `f32::NAN` を返します。
  * `+0.0_f32`・正の数・`+Infinity` に対しては `1.0_f32` を返します。
  * `-0.0_f32`・負の数・`-Infinity` に対しては `-1.0_f32` を返します（.NET の `MathF.Sign(0.0f) == 0` とは異なります）。

### trunc

[コード例を見る](../../examples/System/MathF.md#trunc)

```rust
pub const fn trunc(x: f32) -> f32
```

`0` 方向へ切り捨てた単精度の整数部を返します。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
* **戻り値：** `0` 方向へ切り捨てた整数値
* **境界挙動：**
  * `|x| < 1.0_f32`（`-0.5_f32`, `+0.5_f32`, `±0.0_f32`）では `x` の符号を保持した `±0.0_f32` を返します。
  * `|x| >= 2^23`（整数表現済み）および `±Infinity` / `NaN` はそのまま `x` を返します。

### floor

[コード例を見る](../../examples/System/MathF.md#floor)

```rust
pub const fn floor(x: f32) -> f32
```

負の無限大方向へ切り下げた最大の整数（`<= x`）を返します。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
* **戻り値：** `x` 以下の最大の整数値
* **境界挙動：**
  * `±0.0_f32` / `±Infinity` / `NaN` / `|x| >= 2^23` はそのまま `x` を返します（`floor(-0.0)` は `-0.0`）。
  * `-1.0 < x < 0.0` では `-1.0_f32`、`0.0 < x < 1.0` では `+0.0_f32` を返します。

### ceil

[コード例を見る](../../examples/System/MathF.md#ceil)

```rust
pub const fn ceil(x: f32) -> f32
```

正の無限大方向へ切り上げた最小の整数（`>= x`）を返します。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
* **戻り値：** `x` 以上の最小の整数値
* **境界挙動：**
  * `±0.0_f32` / `±Infinity` / `NaN` / `|x| >= 2^23` はそのまま `x` を返します。
  * `-1.0 < x < 0.0` では `-0.0_f32`、`0.0 < x < 1.0` では `1.0_f32` を返します。

### round

[コード例を見る](../../examples/System/MathF.md#round)

```rust
pub const fn round(x: f32) -> f32
```

最近接偶数丸め（[`MidpointRounding::ToEven`](./types/MidpointRounding.md)）で単精度の整数へ丸めます。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
* **戻り値：** 最近接偶数丸めされた整数値
* **境界挙動：**
  * `0.5 -> 0.0`、`-0.5 -> -0.0`、`1.5 -> 2.0`、`2.5 -> 2.0`、`3.5 -> 4.0` となります。
  * IEEE 754 ビット直接判定を行うため、`0.49999997_f32`（`0x3EFF_FFFF`）のような `0.5` 直下値でも二重丸めを起こさず `0.0_f32`（負側は `-0.0_f32`）へ丸めます。
  * `±Infinity` / `NaN` / `|x| >= 2^23` はそのまま `x` を返します。

### round_away_from_zero

[コード例を見る](../../examples/System/MathF.md#round_away_from_zero)

```rust
pub const fn round_away_from_zero(x: f32) -> f32
```

四捨五入（[`MidpointRounding::AwayFromZero`](./types/MidpointRounding.md)）で単精度の整数へ丸めます。中間値は `0` から遠ざかる方向へ丸めます。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
* **戻り値：** 四捨五入された整数値
* **境界挙動：**
  * `0.5 -> 1.0`、`-0.5 -> -1.0`、`2.5 -> 3.0`、`-2.5 -> -3.0` となります。
  * `0.49999997_f32` は `0.0_f32`、`-0.49999997_f32` は `-0.0_f32` を返します。
  * `±Infinity` / `NaN` / `|x| >= 2^23` はそのまま `x` を返します。

### round_with_mode

[コード例を見る](../../examples/System/MathF.md#round_with_mode)

```rust
pub const fn round_with_mode(x: f32, mode: MidpointRounding) -> f32
```

指定した [`MidpointRounding`](./types/MidpointRounding.md) モードに従って `x` を単精度の整数へ丸めます。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
  * `mode: MidpointRounding` — 丸め規則
* **戻り値：** 指定規則で丸められた整数値
* **境界挙動：** `ToEven` は `round`、`AwayFromZero` は `round_away_from_zero`、`ToZero` は `trunc`、`ToNegativeInfinity` は `floor`、`ToPositiveInfinity` は `ceil` を呼び出します。

### fract

[コード例を見る](../../examples/System/MathF.md#fract)

```rust
pub const fn fract(x: f32) -> f32
```

`x` の小数部（`x - MathF::trunc(x)`）を返します。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
* **戻り値：** `x` の小数部（例：`3.25 -> 0.25`, `-3.25 -> -0.25`）
* **境界挙動：**
  * `NaN` はそのまま `x`（`NaN`）を返します。
  * `+Infinity` / `-Infinity` は `f32::NAN` を返します。
  * `-0.0_f32` は IEEE 754 減算（`(-0.0) - (-0.0)`）により `+0.0_f32` になります。

### sqrt

[コード例を見る](../../examples/System/MathF.md#sqrt)

```rust
pub const fn sqrt(x: f32) -> f32
```

IEEE 754 準拠（0.5 ULP 精度・最近接偶数丸め）で `x` の平方根を算出します。`u64` 整数シフト開平法による `const fn` 実装です。

* **引数：**
  * `x: f32` — 平方根を求める値
* **戻り値：** $\sqrt{x}$
* **境界挙動：**
  * `+0.0_f32` は `+0.0_f32`、`-0.0_f32` は `-0.0_f32` を返します。
  * 負の非ゼロ値（`-Infinity` を含む）は `f32::NAN` を返します。
  * `+Infinity` は `+Infinity`、`NaN` は `x`（`NaN`）を返します。
  * 正の非正規化数（最小非正規化数 `f32::from_bits(1)` を含む）にも対応します。

### fused_multiply_add

[コード例を見る](../../examples/System/MathF.md#fused_multiply_add)

```rust
pub const fn fused_multiply_add(x: f32, y: f32, z: f32) -> f32
```

中間丸めを行わず、単一の最近接偶数丸め（0 ULP 厳密）で積和演算 `(x * y) + z` を返します。`u128` ソフトウェア実装のため CPU の FMA 命令有無によらず全環境でビット単位で一致します。

* **引数：**
  * `x: f32` — 乗数 1
  * `y: f32` — 乗数 2
  * `z: f32` — 加数
* **戻り値：** 単一丸めされた `(x * y) + z`
* **境界挙動：**
  * いずれかの引数が `NaN`、`(±Inf * ±0.0)`、または `(x * y)` と `z` が異符号無限大の場合は quiet `NaN`（`0x7FC0_0000`）を返します。
  * 積がゼロかつ `z` がゼロの場合は、積の符号と `z` の符号が共に負のときのみ `-0.0_f32`、それ以外は `+0.0_f32` を返します。
  * 非ゼロ項の完全相殺（`(x * y) + z == 0`）は IEEE 754 規則により `+0.0_f32` を返します。
  * オーバーフローは符号付き `±Infinity`、非正規化域のアンダーフローも単一最近接偶数丸めで正確に算出します。

### fma

[コード例を見る](../../examples/System/MathF.md#fma)

```rust
pub const fn fma(x: f32, y: f32, z: f32) -> f32
```

単一丸め積和演算 [`fused_multiply_add`](#fused_multiply_add) の短縮別名です。

* **引数：**
  * `x: f32` — 乗数 1
  * `y: f32` — 乗数 2
  * `z: f32` — 加数
* **戻り値：** 単一丸めされた `(x * y) + z`
* **境界挙動：** [`fused_multiply_add`](#fused_multiply_add) と完全に同一です。

### bit_increment

[コード例を見る](../../examples/System/MathF.md#bit_increment)

```rust
pub const fn bit_increment(x: f32) -> f32
```

`x` より大きい最小の表現可能な `f32` 値（正方向へ 1 ULP 進めた値）を返します。

* **引数：**
  * `x: f32` — 基準値
* **戻り値：** `x` の次の表現可能な `f32` 値
* **境界挙動：**
  * `NaN` および `+Infinity` はそのまま `x` を返します。
  * `+0.0_f32` および `-0.0_f32` は最小正非正規化数 `f32::from_bits(1)` を返します。
  * `f32::MAX` は `+Infinity`、`-Infinity` は `f32::MIN`（`-f32::MAX`）、`-f32::from_bits(1)` は `-0.0_f32` になります。

### bit_decrement

[コード例を見る](../../examples/System/MathF.md#bit_decrement)

```rust
pub const fn bit_decrement(x: f32) -> f32
```

`x` より小さい最大の表現可能な `f32` 値（負方向へ 1 ULP 戻した値）を返します。

* **引数：**
  * `x: f32` — 基準値
* **戻り値：** `x` の直前の表現可能な `f32` 値
* **境界挙動：**
  * `NaN` および `-Infinity` はそのまま `x` を返します。
  * `+0.0_f32` および `-0.0_f32` は `-f32::from_bits(1)` を返します。
  * `f32::MIN` は `-Infinity`、`+Infinity` は `f32::MAX`、`f32::from_bits(1)` は `+0.0_f32` になります。

### ilog_b

[コード例を見る](../../examples/System/MathF.md#ilog_b)

```rust
pub const fn ilog_b(x: f32) -> i32
```

底 `2` の整数指数部（`1 <= |x| * 2^-e < 2` を満たす整数 `e`）を返します。`.NET` `MathF.ILogB` 完全準拠です。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
* **戻り値：** 正規化後の底 2 整数指数部
* **境界挙動：**
  * `±0.0_f32` は `i32::MIN` を返します。
  * `NaN` および `±Infinity` は `i32::MAX` を返します。
  * 正規化数は `-126..=127`、非正規化数は `-149..=-127`（最小非正規化数 `f32::from_bits(1)` は `-149`）を返します。

### scale_b

[コード例を見る](../../examples/System/MathF.md#scale_b)

```rust
pub const fn scale_b(x: f32, n: i32) -> f32
```

`x * 2^n` を正確に計算して返します（IEEE 754 `ScaleB` 準拠、0 ULP 完全一致）。

* **引数：**
  * `x: f32` — 仮数元の値
  * `n: i32` — 加算する 2 進指数（`i32::MIN..=i32::MAX` 全域で内部オーバーフローなし）
* **戻り値：** `x * 2^n`
* **境界挙動：**
  * `±0.0_f32`・`±Infinity`・`NaN` はそのまま `x` を返します。
  * 新指数が `127` を超える場合は符号付き `±Infinity` を返します。
  * 新指数が `-126` 未満の非正規化域は最近接偶数丸めを行い、さらに小さい場合は符号付き `±0.0_f32` にアンダーフローします。

### ieee_remainder

[コード例を見る](../../examples/System/MathF.md#ieee_remainder)

```rust
pub const fn ieee_remainder(x: f32, y: f32) -> f32
```

IEEE 754 剰余 `x - n * y`（`n` は `x / y` に最も近い偶数丸め整数）を返します。`f64` 厳密計算（`Math::ieee_remainder`）を経由するため 0 ULP 完全一致です。

* **引数：**
  * `x: f32` — 被除数
  * `y: f32` — 除数
* **戻り値：** IEEE 754 剰余
* **境界挙動：**
  * `x` が `±Infinity` / `NaN`、または `y` が `NaN` / `±0.0_f32` の場合は `f32::NAN` を返します。
  * 有限 `x` に対し `y` が `±Infinity`、または有限非ゼロ `y` に対し `x` が `±0.0_f32` の場合は `x` を返します。
  * ちょうど割り切れる場合（例：`ieee_remainder(-4.0, 2.0)`）は元の `x` の符号に応じた `±0.0_f32` を返します。

### min

[コード例を見る](../../examples/System/MathF.md#min)

```rust
pub const fn min(x: f32, y: f32) -> f32
```

2 つの `f32` 値のうち小さい方を返します（`NaN` 伝播・`-0.0` 優先）。

* **引数：**
  * `x: f32` — 比較値 1
  * `y: f32` — 比較値 2
* **戻り値：** 最小値
* **境界挙動：**
  * 片方でも `NaN` の場合は `f32::NAN` を返します（Rust 標準 `f32::min` とは異なり `.NET` `MathF.Min` 準拠）。
  * `min(-0.0, +0.0)` および `min(+0.0, -0.0)` は `-0.0_f32` を返します。

### max

[コード例を見る](../../examples/System/MathF.md#max)

```rust
pub const fn max(x: f32, y: f32) -> f32
```

2 つの `f32` 値のうち大きい方を返します（`NaN` 伝播・`+0.0` 優先）。

* **引数：**
  * `x: f32` — 比較値 1
  * `y: f32` — 比較値 2
* **戻り値：** 最大値
* **境界挙動：**
  * 片方でも `NaN` の場合は `f32::NAN` を返します。
  * `max(-0.0, +0.0)` および `max(+0.0, -0.0)` は `+0.0_f32` を返します。

### min_magnitude

[コード例を見る](../../examples/System/MathF.md#min_magnitude)

```rust
pub const fn min_magnitude(x: f32, y: f32) -> f32
```

絶対値が小さい方の値を返します（`.NET` `MinMagnitude` 準拠）。

* **引数：**
  * `x: f32` — 比較値 1
  * `y: f32` — 比較値 2
* **戻り値：** 絶対値が小さい方の値
* **境界挙動：**
  * 片方でも `NaN` の場合は `f32::NAN` を返します。
  * 絶対値が等しい場合は `Self::min(x, y)` により負側を返します（例：`min_magnitude(-2.0, 2.0) == -2.0`、`min_magnitude(-0.0, +0.0) == -0.0`）。

### max_magnitude

[コード例を見る](../../examples/System/MathF.md#max_magnitude)

```rust
pub const fn max_magnitude(x: f32, y: f32) -> f32
```

絶対値が大きい方の値を返します（`.NET` `MaxMagnitude` 準拠）。

* **引数：**
  * `x: f32` — 比較値 1
  * `y: f32` — 比較値 2
* **戻り値：** 絶対値が大きい方の値
* **境界挙動：**
  * 片方でも `NaN` の場合は `f32::NAN` を返します。
  * 絶対値が等しい場合は `Self::max(x, y)` により正側を返します（例：`max_magnitude(-2.0, 2.0) == 2.0`、`max_magnitude(-0.0, +0.0) == +0.0`）。

### try_clamp

[コード例を見る](../../examples/System/MathF.md#try_clamp)

```rust
pub const fn try_clamp(value: f32, min: f32, max: f32) -> Result<f32, MathError>
```

`value` を閉区間 `[min, max]` へ収めた結果を返します。`min > max` の検証を Panic-Free にエラーとして受け取れる `dotrs` 独自拡張 API です。

* **引数：**
  * `value: f32` — クランプ対象の値
  * `min: f32` — 下限値
  * `max: f32` — 上限値
* **戻り値：** 成功時は `Ok(クランプ結果)`、範囲不正時は `Err(MathError)`
* **エラー・境界挙動：**
  * `min > max` の場合は `Err(MathError)`（`kind() == MathErrorKind::InvalidRange`、メッセージ `"clamp の最小値が最大値を上回っています"`）を返します。
  * `value` / `min` / `max` のいずれかが `NaN` の場合は `min > max` が偽となるため `Ok(f32::NAN)` を返します。
  * 正常時は `Self::min(Self::max(value, min), max)` の結果を返します。

### clamp

[コード例を見る](../../examples/System/MathF.md#clamp)

```rust
pub const fn clamp(value: f32, min: f32, max: f32) -> f32
```

`value` を閉区間 `[min, max]` へ収めます。内部で [`try_clamp`](#try_clamp) を呼び出し、エラー時は `f32::NAN` を返します。

* **引数：**
  * `value: f32` — クランプ対象の値
  * `min: f32` — 下限値
  * `max: f32` — 上限値
* **戻り値：** クランプ結果（不正範囲・`NaN` 入力時は `f32::NAN`）
* **境界挙動：** `min > max` でもパニックや例外送出は行わず `f32::NAN` を返します（`min > max` を検知したい場合は [`try_clamp`](#try_clamp) を使用してください）。

### sin

[コード例を見る](../../examples/System/MathF.md#sin)

```rust
pub fn sin(x: f32) -> f32
```

ラジアン角 `x` の正弦 `sin(x)` を返します（`f64` 中間精度、`<= 1 ULP`）。

* **引数：**
  * `x: f32` — 角度（ラジアン）
* **戻り値：** `sin(x)`
* **境界挙動：** `±0.0_f32` は符号を保持したまま返し、`±Infinity` および `NaN` は `f32::NAN` を返します。

### cos

[コード例を見る](../../examples/System/MathF.md#cos)

```rust
pub fn cos(x: f32) -> f32
```

ラジアン角 `x` の余弦 `cos(x)` を返します（`f64` 中間精度）。

* **引数：**
  * `x: f32` — 角度（ラジアン）
* **戻り値：** `cos(x)`
* **境界挙動：** `±0.0_f32` は `1.0_f32`、`±Infinity` および `NaN` は `f32::NAN` を返します。

### tan

[コード例を見る](../../examples/System/MathF.md#tan)

```rust
pub fn tan(x: f32) -> f32
```

ラジアン角 `x` の正接 `tan(x)` を返します（`f64` 中間精度）。

* **引数：**
  * `x: f32` — 角度（ラジアン）
* **戻り値：** `tan(x)`
* **境界挙動：** `±0.0_f32` は符号を保持したまま返し、`±Infinity` および `NaN` は `f32::NAN` を返します。

### sin_cos

[コード例を見る](../../examples/System/MathF.md#sin_cos)

```rust
pub fn sin_cos(x: f32) -> (f32, f32)
```

ラジアン角 `x` の正弦と余弦の組 `(sin(x), cos(x))` を一度の引数縮小で同時に返します。

* **引数：**
  * `x: f32` — 角度（ラジアン）
* **戻り値：** `(sin(x), cos(x))`
* **境界挙動：** `±0.0_f32` は `(x, 1.0_f32)`（`-0.0` 符号保持）、`±Infinity` および `NaN` は `(f32::NAN, f32::NAN)` を返します。

### sin_pi

[コード例を見る](../../examples/System/MathF.md#sin_pi)

```rust
pub fn sin_pi(x: f32) -> f32
```

`sin(x * π)` を返します（`.NET` `SinPi` 準拠）。整数点で誤差なく厳密な `±0.0_f32` を返します。

* **引数：**
  * `x: f32` — $\pi$ 倍前の角度値
* **戻り値：** `sin(x * π)`
* **境界挙動：**
  * `±0.0_f32` および整数値（`|x| >= 2^23` を含む）では `x` の符号を保持した `±0.0_f32` を返します。
  * `±Infinity` および `NaN` は `f32::NAN` を返します。

### cos_pi

[コード例を見る](../../examples/System/MathF.md#cos_pi)

```rust
pub fn cos_pi(x: f32) -> f32
```

`cos(x * π)` を返します（`.NET` `CosPi` 準拠）。半整数点で厳密な `+0.0_f32` を返します。

* **引数：**
  * `x: f32` — $\pi$ 倍前の角度値
* **戻り値：** `cos(x * π)`
* **境界挙動：**
  * `±0.0_f32` は `1.0_f32`、半整数値（`±0.5`, `±1.5` 等）は厳密に `+0.0_f32` を返します。
  * `±Infinity` および `NaN` は `f32::NAN` を返します。

### tan_pi

[コード例を見る](../../examples/System/MathF.md#tan_pi)

```rust
pub fn tan_pi(x: f32) -> f32
```

`tan(x * π)` を返します（IEEE 754 `tanPi` / `.NET` `TanPi` 準拠）。

* **引数：**
  * `x: f32` — $\pi$ 倍前の角度値
* **戻り値：** `tan(x * π)`
* **境界挙動：**
  * `±0.0_f32` は符号を保持したまま返します。
  * `±Infinity` および `NaN` は `f32::NAN` を返します。
  * 偶数整数（`2.0`, `-2.0` 等）は `x` と同符号の `±0.0_f32`、奇数整数（`1.0`, `-1.0` 等）は `x` と逆符号の `∓0.0_f32` を返します。
  * `0.5 + 2k`（例：`0.5`, `-1.5`）は `+Infinity`、`1.5 + 2k`（例：`1.5`, `-0.5`）は `-Infinity` を返します。

### asin

[コード例を見る](../../examples/System/MathF.md#asin)

```rust
pub fn asin(x: f32) -> f32
```

逆正弦 `asin(x)`（値域 `[-π/2, π/2]` ラジアン）を返します。

* **引数：**
  * `x: f32` — 対象値（定義域 `[-1.0, 1.0]`）
* **戻り値：** `asin(x)`
* **境界挙動：** `±0.0_f32` は符号を保持したまま返し、`±1.0_f32` は `±FRAC_PI_2`、`NaN` または `|x| > 1.0_f32` は `f32::NAN` を返します。

### acos

[コード例を見る](../../examples/System/MathF.md#acos)

```rust
pub fn acos(x: f32) -> f32
```

逆余弦 `acos(x)`（値域 `[0, π]` ラジアン）を返します。

* **引数：**
  * `x: f32` — 対象値（定義域 `[-1.0, 1.0]`）
* **戻り値：** `acos(x)`
* **境界挙動：** `1.0_f32` は `0.0_f32`、`-1.0_f32` は `MathF::PI`、`±0.0_f32` は `MathF::FRAC_PI_2`、`NaN` または `|x| > 1.0_f32` は `f32::NAN` を返します。

### atan

[コード例を見る](../../examples/System/MathF.md#atan)

```rust
pub fn atan(x: f32) -> f32
```

逆正接 `atan(x)`（値域 `[-π/2, π/2]` ラジアン）を返します。

* **引数：**
  * `x: f32` — 対象値
* **戻り値：** `atan(x)`
* **境界挙動：** `±0.0_f32` は符号を保持したまま返し、`±Infinity` は `±FRAC_PI_2`、`NaN` は `f32::NAN` を返します。

### atan2

[コード例を見る](../../examples/System/MathF.md#atan2)

```rust
pub fn atan2(y: f32, x: f32) -> f32
```

座標 `(x, y)` の偏角 `atan2(y, x)`（値域 `[-π, π]` ラジアン）を返します（IEEE 754 / `.NET 11` 完全準拠）。

* **引数：**
  * `y: f32` — Y 座標（分子側）
  * `x: f32` — X 座標（分母側）
* **戻り値：** 象限と符号付きゼロ・無限大を考慮した角度（ラジアン）
* **境界挙動：**
  * いずれかが `NaN` の場合は `f32::NAN` を返します。
  * `atan2(+0.0, +0.0) == +0.0`、`atan2(-0.0, +0.0) == -0.0`、`atan2(+0.0, -0.0) == +PI`、`atan2(-0.0, -0.0) == -PI`。
  * 有限 `x` で `y == ±0.0` は `x < 0`（`-0.0` 含む）なら `±PI`、`x >= 0` なら `y`。
  * 有限 `y`（非ゼロ）で `x == ±0.0` は `±FRAC_PI_2`。
  * `atan2(±Infinity, +Infinity) == ±FRAC_PI_4`、`atan2(±Infinity, -Infinity) == ±3 * FRAC_PI_4`、`atan2(±Infinity, finite) == ±FRAC_PI_2`。
  * `atan2(finite, +Infinity) == ±0.0`（`y` の符号）、`atan2(finite, -Infinity) == ±PI`（`y` の符号）。

### exp

[コード例を見る](../../examples/System/MathF.md#exp)

```rust
pub fn exp(x: f32) -> f32
```

自然指数関数 $e^x$ を返します。

* **引数：**
  * `x: f32` — 指数
* **戻り値：** $e^x$
* **境界挙動：** `NaN` は `f32::NAN`、`±0.0_f32` は `1.0_f32`、`+Infinity` は `+Infinity`、`-Infinity` は `0.0_f32` を返します。`f32` 表現域を超える大引数（約 `x > 88.72`）は `+Infinity`、極小引数（約 `x < -103.97`）は `0.0_f32` になります。

### exp2

[コード例を見る](../../examples/System/MathF.md#exp2)

```rust
pub fn exp2(x: f32) -> f32
```

`2` を底とする指数関数 $2^x$ を返します（整数指数は 0 ULP 完全一致）。

* **引数：**
  * `x: f32` — 指数
* **戻り値：** $2^x$
* **境界挙動：** `NaN` は `f32::NAN`、`±0.0_f32` は `1.0_f32`、`x >= 128.0_f32`（`+Infinity` 含む）は `+Infinity`、`x <= -150.0_f32`（`-Infinity` 含む）は `0.0_f32` になります。

### exp10

[コード例を見る](../../examples/System/MathF.md#exp10)

```rust
pub fn exp10(x: f32) -> f32
```

`10` を底とする指数関数 $10^x$ を返します（`0..=10` 付近の正確な `f32` 整数べきは 0 ULP 一致）。

* **引数：**
  * `x: f32` — 指数
* **戻り値：** $10^x$
* **境界挙動：** `NaN` は `f32::NAN`、`±0.0_f32` は `1.0_f32`、`+Infinity`（および約 `x > 38.53`）は `+Infinity`、`-Infinity`（および約 `x < -45.15`）は `0.0_f32` になります。

### exp_m1

[コード例を見る](../../examples/System/MathF.md#exp_m1)

```rust
pub fn exp_m1(x: f32) -> f32
```

$e^x - 1$ を微小引数でも桁落ちなく高精度に返します（`-0.0_f32` の符号保持）。

* **引数：**
  * `x: f32` — 指数
* **戻り値：** $e^x - 1$
* **境界挙動：** `NaN` は `f32::NAN`、`±0.0_f32` は符号を保持したまま返し、`+Infinity`（および約 `x > 88.72`）は `+Infinity`、`-Infinity`（および負の大引数）は `-1.0_f32` を返します。

### ln

[コード例を見る](../../examples/System/MathF.md#ln)

```rust
pub fn ln(x: f32) -> f32
```

自然対数 $\ln(x)$ を返します。

* **引数：**
  * `x: f32` — 真数（正の実数）
* **戻り値：** $\ln(x)$
* **境界挙動：** `NaN` または `x < 0.0_f32` は `f32::NAN`、`±0.0_f32` は `-Infinity`、`+Infinity` は `+Infinity`、`1.0_f32` は `+0.0_f32` を返します。

### log

[コード例を見る](../../examples/System/MathF.md#log)

```rust
pub fn log(x: f32) -> f32
```

自然対数 $\ln(x)$ の `.NET` `MathF.Log(float)` 互換別名です。

* **引数：**
  * `x: f32` — 真数
* **戻り値：** $\ln(x)$
* **境界挙動：** [`ln`](#ln) と完全に同一です。

### log_with_base

[コード例を見る](../../examples/System/MathF.md#log_with_base)

```rust
pub fn log_with_base(x: f32, new_base: f32) -> f32
```

任意の底 `new_base` に対する対数 $\log_{\text{new\_base}}(x)$ を返します（`.NET 11` `MathF.Log(float, float)` 準拠）。

* **引数：**
  * `x: f32` — 真数
  * `new_base: f32` — 対数の底
* **戻り値：** $\log_{\text{new\_base}}(x)$
* **境界挙動：**
  * いずれかが `NaN`、`new_base == 1.0`、`x < 0.0`、`new_base < 0.0` の場合は `f32::NAN` を返します。
  * `x == 1.0` の場合は `new_base < 1.0`（`0.0` 含む）で `-0.0_f32`、`new_base > 1.0`（`+Infinity` 含む）で `+0.0_f32` を返します。
  * `x == 0.0` は `new_base == 0.0` または `+Infinity` で `NaN`、`new_base > 1.0` で `-Infinity`、`0.0 < new_base < 1.0` で `+Infinity` を返します。
  * `x == +Infinity` は `new_base == 0.0` または `+Infinity` で `NaN`、`new_base > 1.0` で `+Infinity`、`0.0 < new_base < 1.0` で `-Infinity` を返します。
  * 有限正の `x != 1.0` に対し `new_base == 0.0` または `+Infinity` は `f32::NAN` を返します。
  * `x == new_base`（上記無効値を除く）は `1.0_f32` を返します。

### ln_1p

[コード例を見る](../../examples/System/MathF.md#ln_1p)

```rust
pub fn ln_1p(x: f32) -> f32
```

$\ln(1 + x)$ を微小引数でも桁落ちなく高精度に返します（`-0.0_f32` の符号保持）。

* **引数：**
  * `x: f32` — 増分（定義域 `x >= -1.0`）
* **戻り値：** $\ln(1 + x)$
* **境界挙動：** `NaN` または `x < -1.0_f32` は `f32::NAN`、`-1.0_f32` は `-Infinity`、`±0.0_f32` は符号を保持したまま返し、`+Infinity` は `+Infinity` を返します。

### log2

[コード例を見る](../../examples/System/MathF.md#log2)

```rust
pub fn log2(x: f32) -> f32
```

`2` を底とする対数 $\log_2(x)$ を返します（`2` のべき乗は 0 ULP 完全一致）。

* **引数：**
  * `x: f32` — 真数
* **戻り値：** $\log_2(x)$
* **境界挙動：** `NaN` または `x < 0.0_f32` は `f32::NAN`、`±0.0_f32` は `-Infinity`、`+Infinity` は `+Infinity` を返します。

### log10

[コード例を見る](../../examples/System/MathF.md#log10)

```rust
pub fn log10(x: f32) -> f32
```

`10` を底とする対数 $\log_{10}(x)$ を返します（`f32` で厳密表現可能な `10^n` は 0 ULP 完全一致）。

* **引数：**
  * `x: f32` — 真数
* **戻り値：** $\log_{10}(x)$
* **境界挙動：** `NaN` または `x < 0.0_f32` は `f32::NAN`、`±0.0_f32` は `-Infinity`、`+Infinity` は `+Infinity`、`1.0_f32` は `+0.0_f32` を返します。

### pow

[コード例を見る](../../examples/System/MathF.md#pow)

```rust
pub fn pow(x: f32, y: f32) -> f32
```

べき乗 $x^y$ を返します（IEEE 754 / `.NET 11` 特殊値完全準拠）。

* **引数：**
  * `x: f32` — 底
  * `y: f32` — 指数
* **戻り値：** $x^y$
* **境界挙動：**
  * `y == ±0.0_f32` または `x == 1.0_f32` の場合は、もう片方が `NaN` でも `1.0_f32` を返します。
  * 上記以外でいずれかが `NaN`、または負の有限 `x` と非整数 `y` の組み合わせは `f32::NAN` を返します。
  * `x == ±0.0` や `x == ±Infinity` の符号は `y` が奇数整数か偶数整数か非整数かに従って IEEE 754 規則で決定します。
  * `y == ±Infinity` の場合、`|x| == 1.0` なら `1.0_f32`、`(|x| < 1.0) == (y < 0.0)` なら `+Infinity`、それ以外は `0.0_f32` を返します。

### powi

[コード例を見る](../../examples/System/MathF.md#powi)

```rust
pub fn powi(x: f32, n: i32) -> f32
```

整数指数によるべき乗 $x^n$ を `f64` 中間精度のバイナリ累乗法で返します。

* **引数：**
  * `x: f32` — 底
  * `n: i32` — 整数指数（負数および `i32::MIN` にも対応）
* **戻り値：** $x^n$
* **境界挙動：**
  * `n == 0` は `x` が `0.0` や `NaN` でも常に `1.0_f32` を返します。
  * `n < 0` は `1.0 / (x as f64)` を底に `n.unsigned_abs()` 回累乗するため、`i32::MIN` でもオーバーフローせず、`-0.0` の負奇乗は `-Infinity`、負偶乗は `+Infinity` になります。

### cbrt

[コード例を見る](../../examples/System/MathF.md#cbrt)

```rust
pub fn cbrt(x: f32) -> f32
```

立方根 $\sqrt[3]{x}$ を返します（負数・非正規化数対応、`-0.0_f32` 符号保持）。

* **引数：**
  * `x: f32` — 対象値
* **戻り値：** $\sqrt[3]{x}$
* **境界挙動：** `NaN`・`±Infinity`・`±0.0_f32` はそのまま `x`（符号保持）を返します。負の有限値には負の実立方根を返します（例：`cbrt(-27.0) == -3.0`）。

### hypot

[コード例を見る](../../examples/System/MathF.md#hypot)

```rust
pub fn hypot(x: f32, y: f32) -> f32
```

中間オーバーフロー・アンダーフローを回避してユークリッドノルム $\sqrt{x^2 + y^2}$ を返します（IEEE 754 準拠）。

* **引数：**
  * `x: f32` — 成分 1
  * `y: f32` — 成分 2
* **戻り値：** $\sqrt{x^2 + y^2}$
* **境界挙動：**
  * 片方が `±Infinity` の場合は他方が `NaN` でも `+Infinity` を返します。
  * 上記以外でいずれかが `NaN` の場合は `f32::NAN` を返します。
  * `f32::MAX * 0.5` のような極大値同士でも正しく有限値を返します。

### sinh

[コード例を見る](../../examples/System/MathF.md#sinh)

```rust
pub fn sinh(x: f32) -> f32
```

双曲線正弦 $\sinh(x)$ を返します。`f64` 中間精度のスケール計算を経由するため、`exp(x)` が `f32` を溢れる `88.72 <= |x| <= 89.42` の大引数でも有限値を正確に返します。

* **引数：**
  * `x: f32` — 対象値
* **戻り値：** $\sinh(x)$
* **境界挙動：** `NaN`・`±Infinity`・`±0.0_f32` はそのまま `x`（符号保持）を返します。`|x| > 89.42` 付近で符号付き `±Infinity` にオーバーフローします。

### cosh

[コード例を見る](../../examples/System/MathF.md#cosh)

```rust
pub fn cosh(x: f32) -> f32
```

双曲線余弦 $\cosh(x)$ を返します。`88.72 <= |x| <= 89.42` の大引数でも有限値を正確に返します。

* **引数：**
  * `x: f32` — 対象値
* **戻り値：** $\cosh(x)$
* **境界挙動：** `NaN` は `f32::NAN`、`±Infinity` は `+Infinity`、`±0.0_f32` は `1.0_f32` を返します。`|x| > 89.42` 付近で `+Infinity` にオーバーフローします。

### tanh

[コード例を見る](../../examples/System/MathF.md#tanh)

```rust
pub fn tanh(x: f32) -> f32
```

双曲線正接 $\tanh(x)$ を返します（`-0.0_f32` 符号保持）。

* **引数：**
  * `x: f32` — 対象値
* **戻り値：** $\tanh(x)$（値域 `[-1.0, 1.0]`）
* **境界挙動：** `NaN` および `±0.0_f32` はそのまま `x`（符号保持）を返し、`|x| >= 22.0_f32`（`±Infinity` を含む）は符号付き `±1.0_f32` に飽和します。

### asinh

[コード例を見る](../../examples/System/MathF.md#asinh)

```rust
pub fn asinh(x: f32) -> f32
```

逆双曲線正弦 $\operatorname{arsinh}(x)$ を返します（`-0.0_f32` 符号保持）。

* **引数：**
  * `x: f32` — 対象値
* **戻り値：** $\operatorname{arsinh}(x)$
* **境界挙動：** `NaN`・`±Infinity`・`±0.0_f32` はそのまま `x`（符号保持）を返します。

### acosh

[コード例を見る](../../examples/System/MathF.md#acosh)

```rust
pub fn acosh(x: f32) -> f32
```

逆双曲線余弦 $\operatorname{arcosh}(x)$ を返します。

* **引数：**
  * `x: f32` — 対象値（定義域 `x >= 1.0`）
* **戻り値：** $\operatorname{arcosh}(x)$（値域 `[0, +Infinity)`）
* **境界挙動：** `NaN` または `x < 1.0_f32` は `f32::NAN`、`1.0_f32` は `0.0_f32`、`+Infinity` は `+Infinity` を返します。

### atanh

[コード例を見る](../../examples/System/MathF.md#atanh)

```rust
pub fn atanh(x: f32) -> f32
```

逆双曲線正接 $\operatorname{artanh}(x)$ を返します（`-0.0_f32` 符号保持）。

* **引数：**
  * `x: f32` — 対象値（定義域 `[-1.0, 1.0]`）
* **戻り値：** $\operatorname{artanh}(x)$
* **境界挙動：** `NaN` および `±0.0_f32` はそのまま `x`（符号保持）を返し、`|x| > 1.0_f32` は `f32::NAN`、`1.0_f32` は `+Infinity`、`-1.0_f32` は `-Infinity` を返します。
