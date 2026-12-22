[仕様トップ](../index.md) > [System.Xml](./index.md) > XmlWriter ｜ [このクラスのコード例一覧へ](../../examples/System.Xml/XmlWriter.md)

# XmlWriter

非再帰の状態機械ベースで構築された XML 1.0 第 5 版・Namespaces in XML 1.0 準拠のストリーミング XML ライターです。要素・属性・名前空間宣言・テキスト・CDATA 区間・コメント・処理命令・DOCTYPE 宣言・生マークアップをメモリ内 UTF-8 バッファへ逐次書き出し、最終的に `String` または指定 `XmlEncoding`（BOM オプション対応）の `Vec<u8>` として取得できます。

* **名前空間：** `dotrs::System::Xml`（`dotrs::prelude` 非収録のため、`use dotrs::System::Xml::XmlWriter;` または `use dotrs::System::Xml::*;` で明示的にインポートしてください）
* **対応する .NET 11 型：** `System.Xml.XmlWriter`
* **必要な Cargo Feature：** `xml`（`encoding` および `fs` を自動有効化。`default` / `offline` に含まれます）
* **導出・標準トレイト実装：** なし（`Clone` / `Debug` / `Default` / `PartialEq` / `Eq` は未実装。所有フィールドに基づく自動トレイト `Send` / `Sync` のみ適用）
* **関連設定型：** [`XmlWriterSettings`](./types/XmlWriterSettings.md)

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点とセキュリティ設計**
> * **非再帰・メモリバッファ完結型：** .NET の抽象クラス `System.Xml.XmlWriter` と `IDisposable` 継承階層を廃し、単一の具象構造体として設計されています。出力先は内部の UTF-8 文字列バッファに蓄積され、`into_string` または `into_bytes` で所有権を消費して取り出します（呼び出し時点で未閉じの要素があれば `write_end_document` を自動実行して閉じます）。
> * **例外廃止と `XmlResult<T>` 返却：** 状態遷移違反・不正な XML 名・非許容制御文字・予約名前空間の不正束縛・終端列混入（`]]>` / `--` / `?>` / `]>`）はパニックや例外を起こさず、`XmlError`（`XmlErrorKind` 付き）を返します。
> * **既定の安全性と出力検証：** 既定設定（[`XmlWriterSettings::new`](./types/XmlWriterSettings.md#xmlwritersettings_new)）では `check_characters = true`・`conformance_level = ConformanceLevel::Document`・`encoding = XmlEncoding::Utf8`（BOM なし）です。`Document` モードでは複数ルート要素やルート外の非空白テキスト・CDATA を拒否します。また `create_for_string` を使うことで `indent_chars` および `new_line_chars` の妥当性も生成時に検証できます。
> * **インジェクション・構文破壊防止：** テキストの `&`・`<`・`>`・`\r`、属性値の `&`・`<`・`>`・`"`・`\t`・`\n`・`\r` を自動エスケープします（ただし `write_raw` は意図的に無エスケープ・無文字検査で直接追記するため、信頼できるマークアップ以外には使用しないでください）。
> * **名前空間宣言の遅延出力と上書き抑止：** `write_start_element_ns` および `write_attribute_string_ns` で自動登録された `xmlns` 宣言は開始タグが閉じられる直前（`flush`・属性以外のコンテンツ出力・要素終了時）にまとめて書き出されます。同一要素内で `write_attribute_string` により明示的に `xmlns` / `xmlns:prefix` を指定した場合、保留中の同接頭辞の自動宣言は置き換えられます。
> * **空要素の短縮表記：** 内容を持たない要素を `write_end_element` で閉じると ` />`（スラッシュ前に半角空白 1 文字）で短縮出力されます。明示的な `</tag>` が必要な場合は `write_full_end_element` を使用します。
> * **公開フィールド・定数：** `XmlWriter` に公開フィールドおよび公開定数はありません（予約済み名前空間 URI には同名前空間の定数 `XML_NS_URI` / `XMLNS_URI` を利用します）。

## メソッド一覧

### 生成（コンストラクタ）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new_string` | `XmlWriter.Create(StringBuilder)` 相当 | `Self` | 既定設定（UTF-8 BOM なし・非インデント）で文字列ライターを生成します | [例](../../examples/System.Xml/XmlWriter.md#new_string) |
| `with_settings` | `XmlWriter.Create(StringBuilder, XmlWriterSettings)` 相当 | `Self` | 指定した [`XmlWriterSettings`](./types/XmlWriterSettings.md) で文字列ライターを生成します | [例](../../examples/System.Xml/XmlWriter.md#with_settings) |
| `create_for_string` | `XmlWriter.Create(StringBuilder, XmlWriterSettings)` 相当 | `XmlResult<Self>` | 設定値（`indent_chars` / `new_line_chars`）を検証したうえで文字列ライターを生成します | [例](../../examples/System.Xml/XmlWriter.md#create_for_string) |

### 文書境界・DOCTYPE

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `write_start_document` | `WriteStartDocument()` | `XmlResult<()>` | `encoding` 属性付き XML 宣言を書き出します | [例](../../examples/System.Xml/XmlWriter.md#write_start_document) |
| `write_start_document_standalone` | `WriteStartDocument(bool)` | `XmlResult<()>` | `standalone="yes"` / `"no"` 付き XML 宣言を書き出します | [例](../../examples/System.Xml/XmlWriter.md#write_start_document_standalone) |
| `write_end_document` | `WriteEndDocument()` | `XmlResult<()>` | 未閉じの要素をすべて自動クローズし、ライターを終了状態へ遷移させます | [例](../../examples/System.Xml/XmlWriter.md#write_end_document) |
| `write_doctype` | `WriteDocType(...)` | `XmlResult<()>` | ルート要素前に `<!DOCTYPE ...>` 宣言を書き出します | [例](../../examples/System.Xml/XmlWriter.md#write_doctype) |

### 要素・属性

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `write_start_element` | `WriteStartElement(string)` | `XmlResult<()>` | 名前空間非指定（または QName 指定）の開始要素を書き出します | [例](../../examples/System.Xml/XmlWriter.md#write_start_element) |
| `write_start_element_ns` | `WriteStartElement(string, string, string)` | `XmlResult<()>` | 名前空間 URI・接頭辞付きの開始要素を書き出し、必要な `xmlns` 宣言を予約します | [例](../../examples/System.Xml/XmlWriter.md#write_start_element_ns) |
| `write_attribute_string` | `WriteAttributeString(string, string)` | `XmlResult<()>` | QName 指定の属性（`xmlns` / `xmlns:p` 宣言を含む）を現在の開始タグに書き出します | [例](../../examples/System.Xml/XmlWriter.md#write_attribute_string) |
| `write_attribute_string_ns` | `WriteAttributeString(string, string, string, string)` | `XmlResult<()>` | 名前空間 URI・接頭辞付きの属性を現在の開始タグに書き出し、必要な `xmlns` 宣言を予約します | [例](../../examples/System.Xml/XmlWriter.md#write_attribute_string_ns) |
| `write_end_element` | `WriteEndElement()` | `XmlResult<()>` | 現在の要素を閉じます（内容が空なら ` />` に短縮出力） | [例](../../examples/System.Xml/XmlWriter.md#write_end_element) |
| `write_full_end_element` | `WriteFullEndElement()` | `XmlResult<()>` | 現在の要素を内容が空でも明示的な `</tag>` で閉じます | [例](../../examples/System.Xml/XmlWriter.md#write_full_end_element) |
| `write_element_string` | `WriteElementString(string, string)` | `XmlResult<()>` | 単純テキスト要素 `<name>value</name>`（空値時は `<name />`）を書き出します | [例](../../examples/System.Xml/XmlWriter.md#write_element_string) |

### テキスト・特殊ノード・生出力

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `write_string` | `WriteString(string)` | `XmlResult<()>` | XML テキストとして `&`, `<`, `>`, `\r` をエスケープして書き出します | [例](../../examples/System.Xml/XmlWriter.md#write_string) |
| `write_cdata` | `WriteCData(string)` | `XmlResult<()>` | `<![CDATA[...]]>` 区間を書き出します | [例](../../examples/System.Xml/XmlWriter.md#write_cdata) |
| `write_comment` | `WriteComment(string)` | `XmlResult<()>` | `<!--...-->` コメントを書き出します | [例](../../examples/System.Xml/XmlWriter.md#write_comment) |
| `write_processing_instruction` | `WriteProcessingInstruction(string, string)` | `XmlResult<()>` | `<?target data?>` 処理命令を書き出します | [例](../../examples/System.Xml/XmlWriter.md#write_processing_instruction) |
| `write_raw` | `WriteRaw(string)` | `XmlResult<()>` | 生の XML マークアップを無エスケープで直接書き出します | [例](../../examples/System.Xml/XmlWriter.md#write_raw) |

### フラッシュ・出力取り出し

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `flush` | `Flush()` | `XmlResult<()>` | 未閉じの開始タグを確定し、保留中の `xmlns` 宣言を出力します | [例](../../examples/System.Xml/XmlWriter.md#flush) |
| `into_string` | `StringBuilder.ToString()` 相当 | `XmlResult<String>` | 必要に応じて文書を自動クローズし、蓄積した XML 文字列を返します | [例](../../examples/System.Xml/XmlWriter.md#into_string) |
| `into_bytes` | エンコード済みバイト列出力（独自拡張） | `XmlResult<Vec<u8>>` | 設定された `XmlEncoding` と BOM 指定に従ってバイト列へ変換して返します | [例](../../examples/System.Xml/XmlWriter.md#into_bytes) |

---

## メソッド詳細

### new_string
[コード例を見る](../../examples/System.Xml/XmlWriter.md#new_string)

```rust
pub fn new_string() -> Self
```

既定設定（[`XmlWriterSettings::new`](./types/XmlWriterSettings.md#xmlwritersettings_new)：非インデント・改行 `"\n"`・XML 宣言出力・UTF-8 BOM なし・`ConformanceLevel::Document`・文字検査有効）で新しい `XmlWriter` を生成します。

* **引数：** なし
* **戻り値：** 初期状態（`Start`）の `XmlWriter`

### with_settings
[コード例を見る](../../examples/System.Xml/XmlWriter.md#with_settings)

```rust
pub fn with_settings(settings: XmlWriterSettings) -> Self
```

指定した [`XmlWriterSettings`](./types/XmlWriterSettings.md) をそのまま保持して `XmlWriter` を生成します。設定値の文字検証を行わずに構築するため、信頼できる設定や `XmlWriterSettings::new` からのビルダー構築に適しています。

* **引数：**
  * `settings: XmlWriterSettings` — 適用する書き出し設定
* **戻り値：** 初期状態の `XmlWriter`
* **境界挙動：** `indent_chars` や `new_line_chars` の妥当性を生成時に検査したい場合は [`create_for_string`](#create_for_string) を使用してください。

### create_for_string
[コード例を見る](../../examples/System.Xml/XmlWriter.md#create_for_string)

```rust
pub fn create_for_string(settings: XmlWriterSettings) -> XmlResult<Self>
```

設定値を検証したうえで `XmlWriter` を生成します。

* **引数：**
  * `settings: XmlWriterSettings` — 検証および適用する書き出し設定
* **戻り値：** 検証に成功した場合は `Ok(XmlWriter)`
* **エラー条件：** `settings.check_characters` が `true` のとき、以下に該当すると `XmlErrorKind::InvalidValue` を返します：
  * `settings.indent_chars` に半角空白 `' '` およびタブ `'\t'` 以外の文字が含まれる場合
  * `settings.new_line_chars` に `'\r'` および `'\n'` 以外の文字が含まれる場合

### write_start_document
[コード例を見る](../../examples/System.Xml/XmlWriter.md#write_start_document)

```rust
pub fn write_start_document(&mut self) -> XmlResult<()>
```

文書の先頭に XML 宣言（`<?xml version="1.0" encoding="..."?>`）を書き出します。`encoding` 属性値は `settings.encoding.header_name()`（例：`"UTF-8"`, `"UTF-16"`, `"Shift_JIS"`, `"EUC-JP"`, `"ISO-2022-JP"`, `"ISO-8859-1"`, `"US-ASCII"`）から自動決定されます。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** 文書先頭以外の状態（既に開始要素・コメント・処理命令・DOCTYPE・テキスト・生出力・宣言を書き出した後、またはクローズ後）で呼び出した場合は `XmlErrorKind::InvalidOperation` を返します。
* **境界挙動：** `settings.omit_xml_declaration` が `true` の場合は宣言文字列を出力せず、内部状態のみをプロログ状態へ遷移させて `Ok(())` を返します（その場合でも 2 回目の呼び出しは `InvalidOperation` になります）。

### write_start_document_standalone
[コード例を見る](../../examples/System.Xml/XmlWriter.md#write_start_document_standalone)

```rust
pub fn write_start_document_standalone(&mut self, standalone: bool) -> XmlResult<()>
```

`standalone` 属性付きの XML 宣言（`<?xml version="1.0" encoding="..." standalone="yes"?>` または `standalone="no"`）を書き出します。

* **引数：**
  * `standalone: bool` — `true` で `standalone="yes"`、`false` で `standalone="no"`
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** 文書先頭以外の状態（既に開始要素・コメント・処理命令・DOCTYPE・テキスト・生出力・宣言を書き出した後、またはクローズ後）で呼び出した場合は `XmlErrorKind::InvalidOperation` を返します。
* **境界挙動：** `settings.omit_xml_declaration` が `true` の場合は宣言文字列を出力せず、内部状態のみをプロログ状態へ遷移させて `Ok(())` を返します（その場合でも 2 回目の呼び出しは `InvalidOperation` になります）。

### write_end_document
[コード例を見る](../../examples/System.Xml/XmlWriter.md#write_end_document)

```rust
pub fn write_end_document(&mut self) -> XmlResult<()>
```

現在開いている未閉じの要素をすべて [`write_end_element`](#write_end_element) で自動クローズし、ライターを終了状態（`Closed`）へ遷移させます。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** 保留中の `xmlns` 宣言 URI に非許容文字が含まれている場合等、自動クローズ時の `write_end_element` が返したエラーをそのまま伝播します。
* **境界挙動：** 既に終了状態の場合は何もせず `Ok(())` を返します（冪等）。また `Document` モードであってもルート要素未出力のまま呼び出した場合に `MissingRootElement` エラーは返しません。

### write_start_element
[コード例を見る](../../examples/System.Xml/XmlWriter.md#write_start_element)

```rust
pub fn write_start_element(&mut self, name: &str) -> XmlResult<()>
```

名前空間 URI の自動宣言を行わず、指定した XML 名（または QName）で開始タグ `<name` を書き出します。

* **引数：**
  * `name: &str` — XML 1.0 `Name` として妥当な要素名（最大 65,536 バイト）
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * `name` が空文字列、または XML 1.0 `Name` 規則に違反する文字を含む場合：`XmlErrorKind::InvalidName`
  * `name` が 65,536 バイトを超える場合：`XmlErrorKind::QuotaExceeded`
  * ライターが終了状態の場合：`XmlErrorKind::InvalidOperation`
  * `settings.conformance_level == ConformanceLevel::Document` で、既にルート要素を閉じた後に 2 つ目のルート要素を開始した場合：`XmlErrorKind::MultipleRootElements`
  * 直前に開いていた開始タグの保留中 `xmlns` 宣言に非許容文字が含まれる場合：`XmlErrorKind::InvalidCharacter`
* **境界挙動：** `settings.indent == true` の場合、XML 宣言直後のルート要素前には `new_line_chars` を挿入し、子要素前には親要素が混在コンテンツ（テキストまたは CDATA 出力済み）でなければ `new_line_chars` と深さ分の `indent_chars` を挿入します。

### write_start_element_ns
[コード例を見る](../../examples/System.Xml/XmlWriter.md#write_start_element_ns)

```rust
pub fn write_start_element_ns(
    &mut self,
    prefix: Option<&str>,
    local_name: &str,
    ns_uri: &str,
) -> XmlResult<()>
```

名前空間接頭辞・ローカル名・名前空間 URI を指定して開始要素を書き出します。必要に応じて `xmlns` または `xmlns:prefix` 宣言を保留キューに登録し、開始タグが閉じる直前に出力します。

* **引数：**
  * `prefix: Option<&str>` — 名前空間接頭辞（`None` または `Some("")` はデフォルト名前空間扱い）
  * `local_name: &str` — ローカル要素名（NCName、最大 65,536 バイト）
  * `ns_uri: &str` — 名前空間 URI（空文字列でデフォルト名前空間の解除または無名前空間）
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * `local_name` または非空の `prefix` が空・NCName 違反の場合：`XmlErrorKind::InvalidName`（65,536 バイト超過時は `XmlErrorKind::QuotaExceeded`）
  * Namespaces in XML 1.0 の予約規則に違反する束縛（接頭辞 `"xmlns"` の再宣言、`"xml"` への `XML_NS_URI` 以外の束縛、他接頭辞やデフォルト名前空間への `XML_NS_URI` / `XMLNS_URI` 束縛）：`XmlErrorKind::InvalidNamespace`
  * ライターが終了状態の場合：`XmlErrorKind::InvalidOperation`
  * `Document` モードで複数ルート要素を書き出した場合：`XmlErrorKind::MultipleRootElements`
  * 直前の開いたタグや自要素の保留 `xmlns` 宣言を閉じる際に URI に非許容文字が含まれる場合：`XmlErrorKind::InvalidCharacter`
* **境界挙動：**
  * `ns_uri` が空かつ接頭辞なしのとき、現在の親スコープでデフォルト名前空間が非空に設定されている場合にのみ `xmlns=""` が自動予約されます。
  * 接頭辞 `"xml"` かつ `ns_uri == XML_NS_URI` の組み合わせは予約済みのため `xmlns:xml=...` を出力しません。
  * 既に同一の `(prefix, ns_uri)` が有効なスコープに束縛されている場合は重複する `xmlns` 宣言を出力しません。
  * `ns_uri` が空かつ接頭辞ありの場合は自動 `xmlns` 宣言を追加せず、`prefix:local_name` のみ出力します。

### write_attribute_string
[コード例を見る](../../examples/System.Xml/XmlWriter.md#write_attribute_string)

```rust
pub fn write_attribute_string(&mut self, name: &str, value: &str) -> XmlResult<()>
```

現在開いている開始タグへ QName 指定の属性 `name="value"` を書き出します。`value` 内の `&`・`<`・`>`・`"`・`\t`・`\n`・`\r` はそれぞれ `&amp;`・`&lt;`・`&gt;`・`&quot;`・`&#x9;`・`&#xA;`・`&#xD;` にエスケープされます。

* **引数：**
  * `name: &str` — QName として妥当な属性名（最大 65,536 バイト。`xmlns` および `xmlns:prefix` も可）
  * `value: &str` — 属性値
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * 開始要素の直後（属性出力可能状態）以外で呼び出した場合：`XmlErrorKind::InvalidOperation`
  * `name` が空・複数コロン・先頭/末尾コロン・NCName 違反の場合：`XmlErrorKind::InvalidName`（65,536 バイト超過時は `XmlErrorKind::QuotaExceeded`）
  * `name` が `"xmlns"` または `"xmlns:prefix"` のときに予約名前空間規則違反または `xmlns:p=""` による解除を試みた場合：`XmlErrorKind::InvalidNamespace`
  * `settings.check_characters == true` で `value` に XML 1.0 非許容文字が含まれる場合：`XmlErrorKind::InvalidCharacter`
* **境界挙動：**
  * `settings.indent && settings.new_line_on_attributes` が `true` の場合は属性の前に改行と現在深度分のインデントを出力し、それ以外は半角空白 1 文字を出力します。
  * 明示的に `xmlns` または `xmlns:prefix` を書き出すと、現在の名前空間スコープを更新し、同接頭辞の保留中自動 `xmlns` 宣言を除去します。
  * 本メソッドは通常属性の重複名検査を行いません（重複検査は `XmlReader` 側で実施されます）。

### write_attribute_string_ns
[コード例を見る](../../examples/System.Xml/XmlWriter.md#write_attribute_string_ns)

```rust
pub fn write_attribute_string_ns(
    &mut self,
    prefix: Option<&str>,
    local_name: &str,
    ns_uri: &str,
    value: &str,
) -> XmlResult<()>
```

現在開いている開始タグへ名前空間 URI・接頭辞付きの属性を書き出します。必要な `xmlns:prefix` 宣言は保留キューに登録され、開始タグを閉じる直前に出力されます。

* **引数：**
  * `prefix: Option<&str>` — 名前空間接頭辞（`Some("")` は `None` と同等に正規化）
  * `local_name: &str` — ローカル属性名（NCName、最大 65,536 バイト）
  * `ns_uri: &str` — 名前空間 URI
  * `value: &str` — 属性値（自動エスケープ対象）
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * 開始要素の直後以外で呼び出した場合：`XmlErrorKind::InvalidOperation`
  * `local_name` または非空の `prefix` が NCName 違反の場合：`XmlErrorKind::InvalidName`（65,536 バイト超過時は `XmlErrorKind::QuotaExceeded`）
  * `ns_uri` が非空かつ `XML_NS_URI` / `XMLNS_URI` 以外のときに `prefix` が `None` または `Some("")` の場合：`XmlErrorKind::InvalidNamespace`
  * 名前空間の予約規則違反（`xml` / `xmlns` 等）の場合：`XmlErrorKind::InvalidNamespace`
  * `settings.check_characters == true` で `value` に非許容文字が含まれる場合：`XmlErrorKind::InvalidCharacter`
* **境界挙動：**
  * `ns_uri == XMLNS_URI` の場合は、`prefix` が空かつ `local_name == "xmlns"` なら `xmlns="{value}"`、それ以外は `xmlns:{local_name}="{value}"` として `write_attribute_string` へ委譲されます。
  * `ns_uri == XML_NS_URI` の場合は `xmlns:xml` 宣言を追加せず、`prefix:local_name`（接頭辞なしなら `local_name`）で出力します。
  * `ns_uri` が空文字列の場合は `xmlns` 宣言を追加せず、`prefix` に応じて `prefix:local_name` または `local_name` で出力します。

### write_end_element
[コード例を見る](../../examples/System.Xml/XmlWriter.md#write_end_element)

```rust
pub fn write_end_element(&mut self) -> XmlResult<()>
```

現在開いている要素を閉じます。要素が開始タグ直後（子ノードやテキスト・CDATA 等を一切書き出していない状態）であれば、保留中の `xmlns` 宣言を出力したうえで空要素タグ ` />` として短縮出力します。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * 閉じるべき開始要素がスタックに存在しない場合：`XmlErrorKind::InvalidOperation`
  * 保留中の `xmlns` 宣言 URI に非許容文字が含まれ、`settings.check_characters == true` の場合：`XmlErrorKind::InvalidCharacter`
* **境界挙動：** 内容を持つ要素で `settings.indent == true`・子要素あり・混在コンテンツなしの場合のみ、終了タグ `</tag>` の前に親深度分の改行とインデントを出力します。

### write_full_end_element
[コード例を見る](../../examples/System.Xml/XmlWriter.md#write_full_end_element)

```rust
pub fn write_full_end_element(&mut self) -> XmlResult<()>
```

現在開いている要素を、内容が空であっても短縮形式（` />`）にせず明示的な終了タグ（`</tag>`）で閉じます。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * 閉じるべき開始要素がスタックに存在しない場合：`XmlErrorKind::InvalidOperation`
  * 保留中の `xmlns` 宣言 URI に非許容文字が含まれ、`settings.check_characters == true` の場合：`XmlErrorKind::InvalidCharacter`
* **境界挙動：** 内容が空であっても保留中の `xmlns` 宣言と `>` を出力した直後に `</tag>` を出力します。内容を持つ要素で `settings.indent == true`・子要素あり・混在コンテンツなしの場合のみ、`</tag>` の前に親深度分の改行とインデントを出力します。

### write_element_string
[コード例を見る](../../examples/System.Xml/XmlWriter.md#write_element_string)

```rust
pub fn write_element_string(&mut self, name: &str, value: &str) -> XmlResult<()>
```

[`write_start_element`](#write_start_element)・（`value` が非空なら）[`write_string`](#write_string)・[`write_end_element`](#write_end_element) を連続実行し、単純なテキスト要素を 1 呼び出しで書き出します。

* **引数：**
  * `name: &str` — 要素名（XML 1.0 `Name`、最大 65,536 バイト）
  * `value: &str` — 要素テキスト値（空文字列の場合は `<name />` を出力）
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** 内部で呼び出す `write_start_element` / `write_string` / `write_end_element` のいずれかで発生したエラーを返します。

### write_string
[コード例を見る](../../examples/System.Xml/XmlWriter.md#write_string)

```rust
pub fn write_string(&mut self, text: &str) -> XmlResult<()>
```

テキストノードを書き出します。`&`・`<`・`>`・`\r` はそれぞれ `&amp;`・`&lt;`・`&gt;`・`&#xD;` へ自動エスケープされます（`\n`・`\t`・`"`・`'` はそのまま出力されます）。

* **引数：**
  * `text: &str` — 書き出すテキスト文字列
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * ライターが終了状態の場合：`XmlErrorKind::InvalidOperation`
  * `settings.conformance_level == ConformanceLevel::Document` で、ルート要素外（要素スタックが空）に XML 1.0 空白以外の文字を含む `text` を書き出した場合：`XmlErrorKind::UnexpectedContentOutsideRoot`
  * 保留中 `xmlns` 宣言 URI または `text` に XML 1.0 非許容文字が含まれ、`settings.check_characters == true` の場合：`XmlErrorKind::InvalidCharacter`
* **境界挙動：** 要素内部で呼び出すとその要素に混在コンテンツフラグが設定され、以後の子要素・コメント・処理命令・終了タグの前にインデント改行を挿入しなくなります。

### write_cdata
[コード例を見る](../../examples/System.Xml/XmlWriter.md#write_cdata)

```rust
pub fn write_cdata(&mut self, text: &str) -> XmlResult<()>
```

CDATA 区間 `<![CDATA[text]]>` を書き出します。本文内の `<` や `&` はエスケープされません。

* **引数：**
  * `text: &str` — CDATA 本文（`"]]>"` を含められません）
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * `settings.conformance_level == ConformanceLevel::Document` で要素スタックが空（ルート要素外またはクローズ後）の場合：`XmlErrorKind::UnexpectedContentOutsideRoot`
  * `text` に終端列 `"]]>"` が含まれる場合：`XmlErrorKind::InvalidCData`
  * `settings.check_characters == true` で `text` または直前の保留 `xmlns` 宣言 URI に非許容文字が含まれる場合：`XmlErrorKind::InvalidCharacter`
* **境界挙動：** 要素内で呼び出すと混在コンテンツフラグが設定され、以降のインデント挿入を抑止します。なお本メソッドは `Fragment` / `Auto` モードで終了状態（`Closed`）の明示的な拒否判定を行わないため、終了後の書き込みは呼び出し側で避けてください。

### write_comment
[コード例を見る](../../examples/System.Xml/XmlWriter.md#write_comment)

```rust
pub fn write_comment(&mut self, text: &str) -> XmlResult<()>
```

XML コメント `<!--text-->` を書き出します。

* **引数：**
  * `text: &str` — コメント本文
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * ライターが終了状態の場合：`XmlErrorKind::InvalidOperation`
  * `text` に `"--"` が含まれる場合、または末尾が `'-'` の場合：`XmlErrorKind::InvalidComment`
  * `settings.check_characters == true` で `text` または保留 `xmlns` 宣言 URI に非許容文字が含まれる場合：`XmlErrorKind::InvalidCharacter`
* **境界挙動：** `settings.indent == true` で既に出力バッファが空でなく、かつ現在要素が混在コンテンツでない場合に改行とインデントを前置します。ルート外かつ `Start` 状態で書き出すとプロログ状態へ遷移します。

### write_processing_instruction
[コード例を見る](../../examples/System.Xml/XmlWriter.md#write_processing_instruction)

```rust
pub fn write_processing_instruction(&mut self, target: &str, data: &str) -> XmlResult<()>
```

処理命令を書き出します。`data` が空文字列なら `<?target?>`、非空なら `<?target data?>` 形式で出力します。

* **引数：**
  * `target: &str` — 処理命令ターゲット名（NCName、最大 65,536 バイト。大小文字無視で `"xml"` は禁止）
  * `data: &str` — 処理命令データ（終端列 `"?>"` は禁止）
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * ライターが終了状態の場合：`XmlErrorKind::InvalidOperation`
  * `target` が大小文字無視で `"xml"` の場合、または `data` に `"?>"` が含まれる場合：`XmlErrorKind::InvalidProcessingInstruction`
  * `target` が空または NCName 違反の場合：`XmlErrorKind::InvalidName`（65,536 バイト超過時は `XmlErrorKind::QuotaExceeded`）
  * `settings.check_characters == true` で `data` または保留 `xmlns` 宣言 URI に非許容文字が含まれる場合：`XmlErrorKind::InvalidCharacter`
* **境界挙動：** `settings.indent == true` で出力バッファが非空かつ混在コンテンツでない場合に改行とインデントを前置します。

### write_doctype
[コード例を見る](../../examples/System.Xml/XmlWriter.md#write_doctype)

```rust
pub fn write_doctype(
    &mut self,
    name: &str,
    pub_id: Option<&str>,
    sys_id: Option<&str>,
    subset: Option<&str>,
) -> XmlResult<()>
```

ルート要素の前に `<!DOCTYPE ...>` 宣言を書き出します。

* **引数：**
  * `name: &str` — DOCTYPE 対象のルート要素名（XML 1.0 `Name`、最大 65,536 バイト）
  * `pub_id: Option<&str>` — `PUBLIC` 識別子（指定時は `PUBLIC "{pub_id}"` を出力し、`sys_id` も指定されていれば続けて `"{sys_id}"` を出力）
  * `sys_id: Option<&str>` — `SYSTEM` 識別子（`pub_id` が `None` のときに `SYSTEM "{sys_id}"` を出力）
  * `subset: Option<&str>` — 内部サブセット（指定時は `[{subset}]` を出力）
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * 既に要素スタックが非空、またはルート要素出力済みの場合：`XmlErrorKind::InvalidOperation`
  * `name` が空または XML 1.0 `Name` 違反の場合：`XmlErrorKind::InvalidName`（65,536 バイト超過時は `XmlErrorKind::QuotaExceeded`）
  * `pub_id` または `sys_id` にダブルクォート `'"'` が含まれる場合、または `subset` に `"]>"` が含まれる場合：`XmlErrorKind::SyntaxError`
* **境界挙動：** `settings.indent == true` かつ出力バッファが非空の場合、直前に `new_line_chars` を挿入します。なお本メソッドでは `pub_id`・`sys_id`・`subset` に対する `check_characters` 検証および終了状態（`Closed`）の明示的な拒否判定は行われません。

### write_raw
[コード例を見る](../../examples/System.Xml/XmlWriter.md#write_raw)

```rust
pub fn write_raw(&mut self, raw: &str) -> XmlResult<()>
```

生の XML マークアップ文字列をエスケープおよび文字検査を行わずに直接出力バッファへ追記します。

* **引数：**
  * `raw: &str` — 直接追記する生の XML 文字列
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * ライターが終了状態の場合：`XmlErrorKind::InvalidOperation`
  * 直前の開始タグの保留中 `xmlns` 宣言 URI に非許容文字が含まれる場合：`XmlErrorKind::InvalidCharacter`
* **境界挙動：** `has_mixed_content` および `saw_root` フラグは更新されません。信頼されていない入力をそのまま渡すと XML 整形式性が破壊されるため、事前検証済みマークアップにのみ使用してください。

### flush
[コード例を見る](../../examples/System.Xml/XmlWriter.md#flush)

```rust
pub fn flush(&mut self) -> XmlResult<()>
```

メモリバッファ版の出力確定処理を行います。開始タグが開いたまま（`ElementOpen` 状態）であれば、保留中の `xmlns` 宣言を出力して `>` を閉じ、内容状態（`Content`）へ遷移させます。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** 保留中の `xmlns` 宣言 URI に非許容文字が含まれ、`settings.check_characters == true` の場合：`XmlErrorKind::InvalidCharacter`
* **境界挙動：** 開始タグが開いていない場合は何もせず `Ok(())` を返します。

### into_string
[コード例を見る](../../examples/System.Xml/XmlWriter.md#into_string)

```rust
pub fn into_string(mut self) -> XmlResult<String>
```

ライターの所有権を消費し、蓄積された UTF-8 XML 文字列を取り出します。終了状態になっていない場合は内部で [`write_end_document`](#write_end_document) を自動実行して未閉じ要素をすべて閉じます。

* **引数：** `self`（消費）
* **戻り値：** 成功時は `Ok(String)`
* **エラー条件：** 自動クローズ時に保留中 `xmlns` 宣言のエンコード／文字検査エラーが発生した場合はその `XmlError` を返します。

### into_bytes
[コード例を見る](../../examples/System.Xml/XmlWriter.md#into_bytes)

```rust
pub fn into_bytes(mut self) -> XmlResult<Vec<u8>>
```

ライターの所有権を消費し、`settings.encoding` および `settings.write_utf8_bom` に従ってバイト列へ変換して返します。未終了であれば内部で [`write_end_document`](#write_end_document) を自動実行します。先頭に XML 宣言が存在する場合は `encoding="..."` 属性値を出力先 `XmlEncoding::header_name()` へ自動整合したうえでエンコードします。

* **引数：** `self`（消費）
* **戻り値：** 成功時は `Ok(Vec<u8>)`
* **エラー条件：**
  * 自動クローズ処理でエラーが発生した場合
  * 出力文字列にターゲット文字コード（`ShiftJis` / `EucJp` / `Iso2022Jp` / `Latin1` / `Ascii` 等）で表現できない文字が含まれる場合：`XmlErrorKind::InvalidEncoding`
  * （`dotrs-xml` クレート単体で `encoding` Feature を無効化して利用した場合に日本語エンコーディングを指定すると `XmlErrorKind::UnsupportedEncoding`。傘下クレート `dotrs` の `xml` Feature では `encoding` が常時自動有効化されます）
* **境界挙動：**
  * `XmlEncoding::Utf8` の場合は `settings.write_utf8_bom == true` のとき先頭に UTF-8 BOM（`EF BB BF`）を付与します。
  * `XmlEncoding::Utf8Bom`・`Utf16LeBom`・`Utf16BeBom` では `write_utf8_bom` の値にかかわらずそれぞれの BOM（`EF BB BF` / `FF FE` / `FE FF`）を先頭に付与します。
