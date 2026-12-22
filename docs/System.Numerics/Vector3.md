[仕様トップ](../index.md) > [System.Numerics](./index.md) > Vector3 ｜ [このクラスのコード例一覧へ](../../examples/System.Numerics/Vector3.md)

# Vector3

3 つの単精度浮動小数点数（`x`, `y`, `z`）を保持する 3 次元ベクトル構造体です。`#[repr(C)]` の 12 バイト固定レイアウトを備え、内積・外積・距離・正規化・反射・クランプ・線形補間・単一丸め積和演算（FMA）、および [`Matrix4x4`](./Matrix4x4.md) / [`Quaternion`](./Quaternion.md) による座標変換・回転を提供します。

* **名前空間：** `dotrs::System::Numerics::Vector3`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Numerics.Vector3`
* **必要な Cargo Feature：** `numerics`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **Panic-Free 添字・スライス構築：** `.NET` のインデクサ `this[int]`（範囲外で `IndexOutOfRangeException`）や長さ不足で例外を投げる `ReadOnlySpan<float>` コンストラクタは設けず、`get(self, index: usize) -> Option<f32>` および `try_from_slice(slice: &[f32]) -> Option<Vector3>` によって安全に `Option` を返します。
> * **安全な正規化：** `.NET` 互換の `normalize(self)`（ゼロベクトルで `NaN` 成分を含む結果を返す）に加え、長さがゼロ・無限大・`NaN` の場合に `None` を返す `try_normalize(self) -> Option<Vector3>` を提供します。
> * **決定論的ソフトウェア演算と `const fn` 化：** `try_from_slice` を除く全 25 メソッドが `const fn` であり、`length`・`distance`・`abs`・`sqrt`・`fma` は [`MathF`](../System/MathF.md) のソフトウェア実装を経由して環境間でビット一致する結果を得られます。`multiply_add_estimate` もハードウェア近似ではなく `fma` と同一の厳密計算（単一丸め・0 ULP）を行います。
> * **行列・四元数変換メソッド名の分離：** Rust にはメソッドオーバーロードがないため、`.NET` の `Vector3.Transform` / `Vector3.TransformNormal` オーバーロード群を `transform_mat4x4`・`transform_normal_mat4x4`・`transform_quat` として個別命名しています。座標変換は `.NET` と同じ行ベクトル規約（`v' = v * M`）です。
> * **`min` / `max` の `NaN` と `-0.0` 挙動：** 各成分で `<` / `>` の単純比較を行うため、`NaN` が含まれる場合や `-0.0` と `+0.0` を比較した場合は第 2 引数（`other`）の成分が選択されます。[`MathF`](../System/MathF.md) の `min` / `max`（`NaN` 伝播・`-0.0 < +0.0` 扱い）とは挙動が異なります。
> * **構造体フィールド名と定数名：** `.NET` の `X`, `Y`, `Z` / `Zero`, `One`, `UnitX`, `UnitY`, `UnitZ` を、Rust 規約に従い小文字フィールド `x`, `y`, `z` および大文字スネークケース定数 `ZERO`, `ONE`, `UNIT_X`, `UNIT_Y`, `UNIT_Z` としています。

---

## 定義とフィールド一覧

```rust
#[repr(C)]
#[derive(Clone, Copy, Debug, Default, PartialEq)]
pub struct Vector3 {
    pub x: f32,
    pub y: f32,
    pub z: f32,
}
```

C 互換メモリレイアウト（`#[repr(C)]`）で `x`, `y`, `z` が連続配置されます（合計 12 バイト、アライメント 4 バイト）。

| フィールド | 型 | 対応する .NET 11 フィールド | 説明 |
| :--- | :--- | :--- | :--- |
| `x` | `f32` | `Vector3.X` | X 成分 |
| `y` | `f32` | `Vector3.Y` | Y 成分 |
| `z` | `f32` | `Vector3.Z` | Z 成分 |

---

## 定数一覧

