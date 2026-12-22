[仕様トップ](../index.md) > [System.Xml](./index.md) > XmlReader ｜ [このクラスのコード例一覧へ](../../examples/System.Xml/XmlReader.md)

# XmlReader

W3C XML 1.0 第 5 版および Namespaces in XML 1.0 に準拠した、非再帰・前方専用の Pull 型 XML ストリーミングリーダーです。

* **名前空間：** `dotrs::System::Xml::XmlReader`（`dotrs::prelude` には収録されないため明示的にインポートします）
* **対応する .NET 11 型：** `System.Xml.XmlReader`
* **必要な Cargo Feature：** `xml`（`encoding` と `fs` を自動有効化）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **非 LINQ 単一 `System::Xml` 統合：** `dotrs` では `.NET` の `System.Xml` と `System.Xml.Linq` を分割せず、ストリーミング API（`XmlReader` / `XmlWriter`）とツリー API（`XDocument` / `XElement` 等）を単一の名前空間 `dotrs::System::Xml` に統合しています。`dotrs::prelude` には収録されないため、`use dotrs::System::Xml::...;` を明示します。
> * **既定 `DtdPolicy::Prohibit` による XXE 遮断：** 既定設定（[`XmlReaderSettings::new`](./types/XmlReaderSettings.md#xmlreadersettings_new)）では `<!DOCTYPE` の出現時点で即時 `XmlErrorKind::DtdProhibited` を返します。`DtdPolicy::AllowInternalEntities` を明示選択した場合も、外部 `SYSTEM`/`PUBLIC` DTD・外部実体・`NDATA`・パラメータ実体（`%`）・`<!NOTATION` をすべて拒否し、内部一般実体のみを循環参照検出および `XmlQuota` 上限付きで展開します。
> * **BOM・XML 宣言からの文字コード自動判別：** [`create_from_bytes`](#create_from_bytes) / [`create_from_reader`](#create_from_reader) 系は、先頭の UTF-32 BOM（拒否）・UTF-8/UTF-16LE/UTF-16BE BOM・BOM なし UTF-16（`3C 00` / `00 3C` 開始）・先頭 256 バイト以内の ASCII 互換 XML 宣言 `encoding="..."` を自動判別して UTF-8 へデコードします。BOM と宣言の矛盾は `EncodingMismatch`、未対応ラベルは `UnsupportedEncoding`、不正バイト列は `InvalidEncoding` を返します。日本語文字コード（`Shift_JIS` / `EUC-JP` / `ISO-2022-JP`）は `xml` Feature が自動有効化する `encoding` Feature により利用可能です。
> * **非再帰処理・Panic-Free・例外廃止：** 入力フレームおよび要素スタックをヒープ配列で管理するため、深いネスト（120 段以上など）でもスタックオーバーフローせず、`XmlQuota::max_depth`（既定 `256`）で制限されます。エラーはすべて `XmlResult<T>`（`XmlError`：行番号・列番号・要素パス・日本語メッセージ付き）で返されます。
> * **属性カーソル移動の廃止とスコープ保持：** `MoveToFirstAttribute` / `MoveToNextAttribute` は提供せず、[`attributes`](#attributes) / [`get_attribute`](#get_attribute) / [`get_attribute_ns`](#get_attribute_ns) で参照します。また `EndElement` および空要素（`is_empty_element() == true`）の滞在中も当該要素の `xml:space`・`xml:lang`・`current_path()`・名前空間スコープを保持し、次の [`read`](#read) 呼び出し先頭で親スコープへポップします。
> * **ストリーム読込の事前上限：** [`create_from_reader_with_settings`](#create_from_reader_with_settings) は `dotrs::System::IO::Read` から `4096` バイト単位で読み込み、UTF-16 等を途中切断しないよう `max_characters_in_document.saturating_mul(4).saturating_add(4)` バイトの粗上限で読み込みを保護した後、デコード後の UTF-8 バイト長に対して `max_characters_in_document` の厳密検査を行います（`0` で無制限）。
> * **解放管理：** `IDisposable` / `Close()` に相当する明示クローズメソッドは不要で、Rust のスコープ終了（`Drop`）により自動解放されます。

---

## 関連補助型

* [`XmlAttribute`](./types/XmlAttribute.md) — 現在の要素または XML 宣言の属性・擬似属性情報
* [`XmlNodeType` / `XmlSpace`](./types/XmlNodeTypes.md) — ノード種別（全 12 種）および `xml:space` 継承状態（全 3 種）
* [`XmlReaderSettings` / `ConformanceLevel` / `DtdPolicy` / `BomPolicy`](./types/XmlReaderSettings.md) — 読み込み設定および各種方針列挙型
* その他の関連型（同一 `dotrs::System::Xml` 名前空間）：`XmlEncoding`、`XmlQuota`、`XmlError`、`XmlErrorKind`、`XmlResult<T>`
* 入力ストリームトレイト：`dotrs::System::IO::Read`

---

## トレイト実装一覧

`XmlReader` は `Default`、`Clone`、`Debug`、`PartialEq`、`Eq`、`Display` 等の標準トレイト実装を持ちません。[`create_from_str`](#create_from_str) 系・[`create_from_bytes`](#create_from_bytes) 系・[`create_from_reader`](#create_from_reader) 系のファクトリメソッドから生成してください。

---

## メソッド一覧（全 32 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create_from_str` | `XmlReader.Create(TextReader)` 相当 | `XmlResult<Self>` | 既定設定で文字列からリーダーを生成する | [例](../../examples/System.Xml/XmlReader.md#create_from_str) |
| `create_from_str_with_settings` | `XmlReader.Create(TextReader, XmlReaderSettings)` 相当 | `XmlResult<Self>` | 指定設定で文字列からリーダーを生成する | [例](../../examples/System.Xml/XmlReader.md#create_from_str_with_settings) |
| `create_from_bytes` | `XmlReader.Create(Stream)` 相当（バイト列） | `XmlResult<Self>` | 既定設定・文字コード自動判別付きでバイト列から生成する | [例](../../examples/System.Xml/XmlReader.md#create_from_bytes) |
| `create_from_bytes_with_settings` | `XmlReader.Create(Stream, XmlReaderSettings)` 相当（バイト列） | `XmlResult<Self>` | 指定設定・文字コード自動判別付きでバイト列から生成する | [例](../../examples/System.Xml/XmlReader.md#create_from_bytes_with_settings) |
| `create_from_reader` | `XmlReader.Create(Stream)` 相当 | `XmlResult<Self>` | 既定設定で `Read` ストリームからリーダーを生成する | [例](../../examples/System.Xml/XmlReader.md#create_from_reader) |
| `create_from_reader_with_settings` | `XmlReader.Create(Stream, XmlReaderSettings)` 相当 | `XmlResult<Self>` | 指定設定で `Read` ストリームからリーダーを生成する | [例](../../examples/System.Xml/XmlReader.md#create_from_reader_with_settings) |
| `read` | `Read()` | `XmlResult<bool>` | 次のノードへ進む（終端時は `Ok(false)`） | [例](../../examples/System.Xml/XmlReader.md#read) |
| `node_type` | `NodeType` | `XmlNodeType` | 現在のノード種別を返す（`const fn`） | [例](../../examples/System.Xml/XmlReader.md#node_type) |
| `name` | `Name` | `&str` | 現在のノードの修飾名 `QName` またはターゲット名を返す | [例](../../examples/System.Xml/XmlReader.md#name) |
| `local_name` | `LocalName` | `&str` | 現在のノードのローカル名を返す | [例](../../examples/System.Xml/XmlReader.md#local_name) |
| `prefix` | `Prefix` | `&str` | 現在のノードの名前空間接頭辞を返す | [例](../../examples/System.Xml/XmlReader.md#prefix) |
| `namespace_uri` | `NamespaceURI` | `&str` | 現在のノードの解決済み名前空間 URI を返す | [例](../../examples/System.Xml/XmlReader.md#namespace_uri) |
| `value` | `Value` | `&str` | 現在のノードのテキスト値・本文を返す | [例](../../examples/System.Xml/XmlReader.md#value) |
| `depth` | `Depth` | `usize` | 現在のノードのネスト深さを返す（`const fn`） | [例](../../examples/System.Xml/XmlReader.md#depth) |
| `is_empty_element` | `IsEmptyElement` | `bool` | 空要素（`<elem/>`）上であるかを返す（`const fn`） | [例](../../examples/System.Xml/XmlReader.md#is_empty_element) |
| `attribute_count` | `AttributeCount` | `usize` | 現在のノードが保持する属性数を返す | [例](../../examples/System.Xml/XmlReader.md#attribute_count) |
| `attributes` | `MoveToFirstAttribute` / `NextAttribute` 代替 | `&[XmlAttribute]` | 現在のノードの全属性スライスを返す | [例](../../examples/System.Xml/XmlReader.md#attributes) |
| `get_attribute` | `GetAttribute(string)` | `Option<&str>` | 修飾名一致で属性値を取得する | [例](../../examples/System.Xml/XmlReader.md#get_attribute) |
| `get_attribute_ns` | `GetAttribute(string, string)` | `Option<&str>` | ローカル名と名前空間 URI で属性値を取得する | [例](../../examples/System.Xml/XmlReader.md#get_attribute_ns) |
| `xml_space` | `XmlSpace` | `XmlSpace` | 現在の `xml:space` 継承状態を返す（`const fn`） | [例](../../examples/System.Xml/XmlReader.md#xml_space) |
| `xml_lang` | `XmlLang` | `&str` | 現在の `xml:lang` 継承値を返す | [例](../../examples/System.Xml/XmlReader.md#xml_lang) |
| `line_number` | `IXmlLineInfo.LineNumber` | `usize` | 現在ノードの 1 始まり行番号を返す（`const fn`） | [例](../../examples/System.Xml/XmlReader.md#line_number) |
| `line_position` | `IXmlLineInfo.LinePosition` | `usize` | 現在ノードの 1 始まり列番号を返す（`const fn`） | [例](../../examples/System.Xml/XmlReader.md#line_position) |
| `detected_encoding` | 独自拡張 | `XmlEncoding` | 自動判別された入力文字エンコーディングを返す（`const fn`） | [例](../../examples/System.Xml/XmlReader.md#detected_encoding) |
| `raw_bom` | 独自拡張 | `&[u8]` | 入力先頭から検出・除去した BOM バイト列を返す | [例](../../examples/System.Xml/XmlReader.md#raw_bom) |
| `doctype_public_id` | 独自拡張 | `Option<&str>` | 現在 `DocumentType` ノードの `PUBLIC` 識別子を返す | [例](../../examples/System.Xml/XmlReader.md#doctype_public_id) |
| `doctype_system_id` | 独自拡張 | `Option<&str>` | 現在 `DocumentType` ノードの `SYSTEM` 識別子を返す | [例](../../examples/System.Xml/XmlReader.md#doctype_system_id) |
| `doctype_internal_subset` | 独自拡張 | `Option<&str>` | 現在 `DocumentType` ノードの内部サブセット文字列を返す | [例](../../examples/System.Xml/XmlReader.md#doctype_internal_subset) |
| `current_path` | 独自拡張 | `String` | 現在の要素スタックから `/a/b/c` 形式の要素パスを返す | [例](../../examples/System.Xml/XmlReader.md#current_path) |
| `move_to_content` | `MoveToContent()` | `XmlResult<XmlNodeType>` | 空白・コメント・PI・宣言・DOCTYPE を読み飛ばしてコンテンツへ進む | [例](../../examples/System.Xml/XmlReader.md#move_to_content) |
| `read_element_content_as_string` | `ReadElementContentAsString()` | `XmlResult<String>` | 現在要素の単純テキスト内容を連結取得して次ノードへ進む | [例](../../examples/System.Xml/XmlReader.md#read_element_content_as_string) |
| `skip` | `Skip()` | `XmlResult<()>` | 現在の要素と子孫を丸ごと読み飛ばす | [例](../../examples/System.Xml/XmlReader.md#skip) |

---

## メソッド詳細

### create_from_str

[コード例を見る](../../examples/System.Xml/XmlReader.md#create_from_str)

```rust
pub fn create_from_str(xml: &str) -> XmlResult<Self>
```

既定設定（`XmlReaderSettings::default()`：`ConformanceLevel::Document`・`DtdPolicy::Prohibit`・`BomPolicy::AutoSkip`・文字検査有効・名前空間解決有効）で UTF-8 文字列から `XmlReader` を生成します。

* **引数：** `xml: &str` — 解析対象の XML 文字列
* **戻り値：** 初期化済みの `Ok(XmlReader)`（初期ノード種別は `XmlNodeType::None`）
* **エラー条件 / 境界挙動：** 既定 `max_characters_in_document`（`67_108_864` バイト）超過時は `XmlErrorKind::QuotaExceeded` を返します。先頭の `'\u{FEFF}'` は自動除去され、`detected_encoding()` が `XmlEncoding::Utf8Bom`、`raw_bom()` が `b"\xEF\xBB\xBF"` となります。

### create_from_str_with_settings

[コード例を見る](../../examples/System.Xml/XmlReader.md#create_from_str_with_settings)

```rust
pub fn create_from_str_with_settings(
    xml: &str,
    settings: XmlReaderSettings,
) -> XmlResult<Self>
```

指定した `XmlReaderSettings` で UTF-8 文字列から `XmlReader` を生成します。

* **引数：**
  * `xml: &str` — 解析対象の XML 文字列
  * `settings: XmlReaderSettings` — 準拠レベル・DTD 方針・BOM 方針・クォータ等の読み込み設定
* **戻り値：** 初期化済みの `Ok(XmlReader)`
* **エラー条件 / 境界挙動：**
  * 先頭に `'\u{FEFF}'` が存在し、かつ `settings.bom_policy == BomPolicy::Reject` の場合、`XmlErrorKind::UnexpectedBom`（1 行 1 列 offset 0）を返します。
  * BOM 除去後の UTF-8 バイト長が `settings.quota.max_characters_in_document`（`0` で無制限）を超える場合、`XmlErrorKind::QuotaExceeded` を返します。

### create_from_bytes

[コード例を見る](../../examples/System.Xml/XmlReader.md#create_from_bytes)

```rust
pub fn create_from_bytes(bytes: &[u8]) -> XmlResult<Self>
```

既定設定と文字コード自動判別付きでバイト列から `XmlReader` を生成します。

* **引数：** `bytes: &[u8]` — XML を格納した生バイト列
* **戻り値：** 自動判別・デコード済みの `Ok(XmlReader)`
* **エラー条件 / 境界挙動：** 内部で [`create_from_bytes_with_settings`](#create_from_bytes_with_settings) に `XmlReaderSettings::default()` を渡して呼び出します。

### create_from_bytes_with_settings

[コード例を見る](../../examples/System.Xml/XmlReader.md#create_from_bytes_with_settings)

```rust
pub fn create_from_bytes_with_settings(
    bytes: &[u8],
    settings: XmlReaderSettings,
) -> XmlResult<Self>
```

指定した `XmlReaderSettings` と文字コード自動判別（BOM・UTF-16 バイトパターン・先頭 256 バイト以内の ASCII 互換 XML 宣言 `encoding="..."`）を用いてバイト列から `XmlReader` を生成します。

* **引数：**
  * `bytes: &[u8]` — XML を格納した生バイト列
  * `settings: XmlReaderSettings` — 読み込み設定
* **戻り値：** 自動判別・デコード済みの `Ok(XmlReader)`
* **エラー条件 / 境界挙動：**
  * 先頭に BOM（UTF-8 / UTF-16LE / UTF-16BE / UTF-32）があり `BomPolicy::Reject` の場合：`XmlErrorKind::UnexpectedBom`
  * UTF-32 BOM（`AutoSkip` 時）または未対応の `encoding` 宣言ラベル：`XmlErrorKind::UnsupportedEncoding`
  * BOM または ASCII 先頭バイト列と XML 宣言 `encoding` が矛盾（例：UTF-8 BOM + `Shift_JIS` 宣言、UTF-16LE BOM + `UTF-8` 宣言、UTF-16BE BOM + `UTF-16LE` 宣言、ASCII 先頭 + `UTF-16` 宣言）：`XmlErrorKind::EncodingMismatch`
  * バイト列が判別された文字コードとして不正（不正な UTF-8・サロゲート不整合等）：`XmlErrorKind::InvalidEncoding`
  * デコード後の UTF-8 バイト長が `settings.quota.max_characters_in_document`（`0` で無制限）を超過：`XmlErrorKind::QuotaExceeded`

### create_from_reader

[コード例を見る](../../examples/System.Xml/XmlReader.md#create_from_reader)

```rust
pub fn create_from_reader<R: Read>(reader: &mut R) -> XmlResult<Self>
```

既定設定で `dotrs::System::IO::Read` ストリームから `XmlReader` を生成します。

* **引数：** `reader: &mut R` — 読み取り元ストリーム（`R: Read`）
* **戻り値：** 自動判別・デコード済みの `Ok(XmlReader)`
* **エラー条件 / 境界挙動：** 内部で [`create_from_reader_with_settings`](#create_from_reader_with_settings) に `XmlReaderSettings::default()` を渡して呼び出します。

### create_from_reader_with_settings

[コード例を見る](../../examples/System.Xml/XmlReader.md#create_from_reader_with_settings)

```rust
pub fn create_from_reader_with_settings<R: Read>(
    reader: &mut R,
    settings: XmlReaderSettings,
) -> XmlResult<Self>
```

指定した `XmlReaderSettings` で `dotrs::System::IO::Read` ストリームから全量を上限付きで読み込み、文字コード自動判別を行って `XmlReader` を生成します。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム（`R: Read`）
  * `settings: XmlReaderSettings` — 読み込み設定
* **戻り値：** 自動判別・デコード済みの `Ok(XmlReader)`
* **エラー条件 / 境界挙動：**
  * `4096` バイト単位のループで読み込みます。`max_characters_in_document > 0` の場合、UTF-16 等のマルチバイト入力を誤って途中拒否しないよう、`max_characters_in_document.saturating_mul(4).saturating_add(4)` バイトを事前上限として検査し、超過時は `XmlErrorKind::QuotaExceeded` を返します（長さ加算オーバーフロー時も `QuotaExceeded`）。
  * `Read::read` が返したバイト数が要求バッファ長を超える異常時や I/O エラー時は `XmlErrorKind::Io`（または元 `IoErrorKind` に対応した `InvalidEncoding` / `UnexpectedEof`）を返します。
  * 読込完了後は [`create_from_bytes_with_settings`](#create_from_bytes_with_settings) に委譲し、BOM・エンコーディング判別とデコード後の厳密な文字数上限検査を行います。

### read

[コード例を見る](../../examples/System.Xml/XmlReader.md#read)

```rust
pub fn read(&mut self) -> XmlResult<bool>
```

ストリーム内の次の XML ノードへカーソルを進めます。`ignore_whitespace` / `ignore_comments` / `ignore_processing_instructions` が有効なノードは自動的に読み飛ばします（`XmlNodeType::SignificantWhitespace` は常に保持）。

* **引数：** なし（`&mut self`）
* **戻り値：** 次のノードへ移動できた場合は `Ok(true)`、入力終端（EOF）に到達済みまたは到達した場合は `Ok(false)`（`node_type()` は `XmlNodeType::None` にリセット）
* **エラー条件 / 境界挙動：**
  * 前回ノードが `EndElement` または空要素だった場合、本メソッド先頭で当該要素の `xml:space`・`xml:lang`・名前空間スコープをポップします。
  * 終端到達後も再呼び出しは安全に `Ok(false)` を返します。
  * 構文・整形式・名前空間・実体・クォータ違反を検出した場合は該当する `XmlError` を返します（主な種別：`SyntaxError`、`UnexpectedEof`、`InvalidCharacter`、`InvalidName`、`InvalidNamespace`、`UndefinedPrefix`、`DuplicateAttribute`、`MismatchedEndTag`、`UnclosedElement`、`InvalidComment`、`InvalidProcessingInstruction`、`InvalidCData`、`InvalidXmlDeclaration`、`DtdProhibited`、`ExternalEntityProhibited`、`UndefinedEntity`、`CyclicEntity`、`MultipleRootElements`、`MissingRootElement`、`UnexpectedContentOutsideRoot`、`QuotaExceeded`）。
  * 連続するテキストと文字参照・内部一般実体展開は単一のテキストノードへ結合され、改行は XML 1.0 §2.11 に従って LF（`\n`）へ正規化されます。

### node_type

[コード例を見る](../../examples/System.Xml/XmlReader.md#node_type)

```rust
pub const fn node_type(&self) -> XmlNodeType
```

現在位置のノード種別を返します。

* **引数：** なし（`&self`）
* **戻り値：** 現在の [`XmlNodeType`](./types/XmlNodeTypes.md)（初期状態および EOF 後は `XmlNodeType::None`）
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。

### name

[コード例を見る](../../examples/System.Xml/XmlReader.md#name)

```rust
pub fn name(&self) -> &str
```

現在のノードの完全名（要素の `QName`、PI ターゲット名、DOCTYPE ルート要素名、XML 宣言時は `"xml"`）を返します。

* **引数：** なし（`&self`）
* **戻り値：** 現在のノード名（`Text`・`Comment`・`CDATA`・空白・`None` では空文字列 `""`）
* **エラー条件 / 境界挙動：** 失敗しません。

### local_name

[コード例を見る](../../examples/System.Xml/XmlReader.md#local_name)

```rust
pub fn local_name(&self) -> &str
```

現在のノードの接頭辞を除いたローカル名を返します。

* **引数：** なし（`&self`）
* **戻り値：** ローカル名（`process_namespaces == false` の場合は `name()` と同一、名前を持たないノードでは `""`）
* **エラー条件 / 境界挙動：** 失敗しません。

### prefix

[コード例を見る](../../examples/System.Xml/XmlReader.md#prefix)

```rust
pub fn prefix(&self) -> &str
```

現在のノードの名前空間接頭辞を返します。

* **引数：** なし（`&self`）
* **戻り値：** 接頭辞（例：`"p:item"` なら `"p"`）。接頭辞なし、`process_namespaces == false`、または名前を持たないノードでは `""`。
* **エラー条件 / 境界挙動：** 失敗しません。

### namespace_uri

[コード例を見る](../../examples/System.Xml/XmlReader.md#namespace_uri)

```rust
pub fn namespace_uri(&self) -> &str
```

現在の要素（または `EndElement`）の解決済み名前空間 URI を返します。

* **引数：** なし（`&self`）
* **戻り値：** 解決済みの名前空間 URI（デフォルト名前空間 `xmlns="..."` も反映）。未束縛または `process_namespaces == false` の場合は `""`。
* **エラー条件 / 境界挙動：** 失敗しません。

### value

[コード例を見る](../../examples/System.Xml/XmlReader.md#value)

```rust
pub fn value(&self) -> &str
```

現在のノードの値（`Text` / `CDATA` / `Whitespace` / `SignificantWhitespace` / `Comment` の本文、`ProcessingInstruction` のデータ部、`XmlDeclaration` の宣言本体、`DocumentType` の内部サブセット）を返します。

* **引数：** なし（`&self`）
* **戻り値：** 改行正規化済みの値文字列（`Element` / `EndElement` / `None` では `""`）
* **エラー条件 / 境界挙動：** 失敗しません。

### depth

[コード例を見る](../../examples/System.Xml/XmlReader.md#depth)

```rust
pub const fn depth(&self) -> usize
```

現在のノードの階層深さ（0 始まり）を返します。

* **引数：** なし（`&self`）
* **戻り値：** ルート要素および `XmlDeclaration` / `DocumentType` / ルート外ノードは `0`、ルート直下の子要素・テキストは `1`、以降ネスト 1 段ごとに `+1`（`EndElement` は対応する開始タグと同じ値）
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。

### is_empty_element

[コード例を見る](../../examples/System.Xml/XmlReader.md#is_empty_element)

```rust
pub const fn is_empty_element(&self) -> bool
```

現在のノードが自己終了タグによる空要素（例：`<item/>`）であるかを返します。

* **引数：** なし（`&self`）
* **戻り値：** `<elem/>` 形式の `Element` ノード上であれば `true`、開始・終了タグ対（`<elem></elem>`）やその他ノードでは `false`
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。空要素の直後の `read()` では `EndElement` は発行されません。

### attribute_count

[コード例を見る](../../examples/System.Xml/XmlReader.md#attribute_count)

```rust
pub fn attribute_count(&self) -> usize
```

現在のノードが保持している属性（XML 宣言時は擬似属性）の件数を返します。

* **引数：** なし（`&self`）
* **戻り値：** `self.attributes().len()`
* **エラー条件 / 境界挙動：** 失敗しません。`Element` および `XmlDeclaration` 以外のノードでは `0`。

### attributes

[コード例を見る](../../examples/System.Xml/XmlReader.md#attributes)

```rust
pub fn attributes(&self) -> &[XmlAttribute]
```

現在のノードの全属性（`xmlns` / `xmlns:*` 宣言や XML 宣言擬似属性を含む）を [`XmlAttribute`](./types/XmlAttribute.md) スライスとして返します。

* **引数：** なし（`&self`）
* **戻り値：** 出現順の属性スライス（属性を持たないノードでは空スライス `&[]`）
* **エラー条件 / 境界挙動：** 失敗しません。

### get_attribute

[コード例を見る](../../examples/System.Xml/XmlReader.md#get_attribute)

```rust
pub fn get_attribute(&self, name: &str) -> Option<&str>
```

修飾名（`XmlAttribute::name`）の完全一致で属性値を検索します。

* **引数：** `name: &str` — 検索する属性名（例：`"id"`、`"p:code"`、`"version"`）
* **戻り値：** 見つかった場合は正規化済みの属性値 `Some(&str)`、存在しない場合は `None`
* **エラー条件 / 境界挙動：** 失敗しません。

### get_attribute_ns

[コード例を見る](../../examples/System.Xml/XmlReader.md#get_attribute_ns)

```rust
pub fn get_attribute_ns(&self, local_name: &str, namespace_uri: &str) -> Option<&str>
```

ローカル名（`XmlAttribute::local_name`）と名前空間 URI（`XmlAttribute::namespace_uri`）の組で属性値を検索します。

* **引数：**
  * `local_name: &str` — 検索するローカル属性名
  * `namespace_uri: &str` — 検索する名前空間 URI（接頭辞なしの通常属性は `""` を指定）
* **戻り値：** 一致する属性があれば `Some(&str)`、なければ `None`
* **エラー条件 / 境界挙動：** 失敗しません。Namespaces in XML 1.0 規則により、デフォルト名前空間は接頭辞なし属性に適用されないため、無接頭辞属性は `namespace_uri = ""` で一致します。

### xml_space

[コード例を見る](../../examples/System.Xml/XmlReader.md#xml_space)

```rust
pub const fn xml_space(&self) -> XmlSpace
```

現在の要素または継承スコープで有効な `xml:space` 状態を返します。

* **引数：** なし（`&self`）
* **戻り値：** 現在の [`XmlSpace`](./types/XmlNodeTypes.md)（初期状態および未指定時は `XmlSpace::None`）
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。`EndElement` および空要素滞在中もその要素の `xml:space` を保持し、次の `read()` 先頭で親へ復元します。

### xml_lang

[コード例を見る](../../examples/System.Xml/XmlReader.md#xml_lang)

```rust
pub fn xml_lang(&self) -> &str
```

現在の要素または継承スコープで有効な `xml:lang` 属性値を返します。

* **引数：** なし（`&self`）
* **戻り値：** 継承中の言語タグ（例：`"ja"`、`"en-US"`）。未指定または `xml:lang=""` でリセットされた場合は `""`。
* **エラー条件 / 境界挙動：** 失敗しません。`EndElement` および空要素滞在中もその要素の `xml:lang` を保持し、次の `read()` 先頭で親へ復元します。

### line_number

[コード例を見る](../../examples/System.Xml/XmlReader.md#line_number)

```rust
pub const fn line_number(&self) -> usize
```

現在のノードが開始された 1 始まりの行番号を返します（初期値は `1`）。

* **引数：** なし（`&self`）
* **戻り値：** 1 始まりの行番号（LF / CR / CRLF をいずれも 1 改行として計上）
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。

### line_position

[コード例を見る](../../examples/System.Xml/XmlReader.md#line_position)

```rust
pub const fn line_position(&self) -> usize
```

現在のノードが開始された 1 始まりの列番号（文字単位）を返します（初期値は `1`）。

* **引数：** なし（`&self`）
* **戻り値：** 1 始まりの列番号
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。

### detected_encoding

[コード例を見る](../../examples/System.Xml/XmlReader.md#detected_encoding)

```rust
pub const fn detected_encoding(&self) -> XmlEncoding
```

入力から自動判別された文字エンコーディング（`XmlEncoding`）を返します。

* **引数：** なし（`&self`）
* **戻り値：** 判別された `XmlEncoding`（`create_from_str*` では BOM がなければ `Utf8`、先頭 `'\u{FEFF}'` があれば `Utf8Bom`）
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。

### raw_bom

[コード例を見る](../../examples/System.Xml/XmlReader.md#raw_bom)

```rust
pub fn raw_bom(&self) -> &[u8]
```

入力先頭から検出・除去された生の BOM バイト列を返します。

* **引数：** なし（`&self`）
* **戻り値：** UTF-8 BOM なら `b"\xEF\xBB\xBF"`、UTF-16LE BOM なら `b"\xFF\xFE"`、UTF-16BE BOM なら `b"\xFE\xFF"`、BOM なしの場合は空スライス `&[]`
* **エラー条件 / 境界挙動：** 失敗しません。

### doctype_public_id

[コード例を見る](../../examples/System.Xml/XmlReader.md#doctype_public_id)

```rust
pub fn doctype_public_id(&self) -> Option<&str>
```

現在の `XmlNodeType::DocumentType` ノードが持つ `PUBLIC` 識別子を返します。

* **引数：** なし（`&self`）
* **戻り値：** `PUBLIC` 識別子文字列または `None`
* **エラー条件 / 境界挙動：** 失敗しません。現行の `DtdPolicy` では `DocumentType` ノードが発行されるのは `AllowInternalEntities` 時のみであり、その際は外部 DTD が禁止されているため常に `None` が返ります。

### doctype_system_id

[コード例を見る](../../examples/System.Xml/XmlReader.md#doctype_system_id)

```rust
pub fn doctype_system_id(&self) -> Option<&str>
```

現在の `XmlNodeType::DocumentType` ノードが持つ `SYSTEM` 識別子を返します。

* **引数：** なし（`&self`）
* **戻り値：** `SYSTEM` 識別子文字列または `None`
* **エラー条件 / 境界挙動：** 失敗しません。現行の `DtdPolicy` では `DocumentType` ノードが発行されるのは `AllowInternalEntities` 時のみであり、その際は外部 DTD が禁止されているため常に `None` が返ります。

### doctype_internal_subset

[コード例を見る](../../examples/System.Xml/XmlReader.md#doctype_internal_subset)

```rust
pub fn doctype_internal_subset(&self) -> Option<&str>
```

現在の `XmlNodeType::DocumentType` ノードが持つ内部サブセット文字列（`[...]` の内側）を返します。

* **引数：** なし（`&self`）
* **戻り値：** 内部サブセットが存在する場合は `Some(&str)`、存在しない場合や `DocumentType` 以外のノード上では `None`
* **エラー条件 / 境界挙動：** 失敗しません。

### current_path

[コード例を見る](../../examples/System.Xml/XmlReader.md#current_path)

```rust
pub fn current_path(&self) -> String
```

現在開いている要素スタックから `/a/b/c` 形式の要素パス文字列を生成して返します。

* **引数：** なし（`&self`）
* **戻り値：** 先頭 `/` 区切りの要素パス（ルート要素外・初期状態・EOF 後は空文字列 `""`）
* **エラー条件 / 境界挙動：** 失敗しません。`EndElement` および空要素滞在中もその要素を含むパスを返し、次の `read()` 先頭で親パスへ戻ります。

### move_to_content

[コード例を見る](../../examples/System.Xml/XmlReader.md#move_to_content)

```rust
pub fn move_to_content(&mut self) -> XmlResult<XmlNodeType>
```

現在位置がコンテンツノードでなければ、`Element`・`Text`・`CDATA`・`EndElement` のいずれかに到達するまで `XmlDeclaration`・`DocumentType`・`Comment`・`ProcessingInstruction`・`Whitespace`・`SignificantWhitespace`・初期 `None` を読み飛ばします。

* **引数：** なし（`&mut self`）
* **戻り値：** 停止したノード種別（終端到達時は `Ok(XmlNodeType::None)`）
* **エラー条件 / 境界挙動：** 現在すでに `Element` / `Text` / `CDATA` / `EndElement` 上にいる場合はカーソルを進めず現在のノード種別を即座に返します。スキップ中に構文・クォータ等のエラーが発生した場合は該当する `XmlError` を返します。

### read_element_content_as_string

[コード例を見る](../../examples/System.Xml/XmlReader.md#read_element_content_as_string)

```rust
pub fn read_element_content_as_string(&mut self) -> XmlResult<String>
```

現在の `XmlNodeType::Element` ノードから対応する `EndElement` までの単純テキスト内容（`Text`・`CDATA`・`Whitespace`・`SignificantWhitespace`）を連結して返し、終了タグの次のノード（空要素の場合は直後のノード）へカーソルを進めます。内部の `Comment` と `ProcessingInstruction` は無視されます。

* **引数：** なし（`&mut self`）
* **戻り値：** 連結された要素テキスト文字列 `Ok(String)`（空要素は空文字列）
* **エラー条件 / 境界挙動：**
  * `Element` 以外のノード上で呼び出した場合：`XmlErrorKind::InvalidOperation`
  * 要素内部に子要素（`XmlNodeType::Element`）が含まれていた場合：`XmlErrorKind::InvalidOperation`（現在の要素パス付き）
  * 対応する `EndElement` に到達する前に EOF となった場合：`XmlErrorKind::UnexpectedEof`
  * 読み取り途中の構文・文字・実体・クォータ違反はそのまま `Err(XmlError)` として返ります。

### skip

[コード例を見る](../../examples/System.Xml/XmlReader.md#skip)

```rust
pub fn skip(&mut self) -> XmlResult<()>
```

現在の要素とその子孫ノードをすべて読み飛ばし、次の兄弟ノードまたは親要素の終了タグ位置へ移動します。

* **引数：** なし（`&mut self`）
* **戻り値：** 正常完了時は `Ok(())`
* **エラー条件 / 境界挙動：**
  * 現在のノードが `Element` でない場合、または空要素（`is_empty_element() == true`）の場合は、`read()` を 1 回だけ呼び出して `Ok(())` を返します。
  * 通常要素の場合は、同じ `depth` の `EndElement` を通過した直後にさらに 1 回 `read()` を呼んで次の位置へ進みます。
  * 読み飛ばし途中の構文・整形式・名前空間・実体・クォータ違反（未閉じ要素を含む）はそのまま `Err(XmlError)` として返ります。
