[仕様トップ](../../index.md) > [System.IO.Compression](../index.md) > ZipArchiveEntryMeta ｜ [この型のコード例一覧へ](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md)

# ZipArchiveEntryMeta (`ZipArchiveEntryMeta`, `ZipEntryReader<'a>`, `ZipEntryWriter<'a, S>`)

[`ZipArchive`](../ZipArchive.md) の各エントリを表現するメタデータ型 [`ZipArchiveEntryMeta`](#ziparchiveentrymeta)、展開・検証付きリーダー [`ZipEntryReader<'a>`](#zipentryreader)、および圧縮書き込みライター [`ZipEntryWriter<'a, S>`](#zipentrywriter) を収録しています。

* **名前空間：** `dotrs::System::IO::Compression`（`dotrs::prelude` には含まれないため明示 `use` が必要）
* **対応する .NET 11 型：** `System.IO.Compression.ZipArchiveEntry`（メタデータ・`Open()` リーダー・書き込みストリームに相当）
* **必要な Cargo Feature：** `compression`（`dotrs` 経由で `zip`・`deflate`・`zstd`・`encoding`・`fs` がすべて自動有効。`dotrs-compression` 単体利用時は `zip`、Method 93 には `zstd`）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **メタデータ・リーダー・ライターの 3 型分離：** `.NET` では単一の `ZipArchiveEntry` クラスにプロパティと読み書きストリーム生成が集約されていますが、`dotrs` では不変メタデータ `ZipArchiveEntryMeta`、借用期間 `'a` を持つ読み取り専用 `ZipEntryReader<'a>`、単一アクティブ制約を型レベルで守る `ZipEntryWriter<'a, S>` へ分離しています。
> * **無変換名 (`name`) と結合濁点合成名 (`composed_name`) の併存：** `name()` および `full_name()` は文字コード復号後・Unicode 正規化前の無変換文字列（`Preserve`）を返します。macOS 由来 NFD ファイル名の結合濁点 `U+3099`・結合半濁点 `U+309A` のみを NFC 合成したい場合は [`composed_name()`](#ziparchiveentrymeta_composed_name) を使用します（単独濁点 `゛`/`゜` および半角 `ﾞ`/`ﾟ` は変更しません）。
> * **エントリ削除は `ZipArchive::delete_entry` へ集約：** `ZipArchiveEntryMeta` は読み取り専用メタデータのため、`Delete()` に相当する操作は [`ZipArchive::delete_entry`](../ZipArchive.md#delete_entry) を呼び出します。
> * **CRC-32 と非圧縮サイズの自動検証：** `ZipEntryReader<'a>` は展開完了時点で CRC-32 チェックサムおよびヘッダ記載の非圧縮サイズを検証し、改ざん・破損・切り詰めを [`IoError`](../../System.IO/types/IoError.md) として確実に検出します。

---

## 型定義一覧

### `ZipArchiveEntryMeta`

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct ZipArchiveEntryMeta { /* 内部フィールド非公開 */ }
```

ZIP Central Directory から読み取られた、または [`ZipEntryWriter::finish`](#zipentrywriter_finish) 時に記録されたエントリのメタデータです。すべてのフィールドが非公開のため、下記 13 メソッド経由で参照します。

* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`

### `ZipEntryReader`

```rust
pub struct ZipEntryReader<'a> { /* 内部フィールド非公開 */ }
```

[`ZipArchive::open_entry`](../ZipArchive.md#open_entry) / [`open_entry_by_name`](../ZipArchive.md#open_entry_by_name) が返す、圧縮データの展開および CRC-32・非圧縮サイズ検証付きストリームリーダーです。固有メソッドは持たず、[`Read`](../../System.IO/types/Read.md) トレイト経由で読み取ります。

* **実装トレイト：** [`Read`](../../System.IO/types/Read.md)

### `ZipEntryWriter`

```rust
pub struct ZipEntryWriter<'a, S: Write + Seek> { /* 内部フィールド非公開 */ }
```

[`ZipArchive::create_entry`](../ZipArchive.md#create_entry) が返す、圧縮および CRC-32 計算付きのストリームライターです。[`Write`](../../System.IO/types/Write.md) トレイト経由で本文を書き込み、最後に必ず [`finish`](#zipentrywriter_finish) を呼び出してヘッダ・ZIP64 昇格を確定させます。

* **実装トレイト：** [`Write`](../../System.IO/types/Write.md)（`S: Write + Seek`）、`Drop`（`S: Write + Seek`）
* **未完了ドロップ時の挙動：** `finish()` を呼ばずに破棄された場合、`Drop` 実装は下位ストリームをエントリの Local File Header 先頭へシークして戻し（シーク失敗は無視）、親 `ZipArchive` のアクティブライターロックを解除します。

---

## 実装トレイト一覧

| 型 | トレイト | 条件 | 備考 |
| :--- | :--- | :--- | :--- |
| `ZipArchiveEntryMeta` | `Clone`, `Debug`, `PartialEq`, `Eq` | 無条件 | メタデータ値の複製・デバッグ表示・全フィールド等価比較 |
| `ZipEntryReader<'a>` | [`Read`](../../System.IO/types/Read.md) | 無条件 | `read`（およびデフォルト `read_exact`, `read_to_end`, `read_to_string`, `take`） |
| `ZipEntryWriter<'a, S>` | [`Write`](../../System.IO/types/Write.md) | `S: Write + Seek` | `write`, `flush`（およびデフォルト `write_all`） |
| `ZipEntryWriter<'a, S>` | `Drop` | `S: Write + Seek` | 未 `finish()` 時は LFH 先頭へシークしてロック解除 |

---

## メソッド・利用項目一覧

### `ZipArchiveEntryMeta`（全 13 メソッド）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `name` | `Name`（フルパス） | `&str` | 無変換（`Preserve`）のエントリ名を返します | [例](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_name) |
| `composed_name` | 独自拡張 | `String` | 結合濁点・結合半濁点のみを NFC 合成した名前を返します | [例](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_composed_name) |
| `full_name` | `FullName` | `&str` | 完全パス文字列を返します（`name()` と同一） | [例](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_full_name) |
| `comment` | `Comment` | `&str` | エントリに付与されたコメント文字列を返します | [例](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_comment) |
| `compressed_length` | `CompressedLength` | `u64` | 圧縮後のバイトサイズを返します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_compressed_length) |
| `length` | `Length` | `u64` | 展開後の非圧縮バイトサイズを返します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_length) |
| `crc32` | `Crc32` | `u32` | 非圧縮データの CRC-32 チェックサムを返します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_crc32) |
| `compression_method` | 独自拡張 | `u16` | 16 bit 圧縮方式コード（`0` / `8` / `93` 等）を返します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_compression_method) |
| `last_write_time` | `LastWriteTime` | `Option<UtcDateTime>` | 最終更新時刻（UTC）を返します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_last_write_time) |
| `external_attributes` | `ExternalAttributes` | `u32` | 外部ファイル属性（DOS / Unix モード）を返します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_external_attributes) |
| `is_directory` | 独自拡張 | `bool` | ディレクトリエントリかを判定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_is_directory) |
| `is_encrypted` | `IsEncrypted` | `bool` | 暗号化フラグまたは AES Method 99 を持つかを返します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_is_encrypted) |
| `host_os` | 独自拡張 | `u8` | 作成元ホスト OS 識別子（`version_made_by >> 8`）を返します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_host_os) |

