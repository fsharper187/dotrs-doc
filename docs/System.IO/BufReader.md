[仕様トップ](../index.md) > [System.IO](./index.md) > BufReader ｜ [このクラスのコード例一覧へ](../../examples/System.IO/BufReader.md)

# BufReader

任意の `Read` / `AsyncRead` リーダーに対して内部メモリバッファ（既定 8 KiB）を付与し、システムコール回数の削減および `BufRead`（行単位・区切りバイト単位の読み取り）を提供するジェネリックリーダー `BufReader<R>` です。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::BufReader` でも再公開）
* **対応する .NET 11 型：** `System.IO.BufferedStream`（読み取り側）および `System.IO.StreamReader` のバッファリング基盤
* **必要な Cargo Feature：** なし（常時有効）
* **導出トレイト：** `Debug`（`R: Debug`）

```rust
#[derive(Debug)]
pub struct BufReader<R> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **読み取り・書き込みの型分離：** .NET の `BufferedStream` は読み取り・書き込みを単一クラスで兼務しますが、`dotrs` では読み取り専用の `BufReader<R>` と書き込み専用の [`BufWriter<W>`](./BufWriter.md) に分離しています。
> * **容量 `0` の安全なクランプ：** `with_capacity(0, inner)` を指定してもパニックやゼロ長無限ループを起こさず、最小容量 `1` バイトへ自動的にクランプします。
> * **バッファ内 `SeekFrom::Current` 最適化：** 内部バッファに保持されている未読/既読範囲内に収まる `SeekFrom::Current(delta)` シークでは下位リーダーの `seek` を呼ばず、内部バッファのカーソルのみを高速に移動します。バッファ範囲外への `SeekFrom::Current`、および `SeekFrom::Start` / `SeekFrom::End` では下位へシークを委譲したうえで内部バッファを同期リセットします。
> * **大バッファ直接バイパスと `Interrupted` 自動再試行：** 内部バッファが空の状態で `buf.len() >= capacity()` の読み取りを行うと、内部バッファへの余分なコピーをスキップして下位リーダーへ直接 `read` / `read_async` を行います。また `IoErrorKind::Interrupted` は内部で自動リトライします。
> * **単相化肥大化の抑制と異常戻り値ガード：** 内部バッファロジックを非ジェネリック構造体へ隔離してコードサイズ肥大化を抑えています。下位リーダーがバッファ長を超えるバイト数を返した場合は [`IoErrorKind::InvalidData`](./types/IoError.md) を返してメモリ境界を保護します。

## 実装トレイト一覧

| トレイト | 型制約 | 提供メソッド / 備考 |
| :--- | :--- | :--- |
| `Debug` | `R: Debug` | 内部リーダーとバッファ状態をデバッグ出力 |
| `Read` | `R: Read` | `read`（およびデフォルト実装 `read_exact`, `read_to_end`, `read_to_string`, `take`） |
| `BufRead` | `R: Read` | `fill_buf`, `consume`（およびデフォルト実装 `read_until`, `read_line`, `lines`） |
| `Seek` | `R: Seek` | `seek`（およびデフォルト実装 `rewind`, `stream_position`） |
| `AsyncRead` | `R: AsyncRead` | `read_async`（およびデフォルト実装 `read_exact_async`, `read_to_end_async`, `read_to_string_async`） |

## メソッド一覧

