[仕様トップ](../../index.md) > [System.Xml](../index.md) > XmlWriterSettings ｜ [この型のコード例一覧へ](../../../examples/System.Xml/types/XmlWriterSettings.md)

# XmlWriterSettings / SaveOptions

[`XmlWriter`](../XmlWriter.md) の出力整形・文字コード・BOM・準拠レベル・文字検証を制御する設定構造体 `XmlWriterSettings` と、`XDocument` / `XElement` のシリアライズ時に使用する整形オプション列挙型 `SaveOptions` を収録します。

* **名前空間：** `dotrs::System::Xml`（`dotrs::prelude` 非収録のため明示インポートが必要です）
* **必要な Cargo Feature：** `xml`（`encoding` および `fs` を自動有効化。`default` / `offline` に含まれます）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`XmlWriterSettings` の公開フィールドとビルダー API：** .NET のプロパティセッターに代わり、全 9 フィールドを `pub` としつつ、メソッドチェーン構築用の `with_*` ビルダーメソッドを提供します。文字列フィールド（`indent_chars` / `new_line_chars`）を保持するため、`new()` および `with_*` は `const fn` ではありません。
> * **文字コード・BOM の直接制御：** .NET の `Encoding` オブジェクト参照に代わり、`dotrs` 独自の `XmlEncoding` 列挙型と `write_utf8_bom` フラグを組み合わせて指定します。`XmlWriter::into_bytes` では、先頭 XML 宣言が存在する場合に `encoding="..."` 属性が `encoding.header_name()` へ自動整合されます。
> * **`SaveOptions` はビットフラグではなく 3 値列挙型：** .NET の `System.Xml.Linq.SaveOptions`（`[Flags]`）とは異なり、純粋な 3 バリアント列挙型として定義されています。現在の `dotrs` 実装では `XDocument` / `XElement` シリアライズ時に重複 `xmlns` 宣言の抑制が常に有効であり、`SaveOptions::None` と `SaveOptions::OmitDuplicateNamespaces` はどちらもインデント整形出力、`SaveOptions::DisableFormatting` は非インデントのコンパクト出力を行います。
> * **公開定数：** `XmlWriterSettings` および `SaveOptions` に公開定数はありません。

---

## XmlWriterSettings

* **対応する .NET 11 型：** `System.Xml.XmlWriterSettings`
* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`
* **手動トレイト実装：** `Default`（`Self::new()` を呼び出します）

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct XmlWriterSettings {
    pub indent: bool,
    pub indent_chars: String,
    pub new_line_chars: String,
    pub omit_xml_declaration: bool,
    pub encoding: XmlEncoding,
    pub write_utf8_bom: bool,
    pub conformance_level: ConformanceLevel,
    pub new_line_on_attributes: bool,
    pub check_characters: bool,
}
```

### フィールド一覧（XmlWriterSettings）

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `indent` | `bool` | `false` | `true` の場合、要素・コメント・処理命令・DOCTYPE の間に改行とインデントを挿入します（混在コンテンツ内は抑止） |
| `indent_chars` | `String` | `"  "`（半角空白 2 文字） | 1 段分のインデント文字列。`XmlWriter::create_for_string` 使用かつ `check_characters == true` の場合、空白とタブ以外はエラーになります |
| `new_line_chars` | `String` | `"\n"`（LF） | 改行文字列。`XmlWriter::create_for_string` 使用かつ `check_characters == true` の場合、`'\r'` と `'\n'` 以外はエラーになります |
| `omit_xml_declaration` | `bool` | `false` | `true` の場合、`write_start_document` 系を呼んでも XML 宣言を出力しません |
| `encoding` | `XmlEncoding` | `XmlEncoding::Utf8` | XML 宣言の `encoding` 属性値および `into_bytes` 時の出力文字エンコーディング |
| `write_utf8_bom` | `bool` | `false` | `encoding == XmlEncoding::Utf8` かつ `true` の場合、`into_bytes` 出力の先頭に UTF-8 BOM（`EF BB BF`）を付与します（`Utf8Bom` 指定時は本フラグにかかわらず付与） |
| `conformance_level` | `ConformanceLevel` | `ConformanceLevel::Document` | 出力する XML の準拠レベル（`Document` では複数ルート要素およびルート外の非空白テキスト・CDATA を拒否） |
| `new_line_on_attributes` | `bool` | `false` | `indent == true` かつ `true` の場合、各属性（および自動 `xmlns` 宣言）の前に改行とインデントを挿入します |
| `check_characters` | `bool` | `true` | `true` の場合、テキスト・属性値・CDATA・コメント・処理命令データへの XML 1.0 非許容文字混入、および `create_for_string` 時の設定文字列妥当性を検査します |

