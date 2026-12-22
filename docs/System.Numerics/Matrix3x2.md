[仕様トップ](../index.md) > [System.Numerics](./index.md) > Matrix3x2 ｜ [このクラスのコード例一覧へ](../../examples/System.Numerics/Matrix3x2.md)

# Matrix3x2

2 次元のアフィン変換（平行移動・拡大縮小・回転・せん断）を表現する 3×2 単精度浮動小数点行列構造体です。`#[repr(C)]` の 24 バイト固定レイアウトと行ベクトル規約（`v' = (x, y, 1) * M`）を採用しており、[`Vector2`](./Vector2.md) の座標・方向変換と組み合わせた 2D グラフィックス・UI レイアウト計算を `#![no_std]` 環境向けに提供します。全 20 メソッドのうち 13 メソッドが `const fn` です。

* **名前空間：** `dotrs::System::Numerics::Matrix3x2`（`dotrs::prelude` には含まれないため `use dotrs::System::Numerics::Matrix3x2;` と明示的にインポートします）
* **対応する .NET 11 型：** `System.Numerics.Matrix3x2`
* **必要な Cargo Feature：** `numerics`（`dotrs` クレートの既定 feature に含まれます。`default-features = false` で利用する場合は `features = ["numerics"]` を指定します）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点・セキュリティ設計**
> * **Panic-Free 要素アクセス（`Index` 非実装）：** .NET の 2 次元インデクサ `this[int row, int column]` は範囲外で `ArgumentOutOfRangeException` を送出しますが、`dotrs` ではパニックを排除するため `Index` / `IndexMut` トレイトを実装せず、0 始まりの `(row, col)` を受け取って `Option<f32>` を返す `get` を提供します。
> * **逆行列 `invert` の戻り値とレシーバ：** .NET の `Matrix3x2.Invert(Matrix3x2, out Matrix3x2)`（失敗時に `false` と `NaN` 成分行列を出力）とは異なり、`invert(&self) -> Option<Self>` を返します。レシーバが `&self`（借用）である点に注意してください。行列式が `0.0`、非有限（`NaN` / `INFINITY`）、または `|det| < f32::EPSILON * 1e-6` の場合に `None` を返します。
> * **オーバーロードの分離と未収録オーバーロード：** Rust には関数オーバーロードがないため、.NET の `CreateTranslation`・`CreateScale`・`CreateSkew`・`CreateRotation` は引数構成ごとに `create_translation` / `create_translation_xy`、`create_scale` / `create_scale_uniform` / `create_scale_center` / `create_scale_vec_center`、`create_skew` / `create_skew_center`、`create_rotation` / `create_rotation_center` へ展開しています。なお、`CreateScale(Vector2)` 単体版は定義されていないため `create_scale(scales.x, scales.y)` または `create_scale_vec_center(scales, Vector2::ZERO)` を使用します。
> * **メモリレイアウトと `Default` の値：** `#[repr(C)]` により `m11`, `m12`, `m21`, `m22`, `m31`, `m32` が順に並ぶ 24 バイト構造体（4 バイトアライメント・パディングなし）です。`Default::default()` は全成分が `0.0` のゼロ行列であり、単位行列 [`Matrix3x2::IDENTITY`](#定数一覧) ではありません。
> * **等値比較と演算子：** `PartialEq` は成分ごとの IEEE 754 `f32` 比較（`NaN != NaN`, `-0.0 == +0.0`）を行うため、`Eq` および `Hash` は実装されません。スカラーを左辺に置く乗算（`f32 * Matrix3x2`）および除算演算子は実装されていません。
> * **`lerp` の丸め順：** `lerp` は `self.mij * (1.0 - amount) + other.mij * amount` の演算順で補間し、.NET 11 互換の浮動小数点丸め結果を得ます。
> * **行ベクトル規約：** 合成行列 `a * b` は「変換 `a` を適用した後に変換 `b` を適用する」変換を表し、`Vector2::transform_mat3x2` の `v.transform_mat3x2(a * b)` は `v.transform_mat3x2(a).transform_mat3x2(b)` と等価です。

---

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `Matrix3x2::IDENTITY` | `Matrix3x2` | `{ m11: 1.0, m12: 0.0, m21: 0.0, m22: 1.0, m31: 0.0, m32: 0.0 }`（3×2 単位行列） |

---

## 構造体フィールド一覧

メモリレイアウトは `#[repr(C)]` です（先頭から `m11`, `m12`, `m21`, `m22`, `m31`, `m32` の順に配置され、パディングはありません。行インデックス・列インデックスともに 1 始まりで、暗黙の第 3 列は `[0.0, 0.0, 1.0]` として扱われます）。

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `pub m11` | `f32` | 1 行 1 列の要素（X スケール / 回転余弦成分） |
| `pub m12` | `f32` | 1 行 2 列の要素（Y せん断 / 回転正弦成分） |
| `pub m21` | `f32` | 2 行 1 列の要素（X せん断 / 回転負正弦成分） |
| `pub m22` | `f32` | 2 行 2 列の要素（Y スケール / 回転余弦成分） |
| `pub m31` | `f32` | 3 行 1 列の要素（X 方向の平行移動） |
| `pub m32` | `f32` | 3 行 2 列の要素（Y 方向の平行移動） |

---

## 実装トレイト一覧

### 自動導出トレイト

* `Clone`
* `Copy`
* `Debug`
* `Default`（全成分が `0.0` のゼロ行列。単位行列ではない）
* `PartialEq`（成分ごとの IEEE 754 比較。`NaN` を含む場合 `false`、`-0.0 == +0.0` は `true`）

### 算術演算子トレイト（`core::ops`）

| トレイト | 演算式 | 出力型 / 挙動 |
| :--- | :--- | :--- |
| `Add<Matrix3x2>` | `a + b` | `Matrix3x2`（6 成分ごとの加算） |
| `AddAssign<Matrix3x2>` | `a += b` | 6 成分ごとの加算代入 |
| `Sub<Matrix3x2>` | `a - b` | `Matrix3x2`（6 成分ごとの減算） |
| `SubAssign<Matrix3x2>` | `a -= b` | 6 成分ごとの減算代入 |
| `Mul<Matrix3x2>` | `a * b` | `Matrix3x2`（暗黙の第 3 列 `[0, 0, 1]` を含む行ベクトル規約の行列合成。`a` の後に `b` を適用） |
| `Mul<f32>` | `a * s` | `Matrix3x2`（全 6 成分のスカラー倍） |
| `MulAssign<Matrix3x2>` | `a *= b` | 行列合成の結果を代入 |
| `MulAssign<f32>` | `a *= s` | 全 6 成分をスカラー倍して代入 |
| `Neg` | `-a` | `Matrix3x2`（全 6 成分の符号反転） |

> `f32 * Matrix3x2`（左スカラー乗算）、`Div` / `DivAssign`、`Index` / `IndexMut`、`Eq`、`Hash` は実装されていません。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `Matrix3x2(float, float, float, float, float, float)` | `Matrix3x2` | 6 成分を指定して生成する（`const fn`） | [例](../../examples/System.Numerics/Matrix3x2.md#new) |
| `get` | `this[int, int]` 相当（Panic-Free） | `Option<f32>` | 0 始まりの `(row, col)` で要素を取得する（範囲外は `None`、`const fn`） | [例](../../examples/System.Numerics/Matrix3x2.md#get) |
| `to_array` | 独自拡張 | `[f32; 6]` | 行優先順の固定長配列 `[f32; 6]` へ変換する（`const fn`） | [例](../../examples/System.Numerics/Matrix3x2.md#to_array) |
| `from_array` | 独自拡張 | `Matrix3x2` | 行優先順の固定長配列 `[f32; 6]` から生成する（`const fn`） | [例](../../examples/System.Numerics/Matrix3x2.md#from_array) |
| `is_identity` | `IsIdentity` | `bool` | 単位行列と厳密に一致するかを判定する | [例](../../examples/System.Numerics/Matrix3x2.md#is_identity) |
| `translation` | `Translation` (get) | `Vector2` | 平行移動成分 `(m31, m32)` を取得する（`const fn`） | [例](../../examples/System.Numerics/Matrix3x2.md#translation) |
| `set_translation` | `Translation` (set) | `()` | 平行移動成分 `(m31, m32)` を上書きする | [例](../../examples/System.Numerics/Matrix3x2.md#set_translation) |
| `get_determinant` | `GetDeterminant()` | `f32` | 線形部の行列式 `m11 * m22 - m21 * m12` を返す（`const fn`） | [例](../../examples/System.Numerics/Matrix3x2.md#get_determinant) |
| `invert` | `Matrix3x2.Invert(Matrix3x2, out Matrix3x2)` | `Option<Matrix3x2>` | 逆行列を算出する（特異行列・非有限時は `None`） | [例](../../examples/System.Numerics/Matrix3x2.md#invert) |
| `lerp` | `Matrix3x2.Lerp(Matrix3x2, Matrix3x2, float)` | `Matrix3x2` | 2 行列間を成分ごとに線形補間する（`const fn`） | [例](../../examples/System.Numerics/Matrix3x2.md#lerp) |
| `create_translation` | `Matrix3x2.CreateTranslation(Vector2)` | `Matrix3x2` | ベクトル指定の平行移動行列を生成する（`const fn`） | [例](../../examples/System.Numerics/Matrix3x2.md#create_translation) |
| `create_translation_xy` | `Matrix3x2.CreateTranslation(float, float)` | `Matrix3x2` | `x`, `y` 指定の平行移動行列を生成する（`const fn`） | [例](../../examples/System.Numerics/Matrix3x2.md#create_translation_xy) |
| `create_scale` | `Matrix3x2.CreateScale(float, float)` | `Matrix3x2` | X / Y 倍率を指定した拡大縮小行列を生成する（`const fn`） | [例](../../examples/System.Numerics/Matrix3x2.md#create_scale) |
| `create_scale_uniform` | `Matrix3x2.CreateScale(float)` | `Matrix3x2` | 等方倍率の拡大縮小行列を生成する（`const fn`） | [例](../../examples/System.Numerics/Matrix3x2.md#create_scale_uniform) |
| `create_scale_center` | `Matrix3x2.CreateScale(float, float, Vector2)` | `Matrix3x2` | 中心点基準の拡大縮小行列を生成する（`const fn`） | [例](../../examples/System.Numerics/Matrix3x2.md#create_scale_center) |
| `create_scale_vec_center` | `Matrix3x2.CreateScale(Vector2, Vector2)` | `Matrix3x2` | 倍率ベクトル・中心点基準の拡大縮小行列を生成する（`const fn`） | [例](../../examples/System.Numerics/Matrix3x2.md#create_scale_vec_center) |
| `create_skew` | `Matrix3x2.CreateSkew(float, float)` | `Matrix3x2` | 原点基準のせん断行列を生成する | [例](../../examples/System.Numerics/Matrix3x2.md#create_skew) |
| `create_skew_center` | `Matrix3x2.CreateSkew(float, float, Vector2)` | `Matrix3x2` | 中心点基準のせん断行列を生成する | [例](../../examples/System.Numerics/Matrix3x2.md#create_skew_center) |
| `create_rotation` | `Matrix3x2.CreateRotation(float)` | `Matrix3x2` | 原点中心の回転行列を生成する | [例](../../examples/System.Numerics/Matrix3x2.md#create_rotation) |
| `create_rotation_center` | `Matrix3x2.CreateRotation(float, Vector2)` | `Matrix3x2` | 指定中心点まわりの回転行列を生成する | [例](../../examples/System.Numerics/Matrix3x2.md#create_rotation_center) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#new)

```rust
pub const fn new(m11: f32, m12: f32, m21: f32, m22: f32, m31: f32, m32: f32) -> Self
```

6 つの要素を行優先順に指定して `Matrix3x2` を生成します。`const fn` のため、コンパイル時定数式で利用できます。

* **引数：**
  * `m11: f32` — 1 行 1 列の要素
  * `m12: f32` — 1 行 2 列の要素
  * `m21: f32` — 2 行 1 列の要素
  * `m22: f32` — 2 行 2 列の要素
  * `m31: f32` — 3 行 1 列の要素（X 平行移動）
  * `m32: f32` — 3 行 2 列の要素（Y 平行移動）
* **戻り値：** 指定した各要素を格納した `Matrix3x2`
* **エラー・境界挙動：** 値の検証・丸め・正規化は行わず、渡された `f32` ビット列をそのまま保持します。パニックしません。

### get

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#get)

```rust
pub const fn get(self, row: usize, col: usize) -> Option<f32>
```

0 始まりの行インデックス `row`（`0..=2`）と列インデックス `col`（`0..=1`）で要素を取得します。`const fn` です。

* **引数：**
  * `self` — 対象の行列
  * `row: usize` — 行インデックス（`0` = 第 1 行、`1` = 第 2 行、`2` = 第 3 行）
  * `col: usize` — 列インデックス（`0` = 第 1 列、`1` = 第 2 列）
* **戻り値：** 有効範囲内なら `Some(要素値)`、範囲外なら `None`
* **エラー・境界挙動：** `row >= 3` または `col >= 2` の場合はパニックせず `None` を返します（暗黙の第 3 列 `[0, 0, 1]` は取得対象外です）。

### to_array

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#to_array)

```rust
pub const fn to_array(self) -> [f32; 6]
```

行列の 6 要素を行優先順 `[m11, m12, m21, m22, m31, m32]` の固定長配列へ変換します。`const fn` です。

* **引数：**
  * `self` — 対象の行列
* **戻り値：** 行優先順の `[f32; 6]`
* **エラー・境界挙動：** 各要素の値をそのままコピーします。パニックしません。

### from_array

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#from_array)

```rust
pub const fn from_array(values: [f32; 6]) -> Self
```

行優先順 `[m11, m12, m21, m22, m31, m32]` の固定長配列から `Matrix3x2` を生成します。`const fn` です。

* **引数：**
  * `values: [f32; 6]` — 6 要素の行優先配列
* **戻り値：** 配列要素を各フィールドへ格納した `Matrix3x2`
* **エラー・境界挙動：** 固定長配列のため長さ不足による失敗はなく、`to_array` と可逆的に往復できます。パニックしません。

### is_identity

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#is_identity)

```rust
pub fn is_identity(self) -> bool
```

行列が単位行列 `Matrix3x2::IDENTITY` と等しいかを判定します。

* **引数：**
  * `self` — 判定対象の行列
* **戻り値：** `m11 == 1.0 && m22 == 1.0 && m12 == 0.0 && m21 == 0.0 && m31 == 0.0 && m32 == 0.0` の場合 `true`、それ以外は `false`
* **エラー・境界挙動：** 許容誤差を用いない IEEE 754 厳密比較です。`-0.0 == 0.0` は `true`、いずれかの成分が `NaN` の場合は `false` になります。パニックしません。

### translation

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#translation)

```rust
pub const fn translation(self) -> Vector2
```

行列の平行移動成分 `(m31, m32)` を [`Vector2`](./Vector2.md) として返します。`const fn` です。

* **引数：**
  * `self` — 対象の行列
* **戻り値：** `Vector2 { x: self.m31, y: self.m32 }`
* **エラー・境界挙動：** 線形部（`m11`, `m12`, `m21`, `m22`）は参照せず、`m31`, `m32` をそのまま返します。パニックしません。

### set_translation

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#set_translation)

```rust
pub fn set_translation(&mut self, value: Vector2)
```

行列の平行移動成分（`m31`, `m32`）を指定した [`Vector2`](./Vector2.md) の成分で更新します。

* **引数：**
  * `&mut self` — 更新対象の行列
  * `value: Vector2` — 新しい平行移動成分（`m31 = value.x`, `m32 = value.y`）
* **戻り値：** `()`
* **エラー・境界挙動：** 線形部（`m11`, `m12`, `m21`, `m22`）は変更されません。パニックしません。

### get_determinant

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#get_determinant)

```rust
pub const fn get_determinant(self) -> f32
```

暗黙の第 3 列 `[0.0, 0.0, 1.0]` を含む 3×3 アフィン行列の行列式 `m11 * m22 - m21 * m12` を計算します。`const fn` です。

* **引数：**
  * `self` — 対象の行列
* **戻り値：** 行列式（符号付き面積倍率）
* **エラー・境界挙動：** 平行移動成分（`m31`, `m32`）は結果に影響しません。成分が極大でオーバーフローした場合は `INFINITY` / `-INFINITY`、`NaN` を含む場合は `NaN` を返します。パニックしません。

### invert

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#invert)

```rust
pub fn invert(&self) -> Option<Self>
```

行列が可逆である場合に逆行列を算出して `Some(inv)` を返します。レシーバは値ではなく借用 `&self` です。

* **引数：**
  * `&self` — 逆行列を求める対象の行列参照
* **戻り値：** 可逆であれば `Some(Matrix3x2)`、特異行列または非有限の場合は `None`
* **エラー・境界挙動：** `det = self.get_determinant()` を計算し、`MathF::abs(det) < f32::EPSILON * 1e-6`、`det == 0.0`、または `!det.is_finite()` のいずれかに該当する場合にパニックせず `None` を返します。可逆時は `inv_det = 1.0 / det` を用いて線形部および平行移動部（`m31 = (m21 * m32 - m31 * m22) * inv_det`, `m32 = (m31 * m12 - m11 * m32) * inv_det`）を求めます。

### lerp

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#lerp)

```rust
pub const fn lerp(self, other: Self, amount: f32) -> Self
```

2 つの行列の全 6 要素を係数 `amount` で線形補間します。`const fn` です。

* **引数：**
  * `self` — 補間の開始行列（`amount == 0.0` に対応）
  * `other: Self` — 補間の終了行列（`amount == 1.0` に対応）
  * `amount: f32` — 補間係数（クランプされないため `0.0..=1.0` 外は外挿）
* **戻り値：** 各成分を `self.mij * (1.0 - amount) + other.mij * amount` で算出した `Matrix3x2`
* **エラー・境界挙動：** `amount` はクランプされません。`self` と `other` が回転行列であっても直交性は保持されないため、滑らかな回転補間が必要な場合は [`create_rotation`](#create_rotation) に補間した角度を渡すことを検討してください。パニックしません。

### create_translation

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#create_translation)

```rust
pub const fn create_translation(position: Vector2) -> Self
```

[`Vector2`](./Vector2.md) で指定されたオフセットを持つ平行移動行列を生成します。`const fn` です。

* **引数：**
  * `position: Vector2` — X / Y 方向の平行移動量
* **戻り値：** `Matrix3x2::new(1.0, 0.0, 0.0, 1.0, position.x, position.y)`
* **エラー・境界挙動：** 値の正規化・検証は行わず、そのまま `m31`, `m32` に格納します。パニックしません。

### create_translation_xy

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#create_translation_xy)

```rust
pub const fn create_translation_xy(x_position: f32, y_position: f32) -> Self
```

スカラー値で X / Y 方向のオフセットを指定して平行移動行列を生成します。`const fn` です。

* **引数：**
  * `x_position: f32` — X 方向の平行移動量
  * `y_position: f32` — Y 方向の平行移動量
* **戻り値：** `Matrix3x2::new(1.0, 0.0, 0.0, 1.0, x_position, y_position)`
* **エラー・境界挙動：** 値の正規化・検証は行わず、そのまま `m31`, `m32` に格納します。パニックしません。

### create_scale

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#create_scale)

```rust
pub const fn create_scale(x_scale: f32, y_scale: f32) -> Self
```

原点基準で X / Y 軸それぞれの倍率を指定した拡大縮小行列を生成します。`const fn` です。

* **引数：**
  * `x_scale: f32` — X 軸方向の拡大縮小倍率
  * `y_scale: f32` — Y 軸方向の拡大縮小倍率
* **戻り値：** `Matrix3x2::new(x_scale, 0.0, 0.0, y_scale, 0.0, 0.0)`
* **エラー・境界挙動：** 負値で反転、`0.0` で退化（[`invert`](#invert) 不可）な行列になります。パニックしません。

### create_scale_uniform

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#create_scale_uniform)

```rust
pub const fn create_scale_uniform(scale: f32) -> Self
```

X / Y 双方に同じ倍率を適用する等方拡大縮小行列を生成します。`const fn` です。

* **引数：**
  * `scale: f32` — X / Y 共通の拡大縮小倍率
* **戻り値：** `Matrix3x2::create_scale(scale, scale)`
* **エラー・境界挙動：** `scale == 0.0` の場合は特異行列となり、`invert` は `None` を返します。パニックしません。

### create_scale_center

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#create_scale_center)

```rust
pub const fn create_scale_center(x_scale: f32, y_scale: f32, center_point: Vector2) -> Self
```

指定した中心点 `center_point` を不動点として拡大縮小する行列を生成します。`const fn` です。

* **引数：**
  * `x_scale: f32` — X 軸方向の拡大縮小倍率
  * `y_scale: f32` — Y 軸方向の拡大縮小倍率
  * `center_point: Vector2` — 拡大縮小の基準中心点
* **戻り値：** `m31 = center_point.x * (1.0 - x_scale)`、`m32 = center_point.y * (1.0 - y_scale)` を持つ `Matrix3x2`
* **エラー・境界挙動：** `center_point` をこの行列で変換すると（丸め誤差の範囲内で）同じ座標に留まります。パニックしません。

### create_scale_vec_center

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#create_scale_vec_center)

```rust
pub const fn create_scale_vec_center(scales: Vector2, center_point: Vector2) -> Self
```

[`Vector2`](./Vector2.md) で倍率を指定し、中心点 `center_point` を不動点として拡大縮小する行列を生成します。`const fn` です。

* **引数：**
  * `scales: Vector2` — X / Y 方向の拡大縮小倍率
  * `center_point: Vector2` — 拡大縮小の基準中心点
* **戻り値：** `Matrix3x2::create_scale_center(scales.x, scales.y, center_point)`
* **エラー・境界挙動：** 挙動は [`create_scale_center`](#create_scale_center) と同一です。パニックしません。

### create_skew

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#create_skew)

```rust
pub fn create_skew(radians_x: f32, radians_y: f32) -> Self
```

原点基準のせん断（スキュー）変換行列を生成します。内部で [`MathF::tan`](../System/MathF.md) を使用します。

* **引数：**
  * `radians_x: f32` — X 軸方向のせん断角（ラジアン）
  * `radians_y: f32` — Y 軸方向のせん断角（ラジアン）
* **戻り値：** `Matrix3x2::new(1.0, tan(radians_y), tan(radians_x), 1.0, 0.0, 0.0)`
* **エラー・境界挙動：** 角度が非有限（`NaN` / `INFINITY`）の場合、`MathF::tan` が `NaN` を返すため該当要素が `NaN` になります。`±π/2` 付近では正接が非常に大きな値となります。パニックしません。

### create_skew_center

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#create_skew_center)

```rust
pub fn create_skew_center(radians_x: f32, radians_y: f32, center_point: Vector2) -> Self
```

指定した中心点 `center_point` を不動点とするせん断変換行列を生成します。内部で [`MathF::tan`](../System/MathF.md) を使用します。

* **引数：**
  * `radians_x: f32` — X 軸方向のせん断角（ラジアン）
  * `radians_y: f32` — Y 軸方向のせん断角（ラジアン）
  * `center_point: Vector2` — せん断の基準中心点
* **戻り値：** `m12 = tan(radians_y)`, `m21 = tan(radians_x)`, `m31 = -center_point.y * tan(radians_x)`, `m32 = -center_point.x * tan(radians_y)` を持つ `Matrix3x2`
* **エラー・境界挙動：** `radians_x` / `radians_y` が非有限の場合は `NaN` 成分を含みます。`center_point` の座標は行ベクトル規約で変換した際に変化しません。パニックしません。

### create_rotation

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#create_rotation)

```rust
pub fn create_rotation(radians: f32) -> Self
```

原点を中心として `radians` ラジアン回転する行列を生成します。内部で [`MathF::sin_cos`](../System/MathF.md) を使用します。

* **引数：**
  * `radians: f32` — 回転角（ラジアン）
* **戻り値：** `Matrix3x2::create_rotation_center(radians, Vector2::ZERO)`（`(cos, sin, -sin, cos, 0.0, 0.0)`）
* **エラー・境界挙動：** `radians` が非有限（`NaN` / `INFINITY`）の場合、`MathF::sin_cos` が `(NaN, NaN)` を返すため `m11`〜`m32` が `NaN` になります。パニックしません。

### create_rotation_center

[コード例を見る](../../examples/System.Numerics/Matrix3x2.md#create_rotation_center)

```rust
pub fn create_rotation_center(radians: f32, center_point: Vector2) -> Self
```

指定した中心点 `center_point` を中心として `radians` ラジアン回転する行列を生成します。内部で [`MathF::sin_cos`](../System/MathF.md) を使用します。

* **引数：**
  * `radians: f32` — 回転角（ラジアン）
  * `center_point: Vector2` — 回転の基準中心点
* **戻り値：** `s = sin(radians)`, `c = cos(radians)` とし、`m31 = center_point.x * (1.0 - c) + center_point.y * s`, `m32 = center_point.y * (1.0 - c) - center_point.x * s` を設定した `Matrix3x2::new(c, s, -s, c, x, y)`
* **エラー・境界挙動：** `radians` が非有限の場合、すべての成分が `NaN` になります。標準の右手 2D 座標系（+X 右・+Y 上）で行ベクトルに右から掛けた場合、反時計回り（+X が +Y 方向へ向く）回転になります。パニックしません。

---

## 関連 API

* [`Vector2`](./Vector2.md) — `transform_mat3x2` / `transform_normal_mat3x2` で `Matrix3x2` を適用
* [`Matrix4x4`](./Matrix4x4.md) — `from_mat3x2` で 3×2 行列を 4×4 行列へ拡張
* [`MathF`](../System/MathF.md) — 回転・せん断の三角関数および `invert` の絶対値計算に使用