| 定数 | 型 | 値 | 対応する .NET 11 プロパティ |
| :--- | :--- | :--- | :--- |
| `ZERO` | `Vector3` | `(0.0, 0.0, 0.0)` | `Vector3.Zero` |
| `ONE` | `Vector3` | `(1.0, 1.0, 1.0)` | `Vector3.One` |
| `UNIT_X` | `Vector3` | `(1.0, 0.0, 0.0)` | `Vector3.UnitX` |
| `UNIT_Y` | `Vector3` | `(0.0, 1.0, 0.0)` | `Vector3.UnitY` |
| `UNIT_Z` | `Vector3` | `(0.0, 0.0, 1.0)` | `Vector3.UnitZ` |

---

## トレイト実装

`Eq`・`Ord`・`PartialOrd`・`Hash`・`Display`・`Index` は未実装です（浮動小数点 `NaN` の存在、およびパニックを発生させるインデクサを排除する設計のため）。

| トレイト | 振る舞い |
| :--- | :--- |
| `Clone`, `Copy` | 12 バイトの値コピーとして軽量に複製 |
| `Debug` | `Vector3 { x: ..., y: ..., z: ... }` 形式で出力 |
| `Default` | `Vector3::ZERO`（`x: 0.0, y: 0.0, z: 0.0`）を返す |
| `PartialEq` | 各成分 `x`, `y`, `z` を IEEE 754 の `f32` 等値比較で判定（`NaN` を含む場合は `false`、`-0.0 == +0.0` は `true`） |
| `Add<Vector3>`（`Output = Vector3`） | 成分ごとの加算（`self.x + rhs.x`, `self.y + rhs.y`, `self.z + rhs.z`） |
| `AddAssign<Vector3>` | 各成分への加算代入（`+=`） |
| `Sub<Vector3>`（`Output = Vector3`） | 成分ごとの減算（`self.x - rhs.x`, `self.y - rhs.y`, `self.z - rhs.z`） |
| `SubAssign<Vector3>` | 各成分への減算代入（`-=`） |
| `Mul<Vector3>`（`Output = Vector3`） | 成分ごとの乗算（アダマール積） |
| `Mul<f32>`（`Output = Vector3`） | 右側スカラー乗算（`v * s`） |
| `impl Mul<Vector3> for f32`（`Output = Vector3`） | 左側スカラー乗算（`s * v`） |
| `MulAssign<Vector3>` | 成分ごとの乗算代入（`*=`） |
| `MulAssign<f32>` | スカラー乗算代入（`*=`） |
| `Div<Vector3>`（`Output = Vector3`） | 成分ごとの除算（`0.0` 除算時は IEEE 754 に従い `±inf` または `NaN`） |
| `Div<f32>`（`Output = Vector3`） | スカラー除算（`v / s`） |
| `DivAssign<Vector3>` | 成分ごとの除算代入（`/=`） |
| `DivAssign<f32>` | スカラー除算代入（`/=`） |
| `Neg`（`Output = Vector3`） | 各成分の符号反転（`-self.x`, `-self.y`, `-self.z`） |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new(x, y, z)` | `new Vector3(float, float, float)` | `Vector3` | 3 成分から構築（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#new) |
| `splat(value)` | `new Vector3(float)` | `Vector3` | 全成分を同一値で初期化（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#splat) |
| `get(self, index)` | `this[int]` | `Option<f32>` | 境界チェック付きで成分を取得（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#get) |
| `to_array(self)` | `CopyTo(float[])` | `[f32; 3]` | `[x, y, z]` 配列へ変換（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#to_array) |
| `from_array(values)` | `new Vector3(ReadOnlySpan<float>)` | `Vector3` | 長さ 3 の固定長配列から構築（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#from_array) |
| `try_from_slice(slice)` | `new Vector3(ReadOnlySpan<float>)` | `Option<Vector3>` | 先頭 3 要素以上のスライスから安全に構築 | [例](../../examples/System.Numerics/Vector3.md#try_from_slice) |
| `dot(self, other)` | `Vector3.Dot` | `f32` | 内積を算出（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#dot) |
| `cross(self, other)` | `Vector3.Cross` | `Vector3` | 外積（クロス積）を算出（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#cross) |
| `length_squared(self)` | `LengthSquared()` | `f32` | 長さの二乗を算出（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#length_squared) |
| `length(self)` | `Length()` | `f32` | ユークリッド長を算出（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#length) |
| `distance_squared(self, other)` | `Vector3.DistanceSquared` | `f32` | 2 点間距離の二乗を算出（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#distance_squared) |
| `distance(self, other)` | `Vector3.Distance` | `f32` | 2 点間のユークリッド距離を算出（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#distance) |
| `normalize(self)` | `Vector3.Normalize` | `Vector3` | 長さで割った正規化ベクトルを返す（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#normalize) |
| `try_normalize(self)` | 独自拡張 | `Option<Vector3>` | 長さが非ゼロかつ有限のときのみ正規化（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#try_normalize) |
| `reflect(self, normal)` | `Vector3.Reflect` | `Vector3` | 法線に対する反射ベクトルを算出（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#reflect) |
| `min(self, other)` | `Vector3.Min` | `Vector3` | 成分ごとの最小値を返す（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#min) |
| `max(self, other)` | `Vector3.Max` | `Vector3` | 成分ごとの最大値を返す（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#max) |
| `clamp(self, min, max)` | `Vector3.Clamp` | `Vector3` | 各成分を `[min, max]` 範囲に収める（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#clamp) |
| `lerp(self, other, amount)` | `Vector3.Lerp` | `Vector3` | 2 ベクトル間の線形補間（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#lerp) |
| `abs(self)` | `Vector3.Abs` | `Vector3` | 成分ごとの絶対値を返す（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#abs) |
| `sqrt(self)` | `Vector3.SquareRoot` | `Vector3` | 成分ごとの平方根を返す（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#sqrt) |
| `fma(left, right, addend)` | `Vector3.FusedMultiplyAdd` | `Vector3` | 単一丸め積和演算 `(left * right) + addend`（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#fma) |
| `multiply_add_estimate(left, right, addend)` | `Vector3.MultiplyAddEstimate` | `Vector3` | `fma` を委譲する厳密積和演算（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#multiply_add_estimate) |
| `transform_mat4x4(self, matrix)` | `Vector3.Transform(Vector3, Matrix4x4)` | `Vector3` | 行ベクトル規約で点を変換（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#transform_mat4x4) |
| `transform_normal_mat4x4(self, matrix)` | `Vector3.TransformNormal(Vector3, Matrix4x4)` | `Vector3` | 平行移動を除き方向ベクトルを変換（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#transform_normal_mat4x4) |
| `transform_quat(self, rotation)` | `Vector3.Transform(Vector3, Quaternion)` | `Vector3` | 四元数で 3 次元ベクトルを回転（`const fn`） | [例](../../examples/System.Numerics/Vector3.md#transform_quat) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.Numerics/Vector3.md#new)

```rust
pub const fn new(x: f32, y: f32, z: f32) -> Self
```

指定した 3 つの `f32` 成分から新しい `Vector3` を構築します。

* **引数：**
  * `x: f32` — X 成分
  * `y: f32` — Y 成分
  * `z: f32` — Z 成分
* **戻り値：** 構築された `Vector3`
* **境界挙動：** 値の検証は行わず、`NaN`・無限大・`-0.0` を含めてそのまま格納します。`const` 文脈で評価できます。

### splat

[コード例を見る](../../examples/System.Numerics/Vector3.md#splat)

```rust
pub const fn splat(value: f32) -> Self
```

`x`, `y`, `z` のすべての成分に同じ `value` を設定した `Vector3` を返します。

* **引数：**
  * `value: f32` — 全成分に設定する値
* **戻り値：** `(value, value, value)` を持つ `Vector3`
* **境界挙動：** `NaN`・無限大・`-0.0` も全成分へそのまま複製します。`const` 文脈で評価できます。

### get

[コード例を見る](../../examples/System.Numerics/Vector3.md#get)

```rust
pub const fn get(self, index: usize) -> Option<f32>
```

0 始まりのインデックスを指定して成分を安全に取得します。`0` は `x`、`1` は `y`、`2` は `z` に対応します。

* **引数：**
  * `self` — 対象の `Vector3`
  * `index: usize` — 取得する成分のインデックス（`0`〜`2`）
* **戻り値：** `0`〜`2` なら `Some(f32)`、`3` 以上なら `None`
* **境界挙動：** 範囲外インデックスでもパニックせず `None` を返します。`const` 文脈で評価できます。

### to_array

[コード例を見る](../../examples/System.Numerics/Vector3.md#to_array)

```rust
pub const fn to_array(self) -> [f32; 3]
```

各成分を `[self.x, self.y, self.z]` の固定長配列へコピーして返します。

* **引数：**
  * `self` — 変換元の `Vector3`
* **戻り値：** `[f32; 3]`（先頭から `x`, `y`, `z`）
* **境界挙動：** 各 `f32` のビット表現をそのまま保持します。`const` 文脈で評価できます。

### from_array

[コード例を見る](../../examples/System.Numerics/Vector3.md#from_array)

```rust
pub const fn from_array(values: [f32; 3]) -> Self
```

長さ 3 の固定長配列 `[x, y, z]` から `Vector3` を構築します。

* **引数：**
  * `values: [f32; 3]` — `[x, y, z]` の順に並んだ配列
* **戻り値：** 構築された `Vector3`
* **境界挙動：** 型レベルで長さ 3 が保証されるため失敗しません。`const` 文脈で評価できます。

### try_from_slice

[コード例を見る](../../examples/System.Numerics/Vector3.md#try_from_slice)

```rust
pub fn try_from_slice(slice: &[f32]) -> Option<Self>
```

スライスの先頭 3 要素から `Vector3` を構築します。要素数が 4 以上の場合は先頭 3 要素だけを採用し、末尾の余剰要素は無視します。

* **引数：**
  * `slice: &[f32]` — 読み取り元の `f32` スライス
* **戻り値：** 要素数が 3 以上なら `Some(Vector3)`、3 未満なら `None`
* **境界挙動：** 空スライスや長さ 1〜2 のスライスに対してパニックせず `None` を返します。`const fn` ではありません。

### dot

[コード例を見る](../../examples/System.Numerics/Vector3.md#dot)

```rust
pub const fn dot(self, other: Self) -> f32
```

2 つのベクトルの内積 `self.x * other.x + self.y * other.y + self.z * other.z` を計算します。

* **引数：**
  * `self` — 左オペランドの `Vector3`
  * `other: Vector3` — 右オペランドの `Vector3`
* **戻り値：** 内積を表す `f32`
* **境界挙動：** 積と和は左から右の順で IEEE 754 `f32` 演算を行います。オーバーフロー時は `±inf`、無効演算時は `NaN` になります。

### cross

[コード例を見る](../../examples/System.Numerics/Vector3.md#cross)

```rust
pub const fn cross(self, other: Self) -> Self
```

右手系の外積（クロス積）`(self.y * other.z - self.z * other.y, self.z * other.x - self.x * other.z, self.x * other.y - self.y * other.x)` を計算します。`UNIT_X.cross(UNIT_Y)` は `UNIT_Z` を返します。

* **引数：**
  * `self` — 左オペランドの `Vector3`
  * `other: Vector3` — 右オペランドの `Vector3`
* **戻り値：** 両ベクトルに直交する `Vector3`
* **境界挙動：** 平行ベクトルまたはゼロベクトルとの外積は各成分 `0.0`（符号付きゼロを含む）になります。オーバーフローや `NaN` は IEEE 754 規則に従って伝播します。

### length_squared

[コード例を見る](../../examples/System.Numerics/Vector3.md#length_squared)

```rust
pub const fn length_squared(self) -> f32
```

ベクトルの長さの二乗 `self.dot(self)` を返します。長さ同士の大小比較だけを行いたい場合に、平方根演算を避けられます。

* **引数：**
  * `self` — 対象の `Vector3`
* **戻り値：** `x * x + y * y + z * z` の `f32`
* **境界挙動：** 非常に大きな成分では中間値や合計がオーバーフローし `+inf` になる場合があります。非常に小さな非ゼロ成分ではアンダーフローにより `0.0` になる場合があります。

### length

[コード例を見る](../../examples/System.Numerics/Vector3.md#length)

```rust
pub const fn length(self) -> f32
```

`MathF::sqrt(self.length_squared())` によりユークリッド長（ノルム）を計算します。

* **引数：**
  * `self` — 対象の `Vector3`
* **戻り値：** 非負の `f32`（`NaN` 入力時は `NaN`）
* **境界挙動：** `length_squared()` を経由するため、成分が極端に大きいと `+inf`、極端に小さいと `0.0` になる場合があります。[`MathF::sqrt`](../System/MathF.md#sqrt) による決定論的な 0.5 ULP 精度の平方根を使用します。

### distance_squared

[コード例を見る](../../examples/System.Numerics/Vector3.md#distance_squared)

```rust
pub const fn distance_squared(self, other: Self) -> f32
```

2 点 `self` と `other` のユークリッド距離の二乗 `dx * dx + dy * dy + dz * dz` を返します（`dx = self.x - other.x`, `dy = self.y - other.y`, `dz = self.z - other.z`）。

* **引数：**
  * `self` — 始点ベクトル
  * `other: Vector3` — 終点ベクトル
* **戻り値：** 距離の二乗を表す `f32`
* **境界挙動：** 差分または二乗和のオーバーフロー時は `+inf`、アンダーフロー時は `0.0`、`NaN` を含む場合は `NaN` を返します。

### distance

[コード例を見る](../../examples/System.Numerics/Vector3.md#distance)

```rust
pub const fn distance(self, other: Self) -> f32
```

`MathF::sqrt(self.distance_squared(other))` により 2 点間のユークリッド距離を計算します。

* **引数：**
  * `self` — 始点ベクトル
  * `other: Vector3` — 終点ベクトル
* **戻り値：** 距離を表す非負の `f32`
* **境界挙動：** `distance_squared` の計算結果がオーバーフローすると `+inf`、アンダーフローすると `0.0` を返します。平方根には決定論的な [`MathF::sqrt`](../System/MathF.md#sqrt) を使用します。

### normalize

[コード例を見る](../../examples/System.Numerics/Vector3.md#normalize)

```rust
pub const fn normalize(self) -> Self
```

`.NET` の `Vector3.Normalize` と互換な方式で、各成分を `self.length()` で除算した単位ベクトルを返します。

* **引数：**
  * `self` — 正規化する `Vector3`
* **戻り値：** `(self.x / len, self.y / len, self.z / len)` の `Vector3`
* **境界挙動：** ゼロベクトルでは `0.0 / 0.0` となり全成分が `NaN` になります。長さが `+inf` にオーバーフローした場合、有限成分は `0.0`、無限大成分は `NaN` になります。異常結果を `None` で検出したい場合は [`try_normalize`](#try_normalize) を使用してください。

### try_normalize

[コード例を見る](../../examples/System.Numerics/Vector3.md#try_normalize)

```rust
pub const fn try_normalize(self) -> Option<Self>
```

`len = self.length()` が非ゼロかつ有限である場合のみ、各成分を `len` で除算した正規化ベクトルを返します。

* **引数：**
  * `self` — 正規化する `Vector3`
* **戻り値：** 有効に正規化できた場合は `Some(Vector3)`、ゼロ長または非有限長の場合は `None`
* **境界挙動：** ゼロベクトル・`NaN`・`±inf` を含むベクトルに加えて、二乗和のオーバーフローで `len == +inf` となる極大ベクトルやアンダーフローで `len == 0.0` となる極小ベクトルでもパニックせず `None` を返します。

### reflect

[コード例を見る](../../examples/System.Numerics/Vector3.md#reflect)

```rust
pub const fn reflect(self, normal: Self) -> Self
```

法線ベクトル `normal` で定義された平面に対する入射ベクトル `self` の反射ベクトル `self - (2.0 * self.dot(normal)) * normal` を計算します。

* **引数：**
  * `self` — 入射ベクトル
  * `normal: Vector3` — 反射面の単位法線ベクトル
* **戻り値：** 反射後の `Vector3`
* **境界挙動：** 関数内部で `normal` の正規化は行いません。物理的に正しい反射を得るには正規化済みの `normal` を渡してください。

### min

[コード例を見る](../../examples/System.Numerics/Vector3.md#min)

```rust
pub const fn min(self, other: Self) -> Self
```

各成分について `if self.c < other.c { self.c } else { other.c }` を適用し、成分ごとの最小値を返します。

* **引数：**
  * `self` — 第 1 ベクトル
  * `other: Vector3` — 第 2 ベクトル
* **戻り値：** 各成分の最小値からなる `Vector3`
* **境界挙動：** どちらかの成分が `NaN` の場合、`<` 比較が `false` になるため `other` 側の成分が返ります。`-0.0` と `+0.0` を比較した場合も `other` 側の符号が返ります。

### max

[コード例を見る](../../examples/System.Numerics/Vector3.md#max)

```rust
pub const fn max(self, other: Self) -> Self
```

各成分について `if self.c > other.c { self.c } else { other.c }` を適用し、成分ごとの最大値を返します。

* **引数：**
  * `self` — 第 1 ベクトル
  * `other: Vector3` — 第 2 ベクトル
* **戻り値：** 各成分の最大値からなる `Vector3`
* **境界挙動：** どちらかの成分が `NaN` の場合、`>` 比較が `false` になるため `other` 側の成分が返ります。`-0.0` と `+0.0` を比較した場合も `other` 側の符号が返ります。

### clamp

[コード例を見る](../../examples/System.Numerics/Vector3.md#clamp)

```rust
pub const fn clamp(self, min: Self, max: Self) -> Self
```

`self.min(max).max(min)` により、各成分を `[min, max]` の閉区間へ収めます。

* **引数：**
  * `self` — 制限対象の `Vector3`
  * `min: Vector3` — 成分ごとの下限ベクトル
  * `max: Vector3` — 成分ごとの上限ベクトル
* **戻り値：** 範囲内にクランプされた `Vector3`
* **境界挙動：** ある成分で `min > max` となっている場合、パニックやエラーにはならず、後の `.max(min)` が適用されて `min` 側の値が優先されます。

### lerp

[コード例を見る](../../examples/System.Numerics/Vector3.md#lerp)

```rust
pub const fn lerp(self, other: Self, amount: f32) -> Self
```

`inv = 1.0 - amount` とし、各成分について `self.c * inv + other.c * amount` による線形補間を計算します。

* **引数：**
  * `self` — 補間開始ベクトル（`amount == 0.0` に対応）
  * `other: Vector3` — 補間終了ベクトル（`amount == 1.0` に対応）
  * `amount: f32` — 補間係数
* **戻り値：** 線形補間された `Vector3`
* **境界挙動：** `amount` を `[0.0, 1.0]` に制限しないため、`0.0` 未満や `1.0` 超を指定すると外挿結果を返します。

### abs

[コード例を見る](../../examples/System.Numerics/Vector3.md#abs)

```rust
pub const fn abs(self) -> Self
```

各成分に [`MathF::abs`](../System/MathF.md#abs) を適用し、符号ビットをクリアした絶対値ベクトルを返します。

* **引数：**
  * `self` — 対象の `Vector3`
* **戻り値：** 成分ごとの絶対値を持つ `Vector3`
* **境界挙動：** `-0.0` は `+0.0`、`-inf` は `+inf`、`NaN` は符号ビットがクリアされた `NaN` になります。

### sqrt

[コード例を見る](../../examples/System.Numerics/Vector3.md#sqrt)

```rust
pub const fn sqrt(self) -> Self
```

各成分に決定論的な [`MathF::sqrt`](../System/MathF.md#sqrt)（0.5 ULP 精度）を適用した平方根ベクトルを返します。

* **引数：**
  * `self` — 対象の `Vector3`
* **戻り値：** 成分ごとの平方根を持つ `Vector3`
* **境界挙動：** 負の値を持つ成分は `NaN`、`-0.0` は `-0.0`、`+inf` は `+inf` を返します。

### fma

[コード例を見る](../../examples/System.Numerics/Vector3.md#fma)

```rust
pub const fn fma(left: Self, right: Self, addend: Self) -> Self
```

各成分に対して [`MathF::fma`](../System/MathF.md#fma) による単一丸め（0 ULP 厳密）の積和演算 `(left * right) + addend` を実行します。

* **引数：**
  * `left: Vector3` — 乗算の左オペランド
  * `right: Vector3` — 乗算の右オペランド
  * `addend: Vector3` — 積に加算するベクトル
* **戻り値：** 成分ごとの厳密積和演算結果 `Vector3`
* **境界挙動：** 中間積の丸めや桁落ちによる誤差を挟まず、最後の 1 回のみ IEEE 754 最近接偶数丸めを行います。

### multiply_add_estimate

[コード例を見る](../../examples/System.Numerics/Vector3.md#multiply_add_estimate)

```rust
pub const fn multiply_add_estimate(left: Self, right: Self, addend: Self) -> Self
```

`.NET` の `Vector3.MultiplyAddEstimate` に対応する関連関数です。`dotrs` では内部でそのまま [`fma`](#fma) を呼び出すため、CPU 命令セットに依存しない決定論的な厳密積和演算（単一丸め・0 ULP）を返します。

* **引数：**
  * `left: Vector3` — 乗算の左オペランド
  * `right: Vector3` — 乗算の右オペランド
  * `addend: Vector3` — 積に加算するベクトル
* **戻り値：** `Vector3::fma(left, right, addend)` とビット一致する `Vector3`
* **境界挙動：** すべての特殊値・丸め挙動は [`fma`](#fma) と同一です。

### transform_mat4x4

[コード例を見る](../../examples/System.Numerics/Vector3.md#transform_mat4x4)

```rust
pub const fn transform_mat4x4(self, matrix: Matrix4x4) -> Self
```

行ベクトル規約 `v' = (x, y, z, 1.0) * matrix` により、[`Matrix4x4`](./Matrix4x4.md) を用いて 3 次元座標点を変換します（平行移動成分 `m41`, `m42`, `m43` を加算します）。

