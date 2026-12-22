[仕様トップ](../index.md) > [System.Numerics](./index.md) > Matrix4x4 ｜ [このクラスのコード例一覧へ](../../examples/System.Numerics/Matrix4x4.md)

# Matrix4x4

`#![no_std]` 環境向けに純粋 Safe Rust（`#![forbid(unsafe_code)]`）で実装された、3D 変換・ビュー・透視投影・正射影・ビルボード・影・鏡像変換を扱う 4×4 単精度浮動小数点行列（行ベクトル規約）です。

* **名前空間：** `dotrs::System::Numerics::Matrix4x4`（`dotrs::prelude` には含まれないため `use dotrs::System::Numerics::Matrix4x4;` で明示的にインポートします）
* **対応する .NET 11 型：** `System.Numerics.Matrix4x4`
* **必要な Cargo Feature：** `numerics`

> [!NOTE]
> **.NET 11 からの仕様変更・相違点・安全性設計**
> * **行ベクトル規約・メモリ配置：** .NET の `System.Numerics.Matrix4x4` と同一の行優先フィールド配置（`#[repr(C)]`）および行ベクトル規約（`v' = v * M`）を採用します。平行移動成分は第 4 行（`m41`, `m42`, `m43`）に格納され、行列積 `a * b` は「先に `a` を適用し、次に `b` を適用する」合成変換を表します。
> * **Pure Safe Rust・非依存・決定論演算：** 外部クレートや OS 付属の `libm` をリンクせず、三角関数や平方根は純粋 Safe Rust 実装の [`MathF`](../System/MathF.md) を経由します。SIMD intrinsic を使わないスカラー実装のため、Windows（MSVC）・Linux（glibc）・Linux（musl）間で一貫した挙動を保ちます。
> * **例外の代わりに `Option` / `Result` を返す Panic-Free 設計：**
>   * `get(row, col)` は範囲外アクセス時に例外を投げず `None` を返します（0 始まり、`0..=3`）。
>   * `invert(&self)` は `det == 0.0`、`!det.is_finite()`、または `MathF::abs(det) < 1e-30` の特異・退化行列に対して `None` を返します（.NET の `out` パラメータ＋`NaN` 出力と異なります）。
>   * `decompose(&self)` は非有限成分または許容誤差（`0.0001`）を超えるせん断・退化行列に対して `None` を返します。
>   * 透視投影・正射影の生成メソッド全 10 件は、不正な範囲・ゼロ幅・ゼロ高さ等の幾何エラーを例外ではなく `Result<Self, MathError>`（[`MathErrorKind::InvalidRange`](../System/types/MathError.md)）で返します。
> * **オーバーロードの別名化：** Rust では引数違いの同名関数を定義できないため、`.NET` の多重定義は次のように別名関数として提供します。
>   * `CreateTranslation` → `create_translation` / `create_translation_xyz`
>   * `CreateScale` → `create_scale` / `create_scale_uniform` / `create_scale_vec` / `create_scale_center`
>   * `CreateRotationX` / `Y` / `Z` → `create_rotation_{x,y,z}` / `create_rotation_{x,y,z}_center`
>   * 暗黙変換コンストラクタ `Matrix4x4(Matrix3x2)` → `from_mat3x2`
>   * `IsIdentity` / `Translation` プロパティ → `is_identity` / `translation` / `set_translation`
> * **`.NET 11` との細部相違点：**
>   * `create_billboard` の `camera_forward_vector` と `create_constrained_billboard` の `camera_forward_vector` / `object_forward_vector` は `Option<Vector3>` ではなく必須の `Vector3` です。
>   * `lerp(self, other, amount)` は `let inv = 1.0 - amount; self.mij * inv + other.mij * amount` の形式で評価します（`.NET` の `m1 + (m2 - m1) * amount` とは極端な値差で丸め結果が異なる場合があります）。
>   * `create_scale_center` は 3 軸個別スケール＋中心点のみを提供します（等方スケール＋中心点、`Vector3`＋中心点の別関数は未提供です）。
>   * `Mul<f32>` は右側スカラー倍（`matrix * scalar`）のみ実装しています（`scalar * matrix` は未実装です）。また `.NET` の `Add` / `Subtract` / `Multiply` / `Negate` 静的メソッドは Rust の演算子トレイト（`+`, `-`, `*`, `-`）で代替し、除算トレイト（`Div` / `DivAssign`）は未実装です。
>   * `create_look_to*` / `create_look_at*` / `create_world` / `create_billboard` / `create_constrained_billboard` は内部で `normalize()` を呼ぶため、ゼロ方向や平行ベクトルを渡すと `NaN` 成分が生成されることがあります（パニックは発生しません）。
>   * `create_from_axis_angle` と `create_from_quaternion` は引数ベクトル・四元数を内部で正規化しないため、呼び出し側で単位長にしてください。
>   * `create_perspective_off_center`（右手系）と `create_perspective_off_center_left_handed`（左手系）では `m31` / `m32` の分母符号が逆になります（各メソッド詳細を参照）。

---

## 定義

```rust
#[repr(C)]
#[derive(Clone, Copy, Debug, Default, PartialEq)]
pub struct Matrix4x4 {
    pub m11: f32,
    pub m12: f32,
    pub m13: f32,
    pub m14: f32,
    pub m21: f32,
    pub m22: f32,
    pub m23: f32,
    pub m24: f32,
    pub m31: f32,
    pub m32: f32,
    pub m33: f32,
    pub m34: f32,
    pub m41: f32,
    pub m42: f32,
    pub m43: f32,
    pub m44: f32,
}
```

## フィールド一覧（16 件）

すべてのフィールドは `pub f32` です。`mRC` は 1 始まりの行 `R`・列 `C` を表します。

| フィールド | 型 | 対応する .NET 11 フィールド | 説明 |
| :--- | :--- | :--- | :--- |
| `m11` | `f32` | `M11` | 第 1 行・第 1 列の要素（X 軸基底の X 成分） |
| `m12` | `f32` | `M12` | 第 1 行・第 2 列の要素（X 軸基底の Y 成分） |
| `m13` | `f32` | `M13` | 第 1 行・第 3 列の要素（X 軸基底の Z 成分） |
| `m14` | `f32` | `M14` | 第 1 行・第 4 列の要素（射影成分） |
| `m21` | `f32` | `M21` | 第 2 行・第 1 列の要素（Y 軸基底の X 成分） |
| `m22` | `f32` | `M22` | 第 2 行・第 2 列の要素（Y 軸基底の Y 成分） |
| `m23` | `f32` | `M23` | 第 2 行・第 3 列の要素（Y 軸基底の Z 成分） |
| `m24` | `f32` | `M24` | 第 2 行・第 4 列の要素（射影成分） |
| `m31` | `f32` | `M31` | 第 3 行・第 1 列の要素（Z 軸基底の X 成分） |
| `m32` | `f32` | `M32` | 第 3 行・第 2 列の要素（Z 軸基底の Y 成分） |
| `m33` | `f32` | `M33` | 第 3 行・第 3 列の要素（Z 軸基底の Z 成分） |
| `m34` | `f32` | `M34` | 第 3 行・第 4 列の要素（射影成分；透視投影で RH `-1.0` / LH `1.0`） |
| `m41` | `f32` | `M41` | 第 4 行・第 1 列の要素（平行移動 X 成分） |
| `m42` | `f32` | `M42` | 第 4 行・第 2 列の要素（平行移動 Y 成分） |
| `m43` | `f32` | `M43` | 第 4 行・第 3 列の要素（平行移動 Z 成分） |
| `m44` | `f32` | `M44` | 第 4 行・第 4 列の要素（同次座標 W 成分、通常のアフィン変換では `1.0`） |

