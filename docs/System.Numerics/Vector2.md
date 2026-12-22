[仕様トップ](../index.md) > [System.Numerics](./index.md) > Vector2 ｜ [このクラスのコード例一覧へ](../../examples/System.Numerics/Vector2.md)

# Vector2

2 次元単精度浮動小数点ベクトル（`x`, `y`）を表す `#[repr(C)]` 値型構造体です。幾何計算（内積・長さ・距離・正規化・反射・補間）、成分別演算、および `Matrix3x2` / `Matrix4x4` / `Quaternion` による座標・方向・回転変換を `#![no_std]` 環境向けに提供します。`try_from_slice` を除く全 26 メソッドが `const fn` として実装されており、コンパイル時定数式でも直接利用できます。

* **名前空間：** `dotrs::System::Numerics::Vector2`（`dotrs::prelude` には含まれないため `use dotrs::System::Numerics::Vector2;` と明示的にインポートします）
* **対応する .NET 11 型：** `System.Numerics.Vector2`
* **必要な Cargo Feature：** `numerics`（`dotrs` クレートの既定 feature に含まれます。`default-features = false` で利用する場合は `features = ["numerics"]` を指定します）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点・セキュリティ設計**
> * **Panic-Free 要素アクセス（`Index` 非実装）：** .NET のインデクサー `this[int index]` は範囲外で `ArgumentOutOfRangeException` を送出しますが、`dotrs` ではパニックを排除するため `Index` / `IndexMut` トレイトを実装せず、`Option<f32>` を返す `get(index)` を提供します。スライスからの構築も長さ不足を `None` で返す `try_from_slice` のみを提供します。
> * **正規化の安全版 `try_normalize` 追加：** .NET 互換の `normalize`（ゼロベクトル等で `NaN` を返す）に加えて、長さが `0.0` または非有限（`INFINITY` / `NaN`）の場合に `None` を返す独自拡張 `try_normalize` を提供します。
> * **変換メソッド名の展開：** Rust にはオーバーロードがないため、.NET の `Transform` / `TransformNormal` は引数型ごとに `transform_mat3x2` / `transform_normal_mat3x2` / `transform_mat4x4` / `transform_normal_mat4x4` / `transform_quat` に分けています。すべて `.NET` と同じ行ベクトル規約（`v' = v * M`）を採用しています。
> * **単一丸め FMA と `multiply_add_estimate`：** `fma` は `MathF::fma` を通じた IEEE 754 単一丸め（0 ULP 厳密）の積和演算を行い、`multiply_add_estimate` は `fma` に直接委譲します。
> * **メモリレイアウトと等値比較：** `#[repr(C)]` により `x`, `y` が順に並ぶ 8 バイト構造体（4 バイトアライメント）です。`PartialEq` は IEEE 754 の `f32` 比較（`NaN != NaN`, `-0.0 == +0.0`）を行うため、`Eq` は実装されません。
> * **未提供の演算子：** スカラーを左辺に置く除算（`f32 / Vector2`）は実装されていません。`Vector2 / Vector2` と `Vector2 / f32` が利用可能です。
> * **配列変換と `const fn`：** `new` / `splat` / `get` / `to_array` / `from_array` を含め、`try_from_slice` 以外の全 26 メソッドがコンパイル時評価可能な `const fn` です。

---

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `Vector2::ZERO` | `Vector2` | `{ x: 0.0, y: 0.0 }`（ゼロベクトル） |
| `Vector2::ONE` | `Vector2` | `{ x: 1.0, y: 1.0 }`（全成分 `1.0` のベクトル） |
| `Vector2::UNIT_X` | `Vector2` | `{ x: 1.0, y: 0.0 }`（X 軸単位ベクトル） |
| `Vector2::UNIT_Y` | `Vector2` | `{ x: 0.0, y: 1.0 }`（Y 軸単位ベクトル） |

---

## 構造体フィールド一覧

メモリレイアウトは `#[repr(C)]` です（先頭から `x`, `y` の順に配置され、パディングはありません）。

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `pub x` | `f32` | X 成分 |
| `pub y` | `f32` | Y 成分 |

---

