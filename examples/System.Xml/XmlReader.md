[サンプル集トップ](../index.md) > [System.Xml](./index.md) > XmlReader ｜ [仕様リファレンスへ戻る](../../docs/System.Xml/XmlReader.md)

# XmlReader コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["xml"]`）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。

## create_from_str

[仕様を見る](../../docs/System.Xml/XmlReader.md#create_from_str)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn read_root_name() -> XmlResult<String> {
    let mut reader = XmlReader::create_from_str("<book><title>Rust</title></book>")?;
    if reader.read()? && reader.node_type() == XmlNodeType::Element {
        return Ok(String::from(reader.name()));
    }
    Ok(String::new()) // "book"
}
```

## create_from_str_with_settings

[仕様を見る](../../docs/System.Xml/XmlReader.md#create_from_str_with_settings)

```rust
use dotrs::System::Xml::{BomPolicy, XmlErrorKind, XmlReader, XmlReaderSettings};

fn reject_bom_in_str() -> bool {
    let settings = XmlReaderSettings::new().with_bom_policy(BomPolicy::Reject);
    match XmlReader::create_from_str_with_settings("\u{FEFF}<root/>", settings) {
        Err(err) => err.kind() == XmlErrorKind::UnexpectedBom,
        Ok(_) => false,
    }
}
```

## create_from_bytes

[仕様を見る](../../docs/System.Xml/XmlReader.md#create_from_bytes)

```rust
use alloc::string::String;
use dotrs::System::Text::Encoding;
use dotrs::System::Xml::{XmlEncoding, XmlReader, XmlResult};

fn auto_detect_shift_jis() -> XmlResult<Option<(XmlEncoding, String)>> {
    let src = "<?xml version=\"1.0\" encoding=\"Shift_JIS\"?><msg>日本語テスト㈱①</msg>";
    let Ok(bytes) = Encoding::ShiftJis.encode(src) else {
        return Ok(None);
    };
    let mut reader = XmlReader::create_from_bytes(&bytes)?;
    let enc = reader.detected_encoding();
    let _ = reader.read()?;
    let _ = reader.move_to_content()?;
    let text = reader.read_element_content_as_string()?;
    Ok(Some((enc, text))) // Some((XmlEncoding::ShiftJis, "日本語テスト㈱①"))
}
```

## create_from_bytes_with_settings

[仕様を見る](../../docs/System.Xml/XmlReader.md#create_from_bytes_with_settings)

```rust
use alloc::vec::Vec;
use dotrs::System::Xml::{BomPolicy, XmlErrorKind, XmlReader, XmlReaderSettings};

fn detect_bom_or_reject() -> (bool, bool) {
    let mut utf8_bom = Vec::from(b"\xEF\xBB\xBF".as_slice());
    utf8_bom.extend_from_slice(b"<?xml version=\"1.0\" encoding=\"Shift_JIS\"?><r/>");

    let mismatch = match XmlReader::create_from_bytes_with_settings(
        &utf8_bom,
        XmlReaderSettings::new().with_bom_policy(BomPolicy::AutoSkip),
    ) {
        Err(err) => err.kind() == XmlErrorKind::EncodingMismatch,
        Ok(_) => false,
    };

    let bom_rejected = match XmlReader::create_from_bytes_with_settings(
        &utf8_bom,
        XmlReaderSettings::new().with_bom_policy(BomPolicy::Reject),
    ) {
        Err(err) => err.kind() == XmlErrorKind::UnexpectedBom,
        Ok(_) => false,
    };

    (mismatch, bom_rejected) // (true, true)
}
```

## create_from_reader

[仕様を見る](../../docs/System.Xml/XmlReader.md#create_from_reader)

```rust
use alloc::string::String;
use dotrs::System::IO::Cursor;
use dotrs::System::Xml::{XmlReader, XmlResult};

fn read_from_cursor() -> XmlResult<String> {
    let mut cursor = Cursor::new(b"<greeting>hello</greeting>".as_slice());
    let mut reader = XmlReader::create_from_reader(&mut cursor)?;
    let _ = reader.read()?;
    reader.read_element_content_as_string() // Ok("hello")
}
```

## create_from_reader_with_settings

[仕様を見る](../../docs/System.Xml/XmlReader.md#create_from_reader_with_settings)

```rust
use dotrs::System::IO::Cursor;
use dotrs::System::Xml::{
    ConformanceLevel, XmlErrorKind, XmlQuota, XmlReader, XmlReaderSettings,
};

