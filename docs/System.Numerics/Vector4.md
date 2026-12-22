[仕様トップ](../index.md) > [System.Numerics](./index.md) > Vector4 ｜ [このクラスのコード例一覧へ](../../examples/System.Numerics/Vector4.md)

# Vector4

4 つの単精度浮動小数点数（`x`, `y`, `z`, `w`）を保持する 4 次元ベクトル構造体です。`#[repr(C)]` の 16 バイト固定レイアウトを備え、同次座標や RGBA カラー等の表現に適しています。[`Vector2`](./Vector2.md) / [`Vector3`](./Vector3.md) からの拡張生成、内積・距離・正規化・クランプ・線形補間・単一丸め積和演算（FMA）、および [`Matrix4x4`](./Matrix4x4.md) / [`Quaternion`](./Quaternion.md) 変換を提供します。

* **名前空間：** `dotrs::System::Numerics::Vector4`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Numerics.Vector4`
* **必要な Cargo Feature：** `numerics`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **オーバーロードされたコンストラクタの分離：** Rust にはコンストラクタオーバーロードがないため、`.NET` の `new Vector4(Vector2, float, float)` / `new Vector4(Vector3, float)` / `new Vector4(float)` を `from_vec2` / `from_vec3` / `splat` として個別の関連関数に分離しています。
> * **Panic-Free 添字・スライス構築：** `.NET` のインデクサ `this[int]`（範囲外で `IndexOutOfRangeException`）や長さ不足で例外を投げる `ReadOnlySpan<float>` コンストラクタは設けず、`get(self, index: usize) -> Option<f32>` および `try_from_slice(slice: &[f32]) -> Option<Vector4>` によって安全に `Option` を返します。
> * **安全な正規化：** `.NET` 互換の `normalize(self)`（ゼロベクトルで `NaN` 成分を含む結果を返す）に加え、長さがゼロ・無限大・`NaN` の場合に `None` を返す `try_normalize(self) -> Option<Vector4>` を提供します。
> * **決定論的ソフトウェア演算と `const fn` 化：** `try_from_slice` を除く全 24 メソッドが `const fn` であり、`length`・`distance`・`abs`・`sqrt`・`fma` は [`MathF`](../System/MathF.md) のソフトウェア実装を経由して環境間でビット一致する結果を得られます。`multiply_add_estimate` も近似命令ではなく `fma` と同一の厳密計算（単一丸め・0 ULP）を行います。
> * **変換メソッド名の分離と適用範囲：** `transform_mat4x4` は行ベクトル規約でフル 4×4 行列積（`w` 成分含む）を実行し、`transform_quat` は `(x, y, z)` 成分のみを回転させて `w` 成分を保持します。外積・反射・`transform_normal_mat4x4` は 4 次元ベクトルには存在しません。
> * **`min` / `max` の `NaN` と `-0.0` 挙動：** 各成分で `<` / `>` の単純比較を行うため、`NaN` が含まれる場合や `-0.0` と `+0.0` を比較した場合は第 2 引数（`other`）の成分が選択されます。[`MathF`](../System/MathF.md) の `min` / `max` とは挙動が異なります。
> * **構造体フィールド名と定数名：** `.NET` の `X`, `Y`, `Z`, `W` / `Zero`, `One`, `UnitX`, `UnitY`, `UnitZ`, `UnitW` を、Rust 規約に従い `x`, `y`, `z`, `w` および `ZERO`, `ONE`, `UNIT_X`, `UNIT_Y`, `UNIT_Z`, `UNIT_W` としています。

---

## 定義とフィールド一覧

```rust
#[repr(C)]
#[derive(Clone, Copy, Debug, Default, PartialEq)]
pub struct Vector4 {
    pub x: f32,
    pub y: f32,
    pub z: f32,
    pub w: f32,
}
```

C 互換メモリレイアウト（`#[repr(C)]`）で `x`, `y`, `z`, `w` が連続配置されます（合計 16 バイト、アライメント 4 バイト）。

