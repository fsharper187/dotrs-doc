[仕様トップ](../index.md) > [System.IO.Compression](./index.md) > HttpCompression ｜ [このクラスのコード例一覧へ](../../examples/System.IO.Compression/HttpCompression.md)

# HttpCompression (`GZipContentDecoder`, `ZLibContentDecoder`, `DeflateContentDecoder`, `ZstandardContentDecoder`, `HttpClientBuilderCompressionExt`, `register_all_decoders`)

[`HttpClient`](../System.Net.Http/HttpClient.md) の自動レスポンス展開基盤（[`ContentDecoder`](../System.Net.Http/types/ContentDecoder.md) トレイト）へ標準の GZip / ZLib / Deflate / Zstandard デコーダを接続するアダプタ型 4 種、[`HttpClientBuilder`](../System.Net.Http/types/HttpClientBuilder.md) 拡張トレイト [`HttpClientBuilderCompressionExt`](#httpclientbuildercompressionext)、および一括登録自由関数 [`register_all_decoders`](#register_all_decoders) を収録しています。

* **名前空間：** `dotrs::System::IO::Compression`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Net.DecompressionMethods` / `SocketsHttpHandler.AutomaticDecompression` に相当（`dotrs` 独自拡張）
* **必要な Cargo Feature：** **`compression` かつ `net`**
  * `dotrs` クレートの `default` プロファイルでは両方とも有効です。
  * **`offline` プロファイル（`net` 無効）や `dotrs-compression` / `dotrs-net` 単体利用時は公開されません。**

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **クレート境界の疎結合と合流公開：** `dotrs-net` 本体は圧縮ライブラリへ依存せず、`dotrs-compression` 本体は通信ライブラリへ依存しません。`dotrs` ファサードクレートで `compression` と `net` の両 Feature が有効化されたときにのみ、本ページの全 6 公開要素が `dotrs::System::IO::Compression` へ合流再公開されます。
> * **既定 `HttpClientBuilder::new()` では未登録：** `HttpClient::new()` や `HttpClientBuilder::new()` のままでは展開デコーダは 1 つも登録されていません。`"gzip"`, `"deflate"`, `"zstd"` の自動展開および `Accept-Encoding: gzip, deflate, zstd` の自動付与を有効にするには、[`register_compression_decoders`](#httpclientbuildercompressionext_register_compression_decoders) または [`register_all_decoders`](#register_all_decoders) を明示的に呼び出してください。
> * **`DeflateContentDecoder` と `ZLibContentDecoder` の違い：**
>   * [`ZLibContentDecoder`](#zlibcontentdecoder) は RFC 1950 ZLib コンテナ（2 バイト ZLib ヘッダ ＋ Deflate データ ＋ 4 バイト Adler-32 トレーラー）専用です。Raw Deflate データは拒否します。
>   * [`DeflateContentDecoder`](#deflatecontentdecoder) は RFC 9110 の `Content-Encoding: deflate` 互換デコーダであり、ZLib ラッパー形式と Raw Deflate 形式の双方を自動判別します。先頭 2 バイトが偶然 ZLib ヘッダ条件（`(cmf & 0x0F) == 8 && (cmf >> 4) <= 7 && ((cmf << 8) | flg) % 31 == 0`）に一致する有効な Raw Deflate 非圧縮ブロック等に対しても、ZLib 試行で展開出力が出る前かつリプレイ蓄積量が `512` バイト以下の間に `ChecksumMismatch` 以外のエラーが出た場合は Raw Deflate へ自動フォールバック再生します。`ChecksumMismatch` が起きた場合は ZLib 破損として即座にエラーを返します。
>   * なお `register_all_decoders` / `register_compression_decoders` が `"deflate"` へ登録するのは自動判別を行う `DeflateContentDecoder` です。`ZLibContentDecoder` を単独トークンとして使いたい場合は [`HttpClientBuilder::register_content_decoder`](../System.Net.Http/types/HttpClientBuilder.md#register_content_decoder) で明示登録してください。
> * **HTTP 0 バイト空ボディ安全弁と基礎デコーダとの違い：** HTTP 層では `Content-Encoding: gzip` 等が付与された 0 バイトボディ（および多段圧縮の前段空出力）を受信する場合があるため、本ページの全 4 デコーダは未開始状態で `input.is_empty()` かつ `eof == true` が渡されたときに `Ok(0)` を返して正常終了（`finished = true`）します。さらに終端完了後に再び `input.is_empty() && eof == true` で呼ばれても冪等に `Ok(0)` を返します。一方で 1 バイト以上の途中切断（1〜2 バイト切断を含む）や終端完了後の余剰データはエラー（`IoErrorKind::UnexpectedEof` / `IoErrorKind::InvalidData`）で厳格に遮断します。なお基礎API（[`gzip_decompress`](./GZipStream.md#gzip_decompress), [`zlib_decompress`](./ZLibStream.md#zlib_decompress), [`deflate_decompress`](./DeflateStream.md#deflate_decompress), [`zstd_decompress`](./ZstandardStream.md#zstd_decompress)）は 0 バイト入力に対しても従来通り `CompressionErrorKind::UnexpectedEof` を返します。
> * **展開爆弾防御とエラー変換：** 内部の `CompressionError` は `IoError::from` で [`IoError`](../System.IO/types/IoError.md) へ変換されます。また展開後の合計バイト数は [`Http1Options::max_response_body_bytes`](../System.Net.Http/types/Http1Framing.md) で監視され、上限超過時は一括受信で `HttpError::BodyTooLarge`、ストリーミング受信で `IoErrorKind::InvalidData` として遮断されます。

---

## 型・トレイト・関数定義一覧

### `GZipContentDecoder`

```rust
#[derive(Clone, Debug)]
pub struct GZipContentDecoder { /* 内部フィールド非公開 */ }
```

`Content-Encoding: gzip`（RFC 1952）用の [`HttpClient`](../System.Net.Http/HttpClient.md) ストリーミングデコーダです。内部で `GZipDecoder` を駆動し、未開始 0 バイト EOF 安全弁・冪等 EOF・終端後余剰データ遮断を備えます。

### `ZLibContentDecoder`

```rust
#[derive(Clone, Debug)]
pub struct ZLibContentDecoder { /* 内部フィールド非公開 */ }
```

RFC 1950 ZLib コンテナ（ヘッダ＋Deflate＋Adler-32 トレーラー）専用の [`HttpClient`](../System.Net.Http/HttpClient.md) ストリーミングデコーダです。内部で `ZLibDecoder` を駆動します。Raw Deflate は展開できません。

### `DeflateContentDecoder`

```rust
#[derive(Clone, Debug)]
pub struct DeflateContentDecoder { /* 内部フィールド非公開 */ }
```

RFC 9110 `Content-Encoding: deflate`（ZLib ラッパー形式 / Raw Deflate 形式の両互換）の自動判別ストリーミングデコーダです。先頭 1 バイトのみ到着した段階での保留待機（`eof == false`）および偽 ZLib ヘッダ時の Raw Deflate フォールバック再生（最大 `512` バイト蓄積）を備えます。

### `ZstandardContentDecoder`

```rust
#[derive(Clone, Debug)]
pub struct ZstandardContentDecoder { /* 内部フィールド非公開 */ }
```

`Content-Encoding: zstd`（RFC 8878）用の [`HttpClient`](../System.Net.Http/HttpClient.md) ストリーミングデコーダです。内部で `ZstdDecoder` を駆動し、未開始 0 バイト EOF 安全弁・冪等 EOF・終端後余剰データ遮断を備えます。

### `HttpClientBuilderCompressionExt`

```rust
pub trait HttpClientBuilderCompressionExt {
    fn register_compression_decoders(self) -> HttpResult<HttpClientBuilder>;
}
```

[`HttpClientBuilder`](../System.Net.Http/types/HttpClientBuilder.md) へ `dotrs` 標準の圧縮デコーダ群を一括登録するための拡張トレイトです。`HttpClientBuilder` に対して実装されています。

---

## 実装トレイト一覧

| 型 | 実装 / 導出トレイト | 振る舞い・備考 |
| :--- | :--- | :--- |
| `GZipContentDecoder` | `Clone`, `Debug`, `Default`, [`ContentDecoder`](../System.Net.Http/types/ContentDecoder.md) | `Default::default()` は `GZipContentDecoder::new()` を返却 |
| `ZLibContentDecoder` | `Clone`, `Debug`, `Default`, [`ContentDecoder`](../System.Net.Http/types/ContentDecoder.md) | `Default::default()` は `ZLibContentDecoder::new()` を返却 |
| `DeflateContentDecoder` | `Clone`, `Debug`, `Default`, [`ContentDecoder`](../System.Net.Http/types/ContentDecoder.md) | `Default::default()` は `DeflateContentDecoder::new()` を返却 |
| `ZstandardContentDecoder` | `Clone`, `Debug`, `Default`, [`ContentDecoder`](../System.Net.Http/types/ContentDecoder.md) | `Default::default()` は `ZstandardContentDecoder::new()` を返却 |
| [`HttpClientBuilder`](../System.Net.Http/types/HttpClientBuilder.md) | `HttpClientBuilderCompressionExt` | `register_compression_decoders` から `register_all_decoders(self)` を呼び出し |

---

## メソッド・関数一覧

| 対象 | メソッド / 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GZipContentDecoder` | `new` | `DecompressionMethods.GZip` 相当 | `Self` | 初期状態の GZip HTTP デコーダを生成します | [例](../../examples/System.IO.Compression/HttpCompression.md#gzipcontentdecoder_new) |
| `GZipContentDecoder` | `decode`（`ContentDecoder`） | 独自拡張 | [`IoResult<usize>`](../System.IO/types/IoError.md) | GZip 圧縮チャンクを逐次展開します | [例](../../examples/System.IO.Compression/HttpCompression.md#gzipcontentdecoder_decode) |
| `ZLibContentDecoder` | `new` | 独自拡張（RFC 1950 専用） | `Self` | 初期状態の ZLib 専用 HTTP デコーダを生成します | [例](../../examples/System.IO.Compression/HttpCompression.md#zlibcontentdecoder_new) |
| `ZLibContentDecoder` | `decode`（`ContentDecoder`） | 独自拡張 | [`IoResult<usize>`](../System.IO/types/IoError.md) | ZLib 圧縮チャンクを逐次展開します | [例](../../examples/System.IO.Compression/HttpCompression.md#zlibcontentdecoder_decode) |
| `DeflateContentDecoder` | `new` | `DecompressionMethods.Deflate` 相当 | `Self` | 初期状態の Deflate（ZLib/Raw 自動判別）デコーダを生成します | [例](../../examples/System.IO.Compression/HttpCompression.md#deflatecontentdecoder_new) |
| `DeflateContentDecoder` | `decode`（`ContentDecoder`） | 独自拡張 | [`IoResult<usize>`](../System.IO/types/IoError.md) | ZLib / Raw Deflate を自動判別して逐次展開します | [例](../../examples/System.IO.Compression/HttpCompression.md#deflatecontentdecoder_decode) |
| `ZstandardContentDecoder` | `new` | 独自拡張（RFC 8878） | `Self` | 初期状態の Zstandard HTTP デコーダを生成します | [例](../../examples/System.IO.Compression/HttpCompression.md#zstandardcontentdecoder_new) |
| `ZstandardContentDecoder` | `decode`（`ContentDecoder`） | 独自拡張 | [`IoResult<usize>`](../System.IO/types/IoError.md) | Zstandard 圧縮チャンクを逐次展開します | [例](../../examples/System.IO.Compression/HttpCompression.md#zstandardcontentdecoder_decode) |
| `HttpClientBuilderCompressionExt` | `register_compression_decoders` | `DecompressionMethods.All` 相当 | [`HttpResult<HttpClientBuilder>`](../System.Net.Http/types/HttpError.md) | `"gzip"`, `"deflate"`, `"zstd"` の 3 デコーダをビルダーへ一括登録します | [例](../../examples/System.IO.Compression/HttpCompression.md#httpclientbuildercompressionext_register_compression_decoders) |
| 自由関数 | `register_all_decoders` | `DecompressionMethods.All` 相当 | [`HttpResult<HttpClientBuilder>`](../System.Net.Http/types/HttpError.md) | 引数のビルダーへ `"gzip"`, `"deflate"`, `"zstd"` の順で一括登録します | [例](../../examples/System.IO.Compression/HttpCompression.md#register_all_decoders) |

---

## メソッド詳細

### gzipcontentdecoder_new
[コード例を見る](../../examples/System.IO.Compression/HttpCompression.md#gzipcontentdecoder_new)

```rust
pub fn new() -> Self
```

初期状態（未開始・未完了）の `GZipContentDecoder` を生成します。`Default::default()` と同一の動作です。

* **引数：** なし
* **戻り値：** 新しい `GZipContentDecoder`

### gzipcontentdecoder_decode
[コード例を見る](../../examples/System.IO.Compression/HttpCompression.md#gzipcontentdecoder_decode)

```rust
fn decode(&mut self, input: &[u8], output: &mut Vec<u8>, eof: bool) -> IoResult<usize>
```

[`ContentDecoder::decode`](../System.Net.Http/types/ContentDecoder.md#contentdecoder_decode) の `GZipContentDecoder` 実装です。`input` の GZip 圧縮データを逐次展開して `output` の末尾へ追記し、消費バイト数を返します。

* **引数：**
  * `input: &[u8]` — 未消費の GZip 圧縮データスライス
  * `output: &mut Vec<u8>` — 展開済みバイト列を追記する出力バッファ
  * `eof: bool` — 入力ストリーム終端に到達しているか
* **戻り値：** [`IoResult<usize>`](../System.IO/types/IoError.md)（`input` から消費したバイト数）
* **エラー・境界挙動：**
  * 未開始状態で `input` が空の場合、`eof == false` なら待機継続、`eof == true` なら完了状態へ遷移して `Ok(0)` を返します。
  * 完了状態で `input` が空かつ `eof == true` なら冪等に `Ok(0)` を返します。完了後に非空データが渡された場合は `IoErrorKind::InvalidData`（`"圧縮ストリーム終端の後に余分なデータが存在します"`）を返します。
  * ヘッダ破損・CRC-32 / ISIZE 不一致・終端後の余剰データは `IoErrorKind::InvalidData`、1 バイト以上の途中切断（`eof == true`）は `IoErrorKind::UnexpectedEof`（または破損分類に応じた `IoErrorKind::InvalidData`）を返します。

### zlibcontentdecoder_new
[コード例を見る](../../examples/System.IO.Compression/HttpCompression.md#zlibcontentdecoder_new)

```rust
pub fn new() -> Self
```

初期状態（未開始・未完了）の `ZLibContentDecoder` を生成します。`Default::default()` と同一の動作です。

* **引数：** なし
* **戻り値：** 新しい `ZLibContentDecoder`

### zlibcontentdecoder_decode
[コード例を見る](../../examples/System.IO.Compression/HttpCompression.md#zlibcontentdecoder_decode)

```rust
fn decode(&mut self, input: &[u8], output: &mut Vec<u8>, eof: bool) -> IoResult<usize>
```

[`ContentDecoder::decode`](../System.Net.Http/types/ContentDecoder.md#contentdecoder_decode) の `ZLibContentDecoder` 実装です。RFC 1950 ZLib コンテナのみを厳格に復号し、`output` へ追記して消費バイト数を返します。

* **引数：**
  * `input: &[u8]` — 未消費の ZLib 圧縮データスライス
  * `output: &mut Vec<u8>` — 展開済みバイト列を追記する出力バッファ
  * `eof: bool` — 入力ストリーム終端に到達しているか
* **戻り値：** [`IoResult<usize>`](../System.IO/types/IoError.md)（消費バイト数）
* **エラー・境界挙動：**
  * Raw Deflate ストリームを渡した場合は ZLib ヘッダ検証失敗として `IoErrorKind::InvalidData` を返します。
  * 未開始 0 バイト EOF 安全弁・冪等 EOF・余剰データ拒否・途中切断拒否の規則は [`gzipcontentdecoder_decode`](#gzipcontentdecoder_decode) と共通です。チェックサム（Adler-32）不一致は `IoErrorKind::InvalidData` として返ります。

### deflatecontentdecoder_new
[コード例を見る](../../examples/System.IO.Compression/HttpCompression.md#deflatecontentdecoder_new)

```rust
pub fn new() -> Self
```

初期状態（`ProbeEmpty`・未開始・未完了）の `DeflateContentDecoder` を生成します。`Default::default()` と同一の動作です。

* **引数：** なし
* **戻り値：** 新しい `DeflateContentDecoder`

### deflatecontentdecoder_decode
[コード例を見る](../../examples/System.IO.Compression/HttpCompression.md#deflatecontentdecoder_decode)

```rust
fn decode(&mut self, input: &[u8], output: &mut Vec<u8>, eof: bool) -> IoResult<usize>
```

[`ContentDecoder::decode`](../System.Net.Http/types/ContentDecoder.md#contentdecoder_decode) の `DeflateContentDecoder` 実装です。RFC 9110 の `Content-Encoding: deflate` において混在する ZLib ラッパー形式と Raw Deflate 形式を先頭 2 バイトから自動判別して展開します。

* **引数：**
  * `input: &[u8]` — 未消費の圧縮データスライス
  * `output: &mut Vec<u8>` — 展開済みバイト列を追記する出力バッファ
  * `eof: bool` — 入力ストリーム終端に到達しているか
* **戻り値：** [`IoResult<usize>`](../System.IO/types/IoError.md)（消費バイト数）
* **エラー・境界挙動：**
  * 未開始状態で `input` が空の場合、`eof == false` なら待機継続、`eof == true` なら完了状態へ遷移して `Ok(0)` を返します。
  * 先頭 1 バイトしか届かず `eof == false` の場合、その 1 バイトを内部に保留して `Ok(1)` を返し、次の入力バイトと合わせて ZLib / Raw Deflate を判定します。1 バイトだけで `eof == true` の場合は Raw Deflate として復号し、不完全ストリームエラーを返します。
  * 先頭 2 バイトが ZLib ヘッダ条件（`(cmf & 0x0F) == 8 && (cmf >> 4) <= 7 && ((u16::from(cmf) << 8) | u16::from(flg)) % 31 == 0`）を満たす場合は、まず ZLib モードで試行しつつ最大 `512` バイトまで消費入力を保持します。最初の展開出力が出る前に `ChecksumMismatch` 以外のエラーが出た場合は、`output` を呼び出し開始長まで切り戻し、保持入力と今回入力を Raw Deflate デコーダで再復号します。
  * `ChecksumMismatch` が発生した場合、展開出力が 1 バイト以上生成された場合、終端完了した場合、または蓄積入力が `512` バイトを超えた場合は ZLib モードへ確定します。
  * フォールバック再生で蓄積分だけで終端完了した際に今回 `input` が非空の場合は `IoErrorKind::InvalidData`（`"Deflate フォールバック再生中に不正データを検出しました"`）を返します。
  * 完了状態の冪等 `Ok(0)`・余剰データ拒否・途中切断拒否は [`gzipcontentdecoder_decode`](#gzipcontentdecoder_decode) と共通です。

### zstandardcontentdecoder_new
[コード例を見る](../../examples/System.IO.Compression/HttpCompression.md#zstandardcontentdecoder_new)

```rust
pub fn new() -> Self
```

初期状態（未開始・未完了）の `ZstandardContentDecoder` を生成します。`Default::default()` と同一の動作です。

* **引数：** なし
* **戻り値：** 新しい `ZstandardContentDecoder`

### zstandardcontentdecoder_decode
[コード例を見る](../../examples/System.IO.Compression/HttpCompression.md#zstandardcontentdecoder_decode)

```rust
fn decode(&mut self, input: &[u8], output: &mut Vec<u8>, eof: bool) -> IoResult<usize>
```

[`ContentDecoder::decode`](../System.Net.Http/types/ContentDecoder.md#contentdecoder_decode) の `ZstandardContentDecoder` 実装です。RFC 8878 Zstandard フレームを逐次展開して `output` へ追記し、消費バイト数を返します。

* **引数：**
  * `input: &[u8]` — 未消費の Zstandard 圧縮データスライス
  * `output: &mut Vec<u8>` — 展開済みバイト列を追記する出力バッファ
  * `eof: bool` — 入力ストリーム終端に到達しているか
* **戻り値：** [`IoResult<usize>`](../System.IO/types/IoError.md)（消費バイト数）
* **エラー・境界挙動：**
  * 未開始 0 バイト EOF 安全弁・冪等 EOF・余剰データ拒否・1〜2 バイト等の途中切断拒否の規則は [`gzipcontentdecoder_decode`](#gzipcontentdecoder_decode) と共通です。
  * フレーム破損・xxHash64 チェックサム不一致・ウィンドウ上限超過は `IoErrorKind::InvalidData` として返ります。

### httpclientbuildercompressionext_register_compression_decoders
[コード例を見る](../../examples/System.IO.Compression/HttpCompression.md#httpclientbuildercompressionext_register_compression_decoders)

```rust
fn register_compression_decoders(self) -> HttpResult<HttpClientBuilder>
```

メソッドチェーン形式で [`HttpClientBuilder`](../System.Net.Http/types/HttpClientBuilder.md) に `"gzip"`, `"deflate"`, `"zstd"` の標準 3 デコーダを一括登録します。内部では [`register_all_decoders(self)`](#register_all_decoders) をそのまま呼び出します。

* **引数：** なし（`self` を値受け取り）
* **戻り値：** [`HttpResult<HttpClientBuilder>`](../System.Net.Http/types/HttpError.md)
* **エラー条件：** 内部の `register_content_decoder` 登録が失敗した場合は [`HttpError`](../System.Net.Http/types/HttpError.md) を返します（固定の正当トークン `"gzip"`, `"deflate"`, `"zstd"` を登録するため通常は `Ok`）。

### register_all_decoders
[コード例を見る](../../examples/System.IO.Compression/HttpCompression.md#register_all_decoders)

```rust
pub fn register_all_decoders(mut builder: HttpClientBuilder) -> HttpResult<HttpClientBuilder>
```

渡された [`HttpClientBuilder`](../System.Net.Http/types/HttpClientBuilder.md) に対して、次の順序で標準 3 デコーダを登録して返します。

1. `"gzip"` → `GZipContentDecoder::new()`
2. `"deflate"` → `DeflateContentDecoder::new()`（ZLib / Raw Deflate 自動判別）
3. `"zstd"` → `ZstandardContentDecoder::new()`

* **引数：**
  * `builder: HttpClientBuilder` — 登録対象のクライアントビルダー
* **戻り値：** [`HttpResult<HttpClientBuilder>`](../System.Net.Http/types/HttpError.md)
* **備考：** 登録後、`auto_decompress` が有効（既定 `true`）かつリクエストに `Accept-Encoding` / `Range` が未指定の場合、リクエストヘッダーへ `Accept-Encoding: gzip, deflate, zstd` が自動付与されます。`"gzip, zstd"` のような多段 `Content-Encoding` も外側から内側へ自動パイプライン展開されます。すでに同名エンコーディングが登録済みの場合は本関数のデコーダで上書きされます。
