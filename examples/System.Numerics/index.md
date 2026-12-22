[サンプル集トップ](../index.md) > System.Numerics ｜ [仕様リファレンスへ戻る](../../docs/System.Numerics/index.md)

# System.Numerics コード例一覧

`dotrs::System::Numerics` 名前空間（Cargo Feature：`numerics`、`dotrs::prelude` 非収録）の全 10 主役型に対応する Panic-Free な実践コード例一覧です。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| BitOperations | [BitOperations](./BitOperations.md) | [仕様](../../docs/System.Numerics/BitOperations.md) | 先頭/末尾ゼロ数、ハミング重み、ビット回転、`is_pow2`、`log2`、2 の累乗切り上げ |
| Vector2 | [Vector2](./Vector2.md) | [仕様](../../docs/System.Numerics/Vector2.md) | 2D ベクトル構築・四則演算・内積・正規化・線形補間・変換 |
| Vector3 | [Vector3](./Vector3.md) | [仕様](../../docs/System.Numerics/Vector3.md) | 3D ベクトル構築・外積・内積・反射・行列/四元数変換 |
| Vector4 | [Vector4](./Vector4.md) | [仕様](../../docs/System.Numerics/Vector4.md) | 4D ベクトル構築・成分演算・補間・行列/四元数変換 |
| Matrix3x2 | [Matrix3x2](./Matrix3x2.md) | [仕様](../../docs/System.Numerics/Matrix3x2.md) | 2D アフィン変換（移動・拡縮・回転・傾斜）・合成・逆行列 |
| Matrix4x4 | [Matrix4x4](./Matrix4x4.md) | [仕様](../../docs/System.Numerics/Matrix4x4.md) | 3D 変換・投影・カメラ行列・転置・逆行列・SRT 分解 |
| Quaternion | [Quaternion](./Quaternion.md) | [仕様](../../docs/System.Numerics/Quaternion.md) | 四元数生成・積・共役・逆元・球面線形補間・回転適用 |
| Plane | [Plane](./Plane.md) | [仕様](../../docs/System.Numerics/Plane.md) | 3D 平面構築・正規化・内積/距離判定・座標変換 |
| Complex | [Complex](./Complex.md) | [仕様](../../docs/System.Numerics/Complex.md) | 複素数の四則・`f64` 混合演算・Smith 法除算・指数/対数/べき乗・三角/双曲線/逆三角関数 |
| BigInteger | [BigInteger](./BigInteger.md) | [仕様](../../docs/System.Numerics/BigInteger.md) | 任意精度整数の構築・四則/除剰余・ビット演算・基数変換・文字列/バイト列パース |