| フィールド | 型 | 対応する .NET 11 フィールド | 説明 |
| :--- | :--- | :--- | :--- |
| `x` | `f32` | `Vector4.X` | X 成分 |
| `y` | `f32` | `Vector4.Y` | Y 成分 |
| `z` | `f32` | `Vector4.Z` | Z 成分 |
| `w` | `f32` | `Vector4.W` | W 成分 |

---

## 定数一覧

| 定数 | 型 | 値 | 対応する .NET 11 プロパティ |
| :--- | :--- | :--- | :--- |
| `ZERO` | `Vector4` | `(0.0, 0.0, 0.0, 0.0)` | `Vector4.Zero` |
| `ONE` | `Vector4` | `(1.0, 1.0, 1.0, 1.0)` | `Vector4.One` |
| `UNIT_X` | `Vector4` | `(1.0, 0.0, 0.0, 0.0)` | `Vector4.UnitX` |
| `UNIT_Y` | `Vector4` | `(0.0, 1.0, 0.0, 0.0)` | `Vector4.UnitY` |
| `UNIT_Z` | `Vector4` | `(0.0, 0.0, 1.0, 0.0)` | `Vector4.UnitZ` |
| `UNIT_W` | `Vector4` | `(0.0, 0.0, 0.0, 1.0)` | `Vector4.UnitW` |

---

## トレイト実装

`Eq`・`Ord`・`PartialOrd`・`Hash`・`Display`・`Index` は未実装です（浮動小数点 `NaN` の存在、およびパニックを発生させるインデクサを排除する設計のため）。

