[仕様トップ](../index.md) > [System.Numerics](./index.md) > BitOperations ｜ [このクラスのコード例一覧へ](../../examples/System.Numerics/BitOperations.md)

# BitOperations

`#![no_std]` 環境で高速・安全（Panic-Free）にビット演算を行うためのユーティリティ構造体です。全 30 メソッドが `pub const fn` として実装されており、実行時だけでなくコンパイル時定数式（`const` コンテキスト）でも直接評価できます。

* **名前空間：** `dotrs::System::Numerics::BitOperations`（`dotrs::prelude` には含まれないため `use dotrs::System::Numerics::BitOperations;` と明示的にインポートします）
* **対応する .NET 11 型：** `System.Numerics.BitOperations`
* **必要な Cargo Feature：** `numerics`（`dotrs` クレートの既定 feature に含まれます。`default-features = false` で利用する場合は `features = ["numerics"]` を指定します）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点・セキュリティ設計**
> * **オーバーロードの型幅サフィックス展開：** Rust にはメソッドオーバーロードがないため、ビット幅ごとに関数名サフィックス（`_u32` / `_u64` / `_usize`、および `is_pow2` では `_i32` / `_i64` / `_isize`）を付与しています。`usize` / `isize` は `.NET` の `nuint` / `nint` に相当します。
> * **オーバーフロー安全な `checked_round_up_to_power_of_2_*` 追加：** .NET の `RoundUpToPowerOf2` は入力 `0` と上限超過ラップ時の双方で `0` を返しますが、`dotrs` では互換版 `round_up_to_power_of_2_*` に加えて、上限超過を `None`、入力 `0` を `Some(0)` として明確に区別できる独自拡張 `checked_round_up_to_power_of_2_*` を提供します。
> * **Panic-Free・シフト量マスク：** `rotate_left_*` / `rotate_right_*` は `.NET` と同じ規則でシフト量 `offset` を `as u32` に変換した上でビット幅マスク（`31` / `63` / `usize::BITS - 1`）を適用するため、負値やビット幅以上の `offset` を渡してもパニックせず未定義動作も発生しません。
> * **`is_pow2_*` の負値境界と `log2_*` の `0` 入力：** 符号付き版 `is_pow2_i32` / `is_pow2_i64` / `is_pow2_isize` は `i32::MIN` 等の最小値を含め `value <= 0` をすべて安全に `false` として返します。`log2_*` は `.NET` 互換で `0` 入力時に `0` を返します。
> * **全メソッド `const fn`：** 全 30 メソッドがコンパイル時評価可能であり、メモリ確保も一切行いません。
> * **収録範囲：** 本構造体には先頭/末尾ゼロカウント、ポップカウント、循環シフト、2 のべき乗判定、底 2 対数（切り捨て）、2 のべき乗への切り上げ（ラップ版・検査版）の計 30 メソッドを収録しています。`u128` / `i128` 向けや `Crc32C` 等の追加メソッドは含みません。

---

## 定数一覧

`BitOperations` に公開定数はありません。

## 構造体フィールド一覧

`BitOperations` はフィールドを持たないユニット構造体（`pub struct BitOperations;`）です。

## 実装トレイト一覧

