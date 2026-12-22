[サンプル集トップ](../../index.md) > [System.Xml](../index.md) > XmlEncoding ｜ [仕様リファレンスへ戻る](../../../docs/System.Xml/types/XmlEncoding.md)

# XmlEncoding コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["xml"]`、`dotrs::prelude` 非収録のため `dotrs::System::Xml::*` を明示インポート）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。

## xmlencoding_usage
[仕様を見る](../../../docs/System.Xml/types/XmlEncoding.md#バリアント一覧)

```rust
use alloc::vec::Vec;
use dotrs::System::Xml::{
    BomPolicy, SaveOptions, XDocument, XmlEncoding, XmlErrorKind, XmlReader, XmlReaderSettings,
    XmlResult, XmlWriter, XmlWriterSettings,
};

fn roundtrip_japanese_encodings() -> XmlResult<(bool, bool, bool)> {
    // 1. 既定値（Utf8・BOM なし）の確認
    let default_enc = XmlEncoding::default();
    let is_utf8 = default_enc == XmlEncoding::Utf8;

    // 2. Shift_JIS（CP932）で書き出し、自動判別で再読込（XML 宣言も自動整合）
    let mut writer = XmlWriter::with_settings(
        XmlWriterSettings::new().with_encoding(XmlEncoding::ShiftJis),
    );
    writer.write_start_document()?;
    writer.write_element_string("msg", "日本語テスト：東京・大阪㈱①")?;
    let sjis_bytes: Vec<u8> = writer.into_bytes()?;

    let doc = XDocument::load_bytes(&sjis_bytes)?;
    let decl_ok = doc
        .declaration()
        .and_then(|d| d.encoding.as_deref())
        == Some("Shift_JIS");

    // 3. UTF-16LE（BOM あり）で保存し、XmlReader の自動判別と BomPolicy::Reject を確認
    let u16_bytes = doc.to_xml_bytes(XmlEncoding::Utf16LeBom, SaveOptions::DisableFormatting)?;
    let reader = XmlReader::create_from_bytes(&u16_bytes)?;
    let detected_ok = reader.detected_encoding() == XmlEncoding::Utf16LeBom
        && reader.raw_bom() == b"\xFF\xFE";

    let rejected = XmlReader::create_from_bytes_with_settings(
        &u16_bytes,
        XmlReaderSettings::new().with_bom_policy(BomPolicy::Reject),
    );
    let bom_rejected = match rejected {
        Err(err) => err.kind() == XmlErrorKind::UnexpectedBom,
        Ok(_) => false,
    };

    Ok((is_utf8 && decl_ok, detected_ok, bom_rejected))
}
```

## header_name
[仕様を見る](../../../docs/System.Xml/types/XmlEncoding.md#header_name)

```rust
use dotrs::System::Xml::XmlEncoding;

fn header_name_example() -> [&'static str; 7] {
    const UTF8_NAME: &str = XmlEncoding::Utf8Bom.header_name();
    const UTF16_NAME: &str = XmlEncoding::Utf16BeBom.header_name();
    [
        UTF8_NAME,                       // "UTF-8"
        UTF16_NAME,                      // "UTF-16"
        XmlEncoding::Utf16Le.header_name(), // "UTF-16"
        XmlEncoding::ShiftJis.header_name(), // "Shift_JIS"
        XmlEncoding::EucJp.header_name(),    // "EUC-JP"
        XmlEncoding::Iso2022Jp.header_name(), // "ISO-2022-JP"
        XmlEncoding::Ascii.header_name(),    // "US-ASCII"
    ]
}
```

## from_label
[仕様を見る](../../../docs/System.Xml/types/XmlEncoding.md#from_label)

```rust
use dotrs::System::Xml::XmlEncoding;

fn from_label_example() -> (
    Option<XmlEncoding>,
    Option<XmlEncoding>,
    Option<XmlEncoding>,
    Option<XmlEncoding>,
) {
    let sjis = XmlEncoding::from_label("  Windows-31J\t"); // Some(XmlEncoding::ShiftJis)
    let u16be = XmlEncoding::from_label("utf-16be");       // Some(XmlEncoding::Utf16Be)
    let euc = XmlEncoding::from_label("CP51932");          // Some(XmlEncoding::EucJp)
    let unsupported = XmlEncoding::from_label("UTF-32");   // None
    (sjis, u16be, euc, unsupported)
}
```