* **引数：**
  * `self` — 変換対象の座標点ベクトル
  * `matrix: Matrix4x4` — 変換行列
* **戻り値：** 変換後の `Vector3`（`x, y, z` 成分のみ）
* **境界挙動：** 第 4 列（`m14, m24, m34, m44`）による透視除算は行いません。射影行列を適用して透視除算が必要な場合は [`Vector4::transform_mat4x4`](./Vector4.md#transform_mat4x4) を使用してください。

### transform_normal_mat4x4

[コード例を見る](../../examples/System.Numerics/Vector3.md#transform_normal_mat4x4)

```rust
pub const fn transform_normal_mat4x4(self, matrix: Matrix4x4) -> Self
```

行ベクトル規約 `v' = (x, y, z, 0.0) * matrix` により、平行移動成分（`m41`, `m42`, `m43`）を除いた上左 3×3 部分行列で方向ベクトル（法線）を変換します。

* **引数：**
  * `self` — 変換対象の方向ベクトル
  * `matrix: Matrix4x4` — 変換行列
* **戻り値：** 変換後の `Vector3`
* **境界挙動：** 非一様スケールを含む行列で法線の直交性を保ちたい場合は、呼び出し側で逆転置行列を渡してください。

### transform_quat

[コード例を見る](../../examples/System.Numerics/Vector3.md#transform_quat)

```rust
pub const fn transform_quat(self, rotation: Quaternion) -> Self
```

[`Quaternion`](./Quaternion.md) によって 3 次元ベクトルを回転します。内部で回転行列成分を展開し、`x`, `y`, `z` へ直接適用します。

* **引数：**
  * `self` — 回転対象の `Vector3`
  * `rotation: Quaternion` — 回転を表す単位四元数
* **戻り値：** 回転後の `Vector3`
* **境界挙動：** 関数内部で `rotation` の正規化は行いません。非単位四元数を渡すと長さがスケーリングされるため、必要に応じて事前に `Quaternion::normalize` または `Quaternion::try_normalize` を適用してください。
