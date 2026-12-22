[サンプル集トップ](../../index.md) > [System.Xml](../index.md) > XmlNodeTypes ｜ [仕様リファレンスへ戻る](../../../docs/System.Xml/types/XmlNodeTypes.md)

# XmlNodeType / XmlSpace コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["xml"]`）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。

## xmlnodetype_usage

[仕様を見る](../../../docs/System.Xml/types/XmlNodeTypes.md#xmlnodetype全-12-件)

全 12 バリアントの網羅的パターンマッチと、ストリーミング走査でのノード種別判定の例です。

```rust
use alloc::vec::Vec;
use dotrs::System::Xml::{DtdPolicy, XmlNodeType, XmlReader, XmlReaderSettings, XmlResult};

fn classify_node(nt: XmlNodeType) -> &'static str {
    match nt {
        XmlNodeType::None => "なし",
        XmlNodeType::Element => "要素開始",
        XmlNodeType::Attribute => "属性",
        XmlNodeType::Text => "テキスト",
        XmlNodeType::CDATA => "CDATA",
        XmlNodeType::ProcessingInstruction => "処理命令",
        XmlNodeType::Comment => "コメント",
        XmlNodeType::DocumentType => "DOCTYPE",
        XmlNodeType::Whitespace => "空白",
        XmlNodeType::SignificantWhitespace => "有意空白",
        XmlNodeType::EndElement => "要素終了",
        XmlNodeType::XmlDeclaration => "XML宣言",
    }
}

fn collect_labels() -> XmlResult<Vec<&'static str>> {
    let xml = "<?xml version=\"1.0\"?><!DOCTYPE root [<!ENTITY g \"ok\">]><!-- c --><?pi d?><root>&g;<![CDATA[raw]]></root>";
    let settings = XmlReaderSettings::new().with_dtd_policy(DtdPolicy::AllowInternalEntities);
    let mut reader = XmlReader::create_from_str_with_settings(xml, settings)?;
    let mut labels = Vec::new();
    while reader.read()? {
        labels.push(classify_node(reader.node_type()));
    }
    let _default_kind = XmlNodeType::default(); // XmlNodeType::None
    Ok(labels)
}
```

## xmlspace_usage

[仕様を見る](../../../docs/System.Xml/types/XmlNodeTypes.md#xmlspace全-3-件)

`xml:space="preserve"` / `"default"` の継承と、`ignore_whitespace = true` 下での `SignificantWhitespace` 保持の例です。

```rust
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlReaderSettings, XmlResult, XmlSpace};

fn count_preserved_whitespace() -> XmlResult<(usize, usize, XmlSpace)> {
    let xml = "<r><p xml:space=\"preserve\">   <d xml:space=\"default\">   </d>  </p>   </r>";
    let settings = XmlReaderSettings::new().with_ignore_whitespace(true);
    let mut reader = XmlReader::create_from_str_with_settings(xml, settings)?;
    let mut sig_ws = 0usize;
    let mut ws = 0usize;
    let initial = reader.xml_space(); // XmlSpace::None

    while reader.read()? {
        match reader.node_type() {
            XmlNodeType::SignificantWhitespace => {
                if reader.xml_space() == XmlSpace::Preserve {
                    sig_ws = sig_ws.saturating_add(1);
                }
            }
            XmlNodeType::Whitespace => {
                ws = ws.saturating_add(1);
            }
            _ => {}
        }
    }
    let _default_space = XmlSpace::default(); // XmlSpace::None
    Ok((sig_ws, ws, initial)) // (2, 0, XmlSpace::None)
}
```
