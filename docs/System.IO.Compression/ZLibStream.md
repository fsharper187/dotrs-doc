[仕様トップ](../index.md) > [System.IO.Compression](./index.md) > ZLibStream ｜ [このクラスのコード例一覧へ](../../examples/System.IO.Compression/ZLibStream.md)

# ZLibStream

RFC 1950 準拠の ZLib コンテナ（2 バイトヘッダ ＋ Deflate 圧縮データ ＋ ビッグエンディアン 4 バイト Adler-32 トレーラー）の同期・非同期圧縮・展開ストリーム `ZLibStream<S>` および一括圧縮・展開ヘルパー関数（`zlib_compress`, `zlib_decompress`）です。

* **名前空間：** `dotrs::System::IO::Compression`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.IO.Compression.ZLibStream`（`zlib_compress` / `zlib_decompress`・`with_dictionary`・`adler32` は `dotrs` 独自拡張）
* **必要な Cargo Feature：** `compression`（`dotrs` 経由で `deflate` 等全 6 サブ Feature・`fs`・`encoding` が自動有効）
* **導出トレイト：** `Debug`

```rust
#[derive(Debug)]
pub struct ZLibStream<S> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外廃止と `Result` 返却：** ヘッダ不正（`FCHECK mod 31` 失敗・`CM != 8`・`CINFO > 7`）・辞書不一致（`FDICT`）・Adler-32 不一致・途中 EOF などは例外をスローせず、一括関数および `finish` / `finish_async` では `CompressionResult<T>`、ストリーム I/O トレイト実装では [`IoResult<T>`](../System.IO/types/IoError.md) として返します。
> * **`Drop` 時の自動終端なし：** 圧縮モードでは必ず [`finish`](#finish) または [`finish_async`](#finish_async) を呼び出して終端ブロックおよび 4 バイト Adler-32 トレーラーを確定させてください。
> * **事前定義辞書（`FDICT`）展開対応：** .NET の `ZLibStream` にはない [`with_dictionary`](#with_dictionary) を提供し、RFC 1950 の辞書付き ZLib ストリームを `DICTID`（辞書の Adler-32）検証付きで安全に展開できます。なお、圧縮モード側は標準の辞書なしヘッダ（`CMF=0x78`, `FDICT=0`）を出力します。
> * **累計 Adler-32 の即時参照：** [`adler32`](#adler32) メソッドで処理済みデータの累計 Adler-32 値をいつでも取得でき、圧縮側・展開側の照合に利用できます。
> * **所有権によるラップ：** `leaveOpen` 引数の代わりに [`into_inner`](#into_inner) / [`finish`](#finish) / [`finish_async`](#finish_async) が `self` を消費して内部ストリーム `S` を返却します。

## 実装トレイト一覧

| トレイト | 型制約 | 提供メソッド / 備考 |
| :--- | :--- | :--- |
| `Debug` | `S: Debug` | 構造体のデバッグ表現を出力（導出実装） |
| [`Read`](../System.IO/types/Read.md) | `S: Read` | `read`（およびデフォルト実装 `read_exact`, `read_to_end`, `read_to_string`, `take`） |
| [`Write`](../System.IO/types/Write.md) | `S: Write` | `write`, `flush`（およびデフォルト実装 `write_all`） |
| [`AsyncRead`](../System.IO/types/AsyncRead.md) | `S: AsyncRead` | `read_async`（およびデフォルト実装 `read_exact_async`, `read_to_end_async`, `read_to_string_async`） |
| [`AsyncWrite`](../System.IO/types/AsyncWrite.md) | `S: AsyncWrite` | `write_async`, `flush_async`（およびデフォルト実装 `write_all_async`） |

## メソッド・関数一覧

### 固有メソッド (`ZLibStream<S>`)

| メソッド | 型制約 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `new` | `S` | `new ZLibStream(Stream, CompressionMode)` | `Self` | 展開または標準レベル（`Optimal`）圧縮モードで生成します | [例](../../examples/System.IO.Compression/ZLibStream.md#new) |
| `with_level` | `S` | `new ZLibStream(Stream, CompressionLevel)` | `Self` | 指定した圧縮レベルで圧縮モードのストリームを生成します | [例](../../examples/System.IO.Compression/ZLibStream.md#with_level) |
| `with_dictionary` | `S` | 独自拡張（RFC 1950 `FDICT` 展開） | `Self` | 事前定義辞書を指定した展開モードのストリームを生成します | [例](../../examples/System.IO.Compression/ZLibStream.md#with_dictionary) |
| `adler32` | `S` | 独自拡張 | `u32` | 現時点までに処理したデータの累計 Adler-32 値を返します | [例](../../examples/System.IO.Compression/ZLibStream.md#adler32) |
| `into_inner` | `S` | `BaseStream`（所有権回収） | `S` | ストリームを消費して内部ストリーム `S` を取り出します | [例](../../examples/System.IO.Compression/ZLibStream.md#into_inner) |
| `get_ref` | `S` | `BaseStream` (get・不変) | `&S` | 内部ストリームへの不変参照を返します（`const fn`） | [例](../../examples/System.IO.Compression/ZLibStream.md#get_ref) |
| `get_mut` | `S` | `BaseStream` (get・可変) | `&mut S` | 内部ストリームへの可変参照を返します | [例](../../examples/System.IO.Compression/ZLibStream.md#get_mut) |
| `finish` | `S: Write` | `Dispose()`（同期終端確定） | `CompressionResult<S>` | 終端ブロックと Adler-32 トレーラーを書き出し、内部ストリームを返します | [例](../../examples/System.IO.Compression/ZLibStream.md#finish) |
| `finish_async` | `S: AsyncWrite` | `DisposeAsync()`（非同期終端確定） | `CompressionResult<S>` | 終端ブロックと Adler-32 トレーラーを非同期書き出しし、内部ストリームを返します | [例](../../examples/System.IO.Compression/ZLibStream.md#finish_async) |

### トレイト実装メソッド

| メソッド | 実装トレイト | 型制約 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `read` | [`Read`](../System.IO/types/Read.md) | `S: Read` | [`IoResult<usize>`](../System.IO/types/IoError.md) | ZLib ヘッダ検証と Adler-32 照合を行いながら同期展開します | [例](../../examples/System.IO.Compression/ZLibStream.md#read) |
| `write` | [`Write`](../System.IO/types/Write.md) | `S: Write` | [`IoResult<usize>`](../System.IO/types/IoError.md) | ZLib 形式で同期圧縮して内部ストリームへ書き込みます | [例](../../examples/System.IO.Compression/ZLibStream.md#write) |
| `flush` | [`Write`](../System.IO/types/Write.md) | `S: Write` | [`IoResult<()>`](../System.IO/types/IoError.md) | `FlushMode::Sync` 境界を出力し、内部ストリームをフラッシュします | [例](../../examples/System.IO.Compression/ZLibStream.md#flush) |
| `read_async` | [`AsyncRead`](../System.IO/types/AsyncRead.md) | `S: AsyncRead` | [`IoResult<usize>`](../System.IO/types/IoError.md) | ZLib ヘッダ検証と Adler-32 照合を行いながら非同期展開します | [例](../../examples/System.IO.Compression/ZLibStream.md#read_async) |
| `write_async` | [`AsyncWrite`](../System.IO/types/AsyncWrite.md) | `S: AsyncWrite` | [`IoResult<usize>`](../System.IO/types/IoError.md) | ZLib 形式で非同期圧縮して内部ストリームへ書き込みます | [例](../../examples/System.IO.Compression/ZLibStream.md#write_async) |
| `flush_async` | [`AsyncWrite`](../System.IO/types/AsyncWrite.md) | `S: AsyncWrite` | [`IoResult<()>`](../System.IO/types/IoError.md) | `FlushMode::Sync` 境界を非同期出力し、内部ストリームをフラッシュします | [例](../../examples/System.IO.Compression/ZLibStream.md#flush_async) |

### 自由関数

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `zlib_compress` | 独自拡張（一括圧縮） | `CompressionResult<Vec<u8>>` | バイト列全体を ZLib（RFC 1950）形式で一括圧縮します | [例](../../examples/System.IO.Compression/ZLibStream.md#zlib_compress) |
| `zlib_decompress` | 独自拡張（一括展開） | `CompressionResult<Vec<u8>>` | ZLib バイト列を一括展開し、Adler-32 を検証します | [例](../../examples/System.IO.Compression/ZLibStream.md#zlib_decompress) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#new)

```rust
pub fn new(inner: S, mode: CompressionMode) -> Self
```

指定した動作モードで `ZLibStream<S>` を生成します。`CompressionMode::Compress` 時は標準圧縮レベル `CompressionLevel::Optimal`（Deflate レベル 6、`FLEVEL=2`）が使用されます。

* **引数：**
  * `inner: S` — ラップする下位ストリーム
  * `mode: CompressionMode` — `Decompress`（展開）または `Compress`（圧縮）
* **戻り値：** 初期化された `ZLibStream<S>`

### with_level
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#with_level)

```rust
pub fn with_level(inner: S, level: CompressionLevel) -> Self
```

圧縮レベルを指定して圧縮モードの `ZLibStream<S>` を生成します。`FLEVEL` ヘッダフィールドにはレベル `0..=2` → `0`、`3..=5` → `1`、`6` → `2`、`7..=9` → `3` が設定され、`FCHECK` は `(CMF * 256 + FLG) % 31 == 0` を満たす値に計算されます。

* **引数：**
  * `inner: S` — 圧縮データの書き込み先ストリーム
  * `level: CompressionLevel` — 圧縮レベル指定（`0..=9` へ変換）
* **戻り値：** 圧縮モードの `ZLibStream<S>`

### with_dictionary
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#with_dictionary)

```rust
pub fn with_dictionary(inner: S, dict: &[u8]) -> Self
```

RFC 1950 の事前定義辞書（`FDICT`）を指定して、展開モードの `ZLibStream<S>` を生成します。ストリームの `FLG` に `FDICT`（`0x20`）が立っている場合、直後の 4 バイトビッグエンディアン `DICTID` を [`Adler32::hash_to_u32(dict)`](./types/Adler32.md#hash_to_u32) と照合し、一致したときのみウィンドウの仮想履歴へロードします。

* **引数：**
  * `inner: S` — 辞書付き ZLib データの読み込み元ストリーム
  * `dict: &[u8]` — 事前定義辞書のバイト列（内部へ複製保持される）
* **戻り値：** 事前定義辞書付きの展開モード `ZLibStream<S>`
* **エラー・境界挙動：** `DICTID` 不一致時は展開処理中に `CompressionErrorKind::DictionaryMismatch`（`Read` / `AsyncRead` 経由では `IoErrorKind::InvalidData`）を返します。入力ストリームに `FDICT` が立っていない場合は辞書を使用せずに通常展開します。

### adler32
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#adler32)

```rust
pub fn adler32(&self) -> u32
```

現時点までに処理された非圧縮データの累計 [`Adler32`](./types/Adler32.md) チェックサム値を返します。

* **引数：** なし
* **戻り値：** 累計 Adler-32 値（`u32`、未処理時は初期値 `1`）
* **境界挙動：** 圧縮モードでは入力から消費したバイト列、展開モードでは復号して出力されたバイト列を対象に計算されます（事前定義辞書自体は RFC 1950 規定どおりチェックサムに含まれません）。

### into_inner
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#into_inner)

```rust
pub fn into_inner(self) -> S
```

`ZLibStream<S>` を消費し、内部ストリーム `S` の所有権を取り出します。

* **引数：** なし（`self` を消費）
* **戻り値：** 内部ストリーム `S`
* **境界挙動：** 圧縮モードで終端処理を行わずに呼び出すとトレーラー未出力のまま内部ストリームを返します。完全な ZLib ストリームを得る場合は [`finish`](#finish) / [`finish_async`](#finish_async) を使用してください。

### get_ref
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#get_ref)

```rust
pub const fn get_ref(&self) -> &S
```

内部ストリーム `S` への不変参照を返します。`const` コンテキストでも呼び出せます。

* **引数：** なし
* **戻り値：** 内部ストリームへの `&S`

### get_mut
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#get_mut)

```rust
pub fn get_mut(&mut self) -> &mut S
```

内部ストリーム `S` への可変参照を返します。

* **引数：** なし
* **戻り値：** 内部ストリームへの `&mut S`

### finish
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#finish)

```rust
pub fn finish(mut self) -> CompressionResult<S> // where S: Write
```

未出力データの圧縮、終端ブロック（`BFINAL=1`）と 4 バイトビッグエンディアン Adler-32 トレーラーの書き出し、および内部ストリームの `flush()` を同期実行して `S` を返します。

* **引数：** なし（`self` を消費）
* **戻り値：** 成功時は内部ストリーム `Ok(S)`、失敗時は `Err(CompressionError)`
* **エラー・境界挙動：** 展開モードで呼び出した場合は `CompressionErrorKind::InvalidParameter`（メッセージ：`"展開モードの ZLibStream に対して finish を呼び出すことはできません"`）を返します。

### finish_async
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#finish_async)

```rust
pub async fn finish_async(mut self) -> CompressionResult<S> // where S: AsyncWrite
```

[`finish`](#finish) の非同期版です。終端ブロックと Adler-32 トレーラーを非同期書き出しし、`flush_async().await` を完了させて `S` を返します。

* **引数：** なし（`self` を消費）
* **戻り値：** 成功時は内部ストリーム `Ok(S)`、失敗時は `Err(CompressionError)`
* **エラー・境界挙動：** 展開モードで呼び出した場合は `CompressionErrorKind::InvalidParameter`（メッセージ：`"展開モードの ZLibStream に対して finish_async を呼び出すことはできません"`）を返します。

### read
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#read)

```rust
fn read(&mut self, buf: &mut [u8]) -> IoResult<usize> // impl<S: Read> Read for ZLibStream<S>
```

内部ストリームから ZLib データを読み込み、ヘッダ検証・Deflate 展開・Adler-32 トレーラー検証を行いながら `buf` へ格納します。

* **引数：**
  * `buf: &mut [u8]` — 展開済みデータを格納する可変バッファ
* **戻り値：** 書き込んだバイト数 `Ok(n)`。トレーラー検証完了後または `buf.is_empty()` 時は `Ok(0)`
* **エラー・境界挙動：**
  * 圧縮モードで呼び出した場合：`IoErrorKind::InvalidInput`
  * ヘッダ破損（`CM != 8`, `CINFO > 7`, `FCHECK` 不一致）・`FDICT` 辞書未設定/不一致・Adler-32 チェックサム不一致：`IoErrorKind::InvalidData`（元の `CompressionErrorKind` はそれぞれ `CorruptData` / `DictionaryMismatch` / `ChecksumMismatch`）
  * ヘッダ・`DICTID`・Deflate 本体・トレーラーの途中 EOF：`IoErrorKind::UnexpectedEof`

### write
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#write)

```rust
fn write(&mut self, buf: &[u8]) -> IoResult<usize> // impl<S: Write> Write for ZLibStream<S>
```

初回呼び出し時に 2 バイト ZLib ヘッダ（`CMF=0x78`）を出力し、`buf` を圧縮して内部ストリームへ書き込みつつ内部 Adler-32 を更新します。

* **引数：**
  * `buf: &[u8]` — 圧縮対象の入力バイトスライス
* **戻り値：** 消費した入力バイト数 `Ok(n)`（`buf.is_empty()` 時は `Ok(0)`）
* **エラー・境界挙動：** 展開モードまたは終端処理済み時は `IoErrorKind::InvalidInput`。下位 `write` が `Ok(0)` を返した場合は `IoErrorKind::WriteZero`。

### flush
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#flush)

```rust
fn flush(&mut self) -> IoResult<()> // impl<S: Write> Write for ZLibStream<S>
```

`FlushMode::Sync` で未出力データおよび `00 00 FF FF` 同期境界を書き出し、内部ストリームをフラッシュします。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：** 展開モードで呼び出した場合は `IoErrorKind::InvalidInput`。

### read_async
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#read_async)

```rust
async fn read_async(&mut self, buf: &mut [u8]) -> IoResult<usize> // impl<S: AsyncRead> AsyncRead for ZLibStream<S>
```

[`read`](#read) の非同期版です。ヘッダ検証・辞書検証・Deflate 展開・Adler-32 検証を非同期で行います。

* **引数：**
  * `buf: &mut [u8]` — 展開済みデータを格納する可変バッファ
* **戻り値：** 書き込んだバイト数 `Ok(n)`。検証完了後または `buf.is_empty()` 時は `Ok(0)`
* **エラー・境界挙動：**
  * 圧縮モードで呼び出した場合：`IoErrorKind::InvalidInput`
  * ヘッダ破損（`CM != 8`, `CINFO > 7`, `FCHECK` 不一致）・`FDICT` 辞書未設定/不一致・Adler-32 不一致：`IoErrorKind::InvalidData`
  * ヘッダ・`DICTID`・Deflate 本体・トレーラーの途中 EOF：`IoErrorKind::UnexpectedEof`

### write_async
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#write_async)

```rust
async fn write_async(&mut self, buf: &[u8]) -> IoResult<usize> // impl<S: AsyncWrite> AsyncWrite for ZLibStream<S>
```

[`write`](#write) の非同期版です。入力データを ZLib 形式で圧縮して非同期に書き出します。

* **引数：**
  * `buf: &[u8]` — 圧縮対象の入力バイトスライス
* **戻り値：** 消費した入力バイト数 `Ok(n)`（`buf.is_empty()` 時は `Ok(0)`）
* **エラー・境界挙動：** 展開モードまたは終端処理済み時は `IoErrorKind::InvalidInput`。下位 `write_async` が `Ok(0)` を返した場合は `IoErrorKind::WriteZero` を返します。

### flush_async
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#flush_async)

```rust
async fn flush_async(&mut self) -> IoResult<()> // impl<S: AsyncWrite> AsyncWrite for ZLibStream<S>
```

[`flush`](#flush) の非同期版です。`FlushMode::Sync` 境界を非同期に出力し、内部ストリームの `flush_async().await` を呼び出します。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
* **エラー・境界挙動：** 展開モードで呼び出した場合は `IoErrorKind::InvalidInput`。

### zlib_compress
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#zlib_compress)

```rust
pub fn zlib_compress(data: &[u8], level: CompressionLevel) -> CompressionResult<Vec<u8>>
```

バイトスライス全体を ZLib（RFC 1950）形式で一括圧縮し、ヘッダ・圧縮本体・Adler-32 トレーラーを含む `Vec<u8>` を返します。

* **引数：**
  * `data: &[u8]` — 圧縮対象の入力バイト列
  * `level: CompressionLevel` — 圧縮レベル（`0..=9` へ変換）
* **戻り値：** ZLib 形式バイト列 `Ok(Vec<u8>)`

### zlib_decompress
[コード例を見る](../../examples/System.IO.Compression/ZLibStream.md#zlib_decompress)

```rust
pub fn zlib_decompress(data: &[u8]) -> CompressionResult<Vec<u8>>
```

ZLib（RFC 1950）バイト列を一括展開し、末尾の Adler-32 チェックサムを検証したうえで展開結果を返します。辞書付きストリーム（`FDICT=1`）を展開する場合は [`ZLibDecoder::with_dictionary`](./types/DeflateCodecs.md#zlibdecoder_with_dictionary) または [`ZLibStream::with_dictionary`](#with_dictionary) を使用してください。

* **引数：**
  * `data: &[u8]` — 展開対象の ZLib バイト列
* **戻り値：** 展開済みバイト列 `Ok(Vec<u8>)`
* **エラー・境界挙動：**
  * ヘッダ不正（`CM != 8`, `CINFO > 7`, `FCHECK mod 31 != 0`）または Deflate 破損：`CompressionErrorKind::CorruptData`
  * 辞書要求（`FDICT=1`）：`CompressionErrorKind::DictionaryMismatch`
  * Adler-32 チェックサム不一致：`CompressionErrorKind::ChecksumMismatch`
  * 入力空・ヘッダ/本体/トレーラーの途中 EOF：`CompressionErrorKind::UnexpectedEof`
