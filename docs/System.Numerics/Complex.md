[仕様トップ](../index.md) > [System.Numerics](./index.md) > Complex ｜ [このクラスのコード例一覧へ](../../examples/System.Numerics/Complex.md)

# Complex

`#![no_std]` 環境向けに純粋 Safe Rust（`#![forbid(unsafe_code)]`）で実装された、倍精度浮動小数点数（`f64`）による複素数型（`real + imaginary * i`）です。`#[repr(C)]` の値型であり、四則演算・`f64` との双方向演算・Smith 法による耐オーバーフロー除算・指数/対数/べき乗/三角/双曲線/逆三角関数（全 27 メソッド）を提供します。

* **名前空間：** `dotrs::System::Numerics::Complex`（`dotrs::prelude` には含まれないため `use dotrs::System::Numerics::Complex;` で明示的にインポートします）
* **対応する .NET 11 型：** `System.Numerics.Complex`
* **必要な Cargo Feature：** `numerics`（`default` および `offline` メタ Feature に含まれており、既定で有効です）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点・数値決定論設計**
> * **Pure Safe Rust・`libm` 非リンク・3 環境 0 ULP 決定論保証：** 内部の浮動小数点関数はすべて [`System::Math`](../System/Math.md) を経由するため、外部クレートや C 標準ライブラリ（`libm` / CRT）をリンクせず、Windows（MSVC）・Linux（glibc）・Linux（musl）の 3 環境で **0 ULP（ビット完全一致）**の決定論的結果を保証します。
> * **例外廃止・Panic-Free：** ゼロ除算や不正な対数の底でも例外やパニックは発生せず、IEEE 754 に従う `NaN` / `±Infinity` を返します。`Complex::ZERO.reciprocal()` は `.NET 11` に合わせて `Complex::INFINITY` を返します。
> * **耐オーバーフロー数値アルゴリズム：**
>   * **除算（`Complex / Complex`・`f64 / Complex`）：** Smith 法を採用し、除数成分の絶対値最大値 `scale = max(|br|, |bi|)` が `scale > 1e150` または `0.0 < scale < 1e-150` のときは `Math::ilog_b` / `Math::scale_b` で指数正規化を行ってから除算します。
>   * **絶対値（`abs` / `magnitude`）：** `Math::hypot` により中間桁溢れ・アンダーフローを防ぎます。
>   * **逆三角関数（`asin` / `acos`）：** Hull-Fairgrieve-Tang アルゴリズムにより大引数でもオーバーフローを回避します。
>   * **正接・双曲線正接（`tan` / `tanh`）：** `tan` は `|imaginary| > 20.0` で `(0.0, copysign(1.0, imaginary))`、`tanh` は `|real| > 20.0` で `(copysign(1.0, real), 0.0)` へ飽和させて `sinh` / `cosh` のオーバーフローを防ぎます。
> * **`.NET 11` との主な API 相違点：**
>   * `real` / `imaginary` は公開・可変フィールドです（`.NET` の読み取り専用プロパティ `Real` / `Imaginary` と異なります）。
>   * `.NET` の静的メソッド（`Complex.Sin(z)` 等）は、Rust のインスタンスメソッド（`z.sin()` 等）および標準演算子トレイト（`+`, `-`, `*`, `/`, `+=`, `-=`, `*=`, `/=`, 単項 `-`）として提供します。
>   * `abs`（`.NET` 互換別名 `magnitude`）、`ln`（`.NET` 互換別名 `log`）、実数指数専用の `pow_f64` を提供します。
>   * `pow` は指数がゼロのとき常に `Complex::ONE`、底がゼロかつ指数が非ゼロのときは常に `Complex::ZERO` を返します（負の実数指数でも `NaN` にしない点が `.NET 11` の `Complex.Pow` と異なります）。
>   * `is_nan` は `.NET 11` と一致させ、実部・虚部のいずれかが無限大であれば、もう一方が `NaN` でも `false` を返します。
>   * `From<f64>`・`Display`・`FromStr`・`Eq`・`Hash`・`PartialOrd`・`Ord` および `f64` を右辺に取る複合代入演算子（`AddAssign<f64>` 等）は実装していません。