fn read_bounded_stream() -> bool {
    let mut quota = XmlQuota::new();
    quota.max_characters_in_document = 8;
    let settings = XmlReaderSettings::new()
        .with_conformance_level(ConformanceLevel::Document)
        .with_quota(quota);
    let mut cursor = Cursor::new(b"<root>1234567890</root>".as_slice());
    match XmlReader::create_from_reader_with_settings(&mut cursor, settings) {
        Err(err) => err.kind() == XmlErrorKind::QuotaExceeded,
        Ok(_) => false,
    }
}
```

## read

[仕様を見る](../../docs/System.Xml/XmlReader.md#read)

```rust
use alloc::vec::Vec;
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn stream_all_nodes() -> XmlResult<Vec<XmlNodeType>> {
    let mut reader = XmlReader::create_from_str("<r><a>1</a></r>")?;
    let mut nodes = Vec::new();
    while reader.read()? {
        nodes.push(reader.node_type());
    }
    let after_eof = reader.read()?; // false
    let _ = after_eof;
    Ok(nodes)
}
```

## node_type

[仕様を見る](../../docs/System.Xml/XmlReader.md#node_type)

```rust
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn check_node_transitions() -> XmlResult<(XmlNodeType, XmlNodeType, XmlNodeType)> {
    let mut reader = XmlReader::create_from_str("<r/>")?;
    let before = reader.node_type(); // XmlNodeType::None
    let _ = reader.read()?;
    let elem = reader.node_type(); // XmlNodeType::Element
    let _ = reader.read()?;
    let end = reader.node_type(); // XmlNodeType::None
    Ok((before, elem, end))
}
```

## name

[仕様を見る](../../docs/System.Xml/XmlReader.md#name)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn read_qualified_name() -> XmlResult<String> {
    let mut reader = XmlReader::create_from_str("<p:item xmlns:p=\"urn:p\"/>")?;
    if reader.read()? && reader.node_type() == XmlNodeType::Element {
        return Ok(String::from(reader.name())); // "p:item"
    }
    Ok(String::new())
}
```

## local_name

[仕様を見る](../../docs/System.Xml/XmlReader.md#local_name)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn read_local_name() -> XmlResult<String> {
    let mut reader = XmlReader::create_from_str("<p:item xmlns:p=\"urn:p\"/>")?;
    if reader.read()? && reader.node_type() == XmlNodeType::Element {
        return Ok(String::from(reader.local_name())); // "item"
    }
    Ok(String::new())
}
```

## prefix

[仕様を見る](../../docs/System.Xml/XmlReader.md#prefix)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn read_prefix() -> XmlResult<String> {
    let mut reader = XmlReader::create_from_str("<p:item xmlns:p=\"urn:p\"/>")?;
    if reader.read()? && reader.node_type() == XmlNodeType::Element {
        return Ok(String::from(reader.prefix())); // "p"
    }
    Ok(String::new())
}
```

## namespace_uri

[仕様を見る](../../docs/System.Xml/XmlReader.md#namespace_uri)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn read_namespace_uri() -> XmlResult<String> {
    let mut reader = XmlReader::create_from_str("<root xmlns=\"urn:example\"/>")?;
    if reader.read()? && reader.node_type() == XmlNodeType::Element {
        return Ok(String::from(reader.namespace_uri())); // "urn:example"
    }
    Ok(String::new())
}
```

## value

[仕様を見る](../../docs/System.Xml/XmlReader.md#value)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn read_text_and_cdata_values() -> XmlResult<(String, String)> {
    let mut reader = XmlReader::create_from_str("<r>a\r\nb<![CDATA[<raw>]]></r>")?;
    let mut text = String::new();
    let mut cdata = String::new();
    while reader.read()? {
        match reader.node_type() {
            XmlNodeType::Text => text.push_str(reader.value()),
            XmlNodeType::CDATA => cdata.push_str(reader.value()),
            _ => {}
        }
    }
    Ok((text, cdata)) // ("a\nb", "<raw>")
}
```

