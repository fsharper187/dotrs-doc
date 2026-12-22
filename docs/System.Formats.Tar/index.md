[仕様トップ](../index.md) > System.Formats.Tar ｜ [この名前空間のコード例一覧へ](../../examples/System.Formats.Tar/index.md)

# System.Formats.Tar

`dotrs::System::Formats::Tar` は、外部クレート依存ゼロ・`#![no_std]`（`alloc` 使用）・`#![forbid(unsafe_code)]` で実装された POSIX TAR / USTAR / PAX / GNU TAR アーカイブ読み書きおよびディレクトリ一括変換の名前空間です。GZip（`.tar.gz` / `.tgz`）および Zstandard（`.tar.zst` / `.tzst`）と透過的に連携したアーカイブ作成・安全展開を提供します。

* **対応する .NET 11 名前空間：** `System.Formats.Tar`
* **必要な Cargo Feature：** `compression`（`encoding`, `fs`, および `dotrs-compression` の `deflate` / `gzip` / `zip` / `tar` / `zstd` / `encoding` を自動的に有効化します。`default` および `offline` feature に含まれます）
  * `dotrs` を `default-features = false` で利用する場合は、`Cargo.toml` で `features = ["compression"]` を有効にしてください。
  * `dotrs-compression` 単体クレートとして利用する場合は、`tar` feature（必要に応じて `gzip`, `zstd`, `encoding` を併用）を有効にしてください。
* **prelude 再公開：** `dotrs::prelude` には**収録されていません**。利用時は `use dotrs::System::Formats::Tar::*;` または必要な型を明示的にインポートしてください。

> [!NOTE]
> **`System::IO::Compression` との連携および `.NET 11` からの仕様変更・セキュリティ設計**
> * **`.tar.gz` / `.tar.zst` 透過連携：** [`System::IO::Compression`](../System.IO.Compression/index.md) の `GZipStream` および `ZstandardStream` と直接連携し、[`TarFile`](./TarFile.md) での作成時は拡張子（`.tar.gz` / `.tgz` / `.tar.zst` / `.tzst` / `.tar`）から圧縮形式を自動判定します。展開時はファイル拡張子に依存せず、先頭マジックナンバー（GZip: `0x1F 0x8B`、Zstandard フレーム: `0xFD2FB528`、スキッパブルフレーム: `0x184D2A50..=0x184D2A5F`）から自動判別します。
> * **ゼロトラスト展開保護の共通利用：** [`TarFile`](./TarFile.md) の展開保護は [`System::IO::Compression`](../System.IO.Compression/index.md) の [`ExtractOptions`](../System.IO.Compression/types/ExtractOptions.md) および [`ArchiveQuota`](../System.IO.Compression/types/ArchiveQuota.md) を共有し、最大エントリ数・単体展開サイズ・合計展開サイズ・最大圧縮率の上限検査、シンボリックリンク／ハードリンク方針（既定 `Reject`）、パストラバーサルおよび親ディレクトリのシンボリックリンク踏台遮断、ならびに NFD 濁点・半濁点 3 モード正規化を行います。
> * **エラーモデルと Panic-Free 設計：** 例外スローを廃止し、[`System::IO::Compression`](../System.IO.Compression/index.md) と共通の [`CompressionError`](../System.IO.Compression/types/CompressionError.md) / `CompressionErrorKind` / `CompressionResult<T>` による `Result` 伝播を採用しています。
> * **PAX 自動昇格と厳格 USTAR・GNU 拡張読取：** 書き出し時の既定フォーマット `TarFormat::Pax` では、非 ASCII パス・USTAR 長さ制限超過・8 GiB 以上・8 進 7 桁超の UID/GID・負の時刻やサブ秒ナノ秒を含む更新日時・カスタム PAX 属性が存在する場合に自動で `'x'` PAX 拡張ヘッダを先行出力します。読み取り時は PAX `'x'` / `'X'` / `'g'`（拡張ヘッダサイズ上限 1 MiB）および GNU `'L'` / `'K'` 長大名・GNU base-256 符号付き数値フィールドに対応します。

## 収録型一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [TarReader](./TarReader.md) | `dotrs::System::Formats::Tar::TarReader` | `System.Formats.Tar.TarReader` | `compression` | USTAR / PAX / GNU TAR アーカイブの同期・非同期ストリーミング読み取りリーダー |
| [TarWriter](./TarWriter.md) | `dotrs::System::Formats::Tar::TarWriter` | `System.Formats.Tar.TarWriter` | `compression` | PAX（自動 `'x'` 昇格）/ 厳格 USTAR 形式の同期・非同期ストリーミング書き出しライター |
| [TarFile](./TarFile.md) | `dotrs::System::Formats::Tar::TarFile` | `System.Formats.Tar.TarFile` | `compression` | `.tar` / `.tar.gz` / `.tgz` / `.tar.zst` / `.tzst` のディレクトリ作成・安全展開ユーティリティ |
