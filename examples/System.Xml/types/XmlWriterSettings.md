[サンプル集トップ](../../index.md) > [System.Xml](../index.md) > XmlWriterSettings ｜ [仕様リファレンスへ戻る](../../../docs/System.Xml/types/XmlWriterSettings.md)

# XmlWriterSettings / SaveOptions コード例

`XmlWriterSettings`（全 10 メソッド）および `SaveOptions`（全 3 バリアント）の `#![no_std]` + `alloc` 対応・Panic-Free コード例です（Cargo Feature: `xml`）。

## xmlwritersettings_new
[仕様を見る](../../../docs/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_new)

```rust
use dotrs::System::Xml::{XmlWriter, XmlWriterSettings};

fn make_default_writer() -> XmlWriter {
    let settings = XmlWriterSettings::new();
    XmlWriter::with_settings(settings)
}
```

## xmlwritersettings_with_indent
[仕様を見る](../../../docs/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_indent)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter, XmlWriterSettings};

fn format_with_indent() -> XmlResult<String> {
    let settings = XmlWriterSettings::new().with_indent(true);
    let mut writer = XmlWriter::create_for_string(settings)?;
    writer.write_start_element("root")?;
    writer.write_element_string("child", "value")?;
    writer.into_string()
}
```

## xmlwritersettings_with_indent_chars
[仕様を見る](../../../docs/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_indent_chars)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter, XmlWriterSettings};

fn format_with_four_spaces() -> XmlResult<String> {
    let settings = XmlWriterSettings::new()
        .with_indent(true)
        .with_indent_chars("    ");
    let mut writer = XmlWriter::create_for_string(settings)?;
    writer.write_start_element("root")?;
    writer.write_element_string("item", "1")?;
    writer.into_string()
}
```

## xmlwritersettings_with_new_line_chars
[仕様を見る](../../../docs/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_new_line_chars)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter, XmlWriterSettings};

fn format_with_crlf() -> XmlResult<String> {
    let settings = XmlWriterSettings::new()
        .with_indent(true)
        .with_new_line_chars("\r\n");
    let mut writer = XmlWriter::create_for_string(settings)?;
    writer.write_start_document()?;
    writer.write_start_element("root")?;
    writer.write_element_string("line", "CRLF出力")?;
    writer.into_string()
}
```

## xmlwritersettings_with_omit_xml_declaration
[仕様を見る](../../../docs/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_omit_xml_declaration)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter, XmlWriterSettings};

fn emit_without_xml_decl() -> XmlResult<String> {
    let settings = XmlWriterSettings::new().with_omit_xml_declaration(true);
    let mut writer = XmlWriter::with_settings(settings);
    // 設定により <?xml ...?> は出力されない
    writer.write_start_document()?;
    writer.write_element_string("item", "本文")?;
    writer.into_string()
}
```

## xmlwritersettings_with_encoding
[仕様を見る](../../../docs/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_encoding)

```rust
use alloc::vec::Vec;
use dotrs::System::Xml::{XmlEncoding, XmlResult, XmlWriter, XmlWriterSettings};

fn encode_as_euc_jp() -> XmlResult<Vec<u8>> {
    let settings = XmlWriterSettings::new().with_encoding(XmlEncoding::EucJp);
    let mut writer = XmlWriter::with_settings(settings);
    writer.write_start_document()?;
    writer.write_element_string("msg", "日本語")?;
    writer.into_bytes()
}
```

## xmlwritersettings_with_write_utf8_bom
[仕様を見る](../../../docs/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_write_utf8_bom)

```rust
use alloc::vec::Vec;
use dotrs::System::Xml::{XmlEncoding, XmlResult, XmlWriter, XmlWriterSettings};

fn encode_utf8_with_bom() -> XmlResult<Vec<u8>> {
    let settings = XmlWriterSettings::new()
        .with_encoding(XmlEncoding::Utf8)
        .with_write_utf8_bom(true);
    let mut writer = XmlWriter::with_settings(settings);
    writer.write_start_document()?;
    writer.write_element_string("title", "BOM付きUTF-8")?;
    writer.into_bytes()
}
```

## xmlwritersettings_with_conformance_level
[仕様を見る](../../../docs/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_conformance_level)

```rust
use alloc::string::String;
use dotrs::System::Xml::{ConformanceLevel, XmlResult, XmlWriter, XmlWriterSettings};

fn write_xml_fragment() -> XmlResult<String> {
    let settings = XmlWriterSettings::new()
        .with_conformance_level(ConformanceLevel::Fragment)
        .with_omit_xml_declaration(true);
    let mut writer = XmlWriter::with_settings(settings);
    writer.write_element_string("a", "1")?;
    writer.write_element_string("b", "2")?;
    writer.write_string("フラグメント末尾テキスト")?;
    writer.into_string()
}
```

## xmlwritersettings_with_new_line_on_attributes
[仕様を見る](../../../docs/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_new_line_on_attributes)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter, XmlWriterSettings};

fn wrap_attributes_per_line() -> XmlResult<String> {
    let settings = XmlWriterSettings::new()
        .with_indent(true)
        .with_new_line_on_attributes(true)
        .with_omit_xml_declaration(true);
    let mut writer = XmlWriter::create_for_string(settings)?;
    writer.write_start_element("server")?;
    writer.write_attribute_string("host", "localhost")?;
    writer.write_attribute_string("port", "8080")?;
    writer.write_end_element()?;
    writer.into_string()
}
```

## xmlwritersettings_with_check_characters
[仕様を見る](../../../docs/System.Xml/types/XmlWriterSettings.md#xmlwritersettings_with_check_characters)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlResult, XmlWriter, XmlWriterSettings};

fn build_with_strict_char_check() -> XmlResult<String> {
    let settings = XmlWriterSettings::new().with_check_characters(true);
    let mut writer = XmlWriter::create_for_string(settings)?;
    writer.write_element_string("data", "正常なテキスト")?;
    writer.into_string()
}
```

## saveoptions_usage
[仕様を見る](../../../docs/System.Xml/types/XmlWriterSettings.md#saveoptions_usage)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::Xml::{SaveOptions, XDocument, XmlEncoding, XmlResult};

fn describe_save_option(opt: SaveOptions) -> &'static str {
    match opt {
        SaveOptions::None => "インデント整形あり（重複 xmlns 抑制）",
        SaveOptions::DisableFormatting => "コンパクト出力（重複 xmlns 抑制）",
        SaveOptions::OmitDuplicateNamespaces => "インデント整形＋重複 xmlns 抑制（明示指定）",
    }
}

fn serialize_with_all_options(xml: &str) -> XmlResult<(String, String, Vec<u8>)> {
    let doc = XDocument::parse(xml)?;
    let pretty = doc.to_xml_string_with_options(SaveOptions::None)?;
    let compact = doc.to_xml_string_with_options(SaveOptions::DisableFormatting)?;
    let dedup_utf8_bom = doc.to_xml_bytes(
        XmlEncoding::Utf8Bom,
        SaveOptions::OmitDuplicateNamespaces,
    )?;
    let _ = describe_save_option(SaveOptions::OmitDuplicateNamespaces);
    Ok((pretty, compact, dedup_utf8_bom))
}
```