---

## 定義

```rust
#[repr(C)]
#[derive(Clone, Copy, Debug, Default, PartialEq)]
pub struct Complex {
    pub real: f64,
    pub imaginary: f64,
}
```

### フィールド一覧

| フィールド | 型 | 対応する .NET 11 プロパティ | 説明 |
| :--- | :--- | :--- | :--- |
| `real` | `f64` | `Complex.Real` | 複素数の実部（公開・可変） |
| `imaginary` | `f64` | `Complex.Imaginary` | 複素数の虚部（公開・可変） |

---

## 定数一覧

全 5 件の定数はすべて `pub const`（`Complex` 型）です。

| 定数 | 型 | 対応する .NET 11 定数 | 値 / 説明 |
| :--- | :--- | :--- | :--- |
| `Complex::ZERO` | `Complex` | `Complex.Zero` | 実部 `0.0`・虚部 `0.0`（零元） |
| `Complex::ONE` | `Complex` | `Complex.One` | 実部 `1.0`・虚部 `0.0`（単位元） |
| `Complex::IMAGINARY_ONE` | `Complex` | `Complex.ImaginaryOne` | 実部 `0.0`・虚部 `1.0`（虚数単位 `i`） |
| `Complex::NAN` | `Complex` | `Complex.NaN` | 実部 `f64::NAN`・虚部 `f64::NAN`（非数） |
| `Complex::INFINITY` | `Complex` | `Complex.Infinity` | 実部 `f64::INFINITY`・虚部 `f64::INFINITY`（無限大） |

---

## トレイト実装

### 導出トレイト（5 件）

| トレイト | 振る舞い |
| :--- | :--- |
| `Clone`, `Copy` | `real` と `imaginary` の 16 バイトを値コピーとして複製 |
| `Debug` | 構造体と `real`・`imaginary` の値をデバッグ出力 |
| `Default` | `Complex { real: 0.0, imaginary: 0.0 }`（`Complex::ZERO` と等値） |
| `PartialEq` | `real` と `imaginary` をそれぞれ `f64` の `PartialEq` で比較（`NaN` を含む比較は `false`、`-0.0 == 0.0` は `true`） |

> `f64` 成分を保持し全順序を持たないため、`Eq`・`Hash`・`PartialOrd`・`Ord` は実装していません。また `Display`・`FromStr`・`From<f64>` も未実装です。

### operators

