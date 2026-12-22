[サンプル集トップ](../index.md) > System.Xml ｜ [仕様リファレンスへ戻る](../../docs/System.Xml/index.md)

# System.Xml コード例一覧

`dotrs::System::Xml` 名前空間（`feature = "xml"`、`dotrs::prelude` 非収録）の主役 8 ページおよび主要補助型に対応する、Panic-Free なコンパイル可能コード例一覧です。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `XmlReader` | [XmlReader](./XmlReader.md) | [仕様](../../docs/System.Xml/XmlReader.md) | 文字列・バイト列・ストリーム読込、文字コード自動判別、属性・名前空間参照、要素スキップ |
| `XmlWriter` | [XmlWriter](./XmlWriter.md) | [仕様](../../docs/System.Xml/XmlWriter.md) | XML 宣言・要素・属性・CDATA・コメント・処理命令の整形式出力、エンコーディング指定書き出し |
| `XmlConvert` | [XmlConvert](./XmlConvert.md) | [仕様](../../docs/System.Xml/XmlConvert.md) | 整数・浮動小数・真偽値・日時・`TimeSpan`・`Guid` の XSD 変換、XML 名エンコード/デコード |
| `XDocument` | [XDocument](./XDocument.md) | [仕様](../../docs/System.Xml/XDocument.md) | 文書解析・構築・バイト/文字列書き出し、2 層無損失往復・部分編集 |
| `XElement` | [XElement](./XElement.md) | [仕様](../../docs/System.Xml/XElement.md) | 要素・属性・子ノードの探索・追加・置換・削除、名前空間解決 |
| `XName` | [XName](./XName.md) | [仕様](../../docs/System.Xml/XName.md) | `XName`・`XNamespace` の生成、ローカル名・URI 比較、`XML_NS_URI` / `XMLNS_URI` |
| `XPath` | [XPath](./XPath.md) | [仕様](../../docs/System.Xml/XPath.md) | `XPathExpr` コンパイル、`XmlNamespaceMap` による接頭辞解決、要素・テキスト値抽出 |
| `XmlIoAndConvert` | [XmlIoAndConvert](./XmlIoAndConvert.md) | [仕様](../../docs/System.Xml/XmlIoAndConvert.md) | ストリーム/ファイル通常・無損失入出力、原子的保存、`FromXml` / `ToXml` 変換 |

## 補助型のコード例

* [`XmlEncoding`](./types/XmlEncoding.md) — 全 11 種エンコーディング、`header_name` / `from_label`、日本語文字コード往復
* [`XmlQuota`](./types/XmlQuota.md) — 全 8 種の DoS 防御クォータ既定値・カスタマイズ・Billion Laughs 遮断
* [`XmlError` / `XmlErrorKind` / `XmlResult`](./types/XmlError.md) — 全 32 種エラー分類、`as_jp`、位置・パス付与、`IoError` 双方向変換
* [`XmlReaderSettings` / `ConformanceLevel` / `DtdPolicy` / `BomPolicy`](./types/XmlReaderSettings.md) — DTD 方針・BOM 方針・フィルタ・名前空間処理設定
* [`XmlNodeType` / `XmlSpace`](./types/XmlNodeTypes.md) — ノード種別（全 12 種）および `xml:space` 継承状態（全 3 種）
* [`XmlAttribute`](./types/XmlAttribute.md) — リーダーが公開する属性・擬似属性情報の参照