### メソッド一覧（XmlWriterSettings）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `XmlWriterSettings()` | `Self` | 既定の書き出し設定を生成します | [例](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_new) |
| `with_indent` | `Indent` プロパティ設定 | `Self` | インデント出力の有効・無効を設定します | [例](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_indent) |
| `with_indent_chars` | `IndentChars` プロパティ設定 | `Self` | 1 段分のインデント文字列を設定します | [例](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_indent_chars) |
| `with_new_line_chars` | `NewLineChars` プロパティ設定 | `Self` | 出力に使用する改行文字列を設定します | [例](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_new_line_chars) |
| `with_omit_xml_declaration` | `OmitXmlDeclaration` プロパティ設定 | `Self` | XML 宣言出力の省略可否を設定します | [例](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_omit_xml_declaration) |
| `with_encoding` | `Encoding` プロパティ設定 | `Self` | 出力文字エンコーディングを設定します | [例](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_encoding) |
| `with_write_utf8_bom` | `UTF8Encoding(bool)` 相当 | `Self` | `XmlEncoding::Utf8` 出力時の先頭 BOM 付与を設定します | [例](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_write_utf8_bom) |
| `with_conformance_level` | `ConformanceLevel` プロパティ設定 | `Self` | 文書全体の準拠レベルを設定します | [例](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_conformance_level) |
| `with_new_line_on_attributes` | `NewLineOnAttributes` プロパティ設定 | `Self` | インデント時の属性ごと改行出力を設定します | [例](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_new_line_on_attributes) |
| `with_check_characters` | `CheckCharacters` プロパティ設定 | `Self` | XML 1.0 非許容文字の検証可否を設定します | [例](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_check_characters) |

---

## SaveOptions

* **対応する .NET 11 型：** `System.Xml.Linq.SaveOptions`（`dotrs` では単一統合名前空間 `System::Xml` に配置）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`
* **公開メソッド：** なし（純粋な列挙型）

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub enum SaveOptions {
    #[default]
    None,
    DisableFormatting,
    OmitDuplicateNamespaces,
}
```

### バリアント一覧（SaveOptions）

| バリアント | 既定 | 説明 |
| :--- | :---: | :--- |
| `None` | ○ | インデント整形ありで出力します（重複 `xmlns` 宣言も自動抑制） |
| `DisableFormatting` | — | インデントおよび改行挿入を行わないコンパクト形式で出力します（重複 `xmlns` 宣言は自動抑制） |
| `OmitDuplicateNamespaces` | — | インデント整形ありで出力し、重複 `xmlns` 宣言を明示的に抑制します（現行実装では `None` と同一出力） |

