[仕様トップ](../index.md) > [System.Numerics](./index.md) > Plane ｜ [このクラスのコード例一覧へ](../../examples/System.Numerics/Plane.md)

# Plane

3 次元空間上の平面 `normal · p + d = 0` を表す値型構造体です。`#[repr(C)]` の 16 バイト固定レイアウトを備え、3 頂点からの平面生成、正規化、同次座標・点座標・方向ベクトルとの内積計算、および [`Matrix4x4`](./Matrix4x4.md) / [`Quaternion`](./Quaternion.md) による平面変換を `#![no_std]` 環境向けに提供します。全 11 メソッドのうち 9 メソッドが `const fn` です。

* **名前空間：** `dotrs::System::Numerics::Plane`（`dotrs::prelude` には含まれないため `use dotrs::System::Numerics::Plane;` と明示的にインポートします）
* **対応する .NET 11 型：** `System.Numerics.Plane`
* **必要な Cargo Feature：** `numerics`（`dotrs` クレートの既定 feature に含まれます。`default-features = false` で利用する場合は `features = ["numerics"]` を指定します）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点・セキュリティ設計**
> * **特異行列に対する `transform_mat4x4` と安全版 `try_transform_mat4x4`：** `transform_mat4x4` は引数の `matrix` を内部で `Matrix4x4::invert` して逆転置行列により平面を変換します（元の変換行列をそのまま渡します）。特異行列等で逆行列が存在しない場合、**ゼロ平面ではなく全成分 `NaN` の平面**（`from_xyzd(f32::NAN, f32::NAN, f32::NAN, f32::NAN)`）を返します。特異行列を安全に判定したい場合は `Option<Plane>` を返す独自拡張 `try_transform_mat4x4` を使用してください。
> * **コンストラクタおよび `Transform` オーバーロードの分離：** Rust には関数オーバーロードがないため、.NET のコンストラクタは `new(Vector3, f32)` / `from_xyzd(x, y, z, d)` / `from_vec4(Vector4)` へ、`Transform` は `transform_mat4x4`（および `try_transform_mat4x4`）と `transform_quat` へ展開しています。
> * **正規化の安全版なし：** `Plane` には `try_normalize` は用意されておらず、ゼロ法線を `normalize` に渡すと `1.0 / 0.0`（`+INFINITY`）との乗算により `NaN` または無限大成分が生じます。ゼロ法線の可能性を排除したい場合は、事前に `normal.length_squared()` を確認するか `normal.try_normalize()` を併用してください。
> * **メモリレイアウトと定数・演算子：** `#[repr(C)]` により `normal`（12 バイト）に続いて `d`（4 バイト）が並ぶ 16 バイト構造体（4 バイトアライメント・パディングなし）です。定数定義および `core::ops` の演算子トレイト実装はありません。`PartialEq` は IEEE 754 比較（`NaN != NaN`, `-0.0 == +0.0`）を行うため `Eq` および `Hash` は実装されません。

---

## 定数一覧

`Plane` に公開定数は定義されていません（0 件）。ゼロ平面が必要な場合は `Plane::default()` または `Plane::from_xyzd(0.0, 0.0, 0.0, 0.0)` を使用してください。

---

## 構造体フィールド一覧

メモリレイアウトは `#[repr(C)]` です（先頭から `normal`, `d` の順に配置され、パディングはありません）。平面方程式は `normal.x * x + normal.y * y + normal.z * z + d = 0` です。

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `pub normal` | [`Vector3`](./Vector3.md) | 平面の法線ベクトル（正規化済みであることを想定する演算が多い） |
| `pub d` | `f32` | 平面方程式の定数項（単位法線時は原点からの符号付き距離の負値） |

---

## 実装トレイト一覧

### 自動導出トレイト

* `Clone`
* `Copy`
* `Debug`
* `Default`（`{ normal: Vector3::ZERO, d: 0.0 }`）
* `PartialEq`（`normal` および `d` の IEEE 754 比較。`NaN` を含む場合 `false`、`-0.0 == +0.0` は `true`）

