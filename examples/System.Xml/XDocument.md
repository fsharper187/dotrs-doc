[サンプル集トップ](../index.md) > [System.Xml](./index.md) > XDocument ｜ [仕様リファレンスへ戻る](../../docs/System.Xml/XDocument.md)

# XDocument コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["xml"]`）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。

## new

[仕様を見る](../../docs/System.Xml/XDocument.md#new)

```rust
use dotrs::System::Xml::{XDocument, XElement, XName, XNode};

fn create_empty_and_populate() -> XDocument {
    let mut doc = XDocument::new();
    doc.add_node(XNode::Comment(dotrs::prelude::String::from(" header ")));
    doc.add_node(XNode::Element(XElement::new(XName::local("config"))));
    doc
}
```

## with_root

[仕様を見る](../../docs/System.Xml/XDocument.md#with_root)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDeclaration, XDocument, XElement, XName, XmlResult};

fn build_with_root() -> XmlResult<String> {
    let mut root = XElement::new(XName::local("app"));
    root.add_element(XElement::with_value(XName::local("name"), "dotrs"));
    let mut doc = XDocument::with_root(root);
    doc.set_declaration(Some(XDeclaration::new(
        "1.0",
        Some(String::from("UTF-8")),
        None,
    )));
    doc.to_xml_string()
}
```

## parse

[仕様を見る](../../docs/System.Xml/XDocument.md#parse)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XElement, XmlResult};

fn parse_simple_xml() -> XmlResult<Option<String>> {
    let xml = "<server><host>127.0.0.1</host><port>8080</port></server>";
    let doc = XDocument::parse(xml)?;
    let port = doc
        .root()
        .and_then(|r| r.element_by_local("port"))
        .map(XElement::value);
    Ok(port)
}
```

## parse_with_settings

[仕様を見る](../../docs/System.Xml/XDocument.md#parse_with_settings)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{DtdPolicy, XDocument, XElement, XmlQuota, XmlReaderSettings, XmlResult};

fn parse_with_internal_dtd_and_quota() -> XmlResult<Option<String>> {
    let xml = "<!DOCTYPE cfg [<!ENTITY app \"dotrs\">]><cfg><name>&app;</name></cfg>";
    let quota = XmlQuota {
        max_nodes: 1_000,
        ..XmlQuota::new()
    };
    let settings = XmlReaderSettings::new()
        .with_dtd_policy(DtdPolicy::AllowInternalEntities)
        .with_ignore_comments(true)
        .with_quota(quota);
    let doc = XDocument::parse_with_settings(xml, &settings)?;
    Ok(doc
        .root()
        .and_then(|r| r.element_by_local("name"))
        .map(XElement::value))
}
```

## load_bytes

[仕様を見る](../../docs/System.Xml/XDocument.md#load_bytes)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XElement, XmlResult};

fn load_utf8_bom_bytes() -> XmlResult<Option<String>> {
    let raw = b"\xEF\xBB\xBF<?xml version=\"1.0\" encoding=\"UTF-8\"?><msg>hello</msg>";
    let doc = XDocument::load_bytes(raw)?;
    Ok(doc.root().map(XElement::value))
}
```

## load_bytes_with_settings

[仕様を見る](../../docs/System.Xml/XDocument.md#load_bytes_with_settings)

```rust
use dotrs::System::Xml::{BomPolicy, XDocument, XmlErrorKind, XmlReaderSettings};

fn reject_bom_bytes() -> bool {
    let raw = b"\xEF\xBB\xBF<root/>";
    let settings = XmlReaderSettings::new().with_bom_policy(BomPolicy::Reject);
    match XDocument::load_bytes_with_settings(raw, &settings) {
        Err(err) => err.kind() == XmlErrorKind::UnexpectedBom,
        Ok(_) => false,
    }
}
```

## load_reader

[仕様を見る](../../docs/System.Xml/XDocument.md#load_reader)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XElement, XmlResult};

fn load_from_cursor() -> XmlResult<Option<String>> {
    let mut cursor = Cursor::new(b"<item id=\"1\">value</item>".to_vec());
    let doc = XDocument::load_reader(&mut cursor)?;
    Ok(doc.root().map(XElement::value))
}
```

## load_reader_with_settings

[仕様を見る](../../docs/System.Xml/XDocument.md#load_reader_with_settings)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{ConformanceLevel, XDocument, XmlReaderSettings, XmlResult};

fn load_fragment_from_cursor() -> XmlResult<usize> {
    let mut cursor = Cursor::new(b"<a/><b/>".to_vec());
    let settings = XmlReaderSettings::new().with_conformance_level(ConformanceLevel::Fragment);
    let doc = XDocument::load_reader_with_settings(&mut cursor, &settings)?;
    Ok(doc.nodes().len())
}
```

## parse_lossless

[仕様を見る](../../docs/System.Xml/XDocument.md#parse_lossless)

```rust
use dotrs::System::Xml::{XDocument, XmlResult};

fn roundtrip_lossless_str() -> XmlResult<bool> {
    let xml = concat!(
        "\u{FEFF}<?xml  version='1.0'  encoding = 'UTF-8' ?>\r\n",
        "<!-- コメント保持 -->\r\n",
        "<cfg  env = 'prod' >\r\n",
        "  <empty1/>\r\n",
        "  <empty2 />\r\n",
        "  <msg>A &amp; B &#x3042;</msg>\r\n",
        "</cfg>\r\n",
    );
    let doc = XDocument::parse_lossless(xml)?;
    Ok(doc.to_lossless_string()? == xml)
}
```

## parse_lossless_with_settings

[仕様を見る](../../docs/System.Xml/XDocument.md#parse_lossless_with_settings)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{DtdPolicy, XDocument, XElement, XmlReaderSettings, XmlResult};

fn lossless_edit_with_dtd() -> XmlResult<(String, Option<String>)> {
    let src = "<!DOCTYPE cfg [<!ENTITY app \"dotrs\">]>\n<cfg><name>&app;</name><port>8080</port></cfg>\n";
    let settings = XmlReaderSettings::new().with_dtd_policy(DtdPolicy::AllowInternalEntities);
    let mut doc = XDocument::parse_lossless_with_settings(src, &settings)?;
    doc.set_path_text("/cfg/port", "9090")?;
    let name = doc
        .root()
        .and_then(|r| r.element_by_local("name"))
        .map(XElement::value);
    Ok((doc.to_lossless_string()?, name))
}
```

## load_bytes_lossless

[仕様を見る](../../docs/System.Xml/XDocument.md#load_bytes_lossless)

```rust
use dotrs::System::Xml::{XDocument, XmlResult};

fn roundtrip_utf16le_bom() -> XmlResult<bool> {
    let raw: &[u8] = b"\xFF\xFE<\x00r\x00/\x00>\x00";
    let doc = XDocument::load_bytes_lossless(raw)?;
    let out = doc.to_lossless_bytes()?;
    Ok(out.as_slice() == raw)
}
```

## load_bytes_lossless_with_settings

[仕様を見る](../../docs/System.Xml/XDocument.md#load_bytes_lossless_with_settings)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{BomPolicy, XDocument, XmlReaderSettings, XmlResult};

fn load_lossless_reject_bom() -> XmlResult<Vec<u8>> {
    let raw = b"<?xml version=\"1.0\" encoding=\"UTF-8\"?>\n<ok/>\n";
    let settings = XmlReaderSettings::new().with_bom_policy(BomPolicy::Reject);
    let doc = XDocument::load_bytes_lossless_with_settings(raw, &settings)?;
    doc.to_lossless_bytes()
}
```

## declaration

[仕様を見る](../../docs/System.Xml/XDocument.md#declaration)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XmlResult};

fn inspect_declaration() -> XmlResult<Option<String>> {
    let xml = "<?xml version=\"1.0\" encoding=\"UTF-8\" standalone=\"yes\"?><root/>";
    let doc = XDocument::parse(xml)?;
    Ok(doc.declaration().and_then(|d| d.encoding.clone()))
}
```

## set_declaration

[仕様を見る](../../docs/System.Xml/XDocument.md#set_declaration)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDeclaration, XDocument, XElement, XName, XmlResult};

fn replace_declaration() -> XmlResult<String> {
    let mut doc = XDocument::with_root(XElement::new(XName::local("data")));
    doc.set_declaration(Some(XDeclaration::new(
        "1.0",
        Some(String::from("UTF-8")),
        Some(String::from("yes")),
    )));
    doc.to_xml_string()
}
```

## document_type

[仕様を見る](../../docs/System.Xml/XDocument.md#document_type)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{DtdPolicy, XDocument, XmlReaderSettings, XmlResult};

fn read_doctype_name() -> XmlResult<Option<String>> {
    let xml = "<!DOCTYPE note [<!ENTITY k \"v\">]><note>&k;</note>";
    let settings = XmlReaderSettings::new().with_dtd_policy(DtdPolicy::AllowInternalEntities);
    let doc = XDocument::parse_with_settings(xml, &settings)?;
    Ok(doc.document_type().map(|dt| dt.name.clone()))
}
```

## root

[仕様を見る](../../docs/System.Xml/XDocument.md#root)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XmlResult};

fn get_root_local_name() -> XmlResult<Option<String>> {
    let doc = XDocument::parse("<catalog xmlns=\"urn:shop\"><item/></catalog>")?;
    Ok(doc.root().map(|r| String::from(r.name().local_name())))
}
```

## root_mut

[仕様を見る](../../docs/System.Xml/XDocument.md#root_mut)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XElement, XName, XmlResult};

fn append_to_root() -> XmlResult<String> {
    let mut doc = XDocument::parse("<items/>")?;
    if let Some(root) = doc.root_mut() {
        root.add_element(XElement::with_value(XName::local("item"), "book"));
    }
    doc.to_xml_string()
}
```

## nodes

[仕様を見る](../../docs/System.Xml/XDocument.md#nodes)

```rust
use dotrs::System::Xml::{XDocument, XNode, XmlResult};

fn count_top_level_comments() -> XmlResult<usize> {
    let doc = XDocument::parse("<!-- top --><?app run?><root/><!-- tail -->")?;
    let comments = doc
        .nodes()
        .iter()
        .filter(|n| matches!(n, XNode::Comment(_)))
        .count();
    Ok(comments)
}
```

## nodes_mut

[仕様を見る](../../docs/System.Xml/XDocument.md#nodes_mut)

```rust
use dotrs::System::Xml::{XDocument, XNode, XmlResult};

fn remove_top_level_comments() -> XmlResult<String> {
    let mut doc = XDocument::parse("<!-- drop --><root/><!-- drop2 -->")?;
    doc.nodes_mut().retain(|n| !matches!(n, XNode::Comment(_)));
    doc.to_xml_string()
}
```

## add_node

[仕様を見る](../../docs/System.Xml/XDocument.md#add_node)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XElement, XName, XNode, XmlResult};

fn append_epilogue_comment() -> XmlResult<String> {
    let mut doc = XDocument::with_root(XElement::new(XName::local("root")));
    doc.add_node(XNode::Comment(String::from(" generated ")));
    doc.to_xml_string()
}
```

## to_xml_string

[仕様を見る](../../docs/System.Xml/XDocument.md#to_xml_string)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XElement, XName, XmlResult};

fn format_default() -> XmlResult<String> {
    let mut root = XElement::new(XName::local("root"));
    root.add_element(XElement::with_value(XName::local("item"), "hello"));
    XDocument::with_root(root).to_xml_string()
}
```

## to_xml_string_with_options

[仕様を見る](../../docs/System.Xml/XDocument.md#to_xml_string_with_options)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{SaveOptions, XDocument, XElement, XName, XmlResult};

fn format_compact_and_dedup() -> XmlResult<(String, String)> {
    let mut root = XElement::new(XName::local("root"));
    root.add_element(XElement::with_value(XName::local("a"), "1"));
    let doc = XDocument::with_root(root);
    let compact = doc.to_xml_string_with_options(SaveOptions::DisableFormatting)?;
    let dedup = doc.to_xml_string_with_options(SaveOptions::OmitDuplicateNamespaces)?;
    Ok((compact, dedup))
}
```

## to_xml_bytes

[仕様を見る](../../docs/System.Xml/XDocument.md#to_xml_bytes)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{SaveOptions, XDeclaration, XDocument, XElement, XName, XmlEncoding, XmlResult};

fn export_shift_jis_bytes() -> XmlResult<Vec<u8>> {
    let mut doc = XDocument::with_root(XElement::with_value(XName::local("msg"), "こんにちは"));
    doc.set_declaration(Some(XDeclaration::new(
        "1.0",
        Some(String::from("UTF-8")),
        None,
    )));
    doc.to_xml_bytes(XmlEncoding::ShiftJis, SaveOptions::None)
}
```

## to_lossless_string

[仕様を見る](../../docs/System.Xml/XDocument.md#to_lossless_string)

```rust
use dotrs::System::Xml::{XDocument, XmlErrorKind, XmlResult};

fn lossless_string_or_error() -> XmlResult<(bool, bool)> {
    let src = "<r  a='1' ><x/></r>";
    let lossless = XDocument::parse_lossless(src)?;
    let exact = lossless.to_lossless_string()? == src;

    let plain = XDocument::parse(src)?;
    let rejected = match plain.to_lossless_string() {
        Err(err) => err.kind() == XmlErrorKind::InvalidOperation,
        Ok(_) => false,
    };
    Ok((exact, rejected))
}
```

## to_lossless_bytes

[仕様を見る](../../docs/System.Xml/XDocument.md#to_lossless_bytes)

```rust
use dotrs::System::Xml::{XDocument, XmlResult};

fn lossless_bytes_preserve_bom() -> XmlResult<bool> {
    let raw: &[u8] = b"\xEF\xBB\xBF<?xml version=\"1.0\" encoding=\"UTF-8\"?>\r\n<r  k='v'/>\r\n";
    let doc = XDocument::load_bytes_lossless(raw)?;
    Ok(doc.to_lossless_bytes()?.as_slice() == raw)
}
```

## xpath_elements

[仕様を見る](../../docs/System.Xml/XDocument.md#xpath_elements)

```rust
use dotrs::System::Xml::{XDocument, XmlResult};

fn find_active_items() -> XmlResult<usize> {
    let xml = "<list><item active='true'>a</item><item active='false'>b</item></list>";
    let doc = XDocument::parse(xml)?;
    let matched = doc.xpath_elements("//item[@active='true']")?;
    Ok(matched.len())
}
```

## xpath_elements_with_ns

[仕様を見る](../../docs/System.Xml/XDocument.md#xpath_elements_with_ns)

```rust
use dotrs::System::Xml::{XDocument, XmlNamespaceMap, XmlResult};

fn query_with_ns_map() -> XmlResult<usize> {
    let xml = "<root xmlns:a=\"urn:alpha\"><a:entry>1</a:entry><a:entry>2</a:entry></root>";
    let doc = XDocument::parse(xml)?;
    let mut ns_map = XmlNamespaceMap::new();
    ns_map.add_namespace("p", "urn:alpha");
    let matched = doc.xpath_elements_with_ns("/root/p:entry", &ns_map)?;
    Ok(matched.len())
}
```

## xpath_first_element

[仕様を見る](../../docs/System.Xml/XDocument.md#xpath_first_element)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XElement, XmlResult};

fn find_first_entry() -> XmlResult<Option<String>> {
    let xml = "<list><entry id='1'>first</entry><entry id='2'>second</entry></list>";
    let doc = XDocument::parse(xml)?;
    Ok(doc
        .xpath_first_element("/list/entry[@id='2']")?
        .map(XElement::value))
}
```

## xpath_value

[仕様を見る](../../docs/System.Xml/XDocument.md#xpath_value)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XmlResult};

fn fetch_single_value_and_attr() -> XmlResult<(Option<String>, Option<String>)> {
    let xml = "<cfg><host mode='tls'>example.com</host></cfg>";
    let doc = XDocument::parse(xml)?;
    let host = doc.xpath_value("/cfg/host")?;
    let mode = doc.xpath_value("/cfg/host/@mode")?;
    Ok((host, mode))
}
```

## xpath_values

[仕様を見る](../../docs/System.Xml/XDocument.md#xpath_values)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XmlResult};

fn fetch_all_ids() -> XmlResult<Vec<String>> {
    let xml = "<items><item id='10'/><item id='20'/><item id='30'/></items>";
    let doc = XDocument::parse(xml)?;
    doc.xpath_values("//item/@id")
}
```

## set_path_text

[仕様を見る](../../docs/System.Xml/XDocument.md#set_path_text)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XmlResult};

fn update_text_non_destructively() -> XmlResult<String> {
    let xml = "<!-- keep -->\r\n<app>\r\n  <host>127.0.0.1</host>\r\n  <port>8080</port>\r\n</app>\r\n";
    let mut doc = XDocument::parse_lossless(xml)?;
    doc.set_path_text("/app/port", "9090")?;
    doc.to_lossless_string()
}
```

## set_path_attribute

[仕様を見る](../../docs/System.Xml/XDocument.md#set_path_attribute)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XmlResult};

fn edit_attributes_preserving_style() -> XmlResult<String> {
    let xml = "<r><item  a = '1'  b=\"2\" /></r>";
    let mut doc = XDocument::parse_lossless(xml)?;
    doc.set_path_attribute("/r/item", "a", Some("10'x"))?;
    doc.set_path_attribute("/r/item", "c", Some("3"))?;
    doc.set_path_attribute("/r/item", "b", None)?;
    doc.to_lossless_string()
}
```

## remove_path

[仕様を見る](../../docs/System.Xml/XDocument.md#remove_path)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XmlResult};

fn remove_element_and_attr() -> XmlResult<(bool, bool, bool, String)> {
    let xml = "<root>\r\n  <keep>1</keep>\r\n  <drop>2</drop>\r\n  <tag k=\"v\"/>\r\n</root>\r\n";
    let mut doc = XDocument::parse_lossless(xml)?;
    let removed_elem = doc.remove_path("/root/drop")?;
    let removed_attr = doc.remove_path("/root/tag/@k")?;
    let removed_missing = doc.remove_path("/root/missing")?;
    Ok((removed_elem, removed_attr, removed_missing, doc.to_lossless_string()?))
}
```

## append_child_at_path

[仕様を見る](../../docs/System.Xml/XDocument.md#append_child_at_path)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XmlResult};

fn append_child_inheriting_style() -> XmlResult<String> {
    let xml = "<items>\r\n  <item id='1'>one</item>\r\n</items>\r\n";
    let mut doc = XDocument::parse_lossless(xml)?;
    doc.append_child_at_path("/items", "item", &[("id", "2")], Some("two"))?;
    doc.to_lossless_string()
}
```

## leading_comment_at_path

[仕様を見る](../../docs/System.Xml/XDocument.md#leading_comment_at_path)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XmlResult};

fn read_leading_comment() -> XmlResult<Option<String>> {
    let xml = "<cfg>\n  <!-- port setting -->\n  <port>8080</port>\n</cfg>\n";
    let doc = XDocument::parse_lossless(xml)?;
    doc.leading_comment_at_path("/cfg/port")
}
```

## set_leading_comment_at_path

[仕様を見る](../../docs/System.Xml/XDocument.md#set_leading_comment_at_path)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XmlResult};

fn update_insert_and_delete_comment() -> XmlResult<String> {
    let xml = "<cfg>\n  <!-- old -->\n  <a>1</a>\n  <b>2</b>\n</cfg>\n";
    let mut doc = XDocument::parse_lossless(xml)?;
    doc.set_leading_comment_at_path("/cfg/a", Some(" updated "))?;
    doc.set_leading_comment_at_path("/cfg/b", Some(" for b "))?;
    doc.set_leading_comment_at_path("/cfg/a", None)?;
    doc.to_lossless_string()
}
```

## append_comment_at_path

[仕様を見る](../../docs/System.Xml/XDocument.md#append_comment_at_path)

```rust
use dotrs::prelude::*;
use dotrs::System::Xml::{XDocument, XmlResult};

fn append_tail_comment() -> XmlResult<String> {
    let xml = "<cfg>\n  <a>1</a>\n</cfg>\n";
    let mut doc = XDocument::parse_lossless(xml)?;
    doc.append_comment_at_path("/cfg", " tail note ")?;
    doc.to_lossless_string()
}
```