## 定数一覧（1 件）

| 定数 | 型 | 対応する .NET 11 定数/プロパティ | 値 / 説明 |
| :--- | :--- | :--- | :--- |
| `Matrix4x4::IDENTITY` | `Matrix4x4` | `Matrix4x4.Identity` | 単位行列（`m11 = m22 = m33 = m44 = 1.0`、その他全要素 `0.0`） |

## トレイト実装

### 自動導出トレイト（5 件）

| トレイト | 備考 |
| :--- | :--- |
| `Clone` | 全 16 要素をビット単位で複製します |
| `Copy` | 値セマンティクス（64 バイト、Copy 型） |
| `Debug` | 全フィールドを出力する標準デバッグ書式 |
| `Default` | 全 16 要素が `0.0` のゼロ行列（単位行列 `IDENTITY` ではない点に注意） |
| `PartialEq` | 全 16 要素の IEEE 754 `f32` 等値比較（`NaN` を含む場合は `false`、`-0.0 == 0.0` は `true`） |

`Eq`、`Hash`、`Display` は実装していません。

### 算術演算子トレイト（9 件）

演算子・定数の使用例は [コード例（演算子・定数）](../../examples/System.Numerics/Matrix4x4.md#operators_and_constants) を参照してください。

| トレイト | 出力型 / 演算 | 対応する .NET 11 演算子 | 説明 |
| :--- | :--- | :--- | :--- |
| `Add<Matrix4x4>` | `Matrix4x4`（`a + b`） | `operator +` / `Matrix4x4.Add` | 16 要素ごとの加算 |
| `AddAssign<Matrix4x4>` | `()`（`a += b`） | `operator +` の複合代入 | 自身に要素ごとの加算を代入 |
| `Sub<Matrix4x4>` | `Matrix4x4`（`a - b`） | `operator -` / `Matrix4x4.Subtract` | 16 要素ごとの減算 |
| `SubAssign<Matrix4x4>` | `()`（`a -= b`） | `operator -` の複合代入 | 自身に要素ごとの減算を代入 |
| `Mul<Matrix4x4>` | `Matrix4x4`（`a * b`） | `operator *` / `Matrix4x4.Multiply(Matrix4x4, Matrix4x4)` | 行ベクトル規約の 4×4 行列積 |
| `Mul<f32>` | `Matrix4x4`（`m * s`） | `operator *(Matrix4x4, float)` / `Matrix4x4.Multiply(Matrix4x4, float)` | 16 要素ごとのスカラー乗算（右側スカラーのみ） |
| `MulAssign<Matrix4x4>` | `()`（`a *= b`） | `operator *` の複合代入 | 自身に `a * b` を代入 |
| `MulAssign<f32>` | `()`（`m *= s`） | `operator *` の複合代入 | 自身に `m * s` を代入 |
| `Neg` | `Matrix4x4`（`-m`） | `operator -` / `Matrix4x4.Negate` | 16 要素すべての符号反転 |

---

## メソッド一覧（全 48 件）

### 生成・変換・要素アクセス・基本演算（14 件）

| メソッド | `const` | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `new` | 可 | `Matrix4x4(16 個の float)` | `Self` | 16 要素を直接指定して行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#new) |
| `from_mat3x2` | 可 | `Matrix4x4(Matrix3x2)` | `Self` | 2D アフィン行列 `Matrix3x2` から 4×4 行列を構築 | [例](../../examples/System.Numerics/Matrix4x4.md#from_mat3x2) |
| `get` | 可 | `this[int, int]` 相当 | `Option<f32>` | 0 始まりの `(row, col)` で要素を安全に取得 | [例](../../examples/System.Numerics/Matrix4x4.md#get) |
| `to_array` | 可 | 独自拡張 | `[f32; 16]` | 行優先の固定長配列 `[f32; 16]` へ変換 | [例](../../examples/System.Numerics/Matrix4x4.md#to_array) |
| `from_array` | 可 | 独自拡張 | `Self` | 行優先の固定長配列 `[f32; 16]` から行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#from_array) |
| `is_identity` | 不可 | `IsIdentity` | `bool` | 単位行列と厳密に等しいか判定 | [例](../../examples/System.Numerics/Matrix4x4.md#is_identity) |
| `translation` | 可 | `Translation` (get) | `Vector3` | 平行移動成分 `(m41, m42, m43)` を取得 | [例](../../examples/System.Numerics/Matrix4x4.md#translation) |
| `set_translation` | 不可 | `Translation` (set) | `()` | 平行移動成分 `(m41, m42, m43)` を上書き | [例](../../examples/System.Numerics/Matrix4x4.md#set_translation) |
| `transpose` | 可 | `Matrix4x4.Transpose` | `Self` | 行と列を入れ替えた転置行列を返す | [例](../../examples/System.Numerics/Matrix4x4.md#transpose) |
| `get_determinant` | 可 | `GetDeterminant` | `f32` | 4×4 行列式を余因子展開で算出 | [例](../../examples/System.Numerics/Matrix4x4.md#get_determinant) |
| `invert` | 不可 | `Matrix4x4.Invert` | `Option<Self>` | 逆行列を算出（特異・非有限・極小行列式は `None`） | [例](../../examples/System.Numerics/Matrix4x4.md#invert) |
| `decompose` | 不可 | `Matrix4x4.Decompose` | `Option<(Vector3, Quaternion, Vector3)>` | アフィン行列を `(scale, rotation, translation)` へ分解 | [例](../../examples/System.Numerics/Matrix4x4.md#decompose) |
| `transform` | 可 | `Matrix4x4.Transform(Matrix4x4, Quaternion)` | `Self` | 行列の左 3 列に四元数回転を適用 | [例](../../examples/System.Numerics/Matrix4x4.md#transform) |
| `lerp` | 可 | `Matrix4x4.Lerp` | `Self` | 2 つの行列を要素ごとに線形補間 | [例](../../examples/System.Numerics/Matrix4x4.md#lerp) |

### 平行移動・拡大縮小・回転生成（15 件）

| メソッド | `const` | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `create_translation` | 可 | `CreateTranslation(Vector3)` | `Self` | `Vector3` から平行移動行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_translation) |
| `create_translation_xyz` | 可 | `CreateTranslation(float, float, float)` | `Self` | `(x, y, z)` から平行移動行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_translation_xyz) |
| `create_scale` | 可 | `CreateScale(float, float, float)` | `Self` | 3 軸個別の拡大縮小行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_scale) |
| `create_scale_uniform` | 可 | `CreateScale(float)` | `Self` | 3 軸共通の等方拡大縮小行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_scale_uniform) |
| `create_scale_vec` | 可 | `CreateScale(Vector3)` | `Self` | `Vector3` から拡大縮小行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_scale_vec) |
| `create_scale_center` | 可 | `CreateScale(float, float, float, Vector3)` | `Self` | 指定中心点を基準とした拡大縮小行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_scale_center) |
| `create_rotation_x` | 不可 | `CreateRotationX(float)` | `Self` | 原点周りの X 軸回転行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_rotation_x) |
| `create_rotation_x_center` | 不可 | `CreateRotationX(float, Vector3)` | `Self` | 指定中心点周りの X 軸回転行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_rotation_x_center) |
| `create_rotation_y` | 不可 | `CreateRotationY(float)` | `Self` | 原点周りの Y 軸回転行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_rotation_y) |
| `create_rotation_y_center` | 不可 | `CreateRotationY(float, Vector3)` | `Self` | 指定中心点周りの Y 軸回転行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_rotation_y_center) |
| `create_rotation_z` | 不可 | `CreateRotationZ(float)` | `Self` | 原点周りの Z 軸回転行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_rotation_z) |
| `create_rotation_z_center` | 不可 | `CreateRotationZ(float, Vector3)` | `Self` | 指定中心点周りの Z 軸回転行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_rotation_z_center) |
| `create_from_axis_angle` | 不可 | `CreateFromAxisAngle(Vector3, float)` | `Self` | 単位回転軸と回転角（ラジアン）から回転行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_from_axis_angle) |
| `create_from_quaternion` | 不可 | `CreateFromQuaternion(Quaternion)` | `Self` | 四元数から回転行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_from_quaternion) |
| `create_from_yaw_pitch_roll` | 不可 | `CreateFromYawPitchRoll(float, float, float)` | `Self` | ヨー・ピッチ・ロール角から回転行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_from_yaw_pitch_roll) |