> `core::ops` の算術演算子トレイト（`Add` 等）、`Index` / `IndexMut`、`Eq`、`Hash` は実装されていません。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `Plane(Vector3, float)` | `Plane` | 法線ベクトルと `d` を指定して生成する（`const fn`） | [例](../../examples/System.Numerics/Plane.md#new) |
| `from_xyzd` | `Plane(float, float, float, float)` | `Plane` | 法線成分 `(x, y, z)` と `d` から生成する（`const fn`） | [例](../../examples/System.Numerics/Plane.md#from_xyzd) |
| `from_vec4` | `Plane(Vector4)` | `Plane` | [`Vector4`](./Vector4.md) の `(x, y, z, w)` から生成する（`const fn`） | [例](../../examples/System.Numerics/Plane.md#from_vec4) |
| `create_from_vertices` | `Plane.CreateFromVertices(Vector3, Vector3, Vector3)` | `Plane` | 3 頂点の反時計回り外積法線に基づく平面を生成する（`const fn`） | [例](../../examples/System.Numerics/Plane.md#create_from_vertices) |
| `normalize` | `Plane.Normalize(Plane)` | `Plane` | 法線長が `1` になるよう `normal` と `d` をスケーリングする（`const fn`） | [例](../../examples/System.Numerics/Plane.md#normalize) |
| `dot` | `Plane.Dot(Plane, Vector4)` | `f32` | 4 次元同次ベクトルとの内積を返す（`const fn`） | [例](../../examples/System.Numerics/Plane.md#dot) |
| `dot_coordinate` | `Plane.DotCoordinate(Plane, Vector3)` | `f32` | 3D 点座標に対する符号付き距離評価値 `normal · p + d` を返す（`const fn`） | [例](../../examples/System.Numerics/Plane.md#dot_coordinate) |
| `dot_normal` | `Plane.DotNormal(Plane, Vector3)` | `f32` | 3D 方向ベクトルと法線との内積 `normal · v` を返す（`const fn`） | [例](../../examples/System.Numerics/Plane.md#dot_normal) |
| `try_transform_mat4x4` | 独自拡張 | `Option<Plane>` | 逆転置行列で平面を変換する（特異行列時は `None`） | [例](../../examples/System.Numerics/Plane.md#try_transform_mat4x4) |
| `transform_mat4x4` | `Plane.Transform(Plane, Matrix4x4)` | `Plane` | 逆転置行列で平面を変換する（特異行列時は `NaN` 平面） | [例](../../examples/System.Numerics/Plane.md#transform_mat4x4) |
| `transform_quat` | `Plane.Transform(Plane, Quaternion)` | `Plane` | 四元数で法線ベクトルを回転する（`d` は保持、`const fn`） | [例](../../examples/System.Numerics/Plane.md#transform_quat) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.Numerics/Plane.md#new)

```rust
pub const fn new(normal: Vector3, d: f32) -> Self
```

法線ベクトル [`Vector3`](./Vector3.md) と定数項 `d` を指定して `Plane` を生成します。`const fn` のため、コンパイル時定数式で利用できます。

* **引数：**
  * `normal: Vector3` — 平面の法線ベクトル
  * `d: f32` — 平面方程式 `normal · p + d = 0` の定数項
* **戻り値：** `Plane { normal, d }`
* **エラー・境界挙動：** `normal` の正規化は行いません。単位法線が必要な場合は [`normalize`](#normalize) を呼び出してください。パニックしません。

### from_xyzd

[コード例を見る](../../examples/System.Numerics/Plane.md#from_xyzd)

```rust
pub const fn from_xyzd(x: f32, y: f32, z: f32, d: f32) -> Self
```

法線ベクトルの各成分 `x`, `y`, `z` と定数項 `d` を個別に指定して `Plane` を生成します。`const fn` です。

* **引数：**
  * `x: f32` — 法線の X 成分
  * `y: f32` — 法線の Y 成分
  * `z: f32` — 法線の Z 成分
  * `d: f32` — 定数項
* **戻り値：** `Plane { normal: Vector3::new(x, y, z), d }`
* **エラー・境界挙動：** 正規化や値検証は行いません。パニックしません。

### from_vec4

[コード例を見る](../../examples/System.Numerics/Plane.md#from_vec4)

```rust
pub const fn from_vec4(value: Vector4) -> Self
```

[`Vector4`](./Vector4.md) の `(x, y, z)` を法線、`w` を定数項 `d` として `Plane` を生成します。`const fn` です。

* **引数：**
  * `value: Vector4` — `(normal.x, normal.y, normal.z, d)` を格納した 4 次元ベクトル
* **戻り値：** `Plane { normal: Vector3::new(value.x, value.y, value.z), d: value.w }`
* **エラー・境界挙動：** 正規化や値検証は行いません。パニックしません。

### create_from_vertices

[コード例を見る](../../examples/System.Numerics/Plane.md#create_from_vertices)

```rust
pub const fn create_from_vertices(point1: Vector3, point2: Vector3, point3: Vector3) -> Self
```

平面上の 3 頂点から反時計回りの外積 `(point2 - point1) × (point3 - point1)` に基づく正規化済み平面を生成します（.NET `CreateFromVertices` 準拠）。`const fn` です。

* **引数：**
  * `point1: Vector3` — 1 番目の頂点
  * `point2: Vector3` — 2 番目の頂点
  * `point3: Vector3` — 3 番目の頂点
* **戻り値：** 正規化された法線 `normal` と `d = -(normal.x * point1.x + normal.y * point1.y + normal.z * point1.z)` を持つ `Plane`
* **エラー・境界挙動：** 内部で [`MathF::sqrt`](../System/MathF.md) を使用します。3 頂点が同一直線上にある場合や重複する場合は外積がゼロベクトルになり、`1.0 / 0.0` との乗算で `normal` および `d` が `NaN` になります。パニックしません。

### normalize

[コード例を見る](../../examples/System.Numerics/Plane.md#normalize)

```rust
pub const fn normalize(self) -> Self
```

法線ベクトルの長さが `1.0` になるよう、`normal` と `d` の双方を同じ係数でスケーリングします。`const fn` です。

* **引数：**
  * `self` — 正規化対象の平面
* **戻り値：** 単位法線を持つ `Plane`（既にほぼ正規化済みの場合は `self` のまま）
* **エラー・境界挙動：** `f = self.normal.length_squared()` を計算し、`|f - 1.0| < 1.192_092_9e-7`（`f32::EPSILON` 相当）であれば丸め誤差を避けるため `self` をそのまま返します。それ以外は `inv = 1.0 / MathF::sqrt(f)` を `normal` の各成分と `d` に乗算します。ゼロ法線（`f == 0.0`）では `inv = +INFINITY` となり `normal` が `NaN`、`d` が `NaN` または `±INFINITY` になります。パニックしません。

### dot

[コード例を見る](../../examples/System.Numerics/Plane.md#dot)

```rust
pub const fn dot(self, value: Vector4) -> f32
```

平面係数 `(normal.x, normal.y, normal.z, d)` と同次ベクトル [`Vector4`](./Vector4.md) との 4 次元内積 `normal.x * value.x + normal.y * value.y + normal.z * value.z + d * value.w` を返します。`const fn` です。

* **引数：**
  * `self` — 対象の平面
  * `value: Vector4` — 内積を取る同次ベクトル
* **戻り値：** 4 次元内積値
* **エラー・境界挙動：** オーバーフロー時は `INFINITY` / `-INFINITY`、`NaN` 入力時は `NaN` を返します。パニックしません。

### dot_coordinate

[コード例を見る](../../examples/System.Numerics/Plane.md#dot_coordinate)

```rust
pub const fn dot_coordinate(self, value: Vector3) -> f32
```

3 次元点座標 `value` を同次座標 `(x, y, z, 1.0)` と見なして `normal · value + d` を計算します。正規化済み平面では点から平面への符号付き距離になります。`const fn` です。

* **引数：**
  * `self` — 対象の平面
  * `value: Vector3` — 評価する 3 次元点座標
* **戻り値：** `0.0` なら平面上、正なら法線側（表側）、負なら法線と逆側（裏側）を示すスカラー値
* **エラー・境界挙動：** `self.normal` が非正規化の場合は法線長でスケールされた値になります。パニックしません。

### dot_normal

[コード例を見る](../../examples/System.Numerics/Plane.md#dot_normal)

```rust
pub const fn dot_normal(self, value: Vector3) -> f32
```

3 次元方向ベクトル `value` を同次ベクトル `(x, y, z, 0.0)` と見なして法線との内積 `normal · value` を計算します。定数項 `d` は関与しません。`const fn` です。

* **引数：**
  * `self` — 対象の平面
  * `value: Vector3` — 評価する方向ベクトル
* **戻り値：** 法線と方向ベクトルの内積
* **エラー・境界挙動：** `0.0` なら方向ベクトルが平面に平行です。パニックしません。

### try_transform_mat4x4

[コード例を見る](../../examples/System.Numerics/Plane.md#try_transform_mat4x4)

```rust
pub fn try_transform_mat4x4(self, matrix: Matrix4x4) -> Option<Self>
```

変換行列 `matrix` の逆転置行列を用いて平面を変換します（`dotrs` 独自拡張の安全版）。非等方スケーリングや平行移動を含む変換後も、変換前の平面上の点 `p` を `matrix` で変換した点 `p'` が変換後平面上に乗る性質（`p' · normal' + d' == 0`）を保ちます。

* **引数：**
  * `self` — 変換対象の平面
  * `matrix: Matrix4x4` — 点の変換行列（逆行列を事前計算せず、元の変換行列をそのまま渡します）
* **戻り値：** 逆行列が存在する場合は `Some(変換後の Plane)`、特異行列・非有限時は `None`
* **エラー・境界挙動：** 内部で `matrix.invert()?` を呼び出します。行列式が `0.0`、非有限、または `|det| < 1e-30` の場合にパニックせず `None` を返します。また、結果の法線ベクトルは必ずしも単位長に再正規化されないため、必要に応じて [`normalize`](#normalize) を呼び出してください。

### transform_mat4x4

[コード例を見る](../../examples/System.Numerics/Plane.md#transform_mat4x4)

```rust
pub fn transform_mat4x4(self, matrix: Matrix4x4) -> Self
```

変換行列 `matrix` の逆転置行列を用いて平面を変換します。

* **引数：**
  * `self` — 変換対象の平面
  * `matrix: Matrix4x4` — 点の変換行列（元の変換行列をそのまま渡します）
* **戻り値：** 変換後の `Plane`。`matrix` が特異行列等で逆行列を持たない場合は全成分が `NaN` の平面（`Plane::from_xyzd(f32::NAN, f32::NAN, f32::NAN, f32::NAN)`）
* **エラー・境界挙動：** 内部で [`try_transform_mat4x4`](#try_transform_mat4x4) を呼び出し、`None` の場合はゼロ平面ではなく `NaN` 平面を返します。非等方スケーリングを含む行列の適用後は法線長が変化する場合があるため、符号付き距離が必要なときは [`normalize`](#normalize) を適用してください。パニックしません。

### transform_quat

[コード例を見る](../../examples/System.Numerics/Plane.md#transform_quat)

```rust
pub const fn transform_quat(self, rotation: Quaternion) -> Self
```

四元数 [`Quaternion`](./Quaternion.md) によって平面の法線ベクトルのみを回転します（原点中心の回転のため `d` は保持されます）。`const fn` です。

* **引数：**
  * `self` — 変換対象の平面
  * `rotation: Quaternion` — 適用する回転四元数（単位四元数を前提）
* **戻り値：** `Plane { normal: self.normal.transform_quat(rotation), d: self.d }`
* **エラー・境界挙動：** `rotation` が単位四元数でない場合、法線の長さが変化します。`d` は変更されません。パニックしません。

---

## 関連 API

* [`Vector3`](./Vector3.md) — 法線ベクトル・頂点座標の表現、`transform_quat` の提供
* [`Vector4`](./Vector4.md) — `from_vec4` および `dot` での同次表現
* [`Quaternion`](./Quaternion.md) — `transform_quat` による平面回転
* [`Matrix4x4`](./Matrix4x4.md) — `invert` / `create_reflection` / `create_shadow` と連携
* [`MathF`](../System/MathF.md) — `create_from_vertices` および `normalize` の `sqrt`・`abs` に使用
