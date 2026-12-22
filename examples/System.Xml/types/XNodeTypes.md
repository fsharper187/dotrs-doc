[サンプル集トップ](../../index.md) > [System.Xml](../index.md) > XNodeTypes ｜ [仕様リファレンスへ戻る](../../../docs/System.Xml/types/XNodeTypes.md)

# XNode / XAttribute / XDeclaration / XDocumentType コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["xml"]`）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。

## xnode_usage

[仕様を見る](../../../docs/System.Xml/types/XNodeTypes.md#xnode_usage)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocumentType, XElement, XName, XNode};

fn build_and_classify_nodes() -> Vec<&'static str> {
    let nodes = vec![
        XNode::DocumentType(XDocumentType {
            name: String::from("doc"),
            public_id: None,
            system_id: None,
            internal_subset: None,
        }),
        XNode::ProcessingInstruction {
            target: String::from("xml-stylesheet"),
            data: String::from("type=\"text/xsl\" href=\"s.xsl\""),
        },
        XNode::Comment(String::from(" note ")),
        XNode::Element(XElement::new(XName::local("doc"))),
        XNode::Text(String::from("hello")),
        XNode::CData(String::from("a < b")),
    ];

    nodes
        .iter()
        .map(|node| match node {
            XNode::Element(_) => "element",
            XNode::Text(_) => "text",
            XNode::CData(_) => "cdata",
            XNode::Comment(_) => "comment",
            XNode::ProcessingInstruction { .. } => "pi",
            XNode::DocumentType(_) => "doctype",
        })
        .collect()
}
```

## xattribute_new

[仕様を見る](../../../docs/System.Xml/types/XNodeTypes.md#xattribute_new)

```rust
use dotrs::System::Xml::{XAttribute, XName};

fn create_plain_attribute() -> XAttribute {
    XAttribute::new(XName::local("mode"), "fast")
}
```

## xattribute_with_prefix

[仕様を見る](../../../docs/System.Xml/types/XNodeTypes.md#xattribute_with_prefix)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XAttribute, XName, XNamespace};

fn create_prefixed_and_empty_prefix() -> (XAttribute, Option<String>) {
    let prefixed = XAttribute::with_prefix(
        XName::new(XNamespace::new("urn:meta"), "lang"),
        Some(String::from("m")),
        "ja",
    );
    // 空文字列の接頭辞は内部で None へ正規化される
    let normalized = XAttribute::with_prefix(XName::local("id"), Some(String::new()), "1");
    (prefixed, normalized.prefix().map(String::from))
}
```

## xattribute_name

[仕様を見る](../../../docs/System.Xml/types/XNodeTypes.md#xattribute_name)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XAttribute, XName, XNamespace};

fn read_attribute_name() -> String {
    let attr = XAttribute::new(XName::new(XNamespace::new("urn:k"), "tag"), "v");
    format!("{}", attr.name()) // "{urn:k}tag"
}
```

## xattribute_prefix

[仕様を見る](../../../docs/System.Xml/types/XNodeTypes.md#xattribute_prefix)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XAttribute, XName, XNamespace};

fn inspect_prefix() -> (Option<String>, Option<String>) {
    let a = XAttribute::with_prefix(
        XName::new(XNamespace::new("urn:k"), "tag"),
        Some(String::from("k")),
        "v",
    );
    let b = XAttribute::new(XName::local("plain"), "1");
    (a.prefix().map(String::from), b.prefix().map(String::from))
}
```

## xattribute_value

[仕様を見る](../../../docs/System.Xml/types/XNodeTypes.md#xattribute_value)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XAttribute, XName};

fn read_value() -> String {
    let attr = XAttribute::new(XName::local("host"), "127.0.0.1");
    String::from(attr.value())
}
```

## xattribute_set_value

[仕様を見る](../../../docs/System.Xml/types/XNodeTypes.md#xattribute_set_value)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XAttribute, XName};

fn update_value() -> String {
    let mut attr = XAttribute::new(XName::local("port"), "8080");
    attr.set_value("9090");
    String::from(attr.value())
}
```

## xattribute_is_namespace_declaration

[仕様を見る](../../../docs/System.Xml/types/XNodeTypes.md#xattribute_is_namespace_declaration)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XAttribute, XName, XNamespace};

fn check_xmlns_declarations() -> (bool, bool, bool) {
    let default_ns = XAttribute::with_prefix(
        XName::new(XNamespace::xmlns(), "xmlns"),
        None,
        "urn:app",
    );
    let prefixed_ns = XAttribute::with_prefix(
        XName::new(XNamespace::xmlns(), "p"),
        Some(String::from("xmlns")),
        "urn:p",
    );
    let normal = XAttribute::new(XName::local("id"), "1");
    (
        default_ns.is_namespace_declaration(),
        prefixed_ns.is_namespace_declaration(),
        normal.is_namespace_declaration(),
    ) // (true, true, false)
}
```

## xdeclaration_new

[仕様を見る](../../../docs/System.Xml/types/XNodeTypes.md#xdeclaration_new)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDeclaration, XDocument, XElement, XName, XmlResult};

fn attach_declaration() -> XmlResult<(String, Option<String>, Option<String>, String)> {
    let decl = XDeclaration::new(
        "1.0",
        Some(String::from("UTF-8")),
        Some(String::from("yes")),
    );
    let version = decl.version.clone();
    let encoding = decl.encoding.clone();
    let standalone = decl.standalone.clone();

    let mut doc = XDocument::with_root(XElement::new(XName::local("root")));
    doc.set_declaration(Some(decl));
    Ok((version, encoding, standalone, doc.to_xml_string()?))
}
```

## xdocumenttype_usage

[仕様を見る](../../../docs/System.Xml/types/XNodeTypes.md#xdocumenttype_usage)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XDocumentType, XElement, XName, XNode, XmlResult};

fn build_with_doctype() -> XmlResult<(Option<String>, String)> {
    let dt = XDocumentType {
        name: String::from("cfg"),
        public_id: None,
        system_id: Some(String::from("cfg.dtd")),
        internal_subset: Some(String::from("<!ENTITY env \"prod\">")),
    };
    let mut doc = XDocument::new();
    doc.add_node(XNode::DocumentType(dt));
    doc.add_node(XNode::Element(XElement::new(XName::local("cfg"))));
    let name = doc.document_type().map(|d| d.name.clone());
    let xml = doc.to_xml_string()?;
    Ok((name, xml))
}
```
