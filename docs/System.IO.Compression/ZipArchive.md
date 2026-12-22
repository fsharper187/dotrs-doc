[仕様トップ](../index.md) > [System.IO.Compression](./index.md) > ZipArchive ｜ [このクラスのコード例一覧へ](../../examples/System.IO.Compression/ZipArchive.md)

# ZipArchive

シーク可能な同期ストリーム `S` 上で ZIP アーカイブを読み取り（`Read`）・新規作成（`Create`）・更新（`Update`）するコンテナ型 `ZipArchive<S>` です。Stored（Method 0）・Deflate（Method 8）・Zstandard（Method 93）、ZIP64 の自動解決と単一パス昇格書き込み、日本語環境の 5 段階文字化け防止復元、および Zip Slip 防御を標準で備えています。

* **名前空間：** `dotrs::System::IO::Compression`（`dotrs::prelude` には含まれないため明示 `use` が必要）
* **対応する .NET 11 型：** `System.IO.Compression.ZipArchive`
* **必要な Cargo Feature：** `compression`（`dotrs` 経由で `zip`・`deflate`・`zstd`・`encoding`・`fs` がすべて自動有効。`dotrs-compression` 単体利用時は `zip`、Method 93 には `zstd`、CP932 / EUC-JP・`GlyphStyle` には `encoding`）

