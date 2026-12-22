[サンプル集トップ](../index.md) > [System.Xml](./index.md) > XName ｜ [仕様リファレンスへ戻る](../../docs/System.Xml/XName.md)

# XName / XNamespace コード例

`XNamespace`（全 7 メソッド）、`XName`（全 7 メソッド）、公開定数 2 件（`XML_NS_URI`, `XMLNS_URI`）、および各実装トレイトのサンプル集です。すべての例は `#![no_std]` + `alloc`（`dotrs` の `features = ["xml"]`）前提で、パニック誘発や直接添字・範囲スライスを使用しません。

## constants_usage
[仕様を見る](../../docs/System.Xml/XName.md#モジュール直下公開定数)

```rust
use dotrs::System::Xml::{XML_NS_URI, XMLNS_URI, XNamespace};

fn constants_example() -> (bool, bool) {
    let xml_ok = XNamespace::xml().as_str() == XML_NS_URI;
    let xmlns_ok = XNamespace::xmlns().as_str() == XMLNS_URI;
    (xml_ok, xmlns_ok)
}
```

## xnamespace_none
[仕様を見る](../../docs/System.Xml/XName.md#xnamespace_none)

```rust
use dotrs::System::Xml::XNamespace;

const EMPTY_NS: XNamespace = XNamespace::none();

fn xnamespace_none_example() -> bool {
    EMPTY_NS.is_empty() && EMPTY_NS.as_str().is_empty()
}
```

## xnamespace_xml
[仕様を見る](../../docs/System.Xml/XName.md#xnamespace_xml)

```rust
use dotrs::System::Xml::{XML_NS_URI, XNamespace};

fn xnamespace_xml_example() -> bool {
    let ns = XNamespace::xml();
    let lang = ns.get_name("lang");
    ns.as_str() == XML_NS_URI && lang.local_name() == "lang"
}
```

## xnamespace_xmlns
[仕様を見る](../../docs/System.Xml/XName.md#xnamespace_xmlns)

```rust
use dotrs::System::Xml::{XMLNS_URI, XNamespace};

fn xnamespace_xmlns_example() -> bool {
    let ns = XNamespace::xmlns();
    ns.as_str() == XMLNS_URI && !ns.is_empty()
}
```

## xnamespace_new
[仕様を見る](../../docs/System.Xml/XName.md#xnamespace_new)

```rust
use alloc::string::String;
use dotrs::System::Xml::XNamespace;

fn xnamespace_new_example() -> (XNamespace, XNamespace) {
    let from_str = XNamespace::new("http://example.com/ns");
    let from_string = XNamespace::new(String::from("urn:app:v1"));
    (from_str, from_string)
}
```

## xnamespace_as_str
[仕様を見る](../../docs/System.Xml/XName.md#xnamespace_as_str)

```rust
use dotrs::System::Xml::XNamespace;

fn xnamespace_as_str_example() -> bool {
    let ns = XNamespace::new("urn:example");
    ns.as_str() == "urn:example"
}
```

## xnamespace_is_empty
[仕様を見る](../../docs/System.Xml/XName.md#xnamespace_is_empty)

```rust
use dotrs::System::Xml::XNamespace;

fn xnamespace_is_empty_example() -> (bool, bool) {
    let none = XNamespace::new("");
    let some = XNamespace::new("urn:x");
    (none.is_empty(), !some.is_empty())
}
```

## xnamespace_get_name
[仕様を見る](../../docs/System.Xml/XName.md#xnamespace_get_name)

```rust
use dotrs::System::Xml::XNamespace;

fn xnamespace_get_name_example() -> bool {
    let ns = XNamespace::new("http://example.com/ns");
    let name = ns.get_name("item");
    name.namespace_name() == "http://example.com/ns" && name.local_name() == "item"
}
```

## xnamespace_trait_usage
[仕様を見る](../../docs/System.Xml/XName.md#xnamespace-の実装トレイト)

```rust
use alloc::collections::BTreeSet;
use alloc::format;
use alloc::string::String;
use dotrs::System::Xml::XNamespace;

fn xnamespace_trait_usage_example() -> bool {
    let default_ns = XNamespace::default();
    let ns_a = XNamespace::from("urn:a");
    let ns_b = XNamespace::from(String::from("urn:b"));
    let cloned = ns_a.clone();

    let mut set = BTreeSet::new();
    let _ = set.insert(ns_b);
    let _ = set.insert(ns_a.clone());
    let _ = set.insert(cloned);

    default_ns.is_empty()
        && format!("{ns_a}") == "urn:a"
        && set.len() == 2
}
```

## xname_new
[仕様を見る](../../docs/System.Xml/XName.md#xname_new)

```rust
use dotrs::System::Xml::{XName, XNamespace};

fn xname_new_example() -> bool {
    let ns = XNamespace::new("urn:orders");
    let name = XName::new(ns.clone(), "order");
    name == ns.get_name("order")
}
```

## xname_local
[仕様を見る](../../docs/System.Xml/XName.md#xname_local)

```rust
use dotrs::System::Xml::XName;

fn xname_local_example() -> bool {
    let name = XName::local("title");
    name.namespace().is_empty() && name.local_name() == "title"
}
```

## xname_create
[仕様を見る](../../docs/System.Xml/XName.md#xname_create)

```rust
use dotrs::System::Xml::{XName, XmlErrorKind, XmlResult};

fn xname_create_example() -> XmlResult<(bool, bool)> {
    let valid = XName::create("urn:app", "item")?;
    let valid_ok = valid.namespace_name() == "urn:app" && valid.local_name() == "item";

    let bad_rejected = match XName::create("urn:app", "a:b") {
        Err(err) => err.kind() == XmlErrorKind::InvalidName,
        Ok(_) => false,
    };
    Ok((valid_ok, bad_rejected))
}
```

## xname_parse
[仕様を見る](../../docs/System.Xml/XName.md#xname_parse)

```rust
use dotrs::System::Xml::{XName, XmlErrorKind, XmlResult};

fn xname_parse_example() -> XmlResult<(bool, bool, bool)> {
    let clark = XName::parse("{http://example.com/ns}item")?;
    let clark_ok = clark.namespace_name() == "http://example.com/ns" && clark.local_name() == "item";

    let plain = XName::parse("plain")?;
    let plain_ok = plain.namespace().is_empty() && plain.local_name() == "plain";

    let errors_ok = [
        XName::parse(""),
        XName::parse("{unclosed"),
        XName::parse("{}item"),
        XName::parse("{urn:a}"),
    ]
    .iter()
    .all(|r| matches!(r, Err(e) if e.kind() == XmlErrorKind::InvalidName));

    Ok((clark_ok, plain_ok, errors_ok))
}
```

## xname_local_name
[仕様を見る](../../docs/System.Xml/XName.md#xname_local_name)

```rust
use dotrs::System::Xml::{XName, XNamespace};

fn xname_local_name_example() -> bool {
    let name = XName::new(XNamespace::new("urn:k"), "entry");
    name.local_name() == "entry"
}
```

## xname_namespace
[仕様を見る](../../docs/System.Xml/XName.md#xname_namespace)

```rust
use dotrs::System::Xml::{XName, XNamespace};

fn xname_namespace_example() -> bool {
    let ns = XNamespace::new("urn:demo");
    let name = XName::new(ns.clone(), "node");
    name.namespace() == &ns
}
```

## xname_namespace_name
[仕様を見る](../../docs/System.Xml/XName.md#xname_namespace_name)

```rust
use dotrs::System::Xml::{XName, XNamespace};

fn xname_namespace_name_example() -> (bool, bool) {
    let with_ns = XName::new(XNamespace::new("urn:demo"), "a");
    let without_ns = XName::local("b");
    (
        with_ns.namespace_name() == "urn:demo",
        without_ns.namespace_name().is_empty(),
    )
}
```

## xname_trait_usage
[仕様を見る](../../docs/System.Xml/XName.md#xname-の実装トレイト)

```rust
use alloc::collections::BTreeSet;
use alloc::format;
use dotrs::System::Xml::{XName, XNamespace};

fn xname_trait_usage_example() -> bool {
    let ns = XNamespace::new("http://example.com/ns");
    let a = ns.get_name("item");
    let b = XName::from("{http://example.com/ns}item");
    let c = XName::from("plain");

    let mut set = BTreeSet::new();
    let _ = set.insert(a.clone());
    let _ = set.insert(b);
    let _ = set.insert(c.clone());

    format!("{a}") == "{http://example.com/ns}item"
        && format!("{c}") == "plain"
        && set.len() == 2
}
```
