[サンプル集トップ](../index.md) > [System.Xml](./index.md) > XElement ｜ [仕様リファレンスへ戻る](../../docs/System.Xml/XElement.md)

# XElement コード例

`XElement` の全 36 公開メソッドおよび実装トレイト（`Clone`, `Debug`, `PartialEq`, `Eq`, `FromXml`, `ToXml`）のサンプル集です。すべての例は `#![no_std]` + `alloc`（`dotrs` の `features = ["xml"]`）前提で、パニック誘発や直接添字・範囲スライスを使用しません。

## new
[仕様を見る](../../docs/System.Xml/XElement.md#new)

```rust
use dotrs::System::Xml::{XElement, XName, XNamespace};

fn new_example() -> (XElement, XElement) {
    let plain = XElement::new(XName::local("item"));
    let ns_elem = XElement::new(XName::new(XNamespace::new("urn:example:app"), "entry"));
    (plain, ns_elem)
}
```

## with_value
[仕様を見る](../../docs/System.Xml/XElement.md#with_value)

```rust
use dotrs::System::Xml::{XElement, XName};

fn with_value_example() -> (bool, bool) {
    let title = XElement::with_value(XName::local("title"), "dotrs XML");
    let empty = XElement::with_value(XName::local("note"), "");
    (title.value() == "dotrs XML", empty.nodes().is_empty())
}
```

## from_parts
[仕様を見る](../../docs/System.Xml/XElement.md#from_parts)

```rust
use alloc::string::String;
use alloc::vec;
use dotrs::System::Xml::{XAttribute, XElement, XName, XNamespace, XNode};

fn from_parts_example() -> XElement {
    let ns = XNamespace::new("urn:book");
    let attrs = vec![XAttribute::new(XName::local("id"), "b-1")];
    let nodes = vec![
        XNode::Text(String::from("Hello")),
        XNode::Comment(String::from(" note ")),
    ];
    XElement::from_parts(
        ns.get_name("book"),
        Some(String::from("bk")),
        attrs,
        nodes,
    )
}
```

## name
[仕様を見る](../../docs/System.Xml/XElement.md#name)

```rust
use dotrs::System::Xml::{XElement, XName, XNamespace};

fn name_example() -> bool {
    let ns = XNamespace::new("urn:demo");
    let elem = XElement::new(ns.get_name("record"));
    elem.name().local_name() == "record" && elem.name().namespace_name() == "urn:demo"
}
```

## set_name
[仕様を見る](../../docs/System.Xml/XElement.md#set_name)

```rust
use dotrs::System::Xml::{XElement, XName, XNamespace};

fn set_name_example() -> bool {
    let mut elem = XElement::new(XName::local("old"));
    let ns = XNamespace::new("urn:v2");
    elem.set_name(ns.get_name("new"));
    elem.name().local_name() == "new" && elem.name().namespace_name() == "urn:v2"
}
```

## prefix
[仕様を見る](../../docs/System.Xml/XElement.md#prefix)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::Xml::{XElement, XName, XNamespace};

fn prefix_example() -> (Option<&'static str>, bool) {
    let elem = XElement::from_parts(
        XName::new(XNamespace::new("urn:p"), "node"),
        Some(String::from("p")),
        Vec::new(),
        Vec::new(),
    );
    let empty_prefix = XElement::from_parts(
        XName::local("plain"),
        Some(String::new()),
        Vec::new(),
        Vec::new(),
    );
    let has_p = elem.prefix() == Some("p");
    let normalized = empty_prefix.prefix().is_none();
    (if has_p { Some("p") } else { None }, normalized)
}
```

## set_prefix
[仕様を見る](../../docs/System.Xml/XElement.md#set_prefix)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XElement, XName, XNamespace};

fn set_prefix_example() -> (bool, bool) {
    let mut elem = XElement::new(XName::new(XNamespace::new("urn:p"), "item"));
    elem.set_prefix(Some(String::from("p")));
    let set_ok = elem.prefix() == Some("p");
    elem.set_prefix(Some(String::new()));
    let cleared_ok = elem.prefix().is_none();
    (set_ok, cleared_ok)
}
```

## value
[仕様を見る](../../docs/System.Xml/XElement.md#value)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XDocument, XElement, XmlResult};

fn value_example() -> XmlResult<Option<String>> {
    let xml = "<root>Hello<!-- ignored --><?pi skipped?><sub/> <![CDATA[World]]><inner>!</inner></root>";
    let doc = XDocument::parse(xml)?;
    Ok(doc.root().map(XElement::value))
}
```

## set_value
[仕様を見る](../../docs/System.Xml/XElement.md#set_value)

```rust
use dotrs::System::Xml::{XElement, XName};

fn set_value_example() -> (bool, bool) {
    let mut elem = XElement::new(XName::local("box"));
    elem.add_element(XElement::with_value(XName::local("child"), "old"));
    elem.set_value("replaced");
    let replaced_ok = elem.value() == "replaced" && elem.elements().count() == 0;
    elem.set_value("");
    let emptied_ok = elem.nodes().is_empty() && elem.value().is_empty();
    (replaced_ok, emptied_ok)
}
```

## attributes
[仕様を見る](../../docs/System.Xml/XElement.md#attributes)

```rust
use dotrs::System::Xml::{XElement, XName};

fn attributes_example() -> usize {
    let mut elem = XElement::new(XName::local("item"));
    elem.set_attribute_value(XName::local("id"), Some("10"));
    elem.set_attribute_value(XName::local("lang"), Some("ja"));
    elem.attributes().len()
}
```

## attributes_mut
[仕様を見る](../../docs/System.Xml/XElement.md#attributes_mut)

```rust
use dotrs::System::Xml::{XAttribute, XElement, XName};

fn attributes_mut_example() -> usize {
    let mut elem = XElement::new(XName::local("item"));
    elem.attributes_mut()
        .push(XAttribute::new(XName::local("role"), "primary"));
    elem.attributes_mut()
        .retain(|a| a.name().local_name() == "role");
    elem.attributes().len()
}
```

## attribute
[仕様を見る](../../docs/System.Xml/XElement.md#attribute)

```rust
use dotrs::System::Xml::{XElement, XName, XNamespace};

fn attribute_example() -> (bool, bool) {
    let mut elem = XElement::new(XName::local("item"));
    let ns = XNamespace::new("urn:k");
    let key = ns.get_name("tag");
    elem.set_attribute_value(key.clone(), Some("v"));
    let found = elem.attribute(&key).is_some_and(|a| a.value() == "v");
    let local_only = elem.attribute(&XName::local("tag")).is_none();
    (found, local_only)
}
```

## attribute_value
[仕様を見る](../../docs/System.Xml/XElement.md#attribute_value)

```rust
use dotrs::System::Xml::{XElement, XName};

fn attribute_value_example() -> bool {
    let mut elem = XElement::new(XName::local("cfg"));
    let mode = XName::local("mode");
    elem.set_attribute_value(mode.clone(), Some("fast"));
    elem.attribute_value(&mode) == Some("fast")
}
```

## attribute_by_local
[仕様を見る](../../docs/System.Xml/XElement.md#attribute_by_local)

```rust
use dotrs::System::Xml::{XAttribute, XElement, XName, XNamespace};

fn attribute_by_local_example() -> bool {
    let mut elem = XElement::new(XName::local("item"));
    elem.add_attribute(XAttribute::with_prefix(
        XName::new(XNamespace::xmlns(), "xmlns"),
        None,
        "urn:default",
    ));
    elem.add_attribute(XAttribute::new(
        XName::new(XNamespace::new("urn:meta"), "id"),
        "42",
    ));
    let skips_xmlns = elem.attribute_by_local("xmlns").is_none();
    let finds_id = elem
        .attribute_by_local("id")
        .is_some_and(|a| a.value() == "42");
    skips_xmlns && finds_id
}
```

## set_attribute_value
[仕様を見る](../../docs/System.Xml/XElement.md#set_attribute_value)

```rust
use dotrs::System::Xml::{XElement, XName};

fn set_attribute_value_example() -> (bool, bool, bool) {
    let mut elem = XElement::new(XName::local("node"));
    let name = XName::local("mode");

    elem.set_attribute_value(name.clone(), Some("fast"));
    let added = elem.attribute_value(&name) == Some("fast");

    elem.set_attribute_value(name.clone(), Some("safe"));
    let updated = elem.attribute_value(&name) == Some("safe") && elem.attributes().len() == 1;

    elem.set_attribute_value(name.clone(), None);
    let removed = elem.attribute(&name).is_none() && elem.attributes().is_empty();

    (added, updated, removed)
}
```

## add_attribute
[仕様を見る](../../docs/System.Xml/XElement.md#add_attribute)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XAttribute, XElement, XName, XNamespace};

fn add_attribute_example() -> bool {
    let mut elem = XElement::new(XName::local("entry"));
    let ns = XNamespace::new("urn:meta");
    let attr_name = ns.get_name("code");

    elem.add_attribute(XAttribute::new(attr_name.clone(), "A1"));
    elem.add_attribute(XAttribute::with_prefix(
        attr_name.clone(),
        Some(String::from("m")),
        "B2",
    ));

    elem.attributes().len() == 1
        && elem
            .attribute(&attr_name)
            .is_some_and(|a| a.prefix() == Some("m") && a.value() == "B2")
}
```

## nodes
[仕様を見る](../../docs/System.Xml/XElement.md#nodes)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XElement, XName, XNode};

fn nodes_example() -> usize {
    let mut elem = XElement::new(XName::local("doc"));
    elem.add_node(XNode::Comment(String::from(" header ")));
    elem.add_text("body");
    elem.nodes().len()
}
```

## nodes_mut
[仕様を見る](../../docs/System.Xml/XElement.md#nodes_mut)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XElement, XName, XNode};

fn nodes_mut_example() -> usize {
    let mut elem = XElement::new(XName::local("doc"));
    elem.nodes_mut().push(XNode::Text(String::from("a")));
    elem.nodes_mut().push(XNode::Comment(String::from(" drop ")));
    elem.nodes_mut()
        .retain(|n| !matches!(n, XNode::Comment(_)));
    elem.nodes().len()
}
```

## add_node
[仕様を見る](../../docs/System.Xml/XElement.md#add_node)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XElement, XName, XNode};

fn add_node_example() -> usize {
    let mut elem = XElement::new(XName::local("root"));
    elem.add_node(XNode::ProcessingInstruction {
        target: String::from("app"),
        data: String::from("run"),
    });
    elem.add_node(XNode::CData(String::from("<raw>&data;</raw>")));
    elem.nodes().len()
}
```

## add_element
[仕様を見る](../../docs/System.Xml/XElement.md#add_element)

```rust
use dotrs::System::Xml::{XElement, XName};

fn add_element_example() -> usize {
    let mut root = XElement::new(XName::local("items"));
    root.add_element(XElement::with_value(XName::local("item"), "one"));
    root.add_element(XElement::with_value(XName::local("item"), "two"));
    root.elements().count()
}
```

## add_text
[仕様を見る](../../docs/System.Xml/XElement.md#add_text)

```rust
use dotrs::System::Xml::{XElement, XName};

fn add_text_example() -> (bool, usize) {
    let mut elem = XElement::new(XName::local("msg"));
    elem.add_text("Hello, ");
    elem.add_text("");
    elem.add_text("dotrs!");
    (elem.value() == "Hello, dotrs!", elem.nodes().len())
}
```

## remove_nodes
[仕様を見る](../../docs/System.Xml/XElement.md#remove_nodes)

```rust
use dotrs::System::Xml::{XElement, XName};

fn remove_nodes_example() -> bool {
    let mut elem = XElement::with_value(XName::local("box"), "content");
    elem.set_attribute_value(XName::local("keep"), Some("yes"));
    elem.remove_nodes();
    elem.nodes().is_empty() && elem.attribute_value(&XName::local("keep")) == Some("yes")
}
```

## element
[仕様を見る](../../docs/System.Xml/XElement.md#element)

```rust
use dotrs::System::Xml::{XDocument, XElement, XName, XNamespace, XmlResult};

fn element_example() -> XmlResult<(bool, bool)> {
    let xml = "<r><a xmlns=\"urn:1\">one</a><a xmlns=\"urn:2\">two</a></r>";
    let doc = XDocument::parse(xml)?;
    let Some(root) = doc.root() else {
        return Ok((false, false));
    };
    let a1 = root
        .element(&XName::new(XNamespace::new("urn:1"), "a"))
        .map(XElement::value);
    let a2 = root
        .element(&XName::new(XNamespace::new("urn:2"), "a"))
        .map(XElement::value);
    Ok((a1.as_deref() == Some("one"), a2.as_deref() == Some("two")))
}
```

## element_mut
[仕様を見る](../../docs/System.Xml/XElement.md#element_mut)

```rust
use dotrs::System::Xml::{XElement, XName};

fn element_mut_example() -> bool {
    let mut root = XElement::new(XName::local("config"));
    let port_name = XName::local("port");
    root.add_element(XElement::with_value(port_name.clone(), "8080"));
    if let Some(port) = root.element_mut(&port_name) {
        port.set_value("9090");
    }
    root.element(&port_name).map(XElement::value).as_deref() == Some("9090")
}
```

## element_by_local
[仕様を見る](../../docs/System.Xml/XElement.md#element_by_local)

```rust
use dotrs::System::Xml::{XDocument, XElement, XmlResult};

fn element_by_local_example() -> XmlResult<bool> {
    let xml = "<root xmlns=\"urn:app\"><name>dotrs</name></root>";
    let doc = XDocument::parse(xml)?;
    let found = doc
        .root()
        .and_then(|r| r.element_by_local("name"))
        .map(XElement::value);
    Ok(found.as_deref() == Some("dotrs"))
}
```

## elements
[仕様を見る](../../docs/System.Xml/XElement.md#elements)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::Xml::{XElement, XName, XNode};

fn elements_example() -> Vec<String> {
    let mut root = XElement::new(XName::local("r"));
    root.add_node(XNode::Comment(String::from(" skip ")));
    root.add_element(XElement::with_value(XName::local("a"), "1"));
    root.add_text(" ");
    root.add_element(XElement::with_value(XName::local("b"), "2"));
    root.elements()
        .map(|e| String::from(e.name().local_name()))
        .collect()
}
```

## elements_named
[仕様を見る](../../docs/System.Xml/XElement.md#elements_named)

```rust
use dotrs::System::Xml::{XDocument, XName, XmlResult};

fn elements_named_example() -> XmlResult<usize> {
    let xml = "<r><a id=\"1\"><a id=\"nested\"/></a><b/><a id=\"2\"/></r>";
    let doc = XDocument::parse(xml)?;
    let target = XName::local("a");
    let count = doc
        .root()
        .map(|r| r.elements_named(&target).count())
        .unwrap_or(0);
    Ok(count)
}
```

## descendants
[仕様を見る](../../docs/System.Xml/XElement.md#descendants)

```rust
use dotrs::System::Xml::{XDocument, XmlResult};

fn descendants_example() -> XmlResult<usize> {
    let xml = "<r><a id=\"1\"><b/><a id=\"2\"><c/></a></a><b/><a id=\"3\"/></r>";
    let doc = XDocument::parse(xml)?;
    let count = doc.root().map(|r| r.descendants().len()).unwrap_or(0);
    Ok(count)
}
```

## descendants_named
[仕様を見る](../../docs/System.Xml/XElement.md#descendants_named)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::Xml::{XDocument, XName, XmlResult};

fn descendants_named_example() -> XmlResult<Vec<String>> {
    let xml = "<r><a id=\"1\"><b/><a id=\"2\"><c/></a></a><b/><a id=\"3\"/></r>";
    let doc = XDocument::parse(xml)?;
    let target = XName::local("a");
    let id_name = XName::local("id");
    let ids = match doc.root() {
        Some(root) => root
            .descendants_named(&target)
            .into_iter()
            .filter_map(|e| e.attribute_value(&id_name).map(String::from))
            .collect(),
        None => Vec::new(),
    };
    Ok(ids)
}
```

## get_default_namespace
[仕様を見る](../../docs/System.Xml/XElement.md#get_default_namespace)

```rust
use dotrs::System::Xml::{XDocument, XmlResult};

fn get_default_namespace_example() -> XmlResult<bool> {
    let xml = "<root xmlns=\"urn:def\" xmlns:p=\"urn:p\"><p:item/></root>";
    let doc = XDocument::parse(xml)?;
    let ok = doc
        .root()
        .is_some_and(|r| r.get_default_namespace().as_str() == "urn:def");
    Ok(ok)
}
```

## get_namespace_of_prefix
[仕様を見る](../../docs/System.Xml/XElement.md#get_namespace_of_prefix)

```rust
use dotrs::System::Xml::{XML_NS_URI, XDocument, XNamespace, XmlResult};

fn get_namespace_of_prefix_example() -> XmlResult<(bool, bool)> {
    let xml = "<root xmlns:p=\"urn:p\"/>";
    let doc = XDocument::parse(xml)?;
    let Some(root) = doc.root() else {
        return Ok((false, false));
    };
    let p_ok = root
        .get_namespace_of_prefix("p")
        .as_ref()
        .map(XNamespace::as_str)
        == Some("urn:p");
    let xml_ok = root
        .get_namespace_of_prefix("xml")
        .as_ref()
        .map(XNamespace::as_str)
        == Some(XML_NS_URI);
    Ok((p_ok, xml_ok))
}
```

## get_prefix_of_namespace
[仕様を見る](../../docs/System.Xml/XElement.md#get_prefix_of_namespace)

```rust
use dotrs::System::Xml::{XML_NS_URI, XDocument, XNamespace, XmlResult};

fn get_prefix_of_namespace_example() -> XmlResult<(bool, bool)> {
    let xml = "<root xmlns:p=\"urn:p\"/>";
    let doc = XDocument::parse(xml)?;
    let Some(root) = doc.root() else {
        return Ok((false, false));
    };
    let p_ns = XNamespace::new("urn:p");
    let xml_ns = XNamespace::new(XML_NS_URI);
    Ok((
        root.get_prefix_of_namespace(&p_ns) == Some("p"),
        root.get_prefix_of_namespace(&xml_ns) == Some("xml"),
    ))
}
```

## to_xml_string
[仕様を見る](../../docs/System.Xml/XElement.md#to_xml_string)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XElement, XName, XNamespace, XmlResult};

fn to_xml_string_example() -> XmlResult<String> {
    let msg = XElement::with_value(XName::new(XNamespace::new("urn:auto"), "msg"), "hi");
    // "<msg xmlns=\"urn:auto\">hi</msg>"
    msg.to_xml_string()
}
```

## to_xml_string_with_options
[仕様を見る](../../docs/System.Xml/XElement.md#to_xml_string_with_options)

```rust
use alloc::string::String;
use dotrs::System::Xml::{SaveOptions, XAttribute, XElement, XName, XNamespace, XmlResult};

fn to_xml_string_with_options_example() -> XmlResult<(String, String, String)> {
    let ns = XNamespace::new("urn:app");
    let mut root = XElement::new(ns.get_name("app"));
    root.add_attribute(XAttribute::with_prefix(
        XName::new(XNamespace::xmlns(), "xmlns"),
        None,
        "urn:app",
    ));
    let mut child = XElement::with_value(ns.get_name("item"), "hello");
    child.add_attribute(XAttribute::with_prefix(
        XName::new(XNamespace::xmlns(), "xmlns"),
        None,
        "urn:app",
    ));
    root.add_element(child);

    let formatted = root.to_xml_string_with_options(SaveOptions::None)?;
    let compact = root.to_xml_string_with_options(SaveOptions::DisableFormatting)?;
    let omitted = root.to_xml_string_with_options(SaveOptions::OmitDuplicateNamespaces)?;
    Ok((formatted, compact, omitted))
}
```

## xpath_elements
[仕様を見る](../../docs/System.Xml/XElement.md#xpath_elements)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::Xml::{XDocument, XElement, XmlResult};

fn xpath_elements_example() -> XmlResult<Vec<String>> {
    let xml = "<catalog><book id=\"1\"><lang>ja</lang><title>A</title></book><book id=\"2\"><lang>en</lang><title>B</title></book></catalog>";
    let doc = XDocument::parse(xml)?;
    let Some(root) = doc.root() else {
        return Ok(Vec::new());
    };
    let titles = root
        .xpath_elements("book[lang='ja']/title")?
        .into_iter()
        .map(XElement::value)
        .collect();
    Ok(titles)
}
```

## xpath_elements_with_ns
[仕様を見る](../../docs/System.Xml/XElement.md#xpath_elements_with_ns)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::Xml::{XDocument, XElement, XmlNamespaceMap, XmlResult};

fn xpath_elements_with_ns_example() -> XmlResult<Vec<String>> {
    let xml = "<root xmlns:bk=\"urn:books\"><bk:book><bk:title>XML Guide</bk:title></bk:book></root>";
    let doc = XDocument::parse(xml)?;
    let Some(root) = doc.root() else {
        return Ok(Vec::new());
    };
    let mut ns_map = XmlNamespaceMap::new();
    ns_map.add_namespace("b", "urn:books");
    let titles = root
        .xpath_elements_with_ns("b:book/b:title", &ns_map)?
        .into_iter()
        .map(XElement::value)
        .collect();
    Ok(titles)
}
```

## trait_usage
[仕様を見る](../../docs/System.Xml/XElement.md#実装トレイト一覧)

```rust
use alloc::format;
use dotrs::System::Xml::{FromXml, ToXml, XElement, XName, XmlResult};

fn trait_usage_example() -> XmlResult<bool> {
    let original = XElement::with_value(XName::local("item"), "dotrs");
    let cloned = original.clone();
    let eq_ok = original == cloned;
    let debug_non_empty = !format!("{original:?}").is_empty();

    let decoded = XElement::from_xml_element(&original)?;
    let renamed = decoded.to_xml_element(XName::local("entry"));
    let convert_ok = renamed.name().local_name() == "entry" && renamed.value() == "dotrs";

    Ok(eq_ok && debug_non_empty && convert_ok)
}
```
