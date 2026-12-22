[サンプル集トップ](../index.md) > [System.Numerics](./index.md) > Matrix3x2 ｜ [仕様リファレンスへ戻る](../../docs/System.Numerics/Matrix3x2.md)

# Matrix3x2 コード例

全コード例は `#![no_std]` + `alloc` 環境および Cargo Feature `numerics` 有効化を前提としています。`Matrix3x2` / `Vector2` / `MathF` 等は `dotrs::prelude` に含まれないため、明示的に `use` します。

## new

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#new)

```rust
use dotrs::System::Numerics::Matrix3x2;

const SHIFT_AND_SCALE: Matrix3x2 = Matrix3x2::new(2.0, 0.0, 0.0, 3.0, 10.0, 20.0);

fn run() {
    let m = SHIFT_AND_SCALE;
    let _sx = m.m11; // 2.0
    let _sy = m.m22; // 3.0
    let _tx = m.m31; // 10.0
    let _ty = m.m32; // 20.0
    let _sum = m + Matrix3x2::IDENTITY;
    let _neg = -m;
}
```

## get

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#get)

```rust
use dotrs::System::Numerics::Matrix3x2;

fn run() {
    let m = Matrix3x2::new(1.0, 2.0, 3.0, 4.0, 5.0, 6.0);
    let _m11 = m.get(0, 0); // Some(1.0)
    let _m32 = m.get(2, 1); // Some(6.0)
    let _out_row = m.get(3, 0); // None（パニックしない）
    let _out_col = m.get(0, 2); // None（暗黙の第 3 列は範囲外）

    if let Some(tx) = m.get(2, 0) {
        let _offset = tx + 1.0; // 6.0
    }
}
```

## to_array

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#to_array)

```rust
use dotrs::System::Numerics::Matrix3x2;

const ELEMENTS: [f32; 6] = Matrix3x2::IDENTITY.to_array();

fn run() {
    let [m11, m12, m21, m22, m31, m32] = ELEMENTS;
    let _trace = m11 + m22; // 2.0
    let _others = m12 + m21 + m31 + m32; // 0.0
}
```

## from_array

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#from_array)

```rust
use dotrs::System::Numerics::Matrix3x2;

const M: Matrix3x2 = Matrix3x2::from_array([1.0, 0.0, 0.0, 1.0, 8.0, -4.0]);

fn run() {
    let _roundtrip = Matrix3x2::from_array(M.to_array()) == M; // true
    let _tx = M.m31; // 8.0
    let _ty = M.m32; // -4.0
}
```

## is_identity

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#is_identity)

```rust
use dotrs::System::Numerics::Matrix3x2;

fn run() {
    let _id = Matrix3x2::IDENTITY.is_identity(); // true
    let _zero = Matrix3x2::default().is_identity(); // false（Default はゼロ行列）
    let _moved = Matrix3x2::create_translation_xy(1.0, 0.0).is_identity(); // false
}
```

## translation

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#translation)

```rust
use dotrs::System::Numerics::{Matrix3x2, Vector2};

const POS: Vector2 = Matrix3x2::new(2.0, 0.0, 0.0, 2.0, 12.0, -6.0).translation();

fn run() {
    let _eq = POS == Vector2::new(12.0, -6.0); // true
}
```

## set_translation

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#set_translation)

```rust
use dotrs::System::Numerics::{Matrix3x2, Vector2};

fn run() {
    let mut m = Matrix3x2::create_scale(2.0, 3.0);
    m.set_translation(Vector2::new(10.0, 20.0));
    let _tx_ty = m.translation(); // Vector2 { x: 10.0, y: 20.0 }
    let _scale_kept = m.m11 == 2.0 && m.m22 == 3.0; // true
}
```

## get_determinant

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#get_determinant)

```rust
use dotrs::System::Numerics::Matrix3x2;

const DET_SCALE: f32 = Matrix3x2::create_scale(2.0, 5.0).get_determinant();
const DET_SINGULAR: f32 = Matrix3x2::new(1.0, 2.0, 2.0, 4.0, 5.0, 6.0).get_determinant();

fn run() {
    let _area_ratio = DET_SCALE; // 10.0
    let _is_zero = DET_SINGULAR == 0.0; // true
}
```

## invert

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#invert)

```rust
use dotrs::System::Numerics::{Matrix3x2, Vector2};
use dotrs::System::MathF;

fn run() {
    let t = Matrix3x2::create_translation_xy(10.0, 20.0);
    let r = Matrix3x2::create_rotation(MathF::FRAC_PI_2);
    let combined = r * t;

    if let Some(inv) = combined.invert() {
        let p = Vector2::new(3.0, 4.0);
        let transformed = p.transform_mat3x2(combined);
        let _restored = transformed.transform_mat3x2(inv); // ≈ (3.0, 4.0)
    }

    let singular = Matrix3x2::new(1.0, 2.0, 2.0, 4.0, 5.0, 6.0);
    let _none = singular.invert(); // None（パニックしない）
}
```

## lerp

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#lerp)

```rust
use dotrs::System::Numerics::Matrix3x2;

const MID: Matrix3x2 = Matrix3x2::IDENTITY.lerp(Matrix3x2::create_scale_uniform(3.0), 0.5);

fn run() {
    let _sx = MID.m11; // 2.0
    let _sy = MID.m22; // 2.0

    let a = Matrix3x2::new(2.0, 0.5, -0.25, 1.5, 10.0, -4.0);
    let b = Matrix3x2::new(0.75, -1.0, 0.5, 2.0, -3.0, 7.0);
    let blended = a.lerp(b, 0.4);
    let _m32_bits = blended.m32.to_bits(); // 0x3ECC_CCC8（.NET 11 互換の演算順）
}
```