| トレイト | 振る舞い |
| :--- | :--- |
| `Clone`, `Copy` | 16 バイトの値コピーとして軽量に複製 |
| `Debug` | `Vector4 { x: ..., y: ..., z: ..., w: ... }` 形式で出力 |
| `Default` | `Vector4::ZERO`（`x: 0.0, y: 0.0, z: 0.0, w: 0.0`）を返す |
| `PartialEq` | 各成分 `x`, `y`, `z`, `w` を IEEE 754 の `f32` 等値比較で判定（`NaN` を含む場合は `false`、`-0.0 == +0.0` は `true`） |
| `Add<Vector4>`（`Output = Vector4`） | 成分ごとの加算 |
| `AddAssign<Vector4>` | 各成分への加算代入（`+=`） |
| `Sub<Vector4>`（`Output = Vector4`） | 成分ごとの減算 |
| `SubAssign<Vector4>` | 各成分への減算代入（`-=`） |
| `Mul<Vector4>`（`Output = Vector4`） | 成分ごとの乗算（アダマール積） |
| `Mul<f32>`（`Output = Vector4`） | 右側スカラー乗算（`v * s`） |
| `impl Mul<Vector4> for f32`（`Output = Vector4`） | 左側スカラー乗算（`s * v`） |
| `MulAssign<Vector4>` | 成分ごとの乗算代入（`*=`） |
| `MulAssign<f32>` | スカラー乗算代入（`*=`） |
| `Div<Vector4>`（`Output = Vector4`） | 成分ごとの除算（`0.0` 除算時は IEEE 754 に従い `±inf` または `NaN`） |
| `Div<f32>`（`Output = Vector4`） | スカラー除算（`v / s`） |
| `DivAssign<Vector4>` | 成分ごとの除算代入（`/=`） |
| `DivAssign<f32>` | スカラー除算代入（`/=`） |
| `Neg`（`Output = Vector4`） | 各成分の符号反転（`-self.x`, `-self.y`, `-self.z`, `-self.w`） |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new(x, y, z, w)` | `new Vector4(float, float, float, float)` | `Vector4` | 4 成分から構築（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#new) |
| `from_vec2(v, z, w)` | `new Vector4(Vector2, float, float)` | `Vector4` | `Vector2` と `z`, `w` から構築（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#from_vec2) |
| `from_vec3(v, w)` | `new Vector4(Vector3, float)` | `Vector4` | `Vector3` と `w` から構築（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#from_vec3) |
| `splat(value)` | `new Vector4(float)` | `Vector4` | 全成分を同一値で初期化（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#splat) |
| `get(self, index)` | `this[int]` | `Option<f32>` | 境界チェック付きで成分を取得（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#get) |
| `to_array(self)` | `CopyTo(float[])` | `[f32; 4]` | `[x, y, z, w]` 配列へ変換（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#to_array) |
| `from_array(values)` | `new Vector4(ReadOnlySpan<float>)` | `Vector4` | 長さ 4 の固定長配列から構築（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#from_array) |
| `try_from_slice(slice)` | `new Vector4(ReadOnlySpan<float>)` | `Option<Vector4>` | 先頭 4 要素以上のスライスから安全に構築 | [例](../../examples/System.Numerics/Vector4.md#try_from_slice) |
| `dot(self, other)` | `Vector4.Dot` | `f32` | 4 次元内積を算出（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#dot) |
| `length_squared(self)` | `LengthSquared()` | `f32` | 長さの二乗を算出（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#length_squared) |
| `length(self)` | `Length()` | `f32` | ユークリッド長を算出（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#length) |
| `distance_squared(self, other)` | `Vector4.DistanceSquared` | `f32` | 2 点間距離の二乗を算出（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#distance_squared) |
| `distance(self, other)` | `Vector4.Distance` | `f32` | 2 点間のユークリッド距離を算出（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#distance) |
| `normalize(self)` | `Vector4.Normalize` | `Vector4` | 長さで割った正規化ベクトルを返す（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#normalize) |
| `try_normalize(self)` | 独自拡張 | `Option<Vector4>` | 長さが非ゼロかつ有限のときのみ正規化（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#try_normalize) |
| `min(self, other)` | `Vector4.Min` | `Vector4` | 成分ごとの最小値を返す（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#min) |
| `max(self, other)` | `Vector4.Max` | `Vector4` | 成分ごとの最大値を返す（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#max) |
| `clamp(self, min, max)` | `Vector4.Clamp` | `Vector4` | 各成分を `[min, max]` 範囲に収める（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#clamp) |
| `lerp(self, other, amount)` | `Vector4.Lerp` | `Vector4` | 2 ベクトル間の線形補間（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#lerp) |
| `abs(self)` | `Vector4.Abs` | `Vector4` | 成分ごとの絶対値を返す（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#abs) |
| `sqrt(self)` | `Vector4.SquareRoot` | `Vector4` | 成分ごとの平方根を返す（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#sqrt) |
| `fma(left, right, addend)` | `Vector4.FusedMultiplyAdd` | `Vector4` | 単一丸め積和演算 `(left * right) + addend`（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#fma) |
| `multiply_add_estimate(left, right, addend)` | `Vector4.MultiplyAddEstimate` | `Vector4` | `fma` を委譲する厳密積和演算（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#multiply_add_estimate) |
| `transform_mat4x4(self, matrix)` | `Vector4.Transform(Vector4, Matrix4x4)` | `Vector4` | 行ベクトル規約でフル 4×4 変換（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#transform_mat4x4) |
| `transform_quat(self, rotation)` | `Vector4.Transform(Vector4, Quaternion)` | `Vector4` | `x, y, z` を四元数で回転し `w` を保持（`const fn`） | [例](../../examples/System.Numerics/Vector4.md#transform_quat) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.Numerics/Vector4.md#new)

```rust
pub const fn new(x: f32, y: f32, z: f32, w: f32) -> Self
```

指定した 4 つの `f32` 成分から新しい `Vector4` を構築します。

* **引数：**
  * `x: f32` — X 成分
  * `y: f32` — Y 成分
  * `z: f32` — Z 成分
  * `w: f32` — W 成分
* **戻り値：** 構築された `Vector4`
* **境界挙動：** 値の検証は行わず、`NaN`・無限大・`-0.0` を含めてそのまま格納します。`const` 文脈で評価できます。

### from_vec2

[コード例を見る](../../examples/System.Numerics/Vector4.md#from_vec2)

```rust
pub const fn from_vec2(v: Vector2, z: f32, w: f32) -> Self
```

[`Vector2`](./Vector2.md) の `(x, y)` 成分に `z`, `w` を追加して `Vector4` を構築します。

* **引数：**
  * `v: Vector2` — `x`, `y` 成分を提供する 2 次元ベクトル
  * `z: f32` — Z 成分
  * `w: f32` — W 成分
* **戻り値：** `(v.x, v.y, z, w)` を持つ `Vector4`
* **境界挙動：** 値の検証や変換は行わず各成分をそのまま格納します。`const` 文脈で評価できます。

### from_vec3

[コード例を見る](../../examples/System.Numerics/Vector4.md#from_vec3)

```rust
pub const fn from_vec3(v: Vector3, w: f32) -> Self
```

[`Vector3`](./Vector3.md) の `(x, y, z)` 成分に `w` を追加して `Vector4` を構築します。同次座標での点（`w = 1.0`）や方向ベクトル（`w = 0.0`）の作成に適しています。

* **引数：**
  * `v: Vector3` — `x`, `y`, `z` 成分を提供する 3 次元ベクトル
  * `w: f32` — W 成分
* **戻り値：** `(v.x, v.y, v.z, w)` を持つ `Vector4`
* **境界挙動：** 値の検証や変換は行わず各成分をそのまま格納します。`const` 文脈で評価できます。

### splat

[コード例を見る](../../examples/System.Numerics/Vector4.md#splat)

```rust
pub const fn splat(value: f32) -> Self
```

`x`, `y`, `z`, `w` のすべての成分に同じ `value` を設定した `Vector4` を返します。

* **引数：**
  * `value: f32` — 全成分に設定する値
* **戻り値：** `(value, value, value, value)` を持つ `Vector4`
* **境界挙動：** `NaN`・無限大・`-0.0` も全成分へそのまま複製します。`const` 文脈で評価できます。

### get

[コード例を見る](../../examples/System.Numerics/Vector4.md#get)

```rust
pub const fn get(self, index: usize) -> Option<f32>
```

0 始まりのインデックスを指定して成分を安全に取得します。`0` は `x`、`1` は `y`、`2` は `z`、`3` は `w` に対応します。

* **引数：**
  * `self` — 対象の `Vector4`
  * `index: usize` — 取得する成分のインデックス（`0`〜`3`）
* **戻り値：** `0`〜`3` なら `Some(f32)`、`4` 以上なら `None`
* **境界挙動：** 範囲外インデックスでもパニックせず `None` を返します。`const` 文脈で評価できます。

### to_array

[コード例を見る](../../examples/System.Numerics/Vector4.md#to_array)

```rust
pub const fn to_array(self) -> [f32; 4]
```

各成分を `[self.x, self.y, self.z, self.w]` の固定長配列へコピーして返します。

* **引数：**
  * `self` — 変換元の `Vector4`
* **戻り値：** `[f32; 4]`（先頭から `x`, `y`, `z`, `w`）
* **境界挙動：** 各 `f32` のビット表現をそのまま保持します。`const` 文脈で評価できます。

### from_array

[コード例を見る](../../examples/System.Numerics/Vector4.md#from_array)

```rust
pub const fn from_array(values: [f32; 4]) -> Self
```

長さ 4 の固定長配列 `[x, y, z, w]` から `Vector4` を構築します。

* **引数：**
  * `values: [f32; 4]` — `[x, y, z, w]` の順に並んだ配列
* **戻り値：** 構築された `Vector4`
* **境界挙動：** 型レベルで長さ 4 が保証されるため失敗しません。`const` 文脈で評価できます。

### try_from_slice

[コード例を見る](../../examples/System.Numerics/Vector4.md#try_from_slice)

```rust
pub fn try_from_slice(slice: &[f32]) -> Option<Self>
```

スライスの先頭 4 要素から `Vector4` を構築します。要素数が 5 以上の場合は先頭 4 要素だけを採用し、末尾の余剰要素は無視します。

* **引数：**
  * `slice: &[f32]` — 読み取り元の `f32` スライス
* **戻り値：** 要素数が 4 以上なら `Some(Vector4)`、4 未満なら `None`
* **境界挙動：** 空スライスや長さ 1〜3 のスライスに対してパニックせず `None` を返します。`const fn` ではありません。

### dot

[コード例を見る](../../examples/System.Numerics/Vector4.md#dot)

```rust
pub const fn dot(self, other: Self) -> f32
```

2 つの 4 次元ベクトルの内積 `self.x * other.x + self.y * other.y + self.z * other.z + self.w * other.w` を計算します。

* **引数：**
  * `self` — 左オペランドの `Vector4`
  * `other: Vector4` — 右オペランドの `Vector4`
* **戻り値：** 内積を表す `f32`
* **境界挙動：** 積と和は左から右の順で IEEE 754 `f32` 演算を行います。オーバーフロー時は `±inf`、無効演算時は `NaN` になります。

### length_squared

[コード例を見る](../../examples/System.Numerics/Vector4.md#length_squared)

```rust
pub const fn length_squared(self) -> f32
```

ベクトルの長さの二乗 `self.dot(self)` を返します。長さ同士の大小比較だけを行いたい場合に、平方根演算を省略できます。

* **引数：**
  * `self` — 対象の `Vector4`
* **戻り値：** `x * x + y * y + z * z + w * w` の `f32`
* **境界挙動：** 極端に大きな成分ではオーバーフローにより `+inf`、極端に小さな非ゼロ成分ではアンダーフローにより `0.0` になる場合があります。

### length

[コード例を見る](../../examples/System.Numerics/Vector4.md#length)

```rust
pub const fn length(self) -> f32
```

`MathF::sqrt(self.length_squared())` により 4 次元ユークリッド長（ノルム）を計算します。

* **引数：**
  * `self` — 対象の `Vector4`
* **戻り値：** 非負の `f32`（`NaN` 入力時は `NaN`）
* **境界挙動：** `length_squared()` を経由するため、成分が極端に大きいと `+inf`、極端に小さいと `0.0` になる場合があります。平方根は決定論的な [`MathF::sqrt`](../System/MathF.md#sqrt)（0.5 ULP 精度）を使用します。

### distance_squared

[コード例を見る](../../examples/System.Numerics/Vector4.md#distance_squared)

```rust
pub const fn distance_squared(self, other: Self) -> f32
```

2 点 `self` と `other` の 4 次元距離の二乗 `dx * dx + dy * dy + dz * dz + dw * dw` を返します（`dx = self.x - other.x`, `dy = self.y - other.y`, `dz = self.z - other.z`, `dw = self.w - other.w`）。

* **引数：**
  * `self` — 始点ベクトル
  * `other: Vector4` — 終点ベクトル
* **戻り値：** 距離の二乗を表す `f32`
* **境界挙動：** 差分または二乗和のオーバーフロー時は `+inf`、アンダーフロー時は `0.0`、`NaN` を含む場合は `NaN` を返します。

### distance

[コード例を見る](../../examples/System.Numerics/Vector4.md#distance)

```rust
pub const fn distance(self, other: Self) -> f32
```

`MathF::sqrt(self.distance_squared(other))` により 2 点間の 4 次元ユークリッド距離を計算します。

* **引数：**
  * `self` — 始点ベクトル
  * `other: Vector4` — 終点ベクトル
* **戻り値：** 距離を表す非負の `f32`
* **境界挙動：** `distance_squared` の計算結果がオーバーフローすると `+inf`、アンダーフローすると `0.0` を返します。平方根は決定論的な [`MathF::sqrt`](../System/MathF.md#sqrt) を使用します。

### normalize

[コード例を見る](../../examples/System.Numerics/Vector4.md#normalize)

```rust
pub const fn normalize(self) -> Self
```

`.NET` の `Vector4.Normalize` と互換な方式で、各成分を `self.length()` で除算した単位ベクトルを返します。

* **引数：**
  * `self` — 正規化する `Vector4`
* **戻り値：** `(self.x / len, self.y / len, self.z / len, self.w / len)` の `Vector4`
* **境界挙動：** ゼロベクトルでは `0.0 / 0.0` となり全成分が `NaN` になります。長さが `+inf` にオーバーフローした場合、有限成分は `0.0`、無限大成分は `NaN` になります。安全性を要する場面では [`try_normalize`](#try_normalize) を使用してください。

### try_normalize

[コード例を見る](../../examples/System.Numerics/Vector4.md#try_normalize)

```rust
pub const fn try_normalize(self) -> Option<Self>
```

`len = self.length()` が非ゼロかつ有限である場合のみ、各成分を `len` で除算した正規化ベクトルを返します。

* **引数：**
  * `self` — 正規化する `Vector4`
* **戻り値：** 有効に正規化できた場合は `Some(Vector4)`、ゼロ長または非有限長の場合は `None`
* **境界挙動：** ゼロベクトル・`NaN`・`±inf` を含むベクトルに加え、二乗和のオーバーフローで `len == +inf` となる極大ベクトルやアンダーフローで `len == 0.0` となる極小ベクトルでもパニックせず `None` を返します。

### min

[コード例を見る](../../examples/System.Numerics/Vector4.md#min)

```rust
pub const fn min(self, other: Self) -> Self
```

各成分について `if self.c < other.c { self.c } else { other.c }` を適用し、成分ごとの最小値を返します。

* **引数：**
  * `self` — 第 1 ベクトル
  * `other: Vector4` — 第 2 ベクトル
* **戻り値：** 各成分の最小値からなる `Vector4`
* **境界挙動：** どちらかの成分が `NaN` の場合、`<` 比較が `false` になるため `other` 側の成分が返ります。`-0.0` と `+0.0` を比較した場合も `other` 側の符号が返ります。

### max

[コード例を見る](../../examples/System.Numerics/Vector4.md#max)

```rust
pub const fn max(self, other: Self) -> Self
```

各成分について `if self.c > other.c { self.c } else { other.c }` を適用し、成分ごとの最大値を返します。

* **引数：**
  * `self` — 第 1 ベクトル
  * `other: Vector4` — 第 2 ベクトル
* **戻り値：** 各成分の最大値からなる `Vector4`
* **境界挙動：** どちらかの成分が `NaN` の場合、`>` 比較が `false` になるため `other` 側の成分が返ります。`-0.0` と `+0.0` を比較した場合も `other` 側の符号が返ります。

### clamp

[コード例を見る](../../examples/System.Numerics/Vector4.md#clamp)

```rust
pub const fn clamp(self, min: Self, max: Self) -> Self
```

`self.min(max).max(min)` により、各成分を `[min, max]` の閉区間へ収めます。

* **引数：**
  * `self` — 制限対象の `Vector4`
  * `min: Vector4` — 成分ごとの下限ベクトル
  * `max: Vector4` — 成分ごとの上限ベクトル
* **戻り値：** 範囲内にクランプされた `Vector4`
* **境界挙動：** ある成分で `min > max` となっている場合、パニックやエラーにはならず、後の `.max(min)` が適用されて `min` 側の値が優先されます。

### lerp

[コード例を見る](../../examples/System.Numerics/Vector4.md#lerp)

```rust
pub const fn lerp(self, other: Self, amount: f32) -> Self
```

`inv = 1.0 - amount` とし、各成分について `self.c * inv + other.c * amount` による線形補間を計算します。

* **引数：**
  * `self` — 補間開始ベクトル（`amount == 0.0` に対応）
  * `other: Vector4` — 補間終了ベクトル（`amount == 1.0` に対応）
  * `amount: f32` — 補間係数
* **戻り値：** 線形補間された `Vector4`
* **境界挙動：** `amount` を `[0.0, 1.0]` に制限しないため、`0.0` 未満や `1.0` 超を指定すると外挿結果を返します。

### abs

[コード例を見る](../../examples/System.Numerics/Vector4.md#abs)

```rust
pub const fn abs(self) -> Self
```

各成分に [`MathF::abs`](../System/MathF.md#abs) を適用し、符号ビットをクリアした絶対値ベクトルを返します。

* **引数：**
  * `self` — 対象の `Vector4`
* **戻り値：** 成分ごとの絶対値を持つ `Vector4`
* **境界挙動：** `-0.0` は `+0.0`、`-inf` は `+inf`、`NaN` は符号ビットがクリアされた `NaN` になります。

### sqrt

[コード例を見る](../../examples/System.Numerics/Vector4.md#sqrt)

```rust
pub const fn sqrt(self) -> Self
```

各成分に決定論的な [`MathF::sqrt`](../System/MathF.md#sqrt)（0.5 ULP 精度）を適用した平方根ベクトルを返します。

* **引数：**
  * `self` — 対象の `Vector4`
* **戻り値：** 成分ごとの平方根を持つ `Vector4`
* **境界挙動：** 負の値を持つ成分は `NaN`、`-0.0` は `-0.0`、`+inf` は `+inf` を返します。

### fma

[コード例を見る](../../examples/System.Numerics/Vector4.md#fma)

```rust
pub const fn fma(left: Self, right: Self, addend: Self) -> Self
```

各成分に対して [`MathF::fma`](../System/MathF.md#fma) による単一丸め（0 ULP 厳密）の積和演算 `(left * right) + addend` を実行します。

* **引数：**
  * `left: Vector4` — 乗算の左オペランド
  * `right: Vector4` — 乗算の右オペランド
  * `addend: Vector4` — 積に加算するベクトル
* **戻り値：** 成分ごとの厳密積和演算結果 `Vector4`
* **境界挙動：** 中間積の丸めや桁落ちによる誤差を挟まず、最後の 1 回のみ IEEE 754 最近接偶数丸めを行います。

### multiply_add_estimate

[コード例を見る](../../examples/System.Numerics/Vector4.md#multiply_add_estimate)

```rust
pub const fn multiply_add_estimate(left: Self, right: Self, addend: Self) -> Self
```

`.NET` の `Vector4.MultiplyAddEstimate` に対応する関連関数です。`dotrs` では内部でそのまま [`fma`](#fma) を呼び出すため、CPU 命令セットに依存しない決定論的な厳密積和演算（単一丸め・0 ULP）を返します。

* **引数：**
  * `left: Vector4` — 乗算の左オペランド
  * `right: Vector4` — 乗算の右オペランド
  * `addend: Vector4` — 積に加算するベクトル
* **戻り値：** `Vector4::fma(left, right, addend)` とビット一致する `Vector4`
* **境界挙動：** すべての特殊値・丸め挙動は [`fma`](#fma) と同一です。

### transform_mat4x4

[コード例を見る](../../examples/System.Numerics/Vector4.md#transform_mat4x4)

```rust
pub const fn transform_mat4x4(self, matrix: Matrix4x4) -> Self
```

行ベクトル規約 `v' = (x, y, z, w) * matrix` により、[`Matrix4x4`](./Matrix4x4.md) の全 16 要素を用いて 4 次元同次ベクトルを変換します。

