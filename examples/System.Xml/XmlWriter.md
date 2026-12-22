[サンプル集トップ](../index.md) > [System.Xml](./index.md) > XmlWriter ｜ [仕様リファレンスへ戻る](../../docs/System.Xml/XmlWriter.md)

# XmlWriter コード例

`XmlWriter` の全 22 メソッドに対する `#![no_std]` + `alloc` 対応・Panic-Free のコード例です（Cargo Feature: `xml`、`dotrs::prelude` 非収録のため `dotrs::System::Xml::*` を明示インポートします）。

## new_string
[仕様を見る](../../docs/System.Xml/XmlWriter.md#new_string)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn write_simple_doc() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_document()?;
    writer.write_element_string("greeting", "こんにちは")?;
    writer.into_string()
}
```

## with_settings
[仕様を見る](../../docs/System.Xml/XmlWriter.md#with_settings)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter, XmlWriterSettings};

fn write_indented_fragment() -> XmlResult<String> {
    let settings = XmlWriterSettings::new()
        .with_indent(true)
        .with_omit_xml_declaration(true);
    let mut writer = XmlWriter::with_settings(settings);
    writer.write_start_element("config")?;
    writer.write_element_string("mode", "release")?;
    writer.write_end_element()?;
    writer.into_string()
}
```