## create_translation

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#create_translation)

```rust
use dotrs::System::Numerics::{Matrix3x2, Vector2};

const T: Matrix3x2 = Matrix3x2::create_translation(Vector2::new(5.0, -3.0));

fn run() {
    let p = Vector2::new(2.0, 4.0).transform_mat3x2(T);
    let _eq = p == Vector2::new(7.0, 1.0); // true
}
```

## create_translation_xy

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#create_translation_xy)

```rust
use dotrs::System::Numerics::{Matrix3x2, Vector2};

const T: Matrix3x2 = Matrix3x2::create_translation_xy(10.0, 20.0);

fn run() {
    let _offset = T.translation(); // Vector2 { x: 10.0, y: 20.0 }
    let _moved = Vector2::ZERO.transform_mat3x2(T); // Vector2 { x: 10.0, y: 20.0 }
}
```

## create_scale

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#create_scale)

```rust
use dotrs::System::Numerics::{Matrix3x2, Vector2};

const S: Matrix3x2 = Matrix3x2::create_scale(2.0, 3.0);

fn run() {
    let p = Vector2::new(4.0, 5.0).transform_mat3x2(S);
    let _eq = p == Vector2::new(8.0, 15.0); // true
}
```

## create_scale_uniform

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#create_scale_uniform)

```rust
use dotrs::System::Numerics::{Matrix3x2, Vector2};

const DOUBLE: Matrix3x2 = Matrix3x2::create_scale_uniform(2.0);

fn run() {
    let p = Vector2::new(3.0, -4.0).transform_mat3x2(DOUBLE);
    let _eq = p == Vector2::new(6.0, -8.0); // true
}
```

## create_scale_center

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#create_scale_center)

```rust
use dotrs::System::Numerics::{Matrix3x2, Vector2};

const CENTER: Vector2 = Vector2::new(1.0, 1.0);
const S: Matrix3x2 = Matrix3x2::create_scale_center(2.0, 3.0, CENTER);

fn run() {
    let _fixed = CENTER.transform_mat3x2(S); // Vector2 { x: 1.0, y: 1.0 }
    let _scaled = Vector2::new(3.0, 2.0).transform_mat3x2(S); // Vector2 { x: 5.0, y: 4.0 }
}
```

## create_scale_vec_center

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#create_scale_vec_center)

```rust
use dotrs::System::Numerics::{Matrix3x2, Vector2};

const SCALES: Vector2 = Vector2::new(2.0, 0.5);
const CENTER: Vector2 = Vector2::new(4.0, 6.0);
const S: Matrix3x2 = Matrix3x2::create_scale_vec_center(SCALES, CENTER);

fn run() {
    let _fixed = CENTER.transform_mat3x2(S); // Vector2 { x: 4.0, y: 6.0 }
    let _scaled = Vector2::new(6.0, 10.0).transform_mat3x2(S); // Vector2 { x: 8.0, y: 8.0 }
}
```

## create_skew

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#create_skew)

```rust
use dotrs::System::Numerics::{Matrix3x2, Vector2};
use dotrs::System::MathF;

fn run() {
    let sk = Matrix3x2::create_skew(MathF::FRAC_PI_4, 0.0);
    let _p = Vector2::new(0.0, 2.0).transform_mat3x2(sk); // ≈ (2.0, 2.0)
}
```

## create_skew_center

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#create_skew_center)

```rust
use dotrs::System::Numerics::{Matrix3x2, Vector2};

fn run() {
    let center = Vector2::new(0.0, 5.0);
    let sk = Matrix3x2::create_skew_center(0.2, 0.0, center);
    let _fixed = center.transform_mat3x2(sk); // ≈ (0.0, 5.0)
}
```

## create_rotation

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#create_rotation)

```rust
use dotrs::System::Numerics::{Matrix3x2, Vector2};
use dotrs::System::MathF;

fn run() {
    let r = Matrix3x2::create_rotation(MathF::FRAC_PI_2);
    let t = Matrix3x2::create_translation_xy(10.0, 20.0);

    // 行ベクトル規約のため r * t は「回転してから平行移動」
    let _point = Vector2::new(1.0, 0.0).transform_mat3x2(r * t); // ≈ (10.0, 21.0)
    // 方向ベクトルは平行移動成分の影響を受けない
    let _normal = Vector2::new(1.0, 0.0).transform_normal_mat3x2(r * t); // ≈ (0.0, 1.0)
}
```

## create_rotation_center

[仕様を見る](../../docs/System.Numerics/Matrix3x2.md#create_rotation_center)

```rust
use dotrs::System::Numerics::{Matrix3x2, Vector2};
use dotrs::System::MathF;

fn run() {
    let center = Vector2::new(2.0, 3.0);
    let r = Matrix3x2::create_rotation_center(MathF::FRAC_PI_2, center);
    let _fixed = center.transform_mat3x2(r); // ≈ (2.0, 3.0)
    let _rotated = Vector2::new(3.0, 3.0).transform_mat3x2(r); // ≈ (2.0, 4.0)
}
```
