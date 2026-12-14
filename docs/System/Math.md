[仕様トップ](../index.md) > [System](./index.md) > Math ｜ [このクラスのコード例一覧へ](../../examples/System/Math.md)

# Math / MathF

`#![no_std]` 環境向けに純粋 Safe Rust のビット演算・整数演算で実装された、倍精度浮動小数点数（`f64`）向け基本数学関数群 `Math` と単精度浮動小数点数（`f32`）向け基本数学関数群 `MathF` です。全定数・全メソッドが `const` / `const fn` として実装されており、コンパイル時定数式（`const` コンテキスト）でもそのまま評価できます。

* **名前空間：** `dotrs::System::Math`, `dotrs::System::MathF`（`dotrs::prelude` には含まれないため `dotrs::System::{Math, MathF}` からインポートします）
* **対応する .NET 11 型：** `System.Math`（基本定数・符号・丸め・平方根）、`System.MathF`（基本定数・符号・丸め・平方根）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **収録範囲：** `dotrs` は `#![no_std]` 環境で `std` 浮動小数点関数（`floor` / `ceil` / `round` / `trunc` / `fract` / `sqrt` 等）を補完する基本部（数学定数 6 種、絶対値・符号・切り捨て・切り下げ・切り上げ・丸め・小数部・0.5 ULP 平方根）を提供します。三角関数や指数・対数関数、整数オーバーロード（`Min` / `Max` / `Clamp` 等）は含みません。
> * **定数名の命名と拡充：** Rust の定数命名規約に従い、`PI` / `E` / `TAU` に加えて `SQRT_2` / `LN_2` / `LN_10` を提供しています（.NET では `Tau`・`PI`・`E` の 3 種）。
> * **`signum` の戻り値型と `±0.0` 挙動：** .NET の `Math.Sign` は `int`（`-1` / `0` / `1`）を返し `±0.0` で `0` を返し `NaN` で例外を送出しますが、`Math::signum` / `MathF::signum` は Rust 標準の符号規則に合わせ `f64` / `f32` を返し、`+0.0` で `1.0`、`-0.0` で `-1.0`、`NaN` で `NaN` を返します（Panic-Free）。
> * **丸め関数の設計：** `round` / `round_away_from_zero` / `round_with_mode` は小数点以下桁数指定なし（整数への丸め）のみを提供します。固定小数点の桁指定丸めが必要な場合は [`Decimal::round`](./Decimal.md#round) / [`Decimal::round_with_mode`](./Decimal.md#round_with_mode) を使用してください。また、IEEE 754 ビット直接処理により `0.49999999999999994` 等の値に対する二重丸めを防止しています。
> * **全メソッド `const fn`：** .NET のランタイム関数と異なり、全メソッドがコンパイル時評価可能です。

---

## 定数一覧

### `Math` 定数一覧（`f64`）

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `Math::PI` | `f64` | 円周率 $\pi$（`core::f64::consts::PI`） |
| `Math::E` | `f64` | ネイピア数 $e$（`core::f64::consts::E`） |
| `Math::TAU` | `f64` | 全周角 $2\pi$（`core::f64::consts::TAU`） |
| `Math::SQRT_2` | `f64` | $\sqrt{2}$（`core::f64::consts::SQRT_2`） |
| `Math::LN_2` | `f64` | $\ln 2$（`core::f64::consts::LN_2`） |
| `Math::LN_10` | `f64` | $\ln 10$（`core::f64::consts::LN_10`） |

### `MathF` 定数一覧（`f32`）

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `MathF::PI` | `f32` | 単精度円周率 $\pi$（`core::f32::consts::PI`） |
| `MathF::E` | `f32` | 単精度ネイピア数 $e$（`core::f32::consts::E`） |
| `MathF::TAU` | `f32` | 単精度全周角 $2\pi$（`core::f32::consts::TAU`） |
| `MathF::SQRT_2` | `f32` | 単精度 $\sqrt{2}$（`core::f32::consts::SQRT_2`） |
| `MathF::LN_2` | `f32` | 単精度 $\ln 2$（`core::f32::consts::LN_2`） |
| `MathF::LN_10` | `f32` | 単精度 $\ln 10$（`core::f32::consts::LN_10`） |

---

## メソッド一覧

### `Math` メソッド一覧（`f64`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `Math::abs` | `Math.Abs(double)` | `f64` | 絶対値を返す（`-0.0` は `+0.0`） | [例](../../examples/System/Math.md#math_abs) |
| `Math::copysign` | `Math.CopySign(double, double)` | `f64` | `x` の絶対値と `y` の符号を組み合わせる | [例](../../examples/System/Math.md#math_copysign) |
| `Math::signum` | `Math.Sign(double)` 相当 | `f64` | 符号値（`1.0` / `-1.0` / `NaN`）を返す | [例](../../examples/System/Math.md#math_signum) |
| `Math::trunc` | `Math.Truncate(double)` | `f64` | `0` 方向へ切り捨てた整数部を返す | [例](../../examples/System/Math.md#math_trunc) |
| `Math::floor` | `Math.Floor(double)` | `f64` | 負の無限大方向へ切り下げた整数を返す | [例](../../examples/System/Math.md#math_floor) |
| `Math::ceil` | `Math.Ceiling(double)` | `f64` | 正の無限大方向へ切り上げた整数を返す | [例](../../examples/System/Math.md#math_ceil) |
| `Math::round` | `Math.Round(double)` | `f64` | 最近接偶数丸め（`ToEven`）を行う | [例](../../examples/System/Math.md#math_round) |
| `Math::round_away_from_zero` | `Math.Round(double, MidpointRounding.AwayFromZero)` | `f64` | 四捨五入（`AwayFromZero`）を行う | [例](../../examples/System/Math.md#math_round_away_from_zero) |
| `Math::round_with_mode` | `Math.Round(double, MidpointRounding)` | `f64` | 指定した丸めモードで整数へ丸める | [例](../../examples/System/Math.md#math_round_with_mode) |
| `Math::fract` | なし（Rust `f64::fract` 相当） | `f64` | 小数部（`x - trunc(x)`）を返す | [例](../../examples/System/Math.md#math_fract) |
| `Math::sqrt` | `Math.Sqrt(double)` | `f64` | IEEE 754 準拠（0.5 ULP）で平方根を求める | [例](../../examples/System/Math.md#math_sqrt) |

### `MathF` メソッド一覧（`f32`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `MathF::abs` | `MathF.Abs(float)` | `f32` | 絶対値を返す（`-0.0` は `+0.0`） | [例](../../examples/System/Math.md#mathf_abs) |
| `MathF::copysign` | `MathF.CopySign(float, float)` | `f32` | `x` の絶対値と `y` の符号を組み合わせる | [例](../../examples/System/Math.md#mathf_copysign) |
| `MathF::signum` | `MathF.Sign(float)` 相当 | `f32` | 符号値（`1.0` / `-1.0` / `NaN`）を返す | [例](../../examples/System/Math.md#mathf_signum) |
| `MathF::trunc` | `MathF.Truncate(float)` | `f32` | `0` 方向へ切り捨てた整数部を返す | [例](../../examples/System/Math.md#mathf_trunc) |
| `MathF::floor` | `MathF.Floor(float)` | `f32` | 負の無限大方向へ切り下げた整数を返す | [例](../../examples/System/Math.md#mathf_floor) |
| `MathF::ceil` | `MathF.Ceiling(float)` | `f32` | 正の無限大方向へ切り上げた整数を返す | [例](../../examples/System/Math.md#mathf_ceil) |
| `MathF::round` | `MathF.Round(float)` | `f32` | 最近接偶数丸め（`ToEven`）を行う | [例](../../examples/System/Math.md#mathf_round) |
| `MathF::round_away_from_zero` | `MathF.Round(float, MidpointRounding.AwayFromZero)` | `f32` | 四捨五入（`AwayFromZero`）を行う | [例](../../examples/System/Math.md#mathf_round_away_from_zero) |
| `MathF::round_with_mode` | `MathF.Round(float, MidpointRounding)` | `f32` | 指定した丸めモードで整数へ丸める | [例](../../examples/System/Math.md#mathf_round_with_mode) |
| `MathF::fract` | なし（Rust `f32::fract` 相当） | `f32` | 小数部（`x - trunc(x)`）を返す | [例](../../examples/System/Math.md#mathf_fract) |
| `MathF::sqrt` | `MathF.Sqrt(float)` | `f32` | IEEE 754 準拠（0.5 ULP）で平方根を求める | [例](../../examples/System/Math.md#mathf_sqrt) |

---

## メソッド詳細

### math_abs

[コード例を見る](../../examples/System/Math.md#math_abs)

```rust
pub const fn abs(x: f64) -> f64
```

`x` の符号ビット（最上位ビット）をクリアして絶対値を返します。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
* **戻り値：** `x` の絶対値
* **境界挙動：**
  * `-0.0` は `+0.0` になります。
  * `-Infinity` は `+Infinity` になります。
  * `NaN` は符号ビットが `0` の `NaN` になります。

### math_copysign

[コード例を見る](../../examples/System/Math.md#math_copysign)

```rust
pub const fn copysign(x: f64, y: f64) -> f64
```

`x` の絶対値ビット列と `y` の符号ビットを組み合わせた `f64` を返します。

* **引数：**
  * `x: f64` — 絶対値（大きさ）を取り出す値
  * `y: f64` — 符号ビットを取り出す値
* **戻り値：** 大きさが `|x|`、符号が `y` に一致する `f64`
* **境界挙動：** `y` が `-0.0` や負の `NaN` の場合も負符号ビットが転写されます（例：`copysign(3.0, -0.0) == -3.0`）。

### math_signum

[コード例を見る](../../examples/System/Math.md#math_signum)

```rust
pub const fn signum(x: f64) -> f64
```

`x` の符号を表す浮動小数点数（`1.0` / `-1.0` / `NaN`）を返します。

* **引数：**
  * `x: f64` — 符号を判定する値
* **戻り値：** 符号に応じた `1.0`、`-1.0`、または `f64::NAN`
* **境界挙動：**
  * `x` が `NaN` の場合は `f64::NAN` を返します。
  * `+0.0` および正の数・`+Infinity` に対しては `1.0` を返します。
  * `-0.0` および負の数・`-Infinity` に対しては `-1.0` を返します（.NET の `Math.Sign(0.0) == 0` とは異なります）。

### math_trunc

[コード例を見る](../../examples/System/Math.md#math_trunc)

```rust
pub const fn trunc(x: f64) -> f64
```

`0` 方向へ切り捨てた整数部を返します。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
* **戻り値：** `0` 方向へ切り捨てた整数値
* **境界挙動：**
  * `|x| < 1.0`（`-0.5`, `+0.5`, `-0.0`, `+0.0` を含む）の場合は `x` の符号を保持した `±0.0` を返します（例：`trunc(-0.5)` は `-0.0`）。
  * `|x| >= 2^52` の整数表現済み浮動小数点数、および `±Infinity` / `NaN` はそのまま `x` を返します。

### math_floor

[コード例を見る](../../examples/System/Math.md#math_floor)

```rust
pub const fn floor(x: f64) -> f64
```

負の無限大方向へ切り下げた最大の整数（`<= x`）を返します。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
* **戻り値：** `x` 以下の最大の整数値
* **境界挙動：**
  * `+0.0` / `-0.0` / `±Infinity` / `NaN` / `|x| >= 2^52` はそのまま `x` を返します（`floor(-0.0)` は `-0.0`）。
  * `-1.0 < x < 0.0` の場合は `-1.0`、`0.0 < x < 1.0` の場合は `+0.0` を返します。

### math_ceil

[コード例を見る](../../examples/System/Math.md#math_ceil)

```rust
pub const fn ceil(x: f64) -> f64
```

正の無限大方向へ切り上げた最小の整数（`>= x`）を返します。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
* **戻り値：** `x` 以上の最小の整数値
* **境界挙動：**
  * `+0.0` / `-0.0` / `±Infinity` / `NaN` / `|x| >= 2^52` はそのまま `x` を返します。
  * `-1.0 < x < 0.0` の場合は `-0.0`、`0.0 < x < 1.0` の場合は `1.0` を返します。

### math_round

[コード例を見る](../../examples/System/Math.md#math_round)

```rust
pub const fn round(x: f64) -> f64
```

最近接偶数丸め（[`MidpointRounding::ToEven`](./types/MidpointRounding.md)）で最も近い整数へ丸めます。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
* **戻り値：** 最近接偶数丸めされた整数値
* **境界挙動：**
  * `0.5 -> 0.0`、`-0.5 -> -0.0`、`1.5 -> 2.0`、`2.5 -> 2.0`、`3.5 -> 4.0` となります。
  * IEEE 754 ビット直接判定を行うため、`0.49999999999999994`（`0x3FDF_FFFF_FFFF_FFFF`）のように `0.5` の 1 ULP 手前の値は `+0.5` による二重丸めを起こさず正しく `0.0`（負側は `-0.0`）へ丸められます。
  * `±Infinity` / `NaN` / `|x| >= 2^52` はそのまま `x` を返します。

### math_round_away_from_zero

[コード例を見る](../../examples/System/Math.md#math_round_away_from_zero)

```rust
pub const fn round_away_from_zero(x: f64) -> f64
```

四捨五入（[`MidpointRounding::AwayFromZero`](./types/MidpointRounding.md)）で最も近い整数へ丸めます。中間値は `0` から遠ざかる方向へ丸めます。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
* **戻り値：** 四捨五入された整数値
* **境界挙動：**
  * `0.5 -> 1.0`、`-0.5 -> -1.0`、`2.5 -> 3.0`、`-2.5 -> -3.0` となります。
  * `0.49999999999999994` に対しては `0.0`、`-0.49999999999999994` に対しては `-0.0` を返します。
  * `±Infinity` / `NaN` / `|x| >= 2^52` はそのまま `x` を返します。

### math_round_with_mode

[コード例を見る](../../examples/System/Math.md#math_round_with_mode)

```rust
pub const fn round_with_mode(x: f64, mode: MidpointRounding) -> f64
```

指定した [`MidpointRounding`](./types/MidpointRounding.md) モードに従って `x` を整数へ丸めます。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
  * `mode: MidpointRounding` — 丸め規則
* **戻り値：** 指定規則で丸められた整数値
* **境界挙動：** `ToEven` は `Math::round`、`AwayFromZero` は `Math::round_away_from_zero`、`ToZero` は `Math::trunc`、`ToNegativeInfinity` は `Math::floor`、`ToPositiveInfinity` は `Math::ceil` を呼び出します。

### math_fract

[コード例を見る](../../examples/System/Math.md#math_fract)

```rust
pub const fn fract(x: f64) -> f64
```

`x` の小数部（`x - Math::trunc(x)`）を返します。

* **引数：**
  * `x: f64` — 対象の倍精度浮動小数点数
* **戻り値：** `x` の符号を保った小数部（例：`3.25 -> 0.25`, `-3.25 -> -0.25`）
* **境界挙動：**
  * `NaN` に対してはそのまま `x`（`NaN`）を返します。
  * `+Infinity` / `-Infinity` に対しては `f64::NAN` を返します。

### math_sqrt

[コード例を見る](../../examples/System/Math.md#math_sqrt)

```rust
pub const fn sqrt(x: f64) -> f64
```

IEEE 754 準拠（0.5 ULP 精度・最近接偶数丸め）で `x` の平方根を算出します。`u128` 整数シフト開平法を用いているため、`const` 式の中でも正規化数・非正規化数の双方を高精度に計算できます。

* **引数：**
  * `x: f64` — 平方根を求める値
* **戻り値：** $\sqrt{x}$
* **境界挙動：**
  * `+0.0` は `+0.0`、`-0.0` は `-0.0` を返します。
  * 負の非ゼロ値（`-Infinity` を含む）に対しては `f64::NAN` を返します。
  * `+Infinity` に対しては `+Infinity`、`NaN` に対しては `x`（`NaN`）を返します。
  * 非正規化数（最小非正規化数 `f64::from_bits(1)` を含む）も正確に正規化して平方根を算出します。

---

### mathf_abs

[コード例を見る](../../examples/System/Math.md#mathf_abs)

```rust
pub const fn abs(x: f32) -> f32
```

単精度浮動小数点数 `x` の符号ビットをクリアして絶対値を返します。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
* **戻り値：** `x` の絶対値
* **境界挙動：** `-0.0_f32` は `+0.0_f32`、`-Infinity` は `+Infinity`、`NaN` は正符号の `NaN` になります。

### mathf_copysign

[コード例を見る](../../examples/System/Math.md#mathf_copysign)

```rust
pub const fn copysign(x: f32, y: f32) -> f32
```

`x` の絶対値ビット列と `y` の符号ビットを組み合わせた `f32` を返します。

* **引数：**
  * `x: f32` — 絶対値を取り出す値
  * `y: f32` — 符号ビットを取り出す値
* **戻り値：** 大きさが `|x|`、符号が `y` に一致する `f32`
* **境界挙動：** `y` が `-0.0_f32` の場合も負符号ビットが転写されます。

### mathf_signum

[コード例を見る](../../examples/System/Math.md#mathf_signum)

```rust
pub const fn signum(x: f32) -> f32
```

`x` の符号を表す単精度浮動小数点数（`1.0_f32` / `-1.0_f32` / `NaN`）を返します。

* **引数：**
  * `x: f32` — 符号を判定する値
* **戻り値：** 符号に応じた `1.0_f32`、`-1.0_f32`、または `f32::NAN`
* **境界挙動：** `NaN` では `f32::NAN`、`+0.0_f32` では `1.0_f32`、`-0.0_f32` では `-1.0_f32` を返します。

### mathf_trunc

[コード例を見る](../../examples/System/Math.md#mathf_trunc)

```rust
pub const fn trunc(x: f32) -> f32
```

`0` 方向へ切り捨てた単精度の整数部を返します。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
* **戻り値：** `0` 方向へ切り捨てた整数値
* **境界挙動：** `|x| < 1.0_f32` では `x` の符号を保持した `±0.0_f32` を返し、`|x| >= 2^23` または `±Infinity` / `NaN` ではそのまま `x` を返します。

### mathf_floor

[コード例を見る](../../examples/System/Math.md#mathf_floor)

```rust
pub const fn floor(x: f32) -> f32
```

負の無限大方向へ切り下げた最大の整数（`<= x`）を返します。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
* **戻り値：** `x` 以下の最大の整数値
* **境界挙動：** `±0.0_f32` / `±Infinity` / `NaN` / `|x| >= 2^23` はそのまま `x` を返し、`-1.0 < x < 0.0` は `-1.0_f32`、`0.0 < x < 1.0` は `0.0_f32` を返します。

### mathf_ceil

[コード例を見る](../../examples/System/Math.md#mathf_ceil)

```rust
pub const fn ceil(x: f32) -> f32
```

正の無限大方向へ切り上げた最小の整数（`>= x`）を返します。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
* **戻り値：** `x` 以上の最小の整数値
* **境界挙動：** `±0.0_f32` / `±Infinity` / `NaN` / `|x| >= 2^23` はそのまま `x` を返し、`-1.0 < x < 0.0` は `-0.0_f32`、`0.0 < x < 1.0` は `1.0_f32` を返します。

### mathf_round

[コード例を見る](../../examples/System/Math.md#mathf_round)

```rust
pub const fn round(x: f32) -> f32
```

最近接偶数丸め（[`MidpointRounding::ToEven`](./types/MidpointRounding.md)）で単精度の整数へ丸めます。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
* **戻り値：** 最近接偶数丸めされた整数値
* **境界挙動：** `0.49999997_f32`（`0x3EFF_FFFF`）等の境界直下値でも二重丸めを行わず `0.0_f32` へ丸めます。`±Infinity` / `NaN` / `|x| >= 2^23` はそのまま `x` を返します。

### mathf_round_away_from_zero

[コード例を見る](../../examples/System/Math.md#mathf_round_away_from_zero)

```rust
pub const fn round_away_from_zero(x: f32) -> f32
```

四捨五入（[`MidpointRounding::AwayFromZero`](./types/MidpointRounding.md)）で単精度の整数へ丸めます。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
* **戻り値：** 四捨五入された整数値
* **境界挙動：** `0.5_f32 -> 1.0_f32`、`-0.5_f32 -> -1.0_f32`、`-2.5_f32 -> -3.0_f32` となります。`±Infinity` / `NaN` / `|x| >= 2^23` はそのまま `x` を返します。

### mathf_round_with_mode

[コード例を見る](../../examples/System/Math.md#mathf_round_with_mode)

```rust
pub const fn round_with_mode(x: f32, mode: MidpointRounding) -> f32
```

指定した [`MidpointRounding`](./types/MidpointRounding.md) モードに従って `x` を単精度の整数へ丸めます。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
  * `mode: MidpointRounding` — 丸め規則
* **戻り値：** 指定規則で丸められた整数値
* **境界挙動：** 各 `MidpointRounding` バリアントを対応する `MathF` 関数（`round` / `round_away_from_zero` / `trunc` / `floor` / `ceil`）へ振り分けます。

### mathf_fract

[コード例を見る](../../examples/System/Math.md#mathf_fract)

```rust
pub const fn fract(x: f32) -> f32
```

`x` の小数部（`x - MathF::trunc(x)`）を返します。

* **引数：**
  * `x: f32` — 対象の単精度浮動小数点数
* **戻り値：** `x` の符号を保った小数部
* **境界挙動：** `NaN` に対しては `x`（`NaN`）、`±Infinity` に対しては `f32::NAN` を返します。

### mathf_sqrt

[コード例を見る](../../examples/System/Math.md#mathf_sqrt)

```rust
pub const fn sqrt(x: f32) -> f32
```

IEEE 754 準拠（0.5 ULP 精度・最近接偶数丸め）で `x` の平方根を算出します。`u64` 整数シフト開平法による `const fn` 実装です。

* **引数：**
  * `x: f32` — 平方根を求める値
* **戻り値：** $\sqrt{x}$
* **境界挙動：** `±0.0_f32` は符号を保持したまま返し、負の非ゼロ値は `f32::NAN`、`+Infinity` は `+Infinity`、`NaN` は `x`（`NaN`）を返します。非正規化数にも対応しています。
