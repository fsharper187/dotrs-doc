[サンプル集トップ](../../index.md) > [System.Xml](../index.md) > XmlTraits ｜ [仕様リファレンスへ戻る](../../../docs/System.Xml/types/XmlTraits.md)

# XmlTraits コード例

本ページのサンプルはすべて `#![no_std]` + `alloc` 環境・`dotrs` の Cargo Feature `xml` 有効（`default` / `offline` に含まれます）を前提としています。`FromXml`・`ToXml`・`XmlElementDecoder` は `dotrs::prelude` に収録されていないため、`dotrs::System::Xml::*` から明示的にインポートします。

## fromxml_from_xml_element

[仕様を見る](../../../docs/System.Xml/types/XmlTraits.md#fromxml_from_xml_element)

```rust
use alloc::string::String;
use dotrs::System::Xml::{
    FromXml, XDocument, XElement, XmlElementDecoder, XmlResult,
};
use dotrs::System::{TimeSpan, UtcDateTime};

struct ServerConfig {
    name: String,
    port: u16,
    enabled: bool,
    timeout: TimeSpan,
    created: UtcDateTime,
}

impl FromXml for ServerConfig {
    fn from_xml_element(element: &XElement) -> XmlResult<Self> {
        let mut dec = XmlElementDecoder::from_element(element);
        let name = dec.require_attr("name", |s| Ok(String::from(s)))?;
        let port = dec.require_child::<u16>("port")?;
        let enabled = dec.require_child::<bool>("enabled")?;
        let timeout = dec.require_child::<TimeSpan>("timeout")?;
        let created = dec.require_child::<UtcDateTime>("created")?;
        dec.finish_strict()?;
        Ok(Self {
            name,
            port,
            enabled,
            timeout,
            created,
        })
    }
}

fn fromxml_example() -> XmlResult<Option<ServerConfig>> {
    let xml = r#"<server name="main"><port>8443</port><enabled>true</enabled><timeout>PT30S</timeout><created>2026-12-21T00:00:00Z</created></server>"#;
    let doc = XDocument::parse(xml)?;
    match doc.root() {
        Some(root) => Ok(Some(ServerConfig::from_xml_element(root)?)),
        None => Ok(None),
    }
}
```

## toxml_to_xml_element

[仕様を見る](../../../docs/System.Xml/types/XmlTraits.md#toxml_to_xml_element)

```rust
use alloc::collections::BTreeMap;
use alloc::string::String;
use alloc::vec;
use alloc::vec::Vec;
use dotrs::System::Xml::{ToXml, XDocument, XElement, XName, XmlResult};

struct ServiceInfo {
    name: String,
    tags: Vec<String>,
    labels: BTreeMap<String, String>,
}

impl ToXml for ServiceInfo {
    fn to_xml_element(&self, name: XName) -> XElement {
        let mut root = XElement::new(name);
        root.set_attribute_value(XName::local("name"), Some(&self.name));
        // Vec<T> は <item> 要素の列として出力される
        root.add_element(self.tags.to_xml_element(XName::local("tags")));
        // BTreeMap<String, T> はキー昇順の子要素として出力される
        root.add_element(self.labels.to_xml_element(XName::local("labels")));
        root
    }
}

fn toxml_example() -> XmlResult<String> {
    let mut labels = BTreeMap::new();
    labels.insert(String::from("env"), String::from("prod"));
    let info = ServiceInfo {
        name: String::from("api"),
        tags: vec![String::from("http"), String::from("v2")],
        labels,
    };
    let elem = info.to_xml_element(XName::local("service"));
    XDocument::with_root(elem).to_xml_string()
}
```

## xmlelementdecoder_from_element

[仕様を見る](../../../docs/System.Xml/types/XmlTraits.md#xmlelementdecoder_from_element)

```rust
use dotrs::System::Xml::{XDocument, XmlElementDecoder, XmlResult};

fn decoder_from_element_example() -> XmlResult<Option<u16>> {
    let doc = XDocument::parse("<server><port>8080</port></server>")?;
    let Some(root) = doc.root() else {
        return Ok(None);
    };
    // 初期パスは "/server"
    let mut dec = XmlElementDecoder::from_element(root);
    let port = dec.require_child::<u16>("port")?;
    dec.finish_strict()?;
    Ok(Some(port))
}
```

## xmlelementdecoder_with_path

[仕様を見る](../../../docs/System.Xml/types/XmlTraits.md#xmlelementdecoder_with_path)

```rust
use dotrs::System::Xml::{XDocument, XmlElementDecoder, XmlErrorKind, XmlResult};

fn decoder_with_path_example() -> XmlResult<bool> {
    let doc = XDocument::parse("<node><port>invalid</port></node>")?;
    let Some(root) = doc.root() else {
        return Ok(false);
    };
    let mut dec = XmlElementDecoder::with_path(root, "/cluster/primary/");
    let rejected = dec
        .require_child::<u16>("port")
        .is_err_and(|e| e.kind() == XmlErrorKind::InvalidValue && e.path() == Some("/cluster/primary/port"));
    Ok(rejected)
}
```

## xmlelementdecoder_require_child

[仕様を見る](../../../docs/System.Xml/types/XmlTraits.md#xmlelementdecoder_require_child)

```rust
use dotrs::System::Xml::{XDocument, XmlElementDecoder, XmlErrorKind, XmlResult};

fn decoder_require_child_example() -> XmlResult<bool> {
    let doc = XDocument::parse("<server><enabled>true</enabled></server>")?;
    let Some(root) = doc.root() else {
        return Ok(false);
    };
    let mut dec = XmlElementDecoder::from_element(root);
    let missing = dec
        .require_child::<u16>("port")
        .is_err_and(|e| e.kind() == XmlErrorKind::PathNotFound && e.path() == Some("/server/port"));
    Ok(missing)
}
```

## xmlelementdecoder_optional_child

[仕様を見る](../../../docs/System.Xml/types/XmlTraits.md#xmlelementdecoder_optional_child)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XDocument, XmlElementDecoder, XmlResult};

fn decoder_optional_child_example() -> XmlResult<(Option<String>, Option<u32>)> {
    let doc = XDocument::parse("<server><note>maintenance</note></server>")?;
    let Some(root) = doc.root() else {
        return Ok((None, None));
    };
    let mut dec = XmlElementDecoder::from_element(root);
    let note = dec.optional_child::<String>("note")?;
    let retries = dec.optional_child::<u32>("retries")?;
    dec.finish_strict()?;
    Ok((note, retries))
}
```

## xmlelementdecoder_children_named

[仕様を見る](../../../docs/System.Xml/types/XmlTraits.md#xmlelementdecoder_children_named)

```rust
use alloc::vec::Vec;
use dotrs::System::Xml::{XDocument, XmlElementDecoder, XmlErrorKind, XmlResult};

fn decoder_children_named_example() -> XmlResult<(Vec<u16>, bool)> {
    let doc_ok = XDocument::parse("<ports><port>80</port><port>443</port></ports>")?;
    let ports = match doc_ok.root() {
        Some(root) => {
            let mut dec = XmlElementDecoder::from_element(root);
            let list = dec.children_named::<u16>("port")?;
            dec.finish_strict()?;
            list
        }
        None => Vec::new(),
    };

    let doc_bad = XDocument::parse("<ports><port>80</port><port>99999</port></ports>")?;
    let bad_path = match doc_bad.root() {
        Some(root) => {
            let mut dec = XmlElementDecoder::from_element(root);
            dec.children_named::<u16>("port")
                .is_err_and(|e| e.kind() == XmlErrorKind::ValueOutOfRange && e.path() == Some("/ports/port[2]"))
        }
        None => false,
    };
    Ok((ports, bad_path))
}
```

## xmlelementdecoder_require_attr

[仕様を見る](../../../docs/System.Xml/types/XmlTraits.md#xmlelementdecoder_require_attr)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XDocument, XmlConvert, XmlElementDecoder, XmlErrorKind, XmlResult};

fn decoder_require_attr_example() -> XmlResult<(String, i32, bool)> {
    let doc = XDocument::parse(r#"<server name="main" workers="4"/>"#)?;
    let Some(root) = doc.root() else {
        return Ok((String::new(), 0, false));
    };
    let mut dec = XmlElementDecoder::from_element(root);
    let name = dec.require_attr("name", |s| Ok(String::from(s)))?;
    let workers = dec.require_attr("workers", XmlConvert::to_i32)?;
    let missing = dec
        .require_attr("zone", |s| Ok(String::from(s)))
        .is_err_and(|e| e.kind() == XmlErrorKind::PathNotFound && e.path() == Some("/server/@zone"));
    Ok((name, workers, missing))
}
```

## xmlelementdecoder_optional_attr

[仕様を見る](../../../docs/System.Xml/types/XmlTraits.md#xmlelementdecoder_optional_attr)

```rust
use dotrs::System::Xml::{XDocument, XmlConvert, XmlElementDecoder, XmlResult};

fn decoder_optional_attr_example() -> XmlResult<(Option<bool>, Option<i32>)> {
    let doc = XDocument::parse(r#"<server tls="true"/>"#)?;
    let Some(root) = doc.root() else {
        return Ok((None, None));
    };
    let mut dec = XmlElementDecoder::from_element(root);
    let tls = dec.optional_attr("tls", XmlConvert::to_boolean)?;
    let max_conn = dec.optional_attr("max_conn", XmlConvert::to_i32)?;
    Ok((tls, max_conn))
}
```

## xmlelementdecoder_subelement

[仕様を見る](../../../docs/System.Xml/types/XmlTraits.md#xmlelementdecoder_subelement)

```rust
use dotrs::System::Xml::{XDocument, XmlElementDecoder, XmlErrorKind, XmlResult};

fn decoder_subelement_example() -> XmlResult<bool> {
    let doc = XDocument::parse("<config><database><port>70000</port></database></config>")?;
    let Some(root) = doc.root() else {
        return Ok(false);
    };
    let mut dec = XmlElementDecoder::from_element(root);
    let mut db = dec.subelement("database")?;
    // パス継承により "/config/database/port" がエラーに付与される
    let deep_path = db
        .require_child::<u16>("port")
        .is_err_and(|e| e.kind() == XmlErrorKind::ValueOutOfRange && e.path() == Some("/config/database/port"));
    Ok(deep_path)
}
```

## xmlelementdecoder_finish_strict

[仕様を見る](../../../docs/System.Xml/types/XmlTraits.md#xmlelementdecoder_finish_strict)

```rust
use dotrs::System::Xml::{XDocument, XmlElementDecoder, XmlErrorKind, XmlResult};

fn decoder_finish_strict_example() -> XmlResult<bool> {
    let doc = XDocument::parse("<server extra=\"ignored\"><port>8080</port><unknown>1</unknown></server>")?;
    let Some(root) = doc.root() else {
        return Ok(false);
    };
    let mut dec = XmlElementDecoder::from_element(root);
    let _port = dec.require_child::<u16>("port")?;
    // 未知の子要素 <unknown> は InvalidValue で拒否される（未知属性 extra は検査対象外）
    let rejected = dec
        .finish_strict()
        .is_err_and(|e| e.kind() == XmlErrorKind::InvalidValue && e.path() == Some("/server/unknown"));
    Ok(rejected)
}
```
