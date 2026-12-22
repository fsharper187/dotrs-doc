[仕様トップ](../index.md) > [System.Formats.Tar](./index.md) > TarFile ｜ [このクラスのコード例一覧へ](../../examples/System.Formats.Tar/TarFile.md)

# TarFile

ディスク上のディレクトリツリーと TAR / `.tar.gz`（`.tgz`）/ `.tar.zst`（`.tzst`）アーカイブファイルを相互変換する高水準ユーティリティ型 `TarFile` です。同期・非同期（`Task::run` ベース）・キャンセルトークン対応の計 8 メソッドを提供し、マジックナンバー自動判別・Zip Slip / シンボリックリンク踏台遮断・展開爆弾クォータ・単一パス遡及 NFD 正規化・失敗時ロールバック清掃を標準で組み込んでいます。

* **名前空間：** `dotrs::System::Formats::Tar::TarFile`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Formats.Tar.TarFile`（GZip / Zstandard 統合・`ExtractOptions`・`TarCreateOptions` は dotrs 独自拡張）
* **必要な Cargo Feature：** `compression`（`dotrs` 経由で `tar`・`gzip`・`zstd`・`fs`・`encoding` がすべて自動有効。`dotrs-compression` 単体利用時は `tar` が必須で、GZip / Zstandard 形式の利用にはそれぞれ `gzip` / `zstd` が必要）

```rust
pub struct TarFile;
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **GZip / Zstandard の標準統合：** `.NET 11` の `TarFile` は無圧縮 TAR のみを扱い圧縮には呼び出し側で `GZipStream` を重ねる必要がありますが、`dotrs` の `TarFile` は作成時に `TarCompression::Auto`（既定）で出力拡張子（`.tar.gz` / `.tgz` → GZip、`.tar.zst` / `.tzst` → Zstandard、それ以外 → 無圧縮；ASCII 大文字小文字非区別）を自動判定し、展開時は**拡張子に依存せず**先頭最大 4 バイトのマジックナンバー（GZip：`0x1F 0x8B`、Zstandard：フレーム `0xFD2F_B528` またはスキップ可能フレーム `0x184D_2A50..=0x184D_2A5F`、その他：無圧縮）で自動判別します。
> * **ストリーム版オーバーロードの分離：** `.NET 11` の `CreateFromDirectory(dir, Stream)` や `ExtractToDirectory(Stream, dir)` に相当するストリーム直接操作は、[`TarWriter`](./TarWriter.md) / [`TarReader`](./TarReader.md) と GZip / Zstandard ストリームを組み合わせて実現します。
> * **作成時の安全性・属性処理・失敗時クリーンアップ：**
>   * 空パス、または `source_dir` が通常ディレクトリでない場合（`follow_symlinks == false` 時のシンボリックリンクを含む）は `CompressionErrorKind::InvalidParameter` を返します。出力先ファイルの親ディレクトリは必要に応じて `Directory::create_all` で自動作成されます。
>   * 既定オプション（`TarCreateOptions::new()`）は `compression = Auto`、`level = CompressionLevel::Optimal`、`format = TarFormat::Pax`、`include_base_dir = false`、`follow_symlinks = false` です。`follow_symlinks == false` の場合、走査中に見つかったシンボリックリンクはスキップされます。
>   * ディレクトリエントリ（基準ディレクトリおよびサブディレクトリ）は末尾 `/` 付き・モード `0o755`・更新日時 `meta.modified()` で記録され、通常ファイルは読み取り専用なら `0o444`・通常なら `0o644`・更新日時 `meta.modified()` で `TarWriter::write_entry_from_reader` により逐次転送されます（読み取り時の `IoErrorKind::Interrupted` リトライとキャンセル確認を内部実施）。
>   * 正常終了時は圧縮ストリームを含め `finish()` と `sync_all()` が実行されます。途中エラーまたはキャンセル時は出力アーカイブが `File::delete` で自動削除されます（同パスに既存ファイルがあった場合も削除対象となる点に注意してください）。
> * **展開時の多層セキュリティ防御：**
>   1. 展開先ルートディレクトリがシンボリックリンクまたは非ディレクトリなら `CompressionErrorKind::UnsafePath`（未存在時は `Directory::create_all` で作成）。
>   2. アーカイブ内の `SymbolicLink` / `HardLink` エントリは `ExtractOptions::symlink_policy` に従い `Reject`（既定：`UnsafePath`）または `Ignore`（スキップ）。`Fifo` / `CharacterDevice` / `BlockDevice` / `Other(_)` などの特殊エントリは `UnsupportedFeature` で拒否。
>   3. `ExtractOptions::unicode_normalization` に従い結合濁点・半濁点（`U+3099` / `U+309A`）を正規化。既定の `Auto` では Windows 環境または `TarReader::is_macos_origin()` が `true` のときに NFC 合成します。さらに非 Windows 環境の `Auto` モードでは、既に展開された NFD 名のディレクトリ・ファイルより**後**に `com.apple.*` PAX 属性や `._*` / `.DS_Store` / `__MACOSX` が現れた場合、深い階層から順に安全検証付きで NFC 名へリネームする**単一パス遡及 NFD 合成**を実行します（読み取り専用属性も保持）。
>   4. 空パス・NUL / 制御文字・先頭 `/` または `\`・UNC・ドライブレター・`..`・Windows 予約デバイス名（`CON` / `PRN` / `AUX` / `NUL` / `COM1`–`COM9` / `LPT1`–`LPT9`）を `UnsafePath` で拒否し、セパレータを `/` へ正規化。
>   5. 展開先ルート・全中間親ディレクトリ・既存末尾要素がシンボリックリンクでないことを 1 段ずつ検証（親シンボリックリンク踏台遮断）。
>   6. `ArchiveQuota`（既定：最大 `100,000` 件・単体 `4 GiB`・合計 `16 GiB`・圧縮率 `1,000` 倍）に加え、`TarReadOptions::max_entry_bytes` にも `max_entry_size` を連携してメモリ確保前に制限します。圧縮率検査は GZip / Zstandard 圧縮アーカイブに対して、単体展開サイズが `64 KiB` 超かつ圧縮ファイル長 `> 0` のときに実行されます（無圧縮 `.tar` ではスキップ）。
> * **上書き・属性復元・失敗時ロールバック：** 展開先に既存ファイルがあり `overwrite == false`（既定）の場合は `CompressionErrorKind::Io` を返します（既存要素がシンボリックリンク、またはファイル／ディレクトリ種別不一致の場合は `overwrite` にかかわらず `UnsafePath`）。`overwrite == true` 時は読み取り専用解除後に上書きします。ファイルは `16 KiB` チャンクでクォータ・キャンセルを確認しながら書き出され、`sync_all()` 後に `preserve_modified_time`（既定 `true`）に応じて更新日時、`preserve_readonly`（既定 `false`）かつ `(entry.mode() & 0o222) == 0` のときに読み取り専用属性を復元します。遡及 NFD リネーム時に合成先ディレクトリが既存（非 Symlink）なら旧ディレクトリを削除してパス追跡を更新し、合成先ファイルが既存の場合は `overwrite` の値に従い上書きまたは `Io` エラーとします。途中エラー・キャンセル時はその呼び出し中に作成／上書き開始したファイルを逆順に読み取り専用解除のうえ `File::delete` で削除します（作成済みディレクトリは残る場合があります）。
> * **非同期実行とキャンセル変換：** `*_async` メソッドはパス文字列を複製し、`Task::run` でワーカースレッド上にて実行します。[`CancellationToken`](../System.Threading/types/CancellationToken.md) によるキャンセル時は `OperationCanceledError` → `IoError` → `CompressionError`（`kind() == CompressionErrorKind::Io`）として返却されます。

---

## 実装トレイト一覧

`TarFile` は静的関連関数のみを提供するユニット構造体であり、標準トレイトの明示実装・導出はありません。

---

## メソッド一覧

`TarFile` が提供する公開メソッド（全 8 件）です。

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create_from_directory` | `CreateFromDirectory(src, dst, includeBase)` 相当 | `CompressionResult<()>` | 拡張子自動判定・既定オプションでディレクトリからアーカイブ作成 | [例](../../examples/System.Formats.Tar/TarFile.md#create_from_directory) |
| `create_from_directory_with_options` | `CreateFromDirectory(src, dst, includeBase)` 拡張 | `CompressionResult<()>` | 圧縮形式・レベル・TAR 形式・ベース階層等を指定して作成 | [例](../../examples/System.Formats.Tar/TarFile.md#create_from_directory_with_options) |
| `extract_to_directory` | `ExtractToDirectory(src, dst, overwrite)` 相当 | `CompressionResult<()>` | マジックナンバー自動判別・安全既定オプションで展開 | [例](../../examples/System.Formats.Tar/TarFile.md#extract_to_directory) |
| `extract_to_directory_with_options` | `ExtractToDirectory(src, dst, overwrite)` 拡張 | `CompressionResult<()>` | 上書き・正規化・文字コード・Symlink・クォータ等を指定して展開 | [例](../../examples/System.Formats.Tar/TarFile.md#extract_to_directory_with_options) |
| `create_from_directory_async` | `CreateFromDirectoryAsync(src, dst, ...)` 相当 | `CompressionResult<()>`（`async`） | 既定オプションで非同期アーカイブ作成 | [例](../../examples/System.Formats.Tar/TarFile.md#create_from_directory_async) |
| `create_from_directory_with_token_async` | `CreateFromDirectoryAsync(..., ct)` 拡張 | `CompressionResult<()>`（`async`） | オプション・キャンセルトークン付きで非同期アーカイブ作成 | [例](../../examples/System.Formats.Tar/TarFile.md#create_from_directory_with_token_async) |
| `extract_to_directory_async` | `ExtractToDirectoryAsync(src, dst, ...)` 相当 | `CompressionResult<()>`（`async`） | 安全既定オプションで非同期アーカイブ展開 | [例](../../examples/System.Formats.Tar/TarFile.md#extract_to_directory_async) |
| `extract_to_directory_with_token_async` | `ExtractToDirectoryAsync(..., ct)` 拡張 | `CompressionResult<()>`（`async`） | オプション・キャンセルトークン付きで非同期アーカイブ展開 | [例](../../examples/System.Formats.Tar/TarFile.md#extract_to_directory_with_token_async) |

---

## メソッド詳細

### create_from_directory
[コード例を見る](../../examples/System.Formats.Tar/TarFile.md#create_from_directory)

```rust
pub fn create_from_directory(
    source_dir: impl AsPath,
    destination_archive: impl AsPath,
) -> CompressionResult<()>
```

既定の `TarCreateOptions::new()`（`TarCompression::Auto`・[`CompressionLevel::Optimal`](../System.IO.Compression/types/CompressionOptions.md#compressionlevel)・`TarFormat::Pax`・ベースディレクトリ除外・シンボリックリンク非追従）を用いて `source_dir` 配下から `destination_archive` を作成します。出力ファイルの拡張子に応じて無圧縮 TAR / GZip（`.tar.gz`, `.tgz`）/ Zstandard（`.tar.zst`, `.tzst`）が自動選択されます。

* **引数：**
  * `source_dir: impl AsPath` — 圧縮元ディレクトリパス（[`AsPath`](../System.IO/types/AsPath.md)）
  * `destination_archive: impl AsPath` — 出力先アーカイブファイルパス（[`AsPath`](../System.IO/types/AsPath.md)）
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * パスが空文字列、または `source_dir` が非ディレクトリ・シンボリックリンク：`CompressionErrorKind::InvalidParameter`
  * 対応する `gzip` / `zstd` フィーチャが無効な拡張子を指定した場合：`CompressionErrorKind::UnsupportedFeature`
  * ファイル走査・読み書き・作成エラー：[`CompressionError`](../System.IO.Compression/types/CompressionError.md#compressionerror)（途中失敗時は出力ファイルを自動削除）

### create_from_directory_with_options
[コード例を見る](../../examples/System.Formats.Tar/TarFile.md#create_from_directory_with_options)

```rust
pub fn create_from_directory_with_options(
    source_dir: impl AsPath,
    destination_archive: impl AsPath,
    options: TarCreateOptions,
) -> CompressionResult<()>
```

圧縮方式・圧縮レベル・TAR ヘッダ形式・基準ディレクトリ名の有無・シンボリックリンク追従可否を `TarCreateOptions` で指定し、ディレクトリからアーカイブを作成します。

* **引数：**
  * `source_dir: impl AsPath` — 圧縮元ディレクトリパス
  * `destination_archive: impl AsPath` — 出力先アーカイブファイルパス
  * `options: TarCreateOptions` — `compression`（`TarCompression`）・`level`（[`CompressionLevel`](../System.IO.Compression/types/CompressionOptions.md#compressionlevel)）・`format`（`TarFormat`）・`include_base_dir`・`follow_symlinks` を指定する設定値
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * [`create_from_directory`](#create_from_directory) の全エラー条件に加え、`options.format` が `TarFormat::Ustar` の場合は非 ASCII / パス長 / 負またはサブ秒時刻 / UID・GID 上限違反で `CompressionErrorKind::InvalidParameter` が返ります。

### extract_to_directory
[コード例を見る](../../examples/System.Formats.Tar/TarFile.md#extract_to_directory)

```rust
pub fn extract_to_directory(
    source_archive: impl AsPath,
    destination_dir: impl AsPath,
) -> CompressionResult<()>
```

安全既定の [`ExtractOptions::new()`](../System.IO.Compression/types/ExtractOptions.md)（上書き禁止・NFD `Auto` 正規化・文字コード `Auto` 判定・`GlyphStyle::Standard`・`SymlinkPolicy::Reject`・更新日時復元あり・読み取り専用復元なし・既定 `ArchiveQuota`）およびマジックナンバー自動判別を用いて `source_archive` を `destination_dir` へ展開します。

* **引数：**
  * `source_archive: impl AsPath` — 展開元アーカイブファイルパス（拡張子は `.tar` / `.tar.gz` / `.tar.zst` 以外でも内容から自動判別）
  * `destination_dir: impl AsPath` — 展開先ディレクトリパス
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * パスが空文字列：`CompressionErrorKind::InvalidParameter`
  * 展開先ルート・中間親ディレクトリ・既存末尾要素のシンボリックリンク検出、種別不一致、Zip Slip / 予約デバイス名 / 絶対パス、アーカイブ内リンクエントリ（`Reject` 時）：`CompressionErrorKind::UnsafePath`
  * 必要な `gzip` / `zstd` フィーチャ無効、または FIFO / デバイス等の特殊 TAR エントリ：`CompressionErrorKind::UnsupportedFeature`
  * エントリ数・単体サイズ・合計サイズ・圧縮率の上限超過：`CompressionErrorKind::QuotaExceeded`
  * 破損ヘッダ・TAR チェックサム不一致・途中 EOF：`CorruptData` / `UnexpectedEof`（GZip / Zstandard 圧縮層のチェックサム不一致時は `ChecksumMismatch`）
  * 既存ファイルがあり上書き禁止時、または下位 I/O エラー：`CompressionErrorKind::Io` ほか（途中失敗時は作成／上書き開始ファイルを逆順削除）

### extract_to_directory_with_options
[コード例を見る](../../examples/System.Formats.Tar/TarFile.md#extract_to_directory_with_options)

```rust
pub fn extract_to_directory_with_options(
    source_archive: impl AsPath,
    destination_dir: impl AsPath,
    options: ExtractOptions,
) -> CompressionResult<()>
```

上書き可否・結合濁点／半濁点正規化・文字コード・異体字スタイル・シンボリックリンク方針・属性復元・展開爆弾クォータを [`ExtractOptions`](../System.IO.Compression/types/ExtractOptions.md) で指定し、`source_archive` を `destination_dir` へ展開します。

* **引数：**
  * `source_archive: impl AsPath` — 展開元アーカイブファイルパス
  * `destination_dir: impl AsPath` — 展開先ディレクトリパス
  * `options: ExtractOptions` — 展開動作およびセキュリティ制限オプション
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** [`extract_to_directory`](#extract_to_directory) と同一です（`options.overwrite == true` 時は既存通常ファイルを上書き可能、`options.symlink_policy == SymlinkPolicy::Ignore` 時はアーカイブ内のシンボリックリンク／ハードリンクをスキップ）。

### create_from_directory_async
[コード例を見る](../../examples/System.Formats.Tar/TarFile.md#create_from_directory_async)

```rust
pub async fn create_from_directory_async(
    source_dir: impl AsPath,
    destination_archive: impl AsPath,
) -> CompressionResult<()>
```

既定の `TarCreateOptions::new()` と `CancellationToken::none()` を用い、`Task::run` 上で非同期にディレクトリから TAR 系アーカイブを作成します。

* **引数：**
  * `source_dir: impl AsPath` — 圧縮元ディレクトリパス
  * `destination_archive: impl AsPath` — 出力先アーカイブファイルパス
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** [`create_from_directory`](#create_from_directory) と同一です。

### create_from_directory_with_token_async
[コード例を見る](../../examples/System.Formats.Tar/TarFile.md#create_from_directory_with_token_async)

```rust
pub async fn create_from_directory_with_token_async(
    source_dir: impl AsPath,
    destination_archive: impl AsPath,
    options: TarCreateOptions,
    token: &CancellationToken,
) -> CompressionResult<()>
```

`TarCreateOptions` と [`CancellationToken`](../System.Threading/types/CancellationToken.md) を指定し、`Task::run` 上で非同期にアーカイブを作成します。ディレクトリ走査前後および各ファイル読み取りチャンクごとにキャンセル状態が監視され、キャンセル要求時は作成途中ファイルを削除したうえで中断します。

* **引数：**
  * `source_dir: impl AsPath` — 圧縮元ディレクトリパス
  * `destination_archive: impl AsPath` — 出力先アーカイブファイルパス
  * `options: TarCreateOptions` — アーカイブ作成オプション
  * `token: &CancellationToken` — キャンセル監視用トークン（内部で `clone()` してワーカースレッドへ渡されます）
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** [`create_from_directory_with_options`](#create_from_directory_with_options) に加え、キャンセル時は `CompressionErrorKind::Io` を返します（途中ファイルは自動削除）。

### extract_to_directory_async
[コード例を見る](../../examples/System.Formats.Tar/TarFile.md#extract_to_directory_async)

```rust
pub async fn extract_to_directory_async(
    source_archive: impl AsPath,
    destination_dir: impl AsPath,
) -> CompressionResult<()>
```

安全既定の [`ExtractOptions::new()`](../System.IO.Compression/types/ExtractOptions.md) と `CancellationToken::none()` を用い、`Task::run` 上で非同期にアーカイブを展開します。

* **引数：**
  * `source_archive: impl AsPath` — 展開元アーカイブファイルパス
  * `destination_dir: impl AsPath` — 展開先ディレクトリパス
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** [`extract_to_directory`](#extract_to_directory) と同一です。

### extract_to_directory_with_token_async
[コード例を見る](../../examples/System.Formats.Tar/TarFile.md#extract_to_directory_with_token_async)

```rust
pub async fn extract_to_directory_with_token_async(
    source_archive: impl AsPath,
    destination_dir: impl AsPath,
    options: ExtractOptions,
    token: &CancellationToken,
) -> CompressionResult<()>
```

[`ExtractOptions`](../System.IO.Compression/types/ExtractOptions.md) と [`CancellationToken`](../System.Threading/types/CancellationToken.md) を指定し、`Task::run` 上で非同期にアーカイブを展開します。各エントリの処理前後および `16 KiB` 書き出しチャンクごとにキャンセル状態が監視され、キャンセル要求時は作成／上書き開始ファイルを逆順削除したうえで中断します。

* **引数：**
  * `source_archive: impl AsPath` — 展開元アーカイブファイルパス
  * `destination_dir: impl AsPath` — 展開先ディレクトリパス
  * `options: ExtractOptions` — 展開・セキュリティ制限オプション
  * `token: &CancellationToken` — キャンセル監視用トークン
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** [`extract_to_directory_with_options`](#extract_to_directory_with_options) に加え、キャンセル時は `CompressionErrorKind::Io` を返します（途中ファイルは逆順削除）。
