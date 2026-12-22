[仕様トップ](../../index.md) > [System.IO.Compression](../index.md) > ZipOptions ｜ [この型のコード例一覧へ](../../../examples/System.IO.Compression/types/ZipOptions.md)

# ZipOptions (`ZipArchiveMode`, `ZipCompressionMethod`, `ZipOpenOptions`, `ZipEntryOptions`, `ZipTextEncoding`)

[`ZipArchive`](../ZipArchive.md) および [`ZipFile`](../ZipFile.md) のオープンモード・圧縮方式・文字コード方針・エントリ作成設定を指定する 5 つの列挙型／構造体群を収録しています。

* **名前空間：** `dotrs::System::IO::Compression`（`dotrs::prelude` には含まれないため明示 `use` が必要）
* **対応する .NET 11 型：** `System.IO.Compression.ZipArchiveMode`（その他 4 型は `dotrs` 独自拡張オプション型）
* **必要な Cargo Feature：** `compression`（`dotrs` 経由で `zip`・`deflate`・`zstd`・`encoding`・`fs` がすべて自動有効。`dotrs-compression` 単体利用時は `ZipCompressionMethod::Zstandard` に `zstd`、`ZipOpenOptions::glyph_style` / `with_glyph_style` に `encoding`、`ZipTextEncoding` 以外の 4 型には `zip` が必要）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **オーバーロードの代替となる `const fn` ビルダー型：** `.NET` では `ZipArchive` コンストラクタや `CreateEntry` に多数のオーバーロードがありますが、`dotrs` では `Copy` 対応かつ完全 `const fn` ビルダーの [`ZipOpenOptions`](#zipopenoptions) / [`ZipEntryOptions`](#zipentryoptions) に集約しています。コンパイル時定数としても構築できます。
> * **Zstandard（Method 93）と日本語互換出力：** [`ZipCompressionMethod::Zstandard`](#zipcompressionmethod)（コード `93`）および旧国内アーカイバ互換の [`ZipTextEncoding::LegacyJapaneseDual`](#ziptextencoding)（メインヘッダ CP932 + `0x7075` UTF-8 拡張併記）を標準提供します。
> * **フィールド反映範囲の補足：** `ZipOpenOptions::leave_open` は設定値として保持・返却されますが、`ZipArchive<S>` に `Dispose` はないためストリーム寿命自体は Rust の所有権（`into_inner` / `finish` / `Drop`）で管理されます。また `ZipEntryOptions::external_attributes` は [`ZipArchive::create_entry`](../ZipArchive.md#create_entry) で使用され、[`ZipFile::create_from_directory_with_options`](../ZipFile.md#create_from_directory_with_options) では元ファイルの読み取り専用属性から自動算出されます。

---

## 型定義一覧

### `ZipArchiveMode`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum ZipArchiveMode {
    Read,
    Create,
    Update,
}
```

| バリアント | 説明 |
| :--- | :--- |
| `Read` | 既存の ZIP アーカイブを読み取り専用で開きます |
| `Create` | 新規の ZIP アーカイブを作成します（既存ファイル上書き時は呼び出し側で制御） |
| `Update` | 既存アーカイブ（または 0 バイトの空ストリーム）に対し読み込み・追記・削除を行います |

### `ZipCompressionMethod`

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub enum ZipCompressionMethod {
    Stored = 0,
    #[default]
    Deflate = 8,
    #[cfg(feature = "zstd")]
    Zstandard = 93,
}
```

| バリアント | 判別値 | Feature 条件 | 説明 |
| :--- | :--- | :--- | :--- |
| `Stored` | `0` | なし（`zip` 有効時） | 無圧縮格納（Method 0） |
| `Deflate`（既定） | `8` | なし（`zip` 有効時） | Deflate 圧縮（Method 8） |
| `Zstandard` | `93` | `zstd`（`dotrs` の `compression` で自動有効） | Zstandard 圧縮（Method 93） |

### `ZipOpenOptions`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct ZipOpenOptions {
    pub filename_encoding: FilenameEncoding,
    #[cfg(feature = "encoding")]
    pub glyph_style: GlyphStyle,
    pub text_encoding: ZipTextEncoding,
    pub leave_open: bool,
}
```

| 公開フィールド | 型 | 既定値 | Feature 条件 | 説明 |
| :--- | :--- | :--- | :--- | :--- |
| `filename_encoding` | `FilenameEncoding` | `FilenameEncoding::Auto` | なし（`zip` 有効時） | 読み取り時のファイル名・コメント文字コード解釈方針 |
| `glyph_style` | [`GlyphStyle`](../../System.Text/types/GlyphStyle.md) | `GlyphStyle::Standard` | `encoding`（`dotrs` の `compression` で自動有効） | Shift_JIS / EUC-JP デコード時の記号・異体字スタイル方針 |
| `text_encoding` | [`ZipTextEncoding`](#ziptextencoding) | `ZipTextEncoding::ModernUtf8` | なし（`zip` 有効時） | 作成・更新時のファイル名出力エンコーディング方針 |
| `leave_open` | `bool` | `false` | なし（`zip` 有効時） | アーカイブ破棄時に下位ストリームを閉じず保持するかの設定値 |

### `ZipEntryOptions`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct ZipEntryOptions {
    pub method: ZipCompressionMethod,
    pub level: CompressionLevel,
    pub modified_time: Option<UtcDateTime>,
    pub external_attributes: u32,
}
```

| 公開フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `method` | [`ZipCompressionMethod`](#zipcompressionmethod) | `ZipCompressionMethod::Deflate` | エントリの圧縮方式 |
| `level` | `CompressionLevel` | `CompressionLevel::Optimal` | 圧縮レベル |
| `modified_time` | `Option<UtcDateTime>` | `None` | 最終更新時刻（UTC、[`UtcDateTime`](../../System/UtcDateTime.md)）。`None` 時は `ZipArchive::create_entry` で現在時刻、`ZipFile` では元ファイルの更新時刻を使用 |
| `external_attributes` | `u32` | `0` | 外部ファイル属性（下位 16 bit MS-DOS / 上位 16 bit Unix モード等） |

### `ZipTextEncoding`

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
pub enum ZipTextEncoding {
    #[default]
    ModernUtf8,
    LegacyJapaneseDual,
}
```

| バリアント | 説明 |
| :--- | :--- |
| `ModernUtf8`（既定） | 標準 UTF-8 出力。ASCII のみなら Bit 11 OFF・`0x7075` 拡張なし、非 ASCII 時は Bit 11 ON + `0x7075` Unicode Path 拡張を出力します |
| `LegacyJapaneseDual` | 旧国内アーカイバ互換出力。ASCII のみなら無拡張、非 ASCII 時は CP932 へ厳格変換できる場合にメインヘッダ CP932（Bit 11 OFF）+ `0x7075` UTF-8 拡張（CP932 の CRC-32 付き）を併記し、変換不可文字（絵文字等）や `encoding` 無効時は UTF-8 へフォールバックします |

---

## 実装トレイト一覧

| 型 | 導出 / 実装トレイト | 振る舞い・備考 |
| :--- | :--- | :--- |
| `ZipArchiveMode` | `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq` | 値コピー・デバッグ出力・等価比較 |
| `ZipCompressionMethod` | `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq` | `Default` は `ZipCompressionMethod::Deflate` |
| `ZipOpenOptions` | `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq` | `Default::default()` は `ZipOpenOptions::new()` を返却 |
| `ZipEntryOptions` | `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq` | `Default::default()` は `ZipEntryOptions::new()` を返却 |
| `ZipTextEncoding` | `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq` | `Default` は `ZipTextEncoding::ModernUtf8` |

---

## メソッド・利用項目一覧

| 型 | メソッド / 項目 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `ZipArchiveMode` | バリアント利用 | — | モード指定とパターンマッチ | [例](../../../examples/System.IO.Compression/types/ZipOptions.md#ziparchivemode_usage) |
| `ZipCompressionMethod` | `as_u16` | `u16` | ZIP ヘッダ用 16 bit 圧縮方式コードを返します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipOptions.md#zipcompressionmethod_as_u16) |
| `ZipOpenOptions` | `new` | `Self` | 既定値の `ZipOpenOptions` を生成します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipOptions.md#zipopenoptions_new) |
| `ZipOpenOptions` | `with_filename_encoding` | `Self` | ファイル名・コメントのデコード方針を設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipOptions.md#zipopenoptions_with_filename_encoding) |
| `ZipOpenOptions` | `with_glyph_style` | `Self` | Shift_JIS / EUC-JP 記号・異体字スタイルを設定します（`const fn`・`encoding`） | [例](../../../examples/System.IO.Compression/types/ZipOptions.md#zipopenoptions_with_glyph_style) |
| `ZipOpenOptions` | `with_text_encoding` | `Self` | 作成・更新時の出力エンコーディング方針を設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipOptions.md#zipopenoptions_with_text_encoding) |
| `ZipOpenOptions` | `with_leave_open` | `Self` | 下位ストリーム保持設定を変更します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipOptions.md#zipopenoptions_with_leave_open) |
| `ZipEntryOptions` | `new` | `Self` | 既定値の `ZipEntryOptions` を生成します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipOptions.md#zipentryoptions_new) |
| `ZipEntryOptions` | `with_method` | `Self` | 圧縮方式を設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipOptions.md#zipentryoptions_with_method) |
| `ZipEntryOptions` | `with_level` | `Self` | 圧縮レベルを設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipOptions.md#zipentryoptions_with_level) |
| `ZipEntryOptions` | `with_modified_time` | `Self` | 最終更新時刻（UTC）を設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipOptions.md#zipentryoptions_with_modified_time) |
| `ZipEntryOptions` | `with_external_attributes` | `Self` | 外部ファイル属性を設定します（`const fn`） | [例](../../../examples/System.IO.Compression/types/ZipOptions.md#zipentryoptions_with_external_attributes) |
| `ZipTextEncoding` | バリアント利用 | — | 出力エンコーディング方針の選択・比較 | [例](../../../examples/System.IO.Compression/types/ZipOptions.md#ziptextencoding_usage) |

---

## メソッド詳細

### ziparchivemode_usage
[コード例を見る](../../../examples/System.IO.Compression/types/ZipOptions.md#ziparchivemode_usage)

`ZipArchiveMode` は固有メソッドを持たず、[`ZipArchive::open_mode`](../ZipArchive.md#open_mode) の引数や [`ZipArchive::mode`](../ZipArchive.md#mode) の戻り値に対する等価比較・パターンマッチで使用します。

### zipcompressionmethod_as_u16
[コード例を見る](../../../examples/System.IO.Compression/types/ZipOptions.md#zipcompressionmethod_as_u16)

```rust
pub const fn as_u16(self) -> u16
```

ZIP ヘッダ（Local File Header / Central Directory Header）に記録する 16 ビット圧縮方式コードを返します。

* **引数：** なし
* **戻り値：** `Stored` は `0`、`Deflate` は `8`、`Zstandard` は `93`

### zipopenoptions_new
[コード例を見る](../../../examples/System.IO.Compression/types/ZipOptions.md#zipopenoptions_new)

```rust
pub const fn new() -> Self
```

既定値（`filename_encoding: FilenameEncoding::Auto`、`glyph_style: GlyphStyle::Standard`（`encoding` 有効時）、`text_encoding: ZipTextEncoding::ModernUtf8`、`leave_open: false`）で `ZipOpenOptions` を生成します。

* **引数：** なし
* **戻り値：** 既定設定の `ZipOpenOptions`

### zipopenoptions_with_filename_encoding
[コード例を見る](../../../examples/System.IO.Compression/types/ZipOptions.md#zipopenoptions_with_filename_encoding)

```rust
pub const fn with_filename_encoding(mut self, encoding: FilenameEncoding) -> Self
```

読み取り時のファイル名・コメントのデコード方式を設定し、更新済みの `ZipOpenOptions` を返します。

* **引数：**
  * `encoding: FilenameEncoding` — `Auto` / `Utf8` / `ShiftJis` / `EucJp` / `Cp437`
* **戻り値：** 設定更新後の `ZipOpenOptions`

### zipopenoptions_with_glyph_style
[コード例を見る](../../../examples/System.IO.Compression/types/ZipOptions.md#zipopenoptions_with_glyph_style)

```rust
#[cfg(feature = "encoding")]
pub const fn with_glyph_style(mut self, style: GlyphStyle) -> Self
```

Shift_JIS / EUC-JP デコード時の記号・異体字スタイル方針（波ダッシュ等 7 組）を設定し、更新済みの `ZipOpenOptions` を返します。`encoding` Feature 有効時のみ利用できます（`dotrs` の `compression` Feature で自動有効）。

* **引数：**
  * `style: GlyphStyle` — [`GlyphStyle`](../../System.Text/types/GlyphStyle.md)（`Standard` / `PreferWindows31J` / `PreferJisStandard`）
* **戻り値：** 設定更新後の `ZipOpenOptions`

### zipopenoptions_with_text_encoding
[コード例を見る](../../../examples/System.IO.Compression/types/ZipOptions.md#zipopenoptions_with_text_encoding)

```rust
pub const fn with_text_encoding(mut self, text_encoding: ZipTextEncoding) -> Self
```

作成・更新時のファイル名出力エンコーディング方針を設定し、更新済みの `ZipOpenOptions` を返します。

* **引数：**
  * `text_encoding: ZipTextEncoding` — [`ModernUtf8`](#ziptextencoding) または [`LegacyJapaneseDual`](#ziptextencoding)
* **戻り値：** 設定更新後の `ZipOpenOptions`

### zipopenoptions_with_leave_open
[コード例を見る](../../../examples/System.IO.Compression/types/ZipOptions.md#zipopenoptions_with_leave_open)

```rust
pub const fn with_leave_open(mut self, leave_open: bool) -> Self
```

アーカイブ破棄時に下位ストリームを閉じず保持するかの設定値を更新し、新しい `ZipOpenOptions` を返します。なお `ZipArchive<S>` は所有権モデルでストリームを返却（`into_inner` / `finish`）するため、本フラグによる自動クローズ分岐は行いません。

* **引数：**
  * `leave_open: bool` — 設定する真偽値
* **戻り値：** 設定更新後の `ZipOpenOptions`

### zipentryoptions_new
[コード例を見る](../../../examples/System.IO.Compression/types/ZipOptions.md#zipentryoptions_new)

```rust
pub const fn new() -> Self
```

既定値（`method: ZipCompressionMethod::Deflate`、`level: CompressionLevel::Optimal`、`modified_time: None`、`external_attributes: 0`）で `ZipEntryOptions` を生成します。

* **引数：** なし
* **戻り値：** 既定設定の `ZipEntryOptions`

### zipentryoptions_with_method
[コード例を見る](../../../examples/System.IO.Compression/types/ZipOptions.md#zipentryoptions_with_method)

```rust
pub const fn with_method(mut self, method: ZipCompressionMethod) -> Self
```

エントリに適用する圧縮方式を設定し、更新済みの `ZipEntryOptions` を返します。

* **引数：**
  * `method: ZipCompressionMethod` — `Stored` / `Deflate` / `Zstandard`
* **戻り値：** 設定更新後の `ZipEntryOptions`

### zipentryoptions_with_level
[コード例を見る](../../../examples/System.IO.Compression/types/ZipOptions.md#zipentryoptions_with_level)

```rust
pub const fn with_level(mut self, level: CompressionLevel) -> Self
```

エントリに適用する圧縮レベルを設定し、更新済みの `ZipEntryOptions` を返します（`Stored` 選択時は無視されます）。

* **引数：**
  * `level: CompressionLevel` — `NoCompression` / `Fastest` / `Optimal` / `SmallestSize` / `Level(i32)`
* **戻り値：** 設定更新後の `ZipEntryOptions`

### zipentryoptions_with_modified_time
[コード例を見る](../../../examples/System.IO.Compression/types/ZipOptions.md#zipentryoptions_with_modified_time)

```rust
pub const fn with_modified_time(mut self, modified_time: Option<UtcDateTime>) -> Self
```

エントリの最終更新時刻（UTC）を設定し、更新済みの `ZipEntryOptions` を返します。`None` の場合、[`ZipArchive::create_entry`](../ZipArchive.md#create_entry) では現在時刻、[`ZipFile`](../ZipFile.md) では元ファイルの更新時刻が採用されます。

* **引数：**
  * `modified_time: Option<UtcDateTime>` — 指定する更新時刻（[`UtcDateTime`](../../System/UtcDateTime.md)）または `None`
* **戻り値：** 設定更新後の `ZipEntryOptions`

### zipentryoptions_with_external_attributes
[コード例を見る](../../../examples/System.IO.Compression/types/ZipOptions.md#zipentryoptions_with_external_attributes)

```rust
pub const fn with_external_attributes(mut self, external_attributes: u32) -> Self
```

Central Directory に記録する外部ファイル属性（下位 16 bit MS-DOS 属性 / 上位 16 bit Unix モード等）を設定し、更新済みの `ZipEntryOptions` を返します。[`ZipArchive::create_entry`](../ZipArchive.md#create_entry) 経由の作成で反映されます。

* **引数：**
  * `external_attributes: u32` — 外部ファイル属性ビット列
* **戻り値：** 設定更新後の `ZipEntryOptions`

### ziptextencoding_usage
[コード例を見る](../../../examples/System.IO.Compression/types/ZipOptions.md#ziptextencoding_usage)

`ZipTextEncoding` は固有メソッドを持たず、[`ZipOpenOptions::with_text_encoding`](#zipopenoptions_with_text_encoding) や [`ZipFile::create_from_directory_with_options`](../ZipFile.md#create_from_directory_with_options) の引数として指定します。
