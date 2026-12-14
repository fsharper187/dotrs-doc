[仕様トップ](../../index.md) > [System.Text.Json](../index.md) > JsonNumber ｜ [この型のコード例一覧へ](../../../examples/System.Text.Json/types/JsonNumber.md)

# JsonNumber

64 ビット符号なし整数（`u64`）・符号付き整数（`i64`）・有限倍精度浮動小数点数（`f64`）の表現種別を損失なく保持する JSON 数値型です。[`JsonValue::Number`](../JsonValue.md) のペイロードとして利用されます。

* **名前空間：** `dotrs::System::Text::Json`（`dotrs::prelude::JsonNumber` でも再公開）
* **対応する .NET 11 型：** なし（`JsonElement` の数値取得と 64 ビット整数精度保持を担う `dotrs` 独自型）
* **必要な Cargo Feature：** `json`（デフォルト有効）
* **導出トレイト：** `Clone`, `Copy`, `Debug`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **64 ビット整数と `f64` の厳密な分離：** JavaScript 数値や `f64` 一本化では `i64::MIN` や `u64::MAX`（53 ビットを超える整数）の精度が失われますが、`JsonNumber` は非負整数・負整数・有限 `f64` を内部で別表現として保持するため、往復変換でもビット精度が保たれます。
> * **非有限値の型レベル排除：** `from_f64` は `NaN` や `Infinity` に対してパニックや不正値生成を行わず `None` を返します。そのため、`JsonNumber` のインスタンスは常に有効な RFC 8259 数値であることが保証されます。
> * **完全 `const fn` API：** 全 9 個の公開メソッドが `const fn` として実装されており、コンパイル時定数の構築・検査が可能です。
> * **表現種別を区別する `PartialEq` と整数風 `Display` 補正：** `PartialEq` は内部表現の一致を比較するため、`JsonNumber::from_i64(1)` と `JsonNumber::from_f64(1.0)` は等値になりません。また `Display` は `Float` 表現で小数点や指数部が付かない場合（例：`3.0`）に末尾へ `".0"` を補って出力します。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_u64` | 独自拡張 | `Self` | `u64` から `JsonNumber` を生成します（`const fn`） | [例](../../../examples/System.Text.Json/types/JsonNumber.md#from_u64) |
| `from_i64` | 独自拡張 | `Self` | `i64` から `JsonNumber` を生成します（`const fn`） | [例](../../../examples/System.Text.Json/types/JsonNumber.md#from_i64) |
| `from_f64` | 独自拡張 | `Option<Self>` | 有限の `f64` から `JsonNumber` を生成します（`const fn`） | [例](../../../examples/System.Text.Json/types/JsonNumber.md#from_f64) |
| `is_u64` | 独自拡張 | `bool` | 非負 64 ビット整数表現として保持されているかを判定します（`const fn`） | [例](../../../examples/System.Text.Json/types/JsonNumber.md#is_u64) |
| `is_i64` | 独自拡張 | `bool` | 符号付き 64 ビット整数範囲（`i64::MIN..=i64::MAX`）の整数表現かを判定します（`const fn`） | [例](../../../examples/System.Text.Json/types/JsonNumber.md#is_i64) |
| `is_f64` | 独自拡張 | `bool` | 浮動小数点表現として保持されているかを判定します（`const fn`） | [例](../../../examples/System.Text.Json/types/JsonNumber.md#is_f64) |
| `as_u64` | `JsonElement.TryGetUInt64` | `Option<u64>` | 非負整数表現の場合に `u64` 値を取り出します（`const fn`） | [例](../../../examples/System.Text.Json/types/JsonNumber.md#as_u64) |
| `as_i64` | `JsonElement.TryGetInt64` | `Option<i64>` | `i64` 範囲に収まる整数表現の場合に `i64` 値を取り出します（`const fn`） | [例](../../../examples/System.Text.Json/types/JsonNumber.md#as_i64) |
| `as_f64` | `JsonElement.TryGetDouble` | `f64` | 整数表現の変換を含め `f64` 値として取得します（`const fn`） | [例](../../../examples/System.Text.Json/types/JsonNumber.md#as_f64) |

## メソッド詳細

### from_u64
[コード例を見る](../../../examples/System.Text.Json/types/JsonNumber.md#from_u64)

```rust
pub const fn from_u64(value: u64) -> Self
```

64 ビット符号なし整数 `value` を保持する `JsonNumber` を生成します。

* **引数：**
  * `value: u64` — 格納する非負整数
* **戻り値：** 非負整数表現の `JsonNumber`

### from_i64
[コード例を見る](../../../examples/System.Text.Json/types/JsonNumber.md#from_i64)

```rust
pub const fn from_i64(value: i64) -> Self
```

64 ビット符号付き整数 `value` から `JsonNumber` を生成します。`value >= 0` の場合は内部的に `u64` と同じ非負整数表現で格納されるため、`JsonNumber::from_i64(10) == JsonNumber::from_u64(10)` となります。

* **引数：**
  * `value: i64` — 格納する符号付き整数
* **戻り値：** 整数表現の `JsonNumber`

### from_f64
[コード例を見る](../../../examples/System.Text.Json/types/JsonNumber.md#from_f64)

```rust
pub const fn from_f64(value: f64) -> Option<Self>
```

有限の `f64` 値から浮動小数点表現の `JsonNumber` を生成します。

* **引数：**
  * `value: f64` — 格納する浮動小数点数
* **戻り値：** `value.is_finite()` が `true` であれば `Some(JsonNumber)`、`NaN` または `Infinity` / `-Infinity` の場合は `None`

### is_u64
[コード例を見る](../../../examples/System.Text.Json/types/JsonNumber.md#is_u64)

```rust
pub const fn is_u64(&self) -> bool
```

内部表現が非負整数（`0..=u64::MAX`）であるかを判定します。

* **引数：** なし
* **戻り値：** 非負整数表現であれば `true`、負整数または浮動小数点表現であれば `false`

### is_i64
[コード例を見る](../../../examples/System.Text.Json/types/JsonNumber.md#is_i64)

```rust
pub const fn is_i64(&self) -> bool
```

内部表現が整数かつ `i64::MIN..=i64::MAX` の範囲に収まるかを判定します。

* **引数：** なし
* **戻り値：** 負整数、または `u <= i64::MAX as u64` を満たす非負整数であれば `true`。`i64::MAX` を超える `u64` や浮動小数点表現の場合は `false`

### is_f64
[コード例を見る](../../../examples/System.Text.Json/types/JsonNumber.md#is_f64)

```rust
pub const fn is_f64(&self) -> bool
```

内部表現が浮動小数点数であるかを判定します。

* **引数：** なし
* **戻り値：** 浮動小数点表現であれば `true`、整数表現であれば `false`

### as_u64
[コード例を見る](../../../examples/System.Text.Json/types/JsonNumber.md#as_u64)

```rust
pub const fn as_u64(&self) -> Option<u64>
```

非負整数表現の値を `u64` として取り出します。

* **引数：** なし
* **戻り値：** 非負整数表現の場合は `Some(u64)`、負整数または浮動小数点表現の場合は `None`

### as_i64
[コード例を見る](../../../examples/System.Text.Json/types/JsonNumber.md#as_i64)

```rust
pub const fn as_i64(&self) -> Option<i64>
```

`i64` の表現範囲に収まる整数値を `i64` として取り出します。

* **引数：** なし
* **戻り値：** 負整数、または `u <= i64::MAX as u64` の非負整数であれば `Some(i64)`。`i64::MAX` 超の整数や浮動小数点表現の場合は `None`

### as_f64
[コード例を見る](../../../examples/System.Text.Json/types/JsonNumber.md#as_f64)

```rust
pub const fn as_f64(&self) -> f64
```

保持している数値を `f64` として返します。整数表現で保持されている場合も `as f64` により倍精度浮動小数点数へ変換して返します。

* **引数：** なし
* **戻り値：** `f64` 値（53 ビットを超える整数では丸めが発生する場合があります）

## トレイト実装

* **`Clone`, `Copy`, `Debug`**
* **`PartialEq`：** 同じ表現種別（非負整数同士・負整数同士・浮動小数点同士）のときのみ値を比較し、表現種別が異なる場合は `false` を返します。
* **`core::fmt::Display`：** 整数は 10 進整数表記、浮動小数点数は文字列中に `.`・`e`・`E` が含まれない場合に `.0` を補った表記を出力します。
* **[`JsonSerialize`](./JsonTraits.md) / [`JsonDeserialize`](./JsonTraits.md)：** JSON 数値リテラルとして直接直列化・復元します。
* **`From<JsonNumber> for JsonValue`：** [`JsonValue::Number`](../JsonValue.md) へ変換します。