## depth

[仕様を見る](../../docs/System.Xml/XmlReader.md#depth)

```rust
use alloc::vec::Vec;
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn track_depths() -> XmlResult<Vec<usize>> {
    let mut reader = XmlReader::create_from_str("<r><a>hi</a></r>")?;
    let mut depths = Vec::new();
    while reader.read()? {
        if matches!(
            reader.node_type(),
            XmlNodeType::Element | XmlNodeType::Text | XmlNodeType::EndElement
        ) {
            depths.push(reader.depth());
        }
    }
    Ok(depths) // [0, 1, 2, 1, 0]
}
```

## is_empty_element

[仕様を見る](../../docs/System.Xml/XmlReader.md#is_empty_element)

```rust
use alloc::vec::Vec;
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn check_empty_elements() -> XmlResult<Vec<bool>> {
    let mut reader = XmlReader::create_from_str("<r><short/><full></full></r>")?;
    let mut flags = Vec::new();
    while reader.read()? {
        if reader.node_type() == XmlNodeType::Element {
            flags.push(reader.is_empty_element());
        }
    }
    Ok(flags) // [false, true, false]
}
```

## attribute_count

[仕様を見る](../../docs/System.Xml/XmlReader.md#attribute_count)

```rust
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn count_attributes() -> XmlResult<usize> {
    let mut reader = XmlReader::create_from_str("<item id=\"1\" kind=\"book\"/>")?;
    if reader.read()? && reader.node_type() == XmlNodeType::Element {
        return Ok(reader.attribute_count()); // 2
    }
    Ok(0)
}
```

## attributes

[仕様を見る](../../docs/System.Xml/XmlReader.md#attributes)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn list_attributes() -> XmlResult<Vec<(String, String)>> {
    let xml = "<?xml version=\"1.0\" encoding=\"UTF-8\"?><r a=\"1\" b=\"2\"/>";
    let mut reader = XmlReader::create_from_str(xml)?;
    let mut pairs = Vec::new();
    while reader.read()? {
        if reader.node_type() == XmlNodeType::Element {
            for attr in reader.attributes() {
                pairs.push((attr.name.clone(), attr.value.clone()));
            }
        }
    }
    Ok(pairs) // [("a", "1"), ("b", "2")]
}
```

## get_attribute

[仕様を見る](../../docs/System.Xml/XmlReader.md#get_attribute)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn lookup_attribute() -> XmlResult<Option<String>> {
    let mut reader = XmlReader::create_from_str("<user name=\"太郎\"/>")?;
    if reader.read()? && reader.node_type() == XmlNodeType::Element {
        return Ok(reader.get_attribute("name").map(String::from));
    }
    Ok(None) // Some("太郎")
}
```

## get_attribute_ns

[仕様を見る](../../docs/System.Xml/XmlReader.md#get_attribute_ns)

```rust
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn lookup_attribute_with_ns() -> XmlResult<(bool, bool, bool)> {
    let xml = "<root xmlns=\"urn:def\" xmlns:p=\"urn:p\" a=\"1\" p:b=\"2\"/>";
    let mut reader = XmlReader::create_from_str(xml)?;
    if reader.read()? && reader.node_type() == XmlNodeType::Element {
        let plain_ok = reader.get_attribute_ns("a", "") == Some("1");
        let default_not_applied = reader.get_attribute_ns("a", "urn:def").is_none();
        let prefixed_ok = reader.get_attribute_ns("b", "urn:p") == Some("2");
        return Ok((plain_ok, default_not_applied, prefixed_ok));
    }
    Ok((false, false, false)) // (true, true, true)
}
```

## xml_space

[仕様を見る](../../docs/System.Xml/XmlReader.md#xml_space)

```rust
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult, XmlSpace};

fn check_xml_space_scope() -> XmlResult<(XmlSpace, XmlSpace)> {
    let xml = "<r xml:space=\"preserve\"><c xml:space=\"default\"></c></r>";
    let mut reader = XmlReader::create_from_str(xml)?;
    let mut child_end = XmlSpace::None;
    let mut root_end = XmlSpace::None;
    while reader.read()? {
        if reader.node_type() == XmlNodeType::EndElement {
            match reader.local_name() {
                "c" => child_end = reader.xml_space(),
                "r" => root_end = reader.xml_space(),
                _ => {}
            }
        }
    }
    Ok((child_end, root_end)) // (XmlSpace::Default, XmlSpace::Preserve)
}
```

## xml_lang

[仕様を見る](../../docs/System.Xml/XmlReader.md#xml_lang)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn check_xml_lang_inheritance() -> XmlResult<(String, String, String)> {
    let xml = "<r xml:lang=\"ja\"><c xml:lang=\"\"/><d/></r>";
    let mut reader = XmlReader::create_from_str(xml)?;
    let mut root_lang = String::new();
    let mut reset_lang = String::new();
    let mut restored_lang = String::new();
    while reader.read()? {
        if reader.node_type() == XmlNodeType::Element {
            match reader.local_name() {
                "r" => root_lang = String::from(reader.xml_lang()),
                "c" => reset_lang = String::from(reader.xml_lang()),
                "d" => restored_lang = String::from(reader.xml_lang()),
                _ => {}
            }
        }
    }
    Ok((root_lang, reset_lang, restored_lang)) // ("ja", "", "ja")
}
```

## line_number

[仕様を見る](../../docs/System.Xml/XmlReader.md#line_number)

```rust
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn find_item_line() -> XmlResult<usize> {
    let xml = "<root>\n  <meta/>\n  <item/>\n</root>";
    let mut reader = XmlReader::create_from_str(xml)?;
    while reader.read()? {
        if reader.node_type() == XmlNodeType::Element && reader.local_name() == "item" {
            return Ok(reader.line_number()); // 3
        }
    }
    Ok(0)
}
```

## line_position

[仕様を見る](../../docs/System.Xml/XmlReader.md#line_position)

```rust
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn find_item_column() -> XmlResult<usize> {
    let xml = "<root>\n  <item/>\n</root>";
    let mut reader = XmlReader::create_from_str(xml)?;
    while reader.read()? {
        if reader.node_type() == XmlNodeType::Element && reader.local_name() == "item" {
            return Ok(reader.line_position()); // 3
        }
    }
    Ok(0)
}
```

## detected_encoding

[仕様を見る](../../docs/System.Xml/XmlReader.md#detected_encoding)

```rust
use dotrs::System::Text::Encoding;
use dotrs::System::Xml::{XmlEncoding, XmlReader, XmlResult};

fn inspect_detected_encoding() -> XmlResult<Option<XmlEncoding>> {
    let Ok(utf16le) = Encoding::Utf16Le.encode("<?xml version=\"1.0\" encoding=\"UTF-16\"?><r/>")
    else {
        return Ok(None);
    };
    let reader = XmlReader::create_from_bytes(&utf16le)?;
    Ok(Some(reader.detected_encoding())) // Some(XmlEncoding::Utf16Le)
}
```

## raw_bom

[仕様を見る](../../docs/System.Xml/XmlReader.md#raw_bom)

```rust
use alloc::vec::Vec;
use dotrs::System::Xml::{XmlReader, XmlResult};

fn inspect_raw_bom() -> XmlResult<bool> {
    let mut bytes = Vec::from(b"\xEF\xBB\xBF".as_slice());
    bytes.extend_from_slice(b"<root/>");
    let reader = XmlReader::create_from_bytes(&bytes)?;
    Ok(reader.raw_bom() == b"\xEF\xBB\xBF") // true
}
```

## doctype_public_id

[仕様を見る](../../docs/System.Xml/XmlReader.md#doctype_public_id)

```rust
use dotrs::System::Xml::{DtdPolicy, XmlNodeType, XmlReader, XmlReaderSettings, XmlResult};

fn check_doctype_public_id() -> XmlResult<Option<bool>> {
    let xml = "<!DOCTYPE r [<!ENTITY a \"1\">]><r>&a;</r>";
    let settings = XmlReaderSettings::new().with_dtd_policy(DtdPolicy::AllowInternalEntities);
    let mut reader = XmlReader::create_from_str_with_settings(xml, settings)?;
    while reader.read()? {
        if reader.node_type() == XmlNodeType::DocumentType {
            // AllowInternalEntities では外部 DTD が禁止されているため常に None
            return Ok(Some(reader.doctype_public_id().is_none()));
        }
    }
    Ok(None) // Some(true)
}
```

## doctype_system_id

[仕様を見る](../../docs/System.Xml/XmlReader.md#doctype_system_id)

```rust
use dotrs::System::Xml::{DtdPolicy, XmlNodeType, XmlReader, XmlReaderSettings, XmlResult};

fn check_doctype_system_id() -> XmlResult<Option<bool>> {
    let xml = "<!DOCTYPE r [<!ENTITY a \"1\">]><r>&a;</r>";
    let settings = XmlReaderSettings::new().with_dtd_policy(DtdPolicy::AllowInternalEntities);
    let mut reader = XmlReader::create_from_str_with_settings(xml, settings)?;
    while reader.read()? {
        if reader.node_type() == XmlNodeType::DocumentType {
            // AllowInternalEntities では外部 DTD が禁止されているため常に None
            return Ok(Some(reader.doctype_system_id().is_none()));
        }
    }
    Ok(None) // Some(true)
}
```

## doctype_internal_subset

[仕様を見る](../../docs/System.Xml/XmlReader.md#doctype_internal_subset)

```rust
use alloc::string::String;
use dotrs::System::Xml::{DtdPolicy, XmlNodeType, XmlReader, XmlReaderSettings, XmlResult};

fn read_doctype_internal_subset() -> XmlResult<Option<String>> {
    let xml = "<!DOCTYPE r [<!ENTITY greet \"hello\">]><r>&greet;</r>";
    let settings = XmlReaderSettings::new().with_dtd_policy(DtdPolicy::AllowInternalEntities);
    let mut reader = XmlReader::create_from_str_with_settings(xml, settings)?;
    while reader.read()? {
        if reader.node_type() == XmlNodeType::DocumentType {
            return Ok(reader.doctype_internal_subset().map(String::from));
        }
    }
    Ok(None) // Some("<!ENTITY greet \"hello\">")
}
```

## current_path

[仕様を見る](../../docs/System.Xml/XmlReader.md#current_path)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn trace_leaf_path() -> XmlResult<String> {
    let mut reader = XmlReader::create_from_str("<config><db><host/></db></config>")?;
    while reader.read()? {
        if reader.node_type() == XmlNodeType::Element && reader.local_name() == "host" {
            return Ok(reader.current_path()); // "/config/db/host"
        }
    }
    Ok(String::new())
}
```

## move_to_content

[仕様を見る](../../docs/System.Xml/XmlReader.md#move_to_content)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlResult};

fn jump_to_root_element() -> XmlResult<(XmlNodeType, String)> {
    let xml = "<?xml version=\"1.0\"?><!-- comment --><?pi data?>\n<root/>";
    let mut reader = XmlReader::create_from_str(xml)?;
    let _ = reader.read()?;
    let nt = reader.move_to_content()?;
    Ok((nt, String::from(reader.name()))) // (XmlNodeType::Element, "root")
}
```

## read_element_content_as_string

[仕様を見る](../../docs/System.Xml/XmlReader.md#read_element_content_as_string)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlReader, XmlResult};

fn read_simple_text() -> XmlResult<String> {
    let xml = "<title>Rust <!-- ignored -->XML <![CDATA[1.0]]></title>";
    let mut reader = XmlReader::create_from_str(xml)?;
    let _ = reader.read()?;
    reader.read_element_content_as_string() // Ok("Rust XML 1.0")
}
```

## skip

[仕様を見る](../../docs/System.Xml/XmlReader.md#skip)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlReader, XmlResult};

fn skip_subtree() -> XmlResult<String> {
    let xml = "<r><skip_me><nested><a>1</a></nested></skip_me><keep>ok</keep></r>";
    let mut reader = XmlReader::create_from_str(xml)?;
    let _ = reader.read()?; // <r>
    let _ = reader.read()?; // <skip_me>
    reader.skip()?; // <keep> へ移動
    reader.read_element_content_as_string() // Ok("ok")
}
```
