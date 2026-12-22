[仕様トップ](../../index.md) > [System.IO.Compression](../index.md) > GZipTypes ｜ [この型のコード例一覧へ](../../../examples/System.IO.Compression/types/GZipTypes.md)

# GZipTypes (`GZipHeader`, `GZipEncoder`, `GZipDecoder`)

RFC 1952 準拠の GZip ヘッダ情報 [`GZipHeader`](#gzipheader)、および I/O トレイトに依存せず任意チャンク単位で圧縮・展開を駆動できる低レベル型 [`GZipEncoder`](#gzipencoder)・[`GZipDecoder`](#gzipdecoder) をまとめた補助型ページです。高レベルなストリーム API が必要な場合は [`GZipStream`](../GZipStream.md) を使用してください。

* **名前空間：** `dotrs::System::IO::Compression::{GZipHeader, GZipEncoder, GZipDecoder}`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** なし（dotrs 独自拡張。[`GZipStream`](../GZipStream.md) の内部基盤および低レベル制御 API）
* **必要な Cargo Feature：** `compression`（`dotrs` クレートの `default` / `offline` に含まれます。`default-features = false` 指定時は `features = ["compression"]` が必要）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **RFC 1952 メタデータの完全露出：** .NET の `GZipStream` は `FNAME` / `FCOMMENT` / `MTIME` / `FEXTRA` / `FHCRC` / `XFL` / `OS` を読み書きする公開 API を持ちませんが、`dotrs` では `GZipHeader` として全 7 フィールドを構造体で公開しています。
> * **ISO-8859-1 / UTF-8 両対応テキスト復元：** 展開時の `FNAME` / `FCOMMENT` はまず UTF-8 として検証・デコードし、不正な UTF-8 バイト列を含む場合のみ 1 バイト＝1 Unicode スカラー値（ISO-8859-1 / Latin-1）へ損失ゼロでフォールバックします。
> * **ヘッダサイズ・NUL 制限：** 圧縮時の `FEXTRA` は最大 `65535` バイト（`u16::MAX`）、`FNAME` / `FCOMMENT` は上限 `65_536` バイト（64 KiB）かつ NUL バイト（`0x00`）禁止です。展開時も `FNAME` / `FCOMMENT` が 64 KiB を超えると `CorruptData` を返します。
> * **1 バイト分割投入・連結マルチメンバー対応：** `GZipDecoder::decode_step` はヘッダ・Deflate 本体・トレーラーのどこでチャンクが分割されても（1 バイト単位でも）正確に状態を継続し、連結された複数 GZip メンバーを連続復号します。
> * **`MTIME` 範囲の丸め：** RFC 1952 の `MTIME` は符号なし 32 ビット秒（`u32`）であるため、`0` は `None` として復元され、圧縮時に `unix_secs()` が `0..=u32::MAX` の範囲外の時刻は `0` として記録されます。

---

## 型定義一覧

### `GZipHeader`

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct GZipHeader {
    pub modified_time: Option<UtcDateTime>,
    pub extra_flags: u8,
    pub os: u8,
    pub extra: Option<Vec<u8>>,
    pub file_name: Option<String>,
    pub comment: Option<String>,
    pub has_header_crc: bool,
}
```

* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：** `Default`（`GZipHeader::new()` を返します）

#### 公開フィールド一覧（全 7 件）

| フィールド | 型 | 既定値 | RFC 1952 項目 | 説明 |
| :--- | :--- | :--- | :--- | :--- |
| `modified_time` | `Option<UtcDateTime>` | `None` | `MTIME` | 最終更新時刻（[`UtcDateTime`](../../System/UtcDateTime.md)）。`MTIME == 0` の場合は `None`。エンコード時に `0..=u32::MAX` 秒の範囲外なら `0` が記録されます。 |
| `extra_flags` | `u8` | `0` | `XFL` | 圧縮方式固有の追加フラグ。[`GZipEncoder::new`](#gzipencoder_new) では Deflate レベル `9` で `2`、レベル `1` で `4`、それ以外で `0` が設定されます。 |
| `os` | `u8` | `255` | `OS` | 作成元 OS 識別子（`255` = 不明）。 |
| `extra` | `Option<Vec<u8>>` | `None` | `FEXTRA` | オプションの拡張フィールドバイト列（上限 `65535` バイト）。 |
| `file_name` | `Option<String>` | `None` | `FNAME` | オプションの元ファイル名（上限 `65_536` バイト、NUL バイト不可）。 |
| `comment` | `Option<String>` | `None` | `FCOMMENT` | オプションのコメント文字列（上限 `65_536` バイト、NUL バイト不可）。 |
| `has_header_crc` | `bool` | `false` | `FHCRC` | ヘッダチェックサム（直前までのヘッダバイト列の CRC-32 下位 16 ビット、リトルエンディアン）を付加／保持するかどうか。 |

### `GZipEncoder`

```rust
#[derive(Clone, Debug)]
pub struct GZipEncoder { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`
* **トレイト実装：** `Default`（`GZipEncoder::new(CompressionLevel::Optimal)` を返します）

### `GZipDecoder`

```rust
#[derive(Clone, Debug)]
pub struct GZipDecoder { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`
* **トレイト実装：** `Default`（`GZipDecoder::new()` を返します）

---

## メソッド一覧

### `GZipHeader`（全 6 件）

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 既定値（`os = 255`・全オプション無効）で生成（`const fn`） | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipheader_new) |
| `with_file_name` | `Self` | 元ファイル名（`FNAME`）を設定 | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipheader_with_file_name) |
| `with_comment` | `Self` | コメント文字列（`FCOMMENT`）を設定 | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipheader_with_comment) |
| `with_modified_time` | `Self` | 更新時刻（`MTIME`）を設定（`const fn`） | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipheader_with_modified_time) |
| `with_extra` | `Self` | 拡張フィールド（`FEXTRA`）を設定 | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipheader_with_extra) |
| `with_header_crc` | `Self` | ヘッダ CRC-16（`FHCRC`）出力の有無を設定（`const fn`） | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipheader_with_header_crc) |

### `GZipEncoder`（全 6 件）

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 既定ヘッダと指定圧縮レベルで生成 | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipencoder_new) |
| `with_header` | `Self` | 明示的 `GZipHeader` と圧縮レベルで生成 | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipencoder_with_header) |
| `header` | `&GZipHeader` | 設定されている `GZipHeader` 参照を返却（`const fn`） | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipencoder_header) |
| `reset` | `()` | 状態を初期化して新規メンバー圧縮に再利用 | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipencoder_reset) |
| `is_finished` | `bool` | 終端ブロック・トレーラー出力完了かを返却 | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipencoder_is_finished) |
| `encode_step` | `CompressionResult<(usize, bool)>` | 入力チャンクを圧縮追記し `(消費バイト数, 完了フラグ)` を返却 | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipencoder_encode_step) |

### `GZipDecoder`（全 6 件）

| メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- |
| `new` | `Self` | 初期状態の `GZipDecoder` を生成 | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipdecoder_new) |
| `reset` | `()` | 状態・メンバー数・保持ヘッダを完全初期化 | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipdecoder_reset) |
| `header` | `Option<&GZipHeader>` | 最後に解析完了したメンバーのヘッダ参照を返却 | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipdecoder_header) |
| `member_count` | `usize` | 検証・完了した GZip メンバー数を返却（`const fn`） | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipdecoder_member_count) |
| `is_finished` | `bool` | 全メンバー復号と EOF 終端確認が完了したかを返却 | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipdecoder_is_finished) |
| `decode_step` | `CompressionResult<(usize, bool)>` | 入力チャンクを復号追記し `(消費バイト数, 完了フラグ)` を返却 | [例](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipdecoder_decode_step) |

---

## メソッド詳細

### gzipheader_new

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipheader_new)

```rust
pub const fn new() -> Self
```

`modified_time: None`・`extra_flags: 0`・`os: 255`・`extra: None`・`file_name: None`・`comment: None`・`has_header_crc: false` の既定値で `GZipHeader` を生成します。`const` コンテキストでも利用できます。

* **引数：** なし
* **戻り値：** 既定値の `GZipHeader`

### gzipheader_with_file_name

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipheader_with_file_name)

```rust
pub fn with_file_name(mut self, name: impl Into<String>) -> Self
```

元ファイル名（`FNAME`）を設定し、更新済みの `self` を返します。

* **引数：**
  * `name: impl Into<String>` — 設定するファイル名文字列
* **戻り値：** `file_name` が `Some(...)` に設定された `GZipHeader`
* **境界挙動：** 長さ上限（`65_536` バイト）および NUL バイト（`0x00`）の検査はヘッダのシリアライズ時（`GZipEncoder::encode_step` の初回呼び出し時）に実行され、違反時は `CompressionErrorKind::InvalidParameter` を返します。

### gzipheader_with_comment

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipheader_with_comment)

```rust
pub fn with_comment(mut self, comment: impl Into<String>) -> Self
```

コメント文字列（`FCOMMENT`）を設定し、更新済みの `self` を返します。

* **引数：**
  * `comment: impl Into<String>` — 設定するコメント文字列
* **戻り値：** `comment` が `Some(...)` に設定された `GZipHeader`
* **境界挙動：** 長さ上限（`65_536` バイト）および NUL バイト（`0x00`）の検査はシリアライズ時に実行され、違反時は `CompressionErrorKind::InvalidParameter` を返します。

### gzipheader_with_modified_time

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipheader_with_modified_time)

```rust
pub const fn with_modified_time(mut self, mtime: Option<UtcDateTime>) -> Self
```

最終更新時刻（`MTIME`）を設定し、更新済みの `self` を返します。`const fn` です。

* **引数：**
  * `mtime: Option<UtcDateTime>` — 設定する UTC 時刻（`None` の場合は `MTIME = 0` として出力）
* **戻り値：** `modified_time` が更新された `GZipHeader`
* **境界挙動：** `Some(dt)` であっても `dt.unix_secs()` が負数または `u32::MAX`（`4_294_967_295`）を超える場合は、シリアライズ時に `0` として記録されます。

### gzipheader_with_extra

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipheader_with_extra)

```rust
pub fn with_extra(mut self, extra: Vec<u8>) -> Self
```

拡張フィールド（`FEXTRA`）のバイト列を設定し、更新済みの `self` を返します。

* **引数：**
  * `extra: Vec<u8>` — `XLEN` の直後に書き出す拡張バイト列
* **戻り値：** `extra` が `Some(...)` に設定された `GZipHeader`
* **境界挙動：** `extra.len()` が `65535`（`u16::MAX`）を超えている場合、シリアライズ時に `CompressionErrorKind::InvalidParameter` を返します。

### gzipheader_with_header_crc

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipheader_with_header_crc)

```rust
pub const fn with_header_crc(mut self, enabled: bool) -> Self
```

ヘッダチェックサム（`FHCRC`、ヘッダ全体の [`Crc32`](../../System.IO.Hashing/Crc32.md) 下位 16 ビット）の出力有無を設定します。`const fn` です。

* **引数：**
  * `enabled: bool` — `true` なら `FHCRC` フラグを立てて 2 バイトのリトルエンディアン CRC-16 を付加
* **戻り値：** `has_header_crc` が更新された `GZipHeader`

### gzipencoder_new

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipencoder_new)

```rust
pub fn new(level: CompressionLevel) -> Self
```

既定の [`GZipHeader::new()`](#gzipheader_new) および指定した圧縮レベル `level` で `GZipEncoder` を生成します。

* **引数：**
  * `level: CompressionLevel` — 使用する [`CompressionLevel`](./CompressionOptions.md#compressionlevel)（`to_deflate_level()` で `0..=9` へ変換）
* **戻り値：** 初期化された `GZipEncoder`
* **境界挙動：** `header.extra_flags` は Deflate レベルが `9` のとき `2`、`1` のとき `4`、その他のとき `0` に自動設定されます。

### gzipencoder_with_header

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipencoder_with_header)

```rust
pub fn with_header(level: CompressionLevel, header: GZipHeader) -> Self
```

明示的な `GZipHeader` と圧縮レベル `level` を指定して `GZipEncoder` を生成します。

* **引数：**
  * `level: CompressionLevel` — 使用する圧縮レベル
  * `header: GZipHeader` — 出力する GZip ヘッダ（`extra_flags` を含む全フィールドがそのまま使われます）
* **戻り値：** 初期化された `GZipEncoder`

### gzipencoder_header

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipencoder_header)

```rust
pub const fn header(&self) -> &GZipHeader
```

エンコーダに保持されている [`GZipHeader`](#gzipheader) への不変参照を返します。`const fn` です。

* **引数：** なし
* **戻り値：** 設定済みヘッダへの `&GZipHeader`

### gzipencoder_reset

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipencoder_reset)

```rust
pub fn reset(&mut self)
```

エンコーダ内部の Deflate 状態、`Crc32` 状態、`ISIZE` 累積カウンタ、ヘッダ出力済みフラグ、完了フラグをすべて初期状態へ戻します。

* **引数：** なし
* **戻り値：** なし
* **境界挙動：** 設定されている `GZipHeader` と圧縮レベルは維持されるため、同一ヘッダ・同一レベルでの別メンバー生成にそのまま再利用できます。

### gzipencoder_is_finished

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipencoder_is_finished)

```rust
pub fn is_finished(&self) -> bool
```

Deflate 終端ブロックと GZip トレーラー（`CRC-32` 4 バイト ＋ `ISIZE` 4 バイト）の書き出しが完了しているかどうかを返します。

* **引数：** なし
* **戻り値：** 完了済みなら `true`、未完了なら `false`

### gzipencoder_encode_step

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipencoder_encode_step)

```rust
pub fn encode_step(
    &mut self,
    input: &[u8],
    output: &mut Vec<u8>,
    flush: FlushMode,
) -> CompressionResult<(usize, bool)>
```

入力チャンク `input` を GZip 形式で圧縮して `output` 末尾へ追記し、`(消費バイト数, 完了フラグ)` を返します。

* **引数：**
  * `input: &[u8]` — 圧縮対象の入力バイト列
  * `output: &mut Vec<u8>` — 圧縮データの追記先バッファ
  * `flush: FlushMode` — フラッシュ制御モード（[`FlushMode::None`](./CompressionOptions.md#flushmode) / `Sync` / `Finish`）
* **戻り値：** `Ok((consumed, finished))` または `Err(CompressionError)`
* **エラー・境界挙動：**
  * 既に完了済み（`is_finished() == true`）の場合は何も追記せず冪等に `Ok((0, true))` を返します。
  * 初回呼び出し時に `self.header` をシリアライズして `output` へ書き込みます。ヘッダが不正（`FEXTRA > 65535` バイト、`FNAME` / `FCOMMENT > 65_536` バイト、文字列内 NUL バイト）な場合は `CompressionErrorKind::InvalidParameter` を返し、`header_written` は `false` のまま保たれます。
  * 消費した入力分だけ `Crc32` と `ISIZE`（`wrapping_add`）を更新します。Deflate エンコーダが完了を返すと、リトルエンディアンの `CRC-32`（4 バイト）と `ISIZE`（4 バイト）を追記して `finished = true` にします。

### gzipdecoder_new

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipdecoder_new)

```rust
pub fn new() -> Self
```

初期状態の `GZipDecoder` を生成します。

* **引数：** なし
* **戻り値：** ヘッダ解析待ち状態、`member_count() == 0`、`header() == None`、`is_finished() == false` の `GZipDecoder`

### gzipdecoder_reset

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipdecoder_reset)

```rust
pub fn reset(&mut self)
```

デコーダの解析状態・ヘッダパーサ・保持中ヘッダ・Deflate デコーダ・`Crc32`・`ISIZE`・トレーラーバッファ・`member_count` をすべて初期状態へリセットします。

* **引数：** なし
* **戻り値：** なし

### gzipdecoder_header

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipdecoder_header)

```rust
pub fn header(&self) -> Option<&GZipHeader>
```

最後にヘッダ解析が完了した GZip メンバーの [`GZipHeader`](#gzipheader) 参照を返します。

* **引数：** なし
* **戻り値：** ヘッダ解析完了前は `None`、完了後は直近メンバーの `Some(&GZipHeader)`
* **境界挙動：** 連結マルチメンバーを連続展開すると、新しいメンバーのヘッダ解析完了時にそのヘッダへ上書きされます。全メンバーの EOF 確認完了後（`is_finished() == true`）も最終メンバーのヘッダ参照が保持されます。

### gzipdecoder_member_count

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipdecoder_member_count)

```rust
pub const fn member_count(&self) -> usize
```

これまでにトレーラーの `CRC-32` および `ISIZE` 検証まで完了した GZip メンバーの累計数を返します。`const fn` です。

* **引数：** なし
* **戻り値：** 検証済みメンバー数（空メンバーも 1 件としてカウントされます）

### gzipdecoder_is_finished

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipdecoder_is_finished)

```rust
pub fn is_finished(&self) -> bool
```

すべてのメンバーの復号・トレーラー検証を終え、さらに後続メンバーが存在しないこと（`eof = true` での空残余確認）が確定したかを返します。

* **引数：** なし
* **戻り値：** 完全終端済みなら `true`、継続中または `eof = true` 未確認なら `false`

### gzipdecoder_decode_step

[コード例を見る](../../../examples/System.IO.Compression/types/GZipTypes.md#gzipdecoder_decode_step)

```rust
pub fn decode_step(
    &mut self,
    input: &[u8],
    output: &mut Vec<u8>,
    eof: bool,
) -> CompressionResult<(usize, bool)>
```

入力チャンク `input` をインクリメンタルに復号し、展開済みデータを `output` 末尾へ追記して `(消費バイト数, 完了フラグ)` を返します。

* **引数：**
  * `input: &[u8]` — 圧縮データの入力チャンク（空スライスや 1 バイト単位の投入にも対応）
  * `output: &mut Vec<u8>` — 展開済みバイト列の追記先バッファ
  * `eof: bool` — このチャンクの末尾が入力ストリーム全体の終端であるかどうか
* **戻り値：** `Ok((consumed, finished))` または `Err(CompressionError)`
* **エラー・境界挙動：**
  * 既に完了済み（`is_finished() == true`）の場合は何もせず冪等に `Ok((0, true))` を返します。
  * マジックバイト不一致（`0x1F 0x8B` 以外）、予約フラグビット（`0xE0`）設定、`FNAME` / `FCOMMENT` の上限（64 KiB）超過、トレーラー `ISIZE` 不一致、メンバー終端後の非 GZip 後続バイトは `CompressionErrorKind::CorruptData` を返します。
  * 圧縮方式 `CM != 8` は `CompressionErrorKind::UnsupportedMethod` を返します。
  * `FHCRC` 不一致およびトレーラー `CRC-32` 不一致は `CompressionErrorKind::ChecksumMismatch` を返します。
  * ヘッダ（固定 10 バイト・`FEXTRA`・`FNAME`・`FCOMMENT`・`FHCRC`）・Deflate データ・トレーラー（8 バイト）のいずれかの途中で `eof = true` に達した場合は `CompressionErrorKind::UnexpectedEof` を返します。
  * メンバー終端後に残余が `0x1F` の 1 バイトだけの場合、`eof = false` なら次のバイト待ちとして継続し、`eof = true` なら次メンバー固定ヘッダ不足として `UnexpectedEof` を返します。
