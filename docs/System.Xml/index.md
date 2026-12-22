[仕様トップ](../index.md) > System.Xml ｜ [この名前空間のコード例一覧へ](../../examples/System.Xml/index.md)

# System.Xml

`dotrs::System::Xml` は、W3C XML 1.0 第 5 版および Namespaces in XML 1.0 に準拠した、外部クレート依存ゼロ・`#![no_std]` + `alloc`・`#![forbid(unsafe_code)]` の単一統合 XML 名前空間です。前方専用のストリーミング入出力（[`XmlReader`](./XmlReader.md) / [`XmlWriter`](./XmlWriter.md)）、型変換（[`XmlConvert`](./XmlConvert.md)）、DOM ツリーおよび無損失編集（[`XDocument`](./XDocument.md) / [`XElement`](./XElement.md) / [`XName`](./XName.md)）、XPath サブセット検索（[`XPath`](./XPath.md)）、ならびにファイル・ストリーム・構造体相互変換（[`XmlIoAndConvert`](./XmlIoAndConvert.md)）を単一の名前空間で提供します。

* **必要な Cargo Feature：** `xml`（`encoding` と `fs` が自動的に有効化されます）
  * `default` および `offline` メタ Feature の双方に含まれます。
  * `default-features = false` で利用する場合は、`Cargo.toml` で `features = ["xml"]` を指定してください。
* **prelude 再公開：** `dotrs::prelude` には収録されないため、`use dotrs::System::Xml::...;` のように明示的にインポートして利用します。

> [!NOTE]
> **`.NET 11` からの設計変更・セキュリティ設計**
> * **`.NET` の `System.Xml.Linq` 名前空間を設けない理由（非 LINQ 方針）：** Rust では標準のイテレータ（`iter()` / `filter()` / `map()` / `flat_map()` 等）が言語標準基盤として充実しており、LINQ 相当の別名前空間を設ける必要がないため、`.NET` のように `System.Xml.Linq` へ分離せず、ストリーミング API とツリー API を単一統合の `dotrs::System::Xml` に一本化しています。
> * **XXE / Billion Laughs 完全遮断：** 既定設定（`DtdPolicy::Prohibit`）では `<!DOCTYPE` の出現時点で即時 `XmlErrorKind::DtdProhibited` を返し、外部実体攻撃（XXE）を完全に遮断します。`DtdPolicy::AllowInternalEntities` を明示選択した場合も、外部 `SYSTEM`/`PUBLIC` DTD・外部実体・`NDATA`・パラメータ実体（`%`）・`<!NOTATION` 宣言はすべて `XmlErrorKind::ExternalEntityProhibited` で拒否し、内部一般実体のみを循環参照検出（`CyclicEntity`）と `XmlQuota` の上限監視（`max_entity_expansions`・`max_characters_from_entities`・`max_entity_depth`）付きで展開します。
> * **2 層無損失往復アーキテクチャ：** 第 1 層（`XmlReader` / `XmlWriter` / `XmlConvert` および標準の `XDocument` ツリー操作）による高速な解析・生成・変換に加え、第 2 層（`XDocument::parse_lossless` / `load_bytes_lossless` / `load_file_lossless` / `to_lossless_bytes` 等）ではコメント・空白・インデント・改行コード・属性順・引用符・XML 宣言・BOM 等の書式装飾を保持したまま、1 バイト一致の無損失往復と部分編集を行えます。
> * **日本語文字コード自動判別：** `xml` Feature が `encoding` Feature を自動有効化するため、BOM および先頭 XML 宣言の `encoding` 属性から `UTF-8`（BOM 有無）・`UTF-16LE` / `UTF-16BE`（BOM 有無）・`Shift_JIS`（CP932 / Windows-31J）・`EUC-JP`・`ISO-2022-JP`・`ISO-8859-1`・`US-ASCII` を自動判別して UTF-8 へデコードできます。書き出し時は指定エンコーディングに応じて XML 宣言の `encoding` 属性も自動整合します。UTF-32 BOM は `UnsupportedEncoding`（`BomPolicy::Reject` 時は `UnexpectedBom`）で安全に拒否されます。
> * **Panic-Free・非再帰・例外廃止：** すべての失敗可能操作は `XmlResult<T>`（`Result<T, XmlError>`）を返し、例外スローやパニックを行いません。`XmlReader` の要素ネスト管理や `XDocument` の深さ制限はヒープ管理と `XmlQuota` によりスタック安全性を確保します。

## 収録型・機能一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [XmlReader](./XmlReader.md) | `dotrs::System::Xml::XmlReader` | `System.Xml.XmlReader` | `xml` | 非再帰・前方専用の Pull 型 XML ストリーミングリーダー（BOM・文字コード自動判別、XXE 遮断、クォータ監視対応） |
| [XmlWriter](./XmlWriter.md) | `dotrs::System::Xml::XmlWriter` | `System.Xml.XmlWriter` | `xml` | 状態検証・整形式検査・自動エスケープ・エンコーディング変換付きのストリーミング XML ライター |
| [XmlConvert](./XmlConvert.md) | `dotrs::System::Xml::XmlConvert` | `System.Xml.XmlConvert` | `xml` | XML Schema（XSD）規約に基づくスカラー型相互変換および XML 名エンコード/デコードユーティリティ |
| [XDocument](./XDocument.md) | `dotrs::System::Xml::XDocument` | `System.Xml.Linq` 相当（単一統合） | `xml` | XML 文書ルート。通常ツリー読込/編集/保存および 1 バイト一致の無損失往復・部分編集を提供 |
| [XElement](./XElement.md) | `dotrs::System::Xml::XElement` | `System.Xml.Linq` 相当（単一統合） | `xml` | XML 要素ノード。子ノード・属性・名前空間解決・テキスト値の参照と変更を提供 |
| [XName](./XName.md) | `dotrs::System::Xml::XName` / `XNamespace` | `System.Xml.Linq` 相当（単一統合） | `xml` | 名前空間 URI とローカル名の組み合わせを表す識別子型、および予約名前空間定数（`XML_NS_URI` / `XMLNS_URI`） |
| [XPath](./XPath.md) | `dotrs::System::Xml::{XPathExpr, XmlNamespaceMap, select_*}` | `System.Xml.XPath` 相当 | `xml` | コンパイル済み XPath サブセット式・名前空間プレフィックスマップ・要素/値選択関数群 |
| [XmlIoAndConvert](./XmlIoAndConvert.md) | `dotrs::System::Xml::{FromXml, ToXml, XmlElementDecoder, read_*, write_*, load_*, save_*}` | 独自拡張（ストリーム/ファイル I/O・直列化） | `xml`（ファイル関数は `fs` 自動有効） | 同期ストリーム・ファイル（原子的保存含む）の通常/無損失入出力と型安全モデル変換トレイト・関数群 |

> [!NOTE]
> **補助型について**
> * エンコーディング指定（`XmlEncoding`）、DoS 防御クォータ（`XmlQuota`）、エラー・結果型（`XmlError` / `XmlErrorKind` / `XmlResult<T>`）、入出力設定（`XmlReaderSettings` / `XmlWriterSettings` / `SaveOptions` / `ConformanceLevel` / `DtdPolicy` / `BomPolicy`）、ノード・属性型（`XmlNodeType` / `XmlSpace` / `XmlAttribute` / `XAttribute` / `XDeclaration` / `XDocumentType` / `XNode`）などの補助型は、各主役ページ内のリンク先（`types/`）に整理されています。
