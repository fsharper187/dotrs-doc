[サンプル集トップ](../index.md) > [System.Numerics](./index.md) > Matrix4x4 ｜ [仕様リファレンスへ戻る](../../docs/System.Numerics/Matrix4x4.md)

# Matrix4x4 コード例

`dotrs::System::Numerics::Matrix4x4`（Cargo Feature: `numerics`、`dotrs::prelude` 非収録）の定数・算術演算子および全 48 メソッドの `#![no_std]` 実践コード例です。

すべてのコード例はパニック誘発操作（`unwrap` / `expect` / `assert!` 等）および直接添字アクセスを排除した形式で記述しています。

## operators_and_constants

演算子・定数の使用例です。`Matrix4x4::IDENTITY` の利用、行列の加算・減算・スカラー乗算・行列積・符号反転・複合代入演算子の組み合わせです。行ベクトル規約のため、`a * b` は「先に `a`、次に `b`」の順で変換を適用します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_operators() -> (Matrix4x4, Vector3, bool) {
    let scale = Matrix4x4::create_scale_uniform(2.0);
    let move_xy = Matrix4x4::create_translation_xyz(10.0, 20.0, 0.0);

    // 拡大してから平行移動する合成行列（v * (scale * move_xy)）
    let mut combined = scale * move_xy;
    let moved = Vector3::new(1.0, 2.0, 0.0).transform_mat4x4(combined);

    // 要素ごとの加減算・スカラー倍（右側スカラーのみ）・符号反転
    let sum = Matrix4x4::IDENTITY + Matrix4x4::IDENTITY;
    let diff = sum - Matrix4x4::IDENTITY;
    let scaled = Matrix4x4::IDENTITY * 3.0;
    let negated = -Matrix4x4::IDENTITY;

    // 複合代入演算子
    let mut acc = Matrix4x4::IDENTITY;
    acc += diff;
    acc -= Matrix4x4::IDENTITY;
    acc *= 2.0;
    combined *= Matrix4x4::IDENTITY;

    let ok = diff == Matrix4x4::IDENTITY
        && scaled.m11 == 3.0
        && negated.m11 == -1.0
        && acc.m11 == 2.0;
    (combined, moved, ok)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#トレイト実装)

---

## new

16 個の要素を行優先順で指定して `Matrix4x4` を `const` 値として生成します。

```rust
use dotrs::System::Numerics::Matrix4x4;

pub const fn example_new() -> Matrix4x4 {
    Matrix4x4::new(
        1.0, 0.0, 0.0, 0.0,
        0.0, 2.0, 0.0, 0.0,
        0.0, 0.0, 3.0, 0.0,
        4.0, 5.0, 6.0, 1.0,
    )
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#new)

## from_mat3x2

2D アフィン変換行列 `Matrix3x2` を XY 平面上の 4×4 行列へ拡張します。

```rust
use dotrs::System::Numerics::{Matrix3x2, Matrix4x4, Vector3};

pub const fn example_from_mat3x2() -> (Matrix4x4, Vector3) {
    let m2d = Matrix3x2::create_translation_xy(3.0, 4.0);
    let m4 = Matrix4x4::from_mat3x2(m2d);
    let t = m4.translation();
    (m4, t)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#from_mat3x2)

## get

0 始まりの `(row, col)` で行列要素を安全に取得します。範囲外は `None` を返します。

```rust
use dotrs::System::Numerics::Matrix4x4;

pub const fn example_get() -> (Option<f32>, Option<f32>, Option<f32>) {
    let m = Matrix4x4::create_translation_xyz(7.0, 8.0, 9.0);
    let diag = m.get(0, 0);        // Some(1.0)
    let tx = m.get(3, 0);          // Some(7.0)
    let out_of_range = m.get(4, 0); // None
    (diag, tx, out_of_range)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#get)

## to_array

行列の 16 要素を行優先順の固定長配列 `[f32; 16]` として取り出します。

```rust
use dotrs::System::Numerics::Matrix4x4;

pub fn example_to_array() -> (Option<f32>, Option<f32>) {
    let m = Matrix4x4::create_translation_xyz(7.0, 8.0, 9.0);
    let arr: [f32; 16] = m.to_array();
    let first = arr.first().copied(); // Some(1.0)
    let tx = arr.get(12).copied();    // Some(7.0)
    (first, tx)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#to_array)

## from_array

行優先順の `[f32; 16]` 配列から `Matrix4x4` を構築します。

```rust
use dotrs::System::Numerics::Matrix4x4;

pub const fn example_from_array() -> Matrix4x4 {
    let values: [f32; 16] = [
        1.0, 0.0, 0.0, 0.0,
        0.0, 1.0, 0.0, 0.0,
        0.0, 0.0, 1.0, 0.0,
        5.0, 6.0, 7.0, 1.0,
    ];
    Matrix4x4::from_array(values)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#from_array)

## is_identity

行列が単位行列と厳密に一致するか判定します。

```rust
use dotrs::System::Numerics::Matrix4x4;

pub fn example_is_identity() -> (bool, bool) {
    let a = Matrix4x4::IDENTITY.is_identity();
    let b = Matrix4x4::create_translation_xyz(1.0, 0.0, 0.0).is_identity();
    (a, b)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#is_identity)

## translation

行列の第 4 行 `(m41, m42, m43)` から平行移動成分を取得します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub const fn example_translation() -> Vector3 {
    let m = Matrix4x4::create_translation_xyz(10.0, -5.0, 7.5);
    m.translation()
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#translation)

## set_translation

回転・スケール成分を保持したまま平行移動成分 `(m41, m42, m43)` のみを更新します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_set_translation() -> Matrix4x4 {
    let mut m = Matrix4x4::create_scale_uniform(2.0);
    m.set_translation(Vector3::new(3.0, 4.0, 5.0));
    m
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#set_translation)

## transpose

行と列を入れ替えた転置行列を生成します。直交回転行列では転置が逆行列に一致します。

```rust
use dotrs::System::Numerics::Matrix4x4;

pub fn example_transpose() -> Matrix4x4 {
    let rot = Matrix4x4::create_rotation_x(0.4);
    rot.transpose()
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#transpose)

## get_determinant

4×4 行列の行列式を算出します。

```rust
use dotrs::System::Numerics::Matrix4x4;

pub const fn example_get_determinant() -> (f32, f32) {
    let id_det = Matrix4x4::IDENTITY.get_determinant();        // 1.0
    let scale_det = Matrix4x4::create_scale(2.0, 3.0, 4.0).get_determinant(); // 24.0
    (id_det, scale_det)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#get_determinant)

## invert

可逆行列の逆行列を `Option<Matrix4x4>` として計算します。特異行列では `None` を返します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_invert() -> (Option<Matrix4x4>, Option<Matrix4x4>) {
    let mat = Matrix4x4::create_scale(2.0, 3.0, 4.0)
        * Matrix4x4::create_translation(Vector3::new(10.0, -5.0, 7.5));
    let inv = mat.invert();

    let singular = Matrix4x4::create_scale(1.0, 0.0, 1.0);
    let none = singular.invert();
    (inv, none)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#invert)

## decompose

アフィン変換行列からスケール・回転（四元数）・平行移動を分解して取得します。せん断や非有限値を含む行列は `None` を返します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Quaternion, Vector3};

pub fn example_decompose() -> Option<(Vector3, Quaternion, Vector3)> {
    let scale = Vector3::new(2.0, 3.0, 4.0);
    let rot = Quaternion::create_from_yaw_pitch_roll(0.5, -0.3, 0.2).normalize();
    let trans = Vector3::new(10.0, -5.0, 7.5);
    let mat = Matrix4x4::create_scale_vec(scale)
        * Matrix4x4::create_from_quaternion(rot)
        * Matrix4x4::create_translation(trans);

    if let Some((s, r, t)) = mat.decompose() {
        Some((s, r, t))
    } else {
        None
    }
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#decompose)

## transform

行列の左 3 列に対して単位四元数による回転を右から適用します。第 4 列（`m14`〜`m44`）は維持されます。

```rust
use dotrs::System::MathF;
use dotrs::System::Numerics::{Matrix4x4, Quaternion, Vector3};

pub fn example_transform() -> Matrix4x4 {
    let rot_z = Quaternion::create_from_axis_angle(Vector3::UNIT_Z, MathF::FRAC_PI_2);
    Matrix4x4::transform(Matrix4x4::IDENTITY, rot_z)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#transform)

## lerp

2 つの行列の全 16 要素を係数 `amount` で線形補間します。

```rust
use dotrs::System::Numerics::Matrix4x4;

pub const fn example_lerp() -> Matrix4x4 {
    let a = Matrix4x4::IDENTITY;
    let b = Matrix4x4::create_scale_uniform(3.0);
    a.lerp(b, 0.5)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#lerp)

## create_translation

`Vector3` で指定した量だけ平行移動する行列を `const fn` で生成します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub const fn example_create_translation() -> Matrix4x4 {
    Matrix4x4::create_translation(Vector3::new(10.0, 20.0, 30.0))
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_translation)

## create_translation_xyz

X・Y・Z 成分を個別指定して平行移動行列を生成します。

```rust
use dotrs::System::Numerics::Matrix4x4;

pub const fn example_create_translation_xyz() -> Matrix4x4 {
    Matrix4x4::create_translation_xyz(1.0, 2.0, 3.0)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_translation_xyz)

## create_scale

3 軸個別の倍率を指定して拡大縮小行列を生成します。

```rust
use dotrs::System::Numerics::Matrix4x4;

pub const fn example_create_scale() -> Matrix4x4 {
    Matrix4x4::create_scale(2.0, 3.0, 4.0)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_scale)

## create_scale_uniform

3 軸すべてに同じ倍率を適用する等方拡大縮小行列を生成します。

```rust
use dotrs::System::Numerics::Matrix4x4;

pub const fn example_create_scale_uniform() -> Matrix4x4 {
    Matrix4x4::create_scale_uniform(2.5)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_scale_uniform)

## create_scale_vec

`Vector3` で指定した各軸倍率の拡大縮小行列を生成します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub const fn example_create_scale_vec() -> Matrix4x4 {
    Matrix4x4::create_scale_vec(Vector3::new(0.5, 1.0, 2.0))
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_scale_vec)

## create_scale_center

指定した中心点 `center` を不動点とする拡大縮小行列を生成します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub const fn example_create_scale_center() -> Vector3 {
    let center = Vector3::new(5.0, 5.0, 5.0);
    let m = Matrix4x4::create_scale_center(2.0, 2.0, 2.0, center);
    // 中心点自身を変換しても位置は不変
    center.transform_mat4x4(m)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_scale_center)

## create_rotation_x

原点周りの X 軸回転行列を生成します。

```rust
use dotrs::System::MathF;
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_create_rotation_x() -> Vector3 {
    let rot = Matrix4x4::create_rotation_x(MathF::FRAC_PI_2);
    Vector3::UNIT_Y.transform_mat4x4(rot)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_rotation_x)

## create_rotation_x_center

指定した中心点を通る X 軸平行直線を軸として回転する行列を生成します。

```rust
use dotrs::System::MathF;
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_create_rotation_x_center() -> Vector3 {
    let center = Vector3::new(0.0, 2.0, 1.0);
    let rot = Matrix4x4::create_rotation_x_center(MathF::FRAC_PI_2, center);
    Vector3::new(0.0, 3.0, 1.0).transform_mat4x4(rot)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_rotation_x_center)

## create_rotation_y

原点周りの Y 軸回転行列を生成します。

```rust
use dotrs::System::MathF;
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_create_rotation_y() -> Vector3 {
    let rot = Matrix4x4::create_rotation_y(MathF::FRAC_PI_2);
    Vector3::UNIT_X.transform_mat4x4(rot)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_rotation_y)

## create_rotation_y_center

指定した中心点を通る Y 軸平行直線を軸として回転する行列を生成します。

```rust
use dotrs::System::MathF;
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_create_rotation_y_center() -> Vector3 {
    let center = Vector3::new(1.0, 0.0, 2.0);
    let rot = Matrix4x4::create_rotation_y_center(MathF::FRAC_PI_2, center);
    Vector3::new(2.0, 0.0, 2.0).transform_mat4x4(rot)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_rotation_y_center)

## create_rotation_z

原点周りの Z 軸回転行列を生成します。

```rust
use dotrs::System::MathF;
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_create_rotation_z() -> Vector3 {
    let rot = Matrix4x4::create_rotation_z(MathF::FRAC_PI_2);
    Vector3::UNIT_X.transform_mat4x4(rot)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_rotation_z)

## create_rotation_z_center

指定した中心点を通る Z 軸平行直線を軸として回転する行列を生成します。

```rust
use dotrs::System::MathF;
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_create_rotation_z_center() -> Vector3 {
    let center = Vector3::new(1.0, 1.0, 0.0);
    let rot = Matrix4x4::create_rotation_z_center(MathF::FRAC_PI_2, center);
    Vector3::new(2.0, 1.0, 0.0).transform_mat4x4(rot)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_rotation_z_center)

## create_from_axis_angle

単位回転軸ベクトルと角度（ラジアン）から回転行列を生成します。

```rust
use dotrs::System::MathF;
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_create_from_axis_angle() -> Matrix4x4 {
    let axis = Vector3::new(0.0, 1.0, 1.0).normalize();
    Matrix4x4::create_from_axis_angle(axis, MathF::FRAC_PI_4)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_from_axis_angle)

## create_from_quaternion

単位四元数から行ベクトル規約の回転行列を生成します。

```rust
use dotrs::System::MathF;
use dotrs::System::Numerics::{Matrix4x4, Quaternion, Vector3};

pub fn example_create_from_quaternion() -> Matrix4x4 {
    let q = Quaternion::create_from_axis_angle(Vector3::UNIT_Y, MathF::FRAC_PI_2).normalize();
    Matrix4x4::create_from_quaternion(q)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_from_quaternion)

## create_from_yaw_pitch_roll

ヨー（Y 軸）・ピッチ（X 軸）・ロール（Z 軸）角から回転行列を生成します。

```rust
use dotrs::System::Numerics::Matrix4x4;

pub fn example_create_from_yaw_pitch_roll() -> Matrix4x4 {
    Matrix4x4::create_from_yaw_pitch_roll(0.5, -0.3, 0.2)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_from_yaw_pitch_roll)

## create_world

オブジェクトの位置・前方方向・上方ベクトルからワールド行列を構築します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_create_world() -> (Matrix4x4, Vector3) {
    let pos = Vector3::new(1.0, 2.0, 3.0);
    let forward = Vector3::new(0.0, 0.0, -1.0);
    let world = Matrix4x4::create_world(pos, forward, Vector3::UNIT_Y);
    let extracted_pos = world.translation();
    (world, extracted_pos)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_world)

## create_billboard

オブジェクトが常にカメラを向く球面ビルボード行列を生成します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_create_billboard() -> Matrix4x4 {
    let obj_pos = Vector3::ZERO;
    let cam_pos = Vector3::new(0.0, 0.0, 10.0);
    let cam_forward = Vector3::new(0.0, 0.0, -1.0);
    Matrix4x4::create_billboard(obj_pos, cam_pos, Vector3::UNIT_Y, cam_forward)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_billboard)

## create_constrained_billboard

指定回転軸（例：樹木や街灯の Y 軸）周りに回転を制約しつつカメラ方向を向くビルボード行列を生成します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_create_constrained_billboard() -> Matrix4x4 {
    let obj_pos = Vector3::ZERO;
    let cam_pos = Vector3::new(0.0, 0.0, 10.0);
    let rotate_axis = Vector3::UNIT_Y;
    let cam_forward = Vector3::new(0.0, 0.0, -1.0);
    let obj_forward = Vector3::new(0.0, 0.0, 1.0);
    Matrix4x4::create_constrained_billboard(
        obj_pos,
        cam_pos,
        rotate_axis,
        cam_forward,
        obj_forward,
    )
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_constrained_billboard)

## create_look_to

右手座標系で、カメラ位置と視線方向ベクトルからビュー行列を生成します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_create_look_to() -> Vector3 {
    let eye = Vector3::new(0.0, 0.0, 10.0);
    let direction = Vector3::new(0.0, 0.0, -1.0);
    let view = Matrix4x4::create_look_to(eye, direction, Vector3::UNIT_Y);
    Vector3::ZERO.transform_mat4x4(view) // (0, 0, -10) 付近
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_look_to)

## create_look_to_left_handed

左手座標系で、カメラ位置と視線方向ベクトルからビュー行列を生成します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_create_look_to_left_handed() -> Vector3 {
    let eye = Vector3::new(0.0, 0.0, 10.0);
    let direction = Vector3::new(0.0, 0.0, -1.0);
    let view = Matrix4x4::create_look_to_left_handed(eye, direction, Vector3::UNIT_Y);
    Vector3::ZERO.transform_mat4x4(view) // (0, 0, 10) 付近
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_look_to_left_handed)

## create_look_at

右手座標系で、カメラ位置と注視点からビュー行列を生成します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_create_look_at() -> Vector3 {
    let eye = Vector3::new(0.0, 0.0, 10.0);
    let target = Vector3::ZERO;
    let view = Matrix4x4::create_look_at(eye, target, Vector3::UNIT_Y);
    target.transform_mat4x4(view) // (0, 0, -10) 付近
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_look_at)

## create_look_at_left_handed

左手座標系で、カメラ位置と注視点からビュー行列を生成します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector3};

pub fn example_create_look_at_left_handed() -> Vector3 {
    let eye = Vector3::new(0.0, 0.0, 10.0);
    let target = Vector3::ZERO;
    let view = Matrix4x4::create_look_at_left_handed(eye, target, Vector3::UNIT_Y);
    target.transform_mat4x4(view) // (0, 0, 10) 付近
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_look_at_left_handed)

## create_perspective_field_of_view

右手系の視野角指定透視投影行列を生成します。`far_plane` に `f32::INFINITY` を渡すと無限遠クリップ面になります。無効な引数は `Err(MathError)`（`MathErrorKind::InvalidRange`）を返します。

```rust
use dotrs::System::Numerics::Matrix4x4;
use dotrs::System::{MathError, MathErrorKind, MathF};

pub fn example_create_perspective_field_of_view() -> Result<(Matrix4x4, Matrix4x4, bool), MathError> {
    let finite = Matrix4x4::create_perspective_field_of_view(
        MathF::FRAC_PI_2,
        16.0 / 9.0,
        0.1,
        100.0,
    )?;
    let infinite = Matrix4x4::create_perspective_field_of_view(
        MathF::FRAC_PI_2,
        1.0,
        1.0,
        f32::INFINITY,
    )?;
    let invalid_is_range = matches!(
        Matrix4x4::create_perspective_field_of_view(0.0, 1.0, 0.1, 10.0),
        Err(e) if e.kind() == MathErrorKind::InvalidRange
    );
    Ok((finite, infinite, invalid_is_range))
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_perspective_field_of_view)

## create_perspective_field_of_view_left_handed

左手系の視野角指定透視投影行列（`m34 = 1.0`）を生成します。

```rust
use dotrs::System::Numerics::Matrix4x4;
use dotrs::System::{MathError, MathF};

pub fn example_create_perspective_field_of_view_left_handed() -> Result<Matrix4x4, MathError> {
    Matrix4x4::create_perspective_field_of_view_left_handed(
        MathF::FRAC_PI_2,
        16.0 / 9.0,
        0.1,
        100.0,
    )
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_perspective_field_of_view_left_handed)

## create_perspective

右手系で、ニアクリップ面の幅と高さから対称な透視投影行列を生成します。

```rust
use dotrs::System::MathError;
use dotrs::System::Numerics::Matrix4x4;

pub fn example_create_perspective() -> Result<Matrix4x4, MathError> {
    Matrix4x4::create_perspective(2.0, 2.0, 1.0, 10.0)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_perspective)

## create_perspective_left_handed

左手系で、ニアクリップ面の幅と高さから対称な透視投影行列を生成します。

```rust
use dotrs::System::MathError;
use dotrs::System::Numerics::Matrix4x4;

pub fn example_create_perspective_left_handed() -> Result<Matrix4x4, MathError> {
    Matrix4x4::create_perspective_left_handed(2.0, 2.0, 1.0, 10.0)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_perspective_left_handed)

## create_perspective_off_center

右手系で、非対称な視錐台境界 `(left, right, bottom, top)` から透視投影行列を生成します。

```rust
use dotrs::System::MathError;
use dotrs::System::Numerics::Matrix4x4;

pub fn example_create_perspective_off_center() -> Result<Matrix4x4, MathError> {
    Matrix4x4::create_perspective_off_center(-1.0, 1.0, -1.0, 1.0, 1.0, 10.0)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_perspective_off_center)

## create_perspective_off_center_left_handed

左手系で、非対称な視錐台境界 `(left, right, bottom, top)` から透視投影行列を生成します。

```rust
use dotrs::System::MathError;
use dotrs::System::Numerics::Matrix4x4;

pub fn example_create_perspective_off_center_left_handed() -> Result<Matrix4x4, MathError> {
    Matrix4x4::create_perspective_off_center_left_handed(-1.0, 1.0, -1.0, 1.0, 1.0, 10.0)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_perspective_off_center_left_handed)

## create_orthographic

右手系の対称な正射影（平行投影）行列を生成します。

```rust
use dotrs::System::MathError;
use dotrs::System::Numerics::Matrix4x4;

pub fn example_create_orthographic() -> Result<Matrix4x4, MathError> {
    Matrix4x4::create_orthographic(10.0, 10.0, 1.0, 101.0)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_orthographic)

## create_orthographic_left_handed

左手系の対称な正射影行列を生成します。

```rust
use dotrs::System::MathError;
use dotrs::System::Numerics::Matrix4x4;

pub fn example_create_orthographic_left_handed() -> Result<Matrix4x4, MathError> {
    Matrix4x4::create_orthographic_left_handed(10.0, 10.0, 1.0, 101.0)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_orthographic_left_handed)

## create_orthographic_off_center

右手系の非対称な正射影行列（2D UI 座標系やシャドウマップ用）を生成します。

```rust
use dotrs::System::MathError;
use dotrs::System::Numerics::Matrix4x4;

pub fn example_create_orthographic_off_center() -> Result<Matrix4x4, MathError> {
    Matrix4x4::create_orthographic_off_center(-5.0, 5.0, -5.0, 5.0, 1.0, 101.0)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_orthographic_off_center)

## create_orthographic_off_center_left_handed

左手系の非対称な正射影行列を生成します。

```rust
use dotrs::System::MathError;
use dotrs::System::Numerics::Matrix4x4;

pub fn example_create_orthographic_off_center_left_handed() -> Result<Matrix4x4, MathError> {
    Matrix4x4::create_orthographic_off_center_left_handed(-5.0, 5.0, -5.0, 5.0, 1.0, 101.0)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_orthographic_off_center_left_handed)

## create_shadow

平行光源の方向ベクトルに沿ってジオメトリを指定平面へ投影する影行列を生成します。同次除算を行う前に `w != 0.0` を確認します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Plane, Vector3, Vector4};

pub fn example_create_shadow() -> Option<f32> {
    let ground = Plane::new(Vector3::UNIT_Y, 0.0);
    let light_dir = Vector3::new(0.0, 1.0, 0.0);
    let shadow = Matrix4x4::create_shadow(light_dir, ground);

    let pt = Vector4::new(2.0, 5.0, -3.0, 1.0).transform_mat4x4(shadow);
    if pt.w != 0.0 {
        Some(pt.y / pt.w) // 0.0 付近（地面へ投影）
    } else {
        None
    }
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_shadow)

## create_reflection

指定平面に対する鏡像反射行列を生成します。

```rust
use dotrs::System::Numerics::{Matrix4x4, Plane, Vector3};

pub fn example_create_reflection() -> Vector3 {
    let ground = Plane::new(Vector3::UNIT_Y, 0.0);
    let refl = Matrix4x4::create_reflection(ground);
    Vector3::new(2.0, 5.0, -3.0).transform_mat4x4(refl) // (2.0, -5.0, -3.0)
}
```

[仕様を見る](../../docs/System.Numerics/Matrix4x4.md#create_reflection)