### ワールド・ビルボード・ビュー行列（7 件）

| メソッド | `const` | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `create_world` | 不可 | `CreateWorld` | `Self` | 位置・前方・上方ベクトルからワールド行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_world) |
| `create_billboard` | 不可 | `CreateBillboard` | `Self` | カメラの方向を向く球面ビルボード行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_billboard) |
| `create_constrained_billboard` | 不可 | `CreateConstrainedBillboard` | `Self` | 指定回転軸周りに制約したビルボード行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_constrained_billboard) |
| `create_look_to` | 不可 | `CreateLookTo` | `Self` | 右手系・視線方向指定のビュー行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_look_to) |
| `create_look_to_left_handed` | 不可 | `CreateLookToLeftHanded` | `Self` | 左手系・視線方向指定のビュー行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_look_to_left_handed) |
| `create_look_at` | 不可 | `CreateLookAt` | `Self` | 右手系・注視点指定のビュー行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_look_at) |
| `create_look_at_left_handed` | 不可 | `CreateLookAtLeftHanded` | `Self` | 左手系・注視点指定のビュー行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_look_at_left_handed) |

### 透視投影・正射影行列（10 件）

| メソッド | `const` | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `create_perspective_field_of_view` | 不可 | `CreatePerspectiveFieldOfView` | `Result<Self, MathError>` | 右手系・視野角指定の透視投影行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_perspective_field_of_view) |
| `create_perspective_field_of_view_left_handed` | 不可 | `CreatePerspectiveFieldOfViewLeftHanded` | `Result<Self, MathError>` | 左手系・視野角指定の透視投影行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_perspective_field_of_view_left_handed) |
| `create_perspective` | 不可 | `CreatePerspective` | `Result<Self, MathError>` | 右手系・幅と高さ指定の透視投影行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_perspective) |
| `create_perspective_left_handed` | 不可 | `CreatePerspectiveLeftHanded` | `Result<Self, MathError>` | 左手系・幅と高さ指定の透視投影行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_perspective_left_handed) |
| `create_perspective_off_center` | 不可 | `CreatePerspectiveOffCenter` | `Result<Self, MathError>` | 右手系・非対称視錐台の透視投影行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_perspective_off_center) |
| `create_perspective_off_center_left_handed` | 不可 | `CreatePerspectiveOffCenterLeftHanded` | `Result<Self, MathError>` | 左手系・非対称視錐台の透視投影行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_perspective_off_center_left_handed) |
| `create_orthographic` | 不可 | `CreateOrthographic` | `Result<Self, MathError>` | 右手系・幅と高さ指定の正射影行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_orthographic) |
| `create_orthographic_left_handed` | 不可 | `CreateOrthographicLeftHanded` | `Result<Self, MathError>` | 左手系・幅と高さ指定の正射影行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_orthographic_left_handed) |
| `create_orthographic_off_center` | 不可 | `CreateOrthographicOffCenter` | `Result<Self, MathError>` | 右手系・非対称ビューボリュームの正射影行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_orthographic_off_center) |
| `create_orthographic_off_center_left_handed` | 不可 | `CreateOrthographicOffCenterLeftHanded` | `Result<Self, MathError>` | 左手系・非対称ビューボリュームの正射影行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_orthographic_off_center_left_handed) |

### 影・反射行列（2 件）

