[仕様トップ](../../index.md) > [System.Formats.Tar](../index.md) > TarCreateOptions ｜ [この型のコード例一覧へ](../../../examples/System.Formats.Tar/types/TarCreateOptions.md)

# TarCreateOptions / TarCompression / TarFormat

[`TarFile`](../TarFile.md) でのディレクトリからのアーカイブ作成オプション（`TarCreateOptions`）、圧縮形式指定（`TarCompression`）、および [`TarWriter`](../TarWriter.md) / [`TarFile`](../TarFile.md) 共通の出力ヘッダフォーマット指定（`TarFormat`）の 3 型を収録しています。

* **名前空間：** `dotrs::System::Formats::Tar::{TarCreateOptions, TarCompression, TarFormat}`（`dotrs::prelude` には含まれないため明示的にインポートします）
* **対応する .NET 11 型：**
  * `TarCreateOptions`：なし（`dotrs` 独自拡張）
  * `TarCompression`：なし（`dotrs` 独自拡張）
  * `TarFormat`：`System.Formats.Tar.TarEntryFormat` 相当（`Pax` / `Ustar` の 2 種に厳選）
* **必要な Cargo Feature：** `compression`（`dotrs-compression` 単体利用時は `tar`；`TarCompression::GZip` は `gzip`、`TarCompression::Zstandard` は `zstd` feature が必要）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **拡張子ベースの圧縮自動選択と透過連携：** `TarCompression::Auto`（既定）は出力ファイル名の拡張子（ASCII 大文字・小文字を区別しない）から圧縮方式を決定します。`.tar.gz` / `.tgz` は GZip（[`System::IO::Compression`](../../System.IO.Compression/index.md) の `GZipStream`）、`.tar.zst` / `.tzst` は Zstandard（`ZstandardStream`）、それ以外（`.tar` 等）は無圧縮 TAR を選択します。`level` は GZip（Deflate レベル `0..=9`）または Zstandard（レベル `1..=22`）圧縮時のみ適用され、無圧縮時は無視されます。
> * **既定でシンボリックリンク非追従：** `follow_symlinks` の既定値は `false` です。このとき、圧縮元ルート自体がシンボリックリンクであれば [`CompressionErrorKind::InvalidParameter`](../../System.IO.Compression/types/CompressionError.md) で拒否し、走査途中のシンボリックリンクエントリはアーカイブからスキップされます。`true` を指定するとリンク先の実体（ディレクトリ・通常ファイル）を辿って格納します。
> * **作成失敗時の自動クリーンアップ：** [`TarFile::create_from_directory_with_options`](../TarFile.md) の途中でエラーやキャンセルが発生した場合、作成途中の出力ファイルは自動的に削除されます。
> * **PAX 自動昇格と厳格 USTAR：** `TarFormat::Pax`（既定）は、USTAR ヘッダで表現できる項目はそのまま USTAR 形式で格納し、表現できない項目（非 ASCII・長大パス・8 GiB 以上・8 進 7 桁超の UID/GID・負の時刻やサブ秒ナノ秒を含む `mtime`・独自 PAX 属性）のみ自動で `'x'` PAX 拡張ヘッダを先行出力します。`TarFormat::Ustar` は厳格モードであり、いずれかが上限を超過すると `InvalidParameter` を返します。
> * **全メソッドが `const fn`：** `TarCreateOptions` の全 6 メソッドは `const fn` のため、定数式（`const` / `static`）で構築できます。

## 定義

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub enum TarCompression {
    #[default]
    Auto,
    None,
    #[cfg(feature = "gzip")]
    GZip,
    #[cfg(feature = "zstd")]
    Zstandard,
}

