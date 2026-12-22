[仕様トップ](../index.md) > System.Numerics ｜ [この名前空間のコード例一覧へ](../../examples/System.Numerics/index.md)

# System.Numerics

`dotrs::System::Numerics` 名前空間は、ビット操作ユーティリティ、2D/3D/4D 単精度ベクトル・行列・四元数・平面、倍精度複素数、および任意精度符号付き整数を提供します。

* **Rust パス：** `dotrs::System::Numerics`（`dotrs::prelude` には含まれないため、必要な型を明示的にインポートして使用します）
* **Cargo Feature：** `numerics`（`default` および `offline` メタ Feature に含まれており、既定で有効です。`default-features = false` で利用する場合は `features = ["numerics"]` を指定してください）

> [!NOTE]
> **設計方針・数値決定論・エラー処理**
> * **Pure Safe Rust・`libm` 非リンク：** 全型が `dotrs-math` クレート内で `#![no_std]` + `alloc`（`BigInteger` の大容量時のみ）および `#![forbid(unsafe_code)]` により実装されており、外部クレートや C 標準ライブラリ（`libm` / CRT）を一切リンクしません。
> * **3 環境 0 ULP 決定論保証：** 内部の浮動小数点関数はすべて [`System::Math`](../System/Math.md) / [`System::MathF`](../System/MathF.md) の Pure Safe Rust 実装を経由するため、Windows（MSVC）・Linux（glibc）・Linux（musl）の 3 環境で OS 差異の影響を受けず、**0 ULP（ビット完全一致）**の決定論的な結果を保証します。
> * **Panic-Free と `MathError` の共用：** 例外送出やパニックは行わず、失敗し得る演算（特異行列の逆行列・ゼロ除算・範囲超過・文字列パース等）では `Option<T>` または `Result<T, MathError>` を返します。エラー型には `dotrs::System::Numerics` 専用型ではなく、常時有効な [`System::MathError`](../System/types/MathError.md)（および分類列挙 [`MathErrorKind`](../System/types/MathError.md#matherrorkind_usage)）を共通使用します。
> * **メモリレイアウト：** `Vector2`・`Vector3`・`Vector4`・`Matrix3x2`・`Matrix4x4`・`Quaternion`・`Plane`・`Complex` はすべて `#[repr(C)]` かつ `Copy` の値型です。`Matrix3x2` / `Matrix4x4` は `.NET` に合わせた行ベクトル規約を採用しています。

## 主役型 / 機能一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [BitOperations](./BitOperations.md) | `dotrs::System::Numerics::BitOperations` | `System.Numerics.BitOperations` | `numerics` | `u32`/`u64`/`usize` の先頭・末尾ゼロ数、`pop_count`、ビット回転、`is_pow2`、`log2`、2 の累乗切り上げ（`checked_*` 版含む） |
| [Vector2](./Vector2.md) | `dotrs::System::Numerics::Vector2` | `System.Numerics.Vector2` | `numerics` | 2 次元単精度（`f32`）ベクトル、`#[repr(C)]`、四則演算・内積・正規化・補間・行列/四元数変換 |
| [Vector3](./Vector3.md) | `dotrs::System::Numerics::Vector3` | `System.Numerics.Vector3` | `numerics` | 3 次元単精度（`f32`）ベクトル、`#[repr(C)]`、外積・内積・正規化・反射・行列/四元数変換 |
| [Vector4](./Vector4.md) | `dotrs::System::Numerics::Vector4` | `System.Numerics.Vector4` | `numerics` | 4 次元単精度（`f32`）ベクトル、`#[repr(C)]`、同次座標演算・補間・行列/四元数変換 |
| [Matrix3x2](./Matrix3x2.md) | `dotrs::System::Numerics::Matrix3x2` | `System.Numerics.Matrix3x2` | `numerics` | 3×2 単精度（`f32`）2D アフィン変換行列（行ベクトル規約）、平行移動・拡縮・回転・傾斜・逆行列 |
| [Matrix4x4](./Matrix4x4.md) | `dotrs::System::Numerics::Matrix4x4` | `System.Numerics.Matrix4x4` | `numerics` | 4×4 単精度（`f32`）3D 変換行列（行ベクトル規約）、透視/正射影・カメラ行列・転置・逆行列・分解 |
| [Quaternion](./Quaternion.md) | `dotrs::System::Numerics::Quaternion` | `System.Numerics.Quaternion` | `numerics` | 単精度（`f32`）四元数、軸角/オイラー角/回転行列からの生成、正規化・共役・逆元・球面線形補間 |
| [Plane](./Plane.md) | `dotrs::System::Numerics::Plane` | `System.Numerics.Plane` | `numerics` | 3D 平面 `normal · p + d = 0`（`f32`）、法線正規化、点との符号付き距離、行列/四元数による変換 |
| [Complex](./Complex.md) | `dotrs::System::Numerics::Complex` | `System.Numerics.Complex` | `numerics` | 倍精度（`f64`）複素数、`#[repr(C)]`、`f64` との双方向演算、Smith 法除算、Hull-Fairgrieve-Tang 逆三角関数含む超越関数 17 件 |
| [BigInteger](./BigInteger.md) | `dotrs::System::Numerics::BigInteger` | `System.Numerics.BigInteger` | `numerics` | 任意精度符号付き整数（`|x| <= u128::MAX` はヒープ確保ゼロのインライン表現、超過時は 32 bit リム配列へ自動拡張） |