| メソッド | `const` | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `create_shadow` | 不可 | `CreateShadow` | `Self` | 指定平面へ光源方向にジオメトリを平坦化する影行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_shadow) |
| `create_reflection` | 不可 | `CreateReflection` | `Self` | 指定平面に対する鏡像反射行列を生成 | [例](../../examples/System.Numerics/Matrix4x4.md#create_reflection) |

---

## メソッド詳細

### new

```rust
pub const fn new(
    m11: f32, m12: f32, m13: f32, m14: f32,
    m21: f32, m22: f32, m23: f32, m24: f32,
    m31: f32, m32: f32, m33: f32, m34: f32,
    m41: f32, m42: f32, m43: f32, m44: f32,
) -> Self
```

16 個の `f32` 要素を行優先順で指定して `Matrix4x4` を構築します。

* **引数：** `m11`〜`m44` — 各行・各列の要素（`f32`）
* **戻り値：** 指定した要素を持つ `Matrix4x4`
* **エラー・境界挙動：** 値の検証は行わず、`NaN` / `±Infinity` / `-0.0` もそのまま保持します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#new)

### from_mat3x2

```rust
pub const fn from_mat3x2(value: Matrix3x2) -> Self
```

2D アフィン変換行列 `Matrix3x2` を XY 平面上の 3D 変換を表す 4×4 行列へ拡張します。

* **引数：** `value` — 変換元の `Matrix3x2`
* **戻り値：** `(m11, m12, 0.0, 0.0; m21, m22, 0.0, 0.0; 0.0, 0.0, 1.0, 0.0; m31, m32, 0.0, 1.0)` を持つ `Matrix4x4`
* **エラー・境界挙動：** 常に成功します。Z 軸スケールは `1.0`、Z 平行移動は `0.0` になります。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#from_mat3x2)

### get

```rust
pub const fn get(self, row: usize, col: usize) -> Option<f32>
```

0 始まりの行インデックス `row` および列インデックス `col`（各 `0..=3`）で要素を取得します。

* **引数：**
  * `row` — 行インデックス（`0`〜`3`）
  * `col` — 列インデックス（`0`〜`3`）
* **戻り値：** 範囲内なら `Some(要素値)`、いずれかが `4` 以上なら `None`
* **エラー・境界挙動：** パニックを一切起こさない Panic-Free アクセサです。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#get)

### to_array

```rust
pub const fn to_array(self) -> [f32; 16]
```

行列の全 16 要素を行優先順（`[m11, m12, m13, m14, m21, m22, m23, m24, m31, m32, m33, m34, m41, m42, m43, m44]`）の固定長配列へコピーします。

* **引数：** なし（`self` を値受け取り）
* **戻り値：** 行優先順の `[f32; 16]`
* **エラー・境界挙動：** 常に成功します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#to_array)

### from_array

```rust
pub const fn from_array(values: [f32; 16]) -> Self
```

行優先順（`[m11, m12, m13, m14, m21, m22, m23, m24, m31, m32, m33, m34, m41, m42, m43, m44]`）の固定長配列から `Matrix4x4` を構築します。

* **引数：** `values` — 16 要素の `[f32; 16]`
* **戻り値：** 配列の各要素を対応フィールドに格納した `Matrix4x4`
* **エラー・境界挙動：** 常に成功します。`to_array` の完全な逆変換です。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#from_array)

### is_identity

```rust
pub fn is_identity(self) -> bool
```

行列が単位行列と等しいかどうかを厳密比較で判定します。

* **引数：** なし（`self` を値受け取り）
* **戻り値：** 対角成分 4 個がすべて `1.0` かつ非対角成分 12 個がすべて `0.0` なら `true`、それ以外は `false`
* **エラー・境界挙動：** IEEE 754 比較に従うため `-0.0` は `0.0` と等しいと判定され、`NaN` を含む場合は `false` を返します。許容誤差による近似比較は行いません。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#is_identity)

### translation

```rust
pub const fn translation(self) -> Vector3
```

行列の第 4 行から平行移動成分を取得します。

* **引数：** なし（`self` を値受け取り）
* **戻り値：** `Vector3::new(self.m41, self.m42, self.m43)`
* **エラー・境界挙動：** 常に成功します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#translation)

### set_translation

```rust
pub fn set_translation(&mut self, value: Vector3)
```

行列の平行移動成分（`m41`, `m42`, `m43`）を指定値で上書きします。

* **引数：** `value` — 新しい平行移動ベクトル（`Vector3`）
* **戻り値：** なし（`()`）
* **エラー・境界挙動：** 他の 13 要素（回転・スケール・射影・`m44`）は変更しません。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#set_translation)

### transpose

```rust
pub const fn transpose(self) -> Self
```

行と列を入れ替えた転置行列を返します。

* **引数：** なし（`self` を値受け取り）
* **戻り値：** 第 `i` 行・第 `j` 列に元の `mji` を格納した `Matrix4x4`
* **エラー・境界挙動：** 常に成功します。直交回転行列では転置が逆行列に一致します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#transpose)

### get_determinant

```rust
pub const fn get_determinant(self) -> f32
```

4×4 行列式（determinant）を 2×2 小行列式の余因子展開で算出します。

* **引数：** なし（`self` を値受け取り）
* **戻り値：** 行列式（`f32`）
* **エラー・境界挙動：** オーバーフローや非有限入力時は IEEE 754 演算に従い `±Infinity` または `NaN` を返します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#get_determinant)

### invert

```rust
pub fn invert(&self) -> Option<Self>
```

余因子行列と行列式の逆数を用いて逆行列を算出します。

* **引数：** なし（`&self` 参照）
* **戻り値：** 可逆であれば `Some(逆行列)`、特異または数値的に退化していれば `None`
* **エラー・境界挙動：** `det == 0.0`、`!det.is_finite()`、または `MathF::abs(det) < 1e-30` の場合に `None` を返します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#invert)

### decompose

```rust
pub fn decompose(&self) -> Option<(Vector3, Quaternion, Vector3)>
```

3D アフィン変換行列を `(scale, rotation, translation)` の 3 要素タプルへ分解します（`.NET` の `Matrix4x4.Decompose` 準拠、`DECOMPOSE_EPSILON = 0.0001`）。

* **引数：** なし（`&self` 参照）
* **戻り値：** 分解成功時は `Some((scale, rotation, translation))`、失敗時は `None`
* **エラー・境界挙動：**
  * 上位 3×3 行のユークリッドノルム（スケール成分）および平行移動成分のいずれかが非有限値（`NaN` / `±Infinity`）の場合は `None` を返します。
  * スケールが `0.0001` 未満の軸は、標準基底（`UNIT_X` / `UNIT_Y` / `UNIT_Z`）または他軸との外積で直交基底を補完して正規化を試みます。全スケールが `0.0` の場合も補完成功により `Some((Vector3::ZERO, Quaternion::new(1.0, 0.0, 0.0, 0.0), translation))` を返します。
  * 正規化後の基底ベクトルが構成する行列式が負の場合、最大スケール軸のスケールと基底ベクトルを反転して右手系回転に揃えます。
  * `(det - 1.0)^2 > 0.0001` または `!det.is_finite()` の場合（強いせん断・非直交行列など）は `None` を返します。
  * 第 4 列（`m14`, `m24`, `m34`, `m44`）は分解に使用しません。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#decompose)

### transform

```rust
pub const fn transform(value: Self, rotation: Quaternion) -> Self
```

指定された行列の左 3 列（X・Y・Z 成分）に、四元数が表す回転を右から適用して新しい行列を返します（`m14`, `m24`, `m34`, `m44` は変更しません）。

* **引数：**
  * `value` — 変換元の `Matrix4x4`
  * `rotation` — 適用する回転（単位 `Quaternion` を想定）
* **戻り値：** 回転を適用した `Matrix4x4`
* **エラー・境界挙動：** `rotation` を内部で正規化しないため、呼び出し側で単位四元数を渡してください。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#transform)

### lerp

```rust
pub const fn lerp(self, other: Self, amount: f32) -> Self
```

2 つの行列の全 16 要素を `amount` で線形補間します（`inv = 1.0 - amount` として各要素を `self.mij * inv + other.mij * amount` で計算）。

* **引数：**
  * `other` — 補間先（`amount = 1.0` 側）の `Matrix4x4`
  * `amount` — 補間係数（通常 `0.0..=1.0`。外挿値もクランプせず評価）
* **戻り値：** 補間された `Matrix4x4`
* **エラー・境界挙動：** 回転行列の補間では直交性が失われます（滑らかな姿勢補間には四元数 `slerp` を使用してください）。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#lerp)

### create_translation

```rust
pub const fn create_translation(position: Vector3) -> Self
```

`Vector3` で指定された量だけ平行移動する行列を生成します（`create_translation_xyz(position.x, position.y, position.z)` へ委譲）。

* **引数：** `position` — 平行移動量（`Vector3`）
* **戻り値：** 第 4 行に `(position.x, position.y, position.z, 1.0)` を持つ平行移動行列
* **エラー・境界挙動：** 常に成功します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_translation)

### create_translation_xyz

```rust
pub const fn create_translation_xyz(x: f32, y: f32, z: f32) -> Self
```

