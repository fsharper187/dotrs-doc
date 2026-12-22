[仕様トップ](../index.md) > [System.IO.Compression](./index.md) > GZipStream ｜ [このクラスのコード例一覧へ](../../examples/System.IO.Compression/GZipStream.md)

# GZipStream

RFC 1952 準拠の GZip コンテナ（連結マルチメンバー対応）に対する同期・非同期の圧縮／展開ストリーム [`GZipStream<S>`](#型定義トレイト実装)、およびメモリ上で完結する一括ヘルパー関数 [`gzip_compress`](#gzip_compress)・[`gzip_decompress`](#gzip_decompress) です。内部で `Crc32` と `ISIZE`（非圧縮長 mod 2³²）の計算・検証、およびオプションの `FHCRC` ヘッダチェックサム検証を行います。

* **名前空間：** `dotrs::System::IO::Compression::{GZipStream, gzip_compress, gzip_decompress}`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.IO.Compression.GZipStream`（一括関数は独自拡張）
* **必要な Cargo Feature：** `compression`（`dotrs` クレートの `default` / `offline` に含まれます。`default-features = false` 指定時は `features = ["compression"]` が必要）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **明示的な `finish()` / `finish_async()` 呼び出しが必須：** .NET の `GZipStream` は `Dispose()` / `Close()` 時にフッタを自動書き出ししますが、`dotrs` の `GZipStream<S>` は `Drop` での自動終端書き出しを行いません。圧縮モードでは必ず [`finish`](#finish) または [`finish_async`](#finish_async) を呼び出して終端ブロックと 8 バイトのトレーラー（`CRC-32` + `ISIZE`）を書き出してください。呼び出さずに破棄すると、展開時に `UnexpectedEof` となります。
> * **所有権モデルによる `leaveOpen` の代替：** .NET の `leaveOpen: bool` 引数の代わりに、内部ストリーム `S` の所有権を `GZipStream<S>` へムーブし、[`finish`](#finish) / [`finish_async`](#finish_async) / [`into_inner`](#into_inner) で返却します。
> * **同期・非同期統合とヘッダ制御：** 単一の `GZipStream<S>` 型が [`Read`](../System.IO/types/Read.md) / [`Write`](../System.IO/types/Write.md) / [`AsyncRead`](../System.IO/types/AsyncRead.md) / [`AsyncWrite`](../System.IO/types/AsyncWrite.md) を実装し、内部では非ジェネリックな共通駆動エンジンを用いて単相化肥大を抑えています。また .NET では直接公開されない RFC 1952 ヘッダ設定・取得（[`with_header`](#with_header) / [`header`](#header)）を提供します。
> * **厳格な検証とバッファ上限：** ヘッダのマジックバイト（`0x1F 0x8B`）、圧縮方式（`CM = 8`）、予約フラグビット（`0xE0`）、`FHCRC`、`FNAME` / `FCOMMENT` 長上限（64 KiB）、トレーラーの `CRC-32` / `ISIZE`、および連結メンバー後の非 GZip ゴミデータを厳格に検証します。展開側の入力バッファは初期 8 KiB から最大 1 MiB まで自動拡張され、1 MiB を超えて進行できない場合は `CorruptData`（[`IoErrorKind::InvalidData`](../System.IO/types/IoError.md#ioerrorkind)）で安全に停止します。
> * **Panic-Free エラー返却：** 例外送出は行わず、ストリーム初期化・終端確定・一括関数は [`CompressionResult<T>`](./types/CompressionError.md#compressionresultt)、I/O トレイト実装は [`IoResult<T>`](../System.IO/types/IoError.md#ioresultt) を返します。

---

## 型定義・トレイト実装

```rust
#[derive(Debug)]
pub struct GZipStream<S> { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Debug`（`S: Debug` の場合に実装されます）
* **トレイト実装：**
  * `impl<S: Read> Read for GZipStream<S>`（[`Read`](../System.IO/types/Read.md)）
  * `impl<S: Write> Write for GZipStream<S>`（[`Write`](../System.IO/types/Write.md)）
  * `impl<S: AsyncRead> AsyncRead for GZipStream<S>`（[`AsyncRead`](../System.IO/types/AsyncRead.md)）
  * `impl<S: AsyncWrite> AsyncWrite for GZipStream<S>`（[`AsyncWrite`](../System.IO/types/AsyncWrite.md)）
* **関連補助型：** [`GZipHeader`](./types/GZipTypes.md#gzipheader) / [`GZipEncoder`](./types/GZipTypes.md#gzipencoder) / [`GZipDecoder`](./types/GZipTypes.md#gzipdecoder) / [`CompressionMode`](./types/CompressionOptions.md#compressionmode) / [`CompressionLevel`](./types/CompressionOptions.md#compressionlevel) / [`FlushMode`](./types/CompressionOptions.md#flushmode) / [`CompressionError`](./types/CompressionError.md#compressionerror) / [`CompressionResult<T>`](./types/CompressionError.md#compressionresultt)

---

## メソッド一覧

`GZipStream<S>` が提供する公開メソッド（全 9 件）です。

| メソッド | 対象境界 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `new` | `impl<S>` | `new GZipStream(Stream, CompressionMode)` | `Self` | 展開または標準レベル圧縮のストリームを生成 | [例](../../examples/System.IO.Compression/GZipStream.md#new) |
| `with_level` | `impl<S>` | `new GZipStream(Stream, CompressionLevel)` | `Self` | 圧縮レベルを指定して圧縮ストリームを生成 | [例](../../examples/System.IO.Compression/GZipStream.md#with_level) |
| `with_header` | `impl<S>` | なし（dotrs 独自拡張） | `Self` | 圧縮レベルと `GZipHeader` を指定して圧縮ストリームを生成 | [例](../../examples/System.IO.Compression/GZipStream.md#with_header) |
| `header` | `impl<S>` | なし（dotrs 独自拡張） | `Option<&GZipHeader>` | 解析済みまたは設定済みの `GZipHeader` 参照を取得 | [例](../../examples/System.IO.Compression/GZipStream.md#header) |
| `into_inner` | `impl<S>` | `BaseStream` 相当 | `S` | ストリームを消費して内部ストリーム `S` を取り出し | [例](../../examples/System.IO.Compression/GZipStream.md#into_inner) |
| `get_ref` | `impl<S>` | `BaseStream` | `&S` | 内部ストリームへの不変参照を取得（`const fn`） | [例](../../examples/System.IO.Compression/GZipStream.md#get_ref) |
| `get_mut` | `impl<S>` | `BaseStream` | `&mut S` | 内部ストリームへの可変参照を取得 | [例](../../examples/System.IO.Compression/GZipStream.md#get_mut) |
| `finish` | `impl<S: Write>` | `Dispose()` / `Close()` 相当 | `CompressionResult<S>` | 終端ブロックとトレーラーを同期出力・フラッシュして `S` を返却 | [例](../../examples/System.IO.Compression/GZipStream.md#finish) |
| `finish_async` | `impl<S: AsyncWrite>` | `DisposeAsync()` 相当 | `CompressionResult<S>` | 終端ブロックとトレーラーを非同期出力・フラッシュして `S` を返却 | [例](../../examples/System.IO.Compression/GZipStream.md#finish_async) |

---

## 自由関数一覧

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `gzip_compress` | なし（dotrs 独自拡張） | `CompressionResult<Vec<u8>>` | バイト列全体を RFC 1952 GZip 形式で一括圧縮 | [例](../../examples/System.IO.Compression/GZipStream.md#gzip_compress) |
| `gzip_decompress` | なし（dotrs 独自拡張） | `CompressionResult<Vec<u8>>` | GZip バイト列（連結マルチメンバー対応）を一括展開・検証 | [例](../../examples/System.IO.Compression/GZipStream.md#gzip_decompress) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.IO.Compression/GZipStream.md#new)

```rust
pub fn new(inner: S, mode: CompressionMode) -> Self
```

指定した動作モード `mode` で `GZipStream<S>` を生成します。

* **引数：**
  * `inner: S` — ラップする下位ストリーム（読み取り時は `Read` / `AsyncRead`、書き込み時は `Write` / `AsyncWrite` 実装型）
  * `mode: CompressionMode` — [`CompressionMode::Decompress`](./types/CompressionOptions.md#compressionmode)（展開）または `CompressionMode::Compress`（圧縮）
* **戻り値：** 初期化された `GZipStream<S>`
* **境界挙動：** `CompressionMode::Compress` 指定時は [`CompressionLevel::Optimal`](./types/CompressionOptions.md#compressionlevel)（Deflate レベル `6`、`XFL = 0`）および既定の [`GZipHeader::new()`](./types/GZipTypes.md#gzipheader_new) を使用します。`CompressionMode::Decompress` 指定時は最初の `read` / `read_async` 呼び出しまで下位ストリームを読み取りません。

### with_level

[コード例を見る](../../examples/System.IO.Compression/GZipStream.md#with_level)

```rust
pub fn with_level(inner: S, level: CompressionLevel) -> Self
```

指定した圧縮レベル `level` で圧縮モードの `GZipStream<S>` を生成します。

* **引数：**
  * `inner: S` — 圧縮データの出力先ストリーム
  * `level: CompressionLevel` — 使用する圧縮レベル（Deflate レベル `0..=9` へクランプされます）
* **戻り値：** 圧縮モードで初期化された `GZipStream<S>`
* **境界挙動：** ヘッダには `GZipEncoder::new(level)` によって生成された既定の `GZipHeader`（`os = 255`、Deflate レベル `9` なら `extra_flags = 2`、レベル `1` なら `extra_flags = 4`、それ以外は `0`）が設定されます。

### with_header

[コード例を見る](../../examples/System.IO.Compression/GZipStream.md#with_header)

```rust
pub fn with_header(inner: S, level: CompressionLevel, header: GZipHeader) -> Self
```

指定した圧縮レベル `level` と明示的な RFC 1952 メタデータ `header` で圧縮モードの `GZipStream<S>` を生成します。

* **引数：**
  * `inner: S` — 圧縮データの出力先ストリーム
  * `level: CompressionLevel` — 使用する圧縮レベル
  * `header: GZipHeader` — 出力する GZip ヘッダ（`FNAME`・`FCOMMENT`・`MTIME`・`FEXTRA`・`FHCRC`・`XFL`・`OS`）
* **戻り値：** 圧縮モードで初期化された `GZipStream<S>`
* **エラー・境界挙動：** この関数自体は失敗しません。`header` の検証（`FEXTRA` が 65535 バイト超過、`FNAME` / `FCOMMENT` が 64 KiB 超過、または文字列内に NUL `0x00` バイト混入）は最初の `write` / `write_async` / `flush` / `flush_async` / `finish` / `finish_async` 呼び出し時に行われ、`CompressionErrorKind::InvalidParameter`（I/O 呼び出し時は `IoErrorKind::InvalidInput`）を返します。また `header.extra_flags` は上書きされず、渡された値がそのまま書き出されます。

### header

[コード例を見る](../../examples/System.IO.Compression/GZipStream.md#header)

```rust
pub fn header(&self) -> Option<&GZipHeader>
```

現在のストリームに関連付けられた [`GZipHeader`](./types/GZipTypes.md#gzipheader) への参照を返します。

* **引数：** なし
* **戻り値：**
  * **展開モード：** 少なくとも 1 つのメンバーのヘッダ解析が完了していれば、直近に解析完了したメンバーの `Some(&GZipHeader)`。まだヘッダ解析が完了していなければ `None`
  * **圧縮モード：** 書き込み開始前であっても常に設定済みの `Some(&GZipHeader)`

### into_inner

[コード例を見る](../../examples/System.IO.Compression/GZipStream.md#into_inner)

```rust
pub fn into_inner(self) -> S
```

`GZipStream<S>` を消費し、ラップしていた内部ストリーム `S` をそのまま返します。

* **引数：** なし
* **戻り値：** 内部ストリーム `S`
* **境界挙動：** 圧縮モードでは終端ブロックとトレーラーの書き出しを行いません。有効な GZip ストリームを完成させるには [`finish`](#finish) または [`finish_async`](#finish_async) を使用してください。

### get_ref

[コード例を見る](../../examples/System.IO.Compression/GZipStream.md#get_ref)

```rust
pub const fn get_ref(&self) -> &S
```

内部ストリーム `S` への不変参照を返します。`const fn` として定義されています。

* **引数：** なし
* **戻り値：** 内部ストリームへの `&S`

### get_mut

[コード例を見る](../../examples/System.IO.Compression/GZipStream.md#get_mut)

```rust
pub fn get_mut(&mut self) -> &mut S
```

内部ストリーム `S` への可変参照を返します。

* **引数：** なし
* **戻り値：** 内部ストリームへの `&mut S`
* **境界挙動：** 内部ストリームへ直接読み書きすると圧縮・展開状態および内部バッファとの整合性が崩れる可能性があるため、位置確認や設定変更等の安全な操作に限定して使用してください。

### finish

[コード例を見る](../../examples/System.IO.Compression/GZipStream.md#finish)

```rust
pub fn finish(mut self) -> CompressionResult<S>
```

圧縮の終端処理（`FlushMode::Finish`）を同期実行し、Deflate 終端ブロックと GZip トレーラー（リトルエンディアンの 4 バイト `CRC-32` ＋ 4 バイト `ISIZE`）を出力して下位ストリームを `flush()` した上で、内部ストリーム `S` を返します。

* **引数：** なし（`self` を消費）
* **戻り値：** 成功時は内部ストリーム `Ok(S)`、失敗時は `Err(CompressionError)`
* **エラー条件：**
  * 展開モードの `GZipStream` に対して呼び出した場合：`CompressionErrorKind::InvalidParameter`（メッセージ：`"展開モードの GZipStream に対して finish を呼び出すことはできません"`）
  * まだヘッダ未出力の状態で不正な `GZipHeader` が設定されていた場合：`CompressionErrorKind::InvalidParameter`
  * 下位ストリームの `write` が `Ok(0)` を返した場合：`IoErrorKind::WriteZero` 由来の `CompressionErrorKind::Io`
  * 下位ストリームの `write` / `flush` がエラーを返した場合：`CompressionError::from_io` で変換されたエラー（`IoErrorKind::Interrupted` は内部で自動リトライされます）
* **境界挙動：** 一度も `write` を呼ばずに `finish()` した場合でも、ヘッダ＋空の Deflate 終端ブロック＋トレーラーが出力され、有効な空 GZip メンバーになります。

### finish_async

[コード例を見る](../../examples/System.IO.Compression/GZipStream.md#finish_async)

```rust
pub async fn finish_async(mut self) -> CompressionResult<S>
```

[`finish`](#finish) の非同期版です。終端ブロックと GZip トレーラーを非同期書き込み（`write_async`）し、下位ストリームを `flush_async()` して内部ストリーム `S` を返します。

* **引数：** なし（`self` を消費）
* **戻り値：** 成功時は内部ストリーム `Ok(S)`、失敗時は `Err(CompressionError)`
* **エラー条件：**
  * 展開モードの `GZipStream` に対して呼び出した場合：`CompressionErrorKind::InvalidParameter`（メッセージ：`"展開モードの GZipStream に対して finish_async を呼び出すことはできません"`）
  * 不正な `GZipHeader` が未出力のまま残っている場合：`CompressionErrorKind::InvalidParameter`
  * 下位ストリームの `write_async` が `Ok(0)` を返した場合：`IoErrorKind::WriteZero` 由来の `CompressionErrorKind::Io`
  * 下位ストリームの非同期書き込み・フラッシュ失敗（`Interrupted` は自動リトライ）：`CompressionError::from_io` で変換されたエラー

---

## 自由関数詳細

### gzip_compress

[コード例を見る](../../examples/System.IO.Compression/GZipStream.md#gzip_compress)

```rust
pub fn gzip_compress(data: &[u8], level: CompressionLevel) -> CompressionResult<Vec<u8>>
```

バイトスライス `data` 全体を RFC 1952 準拠の単一 GZip メンバーとして一括圧縮します。内部で [`GZipEncoder::new(level)`](./types/GZipTypes.md#gzipencoder_new) を構築し、`FlushMode::Finish` で 1 ステップ圧縮を実行します。

* **引数：**
  * `data: &[u8]` — 圧縮対象のバイト列
  * `level: CompressionLevel` — 圧縮レベル（`0..=9` へクランプされます）
* **戻り値：** 圧縮済み GZip バイト列 `Ok(Vec<u8>)`、または `Err(CompressionError)`
* **エラー・境界挙動：**
  * 初期容量 `data.len() / 2 + 24` で出力バッファを確保します。
  * 空データ `b""` を渡した場合も有効な空 GZip メンバーを返し、`gzip_decompress` で `Ok(Vec::new())` に復元できます。
  * エンコーダが完了フラグを立てないか入力全体を消費できなかった場合は `CompressionErrorKind::CorruptData` を返します。

### gzip_decompress

[コード例を見る](../../examples/System.IO.Compression/GZipStream.md#gzip_decompress)

```rust
pub fn gzip_decompress(data: &[u8]) -> CompressionResult<Vec<u8>>
```

RFC 1952 GZip バイト列を一括展開し、すべてのメンバーについて [`Crc32`](../System.IO.Hashing/Crc32.md) および `ISIZE`（非圧縮長 mod 2³²）を検証します。連結された複数メンバー（空メンバーを含む）の連続展開に対応しています。

* **引数：**
  * `data: &[u8]` — 展開対象の GZip バイト列
* **戻り値：** 展開済みバイト列 `Ok(Vec<u8>)`、または `Err(CompressionError)`
* **エラー・境界挙動：**
  * 空スライス `b""` は固定ヘッダ不足のため `CompressionErrorKind::UnexpectedEof` を返します。
  * マジックバイト不一致（`0x1F 0x8B` 以外）、予約フラグビット（`0xE0`）設定、ヘッダ文字列上限（64 KiB）超過、`ISIZE` 不一致、メンバー終端後の非 GZip ゴミバイト付加は `CompressionErrorKind::CorruptData` を返します。
  * 圧縮方式 `CM != 8` は `CompressionErrorKind::UnsupportedMethod` を返します。
  * `FHCRC` 不一致およびトレーラーの `CRC-32` 不一致は `CompressionErrorKind::ChecksumMismatch` を返します。
  * メンバー途中での切断、または最終メンバー後に `0x1F` の 1 バイトだけ残っている場合は `CompressionErrorKind::UnexpectedEof` を返します。

---

## トレイト実装の詳細

同期・非同期入出力トレイトの具体的な挙動とエラー変換仕様です。コード例は [同期 I/O（`sync_io`）](../../examples/System.IO.Compression/GZipStream.md#sync_io) および [非同期 I/O（`async_io`）](../../examples/System.IO.Compression/GZipStream.md#async_io) を参照してください。

| トレイト | メソッド | 挙動・エラー条件 |
| :--- | :--- | :--- |
| `Read` | `read(&mut self, buf: &mut [u8]) -> IoResult<usize>` | 展開モード専用。圧縮モードで呼ぶと `IoErrorKind::InvalidInput`。`buf.is_empty()` 時は即座に `Ok(0)`。EOF 到達後は `Ok(0)`。連結マルチメンバーは自動的に次メンバーへ遷移し、すべてのメンバーの `CRC-32` / `ISIZE` を検証します。下位エラー `Interrupted` は自動リトライし、`CompressionError` は `From<CompressionError> for IoError` で変換されます。 |
| `Write` | `write(&mut self, buf: &[u8]) -> IoResult<usize>` | 圧縮モード専用。展開モードで呼ぶと `IoErrorKind::InvalidInput`。終端完了後の呼び出しは `IoErrorKind::InvalidInput`。`buf.is_empty()` 時は `Ok(0)`（終端前）。エンコード結果を都度下位ストリームへ排出し、下位 `write` が `Ok(0)` を返すと `IoErrorKind::WriteZero`、`Interrupted` は自動リトライします。 |
| `Write` | `flush(&mut self) -> IoResult<()>` | 圧縮モード専用。展開モードで呼ぶと `IoErrorKind::InvalidInput`。未完了時は `FlushMode::Sync` でバイト境界までフラッシュして下位ストリームへ排出し、最後に `inner.flush()` を呼び出します。終端完了後は残余出力排出と `inner.flush()` のみ行います。 |
| `AsyncRead` | `read_async(&mut self, buf: &mut [u8]) -> IoResult<usize>` | `Read::read` の非同期版。動作・エラー条件・連結メンバー検証・バッファ上限（初期 8 KiB / 最大 1 MiB）は同期版と同一です。 |
| `AsyncWrite` | `write_async(&mut self, buf: &[u8]) -> IoResult<usize>` | `Write::write` の非同期版。動作・エラー条件・終端後拒否・`WriteZero` / `Interrupted` 処理は同期版と同一です。 |
| `AsyncWrite` | `flush_async(&mut self) -> IoResult<()>` | `Write::flush` の非同期版。`FlushMode::Sync` による同期フラッシュ出力と `inner.flush_async()` を実行します。 |
| `Debug` | `fmt` | `S: Debug` の場合に内部ストリームおよびエンジン状態を整形出力します。 |