### saveoptions_usage
[コード例を見る](../../../examples/System.Xml/types/XmlWriterSettings.md#saveoptions_usage)

`SaveOptions` は `XDocument::to_xml_string_with_options`・`XDocument::to_xml_bytes`・`XElement` 系出力関数・`write_to_with_options`・`save_file_with_options`・`save_file_with_encoding` の引数として渡します。`Option::None` との名前衝突を避けるため、`SaveOptions::*` のグロブインポートは行わず、常に `SaveOptions::None` と完全修飾で指定してください。

---

## メソッド詳細

### xmlwritersettings_new
[コード例を見る](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_new)

```rust
pub fn new() -> Self
```

既定の書き出し設定（`indent: false`, `indent_chars: "  "`, `new_line_chars: "\n"`, `omit_xml_declaration: false`, `encoding: XmlEncoding::Utf8`, `write_utf8_bom: false`, `conformance_level: ConformanceLevel::Document`, `new_line_on_attributes: false`, `check_characters: true`）で `XmlWriterSettings` を生成します。`Default::default()` も同じ値を返します。

* **引数：** なし
* **戻り値：** 既定設定の `XmlWriterSettings`

### xmlwritersettings_with_indent
[コード例を見る](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_indent)

```rust
pub fn with_indent(mut self, indent: bool) -> Self
```

要素・コメント・処理命令・DOCTYPE のインデント整形出力を有効または無効に設定します。

* **引数：**
  * `indent: bool` — `true` でインデント整形を有効化、`false` で無効化
* **戻り値：** 更新された `XmlWriterSettings`

### xmlwritersettings_with_indent_chars
[コード例を見る](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_indent_chars)

```rust
pub fn with_indent_chars(mut self, chars: impl Into<String>) -> Self
```

インデント 1 階層あたりに出力する文字列を設定します。

* **引数：**
  * `chars: impl Into<String>` — インデント文字列（既定 `"  "`）
* **戻り値：** 更新された `XmlWriterSettings`
* **境界挙動：** 本メソッド自体は文字検証を行いません。[`XmlWriter::create_for_string`](../XmlWriter.md#create_for_string) に渡した際、`check_characters == true` かつ `' '` と `'\t'` 以外の文字が含まれていると `XmlErrorKind::InvalidValue` が返ります。

### xmlwritersettings_with_new_line_chars
[コード例を見る](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_new_line_chars)

```rust
pub fn with_new_line_chars(mut self, chars: impl Into<String>) -> Self
```

インデント時および属性改行時に使用する改行文字列を設定します。

* **引数：**
  * `chars: impl Into<String>` — 改行文字列（既定 `"\n"`。CRLF が必要な場合は `"\r\n"`）
* **戻り値：** 更新された `XmlWriterSettings`
* **境界挙動：** 本メソッド自体は文字検証を行いません。[`XmlWriter::create_for_string`](../XmlWriter.md#create_for_string) に渡した際、`check_characters == true` かつ `'\r'` と `'\n'` 以外の文字が含まれていると `XmlErrorKind::InvalidValue` が返ります。

### xmlwritersettings_with_omit_xml_declaration
[コード例を見る](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_omit_xml_declaration)

```rust
pub fn with_omit_xml_declaration(mut self, omit: bool) -> Self
```

XML 宣言（`<?xml version="1.0" ...?>`）の出力を省略するかどうかを設定します。

* **引数：**
  * `omit: bool` — `true` で XML 宣言を出力しない、`false` で出力する
* **戻り値：** 更新された `XmlWriterSettings`

### xmlwritersettings_with_encoding
[コード例を見る](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_encoding)

```rust
pub fn with_encoding(mut self, encoding: XmlEncoding) -> Self
```

XML 宣言の `encoding` 属性値および [`XmlWriter::into_bytes`](../XmlWriter.md#into_bytes) で変換する出力文字エンコーディングを設定します。

* **引数：**
  * `encoding: XmlEncoding` — 出力先文字エンコーディング（`Utf8`, `Utf8Bom`, `Utf16Le`, `Utf16LeBom`, `Utf16Be`, `Utf16BeBom`, `ShiftJis`, `EucJp`, `Iso2022Jp`, `Latin1`, `Ascii`）
* **戻り値：** 更新された `XmlWriterSettings`

### xmlwritersettings_with_write_utf8_bom
[コード例を見る](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_write_utf8_bom)

```rust
pub fn with_write_utf8_bom(mut self, write_bom: bool) -> Self
```

`encoding` が `XmlEncoding::Utf8` の場合に、[`XmlWriter::into_bytes`](../XmlWriter.md#into_bytes) の出力先頭へ UTF-8 BOM（`EF BB BF`）を付与するかどうかを設定します。

* **引数：**
  * `write_bom: bool` — `true` で UTF-8 BOM を付与、`false` で付与しない
* **戻り値：** 更新された `XmlWriterSettings`
* **境界挙動：** `encoding` が `XmlEncoding::Utf8Bom` の場合は本設定が `false` でも BOM が付与されます。

### xmlwritersettings_with_conformance_level
[コード例を見る](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_conformance_level)

```rust
pub fn with_conformance_level(mut self, level: ConformanceLevel) -> Self
```

書き出し時の XML 準拠レベルを設定します。`ConformanceLevel::Document` では単一ルート要素を強制し、複数ルート要素やルート外の非空白テキスト・CDATA をエラーで拒否します。`ConformanceLevel::Fragment` では複数トップレベル要素やルート外テキスト・CDATA を許容します。

* **引数：**
  * `level: ConformanceLevel` — 適用する準拠レベル（既定 `ConformanceLevel::Document`）
* **戻り値：** 更新された `XmlWriterSettings`

### xmlwritersettings_with_new_line_on_attributes
[コード例を見る](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_new_line_on_attributes)

```rust
pub fn with_new_line_on_attributes(mut self, on_attr: bool) -> Self
```

インデント有効時に各属性および自動 `xmlns` 宣言を個別の行へ折り返して出力するかどうかを設定します。

* **引数：**
  * `on_attr: bool` — `true` で属性ごとに改行、`false` で半角空白区切り
* **戻り値：** 更新された `XmlWriterSettings`
* **境界挙動：** `indent` が `false` の場合、本設定が `true` であっても属性の改行は行われず半角空白区切りになります。

### xmlwritersettings_with_check_characters
[コード例を見る](../../../examples/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_check_characters)

```rust
pub fn with_check_characters(mut self, check: bool) -> Self
```

書き出し時の XML 1.0 非許容文字検査および [`XmlWriter::create_for_string`](../XmlWriter.md#create_for_string) における `indent_chars` / `new_line_chars` の検査を有効または無効に設定します。

* **引数：**
  * `check: bool` — `true` で検証有効（既定）、`false` で検証無効
* **戻り値：** 更新された `XmlWriterSettings`
* **境界挙動：** 通常運用では XML 整形式性を保護するため `true` のまま維持してください。
