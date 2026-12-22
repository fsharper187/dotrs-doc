[サンプル集トップ](../index.md) > [System.Xml](./index.md) > XmlIoAndConvert ｜ [仕様リファレンスへ戻る](../../docs/System.Xml/XmlIoAndConvert.md)

# XmlIoAndConvert コード例

本ページのサンプルはすべて `#![no_std]` + `alloc` 環境・`dotrs` の Cargo Feature `xml` 有効（`default` / `offline` に含まれ、`encoding`・`fs` も自動で有効化されます）を前提としています。`dotrs::System::Xml` の関数群は `dotrs::prelude` に収録されていないため明示的にインポートします。

## from_xml_str

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#from_xml_str)

```rust
use alloc::string::String;
use dotrs::System::Xml::{
    FromXml, XElement, XmlElementDecoder, XmlErrorKind, XmlResult, from_xml_str,
};

struct Endpoint {
    host: String,
    port: u16,
}

impl FromXml for Endpoint {
    fn from_xml_element(element: &XElement) -> XmlResult<Self> {
        let mut dec = XmlElementDecoder::from_element(element);
        let host = dec.require_child::<String>("host")?;
        let port = dec.require_child::<u16>("port")?;
        dec.finish_strict()?;
        Ok(Self { host, port })
    }
}

fn from_xml_str_example() -> XmlResult<(Endpoint, bool)> {
    let ep: Endpoint = from_xml_str("<endpoint><host>example.com</host><port>443</port></endpoint>")?;
    let bad = from_xml_str::<Endpoint>("<endpoint><host>example.com</host><port>99999</port></endpoint>")
        .is_err_and(|e| e.kind() == XmlErrorKind::ValueOutOfRange && e.path() == Some("/endpoint/port"));
    Ok((ep, bad))
}
```

## to_xml_string

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#to_xml_string)

```rust
use alloc::string::String;
use dotrs::System::Xml::{ToXml, XElement, XName, XmlResult, to_xml_string};

struct Endpoint {
    host: String,
    port: u16,
}

impl ToXml for Endpoint {
    fn to_xml_element(&self, name: XName) -> XElement {
        let mut root = XElement::new(name);
        root.add_element(self.host.to_xml_element(XName::local("host")));
        root.add_element(self.port.to_xml_element(XName::local("port")));
        root
    }
}

fn to_xml_string_example() -> XmlResult<String> {
    let ep = Endpoint {
        host: String::from("example.com"),
        port: 443,
    };
    to_xml_string("endpoint", &ep)
}
```

## read_from

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#read_from)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::IO::Cursor;
use dotrs::System::Xml::{XElement, XmlResult, read_from};

fn read_from_example() -> XmlResult<Option<String>> {
    let raw = Vec::from(b"<cfg><v>42</v></cfg>".as_slice());
    let mut cursor = Cursor::new(raw);
    let doc = read_from(&mut cursor)?;
    Ok(doc.root().map(XElement::value))
}
```

## read_from_with_settings

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#read_from_with_settings)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Cursor;
use dotrs::System::Xml::{
    DtdPolicy, XmlErrorKind, XmlReaderSettings, XmlResult, read_from_with_settings,
};

fn read_from_with_settings_example() -> XmlResult<(bool, bool)> {
    let mut settings = XmlReaderSettings::new().with_dtd_policy(DtdPolicy::Ignore);
    settings.quota.max_characters_in_document = 16;

    let small = Vec::from(b"<ok>1</ok>".as_slice());
    let mut small_cur = Cursor::new(small);
    let ok = read_from_with_settings(&mut small_cur, &settings).is_ok();

    let oversized: Vec<u8> = core::iter::repeat_n(b'a', 128).collect();
    let mut big_cur = Cursor::new(oversized);
    let rejected = read_from_with_settings(&mut big_cur, &settings)
        .is_err_and(|e| e.kind() == XmlErrorKind::QuotaExceeded);
    Ok((ok, rejected))
}
```

## read_lossless_from

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#read_lossless_from)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::IO::Cursor;
use dotrs::System::Xml::{XmlResult, read_lossless_from};

fn read_lossless_from_example() -> XmlResult<String> {
    let raw = Vec::from(b"<cfg>\n  <v>1</v>\n</cfg>\n".as_slice());
    let mut cursor = Cursor::new(raw);
    let doc = read_lossless_from(&mut cursor)?;
    doc.to_lossless_string()
}
```

## write_to

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#write_to)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Cursor;
use dotrs::System::Xml::{XDocument, XmlResult, write_to};

fn write_to_example() -> XmlResult<Vec<u8>> {
    let doc = XDocument::parse("<cfg><v>1</v></cfg>")?;
    let mut cursor = Cursor::new(Vec::new());
    write_to(&mut cursor, &doc)?;
    Ok(cursor.into_inner())
}
```

## write_to_with_options

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#write_to_with_options)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Cursor;
use dotrs::System::Xml::{SaveOptions, XDocument, XmlEncoding, XmlResult, write_to_with_options};

fn write_to_with_options_example() -> XmlResult<Vec<u8>> {
    let doc = XDocument::parse("<cfg><v>日本語</v></cfg>")?;
    let mut cursor = Cursor::new(Vec::new());
    // 引数順は (writer, doc, options, encoding)
    write_to_with_options(
        &mut cursor,
        &doc,
        SaveOptions::DisableFormatting,
        XmlEncoding::Utf8Bom,
    )?;
    Ok(cursor.into_inner())
}
```

## write_lossless_to

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#write_lossless_to)

```rust
use alloc::vec::Vec;
use dotrs::System::IO::Cursor;
use dotrs::System::Xml::{XDocument, XmlErrorKind, XmlResult, write_lossless_to};