## 実装トレイト一覧

### 自動導出トレイト

* `Clone`
* `Copy`
* `Debug`
* `Default`（`Vector2::ZERO` と等価な `{ x: 0.0, y: 0.0 }`）
* `PartialEq`（成分ごとの IEEE 754 比較。`NaN` を含む場合 `false`）

### 算術演算子トレイト（`core::ops`）

| トレイト | 演算式 | 出力型 / 挙動 |
| :--- | :--- | :--- |
| `Add<Vector2>` | `a + b` | `Vector2`（成分ごとの加算） |
| `AddAssign<Vector2>` | `a += b` | 成分ごとの加算代入 |
| `Sub<Vector2>` | `a - b` | `Vector2`（成分ごとの減算） |
| `SubAssign<Vector2>` | `a -= b` | 成分ごとの減算代入 |
| `Mul<Vector2>` | `a * b` | `Vector2`（成分ごとの乗算） |
| `Mul<f32>` | `a * s` | `Vector2`（各成分とスカラーの乗算） |
| `Mul<Vector2> for f32` | `s * a` | `Vector2`（スカラーと各成分の乗算） |
| `MulAssign<Vector2>` | `a *= b` | 成分ごとの乗算代入 |
| `MulAssign<f32>` | `a *= s` | 各成分とスカラーの乗算代入 |
| `Div<Vector2>` | `a / b` | `Vector2`（成分ごとの除算） |
| `Div<f32>` | `a / s` | `Vector2`（各成分をスカラーで除算） |
| `DivAssign<Vector2>` | `a /= b` | 成分ごとの除算代入 |
| `DivAssign<f32>` | `a /= s` | 各成分をスカラーで除算代入 |
| `Neg` | `-a` | `Vector2`（各成分の符号反転 `(-self.x, -self.y)`） |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `Vector2(float, float)` | `Vector2` | `x`, `y` 成分を指定して生成する（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#new) |
| `splat` | `Vector2(float)` | `Vector2` | 全成分を同一の値で初期化して生成する（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#splat) |
| `get` | `this[int]` 相当（Panic-Free） | `Option<f32>` | インデックスで成分を取得する（範囲外は `None`、`const fn`） | [例](../../examples/System.Numerics/Vector2.md#get) |
| `to_array` | `CopyTo(float[])` 相当 | `[f32; 2]` | `[self.x, self.y]` 配列へ変換する（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#to_array) |
| `from_array` | `Vector2(ReadOnlySpan<float>)` 相当 | `Vector2` | 固定長配列 `[f32; 2]` から生成する（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#from_array) |
| `try_from_slice` | `Vector2(ReadOnlySpan<float>)` 相当（Panic-Free） | `Option<Vector2>` | スライス先頭 2 要素から生成する（不足時は `None`） | [例](../../examples/System.Numerics/Vector2.md#try_from_slice) |
| `dot` | `Vector2.Dot(Vector2, Vector2)` | `f32` | 2 ベクトルの内積を返す（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#dot) |
| `length_squared` | `LengthSquared()` | `f32` | 長さの 2 乗を返す（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#length_squared) |
| `length` | `Length()` | `f32` | ユークリッド長さを返す（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#length) |
| `distance_squared` | `Vector2.DistanceSquared(Vector2, Vector2)` | `f32` | 2 点間距離の 2 乗を返す（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#distance_squared) |
| `distance` | `Vector2.Distance(Vector2, Vector2)` | `f32` | 2 点間のユークリッド距離を返す（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#distance) |
| `normalize` | `Vector2.Normalize(Vector2)` | `Vector2` | 正規化ベクトルを返す（ゼロベクトルは `NaN`、`const fn`） | [例](../../examples/System.Numerics/Vector2.md#normalize) |
| `try_normalize` | なし（`dotrs` 独自拡張） | `Option<Vector2>` | 長さが有限かつ非ゼロの場合のみ正規化する（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#try_normalize) |
| `reflect` | `Vector2.Reflect(Vector2, Vector2)` | `Vector2` | 法線に対する反射ベクトルを返す（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#reflect) |
| `min` | `Vector2.Min(Vector2, Vector2)` | `Vector2` | 成分ごとの最小値ベクトルを返す（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#min) |
| `max` | `Vector2.Max(Vector2, Vector2)` | `Vector2` | 成分ごとの最大値ベクトルを返す（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#max) |
| `clamp` | `Vector2.Clamp(Vector2, Vector2, Vector2)` | `Vector2` | 各成分を `[min, max]` 範囲に制限する（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#clamp) |
| `lerp` | `Vector2.Lerp(Vector2, Vector2, float)` | `Vector2` | 2 ベクトル間を線形補間する（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#lerp) |
| `abs` | `Vector2.Abs(Vector2)` | `Vector2` | 各成分の絶対値を返す（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#abs) |
| `sqrt` | `Vector2.SquareRoot(Vector2)` | `Vector2` | 各成分の平方根（0.5 ULP）を返す（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#sqrt) |
| `fma` | `Vector2.FusedMultiplyAdd(Vector2, Vector2, Vector2)` | `Vector2` | 成分ごとの単一丸め積和演算 `(left * right) + addend`（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#fma) |
| `multiply_add_estimate` | `Vector2.MultiplyAddEstimate(Vector2, Vector2, Vector2)` | `Vector2` | `fma` に委譲する成分ごとの積和演算（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#multiply_add_estimate) |
| `transform_mat3x2` | `Vector2.Transform(Vector2, Matrix3x2)` | `Vector2` | 行ベクトル規約 `(x, y, 1) * Matrix3x2` で点変換する（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#transform_mat3x2) |
| `transform_normal_mat3x2` | `Vector2.TransformNormal(Vector2, Matrix3x2)` | `Vector2` | 平行移動を除き `Matrix3x2` で方向変換する（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#transform_normal_mat3x2) |
| `transform_mat4x4` | `Vector2.Transform(Vector2, Matrix4x4)` | `Vector2` | 行ベクトル規約 `(x, y, 0, 1) * Matrix4x4` で点変換する（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#transform_mat4x4) |
| `transform_normal_mat4x4` | `Vector2.TransformNormal(Vector2, Matrix4x4)` | `Vector2` | 平行移動を除き `Matrix4x4` で方向変換する（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#transform_normal_mat4x4) |
| `transform_quat` | `Vector2.Transform(Vector2, Quaternion)` | `Vector2` | 四元数 `Quaternion` で 2D ベクトルを回転する（`const fn`） | [例](../../examples/System.Numerics/Vector2.md#transform_quat) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.Numerics/Vector2.md#new)

```rust
pub const fn new(x: f32, y: f32) -> Self
```

指定した `x`, `y` 成分から `Vector2` を生成します。

* **引数：**
  * `x: f32` — X 成分
  * `y: f32` — Y 成分
* **戻り値：** `{ x, y }` を持つ `Vector2`
* **エラー・境界挙動：** エラー・パニックは発生しません。`NaN` や無限大、`-0.0` を含めビットパターンをそのまま保持します。

### splat

[コード例を見る](../../examples/System.Numerics/Vector2.md#splat)

```rust
pub const fn splat(value: f32) -> Self
```

`x`, `y` の双方を `value` に設定した `Vector2` を生成します。

* **引数：**
  * `value: f32` — 全成分に設定する値
* **戻り値：** `{ x: value, y: value }`
* **エラー・境界挙動：** エラー・パニックは発生しません。

### get

[コード例を見る](../../examples/System.Numerics/Vector2.md#get)

```rust
pub const fn get(self, index: usize) -> Option<f32>
```

指定されたインデックスに対応する成分値を Panic-Free で取得します。

* **引数：**
  * `index: usize` — 取得する成分のインデックス（`0` は `x`、`1` は `y`）
* **戻り値：** `index == 0` のとき `Some(self.x)`、`index == 1` のとき `Some(self.y)`、それ以外は `None`
* **エラー・境界挙動：** 範囲外インデックス（`2` 以上）でもパニックせず `None` を返します。

### to_array

[コード例を見る](../../examples/System.Numerics/Vector2.md#to_array)

```rust
pub const fn to_array(self) -> [f32; 2]
```

ベクトルの各成分を `[self.x, self.y]` の固定長配列に変換して返します。

* **引数：** なし（`self` を値で消費します）
* **戻り値：** `[self.x, self.y]`
* **エラー・境界挙動：** エラー・パニックは発生しません。

### from_array

[コード例を見る](../../examples/System.Numerics/Vector2.md#from_array)

```rust
pub const fn from_array(values: [f32; 2]) -> Self
```

固定長配列 `[f32; 2]` から `Vector2` を生成します。

* **引数：**
  * `values: [f32; 2]` — `[x, y]` 順の 2 要素配列
* **戻り値：** 配列先頭要素を `x`、2 番目要素を `y` とする `Vector2`（内部では分配束縛 `let [x, y] = values;` を使用）
* **エラー・境界挙動：** エラー・パニックは発生しません。

### try_from_slice

[コード例を見る](../../examples/System.Numerics/Vector2.md#try_from_slice)

```rust
pub fn try_from_slice(slice: &[f32]) -> Option<Self>
```

スライスの先頭 2 要素から `Vector2` を生成します。内部ではスライスパターンマッチ `match slice { [x, y, ..] => Some(Self { x: *x, y: *y }), _ => None }` を使用しており、添字アクセスを行いません。本メソッドのみ非 `const fn` です。

* **引数：**
  * `slice: &[f32]` — 読み取り元の単精度浮動小数点スライス
* **戻り値：** 長さが 2 以上の場合は先頭 2 要素からなる `Some(Vector2)`、長さ 0 または 1 の場合は `None`
* **エラー・境界挙動：** 要素数不足でもパニックせず `None` を返します。長さが 3 以上の場合、3 要素目以降は無視されます。

### dot

[コード例を見る](../../examples/System.Numerics/Vector2.md#dot)

```rust
pub const fn dot(self, other: Self) -> f32
```

2 つのベクトルの内積 `self.x * other.x + self.y * other.y` を返します。

* **引数：**
  * `other: Self` — もう一方のベクトル
* **戻り値：** スカラー内積値（`f32`）
* **エラー・境界挙動：** 成分が非常に大きい・小さい場合、標準 IEEE 754 `f32` 乗加算規則に従いオーバーフロー（`INFINITY`）またはアンダーフロー（`0.0`）します。

### length_squared

[コード例を見る](../../examples/System.Numerics/Vector2.md#length_squared)

```rust
pub const fn length_squared(self) -> f32
```

ベクトルの長さの 2 乗（`self.dot(self)`）を返します。平方根計算を避けたい比較用途に適しています。

* **引数：** なし（`self`）
* **戻り値：** `self.x * self.x + self.y * self.y`
* **エラー・境界挙動：** エラー・パニックは発生しません。`f32` 範囲外に溢れる場合は `f32::INFINITY`、微小すぎる場合は `0.0` にアンダーフローします。

### length

[コード例を見る](../../examples/System.Numerics/Vector2.md#length)

```rust
pub const fn length(self) -> f32
```

ベクトルのユークリッド長さ `MathF::sqrt(self.length_squared())` を返します。

* **引数：** なし（`self`）
* **戻り値：** ベクトルの長さ（`f32`）
* **エラー・境界挙動：** 成分の 2 乗がオーバーフローすると `f32::INFINITY`、アンダーフローすると `0.0` を返します。いずれかの成分が `NaN` の場合は `NaN` を返します。

### distance_squared

[コード例を見る](../../examples/System.Numerics/Vector2.md#distance_squared)

```rust
pub const fn distance_squared(self, other: Self) -> f32
```

2 点間 `self`, `other` のユークリッド距離の 2 乗 `(self.x - other.x)^2 + (self.y - other.y)^2` を返します。

* **引数：**
  * `other: Self` — 距離を測る相手の座標ベクトル
* **戻り値：** 距離の 2 乗（`f32`）
* **エラー・境界挙動：** エラー・パニックは発生しません。`f32` 演算規則に従いオーバーフロー・アンダーフローします。

### distance

[コード例を見る](../../examples/System.Numerics/Vector2.md#distance)

```rust
pub const fn distance(self, other: Self) -> f32
```

2 点間 `self`, `other` のユークリッド距離 `MathF::sqrt(self.distance_squared(other))` を返します。

* **引数：**
  * `other: Self` — 距離を測る相手の座標ベクトル
* **戻り値：** 2 点間の距離（`f32`）
* **エラー・境界挙動：** エラー・パニックは発生しません。差の 2 乗和がオーバーフローすると `f32::INFINITY`、いずれかが `NaN` の場合は `NaN` を返します。

### normalize

[コード例を見る](../../examples/System.Numerics/Vector2.md#normalize)

```rust
pub const fn normalize(self) -> Self
```

`.NET` 互換の正規化として、各成分を `self.length()` で除算した単位ベクトル（`self / self.length()`）を返します。

* **引数：** なし（`self`）
* **戻り値：** 長さ約 `1.0` の方向ベクトル
* **エラー・境界挙動：** ゼロベクトル（`Vector2::ZERO`）や 2 乗和が `0.0` にアンダーフローする極小ベクトルでは `0.0 / 0.0` となり全成分が `NaN` になります。無限大を含む場合も `NaN` または `0.0` が返ります。ゼロや非有限を安全に検知したい場合は [`try_normalize`](#try_normalize) を使用してください。

### try_normalize

[コード例を見る](../../examples/System.Numerics/Vector2.md#try_normalize)

```rust
pub const fn try_normalize(self) -> Option<Self>
```

`self.length()` が非ゼロかつ有限（`len != 0.0 && len.is_finite()`）である場合のみ正規化ベクトルを `Some(...)` で返します（`dotrs` 独自拡張）。

* **引数：** なし（`self`）
* **戻り値：** 正規化可能な場合は `Some(正規化ベクトル)`、それ以外は `None`
* **エラー・境界挙動：** `Vector2::ZERO`、`length_squared()` が `0.0` にアンダーフローする極小ベクトル、`INFINITY` / `NaN` を含むベクトルではパニックせず `None` を返します。

### reflect

[コード例を見る](../../examples/System.Numerics/Vector2.md#reflect)

```rust
pub const fn reflect(self, normal: Self) -> Self
```

入射ベクトル `self` を法線ベクトル `normal` で反射したベクトル `self - 2.0 * dot(self, normal) * normal` を返します。

* **引数：**
  * `normal: Self` — 反射面の法線ベクトル（単位ベクトルを想定）
* **戻り値：** 反射後の `Vector2`
* **エラー・境界挙動：** 内部で `normal` の正規化は行いません。単位ベクトルでない法線を渡した場合は長さに比例して拡大・縮小された結果が返ります。

### min

[コード例を見る](../../examples/System.Numerics/Vector2.md#min)

```rust
pub const fn min(self, other: Self) -> Self
```

成分ごとに小さい方の値を選択した `Vector2` を返します。内部では各成分に対し `if self.c < other.c { self.c } else { other.c }` を評価します。

* **引数：**
  * `other: Self` — 比較対象のベクトル
* **戻り値：** 各成分の最小値からなる `Vector2`
* **エラー・境界挙動：** 比較対象のいずれかの成分が `NaN` の場合、`<` 比較が `false` となるため `other` 側の成分が選ばれます。同値の場合（例：`-0.0` と `+0.0`）も `other` 側の成分が返ります。

### max

[コード例を見る](../../examples/System.Numerics/Vector2.md#max)

```rust
pub const fn max(self, other: Self) -> Self
```

成分ごとに大きい方の値を選択した `Vector2` を返します。内部では各成分に対し `if self.c > other.c { self.c } else { other.c }` を評価します。

* **引数：**
  * `other: Self` — 比較対象のベクトル
* **戻り値：** 各成分の最大値からなる `Vector2`
* **エラー・境界挙動：** 比較対象のいずれかの成分が `NaN` の場合、`>` 比較が `false` となるため `other` 側の成分が選ばれます。同値の場合も `other` 側の成分が返ります。

### clamp

[コード例を見る](../../examples/System.Numerics/Vector2.md#clamp)

```rust
pub const fn clamp(self, min: Self, max: Self) -> Self
```

各成分を `[min, max]` の範囲へ制限した `Vector2` を返します。内部では `self.min(max).max(min)` を評価します。

* **引数：**
  * `min: Self` — 下限ベクトル（成分ごと）
  * `max: Self` — 上限ベクトル（成分ごと）
* **戻り値：** 範囲制限後の `Vector2`
* **エラー・境界挙動：** パニック・エラーは発生しません。成分ごとに `min > max` となっている場合は、後から評価される `.max(min)` が優先されるため `min` の値が返ります（`.NET` 互換）。`NaN` 入力時は [`min`](#min) / [`max`](#max) の選択規則に従います。

### lerp

[コード例を見る](../../examples/System.Numerics/Vector2.md#lerp)

```rust
pub const fn lerp(self, other: Self, amount: f32) -> Self
```

補間係数 `amount` を用いて `self` と `other` の間を線形補間します。内部では `let inv = 1.0 - amount;` を用いて `self * inv + other * amount` を成分ごとに計算します。

* **引数：**
  * `other: Self` — 補間の終点ベクトル（`amount == 1.0` 時）
  * `amount: f32` — 補間係数（`0.0` で `self`、`1.0` で `other`）
* **戻り値：** 線形補間後の `Vector2`
* **エラー・境界挙動：** `amount` は `[0.0, 1.0]` に制限されません。範囲外の値を渡した場合は線形外挿が行われます。

### abs

[コード例を見る](../../examples/System.Numerics/Vector2.md#abs)

```rust
pub const fn abs(self) -> Self
```

各成分に `MathF::abs` を適用した絶対値ベクトルを返します。

* **引数：** なし（`self`）
* **戻り値：** `{ x: MathF::abs(self.x), y: MathF::abs(self.y) }`
* **エラー・境界挙動：** `-0.0` は `+0.0` に、`-Infinity` は `+Infinity` に、負の `NaN` は符号ビットが `0` の `NaN` になります。

### sqrt

[コード例を見る](../../examples/System.Numerics/Vector2.md#sqrt)

```rust
pub const fn sqrt(self) -> Self
```

各成分に IEEE 754 準拠（0.5 ULP 精度）の `MathF::sqrt` を適用したベクトルを返します。

* **引数：** なし（`self`）
* **戻り値：** `{ x: MathF::sqrt(self.x), y: MathF::sqrt(self.y) }`
* **エラー・境界挙動：** 負の成分に対しては `NaN`、`-0.0` に対しては `-0.0`、`+Infinity` に対しては `+Infinity` が返ります。

### fma

[コード例を見る](../../examples/System.Numerics/Vector2.md#fma)

```rust
pub const fn fma(left: Self, right: Self, addend: Self) -> Self
```

成分ごとに `MathF::fma` を呼び出し、単一丸め（0 ULP 厳密）の積和演算 `(left * right) + addend` を実行して返します。

* **引数：**
  * `left: Self` — 被乗数ベクトル
  * `right: Self` — 乗数ベクトル
  * `addend: Self` — 加数ベクトル
* **戻り値：** `{ x: MathF::fma(left.x, right.x, addend.x), y: MathF::fma(left.y, right.y, addend.y) }`
* **エラー・境界挙動：** 中間積の丸めや不必要なオーバーフロー／アンダーフローを伴わず、IEEE 754 厳密単一丸め規則に従います。

### multiply_add_estimate

[コード例を見る](../../examples/System.Numerics/Vector2.md#multiply_add_estimate)

```rust
pub const fn multiply_add_estimate(left: Self, right: Self, addend: Self) -> Self
```

`.NET` の `Vector2.MultiplyAddEstimate` に対応する関連関数です。`dotrs` では内部でそのまま `Self::fma(left, right, addend)` に委譲するため、単一丸めの厳密な積和演算結果を返します。

* **引数：**
  * `left: Self` — 被乗数ベクトル
  * `right: Self` — 乗数ベクトル
  * `addend: Self` — 加数ベクトル
* **戻り値：** `Self::fma(left, right, addend)` の結果
* **エラー・境界挙動：** [`fma`](#fma) と完全に同じ規則に従います。

### transform_mat3x2

[コード例を見る](../../examples/System.Numerics/Vector2.md#transform_mat3x2)

```rust
pub const fn transform_mat3x2(self, matrix: Matrix3x2) -> Self
```

行ベクトル規約 `v' = (x, y, 1) * Matrix3x2` により 2 次元座標点としてアフィン変換します。計算式は `x' = x * m11 + y * m21 + m31`、`y' = x * m12 + y * m22 + m32` です。

* **引数：**
  * `matrix: Matrix3x2` — 適用する 3×2 アフィン変換行列
* **戻り値：** 平行移動成分を含む変換後の座標ベクトル
* **エラー・境界挙動：** エラー・パニックは発生しません。

### transform_normal_mat3x2

[コード例を見る](../../examples/System.Numerics/Vector2.md#transform_normal_mat3x2)

```rust
pub const fn transform_normal_mat3x2(self, matrix: Matrix3x2) -> Self
```

行ベクトル規約で平行移動成分（`m31`, `m32`）を除き、方向ベクトル（法線・速度等）として `Matrix3x2` で変換します。計算式は `x' = x * m11 + y * m21`、`y' = x * m12 + y * m22` です。

* **引数：**
  * `matrix: Matrix3x2` — 適用する 3×2 変換行列
* **戻り値：** 平行移動成分を無視した変換後の方向ベクトル
* **エラー・境界挙動：** 非一様スケールやせん断を含む行列では、変換後に方向ベクトルが単位長さを保たないため、必要に応じて再正規化してください。

### transform_mat4x4

[コード例を見る](../../examples/System.Numerics/Vector2.md#transform_mat4x4)

```rust
pub const fn transform_mat4x4(self, matrix: Matrix4x4) -> Self
```

行ベクトル規約 `v' = (x, y, 0, 1) * Matrix4x4` により 2 次元座標点を変換します。計算式は `x' = x * m11 + y * m21 + m41`、`y' = x * m12 + y * m22 + m42` です。

* **引数：**
  * `matrix: Matrix4x4` — 適用する 4×4 変換行列
* **戻り値：** `x'`, `y'` 成分からなる変換後の `Vector2`
* **エラー・境界挙動：** 出力の `z` / `w` 成分や透視除算（`/ w`）は適用されません。

### transform_normal_mat4x4

[コード例を見る](../../examples/System.Numerics/Vector2.md#transform_normal_mat4x4)

```rust
pub const fn transform_normal_mat4x4(self, matrix: Matrix4x4) -> Self
```

行ベクトル規約で平行移動成分（`m41`, `m42`）を除き、方向ベクトルとして `Matrix4x4` で変換します。計算式は `x' = x * m11 + y * m21`、`y' = x * m12 + y * m22` です。

* **引数：**
  * `matrix: Matrix4x4` — 適用する 4×4 変換行列
* **戻り値：** 平行移動成分を無視した変換後の方向ベクトル
* **エラー・境界挙動：** エラー・パニックは発生しません。

### transform_quat

[コード例を見る](../../examples/System.Numerics/Vector2.md#transform_quat)

```rust
pub const fn transform_quat(self, rotation: Quaternion) -> Self
```

3 次元ベクトル `(self.x, self.y, 0.0)` に四元数 `rotation` を適用した回転結果の `(x', y')` 成分を返します。内部では `x2 = 2*rx`, `y2 = 2*ry`, `z2 = 2*rz`, `wz2 = rw*z2`, `xx2 = rx*x2`, `xy2 = rx*y2`, `yy2 = ry*y2`, `zz2 = rz*z2` を用いて `x' = x * (1 - yy2 - zz2) + y * (xy2 - wz2)`、`y' = x * (xy2 + wz2) + y * (1 - xx2 - zz2)` を評価します。

* **引数：**
  * `rotation: Quaternion` — 回転を表す四元数（純粋回転には単位四元数を想定）
* **戻り値：** 回転後の `(x', y')` 成分からなる `Vector2`
* **エラー・境界挙動：** 内部で `rotation` の正規化は行いません。Z 軸以外の回転成分を持つ四元数を渡した場合、結果の Z 成分は破棄されます。