各軸の移動量を個別指定して平行移動行列を生成します。

* **引数：** `x`, `y`, `z` — X・Y・Z 方向の移動量（`f32`）
* **戻り値：** `m41 = x`, `m42 = y`, `m43 = z`、他は単位行列と同じ `Matrix4x4`
* **エラー・境界挙動：** 常に成功します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_translation_xyz)

### create_scale

```rust
pub const fn create_scale(x: f32, y: f32, z: f32) -> Self
```

X・Y・Z 各軸の倍率を個別に指定して拡大縮小行列を生成します。

* **引数：** `x`, `y`, `z` — X・Y・Z 軸の拡大率（`f32`）
* **戻り値：** 対角成分 `(x, y, z, 1.0)` を持つ `Matrix4x4`
* **エラー・境界挙動：** 負の値（反転）や `0.0`（特異・射影退化）も受け入れます。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_scale)

### create_scale_uniform

```rust
pub const fn create_scale_uniform(scale: f32) -> Self
```

3 軸すべてに同じ倍率を適用する等方拡大縮小行列を生成します（`create_scale(scale, scale, scale)` へ委譲）。

* **引数：** `scale` — 全軸共通の拡大率（`f32`）
* **戻り値：** 対角成分 `(scale, scale, scale, 1.0)` を持つ `Matrix4x4`
* **エラー・境界挙動：** 負の値や `0.0` もそのまま格納します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_scale_uniform)

### create_scale_vec

```rust
pub const fn create_scale_vec(scales: Vector3) -> Self
```

`Vector3` で指定した 3 軸倍率から拡大縮小行列を生成します（`create_scale(scales.x, scales.y, scales.z)` へ委譲）。

* **引数：** `scales` — X・Y・Z 軸の拡大率（`Vector3`）
* **戻り値：** 対角成分 `(scales.x, scales.y, scales.z, 1.0)` を持つ `Matrix4x4`
* **エラー・境界挙動：** 負の値や `0.0` もそのまま格納します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_scale_vec)

### create_scale_center

```rust
pub const fn create_scale_center(x: f32, y: f32, z: f32, center: Vector3) -> Self
```

指定した中心点 `center` を不動点とする拡大縮小行列を生成します（平行移動成分は `center * (1.0 - scale)`）。

* **引数：**
  * `x`, `y`, `z` — 各軸の拡大率（`f32`）
  * `center` — 拡大縮小の中心点（`Vector3`）
* **戻り値：** 中心点基準の拡大縮小 `Matrix4x4`
* **エラー・境界挙動：** 常に成功します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_scale_center)

### create_rotation_x

```rust
pub fn create_rotation_x(radians: f32) -> Self
```

原点を中心に X 軸周りで `radians` ラジアン回転する行列を生成します（`create_rotation_x_center(radians, Vector3::ZERO)` へ委譲）。

* **引数：** `radians` — 回転角（ラジアン、`f32`）
* **戻り値：** X 軸回転 `Matrix4x4`
* **エラー・境界挙動：** 非有限値時は [`MathF::sin_cos`](../System/MathF.md) の仕様に従って `NaN` を格納します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_rotation_x)

### create_rotation_x_center

```rust
pub fn create_rotation_x_center(radians: f32, center: Vector3) -> Self
```

指定した中心点 `center` を通り X 軸に平行な直線を軸として、`radians` ラジアン回転する行列を生成します。

* **引数：**
  * `radians` — 回転角（ラジアン、`f32`）
  * `center` — 回転中心点（`Vector3`）
* **戻り値：** 中心点基準の X 軸回転 `Matrix4x4`（`m22 = c`, `m23 = s`, `m32 = -s`, `m33 = c`, `m42 = center.y * (1 - c) + center.z * s`, `m43 = center.z * (1 - c) - center.y * s`）
* **エラー・境界挙動：** 非有限値時は `NaN` を格納します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_rotation_x_center)

### create_rotation_y

```rust
pub fn create_rotation_y(radians: f32) -> Self
```

原点を中心に Y 軸周りで `radians` ラジアン回転する行列を生成します（`create_rotation_y_center(radians, Vector3::ZERO)` へ委譲）。

* **引数：** `radians` — 回転角（ラジアン、`f32`）
* **戻り値：** Y 軸回転 `Matrix4x4`
* **エラー・境界挙動：** 非有限値時は [`MathF::sin_cos`](../System/MathF.md) の仕様に従って `NaN` を格納します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_rotation_y)

### create_rotation_y_center

```rust
pub fn create_rotation_y_center(radians: f32, center: Vector3) -> Self
```

指定した中心点 `center` を通り Y 軸に平行な直線を軸として、`radians` ラジアン回転する行列を生成します。

* **引数：**
  * `radians` — 回転角（ラジアン、`f32`）
  * `center` — 回転中心点（`Vector3`）
* **戻り値：** 中心点基準の Y 軸回転 `Matrix4x4`（`m11 = c`, `m13 = -s`, `m31 = s`, `m33 = c`, `m41 = center.x * (1 - c) - center.z * s`, `m43 = center.z * (1 - c) + center.x * s`）
* **エラー・境界挙動：** 非有限値時は `NaN` を格納します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_rotation_y_center)

### create_rotation_z

```rust
pub fn create_rotation_z(radians: f32) -> Self
```

原点を中心に Z 軸周りで `radians` ラジアン回転する行列を生成します（`create_rotation_z_center(radians, Vector3::ZERO)` へ委譲）。

* **引数：** `radians` — 回転角（ラジアン、`f32`）
* **戻り値：** Z 軸回転 `Matrix4x4`
* **エラー・境界挙動：** 非有限値時は [`MathF::sin_cos`](../System/MathF.md) の仕様に従って `NaN` を格納します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_rotation_z)

### create_rotation_z_center

```rust
pub fn create_rotation_z_center(radians: f32, center: Vector3) -> Self
```

指定した中心点 `center` を通り Z 軸に平行な直線を軸として、`radians` ラジアン回転する行列を生成します。

* **引数：**
  * `radians` — 回転角（ラジアン、`f32`）
  * `center` — 回転中心点（`Vector3`）
* **戻り値：** 中心点基準の Z 軸回転 `Matrix4x4`（`m11 = c`, `m12 = s`, `m21 = -s`, `m22 = c`, `m41 = center.x * (1 - c) + center.y * s`, `m42 = center.y * (1 - c) - center.x * s`）
* **エラー・境界挙動：** 非有限値時は `NaN` を格納します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_rotation_z_center)

### create_from_axis_angle

```rust
pub fn create_from_axis_angle(axis: Vector3, angle: f32) -> Self
```

任意の単位回転軸 `axis` と回転角 `angle`（ラジアン）からロドリゲスの回転公式を用いて回転行列を生成します。

* **引数：**
  * `axis` — 回転軸（単位ベクトルを想定）
  * `angle` — 回転角（ラジアン、`f32`）
* **戻り値：** 回転 `Matrix4x4`
* **エラー・境界挙動：** `axis` を内部で正規化しないため、非単位ベクトルを渡すと直交しない行列になります。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_from_axis_angle)

### create_from_quaternion