## create_for_string
[仕様を見る](../../docs/System.Xml/XmlWriter.md#create_for_string)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter, XmlWriterSettings};

fn create_validated_writer() -> XmlResult<String> {
    let settings = XmlWriterSettings::new()
        .with_indent(true)
        .with_indent_chars("\t")
        .with_new_line_chars("\r\n");
    let mut writer = XmlWriter::create_for_string(settings)?;
    writer.write_start_element("root")?;
    writer.write_element_string("item", "値")?;
    writer.into_string()
}
```

## write_start_document
[仕様を見る](../../docs/System.Xml/XmlWriter.md#write_start_document)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn emit_header_and_root() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_document()?;
    writer.write_start_element("root")?;
    writer.write_end_element()?;
    writer.into_string()
}
```

## write_start_document_standalone
[仕様を見る](../../docs/System.Xml/XmlWriter.md#write_start_document_standalone)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn emit_standalone_doc() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_document_standalone(true)?;
    writer.write_start_element("catalog")?;
    writer.write_end_element()?;
    writer.into_string()
}
```

## write_end_document
[仕様を見る](../../docs/System.Xml/XmlWriter.md#write_end_document)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn auto_close_open_elements() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_document()?;
    writer.write_start_element("outer")?;
    writer.write_start_element("inner")?;
    // outer と inner が自動で閉じられる
    writer.write_end_document()?;
    writer.into_string()
}
```

## write_start_element
[仕様を見る](../../docs/System.Xml/XmlWriter.md#write_start_element)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn build_nested_elements() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_element("books")?;
    writer.write_start_element("book")?;
    writer.write_attribute_string("id", "b01")?;
    writer.write_end_element()?;
    writer.write_end_element()?;
    writer.into_string()
}
```

## write_start_element_ns
[仕様を見る](../../docs/System.Xml/XmlWriter.md#write_start_element_ns)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn build_namespaced_elements() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_element_ns(None, "envelope", "urn:example:env")?;
    writer.write_start_element_ns(Some("hdr"), "header", "urn:example:hdr")?;
    writer.write_end_element()?;
    // デフォルト名前空間を解除して無名前空間要素を書き出す
    writer.write_start_element_ns(None, "local", "")?;
    writer.write_end_element()?;
    writer.write_end_element()?;
    writer.into_string()
}
```

## write_attribute_string
[仕様を見る](../../docs/System.Xml/XmlWriter.md#write_attribute_string)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn write_escaped_attributes() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_element("entry")?;
    writer.write_attribute_string("key", "a&b")?;
    writer.write_attribute_string("memo", "1行目\n2行目\t\"引用\"")?;
    writer.write_end_element()?;
    writer.into_string()
}
```

## write_attribute_string_ns
[仕様を見る](../../docs/System.Xml/XmlWriter.md#write_attribute_string_ns)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XML_NS_URI, XmlResult, XmlWriter, XmlWriterSettings};

fn write_namespaced_attributes() -> XmlResult<String> {
    let settings = XmlWriterSettings::new()
        .with_indent(true)
        .with_new_line_on_attributes(true)
        .with_omit_xml_declaration(true);
    let mut writer = XmlWriter::create_for_string(settings)?;
    writer.write_start_element_ns(Some("x"), "root", "urn:x")?;
    writer.write_attribute_string_ns(Some("y"), "id", "urn:y", "42")?;
    writer.write_attribute_string_ns(Some("xml"), "lang", XML_NS_URI, "ja")?;
    writer.write_end_element()?;
    writer.into_string()
}
```

## write_end_element
[仕様を見る](../../docs/System.Xml/XmlWriter.md#write_end_element)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn close_with_short_empty_tag() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_element("item")?;
    writer.write_attribute_string("active", "true")?;
    // <item active="true" /> として短縮出力
    writer.write_end_element()?;
    writer.into_string()
}
```

## write_full_end_element
[仕様を見る](../../docs/System.Xml/XmlWriter.md#write_full_end_element)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn close_with_explicit_end_tag() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_element("script")?;
    writer.write_attribute_string("src", "app.js")?;
    // <script src="app.js"></script> として明示的に終了
    writer.write_full_end_element()?;
    writer.into_string()
}
```

## write_element_string
[仕様を見る](../../docs/System.Xml/XmlWriter.md#write_element_string)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn write_key_value_elements() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_element("user")?;
    writer.write_element_string("name", "太郎")?;
    writer.write_element_string("note", "")?; // <note />
    writer.write_end_element()?;
    writer.into_string()
}
```

## write_string
[仕様を見る](../../docs/System.Xml/XmlWriter.md#write_string)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn write_escaped_text() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_element("expr")?;
    writer.write_string("A & B < C > D\rE")?;
    writer.write_end_element()?;
    writer.into_string()
}
```

## write_cdata
[仕様を見る](../../docs/System.Xml/XmlWriter.md#write_cdata)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn write_cdata_section() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_element("template")?;
    writer.write_cdata("<tag attr=\"v\">&raw;</tag>")?;
    writer.write_end_element()?;
    writer.into_string()
}
```

## write_comment
[仕様を見る](../../docs/System.Xml/XmlWriter.md#write_comment)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn write_comment_node() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_document()?;
    writer.write_comment(" 生成日時・注意書き ")?;
    writer.write_start_element("root")?;
    writer.write_end_element()?;
    writer.into_string()
}
```

## write_processing_instruction
[仕様を見る](../../docs/System.Xml/XmlWriter.md#write_processing_instruction)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn write_stylesheet_pi() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_document()?;
    writer.write_processing_instruction(
        "xml-stylesheet",
        "type=\"text/xsl\" href=\"style.xsl\"",
    )?;
    writer.write_start_element("doc")?;
    writer.write_end_element()?;
    writer.into_string()
}
```

## write_doctype
[仕様を見る](../../docs/System.Xml/XmlWriter.md#write_doctype)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn write_doctype_declaration() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_document()?;
    writer.write_doctype("note", None, Some("note.dtd"), None)?;
    writer.write_element_string("note", "本文")?;
    writer.into_string()
}
```

## write_raw
[仕様を見る](../../docs/System.Xml/XmlWriter.md#write_raw)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn embed_trusted_xml_fragment() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_element("bundle")?;
    // 信頼できる事前検証済み XML のみ渡す
    writer.write_raw("<prevalidated id=\"1\">ok</prevalidated>")?;
    writer.write_end_element()?;
    writer.into_string()
}
```

## flush
[仕様を見る](../../docs/System.Xml/XmlWriter.md#flush)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn flush_open_start_tag() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_element_ns(Some("app"), "root", "urn:example:app")?;
    // 保留中の xmlns:app 宣言と '>' をこの時点で確定出力
    writer.flush()?;
    writer.write_string("内容")?;
    writer.into_string()
}
```

## into_string
[仕様を見る](../../docs/System.Xml/XmlWriter.md#into_string)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter};

fn finalize_as_string() -> XmlResult<String> {
    let mut writer = XmlWriter::new_string();
    writer.write_start_document()?;
    writer.write_element_string("status", "ok")?;
    writer.into_string()
}
```

## into_bytes
[仕様を見る](../../docs/System.Xml/XmlWriter.md#into_bytes)

```rust
use alloc::vec::Vec;
use dotrs::System::Xml::{XmlEncoding, XmlResult, XmlWriter, XmlWriterSettings};

fn finalize_as_shift_jis_bytes() -> XmlResult<Vec<u8>> {
    let settings = XmlWriterSettings::new().with_encoding(XmlEncoding::ShiftJis);
    let mut writer = XmlWriter::with_settings(settings);
    // XML 宣言の encoding 属性は "Shift_JIS" として自動整合される
    writer.write_start_document()?;
    writer.write_element_string("kanji", "漢字")?;
    writer.into_bytes()
}
```