演算子トレイトは全 17 件実装されています。[コード例を見る](../../examples/System.Numerics/Complex.md#operators)

すべての二項・単項演算子は `type Output = Complex` を返します。`f64` との四則演算は左右どちらのオペランド位置でも利用できます。複合代入演算子の右辺は `Complex` のみ実装しています。

| トレイト | 式 | 計算内容・境界挙動 |
| :--- | :--- | :--- |
| `Add<Complex> for Complex` | `a + b` | `(a.real + b.real, a.imaginary + b.imaginary)` |
| `Add<f64> for Complex` | `a + r` | `(a.real + r, a.imaginary)` |
| `Add<Complex> for f64` | `r + a` | `(r + a.real, a.imaginary)` |
| `AddAssign<Complex> for Complex` | `a += b` | `*self = *self + b` |
| `Sub<Complex> for Complex` | `a - b` | `(a.real - b.real, a.imaginary - b.imaginary)` |
| `Sub<f64> for Complex` | `a - r` | `(a.real - r, a.imaginary)` |
| `Sub<Complex> for f64` | `r - a` | `(r - a.real, -a.imaginary)` |
| `SubAssign<Complex> for Complex` | `a -= b` | `*self = *self - b` |
| `Mul<Complex> for Complex` | `a * b` | `(a.real * b.real - a.imaginary * b.imaginary, a.real * b.imaginary + a.imaginary * b.real)` |
| `Mul<f64> for Complex` | `a * s` | `(a.real * s, a.imaginary * s)` |
| `Mul<Complex> for f64` | `s * a` | `(s * a.real, s * a.imaginary)` |
| `MulAssign<Complex> for Complex` | `a *= b` | `*self = *self * b` |
| `Div<Complex> for Complex` | `a / b` | 指数スケーリング付き Smith 法（`safe_div`）。`b` が無限大かつ `a` が有限なら `ZERO`、どちらかが `is_nan()` なら `NAN`、`(0.0, 0.0)` による除算は `(ar / 0.0, ai / 0.0)` |
| `Div<f64> for Complex` | `a / s` | `(a.real / s, a.imaginary / s)`（`safe_div` を経由しない成分ごとの直接除算） |
| `Div<Complex> for f64` | `s / b` | `Complex::new(s, 0.0) / b`（指数スケーリング付き Smith 法 `safe_div` を使用） |
| `DivAssign<Complex> for Complex` | `a /= b` | `*self = *self / b` |
| `Neg for Complex` | `-a` | `(-a.real, -a.imaginary)` |

---

## メソッド一覧

### 生成・基本演算・判定（10 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new Complex(double, double)` | `Complex` | 実部と虚部から複素数を構築する（`const fn`） | [例](../../examples/System.Numerics/Complex.md#new) |
| `from_polar_coordinates` | `Complex.FromPolarCoordinates(double, double)` | `Complex` | 動径と偏角（ラジアン）から複素数を構築する | [例](../../examples/System.Numerics/Complex.md#from_polar_coordinates) |
| `abs` | `Complex.Abs(Complex)` | `f64` | 絶対値（動径）を `Math::hypot` で算出する | [例](../../examples/System.Numerics/Complex.md#abs) |
| `magnitude` | `Complex.Magnitude` | `f64` | 絶対値（`abs` の `.NET` 互換別名）を返す | [例](../../examples/System.Numerics/Complex.md#magnitude) |
| `phase` | `Complex.Phase` | `f64` | 偏角（`[-π, π]` ラジアン）を `Math::atan2` で算出する | [例](../../examples/System.Numerics/Complex.md#phase) |
| `conjugate` | `Complex.Conjugate(Complex)` | `Complex` | 複素共役（虚部符号反転）を返す（`const fn`） | [例](../../examples/System.Numerics/Complex.md#conjugate) |
| `reciprocal` | `Complex.Reciprocal(Complex)` | `Complex` | 逆数 `1 / self` を返す（零元は `INFINITY`） | [例](../../examples/System.Numerics/Complex.md#reciprocal) |
| `is_finite` | `Complex.IsFinite(Complex)` | `bool` | 実部・虚部がともに有限値かを判定する | [例](../../examples/System.Numerics/Complex.md#is_finite) |
| `is_infinite` | `Complex.IsInfinity(Complex)` | `bool` | 実部・虚部のいずれかが無限大かを判定する | [例](../../examples/System.Numerics/Complex.md#is_infinite) |
| `is_nan` | `Complex.IsNaN(Complex)` | `bool` | 無限大を含まず、かつ有限でない（`NaN` を含む）かを判定する | [例](../../examples/System.Numerics/Complex.md#is_nan) |

### 超越関数（17 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `sqrt` | `Complex.Sqrt(Complex)` | `Complex` | 複素平方根（主枝: 実部非負）を返す | [例](../../examples/System.Numerics/Complex.md#sqrt) |
| `exp` | `Complex.Exp(Complex)` | `Complex` | 複素指数関数 `e^z` を返す | [例](../../examples/System.Numerics/Complex.md#exp) |
| `ln` | `Complex.Log(Complex)` | `Complex` | 複素自然対数 `ln(z)`（主値）を返す | [例](../../examples/System.Numerics/Complex.md#ln) |
| `log` | `Complex.Log(Complex)` | `Complex` | 複素自然対数 `ln(z)` の `.NET` 互換別名 | [例](../../examples/System.Numerics/Complex.md#log) |
| `log_with_base` | `Complex.Log(Complex, double)` | `Complex` | 指定した実数底に対する複素対数を返す | [例](../../examples/System.Numerics/Complex.md#log_with_base) |
| `log10` | `Complex.Log10(Complex)` | `Complex` | 常用複素対数 `log10(z)` を返す | [例](../../examples/System.Numerics/Complex.md#log10) |
| `pow` | `Complex.Pow(Complex, Complex)` | `Complex` | 複素指数によるべき乗 `self^power` を返す | [例](../../examples/System.Numerics/Complex.md#pow) |
| `pow_f64` | `Complex.Pow(Complex, double)` | `Complex` | 実数指数によるべき乗 `self^power` を返す | [例](../../examples/System.Numerics/Complex.md#pow_f64) |
| `sin` | `Complex.Sin(Complex)` | `Complex` | 複素正弦 `sin(z)` を返す | [例](../../examples/System.Numerics/Complex.md#sin) |
| `cos` | `Complex.Cos(Complex)` | `Complex` | 複素余弦 `cos(z)` を返す | [例](../../examples/System.Numerics/Complex.md#cos) |
| `tan` | `Complex.Tan(Complex)` | `Complex` | 複素正接 `tan(z)` を返す（大虚部で飽和回避） | [例](../../examples/System.Numerics/Complex.md#tan) |
| `sinh` | `Complex.Sinh(Complex)` | `Complex` | 複素双曲線正弦 `sinh(z)` を返す | [例](../../examples/System.Numerics/Complex.md#sinh) |
| `cosh` | `Complex.Cosh(Complex)` | `Complex` | 複素双曲線余弦 `cosh(z)` を返す | [例](../../examples/System.Numerics/Complex.md#cosh) |
| `tanh` | `Complex.Tanh(Complex)` | `Complex` | 複素双曲線正接 `tanh(z)` を返す（大実部で飽和回避） | [例](../../examples/System.Numerics/Complex.md#tanh) |
| `asin` | `Complex.Asin(Complex)` | `Complex` | 複素逆正弦 `asin(z)`（Hull-Fairgrieve-Tang 法） | [例](../../examples/System.Numerics/Complex.md#asin) |
| `acos` | `Complex.Acos(Complex)` | `Complex` | 複素逆余弦 `acos(z)`（Hull-Fairgrieve-Tang 法） | [例](../../examples/System.Numerics/Complex.md#acos) |
| `atan` | `Complex.Atan(Complex)` | `Complex` | 複素逆正接 `atan(z)` を返す | [例](../../examples/System.Numerics/Complex.md#atan) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.Numerics/Complex.md#new)

```rust
pub const fn new(real: f64, imaginary: f64) -> Self
```

指定された実部と虚部から新しい `Complex` 値を構築します。`const fn` のためコンパイル時定数としても利用できます。

* **引数：**
  * `real: f64` — 実部
  * `imaginary: f64` — 虚部
* **戻り値：** `Complex { real, imaginary }`
* **エラー・境界挙動：** `-0.0`、`±Infinity`、`NaN` を含む任意の `f64` 値を正規化や検証を行わずにそのまま保持します。

### from_polar_coordinates

[コード例を見る](../../examples/System.Numerics/Complex.md#from_polar_coordinates)

```rust
pub fn from_polar_coordinates(magnitude: f64, phase: f64) -> Self
```

動径（大きさ）`magnitude` と偏角 `phase`（ラジアン）から直交座標形式の `Complex` を構築します。内部で [`Math::sin_cos`](../System/Math.md#sin_cos) を用いて `(magnitude * cos(phase), magnitude * sin(phase))` を計算します。

* **引数：**
  * `magnitude: f64` — 動径（負値も許容され、逆方向へ反転します）
  * `phase: f64` — 偏角（ラジアン）
* **戻り値：** 極座標に対応する `Complex`
* **エラー・境界挙動：** `magnitude` や `phase` が `NaN` または `±Infinity` の場合は IEEE 754 乗算の規則に従って `NaN` / `±Infinity` が伝播します（例：`magnitude = 0.0` かつ `phase = Infinity` のとき `NaN`）。

### abs

[コード例を見る](../../examples/System.Numerics/Complex.md#abs)

```rust
pub fn abs(self) -> f64
```

複素数 `self` の絶対値（ユークリッドノルム `sqrt(real^2 + imaginary^2)`）を [`Math::hypot`](../System/Math.md#hypot) により返します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** 非負の絶対値（特殊値入力時を除く）
* **エラー・境界挙動：** `Math::hypot` により極大値（例：`1e200`）・極小値（例：`1e-200`）での二乗オーバーフロー／アンダーフローを防ぎます。一方または双方が `±Infinity` の場合は `f64::INFINITY` を返します。

### magnitude

[コード例を見る](../../examples/System.Numerics/Complex.md#magnitude)

```rust
pub fn magnitude(self) -> f64
```

`.NET 11` の `Complex.Magnitude` プロパティに相当する、[`abs`](#abs) の別名メソッドです。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** `self.abs()` と完全に同一の値
* **エラー・境界挙動：** `abs` と完全に一致します。

### phase

[コード例を見る](../../examples/System.Numerics/Complex.md#phase)

```rust
pub fn phase(self) -> f64
```

複素数 `self` の偏角（ラジアン）を [`Math::atan2`](../System/Math.md#atan2)`(self.imaginary, self.real)` により返します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** `[-π, π]` の範囲の偏角（ラジアン）
* **エラー・境界挙動：** `Math::atan2` の規約に従います。たとえば `(+0.0, +0.0)` は `+0.0`、`(-0.0, +0.0)` は `π`、`(+0.0, -0.0)` は `-0.0`、`(-0.0, -0.0)` は `-π` を返します。いずれかの成分が `NaN` の場合は `NaN` を返します。

### conjugate

[コード例を見る](../../examples/System.Numerics/Complex.md#conjugate)

```rust
pub const fn conjugate(self) -> Self
```

虚部の符号を反転した複素共役 `Complex::new(self.real, -self.imaginary)` を返します。`const fn` です。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** 複素共役
* **エラー・境界挙動：** IEEE 754 の単項マイナスにより、`+0.0` と `-0.0`・`+Infinity` と `-Infinity` の符号も反転し、`NaN` はそのまま伝播します。

### reciprocal

[コード例を見る](../../examples/System.Numerics/Complex.md#reciprocal)

```rust
pub fn reciprocal(self) -> Self
```

複素数 `self` の逆数 `1 / self` を返します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** `self` の乗法逆元
* **エラー・境界挙動：** `self.real == 0.0 && self.imaginary == 0.0`（`-0.0` を含む）の場合は `.NET 11` に合わせて `Complex::INFINITY` を返します。それ以外の値では `Complex::ONE / self` を計算し、指数スケーリング付き Smith 法により極大・極小指数でもオーバーフローせず算出されます。

### is_finite

[コード例を見る](../../examples/System.Numerics/Complex.md#is_finite)

```rust
pub fn is_finite(self) -> bool
```

実部と虚部がどちらも有限値（`NaN` でも `±Infinity` でもない）かどうかを判定します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** `self.real.is_finite() && self.imaginary.is_finite()`
* **エラー・境界挙動：** 片方のみが `NaN` または `±Infinity` の場合も `false` を返します。

### is_infinite

[コード例を見る](../../examples/System.Numerics/Complex.md#is_infinite)

```rust
pub fn is_infinite(self) -> bool
```

実部または虚部の少なくとも一方が `±Infinity` かどうかを判定します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** `self.real.is_infinite() || self.imaginary.is_infinite()`
* **エラー・境界挙動：** 一方が `±Infinity` であれば、もう一方が `NaN` でも `true` を返します。

### is_nan

[コード例を見る](../../examples/System.Numerics/Complex.md#is_nan)

```rust
pub fn is_nan(self) -> bool
```

無限大成分を含まず、かつ有限でない（すなわち少なくとも一方が `NaN` であり、もう一方も無限大ではない）かどうかを判定します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** `!self.is_infinite() && !self.is_finite()`
* **エラー・境界挙動：** `.NET 11` の `Complex.IsNaN` に準拠し、`Complex::new(f64::INFINITY, f64::NAN).is_nan()` は `false` を返します。

### sqrt

[コード例を見る](../../examples/System.Numerics/Complex.md#sqrt)

```rust
pub fn sqrt(self) -> Self
```

複素平方根 `sqrt(z)` の主枝（実部が非負の分岐）を返します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** `w * w == self` を満たす主枝平方根
* **エラー・境界挙動：**
  * `self.imaginary == 0.0` かつ `self.real < 0.0` の場合：`(0.0, Math::copysign(Math::sqrt(-self.real), self.imaginary))` を返し、虚部の `±0.0` の符号を保持します（例：`(-4.0, +0.0) -> (0.0, +2.0)`、`(-4.0, -0.0) -> (0.0, -2.0)`）。
  * `self.imaginary == 0.0` かつ `self.real >= 0.0`（または `NaN`）の場合：`(Math::sqrt(self.real), self.imaginary)` を返します。
  * 虚部が非ゼロかつ実部・虚部のいずれかが `NaN` の場合：`Complex::NAN` を返します。
  * 上記以外では `mag = self.abs()` と `abs_re = Math::abs(self.real)` を用いて桁落ちのない形式で計算します（`self.real >= 0.0` なら `re = sqrt(0.5 * (mag + abs_re))`、`im = imaginary / (2 * re)`、`self.real < 0.0` なら `im_mag = sqrt(0.5 * (mag + abs_re))`、`im = copysign(im_mag, imaginary)`、`re = |imaginary| / (2 * im_mag)`）。そのため、`self` に無限大成分と非ゼロ虚部が混在する場合は `inf / inf` 等により `NaN` が生じ得ます。

### exp

[コード例を見る](../../examples/System.Numerics/Complex.md#exp)

```rust
pub fn exp(self) -> Self
```

オイラーの公式 `e^(x + iy) = e^x (cos y + i sin y)` に基づき複素指数関数を返します。

* **引数：**
  * `self` — 指数 `z`
* **戻り値：** `e^z`
* **エラー・境界挙動：** 内部で [`Math::exp`](../System/Math.md#exp) と [`Math::sin_cos`](../System/Math.md#sin_cos) を使用します。`self.real` が極めて大きい場合は `er = +Infinity`、`self.imaginary` が `±Infinity` や `NaN` の場合は `sin_cos` が `NaN` となり結果にも伝播します。

### ln

[コード例を見る](../../examples/System.Numerics/Complex.md#ln)

```rust
pub fn ln(self) -> Self
```

複素自然対数 `ln(z) = ln(|z|) + i * phase(z)`（主値：虚部は `[-π, π]`）を返します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** 主値の自然対数
* **エラー・境界挙動：** `Complex::ZERO` では実部が `Math::ln(0.0) = -Infinity`、虚部が `self.phase()`（`+0.0` または符号付き `±0.0` / `±π`）になります。

### log

[コード例を見る](../../examples/System.Numerics/Complex.md#log)

```rust
pub fn log(self) -> Self
```

`.NET 11` の `Complex.Log(Complex)` に互換する、[`ln`](#ln) の別名メソッドです。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** `self.ln()` と完全に同一の値
* **エラー・境界挙動：** `ln` と完全に一致します。

### log_with_base

[コード例を見る](../../examples/System.Numerics/Complex.md#log_with_base)

```rust
pub fn log_with_base(self, base_value: f64) -> Self
```

指定された実数底 `base_value` に対する複素対数 `self.ln() / Math::ln(base_value)` を返します。

* **引数：**
  * `self` — 対象の複素数
  * `base_value: f64` — 対数の底（通常は `base_value > 0.0` かつ `base_value != 1.0`）
* **戻り値：** 底 `base_value` に対する複素対数
* **エラー・境界挙動：** `Div<f64>` による成分除算を行います。例外は送出せず、`base_value <= 0.0` や `base_value == 1.0`（`Math::ln(1.0) == 0.0`）では IEEE 754 に従い `NaN` や `±Infinity` を返します。

### log10

[コード例を見る](../../examples/System.Numerics/Complex.md#log10)

```rust
pub fn log10(self) -> Self
```

常用複素対数 `log10(z)` を `self.ln() * Math::LOG10_E` により返します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** 底 10 に対する複素対数
* **エラー・境界挙動：** `ln` の結果に [`Math::LOG10_E`](../System/Math.md#定数一覧) を乗じた IEEE 754 演算結果となります。

### pow

[コード例を見る](../../examples/System.Numerics/Complex.md#pow)

```rust
pub fn pow(self, power: Self) -> Self
```

複素べき乗 `self^power` を極座標対数形式（`exp(power * ln(self))` 相当）で計算して返します。

* **引数：**
  * `self` — 底となる複素数
  * `power: Complex` — 指数となる複素数
* **戻り値：** `self^power`
* **エラー・境界挙動：**
  * `power.real == 0.0 && power.imaginary == 0.0` の場合は常に `Complex::ONE` を返します（`0^0 = 1` を含む）。
  * そうでない場合に `self.real == 0.0 && self.imaginary == 0.0` のときは、`power` の実部・虚部が負や非ゼロであっても常に `Complex::ZERO` を返します（`.NET 11` との相違点）。
  * 上記以外では `abs_v = self.abs()`、`phase_v = self.phase()` を用いて計算し、`scale = Math::exp(rho)` がオーバーフローまたはアンダーフローする場合は `±Infinity` / `0.0`（および `sin_cos` との乗算による `NaN`）が IEEE 754 通りに返ります。

### pow_f64

[コード例を見る](../../examples/System.Numerics/Complex.md#pow_f64)

```rust
pub fn pow_f64(self, power: f64) -> Self
```

実数指数 `power` による複素べき乗 `self.pow(Complex::new(power, 0.0))` を返します。

* **引数：**
  * `self` — 底となる複素数
  * `power: f64` — 実数指数
* **戻り値：** `self^power`
* **エラー・境界挙動：** [`pow`](#pow) と完全に同一です（`power == 0.0` で `Complex::ONE`、`self == 0` かつ `power != 0.0` で `Complex::ZERO`）。

### sin

[コード例を見る](../../examples/System.Numerics/Complex.md#sin)

```rust
pub fn sin(self) -> Self
```

複素正弦 `sin(x + iy) = sin(x) cosh(y) + i cos(x) sinh(y)` を返します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** `sin(self)`
* **エラー・境界挙動：** 内部で [`Math::sin_cos`](../System/Math.md#sin_cos)、[`Math::sinh`](../System/Math.md#sinh)、[`Math::cosh`](../System/Math.md#cosh) を使用します。`|self.imaginary|` が非常に大きく `sinh` / `cosh` が `±Infinity` に達すると、`sin(x) == 0.0` や `cos(x) == 0.0` との乗算で `NaN` が生じる場合があります。

### cos

[コード例を見る](../../examples/System.Numerics/Complex.md#cos)

```rust
pub fn cos(self) -> Self
```

複素余弦 `cos(x + iy) = cos(x) cosh(y) - i sin(x) sinh(y)` を返します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** `cos(self)`
* **エラー・境界挙動：** 内部で `Math::sin_cos`、`Math::sinh`、`Math::cosh` を使用します。大きな虚部での境界挙動は [`sin`](#sin) と同じです。

### tan

[コード例を見る](../../examples/System.Numerics/Complex.md#tan)

```rust
pub fn tan(self) -> Self
```

複素正接 `tan(z)` を返します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** `tan(self)`
* **エラー・境界挙動：** `Math::abs(self.imaginary) > 20.0` の場合は、`sinh` / `cosh` のオーバーフローを避けるため `Complex::new(0.0, Math::copysign(1.0, self.imaginary))` を即座に返します（`tanh(±20)` は倍精度で `±1.0` に十分収束するため）。それ以外では `self.sin() / self.cos()` を指数スケーリング付き Smith 法で計算します。

### sinh

[コード例を見る](../../examples/System.Numerics/Complex.md#sinh)

```rust
pub fn sinh(self) -> Self
```

複素双曲線正弦 `sinh(x + iy) = sinh(x) cos(y) + i cosh(x) sin(y)` を返します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** `sinh(self)`
* **エラー・境界挙動：** 内部で `Math::sin_cos`、`Math::sinh`、`Math::cosh` を使用します。`|self.real|` が極めて大きい場合、結果成分が `±Infinity`（または `0.0 * inf` による `NaN`）になります。

### cosh

[コード例を見る](../../examples/System.Numerics/Complex.md#cosh)

```rust
pub fn cosh(self) -> Self
```

複素双曲線余弦 `cosh(x + iy) = cosh(x) cos(y) + i sinh(x) sin(y)` を返します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** `cosh(self)`
* **エラー・境界挙動：** 内部で `Math::sin_cos`、`Math::sinh`、`Math::cosh` を使用します。大きな実部での境界挙動は [`sinh`](#sinh) と同じです。

### tanh

[コード例を見る](../../examples/System.Numerics/Complex.md#tanh)

```rust
pub fn tanh(self) -> Self
```

複素双曲線正接 `tanh(z)` を返します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** `tanh(self)`
* **エラー・境界挙動：** `Math::abs(self.real) > 20.0` の場合は、`sinh` / `cosh` のオーバーフローを避けるため `Complex::new(Math::copysign(1.0, self.real), 0.0)` を即座に返します。それ以外では `self.sinh() / self.cosh()` を指数スケーリング付き Smith 法で計算します。

### asin

[コード例を見る](../../examples/System.Numerics/Complex.md#asin)

```rust
pub fn asin(self) -> Self
```

Hull-Fairgrieve-Tang アルゴリズムにより複素逆正弦 `asin(z)` を返します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** 主値の逆正弦 `asin(self)`
* **エラー・境界挙動：**
  * `self.is_nan()` が `true` の場合は `Complex::NAN` を返します。
  * `Math::abs(self.real) < 1e-8 && Math::abs(self.imaginary) < 1e-8` の微小引数域では精度保護のため `self` をそのまま返します。
  * それ以外ではクロスオーバー定数 `A_CROSSOVER = 1.5`・`B_CROSSOVER = 0.6417` に基づく Hull-Fairgrieve-Tang 分岐評価を行い、`1e50 + 1e50i` のような大引数でもオーバーフローを回避して `copysign` で元の象限の符号を復元します。

### acos

[コード例を見る](../../examples/System.Numerics/Complex.md#acos)

```rust
pub fn acos(self) -> Self
```

Hull-Fairgrieve-Tang アルゴリズムにより複素逆余弦 `acos(z)` を返します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** 主値の逆余弦 `acos(self)`
* **エラー・境界挙動：** `self.is_nan()` が `true` の場合は `Complex::NAN` を返します。それ以外では [`asin`](#asin) と共通の Hull-Fairgrieve-Tang 補助関数で `(re, im)` を算出し、実部は `self.real < 0.0` なら `Math::FRAC_PI_2 + re`・それ以外なら `Math::FRAC_PI_2 - re`、虚部は `-Math::copysign(im, self.imaginary)` として返します。

### atan

[コード例を見る](../../examples/System.Numerics/Complex.md#atan)

```rust
pub fn atan(self) -> Self
```

対数恒等式 `atan(z) = (i / 2) * (ln(1 - iz) - ln(1 + iz))` に基づき複素逆正接 `atan(z)` を返します。

* **引数：**
  * `self` — 対象の複素数
* **戻り値：** 主値の逆正接 `atan(self)`
* **エラー・境界挙動：** 内部で `i_z = (-self.imaginary, self.real)`、`log_part = ((Complex::ONE - i_z).ln() - (Complex::ONE + i_z).ln()) / Complex::new(2.0, 0.0)` を算出し、`(-log_part.imaginary, log_part.real)` を返します。極点 `±i` では `ln(0)` により虚部に `±Infinity` が生じます。

---

## 関連 API

* [`System::Math`](../System/Math.md) — 内部で使用される Pure Safe Rust の倍精度数学関数群（0 ULP 決定論）
* [`System.Numerics` 名前空間トップ](./index.md)
