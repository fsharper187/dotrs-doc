[仕様トップ](../index.md) > [System.Numerics](./index.md) > BigInteger ｜ [このクラスのコード例一覧へ](../../examples/System.Numerics/BigInteger.md)

# BigInteger

`#![no_std]` + `alloc` 環境向けに純粋 Safe Rust（`#![forbid(unsafe_code)]`）のみで実装された任意精度の符号付き整数型です。小さな整数値はヒープ確保を行わずにインライン保持し、128 ビット符号なし整数の範囲を超えた時点で 32 ビットリム配列へ自動拡張します。

* **名前空間：** `dotrs::System::Numerics::BigInteger`（`dotrs::prelude` には含まれないため `use dotrs::System::Numerics::BigInteger;` で明示的にインポートします）
* **対応する .NET 11 型：** `System.Numerics.BigInteger`
* **必要な Cargo Feature：** `numerics`（既定機能セット `default` および `offline` に含まれます）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点・設計方針**
> * **Panic-Free 規約により `Div` / `DivAssign` / `Rem` / `RemAssign` 演算子は非実装：** `.NET` では `/`・`%` 演算子がゼロ除算時に `DivideByZeroException` を送出しますが、`dotrs` ではパニックを排除するため `/`・`/=`・`%`・`%=` 演算子トレイトを実装していません。除算・剰余には [`div_rem`](#div_rem)・[`checked_div`](#checked_div)・[`checked_rem`](#checked_rem) を使用してください。
> * **例外スローから `Result<T, MathError>` / `Option<T>` への置換：** ゼロ除算・負指数・符号なしバイト列への負数変換・範囲逆転クランプ・文字列パース失敗は例外を送出せず、[`MathError`](../System/types/MathError.md)（種別 [`MathErrorKind`](../System/types/MathError.md#matherrorkind_usage)）または `None` として返却します。
> * **ハイブリッド多倍長演算：** 乗算はオペランドのいずれかが 32 リム（1024 ビット）未満なら筆算乗算、32 リム以上なら Karatsuba 分割統治法で実行します。除算は 1 リム除数に対して高速パスを用い、複数リム除数に対して Knuth Algorithm D を実行します。
> * **対数関数の大桁対応：** [`ln`](#ln)・[`log`](#log)・[`log2`](#log2)・[`log10`](#log10) は上位 3 リムから先頭 64 有効ビットと丸め情報（guard / sticky）を抽出して倍精度拡張演算（`HiLo`）で評価するため、2600 ビット級の大整数でも `f64` オーバーフローを起こさずに算出します。
> * **ビット演算・シフト演算子の対象範囲：** 2 の補数ベースのビット論理演算子（`BitAnd`, `BitOr`, `BitXor`）は `(BigInteger, BigInteger)` と `(&BigInteger, &BigInteger)` のみ実装されています（値と参照の混在および `*Assign` 複合代入は非実装）。シフト演算子（`Shl`, `Shr`）はシフト量として `usize` および `u32` を受け付け、負数の右シフトは算術右シフトとして `-1` へ収束します（リテラル指定時は曖昧さ回避のため `4u32` や `4usize` のように型接尾辞を付けます）。
> * **符号なし指定時の `to_bytes_le` / `to_bytes_be` フォールバック：** [`try_to_bytes_le`](#try_to_bytes_le) / [`try_to_bytes_be`](#try_to_bytes_be) は負数かつ `is_unsigned == true` の場合に `Err(MathErrorKind::Overflow)` を返しますが、非 `try_` 版の [`to_bytes_le`](#to_bytes_le) / [`to_bytes_be`](#to_bytes_be) はパニックせず符号付き 2 の補数表現（`is_unsigned == false`）へフォールバックします。[`to_hex_string`](#to_hex_string) も内部で `to_bytes_be` を呼び出すため同じフォールバック挙動になります。
> * **16 進パースの接頭辞拒否：** [`parse_hex`](#parse_hex) は `.NET 11` の `NumberStyles.HexNumber` に準拠し、`"0x"` / `"0X"` 接頭辞および `+` / `-` 符号を拒否します。
> * **不変な正規化表現：** `-0` は存在せず、ゼロは常に正符号の `BigInteger::ZERO` として一意に正規化されます。`to_f64` や対数関数を含む全演算は外部クレートおよび `libm` 非依存の純粋 Safe Rust で実装されています。

---

## 定義と内部表現

```rust
#[derive(Clone, Debug)]
pub struct BigInteger {
    // 符号フラグ（ゼロの場合は常に false）
    negative: bool,
    // 絶対値の表現（非公開）
    repr: BigRepr,
}
```

内部フィールドおよび表現列挙型はすべて非公開（`pub(crate)`）です。絶対値の大きさに応じて 2 段階の表現を自動選択し、演算結果ごとに一意な正規形へ戻します。

| 内部表現 | 保持する絶対値範囲 | メモリ配置と正規化不変条件 |
| :--- | :--- | :--- |
| インライン表現（`u128`） | `0..=u128::MAX`（最大 4 リム＝128 ビット） | ヒープ確保なし（ゼロアロケーション）。`0` のときは常に `negative == false` |
| ヒープ配列表現（`Vec<u32>`） | `> u128::MAX`（5 リム以上） | リトルエンディアン 32 ビットリム配列。最上位リムは必ず非ゼロ |

生成と操作には関連定数・`From` 実装・[`from_i8`](#from_i8)〜[`from_u128`](#from_u128)・[`from_bytes_le`](#from_bytes_le)・[`from_bytes_be`](#from_bytes_be)・[`parse`](#parse)・[`try_parse`](#try_parse)・[`parse_hex`](#parse_hex) を使用します。

---

## 定数一覧

全 3 件の定数はすべて `BigInteger` 型の `pub const` であり、インライン表現として定義されているためヒープ確保なしで `const` コンテキストでも利用できます。

| 定数 | 型 | 対応する .NET 11 プロパティ | 値 / 説明 |
| :--- | :--- | :--- | :--- |
| `BigInteger::ZERO` | `BigInteger` | `BigInteger.Zero` | 数値 `0`（正符号・インライン `0`） |
| `BigInteger::ONE` | `BigInteger` | `BigInteger.One` | 数値 `1`（正符号・インライン `1`） |
| `BigInteger::MINUS_ONE` | `BigInteger` | `BigInteger.MinusOne` | 数値 `-1`（負符号・インライン `1`） |

---

## トレイト実装

`BigInteger` は以下の標準トレイトおよび演算子トレイトを実装しています（演算子の利用例は [演算子と標準トレイトの例](../../examples/System.Numerics/BigInteger.md#演算子と標準トレイト) を参照してください）。

### 基本・比較・ハッシュ・変換・文字列トレイト

| トレイト | 振る舞い |
| :--- | :--- |
| `Clone` | 符号および内部表現を複製する（インライン表現時はヒープ確保なし） |
| `Debug` | 構造体と内部表現をデバッグ出力する |
| `Default` | [`BigInteger::ZERO`](#定数一覧) を返す |
| `PartialEq`, `Eq` | 正規化済み符号・絶対値（インライン値またはリム列）による厳密等値比較 |
| `Hash` | 符号・有効リム数・各 32 ビットリムを順にハッシュ化する（`a == b` なら同じハッシュ値） |
| `Ord`, `PartialOrd` | 負数 < `0` < 正数の全順序比較（負数同士は絶対値が大きいほど小さい） |
| `From<i8>`, `From<i16>`, `From<i32>`, `From<i64>`, `From<i128>`, `From<isize>` | 対応する [`from_i*`](#from_i8) へ委譲し、全符号付き整数 6 型から無損失変換する（`i128::MIN` を含む） |
| `From<u8>`, `From<u16>`, `From<u32>`, `From<u64>`, `From<u128>`, `From<usize>` | 対応する [`from_u*`](#from_u8) へ委譲し、全符号なし整数 6 型から無損失変換する |
| `core::str::FromStr` | `type Err = MathError`。[`BigInteger::parse`](#parse) へ委譲し、`text.parse::<BigInteger>()` に対応する |
| `core::fmt::Display` | 任意桁の 10 進文字列表現を出力する（負数は先頭 `-`、内部は `1_000_000_000` 基数の 9 桁チャンクで整形） |

### 算術演算子（値・参照全組合せ対応）

| トレイト | 対象型 | 出力型 | 振る舞い |
| :--- | :--- | :--- | :--- |
| `Neg` | `BigInteger`, `&BigInteger` | `BigInteger` | 符号を反転する（`0` は `BigInteger::ZERO` のまま） |
| `Add<Rhs>` | `(BigInteger, BigInteger)`, `(BigInteger, &BigInteger)`, `(&BigInteger, BigInteger)`, `(&BigInteger, &BigInteger)` | `BigInteger` | 加算（同符号は絶対値加算、異符号は絶対値減算） |
| `AddAssign<Rhs>` | `BigInteger += BigInteger`, `BigInteger += &BigInteger` | `()` | 複合加算代入 |
| `Sub<Rhs>` | `(BigInteger, BigInteger)`, `(BigInteger, &BigInteger)`, `(&BigInteger, BigInteger)`, `(&BigInteger, &BigInteger)` | `BigInteger` | 減算（`rhs` の符号を反転して加算） |
| `SubAssign<Rhs>` | `BigInteger -= BigInteger`, `BigInteger -= &BigInteger` | `()` | 複合減算代入 |
| `Mul<Rhs>` | `(BigInteger, BigInteger)`, `(BigInteger, &BigInteger)`, `(&BigInteger, BigInteger)`, `(&BigInteger, &BigInteger)` | `BigInteger` | 乗算（いずれかのリム数が 32 未満なら筆算、32 以上なら Karatsuba 法） |
| `MulAssign<Rhs>` | `BigInteger *= BigInteger`, `BigInteger *= &BigInteger` | `()` | 複合乗算代入 |

> `Div`・`DivAssign`・`Rem`・`RemAssign` は Panic-Free 規約により意図的に非実装です。除算・剰余には [`div_rem`](#div_rem)・[`checked_div`](#checked_div)・[`checked_rem`](#checked_rem) を使用してください。

### ビット演算子（無限長 2 の補数表現）

| トレイト | 対象型 | 出力型 | 振る舞い |
| :--- | :--- | :--- | :--- |
| `BitAnd<Rhs>` | `(BigInteger, BigInteger)`, `(&BigInteger, &BigInteger)` | `BigInteger` | 無限長 2 の補数表現におけるビット論理積（AND） |
| `BitOr<Rhs>` | `(BigInteger, BigInteger)`, `(&BigInteger, &BigInteger)` | `BigInteger` | 無限長 2 の補数表現におけるビット論理和（OR） |
| `BitXor<Rhs>` | `(BigInteger, BigInteger)`, `(&BigInteger, &BigInteger)` | `BigInteger` | 無限長 2 の補数表現におけるビット排他的論理和（XOR） |
| `Not` | `BigInteger`, `&BigInteger` | `BigInteger` | 2 の補数ビット反転（`!x == -(x + 1)`、`.NET` 互換） |

> `BitAnd`・`BitOr`・`BitXor` は値同士・参照同士のみ実装されており、値と参照の混在形式および `BitAndAssign`・`BitOrAssign`・`BitXorAssign` は実装されていません。

### シフト演算子

| トレイト | 対象型 | 出力型 | 振る舞い |
| :--- | :--- | :--- | :--- |
| `Shl<usize>`, `Shl<u32>` | `(BigInteger, usize)`, `(&BigInteger, usize)`, `(BigInteger, u32)`, `(&BigInteger, u32)` | `BigInteger` | 左シフト（`0` またはシフト量 `0` なら複製を返す。符号は保持） |
| `Shr<usize>`, `Shr<u32>` | `(BigInteger, usize)`, `(&BigInteger, usize)`, `(BigInteger, u32)`, `(&BigInteger, u32)` | `BigInteger` | 算術右シフト（負数 `-m` は `-(((m - 1) >> rhs) + 1)` となり `-1` へ収束、`.NET` 互換） |

> `ShlAssign`・`ShrAssign` および符号付きシフト量（`i32` 等）は実装されていません。シフト量リテラルには型曖昧さを避けるため `4u32` や `4usize` のように型を明示してください。

---

## メソッド一覧

### 整数からの生成（`const fn`：12 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_i8` | `new BigInteger(int)` 相当 | `BigInteger` | `i8` からインライン構築する | [例](../../examples/System.Numerics/BigInteger.md#from_i8) |
| `from_i16` | `new BigInteger(int)` 相当 | `BigInteger` | `i16` からインライン構築する | [例](../../examples/System.Numerics/BigInteger.md#from_i16) |
| `from_i32` | `new BigInteger(int)` | `BigInteger` | `i32` からインライン構築する | [例](../../examples/System.Numerics/BigInteger.md#from_i32) |
| `from_i64` | `new BigInteger(long)` | `BigInteger` | `i64` からインライン構築する | [例](../../examples/System.Numerics/BigInteger.md#from_i64) |
| `from_isize` | `new BigInteger(nint)` 相当 | `BigInteger` | `isize` からインライン構築する | [例](../../examples/System.Numerics/BigInteger.md#from_isize) |
| `from_i128` | `(BigInteger)Int128` 相当 | `BigInteger` | `i128` からインライン構築する（`i128::MIN` 対応） | [例](../../examples/System.Numerics/BigInteger.md#from_i128) |
| `from_u8` | `new BigInteger(uint)` 相当 | `BigInteger` | `u8` からインライン構築する | [例](../../examples/System.Numerics/BigInteger.md#from_u8) |
| `from_u16` | `new BigInteger(uint)` 相当 | `BigInteger` | `u16` からインライン構築する | [例](../../examples/System.Numerics/BigInteger.md#from_u16) |
| `from_u32` | `new BigInteger(uint)` | `BigInteger` | `u32` からインライン構築する | [例](../../examples/System.Numerics/BigInteger.md#from_u32) |
| `from_u64` | `new BigInteger(ulong)` | `BigInteger` | `u64` からインライン構築する | [例](../../examples/System.Numerics/BigInteger.md#from_u64) |
| `from_usize` | `new BigInteger(nuint)` 相当 | `BigInteger` | `usize` からインライン構築する | [例](../../examples/System.Numerics/BigInteger.md#from_usize) |
| `from_u128` | `(BigInteger)UInt128` 相当 | `BigInteger` | `u128` からインライン構築する | [例](../../examples/System.Numerics/BigInteger.md#from_u128) |

### 状態判定・符号・絶対値・比較（9 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `is_zero` | `BigInteger.IsZero` | `bool` | 値が `0` かを判定する（`const fn`） | [例](../../examples/System.Numerics/BigInteger.md#is_zero) |
| `is_one` | `BigInteger.IsOne` | `bool` | 値が `1` かを判定する（`const fn`） | [例](../../examples/System.Numerics/BigInteger.md#is_one) |
| `is_even` | `BigInteger.IsEven` | `bool` | 値が偶数かを判定する（`0` は `true`） | [例](../../examples/System.Numerics/BigInteger.md#is_even) |
| `sign` | `BigInteger.Sign` | `i32` | 符号（`-1` / `0` / `1`）を返す（`const fn`） | [例](../../examples/System.Numerics/BigInteger.md#sign) |
| `is_power_of_two` | `BigInteger.IsPowerOfTwo` | `bool` | 正の 2 のべき乗かを判定する（`<= 0` は `false`） | [例](../../examples/System.Numerics/BigInteger.md#is_power_of_two) |
| `abs` | `BigInteger.Abs(BigInteger)` | `BigInteger` | 絶対値を返す | [例](../../examples/System.Numerics/BigInteger.md#abs) |
| `min` | `BigInteger.Min(BigInteger, BigInteger)` | `&BigInteger` | 2 値のうち小さい方の参照を返す | [例](../../examples/System.Numerics/BigInteger.md#min) |
| `max` | `BigInteger.Max(BigInteger, BigInteger)` | `&BigInteger` | 2 値のうち大きい方の参照を返す | [例](../../examples/System.Numerics/BigInteger.md#max) |
| `try_clamp` | `BigInteger.Clamp(BigInteger, BigInteger, BigInteger)` 相当 | `Result<BigInteger, MathError>` | `[min, max]` に収める（`min > max` は `Err`） | [例](../../examples/System.Numerics/BigInteger.md#try_clamp) |

### プリミティブ整数・浮動小数点への変換（13 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `try_to_u128` | `UInt128` 明示変換相当 | `Option<u128>` | `u128` 範囲内であれば変換して返す | [例](../../examples/System.Numerics/BigInteger.md#try_to_u128) |
| `try_to_i128` | `Int128` 明示変換相当 | `Option<i128>` | `i128` 範囲内であれば変換して返す | [例](../../examples/System.Numerics/BigInteger.md#try_to_i128) |
| `try_to_u64` | `ulong` 明示変換相当 | `Option<u64>` | `u64` 範囲内であれば変換して返す | [例](../../examples/System.Numerics/BigInteger.md#try_to_u64) |
| `try_to_u32` | `uint` 明示変換相当 | `Option<u32>` | `u32` 範囲内であれば変換して返す | [例](../../examples/System.Numerics/BigInteger.md#try_to_u32) |
| `try_to_u16` | `ushort` 明示変換相当 | `Option<u16>` | `u16` 範囲内であれば変換して返す | [例](../../examples/System.Numerics/BigInteger.md#try_to_u16) |
| `try_to_u8` | `byte` 明示変換相当 | `Option<u8>` | `u8` 範囲内であれば変換して返す | [例](../../examples/System.Numerics/BigInteger.md#try_to_u8) |
| `try_to_usize` | `nuint` 明示変換相当 | `Option<usize>` | `usize` 範囲内であれば変換して返す | [例](../../examples/System.Numerics/BigInteger.md#try_to_usize) |
| `try_to_i64` | `long` 明示変換相当 | `Option<i64>` | `i64` 範囲内であれば変換して返す | [例](../../examples/System.Numerics/BigInteger.md#try_to_i64) |
| `try_to_i32` | `int` 明示変換相当 | `Option<i32>` | `i32` 範囲内であれば変換して返す | [例](../../examples/System.Numerics/BigInteger.md#try_to_i32) |
| `try_to_i16` | `short` 明示変換相当 | `Option<i16>` | `i16` 範囲内であれば変換して返す | [例](../../examples/System.Numerics/BigInteger.md#try_to_i16) |
| `try_to_i8` | `sbyte` 明示変換相当 | `Option<i8>` | `i8` 範囲内であれば変換して返す | [例](../../examples/System.Numerics/BigInteger.md#try_to_i8) |
| `try_to_isize` | `nint` 明示変換相当 | `Option<isize>` | `isize` 範囲内であれば変換して返す | [例](../../examples/System.Numerics/BigInteger.md#try_to_isize) |
| `to_f64` | `double` 明示変換 | `f64` | 最近接偶数丸めで `f64` へ変換する（指数 1024 以上は `±∞`） | [例](../../examples/System.Numerics/BigInteger.md#to_f64) |

### ビット長・バイト列変換（8 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `get_bit_length` | `BigInteger.GetBitLength()` | `usize` | 符号を除く最小ビット長を返す（負数 `-m` は `bit_len(m - 1)`） | [例](../../examples/System.Numerics/BigInteger.md#get_bit_length) |
| `from_bytes_le` | `new BigInteger(ReadOnlySpan<byte>, bool, false)` | `BigInteger` | リトルエンディアンバイト列から復元する | [例](../../examples/System.Numerics/BigInteger.md#from_bytes_le) |
| `from_bytes_be` | `new BigInteger(ReadOnlySpan<byte>, bool, true)` | `BigInteger` | ビッグエンディアンバイト列から復元する | [例](../../examples/System.Numerics/BigInteger.md#from_bytes_be) |
| `try_to_bytes_le` | `BigInteger.ToByteArray(bool, false)` 相当 | `Result<Vec<u8>, MathError>` | リトルエンディアンバイト列へ変換する（負数＋符号なしは `Err`） | [例](../../examples/System.Numerics/BigInteger.md#try_to_bytes_le) |
| `to_bytes_le` | `BigInteger.ToByteArray(bool, false)` 相当 | `Vec<u8>` | リトルエンディアンバイト列へ変換する（負数＋符号なしは符号付きへフォールバック） | [例](../../examples/System.Numerics/BigInteger.md#to_bytes_le) |
| `try_to_bytes_be` | `BigInteger.ToByteArray(bool, true)` 相当 | `Result<Vec<u8>, MathError>` | ビッグエンディアンバイト列へ変換する（負数＋符号なしは `Err`） | [例](../../examples/System.Numerics/BigInteger.md#try_to_bytes_be) |
| `to_bytes_be` | `BigInteger.ToByteArray(bool, true)` 相当 | `Vec<u8>` | ビッグエンディアンバイト列へ変換する（負数＋符号なしは符号付きへフォールバック） | [例](../../examples/System.Numerics/BigInteger.md#to_bytes_be) |
| `get_byte_count` | `BigInteger.GetByteCount(bool)` | `Result<usize, MathError>` | 変換に必要な最小バイト長を返す（負数＋符号なしは `Err`） | [例](../../examples/System.Numerics/BigInteger.md#get_byte_count) |

### 除算・累乗・最大公約数・検証用乗算（7 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `div_rem` | `BigInteger.DivRem(BigInteger, BigInteger)` 相当 | `Result<(BigInteger, BigInteger), MathError>` | 商と剰余を算出する（Knuth Algorithm D、0 除算時は `Err`） | [例](../../examples/System.Numerics/BigInteger.md#div_rem) |
| `checked_div` | `BigInteger.Divide` 相当 | `Option<BigInteger>` | 0 除算時に `None` を返す安全な除算 | [例](../../examples/System.Numerics/BigInteger.md#checked_div) |
| `checked_rem` | `BigInteger.Remainder` 相当 | `Option<BigInteger>` | 0 除算時に `None` を返す安全な剰余 | [例](../../examples/System.Numerics/BigInteger.md#checked_rem) |
| `pow` | `BigInteger.Pow(BigInteger, int)` 相当 | `Result<BigInteger, MathError>` | バイナリ累乗法で `self^exponent` を算出する | [例](../../examples/System.Numerics/BigInteger.md#pow) |
| `mod_pow` | `BigInteger.ModPow(BigInteger, BigInteger, BigInteger)` 相当 | `Result<BigInteger, MathError>` | 剰余累乗 `value^exponent mod modulus` を算出する | [例](../../examples/System.Numerics/BigInteger.md#mod_pow) |
| `greatest_common_divisor` | `BigInteger.GreatestCommonDivisor(BigInteger, BigInteger)` | `BigInteger` | 常時非負の最大公約数を返す | [例](../../examples/System.Numerics/BigInteger.md#greatest_common_divisor) |
| `mul_schoolbook_for_verify` | 独自拡張（検証用） | `BigInteger` | 筆算乗算のみで乗算を行う（Karatsuba 検証用） | [例](../../examples/System.Numerics/BigInteger.md#mul_schoolbook_for_verify) |

### 対数関数（4 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `ln` | `BigInteger.Log(BigInteger)` | `f64` | 自然対数 `ln(self)` を返す（大桁でもオーバーフローしない） | [例](../../examples/System.Numerics/BigInteger.md#ln) |
| `log` | `BigInteger.Log(BigInteger, double)` | `f64` | 任意の底 `base_value` に対する対数を返す | [例](../../examples/System.Numerics/BigInteger.md#log) |
| `log2` | `BigInteger.Log2(BigInteger)` 相当 | `f64` | 2 を底とする対数 `log2(self)` を返す | [例](../../examples/System.Numerics/BigInteger.md#log2) |
| `log10` | `BigInteger.Log10(BigInteger)` | `f64` | 10 を底とする対数 `log10(self)` を返す | [例](../../examples/System.Numerics/BigInteger.md#log10) |

### 文字列パース・16 進整形（4 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `try_parse` | `BigInteger.TryParse(string, out BigInteger)` 相当 | `Option<BigInteger>` | 10 進文字列をパースし、失敗時は `None` を返す | [例](../../examples/System.Numerics/BigInteger.md#try_parse) |
| `parse` | `BigInteger.Parse(string)` 相当 | `Result<BigInteger, MathError>` | 10 進文字列（前後空白・`+`/`-` 対応）をパースする | [例](../../examples/System.Numerics/BigInteger.md#parse) |
| `parse_hex` | `BigInteger.Parse(string, NumberStyles.HexNumber)` 相当 | `Result<BigInteger, MathError>` | 16 進文字列をパースする（`"0x"`/`"0X"` 拒否） | [例](../../examples/System.Numerics/BigInteger.md#parse_hex) |
| `to_hex_string` | `BigInteger.ToString("X")` 相当 | `String` | 大文字 16 進文字列表現を返す | [例](../../examples/System.Numerics/BigInteger.md#to_hex_string) |

---

## メソッド詳細

### from_i8

[コード例を見る](../../examples/System.Numerics/BigInteger.md#from_i8)

```rust
pub const fn from_i8(v: i8) -> Self
```

`i8` 型の値をヒープ確保なしのインライン `BigInteger` へ変換します。`from_i128(v as i128)` へ委譲する `const fn` です。

* **引数：** `v: i8` — 変換元の 8 ビット符号付き整数
* **戻り値：** 同じ数値を持つ `BigInteger`
* **エラー・境界挙動：** パニックせず、`i8::MIN`（`-128`）および `i8::MAX`（`127`）を無損失で変換します。`0` は `BigInteger::ZERO` になります。

### from_i16

[コード例を見る](../../examples/System.Numerics/BigInteger.md#from_i16)

```rust
pub const fn from_i16(v: i16) -> Self
```

`i16` 型の値をヒープ確保なしのインライン `BigInteger` へ変換します。`from_i128(v as i128)` へ委譲する `const fn` です。

* **引数：** `v: i16` — 変換元の 16 ビット符号付き整数
* **戻り値：** 同じ数値を持つ `BigInteger`
* **エラー・境界挙動：** パニックせず、`i16::MIN` から `i16::MAX` まで全範囲を無損失で変換します。

### from_i32

[コード例を見る](../../examples/System.Numerics/BigInteger.md#from_i32)

```rust
pub const fn from_i32(v: i32) -> Self
```

`i32` 型の値をヒープ確保なしのインライン `BigInteger` へ変換します。`from_i128(v as i128)` へ委譲する `const fn` です。

* **引数：** `v: i32` — 変換元の 32 ビット符号付き整数
* **戻り値：** 同じ数値を持つ `BigInteger`
* **エラー・境界挙動：** パニックせず、`i32::MIN` から `i32::MAX` まで全範囲を無損失で変換します。

### from_i64

[コード例を見る](../../examples/System.Numerics/BigInteger.md#from_i64)

```rust
pub const fn from_i64(v: i64) -> Self
```

`i64` 型の値をヒープ確保なしのインライン `BigInteger` へ変換します。`from_i128(v as i128)` へ委譲する `const fn` です。

* **引数：** `v: i64` — 変換元の 64 ビット符号付き整数
* **戻り値：** 同じ数値を持つ `BigInteger`
* **エラー・境界挙動：** パニックせず、`i64::MIN` から `i64::MAX` まで全範囲を無損失で変換します。

### from_isize

[コード例を見る](../../examples/System.Numerics/BigInteger.md#from_isize)

```rust
pub const fn from_isize(v: isize) -> Self
```

`isize` 型の値をヒープ確保なしのインライン `BigInteger` へ変換します。`from_i128(v as i128)` へ委譲する `const fn` です。

* **引数：** `v: isize` — 変換元のポインタ幅符号付き整数
* **戻り値：** 同じ数値を持つ `BigInteger`
* **エラー・境界挙動：** パニックせず、実行ターゲットの `isize::MIN` から `isize::MAX` まで全範囲を無損失で変換します。

### from_i128

[コード例を見る](../../examples/System.Numerics/BigInteger.md#from_i128)

```rust
pub const fn from_i128(v: i128) -> Self
```

`i128` 型の値をヒープ確保なしのインライン `BigInteger` へ変換します。全 `from_i*` 関数の基盤となる `const fn` です。

* **引数：** `v: i128` — 変換元の 128 ビット符号付き整数
* **戻り値：** 同じ数値を持つ `BigInteger`
* **エラー・境界挙動：** `v == 0` は常に `BigInteger::ZERO` を返します。絶対値取得に `v.unsigned_abs()` を用いるため、`i128::MIN`（`-2^127`）もオーバーフローやパニックを起こさずに正確にインライン表現されます。

### from_u8

[コード例を見る](../../examples/System.Numerics/BigInteger.md#from_u8)

```rust
pub const fn from_u8(v: u8) -> Self
```

`u8` 型の値をヒープ確保なしのインライン `BigInteger` へ変換します。`from_u128(v as u128)` へ委譲する `const fn` です。

* **引数：** `v: u8` — 変換元の 8 ビット符号なし整数
* **戻り値：** 同じ非負値を持つ `BigInteger`
* **エラー・境界挙動：** パニックせず、`0..=u8::MAX` の全範囲を無損失で変換します。

### from_u16

[コード例を見る](../../examples/System.Numerics/BigInteger.md#from_u16)

```rust
pub const fn from_u16(v: u16) -> Self
```

`u16` 型の値をヒープ確保なしのインライン `BigInteger` へ変換します。`from_u128(v as u128)` へ委譲する `const fn` です。

* **引数：** `v: u16` — 変換元の 16 ビット符号なし整数
* **戻り値：** 同じ非負値を持つ `BigInteger`
* **エラー・境界挙動：** パニックせず、`0..=u16::MAX` の全範囲を無損失で変換します。

### from_u32

[コード例を見る](../../examples/System.Numerics/BigInteger.md#from_u32)

```rust
pub const fn from_u32(v: u32) -> Self
```

`u32` 型の値をヒープ確保なしのインライン `BigInteger` へ変換します。`from_u128(v as u128)` へ委譲する `const fn` です。

* **引数：** `v: u32` — 変換元の 32 ビット符号なし整数
* **戻り値：** 同じ非負値を持つ `BigInteger`
* **エラー・境界挙動：** パニックせず、`0..=u32::MAX` の全範囲を無損失で変換します。

### from_u64

[コード例を見る](../../examples/System.Numerics/BigInteger.md#from_u64)

```rust
pub const fn from_u64(v: u64) -> Self
```

`u64` 型の値をヒープ確保なしのインライン `BigInteger` へ変換します。`from_u128(v as u128)` へ委譲する `const fn` です。

* **引数：** `v: u64` — 変換元の 64 ビット符号なし整数
* **戻り値：** 同じ非負値を持つ `BigInteger`
* **エラー・境界挙動：** パニックせず、`0..=u64::MAX` の全範囲を無損失で変換します。

### from_usize

[コード例を見る](../../examples/System.Numerics/BigInteger.md#from_usize)

```rust
pub const fn from_usize(v: usize) -> Self
```

`usize` 型の値をヒープ確保なしのインライン `BigInteger` へ変換します。`from_u128(v as u128)` へ委譲する `const fn` です。

* **引数：** `v: usize` — 変換元のポインタ幅符号なし整数
* **戻り値：** 同じ非負値を持つ `BigInteger`
* **エラー・境界挙動：** パニックせず、実行ターゲットの `0..=usize::MAX` の全範囲を無損失で変換します。

### from_u128

[コード例を見る](../../examples/System.Numerics/BigInteger.md#from_u128)

```rust
pub const fn from_u128(v: u128) -> Self
```

`u128` 型の値をヒープ確保なしのインライン `BigInteger` へ変換します。全 `from_u*` 関数の基盤となる `const fn` です。

* **引数：** `v: u128` — 変換元の 128 ビット符号なし整数
* **戻り値：** `negative == false` で `v` を保持する `BigInteger`
* **エラー・境界挙動：** パニックせず、`0..=u128::MAX` の全範囲をゼロアロケーションで無損失変換します。

### is_zero

[コード例を見る](../../examples/System.Numerics/BigInteger.md#is_zero)

```rust
pub const fn is_zero(&self) -> bool
```

この `BigInteger` の値が `0` であるかを判定します。`const fn` です。

* **引数：** `&self` — 判定対象の `BigInteger` 参照
* **戻り値：** 内部表現がインライン `0` なら `true`、それ以外なら `false`
* **エラー・境界挙動：** パニックしません。正規化不変条件により、ヒープ配列表現が `0` を表すことはありません。

### is_one

[コード例を見る](../../examples/System.Numerics/BigInteger.md#is_one)

```rust
pub const fn is_one(&self) -> bool
```

この `BigInteger` の値が `+1` であるかを判定します。`const fn` です。

* **引数：** `&self` — 判定対象の `BigInteger` 参照
* **戻り値：** 正符号かつ絶対値が `1` なら `true`、それ以外（`-1` を含む）なら `false`
* **エラー・境界挙動：** パニックしません。

### is_even

[コード例を見る](../../examples/System.Numerics/BigInteger.md#is_even)

```rust
pub fn is_even(&self) -> bool
```

この `BigInteger` の値が偶数であるかを最下位ビットで判定します。

* **引数：** `&self` — 判定対象の `BigInteger` 参照
* **戻り値：** 偶数（`0`, `2`, `-2` 等）なら `true`、奇数（`1`, `-1` 等）なら `false`
* **エラー・境界挙動：** パニックせず、ヒープ確保も行わず O(1) で判定します。

### sign

[コード例を見る](../../examples/System.Numerics/BigInteger.md#sign)

```rust
pub const fn sign(&self) -> i32
```

この `BigInteger` の符号を表す整数を返します。`const fn` です。

* **引数：** `&self` — 判定対象の `BigInteger` 参照
* **戻り値：** 負数なら `-1`、`0` なら `0`、正数なら `1`
* **エラー・境界挙動：** パニックしません。

### is_power_of_two

[コード例を見る](../../examples/System.Numerics/BigInteger.md#is_power_of_two)

```rust
pub fn is_power_of_two(&self) -> bool
```

この `BigInteger` が正の 2 のべき乗（`1, 2, 4, 8, ...`）であるかを判定します（`.NET` の `BigInteger.IsPowerOfTwo` 準拠）。

* **引数：** `&self` — 判定対象の `BigInteger` 参照
* **戻り値：** 正数かつ絶対値の 2 進表現で立っているビットがちょうど 1 個だけなら `true`、それ以外なら `false`
* **エラー・境界挙動：** パニックしません。`0` および負数（例：`-8`）は常に `false` を返します。

### abs

[コード例を見る](../../examples/System.Numerics/BigInteger.md#abs)

```rust
pub fn abs(&self) -> Self
```

この `BigInteger` の絶対値を持つ新しい `BigInteger` を返します。

* **引数：** `&self` — 対象の `BigInteger` 参照
* **戻り値：** 非負の `|self|`
* **エラー・境界挙動：** パニックしません。任意精度のため、`-i128::MIN` のような固定幅整数では溢れる値も安全に正値として返します。

### min

[コード例を見る](../../examples/System.Numerics/BigInteger.md#min)

```rust
pub fn min<'a>(&'a self, other: &'a Self) -> &'a Self
```

2 つの `BigInteger` を比較し、小さい方の参照を返します。

* **引数：**
  * `&'a self` — 1 つ目の値
  * `other: &'a Self` — 2 つ目の値
* **戻り値：** `self <= other` の場合は `self`、それ以外の場合は `other`
* **エラー・境界挙動：** パニックせず、値の複製も行いません。

### max

[コード例を見る](../../examples/System.Numerics/BigInteger.md#max)

```rust
pub fn max<'a>(&'a self, other: &'a Self) -> &'a Self
```

2 つの `BigInteger` を比較し、大きい方の参照を返します。

* **引数：**
  * `&'a self` — 1 つ目の値
  * `other: &'a Self` — 2 つ目の値
* **戻り値：** `self >= other` の場合は `self`、それ以外の場合は `other`
* **エラー・境界挙動：** パニックせず、値の複製も行いません。

### try_clamp

[コード例を見る](../../examples/System.Numerics/BigInteger.md#try_clamp)

```rust
pub fn try_clamp(&self, min: &Self, max: &Self) -> Result<Self, MathError>
```

この値を閉区間 `[min, max]` の範囲に制限した複製を返します。

* **引数：**
  * `&self` — 制限対象の値
  * `min: &Self` — 下限値
  * `max: &Self` — 上限値
* **戻り値：**
  * `Ok(BigInteger)` — `self < min` なら `min`、`self > max` なら `max`、範囲内なら `self` の複製
  * `Err(MathError)` — `min > max` の場合（`MathErrorKind::InvalidRange`）
* **エラー・境界挙動：** パニックしません。`min == max` は正常系として常に `min` の複製を返します。

### try_to_u128

[コード例を見る](../../examples/System.Numerics/BigInteger.md#try_to_u128)

```rust
pub fn try_to_u128(&self) -> Option<u128>
```

`BigInteger` の値が `0..=u128::MAX` の範囲に収まる場合、`u128` へ変換して返します。

* **引数：** `&self` — 変換元の `BigInteger` 参照
* **戻り値：** 範囲内かつ非負であれば `Some(v)`、負数またはヒープ配列表現（`> u128::MAX`）であれば `None`
* **エラー・境界挙動：** パニックしません。

### try_to_i128

[コード例を見る](../../examples/System.Numerics/BigInteger.md#try_to_i128)

```rust
pub fn try_to_i128(&self) -> Option<i128>
```

`BigInteger` の値が `i128::MIN..=i128::MAX` の範囲に収まる場合、`i128` へ変換して返します。

* **引数：** `&self` — 変換元の `BigInteger` 参照
* **戻り値：** 範囲内であれば `Some(v)`、範囲外（ヒープ配列表現を含む）であれば `None`
* **エラー・境界挙動：** パニックしません。負かつ絶対値が `1u128 << 127` の境界値も `Some(i128::MIN)` として正確に変換します。

### try_to_u64

[コード例を見る](../../examples/System.Numerics/BigInteger.md#try_to_u64)

```rust
pub fn try_to_u64(&self) -> Option<u64>
```

値が `0..=u64::MAX` に収まる場合、`u64` へ変換して返します。内部で [`try_to_u128`](#try_to_u128) を経由します。

* **引数：** `&self` — 変換元の `BigInteger` 参照
* **戻り値：** 範囲内なら `Some(v)`、負数または超過なら `None`
* **エラー・境界挙動：** パニックしません。

### try_to_u32

[コード例を見る](../../examples/System.Numerics/BigInteger.md#try_to_u32)

```rust
pub fn try_to_u32(&self) -> Option<u32>
```

値が `0..=u32::MAX` に収まる場合、`u32` へ変換して返します。内部で [`try_to_u128`](#try_to_u128) を経由します。

* **引数：** `&self` — 変換元の `BigInteger` 参照
* **戻り値：** 範囲内なら `Some(v)`、負数または超過なら `None`
* **エラー・境界挙動：** パニックしません。

### try_to_u16

[コード例を見る](../../examples/System.Numerics/BigInteger.md#try_to_u16)

```rust
pub fn try_to_u16(&self) -> Option<u16>
```

値が `0..=u16::MAX` に収まる場合、`u16` へ変換して返します。内部で [`try_to_u128`](#try_to_u128) を経由します。

* **引数：** `&self` — 変換元の `BigInteger` 参照
* **戻り値：** 範囲内なら `Some(v)`、負数または超過なら `None`
* **エラー・境界挙動：** パニックしません。

### try_to_u8

[コード例を見る](../../examples/System.Numerics/BigInteger.md#try_to_u8)

```rust
pub fn try_to_u8(&self) -> Option<u8>
```

値が `0..=u8::MAX` に収まる場合、`u8` へ変換して返します。内部で [`try_to_u128`](#try_to_u128) を経由します。

* **引数：** `&self` — 変換元の `BigInteger` 参照
* **戻り値：** 範囲内なら `Some(v)`、負数または超過なら `None`
* **エラー・境界挙動：** パニックしません。

### try_to_usize

[コード例を見る](../../examples/System.Numerics/BigInteger.md#try_to_usize)

```rust
pub fn try_to_usize(&self) -> Option<usize>
```

値が `0..=usize::MAX` に収まる場合、`usize` へ変換して返します。内部で [`try_to_u128`](#try_to_u128) を経由します。

* **引数：** `&self` — 変換元の `BigInteger` 参照
* **戻り値：** 実行ターゲットの `usize` 範囲内なら `Some(v)`、負数または超過なら `None`
* **エラー・境界挙動：** パニックしません。

### try_to_i64

[コード例を見る](../../examples/System.Numerics/BigInteger.md#try_to_i64)

```rust
pub fn try_to_i64(&self) -> Option<i64>
```

値が `i64::MIN..=i64::MAX` に収まる場合、`i64` へ変換して返します。内部で [`try_to_i128`](#try_to_i128) を経由します。

* **引数：** `&self` — 変換元の `BigInteger` 参照
* **戻り値：** 範囲内なら `Some(v)`、範囲外なら `None`
* **エラー・境界挙動：** パニックしません。

### try_to_i32

[コード例を見る](../../examples/System.Numerics/BigInteger.md#try_to_i32)

```rust
pub fn try_to_i32(&self) -> Option<i32>
```

値が `i32::MIN..=i32::MAX` に収まる場合、`i32` へ変換して返します。内部で [`try_to_i128`](#try_to_i128) を経由します。

* **引数：** `&self` — 変換元の `BigInteger` 参照
* **戻り値：** 範囲内なら `Some(v)`、範囲外なら `None`
* **エラー・境界挙動：** パニックしません。

### try_to_i16

[コード例を見る](../../examples/System.Numerics/BigInteger.md#try_to_i16)

```rust
pub fn try_to_i16(&self) -> Option<i16>
```

値が `i16::MIN..=i16::MAX` に収まる場合、`i16` へ変換して返します。内部で [`try_to_i128`](#try_to_i128) を経由します。

* **引数：** `&self` — 変換元の `BigInteger` 参照
* **戻り値：** 範囲内なら `Some(v)`、範囲外なら `None`
* **エラー・境界挙動：** パニックしません。

### try_to_i8

[コード例を見る](../../examples/System.Numerics/BigInteger.md#try_to_i8)

```rust
pub fn try_to_i8(&self) -> Option<i8>
```

値が `i8::MIN..=i8::MAX` に収まる場合、`i8` へ変換して返します。内部で [`try_to_i128`](#try_to_i128) を経由します。

* **引数：** `&self` — 変換元の `BigInteger` 参照
* **戻り値：** 範囲内なら `Some(v)`、範囲外なら `None`
* **エラー・境界挙動：** パニックしません。

### try_to_isize

[コード例を見る](../../examples/System.Numerics/BigInteger.md#try_to_isize)

```rust
pub fn try_to_isize(&self) -> Option<isize>
```

値が `isize::MIN..=isize::MAX` に収まる場合、`isize` へ変換して返します。内部で [`try_to_i128`](#try_to_i128) を経由します。

* **引数：** `&self` — 変換元の `BigInteger` 参照
* **戻り値：** 実行ターゲットの `isize` 範囲内なら `Some(v)`、範囲外なら `None`
* **エラー・境界挙動：** パニックしません。

### to_f64

[コード例を見る](../../examples/System.Numerics/BigInteger.md#to_f64)

```rust
pub fn to_f64(&self) -> f64
```

この `BigInteger` を IEEE 754 倍精度浮動小数点数（`f64`）へ最近接偶数丸めで変換します。最上位から 53 ビットの仮数と guard / sticky ビットを抽出して単一丸めを行い、独自 `scale_b` 実装でスケーリングします。

* **引数：** `&self` — 変換元の `BigInteger` 参照
* **戻り値：** 最も近い `f64` 値
* **エラー・境界挙動：** パニックしません。`0` は `+0.0` を返します。絶対値のビット長が `1024` を超える場合、または丸め処理により指数が `1023` を超えた場合は符号に応じて `f64::INFINITY` または `f64::NEG_INFINITY` を返します。

### get_bit_length

[コード例を見る](../../examples/System.Numerics/BigInteger.md#get_bit_length)

```rust
pub fn get_bit_length(&self) -> usize
```

`.NET 11` の `BigInteger.GetBitLength()` 互換で、2 の補数表現において符号ビットを除いた最小ビット長を返します。

* **引数：** `&self` — 対象の `BigInteger` 参照
* **戻り値：** `0` の場合は `0`、正数の場合は絶対値の有効ビット長、負数 `-m` の場合は `m - 1` の有効ビット長
* **エラー・境界挙動：** パニックしません。例として `0 -> 0`, `-1 -> 0`, `127 -> 7`, `-128 -> 7`, `128 -> 8`, `-129 -> 8` を返します。

### from_bytes_le

[コード例を見る](../../examples/System.Numerics/BigInteger.md#from_bytes_le)

```rust
pub fn from_bytes_le(bytes: &[u8], is_unsigned: bool) -> Self
```

リトルエンディアン順のバイト列から `BigInteger` を復元します。`is_unsigned == false` の場合は 2 の補数符号付き表現、`is_unsigned == true` の場合は符号なし絶対値表現として解釈します。

* **引数：**
  * `bytes: &[u8]` — リトルエンディアン順のバイトスライス
  * `is_unsigned: bool` — `true` なら符号なし、`false` なら 2 の補数符号付きとして解釈
* **戻り値：** 復元・正規化済みの `BigInteger`
* **エラー・境界挙動：** パニックしません。空スライスは `BigInteger::ZERO` を返します。`is_unsigned == false` かつ末尾バイトの最上位ビット（`0x80`）が立っている場合は負数として復元されます。

### from_bytes_be

[コード例を見る](../../examples/System.Numerics/BigInteger.md#from_bytes_be)

```rust
pub fn from_bytes_be(bytes: &[u8], is_unsigned: bool) -> Self
```

ビッグエンディアン順のバイト列から `BigInteger` を復元します。バイト順を反転してから [`from_bytes_le`](#from_bytes_le) へ委譲します。

* **引数：**
  * `bytes: &[u8]` — ビッグエンディアン順のバイトスライス
  * `is_unsigned: bool` — `true` なら符号なし、`false` なら 2 の補数符号付きとして解釈
* **戻り値：** 復元・正規化済みの `BigInteger`
* **エラー・境界挙動：** パニックしません。空スライスは `BigInteger::ZERO` を返します。`is_unsigned == false` かつ先頭バイトの最上位ビット（`0x80`）が立っている場合は負数として復元されます。

### try_to_bytes_le

[コード例を見る](../../examples/System.Numerics/BigInteger.md#try_to_bytes_le)

```rust
pub fn try_to_bytes_le(&self, is_unsigned: bool) -> Result<Vec<u8>, MathError>
```

`.NET 11` 互換のリトルエンディアン最小バイト列へ変換します。

* **引数：**
  * `&self` — 変換元の `BigInteger` 参照
  * `is_unsigned: bool` — `true` なら符号なし表現、`false` なら 2 の補数符号付き表現を要求
* **戻り値：**
  * `Ok(Vec<u8>)` — 最小長のリトルエンディアンバイト列（`0` は `[0x00]`）。`is_unsigned == false` で正数の最上位バイトに `0x80` が立っている場合は末尾に `0x00` を付与し、負数の場合は必要な符号ビットを保ちつつ余分な `0xFF` を除去します
  * `Err(MathError)` — 負数かつ `is_unsigned == true` の場合（`MathErrorKind::Overflow`）
* **エラー・境界挙動：** パニックしません。`128` は符号付きで `[0x80, 0x00]`、符号なしで `[0x80]` となります。`-1` は符号付きで `[0xFF]`、`-129` は `[0x7F, 0xFF]` となります。

### to_bytes_le

[コード例を見る](../../examples/System.Numerics/BigInteger.md#to_bytes_le)

```rust
pub fn to_bytes_le(&self, is_unsigned: bool) -> Vec<u8>
```

リトルエンディアン最小バイト列へ変換します。エラーを返さずに `Vec<u8>` を直接得るための利便メソッドです。

* **引数：**
  * `&self` — 変換元の `BigInteger` 参照
  * `is_unsigned: bool` — `true` なら符号なし表現、`false` なら 2 の補数符号付き表現を要求
* **戻り値：** リトルエンディアンバイト列
* **エラー・境界挙動：** パニックしません。負数かつ `is_unsigned == true` が指定された場合、[`try_to_bytes_le`](#try_to_bytes_le) が返すエラーを捕捉し、符号付き 2 の補数表現（`is_unsigned == false`）へフォールバックします。負数をエラーとして拒否したい場合は [`try_to_bytes_le`](#try_to_bytes_le) を使用してください。

### try_to_bytes_be

[コード例を見る](../../examples/System.Numerics/BigInteger.md#try_to_bytes_be)

```rust
pub fn try_to_bytes_be(&self, is_unsigned: bool) -> Result<Vec<u8>, MathError>
```

`.NET 11` 互換のビッグエンディアン最小バイト列へ変換します。[`try_to_bytes_le`](#try_to_bytes_le) の結果を反転して返します。

* **引数：**
  * `&self` — 変換元の `BigInteger` 参照
  * `is_unsigned: bool` — `true` なら符号なし表現、`false` なら 2 の補数符号付き表現を要求
* **戻り値：**
  * `Ok(Vec<u8>)` — 最小長のビッグエンディアンバイト列（`0` は `[0x00]`）
  * `Err(MathError)` — 負数かつ `is_unsigned == true` の場合（`MathErrorKind::Overflow`）
* **エラー・境界挙動：** パニックしません。

### to_bytes_be

[コード例を見る](../../examples/System.Numerics/BigInteger.md#to_bytes_be)

```rust
pub fn to_bytes_be(&self, is_unsigned: bool) -> Vec<u8>
```

ビッグエンディアン最小バイト列へ変換します。[`to_bytes_le`](#to_bytes_le) の結果を反転して返します。

* **引数：**
  * `&self` — 変換元の `BigInteger` 参照
  * `is_unsigned: bool` — `true` なら符号なし表現、`false` なら 2 の補数符号付き表現を要求
* **戻り値：** ビッグエンディアンバイト列
* **エラー・境界挙動：** パニックしません。負数かつ `is_unsigned == true` の場合は [`to_bytes_le`](#to_bytes_le) と同じく符号付き 2 の補数表現へフォールバックします。負数を拒否したい場合は [`try_to_bytes_be`](#try_to_bytes_be) を使用してください。

### get_byte_count

[コード例を見る](../../examples/System.Numerics/BigInteger.md#get_byte_count)

```rust
pub fn get_byte_count(&self, is_unsigned: bool) -> Result<usize, MathError>
```

`.NET 11` の `BigInteger.GetByteCount(bool)` 互換で、バイト列変換（[`try_to_bytes_le`](#try_to_bytes_le) / [`try_to_bytes_be`](#try_to_bytes_be)）に必要なバイト長を実際にバイト配列を構築せずに算出します。

* **引数：**
  * `&self` — 対象の `BigInteger` 参照
  * `is_unsigned: bool` — `true` なら符号なし表現、`false` なら 2 の補数符号付き表現でのバイト数を要求
* **戻り値：**
  * `Ok(usize)` — 必要な最小バイト数（`0` は常に `1`）
  * `Err(MathError)` — 負数かつ `is_unsigned == true` の場合（`MathErrorKind::Overflow`）
* **エラー・境界挙動：** パニックしません。正数の場合は符号なし `ceil(bit_len / 8)`、符号付き `ceil((bit_len + 1) / 8)`、負数の場合は符号付きで `ceil((bit_len(|self| - 1) + 1) / 8)` を返します。

### div_rem

[コード例を見る](../../examples/System.Numerics/BigInteger.md#div_rem)

```rust
pub fn div_rem(&self, divisor: &Self) -> Result<(Self, Self), MathError>
```

`self` を `divisor` で除算し、商と剰余のタプル `(quotient, remainder)` を返します。1 リム除数は高速パスで、複数リム除数は Knuth Algorithm D で計算します。

* **引数：**
  * `&self` — 被除数
  * `divisor: &Self` — 除数
* **戻り値：**
  * `Ok((BigInteger, BigInteger))` — 0 方向へ切り捨てた商と、被除数と同符号（または `0`）の剰余。常に `q * divisor + r == self` かつ `|r| < |divisor|` を満たします
  * `Err(MathError)` — `divisor` が `0` の場合（`MathErrorKind::DivideByZero`）
* **エラー・境界挙動：** パニックしません。`self == 0` かつ `divisor != 0` なら `Ok((ZERO, ZERO))` を返します。`|self| < |divisor|` なら `Ok((ZERO, self.clone()))` を返します。

### checked_div

[コード例を見る](../../examples/System.Numerics/BigInteger.md#checked_div)

```rust
pub fn checked_div(&self, rhs: &Self) -> Option<Self>
```

ゼロ除算時にパニックせず `None` を返す安全な除算です。[`div_rem`](#div_rem) の商を取り出して返します。

* **引数：**
  * `&self` — 被除数
  * `rhs: &Self` — 除数
* **戻り値：** `rhs != 0` なら 0 方向切り捨ての商 `Some(q)`、`rhs == 0` なら `None`
* **エラー・境界挙動：** パニックしません。

### checked_rem

[コード例を見る](../../examples/System.Numerics/BigInteger.md#checked_rem)

```rust
pub fn checked_rem(&self, rhs: &Self) -> Option<Self>
```

ゼロ除算時にパニックせず `None` を返す安全な剰余です。[`div_rem`](#div_rem) の剰余を取り出して返します。

* **引数：**
  * `&self` — 被除数
  * `rhs: &Self` — 除数
* **戻り値：** `rhs != 0` なら被除数と同符号（または `0`）の剰余 `Some(r)`、`rhs == 0` なら `None`
* **エラー・境界挙動：** パニックしません。

### pow

[コード例を見る](../../examples/System.Numerics/BigInteger.md#pow)

```rust
pub fn pow(&self, exponent: u32) -> Result<Self, MathError>
```

バイナリ累乗法（繰り返し二乗法）により整数乗 `self^exponent` を算出します。

* **引数：**
  * `&self` — 底
  * `exponent: u32` — 非負の 32 ビット指数
* **戻り値：** `Ok(BigInteger)` — 累乗結果。`exponent == 0` の場合は `self` が `0` を含め何であっても `Ok(BigInteger::ONE)` を返します
* **エラー・境界挙動：** パニックせず、現在の実装ではすべての `u32` 指数に対して論理エラーを返しません（`Result` 戻り値は将来の制約導入および他数学 API との統一のためです）。非常に大きな指数では結果のビット長に応じたヒープメモリを消費します。

### mod_pow

[コード例を見る](../../examples/System.Numerics/BigInteger.md#mod_pow)

```rust
pub fn mod_pow(value: &Self, exponent: &Self, modulus: &Self) -> Result<Self, MathError>
```

`.NET 11` の `BigInteger.ModPow` 準拠で、剰余累乗 `value^exponent mod modulus` をバイナリ法で効率的に算出します（RSA 1024 / 2048 ビット級に対応）。

* **引数：**
  * `value: &Self` — 底
  * `exponent: &Self` — 非負の指数
  * `modulus: &Self` — 非ゼロの法（負数が指定された場合は絶対値を使用）
* **戻り値：**
  * `Ok(BigInteger)` — 剰余累乗の結果
  * `Err(MathError)` — `exponent < 0` の場合（`MathErrorKind::DomainError`）、または `modulus == 0` の場合（`MathErrorKind::DivideByZero`）
* **エラー・境界挙動：** パニックしません。`|modulus| == 1` のチェックは `exponent == 0` より先に行われ、`Ok(BigInteger::ZERO)` を返します。`|modulus| != 1` かつ `exponent == 0` なら `Ok(BigInteger::ONE)` を返します。`value` が負数の場合、初回の `div_rem` の剰余符号が保たれるため負の結果（例：`mod_pow(-2, 3, 5) == Ok(-3)`）となり、`.NET 11` の挙動と一致します。

### greatest_common_divisor

[コード例を見る](../../examples/System.Numerics/BigInteger.md#greatest_common_divisor)

```rust
pub fn greatest_common_divisor(left: &Self, right: &Self) -> Self
```

ユークリッドの互除法により 2 つの `BigInteger` の最大公約数（GCD）を算出します（`.NET` の `BigInteger.GreatestCommonDivisor` 準拠）。

* **引数：**
  * `left: &Self` — 1 つ目の値
  * `right: &Self` — 2 つ目の値
* **戻り値：** 常に非負の最大公約数
* **エラー・境界挙動：** パニックしません。負数が渡されても絶対値で計算して非負を返します（例：`gcd(-48, 18) == 6`、`gcd(0, -7) == 7`、`gcd(0, 0) == 0`）。

### mul_schoolbook_for_verify

[コード例を見る](../../examples/System.Numerics/BigInteger.md#mul_schoolbook_for_verify)

```rust
pub fn mul_schoolbook_for_verify(&self, rhs: &Self) -> Self
```

Karatsuba 分割統治法をバイパスし、筆算乗算のみで `self * rhs` を計算するテスト・検証用メソッドです。通常の乗算には `*` 演算子を使用してください。

* **引数：**
  * `&self` — 被乗数
  * `rhs: &Self` — 乗数
* **戻り値：** 筆算乗算で算出した積 `self * rhs`
* **エラー・境界挙動：** パニックしません。いずれかのオペランドが `0` の場合は `BigInteger::ZERO` を返します。計算量は `O(n * m)` です。

### ln

[コード例を見る](../../examples/System.Numerics/BigInteger.md#ln)

```rust
pub fn ln(&self) -> f64
```

自然対数 `ln(self)` を倍精度浮動小数点数（`f64`）で返します。上位 3 リムから先頭 64 有効ビットと丸め情報を抽出して `HiLo` 演算で評価するため、`f64::MAX` をはるかに超える大整数でも正確に計算できます。

* **引数：** `&self` — 対象の `BigInteger` 参照
* **戻り値：** 自然対数の `f64` 近似値
* **エラー・境界挙動：** パニックしません。負数は `f64::NAN`、`0` は `f64::NEG_INFINITY`、`1` は `0.0` を返します。

### log

[コード例を見る](../../examples/System.Numerics/BigInteger.md#log)

```rust
pub fn log(&self, base_value: f64) -> f64
```

任意の底 `base_value` に対する対数 `log(self, base_value)` を `f64` で返します。底が `2.0` または `10.0` の場合はそれぞれ [`log2`](#log2)・[`log10`](#log10) へ委譲します。

* **引数：**
  * `&self` — 真数
  * `base_value: f64` — 対数の底
* **戻り値：** `log(self, base_value)` の `f64` 値
* **エラー・境界挙動：** パニックしません。特殊値の返却規則は以下のとおりです。
  * `base_value` が `NaN`・`1.0`・負数、または `self` が負数：`f64::NAN`
  * `self == 1`（上記 `NaN` 条件を除く）：`0.0 <= base_value < 1.0` なら `-0.0`、`base_value > 1.0`（`+∞` を含む）なら `+0.0`
  * `self == 0`：`base_value == 0.0` または `+∞` なら `f64::NAN`、`base_value > 1.0` なら `f64::NEG_INFINITY`、`0.0 < base_value < 1.0` なら `f64::INFINITY`
  * `self >= 2` かつ `base_value == 0.0` または `+∞`：`f64::NAN`

### log2

[コード例を見る](../../examples/System.Numerics/BigInteger.md#log2)

```rust
pub fn log2(&self) -> f64
```

2 を底とする対数 `log2(self)` を `f64` で返します。

* **引数：** `&self` — 対象の `BigInteger` 参照
* **戻り値：** 2 を底とする対数の `f64` 値
* **エラー・境界挙動：** パニックしません。負数は `f64::NAN`、`0` は `f64::NEG_INFINITY`、`1` は `0.0` を返します。正の 2 のべき乗（[`is_power_of_two`](#is_power_of_two) が `true`）の場合は `(bit_length - 1) as f64` を厳密値として返します。

### log10

[コード例を見る](../../examples/System.Numerics/BigInteger.md#log10)

```rust
pub fn log10(&self) -> f64
```

10 を底とする常用対数 `log10(self)` を `f64` で返します。

* **引数：** `&self` — 対象の `BigInteger` 参照
* **戻り値：** 10 を底とする対数の `f64` 値
* **エラー・境界挙動：** パニックしません。負数は `f64::NAN`、`0` は `f64::NEG_INFINITY`、`1` は `0.0` を返します。

### try_parse

[コード例を見る](../../examples/System.Numerics/BigInteger.md#try_parse)

```rust
pub fn try_parse(text: &str) -> Option<Self>
```

10 進整数文字列をパースし、失敗時は `None` を返します。内部で [`parse`](#parse) へ委譲します。

* **引数：** `text: &str` — 10 進整数を表す文字列
* **戻り値：** 成功時は `Some(BigInteger)`、形式不正時は `None`
* **エラー・境界挙動：** パニックしません。受付・拒否条件は [`parse`](#parse) と同一です。

### parse

[コード例を見る](../../examples/System.Numerics/BigInteger.md#parse)

```rust
pub fn parse(text: &str) -> Result<Self, MathError>
```

10 進整数文字列をパースして `BigInteger` を構築します。9 桁ごとの基数 `10^9` チャンクで効率的に変換します。

* **引数：** `text: &str` — 前後空白・任意の先頭 `+` / `-` 符号・ASCII 数字列 `0..=9` から成る文字列
* **戻り値：**
  * `Ok(BigInteger)` — パース・正規化済みの値（`"-0"` や `"000"` は `BigInteger::ZERO`）
  * `Err(MathError)` — 空白除去後に空文字列の場合、符号のみで桁が無い場合、または ASCII 数字以外の文字（桁区切り・アンダースコア・内部空白・英字等）が含まれる場合（`MathErrorKind::FormatError`）
* **エラー・境界挙動：** パニックしません。

### parse_hex

[コード例を見る](../../examples/System.Numerics/BigInteger.md#parse_hex)

```rust
pub fn parse_hex(text: &str, is_unsigned: bool) -> Result<Self, MathError>
```

`.NET 11` の `NumberStyles.HexNumber` 互換で、16 進文字列をパースします。

* **引数：**
  * `text: &str` — 前後空白および 16 進数字 `0-9`, `a-f`, `A-F` のみから成る文字列
  * `is_unsigned: bool` — `true` なら符号なし、`false` なら 2 の補数符号付きとして解釈（先頭ニブル `>= 8` を負数として符号拡張）
* **戻り値：**
  * `Ok(BigInteger)` — パース・正規化済みの値。奇数桁時は符号なしなら上位に `0x0`、符号付きかつ先頭ニブルに `0x8` が立っていれば上位に `0xF` を補ってバイト境界へ揃えてから [`from_bytes_be`](#from_bytes_be) へ渡します
  * `Err(MathError)` — 空白除去後に空文字列の場合、`"0x"` / `"0X"` 接頭辞・`+` / `-` 符号・非 16 進文字が含まれる場合（`MathErrorKind::FormatError`）
* **エラー・境界挙動：** パニックしません。例として `is_unsigned == false` では `"FF"` および `"F"` が `-1`、`"0FF"` および `"00FF"` が `255`、`"F7F"` が `-129` となります。`is_unsigned == true` では `"FF"` が `255`、`"F"` が `15` となります。

### to_hex_string

[コード例を見る](../../examples/System.Numerics/BigInteger.md#to_hex_string)

```rust
pub fn to_hex_string(&self, is_unsigned: bool) -> String
```

`.NET 11` の `BigInteger.ToString("X")` 互換で大文字 16 進文字列表現（`0-9`, `A-F`）を返します。

* **引数：**
  * `&self` — 変換元の `BigInteger` 参照
  * `is_unsigned: bool` — `true` なら符号なし表現、`false` なら 2 の補数符号付き表現
* **戻り値：** 大文字 16 進文字列（`0` は常に `"0"`）
  * `is_unsigned == true`：余分な先頭 `'0'` を除去して返します
  * `is_unsigned == false` かつ正数：先頭 `'0'` を除去した上で最上位ニブルが `8..=F` の場合は先頭に `'0'` を 1 桁だけ付与します（例：`255 -> "0FF"`）
  * `is_unsigned == false` かつ負数：2 桁以上かつ 2 桁目が `8..=F` である間は余分な先頭 `'F'` を除去します（例：`-1 -> "F"`, `-129 -> "F7F"`）
* **エラー・境界挙動：** パニックしません。内部で [`to_bytes_be`](#to_bytes_be) を呼び出すため、負数かつ `is_unsigned == true` の場合は符号付き 2 の補数表現へフォールバックします。

---

## 関連 API

* [`MathError`](../System/types/MathError.md) / [`MathErrorKind`](../System/types/MathError.md#matherrorkind_usage)
* [`Math`](../System/Math.md)