fn write_lossless_to_example() -> XmlResult<(Vec<u8>, bool)> {
    let lossless_doc = XDocument::parse_lossless("<cfg>\n  <v>1</v>\n</cfg>\n")?;
    let mut out = Cursor::new(Vec::new());
    write_lossless_to(&mut out, &lossless_doc)?;

    let normal_doc = XDocument::parse("<cfg><v>1</v></cfg>")?;
    let mut err_cur = Cursor::new(Vec::new());
    let rejected = write_lossless_to(&mut err_cur, &normal_doc)
        .is_err_and(|e| e.kind() == XmlErrorKind::InvalidOperation);
    Ok((out.into_inner(), rejected))
}
```

## load_file

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#load_file)

```rust
use alloc::string::String;
use dotrs::System::IO::TempDirectory;
use dotrs::System::Xml::{XDocument, XElement, XmlResult, load_file, save_file};

fn load_file_example() -> XmlResult<Option<String>> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("sample.xml");
    let doc = XDocument::parse("<cfg><v>ok</v></cfg>")?;
    save_file(&path, &doc)?;
    let loaded = load_file(&path)?;
    Ok(loaded.root().map(XElement::value))
}
```

## load_file_with_settings

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#load_file_with_settings)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Xml::{
    DtdPolicy, XDocument, XmlReaderSettings, XmlResult, load_file_with_settings, save_file,
};

fn load_file_with_settings_example() -> XmlResult<bool> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("with_settings.xml");
    let doc = XDocument::parse("<cfg><!-- memo --><v>1</v></cfg>")?;
    save_file(&path, &doc)?;

    let mut settings = XmlReaderSettings::new()
        .with_dtd_policy(DtdPolicy::Ignore)
        .with_ignore_comments(true);
    settings.quota.max_characters_in_document = 1024;
    let loaded = load_file_with_settings(&path, &settings)?;
    Ok(loaded.root().is_some())
}
```

## load_file_lossless

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#load_file_lossless)

```rust
use alloc::string::String;
use dotrs::System::IO::TempDirectory;
use dotrs::System::Xml::{XDocument, XmlResult, load_file_lossless, save_file_lossless};

fn load_file_lossless_example() -> XmlResult<String> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("lossless.xml");
    let doc = XDocument::parse_lossless("<cfg>\n  <v>1</v>\n</cfg>\n")?;
    save_file_lossless(&path, &doc)?;
    let loaded = load_file_lossless(&path)?;
    loaded.to_lossless_string()
}
```

## save_file

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#save_file)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Xml::{XDocument, XmlResult, save_file};

fn save_file_example() -> XmlResult<()> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("out.xml");
    let doc = XDocument::parse("<cfg><v>1</v></cfg>")?;
    save_file(&path, &doc)
}
```

## save_file_with_options

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#save_file_with_options)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Xml::{SaveOptions, XDocument, XmlResult, save_file_with_options};

fn save_file_with_options_example() -> XmlResult<()> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("compact.xml");
    let doc = XDocument::parse("<cfg><v>1</v></cfg>")?;
    save_file_with_options(&path, &doc, SaveOptions::DisableFormatting)
}
```

## save_file_with_encoding

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#save_file_with_encoding)

```rust
use dotrs::System::IO::TempDirectory;
use dotrs::System::Xml::{
    SaveOptions, XDocument, XmlEncoding, XmlResult, load_file, save_file_with_encoding,
};

fn save_file_with_encoding_example() -> XmlResult<bool> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("sjis.xml");
    let doc = XDocument::parse("<cfg><msg>日本語</msg></cfg>")?;
    // 引数順は (path, doc, encoding, options)
    save_file_with_encoding(&path, &doc, XmlEncoding::ShiftJis, SaveOptions::None)?;
    let reloaded = load_file(&path)?;
    Ok(reloaded.root().is_some())
}
```

## save_atomic_file

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#save_atomic_file)

```rust
use alloc::string::String;
use dotrs::System::IO::TempDirectory;
use dotrs::System::Xml::{XDocument, XElement, XmlResult, load_file, save_atomic_file};

fn save_atomic_file_example() -> XmlResult<Option<String>> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("atomic.xml");
    let doc = XDocument::parse("<cfg><v>1</v></cfg>")?;
    save_atomic_file(&path, &doc)?;
    let loaded = load_file(&path)?;
    Ok(loaded.root().map(XElement::value))
}
```

## save_file_lossless

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#save_file_lossless)

```rust
use alloc::string::String;
use dotrs::System::IO::TempDirectory;
use dotrs::System::Xml::{XDocument, XmlResult, load_file_lossless, save_file_lossless};

fn save_file_lossless_example() -> XmlResult<String> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("keep.xml");
    let doc = XDocument::parse_lossless("<cfg>\n  <v>1</v>\n</cfg>\n")?;
    save_file_lossless(&path, &doc)?;
    load_file_lossless(&path)?.to_lossless_string()
}
```

## save_atomic_file_lossless

[仕様を見る](../../docs/System.Xml/XmlIoAndConvert.md#save_atomic_file_lossless)

```rust
use alloc::string::String;
use dotrs::System::IO::TempDirectory;
use dotrs::System::Xml::{XDocument, XmlResult, load_file_lossless, save_atomic_file_lossless};

fn save_atomic_file_lossless_example() -> XmlResult<String> {
    let tmp = TempDirectory::create()?;
    let path = tmp.path().join("keep_atomic.xml");
    let doc = XDocument::parse_lossless("<cfg>\n  <v>1</v>\n</cfg>\n")?;
    save_atomic_file_lossless(&path, &doc)?;
    load_file_lossless(&path)?.to_lossless_string()
}
```