#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub enum TarFormat {
    #[default]
    Pax,
    Ustar,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct TarCreateOptions {
    pub compression: TarCompression,
    pub level: CompressionLevel,
    pub format: TarFormat,
    pub include_base_dir: bool,
    pub follow_symlinks: bool,
}
```

## フィールド・バリアント一覧

### `TarCreateOptions` フィールド（5 件）

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `compression` | `TarCompression` | `TarCompression::Auto` | 出力アーカイブの圧縮形式指定 |
| `level` | `CompressionLevel` | `CompressionLevel::Optimal` | 圧縮レベル（[`System::IO::Compression`](../../System.IO.Compression/index.md) 共通型）。`GZip` / `Zstandard` 圧縮時にのみ適用 |
| `format` | `TarFormat` | `TarFormat::Pax` | TAR ヘッダ出力フォーマット |
| `include_base_dir` | `bool` | `false` | `true` の場合、アーカイブ直下に `source_dir` の末尾ディレクトリ名を含めます（例：`src_root/`、`src_root/a.txt`） |
| `follow_symlinks` | `bool` | `false` | 走査時にシンボリックリンク先を辿って実体を格納するかどうか（既定 `false` ではルートがリンクならエラー、配下のリンクは除外） |

### tarcompression_usage

[コード例を見る](../../../examples/System.Formats.Tar/types/TarCreateOptions.md#tarcompression_usage)

`TarCompression` の全 4 バリアントです。

| バリアント | Feature 条件 | 説明 |
| :--- | :--- | :--- |
| `Auto`（既定） | 常時（`tar`） | 出力ファイル名の拡張子（ASCII 大文字・小文字無視）から自動判定します。`.tar.gz` / `.tgz` → `GZip`、`.tar.zst` / `.tzst` → `Zstandard`、それ以外 → `None`。`dotrs-compression` 単体で該当 feature が無効な場合は `CompressionErrorKind::UnsupportedFeature` を返します |
| `None` | 常時（`tar`） | 圧縮しない素の TAR 形式として出力します |
| `GZip` | `gzip`（`dotrs` の `compression` で自動有効） | 拡張子にかかわらず GZip 圧縮 TAR（`.tar.gz` / `.tgz` 形式）として出力します |
| `Zstandard` | `zstd`（`dotrs` の `compression` で自動有効） | 拡張子にかかわらず Zstandard 圧縮 TAR（`.tar.zst` / `.tzst` 形式）として出力します |

### tarformat_usage

[コード例を見る](../../../examples/System.Formats.Tar/types/TarCreateOptions.md#tarformat_usage)

`TarFormat` の全 2 バリアントです。

| バリアント | 説明 |
| :--- | :--- |
| `Pax`（既定） | POSIX.1-2001 PAX 形式。非 ASCII・パス長超過・8 GiB 以上・8 進 7 桁超の UID/GID・負またはサブ秒ナノ秒付き `mtime`・独自 PAX 属性がある場合に自動で `'x'` 拡張ヘッダを先行出力します |
| `Ustar` | 旧来の厳格 USTAR 形式。ASCII パス名（`prefix <= 155B`, `name <= 100B`、全体 `<= 256B`）、ASCII リンク名（`<= 100B`）、ASCII ユーザー/グループ名（`<= 32B`）、サイズ `<= 0o77_777_777_777`（8 GiB - 1）、UID/GID `<= 0o7_777_777`、負でない秒精度 `mtime`、PAX 属性なしをすべて満たす必要があります（違反時は [`CompressionErrorKind::InvalidParameter`](../../System.IO.Compression/types/CompressionError.md)） |

## トレイト実装一覧

### `TarCreateOptions`

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 軽量設定型としてコピー・複製・デバッグ出力します |
| `PartialEq`, `Eq` | 全公開フィールドの等価比較を行います |
| `Default` | `TarCreateOptions::new()` と同一の既定値を返します |

### `TarCompression`

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | コピー・複製・デバッグ出力します |
| `Default` | `TarCompression::Auto` を返します |
| `PartialEq`, `Eq` | バリアント一致判定を行います |

### `TarFormat`

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | コピー・複製・デバッグ出力します |
| `Default` | `TarFormat::Pax` を返します |
| `PartialEq`, `Eq` | バリアント一致判定を行います |

> 3 型とも `PartialOrd`, `Ord`, `Hash`, `Display` は実装していません。

## メソッド一覧（全 6 件）

| 型 | メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TarCreateOptions` | `new` | なし（独自拡張） | `Self` | 既定値の `TarCreateOptions` を生成する（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_new) |
| `TarCreateOptions` | `with_compression` | なし（独自拡張） | `Self` | 出力圧縮形式を設定する（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_with_compression) |
| `TarCreateOptions` | `with_level` | なし（独自拡張） | `Self` | 圧縮レベルを設定する（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_with_level) |
| `TarCreateOptions` | `with_format` | なし（独自拡張） | `Self` | TAR 出力ヘッダフォーマットを設定する（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_with_format) |
| `TarCreateOptions` | `with_include_base_dir` | `includeBaseDirectory` 引数相当 | `Self` | 基準ディレクトリ名を含めるかを設定する（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_with_include_base_dir) |
| `TarCreateOptions` | `with_follow_symlinks` | なし（独自拡張） | `Self` | シンボリックリンク追従可否を設定する（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_with_follow_symlinks) |