### 固有メソッド (`impl<R> BufReader<R>`)

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new BufferedStream(Stream)` | `Self` | 既定バッファ容量（8 KiB = 8,192 バイト）で生成します | [例](../../examples/System.IO/BufReader.md#new) |
| `with_capacity` | `new BufferedStream(Stream, int)` | `Self` | 指定容量で生成します（`0` 指定時は `1` へクランプ） | [例](../../examples/System.IO/BufReader.md#with_capacity) |
| `get_ref` | `Stream` 取得相当 | `&R` | 内部リーダーへの不変参照を返します（`const fn`） | [例](../../examples/System.IO/BufReader.md#get_ref) |
| `get_mut` | 独自拡張 | `&mut R` | 内部リーダーへの可変参照を返します | [例](../../examples/System.IO/BufReader.md#get_mut) |
| `buffer` | 独自拡張 | `&[u8]` | 内部バッファに先読み済みの未読バイトスライスを返します | [例](../../examples/System.IO/BufReader.md#buffer) |
| `capacity` | `BufferedStream.BufferSize` | `usize` | 内部バッファの容量（バイト単位）を返します | [例](../../examples/System.IO/BufReader.md#capacity) |
| `into_inner` | 独自拡張 | `R` | リーダーを消費して内部リーダーを取り出します（未読バッファは破棄） | [例](../../examples/System.IO/BufReader.md#into_inner) |

### トレイト実装メソッド

| メソッド | 実装トレイト | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read` | `Read` (`R: Read`) | [`IoResult<usize>`](./types/IoError.md) | 内部バッファまたは直接読み取りで `buf` へデータを読み込みます | [例](../../examples/System.IO/BufReader.md#read) |
| `fill_buf` | `BufRead` (`R: Read`) | [`IoResult<&[u8]>`](./types/IoError.md) | バッファが空の場合に下位から補充し、利用可能スライスを返します | [例](../../examples/System.IO/BufReader.md#fill_buf) |
| `consume` | `BufRead` (`R: Read`) | `()` | `fill_buf` で参照したデータのうち `amt` バイトを消費済みにします | [例](../../examples/System.IO/BufReader.md#consume) |
| `seek` | `Seek` (`R: Seek`) | [`IoResult<u64>`](./types/IoError.md) | バッファ内最適化または下位シークで読み取り位置を移動します | [例](../../examples/System.IO/BufReader.md#seek) |
| `read_async` | `AsyncRead` (`R: AsyncRead`) | [`IoResult<usize>`](./types/IoError.md) | 非同期リーダーからバッファ経由または直接バイパスで読み取ります | [例](../../examples/System.IO/BufReader.md#read_async) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.IO/BufReader.md#new)

```rust
pub fn new(inner: R) -> Self
```

既定のバッファ容量（`8 * 1024` バイト = 8 KiB）を確保して `BufReader<R>` を生成します。

* **引数：**
  * `inner: R` — バッファリング対象となる下位リーダー
* **戻り値：** 新しい `BufReader<R>`

### with_capacity
[コード例を見る](../../examples/System.IO/BufReader.md#with_capacity)

```rust
pub fn with_capacity(capacity: usize, inner: R) -> Self
```

指定したバイト容量 `capacity` で `BufReader<R>` を生成します。

* **引数：**
  * `capacity: usize` — 内部バッファ容量（バイト単位）
  * `inner: R` — バッファリング対象となる下位リーダー
* **戻り値：** 新しい `BufReader<R>`
* **境界挙動：** `capacity == 0` が指定された場合はパニックせず、最小容量 `1` バイトへ自動的にクランプしてバッファを確保します

### get_ref
[コード例を見る](../../examples/System.IO/BufReader.md#get_ref)

```rust
pub const fn get_ref(&self) -> &R
```

内部でラップしている下位リーダーへの不変参照を返します。

* **引数：** なし
* **戻り値：** 下位リーダーへの不変参照 `&R`

### get_mut
[コード例を見る](../../examples/System.IO/BufReader.md#get_mut)

```rust
pub fn get_mut(&mut self) -> &mut R
```

内部でラップしている下位リーダーへの可変参照を返します。

* **引数：** なし
* **戻り値：** 下位リーダーへの可変参照 `&mut R`
* **境界挙動：** 下位リーダーの読み取り位置や状態を直接変更すると内部バッファとの整合が崩れる可能性があるため、位置を直接操作した場合は注意してください

### buffer
[コード例を見る](../../examples/System.IO/BufReader.md#buffer)

```rust
pub fn buffer(&self) -> &[u8]
```

現在内部バッファ内に先読み保持されている未読データのスライスを返します。先読みを行っていない状態や消費完了後は空スライス `&[]` を返します。

* **引数：** なし
* **戻り値：** 内部バッファ内の未読バイトスライス

### capacity
[コード例を見る](../../examples/System.IO/BufReader.md#capacity)

```rust
pub fn capacity(&self) -> usize
```

内部バッファに確保されている容量（バイト数）を返します。

* **引数：** なし
* **戻り値：** バッファ容量（常に `1` 以上）

### into_inner
[コード例を見る](../../examples/System.IO/BufReader.md#into_inner)

```rust
pub fn into_inner(self) -> R
```

`BufReader<R>` を消費し、内部に保持していた下位リーダー `R` を取り出して返します。

* **引数：** なし
* **戻り値：** 下位リーダー `R`
* **境界挙動：** 内部バッファに先読み済みで未消費のデータが残っていた場合、そのデータは破棄され下位リーダーのストリーム位置は先読み分だけ進んだ状態のまま返されます

### read
[コード例を見る](../../examples/System.IO/BufReader.md#read)

```rust
// impl<R: Read> Read for BufReader<R>
fn read(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

内部バッファまたは下位リーダーから `buf` へデータを読み取ります。

* **引数：**
  * `buf: &mut [u8]` — 読み取り先スライス
* **戻り値：** 読み取ったバイト数（EOF 到達時または `buf.is_empty()` 時は `Ok(0)`）
* **境界挙動：**
  * `buf.is_empty()` の場合は下位へ問い合わせず即座に `Ok(0)` を返します。
  * 内部バッファが空で、かつ `buf.len() >= self.capacity()` の場合は内部バッファをバイパスして下位の `inner.read(buf)` を直接呼び出します。
  * 下位からの読み取り中に `IoErrorKind::Interrupted` が発生した場合は自動で再試行します。
* **エラー条件：** 下位リーダーが要求バッファ長を超える読み取りバイト数を返した場合は [`IoErrorKind::InvalidData`](./types/IoError.md) を返します。その他のエラーは下位リーダーからそのまま伝播します

### fill_buf
[コード例を見る](../../examples/System.IO/BufReader.md#fill_buf)

```rust
// impl<R: Read> BufRead for BufReader<R>
fn fill_buf(&mut self) -> IoResult<&[u8]>
```

内部バッファの未読データを返します。内部バッファが空の場合は下位リーダーから 1 回読み取ってバッファを補充し（`IoErrorKind::Interrupted` は自動再試行）、そのスライスを返します。

* **引数：** なし
* **戻り値：** 未読バイトスライス（EOF 到達時は空スライス `&[]`）
* **エラー条件：** 下位リーダーが内部バッファ容量を超える読み取り長を返した場合は [`IoErrorKind::InvalidData`](./types/IoError.md) を返します

### consume
[コード例を見る](../../examples/System.IO/BufReader.md#consume)

```rust
// impl<R: Read> BufRead for BufReader<R>
fn consume(&mut self, amt: usize)
```

`fill_buf` で参照した先読みデータのうち `amt` バイトを消費済みにします。

* **引数：**
  * `amt: usize` — 消費するバイト数
* **戻り値：** なし（`()`）
* **境界挙動：** 現在のバッファ有効終端 `filled` を超える `amt` が指定されてもパニックせず、`filled` の位置で安全にクランプします

### seek
[コード例を見る](../../examples/System.IO/BufReader.md#seek)

```rust
// impl<R: Seek> Seek for BufReader<R>
fn seek(&mut self, pos: SeekFrom) -> IoResult<u64>
```

ストリーム位置を移動し、移動後の絶対バイト位置を返します。

* **引数：**
  * `pos: SeekFrom` — 移動基準とオフセット
* **戻り値：** 移動後の絶対バイト位置（`Ok(u64)`）
* **境界挙動：**
  * `SeekFrom::Current(delta)` で移動先が現在バッファ内に収まる場合、下位ストリームの `seek` は呼び出さず内部バッファカーソルのみを移動して論理位置を返します。
  * バッファ範囲外の `SeekFrom::Current(delta)` の場合は未消費バイト数分を差し引いた正味オフセットで下位 `seek` を呼び出し、内部バッファをリセットします。
  * `SeekFrom::Start(_)` および `SeekFrom::End(_)` の場合は常に下位 `seek` を呼び出して内部バッファをリセットします。

### read_async
[コード例を見る](../../examples/System.IO/BufReader.md#read_async)

```rust
// impl<R: AsyncRead> AsyncRead for BufReader<R>
async fn read_async(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

非同期リーダー `R` からバッファリング読み取りを行います。

* **引数：**
  * `buf: &mut [u8]` — 読み取り先スライス
* **戻り値：** 読み取ったバイト数（EOF 時または `buf.is_empty()` 時は `Ok(0)`）
* **境界挙動：** 内部バッファに未読データが残っている場合は下位 I/O を発行せず即座にバッファから返します。バッファが空で `buf.len() >= self.capacity()` の場合は直接 `self.inner.read_async(buf).await` をバイパス実行します。`IoErrorKind::Interrupted` は自動再試行します
* **エラー条件：** 下位リーダーがバッファ長を超えるバイト数を返した場合は [`IoErrorKind::InvalidData`](./types/IoError.md) を返します
