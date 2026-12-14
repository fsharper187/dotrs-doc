[仕様トップ](../index.md) > [System.IO](./index.md) > SliceCursor ｜ [このクラスのコード例一覧へ](../../examples/System.IO/SliceCursor.md)

# SliceCursor

メモリ上のバイトスライス `&'a [u8]` から境界安全かつゼロコピーでバイナリデータを読み取るための軽量カーソル `SliceCursor<'a>` です。エンディアン明示の整数・浮動小数点数読み取り、先読み（ピーク）、区切りバイト走査に加え、`Read` / `BufRead` / `AsyncRead` トレイトも実装しています。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::SliceCursor` でも再公開）
* **対応する .NET 11 型：** `System.Buffers.Binary.BinaryPrimitives` + `System.IO.BinaryReader`（メモリ境界安全なゼロコピー版）
* **必要な Cargo Feature：** なし（常時有効）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`

```rust
#[derive(Clone, Copy, Debug, Default)]
pub struct SliceCursor<'a> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **寿命 `'a` 付きゼロコピースライス抽出：** `SliceCursor<'a>` は `Copy` を実装する軽量値型であり、[`as_slice`](#as_slice)・[`remaining_slice`](#remaining_slice)・[`peek_slice`](#peek_slice)・[`read_exact_slice`](#read_exact_slice)・[`read_until`](#read_until) は新規コピーやヒープ割り当てを行わず元のスライス寿命 `'a` を持つ参照をそのまま返します。
> * **LE/BE 明示の数値読み取り：** .NET の `BinaryReader` はリトルエンディアン固定ですが、`SliceCursor<'a>` は `u16`〜`u128`・`i16`〜`i128`・`f32`・`f64` のすべてについて `_le`（リトルエンディアン）と `_be`（ビッグエンディアン）の双方を備えています。
> * **失敗時のカーソル位置不変（Atomic Rollback）：** 残量不足による `UnexpectedEof`（`skip`, `read_exact_slice`, 数値読み取り各種）、範囲外指定による `InvalidInput`（`set_position`）、区切り文字未検出時の `None`（`read_until`）のいずれにおいても、失敗時は現在位置 `position()` を一切進めないことが保証されています。
> * **`Cursor<T>` との違いと `BufRead::read_until`：** [`Cursor<T>`](./Cursor.md) が `u64` 位置と `Seek` トレイトを持つのに対し、`SliceCursor<'a>` は `usize` 位置で動作し `Seek` は実装しません（位置変更は [`set_position`](#set_position) を使用します）。また固有メソッド `read_until(delim: u8) -> Option<&'a [u8]>` はトレイト `BufRead::read_until(byte: u8, buf: &mut Vec<u8>)` よりメソッド解決で優先されるため、トレイト版を明示呼び出しする場合は `BufRead::read_until(&mut cursor, ...)` と記述します。

## 実装トレイト一覧

| トレイト | 提供メソッド / 備考 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug`, `Default` | `Default::default()` は空スライス `&[]`・位置 `0` のカーソルを生成 |
| `Read` | `read`（およびデフォルト実装 `read_exact`, `read_to_end`, `read_to_string`, `take`） |
| `BufRead` | `fill_buf`, `consume`（およびデフォルト実装 `read_until`, `read_line`, `lines`） |
| `AsyncRead` | `read_async`（およびデフォルト実装 `read_exact_async`, `read_to_end_async`, `read_to_string_async`） |

## メソッド一覧

### 基本操作・検査・ゼロコピー読み取り

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new BinaryReader(Stream)` 相当 | `Self` | バイトスライスの先頭位置 `0` から読み取るカーソルを生成します（`const fn`） | [例](../../examples/System.IO/SliceCursor.md#new) |
| `as_slice` | 独自拡張 | `&'a [u8]` | 元になっているバイトスライス全体を返します（`const fn`） | [例](../../examples/System.IO/SliceCursor.md#as_slice) |
| `position` | `BaseStream.Position` 相当 | `usize` | 現在の読み取り位置（バイト単位）を返します（`const fn`） | [例](../../examples/System.IO/SliceCursor.md#position) |
| `len` | `BaseStream.Length` 相当 | `usize` | 元スライス全体のバイト長を返します（`const fn`） | [例](../../examples/System.IO/SliceCursor.md#len) |
| `remaining` | 独自拡張 | `usize` | 未読の残りバイト数を返します（`const fn`） | [例](../../examples/System.IO/SliceCursor.md#remaining) |
| `is_empty` | 独自拡張 | `bool` | 未読の残りバイト数が `0` かどうかを判定します（`const fn`） | [例](../../examples/System.IO/SliceCursor.md#is_empty) |
| `set_position` | `BaseStream.Position` (set) 相当 | [`IoResult<()>`](./types/IoError.md) | 範囲チェック付きで読み取り位置を設定します | [例](../../examples/System.IO/SliceCursor.md#set_position) |
| `remaining_slice` | 独自拡張 | `&'a [u8]` | 現在位置から末尾までの未読スライスをゼロコピーで返します | [例](../../examples/System.IO/SliceCursor.md#remaining_slice) |
| `peek_u8` | `BinaryReader.PeekChar()` 相当（バイト版） | `Option<u8>` | 位置を進めずに次の 1 バイトを覗き見します | [例](../../examples/System.IO/SliceCursor.md#peek_u8) |
| `peek_slice` | 独自拡張 | `Option<&'a [u8]>` | 位置を進めずに現在位置から `len` バイトのスライスを覗き見します | [例](../../examples/System.IO/SliceCursor.md#peek_slice) |
| `skip` | 独自拡張 | [`IoResult<()>`](./types/IoError.md) | 指定バイト数だけ読み取り位置を進めます | [例](../../examples/System.IO/SliceCursor.md#skip) |
| `read_exact_slice` | `BinaryReader.ReadBytes(int)` 相当（ゼロコピー） | [`IoResult<&'a [u8]>`](./types/IoError.md) | 正確に `len` バイトのスライスをゼロコピーで切り出して位置を進めます | [例](../../examples/System.IO/SliceCursor.md#read_exact_slice) |
| `read_until` | 独自拡張 | `Option<&'a [u8]>` | 区切りバイト `delim` 手前までを切り出し、位置を `delim` 直後へ進めます | [例](../../examples/System.IO/SliceCursor.md#read_until) |

### 8 bit 整数・エンディアン明示数値読み取り

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read_u8` | `BinaryReader.ReadByte()` | [`IoResult<u8>`](./types/IoError.md) | 符号なし 8 bit 整数 `u8` を 1 バイト読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_u8) |
| `read_i8` | `BinaryReader.ReadSByte()` | [`IoResult<i8>`](./types/IoError.md) | 符号付き 8 bit 整数 `i8` を 1 バイト読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_i8) |
| `read_u16_le` | `BinaryPrimitives.ReadUInt16LittleEndian` | [`IoResult<u16>`](./types/IoError.md) | リトルエンディアンで `u16`（2 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_u16_le) |
| `read_u16_be` | `BinaryPrimitives.ReadUInt16BigEndian` | [`IoResult<u16>`](./types/IoError.md) | ビッグエンディアンで `u16`（2 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_u16_be) |
| `read_i16_le` | `BinaryPrimitives.ReadInt16LittleEndian` | [`IoResult<i16>`](./types/IoError.md) | リトルエンディアンで `i16`（2 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_i16_le) |
| `read_i16_be` | `BinaryPrimitives.ReadInt16BigEndian` | [`IoResult<i16>`](./types/IoError.md) | ビッグエンディアンで `i16`（2 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_i16_be) |
| `read_u32_le` | `BinaryPrimitives.ReadUInt32LittleEndian` | [`IoResult<u32>`](./types/IoError.md) | リトルエンディアンで `u32`（4 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_u32_le) |
| `read_u32_be` | `BinaryPrimitives.ReadUInt32BigEndian` | [`IoResult<u32>`](./types/IoError.md) | ビッグエンディアンで `u32`（4 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_u32_be) |
| `read_i32_le` | `BinaryPrimitives.ReadInt32LittleEndian` | [`IoResult<i32>`](./types/IoError.md) | リトルエンディアンで `i32`（4 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_i32_le) |
| `read_i32_be` | `BinaryPrimitives.ReadInt32BigEndian` | [`IoResult<i32>`](./types/IoError.md) | ビッグエンディアンで `i32`（4 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_i32_be) |
| `read_u64_le` | `BinaryPrimitives.ReadUInt64LittleEndian` | [`IoResult<u64>`](./types/IoError.md) | リトルエンディアンで `u64`（8 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_u64_le) |
| `read_u64_be` | `BinaryPrimitives.ReadUInt64BigEndian` | [`IoResult<u64>`](./types/IoError.md) | ビッグエンディアンで `u64`（8 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_u64_be) |
| `read_i64_le` | `BinaryPrimitives.ReadInt64LittleEndian` | [`IoResult<i64>`](./types/IoError.md) | リトルエンディアンで `i64`（8 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_i64_le) |
| `read_i64_be` | `BinaryPrimitives.ReadInt64BigEndian` | [`IoResult<i64>`](./types/IoError.md) | ビッグエンディアンで `i64`（8 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_i64_be) |
| `read_u128_le` | `BinaryPrimitives.ReadUInt128LittleEndian` | [`IoResult<u128>`](./types/IoError.md) | リトルエンディアンで `u128`（16 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_u128_le) |
| `read_u128_be` | `BinaryPrimitives.ReadUInt128BigEndian` | [`IoResult<u128>`](./types/IoError.md) | ビッグエンディアンで `u128`（16 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_u128_be) |
| `read_i128_le` | `BinaryPrimitives.ReadInt128LittleEndian` | [`IoResult<i128>`](./types/IoError.md) | リトルエンディアンで `i128`（16 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_i128_le) |
| `read_i128_be` | `BinaryPrimitives.ReadInt128BigEndian` | [`IoResult<i128>`](./types/IoError.md) | ビッグエンディアンで `i128`（16 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_i128_be) |
| `read_f32_le` | `BinaryPrimitives.ReadSingleLittleEndian` | [`IoResult<f32>`](./types/IoError.md) | リトルエンディアンで IEEE 754 `f32`（4 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_f32_le) |
| `read_f32_be` | `BinaryPrimitives.ReadSingleBigEndian` | [`IoResult<f32>`](./types/IoError.md) | ビッグエンディアンで IEEE 754 `f32`（4 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_f32_be) |
| `read_f64_le` | `BinaryPrimitives.ReadDoubleLittleEndian` | [`IoResult<f64>`](./types/IoError.md) | リトルエンディアンで IEEE 754 `f64`（8 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_f64_le) |
| `read_f64_be` | `BinaryPrimitives.ReadDoubleBigEndian` | [`IoResult<f64>`](./types/IoError.md) | ビッグエンディアンで IEEE 754 `f64`（8 バイト）を読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_f64_be) |

### トレイト実装メソッド

| メソッド | 実装トレイト | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read` | `Read` | [`IoResult<usize>`](./types/IoError.md) | 現在位置から `buf` へコピーし、読み取ったバイト数だけ位置を進めます | [例](../../examples/System.IO/SliceCursor.md#read) |
| `fill_buf` | `BufRead` | [`IoResult<&[u8]>`](./types/IoError.md) | 現在位置から末尾までの未読スライスを返します | [例](../../examples/System.IO/SliceCursor.md#fill_buf) |
| `consume` | `BufRead` | `()` | 指定バイト数だけ位置を前方へ進めます（末尾でクランプ） | [例](../../examples/System.IO/SliceCursor.md#consume) |
| `read_async` | `AsyncRead` | [`IoResult<usize>`](./types/IoError.md) | `AsyncRead` インターフェースとして非同期シグネチャで読み取ります | [例](../../examples/System.IO/SliceCursor.md#read_async) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.IO/SliceCursor.md#new)

```rust
pub const fn new(bytes: &'a [u8]) -> Self
```

先頭位置 `0` から `bytes` を読み取る新しい `SliceCursor<'a>` を生成します。`const` コンテキストで評価できます。

* **引数：**
  * `bytes: &'a [u8]` — 読み取り対象のバイトスライス
* **戻り値：** 初期位置 `0` の `SliceCursor<'a>`

### as_slice
[コード例を見る](../../examples/System.IO/SliceCursor.md#as_slice)

```rust
pub const fn as_slice(&self) -> &'a [u8]
```

現在位置にかかわらず、カーソル生成時に渡された元のバイトスライス全体を返します。

* **引数：** なし
* **戻り値：** 元スライス全体 `&'a [u8]`

### position
[コード例を見る](../../examples/System.IO/SliceCursor.md#position)

```rust
pub const fn position(&self) -> usize
```

現在の読み取り位置（先頭からのバイトオフセット）を返します。

* **引数：** なし
* **戻り値：** 現在のバイト位置（`0..=self.len()`）

### len
[コード例を見る](../../examples/System.IO/SliceCursor.md#len)

```rust
pub const fn len(&self) -> usize
```

元になっているバイトスライス全体のバイト長を返します。

* **引数：** なし
* **戻り値：** スライス全体のバイト長

### remaining
[コード例を見る](../../examples/System.IO/SliceCursor.md#remaining)

```rust
pub const fn remaining(&self) -> usize
```

現在位置から末尾までの未読バイト数（`self.len().saturating_sub(self.position())`）を返します。

* **引数：** なし
* **戻り値：** 未読バイト数

### is_empty
[コード例を見る](../../examples/System.IO/SliceCursor.md#is_empty)

```rust
pub const fn is_empty(&self) -> bool
```

未読の残りバイト数が `0` かどうかを判定します。

* **引数：** なし
* **戻り値：** `remaining() == 0` なら `true`、未読データが残っていれば `false`

### set_position
[コード例を見る](../../examples/System.IO/SliceCursor.md#set_position)

```rust
pub fn set_position(&mut self, pos: usize) -> IoResult<()>
```

読み取り位置を `pos` に設定します。`pos == self.len()`（末尾直後）も有効位置として許可されます。

* **引数：**
  * `pos: usize` — 新しいバイト位置
* **戻り値：** 範囲内であれば `Ok(())`
* **エラー条件：** `pos > self.len()` の場合、現在位置を変更せずに [`IoErrorKind::InvalidInput`](./types/IoError.md) を返します

### remaining_slice
[コード例を見る](../../examples/System.IO/SliceCursor.md#remaining_slice)

```rust
pub fn remaining_slice(&self) -> &'a [u8]
```

現在位置から末尾までの未読スライスをゼロコピーで返します。カーソル位置は変更しません。

* **引数：** なし
* **戻り値：** 未読部分のスライス `&'a [u8]`（末尾到達時は空スライス `&[]`）

### peek_u8
[コード例を見る](../../examples/System.IO/SliceCursor.md#peek_u8)

```rust
pub fn peek_u8(&self) -> Option<u8>
```

カーソル位置を進めずに次の 1 バイトを覗き見します。

* **引数：** なし
* **戻り値：** 次のバイト `Some(byte)`（終端到達時は `None`）

### peek_slice
[コード例を見る](../../examples/System.IO/SliceCursor.md#peek_slice)

```rust
pub fn peek_slice(&self, len: usize) -> Option<&'a [u8]>
```

カーソル位置を進めずに現在位置から `len` バイトのスライスを覗き見します。

* **引数：**
  * `len: usize` — 覗き見するバイト長
* **戻り値：** 残りバイト数が `len` 以上であれば `Some(&'a [u8])`、不足または加算オーバーフロー時は `None`

### skip
[コード例を見る](../../examples/System.IO/SliceCursor.md#skip)

```rust
pub fn skip(&mut self, len: usize) -> IoResult<()>
```

現在位置から `len` バイトを読み飛ばしてカーソル位置を進めます。

* **引数：**
  * `len: usize` — スキップするバイト数
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** 残りバイト数が `len` 未満（または加算オーバーフロー）の場合、現在位置を変更せずに [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_exact_slice
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_exact_slice)

```rust
pub fn read_exact_slice(&mut self, len: usize) -> IoResult<&'a [u8]>
```

現在位置から正確に `len` バイトのスライスをゼロコピーで切り出して返し、カーソル位置を `len` バイト進めます。

* **引数：**
  * `len: usize` — 切り出すバイト数
* **戻り値：** 元スライス上の部分参照 `Ok(&'a [u8])`
* **エラー条件：** 残りバイト数が `len` 未満（または加算オーバーフロー）の場合、現在位置を変更せずに [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_until
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_until)

```rust
pub fn read_until(&mut self, delim: u8) -> Option<&'a [u8]>
```

現在位置から区切りバイト `delim` を検索し、`delim` の直前までのスライスをゼロコピーで返したうえで、カーソル位置を `delim` の直後（区切りバイト自体は読み飛ばした位置）へ進めます。

* **引数：**
  * `delim: u8` — 検索する区切りバイト
* **戻り値：** `delim` が見つかった場合は `Some(手前までのスライス)`、`delim` が見つからない場合は現在位置を変更せず `None`

### read_u8
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_u8)

```rust
pub fn read_u8(&mut self) -> IoResult<u8>
```

符号なし 8 bit 整数 `u8` を 1 バイト読み取り、位置を 1 進めます。

* **引数：** なし
* **戻り値：** `Ok(u8)`
* **エラー条件：** 残りバイト数が `1` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_i8
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_i8)

```rust
pub fn read_i8(&mut self) -> IoResult<i8>
```

符号付き 8 bit 整数 `i8` を 1 バイト読み取り、位置を 1 進めます。

* **引数：** なし
* **戻り値：** `Ok(i8)`
* **エラー条件：** 残りバイト数が `1` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_u16_le
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_u16_le)

```rust
pub fn read_u16_le(&mut self) -> IoResult<u16>
```

リトルエンディアンで `u16` を 2 バイト読み取り、位置を 2 進めます。

* **引数：** なし
* **戻り値：** `Ok(u16)`
* **エラー条件：** 残りバイト数が `2` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_u16_be
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_u16_be)

```rust
pub fn read_u16_be(&mut self) -> IoResult<u16>
```

ビッグエンディアンで `u16` を 2 バイト読み取り、位置を 2 進めます。

* **引数：** なし
* **戻り値：** `Ok(u16)`
* **エラー条件：** 残りバイト数が `2` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_i16_le
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_i16_le)

```rust
pub fn read_i16_le(&mut self) -> IoResult<i16>
```

リトルエンディアンで `i16` を 2 バイト読み取り、位置を 2 進めます。

* **引数：** なし
* **戻り値：** `Ok(i16)`
* **エラー条件：** 残りバイト数が `2` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_i16_be
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_i16_be)

```rust
pub fn read_i16_be(&mut self) -> IoResult<i16>
```

ビッグエンディアンで `i16` を 2 バイト読み取り、位置を 2 進めます。

* **引数：** なし
* **戻り値：** `Ok(i16)`
* **エラー条件：** 残りバイト数が `2` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_u32_le
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_u32_le)

```rust
pub fn read_u32_le(&mut self) -> IoResult<u32>
```

リトルエンディアンで `u32` を 4 バイト読み取り、位置を 4 進めます。

* **引数：** なし
* **戻り値：** `Ok(u32)`
* **エラー条件：** 残りバイト数が `4` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_u32_be
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_u32_be)

```rust
pub fn read_u32_be(&mut self) -> IoResult<u32>
```

ビッグエンディアンで `u32` を 4 バイト読み取り、位置を 4 進めます。

* **引数：** なし
* **戻り値：** `Ok(u32)`
* **エラー条件：** 残りバイト数が `4` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_i32_le
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_i32_le)

```rust
pub fn read_i32_le(&mut self) -> IoResult<i32>
```

リトルエンディアンで `i32` を 4 バイト読み取り、位置を 4 進めます。

* **引数：** なし
* **戻り値：** `Ok(i32)`
* **エラー条件：** 残りバイト数が `4` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_i32_be
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_i32_be)

```rust
pub fn read_i32_be(&mut self) -> IoResult<i32>
```

ビッグエンディアンで `i32` を 4 バイト読み取り、位置を 4 進めます。

* **引数：** なし
* **戻り値：** `Ok(i32)`
* **エラー条件：** 残りバイト数が `4` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_u64_le
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_u64_le)

```rust
pub fn read_u64_le(&mut self) -> IoResult<u64>
```

リトルエンディアンで `u64` を 8 バイト読み取り、位置を 8 進めます。

* **引数：** なし
* **戻り値：** `Ok(u64)`
* **エラー条件：** 残りバイト数が `8` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_u64_be
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_u64_be)

```rust
pub fn read_u64_be(&mut self) -> IoResult<u64>
```

ビッグエンディアンで `u64` を 8 バイト読み取り、位置を 8 進めます。

* **引数：** なし
* **戻り値：** `Ok(u64)`
* **エラー条件：** 残りバイト数が `8` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_i64_le
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_i64_le)

```rust
pub fn read_i64_le(&mut self) -> IoResult<i64>
```

リトルエンディアンで `i64` を 8 バイト読み取り、位置を 8 進めます。

* **引数：** なし
* **戻り値：** `Ok(i64)`
* **エラー条件：** 残りバイト数が `8` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_i64_be
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_i64_be)

```rust
pub fn read_i64_be(&mut self) -> IoResult<i64>
```

ビッグエンディアンで `i64` を 8 バイト読み取り、位置を 8 進めます。

* **引数：** なし
* **戻り値：** `Ok(i64)`
* **エラー条件：** 残りバイト数が `8` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_u128_le
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_u128_le)

```rust
pub fn read_u128_le(&mut self) -> IoResult<u128>
```

リトルエンディアンで `u128` を 16 バイト読み取り、位置を 16 進めます。

* **引数：** なし
* **戻り値：** `Ok(u128)`
* **エラー条件：** 残りバイト数が `16` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_u128_be
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_u128_be)

```rust
pub fn read_u128_be(&mut self) -> IoResult<u128>
```

ビッグエンディアンで `u128` を 16 バイト読み取り、位置を 16 進めます。

* **引数：** なし
* **戻り値：** `Ok(u128)`
* **エラー条件：** 残りバイト数が `16` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_i128_le
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_i128_le)

```rust
pub fn read_i128_le(&mut self) -> IoResult<i128>
```

リトルエンディアンで `i128` を 16 バイト読み取り、位置を 16 進めます。

* **引数：** なし
* **戻り値：** `Ok(i128)`
* **エラー条件：** 残りバイト数が `16` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_i128_be
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_i128_be)

```rust
pub fn read_i128_be(&mut self) -> IoResult<i128>
```

ビッグエンディアンで `i128` を 16 バイト読み取り、位置を 16 進めます。

* **引数：** なし
* **戻り値：** `Ok(i128)`
* **エラー条件：** 残りバイト数が `16` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_f32_le
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_f32_le)

```rust
pub fn read_f32_le(&mut self) -> IoResult<f32>
```

リトルエンディアンで IEEE 754 単精度浮動小数点数 `f32` を 4 バイト読み取り、位置を 4 進めます。

* **引数：** なし
* **戻り値：** `Ok(f32)`
* **エラー条件：** 残りバイト数が `4` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_f32_be
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_f32_be)

```rust
pub fn read_f32_be(&mut self) -> IoResult<f32>
```

ビッグエンディアンで IEEE 754 単精度浮動小数点数 `f32` を 4 バイト読み取り、位置を 4 進めます。

* **引数：** なし
* **戻り値：** `Ok(f32)`
* **エラー条件：** 残りバイト数が `4` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_f64_le
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_f64_le)

```rust
pub fn read_f64_le(&mut self) -> IoResult<f64>
```

リトルエンディアンで IEEE 754 倍精度浮動小数点数 `f64` を 8 バイト読み取り、位置を 8 進めます。

* **引数：** なし
* **戻り値：** `Ok(f64)`
* **エラー条件：** 残りバイト数が `8` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read_f64_be
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_f64_be)

```rust
pub fn read_f64_be(&mut self) -> IoResult<f64>
```

ビッグエンディアンで IEEE 754 倍精度浮動小数点数 `f64` を 8 バイト読み取り、位置を 8 進めます。

* **引数：** なし
* **戻り値：** `Ok(f64)`
* **エラー条件：** 残りバイト数が `8` 未満の場合は位置を変更せず [`IoErrorKind::UnexpectedEof`](./types/IoError.md) を返します

### read
[コード例を見る](../../examples/System.IO/SliceCursor.md#read)

```rust
// impl Read for SliceCursor<'_>
fn read(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

現在位置から `buf` へ最大 `buf.len()` バイトをコピーし、読み取ったバイト数だけ位置を進めます。

* **引数：**
  * `buf: &mut [u8]` — 出力先バッファ
* **戻り値：** 読み取ったバイト数（終端到達時や `buf` が空の場合は `Ok(0)`）

### fill_buf
[コード例を見る](../../examples/System.IO/SliceCursor.md#fill_buf)

```rust
// impl BufRead for SliceCursor<'_>
fn fill_buf(&mut self) -> IoResult<&[u8]>
```

現在位置から末尾までの未読スライス（`self.remaining_slice()`）を返します。`BufRead::read_line` や `BufRead::lines` を直接利用する際に使用されます。

* **引数：** なし
* **戻り値：** 未読スライス（終端時は空スライス）

### consume
[コード例を見る](../../examples/System.IO/SliceCursor.md#consume)

```rust
// impl BufRead for SliceCursor<'_>
fn consume(&mut self, amt: usize)
```

読み取り位置を `amt` バイト進めます（`self.len()` を超える場合は末尾でクランプします）。

* **引数：**
  * `amt: usize` — 消費するバイト数
* **戻り値：** なし（`()`）

### read_async
[コード例を見る](../../examples/System.IO/SliceCursor.md#read_async)

```rust
// impl AsyncRead for SliceCursor<'_>
async fn read_async(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

`Read::read` と同等の読み取りを `AsyncRead` インターフェースとして非同期シグネチャで実行します（即時完了）。

* **引数：**
  * `buf: &mut [u8]` — 出力先バッファ
* **戻り値：** 読み取ったバイト数
