[仕様トップ](../index.md) > [System.Xml](./index.md) > XmlIoAndConvert ｜ [このクラスのコード例一覧へ](../../examples/System.Xml/XmlIoAndConvert.md)

# XmlIoAndConvert

`dotrs::System::Xml` モジュール直下に公開されている全 17 関数（モデル変換 2 件・ストリーム I/O 6 件・ファイルおよびアトミック保存 I/O 9 件）の仕様リファレンスです。

* **名前空間：** `dotrs::System::Xml`（`dotrs::prelude` 非収録のため `use dotrs::System::Xml::{from_xml_str, read_from, load_file};` のように明示的にインポートします）
* **対応する .NET 11 型・API：** なし（`dotrs` 独自機能。`XDocument.Load` / `XDocument.Save` および型変換の統合ヘルパー）
* **必要な Cargo Feature：** `xml`（`dotrs` では `encoding` および `fs` が自動的に有効化されるため全 17 関数を利用できます。`dotrs-xml` 単体クレートとして利用する場合、ファイル・アトミック保存 I/O の 9 関数は `fs` Feature 条件付きです）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **例外廃止・Panic-Free 設計：** すべての関数が例外を送出せず `XmlResult<T>`（`Result<T, XmlError>`）を返します。`IoError` は自動的に `XmlError` へ変換され、元の `IoErrorKind` を保持します（`InvalidUtf8` → `XmlErrorKind::InvalidEncoding`、`UnexpectedEof` → `XmlErrorKind::UnexpectedEof`、その他 → `XmlErrorKind::Io`）。
> * **クォータ上限による事前サイズ検証（DoS 防御）：** ストリーム読込は 4,096 バイト単位で `read_bounded_bytes` を通して読み込み、ファイル読込は読込前に `File::len()` を検査します。`max_characters_in_document > 0` の場合、UTF-16 等のマルチバイト長および BOM 分を考慮してバイト上限 `max_chars.saturating_mul(4).saturating_add(4)` を超過した時点で即時 `XmlErrorKind::QuotaExceeded` を返します（厳密な文字数検証はデコード後にも実施されます）。`max_characters_in_document == 0` を指定するとバイト上限検査は無効になります。
> * **無損失往復モードの保護：** `write_lossless_to` / `save_file_lossless` / `save_atomic_file_lossless` は、無損失モード（`parse_lossless` / `load_bytes_lossless` / `read_lossless_from` / `load_file_lossless`）で読み込まれた `XDocument` のみ受理します。通常モードの文書を渡した場合は `XmlErrorKind::InvalidOperation` を返します。
> * **XML 宣言 `encoding` 属性の自動書き換えと BOM 出力：** `write_to_with_options` / `save_file_with_*` / `save_atomic_file` が内部で呼ぶ `XDocument::to_xml_bytes` は、先頭に XML 宣言がある場合に `encoding="..."` 属性を指定エンコーディングの標準名へ自動更新し、`Utf8Bom`・`Utf16LeBom`・`Utf16BeBom` 指定時に BOM を先頭へ付与します。無損失出力（`*_lossless*`）は元の BOM バイト列と検出エンコーディングを保持したまま、XML 宣言を書き換えずに出力します。
> * **引数順に注意：** ストリーム書き出し [`write_to_with_options`](#write_to_with_options) は `(writer, doc, options, encoding)` の順ですが、ファイル保存 [`save_file_with_encoding`](#save_file_with_encoding) は `(path, doc, encoding, options)` の順です。
> * **アトミック保存：** `save_atomic_file` / `save_atomic_file_lossless` は `File::write_atomic` により一時ファイルへ書き出したうえで原子的に置換します。書込途中クラッシュによるファイル破損を防止できます。

---

## 関数一覧（全 17 件）

### モデル変換（2 件）

| 関数 | 対応する .NET 11 API | 戻り値 | Feature | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `from_xml_str` | なし（`dotrs` 独自拡張） | `XmlResult<T>` | `xml` | XML 文字列のルート要素を指定型 `T: FromXml` へ変換 | [例](../../examples/System.Xml/XmlIoAndConvert.md#from_xml_str) |
| `to_xml_string` | なし（`dotrs` 独自拡張） | `XmlResult<String>` | `xml` | 指定型 `T: ToXml` をルート要素名付き XML 文字列へ出力 | [例](../../examples/System.Xml/XmlIoAndConvert.md#to_xml_string) |

### ストリーム I/O（6 件）

| 関数 | 対応する .NET 11 API | 戻り値 | Feature | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `read_from` | `XDocument.Load(Stream)` 相当 | `XmlResult<XDocument>` | `xml` | 既定設定で `Read` ストリームから文書を読み込み | [例](../../examples/System.Xml/XmlIoAndConvert.md#read_from) |
| `read_from_with_settings` | `XDocument.Load(XmlReader)` 相当 | `XmlResult<XDocument>` | `xml` | 設定付きで `Read` ストリームから文書を読み込み | [例](../../examples/System.Xml/XmlIoAndConvert.md#read_from_with_settings) |
| `read_lossless_from` | なし（`dotrs` 独自拡張） | `XmlResult<XDocument>` | `xml` | 無損失モードで `Read` ストリームから文書を読み込み | [例](../../examples/System.Xml/XmlIoAndConvert.md#read_lossless_from) |
| `write_to` | `XDocument.Save(Stream)` 相当 | `XmlResult<()>` | `xml` | 既定（UTF-8・`SaveOptions::None`）で `Write` へ出力 | [例](../../examples/System.Xml/XmlIoAndConvert.md#write_to) |
| `write_to_with_options` | `XDocument.Save(Stream, SaveOptions)` 拡張 | `XmlResult<()>` | `xml` | オプション・文字コード指定で `Write` へ出力 | [例](../../examples/System.Xml/XmlIoAndConvert.md#write_to_with_options) |
| `write_lossless_to` | なし（`dotrs` 独自拡張） | `XmlResult<()>` | `xml` | 元 BOM・文字コード保持のまま `Write` へ無損失出力 | [例](../../examples/System.Xml/XmlIoAndConvert.md#write_lossless_to) |

### ファイル・アトミック保存 I/O（9 件）

| 関数 | 対応する .NET 11 API | 戻り値 | Feature | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `load_file` | `XDocument.Load(string)` 相当 | `XmlResult<XDocument>` | `xml`（単体 `fs`） | 自動文字コード判別付きでファイルを読み込み | [例](../../examples/System.Xml/XmlIoAndConvert.md#load_file) |
| `load_file_with_settings` | `XDocument.Load(string)` + 設定 | `XmlResult<XDocument>` | `xml`（単体 `fs`） | 設定付き・クォータ事前検査付きでファイルを読み込み | [例](../../examples/System.Xml/XmlIoAndConvert.md#load_file_with_settings) |
| `load_file_lossless` | なし（`dotrs` 独自拡張） | `XmlResult<XDocument>` | `xml`（単体 `fs`） | 無損失モードでファイルを読み込み | [例](../../examples/System.Xml/XmlIoAndConvert.md#load_file_lossless) |
| `save_file` | `XDocument.Save(string)` 相当 | `XmlResult<()>` | `xml`（単体 `fs`） | UTF-8・`SaveOptions::None` でファイルへ保存 | [例](../../examples/System.Xml/XmlIoAndConvert.md#save_file) |
| `save_file_with_options` | `XDocument.Save(string, SaveOptions)` 相当 | `XmlResult<()>` | `xml`（単体 `fs`） | `SaveOptions` 指定付き・UTF-8 でファイルへ保存 | [例](../../examples/System.Xml/XmlIoAndConvert.md#save_file_with_options) |
| `save_file_with_encoding` | なし（`dotrs` 独自拡張） | `XmlResult<()>` | `xml`（単体 `fs`） | エンコーディングと `SaveOptions` 指定でファイルへ保存 | [例](../../examples/System.Xml/XmlIoAndConvert.md#save_file_with_encoding) |
| `save_atomic_file` | なし（`dotrs` 独自拡張） | `XmlResult<()>` | `xml`（単体 `fs`） | 一時ファイル経由で原子的に保存（UTF-8・整形） | [例](../../examples/System.Xml/XmlIoAndConvert.md#save_atomic_file) |
| `save_file_lossless` | なし（`dotrs` 独自拡張） | `XmlResult<()>` | `xml`（単体 `fs`） | 元 BOM・文字コード保持のままファイルへ無損失保存 | [例](../../examples/System.Xml/XmlIoAndConvert.md#save_file_lossless) |
| `save_atomic_file_lossless` | なし（`dotrs` 独自拡張） | `XmlResult<()>` | `xml`（単体 `fs`） | 元 BOM・文字コード保持のまま原子的に無損失保存 | [例](../../examples/System.Xml/XmlIoAndConvert.md#save_atomic_file_lossless) |

---

## メソッド詳細

### from_xml_str

```rust
pub fn from_xml_str<T: FromXml>(xml: &str) -> XmlResult<T>
```

XML 文字列を既定の `XmlReaderSettings` で解析し、ルート要素を [`FromXml`](./types/XmlTraits.md#fromxml) 実装型 `T` へ変換します。

* **引数：** `xml` — 解析対象の XML 文字列。
* **戻り値：** 復元された値 `Ok(T)`。
* **エラー条件・境界挙動：**
  * 構文エラー・DTD 検出（既定 `DtdPolicy::Prohibit`）・クォータ超過時は `XDocument::parse` のエラーをそのまま返します。
  * 文書にルート要素が存在しない場合は `Err(XmlErrorKind::MissingRootElement)` を返します。
  * `T::from_xml_element` がエラーを返した場合、エラーにまだパスが設定されていなければ `/{ルート要素のローカル名}` を `with_non_empty_path_if_absent` で補完します（[`XmlElementDecoder`](./types/XmlTraits.md#xmlelementdecodera) 等が設定済みのより詳細なパスは上書きしません）。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#from_xml_str)

### to_xml_string

```rust
pub fn to_xml_string<T: ToXml>(root_name: &str, value: &T) -> XmlResult<String>
```

[`ToXml`](./types/XmlTraits.md#toxml) 実装値 `value` をルート要素名 `root_name`（ローカル名 `XName::local(root_name)`）の `XDocument` に包み、既定の `SaveOptions::None`（インデント整形・重複 `xmlns` 抑制）で XML 文字列へシリアライズします。

* **引数：**
  * `root_name` — 生成するルート要素のローカル名。
  * `value` — シリアライズ対象の値参照。
* **戻り値：** 整形済み UTF-8 XML 文字列 `Ok(String)`。
* **エラー条件・境界挙動：** 内部で `XDocument::with_root(root).to_xml_string()` を呼び出します。不正な要素名・属性名・非許容 XML 文字などが含まれる場合はシリアライズエラー（`XmlError`）を返します。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#to_xml_string)

### read_from

```rust
pub fn read_from<R: Read>(reader: &mut R) -> XmlResult<XDocument>
```

既定の安全な `XmlReaderSettings`（`DtdPolicy::Prohibit`・`BomPolicy::AutoSkip`・`ConformanceLevel::Document`・文字検査有効・名前空間処理有効・既定 `XmlQuota`）を使用して、`Read` ストリームから `XDocument` を読み込みます。

* **引数：** `reader` — 入力バイトストリーム（`dotrs::System::IO::Read` 実装型）。
* **戻り値：** 構築された `Ok(XDocument)`。
* **エラー条件・境界挙動：** [`read_from_with_settings`](#read_from_with_settings) に `&XmlReaderSettings::default()` を委譲します。文字コードは BOM および XML 宣言から自動判別されます。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#read_from)

### read_from_with_settings

```rust
pub fn read_from_with_settings<R: Read>(
    reader: &mut R,
    settings: &XmlReaderSettings,
) -> XmlResult<XDocument>
```

指定した `XmlReaderSettings` を用いて、`Read` ストリームから上限バイト数検査付きで全データを読み込み、`XDocument::load_bytes_with_settings` で解析します。

* **引数：**
  * `reader` — 入力バイトストリーム（`dotrs::System::IO::Read` 実装型）。
  * `settings` — 準拠レベル・DTD 方針・BOM 方針・クォータ等の読み込み設定。
* **戻り値：** 構築された `Ok(XDocument)`。
* **エラー条件・境界挙動：**
  * 読込は 4,096 バイト単位のループで行われます。`settings.quota.max_characters_in_document > 0` のとき、バイト長が `max_chars.saturating_mul(4).saturating_add(4)` を超えた時点で `Err(XmlErrorKind::QuotaExceeded)` を返します。累積読込長が `usize` をオーバーフローする場合も `QuotaExceeded` です。
  * `reader.read` がバッファ長（4,096 バイト）を超えるバイト数を返した場合は `Err(XmlErrorKind::Io)` を返します。
  * 発生した `IoError` は `XmlError` へ変換され、元の `IoErrorKind` が保持されます。
  * デコード・解析時は BOM 不一致（`UnexpectedBom` / `EncodingMismatch`）、未対応文字コード（`UnsupportedEncoding`）、構文エラー、DTD 禁止（`DtdProhibited`）、ノード数上限超過（`QuotaExceeded`）等を返します。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#read_from_with_settings)

### read_lossless_from

```rust
pub fn read_lossless_from<R: Read>(reader: &mut R) -> XmlResult<XDocument>
```

既定の `XmlReaderSettings` を用いて、`Read` ストリームから無損失モードで `XDocument` を読み込みます。元の BOM バイト列・検出文字コード・空白・改行・属性引用符や並び順・コメント・処理命令が保持され、[`write_lossless_to`](#write_lossless_to) や [`save_file_lossless`](#save_file_lossless) で 1 バイト一致往復できます。

* **引数：** `reader` — 入力バイトストリーム（`dotrs::System::IO::Read` 実装型）。
* **戻り値：** 無損失保持モデルを持つ `Ok(XDocument)`。
* **エラー条件・境界挙動：** `XmlReaderSettings::default()` の `quota.max_characters_in_document`（既定 67,108,864 文字）でバイト上限を検査したあと、`XDocument::load_bytes_lossless_with_settings` を実行します。超過時は `Err(XmlErrorKind::QuotaExceeded)` を返します。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#read_lossless_from)

### write_to

```rust
pub fn write_to<W: Write>(writer: &mut W, doc: &XDocument) -> XmlResult<()>
```

`XDocument` を既定設定（`SaveOptions::None`・`XmlEncoding::Utf8` BOM なし）で `Write` ストリームへ書き出し、完了後に `flush()` を呼び出します。

* **引数：**
  * `writer` — 出力バイトストリーム（`dotrs::System::IO::Write` 実装型）。
  * `doc` — 書き出し対象の `XDocument`。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件・境界挙動：** [`write_to_with_options`](#write_to_with_options) へ `SaveOptions::None` と `XmlEncoding::Utf8` を渡します。書込・フラッシュ時の `IoError` は `XmlError` へ変換されます。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#write_to)

### write_to_with_options

```rust
pub fn write_to_with_options<W: Write>(
    writer: &mut W,
    doc: &XDocument,
    options: SaveOptions,
    encoding: XmlEncoding,
) -> XmlResult<()>
```

指定した `SaveOptions` および `XmlEncoding` で `XDocument` をバイト列へ変換して `Write` ストリームへ全バイト書き出し、`flush()` を呼び出します。

* **引数：**
  * `writer` — 出力バイトストリーム（`dotrs::System::IO::Write` 実装型）。
  * `doc` — 書き出し対象の `XDocument`。
  * `options` — 整形オプション（`SaveOptions::None` / `DisableFormatting` / `OmitDuplicateNamespaces`）。
  * `encoding` — 出力文字コード（`XmlEncoding::Utf8`, `Utf8Bom`, `Utf16Le`, `Utf16LeBom`, `Utf16Be`, `Utf16BeBom`, `ShiftJis`, `EucJp`, `Iso2022Jp`, `Latin1`, `Ascii`）。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件・境界挙動：**
  * 引数順は `(writer, doc, options, encoding)` です（[`save_file_with_encoding`](#save_file_with_encoding) とは `options` と `encoding` が逆順）。
  * 先頭 XML 宣言がある場合、`encoding="..."` 属性は指定文字コードの標準名へ自動更新されます。
  * 出力文字コードで表現できない文字が含まれる場合や、書込・フラッシュ時の `IoError` 発生時は `Err(XmlError)` を返します。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#write_to_with_options)

### write_lossless_to

```rust
pub fn write_lossless_to<W: Write>(writer: &mut W, doc: &XDocument) -> XmlResult<()>
```

無損失モードで保持された `XDocument` を、元の BOM および検出エンコーディングを保ったまま `Write` ストリームへ書き出し、`flush()` を呼び出します。

* **引数：**
  * `writer` — 出力バイトストリーム（`dotrs::System::IO::Write` 実装型）。
  * `doc` — 無損失モードで読み込まれた `XDocument`。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件・境界挙動：** `doc` が無損失モードで読み込まれていない場合は `Err(XmlErrorKind::InvalidOperation)` を返します。XML 宣言は書き換えられません。書込・フラッシュ時の `IoError` は `XmlError` へ変換されます。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#write_lossless_to)

### load_file

```rust
pub fn load_file(path: impl AsPath) -> XmlResult<XDocument>
```

既定の `XmlReaderSettings` と文字コード自動判別を用いて、指定パスのファイルから `XDocument` を読み込みます。

* **必要な Feature：** `xml`（`dotrs-xml` 単体利用時は `fs`）
* **引数：** `path` — 入力ファイルパス（`dotrs::System::IO::AsPath` 実装型：`&str`, `String`, `&Path`, `PathBuf` 等）。
* **戻り値：** 構築された `Ok(XDocument)`。
* **エラー条件・境界挙動：** [`load_file_with_settings`](#load_file_with_settings) に `&XmlReaderSettings::default()` を委譲します。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#load_file)

### load_file_with_settings

```rust
pub fn load_file_with_settings(
    path: impl AsPath,
    settings: &XmlReaderSettings,
) -> XmlResult<XDocument>
```

指定した `XmlReaderSettings` とクォータ事前サイズ検証付きでファイルから `XDocument` を読み込みます。

* **必要な Feature：** `xml`（`dotrs-xml` 単体利用時は `fs`）
* **引数：**
  * `path` — 入力ファイルパス（`dotrs::System::IO::AsPath` 実装型）。
  * `settings` — 読み込み設定（`quota.max_characters_in_document` をバイト事前上限にも使用）。
* **戻り値：** 構築された `Ok(XDocument)`。
* **エラー条件・境界挙動：**
  * `File::open` 直後に `file.len()` を確認し、`max_chars > 0` かつファイル長が `max_chars.saturating_mul(4).saturating_add(4)` を超える場合はメモリへ読み込まず即座に `Err(XmlErrorKind::QuotaExceeded)` を返します。
  * さらに `BufReader::new(file)` を経由して `read_bounded_bytes` でも同じ上限を検査し、読込中に肥大化するファイル等からも防御します。
  * ファイル不在・権限不足等の `IoError` は `XmlError` へ変換されます（`IoErrorKind` を保持）。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#load_file_with_settings)

### load_file_lossless

```rust
pub fn load_file_lossless(path: impl AsPath) -> XmlResult<XDocument>
```

既定の `XmlReaderSettings` を用いて、無損失モードで指定パスのファイルから `XDocument` を読み込みます。元の BOM・文字コード・書式を保持します。

* **必要な Feature：** `xml`（`dotrs-xml` 単体利用時は `fs`）
* **引数：** `path` — 入力ファイルパス（`dotrs::System::IO::AsPath` 実装型）。
* **戻り値：** 無損失保持モデルを持つ `Ok(XDocument)`。
* **エラー条件・境界挙動：** `XmlReaderSettings::default()` のクォータ上限で事前ファイル長検査およびストリーム境界検査を行ったあと、`XDocument::load_bytes_lossless_with_settings` で解析します。超過時は `Err(XmlErrorKind::QuotaExceeded)` を返します。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#load_file_lossless)

### save_file

```rust
pub fn save_file(path: impl AsPath, doc: &XDocument) -> XmlResult<()>
```

`XDocument` を UTF-8（BOM なし）・`SaveOptions::None`（インデント整形）で指定パスのファイルへ保存します。

* **必要な Feature：** `xml`（`dotrs-xml` 単体利用時は `fs`）
* **引数：**
  * `path` — 出力ファイルパス（`dotrs::System::IO::AsPath` 実装型）。
  * `doc` — 保存対象の `XDocument`。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件・境界挙動：** [`save_file_with_encoding`](#save_file_with_encoding) に `XmlEncoding::Utf8` と `SaveOptions::None` を渡して実行します。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#save_file)

### save_file_with_options

```rust
pub fn save_file_with_options(
    path: impl AsPath,
    doc: &XDocument,
    options: SaveOptions,
) -> XmlResult<()>
```

指定した `SaveOptions`・UTF-8（BOM なし）で `XDocument` をファイルへ保存します。

* **必要な Feature：** `xml`（`dotrs-xml` 単体利用時は `fs`）
* **引数：**
  * `path` — 出力ファイルパス（`dotrs::System::IO::AsPath` 実装型）。
  * `doc` — 保存対象の `XDocument`。
  * `options` — 整形オプション（`SaveOptions::None` / `DisableFormatting` / `OmitDuplicateNamespaces`）。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件・境界挙動：** [`save_file_with_encoding`](#save_file_with_encoding) に `XmlEncoding::Utf8` と `options` を渡して実行します。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#save_file_with_options)

### save_file_with_encoding

```rust
pub fn save_file_with_encoding(
    path: impl AsPath,
    doc: &XDocument,
    encoding: XmlEncoding,
    options: SaveOptions,
) -> XmlResult<()>
```

エンコーディングと `SaveOptions` を指定して、`XDocument` をファイルへ保存します。

* **必要な Feature：** `xml`（`dotrs-xml` 単体利用時は `fs`）
* **引数：**
  * `path` — 出力ファイルパス（`dotrs::System::IO::AsPath` 実装型）。
  * `doc` — 保存対象の `XDocument`。
  * `encoding` — 出力文字コード（`XmlEncoding::Utf8`, `Utf8Bom`, `Utf16Le`, `Utf16LeBom`, `Utf16Be`, `Utf16BeBom`, `ShiftJis`, `EucJp`, `Iso2022Jp`, `Latin1`, `Ascii`）。
  * `options` — 整形オプション（`SaveOptions`）。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件・境界挙動：**
  * 引数順は `(path, doc, encoding, options)` です（[`write_to_with_options`](#write_to_with_options) とは `encoding` と `options` が逆順）。
  * 内部で `doc.to_xml_bytes(encoding, options)?` と `File::write_all_bytes(path, &bytes)` を呼び出します。先頭 XML 宣言があれば `encoding="..."` 属性が自動更新されます。
  * 符号化エラーまたはファイル I/O エラー時は `Err(XmlError)` を返します。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#save_file_with_encoding)

### save_atomic_file

```rust
pub fn save_atomic_file(path: impl AsPath, doc: &XDocument) -> XmlResult<()>
```

`XDocument` を UTF-8（BOM なし）・`SaveOptions::None` でバイト列化し、`File::write_atomic` によって一時ファイル経由で原子的に保存します。

* **必要な Feature：** `xml`（`dotrs-xml` 単体利用時は `fs`）
* **引数：**
  * `path` — 出力ファイルパス（`dotrs::System::IO::AsPath` 実装型）。
  * `doc` — 保存対象の `XDocument`。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件・境界挙動：** シリアライズ失敗または一時ファイル書込・置換失敗時は `Err(XmlError)` を返します。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#save_atomic_file)

### save_file_lossless

```rust
pub fn save_file_lossless(path: impl AsPath, doc: &XDocument) -> XmlResult<()>
```

無損失保持モデルを持つ `XDocument` を、元の BOM・検出エンコーディングを保ったまま `File::write_all_bytes` でファイルへ保存します。

* **必要な Feature：** `xml`（`dotrs-xml` 単体利用時は `fs`）
* **引数：**
  * `path` — 出力ファイルパス（`dotrs::System::IO::AsPath` 実装型）。
  * `doc` — 無損失モードで読み込まれた `XDocument`。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件・境界挙動：** `doc` が無損失モードで読み込まれていない場合は `Err(XmlErrorKind::InvalidOperation)` を返します。ファイル I/O エラー時は `Err(XmlError)` を返します。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#save_file_lossless)

### save_atomic_file_lossless

```rust
pub fn save_atomic_file_lossless(path: impl AsPath, doc: &XDocument) -> XmlResult<()>
```

無損失保持モデルを持つ `XDocument` を、元の BOM・検出エンコーディングを保ったまま `File::write_atomic` で原子的に保存します。

* **必要な Feature：** `xml`（`dotrs-xml` 単体利用時は `fs`）
* **引数：**
  * `path` — 出力ファイルパス（`dotrs::System::IO::AsPath` 実装型）。
  * `doc` — 無損失モードで読み込まれた `XDocument`。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件・境界挙動：** `doc` が無損失モードで読み込まれていない場合は `Err(XmlErrorKind::InvalidOperation)` を返します。一時ファイル書込・置換失敗時は `Err(XmlError)` を返します。

[コード例を見る](../../examples/System.Xml/XmlIoAndConvert.md#save_atomic_file_lossless)
