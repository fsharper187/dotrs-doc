[仕様トップ](../index.md) > [System](./index.md) > Decimal ｜ [このクラスのコード例一覧へ](../../examples/System/Decimal.md)

# Decimal

96 bit 整数仮数（`lo`, `mid`, `hi`）と符号ビット、および `0..=28` 桁の 10 進スケールを持つ 16 バイト（4 バイトアライン）の 10 進固定小数点数値型です。IEEE 754 浮動小数点数（`f64` / `f32`）で生じる 2 進浮動小数点誤差（`0.1 + 0.2 != 0.3` 等）を排除し、通貨計算や会計・税率計算などの厳密な 10 進演算を `#![no_std]`・Panic-Free で提供します。

* **名前空間：** `dotrs::System::Decimal`（`dotrs::prelude::Decimal` でも再公開）
* **対応する .NET 11 型：** `System.Decimal`
* **必要な Cargo Feature：** なし（常時有効。ただし `JsonSerialize` / `JsonDeserialize` / `From<Decimal> for JsonValue` の JSON 連携のみ `json` Feature が必要）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **例外の廃止と Panic-Free 演算：** .NET 11 の `decimal` はオーバーフローやゼロ除算で `OverflowException` / `DivideByZeroException` を送出しますが、`dotrs` ではオーバーフローやゼロ除算を `Option<Decimal>` で安全に検出できる `checked_*` 系メソッドと、飽和値を返す `saturating_*` 系メソッドを分離しています。
> * **算術演算子の飽和／ゼロ安全契約：** Rust の標準算術演算子（`+`, `-`, `*`, `/`, `%`, `+=`, `-=`, `*=`, `/=`, `%=`）はパニックを起こさないよう設計されています。`+` / `-` / `*` はオーバーフロー時に `Decimal::MIN` または `Decimal::MAX` へ飽和し、`/` はゼロ除算時に `Decimal::ZERO`・オーバーフロー時に符号に応じた `MIN`/`MAX` へ飽和し、`%` はゼロ除算・中間オーバーフロー時に `Decimal::ZERO` を返します。厳密なエラー検出が必要な場合は必ず `checked_add` / `checked_sub` / `checked_mul` / `checked_div` / `checked_rem` を使用してください。
> * **正規化と `Eq` / `Hash` 契約：** `1.50`（スケール 2）と `1.5`（スケール 1）のように表示上の末尾ゼロ桁数が異なっても、比較（`PartialEq`, `Ord`）および `Hash` は末尾ゼロを除去した正規化値で評価されるため、`Dictionary` や `HashSet` のキーとして一貫して一致します。一方、`Display` 出力および `scale()` は構築時・演算時のスケールを保持します（`checked_div` の割り切り時など一部演算を除く）。
> * **数値構築・パースの `Option` / `Result` 返却：** スケール超過（`> 28`）、96 bit 仮数超過、不正なビットフラグ、パース失敗はすべて `None` または `Err(DecimalParseError)` を返します。
> * **定数名の命名：** Rust の定数規約に従い `ZERO`, `ONE`, `MINUS_ONE`, `TWO`, `TEN`, `ONE_HUNDRED`, `ONE_THOUSAND`, `MAX`, `MIN`, `MAX_SCALE` のように `SCREAMING_SNAKE_CASE` で提供し、.NET にはない `TWO`, `TEN`, `ONE_HUNDRED`, `ONE_THOUSAND`, `MAX_SCALE` を追加しています。
> * **JSON シリアライズ保護（`json` Feature）：** 29 桁精度を IEEE 754 `f64` への変換で欠損させないため、`JsonSerialize` および `From<Decimal> for JsonValue` は固定小数点文字列として出力します。`JsonDeserialize` は JSON 文字列と JSON 数値の双方を受理します。

