[仕様トップ](../index.md) > [System.IO.Compression](./index.md) > DeflateStream ｜ [このクラスのコード例一覧へ](../../examples/System.IO.Compression/DeflateStream.md)

# DeflateStream

RFC 1951 準拠の生 Deflate 圧縮・展開を行う同期・非同期ストリームラッパー `DeflateStream<S>` および一括圧縮・展開ヘルパー関数（`deflate_compress`, `deflate_decompress`）です。ヘッダやチェックサムを含まない生 Deflate ビットストリームを、任意の [`Read`](../System.IO/types/Read.md) / [`Write`](../System.IO/types/Write.md) / [`AsyncRead`](../System.IO/types/AsyncRead.md) / [`AsyncWrite`](../System.IO/types/AsyncWrite.md) 実装ストリーム越しに扱えます。

* **名前空間：** `dotrs::System::IO::Compression`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.IO.Compression.DeflateStream`（`deflate_compress` / `deflate_decompress` は `dotrs` 独自の利便関数）
* **必要な Cargo Feature：** `compression`（`dotrs` 経由で `deflate` 等全 6 サブ Feature・`fs`・`encoding` が自動有効）
* **導出トレイト：** `Debug`

```rust
#[derive(Debug)]
pub struct DeflateStream<S> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外廃止と `Result` 返却：** 破損データ・不正ブロック種別・予期しない終端 (EOF)・モード不一致などは例外をスローせず、一括関数および `finish` / `finish_async` では `CompressionResult<T>`（`Result<T, CompressionError>`）、ストリーム I/O トレイト実装では [`IoResult<T>`](../System.IO/types/IoError.md) として返します。
> * **`Drop` 時の自動終端なし：** .NET の `DeflateStream.Dispose()` は終端ブロックを自動書き出ししますが、`dotrs` では `Drop` 内のエラー握りつぶしを避けるため自動確定を行いません。圧縮モードでは必ず [`finish`](#finish) または [`finish_async`](#finish_async) を呼び出して終端ブロック（`BFINAL=1`）を確定させてください。
> * **同期・非同期の完全統合：** 1 つの型 `DeflateStream<S>` が内部ストリーム `S` のトレイト境界に応じて `Read` / `Write` / `AsyncRead` / `AsyncWrite` のすべてを実装します。
> * **所有権によるラップ：** `leaveOpen` ブール引数の代わりに、[`into_inner`](#into_inner) / [`finish`](#finish) / [`finish_async`](#finish_async) が `self` を消費して内部ストリーム `S` を呼び出し元へ返却します。`get_ref` / `get_mut` で処理途中の内部ストリームを参照することもできます。
> * **非膨張保護と安全なデコード：** レベル 1..=9 では各ブロック（最大 32 KiB）ごとに Stored / Fixed / Dynamic Huffman のビット長を比較して最小方式を選択するため、乱数などの高エントロピーデータでも膨張を抑えます。復号側は最大 32 KiB の遅延拡張リングウィンドウと Kraft 不等式検証を備え、不正ビットストリームを安全に拒否します。
> * **モード不一致の実行時検証：** `Read` / `AsyncRead` を圧縮モードで呼んだ場合や、`Write` / `AsyncWrite` を展開モードで呼んだ場合は [`IoErrorKind::InvalidInput`](../System.IO/types/IoError.md) を返します。

## 実装トレイト一覧

| トレイト | 型制約 | 提供メソッド / 備考 |
| :--- | :--- | :--- |
| `Debug` | `S: Debug` | 構造体のデバッグ表現を出力（導出実装） |
| [`Read`](../System.IO/types/Read.md) | `S: Read` | `read`（およびデフォルト実装 `read_exact`, `read_to_end`, `read_to_string`, `take`） |
| [`Write`](../System.IO/types/Write.md) | `S: Write` | `write`, `flush`（およびデフォルト実装 `write_all`） |
| [`AsyncRead`](../System.IO/types/AsyncRead.md) | `S: AsyncRead` | `read_async`（およびデフォルト実装 `read_exact_async`, `read_to_end_async`, `read_to_string_async`） |
| [`AsyncWrite`](../System.IO/types/AsyncWrite.md) | `S: AsyncWrite` | `write_async`, `flush_async`（およびデフォルト実装 `write_all_async`） |

## メソッド・関数一覧

### 固有メソッド (`DeflateStream<S>`)

| メソッド | 型制約 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `new` | `S` | `new DeflateStream(Stream, CompressionMode)` | `Self` | 展開または標準レベル（`Optimal`）圧縮モードで生成します | [例](../../examples/System.IO.Compression/DeflateStream.md#new) |
| `with_level` | `S` | `new DeflateStream(Stream, CompressionLevel)` | `Self` | 指定した圧縮レベルで圧縮モードのストリームを生成します | [例](../../examples/System.IO.Compression/DeflateStream.md#with_level) |
| `into_inner` | `S` | `BaseStream`（所有権回収） | `S` | ストリームを消費して内部ストリーム `S` を取り出します | [例](../../examples/System.IO.Compression/DeflateStream.md#into_inner) |
| `get_ref` | `S` | `BaseStream` (get・不変) | `&S` | 内部ストリームへの不変参照を返します（`const fn`） | [例](../../examples/System.IO.Compression/DeflateStream.md#get_ref) |
| `get_mut` | `S` | `BaseStream` (get・可変) | `&mut S` | 内部ストリームへの可変参照を返します | [例](../../examples/System.IO.Compression/DeflateStream.md#get_mut) |
| `finish` | `S: Write` | `Dispose()`（同期終端確定） | `CompressionResult<S>` | 終端ブロックを書き出してフラッシュし、内部ストリームを返します | [例](../../examples/System.IO.Compression/DeflateStream.md#finish) |
| `finish_async` | `S: AsyncWrite` | `DisposeAsync()`（非同期終端確定） | `CompressionResult<S>` | 終端ブロックを非同期で書き出してフラッシュし、内部ストリームを返します | [例](../../examples/System.IO.Compression/DeflateStream.md#finish_async) |

### トレイト実装メソッド

| メソッド | 実装トレイト | 型制約 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `read` | [`Read`](../System.IO/types/Read.md) | `S: Read` | [`IoResult<usize>`](../System.IO/types/IoError.md) | 内部ストリームから読み取った圧縮データを同期展開します | [例](../../examples/System.IO.Compression/DeflateStream.md#read) |
| `write` | [`Write`](../System.IO/types/Write.md) | `S: Write` | [`IoResult<usize>`](../System.IO/types/IoError.md) | 入力データを同期圧縮して内部ストリームへ書き込みます | [例](../../examples/System.IO.Compression/DeflateStream.md#write) |
| `flush` | [`Write`](../System.IO/types/Write.md) | `S: Write` | [`IoResult<()>`](../System.IO/types/IoError.md) | `FlushMode::Sync` 境界を出力し、内部ストリームをフラッシュします | [例](../../examples/System.IO.Compression/DeflateStream.md#flush) |
| `read_async` | [`AsyncRead`](../System.IO/types/AsyncRead.md) | `S: AsyncRead` | [`IoResult<usize>`](../System.IO/types/IoError.md) | 内部ストリームから読み取った圧縮データを非同期展開します | [例](../../examples/System.IO.Compression/DeflateStream.md#read_async) |
| `write_async` | [`AsyncWrite`](../System.IO/types/AsyncWrite.md) | `S: AsyncWrite` | [`IoResult<usize>`](../System.IO/types/IoError.md) | 入力データを非同期圧縮して内部ストリームへ書き込みます | [例](../../examples/System.IO.Compression/DeflateStream.md#write_async) |
| `flush_async` | [`AsyncWrite`](../System.IO/types/AsyncWrite.md) | `S: AsyncWrite` | [`IoResult<()>`](../System.IO/types/IoError.md) | `FlushMode::Sync` 境界を非同期出力し、内部ストリームをフラッシュします | [例](../../examples/System.IO.Compression/DeflateStream.md#flush_async) |

### 自由関数

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `deflate_compress` | 独自拡張（一括圧縮） | `CompressionResult<Vec<u8>>` | バイト列全体を生 Deflate 形式で一括圧縮します | [例](../../examples/System.IO.Compression/DeflateStream.md#deflate_compress) |
| `deflate_decompress` | 独自拡張（一括展開） | `CompressionResult<Vec<u8>>` | 生 Deflate バイト列を一括展開します | [例](../../examples/System.IO.Compression/DeflateStream.md#deflate_decompress) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.IO.Compression/DeflateStream.md#new)

```rust
pub fn new(inner: S, mode: CompressionMode) -> Self
```

指定した動作モードで `DeflateStream<S>` を生成します。`CompressionMode::Compress` を指定した場合は標準圧縮レベル `CompressionLevel::Optimal`（Deflate レベル 6）が使用されます。

* **引数：**
  * `inner: S` — ラップする下位ストリーム（展開時は `Read`/`AsyncRead`、圧縮時は `Write`/`AsyncWrite` 実装型）
  * `mode: CompressionMode` — `Decompress`（展開）または `Compress`（圧縮）
* **戻り値：** 初期化された `DeflateStream<S>`
* **境界挙動：** 内部デコーダの 32 KiB リングウィンドウは初回デコード時まで遅延確保され、エンコーダの固定ハフマン符号表も必要時まで遅延生成されます。

### with_level
[コード例を見る](../../examples/System.IO.Compression/DeflateStream.md#with_level)

```rust
pub fn with_level(inner: S, level: CompressionLevel) -> Self
```

圧縮レベルを明示指定して圧縮モードの `DeflateStream<S>` を生成します。`CompressionLevel` は `NoCompression` → `0`、`Fastest` → `1`、`Optimal` → `6`、`SmallestSize` → `9`、`Level(n)` → `0..=9` クランプ値へ変換されます。

* **引数：**
  * `inner: S` — 圧縮データの書き込み先ストリーム
  * `level: CompressionLevel` — 圧縮レベル指定
* **戻り値：** 圧縮モードの `DeflateStream<S>`
* **境界挙動：** レベル `0` では LZ77 圧縮やハフマン符号化を行わず、常に RFC 1951 Stored ブロック（`BTYPE=00`）として出力します。

### into_inner
[コード例を見る](../../examples/System.IO.Compression/DeflateStream.md#into_inner)

```rust
pub fn into_inner(self) -> S
```

`DeflateStream<S>` を消費し、ラップしていた内部ストリーム `S` の所有権を取り出します。

* **引数：** なし（`self` を消費）
* **戻り値：** 内部ストリーム `S`
* **境界挙動：** 圧縮モードで未書き込みデータや終端ブロック（`BFINAL=1`）が残っていてもフラッシュせずに破棄して返します。完全な圧縮ストリームが必要な場合は、代わりに [`finish`](#finish) または [`finish_async`](#finish_async) を使用してください。

### get_ref
[コード例を見る](../../examples/System.IO.Compression/DeflateStream.md#get_ref)

```rust
pub const fn get_ref(&self) -> &S
```

内部ストリーム `S` への不変参照を返します。`const` コンテキストでも呼び出せます。

* **引数：** なし
* **戻り値：** 内部ストリームへの `&S`

### get_mut
[コード例を見る](../../examples/System.IO.Compression/DeflateStream.md#get_mut)

```rust
pub fn get_mut(&mut self) -> &mut S
```

内部ストリーム `S` への可変参照を返します。

* **引数：** なし
* **戻り値：** 内部ストリームへの `&mut S`
* **境界挙動：** 圧縮・展開の途中に内部ストリームから直接データを読み書きするとストリーム境界が崩れ、破損データ（`CorruptData`）の原因になるため注意してください。

### finish
[コード例を見る](../../examples/System.IO.Compression/DeflateStream.md#finish)

```rust
pub fn finish(mut self) -> CompressionResult<S> // where S: Write
```

内部バッファに蓄積された入力データを圧縮し、終端ブロック（`BFINAL=1`）の書き出しとバイト境界アライン、および内部ストリームの `flush()` を同期実行してから `S` を返します。

* **引数：** なし（`self` を消費）
* **戻り値：** 成功時は内部ストリーム `Ok(S)`、失敗時は `Err(CompressionError)`
* **エラー・境界挙動：**
  * 展開モードの `DeflateStream` に対して呼び出した場合：`CompressionErrorKind::InvalidParameter`（メッセージ：`"展開モードの DeflateStream に対して finish を呼び出すことはできません"`）
  * すでに終端処理済みの状態であっても、未送出バイトの排出と下位 `writer.flush()` のみ実行して成功します。
  * 下位書き込みが `Ok(0)` や I/O エラーを返した場合、またはエンコーダが進行不能になった場合は対応する `CompressionError` へ変換して返します。

### finish_async
[コード例を見る](../../examples/System.IO.Compression/DeflateStream.md#finish_async)

```rust
pub async fn finish_async(mut self) -> CompressionResult<S> // where S: AsyncWrite
```

[`finish`](#finish) の非同期版です。終端ブロック（`BFINAL=1`）を非同期に書き出し、内部ストリームの `flush_async().await` を完了させてから `S` を返します。

* **引数：** なし（`self` を消費）
* **戻り値：** 成功時は内部ストリーム `Ok(S)`、失敗時は `Err(CompressionError)`
* **エラー・境界挙動：**
  * 展開モードの `DeflateStream` に対して呼び出した場合：`CompressionErrorKind::InvalidParameter`（メッセージ：`"展開モードの DeflateStream に対して finish_async を呼び出すことはできません"`）
  * 下位 `write_async` が `IoErrorKind::Interrupted` を返した場合は内部で自動再試行します。

### read
[コード例を見る](../../examples/System.IO.Compression/DeflateStream.md#read)

```rust
fn read(&mut self, buf: &mut [u8]) -> IoResult<usize> // impl<S: Read> Read for DeflateStream<S>
```

下位ストリームから必要に応じて 8 KiB（上限 1 MiB まで倍増）の入力バッファへ圧縮データを読み込み、展開済みバイト列を `buf` へ格納します。

* **引数：**
  * `buf: &mut [u8]` — 展開済みデータを書き込む可変バッファ
* **戻り値：** 書き込んだバイト数 `Ok(n)`。終端ブロック（`BFINAL=1`）完了後または `buf.is_empty()` 時は `Ok(0)`
* **エラー・境界挙動：**
  * 圧縮モードで呼び出した場合：`IoErrorKind::InvalidInput`
  * 下位 `read` が `IoErrorKind::Interrupted` を返した場合は自動再試行します。
  * 破損データや予約ブロック検出時は `CompressionErrorKind::CorruptData` が `IoErrorKind::InvalidData` へ変換され、途中 EOF は `IoErrorKind::UnexpectedEof` として返ります。
  * 入力バッファが 1 MiB 上限を超過した場合は `IoErrorKind::InvalidData` を返します。

### write
[コード例を見る](../../examples/System.IO.Compression/DeflateStream.md#write)

```rust
fn write(&mut self, buf: &[u8]) -> IoResult<usize> // impl<S: Write> Write for DeflateStream<S>
```

`buf` のバイト列を圧縮エンコーダへ供給し、生成された圧縮データを下位ストリームへ同期的に書き出します。32 KiB ブロック単位で圧縮されるため、1 回の `write` で即座に出力が発生するとは限りません。

* **引数：**
  * `buf: &[u8]` — 圧縮対象の入力バイトスライス
* **戻り値：** 消費した入力バイト数 `Ok(n)`（`buf.is_empty()` 時は即座に `Ok(0)`）
* **エラー・境界挙動：**
  * 展開モードで呼び出した場合、または終端処理済みストリームへ書き込んだ場合：`IoErrorKind::InvalidInput`
  * 下位 `write` が `Ok(0)` を返した場合：`IoErrorKind::WriteZero`
  * 下位 `write` が `IoErrorKind::Interrupted` を返した場合は自動再試行します。

### flush
[コード例を見る](../../examples/System.IO.Compression/DeflateStream.md#flush)

```rust
fn flush(&mut self) -> IoResult<()> // impl<S: Write> Write for DeflateStream<S>
```

`FlushMode::Sync` で未出力の圧縮データを排出します。未送信の入力があれば非終端ブロックとして出力したうえで空の Stored ブロック（`00 00 FF FF` 境界）を追記し、下位ストリームの `flush()` を呼び出します。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：**
  * 展開モードで呼び出した場合：`IoErrorKind::InvalidInput`
  * 終端処理済みの場合は未送出出力を排出して下位 `writer.flush()` のみ行います。
  * 下位 `write` が `Ok(0)` を返した場合は `IoErrorKind::WriteZero` を返します。

### read_async
[コード例を見る](../../examples/System.IO.Compression/DeflateStream.md#read_async)

```rust
async fn read_async(&mut self, buf: &mut [u8]) -> IoResult<usize> // impl<S: AsyncRead> AsyncRead for DeflateStream<S>
```

[`read`](#read) の非同期版です。下位ストリームの `read_async` を用いて圧縮データを取得し、展開済みデータを `buf` へ格納します。

* **引数：**
  * `buf: &mut [u8]` — 展開済みデータを書き込む可変バッファ
* **戻り値：** 書き込んだバイト数 `Ok(n)`。終端到達後または `buf.is_empty()` 時は `Ok(0)`
* **エラー・境界挙動：** 圧縮モードで呼び出した場合は `IoErrorKind::InvalidInput`。破損データや予約ブロック検出時および入力バッファ 1 MiB 上限超過時は `IoErrorKind::InvalidData`、途中 EOF は `IoErrorKind::UnexpectedEof` を返します。下位 `read_async` の `IoErrorKind::Interrupted` は自動再試行します。

### write_async
[コード例を見る](../../examples/System.IO.Compression/DeflateStream.md#write_async)

```rust
async fn write_async(&mut self, buf: &[u8]) -> IoResult<usize> // impl<S: AsyncWrite> AsyncWrite for DeflateStream<S>
```

[`write`](#write) の非同期版です。`buf` を圧縮エンコーダへ供給し、生成されたバイト列を下位ストリームの `write_async` で順次書き出します。

* **引数：**
  * `buf: &[u8]` — 圧縮対象の入力バイトスライス
* **戻り値：** 消費した入力バイト数 `Ok(n)`（`buf.is_empty()` 時は即座に `Ok(0)`）
* **エラー・境界挙動：** 展開モードまたは終端済み時は `IoErrorKind::InvalidInput`。下位 `write_async` が `Ok(0)` を返した場合は `IoErrorKind::WriteZero`。

### flush_async
[コード例を見る](../../examples/System.IO.Compression/DeflateStream.md#flush_async)

```rust
async fn flush_async(&mut self) -> IoResult<()> // impl<S: AsyncWrite> AsyncWrite for DeflateStream<S>
```

[`flush`](#flush) の非同期版です。`FlushMode::Sync` 境界を非同期で出力し、下位ストリームの `flush_async().await` を呼び出します。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：** 展開モードで呼び出した場合は `IoErrorKind::InvalidInput`。下位 `write_async` が `Ok(0)` を返した場合は `IoErrorKind::WriteZero`。

### deflate_compress
[コード例を見る](../../examples/System.IO.Compression/DeflateStream.md#deflate_compress)

```rust
pub fn deflate_compress(data: &[u8], level: CompressionLevel) -> CompressionResult<Vec<u8>>
```

バイトスライス全体を生 Deflate（RFC 1951）形式で一括圧縮し、圧縮済みバイト列 `Vec<u8>` を返します。内部では [`DeflateEncoder`](./types/DeflateCodecs.md) を `FlushMode::Finish` で 1 回呼び出します。

* **引数：**
  * `data: &[u8]` — 圧縮対象の入力バイト列
  * `level: CompressionLevel` — 圧縮レベル（`0..=9` へ変換）
* **戻り値：** 圧縮済み生 Deflate バイト列 `Ok(Vec<u8>)`
* **エラー・境界挙動：** 空入力 `&[]` も有効な終端ブロック（レベル 0 は Stored 空ブロック、レベル 1..=9 は Fixed Huffman 空ブロック）として圧縮されます。

### deflate_decompress
[コード例を見る](../../examples/System.IO.Compression/DeflateStream.md#deflate_decompress)

```rust
pub fn deflate_decompress(data: &[u8]) -> CompressionResult<Vec<u8>>
```

生 Deflate（RFC 1951）バイト列を一括で展開し、元のバイト列 `Vec<u8>` を返します。内部では [`DeflateDecoder`](./types/DeflateCodecs.md) を終端ブロック（`BFINAL=1`）到達までループ駆動します。

* **引数：**
  * `data: &[u8]` — 展開対象の生 Deflate バイト列
* **戻り値：** 展開済みバイト列 `Ok(Vec<u8>)`
* **エラー・境界挙動：**
  * 空入力 `&[]` や終端ブロック到達前にデータが尽きた場合：`CompressionErrorKind::UnexpectedEof`
  * 予約ブロック種別 `BTYPE=11`・Stored `LEN`/`NLEN` 不一致・不正なハフマン木・予約シンボル `286`/`287`・予約距離コード `30`/`31`・ウィンドウ履歴外参照などの場合：`CompressionErrorKind::CorruptData`