```rust
pub fn create_from_quaternion(quaternion: Quaternion) -> Self
```

四元数 `quaternion` から行ベクトル規約の 3D 回転行列を生成します。

* **引数：** `quaternion` — 変換元の四元数（単位四元数を想定）
* **戻り値：** 回転 `Matrix4x4`
* **エラー・境界挙動：** 内部で正規化を行わないため、事前に単位長へ正規化された四元数を渡してください。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_from_quaternion)

### create_from_yaw_pitch_roll

```rust
pub fn create_from_yaw_pitch_roll(yaw: f32, pitch: f32, roll: f32) -> Self
```

ヨー（Y 軸周り）・ピッチ（X 軸周り）・ロール（Z 軸周り）角から回転行列を生成します（内部で `Quaternion::create_from_yaw_pitch_roll(yaw, pitch, roll)` と `create_from_quaternion` を呼びます）。

* **引数：**
  * `yaw` — Y 軸周りの回転角（ラジアン）
  * `pitch` — X 軸周りの回転角（ラジアン）
  * `roll` — Z 軸周りの回転角（ラジアン）
* **戻り値：** 回転 `Matrix4x4`（ロール → ピッチ → ヨーの順で回転を合成）
* **エラー・境界挙動：** 非有限値時は `NaN` 成分を含みます。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_from_yaw_pitch_roll)

### create_world

```rust
pub fn create_world(position: Vector3, forward: Vector3, up: Vector3) -> Self
```

位置・前方方向・上方ベクトルから右手系オブジェクトのワールド行列を生成します（`zaxis = (-forward).normalize()`, `xaxis = up.cross(zaxis).normalize()`, `yaxis = zaxis.cross(xaxis)`）。

* **引数：**
  * `position` — オブジェクトのワールド座標
  * `forward` — オブジェクトの前方方向ベクトル（正規化不要）
  * `up` — 上方向の参照ベクトル（`forward` と平行でないこと）
* **戻り値：** 基底ベクトルを行に配置し第 4 行に `position` を格納したワールド行列
* **エラー・境界挙動：** `forward` がゼロベクトル、または `up` と平行な場合は内部の正規化でゼロ除算となり `NaN` 成分を含みます。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_world)

### create_billboard

```rust
pub fn create_billboard(
    object_position: Vector3,
    camera_position: Vector3,
    camera_up_vector: Vector3,
    camera_forward_vector: Vector3,
) -> Self
```

オブジェクトが常にカメラの方向を向く球面ビルボード変換行列を生成します。

* **引数：**
  * `object_position` — ビルボードの中心座標
  * `camera_position` — カメラのワールド座標
  * `camera_up_vector` — カメラの上方向ベクトル
  * `camera_forward_vector` — カメラがオブジェクトに極端に接近した際のフォールバック用前方ベクトル（必須）
* **戻り値：** ビルボードのワールド変換 `Matrix4x4`
* **エラー・境界挙動：** `(object_position - camera_position).length_squared() < 1e-4` の場合は `zaxis = -camera_forward_vector` を使用します。`camera_up_vector` と `zaxis` が平行またはゼロ長の場合は `NaN` 成分を含みます。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_billboard)

### create_constrained_billboard

```rust
pub fn create_constrained_billboard(
    object_position: Vector3,
    camera_position: Vector3,
    rotate_axis: Vector3,
    camera_forward_vector: Vector3,
    object_forward_vector: Vector3,
) -> Self
```

指定した回転軸 `rotate_axis` 周りに回転を制約しながら、可能な限りカメラ方向を向く円柱型ビルボード行列を生成します。

* **引数：**
  * `object_position` — ビルボードの中心座標
  * `camera_position` — カメラのワールド座標
  * `rotate_axis` — 固定回転軸（単位ベクトルを想定、第 2 行 `yaxis` としてそのまま格納）
  * `camera_forward_vector` — カメラとオブジェクトの距離二乗が `1e-4` 未満の場合に使用するカメラ前方ベクトル
  * `object_forward_vector` — カメラ視線が回転軸とほぼ平行（内積の絶対値 `> 0.998_254_7`、約 3.4 度以内）の場合に使用する代替前方ベクトル
* **戻り値：** 制約付きビルボードのワールド変換 `Matrix4x4`
* **エラー・境界挙動：** `object_forward_vector` も `rotate_axis` とほぼ平行な場合は、`MathF::abs(rotate_axis.z) > 0.998_254_7` なら `(1, 0, 0)`、そうでなければ `(0, 0, -1)` を代替方向として採用します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_constrained_billboard)

### create_look_to

```rust
pub fn create_look_to(
    camera_position: Vector3,
    camera_direction: Vector3,
    camera_up_vector: Vector3,
) -> Self
```

右手座標系で、カメラ位置と視線方向ベクトルからビュー行列を生成します（`zaxis = (-camera_direction).normalize()`）。

* **引数：**
  * `camera_position` — カメラのワールド座標
  * `camera_direction` — カメラが向く方向ベクトル（注視点ではなく方向）
  * `camera_up_vector` — カメラの上方向参照ベクトル
* **戻り値：** ワールド座標を右手系カメラ空間（前方が `-Z`）へ変換するビュー行列
* **エラー・境界挙動：** `camera_direction` がゼロ長、または `camera_up_vector` と平行な場合は `NaN` 成分を含みます。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_look_to)

### create_look_to_left_handed

```rust
pub fn create_look_to_left_handed(
    camera_position: Vector3,
    camera_direction: Vector3,
    camera_up_vector: Vector3,
) -> Self
```

左手座標系で、カメラ位置と視線方向ベクトルからビュー行列を生成します（`zaxis = camera_direction.normalize()`）。

* **引数：**
  * `camera_position` — カメラのワールド座標
  * `camera_direction` — カメラが向く方向ベクトル
  * `camera_up_vector` — カメラの上方向参照ベクトル
* **戻り値：** ワールド座標を左手系カメラ空間（前方が `+Z`）へ変換するビュー行列
* **エラー・境界挙動：** `camera_direction` がゼロ長、または `camera_up_vector` と平行な場合は `NaN` 成分を含みます。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_look_to_left_handed)

### create_look_at

```rust
pub fn create_look_at(
    camera_position: Vector3,
    camera_target: Vector3,
    camera_up_vector: Vector3,
) -> Self
```

右手座標系で、カメラ位置と注視点座標からビュー行列を生成します（`create_look_to(camera_position, camera_target - camera_position, camera_up_vector)` へ委譲）。

* **引数：**
  * `camera_position` — カメラのワールド座標
  * `camera_target` — カメラが注視するターゲットのワールド座標
  * `camera_up_vector` — カメラの上方向参照ベクトル
* **戻り値：** ワールド座標を右手系カメラ空間へ変換するビュー行列
* **エラー・境界挙動：** `camera_position == camera_target` または視線と `camera_up_vector` が平行な場合は `NaN` 成分を含みます。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_look_at)

### create_look_at_left_handed

```rust
pub fn create_look_at_left_handed(
    camera_position: Vector3,
    camera_target: Vector3,
    camera_up_vector: Vector3,
) -> Self
```

