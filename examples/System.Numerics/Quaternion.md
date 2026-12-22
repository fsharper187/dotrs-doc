[サンプル集トップ](../index.md) > [System.Numerics](./index.md) > Quaternion ｜ [仕様リファレンスへ戻る](../../docs/System.Numerics/Quaternion.md)

# Quaternion コード例

全コード例は `#![no_std]` + `alloc` 環境および Cargo Feature `numerics` 有効化を前提としています。`Quaternion` / `Vector3` / `Matrix4x4` / `MathF` 等は `dotrs::prelude` に含まれないため、明示的に `use` します。

## new

[仕様を見る](../../docs/System.Numerics/Quaternion.md#new)

```rust
use dotrs::System::Numerics::Quaternion;

const Q: Quaternion = Quaternion::new(0.0, 0.0, 0.0, 1.0);

fn run() {
    let _is_id = Q == Quaternion::IDENTITY; // true
    let _sum = Q + Quaternion::ZERO; // Quaternion { x: 0.0, y: 0.0, z: 0.0, w: 1.0 }
    let _scaled = Q * 2.0; // Quaternion { x: 0.0, y: 0.0, z: 0.0, w: 2.0 }
}
```

## from_vec3

[仕様を見る](../../docs/System.Numerics/Quaternion.md#from_vec3)

```rust
use dotrs::System::Numerics::{Quaternion, Vector3};

const Q: Quaternion = Quaternion::from_vec3(Vector3::new(1.0, 2.0, 3.0), 4.0);

fn run() {
    let _eq = Q == Quaternion::new(1.0, 2.0, 3.0, 4.0); // true
}
```

## is_identity

[仕様を見る](../../docs/System.Numerics/Quaternion.md#is_identity)

```rust
use dotrs::System::Numerics::Quaternion;

fn run() {
    let _id = Quaternion::IDENTITY.is_identity(); // true
    let _zero = Quaternion::default().is_identity(); // false（Default は ZERO）
    let _neg_id = Quaternion::new(0.0, 0.0, 0.0, -1.0).is_identity(); // false
}
```

## dot

[仕様を見る](../../docs/System.Numerics/Quaternion.md#dot)

```rust
use dotrs::System::Numerics::Quaternion;

const SELF_DOT: f32 = Quaternion::IDENTITY.dot(Quaternion::IDENTITY);

fn run() {
    let q = Quaternion::new(1.0, 2.0, 3.0, 4.0);
    let _d = q.dot(Quaternion::new(1.0, 1.0, 1.0, 1.0)); // 10.0
    let _one = SELF_DOT; // 1.0
}
```

## length_squared

[仕様を見る](../../docs/System.Numerics/Quaternion.md#length_squared)

```rust
use dotrs::System::Numerics::Quaternion;

const LS: f32 = Quaternion::new(1.0, 2.0, 2.0, 4.0).length_squared();

fn run() {
    let _val = LS; // 25.0
}
```

## length

[仕様を見る](../../docs/System.Numerics/Quaternion.md#length)

```rust
use dotrs::System::Numerics::Quaternion;

const LEN: f32 = Quaternion::new(1.0, 2.0, 2.0, 4.0).length();

fn run() {
    let _val = LEN; // 5.0
    let _unit_len = Quaternion::IDENTITY.length(); // 1.0
}
```

## normalize

[仕様を見る](../../docs/System.Numerics/Quaternion.md#normalize)

```rust
use dotrs::System::Numerics::Quaternion;

const UNIT: Quaternion = Quaternion::new(0.0, 3.0, 0.0, 4.0).normalize();

fn run() {
    let _y = UNIT.y; // 0.6
    let _w = UNIT.w; // 0.8
    let _nan_q = Quaternion::ZERO.normalize(); // 全成分が NaN
}
```

## try_normalize

[仕様を見る](../../docs/System.Numerics/Quaternion.md#try_normalize)

```rust
use dotrs::System::Numerics::Quaternion;

fn run() {
    let _none = Quaternion::ZERO.try_normalize(); // None（パニックしない）

    if let Some(q) = Quaternion::new(0.0, 3.0, 0.0, 4.0).try_normalize() {
        let _len = q.length(); // ≈ 1.0
    }
}
```

## conjugate

[仕様を見る](../../docs/System.Numerics/Quaternion.md#conjugate)

```rust
use dotrs::System::Numerics::Quaternion;

const C: Quaternion = Quaternion::new(1.0, -2.0, 3.0, 4.0).conjugate();

fn run() {
    let _eq = C == Quaternion::new(-1.0, 2.0, -3.0, 4.0); // true
}
```

## inverse

[仕様を見る](../../docs/System.Numerics/Quaternion.md#inverse)

```rust
use dotrs::System::Numerics::{Quaternion, Vector3};
use dotrs::System::MathF;

fn run() {
    let q = Quaternion::create_from_axis_angle(Vector3::UNIT_Y, MathF::FRAC_PI_2);
    let q_inv = q.inverse();
    let _back = q * q_inv; // ≈ Quaternion::IDENTITY
    let _div = (q * q_inv) / q_inv; // ≈ q
}
```

## try_inverse

[仕様を見る](../../docs/System.Numerics/Quaternion.md#try_inverse)

```rust
use dotrs::System::Numerics::Quaternion;

fn run() {
    let _none = Quaternion::ZERO.try_inverse(); // None（パニックしない）

    let a = Quaternion::new(0.0, 0.0, 0.0, 2.0);
    if let Some(inv_a) = a.try_inverse() {
        let _prod = a * inv_a; // Quaternion::IDENTITY
    }
}
```

## create_from_axis_angle

[仕様を見る](../../docs/System.Numerics/Quaternion.md#create_from_axis_angle)

```rust
use dotrs::System::Numerics::{Quaternion, Vector3};
use dotrs::System::MathF;

fn run() {
    let q = Quaternion::create_from_axis_angle(Vector3::UNIT_Y, MathF::FRAC_PI_2);
    let _rotated = Vector3::UNIT_X.transform_quat(q); // ≈ (0.0, 0.0, -1.0)
}
```

## create_from_yaw_pitch_roll

[仕様を見る](../../docs/System.Numerics/Quaternion.md#create_from_yaw_pitch_roll)

```rust
use dotrs::System::Numerics::{Quaternion, Vector3};

fn run() {
    let q = Quaternion::create_from_yaw_pitch_roll(0.5, -0.3, 0.2).normalize();
    let _forward = Vector3::new(0.0, 0.0, -1.0).transform_quat(q);
}
```

## create_from_rotation_matrix

[仕様を見る](../../docs/System.Numerics/Quaternion.md#create_from_rotation_matrix)

```rust
use dotrs::System::Numerics::{Matrix4x4, Quaternion, Vector3};
use dotrs::System::MathF;

fn run() {
    let orig = Quaternion::create_from_axis_angle(Vector3::UNIT_Z, MathF::FRAC_PI_2);
    let mat = Matrix4x4::create_from_quaternion(orig);
    let restored = Quaternion::create_from_rotation_matrix(mat);
    let _same_rot = MathF::abs(orig.dot(restored)); // ≈ 1.0
}
```

## slerp

[仕様を見る](../../docs/System.Numerics/Quaternion.md#slerp)

```rust
use dotrs::System::Numerics::{Quaternion, Vector3};
use dotrs::System::MathF;

fn run() {
    let qy = Quaternion::create_from_axis_angle(Vector3::UNIT_Y, MathF::FRAC_PI_2);
    let mid = Quaternion::slerp(Quaternion::IDENTITY, qy, 0.5);
    let expected = Quaternion::create_from_axis_angle(Vector3::UNIT_Y, MathF::FRAC_PI_4);
    let _same_rot = MathF::abs(mid.dot(expected)); // ≈ 1.0
}
```

## lerp

[仕様を見る](../../docs/System.Numerics/Quaternion.md#lerp)

```rust
use dotrs::System::Numerics::{Quaternion, Vector3};
use dotrs::System::MathF;

fn run() {
    let qy = Quaternion::create_from_axis_angle(Vector3::UNIT_Y, MathF::FRAC_PI_2);
    let start = Quaternion::lerp(Quaternion::IDENTITY, qy, 0.0);
    let _same_start = MathF::abs(start.dot(Quaternion::IDENTITY)); // ≈ 1.0

    let mid = Quaternion::lerp(Quaternion::IDENTITY, qy, 0.5);
    let _unit_len = mid.length(); // ≈ 1.0（内部で正規化される）
}
```

## concatenate

[仕様を見る](../../docs/System.Numerics/Quaternion.md#concatenate)

```rust
use dotrs::System::Numerics::{Quaternion, Vector3};
use dotrs::System::MathF;

const Q_CONST: Quaternion = Quaternion::concatenate(Quaternion::IDENTITY, Quaternion::IDENTITY);

fn run() {
    let qx = Quaternion::create_from_axis_angle(Vector3::UNIT_X, MathF::FRAC_PI_2);
    let qy = Quaternion::create_from_axis_angle(Vector3::UNIT_Y, MathF::FRAC_PI_2);

    // concatenate(qx, qy) は「qx の後に qy を適用」（= qy * qx）
    let qc = Quaternion::concatenate(qx, qy);
    let _step_by_step = Vector3::UNIT_Y.transform_quat(qx).transform_quat(qy);
    let _combined = Vector3::UNIT_Y.transform_quat(qc); // _step_by_step と一致
    let _id = Q_CONST.is_identity(); // true
}
```
