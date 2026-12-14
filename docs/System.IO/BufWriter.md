[仕様トップ](../index.md) > [System.IO](./index.md) > BufWriter ｜ [このクラスのコード例一覧へ](../../examples/System.IO/BufWriter.md)

# BufWriter

任意の `Write` ライターに対して内部メモリバッファ（既定 8 KiB）を付与し、細かい書き込みをまとめてシステムコール回数を削減するジェネリックライター `BufWriter<W>` です。`Drop` 時に内部バッファの未書き出しデータを自動フラッシュします。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::BufWriter` でも再公開）
* **対応する .NET 11 型：** `System.IO.BufferedStream`（書き込み側）および `System.IO.StreamWriter` のバッファリング基盤
* **必要な Cargo Feature：** なし（常時有効）
* **導出トレイト：** `Debug`（`W: Write + Debug`）

```rust
#[derive(Debug)]
pub struct BufWriter<W: Write> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **読み取り・書き込みの型分離と型制約 `W: Write`：** [`BufReader<R>`](./BufReader.md) と分離された書き込み専用型であり、型定義自体に `W: Write` 境界を持ちます（`Drop` 時の自動フラッシュのため）。
> * **容量 `0` の安全なクランプ：** `with_capacity(0, inner)` を指定してもパニックせず、最小容量 `1` バイトへ安全にクランプします。
> * **フラッシュ境界と大データ直接バイパス：** 新しい書き込みサイズを加えると `capacity()` を超える場合、滞留中の既存データを先にフラッシュします。さらに新しい入力が `buf.len() >= capacity()` の場合は内部バッファへ溜めず下位ライターへ直接書き出します。
> * **`into_inner` の戻り値簡略化：** Rust 標準ライブラリの `IntoInnerError<BufWriter<W>>` は使用せず、`Result<W, IoError>`（[`IoResult<W>`](./types/IoError.md)）を返します。フラッシュに失敗した場合でも下位ライターの破棄漏れを防ぐため内部から取り出したうえでエラーを返します。
> * **`Drop` 時のエラー無視と明示フラッシュ推奨：** `Drop` 時の自動 `flush_buf()` でエラーが発生しても無視されるため、書き込みエラーを確実に検知したい場合は破棄前に `flush()` / `flush_async()` または [`into_inner()`](#into_inner) を呼び出してください。
> * **`Seek` 時の自動フラッシュ：** `W: Write + Seek` を満たす場合、`seek` 実行前に内部バッファを自動でフラッシュしてから下位のシークを行います。

## 実装トレイト一覧

| トレイト | 型制約 | 提供メソッド / 備考 |
| :--- | :--- | :--- |
| `Debug` | `W: Write + Debug` | 内部ライターとバッファ状態をデバッグ出力 |
| `Write` | `W: Write` | `write`, `flush`（およびデフォルト実装 `write_all`） |
| `Seek` | `W: Write + Seek` | `seek`（およびデフォルト実装 `rewind`, `stream_position`） |
| `AsyncWrite` | `W: Write + AsyncWrite` | `write_async`, `flush_async`（およびデフォルト実装 `write_all_async`） |
| `Drop` | `W: Write` | 破棄時に未書き出しバッファがあれば自動 `flush_buf()` を実行 |

## メソッド一覧

### 固有メソッド (`impl<W: Write> BufWriter<W>`)

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new BufferedStream(Stream)` | `Self` | 既定バッファ容量（8 KiB = 8,192 バイト）で生成します | [例](../../examples/System.IO/BufWriter.md#new) |
| `with_capacity` | `new BufferedStream(Stream, int)` | `Self` | 指定容量で生成します（`0` 指定時は `1` へクランプ） | [例](../../examples/System.IO/BufWriter.md#with_capacity) |
| `get_ref` | `Stream` 取得相当 | `&W` | 内部ライターへの不変参照を返します | [例](../../examples/System.IO/BufWriter.md#get_ref) |
| `get_mut` | 独自拡張 | `&mut W` | 内部ライターへの可変参照を返します | [例](../../examples/System.IO/BufWriter.md#get_mut) |
| `buffer` | 独自拡張 | `&[u8]` | 内部バッファに滞留している未書き出しバイト列を返します | [例](../../examples/System.IO/BufWriter.md#buffer) |
| `capacity` | `BufferedStream.BufferSize` | `usize` | 内部バッファの容量（バイト単位）を返します（`const fn`） | [例](../../examples/System.IO/BufWriter.md#capacity) |
| `flush_buf` | 独自拡張 | [`IoResult<()>`](./types/IoError.md) | 内部バッファの未書き出しデータのみを下位ライターへ書き出します | [例](../../examples/System.IO/BufWriter.md#flush_buf) |
| `into_inner` | 独自拡張 | [`Result<W, IoError>`](./types/IoError.md) | バッファをフラッシュしたうえで内部ライターを取り出します | [例](../../examples/System.IO/BufWriter.md#into_inner) |

### トレイト実装メソッド

| メソッド | 実装トレイト | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `write` | `Write` (`W: Write`) | [`IoResult<usize>`](./types/IoError.md) | 内部バッファへ蓄積、または超過時にフラッシュ・直接書き込みします | [例](../../examples/System.IO/BufWriter.md#write) |
| `flush` | `Write` (`W: Write`) | [`IoResult<()>`](./types/IoError.md) | 内部バッファを書き出した後、下位ライターの `flush()` も呼び出します | [例](../../examples/System.IO/BufWriter.md#flush) |
| `seek` | `Seek` (`W: Write + Seek`) | [`IoResult<u64>`](./types/IoError.md) | 内部バッファをフラッシュした後、下位ライターでシークします | [例](../../examples/System.IO/BufWriter.md#seek) |
| `write_async` | `AsyncWrite` (`W: Write + AsyncWrite`) | [`IoResult<usize>`](./types/IoError.md) | 非同期ライターへバッファ経由または直接バイパスで書き込みます | [例](../../examples/System.IO/BufWriter.md#write_async) |
| `flush_async` | `AsyncWrite` (`W: Write + AsyncWrite`) | [`IoResult<()>`](./types/IoError.md) | 内部バッファを非同期フラッシュし、下位の `flush_async()` も呼び出します | [例](../../examples/System.IO/BufWriter.md#flush_async) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.IO/BufWriter.md#new)

```rust
pub fn new(inner: W) -> Self
```

既定のバッファ容量（`8 * 1024` バイト = 8 KiB）を確保して `BufWriter<W>` を生成します。

* **引数：**
  * `inner: W` — バッファリング対象となる下位ライター
* **戻り値：** 新しい `BufWriter<W>`

### with_capacity
[コード例を見る](../../examples/System.IO/BufWriter.md#with_capacity)

```rust
pub fn with_capacity(capacity: usize, inner: W) -> Self
```

指定したバイト容量 `capacity` で `BufWriter<W>` を生成します。

* **引数：**
  * `capacity: usize` — 内部バッファ容量（バイト単位）
  * `inner: W` — バッファリング対象となる下位ライター
* **戻り値：** 新しい `BufWriter<W>`
* **境界挙動：** `capacity == 0` を指定した場合は最小容量 `1` バイトへ自動的にクランプされます

### get_ref
[コード例を見る](../../examples/System.IO/BufWriter.md#get_ref)

```rust
pub fn get_ref(&self) -> &W
```

内部に保持している下位ライターへの不変参照を返します。

* **引数：** なし
* **戻り値：** 下位ライターへの不変参照 `&W`

### get_mut
[コード例を見る](../../examples/System.IO/BufWriter.md#get_mut)

```rust
pub fn get_mut(&mut self) -> &mut W
```

内部に保持している下位ライターへの可変参照を返します。

* **引数：** なし
* **戻り値：** 下位ライターへの可変参照 `&mut W`
* **境界挙動：** 内部バッファに未書き出しデータが残っている状態で下位ライターへ直接書き込むとデータ順序が逆転する可能性があるため、直接操作する場合は先に [`flush_buf`](#flush_buf) を実行してください

### buffer
[コード例を見る](../../examples/System.IO/BufWriter.md#buffer)

```rust
pub fn buffer(&self) -> &[u8]
```

まだ下位ライターへ書き出されていない内部バッファ内のバイト列を返します。

* **引数：** なし
* **戻り値：** 未書き出しバイト列のスライス

### capacity
[コード例を見る](../../examples/System.IO/BufWriter.md#capacity)

```rust
pub const fn capacity(&self) -> usize
```

内部バッファの容量（バイト単位）を返します。

* **引数：** なし
* **戻り値：** バッファ容量（常に `1` 以上）

### flush_buf
[コード例を見る](../../examples/System.IO/BufWriter.md#flush_buf)

```rust
pub fn flush_buf(&mut self) -> IoResult<()>
```

内部バッファに滞留している未書き出しデータを下位ライター `inner` へすべて書き出します。下位ライターの `flush()` 自体は呼び出しません（下位も含めてフラッシュする場合は `Write::flush` を使用してください）。

* **引数：** なし
* **戻り値：** 全量書き出し成功時（またはバッファが空の場合）は `Ok(())`
* **境界挙動：** 下位への書き込み途中で部分書き込み後にエラーが発生した場合、書き出せた先頭分だけをバッファから取り除き、残余バイトはバッファに保持したままエラーを返します。`IoErrorKind::Interrupted` は自動再試行します
* **エラー条件：**
  * 下位ライターが `Ok(0)` を返した場合は [`IoErrorKind::WriteZero`](./types/IoError.md) を返します
  * 下位ライターが残りバイト長を超える書き込み数を返した場合は [`IoErrorKind::InvalidData`](./types/IoError.md) を返します

### into_inner
[コード例を見る](../../examples/System.IO/BufWriter.md#into_inner)

```rust
pub fn into_inner(mut self) -> Result<W, IoError>
```

内部バッファを [`flush_buf`](#flush_buf) で書き出したうえで、`BufWriter<W>` を消費して下位ライター `W` を取り出します。

* **引数：** なし
* **戻り値：** フラッシュに成功した場合は `Ok(W)`
* **エラー条件：** `flush_buf()` が失敗した場合は `Err(IoError)` を返します（内部ライターは既に取り出され、`Drop` による二重フラッシュは抑止されます）

### write
[コード例を見る](../../examples/System.IO/BufWriter.md#write)

```rust
// impl<W: Write> Write for BufWriter<W>
fn write(&mut self, buf: &[u8]) -> IoResult<usize>
```

`buf` のバイト列をバッファへ追記、または下位ライターへ書き出します。

* **引数：**
  * `buf: &[u8]` — 書き込むバイト列
* **戻り値：** 書き込んだバイト数（`Ok(usize)`）
* **境界挙動：**
  * バッファが空ではなく、かつ `self.buffer().len() + buf.len() > self.capacity()` の場合は、先に内部バッファをフラッシュします。
  * そのうえで `buf.len() >= self.capacity()` の場合はバッファへコピーせず直接 `inner.write(buf)` を呼び出します。それ以外の場合は内部バッファへ追記し `Ok(buf.len())` を返します。

### flush
[コード例を見る](../../examples/System.IO/BufWriter.md#flush)

```rust
// impl<W: Write> Write for BufWriter<W>
fn flush(&mut self) -> IoResult<()>
```

[`flush_buf`](#flush_buf) で内部バッファをすべて書き出したあと、下位ライターの `flush()` も実行します。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`、失敗時は [`IoError`](./types/IoError.md)

### seek
[コード例を見る](../../examples/System.IO/BufWriter.md#seek)

```rust
// impl<W: Write + Seek> Seek for BufWriter<W>
fn seek(&mut self, pos: SeekFrom) -> IoResult<u64>
```

内部バッファを先に [`flush_buf`](#flush_buf) で書き出してから、下位ライターの `seek(pos)` を呼び出します。

* **引数：**
  * `pos: SeekFrom` — 移動先シーク位置
* **戻り値：** シーク後の絶対バイト位置（`Ok(u64)`）

### write_async
[コード例を見る](../../examples/System.IO/BufWriter.md#write_async)

```rust
// impl<W: Write + AsyncWrite> AsyncWrite for BufWriter<W>
async fn write_async(&mut self, buf: &[u8]) -> IoResult<usize>
```

`Write::write` と同じフラッシュ境界・大データバイパス規約に従って非同期に書き込みます。

* **引数：**
  * `buf: &[u8]` — 書き込むバイト列
* **戻り値：** 書き込んだバイト数（`Ok(usize)`）
* **エラー条件：** 非同期フラッシュ中に `Ok(0)` となった場合は [`IoErrorKind::WriteZero`](./types/IoError.md)、範囲超過時は [`IoErrorKind::InvalidData`](./types/IoError.md) を返します（`IoErrorKind::Interrupted` は自動再試行）

### flush_async
[コード例を見る](../../examples/System.IO/BufWriter.md#flush_async)

```rust
// impl<W: Write + AsyncWrite> AsyncWrite for BufWriter<W>
async fn flush_async(&mut self) -> IoResult<()>
```

内部バッファを非同期フラッシュしたあと、下位ライターの `flush_async().await` を呼び出します。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`、失敗時は [`IoError`](./types/IoError.md)