左手座標系で、カメラ位置と注視点座標からビュー行列を生成します（`create_look_to_left_handed(camera_position, camera_target - camera_position, camera_up_vector)` へ委譲）。

* **引数：**
  * `camera_position` — カメラのワールド座標
  * `camera_target` — カメラが注視するターゲットのワールド座標
  * `camera_up_vector` — カメラの上方向参照ベクトル
* **戻り値：** ワールド座標を左手系カメラ空間へ変換するビュー行列
* **エラー・境界挙動：** `camera_position == camera_target` または視線と `camera_up_vector` が平行な場合は `NaN` 成分を含みます。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_look_at_left_handed)

### create_perspective_field_of_view

```rust
pub fn create_perspective_field_of_view(
    fov: f32,
    aspect_ratio: f32,
    near_plane: f32,
    far_plane: f32,
) -> Result<Self, MathError>
```

右手座標系の視野角（垂直 FOV）指定透視投影行列を生成します（`m34 = -1.0`、深度範囲 `[0, 1]`）。

* **引数：**
  * `fov` — 垂直視野角（ラジアン、`0.0 < fov < MathF::PI` かつ有限）
  * `aspect_ratio` — アスペクト比（幅 / 高さ、`> 0.0` かつ有限）
  * `near_plane` — ニアクリップ面距離（`> 0.0`）
  * `far_plane` — ファークリップ面距離（`> near_plane`。`f32::INFINITY` 指定時は無限遠投影として `m33 = -1.0`, `m43 = -near_plane`）
* **戻り値：** 正常時は `Ok(Matrix4x4)`、無効引数時は `Err(MathError)`（[`MathErrorKind::InvalidRange`](../System/types/MathError.md)）
* **エラー・境界挙動：** `fov <= 0.0 || fov >= MathF::PI || !fov.is_finite()`、または `near_plane <= 0.0 || far_plane <= 0.0 || near_plane >= far_plane || aspect_ratio <= 0.0 || !aspect_ratio.is_finite()` のとき `Err` を返します（`near_plane` / `far_plane` が `NaN` の場合は IEEE 754 比較の仕様上チェックを通過するため、呼び出し側で有限または `f32::INFINITY` を渡してください）。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_perspective_field_of_view)

### create_perspective_field_of_view_left_handed

```rust
pub fn create_perspective_field_of_view_left_handed(
    fov: f32,
    aspect_ratio: f32,
    near_plane: f32,
    far_plane: f32,
) -> Result<Self, MathError>
```

左手座標系の視野角（垂直 FOV）指定透視投影行列を生成します（`m34 = 1.0`、深度範囲 `[0, 1]`）。

* **引数：**
  * `fov` — 垂直視野角（ラジアン、`0.0 < fov < MathF::PI` かつ有限）
  * `aspect_ratio` — アスペクト比（幅 / 高さ、`> 0.0` かつ有限）
  * `near_plane` — ニアクリップ面距離（`> 0.0`）
  * `far_plane` — ファークリップ面距離（`> near_plane`。`f32::INFINITY` 指定時は無限遠投影として `m33 = 1.0`, `m43 = -near_plane`）
* **戻り値：** 正常時は `Ok(Matrix4x4)`、無効引数時は `Err(MathError)`（[`MathErrorKind::InvalidRange`](../System/types/MathError.md)）
* **エラー・境界挙動：** 検証条件は [`create_perspective_field_of_view`](#create_perspective_field_of_view) と共通です。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_perspective_field_of_view_left_handed)

### create_perspective

```rust
pub fn create_perspective(
    width: f32,
    height: f32,
    near_plane: f32,
    far_plane: f32,
) -> Result<Self, MathError>
```

右手座標系で、ニアクリップ面の幅と高さを指定して対称な透視投影行列を生成します（`m34 = -1.0`）。

* **引数：**
  * `width` — ニアクリップ面でのビュー幅（`> 0.0`）
  * `height` — ニアクリップ面でのビュー高さ（`> 0.0`）
  * `near_plane` — ニアクリップ面距離（`> 0.0`）
  * `far_plane` — ファークリップ面距離（`> near_plane`。`f32::INFINITY` 指定時は `m33 = -1.0`, `m43 = -near_plane`）
* **戻り値：** 正常時は `Ok(Matrix4x4)`、無効引数時は `Err(MathError)`（[`MathErrorKind::InvalidRange`](../System/types/MathError.md)）
* **エラー・境界挙動：** `width <= 0.0 || height <= 0.0 || near_plane <= 0.0 || far_plane <= 0.0` または `near_plane >= far_plane` のとき `Err` を返します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_perspective)

### create_perspective_left_handed

```rust
pub fn create_perspective_left_handed(
    width: f32,
    height: f32,
    near_plane: f32,
    far_plane: f32,
) -> Result<Self, MathError>
```

左手座標系で、ニアクリップ面の幅と高さを指定して対称な透視投影行列を生成します（`m34 = 1.0`）。

* **引数：**
  * `width` — ニアクリップ面でのビュー幅（`> 0.0`）
  * `height` — ニアクリップ面でのビュー高さ（`> 0.0`）
  * `near_plane` — ニアクリップ面距離（`> 0.0`）
  * `far_plane` — ファークリップ面距離（`> near_plane`。`f32::INFINITY` 指定時は `m33 = 1.0`, `m43 = -near_plane`）
* **戻り値：** 正常時は `Ok(Matrix4x4)`、無効引数時は `Err(MathError)`（[`MathErrorKind::InvalidRange`](../System/types/MathError.md)）
* **エラー・境界挙動：** 検証条件は [`create_perspective`](#create_perspective) と共通です。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_perspective_left_handed)

### create_perspective_off_center

```rust
pub fn create_perspective_off_center(
    left: f32,
    right: f32,
    bottom: f32,
    top: f32,
    near_plane: f32,
    far_plane: f32,
) -> Result<Self, MathError>
```

右手座標系で、ニアクリップ面上の非対称な境界 `(left, right, bottom, top)` から透視投影行列を生成します（`m31 = (left + right) / (right - left)`, `m32 = (top + bottom) / (top - bottom)`, `m34 = -1.0`）。

* **引数：**
  * `left`, `right` — ニアクリップ面の左端・右端座標（`right != left`）
  * `bottom`, `top` — ニアクリップ面の下端・上端座標（`top != bottom`）
  * `near_plane` — ニアクリップ面距離（`> 0.0`）
  * `far_plane` — ファークリップ面距離（`> near_plane`。`f32::INFINITY` 指定時は `m33 = -1.0`, `m43 = -near_plane`）
* **戻り値：** 正常時は `Ok(Matrix4x4)`、無効引数時は `Err(MathError)`（[`MathErrorKind::InvalidRange`](../System/types/MathError.md)）
* **エラー・境界挙動：** `near_plane <= 0.0 || far_plane <= 0.0 || near_plane >= far_plane`、または `right == left || top == bottom` のとき `Err` を返します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_perspective_off_center)

### create_perspective_off_center_left_handed

```rust
pub fn create_perspective_off_center_left_handed(
    left: f32,
    right: f32,
    bottom: f32,
    top: f32,
    near_plane: f32,
    far_plane: f32,
) -> Result<Self, MathError>
```