---

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `Decimal::MAX_SCALE` | `u8` | `28`（サポートされる最大の 10 進スケール＝小数点以下桁数） |
| `Decimal::ZERO` | `Decimal` | `0`（符号なし・スケール `0`） |
| `Decimal::ONE` | `Decimal` | `1` |
| `Decimal::MINUS_ONE` | `Decimal` | `-1` |
| `Decimal::TWO` | `Decimal` | `2` |
| `Decimal::TEN` | `Decimal` | `10` |
| `Decimal::ONE_HUNDRED` | `Decimal` | `100` |
| `Decimal::ONE_THOUSAND` | `Decimal` | `1000` |
| `Decimal::MAX` | `Decimal` | 表現可能な最大値（`+79_228_162_514_264_337_593_543_950_335`、96 bit 全ビット `1`・スケール `0`） |
| `Decimal::MIN` | `Decimal` | 表現可能な最小値（`-79_228_162_514_264_337_593_543_950_335`、96 bit 全ビット `1`・負符号・スケール `0`） |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_parts` | `new decimal(int, int, int, bool, byte)` | `Option<Self>` | 符号付 32 bit パーツ 5 要素から構築 | [例](../../examples/System/Decimal.md#from_parts) |
| `to_parts` | `decimal.GetBits` 相当の分解 | `(i32, i32, i32, bool, u8)` | 符号付 32 bit パーツ 5 要素へ分解 | [例](../../examples/System/Decimal.md#to_parts) |
| `from_u32_parts` | なし（dotrs 独自拡張） | `Option<Self>` | 符号なし 32 bit パーツ 5 要素から構築 | [例](../../examples/System/Decimal.md#from_u32_parts) |
| `to_u32_parts` | なし（dotrs 独自拡張） | `(u32, u32, u32, bool, u8)` | 符号なし 32 bit パーツ 5 要素へ分解 | [例](../../examples/System/Decimal.md#to_u32_parts) |
| `from_bits` | `new decimal(int[])` | `Option<Self>` | `[lo, mid, hi, flags]` 配列から構築 | [例](../../examples/System/Decimal.md#from_bits) |
| `to_bits` | `decimal.GetBits(decimal)` | `[i32; 4]` | `[lo, mid, hi, flags]` 配列へ変換 | [例](../../examples/System/Decimal.md#to_bits) |
| `from_i128_with_scale` | なし（dotrs 独自拡張） | `Option<Self>` | 符号付 128 bit 仮数とスケールから構築 | [例](../../examples/System/Decimal.md#from_i128_with_scale) |
| `from_u128_with_scale` | なし（dotrs 独自拡張） | `Option<Self>` | 符号なし 128 bit 仮数・符号・スケールから構築 | [例](../../examples/System/Decimal.md#from_u128_with_scale) |
| `new` | なし（簡便コンストラクタ） | `Option<Self>` | `i64` 仮数とスケールから構築 | [例](../../examples/System/Decimal.md#new) |
| `from_i64` | `(decimal)(long)` | `Self` | `i64` からスケール `0` で構築 | [例](../../examples/System/Decimal.md#from_i64) |
| `from_u64` | `(decimal)(ulong)` | `Self` | `u64` からスケール `0` で構築 | [例](../../examples/System/Decimal.md#from_u64) |
| `scale` | `decimal.Scale` | `u8` | 10 進スケール（`0..=28`）を取得 | [例](../../examples/System/Decimal.md#scale) |
| `is_zero` | `d == 0m` 相当 | `bool` | 値がゼロかを判定 | [例](../../examples/System/Decimal.md#is_zero) |
| `is_negative` | `decimal.IsNegative` | `bool` | 厳密に負（`< 0`）かを判定 | [例](../../examples/System/Decimal.md#is_negative) |
| `is_integer` | `decimal.IsInteger` | `bool` | 正規化後の値が整数かを判定 | [例](../../examples/System/Decimal.md#is_integer) |
| `signum` | `Math.Sign(decimal)` 相当 | `i32` | 符号（`-1`, `0`, `1`）を返す | [例](../../examples/System/Decimal.md#signum) |
| `abs` | `Math.Abs(decimal)` | `Self` | 絶対値を返す | [例](../../examples/System/Decimal.md#abs) |
| `mantissa_u128` | なし（dotrs 独自拡張） | `u128` | 符号なし 96 bit 仮数を `u128` で取得 | [例](../../examples/System/Decimal.md#mantissa_u128) |
| `mantissa_i128` | なし（dotrs 独自拡張） | `i128` | 符号付仮数を `i128` で取得 | [例](../../examples/System/Decimal.md#mantissa_i128) |
| `normalize` | なし（dotrs 独自拡張） | `Self` | 末尾ゼロと負のゼロを除去して正規化 | [例](../../examples/System/Decimal.md#normalize) |
| `checked_neg` | `decimal.Negate` | `Option<Self>` | 符号反転値を返す | [例](../../examples/System/Decimal.md#checked_neg) |
| `checked_add` | `decimal.Add` | `Option<Self>` | オーバーフロー検査付き加算 | [例](../../examples/System/Decimal.md#checked_add) |
| `checked_sub` | `decimal.Subtract` | `Option<Self>` | オーバーフロー検査付き減算 | [例](../../examples/System/Decimal.md#checked_sub) |
| `checked_mul` | `decimal.Multiply` | `Option<Self>` | オーバーフロー検査付き乗算 | [例](../../examples/System/Decimal.md#checked_mul) |
| `saturating_add` | なし（dotrs 独自拡張） | `Self` | オーバーフロー時に `MIN`/`MAX` へ飽和する加算 | [例](../../examples/System/Decimal.md#saturating_add) |
| `saturating_sub` | なし（dotrs 独自拡張） | `Self` | オーバーフロー時に `MIN`/`MAX` へ飽和する減算 | [例](../../examples/System/Decimal.md#saturating_sub) |
| `saturating_mul` | なし（dotrs 独自拡張） | `Self` | オーバーフロー時に `MIN`/`MAX` へ飽和する乗算 | [例](../../examples/System/Decimal.md#saturating_mul) |
| `checked_div` | `decimal.Divide` | `Option<Self>` | 検査付き精密除算（既定 `ToEven`） | [例](../../examples/System/Decimal.md#checked_div) |
| `checked_div_with_rounding` | なし（dotrs 独自拡張） | `Option<Self>` | 丸めモード指定付きの 192 bit 精密除算 | [例](../../examples/System/Decimal.md#checked_div_with_rounding) |
| `checked_rem` | `decimal.Remainder` | `Option<Self>` | ゼロ除算検査付き剰余 | [例](../../examples/System/Decimal.md#checked_rem) |
| `round` | `decimal.Round(decimal, int)` | `Self` | 指定桁数へ `ToEven` で丸める | [例](../../examples/System/Decimal.md#round) |
| `round_with_mode` | `decimal.Round(decimal, int, MidpointRounding)` | `Self` | 丸めモード指定付きで指定桁数へ丸める | [例](../../examples/System/Decimal.md#round_with_mode) |
| `trunc` | `decimal.Truncate` | `Self` | `0` 方向へ切り捨てた整数部を返す | [例](../../examples/System/Decimal.md#trunc) |
| `floor` | `decimal.Floor` | `Self` | 負の無限大方向へ切り下げた整数を返す | [例](../../examples/System/Decimal.md#floor) |
| `ceil` | `decimal.Ceiling` | `Self` | 正の無限大方向へ切り上げた整数を返す | [例](../../examples/System/Decimal.md#ceil) |
| `fract` | なし（dotrs 独自拡張） | `Self` | 小数部（`self - self.trunc()`）を返す | [例](../../examples/System/Decimal.md#fract) |
| `to_i64` | `decimal.ToInt64` 相当 | `Option<i64>` | 整数部を `i64` へ変換 | [例](../../examples/System/Decimal.md#to_i64) |
| `to_u64` | `decimal.ToUInt64` 相当 | `Option<u64>` | 整数部を `u64` へ変換 | [例](../../examples/System/Decimal.md#to_u64) |
| `to_i128` | `(Int128)decimal` 相当 | `Option<i128>` | 整数部を `i128` へ変換 | [例](../../examples/System/Decimal.md#to_i128) |
| `try_from_f64` | `(decimal)double` 相当 | `Option<Self>` | `f64` から `Decimal` へ安全に変換 | [例](../../examples/System/Decimal.md#try_from_f64) |
| `to_f64` | `decimal.ToDouble` | `f64` | `f64` へ変換 | [例](../../examples/System/Decimal.md#to_f64) |
| `try_parse` | `decimal.TryParse` | `Option<Self>` | 文字列をパース（失敗時 `None`） | [例](../../examples/System/Decimal.md#try_parse) |
| `parse` | `decimal.Parse` | `Result<Self, DecimalParseError>` | 文字列をパース（失敗理由を返却） | [例](../../examples/System/Decimal.md#parse) |

---

## メソッド詳細

### from_parts

[コード例を見る](../../examples/System/Decimal.md#from_parts)

```rust
pub const fn from_parts(
    lo: i32,
    mid: i32,
    hi: i32,
    is_negative: bool,
    scale: u8,
) -> Option<Self>
```

.NET の `new decimal(int lo, int mid, int hi, bool isNegative, byte scale)` に相当する、符号付 32 bit 仮数パーツと符号・スケールからの `const` コンストラクタです。内部的には各 32 bit パーツを `u32` へビット再解釈し `from_u32_parts` へ委譲します。

* **引数：**
  * `lo: i32` — 96 bit 仮数の下位 32 bit
  * `mid: i32` — 96 bit 仮数の中位 32 bit
  * `hi: i32` — 96 bit 仮数の上位 32 bit
  * `is_negative: bool` — 負符号フラグ（`true` で負）
  * `scale: u8` — 10 進スケール（`0..=28`）
* **戻り値：** 構築された `Decimal`（不正時は `None`）
* **エラー条件：** `scale > 28`（`Decimal::MAX_SCALE` 超過）の場合は `None` を返します。
* **境界挙動：** 仮数 `(0, 0, 0)` に `is_negative = true`, `scale = 2` を渡した場合も構築自体は成功し、生のパーツ情報は保持されます（ただし `is_zero()` は `true`、`is_negative()` は `false`、`Decimal::ZERO` と等値扱いになります）。

### to_parts

[コード例を見る](../../examples/System/Decimal.md#to_parts)

```rust
pub const fn to_parts(&self) -> (i32, i32, i32, bool, u8)
```

内部表現を .NET 互換の符号付 32 bit パーツ `(lo, mid, hi, is_negative, scale)` へ分解します。

* **引数：** `&self`
* **戻り値：** `(lo: i32, mid: i32, hi: i32, is_negative: bool, scale: u8)` のタプル
* **境界挙動：** 仮数が `0` で符号ビットが立っている生値では、`is_negative` は生の符号ビット（`true`）をそのまま返します。

### from_u32_parts

[コード例を見る](../../examples/System/Decimal.md#from_u32_parts)

```rust
pub const fn from_u32_parts(
    lo: u32,
    mid: u32,
    hi: u32,
    is_negative: bool,
    scale: u8,
) -> Option<Self>
```

符号なし 32 bit 仮数パーツ `(lo, mid, hi)` と符号・スケールから `Decimal` を構築します。

* **引数：**
  * `lo: u32` — 下位 32 bit
  * `mid: u32` — 中位 32 bit
  * `hi: u32` — 上位 32 bit
  * `is_negative: bool` — 負符号フラグ
  * `scale: u8` — 10 進スケール（`0..=28`）
* **戻り値：** 構築された `Decimal`（`scale > 28` の場合は `None`）

### to_u32_parts

[コード例を見る](../../examples/System/Decimal.md#to_u32_parts)

```rust
pub const fn to_u32_parts(&self) -> (u32, u32, u32, bool, u8)
```

符号なし 32 bit パーツ `(lo, mid, hi, is_negative, scale)` へ分解します。

* **引数：** `&self`
* **戻り値：** `(lo: u32, mid: u32, hi: u32, is_negative: bool, scale: u8)`

### from_bits

[コード例を見る](../../examples/System/Decimal.md#from_bits)

```rust
pub const fn from_bits(bits: [i32; 4]) -> Option<Self>
```

.NET の `decimal.GetBits` 互換の 4 要素配列 `[lo, mid, hi, flags]` から `Decimal` を復元します。

* **引数：**
  * `bits: [i32; 4]` — `[lo, mid, hi, flags]`。`flags` は bit 31 が符号（`0x8000_0000`）、bits 16..=23 がスケール（`0..=28`）で、それ以外の予約ビット（bits 0..=15 および bits 24..=30）はすべて `0` である必要があります。
* **戻り値：** 復元された `Decimal`（不正時は `None`）
* **エラー条件：** `flags` の予約ビットに非ゼロのビットが含まれる場合、またはスケールが `28` を超える場合は `None` を返します。

### to_bits

[コード例を見る](../../examples/System/Decimal.md#to_bits)

```rust
pub const fn to_bits(&self) -> [i32; 4]
```

.NET の `decimal.GetBits` と互換性のある 4 要素配列 `[lo, mid, hi, flags]` を返します。

* **引数：** `&self`
* **戻り値：** `[lo, mid, hi, flags]` の 4 要素 `i32` 配列

### from_i128_with_scale

[コード例を見る](../../examples/System/Decimal.md#from_i128_with_scale)

```rust
pub const fn from_i128_with_scale(mantissa: i128, scale: u8) -> Option<Self>
```

符号付 128 bit 整数仮数 `mantissa` と 10 進スケール `scale` から `Decimal`（値 = `mantissa * 10^(-scale)`）を構築します。

* **引数：**
  * `mantissa: i128` — 符号付仮数値
  * `scale: u8` — 小数点以下桁数（`0..=28`）
* **戻り値：** 構築された `Decimal`（範囲外時は `None`）
* **エラー条件：** `scale > 28` の場合、または `mantissa` の絶対値が 96 bit 最大値 `(1u128 << 96) - 1`（`79_228_162_514_264_337_593_543_950_335`）を超える場合は `None` を返します。

### from_u128_with_scale

[コード例を見る](../../examples/System/Decimal.md#from_u128_with_scale)

```rust
pub const fn from_u128_with_scale(
    mantissa: u128,
    is_negative: bool,
    scale: u8,
) -> Option<Self>
```

符号なし 128 bit 整数仮数・符号フラグ・スケールから `Decimal` を構築します。

* **引数：**
  * `mantissa: u128` — 符号なし仮数値
  * `is_negative: bool` — 負符号フラグ
  * `scale: u8` — 10 進スケール（`0..=28`）
* **戻り値：** 構築された `Decimal`（範囲外時は `None`）
* **エラー条件：** `scale > 28` または `mantissa > (1u128 << 96) - 1` の場合は `None` を返します。

### new

[コード例を見る](../../examples/System/Decimal.md#new)

```rust
pub const fn new(mantissa: i64, scale: u8) -> Option<Self>
```

`i64` 整数仮数とスケールから `Decimal` を構築する簡便コンストラクタです（例：`Decimal::new(1250, 2)` は `12.50`）。

* **引数：**
  * `mantissa: i64` — 整数仮数
  * `scale: u8` — 小数点以下桁数（`0..=28`）
* **戻り値：** 構築された `Decimal`（`scale > 28` の場合は `None`）

### from_i64

[コード例を見る](../../examples/System/Decimal.md#from_i64)

```rust
pub const fn from_i64(value: i64) -> Self
```

`i64` 値からスケール `0` の `Decimal` を構築します。`i64::MIN` も `unsigned_abs()` によりオーバーフローなしで安全に変換します。

* **引数：** `value: i64`
* **戻り値：** 対応する `Decimal`

### from_u64

[コード例を見る](../../examples/System/Decimal.md#from_u64)

```rust
pub const fn from_u64(value: u64) -> Self
```

`u64` 値からスケール `0` の非負 `Decimal` を構築します。

* **引数：** `value: u64`
* **戻り値：** 対応する `Decimal`

### scale

[コード例を見る](../../examples/System/Decimal.md#scale)

```rust
pub const fn scale(&self) -> u8
```

現在保持している 10 進スケール（小数点以下の桁数、`0..=28`）を返します。

* **引数：** `&self`
* **戻り値：** `u8` 型のスケール値

### is_zero

[コード例を見る](../../examples/System/Decimal.md#is_zero)

```rust
pub const fn is_zero(&self) -> bool
```

数値が `0` であるかを返します。スケール（`0.00` など）や生の符号ビット（`-0.00` など）の有無にかかわらず、96 bit 仮数がすべて `0` であれば `true` を返します。

* **引数：** `&self`
* **戻り値：** `0` の場合 `true`

### is_negative

[コード例を見る](../../examples/System/Decimal.md#is_negative)

```rust
pub const fn is_negative(&self) -> bool
```

値が厳密に負（`< 0`）であるかを返します。

* **引数：** `&self`
* **戻り値：** `< 0` の場合 `true`
* **境界挙動：** 仮数が `0` の場合は生の符号ビットが立っていても常に `false` を返します。

### is_integer

[コード例を見る](../../examples/System/Decimal.md#is_integer)

```rust
pub const fn is_integer(&self) -> bool
```

`normalize()` 後の値が整数であるか（小数部を持たないか）を判定します。

* **引数：** `&self`
* **戻り値：** 小数部が実質的にゼロである場合 `true`（例：`2.00` や `0.00` は `true`、`1.50` は `false`）

### signum

[コード例を見る](../../examples/System/Decimal.md#signum)

```rust
pub const fn signum(&self) -> i32
```

値の符号を表す整数（負なら `-1`、ゼロなら `0`、正なら `1`）を返します。

* **引数：** `&self`
* **戻り値：** `-1` / `0` / `1`

### abs

[コード例を見る](../../examples/System/Decimal.md#abs)

```rust
pub const fn abs(&self) -> Self
```

絶対値を返します。負のゼロの符号ビットもクリアされ、スケールはそのまま保持されます。

* **引数：** `&self`
* **戻り値：** 非負の `Decimal`

### mantissa_u128

[コード例を見る](../../examples/System/Decimal.md#mantissa_u128)

```rust
pub const fn mantissa_u128(&self) -> u128
```

符号なし 96 bit 仮数値（`(lo) | (mid << 32) | (hi << 64)`）を `u128` として返します。

* **引数：** `&self`
* **戻り値：** `0..=((1u128 << 96) - 1)` の範囲の `u128`

### mantissa_i128

[コード例を見る](../../examples/System/Decimal.md#mantissa_i128)

```rust
pub const fn mantissa_i128(&self) -> i128
```

符号付仮数値を `i128` として返します。

* **引数：** `&self`
* **戻り値：** 負数の場合は `-mantissa`、ゼロまたは正数の場合は正の仮数値（仮数 `0` のときは常に `0`）

### normalize

[コード例を見る](../../examples/System/Decimal.md#normalize)

```rust
pub const fn normalize(&self) -> Self
```

末尾の余分な小数ゼロを除去し、ゼロ（`-0.00` 等を含む）を `Decimal::ZERO` へ正規化します。数値の等価性は変わらず、`scale()` と表示桁数のみが最小化されます。

* **引数：** `&self`
* **戻り値：** 正規化された `Decimal`

### checked_neg

[コード例を見る](../../examples/System/Decimal.md#checked_neg)

```rust
pub fn checked_neg(self) -> Option<Self>
```

符号を反転した `Decimal` を返します。

* **引数：** `self`
* **戻り値：** 符号反転された `Some(Decimal)`
* **境界挙動：** ゼロの場合は符号ビットをクリアした正のゼロ（スケール保持）を返します。`Decimal::MIN` の符号反転は `Decimal::MAX` となるため、`checked_neg` が `None` を返すケースはありません（他メソッドとの一貫性のため `Option<Self>` を返します）。

### checked_add

[コード例を見る](../../examples/System/Decimal.md#checked_add)

```rust
pub fn checked_add(self, rhs: Self) -> Option<Self>
```

192 bit 中間表現を用いた厳密検査付き加算を行います。スケールが異なる場合は大きい方のスケールへ桁合わせを行い、28 桁または 96 bit を超える場合は `MidpointRounding::ToEven` で丸めを試みます。

* **引数：**
  * `self` — 被加数
  * `rhs: Self` — 加数
* **戻り値：** 加算結果（96 bit 整数部オーバーフロー時は `None`）
* **境界挙動：** `Decimal::MAX.checked_add(Decimal::new(4, 1)?)` は `ToEven` 丸めにより `Some(Decimal::MAX)` となりますが、`0.5` 以上を加えると丸め上げ後に 96 bit を超過するため `None` になります。ゼロ同士の加算（`0.00 - 0` 等の減算を含む）および同値異符号の加算結果が `0` になった場合は、大きい方のスケール（`lhs.scale().max(rhs.scale())`）を保持した正のゼロを返します。

### checked_sub

[コード例を見る](../../examples/System/Decimal.md#checked_sub)

```rust
pub fn checked_sub(self, rhs: Self) -> Option<Self>
```

厳密検査付き減算を行います（`rhs.checked_neg()` と `checked_add` による演算）。

* **引数：**
  * `self` — 被減数
  * `rhs: Self` — 減数
* **戻り値：** 減算結果（96 bit 整数部オーバーフロー時は `None`）

### checked_mul

[コード例を見る](../../examples/System/Decimal.md#checked_mul)

```rust
pub fn checked_mul(self, rhs: Self) -> Option<Self>
```

96 bit × 96 bit → 192 bit 中間積を用いた厳密検査付き乗算を行います。スケール合計が `28` を超える場合または仮数が 96 bit を超えて小数を丸められる場合は [`MidpointRounding::ToEven`](./types/MidpointRounding.md) で丸めます。

* **引数：**
  * `self` — 被乗数
  * `rhs: Self` — 乗数
* **戻り値：** 乗算結果（整数部が 96 bit を超える場合は `None`）
* **境界挙動：** どちらかがゼロの場合は `Some(Decimal::ZERO)` を返します。

### saturating_add

[コード例を見る](../../examples/System/Decimal.md#saturating_add)

```rust
pub fn saturating_add(self, rhs: Self) -> Self
```

飽和加算を行います。オーバーフロー時は `self.is_negative()` に応じて `Decimal::MIN` または `Decimal::MAX` へ飽和します。

* **引数：**
  * `self` — 被加数
  * `rhs: Self` — 加数
* **戻り値：** 加算結果、またはオーバーフロー時の飽和値（`Decimal::MIN` / `Decimal::MAX`）

### saturating_sub

[コード例を見る](../../examples/System/Decimal.md#saturating_sub)

```rust
pub fn saturating_sub(self, rhs: Self) -> Self
```

飽和減算を行います。オーバーフロー時は `self.is_negative()` に応じて `Decimal::MIN` または `Decimal::MAX` へ飽和します。

* **引数：**
  * `self` — 被減数
  * `rhs: Self` — 減数
* **戻り値：** 減算結果、またはオーバーフロー時の飽和値（`Decimal::MIN` / `Decimal::MAX`）

### saturating_mul

[コード例を見る](../../examples/System/Decimal.md#saturating_mul)

```rust
pub fn saturating_mul(self, rhs: Self) -> Self
```

飽和乗算を行います。オーバーフロー時は結果の符号（`self.is_negative() ^ rhs.is_negative()`）に応じて `Decimal::MIN` または `Decimal::MAX` へ飽和します。

* **引数：**
  * `self` — 被乗数
  * `rhs: Self` — 乗数
* **戻り値：** 乗算結果、またはオーバーフロー時の飽和値（`Decimal::MIN` / `Decimal::MAX`）

### checked_div

[コード例を見る](../../examples/System/Decimal.md#checked_div)

```rust
pub fn checked_div(self, rhs: Self) -> Option<Self>
```

既定の丸めモード [`MidpointRounding::ToEven`](./types/MidpointRounding.md) を用いて 192 bit 精密除算を行います。`checked_div_with_rounding(rhs, MidpointRounding::ToEven)` のショートカットです。

* **引数：**
  * `self` — 被除数
  * `rhs: Self` — 除数
* **戻り値：** 商（ゼロ除算または結果オーバーフロー時は `None`）

### checked_div_with_rounding

[コード例を見る](../../examples/System/Decimal.md#checked_div_with_rounding)

```rust
pub fn checked_div_with_rounding(self, rhs: Self, mode: MidpointRounding) -> Option<Self>
```

[`MidpointRounding`](./types/MidpointRounding.md) を指定して 192 bit 精密除算を行います。最大スケール `28`（または 96 bit 仮数上限）まで展開した上で、割り切れない場合は残余と `mode` に従って最下位桁を丸めます。

* **引数：**
  * `self` — 被除数
  * `rhs: Self` — 除数
  * `mode: MidpointRounding` — 割り切れない場合の丸めモード
* **戻り値：** 商（`rhs.is_zero()` または整数部 96 bit 超過時は `None`）
* **境界挙動：**
  * `self.is_zero()` かつ `!rhs.is_zero()` の場合は `Some(Decimal::ZERO)` を返します。
  * 途中で厳密に割り切れた場合は `normalize()` により末尾の余分な小数ゼロを除去した結果を返します（例：`1.000 / 2.5 -> 0.4`）。

### checked_rem

[コード例を見る](../../examples/System/Decimal.md#checked_rem)

```rust
pub fn checked_rem(self, rhs: Self) -> Option<Self>
```

192 bit 中間表現を用いて剰余（`self % rhs`）を計算します。結果の符号は（剰余が非ゼロのとき）被除数 `self` に従います。

* **引数：**
  * `self` — 被除数
  * `rhs: Self` — 除数
* **戻り値：** 剰余（`rhs.is_zero()`、桁合わせ時の 192 bit 超過、または剰余の 96 bit 超過時は `None`）
* **境界挙動：** `Decimal::MAX.checked_rem(0.1)` のように商が 96 bit を超える場合でも剰余が範囲内に収まるため、`None` にならず正確に `0` を返します。

### round

[コード例を見る](../../examples/System/Decimal.md#round)

```rust
pub fn round(&self, decimals: u8) -> Self
```

指定した小数点以下桁数 `decimals` へ [`MidpointRounding::ToEven`](./types/MidpointRounding.md)（最近接偶数丸め）で丸めます。

* **引数：**
  * `decimals: u8` — 残す小数点以下桁数
* **戻り値：** 丸められた `Decimal`

### round_with_mode

[コード例を見る](../../examples/System/Decimal.md#round_with_mode)

```rust
pub fn round_with_mode(&self, decimals: u8, mode: MidpointRounding) -> Self
```

[`MidpointRounding`](./types/MidpointRounding.md) を指定して、小数点以下桁数 `decimals` へ丸めます。

* **引数：**
  * `decimals: u8` — 残す小数点以下桁数
  * `mode: MidpointRounding` — 丸め規則
* **戻り値：** 丸められた `Decimal`
* **境界挙動：** `decimals >= self.scale()` の場合は値がすでに指定桁数以内のため、ゼロなら `self.abs()`、非ゼロなら `*self` をそのまま返します。結果が `0` になった場合、負符号はクリアされます。

### trunc

[コード例を見る](../../examples/System/Decimal.md#trunc)

```rust
pub fn trunc(&self) -> Self
```

`0` 方向へ切り捨てた整数部を返します（`round_with_mode(0, MidpointRounding::ToZero)`）。

* **引数：** `&self`
* **戻り値：** 切り捨てられた整数値（例：`-2.75 -> -2`）。スケール付きゼロ（`0.00`）に対しては `.NET 11` の `decimal.Truncate` と同様にスケール `0` の `0` を返します。

### floor

[コード例を見る](../../examples/System/Decimal.md#floor)

```rust
pub fn floor(&self) -> Self
```

負の無限大方向へ切り下げた最大の整数を返します（`round_with_mode(0, MidpointRounding::ToNegativeInfinity)`）。

* **引数：** `&self`
* **戻り値：** `self` 以下の最大整数（例：`-2.75 -> -3`）。スケール付きゼロ（`0.00`）に対してはスケール `0` の `0` を返します。

### ceil

[コード例を見る](../../examples/System/Decimal.md#ceil)

```rust
pub fn ceil(&self) -> Self
```

正の無限大方向へ切り上げた最小の整数を返します（`round_with_mode(0, MidpointRounding::ToPositiveInfinity)`）。

* **引数：** `&self`
* **戻り値：** `self` 以上の最小整数（例：`-2.75 -> -2`, `2.1 -> 3`）。スケール付きゼロ（`0.00`）に対してはスケール `0` の `0` を返します。

### fract

[コード例を見る](../../examples/System/Decimal.md#fract)

```rust
pub fn fract(&self) -> Self
```

小数部（`self - self.trunc()`）を返します。

* **引数：** `&self`
* **戻り値：** `self` の符号を保つ小数部（例：`-2.75 -> -0.75`）。スケール付きゼロ（`0.00`）に対しては `.NET 11` の `d - decimal.Truncate(d)` と同様に元のスケールを保持した `0.00` を返します。

### to_i64

[コード例を見る](../../examples/System/Decimal.md#to_i64)

```rust
pub fn to_i64(&self) -> Option<i64>
```

`0` 方向へ切り捨てた整数部（`self.trunc()`）を `i64` へ変換します。

* **引数：** `&self`
* **戻り値：** `i64` 値（`i64::MIN..=i64::MAX` の範囲外時は `None`）

### to_u64

[コード例を見る](../../examples/System/Decimal.md#to_u64)

```rust
pub fn to_u64(&self) -> Option<u64>
```

`0` 方向へ切り捨てた整数部（`self.trunc()`）を `u64` へ変換します。

* **引数：** `&self`
* **戻り値：** `u64` 値（切り捨て後の整数部が負または `u64::MAX` 超過時は `None`）
* **境界挙動：** `-0.9` は `trunc()` 後に `0` となるため、`Some(0)` を返します。`-1.0` は `None` を返します。

### to_i128

[コード例を見る](../../examples/System/Decimal.md#to_i128)

```rust
pub fn to_i128(&self) -> Option<i128>
```

`0` 方向へ切り捨てた整数部を `i128` へ変換します。`Decimal` の 96 bit 整数範囲は常に `i128` に収まります。

* **引数：** `&self`
* **戻り値：** `Some(i128)`

### try_from_f64

[コード例を見る](../../examples/System/Decimal.md#try_from_f64)

```rust
pub fn try_from_f64(value: f64) -> Option<Self>
```

`f64` から `Decimal` へ安全に変換します。指数表記文字列経由で変換するため、`0.1_f64` 等の短い 10 進表現を自然に復元します。

* **引数：** `value: f64`
* **戻り値：** 変換結果（`NaN`、`±Infinity`、または絶対値が `79_228_162_514_264_337_593_543_950_336.0` 以上の場合は `None`）
* **境界挙動：** `+0.0` / `-0.0` は `Some(Decimal::ZERO)` を返します。

### to_f64

[コード例を見る](../../examples/System/Decimal.md#to_f64)

```rust
pub fn to_f64(&self) -> f64
```

`Decimal` を `f64` へ変換します（IEEE 754 倍精度へ丸められます）。

* **引数：** `&self`
* **戻り値：** `f64` 値（`is_zero()` の場合は `0.0`）

### try_parse

[コード例を見る](../../examples/System/Decimal.md#try_parse)

```rust
pub fn try_parse(text: &str) -> Option<Self>
```

10 進数値文字列を `Decimal` へパースします（`Decimal::parse(text).ok()`）。

* **引数：** `text: &str` — 数値文字列（前後空白・符号・小数点・指数表記 `e`/`E` 対応）
* **戻り値：** パース成功時は `Some(Decimal)`、失敗時は `None`

### parse

[コード例を見る](../../examples/System/Decimal.md#parse)

```rust
pub fn parse(text: &str) -> Result<Self, DecimalParseError>
```

10 進数値文字列を `Decimal` へ構文解析し、失敗時は [`DecimalParseError`](./types/DecimalParseError.md) を返します。

* **引数：** `text: &str` — 解析対象文字列
* **戻り値：** `Result<Decimal, DecimalParseError>`
* **エラー条件：**
  * [`DecimalParseError::Empty`](./types/DecimalParseError.md) — `text.trim()` が空の場合
  * [`DecimalParseError::InvalidFormat`](./types/DecimalParseError.md) — 数字が存在しない、小数点が 2 つ以上、指数部の桁がない、不正文字が含まれる場合（なお `".5"` や `"100."` は有効な形式として受理されます）
  * [`DecimalParseError::Overflow`](./types/DecimalParseError.md) — 値が `Decimal::MIN..=Decimal::MAX` の表現範囲を超える場合
* **境界挙動：**
  * 小数点以下 28 桁を超える高精度入力は `MidpointRounding::ToEven` で丸められます。
  * 極小の正負数（スケールが実質 `100` を超えるアンダーフロー、例：`"1e-100"`）はエラーにせず `Ok(Decimal::ZERO)` を返します。
  * `"-0.00"` のような指数なし負ゼロ文字列は、負符号ビットをクリアした上でスケール（`2`）を保持した `0.00` を返します。

---

## トレイト実装一覧

| トレイト | 対象型 | 動作概要 | 詳細・コード例 |
| :--- | :--- | :--- | :--- |
| `Clone`, `Copy` | `Decimal` | 16 バイト値コピー | - |
| `Neg` | `Decimal`, `&Decimal` | 符号反転（`checked_neg` 委譲、ゼロは正のゼロ） | [例](../../examples/System/Decimal.md#trait_arithmetic_ops) |
| `Add`, `Sub`, `Mul`, `Div`, `Rem` | `Decimal` / `&Decimal` 全 4 組み合わせ | 飽和加算/減算/乗算、ゼロ除算・溢れ保護付き除算・剰余 | [例](../../examples/System/Decimal.md#trait_arithmetic_ops) |
| `AddAssign`, `SubAssign`, `MulAssign`, `DivAssign`, `RemAssign` | `Decimal`（右辺 `Decimal` / `&Decimal`） | 複合代入（`saturating_*` / 保護除算・剰余） | [例](../../examples/System/Decimal.md#trait_arithmetic_ops) |
| `Default` | `Decimal` | `Decimal::ZERO` を返す | [例](../../examples/System/Decimal.md#trait_conversions) |
| `From<i8/i16/i32/i64/isize>` | `Decimal` | `from_i64` によるロスなし整数変換 | [例](../../examples/System/Decimal.md#trait_conversions) |
| `From<u8/u16/u32/u64/usize>` | `Decimal` | `from_u64` によるロスなし整数変換 | [例](../../examples/System/Decimal.md#trait_conversions) |
| `TryFrom<i128>`, `TryFrom<u128>` | `Decimal`（`Error = ()`） | 96 bit 範囲内なら `Ok`、範囲外なら `Err(())` | [例](../../examples/System/Decimal.md#trait_conversions) |
| `FromStr` | `Decimal`（`Err = DecimalParseError`） | `Decimal::parse` へ委譲 | [例](../../examples/System/Decimal.md#trait_conversions) |
| `PartialEq`, `Eq` | `Decimal` | `normalize()` 後の値で等価比較 | [例](../../examples/System/Decimal.md#trait_comparison_and_hash) |
| `Hash` | `Decimal` | `normalize()` 後の `flags`, `lo`, `mid`, `hi` をハッシュ化 | [例](../../examples/System/Decimal.md#trait_comparison_and_hash) |
| `Ord`, `PartialOrd` | `Decimal` | 符号・スケールを跨いだ厳密な数値大小比較 | [例](../../examples/System/Decimal.md#trait_comparison_and_hash) |
| `Display`, `Debug` | `Decimal` | 指数表記なしの固定小数点表記（`Debug` は `Decimal(...)`） | [例](../../examples/System/Decimal.md#trait_formatting) |
| `JsonSerialize`, `JsonDeserialize`, `From<Decimal> for JsonValue` | `Decimal`（`feature = "json"`） | 固定小数点文字列として書き出し、文字列・数値から復元 | [例](../../examples/System/Decimal.md#trait_json) |

---

## トレイト詳細

### trait_arithmetic_ops

[コード例を見る](../../examples/System/Decimal.md#trait_arithmetic_ops)

`Neg`、`Add`、`Sub`、`Mul`、`Div`、`Rem` は値型 `Decimal` と参照 `&Decimal` の全組み合わせに対して実装されており、`AddAssign`、`SubAssign`、`MulAssign`、`DivAssign`、`RemAssign` も `Decimal` および `&Decimal` を右辺として受け取れます。

* **飽和・安全契約：**
  * `+` / `+=`：`saturating_add` に委譲します。
  * `-` / `-=`：`saturating_sub` に委譲します。
  * `*` / `*=`：`saturating_mul` に委譲します。
  * `/` / `/=`：除数が `0` の場合は `Decimal::ZERO` を返し、結果がオーバーフローした場合は符号に応じた `Decimal::MIN` / `Decimal::MAX` へ飽和します。
  * `%` / `%=`：`checked_rem` が `None`（ゼロ除算または中間オーバーフロー）の場合は `Decimal::ZERO` を返します。
  * 単項 `-`：`checked_neg` に委譲します。

### trait_conversions

[コード例を見る](../../examples/System/Decimal.md#trait_conversions)

* **`Default`：** `Decimal::ZERO` を返します。
* **`From`：** `i8`, `i16`, `i32`, `i64`, `isize`, `u8`, `u16`, `u32`, `u64`, `usize` からの `From` 実装により `.into()` / `Decimal::from(...)` で無失敗変換が可能です。
* **`TryFrom<i128>` / `TryFrom<u128>`：** 96 bit 仮数範囲 `(0..=(1u128 << 96) - 1)` に収まる場合のみ `Ok(Decimal)`、範囲外は `Err(())` を返します（`scale = 0`）。
* **`core::str::FromStr`：** `"12.34".parse::<Decimal>()` の形式で `Decimal::parse` を呼び出し、`Result<Decimal, DecimalParseError>` を返します。

### trait_comparison_and_hash

[コード例を見る](../../examples/System/Decimal.md#trait_comparison_and_hash)

* **`PartialEq` / `Eq` / `Hash`：** 比較とハッシュ計算の双方で `normalize()` を適用するため、`1.50` と `1.5` や `-0.00` と `0` は等価かつ同一のハッシュ値を生成し、`Dictionary` / `HashSet` のキー契約を満たします。
* **`Ord` / `PartialOrd`：** 両オペランドがゼロのときはスケール・符号ビットにかかわらず `Ordering::Equal` を返します。異スケール同士は 192 bit で 10 の累乗スケーリングを行って比較します。

### trait_formatting

[コード例を見る](../../examples/System/Decimal.md#trait_formatting)

* **`core::fmt::Display`：** 指数表記を使わない固定小数点形式（例：`12.50`, `0.005`, `0.00`）でフォーマットします。ゼロの場合は負符号ビットが立っていても `-` を出力しません。
* **`core::fmt::Debug`：** `Decimal(12.50)` の形式で出力します。

### trait_json

[コード例を見る](../../examples/System/Decimal.md#trait_json)

Cargo Feature `json` 有効時に実装されます（関連：[`JsonTraits`](../System.Text.Json/types/JsonTraits.md)、[`JsonValue`](../System.Text.Json/JsonValue.md)）。

* **`JsonSerialize`：** 29 桁精度を損なわないよう、固定小数点文字列として JSON へシリアライズします（例：`"12.50"`）。
* **`From<Decimal> for JsonValue`：** 固定小数点文字列を格納した `JsonValue::String` を生成します。
* **`JsonDeserialize`：**
  * `JsonValue::String`：文字列を `Decimal::try_parse` で復元します。
  * `JsonValue::Number`：`u64` / `i64` 整数または文字列表現経由の `try_parse` で復元します（例：`19.99` や `18446744073709551615`）。
  * その他の JSON 型（`Bool`, `Null`, `Array`, `Object`）：`JsonError`（型不一致）を返します。
