[仕様トップ](../index.md) > [System.IO.Compression](./index.md) > ZipFile ｜ [このクラスのコード例一覧へ](../../examples/System.IO.Compression/ZipFile.md)

# ZipFile

ディスク上のディレクトリツリーと ZIP アーカイブファイルを相互変換する高水準ユーティリティ型 `ZipFile` です。同期・非同期（`Task::run` ベース）・キャンセルトークン対応の計 8 メソッドを提供し、Zip Slip・シンボリックリンク踏台・展開爆弾クォータ・エラー時ロールバック清掃・日本語ファイル名文字コード保護を標準で組み込んでいます。

* **名前空間：** `dotrs::System::IO::Compression`（`dotrs::prelude` には含まれないため明示 `use` が必要）
* **対応する .NET 11 型：** `System.IO.Compression.ZipFile`
* **必要な Cargo Feature：** `compression`（`dotrs` 経由で `zip`・`deflate`・`zstd`・`encoding`・`fs` がすべて自動有効。`dotrs-compression` 単体利用時は `zip` が必須）

```rust
pub struct ZipFile;
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **`OpenRead` / `Open` の分離：** `.NET 11` の `ZipFile.OpenRead` / `ZipFile.Open` に相当する操作は、`File::open`（または `File::open_rw`）と [`ZipArchive::open`](./ZipArchive.md#open) / [`ZipArchive::open_mode`](./ZipArchive.md#open_mode) の組み合わせとして分離されています。
> * **作成時の安全性・属性処理：** `create_from_directory*` は圧縮元が通常ディレクトリでない場合（シンボリックリンクや通常ファイルを含む）に `CompressionErrorKind::InvalidParameter` を返します。出力先ファイルの親ディレクトリは必要に応じて `Directory::create_all` で自動作成し、走査中に検出したシンボリックリンクはスキップします。ディレクトリエントリは常に `ZipCompressionMethod::Stored`（外部属性 `(0o040755 << 16) | 0x10`）で格納され、通常ファイルは元ファイルの読み取り専用状態に応じて `(0o100444 << 16) | 0x01` または `(0o100644 << 16) | 0x20` が自動設定されます（`entry_options.external_attributes` の値は使用されません。任意属性を記録したい場合は [`ZipArchive::create_entry`](./ZipArchive.md#create_entry) を使用してください）。最終更新時刻には `entry_options.modified_time.or(meta.modified())` が使用されます。
> * **作成失敗時の自動クリーンアップ：** `create_from_directory*` の途中でエラーまたはキャンセルが発生した場合、作成途中の出力 ZIP ファイルは `File::delete` で自動削除されます（同パスに既存ファイルがあった場合もエラー時は削除対象となる点に注意してください）。正常終了時は `sync_all()` でディスクへフラッシュされます。
> * **展開時の多層セキュリティ防御：** `extract_to_directory*` は以下を順次検証します。
>   1. 展開先ルートディレクトリがシンボリックリンクまたは非ディレクトリなら `CompressionErrorKind::UnsafePath`（未存在時は `Directory::create_all` で作成）。
>   2. アーカイブ内のシンボリックリンクエントリ（`host_os` が `3` または `19` かつ Unix モード上位 4 bit が `0xA000`）は `ExtractOptions::symlink_policy` に従い `Reject`（既定：`UnsafePath`）または `Ignore`（スキップ）。
>   3. `ExtractOptions::unicode_normalization` に基づく結合濁点・半濁点（`U+3099` / `U+309A`）正規化（既定 `Auto` では Windows 環境または `archive.is_macos_origin()` が `true` のときに NFC 合成）。
>   4. 空パス・制御文字 / NUL・絶対パス / UNC・ドライブレター・`..`・Windows 予約デバイス名を `UnsafePath` で拒否し、セパレータを `/` に正規化。
>   5. 展開先ルート・すべての中間親ディレクトリ・既存末尾要素がシンボリックリンクでないことを 1 段ずつ検証（親シンボリックリンク踏台攻撃を遮断）。
>   6. `ArchiveQuota`（既定：最大 `100,000` 件・単体 `4 GiB`・合計 `16 GiB`・圧縮率 `1,000` 倍；圧縮率判定は単体展開サイズが `64 KiB` 超かつ圧縮サイズ `> 0` のときに実行）を超過した場合は `CompressionErrorKind::QuotaExceeded` で中断。
> * **上書き・属性復元・失敗時ロールバック：** 展開先に同名ファイルが既に存在し `ExtractOptions::overwrite == false`（既定）の場合は `CompressionErrorKind::Io` を返します（既存要素がディレクトリまたはシンボリックリンクの場合は `overwrite` の値にかかわらず `UnsafePath`）。`overwrite == true` の場合は読み取り専用属性を解除してから上書きします。展開成功後は `preserve_modified_time`（既定 `true`）に応じて更新日時、`preserve_readonly`（既定 `false`）に応じて読み取り専用属性（Unix 書き込みビットなしまたは DOS `0x01`）を復元します。途中でエラーまたはキャンセルが発生した場合、その呼び出し中に作成・上書き開始したファイルは逆順に読み取り専用解除のうえ `File::delete` で自動削除されます（作成済みディレクトリは残る場合があります）。
> * **非同期実行とキャンセル変換：** `*_async` メソッドはパス文字列を複製し、`Task::run` によりブロッキングファイル I/O と圧縮・展開をワーカースレッドへ逃がします。[`CancellationToken`](../System.Threading/types/CancellationToken.md) でキャンセルされた場合は `OperationCanceledError` → `IoError` → `CompressionError`（`kind() == CompressionErrorKind::Io`）として返却されます。また内部の入出力バッファサイズは `16 KiB` です。

## 実装トレイト一覧

`ZipFile` は名前空間的な静的関連関数コンテナ（ユニット構造体）であり、標準トレイトの明示実装・導出はありません。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create_from_directory` | `CreateFromDirectory(src, dst)` | `CompressionResult<()>` | 既定オプションでディレクトリを ZIP ファイルへ圧縮します | [例](../../examples/System.IO.Compression/ZipFile.md#create_from_directory) |
| `create_from_directory_with_options` | `CreateFromDirectory(src, dst, level, includeBase, enc)` | `CompressionResult<()>` | 圧縮設定・文字コード・ベースディレクトリ有無を指定して作成します | [例](../../examples/System.IO.Compression/ZipFile.md#create_from_directory_with_options) |
| `extract_to_directory` | `ExtractToDirectory(src, dst)` | `CompressionResult<()>` | 安全既定オプションで ZIP ファイルを展開します | [例](../../examples/System.IO.Compression/ZipFile.md#extract_to_directory) |
| `extract_to_directory_with_options` | `ExtractToDirectory(src, dst, entryNameEncoding, overwrite)` | `CompressionResult<()>` | 正規化・クォータ・上書き・属性復元等を指定して展開します | [例](../../examples/System.IO.Compression/ZipFile.md#extract_to_directory_with_options) |
| `create_from_directory_async` | `CreateFromDirectoryAsync(src, dst)` | `CompressionResult<()>`（`async`） | 既定オプションでディレクトリを非同期 ZIP 圧縮します | [例](../../examples/System.IO.Compression/ZipFile.md#create_from_directory_async) |
| `create_from_directory_with_token_async` | `CreateFromDirectoryAsync(..., ct)` | `CompressionResult<()>`（`async`） | キャンセル・詳細オプション付きで非同期 ZIP 圧縮します | [例](../../examples/System.IO.Compression/ZipFile.md#create_from_directory_with_token_async) |
| `extract_to_directory_async` | `ExtractToDirectoryAsync(src, dst)` | `CompressionResult<()>`（`async`） | 安全既定オプションで ZIP ファイルを非同期展開します | [例](../../examples/System.IO.Compression/ZipFile.md#extract_to_directory_async) |
| `extract_to_directory_with_token_async` | `ExtractToDirectoryAsync(..., ct)` | `CompressionResult<()>`（`async`） | キャンセル・展開オプション付きで非同期 ZIP 展開します | [例](../../examples/System.IO.Compression/ZipFile.md#extract_to_directory_with_token_async) |

## メソッド詳細

### create_from_directory
[コード例を見る](../../examples/System.IO.Compression/ZipFile.md#create_from_directory)

```rust
pub fn create_from_directory(
    source_dir: impl AsPath,
    destination_zip: impl AsPath,
) -> CompressionResult<()>
```

既定の [`ZipEntryOptions::new()`](./types/ZipOptions.md#zipentryoptions_new)（Deflate・`Optimal`・更新時刻は元ファイル由来）、[`ZipTextEncoding::ModernUtf8`](./types/ZipOptions.md#ziptextencoding_usage)、`include_base_dir = false` で `source_dir` 配下の全通常ファイルとサブディレクトリを `destination_zip` へ圧縮します。

* **引数：**
  * `source_dir: impl AsPath` — 圧縮元ディレクトリパス（[`AsPath`](../System.IO/types/AsPath.md)）
  * `destination_zip: impl AsPath` — 出力先 ZIP ファイルパス（[`AsPath`](../System.IO/types/AsPath.md)）
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * パスが空文字列、または `source_dir` がシンボリックリンク・非ディレクトリ：`CompressionErrorKind::InvalidParameter`
  * エントリパスの安全性検証違反：`CompressionErrorKind::UnsafePath`
  * ファイルの読み書き・走査・作成エラー：下位 I/O 由来のエラー（途中失敗時は出力 ZIP ファイルを自動削除）

### create_from_directory_with_options
[コード例を見る](../../examples/System.IO.Compression/ZipFile.md#create_from_directory_with_options)

```rust
pub fn create_from_directory_with_options(
    source_dir: impl AsPath,
    destination_zip: impl AsPath,
    entry_options: ZipEntryOptions,
    text_encoding: ZipTextEncoding,
    include_base_dir: bool,
) -> CompressionResult<()>
```

圧縮方式・圧縮レベル・更新時刻オーバーライド（`entry_options`）、ファイル名出力エンコーディング（`text_encoding`）、およびベースディレクトリ名を含めるか（`include_base_dir`）を指定して ZIP アーカイブを作成します。

* **引数：**
  * `source_dir: impl AsPath` — 圧縮元ディレクトリパス
  * `destination_zip: impl AsPath` — 出力先 ZIP ファイルパス
  * `entry_options: ZipEntryOptions` — ファイルエントリに適用する圧縮方式・圧縮レベル・任意更新時刻（`external_attributes` は元ファイルの読み取り専用属性から自動算出）
  * `text_encoding: ZipTextEncoding` — `ModernUtf8` または `LegacyJapaneseDual`
  * `include_base_dir: bool` — `true` の場合、`source_dir` の末尾ディレクトリ名をアーカイブ内のルート階層として付与
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** [`create_from_directory`](#create_from_directory) と同一です。

### extract_to_directory
[コード例を見る](../../examples/System.IO.Compression/ZipFile.md#extract_to_directory)

```rust
pub fn extract_to_directory(
    source_zip: impl AsPath,
    destination_dir: impl AsPath,
) -> CompressionResult<()>
```

安全既定値（`ExtractOptions::new()`：上書き禁止・NFD `Auto` 正規化・文字コード `Auto` 判定・`GlyphStyle::Standard`・シンボリックリンク拒否・更新日時復元あり・読み取り専用復元なし・既定 `ArchiveQuota`）を用いて `source_zip` を `destination_dir` へ展開します。

* **引数：**
  * `source_zip: impl AsPath` — 展開元 ZIP ファイルパス
  * `destination_dir: impl AsPath` — 展開先ディレクトリパス
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * パスが空文字列：`CompressionErrorKind::InvalidParameter`
  * 展開先ルート・親中間ディレクトリ・既存末尾要素のシンボリックリンク検出、Zip Slip / 予約デバイス名 / 絶対パス、アーカイブ内シンボリックリンク（`Reject` 時）：`CompressionErrorKind::UnsafePath`
  * エントリ数・単体サイズ・合計サイズ・圧縮率の上限超過：`CompressionErrorKind::QuotaExceeded`
  * 破損ヘッダ・CRC-32 不一致・サイズ不一致・未対応暗号化 / 方式：`CorruptData` / `UnsupportedFeature` / `UnsupportedMethod`
  * 既存ファイルがあり上書き禁止時、またはファイル I/O エラー：`CompressionErrorKind::Io` ほか（失敗時は当呼び出しで作成・上書き開始したファイルを逆順削除）

### extract_to_directory_with_options
[コード例を見る](../../examples/System.IO.Compression/ZipFile.md#extract_to_directory_with_options)

```rust
pub fn extract_to_directory_with_options(
    source_zip: impl AsPath,
    destination_dir: impl AsPath,
    options: ExtractOptions,
) -> CompressionResult<()>
```

`ExtractOptions`（上書き可否・結合濁点正規化・文字コード判定方針・`GlyphStyle`・シンボリックリンク方針・更新日時復元・読み取り専用復元・展開爆弾クォータ）を指定して `source_zip` を `destination_dir` へ展開します。

* **引数：**
  * `source_zip: impl AsPath` — 展開元 ZIP ファイルパス
  * `destination_dir: impl AsPath` — 展開先ディレクトリパス
  * `options: ExtractOptions` — 展開動作と防御ポリシーの設定
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** [`extract_to_directory`](#extract_to_directory) と同一です（ただし `overwrite = true` の場合は既存の通常ファイルへの上書きを許可し、`symlink_policy = Ignore` の場合はシンボリックリンクエントリをスキップします）。

### create_from_directory_async
[コード例を見る](../../examples/System.IO.Compression/ZipFile.md#create_from_directory_async)

```rust
pub async fn create_from_directory_async(
    source_dir: impl AsPath,
    destination_zip: impl AsPath,
) -> CompressionResult<()>
```

既定オプション・`CancellationToken::none()` を用いて、ワーカースレッド（`Task::run`）上でディレクトリを非同期に ZIP 圧縮します。

* **引数：**
  * `source_dir: impl AsPath` — 圧縮元ディレクトリパス
  * `destination_zip: impl AsPath` — 出力先 ZIP ファイルパス
* **戻り値：** 完了時に `CompressionResult<()>` を返す `Future`
* **エラー条件：** [`create_from_directory`](#create_from_directory) と同一です。

### create_from_directory_with_token_async
[コード例を見る](../../examples/System.IO.Compression/ZipFile.md#create_from_directory_with_token_async)

```rust
pub async fn create_from_directory_with_token_async(
    source_dir: impl AsPath,
    destination_zip: impl AsPath,
    entry_options: ZipEntryOptions,
    text_encoding: ZipTextEncoding,
    include_base_dir: bool,
    token: &CancellationToken,
) -> CompressionResult<()>
```

詳細オプションおよび [`CancellationToken`](../System.Threading/types/CancellationToken.md) を指定して、ワーカースレッド（`Task::run`）上でディレクトリを非同期に ZIP 圧縮します。走査開始前後・各エントリ処理前後・`16 KiB` チャンク読み取り毎にキャンセル要求を検査し、キャンセル時は作成途中の ZIP ファイルを自動削除します。

* **引数：**
  * `source_dir: impl AsPath` — 圧縮元ディレクトリパス
  * `destination_zip: impl AsPath` — 出力先 ZIP ファイルパス
  * `entry_options: ZipEntryOptions` — ファイルエントリに適用する圧縮・更新時刻オプション
  * `text_encoding: ZipTextEncoding` — 出力ファイル名のエンコーディング方針
  * `include_base_dir: bool` — 圧縮元の末尾ディレクトリ名をルート階層に含めるかどうか
  * `token: &CancellationToken` — 処理中断を通知するキャンセルトークン
* **戻り値：** 完了時に `CompressionResult<()>` を返す `Future`
* **エラー条件：** [`create_from_directory`](#create_from_directory) の各エラーに加え、キャンセル時は `CompressionErrorKind::Io`（`OperationCanceledError` 変換由来）を返します。

### extract_to_directory_async
[コード例を見る](../../examples/System.IO.Compression/ZipFile.md#extract_to_directory_async)

```rust
pub async fn extract_to_directory_async(
    source_zip: impl AsPath,
    destination_dir: impl AsPath,
) -> CompressionResult<()>
```

安全既定オプション・`CancellationToken::none()` を用いて、ワーカースレッド（`Task::run`）上で ZIP アーカイブを非同期に展開します。

* **引数：**
  * `source_zip: impl AsPath` — 展開元 ZIP ファイルパス
  * `destination_dir: impl AsPath` — 展開先ディレクトリパス
* **戻り値：** 完了時に `CompressionResult<()>` を返す `Future`
* **エラー条件：** [`extract_to_directory`](#extract_to_directory) と同一です。

### extract_to_directory_with_token_async
[コード例を見る](../../examples/System.IO.Compression/ZipFile.md#extract_to_directory_with_token_async)

```rust
pub async fn extract_to_directory_with_token_async(
    source_zip: impl AsPath,
    destination_dir: impl AsPath,
    options: ExtractOptions,
    token: &CancellationToken,
) -> CompressionResult<()>
```

展開オプションおよび [`CancellationToken`](../System.Threading/types/CancellationToken.md) を指定して、ワーカースレッド（`Task::run`）上で ZIP アーカイブを非同期に展開します。各エントリの開始前後および `16 KiB` チャンク展開ごとにキャンセル要求を検査し、キャンセル時は作成・上書き開始したファイルを逆順で自動削除します。

* **引数：**
  * `source_zip: impl AsPath` — 展開元 ZIP ファイルパス
  * `destination_dir: impl AsPath` — 展開先ディレクトリパス
  * `options: ExtractOptions` — 展開・防御ポリシー設定
  * `token: &CancellationToken` — 処理中断を通知するキャンセルトークン
* **戻り値：** 完了時に `CompressionResult<()>` を返す `Future`
* **エラー条件：** [`extract_to_directory`](#extract_to_directory) の各エラーに加え、キャンセル時は `CompressionErrorKind::Io`（`OperationCanceledError` 変換由来）を返します。
