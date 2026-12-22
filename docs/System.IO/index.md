[仕様トップ](../index.md) > System.IO ｜ [この名前空間のコード例一覧へ](../../examples/System.IO/index.md)

# System.IO

`dotrs::System::IO` は、ストリーム入出力基盤（`Read` / `Write` / `Seek` / `BufRead` / `AsyncRead` / `AsyncWrite`）、インメモリカーソル（`Cursor` / `SliceCursor`）、バッファ付き I/O（`BufReader` / `BufWriter`）、ストリームコピー（`copy` / `copy_async`）、UTF-8 パス操作（`Path` / `PathBuf` / `MAIN_SEPARATOR`）、ファイルおよびディレクトリ操作（`File` / `Directory`）、RAII 一時ファイル・ディレクトリ（`TempFile` / `TempDirectory`）、およびディレクトリ変更監視（`PollingWatcher` / `FileSystemWatcher`）を提供する名前空間です。

* **必要な Cargo Feature：**
  * **常時有効：** `Cursor`, `SliceCursor`, `BufReader`, `BufWriter`, `StreamCopy`（`copy` / `copy_async`）、`Path` / `PathBuf` / `MAIN_SEPARATOR`（論理パス操作のみ）、および入出力トレイト・`IoError` 群
  * **`fs` Feature：** `File`, `Directory`, `TempFile`, `TempDirectory`（別名 `TempDir`）、`PollingWatcher`、および `Path` / `PathBuf` のファイルシステム連携メソッド群（`exists`, `is_file`, `is_dir`, `canonicalize`, `temp_dir`）
  * **`fs-watch` Feature（`fs` を含む）：** `FileSystemWatcher`（OS ネイティブイベント通知によるフォルダ監視）
* **prelude 再公開：** `use dotrs::prelude::*;` により常時 `AsPath`, `AsyncRead`, `AsyncWrite`, `BufRead`, `BufReader`, `BufWriter`, `Cursor`, `IoError`, `IoErrorKind`, `IoResult`, `Path`, `PathBuf`, `Read`, `Seek`, `SeekFrom`, `SliceCursor`, `Write` がインポートされます。`feature = "fs"` 有効時は `Directory`, `File`, `FileMetadata`, `PollingWatcher`, `TempDir`, `TempDirectory`, `TempFile` が、`feature = "fs-watch"` 有効時は `FileSystemWatcher` が追加でインポートされます。

> [!NOTE]
> `MAIN_SEPARATOR` は [`Path`](./Path.md) ページ、`TempDir` エイリアスは [`TempDirectory`](./TempDirectory.md) ページに収録しています。`IoError`, `PathBuf`, `FileMetadata`, `FileType`, `DirEntry`, `FileLockGuard`, `WalkOptions` 等の補助型・オプション型・入出力トレイトは、各主役ページ内のリンク先から参照できます。また非暗号チェックサム（`Crc32`, `XxHash64`）は別名前空間 [`System.IO.Hashing`](../System.IO.Hashing/index.md)、圧縮・ZIP 機能は [`System.IO.Compression`](../System.IO.Compression/index.md)（`compression` Feature）、TAR アーカイブ機能は [`System.Formats.Tar`](../System.Formats.Tar/index.md)（`compression` Feature）に配置しています。

## 収録型一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [Cursor](./Cursor.md) | `dotrs::System::IO::Cursor<T>` | `System.IO.MemoryStream` | なし（常時有効） | メモリ上のバッファに対する同期・非同期読み書きおよびシークカーソル |
| [SliceCursor](./SliceCursor.md) | `dotrs::System::IO::SliceCursor<'a>` | `BinaryPrimitives` + `BinaryReader` 相当 | なし（常時有効） | 寿命 `'a` 付きゼロコピーでエンディアン明示数値・スライスを読み取るカーソル |
| [BufReader](./BufReader.md) | `dotrs::System::IO::BufReader<R>` | `System.IO.BufferedStream`（読み取り側） | なし（常時有効） | 内部 8 KiB バッファと `BufRead`・バッファ内シーク最適化を備えるリーダー |
| [BufWriter](./BufWriter.md) | `dotrs::System::IO::BufWriter<W>` | `System.IO.BufferedStream`（書き込み側） | なし（常時有効） | 内部 8 KiB バッファと `Drop` 時自動フラッシュを備えるライター |
| [StreamCopy](./StreamCopy.md) | `dotrs::System::IO::{copy, copy_async}` | `System.IO.Stream.CopyTo` / `CopyToAsync` | なし（常時有効） | 8 KiB スタックバッファで `Read`/`AsyncRead` から `Write`/`AsyncWrite` へ全量転送する関数群 |
| [Path](./Path.md) | `dotrs::System::IO::{Path<'a>, MAIN_SEPARATOR}` | `System.IO.Path` | なし（FS 連携 5 メソッドのみ `fs`） | UTF-8 ゼロアロケーションのパス解析・結合・正規化・区切り定数 |
| [File](./File.md) | `dotrs::System::IO::File` | `System.IO.File` / `System.IO.FileStream` | `fs` | 同期・非同期ファイルストリーム、一括読み書き、原子的置換、ファイルロック |
| [Directory](./Directory.md) | `dotrs::System::IO::Directory` | `System.IO.Directory` | `fs` | ディレクトリ作成・列挙・非再帰走査・一括コピー・一括削除・容量情報取得 |
| [TempFile](./TempFile.md) | `dotrs::System::IO::TempFile` | なし（`Path.GetTempFileName` の RAII 拡張） | `fs` | スコープ終了時に自動削除される RAII 一時ファイル（原子的確定 `persist` 対応） |
| [TempDirectory](./TempDirectory.md) | `dotrs::System::IO::{TempDirectory, TempDir}` | `Directory.CreateTempSubdirectory`（RAII 拡張） | `fs` | スコープ終了時に配下ごと自動削除される RAII 一時ディレクトリ（別名 `TempDir` 含む） |
| [PollingWatcher](./PollingWatcher.md) | `dotrs::System::IO::PollingWatcher` | `System.IO.FileSystemWatcher`（ポーリング版） | `fs` | スナップショット差分で作成・更新・削除・リネームを検出するクロスプラットフォーム監視器 |
| [FileSystemWatcher](./FileSystemWatcher.md) | `dotrs::System::IO::FileSystemWatcher` | `System.IO.FileSystemWatcher`（ネイティブ版） | `fs-watch`（`fs` 含む） | OS ネイティブ通知 API による低遅延ファイルシステム変更監視器 |
