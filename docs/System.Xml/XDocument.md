[仕様トップ](../index.md) > [System.Xml](./index.md) > XDocument ｜ [このクラスのコード例一覧へ](../../examples/System.Xml/XDocument.md)

# XDocument

XML 宣言・DTD 宣言・コメント・処理命令・ルート要素を含む文書全体を扱う第 2 層統合 XML 文書モデルです。非再帰でのツリー構築・整形シリアライズ・XPath サブセット検索に加え、無損失ラウンドトリップ（1 バイト完全一致）および非破壊部分編集を単一の型で提供します。

* **名前空間：** `dotrs::System::Xml::XDocument`（`dotrs::prelude` には含まれないため `use dotrs::System::Xml::XDocument;` または `use dotrs::System::Xml::*;` で明示的にインポートします）
* **対応する .NET 11 型：** `System.Xml.Linq.XDocument`（`dotrs` 独自拡張の無損失保持・非破壊部分編集機能を統合）
* **必要な Cargo Feature：** `xml`（`dotrs` クレートで `features = ["xml"]` を指定すると `encoding`・`fs`・`dotrs-xml/encoding`・`dotrs-xml/fs` が自動有効化されます）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **非 LINQ 方針による単一 `dotrs::System::Xml` 統合：** `.NET 11` では `XDocument` 等のツリー API は別名前空間 `System.Xml.Linq` に分離されていますが、`dotrs` では非 LINQ 方針に基づき `System.Xml.Linq` 名前空間は設けず、`XmlReader` / `XmlWriter` / `XDocument` / `XElement` / `XName` / XPath サブセットをすべて単一の `dotrs::System::Xml` へ統合しています。
> * **無損失ラウンドトリップと非破壊部分編集（`dotrs` 独自拡張）：** [`parse_lossless`](#parse_lossless) / [`parse_lossless_with_settings`](#parse_lossless_with_settings) / [`load_bytes_lossless`](#load_bytes_lossless) / [`load_bytes_lossless_with_settings`](#load_bytes_lossless_with_settings) で読み込むと、論理ツリーと同時にギャップなし具象構文木（BOM・文字コード・既定改行コード LF/CRLF・XML 宣言内の空白や引用符・空行・コメント・PI・CDATA・未展開のテキスト/属性実体参照・属性の余白や `=` 前後空白・クォート種別・空要素の3種表記 `<e/>` / `<e />` / `<e></e>`・終了タグ生表記をすべて保持）を内部に構築します。未編集時の [`to_lossless_string`](#to_lossless_string) / [`to_lossless_bytes`](#to_lossless_bytes) は入力と 1 バイト完全一致の往復を保証し、[`set_path_text`](#set_path_text) や [`set_path_attribute`](#set_path_attribute) 等の非破壊部分編集メソッドは未編集領域を一切破壊せず対象箇所のみを更新したうえで論理ツリーを再同期します。
> * **論理ツリー操作と無損失モデルの同期境界：** [`set_declaration`](#set_declaration) / [`root_mut`](#root_mut) / [`nodes_mut`](#nodes_mut) / [`add_node`](#add_node) は論理ツリーのみを更新し、内部の無損失モデルへは反映されません。また [`to_xml_string`](#to_xml_string) / [`to_xml_string_with_options`](#to_xml_string_with_options) / [`to_xml_bytes`](#to_xml_bytes) / `xpath_*` は論理ツリーを参照し、[`to_lossless_string`](#to_lossless_string) / [`to_lossless_bytes`](#to_lossless_bytes) は無損失モデルを参照します。通常パース（[`parse`](#parse) / [`load_bytes`](#load_bytes) / [`load_reader`](#load_reader) 等）または [`new`](#new) / [`with_root`](#with_root) で構築した文書は無損失モデルを持たないため、無損失出力・非破壊編集メソッドを呼ぶと `XmlErrorKind::InvalidOperation` を返します。
> * **ゼロトラスト既定セキュリティと非再帰処理：** 読み込み系の既定設定 `XmlReaderSettings::default()` は `DtdPolicy::Prohibit`（`<!DOCTYPE` 出現時点で即時 `XmlErrorKind::DtdProhibited` 拒否・外部通信一切なし）、`BomPolicy::AutoSkip`、`check_characters = true`、`process_namespaces = true`、および `XmlQuota`（`max_depth = 256`、`max_characters_in_document = 67_108_864`、`max_entity_expansions = 10_000`、`max_characters_from_entities = 1_048_576`、`max_entity_depth = 16`、`max_attributes_per_element = 1_024`、`max_name_length = 65_536`、`max_nodes = 1_000_000`）を適用します。ツリー構築・整形シリアライズ・無損失解析・無損失出力・要素値結合・子孫走査はすべて非再帰で実装されており、深い文書によるスタックオーバーフローを防ぎます。
> * **自動文字コード判別とファイル I/O の配置：** [`load_bytes`](#load_bytes) / [`load_bytes_lossless`](#load_bytes_lossless) 等は UTF-8 / UTF-16LE / UTF-16BE の BOM、BOM なし UTF-16LE/BE の先頭バイトパターン、XML 宣言 `encoding` 属性（`UTF-8` / `UTF-16` / `Shift_JIS` / `EUC-JP` / `ISO-2022-JP` / `ISO-8859-1` / `US-ASCII`）を自動判別します（UTF-32 BOM は `BomPolicy::Reject` 時に `UnexpectedBom`、それ以外は `UnsupportedEncoding`）。なお、`XDocument` 自体はファイルパス I/O メソッドを持たず、`load_file` / `load_file_lossless` / `save_file` / `save_atomic_file_lossless` 等の自由関数が `dotrs::System::Xml`（`fs` 有効時、`xml` で自動有効）に用意されています。
> * **例外廃止と Panic-Free：** すべての失敗はパニックせず `XmlResult<T>`（`Result<T, XmlError>`）として返却されます。

---

## 定義

```rust
#[derive(Clone, Debug)]
pub struct XDocument { /* 内部フィールド非公開 */ }
```

`XDocument` の全フィールド（`declaration: Option<XDeclaration>`, `nodes: Vec<XNode>`, 内部保持用の無損失モデル）は非公開です。構築・参照・編集・検索・出力は以下に列挙する全 37 個の公開メソッドを通じて行います。文書を構成する補助型 [`XNode` / `XAttribute` / `XDeclaration` / `XDocumentType`](./types/XNodeTypes.md) もあわせて参照してください。

---

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone` | 文書全体（宣言・全ノードツリー・無損失モデルおよび保持中の `XmlReaderSettings`）をディープコピーします |
| `Debug` | 内部構造をデバッグ形式で出力します |
| `Default` | [`XDocument::new`](#new) と同等の空文書を返します |

> `XDocument` は `Copy`・`PartialEq`・`Eq`・`Hash`・`core::fmt::Display` を実装していません。文字列出力の比較には [`to_xml_string`](#to_xml_string) または [`to_lossless_string`](#to_lossless_string) の戻り値を使用してください。

---

## メソッド一覧（全 37 件）

### 生成・基本構築（2 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new XDocument()` | `Self` | 空の `XDocument` を生成する（`const fn`） | [例](../../examples/System.Xml/XDocument.md#new) |
| `with_root` | `new XDocument(XElement)` | `Self` | 指定ルート要素のみを持つ `XDocument` を生成する | [例](../../examples/System.Xml/XDocument.md#with_root) |

### 通常パース・読み込み（6 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `parse` | `XDocument.Parse(string)` | `XmlResult<Self>` | 既定設定で文字列を解析して `XDocument` を生成する | [例](../../examples/System.Xml/XDocument.md#parse) |
| `parse_with_settings` | `XDocument.Parse` + `XmlReaderSettings` | `XmlResult<Self>` | 指定 `XmlReaderSettings` で文字列を解析する | [例](../../examples/System.Xml/XDocument.md#parse_with_settings) |
| `load_bytes` | `XDocument.Load(Stream)` 相当 | `XmlResult<Self>` | 既定設定でバイト列（自動文字コード判別付き）を読み込む | [例](../../examples/System.Xml/XDocument.md#load_bytes) |
| `load_bytes_with_settings` | `XDocument.Load` + `XmlReaderSettings` | `XmlResult<Self>` | 指定設定でバイト列（自動文字コード判別付き）を読み込む | [例](../../examples/System.Xml/XDocument.md#load_bytes_with_settings) |
| `load_reader` | `XDocument.Load(Stream)` | `XmlResult<Self>` | 既定設定で `Read` ストリームから読み込む | [例](../../examples/System.Xml/XDocument.md#load_reader) |
| `load_reader_with_settings` | `XDocument.Load(XmlReader)` | `XmlResult<Self>` | 指定設定で `Read` ストリームから読み込む | [例](../../examples/System.Xml/XDocument.md#load_reader_with_settings) |

### 無損失パース・読み込み（4 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `parse_lossless` | 独自拡張 | `XmlResult<Self>` | 既定設定で文字列を無損失解析する | [例](../../examples/System.Xml/XDocument.md#parse_lossless) |
| `parse_lossless_with_settings` | 独自拡張 | `XmlResult<Self>` | 指定設定で文字列を無損失解析する | [例](../../examples/System.Xml/XDocument.md#parse_lossless_with_settings) |
| `load_bytes_lossless` | 独自拡張 | `XmlResult<Self>` | 既定設定でバイト列（BOM・文字コード保持）を無損失解析する | [例](../../examples/System.Xml/XDocument.md#load_bytes_lossless) |
| `load_bytes_lossless_with_settings` | 独自拡張 | `XmlResult<Self>` | 指定設定でバイト列を無損失解析する | [例](../../examples/System.Xml/XDocument.md#load_bytes_lossless_with_settings) |

### 宣言・DTD・ルート・ノード操作（8 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `declaration` | `XDocument.Declaration` (get) | `Option<&XDeclaration>` | XML 宣言への参照を返す | [例](../../examples/System.Xml/XDocument.md#declaration) |
| `set_declaration` | `XDocument.Declaration` (set) | `()` | XML 宣言を設定または解除する（論理ツリーのみ） | [例](../../examples/System.Xml/XDocument.md#set_declaration) |
| `document_type` | `XDocument.DocumentType` | `Option<&XDocumentType>` | 先頭の DTD 宣言ノードへの参照を返す | [例](../../examples/System.Xml/XDocument.md#document_type) |
| `root` | `XDocument.Root` | `Option<&XElement>` | 先頭のルート要素への参照を返す | [例](../../examples/System.Xml/XDocument.md#root) |
| `root_mut` | `XDocument.Root` (可変参照) | `Option<&mut XElement>` | 先頭のルート要素への可変参照を返す | [例](../../examples/System.Xml/XDocument.md#root_mut) |
| `nodes` | `XContainer.Nodes()` | `&[XNode]` | トップレベルノード列のスライスを返す | [例](../../examples/System.Xml/XDocument.md#nodes) |
| `nodes_mut` | 独自拡張 | `&mut Vec<XNode>` | トップレベルノード列への可変参照を返す | [例](../../examples/System.Xml/XDocument.md#nodes_mut) |
| `add_node` | `XContainer.Add(object)` | `()` | トップレベルノード列の末尾へノードを追加する | [例](../../examples/System.Xml/XDocument.md#add_node) |

### シリアライズ（整形出力・無損失出力）（5 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `to_xml_string` | `XNode.ToString()` | `XmlResult<String>` | 既定オプション（`SaveOptions::None`）で整形 XML 文字列を出力する | [例](../../examples/System.Xml/XDocument.md#to_xml_string) |
| `to_xml_string_with_options` | `XNode.ToString(SaveOptions)` | `XmlResult<String>` | 指定 `SaveOptions` で XML 文字列を出力する | [例](../../examples/System.Xml/XDocument.md#to_xml_string_with_options) |
| `to_xml_bytes` | `XDocument.Save(Stream)` 相当 | `XmlResult<Vec<u8>>` | 指定 `XmlEncoding` と `SaveOptions` でバイト列へ変換出力する | [例](../../examples/System.Xml/XDocument.md#to_xml_bytes) |
| `to_lossless_string` | 独自拡張 | `XmlResult<String>` | 無損失保持モデルから 1 バイト一致の XML 文字列を返す | [例](../../examples/System.Xml/XDocument.md#to_lossless_string) |
| `to_lossless_bytes` | 独自拡張 | `XmlResult<Vec<u8>>` | 無損失保持モデルから元 BOM・文字コード保持のバイト列を返す | [例](../../examples/System.Xml/XDocument.md#to_lossless_bytes) |

### XPath サブセット検索（5 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `xpath_elements` | `Extensions.XPathSelectElements` | `XmlResult<Vec<&XElement>>` | XPath サブセットで一致する全要素を返す | [例](../../examples/System.Xml/XDocument.md#xpath_elements) |
| `xpath_elements_with_ns` | `Extensions.XPathSelectElements` (NS 付き) | `XmlResult<Vec<&XElement>>` | 名前空間マップ付き XPath サブセットで一致要素群を返す | [例](../../examples/System.Xml/XDocument.md#xpath_elements_with_ns) |
| `xpath_first_element` | `Extensions.XPathSelectElement` | `XmlResult<Option<&XElement>>` | XPath サブセットで最初に一致する要素を返す | [例](../../examples/System.Xml/XDocument.md#xpath_first_element) |
| `xpath_value` | 独自拡張 | `XmlResult<Option<String>>` | XPath サブセットで最初に一致する要素値または属性値を返す | [例](../../examples/System.Xml/XDocument.md#xpath_value) |
| `xpath_values` | 独自拡張 | `XmlResult<Vec<String>>` | XPath サブセットで一致する全要素値または属性値を返す | [例](../../examples/System.Xml/XDocument.md#xpath_values) |

### 無損失非破壊部分編集（7 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `set_path_text` | 独自拡張 | `XmlResult<()>` | 指定パス要素のテキストを非破壊更新し論理ツリーを再同期する | [例](../../examples/System.Xml/XDocument.md#set_path_text) |
| `set_path_attribute` | 独自拡張 | `XmlResult<()>` | 指定パス要素の属性を非破壊で追加・更新・削除する | [例](../../examples/System.Xml/XDocument.md#set_path_attribute) |
| `remove_path` | 独自拡張 | `XmlResult<bool>` | 指定パス要素（または末尾 `/@attr` 属性）を非破壊削除する | [例](../../examples/System.Xml/XDocument.md#remove_path) |
| `append_child_at_path` | 独自拡張 | `XmlResult<()>` | 周囲のインデント・改行・クォートを継承して子要素を末尾追加する | [例](../../examples/System.Xml/XDocument.md#append_child_at_path) |
| `leading_comment_at_path` | 独自拡張 | `XmlResult<Option<String>>` | 指定パス要素の直前にあるコメント本文を取得する | [例](../../examples/System.Xml/XDocument.md#leading_comment_at_path) |
| `set_leading_comment_at_path` | 独自拡張 | `XmlResult<()>` | 指定パス要素の直前コメントを非破壊で挿入・更新・削除する | [例](../../examples/System.Xml/XDocument.md#set_leading_comment_at_path) |
| `append_comment_at_path` | 独自拡張 | `XmlResult<()>` | 指定パス要素内の末尾へコメントを非破壊追加する | [例](../../examples/System.Xml/XDocument.md#append_comment_at_path) |

---

## 簡易編集パス構文（非破壊部分編集メソッド共通）

[`set_path_text`](#set_path_text) 等の非破壊部分編集メソッドでは、XPath フル構文ではなく簡易編集パスを使用します（`//` 子孫軸や Clark 記法 `{ns}local` は対象外）。

* 先頭 `/` は省略可能です。空セグメントおよび `.` セグメントは無視されます。
* 要素セグメントは生タグ名（接頭辞がある場合は `prefix:local`）またはワイルドカード `*` を指定します。
* 述語は 1 始まりの位置指定 `[1]`, `[2]`, ... または生属性値完全一致 `[@attr='val']` / `[@attr="val"]` の 2 種類のみ対応します（`[0]` や `=` のない `[@attr]` は `XmlErrorKind::InvalidPath`）。
* 末尾の `/@attr` は属性指定です（[`remove_path`](#remove_path) で属性削除に使用、[`set_path_text`](#set_path_text) では `InvalidPath` として拒否）。

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.Xml/XDocument.md#new)

```rust
pub const fn new() -> Self
```

空の `XDocument` を生成します。

* **引数：** なし
* **戻り値：** `declaration == None`、`nodes` が空、無損失モデルなしの `XDocument`。
* **エラー条件 / 境界挙動：** 失敗しません（コンパイル時定数式で利用可能な `const fn`）。

### with_root

[コード例を見る](../../examples/System.Xml/XDocument.md#with_root)

```rust
pub fn with_root(root: XElement) -> Self
```

指定されたルート要素のみを格納した `XDocument` を生成します。

* **引数：**
  * `root: XElement` — 文書のルートとして配置する要素ノード。
* **戻り値：** `declaration == None`、`nodes == [XNode::Element(root)]`、無損失モデルなしの `XDocument`。
* **エラー条件 / 境界挙動：** 失敗しません。後から [`set_declaration`](#set_declaration) で宣言を付与したり、[`add_node`](#add_node) で末尾コメントを追加したりできます。

### parse

[コード例を見る](../../examples/System.Xml/XDocument.md#parse)

```rust
pub fn parse(xml: &str) -> XmlResult<Self>
```

既定設定（`XmlReaderSettings::default()`）で XML 文字列を解析し、`XDocument` を構築します。内部で [`parse_with_settings`](#parse_with_settings) を呼び出します。

* **引数：**
  * `xml: &str` — 解析対象の XML 文字列。
* **戻り値：** 構築された `XDocument`（無損失モデルは保持しません）。
* **エラー条件 / 境界挙動：** 構文エラー・未閉じタグ・不正文字・未定義名前空間接頭辞・重複属性・DTD 出現（`DtdProhibited`）・先頭 BOM 拒否以外の BOM 処理後不正・複数/欠如ルート要素・クォータ超過（`QuotaExceeded`）等で対応する `XmlError` を返します。

### parse_with_settings

[コード例を見る](../../examples/System.Xml/XDocument.md#parse_with_settings)

```rust
pub fn parse_with_settings(xml: &str, settings: &XmlReaderSettings) -> XmlResult<Self>
```

指定した `XmlReaderSettings` を適用して XML 文字列を非再帰解析し、`XDocument` を構築します。

* **引数：**
  * `xml: &str` — 解析対象の XML 文字列。
  * `settings: &XmlReaderSettings` — 準拠レベル・DTD 方針・BOM 方針・文字検査・空白/コメント/PI 無視・名前空間処理・クォータ上限を収めた設定。
* **戻り値：** 構築された `XDocument`（無損失モデルは保持しません）。
* **エラー条件 / 境界挙動：**
  * `settings.quota.max_nodes > 0` かつ構築ノード総数（要素・Text・`xml:space="preserve"` 下の有意空白・CDATA・Comment・PI・DocumentType）が上限を超えると `XmlErrorKind::QuotaExceeded` を返します。
  * `ConformanceLevel::Document` では単一ルート要素が必須、`ConformanceLevel::Fragment` では複数トップレベル要素・テキストを許容します。
  * `settings.dtd_policy` が `DtdPolicy::Prohibit` なら `<!DOCTYPE` で `DtdProhibited`、`Ignore` なら読み飛ばし、`AllowInternalEntities` なら内部一般実体のみ展開（外部実体・パラメータ実体は `ExternalEntityProhibited`）します。

### load_bytes

[コード例を見る](../../examples/System.Xml/XDocument.md#load_bytes)

```rust
pub fn load_bytes(bytes: &[u8]) -> XmlResult<Self>
```

既定設定でバイト列から文字エンコーディングを自動判別・デコードし、`XDocument` を構築します。内部で [`load_bytes_with_settings`](#load_bytes_with_settings) を呼び出します。

* **引数：**
  * `bytes: &[u8]` — 解析対象の XML バイト列。
* **戻り値：** 構築された `XDocument`（無損失モデルは保持しません）。
* **エラー条件 / 境界挙動：** UTF-32 BOM は `UnsupportedEncoding`、BOM と宣言 `encoding` 属性の矛盾は `EncodingMismatch`、未対応エンコーディング名は `UnsupportedEncoding`、不正バイト列は `InvalidEncoding`、デコード後の文書長が `max_characters_in_document` を超えると `QuotaExceeded` を返します。デコード後の XML 検証では構文エラー（`SyntaxError`）・終端不足（`UnexpectedEof`）・非許容文字（`InvalidCharacter`）・名前/名前空間/接頭辞不正（`InvalidName` / `InvalidNamespace` / `UndefinedPrefix`）・属性重複（`DuplicateAttribute`）・タグ不一致/未閉じ（`MismatchedEndTag` / `UnclosedElement`）・DTD 禁止（`DtdProhibited`）・ルート要素不正（`MultipleRootElements` / `MissingRootElement`）・ノード数超過（`QuotaExceeded`）を返します。

### load_bytes_with_settings

[コード例を見る](../../examples/System.Xml/XDocument.md#load_bytes_with_settings)

```rust
pub fn load_bytes_with_settings(bytes: &[u8], settings: &XmlReaderSettings) -> XmlResult<Self>
```

指定した `XmlReaderSettings` でバイト列から文字コードを自動判別・デコードし、`XDocument` を構築します。

* **引数：**
  * `bytes: &[u8]` — 解析対象の XML バイト列。
  * `settings: &XmlReaderSettings` — BOM 方針（`BomPolicy::Reject` で先頭 BOM 検出時に `UnexpectedBom`）および解析・クォータ設定。
* **戻り値：** 構築された `XDocument`（無損失モデルは保持しません）。
* **エラー条件 / 境界挙動：** `BomPolicy::Reject` 指定時は UTF-32 / UTF-8 / UTF-16LE / UTF-16BE のいずれの先頭 BOM も 1 行目 1 列目で `XmlErrorKind::UnexpectedBom` を返します。BOM 処理後の文字コード判別では `UnsupportedEncoding` / `EncodingMismatch` / `InvalidEncoding` / `QuotaExceeded`（`max_characters_in_document` 超過）、その後の XML 構文・セキュリティ検証では `SyntaxError` / `DtdProhibited` / `ExternalEntityProhibited` / `UndefinedEntity` / `CyclicEntity` / `MultipleRootElements` / `MissingRootElement` / `QuotaExceeded`（`max_nodes` 等）を返します。

### load_reader

[コード例を見る](../../examples/System.Xml/XDocument.md#load_reader)

```rust
pub fn load_reader<R: Read>(reader: &mut R) -> XmlResult<Self>
```

既定設定で `dotrs::System::IO::Read` 実装ストリームから読み込み、`XDocument` を構築します。内部で [`load_reader_with_settings`](#load_reader_with_settings) を呼び出します。

* **引数：**
  * `reader: &mut R` — XML バイト列を供給する `Read` 実装ストリーム。
* **戻り値：** 構築された `XDocument`（無損失モデルは保持しません）。
* **エラー条件 / 境界挙動：** ストリーム読み取り失敗時は `IoError` を `XmlError` へ変換して返します（`InvalidUtf8` → `InvalidEncoding`、`UnexpectedEof` → `UnexpectedEof`、その他 → `Io` かつ元の `IoErrorKind` を保持）。読み取り後の文字コード判別・BOM 検査・XML 構文/セキュリティ検証・クォータ検査の失敗時も、それぞれ対応する `XmlErrorKind` を返します。

### load_reader_with_settings

[コード例を見る](../../examples/System.Xml/XDocument.md#load_reader_with_settings)

```rust
pub fn load_reader_with_settings<R: Read>(
    reader: &mut R,
    settings: &XmlReaderSettings,
) -> XmlResult<Self>
```

指定した `XmlReaderSettings` で `Read` 実装ストリームから読み込み、`XDocument` を構築します。

* **引数：**
  * `reader: &mut R` — XML バイト列を供給する `Read` 実装ストリーム。
  * `settings: &XmlReaderSettings` — BOM 方針・DTD 方針・クォータ等の読み込み設定。
* **戻り値：** 構築された `XDocument`（無損失モデルは保持しません）。
* **エラー条件 / 境界挙動：** I/O エラー・文字コード判別エラー・XML 構文/セキュリティ検証エラー・`max_nodes` 等のクォータ超過時に `XmlError` を返します。

### parse_lossless

[コード例を見る](../../examples/System.Xml/XDocument.md#parse_lossless)

```rust
pub fn parse_lossless(xml: &str) -> XmlResult<Self>
```

既定設定で XML 文字列を無損失解析し、未編集時の 1 バイト一致往復と非破壊部分編集が可能な `XDocument` を生成します。内部で [`parse_lossless_with_settings`](#parse_lossless_with_settings) を呼び出します。

* **引数：**
  * `xml: &str` — 解析対象の XML 文字列（先頭に `'\u{FEFF}'` を含んでいても保持されます）。
* **戻り値：** 論理ツリーと無損失保持モデルの双方を備えた `XDocument`。
* **エラー条件 / 境界挙動：** [`parse`](#parse) と同じ厳格検証を実施し、失敗時は `XmlError` を返します。

### parse_lossless_with_settings

[コード例を見る](../../examples/System.Xml/XDocument.md#parse_lossless_with_settings)

```rust
pub fn parse_lossless_with_settings(
    xml: &str,
    settings: &XmlReaderSettings,
) -> XmlResult<Self>
```

指定した `XmlReaderSettings` で XML 文字列を無損失解析します。保持された `settings` は、その後の非破壊部分編集メソッドによる論理ツリー再同期にも継承されます（例：`DtdPolicy::AllowInternalEntities` を維持したまま編集可能）。

* **引数：**
  * `xml: &str` — 解析対象の XML 文字列。
  * `settings: &XmlReaderSettings` — 解析・再同期に使用する設定。
* **戻り値：** 論理ツリーと無損失保持モデルを備えた `XDocument`。
* **エラー条件 / 境界挙動：**
  * まず [`parse_with_settings`](#parse_with_settings) で厳格検証を行い、続けて無損失 CST を非再帰構築します。
  * 先頭が `'\u{FEFF}'` の場合は内部の `raw_bom` に `b"\xEF\xBB\xBF"`、`encoding` に `XmlEncoding::Utf8Bom` を記録します（それ以外は空 `raw_bom`・`XmlEncoding::Utf8`）。

### load_bytes_lossless

[コード例を見る](../../examples/System.Xml/XDocument.md#load_bytes_lossless)

```rust
pub fn load_bytes_lossless(bytes: &[u8]) -> XmlResult<Self>
```

既定設定でバイト列を自動文字コード判別付きで無損失解析し、元の BOM とエンコーディング種別を保持した `XDocument` を生成します。内部で [`load_bytes_lossless_with_settings`](#load_bytes_lossless_with_settings) を呼び出します。

* **引数：**
  * `bytes: &[u8]` — 解析対象の XML バイト列。
* **戻り値：** 論理ツリー・無損失保持モデル・元 BOM・検出済み `XmlEncoding` を備えた `XDocument`。
* **エラー条件 / 境界挙動：** 文字コード判別・BOM 検査・XML 厳格検証・クォータ検査のいずれかに違反した場合は `XmlError` を返します。

### load_bytes_lossless_with_settings

[コード例を見る](../../examples/System.Xml/XDocument.md#load_bytes_lossless_with_settings)

```rust
pub fn load_bytes_lossless_with_settings(
    bytes: &[u8],
    settings: &XmlReaderSettings,
) -> XmlResult<Self>
```

指定した `XmlReaderSettings` でバイト列を無損失解析し、元の BOM・検出エンコーディング・`settings` を保持します。

* **引数：**
  * `bytes: &[u8]` — 解析対象の XML バイト列。
  * `settings: &XmlReaderSettings` — BOM 方針・DTD 方針・クォータ等の設定。
* **戻り値：** 論理ツリーと無損失保持モデルを備えた `XDocument`。
* **エラー条件 / 境界挙動：** `BomPolicy::Reject` 時の先頭 BOM（`UnexpectedBom`）、UTF-32（`UnsupportedEncoding`）、BOM と宣言の矛盾（`EncodingMismatch`）、不正バイト列（`InvalidEncoding`）、デコード後文字数超過（`QuotaExceeded`）、その他 XML 検証エラーを返します。

### declaration

[コード例を見る](../../examples/System.Xml/XDocument.md#declaration)

```rust
pub fn declaration(&self) -> Option<&XDeclaration>
```

文書に設定されている XML 宣言（[`XDeclaration`](./types/XNodeTypes.md)）への不変参照を返します。

* **引数：** なし
* **戻り値：** 宣言が存在する場合は `Some(&XDeclaration)`、未設定の場合は `None`。
* **エラー条件 / 境界挙動：** 失敗しません。

### set_declaration

[コード例を見る](../../examples/System.Xml/XDocument.md#set_declaration)

```rust
pub fn set_declaration(&mut self, declaration: Option<XDeclaration>)
```

論理ツリー側の XML 宣言を設定または解除（`None`）します。

* **引数：**
  * `declaration: Option<XDeclaration>` — 設定する宣言、または宣言を削除する場合は `None`。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** 失敗しません。無損失モデル側は変更しないため、[`to_lossless_string`](#to_lossless_string) / [`to_lossless_bytes`](#to_lossless_bytes) の出力には影響しません。

### document_type

[コード例を見る](../../examples/System.Xml/XDocument.md#document_type)

```rust
pub fn document_type(&self) -> Option<&XDocumentType>
```

トップレベルノード列から最初に見つかった DTD 宣言（[`XDocumentType`](./types/XNodeTypes.md)）への参照を返します。

* **引数：** なし
* **戻り値：** `XNode::DocumentType` が存在する場合は `Some(&XDocumentType)`、存在しない場合は `None`。
* **エラー条件 / 境界挙動：** 失敗しません。

### root

[コード例を見る](../../examples/System.Xml/XDocument.md#root)

```rust
pub fn root(&self) -> Option<&XElement>
```

トップレベルノード列から最初に見つかった要素ノード（ルート要素）への不変参照を返します。

* **引数：** なし
* **戻り値：** `XNode::Element` が存在する場合は `Some(&XElement)`、空文書やルート要素なしフラグメントの場合は `None`。
* **エラー条件 / 境界挙動：** 失敗しません。

### root_mut

[コード例を見る](../../examples/System.Xml/XDocument.md#root_mut)

```rust
pub fn root_mut(&mut self) -> Option<&mut XElement>
```

トップレベルノード列から最初に見つかった要素ノード（ルート要素）への可変参照を返します。

* **引数：** なし
* **戻り値：** `XNode::Element` が存在する場合は `Some(&mut XElement)`、存在しない場合は `None`。
* **エラー条件 / 境界挙動：** 失敗しません。ここで加えた変更は論理ツリーにのみ反映され、無損失モデルには同期されません。

### nodes

[コード例を見る](../../examples/System.Xml/XDocument.md#nodes)

```rust
pub fn nodes(&self) -> &[XNode]
```

文書のトップレベルノード列（プロローグのコメント/PI/DTD・ルート要素・エピローグのコメント/PI 等）を出現順のスライスで返します。

* **引数：** なし
* **戻り値：** トップレベル [`XNode`](./types/XNodeTypes.md) スライス。
* **エラー条件 / 境界挙動：** 失敗しません。

### nodes_mut

[コード例を見る](../../examples/System.Xml/XDocument.md#nodes_mut)

```rust
pub fn nodes_mut(&mut self) -> &mut Vec<XNode>
```

文書のトップレベルノード列を格納する `Vec<XNode>` への可変参照を返します。

* **引数：** なし
* **戻り値：** トップレベルノード列への可変参照。
* **エラー条件 / 境界挙動：** 失敗しません。ここで加えた変更は論理ツリーにのみ反映され、無損失モデルには同期されません。

### add_node

[コード例を見る](../../examples/System.Xml/XDocument.md#add_node)

```rust
pub fn add_node(&mut self, node: XNode)
```

文書のトップレベルノード列の末尾へノードを追加します。

* **引数：**
  * `node: XNode` — 追加するノード（コメント・処理命令・要素・DTD 等）。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** 失敗しません。ここで追加したノードは論理ツリーにのみ反映され、無損失モデルには同期されません。また [`to_xml_string`](#to_xml_string) 出力時は文書準拠規則（`ConformanceLevel::Document`）に従って検証されます。

### to_xml_string

[コード例を見る](../../examples/System.Xml/XDocument.md#to_xml_string)

```rust
pub fn to_xml_string(&self) -> XmlResult<String>
```

既定の整形オプション（`SaveOptions::None`）で論理ツリーを非再帰シリアライズし、XML 文字列を返します。内部で [`to_xml_string_with_options`](#to_xml_string_with_options) を呼び出します。

* **引数：** なし
* **戻り値：** インデント整形済み（重複 `xmlns` 宣言抑制・未宣言名前空間への自動 `xmlns` / 接頭辞補完付き）の UTF-8 XML 文字列。
* **エラー条件 / 境界挙動：** `XmlWriter` 準拠検証（複数ルート・不正文字・コメント内 `--`・PI ターゲット `xml` 等）に違反した場合に `XmlError` を返します。

### to_xml_string_with_options

[コード例を見る](../../examples/System.Xml/XDocument.md#to_xml_string_with_options)

```rust
pub fn to_xml_string_with_options(&self, options: SaveOptions) -> XmlResult<String>
```

指定された `SaveOptions` に従って論理ツリーを非再帰シリアライズします。

* **引数：**
  * `options: SaveOptions` — `None`（インデントあり）、`DisableFormatting`（インデント・改行なしコンパクト出力）、`OmitDuplicateNamespaces`（インデントあり）。いずれのモードでも親スコープと重複する `xmlns` 宣言は抑制されます。
* **戻り値：** シリアライズされた XML 文字列。
* **エラー条件 / 境界挙動：**
  * `declaration()` が `None` なら XML 宣言を省略します。`Some(decl)` の場合、`decl.encoding` が `XmlEncoding::from_label` で解決できればその出力エンコーディング名を反映し、`decl.standalone` が `Some("yes")` なら `standalone="yes"`、その他 `Some(_)` なら `standalone="no"` を出力します。
  * XML 非許容文字・不正コメント・不正 PI・不正 DOCTYPE・文書準拠違反等がある場合は `XmlError` を返します。

### to_xml_bytes

[コード例を見る](../../examples/System.Xml/XDocument.md#to_xml_bytes)

```rust
pub fn to_xml_bytes(&self, encoding: XmlEncoding, options: SaveOptions) -> XmlResult<Vec<u8>>
```

論理ツリーを指定 `SaveOptions` で文字列化したうえで、指定された `XmlEncoding` のバイト列へ変換して返します。

* **引数：**
  * `encoding: XmlEncoding` — 出力先エンコーディング（`Utf8`, `Utf8Bom`, `Utf16Le`, `Utf16LeBom`, `Utf16Be`, `Utf16BeBom`, `ShiftJis`, `EucJp`, `Iso2022Jp`, `Latin1`, `Ascii`）。
  * `options: SaveOptions` — シリアライズ時の整形オプション。
* **戻り値：** エンコード済みバイト列（`Utf8Bom` / `Utf16LeBom` / `Utf16BeBom` では対応する BOM を先頭へ付与し、先頭 XML 宣言に `encoding` 属性があれば対象文字コード名へ自動整合）。
* **エラー条件 / 境界挙動：** 整形時の検証エラー、または指定エンコーディングで表現できない文字が含まれる場合の `XmlErrorKind::InvalidEncoding` 等を返します。

### to_lossless_string

[コード例を見る](../../examples/System.Xml/XDocument.md#to_lossless_string)

```rust
pub fn to_lossless_string(&self) -> XmlResult<String>
```

内部の無損失保持モデルを非再帰レンダリングし、未編集時は入力と 1 バイト完全一致の XML 文字列を返します。

* **引数：** なし
* **戻り値：** 無損失復元された XML 文字列（元の `raw_bom` が UTF-8 BOM `b"\xEF\xBB\xBF"` の場合は先頭 `\u{FEFF}` も復元）。
* **エラー条件 / 境界挙動：** [`parse_lossless`](#parse_lossless) / [`load_bytes_lossless`](#load_bytes_lossless) 系で読み込まれていない文書に対して呼び出すと `XmlErrorKind::InvalidOperation` を返します。

### to_lossless_bytes

[コード例を見る](../../examples/System.Xml/XDocument.md#to_lossless_bytes)

```rust
pub fn to_lossless_bytes(&self) -> XmlResult<Vec<u8>>
```

内部の無損失保持モデルから、読み込み時の元 BOM・元エンコーディングを保ったまま（XML 宣言の `encoding` 属性を書き換えずに）バイト列を返します。

* **引数：** なし
* **戻り値：** 元 BOM を先頭に連結し、検出時エンコーディングで符号化した XML バイト列。
* **エラー条件 / 境界挙動：** 無損失モードで読み込まれていない場合は `XmlErrorKind::InvalidOperation`、エンコード不能な文字が編集で追加されていた場合は `XmlErrorKind::InvalidEncoding` を返します。

### xpath_elements

[コード例を見る](../../examples/System.Xml/XDocument.md#xpath_elements)

```rust
pub fn xpath_elements(&self, expr: &str) -> XmlResult<Vec<&XElement>>
```

安全・非再帰の XPath サブセット式を文書ルートに対して評価し、一致した全要素への参照を文書順で返します。

* **引数：**
  * `expr: &str` — XPath サブセット式（`/` 子軸、`//` 子孫軸、`.` 自己、`*` ワイルドカード、ローカル名、`prefix:local`、Clark 記法 `{uri}local`、位置述語 `[N]`、属性存在述語 `[@a]`、属性値一致述語 `[@a='v']` / `[@a="v"]`、子要素値一致述語 `[child='v']` に対応）。
* **戻り値：** 一致する `&XElement` の `Vec`。ルート要素が存在しない文書では空の `Vec` を返します。
* **エラー条件 / 境界挙動：** 空式・括弧や引用符の未閉じ・未対応述語・不正 QName / Clark 記法などの場合は、ルート要素の有無にかかわらず `XmlErrorKind::InvalidPath` を返します。

### xpath_elements_with_ns

[コード例を見る](../../examples/System.Xml/XDocument.md#xpath_elements_with_ns)

```rust
pub fn xpath_elements_with_ns(
    &self,
    expr: &str,
    ns_map: &XmlNamespaceMap,
) -> XmlResult<Vec<&XElement>>
```

名前空間接頭辞マップ（`XmlNamespaceMap`）を伴って XPath サブセット式を評価し、一致した全要素への参照を返します。

* **引数：**
  * `expr: &str` — XPath サブセット式。
  * `ns_map: &XmlNamespaceMap` — クエリ式中の `prefix:local` を名前空間 URI へ解決するためのマップ。
* **戻り値：** 一致する `&XElement` の `Vec`（ルート要素なし時は空）。
* **エラー条件 / 境界挙動：** `expr` の構文不正時は `XmlErrorKind::InvalidPath` を返します。接頭辞が `ns_map` に存在しない場合は対象要素自身のスコープ宣言、次いで接頭辞文字列でフォールバック照合します。

### xpath_first_element

[コード例を見る](../../examples/System.Xml/XDocument.md#xpath_first_element)

```rust
pub fn xpath_first_element(&self, expr: &str) -> XmlResult<Option<&XElement>>
```

XPath サブセット式に最初に一致する要素への参照を返します。

* **引数：**
  * `expr: &str` — XPath サブセット式。
* **戻り値：** 最初に一致した要素がある場合は `Some(&XElement)`、一致なしまたはルート要素なしの場合は `None`。
* **エラー条件 / 境界挙動：** `expr` の構文不正時は `XmlErrorKind::InvalidPath` を返します。

### xpath_value

[コード例を見る](../../examples/System.Xml/XDocument.md#xpath_value)

```rust
pub fn xpath_value(&self, expr: &str) -> XmlResult<Option<String>>
```

XPath サブセット式で最初に一致した要素の値（`XElement::value()`）または末尾 `/@attr` 指定時は属性値を返します。

* **引数：**
  * `expr: &str` — XPath サブセット式（末尾に `/@attr` を置くと名前空間宣言を除く属性値を取得）。
* **戻り値：** 最初に一致した値がある場合は `Some(String)`、一致なしまたはルート要素なしの場合は `None`。
* **エラー条件 / 境界挙動：** `expr` の構文不正（`'@...'` が末尾以外に置かれた場合を含む）時は `XmlErrorKind::InvalidPath` を返します。名前空間マップが必要な場合は自由関数 `dotrs::System::Xml::select_values_with_ns` を利用してください。

### xpath_values

[コード例を見る](../../examples/System.Xml/XDocument.md#xpath_values)

```rust
pub fn xpath_values(&self, expr: &str) -> XmlResult<Vec<String>>
```

XPath サブセット式で一致した全要素の値（または末尾 `/@attr` 属性値）を収集して返します。

* **引数：**
  * `expr: &str` — XPath サブセット式。
* **戻り値：** 一致する文字列値の `Vec`（一致なしまたはルート要素なし時は空）。
* **エラー条件 / 境界挙動：** `expr` の構文不正時は `XmlErrorKind::InvalidPath` を返します。

### set_path_text

[コード例を見る](../../examples/System.Xml/XDocument.md#set_path_text)

```rust
pub fn set_path_text(&mut self, path: &str, text: &str) -> XmlResult<()>
```

無損失保持モデル上の指定パス要素のテキスト内容を非破壊で置き換え、論理ツリーを再同期します。未編集領域の改行・コメント・空白・他要素のクォート等は一切変化しません。

* **引数：**
  * `path: &str` — 更新対象要素の簡易編集パス。
  * `text: &str` — 設定するテキスト値（`&`, `<`, `>`, `\r` は自動で XML エスケープ）。空文字列なら子ノードを空にします。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件 / 境界挙動：**
  * 無効なパスまたは末尾 `/@attr` 指定時は `XmlErrorKind::InvalidPath`。
  * `text` に XML 非許容文字が含まれる場合は `XmlErrorKind::InvalidCharacter`。
  * 無損失モードでない場合は `XmlErrorKind::InvalidOperation`。
  * 要素が見つからない場合は対象パス情報付きの `XmlErrorKind::PathNotFound`。
  * 対象が自己終了タグ（`<flag/>` 等）の場合は開始・終了タグ `<flag>...</flag>` へ自動展開します。

### set_path_attribute

[コード例を見る](../../examples/System.Xml/XDocument.md#set_path_attribute)

```rust
pub fn set_path_attribute(
    &mut self,
    path: &str,
    attr_name: &str,
    value: Option<&str>,
) -> XmlResult<()>
```

無損失保持モデル上の指定パス要素の属性を非破壊で追加・更新（`Some`）または削除（`None`）し、論理ツリーを再同期します。

* **引数：**
  * `path: &str` — 対象要素の簡易編集パス（末尾 `/@attr` が含まれていても無視され要素を指定）。
  * `attr_name: &str` — 属性名（XML 1.0 `Name` として最大 `65_536` バイトまで検証）。
  * `value: Option<&str>` — `Some(v)` なら追加または更新（必要な特殊文字・対象クォート・`\t`/`\n`/`\r` を自動エスケープ）、`None` なら既存属性を削除。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件 / 境界挙動：**
  * `attr_name` が不正なら `InvalidName`、`65_536` バイト超過なら `QuotaExceeded`、`path` 不正なら `InvalidPath`。
  * `value` に XML 非許容文字が含まれる場合は `InvalidCharacter`。
  * 無損失モードでない場合は `InvalidOperation`、要素不在時はパス情報付きの `PathNotFound`。
  * 既存属性の更新時は元のクォート種別・`=` 前後空白・直前空白を維持します。新規追加時は末尾属性のクォート種別（属性がなければ `"`）を引き継ぎ、直前空白 `" "` を付与します。存在しない属性に `None` を指定した場合は何もせず成功します。

### remove_path

[コード例を見る](../../examples/System.Xml/XDocument.md#remove_path)

```rust
pub fn remove_path(&mut self, path: &str) -> XmlResult<bool>
```

無損失保持モデル上の指定パス要素、または末尾 `/@attr` で指定された属性を非破壊削除し、変更があった場合に論理ツリーを再同期します。

* **引数：**
  * `path: &str` — 削除対象要素または `/@attr` 属性の簡易編集パス。
* **戻り値：** 実際に削除できた場合は `Ok(true)`、対象要素または属性が存在しなかった場合は `Ok(false)`（エラーにしません）。
* **エラー条件 / 境界挙動：**
  * パス構文不正時は `XmlErrorKind::InvalidPath`、無損失モードでない場合は `XmlErrorKind::InvalidOperation`。
  * 独占行にある要素を削除する場合、直前の行インデントと直後の改行 1 個（`\r\n` または `\n`）もあわせて綺麗に除去し、周囲のインデント構造を崩しません。

### append_child_at_path

[コード例を見る](../../examples/System.Xml/XDocument.md#append_child_at_path)

```rust
pub fn append_child_at_path(
    &mut self,
    parent_path: &str,
    child_name: &str,
    attributes: &[(&str, &str)],
    text: Option<&str>,
) -> XmlResult<()>
```

親要素の末尾へ、周囲のインデント・検出済み改行コード（LF / CRLF）・子要素属性のクォート種別を引き継いで新しい子要素を非破壊追加し、論理ツリーを再同期します。

* **引数：**
  * `parent_path: &str` — 親要素の簡易編集パス（末尾 `/@attr` があっても要素部を使用）。
  * `child_name: &str` — 追加する子要素名（XML 1.0 `Name` として最大 `65_536` バイトまで検証）。
  * `attributes: &[(&str, &str)]` — `(属性名, 値)` のスライス。各属性名は `validate_name` で検証され、値は推定されたクォート種別でエスケープされます。
  * `text: Option<&str>` — `Some(t)` かつ非空なら `<child ...>escaped</child>`、それ以外（`None` または `Some("")`）なら自己終了タグ `<child .../>` を生成します。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件 / 境界挙動：** 名前不正は `InvalidName`（長さ超過は `QuotaExceeded`）、パス不正は `InvalidPath`、XML 非許容文字は `InvalidCharacter`、非無損失文書は `InvalidOperation`、親要素不在時はパス情報付きの `PathNotFound`。親要素が自己終了タグの場合は開始・終了タグへ自動展開します。既存子要素からインデントが見つからない場合は親閉じインデントに半角スペース 2 文字を加え、クォート種別は `"` を既定とします。

### leading_comment_at_path

[コード例を見る](../../examples/System.Xml/XDocument.md#leading_comment_at_path)

```rust
pub fn leading_comment_at_path(&self, path: &str) -> XmlResult<Option<String>>
```

無損失保持モデル上の指定パス要素の直前に配置されたコメント本文（`<!--` と `-->` を除いた内側文字列）を取得します。

* **引数：**
  * `path: &str` — 対象要素の簡易編集パス。
* **戻り値：** 空白・改行ノードを隔てた直前にコメントがある場合は `Ok(Some(本文))`、コメントがない場合は `Ok(None)`。
* **エラー条件 / 境界挙動：** 非無損失文書は `InvalidOperation`、パス構文不正は `InvalidPath`、対象要素不在時はパス情報付きの `PathNotFound` を返します。

### set_leading_comment_at_path

[コード例を見る](../../examples/System.Xml/XDocument.md#set_leading_comment_at_path)

```rust
pub fn set_leading_comment_at_path(
    &mut self,
    path: &str,
    comment: Option<&str>,
) -> XmlResult<()>
```

指定パス要素の直前コメントを非破壊で挿入・更新（`Some`）または削除（`None`）し、論理ツリーを再同期します。

* **引数：**
  * `path: &str` — 対象要素の簡易編集パス。
  * `comment: Option<&str>` — `Some(text)` なら直前コメントを更新または新規挿入（`<!--` と `-->` は自動付与）、`None` なら直前コメントと直後の改行 1 個を削除。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件 / 境界挙動：**
  * `comment` 内に `"--"` が含まれる、または末尾が `'-'` で終わる場合は `XmlErrorKind::InvalidComment`。XML 非許容文字が含まれる場合は `XmlErrorKind::InvalidCharacter`。
  * パス構文不正は `InvalidPath`、非無損失文書は `InvalidOperation`、対象要素不在時はパス情報付きの `PathNotFound`。
  * 既存コメントがなく `None` を指定した場合は何もせず `Ok(())` を返します。新規挿入時は対象要素の直前行インデントおよび文書の既定改行コードを引き継ぎます。

### append_comment_at_path

[コード例を見る](../../examples/System.Xml/XDocument.md#append_comment_at_path)

```rust
pub fn append_comment_at_path(&mut self, parent_path: &str, comment: &str) -> XmlResult<()>
```

指定パス要素内の末尾へコメントを非破壊追加し、論理ツリーを再同期します。

* **引数：**
  * `parent_path: &str` — 親要素の簡易編集パス。
  * `comment: &str` — 追加するコメント本文（`<!--` と `-->` は自動付与）。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件 / 境界挙動：** `comment` に `"--"` または末尾 `'-'` が含まれる場合は `InvalidComment`、非許容文字は `InvalidCharacter`、パス不正は `InvalidPath`、非無損失文書は `InvalidOperation`、親要素不在時はパス情報付きの `PathNotFound`。親要素が自己終了タグの場合は開始・終了タグへ自動展開し、周囲のインデント・改行コードを引き継いで挿入します。
