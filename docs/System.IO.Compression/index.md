[仕様トップ](../index.md) > System.IO.Compression ｜ [この名前空間のコード例一覧へ](../../examples/System.IO.Compression/index.md)

# System.IO.Compression

`dotrs::System::IO::Compression` は、RFC 1951 生 Deflate（`DeflateStream`）、RFC 1950 ZLib（`ZLibStream`）、RFC 1952 GZip（`GZipStream`）、RFC 8878 Zstandard（`ZstandardStream` / `ZstdDictionary`）、ZIP / ZIP64 アーカイブ（`ZipArchive` / `ZipFile`）、および HTTP `Content-Encoding` 自動展開アダプタ（`HttpCompression`）を Pure Safe Rust（外部クレート依存ゼロ・`#![no_std]` + `alloc`）で提供する名前空間です。

* **必要な Cargo Feature：** `compression`
  * `dotrs` クレートの `default` および `offline` プロファイルでは最初から有効化されています。
  * `default-features = false` で利用する場合は `features = ["compression"]` を指定してください。この Feature を有効にすると、`encoding`・`fs` および全 6 コーデックサブ Feature（`deflate`, `gzip`, `zip`, `tar`, `zstd`, `encoding`）が自動的に有効になります。
  * [`HttpCompression`](./HttpCompression.md)（`GZipContentDecoder`, `ZLibContentDecoder`, `DeflateContentDecoder`, `ZstandardContentDecoder`, `HttpClientBuilderCompressionExt`, `register_all_decoders`）のみ **`compression` と `net` の併用が必要**です（`net` を含まない `offline` 構成では非公開です）。
* **prelude 再公開：** `dotrs::prelude` には収録されていません。必ず `use dotrs::System::IO::Compression::*;` 等で明示インポートしてください。

> [!NOTE]
> * **補助型・オプション型・低レベルコーデック：** エラー型（`CompressionError`, `CompressionErrorKind`, `CompressionResult`）、基本オプション（`CompressionMode`, `CompressionLevel`, `FlushMode`）、展開セキュリティ設定（`ExtractOptions`, `FilenameEncoding`, `UnicodeNameNormalization`, `SymlinkPolicy`, `ArchiveQuota`）、チェックサム・ヘッダ・低レベル Sans-I/O コーデック（`Adler32`, `DeflateEncoder`/`Decoder`, `ZLibEncoder`/`Decoder`, `GZipHeader`, `GZipEncoder`/`Decoder`, `ZstdEncoder`/`Decoder`, `ZstdEncoderOptions`, `ZstdDecoderOptions`, `ZstdDictTrainOptions`）、および ZIP 関連補助型（`ZipArchiveMode`, `ZipCompressionMethod`, `ZipOpenOptions`, `ZipEntryOptions`, `ZipTextEncoding`, `ZipArchiveEntryMeta`, `ZipEntryReader`, `ZipEntryWriter`）は、各主役ページ内のリンク先から参照できます。
> * **関連名前空間：** `compression` Feature 有効時は、POSIX TAR / USTAR / PAX アーカイブを扱う別名前空間 [`System.Formats.Tar`](../System.Formats.Tar/index.md) も同時に利用できます。また非暗号チェックサム（`Crc32`, `XxHash64`）は [`System.IO.Hashing`](../System.IO.Hashing/index.md) に配置しています。

## 収録型一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [DeflateStream](./DeflateStream.md) | `dotrs::System::IO::Compression::{DeflateStream<S>, deflate_compress, deflate_decompress}` | `System.IO.Compression.DeflateStream` | `compression` | RFC 1951 生 Deflate 同期・非同期ストリームおよび一括圧縮・展開関数 |
| [ZLibStream](./ZLibStream.md) | `dotrs::System::IO::Compression::{ZLibStream<S>, zlib_compress, zlib_decompress}` | `System.IO.Compression.ZLibStream` | `compression` | RFC 1950 ZLib コンテナ同期・非同期ストリーム（`FDICT` 辞書展開・Adler-32 参照対応）および一括関数 |
| [GZipStream](./GZipStream.md) | `dotrs::System::IO::Compression::{GZipStream<S>, gzip_compress, gzip_decompress}` | `System.IO.Compression.GZipStream` | `compression` | RFC 1952 GZip コンテナ同期・非同期ストリーム（マルチメンバー・ヘッダ操作・CRC-32/ISIZE 検証対応）および一括関数 |
| [ZstandardStream](./ZstandardStream.md) | `dotrs::System::IO::Compression::{ZstandardStream<S>, zstd_compress*, zstd_decompress*}` | `System.IO.Compression.ZstandardStream` | `compression` | RFC 8878 Zstandard 同期・非同期ストリーム（レベル 1〜22・辞書対応・xxHash64 検証）および一括関数 |
| [ZstdDictionary](./ZstdDictionary.md) | `dotrs::System::IO::Compression::{ZstdDictionary, ZSTD_DICT_MAGIC}` | なし（dotrs 独自拡張） | `compression` | RFC 8878 §5 フォーマット済み辞書および Raw 辞書の解析・FastCover 学習・直列化 |
| [ZipArchive](./ZipArchive.md) | `dotrs::System::IO::Compression::ZipArchive<S>` | `System.IO.Compression.ZipArchive` | `compression` | Stored / Deflate / Zstandard（Method 93）・ZIP64 自動昇格・5 段階日本語復元・Zip Slip 防御対応アーカイブ |
| [ZipFile](./ZipFile.md) | `dotrs::System::IO::Compression::ZipFile` | `System.IO.Compression.ZipFile` | `compression` | ディレクトリと ZIP ファイルの同期・非同期・キャンセル対応一括作成／安全展開ユーティリティ |
| [HttpCompression](./HttpCompression.md) | `dotrs::System::IO::Compression::{GZipContentDecoder, ZLibContentDecoder, DeflateContentDecoder, ZstandardContentDecoder, HttpClientBuilderCompressionExt, register_all_decoders}` | `System.Net.DecompressionMethods` 相当（dotrs 拡張） | `compression` かつ `net` | `HttpClient` 自動展開用 `ContentDecoder` 標準 4 実装および `"gzip"` / `"deflate"` / `"zstd"` 一括登録 API |
