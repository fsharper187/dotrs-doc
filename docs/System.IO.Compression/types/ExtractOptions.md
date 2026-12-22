[仕様トップ](../../index.md) > [System.IO.Compression](../index.md) > ExtractOptions ｜ [この型のコード例一覧へ](../../../examples/System.IO.Compression/types/ExtractOptions.md)

# ExtractOptions (`ExtractOptions`, `FilenameEncoding`, `UnicodeNameNormalization`, `SymlinkPolicy`)

アーカイブ（[`ZipFile`](../ZipFile.md) / [`System.Formats.Tar`](../../System.Formats.Tar/index.md)）をディレクトリへ展開する際の挙動とセキュリティ方針を定義する構造体 [`ExtractOptions`](#extractoptions)（8 公開フィールド・9 `const fn`）、および関連する 3 列挙型 [`FilenameEncoding`](#filenameencoding)（5 バリアント）・[`UnicodeNameNormalization`](#unicodenamenormalization)（3 バリアント）・[`SymlinkPolicy`](#symlinkpolicy)（2 バリアント）を収録しています。

* **名前空間：** `dotrs::System::IO::Compression`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。`ZipFile.ExtractToDirectory` の `entryNameEncoding` / `overwriteFiles` 引数を包含・拡張）
* **必要な Cargo Feature：** `compression`（`dotrs` クレートの `default` / `offline` に含まれ、`encoding`・`fs` も自動有効。`dotrs-compression` 単体利用時は `glyph_style` フィールドおよび `with_glyph_style` メソッドに `encoding` Feature が必要）

> [!NOTE]
> **`.NET 11` からの仕様変更・セキュリティ設計**
> * **完全 `const fn`・`Copy` ビルダー：** 展開オプションの全フィールドが公開かつ `Copy` であり、9 つの構築・更新メソッドはすべて `const fn` です。コンパイル時定数（`const`）として安全な展開ポリシーを定義できます。
> * **安全な既定値（Secure by Default）：** `ExtractOptions::new()` は既存ファイルの上書き禁止（`overwrite: false`）、シンボリックリンク拒否（`symlink_policy: SymlinkPolicy::Reject`）、読み取り専用属性復元オフ（`preserve_readonly: false`）、および [`ArchiveQuota::new()`](./ArchiveQuota.md) の展開爆弾防御上限（最大 `100,000` 件・単体 `4 GiB`・合計 `16 GiB`・圧縮率 `1,000` 倍）を既定とします。
> * **macOS NFD 結合濁点の安全な選択正規化：** [`UnicodeNameNormalization::Auto`](#unicodenamenormalization) は Windows 環境またはアーカイブに macOS シグネチャが含まれる場合にのみ、結合濁点 `U+3099` および結合半濁点 `U+309A` を基底文字（ひらがな・カタカナ）と 1 文字の NFC 文字へ合成します。単独濁点 `゛`（`U+309B`）・単独半濁点 `゜`（`U+309C`）・半角カナ `ﾞ`（`U+FF9E`）/ `ﾟ`（`U+FF9F`）は一切変換せず保護します。
> * **5 段階文字コード復元連携：** [`FilenameEncoding::Auto`](#filenameencoding) と [`GlyphStyle`](../../System.Text/types/GlyphStyle.md) の組み合わせにより、Info-ZIP Unicode 拡張（`0x7075` / `0x6375`）→ UTF-8 フラグ（Bit 11、不正時は非破壊フォールバック）→ Shift_JIS (CP932) / EUC-JP → IBM CP437 の順で文字化けを抑えてファイル名を復元します。

---

## 型定義一覧

### `ExtractOptions`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct ExtractOptions {
    pub overwrite: bool,
    pub unicode_normalization: UnicodeNameNormalization,
    pub filename_encoding: FilenameEncoding,
    #[cfg(feature = "encoding")]
    pub glyph_style: GlyphStyle,
    pub symlink_policy: SymlinkPolicy,
    pub preserve_modified_time: bool,
    pub preserve_readonly: bool,
    pub quota: ArchiveQuota,
}
```

#### フィールド一覧（全 8 件）

| 公開フィールド | 型 | 既定値 | Feature 条件 | 説明 |
| :--- | :--- | :--- | :--- | :--- |
| `overwrite` | `bool` | `false` | なし | 展開先に既存ファイルが存在する場合に上書きするかどうか（既存要素がディレクトリまたはシンボリックリンクの場合は設定値にかかわらず拒否） |
| `unicode_normalization` | [`UnicodeNameNormalization`](#unicodenamenormalization) | `UnicodeNameNormalization::Auto` | なし | 結合濁点・結合半濁点（NFD）の正規化方針 |
| `filename_encoding` | [`FilenameEncoding`](#filenameencoding) | `FilenameEncoding::Auto` | なし | ファイル名の文字コード解釈方針 |
| `glyph_style` | [`GlyphStyle`](../../System.Text/types/GlyphStyle.md) | `GlyphStyle::Standard` | `encoding`（`dotrs` の `compression` で自動有効） | Shift_JIS / EUC-JP デコード時の互換記号 7 組の異体字スタイル方針 |
| `symlink_policy` | [`SymlinkPolicy`](#symlinkpolicy) | `SymlinkPolicy::Reject` | なし | アーカイブ内シンボリックリンクエントリの処理方針 |
| `preserve_modified_time` | `bool` | `true` | なし | 更新日時（Modified Time）の復元を行うかどうか |
| `preserve_readonly` | `bool` | `false` | なし | 読み取り専用属性の復元を行うかどうか |
| `quota` | [`ArchiveQuota`](./ArchiveQuota.md) | `ArchiveQuota::new()` | なし | 展開爆弾（アーカイブボム）防御用のリソース上限定義 |

### `FilenameEncoding`

[コード例を見る](../../../examples/System.IO.Compression/types/ExtractOptions.md#filenameencoding_usage)

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub enum FilenameEncoding {
    #[default]
    Auto,
    Utf8,
    ShiftJis,
    EucJp,
    Cp437,
}
```

#### バリアント一覧（全 5 件）

| バリアント | 既定値 | 説明 |
| :--- | :--- | :--- |
| `Auto` | 既定 | Info-ZIP 拡張（`0x7075` / `0x6375`）・UTF-8 フラグ（Bit 11）・CP932（Shift_JIS） / EUC-JP / CP437 の 5 段階で自動判別します |
| `Utf8` | — | UTF-8 として解釈します（不正バイト列は `CompressionErrorKind::EncodingFailed`） |
| `ShiftJis` | — | Shift_JIS（CP932）として解釈します |
| `EucJp` | — | EUC-JP として解釈します |
| `Cp437` | — | IBM Code Page 437 として解釈します |

### `UnicodeNameNormalization`

[コード例を見る](../../../examples/System.IO.Compression/types/ExtractOptions.md#unicodenamenormalization_usage)

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub enum UnicodeNameNormalization {
    #[default]
    Auto,
    ComposeVoicedMarks,
    Preserve,
}
```

#### バリアント一覧（全 3 件）

| バリアント | 既定値 | 説明 |
| :--- | :--- | :--- |
| `Auto` | 既定 | 実行環境（Windows かどうか）およびアーカイブ由来（macOS シグネチャの有無）に応じて自動判定します。単独濁点（`U+309B`）・単独半濁点（`U+309C`）・半角カナ濁点/半濁点（`U+FF9E` / `U+FF9F`）を保護しつつ、Windows 環境または macOS 作成元アーカイブでのみ NFD 結合濁点（`U+3099`）・結合半濁点（`U+309A`）を NFC 合成へ吸収します |
| `ComposeVoicedMarks` | — | 環境やアーカイブ由来を問わず、基底文字＋`U+3099` / `U+309A` を常に NFC 合成文字へ変換します（単独濁点・半角カナは変換せず保護） |
| `Preserve` | — | ファイル名文字列の結合文字を変換せずそのまま保持します |

### `SymlinkPolicy`

[コード例を見る](../../../examples/System.IO.Compression/types/ExtractOptions.md#symlinkpolicy_usage)

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub enum SymlinkPolicy {
    #[default]
    Reject,
    Ignore,
}
```

#### バリアント一覧（全 2 件）

| バリアント | 既定値 | 説明 |
| :--- | :--- | :--- |
| `Reject` | 既定 | シンボリックリンクエントリ検出時は安全のためエラー（`CompressionErrorKind::UnsafePath`）として拒否します |
| `Ignore` | — | シンボリックリンクエントリを作成せず静かにスキップします |

---

## 実装トレイト一覧

| 型 | 導出 / 実装トレイト | 振る舞い・備考 |
| :--- | :--- | :--- |
| `ExtractOptions` | `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq` | `Default::default()` は `ExtractOptions::new()` を返却 |
| `FilenameEncoding` | `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq` | `Default` は `FilenameEncoding::Auto` |
| `UnicodeNameNormalization` | `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq` | `Default` は `UnicodeNameNormalization::Auto` |
| `SymlinkPolicy` | `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq` | `Default` は `SymlinkPolicy::Reject` |

---

## メソッド・利用項目一覧

`ExtractOptions` が提供する全 9 公開メソッド（すべて `const fn`）と、固有メソッドを持たない 3 列挙型の利用項目です。

| 型 | メソッド / 項目 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ExtractOptions` | `new` | 独自拡張 | `Self` | 安全な既定値で生成します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_new) |
| `ExtractOptions` | `with_overwrite` | `overwriteFiles` 引数相当 | `Self` | 既存ファイルの上書き可否を設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_overwrite) |
| `ExtractOptions` | `with_unicode_normalization` | 独自拡張 | `Self` | 結合濁点・半濁点の正規化方針を設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_unicode_normalization) |
| `ExtractOptions` | `with_filename_encoding` | `entryNameEncoding` 引数相当 | `Self` | ファイル名文字コードの解釈方針を設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_filename_encoding) |
| `ExtractOptions` | `with_glyph_style` | 独自拡張（要 `encoding`） | `Self` | Shift_JIS / EUC-JP 互換記号スタイルを設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_glyph_style) |
| `ExtractOptions` | `with_symlink_policy` | 独自拡張 | `Self` | シンボリックリンクの扱い方針を設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_symlink_policy) |
| `ExtractOptions` | `with_preserve_modified_time` | 独自拡張 | `Self` | 更新日時の復元有無を設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_preserve_modified_time) |
| `ExtractOptions` | `with_preserve_readonly` | 独自拡張 | `Self` | 読み取り専用属性の復元有無を設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_preserve_readonly) |
| `ExtractOptions` | `with_quota` | 独自拡張 | `Self` | 展開クォータ設定 [`ArchiveQuota`](./ArchiveQuota.md) を置き換えます（`const fn`） | [例](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_quota) |
| `FilenameEncoding` | バリアント利用 | — | — | 5 種類の文字コード解釈方針の指定・比較 | [例](../../../examples/System.IO.Compression/types/ExtractOptions.md#filenameencoding_usage) |
| `UnicodeNameNormalization` | バリアント利用 | — | — | 3 種類の NFD 濁点正規化方針の指定・比較 | [例](../../../examples/System.IO.Compression/types/ExtractOptions.md#unicodenamenormalization_usage) |
| `SymlinkPolicy` | バリアント利用 | — | — | 2 種類のシンボリックリンク方針の指定・比較 | [例](../../../examples/System.IO.Compression/types/ExtractOptions.md#symlinkpolicy_usage) |

---

## メソッド詳細

### extractoptions_new
[コード例を見る](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_new)

```rust
pub const fn new() -> Self
```

以下の安全な既定値で `ExtractOptions` を生成します。`Default::default()` と同一です。

* `overwrite: false`
* `unicode_normalization: UnicodeNameNormalization::Auto`
* `filename_encoding: FilenameEncoding::Auto`
* `glyph_style: GlyphStyle::Standard`（`encoding` Feature 有効時）
* `symlink_policy: SymlinkPolicy::Reject`
* `preserve_modified_time: true`
* `preserve_readonly: false`
* `quota: ArchiveQuota::new()`

* **引数：** なし
* **戻り値：** 既定設定の `ExtractOptions`

### extractoptions_with_overwrite
[コード例を見る](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_overwrite)

```rust
pub const fn with_overwrite(mut self, overwrite: bool) -> Self
```

展開先に既存ファイルが存在する場合の上書き可否を設定します。`false` のときに既存ファイルと衝突すると [`ZipFile::extract_to_directory_with_options`](../ZipFile.md#extract_to_directory_with_options) 等は `CompressionErrorKind::Io` を返します。

* **引数：**
  * `overwrite: bool` — 既存通常ファイルを上書きする場合は `true`
* **戻り値：** 設定更新後の `ExtractOptions`
* **境界挙動：** 既存要素がディレクトリまたはシンボリックリンクの場合、`overwrite: true` を指定しても安全のため `CompressionErrorKind::UnsafePath` で拒否されます。

### extractoptions_with_unicode_normalization
[コード例を見る](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_unicode_normalization)

```rust
pub const fn with_unicode_normalization(mut self, mode: UnicodeNameNormalization) -> Self
```

結合濁点（`U+3099`）・結合半濁点（`U+309A`）の正規化方針を設定します。

* **引数：**
  * `mode: UnicodeNameNormalization` — `Auto` / `ComposeVoicedMarks` / `Preserve`
* **戻り値：** 設定更新後の `ExtractOptions`

### extractoptions_with_filename_encoding
[コード例を見る](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_filename_encoding)

```rust
pub const fn with_filename_encoding(mut self, enc: FilenameEncoding) -> Self
```

アーカイブ内ファイル名の文字コード解釈方針を設定します。

* **引数：**
  * `enc: FilenameEncoding` — `Auto` / `Utf8` / `ShiftJis` / `EucJp` / `Cp437`
* **戻り値：** 設定更新後の `ExtractOptions`

### extractoptions_with_glyph_style
[コード例を見る](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_glyph_style)

```rust
#[cfg(feature = "encoding")]
pub const fn with_glyph_style(mut self, style: GlyphStyle) -> Self
```

Shift_JIS / EUC-JP デコード時の互換記号 7 組（波ダッシュ・全角チルダ等）の異体字スタイル方針を設定します。`encoding` Feature 有効時のみ利用できます（`dotrs` の `compression` Feature で自動有効）。

* **引数：**
  * `style: GlyphStyle` — [`GlyphStyle`](../../System.Text/types/GlyphStyle.md)（`Standard` / `PreferWindows31J` / `PreferJisStandard`）
* **戻り値：** 設定更新後の `ExtractOptions`

### extractoptions_with_symlink_policy
[コード例を見る](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_symlink_policy)

```rust
pub const fn with_symlink_policy(mut self, policy: SymlinkPolicy) -> Self
```

アーカイブ内のシンボリックリンクエントリに遭遇した際の処理方針を設定します。

* **引数：**
  * `policy: SymlinkPolicy` — `Reject`（エラー拒否）または `Ignore`（スキップ）
* **戻り値：** 設定更新後の `ExtractOptions`

### extractoptions_with_preserve_modified_time
[コード例を見る](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_preserve_modified_time)

```rust
pub const fn with_preserve_modified_time(mut self, preserve: bool) -> Self
```

展開したファイルの更新日時（Modified Time）をアーカイブ記録値へ復元するかどうかを設定します。

* **引数：**
  * `preserve: bool` — 更新日時を復元する場合は `true`
* **戻り値：** 設定更新後の `ExtractOptions`

### extractoptions_with_preserve_readonly
[コード例を見る](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_preserve_readonly)

```rust
pub const fn with_preserve_readonly(mut self, preserve: bool) -> Self
```

展開したファイルの読み取り専用属性を復元するかどうかを設定します。

* **引数：**
  * `preserve: bool` — 読み取り専用属性を復元する場合は `true`
* **戻り値：** 設定更新後の `ExtractOptions`

### extractoptions_with_quota
[コード例を見る](../../../examples/System.IO.Compression/types/ExtractOptions.md#extractoptions_with_quota)

```rust
pub const fn with_quota(mut self, quota: ArchiveQuota) -> Self
```

展開爆弾防御用のリソース上限設定 [`ArchiveQuota`](./ArchiveQuota.md) を丸ごと置き換えます。

* **引数：**
  * `quota: ArchiveQuota` — 適用するクォータ設定
* **戻り値：** 設定更新後の `ExtractOptions`

### filenameencoding_usage
[コード例を見る](../../../examples/System.IO.Compression/types/ExtractOptions.md#filenameencoding_usage)

`FilenameEncoding` は固有メソッドを持たず、[`ExtractOptions::with_filename_encoding`](#extractoptions_with_filename_encoding) や [`ZipOpenOptions::with_filename_encoding`](./ZipOptions.md#zipopenoptions_with_filename_encoding) の引数・比較・パターンマッチで使用します。

### unicodenamenormalization_usage
[コード例を見る](../../../examples/System.IO.Compression/types/ExtractOptions.md#unicodenamenormalization_usage)

`UnicodeNameNormalization` は固有メソッドを持たず、[`ExtractOptions::with_unicode_normalization`](#extractoptions_with_unicode_normalization) の引数・比較・パターンマッチで使用します。

### symlinkpolicy_usage
[コード例を見る](../../../examples/System.IO.Compression/types/ExtractOptions.md#symlinkpolicy_usage)

`SymlinkPolicy` は固有メソッドを持たず、[`ExtractOptions::with_symlink_policy`](#extractoptions_with_symlink_policy) の引数・比較・パターンマッチで使用します。
