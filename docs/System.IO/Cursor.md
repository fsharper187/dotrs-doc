[仕様トップ](../index.md) > [System.IO](./index.md) > Cursor ｜ [このクラスのコード例一覧へ](../../examples/System.IO/Cursor.md)

# Cursor

メモリ上のバイト列（`&[u8]` や `Vec<u8>` など）に対して読み取り・書き込み・シーク操作を提供する軽量カーソル `Cursor<T>` です。ヒープ割り当てを伴うラッパーを都度追加せずに、任意のバッファを `Read` / `BufRead` / `AsyncRead` / `Seek`（および `T = Vec<u8>` 時の `Write` / `AsyncWrite`）対応ストリームとして扱えます。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::Cursor` でも再公開）
* **対応する .NET 11 型：** `System.IO.MemoryStream`
* **必要な Cargo Feature：** なし（常時有効）
* **導出トレイト：** `Clone`, `Debug`, `Default`, `PartialEq`, `Eq`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
pub struct Cursor<T> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **ジェネリックラッパー構造：** .NET の `MemoryStream` は `byte[]` を内部管理する単一クラスですが、`dotrs` では任意のバッファ型 `T` をラップする `Cursor<T>` として設計されています。`T: AsRef<[u8]>` を満たす型では `Read` / `BufRead` / `AsyncRead` / `Seek` が実装され、`Cursor<Vec<u8>>` ではさらに `Write` / `AsyncWrite` が実装されます。
> * **例外廃止と `IoResult` / `IoErrorKind` 返却：** 負の位置へのシークや `usize` 範囲・加算オーバーフローを超える書き込み時は例外をスローせず、[`IoErrorKind::InvalidInput`](./types/IoError.md) を含む [`IoError`](./types/IoError.md) を返します。
> * **終端以降のシークと自動ゼロ埋め拡張：** `set_position` や `seek` で現在のバッファ長より大きい位置へ移動すること自体はエラーになりません。終端以降からの `read` は `0` バイト（EOF）を返し、`Cursor<Vec<u8>>` への `write` は未到達領域を `0u8` で埋めて自動拡張します。
> * **ゼロコピーのバイナリ数値読み取り分離：** エンディアン指定付きの数値読み取りや寿命 `'a` 付きのゼロコピースライス抽出が必要な場合は、専用の [`SliceCursor<'a>`](./SliceCursor.md) を利用します。

## 実装トレイト一覧

| トレイト | 型制約 | 提供メソッド / 備考 |
| :--- | :--- | :--- |
| `Clone`, `Debug`, `Default`, `PartialEq`, `Eq` | 各要素が対応トレイトを実装 | `Default::default()` は `Cursor::new(T::default())`（位置 `0`）を生成 |
| `Read` | `T: AsRef<[u8]>` | `read`（およびデフォルト実装 `read_exact`, `read_to_end`, `read_to_string`, `take`） |
| `BufRead` | `T: AsRef<[u8]>` | `fill_buf`, `consume`（およびデフォルト実装 `read_until`, `read_line`, `lines`） |
| `AsyncRead` | `T: AsRef<[u8]>` | `read_async`（およびデフォルト実装 `read_exact_async`, `read_to_end_async`, `read_to_string_async`） |
| `Seek` | `T: AsRef<[u8]>` | `seek`（およびデフォルト実装 `rewind`, `stream_position`） |
| `Write` | `Cursor<Vec<u8>>` | `write`, `flush`（およびデフォルト実装 `write_all`） |
| `AsyncWrite` | `Cursor<Vec<u8>>` | `write_async`, `flush_async`（およびデフォルト実装 `write_all_async`） |

## メソッド一覧

### 固有メソッド (`impl<T> Cursor<T>`)

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new MemoryStream(byte[])` | `Self` | 内部バッファをラップし、初期位置 `0` のカーソルを生成します（`const fn`） | [例](../../examples/System.IO/Cursor.md#new) |
| `position` | `MemoryStream.Position` (get) | `u64` | 現在のカーソル位置（バイト単位）を返します（`const fn`） | [例](../../examples/System.IO/Cursor.md#position) |
| `set_position` | `MemoryStream.Position` (set) | `()` | カーソル位置を直接設定します | [例](../../examples/System.IO/Cursor.md#set_position) |
| `get_ref` | `MemoryStream.GetBuffer()` 相当 | `&T` | ラップしている内部バッファへの不変参照を返します（`const fn`） | [例](../../examples/System.IO/Cursor.md#get_ref) |
| `get_mut` | 独自拡張 | `&mut T` | ラップしている内部バッファへの可変参照を返します | [例](../../examples/System.IO/Cursor.md#get_mut) |
| `into_inner` | `MemoryStream.ToArray()` 相当（所有権移動） | `T` | カーソルを消費して内部バッファの所有権を取り出します | [例](../../examples/System.IO/Cursor.md#into_inner) |

### トレイト実装メソッド

| メソッド | 実装トレイト | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read` | `Read` (`T: AsRef<[u8]>`) | [`IoResult<usize>`](./types/IoError.md) | 現在位置から最大 `buf.len()` バイトを読み取り、位置を進めます | [例](../../examples/System.IO/Cursor.md#read) |
| `fill_buf` | `BufRead` (`T: AsRef<[u8]>`) | [`IoResult<&[u8]>`](./types/IoError.md) | 現在位置から末尾までの未読スライス全体を返します | [例](../../examples/System.IO/Cursor.md#fill_buf) |
| `consume` | `BufRead` (`T: AsRef<[u8]>`) | `()` | 指定バイト数だけカーソル位置を前方へ進めます（末尾でクランプ） | [例](../../examples/System.IO/Cursor.md#consume) |
| `read_async` | `AsyncRead` (`T: AsRef<[u8]>`) | [`IoResult<usize>`](./types/IoError.md) | 現在位置から非同期にバイト列を読み取り、位置を進めます | [例](../../examples/System.IO/Cursor.md#read_async) |
| `seek` | `Seek` (`T: AsRef<[u8]>`) | [`IoResult<u64>`](./types/IoError.md) | `SeekFrom` 基準でカーソル位置を移動し、新しい位置を返します | [例](../../examples/System.IO/Cursor.md#seek) |
| `write` | `Write` (`Cursor<Vec<u8>>`) | [`IoResult<usize>`](./types/IoError.md) | 現在位置へバイト列を書き込み、必要に応じて `0u8` で拡張します | [例](../../examples/System.IO/Cursor.md#write) |
| `flush` | `Write` (`Cursor<Vec<u8>>`) | [`IoResult<()>`](./types/IoError.md) | インメモリバッファのため常に `Ok(())` を返します | [例](../../examples/System.IO/Cursor.md#flush) |
| `write_async` | `AsyncWrite` (`Cursor<Vec<u8>>`) | [`IoResult<usize>`](./types/IoError.md) | 現在位置へ非同期にバイト列を書き込みます | [例](../../examples/System.IO/Cursor.md#write_async) |
| `flush_async` | `AsyncWrite` (`Cursor<Vec<u8>>`) | [`IoResult<()>`](./types/IoError.md) | インメモリバッファのため常に `Ok(())` を返します | [例](../../examples/System.IO/Cursor.md#flush_async) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.IO/Cursor.md#new)

```rust
pub const fn new(inner: T) -> Self
```

任意のバッファ `inner` をラップし、現在位置 `0` で初期化した新しい `Cursor<T>` を生成します。`const` コンテキストでも呼び出せます。

* **引数：**
  * `inner: T` — カーソルで操作する内部バッファ（例：`Vec<u8>`, `&[u8]`, `[u8; N]`）
* **戻り値：** 初期位置 `0` の `Cursor<T>`

### position
[コード例を見る](../../examples/System.IO/Cursor.md#position)

```rust
pub const fn position(&self) -> u64
```

現在の読み書きカーソル位置をバイト単位（`0` 始まり）で返します。

* **引数：** なし
* **戻り値：** 現在のバイト位置（`u64`）

### set_position
[コード例を見る](../../examples/System.IO/Cursor.md#set_position)

```rust
pub fn set_position(&mut self, pos: u64)
```

カーソル位置を `pos` に直接設定します。

* **引数：**
  * `pos: u64` — 設定する新しいバイト位置
* **戻り値：** なし（`()`）
* **境界挙動：** 現在のバッファ長より大きい `pos` を指定してもエラーになりません。その状態で読み取りを行うと `0` バイトが返り、`Cursor<Vec<u8>>` へ書き込みを行うと隙間が `0u8` で埋められます

### get_ref
[コード例を見る](../../examples/System.IO/Cursor.md#get_ref)

```rust
pub const fn get_ref(&self) -> &T
```

カーソルが保持している内部バッファへの不変参照を取得します。

* **引数：** なし
* **戻り値：** 内部バッファへの参照 `&T`

### get_mut
[コード例を見る](../../examples/System.IO/Cursor.md#get_mut)

```rust
pub fn get_mut(&mut self) -> &mut T
```

カーソルが保持している内部バッファへの可変参照を取得します。

* **引数：** なし
* **戻り値：** 内部バッファへの可変参照 `&mut T`
* **境界挙動：** 内部バッファの長さを直接縮小・変更した場合でも `position()` は自動調整されないため、必要に応じて `set_position` で整合を保ってください

### into_inner
[コード例を見る](../../examples/System.IO/Cursor.md#into_inner)

```rust
pub fn into_inner(self) -> T
```

`Cursor<T>` を消費し、ラップしていた内部バッファ `T` の所有権を取り出して返します。

* **引数：** なし
* **戻り値：** 内部バッファ `T`

### read
[コード例を見る](../../examples/System.IO/Cursor.md#read)

```rust
// impl<T: AsRef<[u8]>> Read for Cursor<T>
fn read(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

現在位置から `buf` へ最大 `buf.len()` バイトをコピーし、読み取ったバイト数だけカーソル位置を前方へ進めます。

* **引数：**
  * `buf: &mut [u8]` — 読み取ったデータを格納する出力先スライス
* **戻り値：** 実際にコピーされたバイト数（`Ok(n)`）
* **境界挙動：** カーソル位置がバッファ末尾以降にある場合（または `usize::try_from(self.position())` が変換できない場合）、および `buf` が空の場合は、位置を変更せず `Ok(0)` を返します

### fill_buf
[コード例を見る](../../examples/System.IO/Cursor.md#fill_buf)

```rust
// impl<T: AsRef<[u8]>> BufRead for Cursor<T>
fn fill_buf(&mut self) -> IoResult<&[u8]>
```

現在位置から内部バッファ末尾までの未読スライスをそのまま返します。カーソル位置は進めません（位置を進めるには [`consume`](#consume) を使用します）。

* **引数：** なし
* **戻り値：** 未読バイトスライス（終端以降の場合は空スライス `&[]`）

### consume
[コード例を見る](../../examples/System.IO/Cursor.md#consume)

```rust
// impl<T: AsRef<[u8]>> BufRead for Cursor<T>
fn consume(&mut self, amt: usize)
```

カーソル位置を `amt` バイト前方へ進めます。

* **引数：**
  * `amt: usize` — 消費するバイト数
* **戻り値：** なし（`()`）
* **境界挙動：** 進めた後の位置は内部バッファ長 `self.get_ref().as_ref().len() as u64` で飽和クランプされるため、バッファ末尾を超えることはありません

### read_async
[コード例を見る](../../examples/System.IO/Cursor.md#read_async)

```rust
// impl<T: AsRef<[u8]>> AsyncRead for Cursor<T>
async fn read_async(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

`Read::read` と同等の読み取りを `AsyncRead` インターフェースとして非同期シグネチャで提供します。待機やスレッド切り替えを行わずに即時完了します。

* **引数：**
  * `buf: &mut [u8]` — 読み取ったデータを格納する出力先スライス
* **戻り値：** 実際にコピーされたバイト数（`Ok(n)`）

### seek
[コード例を見る](../../examples/System.IO/Cursor.md#seek)

```rust
// impl<T: AsRef<[u8]>> Seek for Cursor<T>
fn seek(&mut self, pos: SeekFrom) -> IoResult<u64>
```

`SeekFrom` で指定された基準位置から新しいカーソル位置を計算し、カーソル位置を更新して返します。

* **引数：**
  * `pos: SeekFrom` — 移動先指定（`Start(u64)` / `End(i64)` / `Current(i64)`）
* **戻り値：** 更新後のバイト位置（`Ok(new_pos)`）
* **エラー条件：** `SeekFrom::End` または `SeekFrom::Current` による計算結果が `0` 未満になる場合、または `u64::MAX` を超えてオーバーフローする場合は、カーソル位置を変更せずに [`IoErrorKind::InvalidInput`](./types/IoError.md) を返します

### write
[コード例を見る](../../examples/System.IO/Cursor.md#write)

```rust
// impl Write for Cursor<Vec<u8>>
fn write(&mut self, buf: &[u8]) -> IoResult<usize>
```

`Cursor<Vec<u8>>` の現在位置から `buf` の全バイトを上書き（または追記）し、書き込んだバイト数だけカーソル位置を進めます。

* **引数：**
  * `buf: &[u8]` — 書き込むバイト列
* **戻り値：** 書き込んだバイト数（通常は `Ok(buf.len())`）
* **境界挙動：** 書き込み終端 `pos + buf.len()` が現在の `Vec<u8>` 長を超える場合、不足分を `0u8` で初期化（`resize(end, 0)`）してからデータを書き込みます
* **エラー条件：** `self.position()` が `usize` に収まらない場合、または `pos + buf.len()` が `usize` をオーバーフローする場合は [`IoErrorKind::InvalidInput`](./types/IoError.md) を返します

### flush
[コード例を見る](../../examples/System.IO/Cursor.md#flush)

```rust
// impl Write for Cursor<Vec<u8>>
fn flush(&mut self) -> IoResult<()>
```

`Cursor<Vec<u8>>` はメモリ上の `Vec<u8>` へ直接書き込むため、追加のフラッシュ処理は不要であり常に `Ok(())` を返します。

* **引数：** なし
* **戻り値：** 常に `Ok(())`

### write_async
[コード例を見る](../../examples/System.IO/Cursor.md#write_async)

```rust
// impl AsyncWrite for Cursor<Vec<u8>>
async fn write_async(&mut self, buf: &[u8]) -> IoResult<usize>
```

`Write::write` と同等の書き込みを `AsyncWrite` インターフェースとして非同期シグネチャで提供します。即時完了します。

* **引数：**
  * `buf: &[u8]` — 書き込むバイト列
* **戻り値：** 書き込んだバイト数（`Ok(buf.len())`）
* **エラー条件：** `write` と同じく位置・サイズ範囲超過時は [`IoErrorKind::InvalidInput`](./types/IoError.md) を返します

### flush_async
[コード例を見る](../../examples/System.IO/Cursor.md#flush_async)

```rust
// impl AsyncWrite for Cursor<Vec<u8>>
async fn flush_async(&mut self) -> IoResult<()>
```

`Write::flush` と同じく常に即時 `Ok(())` を返します。

* **引数：** なし
* **戻り値：** 常に `Ok(())`
