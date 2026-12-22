[サンプル集トップ](../index.md) > [System.Numerics](./index.md) > Vector3 ｜ [仕様リファレンスへ戻る](../../docs/System.Numerics/Vector3.md)

# Vector3 コード例

`Vector3` は `dotrs::prelude` に含まれないため、`Cargo.toml` で `numerics` Feature を有効にしたうえで `use dotrs::System::Numerics::Vector3;` を明示記述します。

## new

[仕様を見る](../../docs/System.Numerics/Vector3.md#new)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

const ORIGIN: Vector3 = Vector3::ZERO;
const TARGET: Vector3 = Vector3::new(3.0, 4.0, 5.0);

fn build_vector3_example() {
    let custom = Vector3::new(1.5, -2.0, 0.25);
    Console::write_line(&format!(
        "ORIGIN=({}, {}, {}), TARGET=({}, {}, {}), custom=({}, {}, {})",
        ORIGIN.x, ORIGIN.y, ORIGIN.z,
        TARGET.x, TARGET.y, TARGET.z,
        custom.x, custom.y, custom.z
    ));
}
```

## splat

[仕様を見る](../../docs/System.Numerics/Vector3.md#splat)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

const HALF: Vector3 = Vector3::splat(0.5);

fn splat_example() {
    let doubled = HALF * 2.0;
    Console::write_line(&format!("doubled == ONE: {}", doubled == Vector3::ONE));
}
```

## get

[仕様を見る](../../docs/System.Numerics/Vector3.md#get)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn read_components_safely() {
    let v = Vector3::new(10.0, 20.0, 30.0);
    for idx in 0..4 {
        match v.get(idx) {
            Some(value) => Console::write_line(&format!("成分 {idx} = {value}")),
            None => Console::write_line(&format!("成分 {idx} は範囲外です")),
        }
    }
}
```

## to_array

[仕様を見る](../../docs/System.Numerics/Vector3.md#to_array)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn export_to_array() {
    let v = Vector3::new(2.0, 4.0, 6.0);
    let [x, y, z]: [f32; 3] = v.to_array();
    Console::write_line(&format!("配列展開: x={x}, y={y}, z={z}"));
}
```

## from_array

[仕様を見る](../../docs/System.Numerics/Vector3.md#from_array)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

const BASIS_Z: Vector3 = Vector3::from_array([0.0, 0.0, 1.0]);

fn import_from_array() {
    let restored = Vector3::from_array([7.0, 8.0, 9.0]);
    Console::write_line(&format!(
        "BASIS_Z == UNIT_Z: {}, restored=({}, {}, {})",
        BASIS_Z == Vector3::UNIT_Z,
        restored.x, restored.y, restored.z
    ));
}
```

## try_from_slice

[仕様を見る](../../docs/System.Numerics/Vector3.md#try_from_slice)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn build_from_slices() {
    let sufficient = [1.0_f32, 2.0, 3.0, 99.0];
    let too_short = [1.0_f32, 2.0];

    match Vector3::try_from_slice(&sufficient) {
        Some(v) => Console::write_line(&format!("先頭3要素を採用: ({}, {}, {})", v.x, v.y, v.z)),
        None => Console::write_line("要素数が不足しています"),
    }
    if Vector3::try_from_slice(&too_short).is_none() {
        Console::write_line("長さ 2 のスライスは安全に None を返します");
    }
}
```

## dot

[仕様を見る](../../docs/System.Numerics/Vector3.md#dot)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn dot_product_example() {
    let ortho = Vector3::UNIT_X.dot(Vector3::UNIT_Y);
    let align = Vector3::new(1.0, 2.0, 3.0).dot(Vector3::new(4.0, 5.0, 6.0));
    Console::write_line(&format!("直交内積={ortho}, 一般内積={align}"));
}
```

## cross

[仕様を見る](../../docs/System.Numerics/Vector3.md#cross)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn cross_product_example() {
    let z = Vector3::UNIT_X.cross(Vector3::UNIT_Y);
    let c = Vector3::new(1.0, 2.0, 3.0).cross(Vector3::new(4.0, 5.0, 6.0));
    Console::write_line(&format!(
        "X×Y == UNIT_Z: {}, c=({}, {}, {})",
        z == Vector3::UNIT_Z,
        c.x, c.y, c.z
    ));
}
```

## length_squared

[仕様を見る](../../docs/System.Numerics/Vector3.md#length_squared)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn compare_distance_without_sqrt() {
    let a = Vector3::new(2.0, 3.0, 6.0);
    let b = Vector3::new(1.0, 2.0, 2.0);
    let longer = a.length_squared() > b.length_squared();
    Console::write_line(&format!(
        "a^2={}, b^2={}, aの方が長い={longer}",
        a.length_squared(),
        b.length_squared()
    ));
}
```

## length

[仕様を見る](../../docs/System.Numerics/Vector3.md#length)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn vector_length_example() {
    let v = Vector3::new(2.0, 3.0, 6.0);
    Console::write_line(&format!("length = {}", v.length()));
}
```

## distance_squared

[仕様を見る](../../docs/System.Numerics/Vector3.md#distance_squared)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn check_within_radius(point: Vector3, center: Vector3, radius: f32) -> bool {
    point.distance_squared(center) <= radius * radius
}

fn distance_squared_example() {
    let a = Vector3::new(1.0, 2.0, 3.0);
    let b = Vector3::new(4.0, 6.0, 3.0);
    let inside = check_within_radius(a, b, 5.0);
    Console::write_line(&format!("d^2={}, 半径5以内={inside}", a.distance_squared(b)));
}
```

## distance

[仕様を見る](../../docs/System.Numerics/Vector3.md#distance)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn distance_example() {
    let a = Vector3::new(1.0, 2.0, 3.0);
    let b = Vector3::new(4.0, 6.0, 3.0);
    Console::write_line(&format!("distance = {}", a.distance(b)));
}
```

## normalize

[仕様を見る](../../docs/System.Numerics/Vector3.md#normalize)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn normalize_example() {
    let unit = Vector3::new(2.0, 3.0, 6.0).normalize();
    let zero_norm = Vector3::ZERO.normalize();
    Console::write_line(&format!(
        "unit=({}, {}, {}), len={}, zero_is_nan={}",
        unit.x, unit.y, unit.z,
        unit.length(),
        zero_norm.x.is_nan()
    ));
}
```

## try_normalize

[仕様を見る](../../docs/System.Numerics/Vector3.md#try_normalize)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn safe_normalize_example() {
    let candidates = [
        Vector3::new(2.0, 3.0, 6.0),
        Vector3::ZERO,
        Vector3::new(f32::MAX, f32::MAX, 0.0),
    ];
    for candidate in candidates {
        match candidate.try_normalize() {
            Some(u) => Console::write_line(&format!("正規化成功: ({}, {}, {})", u.x, u.y, u.z)),
            None => Console::write_line("正規化不可のため None を返しました"),
        }
    }
}
```

## reflect

[仕様を見る](../../docs/System.Numerics/Vector3.md#reflect)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn reflect_example() {
    let incident = Vector3::new(1.0, -1.0, 0.0);
    let reflected = incident.reflect(Vector3::UNIT_Y);
    Console::write_line(&format!(
        "reflected = ({}, {}, {})",
        reflected.x, reflected.y, reflected.z
    ));
}
```

## min

[仕様を見る](../../docs/System.Numerics/Vector3.md#min)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn min_example() {
    let a = Vector3::new(1.0, 5.0, -2.0);
    let b = Vector3::new(3.0, 2.0, 4.0);
    let lo = a.min(b);
    Console::write_line(&format!("min = ({}, {}, {})", lo.x, lo.y, lo.z));
}
```

## max

[仕様を見る](../../docs/System.Numerics/Vector3.md#max)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn max_example() {
    let a = Vector3::new(1.0, 5.0, -2.0);
    let b = Vector3::new(3.0, 2.0, 4.0);
    let hi = a.max(b);
    Console::write_line(&format!("max = ({}, {}, {})", hi.x, hi.y, hi.z));
}
```

## clamp

[仕様を見る](../../docs/System.Numerics/Vector3.md#clamp)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn clamp_example() {
    let v = Vector3::new(1.0, 2.0, 3.0);
    let clamped = v.clamp(Vector3::splat(1.5), Vector3::splat(2.5));
    let inverted = Vector3::splat(2.0).clamp(Vector3::splat(3.0), Vector3::splat(1.0));
    Console::write_line(&format!(
        "clamped=({}, {}, {}), min>max時=({}, {}, {})",
        clamped.x, clamped.y, clamped.z,
        inverted.x, inverted.y, inverted.z
    ));
}
```

## lerp

[仕様を見る](../../docs/System.Numerics/Vector3.md#lerp)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn lerp_example() {
    let mid = Vector3::ZERO.lerp(Vector3::splat(10.0), 0.25);
    let extra = Vector3::ZERO.lerp(Vector3::splat(10.0), 1.5);
    Console::write_line(&format!(
        "t=0.25: ({}, {}, {}), 外挿 t=1.5: ({}, {}, {})",
        mid.x, mid.y, mid.z,
        extra.x, extra.y, extra.z
    ));
}
```

## abs

[仕様を見る](../../docs/System.Numerics/Vector3.md#abs)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn abs_example() {
    let v = Vector3::new(-4.0, 0.0, -9.0).abs();
    Console::write_line(&format!("abs = ({}, {}, {})", v.x, v.y, v.z));
}
```

## sqrt

[仕様を見る](../../docs/System.Numerics/Vector3.md#sqrt)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn sqrt_example() {
    let roots = Vector3::new(-4.0, 9.0, 16.0).abs().sqrt();
    Console::write_line(&format!("sqrt = ({}, {}, {})", roots.x, roots.y, roots.z));
}
```

## fma

[仕様を見る](../../docs/System.Numerics/Vector3.md#fma)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn fma_example() {
    let left = Vector3::new(2.0, 3.0, 4.0);
    let right = Vector3::new(5.0, 6.0, 7.0);
    let addend = Vector3::new(1.0, -1.0, 0.5);
    let result = Vector3::fma(left, right, addend);
    Console::write_line(&format!("fma = ({}, {}, {})", result.x, result.y, result.z));
}
```

## multiply_add_estimate

[仕様を見る](../../docs/System.Numerics/Vector3.md#multiply_add_estimate)

```rust
use dotrs::System::Numerics::Vector3;
use dotrs::prelude::*;

fn multiply_add_estimate_example() {
    let left = Vector3::new(2.0, 3.0, 4.0);
    let right = Vector3::new(5.0, 6.0, 7.0);
    let addend = Vector3::new(1.0, -1.0, 0.5);
    let result = Vector3::multiply_add_estimate(left, right, addend);
    Console::write_line(&format!(
        "multiply_add_estimate = ({}, {}, {})",
        result.x, result.y, result.z
    ));
}
```

## transform_mat4x4

[仕様を見る](../../docs/System.Numerics/Vector3.md#transform_mat4x4)

```rust
use dotrs::System::MathF;
use dotrs::System::Numerics::{Matrix4x4, Vector3};
use dotrs::prelude::*;

fn transform_point_example() {
    let shift = Matrix4x4::create_translation(Vector3::new(10.0, 20.0, 30.0));
    let moved = Vector3::new(1.0, 2.0, 3.0).transform_mat4x4(shift);

    let rot_y = Matrix4x4::create_rotation_y(MathF::FRAC_PI_2);
    let rotated = Vector3::UNIT_X.transform_mat4x4(rot_y);

    Console::write_line(&format!(
        "moved=({}, {}, {}), rotated=({}, {}, {})",
        moved.x, moved.y, moved.z,
        rotated.x, rotated.y, rotated.z
    ));
}
```

## transform_normal_mat4x4

[仕様を見る](../../docs/System.Numerics/Vector3.md#transform_normal_mat4x4)

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector3};
use dotrs::prelude::*;

fn transform_normal_example() {
    let shift = Matrix4x4::create_translation(Vector3::new(10.0, 20.0, 30.0));
    let dir = Vector3::new(1.0, 2.0, 3.0).transform_normal_mat4x4(shift);
    Console::write_line(&format!(
        "平行移動の影響を受けない方向: ({}, {}, {})",
        dir.x, dir.y, dir.z
    ));
}
```

## transform_quat

[仕様を見る](../../docs/System.Numerics/Vector3.md#transform_quat)

```rust
use dotrs::System::MathF;
use dotrs::System::Numerics::{Quaternion, Vector3};
use dotrs::prelude::*;

fn rotate_with_quaternion_example() {
    let q = Quaternion::create_from_axis_angle(Vector3::UNIT_Y, MathF::FRAC_PI_2);
    let rotated = Vector3::UNIT_X.transform_quat(q);
    Console::write_line(&format!(
        "rotated = ({}, {}, {})",
        rotated.x, rotated.y, rotated.z
    ));
}
```