左手座標系で、ニアクリップ面上の非対称な境界 `(left, right, bottom, top)` から透視投影行列を生成します（`m31 = (left + right) / (left - right)`, `m32 = (top + bottom) / (bottom - top)`, `m34 = 1.0`）。

* **引数：**
  * `left`, `right` — ニアクリップ面の左端・右端座標（`right != left`）
  * `bottom`, `top` — ニアクリップ面の下端・上端座標（`top != bottom`）
  * `near_plane` — ニアクリップ面距離（`> 0.0`）
  * `far_plane` — ファークリップ面距離（`> near_plane`。`f32::INFINITY` 指定時は `m33 = 1.0`, `m43 = -near_plane`）
* **戻り値：** 正常時は `Ok(Matrix4x4)`、無効引数時は `Err(MathError)`（[`MathErrorKind::InvalidRange`](../System/types/MathError.md)）
* **エラー・境界挙動：** 検証条件は [`create_perspective_off_center`](#create_perspective_off_center) と共通です。右手系とは `m31`・`m32` の分母符号および `m33`・`m34` が異なります。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_perspective_off_center_left_handed)

### create_orthographic

```rust
pub fn create_orthographic(
    width: f32,
    height: f32,
    z_near_plane: f32,
    z_far_plane: f32,
) -> Result<Self, MathError>
```

右手座標系で、幅・高さ・奥行き範囲を指定して対称な正射影（平行投影）行列を生成します（`dz = z_near_plane - z_far_plane`, `m33 = 1.0 / dz`, `m43 = z_near_plane / dz`）。

* **引数：**
  * `width` — ビュー幅（`!= 0.0`）
  * `height` — ビュー高さ（`!= 0.0`）
  * `z_near_plane` — ニアクリップ面の Z 値
  * `z_far_plane` — ファークリップ面の Z 値（`!= z_near_plane`）
* **戻り値：** 正常時は `Ok(Matrix4x4)`、無効引数時は `Err(MathError)`（[`MathErrorKind::InvalidRange`](../System/types/MathError.md)）
* **エラー・境界挙動：** `width == 0.0 || height == 0.0 || z_near_plane == z_far_plane` のとき `Err` を返します。負の `width` / `height` や `z_near_plane > z_far_plane` は反転・リバース Z 用途として許容されます。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_orthographic)

### create_orthographic_left_handed

```rust
pub fn create_orthographic_left_handed(
    width: f32,
    height: f32,
    z_near_plane: f32,
    z_far_plane: f32,
) -> Result<Self, MathError>
```

左手座標系で、幅・高さ・奥行き範囲を指定して対称な正射影行列を生成します（`dz = z_far_plane - z_near_plane`, `m33 = 1.0 / dz`, `m43 = -z_near_plane / dz`）。

* **引数：**
  * `width` — ビュー幅（`!= 0.0`）
  * `height` — ビュー高さ（`!= 0.0`）
  * `z_near_plane` — ニアクリップ面の Z 値
  * `z_far_plane` — ファークリップ面の Z 値（`!= z_near_plane`）
* **戻り値：** 正常時は `Ok(Matrix4x4)`、無効引数時は `Err(MathError)`（[`MathErrorKind::InvalidRange`](../System/types/MathError.md)）
* **エラー・境界挙動：** `width == 0.0 || height == 0.0 || z_near_plane == z_far_plane` のとき `Err` を返します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_orthographic_left_handed)

### create_orthographic_off_center

```rust
pub fn create_orthographic_off_center(
    left: f32,
    right: f32,
    bottom: f32,
    top: f32,
    z_near_plane: f32,
    z_far_plane: f32,
) -> Result<Self, MathError>
```

右手座標系で、非対称な境界 `(left, right, bottom, top)` および奥行き範囲を指定して正射影行列を生成します（`dz = z_near_plane - z_far_plane`）。

* **引数：**
  * `left`, `right` — 左端・右端座標（`right != left`）
  * `bottom`, `top` — 下端・上端座標（`top != bottom`）
  * `z_near_plane` — ニアクリップ面の Z 値
  * `z_far_plane` — ファークリップ面の Z 値（`!= z_near_plane`）
* **戻り値：** 正常時は `Ok(Matrix4x4)`、無効引数時は `Err(MathError)`（[`MathErrorKind::InvalidRange`](../System/types/MathError.md)）
* **エラー・境界挙動：** `right == left || top == bottom || z_near_plane == z_far_plane` のとき `Err` を返します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_orthographic_off_center)

### create_orthographic_off_center_left_handed

```rust
pub fn create_orthographic_off_center_left_handed(
    left: f32,
    right: f32,
    bottom: f32,
    top: f32,
    z_near_plane: f32,
    z_far_plane: f32,
) -> Result<Self, MathError>
```

左手座標系で、非対称な境界 `(left, right, bottom, top)` および奥行き範囲を指定して正射影行列を生成します（`dz = z_far_plane - z_near_plane`）。

* **引数：**
  * `left`, `right` — 左端・右端座標（`right != left`）
  * `bottom`, `top` — 下端・上端座標（`top != bottom`）
  * `z_near_plane` — ニアクリップ面の Z 値
  * `z_far_plane` — ファークリップ面の Z 値（`!= z_near_plane`）
* **戻り値：** 正常時は `Ok(Matrix4x4)`、無効引数時は `Err(MathError)`（[`MathErrorKind::InvalidRange`](../System/types/MathError.md)）
* **エラー・境界挙動：** `right == left || top == bottom || z_near_plane == z_far_plane` のとき `Err` を返します。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_orthographic_off_center_left_handed)

### create_shadow

```rust
pub fn create_shadow(light_direction: Vector3, plane: Plane) -> Self
```

平行光源の方向ベクトル `light_direction` に沿って、空間上の点を平面 `plane` 上へ平坦化するシャドウ投影行列を生成します。

* **引数：**
  * `light_direction` — 光源方向ベクトル（正規化済みの方向を想定）
  * `plane` — 影を投影する平面（内部で `plane.normalize()` を実施）
* **戻り値：** 投影 `Matrix4x4`（`m44 = p.dot_normal(light_direction)`）
* **エラー・境界挙動：** 光線が平面と平行（`dot == 0.0`）の場合は `m44 = 0.0` となるため、変換後の同次座標除算（`pt.y / pt.w` 等）を行う際は呼び出し側で `w != 0.0` を確認してください。また `plane.normal` がゼロ長の場合、`normalize()` により `NaN` 成分を含みます。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_shadow)

### create_reflection

```rust
pub fn create_reflection(value: Plane) -> Self
```

指定した平面 `value` に対して空間を鏡像反転する反射行列を生成します。

* **引数：** `value` — 反射面を表す `Plane`（内部で `value.normalize()` を実施）
* **戻り値：** 鏡像反射 `Matrix4x4`
* **エラー・境界挙動：** 反射行列の行列式は `-1.0` であり、2 回適用すると単位行列に戻ります。`value.normal` がゼロ長の場合は `normalize()` により `NaN` 成分を含みます。

[コード例を見る](../../examples/System.Numerics/Matrix4x4.md#create_reflection)