### `ZipEntryReader<'a>` / `ZipEntryWriter<'a, S>`

| 項目 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `ZipEntryReader<'a>`（`Read` 実装） | `ZipArchiveEntry.Open()` | [`IoResult<usize>`](../../System.IO/types/IoError.md) | 展開・CRC-32 / サイズ検証付きの読み取りストリーム利用方法 | [例](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#zipentryreader_usage) |
| `ZipEntryWriter::finish` | `Stream.Dispose()`（確定） | `CompressionResult<()>` | 圧縮終端・CRC-32・サイズ・必要時の単一パス ZIP64 ヘッダを確定します | [例](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#zipentrywriter_finish) |

---

## メソッド詳細

### ziparchiveentrymeta_name
[コード例を見る](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_name)

```rust
pub fn name(&self) -> &str
```

アーカイブ内の相対パス（エントリ名）を Unicode 正規化を行わない無変換状態（`Preserve`）で返します。[`ZipArchive::get_entry`](../ZipArchive.md#get_entry)・[`open_entry_by_name`](../ZipArchive.md#open_entry_by_name)・[`delete_entry`](../ZipArchive.md#delete_entry) の検索キーとして使われる文字列です。

* **引数：** なし
* **戻り値：** エントリ名スライス `&str`

### ziparchiveentrymeta_composed_name
[コード例を見る](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_composed_name)

```rust
pub fn composed_name(&self) -> String
```

エントリ名に含まれる結合濁点（`U+3099`）および結合半濁点（`U+309A`）のみを基底文字と NFC 合成した新しい文字列を返します。単独の濁点 `゛`（`U+309B`）・半濁点 `゜`（`U+309C`）および半角カナ濁点 `ﾞ`（`U+FF9E`）・半濁点 `ﾟ`（`U+FF9F`）は変換されずそのまま保持されます。

* **引数：** なし
* **戻り値：** 結合濁点・半濁点を合成した `String`

### ziparchiveentrymeta_full_name
[コード例を見る](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_full_name)

```rust
pub fn full_name(&self) -> &str
```

アーカイブ内の完全パス文字列を返します。実装上は [`name`](#ziparchiveentrymeta_name) と同一の文字列スライスを返します。

* **引数：** なし
* **戻り値：** 完全パス文字列スライス `&str`

### ziparchiveentrymeta_comment
[コード例を見る](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_comment)

```rust
pub fn comment(&self) -> &str
```

エントリの Central Directory レコードに付与されている復号済みコメント文字列を返します。コメント未設定時は空文字列 `""` を返します。

* **引数：** なし
* **戻り値：** コメント文字列スライス `&str`

### ziparchiveentrymeta_compressed_length
[コード例を見る](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_compressed_length)

```rust
pub const fn compressed_length(&self) -> u64
```

アーカイブ内に格納されている圧縮データのバイトサイズを返します。ZIP64 拡張フィールドから解決された 64 ビット値を保持します。

* **引数：** なし
* **戻り値：** 圧縮後バイトサイズ `u64`

### ziparchiveentrymeta_length
[コード例を見る](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_length)

```rust
pub const fn length(&self) -> u64
```

展開後の非圧縮データのバイトサイズを返します。ZIP64 拡張フィールドから解決された 64 ビット値を保持します。

* **引数：** なし
* **戻り値：** 非圧縮バイトサイズ `u64`

### ziparchiveentrymeta_crc32
[コード例を見る](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_crc32)

```rust
pub const fn crc32(&self) -> u32
```

非圧縮データに対して計算された IEEE 802.3 CRC-32 チェックサム値を返します。

* **引数：** なし
* **戻り値：** CRC-32 値 `u32`

### ziparchiveentrymeta_compression_method
[コード例を見る](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_compression_method)

```rust
pub const fn compression_method(&self) -> u16
```

ZIP ヘッダに記録された 16 ビット圧縮方式コードを返します（例：`0` = `Stored`、`8` = `Deflate`、`93` = `Zstandard`、`99` = WinZip AES 暗号化）。

* **引数：** なし
* **戻り値：** 圧縮方式コード `u16`

### ziparchiveentrymeta_last_write_time
[コード例を見る](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_last_write_time)

```rust
pub const fn last_write_time(&self) -> Option<UtcDateTime>
```

エントリの最終更新時刻を UTC の [`UtcDateTime`](../../System/UtcDateTime.md) として返します。読み取り時は NTFS Extra Field（`0x000A` サブタグ `0x0001`）→ Extended Timestamp（`0x5455` `mtime`）→ MS-DOS 日時（UTC 扱い）の優先順で解決され、いずれの有効値もない場合（MS-DOS 日付・時刻がともに `0` 等）は `None` を返します。

* **引数：** なし
* **戻り値：** 有効な更新時刻があれば `Some(UtcDateTime)`、なければ `None`

### ziparchiveentrymeta_external_attributes
[コード例を見る](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_external_attributes)

```rust
pub const fn external_attributes(&self) -> u32
```

Central Directory に記録された 32 ビットの外部ファイル属性を返します（慣例として下位 16 bit に MS-DOS 属性、上位 16 bit に Unix パーミッション・ファイル種別モードが格納されます）。

* **引数：** なし
* **戻り値：** 外部ファイル属性 `u32`

### ziparchiveentrymeta_is_directory
[コード例を見る](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_is_directory)

```rust
pub const fn is_directory(&self) -> bool
```

このエントリがディレクトリエントリかどうかを返します。読み取り時は以下の優先順で判定されます。

1. エントリ名が `/` または `\` で終わる場合：`true`
2. `host_os` が `3`（Unix）または `19`（Darwin/macOS）かつ上位 16 bit が非 `0` の場合：`((external_attributes >> 16) & 0xF000) == 0x4000`
3. 上記以外：`(external_attributes & 0x10) != 0`（MS-DOS ディレクトリ属性）

* **引数：** なし
* **戻り値：** ディレクトリエントリの場合は `true`

### ziparchiveentrymeta_is_encrypted
[コード例を見る](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_is_encrypted)

```rust
pub const fn is_encrypted(&self) -> bool
```

エントリが暗号化フラグ（General Purpose Bit Flag の Bit 0 `0x0001` または Strong Encryption の Bit 6 `0x0040`）あるいは WinZip AES 圧縮方式コード（`99`）を持つかどうかを返します。`true` を返すエントリは [`ZipArchive::open_entry`](../ZipArchive.md#open_entry) 等で `CompressionErrorKind::UnsupportedFeature` として拒否されます。

* **引数：** なし
* **戻り値：** 暗号化されている場合は `true`

### ziparchiveentrymeta_host_os
[コード例を見る](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_host_os)

```rust
pub const fn host_os(&self) -> u8
```

`version_made_by >> 8` から取り出された作成元ホスト OS 識別子を返します（例：`0` = MS-DOS / Windows、`3` = Unix、`19` = Darwin/macOS）。

* **引数：** なし
* **戻り値：** ホスト OS 識別子 `u8`

### zipentryreader_usage
[コード例を見る](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#zipentryreader_usage)

```rust
impl Read for ZipEntryReader<'_> {
    fn read(&mut self, buf: &mut [u8]) -> IoResult<usize>;
}
```

`ZipEntryReader<'a>` は固有メソッドを持たず、[`Read`](../../System.IO/types/Read.md) トレイト（`read` およびデフォルト実装 `read_exact`, `read_to_end`, `read_to_string`, `take`）を通じて展開済みデータを読み取ります。

* **境界・検証挙動：**
  * 空バッファ `buf.is_empty()` が渡された場合は即座に `Ok(0)` を返します。
  * 下位ストリームが `IoErrorKind::Interrupted` を返した場合は自動的にリトライします。
  * 圧縮方式 `Deflate` / `Zstd` の内部入力バッファは初期 `8 KiB` から必要に応じて倍増し、上限 `1 MiB` を超過した場合は `IoErrorKind::InvalidData` を返します。
  * 展開中に非圧縮サイズがヘッダ記載値を超過した場合、または終端到達時の展開サイズ・CRC-32 がヘッダ値と一致しない場合は `IoErrorKind::InvalidData` を返します。
  * 圧縮データや Stored データの途中で入力終端（EOF）に達した場合は `IoErrorKind::UnexpectedEof` を返します。
  * 下位リーダーがバッファ長を超える読み取りバイト数を返した場合は `IoErrorKind::InvalidData` を返します。

### zipentrywriter_finish
[コード例を見る](../../../examples/System.IO.Compression/types/ZipArchiveEntryMeta.md#zipentrywriter_finish)

```rust
pub fn finish(mut self) -> CompressionResult<()>
```

[`Write`](../../System.IO/types/Write.md) 経由で書き込まれたデータを `FlushMode::Finish` で終端化し、CRC-32・圧縮サイズ・非圧縮サイズを確定させます。非圧縮サイズまたは圧縮後サイズが `0xFFFF_FFFF`（`4 GiB - 1`）以上となった場合は、LFH 作成時に確保した 20 バイト予約領域を正式な ZIP64 Extra Field（タグ `0x0001`・16 バイト）へ単一パスで差し替え、`version_needed = 45` に昇格させます。完了後は親 `ZipArchive` にメタデータと Central Directory 生レコードを登録し、アクティブライターロックを解除します。

* **引数：** なし（`self` を消費）
* **戻り値：** 確定に成功した場合は `Ok(())`
* **エラー条件：**
  * データ終端オフセットが `u64` をオーバーフローした場合：`CompressionErrorKind::CorruptData`
  * 圧縮エンコーダ終端処理またはストリームのシーク・書き込み失敗：下位 I/O 由来のエラー
* **`Write` 実装の補足：**
  * `write` は空スライスに対して即座に `Ok(0)` を返します。非空スライスは CRC-32 更新と圧縮・書き込みを行い、成功時は `Ok(buf.len())` を返します。完了済みライターへの書き込みは `IoErrorKind::InvalidInput` となります。
  * `flush` は親 `ZipArchive` が保持する下位ストリームの `flush()` へ委譲します。
