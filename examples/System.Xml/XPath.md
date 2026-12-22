[サンプル集トップ](../index.md) > [System.Xml](./index.md) > XPath ｜ [仕様リファレンスへ戻る](../../docs/System.Xml/XPath.md)

# XPath コード例

本ページのサンプルはすべて `#![no_std]` + `alloc` 環境・`dotrs` の Cargo Feature `xml` 有効（`default` / `offline` に含まれます）を前提としています。`XPathExpr`・`XmlNamespaceMap` および `select_*` 関数群は `dotrs::prelude` に収録されていないため、`dotrs::System::Xml::*` から明示的にインポートします。

## xmlnamespacemap_new

[仕様を見る](../../docs/System.Xml/XPath.md#xmlnamespacemap_new)

```rust
use dotrs::System::Xml::XmlNamespaceMap;

fn xmlnamespacemap_new_example() -> bool {
    let ns_map = XmlNamespaceMap::new();
    ns_map.lookup("web").is_none()
}
```

## xmlnamespacemap_add_namespace

[仕様を見る](../../docs/System.Xml/XPath.md#xmlnamespacemap_add_namespace)

```rust
use alloc::string::String;
use dotrs::System::Xml::XmlNamespaceMap;

fn xmlnamespacemap_add_namespace_example() -> Option<String> {
    let mut ns_map = XmlNamespaceMap::new();
    ns_map.add_namespace("web", "urn:example:web");
    // 同じ接頭辞を再登録すると新しい URI で上書きされる
    ns_map.add_namespace("web", "urn:example:web:v2");
    ns_map.lookup("web").map(String::from)
}
```

## xmlnamespacemap_lookup

[仕様を見る](../../docs/System.Xml/XPath.md#xmlnamespacemap_lookup)

```rust
use dotrs::System::Xml::XmlNamespaceMap;

fn xmlnamespacemap_lookup_example() -> (bool, bool) {
    let mut ns_map = XmlNamespaceMap::new();
    ns_map.add_namespace("soap", "http://schemas.xmlsoap.org/soap/envelope/");
    let found = ns_map.lookup("soap") == Some("http://schemas.xmlsoap.org/soap/envelope/");
    let missing = ns_map.lookup("unknown").is_none();
    (found, missing)
}
```

## xpathexpr_parse

[仕様を見る](../../docs/System.Xml/XPath.md#xpathexpr_parse)

```rust
use dotrs::System::Xml::{XPathExpr, XmlErrorKind};

fn xpathexpr_parse_example() -> (bool, bool, bool) {
    let ok = XPathExpr::parse("/configuration/services/service[@name='web']/@port").is_ok();
    let empty_err = XPathExpr::parse("   ")
        .is_err_and(|e| e.kind() == XmlErrorKind::InvalidPath);
    let unclosed_err = XPathExpr::parse("//service[unclosed")
        .is_err_and(|e| e.kind() == XmlErrorKind::InvalidPath);
    (ok, empty_err, unclosed_err)
}
```

## select_elements

[仕様を見る](../../docs/System.Xml/XPath.md#select_elements)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::Xml::{XDocument, XmlResult, select_elements};

fn select_elements_example() -> XmlResult<Vec<String>> {
    let xml = r#"
<configuration>
  <services>
    <service name="api" port="8080"><status>up</status></service>
    <service name="web" port="8443"><status>ready</status></service>
  </services>
</configuration>"#;
    let doc = XDocument::parse(xml)?;
    let ready = select_elements(&doc, "//service[status='ready']")?;
    let mut names = Vec::new();
    for elem in ready {
        names.push(String::from(elem.name().local_name()));
    }
    Ok(names)
}
```

## select_elements_with_ns

[仕様を見る](../../docs/System.Xml/XPath.md#select_elements_with_ns)

```rust
use dotrs::System::Xml::{XDocument, XmlNamespaceMap, XmlResult, select_elements_with_ns};

fn select_elements_with_ns_example() -> XmlResult<usize> {
    let xml = r#"
<configuration xmlns:w="urn:web">
  <services>
    <w:handler id="h1">ok</w:handler>
    <w:handler id="h2">standby</w:handler>
  </services>
</configuration>"#;
    let doc = XDocument::parse(xml)?;
    let mut ns_map = XmlNamespaceMap::new();
    // 文書側接頭辞 "w" と異なる "web" でも URI が一致すれば照合できる
    ns_map.add_namespace("web", "urn:web");
    let matched = select_elements_with_ns(&doc, "//web:handler[@id='h1']", &ns_map)?;
    Ok(matched.len())
}
```

## select_first_element

[仕様を見る](../../docs/System.Xml/XPath.md#select_first_element)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XDocument, XElement, XmlResult, select_first_element};

fn select_first_element_example() -> XmlResult<Option<String>> {
    let xml = "<items><item>first</item><item>second</item></items>";
    let doc = XDocument::parse(xml)?;
    let second = select_first_element(&doc, "//item[2]")?;
    Ok(second.map(XElement::value))
}
```

## select_first_element_with_ns

[仕様を見る](../../docs/System.Xml/XPath.md#select_first_element_with_ns)

```rust
use alloc::string::String;
use dotrs::System::Xml::{XDocument, XElement, XmlNamespaceMap, XmlResult, select_first_element_with_ns};

fn select_first_element_with_ns_example() -> XmlResult<Option<String>> {
    let xml = r#"<root xmlns:a="urn:app"><a:entry>alpha</a:entry><a:entry>beta</a:entry></root>"#;
    let doc = XDocument::parse(xml)?;
    let mut ns_map = XmlNamespaceMap::new();
    ns_map.add_namespace("app", "urn:app");
    let first = select_first_element_with_ns(&doc, "/root/app:entry", &ns_map)?;
    Ok(first.map(XElement::value))
}
```

## select_values

[仕様を見る](../../docs/System.Xml/XPath.md#select_values)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::Xml::{XDocument, XmlResult, select_values};

fn select_values_example() -> XmlResult<(Vec<String>, Vec<String>)> {
    let xml = r#"
<configuration>
  <services>
    <service name="api" port="8080">primary</service>
    <service name="web" port="8443">gateway</service>
  </services>
</configuration>"#;
    let doc = XDocument::parse(xml)?;
    // 属性セレクタは式の末尾でのみ指定可能
    let ports = select_values(&doc, "/configuration/services/service[@name='web']/@port")?;
    let texts = select_values(&doc, "./services/service")?;
    Ok((ports, texts))
}
```

## select_values_with_ns

[仕様を見る](../../docs/System.Xml/XPath.md#select_values_with_ns)

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::Xml::{XDocument, XmlNamespaceMap, XmlResult, select_values_with_ns};

fn select_values_with_ns_example() -> XmlResult<(Vec<String>, Vec<String>)> {
    let xml = r#"
<configuration xmlns:w="urn:web">
  <w:handler w:code="200">ok</w:handler>
  <w:handler w:code="503">busy</w:handler>
</configuration>"#;
    let doc = XDocument::parse(xml)?;
    let mut ns_map = XmlNamespaceMap::new();
    ns_map.add_namespace("web", "urn:web");
    let codes = select_values_with_ns(&doc, "//web:handler/@web:code", &ns_map)?;
    // Clark 記法 "{uri}local" は名前空間マップ不要でも利用可能
    let bodies = select_values_with_ns(&doc, "//{urn:web}handler", &ns_map)?;
    Ok((codes, bodies))
}
```
