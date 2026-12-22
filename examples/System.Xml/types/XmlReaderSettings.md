[サンプル集トップ](../../index.md) > [System.Xml](../index.md) > XmlReaderSettings ｜ [仕様リファレンスへ戻る](../../../docs/System.Xml/types/XmlReaderSettings.md)

# XmlReaderSettings / ConformanceLevel / DtdPolicy / BomPolicy コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["xml"]`）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。

## xmlreadersettings_usage

[仕様を見る](../../../docs/System.Xml/types/XmlReaderSettings.md#xmlreadersettings-フィールド9-件)

公開フィールドの直接確認・更新と `Default` による構築、および `const` コンテキストでの設定構築例です。

```rust
use dotrs::System::Xml::{
    BomPolicy, ConformanceLevel, DtdPolicy, XmlQuota, XmlReader, XmlReaderSettings, XmlResult,
};

const STRICT_SETTINGS: XmlReaderSettings = XmlReaderSettings::new()
    .with_bom_policy(BomPolicy::Reject)
    .with_ignore_comments(true);

fn customize_fields() -> XmlResult<bool> {
    let mut settings = XmlReaderSettings::default();
    let mut quota = XmlQuota::new();
    quota.max_depth = 16;
    settings.conformance_level = ConformanceLevel::Document;
    settings.dtd_policy = DtdPolicy::Prohibit;
    settings.ignore_whitespace = true;
    settings.quota = quota;

    let _same = settings == STRICT_SETTINGS;
    let mut reader = XmlReader::create_from_str_with_settings("<r><a/></r>", settings)?;
    reader.read() // Ok(true)
}
```

## conformancelevel_usage

[仕様を見る](../../../docs/System.Xml/types/XmlReaderSettings.md#conformancelevel-バリアント3-件)

`Document` と `Fragment` / `Auto` の違い（複数トップレベル要素・テキストの扱い）を確認する例です。

```rust
use dotrs::System::Xml::{
    ConformanceLevel, XmlErrorKind, XmlReader, XmlReaderSettings, XmlResult,
};

fn compare_conformance_levels() -> XmlResult<(bool, usize)> {
    let frag = "<a/><b/>テキスト";

    let doc_settings = XmlReaderSettings::new().with_conformance_level(ConformanceLevel::Document);
    let mut doc_reader = XmlReader::create_from_str_with_settings(frag, doc_settings)?;
    let mut rejected_multi_root = false;
    loop {
        match doc_reader.read() {
            Ok(true) => {}
            Ok(false) => break,
            Err(err) => {
                rejected_multi_root = err.kind() == XmlErrorKind::MultipleRootElements;
                break;
            }
        }
    }

    let frag_settings =
        XmlReaderSettings::new().with_conformance_level(ConformanceLevel::Fragment);
    let mut frag_reader = XmlReader::create_from_str_with_settings(frag, frag_settings)?;
    let mut count = 0usize;
    while frag_reader.read()? {
        count = count.saturating_add(1);
    }

    let _auto_variant = ConformanceLevel::Auto;
    Ok((rejected_multi_root, count)) // (true, 3)
}
```

## dtdpolicy_usage

[仕様を見る](../../../docs/System.Xml/types/XmlReaderSettings.md#dtdpolicy-バリアント3-件)

`Prohibit`（既定）・`Ignore`・`AllowInternalEntities` の 3 方針と XXE 遮断挙動の比較例です。

```rust
use alloc::string::String;
use dotrs::System::Xml::{DtdPolicy, XmlErrorKind, XmlNodeType, XmlReader, XmlReaderSettings};

fn check_dtd_policies() -> (bool, bool, String, bool) {
    let with_ent = "<!DOCTYPE r [<!ENTITY hi \"こんにちは\">]><r>&hi;</r>";

    // Prohibit: <!DOCTYPE を即時拒否
    let mut r_prohibit = XmlReader::create_from_str(with_ent);
    let prohibited = match r_prohibit.as_mut() {
        Ok(r) => match r.read() {
            Err(e) => e.kind() == XmlErrorKind::DtdProhibited,
            Ok(_) => false,
        },
        Err(_) => false,
    };

    // Ignore: DOCTYPE を外部通信なしで読み飛ばす（実体未登録のため &hi; は UndefinedEntity）
    let ignore_s = XmlReaderSettings::new().with_dtd_policy(DtdPolicy::Ignore);
    let mut r_ignore = XmlReader::create_from_str_with_settings(with_ent, ignore_s);
    let mut ignore_undef = false;
    if let Ok(r) = r_ignore.as_mut() {
        loop {
            match r.read() {
                Ok(true) => {}
                Ok(false) => break,
                Err(e) => {
                    ignore_undef = e.kind() == XmlErrorKind::UndefinedEntity;
                    break;
                }
            }
        }
    }

    // AllowInternalEntities: 内部一般実体のみ展開
    let allow_s = XmlReaderSettings::new().with_dtd_policy(DtdPolicy::AllowInternalEntities);
    let mut greeting = String::new();
    if let Ok(mut r) = XmlReader::create_from_str_with_settings(with_ent, allow_s.clone()) {
        while let Ok(true) = r.read() {
            if r.node_type() == XmlNodeType::Text {
                greeting.push_str(r.value());
            }
        }
    }

    // AllowInternalEntities でも外部 SYSTEM 実体は即時拒否
    let xxe = "<!DOCTYPE r [<!ENTITY x SYSTEM \"http://example.invalid/x\">]><r>&x;</r>";
    let mut xxe_blocked = false;
    if let Ok(mut r) = XmlReader::create_from_str_with_settings(xxe, allow_s) {
        if let Err(e) = r.read() {
            xxe_blocked = e.kind() == XmlErrorKind::ExternalEntityProhibited;
        }
    }

    (prohibited, ignore_undef, greeting, xxe_blocked) // (true, true, "こんにちは", true)
}
```

## bompolicy_usage

[仕様を見る](../../../docs/System.Xml/types/XmlReaderSettings.md#bompolicy-バリアント2-件)

`BomPolicy::AutoSkip` と `BomPolicy::Reject` の挙動差を確認する例です。

```rust
use alloc::vec::Vec;
use dotrs::System::Xml::{BomPolicy, XmlEncoding, XmlErrorKind, XmlReader, XmlReaderSettings};

fn check_bom_policies() -> (bool, bool) {
    let mut data = Vec::from(b"\xEF\xBB\xBF".as_slice());
    data.extend_from_slice(b"<root/>");

    let skipped = match XmlReader::create_from_bytes_with_settings(
        &data,
        XmlReaderSettings::new().with_bom_policy(BomPolicy::AutoSkip),
    ) {
        Ok(r) => r.detected_encoding() == XmlEncoding::Utf8Bom && r.raw_bom() == b"\xEF\xBB\xBF",
        Err(_) => false,
    };

    let rejected = match XmlReader::create_from_bytes_with_settings(
        &data,
        XmlReaderSettings::new().with_bom_policy(BomPolicy::Reject),
    ) {
        Err(e) => e.kind() == XmlErrorKind::UnexpectedBom,
        Ok(_) => false,
    };

    (skipped, rejected) // (true, true)
}
```

## xmlreadersettings_new

[仕様を見る](../../../docs/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_new)

```rust
use dotrs::System::Xml::{BomPolicy, ConformanceLevel, DtdPolicy, XmlReaderSettings};

const DEFAULT_CFG: XmlReaderSettings = XmlReaderSettings::new();

fn verify_defaults() -> bool {
    DEFAULT_CFG.conformance_level == ConformanceLevel::Document
        && DEFAULT_CFG.dtd_policy == DtdPolicy::Prohibit
        && DEFAULT_CFG.bom_policy == BomPolicy::AutoSkip
        && DEFAULT_CFG.check_characters
        && DEFAULT_CFG.process_namespaces
        && !DEFAULT_CFG.ignore_whitespace
}
```

## xmlreadersettings_with_conformance_level

[仕様を見る](../../../docs/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_conformance_level)

```rust
use dotrs::System::Xml::{ConformanceLevel, XmlReader, XmlReaderSettings, XmlResult};

fn parse_fragment() -> XmlResult<usize> {
    const CFG: XmlReaderSettings =
        XmlReaderSettings::new().with_conformance_level(ConformanceLevel::Fragment);
    let mut reader = XmlReader::create_from_str_with_settings("<x/><y/>", CFG)?;
    let mut count = 0usize;
    while reader.read()? {
        count = count.saturating_add(1);
    }
    Ok(count) // 2
}
```

## xmlreadersettings_with_dtd_policy

[仕様を見る](../../../docs/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_dtd_policy)

```rust
use dotrs::System::Xml::{DtdPolicy, XmlNodeType, XmlReader, XmlReaderSettings, XmlResult};

fn read_with_ignore_dtd() -> XmlResult<bool> {
    let settings = XmlReaderSettings::new().with_dtd_policy(DtdPolicy::Ignore);
    let xml = "<!DOCTYPE root [<!ENTITY unused \"x\">]><root>safe</root>";
    let mut reader = XmlReader::create_from_str_with_settings(xml, settings)?;
    let mut saw_doctype = false;
    while reader.read()? {
        if reader.node_type() == XmlNodeType::DocumentType {
            saw_doctype = true;
        }
    }
    Ok(!saw_doctype) // true
}
```

## xmlreadersettings_with_bom_policy

[仕様を見る](../../../docs/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_bom_policy)

```rust
use dotrs::System::Xml::{BomPolicy, XmlErrorKind, XmlReader, XmlReaderSettings};

fn reject_str_bom() -> bool {
    let settings = XmlReaderSettings::new().with_bom_policy(BomPolicy::Reject);
    match XmlReader::create_from_str_with_settings("\u{FEFF}<root/>", settings) {
        Err(err) => err.kind() == XmlErrorKind::UnexpectedBom,
        Ok(_) => false,
    }
}
```

## xmlreadersettings_with_check_characters

[仕様を見る](../../../docs/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_check_characters)

```rust
use dotrs::System::Xml::{XmlErrorKind, XmlReader, XmlReaderSettings, XmlResult};

fn check_character_flag() -> XmlResult<(bool, bool)> {
    // check_characters = false でも数値文字参照 &#x0; は拒否される
    let settings = XmlReaderSettings::new().with_check_characters(false);
    let mut reader = XmlReader::create_from_str_with_settings("<r>&#x0;</r>", settings.clone())?;
    let mut char_ref_rejected = false;
    loop {
        match reader.read() {
            Ok(true) => {}
            Ok(false) => break,
            Err(err) => {
                char_ref_rejected = err.kind() == XmlErrorKind::InvalidCharacter;
                break;
            }
        }
    }

    let mut raw_reader = XmlReader::create_from_str_with_settings("<r>a\x08b</r>", settings)?;
    let mut raw_allowed = true;
    loop {
        match raw_reader.read() {
            Ok(true) => {}
            Ok(false) => break,
            Err(_) => {
                raw_allowed = false;
                break;
            }
        }
    }
    Ok((char_ref_rejected, raw_allowed)) // (true, true)
}
```

## xmlreadersettings_with_ignore_whitespace

[仕様を見る](../../../docs/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_ignore_whitespace)

```rust
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlReaderSettings, XmlResult};

fn skip_insignificant_whitespace() -> XmlResult<usize> {
    let settings = XmlReaderSettings::new().with_ignore_whitespace(true);
    let mut reader = XmlReader::create_from_str_with_settings("<r>\n  <a/>\n</r>", settings)?;
    let mut ws_nodes = 0usize;
    while reader.read()? {
        if reader.node_type() == XmlNodeType::Whitespace {
            ws_nodes = ws_nodes.saturating_add(1);
        }
    }
    Ok(ws_nodes) // 0
}
```

## xmlreadersettings_with_ignore_comments

[仕様を見る](../../../docs/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_ignore_comments)

```rust
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlReaderSettings, XmlResult};

fn skip_comments() -> XmlResult<usize> {
    let settings = XmlReaderSettings::new().with_ignore_comments(true);
    let mut reader = XmlReader::create_from_str_with_settings("<!-- c --><r/>", settings)?;
    let mut comments = 0usize;
    while reader.read()? {
        if reader.node_type() == XmlNodeType::Comment {
            comments = comments.saturating_add(1);
        }
    }
    Ok(comments) // 0
}
```

## xmlreadersettings_with_ignore_processing_instructions

[仕様を見る](../../../docs/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_ignore_processing_instructions)

```rust
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlReaderSettings, XmlResult};

fn skip_processing_instructions() -> XmlResult<(usize, bool)> {
    let settings = XmlReaderSettings::new().with_ignore_processing_instructions(true);
    let xml = "<?xml version=\"1.0\"?><?app mode=\"dev\"?><r/>";
    let mut reader = XmlReader::create_from_str_with_settings(xml, settings)?;
    let mut pi_count = 0usize;
    let mut saw_decl = false;
    while reader.read()? {
        match reader.node_type() {
            XmlNodeType::ProcessingInstruction => pi_count = pi_count.saturating_add(1),
            XmlNodeType::XmlDeclaration => saw_decl = true,
            _ => {}
        }
    }
    Ok((pi_count, saw_decl)) // (0, true)
}
```

## xmlreadersettings_with_process_namespaces

[仕様を見る](../../../docs/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_process_namespaces)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XmlNodeType, XmlReader, XmlReaderSettings, XmlResult};

fn disable_namespace_processing() -> XmlResult<(String, String, bool)> {
    let settings = XmlReaderSettings::new().with_process_namespaces(false);
    let mut reader = XmlReader::create_from_str_with_settings("<p:item/>", settings)?;
    let mut out = (String::new(), String::new(), false);
    if reader.read()? && reader.node_type() == XmlNodeType::Element {
        out = (
            String::from(reader.local_name()),
            String::from(reader.prefix()),
            reader.namespace_uri().is_empty(),
        );
    }
    Ok(out) // ("p:item", "", true)
}
```

## xmlreadersettings_with_quota

[仕様を見る](../../../docs/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_quota)

```rust
use dotrs::System::Xml::{XmlErrorKind, XmlQuota, XmlReader, XmlReaderSettings};

fn enforce_depth_quota() -> bool {
    let mut quota = XmlQuota::new();
    quota.max_depth = 2;
    let settings = XmlReaderSettings::new().with_quota(quota);
    let mut reader = match XmlReader::create_from_str_with_settings("<a><b><c/></b></a>", settings) {
        Ok(r) => r,
        Err(_) => return false,
    };
    loop {
        match reader.read() {
            Ok(true) => {}
            Ok(false) => return false,
            Err(err) => return err.kind() == XmlErrorKind::QuotaExceeded,
        }
    }
}
```
