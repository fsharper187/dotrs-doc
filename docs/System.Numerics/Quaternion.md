[仕様トップ](../index.md) > [System.Numerics](./index.md) > Quaternion ｜ [このクラスのコード例一覧へ](../../examples/System.Numerics/Quaternion.md)

# Quaternion

3 次元の回転をジンバルロックなく表現する単精度四元数（`x`, `y`, `z`, `w`）構造体です。`#[repr(C)]` の 16 バイト固定レイアウトを備え、内積・ノルム・正規化・共役・逆元、軸角・オイラー角（Yaw/Pitch/Roll）・[`Matrix4x4`](./Matrix4x4.md) からの生成、球面線形補間（Slerp）・正規化線形補間（Lerp）、および回転連結（`concatenate`）を `#![no_std]` 環境向けに提供します。全 17 メソッドのうち 11 メソッドが `const fn` です。

* **名前空間：** `dotrs::System::Numerics::Quaternion`（`dotrs::prelude` には含まれないため `use dotrs::System::Numerics::Quaternion;` と明示的にインポートします）
* **対応する .NET 11 型：** `System.Numerics.Quaternion`
* **必要な Cargo Feature：** `numerics`（`dotrs` クレートの既定 feature に含まれます。`default-features = false` で利用する場合は `features = ["numerics"]` を指定します）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点・セキュリティ設計**
> * **安全な正規化・逆元の追加：** .NET 互換の `normalize` / `inverse`（ゼロ四元数や非有限長で `NaN` / `INFINITY` 成分を返す）に加えて、長さ（または長さの 2 乗）が `0.0` または非有限の場合に `None` を返す独自拡張 `try_normalize` / `try_inverse` を提供します。
> * **コンストラクタオーバーロードの分離と `Index` 非実装：** .NET の `new Quaternion(Vector3, float)` は `from_vec3` に分離されています。また、パニック排除のため .NET のインデクサ `this[int]`（`Index` / `IndexMut`）は実装されていません。成分へは公開フィールド `x`, `y`, `z`, `w` で直接アクセスします。
> * **メモリレイアウトと `Default` の値：** `#[repr(C)]` により `x`, `y`, `z`, `w` が順に並ぶ 16 バイト構造体（4 バイトアライメント・パディングなし）です。`Default::default()` は [`Quaternion::ZERO`](#定数一覧)（`{ x: 0.0, y: 0.0, z: 0.0, w: 0.0 }`）であり、無回転を表す [`Quaternion::IDENTITY`](#定数一覧)（`w: 1.0`）ではありません。
> * **回転連結と乗算の順序：** `concatenate(value1, value2)` は .NET 仕様どおり「`value1` の後に `value2` を適用する回転」（すなわち `value2 * value1`）を返します。一方、`Mul<Quaternion>`（`a * b`）は通常のハミルトン積を計算するため、`v.transform_quat(value1).transform_quat(value2)` と一致するのは `value2 * value1`（`= concatenate(value1, value2)`）です。
> * **回転行列との符号規約：** `create_from_rotation_matrix` は行ベクトル規約の回転行列を前提とし、.NET 互換符号（`m23 - m32 == +4 * x * w`）を採用しています。
> * **等値比較と演算子：** `PartialEq` は成分ごとの IEEE 754 `f32` 比較（`NaN != NaN`, `-0.0 == +0.0`）を行うため、`Eq` および `Hash` は実装されません。`f32 * Quaternion`（左スカラー乗算）および `Quaternion / f32`（スカラー除算）は実装されていません。

---

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `Quaternion::ZERO` | `Quaternion` | `{ x: 0.0, y: 0.0, z: 0.0, w: 0.0 }`（全成分ゼロの四元数） |
| `Quaternion::IDENTITY` | `Quaternion` | `{ x: 0.0, y: 0.0, z: 0.0, w: 1.0 }`（単位四元数・無回転） |

---

## 構造体フィールド一覧

メモリレイアウトは `#[repr(C)]` です（先頭から `x`, `y`, `z`, `w` の順に配置され、パディングはありません）。

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `pub x` | `f32` | ベクトル部（虚部 `i`）の X 成分 |
| `pub y` | `f32` | ベクトル部（虚部 `j`）の Y 成分 |
| `pub z` | `f32` | ベクトル部（虚部 `k`）の Z 成分 |
| `pub w` | `f32` | スカラー部（実部） |

---

## 実装トレイト一覧

### 自動導出トレイト

* `Clone`
* `Copy`
* `Debug`
* `Default`（`Quaternion::ZERO` と等価。無回転の `IDENTITY` ではない）
* `PartialEq`（成分ごとの IEEE 754 比較。`NaN` を含む場合 `false`、`-0.0 == +0.0` は `true`）

### 算術演算子トレイト（`core::ops`）

| トレイト | 演算式 | 出力型 / 挙動 |
| :--- | :--- | :--- |
| `Add<Quaternion>` | `a + b` | `Quaternion`（成分ごとの加算） |
| `AddAssign<Quaternion>` | `a += b` | 成分ごとの加算代入 |
| `Sub<Quaternion>` | `a - b` | `Quaternion`（成分ごとの減算） |
| `SubAssign<Quaternion>` | `a -= b` | 成分ごとの減算代入 |
| `Mul<Quaternion>` | `a * b` | `Quaternion`（ハミルトン積 `a * b`） |
| `Mul<f32>` | `a * s` | `Quaternion`（全 4 成分のスカラー倍） |
| `MulAssign<Quaternion>` | `a *= b` | ハミルトン積の結果を代入 |
| `MulAssign<f32>` | `a *= s` | 全 4 成分をスカラー倍して代入 |
| `Div<Quaternion>` | `a / b` | `Quaternion`（`a * b.inverse()`。`b` がゼロや非有限時は `NaN` 等になる） |
| `DivAssign<Quaternion>` | `a /= b` | 除算（`self * r.inverse()`）の結果を代入 |
| `Neg` | `-a` | `Quaternion`（全 4 成分の符号反転） |

> `f32 * Quaternion`（左スカラー乗算）、`Div<f32>` / `DivAssign<f32>`、`Index` / `IndexMut`、`Eq`、`Hash` は実装されていません。ゼロ四元数による除算を避けたい場合は [`try_inverse`](#try_inverse) と乗算 `*` を組み合わせてください。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `Quaternion(float, float, float, float)` | `Quaternion` | `x`, `y`, `z`, `w` 成分を指定して生成する（`const fn`） | [例](../../examples/System.Numerics/Quaternion.md#new) |
| `from_vec3` | `Quaternion(Vector3, float)` | `Quaternion` | ベクトル部 [`Vector3`](./Vector3.md) とスカラー部から生成する（`const fn`） | [例](../../examples/System.Numerics/Quaternion.md#from_vec3) |
| `is_identity` | `IsIdentity` | `bool` | `Quaternion::IDENTITY` と等しいかを判定する | [例](../../examples/System.Numerics/Quaternion.md#is_identity) |
| `dot` | `Quaternion.Dot(Quaternion, Quaternion)` | `f32` | 2 つの四元数の 4 次元内積を返す（`const fn`） | [例](../../examples/System.Numerics/Quaternion.md#dot) |
| `length_squared` | `LengthSquared()` | `f32` | ノルムの 2 乗を返す（`const fn`） | [例](../../examples/System.Numerics/Quaternion.md#length_squared) |
| `length` | `Length()` | `f32` | ユークリッドノルムを返す（`const fn`） | [例](../../examples/System.Numerics/Quaternion.md#length) |
| `normalize` | `Quaternion.Normalize(Quaternion)` | `Quaternion` | 正規化した四元数を返す（ゼロ長は `NaN`、`const fn`） | [例](../../examples/System.Numerics/Quaternion.md#normalize) |
| `try_normalize` | 独自拡張 | `Option<Quaternion>` | 長さが有限かつ非ゼロの場合のみ正規化する（`const fn`） | [例](../../examples/System.Numerics/Quaternion.md#try_normalize) |
| `conjugate` | `Quaternion.Conjugate(Quaternion)` | `Quaternion` | 共役四元数 `(-x, -y, -z, w)` を返す（`const fn`） | [例](../../examples/System.Numerics/Quaternion.md#conjugate) |
| `inverse` | `Quaternion.Inverse(Quaternion)` | `Quaternion` | 逆四元数を返す（ゼロ長は `NaN`、`const fn`） | [例](../../examples/System.Numerics/Quaternion.md#inverse) |
| `try_inverse` | 独自拡張 | `Option<Quaternion>` | ノルム 2 乗が有限かつ非ゼロの場合のみ逆元を返す（`const fn`） | [例](../../examples/System.Numerics/Quaternion.md#try_inverse) |
| `create_from_axis_angle` | `Quaternion.CreateFromAxisAngle(Vector3, float)` | `Quaternion` | 回転軸ベクトルと回転角（ラジアン）から生成する | [例](../../examples/System.Numerics/Quaternion.md#create_from_axis_angle) |
| `create_from_yaw_pitch_roll` | `Quaternion.CreateFromYawPitchRoll(float, float, float)` | `Quaternion` | Yaw・Pitch・Roll 角（ラジアン）から生成する | [例](../../examples/System.Numerics/Quaternion.md#create_from_yaw_pitch_roll) |
| `create_from_rotation_matrix` | `Quaternion.CreateFromRotationMatrix(Matrix4x4)` | `Quaternion` | 行ベクトル規約の回転行列 [`Matrix4x4`](./Matrix4x4.md) から生成する | [例](../../examples/System.Numerics/Quaternion.md#create_from_rotation_matrix) |
| `slerp` | `Quaternion.Slerp(Quaternion, Quaternion, float)` | `Quaternion` | 2 つの四元数間を球面線形補間する | [例](../../examples/System.Numerics/Quaternion.md#slerp) |
| `lerp` | `Quaternion.Lerp(Quaternion, Quaternion, float)` | `Quaternion` | 2 つの四元数間を最短経路で線形補間し正規化する | [例](../../examples/System.Numerics/Quaternion.md#lerp) |
| `concatenate` | `Quaternion.Concatenate(Quaternion, Quaternion)` | `Quaternion` | 2 つの回転を連結する（`value2 * value1`、`const fn`） | [例](../../examples/System.Numerics/Quaternion.md#concatenate) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.Numerics/Quaternion.md#new)

```rust
pub const fn new(x: f32, y: f32, z: f32, w: f32) -> Self
```

4 つの成分を直接指定して `Quaternion` を生成します。`const fn` のため、コンパイル時定数式で利用できます。

* **引数：**
  * `x: f32` — ベクトル部の X 成分
  * `y: f32` — ベクトル部の Y 成分
  * `z: f32` — ベクトル部の Z 成分
  * `w: f32` — スカラー部
* **戻り値：** 指定した各成分を保持する `Quaternion`
* **エラー・境界挙動：** 正規化は行いません。回転として使う場合は単位四元数になるよう正規化するか、[`create_from_axis_angle`](#create_from_axis_angle) 等を使用してください。パニックしません。

### from_vec3

[コード例を見る](../../examples/System.Numerics/Quaternion.md#from_vec3)

```rust
pub const fn from_vec3(vector_part: Vector3, scalar_part: f32) -> Self
```

ベクトル部（[`Vector3`](./Vector3.md)）とスカラー部（`f32`）から `Quaternion` を生成します。`const fn` です。

* **引数：**
  * `vector_part: Vector3` — 虚部 `(x, y, z)` を表す 3 次元ベクトル
  * `scalar_part: f32` — 実部 `w`
* **戻り値：** `Quaternion { x: vector_part.x, y: vector_part.y, z: vector_part.z, w: scalar_part }`
* **エラー・境界挙動：** 正規化や値検証は行いません。パニックしません。

### is_identity

[コード例を見る](../../examples/System.Numerics/Quaternion.md#is_identity)

```rust
pub fn is_identity(self) -> bool
```

四元数が単位四元数 `Quaternion::IDENTITY`（`(0.0, 0.0, 0.0, 1.0)`）と等しいかを判定します。

* **引数：**
  * `self` — 判定対象の四元数
* **戻り値：** `self == Quaternion::IDENTITY` の結果
* **エラー・境界挙動：** 許容誤差を使わない IEEE 754 比較です。`-0.0 == 0.0` は `true`、`NaN` を含む場合は `false` です。なお、同じ無回転を表す `new(0.0, 0.0, 0.0, -1.0)` に対しては `false` を返します。パニックしません。

### dot

[コード例を見る](../../examples/System.Numerics/Quaternion.md#dot)

```rust
pub const fn dot(self, other: Self) -> f32
```

2 つの四元数の 4 次元内積 `self.x * other.x + self.y * other.y + self.z * other.z + self.w * other.w` を計算します。`const fn` です。

* **引数：**
  * `self` — 左辺の四元数
  * `other: Self` — 右辺の四元数
* **戻り値：** 内積スカラー値
* **エラー・境界挙動：** 成分が極大でオーバーフローすると `INFINITY` / `-INFINITY`、`NaN` を含むと `NaN` になります。パニックしません。

### length_squared

[コード例を見る](../../examples/System.Numerics/Quaternion.md#length_squared)

```rust
pub const fn length_squared(self) -> f32
```

四元数の長さ（ノルム）の 2 乗 `self.dot(self)` を返します。平方根を求めないため [`length`](#length) より軽量です。`const fn` です。

* **引数：**
  * `self` — 対象の四元数
* **戻り値：** `x² + y² + z² + w²`
* **エラー・境界挙動：** オーバーフロー時は `INFINITY`、非有限成分を含む場合は `NaN` または `INFINITY` を返します。パニックしません。

### length

[コード例を見る](../../examples/System.Numerics/Quaternion.md#length)

```rust
pub const fn length(self) -> f32
```

四元数のユークリッドノルム `MathF::sqrt(self.length_squared())` を返します。`const fn` です。

* **引数：**
  * `self` — 対象の四元数
* **戻り値：** 長さ（非負の `f32`、または `NaN` / `INFINITY`）
* **エラー・境界挙動：** 内部で [`MathF::sqrt`](../System/MathF.md) の決定論的ソフトウェア実装を使用します。`length_squared()` がオーバーフローすると `INFINITY` を返します。パニックしません。

### normalize

[コード例を見る](../../examples/System.Numerics/Quaternion.md#normalize)

```rust
pub const fn normalize(self) -> Self
```

各成分を `self.length()` で割った単位四元数を返します（.NET 互換）。`const fn` です。

* **引数：**
  * `self` — 正規化する四元数
* **戻り値：** 長さ `1.0` に正規化された `Quaternion`
* **エラー・境界挙動：** `Quaternion::ZERO` では `0.0 / 0.0` により全成分が `NaN` になります。長さが `INFINITY` となる場合は有限成分が `±0.0`、無限大成分が `NaN` になります。ゼロや非有限を安全に検出したい場合は [`try_normalize`](#try_normalize) を使用してください。パニックしません。

### try_normalize

[コード例を見る](../../examples/System.Numerics/Quaternion.md#try_normalize)

```rust
pub const fn try_normalize(self) -> Option<Self>
```

ノルムが有限かつ非ゼロの場合のみ正規化した四元数を返します（`dotrs` 独自拡張）。`const fn` です。

* **引数：**
  * `self` — 正規化する四元数
* **戻り値：** `len == 0.0 || !len.is_finite()` の場合は `None`、それ以外は `Some(Quaternion)`
* **エラー・境界挙動：** `Quaternion::ZERO` や `NaN` / `INFINITY` を含む四元数、および `length_squared()` がオーバーフローする極大な四元数に対して `None` を返します。パニックしません。

### conjugate

[コード例を見る](../../examples/System.Numerics/Quaternion.md#conjugate)

```rust
pub const fn conjugate(self) -> Self
```

ベクトル部の符号を反転した共役四元数 `(-x, -y, -z, w)` を返します。単位四元数では逆回転と等価です。`const fn` です。

* **引数：**
  * `self` — 対象の四元数
* **戻り値：** `Quaternion::new(-self.x, -self.y, -self.z, self.w)`
* **エラー・境界挙動：** 除算を行わないため常に安全に計算できます（`0.0` の符号反転は `-0.0`）。パニックしません。

### inverse

[コード例を見る](../../examples/System.Numerics/Quaternion.md#inverse)

```rust
pub const fn inverse(self) -> Self
```

四元数の乗法逆元 `conjugate(self) / length_squared(self)` を返します（.NET 互換）。`const fn` です。

* **引数：**
  * `self` — 逆元を求める四元数
* **戻り値：** `inv = 1.0 / length_squared` を用いた `(-x * inv, -y * inv, -z * inv, w * inv)`
* **エラー・境界挙動：** `Quaternion::ZERO` では `inv = +INFINITY` となり、`0.0 * INFINITY` により全成分が `NaN` になります。ゼロや非有限を安全に検出したい場合は [`try_inverse`](#try_inverse) を使用してください。パニックしません。

### try_inverse

[コード例を見る](../../examples/System.Numerics/Quaternion.md#try_inverse)

```rust
pub const fn try_inverse(self) -> Option<Self>
```

ノルムの 2 乗が有限かつ非ゼロの場合のみ逆四元数を返します（`dotrs` 独自拡張）。`const fn` です。

* **引数：**
  * `self` — 逆元を求める四元数
* **戻り値：** `ls == 0.0 || !ls.is_finite()`（`ls = self.length_squared()`）の場合は `None`、それ以外は `Some(Quaternion)`
* **エラー・境界挙動：** ゼロ四元数、非有限成分を含む四元数、および `length_squared()` がオーバーフローする極大な四元数に対して `None` を返します。パニックしません。

### create_from_axis_angle

[コード例を見る](../../examples/System.Numerics/Quaternion.md#create_from_axis_angle)

```rust
pub fn create_from_axis_angle(axis: Vector3, angle: f32) -> Self
```

回転軸 [`Vector3`](./Vector3.md) と回転角 `angle`（ラジアン）から回転四元数を生成します。内部で [`MathF::sin_cos`](../System/MathF.md) を使用します。

* **引数：**
  * `axis: Vector3` — 回転軸（単位ベクトルを前提）
  * `angle: f32` — 回転角（ラジアン）
* **戻り値：** `(s, c) = sin_cos(angle * 0.5)` を用いた `Quaternion::new(axis.x * s, axis.y * s, axis.z * s, c)`
* **エラー・境界挙動：** .NET 互換として `axis` は内部で正規化されません。非単位ベクトルを渡すと非単位四元数が生成されるため、必要に応じて事前に `axis.try_normalize()` 等で正規化してください。`angle` が非有限の場合は全成分が `NaN` になります。パニックしません。

### create_from_yaw_pitch_roll

[コード例を見る](../../examples/System.Numerics/Quaternion.md#create_from_yaw_pitch_roll)

```rust
pub fn create_from_yaw_pitch_roll(yaw: f32, pitch: f32, roll: f32) -> Self
```

オイラー角（Yaw: Y 軸、Pitch: X 軸、Roll: Z 軸）から回転四元数を生成します。内部で [`MathF::sin_cos`](../System/MathF.md) を使用します。

* **引数：**
  * `yaw: f32` — Y 軸まわりの回転角（ラジアン）
  * `pitch: f32` — X 軸まわりの回転角（ラジアン）
  * `roll: f32` — Z 軸まわりの回転角（ラジアン）
* **戻り値：** Roll → Pitch → Yaw の順に合成された回転を表す単位四元数（.NET 互換）
* **エラー・境界挙動：** いずれかの角度が非有限（`NaN` / `INFINITY`）の場合、すべての成分が `NaN` になります。パニックしません。

### create_from_rotation_matrix

[コード例を見る](../../examples/System.Numerics/Quaternion.md#create_from_rotation_matrix)

```rust
pub fn create_from_rotation_matrix(matrix: Matrix4x4) -> Self
```

行ベクトル規約の 4×4 回転行列 [`Matrix4x4`](./Matrix4x4.md) から四元数を生成します（.NET 互換符号: `m23 - m32 == +4 * x * w`）。内部で [`MathF::sqrt`](../System/MathF.md) を使用します。

* **引数：**
  * `matrix: Matrix4x4` — 純粋な回転行列（左上 3×3 部分が正規直交行列であることを前提）
* **戻り値：** 同一の回転を表す `Quaternion`
* **エラー・境界挙動：** 行列のトレース（`m11 + m22 + m33`）および対角要素 `m11`, `m22`, `m33` の大小に基づく 4 分岐により、ゼロ除算や桁落ちを抑えて計算します。ただし入力が正規直交回転行列でない場合（強い拡大縮小やせん断を含む場合）や `NaN` を含む場合は、結果が非単位四元数や `NaN` になります。パニックしません。

### slerp

[コード例を見る](../../examples/System.Numerics/Quaternion.md#slerp)

```rust
pub fn slerp(quaternion1: Self, quaternion2: Self, amount: f32) -> Self
```

2 つの四元数間を球面線形補間（Spherical Linear Interpolation）します（.NET 互換）。内部で [`MathF::acos`](../System/MathF.md) と [`MathF::sin`](../System/MathF.md) を使用します。

* **引数：**
  * `quaternion1: Self` — 開始四元数（`amount == 0.0` に対応）
  * `quaternion2: Self` — 終了四元数（`amount == 1.0` に対応）
  * `amount: f32` — 補間係数（通常 `0.0..=1.0`。クランプは行わない）
* **戻り値：** 最短経路に沿って角速度一定で補間された `Quaternion`
* **エラー・境界挙動：** `quaternion1.dot(quaternion2) < 0.0` の場合は `quaternion2` 側の符号を反転して最短経路を選択します。`cos_omega > 1.0 - 1e-6` の近接領域では `sin(omega)` によるゼロ除算を避けるため線形補間へ切り替えます（出力は再正規化されません）。単位四元数同士を渡すことを前提としており、非正規化入力では角度誤差や `NaN` が生じる場合があります。パニックしません。

### lerp

[コード例を見る](../../examples/System.Numerics/Quaternion.md#lerp)

```rust
pub fn lerp(quaternion1: Self, quaternion2: Self, amount: f32) -> Self
```

2 つの四元数間を最短経路で線形補間し、最後に正規化します（Nlerp、.NET 互換）。

* **引数：**
  * `quaternion1: Self` — 開始四元数（`amount == 0.0` に対応）
  * `quaternion2: Self` — 終了四元数（`amount == 1.0` に対応）
  * `amount: f32` — 補間係数（通常 `0.0..=1.0`。クランプは行わない）
* **戻り値：** 補間後に [`normalize`](#normalize) を適用した単位四元数
* **エラー・境界挙動：** `quaternion1.dot(quaternion2) < 0.0` の場合は `quaternion2` 側の係数を反転して最短経路を取ります。補間結果がゼロ四元数になる場合（例: 両方が `ZERO`）は最終段の `normalize` により全成分が `NaN` になります。三角関数を使わないため [`slerp`](#slerp) より高速です。パニックしません。

### concatenate

[コード例を見る](../../examples/System.Numerics/Quaternion.md#concatenate)

```rust
pub const fn concatenate(value1: Self, value2: Self) -> Self
```

2 つの回転四元数を連結します。`value1` の回転を先に適用し、続けて `value2` の回転を適用する複合回転（`value2 * value1`）を返します（.NET 仕様準拠）。`const fn` です。

* **引数：**
  * `value1: Self` — 先に適用する回転
  * `value2: Self` — 後に適用する回転
* **戻り値：** `value2 * value1` のハミルトン積に等しい `Quaternion`
* **エラー・境界挙動：** 非単位四元数を渡した場合、結果のノルムは両者のノルムの積になります。パニックしません。

---

## 関連 API

* [`Vector2`](./Vector2.md) — `transform_quat` で 2D ベクトルを四元数回転
* [`Vector3`](./Vector3.md) — `transform_quat` で 3D ベクトルを四元数回転
* [`Vector4`](./Vector4.md) — `transform_quat` で 4D ベクトルを四元数回転
* [`Plane`](./Plane.md) — `transform_quat` で平面法線を四元数回転
* [`Matrix4x4`](./Matrix4x4.md) — `create_from_quaternion` / `transform` との相互変換
* [`MathF`](../System/MathF.md) — `sqrt`・`sin_cos`・`sin`・`acos` の決定論的実装に使用
