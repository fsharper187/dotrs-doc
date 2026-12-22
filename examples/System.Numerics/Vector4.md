[サンプル集トップ](../index.md) > [System.Numerics](./index.md) > Vector4 ｜ [仕様リファレンスへ戻る](../../docs/System.Numerics/Vector4.md)

# Vector4 コード例

`Vector4` は `dotrs::prelude` に含まれないため、`Cargo.toml` で `numerics` Feature を有効にしたうえで `use dotrs::System::Numerics::Vector4;` を明示記述します。

## new

[仕様を見る](../../docs/System.Numerics/Vector4.md#new)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

const WHITE: Vector4 = Vector4::ONE;
const CORAL: Vector4 = Vector4::new(1.0, 0.5, 0.31, 1.0);

fn build_vector4_example() {
    let custom = Vector4::new(1.0, 2.0, 3.0, 4.0);
    Console::write_line(&format!(
        "WHITE=({}, {}, {}, {}), CORAL=({}, {}, {}, {}), custom=({}, {}, {}, {})",
        WHITE.x, WHITE.y, WHITE.z, WHITE.w,
        CORAL.x, CORAL.y, CORAL.z, CORAL.w,
        custom.x, custom.y, custom.z, custom.w
    ));
}
```

## from_vec2

[仕様を見る](../../docs/System.Numerics/Vector4.md#from_vec2)

```rust
use dotrs::System::Numerics::{Vector2, Vector4};
use dotrs::prelude::*;

fn from_vec2_example() {
    let uv = Vector2::new(0.25, 0.75);
    let packed = Vector4::from_vec2(uv, 1.0, 0.5);
    Console::write_line(&format!(
        "packed = ({}, {}, {}, {})",
        packed.x, packed.y, packed.z, packed.w
    ));
}
```

## from_vec3

[仕様を見る](../../docs/System.Numerics/Vector4.md#from_vec3)

```rust
use dotrs::System::Numerics::{Vector3, Vector4};
use dotrs::prelude::*;

fn from_vec3_example() {
    let pos = Vector3::new(1.0, 2.0, 3.0);
    let point = Vector4::from_vec3(pos, 1.0);
    let direction = Vector4::from_vec3(pos, 0.0);
    Console::write_line(&format!(
        "point w={}, direction w={}",
        point.w, direction.w
    ));
}
```

## splat

[仕様を見る](../../docs/System.Numerics/Vector4.md#splat)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

const HALF: Vector4 = Vector4::splat(0.5);

fn splat_example() {
    let scaled = 2.0 * HALF;
    Console::write_line(&format!("scaled == ONE: {}", scaled == Vector4::ONE));
}
```

## get

[仕様を見る](../../docs/System.Numerics/Vector4.md#get)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn read_components_safely() {
    let v = Vector4::new(10.0, 20.0, 30.0, 40.0);
    for idx in 0..5 {
        match v.get(idx) {
            Some(value) => Console::write_line(&format!("成分 {idx} = {value}")),
            None => Console::write_line(&format!("成分 {idx} は範囲外です")),
        }
    }
}
```

## to_array

[仕様を見る](../../docs/System.Numerics/Vector4.md#to_array)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn export_to_array() {
    let v = Vector4::new(1.0, 2.0, 3.0, 4.0);
    let [x, y, z, w]: [f32; 4] = v.to_array();
    Console::write_line(&format!("配列展開: x={x}, y={y}, z={z}, w={w}"));
}
```

## from_array

[仕様を見る](../../docs/System.Numerics/Vector4.md#from_array)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

const BASIS_W: Vector4 = Vector4::from_array([0.0, 0.0, 0.0, 1.0]);

fn import_from_array() {
    let v = Vector4::from_array([5.0, 6.0, 7.0, 8.0]);
    Console::write_line(&format!(
        "BASIS_W == UNIT_W: {}, v=({}, {}, {}, {})",
        BASIS_W == Vector4::UNIT_W,
        v.x, v.y, v.z, v.w
    ));
}
```

## try_from_slice

[仕様を見る](../../docs/System.Numerics/Vector4.md#try_from_slice)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn build_from_slices() {
    let sufficient = [1.0_f32, 2.0, 3.0, 4.0, 99.0];
    let too_short = [1.0_f32, 2.0, 3.0];

    match Vector4::try_from_slice(&sufficient) {
        Some(v) => Console::write_line(&format!(
            "先頭4要素を採用: ({}, {}, {}, {})",
            v.x, v.y, v.z, v.w
        )),
        None => Console::write_line("要素数が不足しています"),
    }
    if Vector4::try_from_slice(&too_short).is_none() {
        Console::write_line("長さ 3 のスライスは安全に None を返します");
    }
}
```

## dot

[仕様を見る](../../docs/System.Numerics/Vector4.md#dot)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn dot_product_example() {
    let v = Vector4::new(1.0, 2.0, 3.0, 4.0);
    let sum = v.dot(Vector4::ONE);
    Console::write_line(&format!("dot(v, ONE) = {sum}"));
}
```

## length_squared

[仕様を見る](../../docs/System.Numerics/Vector4.md#length_squared)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn length_squared_example() {
    let v = Vector4::new(1.0, 2.0, 2.0, 4.0);
    Console::write_line(&format!("length_squared = {}", v.length_squared()));
}
```

## length

[仕様を見る](../../docs/System.Numerics/Vector4.md#length)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn length_example() {
    let v = Vector4::new(1.0, 2.0, 2.0, 4.0);
    Console::write_line(&format!("length = {}", v.length()));
}
```

## distance_squared

[仕様を見る](../../docs/System.Numerics/Vector4.md#distance_squared)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn distance_squared_example() {
    let a = Vector4::new(1.0, 2.0, 3.0, 4.0);
    let b = Vector4::new(3.0, 4.0, 5.0, 6.0);
    Console::write_line(&format!("distance_squared = {}", a.distance_squared(b)));
}
```

## distance

[仕様を見る](../../docs/System.Numerics/Vector4.md#distance)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn distance_example() {
    let a = Vector4::new(1.0, 2.0, 3.0, 4.0);
    let b = Vector4::new(3.0, 4.0, 5.0, 6.0);
    Console::write_line(&format!("distance = {}", a.distance(b)));
}
```

## normalize

[仕様を見る](../../docs/System.Numerics/Vector4.md#normalize)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn normalize_example() {
    let unit = Vector4::new(1.0, 2.0, 2.0, 4.0).normalize();
    let zero_norm = Vector4::ZERO.normalize();
    Console::write_line(&format!(
        "unit=({}, {}, {}, {}), len={}, zero_is_nan={}",
        unit.x, unit.y, unit.z, unit.w,
        unit.length(),
        zero_norm.x.is_nan()
    ));
}
```

## try_normalize

[仕様を見る](../../docs/System.Numerics/Vector4.md#try_normalize)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn safe_normalize_example() {
    let candidates = [
        Vector4::new(1.0, 2.0, 2.0, 4.0),
        Vector4::ZERO,
        Vector4::new(f32::MAX, f32::MAX, 0.0, 0.0),
    ];
    for candidate in candidates {
        match candidate.try_normalize() {
            Some(u) => Console::write_line(&format!(
                "正規化成功: ({}, {}, {}, {})",
                u.x, u.y, u.z, u.w
            )),
            None => Console::write_line("正規化不可のため None を返しました"),
        }
    }
}
```

## min

[仕様を見る](../../docs/System.Numerics/Vector4.md#min)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn min_example() {
    let a = Vector4::new(1.0, 5.0, -2.0, 8.0);
    let b = Vector4::new(3.0, 2.0, 4.0, 6.0);
    let lo = a.min(b);
    Console::write_line(&format!("min = ({}, {}, {}, {})", lo.x, lo.y, lo.z, lo.w));
}
```

## max

[仕様を見る](../../docs/System.Numerics/Vector4.md#max)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn max_example() {
    let a = Vector4::new(1.0, 5.0, -2.0, 8.0);
    let b = Vector4::new(3.0, 2.0, 4.0, 6.0);
    let hi = a.max(b);
    Console::write_line(&format!("max = ({}, {}, {}, {})", hi.x, hi.y, hi.z, hi.w));
}
```

## clamp

[仕様を見る](../../docs/System.Numerics/Vector4.md#clamp)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn clamp_example() {
    let v = Vector4::new(-0.2, 0.4, 1.3, 0.8);
    let rgba = v.clamp(Vector4::ZERO, Vector4::ONE);
    let inverted = Vector4::splat(2.0).clamp(Vector4::splat(3.0), Vector4::splat(1.0));
    Console::write_line(&format!(
        "rgba=({}, {}, {}, {}), min>max時=({}, {}, {}, {})",
        rgba.x, rgba.y, rgba.z, rgba.w,
        inverted.x, inverted.y, inverted.z, inverted.w
    ));
}
```

## lerp

[仕様を見る](../../docs/System.Numerics/Vector4.md#lerp)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn lerp_example() {
    let black = Vector4::new(0.0, 0.0, 0.0, 1.0);
    let white = Vector4::ONE;
    let gray = black.lerp(white, 0.5);
    Console::write_line(&format!(
        "gray = ({}, {}, {}, {})",
        gray.x, gray.y, gray.z, gray.w
    ));
}
```

## abs

[仕様を見る](../../docs/System.Numerics/Vector4.md#abs)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn abs_example() {
    let v = Vector4::new(-1.0, 4.0, -9.0, -16.0).abs();
    Console::write_line(&format!("abs = ({}, {}, {}, {})", v.x, v.y, v.z, v.w));
}
```

## sqrt

[仕様を見る](../../docs/System.Numerics/Vector4.md#sqrt)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn sqrt_example() {
    let roots = Vector4::new(1.0, 4.0, 9.0, 16.0).sqrt();
    Console::write_line(&format!(
        "sqrt = ({}, {}, {}, {})",
        roots.x, roots.y, roots.z, roots.w
    ));
}
```

## fma

[仕様を見る](../../docs/System.Numerics/Vector4.md#fma)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn fma_example() {
    let left = Vector4::new(2.0, 3.0, 4.0, 5.0);
    let right = Vector4::new(5.0, 6.0, 7.0, 8.0);
    let addend = Vector4::new(1.0, -1.0, 0.5, -2.0);
    let result = Vector4::fma(left, right, addend);
    Console::write_line(&format!(
        "fma = ({}, {}, {}, {})",
        result.x, result.y, result.z, result.w
    ));
}
```

## multiply_add_estimate

[仕様を見る](../../docs/System.Numerics/Vector4.md#multiply_add_estimate)

```rust
use dotrs::System::Numerics::Vector4;
use dotrs::prelude::*;

fn multiply_add_estimate_example() {
    let result = Vector4::multiply_add_estimate(
        Vector4::ONE,
        Vector4::splat(2.0),
        Vector4::splat(3.0),
    );
    Console::write_line(&format!(
        "multiply_add_estimate = ({}, {}, {}, {})",
        result.x, result.y, result.z, result.w
    ));
}
```

## transform_mat4x4

[仕様を見る](../../docs/System.Numerics/Vector4.md#transform_mat4x4)

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector3, Vector4};
use dotrs::prelude::*;

fn transform_homogeneous_example() {
    let shift = Matrix4x4::create_translation(Vector3::new(10.0, 20.0, 30.0));
    let moved_pt = Vector4::new(1.0, 2.0, 3.0, 1.0).transform_mat4x4(shift);
    let moved_dir = Vector4::new(1.0, 2.0, 3.0, 0.0).transform_mat4x4(shift);

    Console::write_line(&format!(
        "点=({}, {}, {}, {}), 方向=({}, {}, {}, {})",
        moved_pt.x, moved_pt.y, moved_pt.z, moved_pt.w,
        moved_dir.x, moved_dir.y, moved_dir.z, moved_dir.w
    ));
}
```

## transform_quat

[仕様を見る](../../docs/System.Numerics/Vector4.md#transform_quat)

```rust
use dotrs::System::MathF;
use dotrs::System::Numerics::{Quaternion, Vector3, Vector4};
use dotrs::prelude::*;

fn rotate_keeping_w_example() {
    let q = Quaternion::create_from_axis_angle(Vector3::UNIT_Y, MathF::FRAC_PI_2);
    let rotated = Vector4::new(1.0, 0.0, 0.0, 7.0).transform_quat(q);
    Console::write_line(&format!(
        "rotated = ({}, {}, {}, w={})",
        rotated.x, rotated.y, rotated.z, rotated.w
    ));
}
```