## メソッド詳細

### tarcreateoptions_new

[コード例を見る](../../../examples/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_new)

```rust
// impl TarCreateOptions
pub const fn new() -> Self
```

既定値（`compression = TarCompression::Auto`、`level = CompressionLevel::Optimal`、`format = TarFormat::Pax`、`include_base_dir = false`、`follow_symlinks = false`）のオプションを生成します。

* **引数：** なし。
* **戻り値：** 既定設定の `TarCreateOptions`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。`Default::default()` も本メソッドへ委譲します。

---

### tarcreateoptions_with_compression

[コード例を見る](../../../examples/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_with_compression)

```rust
// impl TarCreateOptions
pub const fn with_compression(mut self, compression: TarCompression) -> Self
```

出力アーカイブの圧縮形式を設定して返します。

* **引数：** `compression: TarCompression` — `Auto`, `None`, `GZip`, `Zstandard` のいずれか。
* **戻り値：** `compression` を更新した `TarCreateOptions`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。明示的に `GZip` や `Zstandard` を指定した場合は拡張子に関係なくその形式で圧縮出力されます。

---

### tarcreateoptions_with_level

[コード例を見る](../../../examples/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_with_level)

```rust
// impl TarCreateOptions
pub const fn with_level(mut self, level: CompressionLevel) -> Self
```

圧縮レベルを設定して返します。

* **引数：** `level: CompressionLevel` — [`System::IO::Compression`](../../System.IO.Compression/index.md) の圧縮レベル（`NoCompression`, `Fastest`, `Optimal`, `SmallestSize`, `Level(i32)`）。
* **戻り値：** `level` を更新した `TarCreateOptions`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。実際の適用範囲は GZip では `0..=9`、Zstandard では `1..=22` へクランプされます。無圧縮時は無視されます。

---

### tarcreateoptions_with_format

[コード例を見る](../../../examples/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_with_format)

```rust
// impl TarCreateOptions
pub const fn with_format(mut self, format: TarFormat) -> Self
```

TAR ヘッダの出力フォーマットを設定して返します。

* **引数：** `format: TarFormat` — `TarFormat::Pax` または `TarFormat::Ustar`。
* **戻り値：** `format` を更新した `TarCreateOptions`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。`TarFormat::Ustar` 選択時に非 ASCII 名や長大パス等の制限超過エントリが出現した場合、書き込み時に [`CompressionErrorKind::InvalidParameter`](../../System.IO.Compression/types/CompressionError.md) を返します。

---

### tarcreateoptions_with_include_base_dir

[コード例を見る](../../../examples/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_with_include_base_dir)

```rust
// impl TarCreateOptions
pub const fn with_include_base_dir(mut self, include: bool) -> Self
```

アーカイブ直下に基準ディレクトリ名を含めるかどうかを設定して返します。

* **引数：** `include: bool` — `true` なら `source_dir` の末尾ディレクトリ名を先頭セグメントとして含めます。`false` なら `source_dir` 直下の内容をそのままアーカイブ直下に配置します。
* **戻り値：** `include_base_dir` を更新した `TarCreateOptions`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。`source_dir` がルート等で末尾ディレクトリ名を持たない場合は先頭ディレクトリエントリは追加されません。

---

### tarcreateoptions_with_follow_symlinks

[コード例を見る](../../../examples/System.Formats.Tar/types/TarCreateOptions.md#tarcreateoptions_with_follow_symlinks)

```rust
// impl TarCreateOptions
pub const fn with_follow_symlinks(mut self, follow: bool) -> Self
```

ディレクトリ走査時にシンボリックリンクを辿って実体を格納するかどうかを設定して返します。

* **引数：** `follow: bool` — `false`（既定）でリンク先非追従（ルートがリンクなら拒否、配下のリンクは除外）、`true` でリンク先実体を格納します。
* **戻り値：** `follow_symlinks` を更新した `TarCreateOptions`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。信頼できないディレクトリに対して `true` を指定すると、意図しない外部ファイルがアーカイブに含まれる恐れがあるため注意してください。
