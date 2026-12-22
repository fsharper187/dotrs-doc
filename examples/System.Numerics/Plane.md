[サンプル集トップ](../index.md) > [System.Numerics](./index.md) > Plane ｜ [仕様リファレンスへ戻る](../../docs/System.Numerics/Plane.md)

# Plane コード例

全コード例は `#![no_std]` + `alloc` 環境および Cargo Feature `numerics` 有効化を前提としています。`Plane` / `Vector3` / `Vector4` / `Matrix4x4` / `Quaternion` / `MathF` 等は `dotrs::prelude` に含まれないため、明示的に `use` します。

## new

[仕様を見る](../../docs/System.Numerics/Plane.md#new)

```rust
use dotrs::System::Numerics::{Plane, Vector3};

const GROUND: Plane = Plane::new(Vector3::UNIT_Y, 0.0);

fn run() {
    let _is_up = GROUND.normal == Vector3::UNIT_Y; // true
    let _d = GROUND.d; // 0.0
}
```

## from_xyzd

[仕様を見る](../../docs/System.Numerics/Plane.md#from_xyzd)

```rust
use dotrs::System::Numerics::{Plane, Vector3};

const P: Plane = Plane::from_xyzd(0.0, 1.0, 0.0, -3.0);

fn run() {
    let _eq = P == Plane::new(Vector3::UNIT_Y, -3.0); // true
}
```

## from_vec4

[仕様を見る](../../docs/System.Numerics/Plane.md#from_vec4)

```rust
use dotrs::System::Numerics::{Plane, Vector4};

const P: Plane = Plane::from_vec4(Vector4::new(0.0, 0.0, 1.0, -5.0));

fn run() {
    let _nz = P.normal.z; // 1.0
    let _d = P.d; // -5.0
}
```

## create_from_vertices

[仕様を見る](../../docs/System.Numerics/Plane.md#create_from_vertices)

```rust
use dotrs::System::Numerics::{Plane, Vector3};

const PLANE: Plane = Plane::create_from_vertices(
    Vector3::new(0.0, 3.0, 0.0),
    Vector3::new(1.0, 3.0, 0.0),
    Vector3::new(0.0, 3.0, -1.0),
);

fn run() {
    let _normal = PLANE.normal; // ≈ Vector3::UNIT_Y (0.0, 1.0, 0.0)
    let _d = PLANE.d; // ≈ -3.0
}
```

## normalize

[仕様を見る](../../docs/System.Numerics/Plane.md#normalize)

```rust
use dotrs::System::Numerics::Plane;

const NORM: Plane = Plane::from_xyzd(0.0, 2.0, 0.0, -6.0).normalize();

fn run() {
    let _ny = NORM.normal.y; // 1.0
    let _d = NORM.d; // -3.0（法線と同じ比率 0.5 倍で調整）
}
```

## dot

[仕様を見る](../../docs/System.Numerics/Plane.md#dot)

```rust
use dotrs::System::Numerics::{Plane, Vector3, Vector4};

const P: Plane = Plane::new(Vector3::UNIT_Y, -3.0);
const VAL_POINT: f32 = P.dot(Vector4::new(0.0, 5.0, 0.0, 1.0));
const VAL_DIR: f32 = P.dot(Vector4::new(0.0, 2.0, 0.0, 0.0));

fn run() {
    let _dist = VAL_POINT; // 2.0（w=1.0 の点座標評価）
    let _proj = VAL_DIR; // 2.0（w=0.0 の方向ベクトル評価）
}
```

## dot_coordinate

[仕様を見る](../../docs/System.Numerics/Plane.md#dot_coordinate)

```rust
use dotrs::System::Numerics::{Plane, Vector3};

const P: Plane = Plane::new(Vector3::UNIT_Y, -3.0);
const ON_PLANE: f32 = P.dot_coordinate(Vector3::new(10.0, 3.0, -4.0));
const ABOVE: f32 = P.dot_coordinate(Vector3::new(0.0, 5.0, 0.0));
const BELOW: f32 = P.dot_coordinate(Vector3::new(0.0, 1.0, 0.0));

fn run() {
    let _zero = ON_PLANE; // 0.0
    let _pos = ABOVE; // 2.0（表側）
    let _neg = BELOW; // -2.0（裏側）
}
```

## dot_normal

[仕様を見る](../../docs/System.Numerics/Plane.md#dot_normal)

```rust
use dotrs::System::Numerics::{Plane, Vector3};

const P: Plane = Plane::new(Vector3::UNIT_Y, -3.0);
const PARALLEL: f32 = P.dot_normal(Vector3::UNIT_X);
const UP: f32 = P.dot_normal(Vector3::UNIT_Y);

fn run() {
    let _is_parallel = PARALLEL == 0.0; // true
    let _cos = UP; // 1.0
}
```

## try_transform_mat4x4

[仕様を見る](../../docs/System.Numerics/Plane.md#try_transform_mat4x4)

```rust
use dotrs::System::Numerics::{Matrix4x4, Plane, Vector3};

fn run() {
    let plane = Plane::new(Vector3::UNIT_Y, -3.0);
    let mat =
        Matrix4x4::create_scale(2.0, 4.0, 1.0) * Matrix4x4::create_translation_xyz(0.0, 1.0, 0.0);

    if let Some(transformed) = plane.try_transform_mat4x4(mat) {
        let orig_pt = Vector3::new(0.0, 3.0, 0.0);
        let moved_pt = orig_pt.transform_mat4x4(mat);
        let _on_new_plane = transformed.dot_coordinate(moved_pt); // ≈ 0.0
    }

    let singular = Matrix4x4::create_scale(0.0, 1.0, 1.0);
    let _none = plane.try_transform_mat4x4(singular); // None（パニックしない）
}
```

## transform_mat4x4

[仕様を見る](../../docs/System.Numerics/Plane.md#transform_mat4x4)

```rust
use dotrs::System::Numerics::{Matrix4x4, Plane, Vector3};

fn run() {
    let plane = Plane::new(Vector3::UNIT_Y, -3.0);
    let mat =
        Matrix4x4::create_scale(2.0, 4.0, 1.0) * Matrix4x4::create_translation_xyz(0.0, 1.0, 0.0);
    let transformed = plane.transform_mat4x4(mat);
    let moved_pt = Vector3::new(0.0, 3.0, 0.0).transform_mat4x4(mat);
    let _on_plane = transformed.dot_coordinate(moved_pt); // ≈ 0.0

    // 特異行列を渡した場合はゼロ平面ではなく NaN 平面になる
    let nan_plane = plane.transform_mat4x4(Matrix4x4::create_scale(0.0, 1.0, 1.0));
    let _is_nan = nan_plane.d.is_nan(); // true
}
```

## transform_quat

[仕様を見る](../../docs/System.Numerics/Plane.md#transform_quat)

```rust
use dotrs::System::Numerics::{Plane, Quaternion, Vector3};
use dotrs::System::MathF;

fn run() {
    let plane = Plane::new(Vector3::UNIT_Y, -3.0);
    let rot = Quaternion::create_from_axis_angle(Vector3::UNIT_Z, MathF::FRAC_PI_2);
    let rotated = plane.transform_quat(rot);
    let _normal = rotated.normal; // ≈ (-1.0, 0.0, 0.0)
    let _d_kept = rotated.d == -3.0; // true
}
```
