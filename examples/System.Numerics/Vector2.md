[サンプル集トップ](../index.md) > [System.Numerics](./index.md) > Vector2 ｜ [仕様リファレンスへ戻る](../../docs/System.Numerics/Vector2.md)

# Vector2 コード例

全コード例は `#![no_std]` + `alloc` 環境および Cargo Feature `numerics` 有効化を前提としています。`Vector2` / `MathF` 等は `dotrs::prelude` に含まれないため、明示的に `use dotrs::System::Numerics::...;` を記述します。

## new

[仕様を見る](../../docs/System.Numerics/Vector2.md#new)

```rust
use dotrs::System::Numerics::Vector2;

const ORIGIN_OFFSET: Vector2 = Vector2::new(3.0, 4.0);

fn run() {
    let v = ORIGIN_OFFSET;
    let _x = v.x; // 3.0
    let _y = v.y; // 4.0
    let _sum = v + Vector2::UNIT_X; // Vector2 { x: 4.0, y: 4.0 }
}
```

## splat

[仕様を見る](../../docs/System.Numerics/Vector2.md#splat)

```rust
use dotrs::System::Numerics::Vector2;

const TWO: Vector2 = Vector2::splat(2.0);

fn run() {
    let _same_as_one = Vector2::splat(1.0) == Vector2::ONE; // true
    let _scaled = TWO * 3.0; // Vector2 { x: 6.0, y: 6.0 }
    let _left_mul = 3.0 * TWO; // Vector2 { x: 6.0, y: 6.0 }
}
```

## get

[仕様を見る](../../docs/System.Numerics/Vector2.md#get)

```rust
use dotrs::System::Numerics::Vector2;

fn run() {
    let v = Vector2::new(3.0, 4.0);
    let _x = v.get(0); // Some(3.0)
    let _y = v.get(1); // Some(4.0)
    let _out_of_bounds = v.get(2); // None（パニックしない）

    if let Some(comp) = v.get(1) {
        let _doubled = comp * 2.0; // 8.0
    }
}
```

## to_array

[仕様を見る](../../docs/System.Numerics/Vector2.md#to_array)

```rust
use dotrs::System::Numerics::Vector2;

const ARR: [f32; 2] = Vector2::new(5.0, 6.0).to_array();

fn run() {
    let [x, y] = ARR;
    let _sum = x + y; // 11.0
}
```

## from_array

[仕様を見る](../../docs/System.Numerics/Vector2.md#from_array)

```rust
use dotrs::System::Numerics::Vector2;

const V: Vector2 = Vector2::from_array([7.0, 8.0]);

fn run() {
    let _eq = V == Vector2::new(7.0, 8.0); // true
    let _roundtrip = Vector2::from_array(V.to_array()) == V; // true
}
```

## try_from_slice

[仕様を見る](../../docs/System.Numerics/Vector2.md#try_from_slice)

```rust
use dotrs::System::Numerics::Vector2;

fn run() {
    let pair: [f32; 2] = [7.0, 8.0];
    let longer: [f32; 3] = [1.0, 2.0, 99.0];
    let short: [f32; 1] = [7.0];

    let _ok = Vector2::try_from_slice(&pair); // Some(Vector2 { x: 7.0, y: 8.0 })
    let _prefix = Vector2::try_from_slice(&longer); // Some(Vector2 { x: 1.0, y: 2.0 })
    let _none = Vector2::try_from_slice(&short); // None（パニックしない）

    if let Some(v) = Vector2::try_from_slice(&pair) {
        let _len = v.length();
    }
}
```

## dot

[仕様を見る](../../docs/System.Numerics/Vector2.md#dot)

```rust
use dotrs::System::Numerics::Vector2;

const ORTHO: f32 = Vector2::UNIT_X.dot(Vector2::UNIT_Y);

fn run() {
    let a = Vector2::new(3.0, 4.0);
    let b = Vector2::new(2.0, -1.0);
    let _ortho = ORTHO; // 0.0
    let _d = a.dot(b); // 2.0
}
```

## length_squared

[仕様を見る](../../docs/System.Numerics/Vector2.md#length_squared)

```rust
use dotrs::System::Numerics::Vector2;

const LEN_SQ: f32 = Vector2::new(3.0, 4.0).length_squared();

fn run() {
    let _sq = LEN_SQ; // 25.0
    let _is_longer = Vector2::new(4.0, 4.0).length_squared() > LEN_SQ; // true
}
```

## length

[仕様を見る](../../docs/System.Numerics/Vector2.md#length)

```rust
use dotrs::System::Numerics::Vector2;

const LEN: f32 = Vector2::new(3.0, 4.0).length();

fn run() {
    let _len = LEN; // 5.0
    let _zero_len = Vector2::ZERO.length(); // 0.0
}
```

## distance_squared

[仕様を見る](../../docs/System.Numerics/Vector2.md#distance_squared)

```rust
use dotrs::System::Numerics::Vector2;

fn run() {
    let a = Vector2::new(3.0, 4.0);
    let b = Vector2::new(6.0, 8.0);
    let _dist_sq = a.distance_squared(b); // 25.0
}
```

## distance

[仕様を見る](../../docs/System.Numerics/Vector2.md#distance)

```rust
use dotrs::System::Numerics::Vector2;

fn run() {
    let a = Vector2::new(3.0, 4.0);
    let b = Vector2::new(6.0, 8.0);
    let _dist = a.distance(b); // 5.0
    let _from_origin = a.distance(Vector2::ZERO); // 5.0
}
```

## normalize

[仕様を見る](../../docs/System.Numerics/Vector2.md#normalize)

```rust
use dotrs::System::Numerics::Vector2;

fn run() {
    let unit = Vector2::new(3.0, 4.0).normalize(); // Vector2 { x: 0.6, y: 0.8 }
    let _len = unit.length(); // 1.0 付近

    let nan_vec = Vector2::ZERO.normalize(); // 各成分が NaN
    let _is_nan = nan_vec.x.is_nan() && nan_vec.y.is_nan(); // true
}
```

## try_normalize

[仕様を見る](../../docs/System.Numerics/Vector2.md#try_normalize)

```rust
use dotrs::System::Numerics::Vector2;

fn run() {
    let _zero = Vector2::ZERO.try_normalize(); // None
    let _inf = Vector2::new(f32::INFINITY, 1.0).try_normalize(); // None

    if let Some(unit) = Vector2::new(3.0, 4.0).try_normalize() {
        let _x = unit.x; // 0.6
        let _y = unit.y; // 0.8
    }
}
```

## reflect

[仕様を見る](../../docs/System.Numerics/Vector2.md#reflect)

```rust
use dotrs::System::Numerics::Vector2;

fn run() {
    let incoming = Vector2::new(1.0, -1.0);
    let _bounced = incoming.reflect(Vector2::UNIT_Y); // Vector2 { x: 1.0, y: 1.0 }
    let _parallel = Vector2::UNIT_X.reflect(Vector2::UNIT_Y); // Vector2 { x: 1.0, y: 0.0 }
}
```

## min

[仕様を見る](../../docs/System.Numerics/Vector2.md#min)

```rust
use dotrs::System::Numerics::Vector2;

fn run() {
    let a = Vector2::new(1.0, 5.0);
    let b = Vector2::new(3.0, 2.0);
    let _m = a.min(b); // Vector2 { x: 1.0, y: 2.0 }
}
```

## max

[仕様を見る](../../docs/System.Numerics/Vector2.md#max)

```rust
use dotrs::System::Numerics::Vector2;

fn run() {
    let a = Vector2::new(1.0, 5.0);
    let b = Vector2::new(3.0, 2.0);
    let _m = a.max(b); // Vector2 { x: 3.0, y: 5.0 }
}
```

## clamp

[仕様を見る](../../docs/System.Numerics/Vector2.md#clamp)

```rust
use dotrs::System::Numerics::Vector2;

fn run() {
    let v = Vector2::new(-1.0, 10.0);
    let _clamped = v.clamp(Vector2::ZERO, Vector2::splat(5.0)); // Vector2 { x: 0.0, y: 5.0 }
}
```

## lerp

[仕様を見る](../../docs/System.Numerics/Vector2.md#lerp)

```rust
use dotrs::System::Numerics::Vector2;

fn run() {
    let start = Vector2::ZERO;
    let end = Vector2::new(10.0, 20.0);
    let _mid = start.lerp(end, 0.25); // Vector2 { x: 2.5, y: 5.0 }
    let _extrap = start.lerp(end, 1.5); // Vector2 { x: 15.0, y: 30.0 }
}
```

## abs

[仕様を見る](../../docs/System.Numerics/Vector2.md#abs)

```rust
use dotrs::System::Numerics::Vector2;

fn run() {
    let v = Vector2::new(-3.0, -4.0);
    let _positive = v.abs(); // Vector2 { x: 3.0, y: 4.0 }
    let _neg_zero = Vector2::new(-0.0, 0.0).abs(); // Vector2 { x: +0.0, y: +0.0 }
}
```

## sqrt

[仕様を見る](../../docs/System.Numerics/Vector2.md#sqrt)

```rust
use dotrs::System::Numerics::Vector2;

fn run() {
    let _roots = Vector2::new(4.0, 9.0).sqrt(); // Vector2 { x: 2.0, y: 3.0 }
    let _neg = Vector2::new(-1.0, 4.0).sqrt(); // Vector2 { x: NaN, y: 2.0 }
}
```

## fma

[仕様を見る](../../docs/System.Numerics/Vector2.md#fma)

```rust
use dotrs::System::Numerics::Vector2;

fn run() {
    let left = Vector2::new(2.0, 3.0);
    let right = Vector2::new(4.0, 5.0);
    let addend = Vector2::new(1.0, -1.0);
    let _res = Vector2::fma(left, right, addend); // Vector2 { x: 9.0, y: 14.0 }
}
```

## multiply_add_estimate

[仕様を見る](../../docs/System.Numerics/Vector2.md#multiply_add_estimate)

```rust
use dotrs::System::Numerics::Vector2;

fn run() {
    let _res = Vector2::multiply_add_estimate(
        Vector2::splat(2.0),
        Vector2::splat(3.0),
        Vector2::ONE,
    ); // Vector2 { x: 7.0, y: 7.0 }
}
```

## transform_mat3x2

[仕様を見る](../../docs/System.Numerics/Vector2.md#transform_mat3x2)

```rust
use dotrs::System::MathF;
use dotrs::System::Numerics::{Matrix3x2, Vector2};

fn run() {
    let r = Matrix3x2::create_rotation(MathF::FRAC_PI_2);
    let t = Matrix3x2::create_translation_xy(10.0, 20.0);
    let _moved = Vector2::new(1.0, 0.0).transform_mat3x2(r * t); // Vector2 { x: 10.0, y: 21.0 } 付近
}
```

## transform_normal_mat3x2

[仕様を見る](../../docs/System.Numerics/Vector2.md#transform_normal_mat3x2)

```rust
use dotrs::System::MathF;
use dotrs::System::Numerics::{Matrix3x2, Vector2};

fn run() {
    let r = Matrix3x2::create_rotation(MathF::FRAC_PI_2);
    let t = Matrix3x2::create_translation_xy(10.0, 20.0);
    let _dir = Vector2::new(1.0, 0.0).transform_normal_mat3x2(r * t); // Vector2 { x: 0.0, y: 1.0 } 付近
}
```

## transform_mat4x4

[仕様を見る](../../docs/System.Numerics/Vector2.md#transform_mat4x4)

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector2};

fn run() {
    let s = Matrix4x4::create_scale(2.0, 4.0, 1.0);
    let t = Matrix4x4::create_translation_xyz(10.0, 20.0, 0.0);
    let _moved = Vector2::new(3.0, 2.0).transform_mat4x4(s * t); // Vector2 { x: 16.0, y: 28.0 }
}
```

## transform_normal_mat4x4

[仕様を見る](../../docs/System.Numerics/Vector2.md#transform_normal_mat4x4)

```rust
use dotrs::System::Numerics::{Matrix4x4, Vector2};

fn run() {
    let s = Matrix4x4::create_scale(2.0, 4.0, 1.0);
    let t = Matrix4x4::create_translation_xyz(10.0, 20.0, 0.0);
    let _dir = Vector2::new(3.0, 2.0).transform_normal_mat4x4(s * t); // Vector2 { x: 6.0, y: 8.0 }
}
```

## transform_quat

[仕様を見る](../../docs/System.Numerics/Vector2.md#transform_quat)

```rust
use dotrs::System::MathF;
use dotrs::System::Numerics::{Quaternion, Vector2, Vector3};

fn run() {
    let rot_z90 = Quaternion::create_from_axis_angle(Vector3::UNIT_Z, MathF::FRAC_PI_2);
    let _rotated = Vector2::UNIT_X.transform_quat(rot_z90); // Vector2 { x: 0.0, y: 1.0 } 付近
}
```
