[サンプル集トップ](../../index.md) > [System.Xml](../index.md) > XmlAttribute ｜ [仕様リファレンスへ戻る](../../../docs/System.Xml/types/XmlAttribute.md)

# XmlAttribute コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["xml"]`）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。

## xmlattribute_usage

[仕様を見る](../../../docs/System.Xml/types/XmlAttribute.md#フィールド一覧5-件)

要素上の全属性（名前空間宣言・接頭辞付き属性・§3.3.3 正規化済み属性値）の参照、`XmlAttribute` 値の直接構築・複製・等値比較の例です。

```rust
use alloc::string::String;
use alloc::vec::Vec;
use dotrs::System::Xml::{XmlAttribute, XmlNodeType, XmlReader, XmlResult};

fn inspect_and_compare_attributes() -> XmlResult<(Vec<XmlAttribute>, bool, bool)> {
    let xml = "<item xmlns:p=\"urn:p\" p:id=\"42\" note=\"a\tb&#x9;c\"/>";
    let mut reader = XmlReader::create_from_str(xml)?;
    let mut collected = Vec::new();
    let mut normalized_ok = false;

    while reader.read()? {
        if reader.node_type() == XmlNodeType::Element {
            for attr in reader.attributes() {
                if attr.name == "note" {
                    // 生の TAB は半角空白へ正規化され、数値文字参照 &#x9; は保持される
                    normalized_ok = attr.value == "a b\tc"
                        && attr.prefix.is_empty()
                        && attr.namespace_uri.is_empty();
                }
                collected.push(attr.clone());
            }
        }
    }

    let expected = XmlAttribute {
        name: String::from("p:id"),
        local_name: String::from("id"),
        prefix: String::from("p"),
        namespace_uri: String::from("urn:p"),
        value: String::from("42"),
    };
    let matches_expected = collected.iter().any(|attr| attr == &expected);
    Ok((collected, normalized_ok, matches_expected)) // (_, true, true)
}
```