```rust
pub struct ZipArchive<S> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **ZIP64 の自動解決と単一パス昇格書き込み：** 読み取り時は EOCD を末尾最大 `65,557` バイト逆走査し、センチネル値（`0xFFFF` / `0xFFFF_FFFF`）や直前の ZIP64 EOCD Locator（`0x0706_4B50`）・ZIP64 EOCD（`0x0606_4B50`）・Central Directory Extra Field（`0x0001`）を自動解決します。総エントリ数が `1,000,000` 件を超過した場合は OOM 防御のため `CompressionErrorKind::QuotaExceeded` を返し、マルチディスク構成は `UnsupportedFeature` で拒否します。書き込み時は Local File Header（LFH）作成時に `20` バイトの予約領域（仮タグ `0x5244`）を先確保し、`ZipEntryWriter::finish()` 時点で非圧縮または圧縮後サイズが `0xFFFF_FFFF` 以上になった場合のみ予約領域を正式な ZIP64 Extra Field（タグ `0x0001`・`16` バイト）へ差し替えて `version_needed = 45` へ単一パス昇格させます。さらにアーカイブの [`finish`](#finish) 時に、エントリ数 `>= 0xFFFF`・CD サイズ `>= 0xFFFF_FFFF`・CD オフセット `>= 0xFFFF_FFFF`・いずれかのエントリの ZIP64 昇格（`local_header_offset >= 0xFFFF_FFFF` を含む）に該当する場合、ZIP64 EOCD と Locator を自動出力します。
> * **Method 93（Zstandard）対応と暗号化拒否：** `Stored`（Method 0）・`Deflate`（Method 8）に加え、`zstd` 機能有効時は `Zstandard`（Method 93）の読み書きに対応しています。暗号化フラグ（GP Flag Bit 0 / Bit 6 / AES Method 99）を持つエントリは `UnsupportedFeature`、未対応圧縮方式は `UnsupportedMethod` で拒否します。`Stored` エントリで圧縮サイズと非圧縮サイズが一致しない場合は `CorruptData` を返します。
> * **`LegacyJapaneseDual` 出力：** [`ZipOpenOptions::text_encoding`](./types/ZipOptions.md) に `ZipTextEncoding::LegacyJapaneseDual` を指定して作成・更新する場合、ASCII のみのエントリ名は Bit 11 OFF・`0x7075` 拡張なしで出力し、非 ASCII 名は `encoding` 機能有効時に Shift_JIS (CP932) へ厳格変換できる場合に限りメインヘッダを CP932（Bit 11 OFF）にして Info-ZIP Unicode Path Extra Field（`0x7075`、バージョン `1` + CP932 バイト列の CRC-32 + UTF-8 バイト列）を併記します。絵文字など CP932 で厳格表現できない文字を含む場合（または `encoding` 機能無効時）は UTF-8（Bit 11 ON + `0x7075` 拡張）へ自動フォールバックします。既定の `ModernUtf8` では非 ASCII 名に Bit 11 ON + `0x7075` 拡張を出力します。
> * **5 段階文字化け防止復元パイプライン：** 読み取り時のエントリ名・コメントは、① Info-ZIP Unicode 拡張（`0x7075` / `0x6375`、バージョン `1` かつ元バイト列の CRC-32 一致・妥当 UTF-8）→ ② 明示 UTF-8 フラグ（Bit 11）の厳格 UTF-8 検査（不正バイト列時は置換文字 `U+FFFD` にせず次段階へフォールバック）→ ③ `FilenameEncoding` に基づく判定（`Auto` では ASCII / 妥当 UTF-8 → Shift_JIS (CP932) → EUC-JP（両方妥当な場合は詳細検出で判定し既定は Shift_JIS 優先）→ IBM CP437 フォールバック）で復号します。そのうえで ④ [`ZipArchiveEntryMeta::name`](./types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_name) は無変換（`Preserve`）を維持しつつ [`composed_name`](./types/ZipArchiveEntryMeta.md#ziparchiveentrymeta_composed_name) や [`ZipFile`](./ZipFile.md) 展開時の正規化で結合濁点 `U+3099`・結合半濁点 `U+309A` のみを NFC 合成し（単独 `゛`/`゜` や半角 `ﾞ`/`ﾟ` は保持）、⑤ [`ZipOpenOptions::glyph_style`](./types/ZipOptions.md)（[`GlyphStyle`](../System.Text/types/GlyphStyle.md)）で波ダッシュ等 7 組の異体字・記号スタイルを制御します。
> * **Zip Slip・不正パス防御：** [`create_entry`](#create_entry)（および [`ZipFile`](./ZipFile.md) 展開時）は、空パス・NUL / 制御文字・先頭 `/` や `\`（絶対パス・UNC 形式）・ドライブレター付き（`C:` 等）・親ディレクトリ参照（`..`）・Windows 予約デバイス名（`CON`, `PRN`, `AUX`, `NUL`, `COM1`〜`COM9`, `LPT1`〜`LPT9`、拡張子付きや末尾空白/ドット付きを含む）をすべて `CompressionErrorKind::UnsafePath` で拒否し、区切り文字を `/` に正規化します。
> * **タイムスタンプと所有権・単一ライター制約：** 読み取り時の最終更新時刻は NTFS Extra Field（`0x000A` のサブタグ `0x0001`）→ Extended Timestamp（`0x5455` の `mtime`）→ MS-DOS 日時（`1980`〜`2107` 年・UTC 扱い）の優先順位で決定します。書き込み時は [`ZipEntryWriter`](./types/ZipArchiveEntryMeta.md#zipentrywriter_finish) が [`finish`](./types/ZipArchiveEntryMeta.md#zipentrywriter_finish) される前に他の読み書き・削除・確定メソッドを呼ぶと `InvalidParameter` を返します（未完了のままドロップされた場合は LFH 先頭へシークしてロック状態を解除します）。`ZipArchive<S>` に `Dispose` はなく、[`into_inner`](#into_inner) / [`finish`](#finish) でストリーム `S` の所有権を呼び出し側へ返します（`ZipOpenOptions::leave_open` フィールドは保持・返却されますが、ストリーム自体の破棄制御は Rust の所有権モデルに従います）。
> * **`Update` モードの削除・再配置とパディング：** [`delete_entry`](#delete_entry) は残存エントリを先頭からインプレース再配置（領域重複時はメモリ経由）します。再配置後のファイル長が元のストリーム長より短くなった場合は、`Write + Seek` トレイト境界に切り詰め操作がないため、[`finish`](#finish) 時に Central Directory 手前へゼロパディングを挿入して EOCD 末尾を元ファイル終端と一致させます。

## 実装トレイト一覧

`ZipArchive<S>` は標準トレイトの明示実装・導出を持たず、内部ストリーム `S` のトレイト境界に応じた `impl` ブロックで操作メソッドを提供します。

| 境界ブロック | 必要なトレイト境界 | 提供メソッド数 |
| :--- | :--- | :--- |
| 基本参照・変換 | なし（すべての `S`） | 8 メソッド（`mode`, `options`, `comment`, `entries`, `entry_count`, `get_entry`, `is_macos_origin`, `into_inner`） |
| 読み取り | `S: Read + Seek` | 4 メソッド（`open`, `open_with_options`, `open_entry`, `open_entry_by_name`） |
| 作成・追記・確定 | `S: Write + Seek` | 4 メソッド（`create`, `create_with_options`, `create_entry`, `finish`） |
| 読み書き・削除 | `S: Read + Write + Seek` | 2 メソッド（`open_mode`, `delete_entry`） |

## メソッド一覧

### 読み取り（`S: Read + Seek`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `open` | `new ZipArchive(stream, Read)` | `CompressionResult<Self>` | 既定オプションで既存 ZIP を読み取り専用モードで開きます | [例](../../examples/System.IO.Compression/ZipArchive.md#open) |
| `open_with_options` | `new ZipArchive(stream, Read, leaveOpen, encoding)` | `CompressionResult<Self>` | 指定 [`ZipOpenOptions`](./types/ZipOptions.md) で既存 ZIP を読み取り専用で開きます | [例](../../examples/System.IO.Compression/ZipArchive.md#open_with_options) |
| `open_entry` | `Entries[i].Open()` | `CompressionResult<ZipEntryReader<'_>>` | 指定インデックスのエントリの展開リーダーを返します | [例](../../examples/System.IO.Compression/ZipArchive.md#open_entry) |
| `open_entry_by_name` | `GetEntry(name).Open()` | `CompressionResult<ZipEntryReader<'_>>` | 無変換フルパス完全一致で検索し展開リーダーを返します | [例](../../examples/System.IO.Compression/ZipArchive.md#open_entry_by_name) |

### 参照・変換（すべての `S`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `mode` | `Mode` | [`ZipArchiveMode`](./types/ZipOptions.md) | 現在のオープンモードを返します（`const fn`） | [例](../../examples/System.IO.Compression/ZipArchive.md#mode) |
| `options` | 独自拡張 | [`&ZipOpenOptions`](./types/ZipOptions.md) | オープン時に指定されたオプションへの参照を返します（`const fn`） | [例](../../examples/System.IO.Compression/ZipArchive.md#options) |
| `comment` | `Comment` | `&str` | EOCD に記録されたアーカイブコメントを返します | [例](../../examples/System.IO.Compression/ZipArchive.md#comment) |
| `entries` | `Entries` | [`&[ZipArchiveEntryMeta]`](./types/ZipArchiveEntryMeta.md) | 全エントリのメタデータスライスを返します | [例](../../examples/System.IO.Compression/ZipArchive.md#entries) |
| `entry_count` | `Entries.Count` | `usize` | アーカイブ内の総エントリ数を返します | [例](../../examples/System.IO.Compression/ZipArchive.md#entry_count) |
| `get_entry` | `GetEntry(entryName)` | `Option<&ZipArchiveEntryMeta>` | 無変換フルパス一致でメタデータを検索して返します | [例](../../examples/System.IO.Compression/ZipArchive.md#get_entry) |
| `is_macos_origin` | 独自拡張 | `bool` | macOS 作成元シグネチャを検出したかを返します（`const fn`） | [例](../../examples/System.IO.Compression/ZipArchive.md#is_macos_origin) |
| `into_inner` | 独自拡張 | `S` | アーカイブを消費して内部ストリーム `S` を返します | [例](../../examples/System.IO.Compression/ZipArchive.md#into_inner) |

### 作成・追記・確定（`S: Write + Seek`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create` | `new ZipArchive(stream, Create)` | `CompressionResult<Self>` | 既定オプションで新規 ZIP を作成モードで開きます | [例](../../examples/System.IO.Compression/ZipArchive.md#create) |
| `create_with_options` | `new ZipArchive(stream, Create, leaveOpen, encoding)` | `CompressionResult<Self>` | 指定 [`ZipOpenOptions`](./types/ZipOptions.md) で新規 ZIP を作成モードで開きます | [例](../../examples/System.IO.Compression/ZipArchive.md#create_with_options) |
| `create_entry` | `CreateEntry(entryName, level)` | `CompressionResult<ZipEntryWriter<'_, S>>` | パス検証後に新規エントリを作成し書き込みライターを返します | [例](../../examples/System.IO.Compression/ZipArchive.md#create_entry) |
| `finish` | `Dispose()`（確定出力） | `CompressionResult<S>` | CD・必要時 ZIP64 EOCD・EOCD を書き出してストリームを返します | [例](../../examples/System.IO.Compression/ZipArchive.md#finish) |

### 読み書き・更新（`S: Read + Write + Seek`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `open_mode` | `new ZipArchive(stream, mode, ...)` | `CompressionResult<Self>` | 指定モード（`Read` / `Create` / `Update`）で開きます | [例](../../examples/System.IO.Compression/ZipArchive.md#open_mode) |
| `delete_entry` | `ZipArchiveEntry.Delete()` | `CompressionResult<bool>` | 指定名のエントリを削除し残存エントリを再配置します | [例](../../examples/System.IO.Compression/ZipArchive.md#delete_entry) |

## メソッド詳細

### open
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#open)

```rust
pub fn open(stream: S) -> CompressionResult<Self>
```

既定の [`ZipOpenOptions::new()`](./types/ZipOptions.md#zipopenoptions_new) を用いて、既存の ZIP アーカイブを読み取り専用モード（`ZipArchiveMode::Read`）で開きます。内部で [`open_with_options`](#open_with_options) を呼び出します。

* **引数：**
  * `stream: S` — [`Read`](../System.IO/types/Read.md) + [`Seek`](../System.IO/types/Seek.md) を実装した入力ストリーム
* **戻り値：** 読み取り専用で開かれた `CompressionResult<ZipArchive<S>>`
* **エラー条件：**
  * ファイル長が最小 EOCD 長（`22` バイト）未満、EOCD / ZIP64 EOCD / CD シグネチャ不一致、範囲不正、ZIP64 センチネルのみで Locator 欠落、Extra Field 切り詰めなど：`CompressionErrorKind::CorruptData`
  * エントリ数が安全上限（`1,000,000` 件）を超過：`CompressionErrorKind::QuotaExceeded`
  * マルチディスク構成：`CompressionErrorKind::UnsupportedFeature`
  * 明示エンコーディング指定時のデコード失敗：`CompressionErrorKind::EncodingFailed`
  * ストリームのシーク・読み取り失敗：[`IoError`](../System.IO/types/IoError.md) から変換されたエラー

### open_with_options
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#open_with_options)

```rust
pub fn open_with_options(mut stream: S, options: ZipOpenOptions) -> CompressionResult<Self>
```

指定された [`ZipOpenOptions`](./types/ZipOptions.md)（ファイル名文字コード方針・`GlyphStyle` 等）を用いて既存の ZIP アーカイブを読み取り専用モード（`ZipArchiveMode::Read`）で開きます。EOCD を末尾から逆走査し、ZIP64 構造の解決と Central Directory 全件のメタデータ解析を行います。

* **引数：**
  * `stream: S` — [`Read`](../System.IO/types/Read.md) + [`Seek`](../System.IO/types/Seek.md) を実装した入力ストリーム
  * `options: ZipOpenOptions` — デコード方針等を指定するオプション
* **戻り値：** 読み取り専用で開かれた `CompressionResult<ZipArchive<S>>`
* **エラー条件：** [`open`](#open) と同一です。

### open_entry
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#open_entry)

```rust
pub fn open_entry(&mut self, index: usize) -> CompressionResult<ZipEntryReader<'_>>
```

Central Directory の `index` 番目（`0` 始まり）のエントリを開き、展開および CRC-32・非圧縮サイズ検証付きの [`ZipEntryReader<'_>`](./types/ZipArchiveEntryMeta.md#zipentryreader_usage) を返します。

* **引数：**
  * `index: usize` — [`entries`](#entries) スライス上のエントリインデックス
* **戻り値：** エントリ本文を読み取る `CompressionResult<ZipEntryReader<'_>>`
* **エラー条件：**
  * `Create` モードのアーカイブに対する呼び出し、`ZipEntryWriter` 書き込み中の呼び出し、または `index >= entry_count()`：`CompressionErrorKind::InvalidParameter`
  * 暗号化エントリ（CD または LFH の GP Flag Bit 0 / Bit 6 / AES Method 99）：`CompressionErrorKind::UnsupportedFeature`
  * 未対応圧縮方式（`0` / `8` / `93` 以外、または `zstd` 無効時の `93`）：`CompressionErrorKind::UnsupportedMethod`
  * `Stored` エントリで圧縮サイズと非圧縮サイズが異なる場合、LFH シグネチャ不一致、データオフセットのオーバーフロー：`CompressionErrorKind::CorruptData`
  * ストリームのシーク・読み取り失敗：下位 I/O 由来のエラー

### open_entry_by_name
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#open_entry_by_name)

```rust
pub fn open_entry_by_name(
    &mut self,
    entry_name: &str,
) -> CompressionResult<ZipEntryReader<'_>>
```

指定したエントリ名（無変換フルパス `meta.name()`）に完全一致する先頭エントリを検索し、展開・検証付き [`ZipEntryReader<'_>`](./types/ZipArchiveEntryMeta.md#zipentryreader_usage) を返します。

* **引数：**
  * `entry_name: &str` — 検索するエントリの無変換フルパス文字列
* **戻り値：** 該当エントリの `CompressionResult<ZipEntryReader<'_>>`
* **エラー条件：**
  * `Create` モード時、`ZipEntryWriter` 書き込み中、または一致するエントリが存在しない場合：`CompressionErrorKind::InvalidParameter`
  * そのほかは [`open_entry`](#open_entry) と同一です。

### mode
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#mode)

```rust
pub const fn mode(&self) -> ZipArchiveMode
```

アーカイブの現在の動作モード（`Read` / `Create` / `Update`）を返します。

* **引数：** なし
* **戻り値：** [`ZipArchiveMode`](./types/ZipOptions.md)

### options
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#options)

```rust
pub const fn options(&self) -> &ZipOpenOptions
```

アーカイブを開く際に指定された [`ZipOpenOptions`](./types/ZipOptions.md) への不変参照を返します。

* **引数：** なし
* **戻り値：** `&ZipOpenOptions`

### comment
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#comment)

```rust
pub fn comment(&self) -> &str
```

アーカイブ全体（EOCD）に付与されている復号済みコメント文字列を返します。新規作成時またはコメント未設定時は空文字列 `""` を返します。

* **引数：** なし
* **戻り値：** コメント文字列スライス `&str`

### entries
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#entries)

```rust
pub fn entries(&self) -> &[ZipArchiveEntryMeta]
```

Central Directory に格納されている（または作成・更新中に追加された）全エントリのメタデータスライスを返します。

* **引数：** なし
* **戻り値：** [`&[ZipArchiveEntryMeta]`](./types/ZipArchiveEntryMeta.md)

### entry_count
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#entry_count)

```rust
pub fn entry_count(&self) -> usize
```

アーカイブ内の現在の総エントリ数を返します。`self.entries().len()` と同値です。

* **引数：** なし
* **戻り値：** エントリ数 `usize`

### get_entry
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#get_entry)

```rust
pub fn get_entry(&self, entry_name: &str) -> Option<&ZipArchiveEntryMeta>
```

指定名（無変換フルパス `meta.name()`）に完全一致する先頭エントリのメタデータを検索して返します。

* **引数：**
  * `entry_name: &str` — 検索するエントリの無変換フルパス
* **戻り値：** 見つかった場合は `Some(&ZipArchiveEntryMeta)`、存在しない場合は `None`

### is_macos_origin
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#is_macos_origin)

```rust
pub const fn is_macos_origin(&self) -> bool
```

アーカイブ内に macOS 由来の作成元シグネチャ（Host OS が `19` (Darwin/macOS) または `7`、あるいはエントリ名に `__MACOSX`・`._*`・`.DS_Store` を含む）が検出されたかどうかを返します。

* **引数：** なし
* **戻り値：** macOS 由来シグネチャを検出している場合は `true`

### into_inner
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#into_inner)

```rust
pub fn into_inner(self) -> S
```

`ZipArchive<S>` を消費し、保持していた内部ストリーム `S` の所有権を呼び出し側へ返します。`Create` / `Update` モードで Central Directory・EOCD を書き出して確定させたい場合は、代わりに [`finish`](#finish) を呼び出してください。

* **引数：** なし
* **戻り値：** 内部ストリーム `S`

### create
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#create)

```rust
pub fn create(stream: S) -> CompressionResult<Self>
```

既定の [`ZipOpenOptions::new()`](./types/ZipOptions.md#zipopenoptions_new)（`ZipTextEncoding::ModernUtf8`）で、新規 ZIP アーカイブを書き込みモード（`ZipArchiveMode::Create`）で作成します。内部でストリームを先頭（`SeekFrom::Start(0)`）へシークし、[`create_with_options`](#create_with_options) を呼び出します。

* **引数：**
  * `stream: S` — [`Write`](../System.IO/types/Write.md) + [`Seek`](../System.IO/types/Seek.md) を実装した出力ストリーム
* **戻り値：** 作成モードで開かれた `CompressionResult<ZipArchive<S>>`
* **エラー条件：** ストリームの先頭シークに失敗した場合、下位 I/O 由来のエラーを返します。

### create_with_options
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#create_with_options)

```rust
pub fn create_with_options(mut stream: S, options: ZipOpenOptions) -> CompressionResult<Self>
```

指定された [`ZipOpenOptions`](./types/ZipOptions.md)（特に `text_encoding` の `ModernUtf8` / `LegacyJapaneseDual`）を用いて、新規 ZIP アーカイブを書き込みモード（`ZipArchiveMode::Create`）で作成します。

* **引数：**
  * `stream: S` — [`Write`](../System.IO/types/Write.md) + [`Seek`](../System.IO/types/Seek.md) を実装した出力ストリーム
  * `options: ZipOpenOptions` — 出力エンコーディング方針等を指定するオプション
* **戻り値：** 作成モードで開かれた `CompressionResult<ZipArchive<S>>`
* **エラー条件：** ストリームの先頭シークに失敗した場合、下位 I/O 由来のエラーを返します。

### create_entry
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#create_entry)

```rust
pub fn create_entry(
    &mut self,
    entry_name: &str,
    options: ZipEntryOptions,
) -> CompressionResult<ZipEntryWriter<'_, S>>
```

検証済み相対パス `entry_name` と圧縮オプション `options` を用いて新規エントリの Local File Header（ZIP64 予約領域 20 バイト含む）を書き込み、データ書き込み用の [`ZipEntryWriter<'_, S>`](./types/ZipArchiveEntryMeta.md#zipentrywriter_finish) を返します。末尾が `/` または `\` の場合はディレクトリエントリとして正規化され、最終更新時刻は `options.modified_time`（`None` の場合は [`UtcDateTime::now()`](../System/UtcDateTime.md#now)）が使用されます。

* **引数：**
  * `entry_name: &str` — アーカイブ内の相対パス（区切り文字は `/` に正規化）
  * `options: ZipEntryOptions` — 圧縮方式・圧縮レベル・更新時刻・外部属性オプション
* **戻り値：** データ書き込み用の `CompressionResult<ZipEntryWriter<'_, S>>`
* **エラー条件：**
  * `Read` モード時、または前の `ZipEntryWriter` が `finish()` されていない場合：`CompressionErrorKind::InvalidParameter`
  * 空パス・制御文字・絶対パス・UNC・ドライブレター・`..`・Windows 予約デバイス名を含む場合：`CompressionErrorKind::UnsafePath`
  * エントリ名・LFH Extra Field・CD Extra Field が `65,535` バイト上限を超過した場合：`CompressionErrorKind::InvalidParameter`
  * ヘッダオフセット計算がオーバーフローした場合：`CompressionErrorKind::CorruptData`
  * ストリームへのシーク・書き込み失敗：下位 I/O 由来のエラー

### finish
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#finish)

```rust
pub fn finish(mut self) -> CompressionResult<S>
```

Central Directory・必要時の ZIP64 EOCD（76 バイト：本体 56 バイト + Locator 20 バイト）・EOCD を書き出してフラッシュし、アーカイブを確定させて内部ストリーム `S` を返します。`Update` モードで再配置後の末尾が元のストリーム長より短い場合は、Central Directory の手前にゼロパディングを挿入して元ファイル末尾と EOCD 終端を一致させます。

* **引数：** なし
* **戻り値：** 確定済みストリーム `CompressionResult<S>`
* **エラー条件：**
  * `Read` モード時、または未完了の `ZipEntryWriter` が存在する場合：`CompressionErrorKind::InvalidParameter`
  * エントリ名・CD Extra Field・エントリコメント・アーカイブコメントが `65,535` バイト上限を超過した場合：`CompressionErrorKind::InvalidParameter`
  * ストリームへのシーク・書き込み・フラッシュ失敗：下位 I/O 由来のエラー

### open_mode
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#open_mode)

```rust
pub fn open_mode(
    mut stream: S,
    mode: ZipArchiveMode,
    options: ZipOpenOptions,
) -> CompressionResult<Self>
```

指定した動作モード（`Read` / `Create` / `Update`）と [`ZipOpenOptions`](./types/ZipOptions.md) で ZIP アーカイブを開きます。`Update` モードでストリーム長が `0` バイトの場合は、空の更新用アーカイブとして正常に初期化されます。既存データがある場合は EOCD と Central Directory を解析し、元データを保持したまま追記・削除が可能な状態で開きます。

* **引数：**
  * `stream: S` — [`Read`](../System.IO/types/Read.md) + [`Write`](../System.IO/types/Write.md) + [`Seek`](../System.IO/types/Seek.md) を実装したストリーム
  * `mode: ZipArchiveMode` — 動作モード（`Read` / `Create` / `Update`）
  * `options: ZipOpenOptions` — 入出力オプション
* **戻り値：** 指定モードで開かれた `CompressionResult<ZipArchive<S>>`
* **エラー条件：** `Read` 時は [`open_with_options`](#open_with_options)、`Create` 時は [`create_with_options`](#create_with_options)、`Update` 時は非空ストリームに対する EOCD・CD 解析エラーと同じ条件のエラーを返します。

### delete_entry
[コード例を見る](../../examples/System.IO.Compression/ZipArchive.md#delete_entry)

```rust
pub fn delete_entry(&mut self, entry_name: &str) -> CompressionResult<bool>
```

指定名（無変換フルパス `meta.name()`）に一致する先頭エントリをアーカイブから削除し、残りのエントリのローカルヘッダと圧縮データを先頭から再配置します。変更をアーカイブ末尾の Central Directory・EOCD へ反映するには、最後に [`finish`](#finish) を呼び出してください。

* **引数：**
  * `entry_name: &str` — 削除するエントリの無変換フルパス
* **戻り値：** エントリを削除できた場合は `Ok(true)`、一致するエントリが存在しなかった場合は `Ok(false)`
* **エラー条件：**
  * `Read` モード時、または `ZipEntryWriter` の書き込み中：`CompressionErrorKind::InvalidParameter`
  * 再配置中に LFH シグネチャ不一致・サイズオーバーフローが発生した場合：`CompressionErrorKind::CorruptData`
  * ストリームのシーク・読み書き失敗：下位 I/O 由来のエラー