* **引数：**
  * `self` — 変換対象の 4 次元ベクトル
  * `matrix: Matrix4x4` — 変換行列
* **戻り値：** 全 4 成分（`x`, `y`, `z`, `w`）が計算された `Vector4`
* **境界挙動：** `w` による透視除算は自動では行いません。射影行列を適用した後に正規化デバイス座標を得る場合は、呼び出し側で `w` が非ゼロかつ有限であることを確認したうえで各成分を除算してください。

### transform_quat

[コード例を見る](../../examples/System.Numerics/Vector4.md#transform_quat)

```rust
pub const fn transform_quat(self, rotation: Quaternion) -> Self
```

内部で `Vector3::new(self.x, self.y, self.z).transform_quat(rotation)` を実行して `(x, y, z)` 成分を回転させ、`w` 成分は元の値をそのまま保持して返します。

* **引数：**
  * `self` — 回転対象の `Vector4`
  * `rotation: Quaternion` — 回転を表す単位四元数
* **戻り値：** `(x, y, z)` が回転され、`w` が保持された `Vector4`
* **境界挙動：** 関数内部で `rotation` の正規化は行いません。非単位四元数を渡すと `(x, y, z)` の長さがスケーリングされるため、必要に応じて事前に `Quaternion::normalize` または `Quaternion::try_normalize` を適用してください。