`BitOperations` に対する `#[derive(...)]` や標準トレイト実装はありません（関連関数のみを提供する静的ユーティリティ型です）。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `leading_zero_count_u32` | `LeadingZeroCount(uint)` | `i32` | `u32` の先頭の連続 0 ビット数を返す（`0` は `32`） | [例](../../examples/System.Numerics/BitOperations.md#leading_zero_count_u32) |
| `leading_zero_count_u64` | `LeadingZeroCount(ulong)` | `i32` | `u64` の先頭の連続 0 ビット数を返す（`0` は `64`） | [例](../../examples/System.Numerics/BitOperations.md#leading_zero_count_u64) |
| `leading_zero_count_usize` | `LeadingZeroCount(nuint)` | `i32` | `usize` の先頭の連続 0 ビット数を返す（`0` は `usize::BITS`） | [例](../../examples/System.Numerics/BitOperations.md#leading_zero_count_usize) |
| `trailing_zero_count_u32` | `TrailingZeroCount(uint)` | `i32` | `u32` の末尾の連続 0 ビット数を返す（`0` は `32`） | [例](../../examples/System.Numerics/BitOperations.md#trailing_zero_count_u32) |
| `trailing_zero_count_u64` | `TrailingZeroCount(ulong)` | `i32` | `u64` の末尾の連続 0 ビット数を返す（`0` は `64`） | [例](../../examples/System.Numerics/BitOperations.md#trailing_zero_count_u64) |
| `trailing_zero_count_usize` | `TrailingZeroCount(nuint)` | `i32` | `usize` の末尾の連続 0 ビット数を返す（`0` は `usize::BITS`） | [例](../../examples/System.Numerics/BitOperations.md#trailing_zero_count_usize) |
| `pop_count_u32` | `PopCount(uint)` | `i32` | `u32` で `1` が立っているビット数を返す | [例](../../examples/System.Numerics/BitOperations.md#pop_count_u32) |
| `pop_count_u64` | `PopCount(ulong)` | `i32` | `u64` で `1` が立っているビット数を返す | [例](../../examples/System.Numerics/BitOperations.md#pop_count_u64) |
| `pop_count_usize` | `PopCount(nuint)` | `i32` | `usize` で `1` が立っているビット数を返す | [例](../../examples/System.Numerics/BitOperations.md#pop_count_usize) |
| `rotate_left_u32` | `RotateLeft(uint, int)` | `u32` | `u32` を左へ循環シフトする（シフト量は `& 31`） | [例](../../examples/System.Numerics/BitOperations.md#rotate_left_u32) |
| `rotate_left_u64` | `RotateLeft(ulong, int)` | `u64` | `u64` を左へ循環シフトする（シフト量は `& 63`） | [例](../../examples/System.Numerics/BitOperations.md#rotate_left_u64) |
| `rotate_left_usize` | `RotateLeft(nuint, int)` | `usize` | `usize` を左へ循環シフトする（シフト量は `& (usize::BITS - 1)`） | [例](../../examples/System.Numerics/BitOperations.md#rotate_left_usize) |
| `rotate_right_u32` | `RotateRight(uint, int)` | `u32` | `u32` を右へ循環シフトする（シフト量は `& 31`） | [例](../../examples/System.Numerics/BitOperations.md#rotate_right_u32) |
| `rotate_right_u64` | `RotateRight(ulong, int)` | `u64` | `u64` を右へ循環シフトする（シフト量は `& 63`） | [例](../../examples/System.Numerics/BitOperations.md#rotate_right_u64) |
| `rotate_right_usize` | `RotateRight(nuint, int)` | `usize` | `usize` を右へ循環シフトする（シフト量は `& (usize::BITS - 1)`） | [例](../../examples/System.Numerics/BitOperations.md#rotate_right_usize) |
| `is_pow2_u32` | `IsPow2(uint)` | `bool` | `u32` が 2 のべき乗かを判定する（`0` は `false`） | [例](../../examples/System.Numerics/BitOperations.md#is_pow2_u32) |
| `is_pow2_u64` | `IsPow2(ulong)` | `bool` | `u64` が 2 のべき乗かを判定する（`0` は `false`） | [例](../../examples/System.Numerics/BitOperations.md#is_pow2_u64) |
| `is_pow2_usize` | `IsPow2(nuint)` | `bool` | `usize` が 2 のべき乗かを判定する（`0` は `false`） | [例](../../examples/System.Numerics/BitOperations.md#is_pow2_usize) |
| `is_pow2_i32` | `IsPow2(int)` | `bool` | `i32` が正の 2 のべき乗かを判定する（`<= 0` は `false`） | [例](../../examples/System.Numerics/BitOperations.md#is_pow2_i32) |
| `is_pow2_i64` | `IsPow2(long)` | `bool` | `i64` が正の 2 のべき乗かを判定する（`<= 0` は `false`） | [例](../../examples/System.Numerics/BitOperations.md#is_pow2_i64) |
| `is_pow2_isize` | `IsPow2(nint)` | `bool` | `isize` が正の 2 のべき乗かを判定する（`<= 0` は `false`） | [例](../../examples/System.Numerics/BitOperations.md#is_pow2_isize) |
| `log2_u32` | `Log2(uint)` | `i32` | `floor(log2(value))` を返す（`0` 入力時は `0`） | [例](../../examples/System.Numerics/BitOperations.md#log2_u32) |
| `log2_u64` | `Log2(ulong)` | `i32` | `floor(log2(value))` を返す（`0` 入力時は `0`） | [例](../../examples/System.Numerics/BitOperations.md#log2_u64) |
| `log2_usize` | `Log2(nuint)` | `i32` | `floor(log2(value))` を返す（`0` 入力時は `0`） | [例](../../examples/System.Numerics/BitOperations.md#log2_usize) |
| `round_up_to_power_of_2_u32` | `RoundUpToPowerOf2(uint)` | `u32` | `u32` 以上の最小の 2 のべき乗を返す（`0`・上限超過時は `0`） | [例](../../examples/System.Numerics/BitOperations.md#round_up_to_power_of_2_u32) |
| `checked_round_up_to_power_of_2_u32` | なし（`dotrs` 独自拡張） | `Option<u32>` | `u32` 以上の最小の 2 のべき乗を返す（`0` は `Some(0)`、上限超過時は `None`） | [例](../../examples/System.Numerics/BitOperations.md#checked_round_up_to_power_of_2_u32) |
| `round_up_to_power_of_2_u64` | `RoundUpToPowerOf2(ulong)` | `u64` | `u64` 以上の最小の 2 のべき乗を返す（`0`・上限超過時は `0`） | [例](../../examples/System.Numerics/BitOperations.md#round_up_to_power_of_2_u64) |
| `checked_round_up_to_power_of_2_u64` | なし（`dotrs` 独自拡張） | `Option<u64>` | `u64` 以上の最小の 2 のべき乗を返す（`0` は `Some(0)`、上限超過時は `None`） | [例](../../examples/System.Numerics/BitOperations.md#checked_round_up_to_power_of_2_u64) |
| `round_up_to_power_of_2_usize` | `RoundUpToPowerOf2(nuint)` | `usize` | `usize` 以上の最小の 2 のべき乗を返す（`0`・上限超過時は `0`） | [例](../../examples/System.Numerics/BitOperations.md#round_up_to_power_of_2_usize) |
| `checked_round_up_to_power_of_2_usize` | なし（`dotrs` 独自拡張） | `Option<usize>` | `usize` 以上の最小の 2 のべき乗を返す（`0` は `Some(0)`、上限超過時は `None`） | [例](../../examples/System.Numerics/BitOperations.md#checked_round_up_to_power_of_2_usize) |

---

## メソッド詳細

### leading_zero_count_u32

[コード例を見る](../../examples/System.Numerics/BitOperations.md#leading_zero_count_u32)

```rust
pub const fn leading_zero_count_u32(value: u32) -> i32
```

32 ビット符号なし整数 `value` の最上位ビットから連続する `0` ビットの個数を返します。内部では `value.leading_zeros() as i32` を評価します。

* **引数：**
  * `value: u32` — 検査対象の 32 ビット符号なし整数
* **戻り値：** `0`〜`32` の範囲の先頭連続 `0` ビット数
* **エラー・境界挙動：** エラー・パニックは発生しません。`value == 0` は `32`、`value == 1` は `31`、最上位ビットが `1` の値（`u32::MAX` 等）は `0` を返します。

### leading_zero_count_u64

[コード例を見る](../../examples/System.Numerics/BitOperations.md#leading_zero_count_u64)

```rust
pub const fn leading_zero_count_u64(value: u64) -> i32
```

64 ビット符号なし整数 `value` の最上位ビットから連続する `0` ビットの個数を返します。内部では `value.leading_zeros() as i32` を評価します。

* **引数：**
  * `value: u64` — 検査対象の 64 ビット符号なし整数
* **戻り値：** `0`〜`64` の範囲の先頭連続 `0` ビット数
* **エラー・境界挙動：** エラー・パニックは発生しません。`value == 0` は `64`、`value == 1` は `63`、最上位ビットが `1` の値（`u64::MAX` 等）は `0` を返します。

### leading_zero_count_usize

[コード例を見る](../../examples/System.Numerics/BitOperations.md#leading_zero_count_usize)

```rust
pub const fn leading_zero_count_usize(value: usize) -> i32
```

ターゲットのポインタ幅符号なし整数 `value` の最上位ビットから連続する `0` ビットの個数を返します。内部では `value.leading_zeros() as i32` を評価します。

* **引数：**
  * `value: usize` — 検査対象のポインタ幅符号なし整数
* **戻り値：** `0`〜`usize::BITS as i32` の範囲の先頭連続 `0` ビット数
* **エラー・境界挙動：** エラー・パニックは発生しません。`value == 0` は `usize::BITS as i32`（64 ビット環境で `64`、32 ビット環境で `32`）、`usize::MAX` は `0` を返します。

### trailing_zero_count_u32

[コード例を見る](../../examples/System.Numerics/BitOperations.md#trailing_zero_count_u32)

```rust
pub const fn trailing_zero_count_u32(value: u32) -> i32
```

32 ビット符号なし整数 `value` の最下位ビットから連続する `0` ビットの個数を返します。内部では `value.trailing_zeros() as i32` を評価します。

* **引数：**
  * `value: u32` — 検査対象の 32 ビット符号なし整数
* **戻り値：** `0`〜`32` の範囲の末尾連続 `0` ビット数
* **エラー・境界挙動：** エラー・パニックは発生しません。`value == 0` は `32`、奇数は `0`、`0x10` は `4`、`1u32 << 31` は `31` を返します。

### trailing_zero_count_u64

[コード例を見る](../../examples/System.Numerics/BitOperations.md#trailing_zero_count_u64)

```rust
pub const fn trailing_zero_count_u64(value: u64) -> i32
```

64 ビット符号なし整数 `value` の最下位ビットから連続する `0` ビットの個数を返します。内部では `value.trailing_zeros() as i32` を評価します。

* **引数：**
  * `value: u64` — 検査対象の 64 ビット符号なし整数
* **戻り値：** `0`〜`64` の範囲の末尾連続 `0` ビット数
* **エラー・境界挙動：** エラー・パニックは発生しません。`value == 0` は `64`、奇数は `0`、`1u64 << 63` は `63` を返します。

### trailing_zero_count_usize

[コード例を見る](../../examples/System.Numerics/BitOperations.md#trailing_zero_count_usize)

```rust
pub const fn trailing_zero_count_usize(value: usize) -> i32
```

ターゲットのポインタ幅符号なし整数 `value` の最下位ビットから連続する `0` ビットの個数を返します。内部では `value.trailing_zeros() as i32` を評価します。

* **引数：**
  * `value: usize` — 検査対象のポインタ幅符号なし整数
* **戻り値：** `0`〜`usize::BITS as i32` の範囲の末尾連続 `0` ビット数
* **エラー・境界挙動：** エラー・パニックは発生しません。`value == 0` は `usize::BITS as i32`、奇数は `0`、`8` は `3` を返します。

### pop_count_u32

[コード例を見る](../../examples/System.Numerics/BitOperations.md#pop_count_u32)

```rust
pub const fn pop_count_u32(value: u32) -> i32
```

32 ビット符号なし整数 `value` 内で `1` が立っているビットの総数（ハミング重み）を返します。内部では `value.count_ones() as i32` を評価します。

* **引数：**
  * `value: u32` — 検査対象の 32 ビット符号なし整数
* **戻り値：** `0`〜`32` の範囲のセットビット数
* **エラー・境界挙動：** エラー・パニックは発生しません。`0` は `0`、`u32::MAX` は `32`、`0xA5A5_0F0F` は `16` を返します。

### pop_count_u64

[コード例を見る](../../examples/System.Numerics/BitOperations.md#pop_count_u64)

```rust
pub const fn pop_count_u64(value: u64) -> i32
```

64 ビット符号なし整数 `value` 内で `1` が立っているビットの総数（ハミング重み）を返します。内部では `value.count_ones() as i32` を評価します。

* **引数：**
  * `value: u64` — 検査対象の 64 ビット符号なし整数
* **戻り値：** `0`〜`64` の範囲のセットビット数
* **エラー・境界挙動：** エラー・パニックは発生しません。`0` は `0`、`u64::MAX` は `64` を返します。

### pop_count_usize

[コード例を見る](../../examples/System.Numerics/BitOperations.md#pop_count_usize)

```rust
pub const fn pop_count_usize(value: usize) -> i32
```

ターゲットのポインタ幅符号なし整数 `value` 内で `1` が立っているビットの総数（ハミング重み）を返します。内部では `value.count_ones() as i32` を評価します。

* **引数：**
  * `value: usize` — 検査対象のポインタ幅符号なし整数
* **戻り値：** `0`〜`usize::BITS as i32` の範囲のセットビット数
* **エラー・境界挙動：** エラー・パニックは発生しません。`0` は `0`、`usize::MAX` は `usize::BITS as i32`、`0b10110` は `3` を返します。

### rotate_left_u32

[コード例を見る](../../examples/System.Numerics/BitOperations.md#rotate_left_u32)

```rust
pub const fn rotate_left_u32(value: u32, offset: i32) -> u32
```

32 ビット符号なし整数 `value` を左方向へ `offset` ビット循環シフトします。`.NET` 互換のため、内部では `value.rotate_left((offset as u32) & 31)` としてシフト量を下位 5 ビットにマスクします。

* **引数：**
  * `value: u32` — 循環シフト対象の 32 ビット符号なし整数
  * `offset: i32` — 左方向への循環シフト量（下位 5 ビットのみ有効）
* **戻り値：** 左へ循環シフトされた 32 ビット符号なし整数
* **エラー・境界挙動：** エラー・パニックは発生しません。`offset == 33` は `1` と、`offset == -1` は `31`（実質右 1 ビット循環シフト）と同じ結果になります。`offset == 0` または `32` の倍数は `value` をそのまま返します。

### rotate_left_u64

[コード例を見る](../../examples/System.Numerics/BitOperations.md#rotate_left_u64)

```rust
pub const fn rotate_left_u64(value: u64, offset: i32) -> u64
```

64 ビット符号なし整数 `value` を左方向へ `offset` ビット循環シフトします。`.NET` 互換のため、内部では `value.rotate_left((offset as u32) & 63)` としてシフト量を下位 6 ビットにマスクします。

* **引数：**
  * `value: u64` — 循環シフト対象の 64 ビット符号なし整数
  * `offset: i32` — 左方向への循環シフト量（下位 6 ビットのみ有効）
* **戻り値：** 左へ循環シフトされた 64 ビット符号なし整数
* **エラー・境界挙動：** エラー・パニックは発生しません。`offset == 65` は `1` と、`offset == -1` は `63`（実質右 1 ビット循環シフト）と同じ結果になります。

### rotate_left_usize

[コード例を見る](../../examples/System.Numerics/BitOperations.md#rotate_left_usize)

```rust
pub const fn rotate_left_usize(value: usize, offset: i32) -> usize
```

ポインタ幅符号なし整数 `value` を左方向へ `offset` ビット循環シフトします。`.NET` 互換のため、`let mask = usize::BITS - 1;` を用いて `value.rotate_left((offset as u32) & mask)` を評価します。

* **引数：**
  * `value: usize` — 循環シフト対象のポインタ幅符号なし整数
  * `offset: i32` — 左方向への循環シフト量（`usize::BITS - 1` でマスク）
* **戻り値：** 左へ循環シフトされたポインタ幅符号なし整数
* **エラー・境界挙動：** エラー・パニックは発生しません。`offset` が負値または `usize::BITS` 以上でも安全にラップし、パニックしません。

### rotate_right_u32

[コード例を見る](../../examples/System.Numerics/BitOperations.md#rotate_right_u32)

```rust
pub const fn rotate_right_u32(value: u32, offset: i32) -> u32
```

32 ビット符号なし整数 `value` を右方向へ `offset` ビット循環シフトします。`.NET` 互換のため、内部では `value.rotate_right((offset as u32) & 31)` を評価します。

* **引数：**
  * `value: u32` — 循環シフト対象の 32 ビット符号なし整数
  * `offset: i32` — 右方向への循環シフト量（下位 5 ビットのみ有効）
* **戻り値：** 右へ循環シフトされた 32 ビット符号なし整数
* **エラー・境界挙動：** エラー・パニックは発生しません。`offset == 33` は `1` と、`offset == -1` は `31`（実質左 1 ビット循環シフト）と同じ結果になります。

### rotate_right_u64

[コード例を見る](../../examples/System.Numerics/BitOperations.md#rotate_right_u64)

```rust
pub const fn rotate_right_u64(value: u64, offset: i32) -> u64
```

64 ビット符号なし整数 `value` を右方向へ `offset` ビット循環シフトします。`.NET` 互換のため、内部では `value.rotate_right((offset as u32) & 63)` を評価します。

* **引数：**
  * `value: u64` — 循環シフト対象の 64 ビット符号なし整数
  * `offset: i32` — 右方向への循環シフト量（下位 6 ビットのみ有効）
* **戻り値：** 右へ循環シフトされた 64 ビット符号なし整数
* **エラー・境界挙動：** エラー・パニックは発生しません。`offset == 65` は `1` と、`offset == -1` は `63`（実質左 1 ビット循環シフト）と同じ結果になります。

### rotate_right_usize

[コード例を見る](../../examples/System.Numerics/BitOperations.md#rotate_right_usize)

```rust
pub const fn rotate_right_usize(value: usize, offset: i32) -> usize
```

ポインタ幅符号なし整数 `value` を右方向へ `offset` ビット循環シフトします。`.NET` 互換のため、`let mask = usize::BITS - 1;` を用いて `value.rotate_right((offset as u32) & mask)` を評価します。

* **引数：**
  * `value: usize` — 循環シフト対象のポインタ幅符号なし整数
  * `offset: i32` — 右方向への循環シフト量（`usize::BITS - 1` でマスク）
* **戻り値：** 右へ循環シフトされたポインタ幅符号なし整数
* **エラー・境界挙動：** エラー・パニックは発生しません。`offset` が負値または `usize::BITS` 以上でも安全にマスクして動作します。

### is_pow2_u32

[コード例を見る](../../examples/System.Numerics/BitOperations.md#is_pow2_u32)

```rust
pub const fn is_pow2_u32(value: u32) -> bool
```

32 ビット符号なし整数 `value` が 2 のべき乗かどうかを判定します。内部では `value.is_power_of_two()` を評価します。

* **引数：**
  * `value: u32` — 判定対象の 32 ビット符号なし整数
* **戻り値：** 2 のべき乗であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`0` は `false`、`1`（$2^0$）および `1u32 << 31` は `true` を返します。

### is_pow2_u64

[コード例を見る](../../examples/System.Numerics/BitOperations.md#is_pow2_u64)

```rust
pub const fn is_pow2_u64(value: u64) -> bool
```

64 ビット符号なし整数 `value` が 2 のべき乗かどうかを判定します。内部では `value.is_power_of_two()` を評価します。

* **引数：**
  * `value: u64` — 判定対象の 64 ビット符号なし整数
* **戻り値：** 2 のべき乗であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`0` は `false`、`1` および `1u64 << 63` は `true` を返します。

### is_pow2_usize

[コード例を見る](../../examples/System.Numerics/BitOperations.md#is_pow2_usize)

```rust
pub const fn is_pow2_usize(value: usize) -> bool
```

ポインタ幅符号なし整数 `value` が 2 のべき乗かどうかを判定します。内部では `value.is_power_of_two()` を評価します。

* **引数：**
  * `value: usize` — 判定対象のポインタ幅符号なし整数
* **戻り値：** 2 のべき乗であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`0` は `false`、`1` および `1usize << (usize::BITS - 1)` は `true` を返します。

### is_pow2_i32

[コード例を見る](../../examples/System.Numerics/BitOperations.md#is_pow2_i32)

```rust
pub const fn is_pow2_i32(value: i32) -> bool
```

32 ビット符号付き整数 `value` が正の 2 のべき乗かどうかを判定します。内部では `value > 0 && (value as u32).is_power_of_two()` を評価します。

* **引数：**
  * `value: i32` — 判定対象の 32 ビット符号付き整数
* **戻り値：** 正の 2 のべき乗であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`0`・負数・`i32::MIN`（ビット表現上は 1 ビットのみ立っているが負値）はすべて `false` を返します。

### is_pow2_i64

[コード例を見る](../../examples/System.Numerics/BitOperations.md#is_pow2_i64)

```rust
pub const fn is_pow2_i64(value: i64) -> bool
```

64 ビット符号付き整数 `value` が正の 2 のべき乗かどうかを判定します。内部では `value > 0 && (value as u64).is_power_of_two()` を評価します。

* **引数：**
  * `value: i64` — 判定対象の 64 ビット符号付き整数
* **戻り値：** 正の 2 のべき乗であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`0`・負数・`i64::MIN` はすべて `false` を返します。`1i64 << 62` は `true` を返します。

### is_pow2_isize

[コード例を見る](../../examples/System.Numerics/BitOperations.md#is_pow2_isize)

```rust
pub const fn is_pow2_isize(value: isize) -> bool
```

ポインタ幅符号付き整数 `value` が正の 2 のべき乗かどうかを判定します。内部では `value > 0 && (value as usize).is_power_of_two()` を評価します。

* **引数：**
  * `value: isize` — 判定対象のポインタ幅符号付き整数
* **戻り値：** 正の 2 のべき乗であれば `true`、それ以外は `false`
* **エラー・境界挙動：** エラー・パニックは発生しません。`0`・負数・`isize::MIN` はすべて `false` を返します。

### log2_u32

[コード例を見る](../../examples/System.Numerics/BitOperations.md#log2_u32)

```rust
pub const fn log2_u32(value: u32) -> i32
```

32 ビット符号なし整数 `value` の底 2 対数の床関数 `floor(log2(value))` を返します。内部では `31 - ((value | 1).leading_zeros() as i32)` を評価します。

* **引数：**
  * `value: u32` — 対象の 32 ビット符号なし整数
* **戻り値：** `0`〜`31` の範囲の整数値
* **エラー・境界挙動：** エラー・パニックは発生しません。`.NET` 互換で `value == 0` の場合は `0` を返します。`1` は `0`、`1023` は `9`、`1024` は `10`、`u32::MAX` は `31` を返します。

### log2_u64

[コード例を見る](../../examples/System.Numerics/BitOperations.md#log2_u64)

```rust
pub const fn log2_u64(value: u64) -> i32
```

64 ビット符号なし整数 `value` の底 2 対数の床関数 `floor(log2(value))` を返します。内部では `63 - ((value | 1).leading_zeros() as i32)` を評価します。

* **引数：**
  * `value: u64` — 対象の 64 ビット符号なし整数
* **戻り値：** `0`〜`63` の範囲の整数値
* **エラー・境界挙動：** エラー・パニックは発生しません。`.NET` 互換で `value == 0` の場合は `0` を返します。`1` は `0`、`u64::MAX` は `63` を返します。

### log2_usize

[コード例を見る](../../examples/System.Numerics/BitOperations.md#log2_usize)

```rust
pub const fn log2_usize(value: usize) -> i32
```

ポインタ幅符号なし整数 `value` の底 2 対数の床関数 `floor(log2(value))` を返します。内部では `((usize::BITS - 1) as i32) - ((value | 1).leading_zeros() as i32)` を評価します。

* **引数：**
  * `value: usize` — 対象のポインタ幅符号なし整数
* **戻り値：** `0`〜`(usize::BITS - 1) as i32` の範囲の整数値
* **エラー・境界挙動：** エラー・パニックは発生しません。`.NET` 互換で `value == 0` の場合は `0` を返します。`usize::MAX` は `(usize::BITS - 1) as i32` を返します。

### round_up_to_power_of_2_u32

[コード例を見る](../../examples/System.Numerics/BitOperations.md#round_up_to_power_of_2_u32)

```rust
pub const fn round_up_to_power_of_2_u32(value: u32) -> u32
```

`value` 以上の最小の 2 のべき乗を返します。内部では `checked_round_up_to_power_of_2_u32(value)` を呼び出し、`None` の場合は `0` を返します（`.NET` のラップ互換挙動）。

* **引数：**
  * `value: u32` — 切り上げ対象の 32 ビット符号なし整数
* **戻り値：** `value` 以上の最小の 2 のべき乗、または `0`
* **エラー・境界挙動：** エラー・パニックは発生しません。`value == 0` は `0`、`value == 1` は `1`、`value == 1u32 << 31` は `1u32 << 31`、`value > (1u32 << 31)` は上限超過ラップとして `0` を返します。入力 `0` と上限超過を区別したい場合は [`checked_round_up_to_power_of_2_u32`](#checked_round_up_to_power_of_2_u32) を使用してください。

### checked_round_up_to_power_of_2_u32

[コード例を見る](../../examples/System.Numerics/BitOperations.md#checked_round_up_to_power_of_2_u32)

```rust
pub const fn checked_round_up_to_power_of_2_u32(value: u32) -> Option<u32>
```

`value` 以上の最小の 2 のべき乗を `Option<u32>` で返します。`value == 0` は `Some(0)`、それ以外は `value.checked_next_power_of_two()` を返します（`dotrs` 独自拡張）。

* **引数：**
  * `value: u32` — 切り上げ対象の 32 ビット符号なし整数
* **戻り値：** `0` の場合は `Some(0)`、表現可能な場合は `Some(最小の 2 のべき乗)`、上限超過時は `None`
* **エラー・境界挙動：** エラー・パニックは発生しません。`value` が `1..=(1u32 << 31)` の範囲なら `Some(...)`、`(1u32 << 31) + 1..=u32::MAX` の範囲なら `None` を返します。

### round_up_to_power_of_2_u64

[コード例を見る](../../examples/System.Numerics/BitOperations.md#round_up_to_power_of_2_u64)

```rust
pub const fn round_up_to_power_of_2_u64(value: u64) -> u64
```

`value` 以上の最小の 2 のべき乗を返します。内部では `checked_round_up_to_power_of_2_u64(value)` を呼び出し、`None` の場合は `0` を返します（`.NET` のラップ互換挙動）。

* **引数：**
  * `value: u64` — 切り上げ対象の 64 ビット符号なし整数
* **戻り値：** `value` 以上の最小の 2 のべき乗、または `0`
* **エラー・境界挙動：** エラー・パニックは発生しません。`value == 0` は `0`、`value == 1u64 << 63` は `1u64 << 63`、`value > (1u64 << 63)` は上限超過ラップとして `0` を返します。入力 `0` と上限超過を区別したい場合は [`checked_round_up_to_power_of_2_u64`](#checked_round_up_to_power_of_2_u64) を使用してください。

### checked_round_up_to_power_of_2_u64

[コード例を見る](../../examples/System.Numerics/BitOperations.md#checked_round_up_to_power_of_2_u64)

```rust
pub const fn checked_round_up_to_power_of_2_u64(value: u64) -> Option<u64>
```

`value` 以上の最小の 2 のべき乗を `Option<u64>` で返します。`value == 0` は `Some(0)`、それ以外は `value.checked_next_power_of_two()` を返します（`dotrs` 独自拡張）。

* **引数：**
  * `value: u64` — 切り上げ対象の 64 ビット符号なし整数
* **戻り値：** `0` の場合は `Some(0)`、表現可能な場合は `Some(最小の 2 のべき乗)`、上限超過時は `None`
* **エラー・境界挙動：** エラー・パニックは発生しません。`value` が `1..=(1u64 << 63)` の範囲なら `Some(...)`、`(1u64 << 63) + 1..=u64::MAX` の範囲なら `None` を返します。

### round_up_to_power_of_2_usize

[コード例を見る](../../examples/System.Numerics/BitOperations.md#round_up_to_power_of_2_usize)

```rust
pub const fn round_up_to_power_of_2_usize(value: usize) -> usize
```

`value` 以上の最小の 2 のべき乗を返します。内部では `checked_round_up_to_power_of_2_usize(value)` を呼び出し、`None` の場合は `0` を返します（`.NET` のラップ互換挙動）。

* **引数：**
  * `value: usize` — 切り上げ対象のポインタ幅符号なし整数
* **戻り値：** `value` 以上の最小の 2 のべき乗、または `0`
* **エラー・境界挙動：** エラー・パニックは発生しません。`value == 0` は `0`、最大 2 のべき乗（`1usize << (usize::BITS - 1)`）を超えた場合は上限超過ラップとして `0` を返します。入力 `0` と上限超過を区別したい場合は [`checked_round_up_to_power_of_2_usize`](#checked_round_up_to_power_of_2_usize) を使用してください。

### checked_round_up_to_power_of_2_usize

[コード例を見る](../../examples/System.Numerics/BitOperations.md#checked_round_up_to_power_of_2_usize)

```rust
pub const fn checked_round_up_to_power_of_2_usize(value: usize) -> Option<usize>
```

`value` 以上の最小の 2 のべき乗を `Option<usize>` で返します。`value == 0` は `Some(0)`、それ以外は `value.checked_next_power_of_two()` を返します（`dotrs` 独自拡張）。

* **引数：**
  * `value: usize` — 切り上げ対象のポインタ幅符号なし整数
* **戻り値：** `0` の場合は `Some(0)`、表現可能な場合は `Some(最小の 2 のべき乗)`、上限超過時は `None`
* **エラー・境界挙動：** エラー・パニックは発生しません。`value > (1usize << (usize::BITS - 1))` の場合に `None` を返します。
