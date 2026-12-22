[サンプル集トップ](../../index.md) > [System.Xml](../index.md) > XmlQuota ｜ [仕様リファレンスへ戻る](../../../docs/System.Xml/types/XmlQuota.md)

# XmlQuota コード例

すべてのサンプルは `#![no_std]` + `alloc`（`dotrs` の `features = ["xml"]`、`dotrs::prelude` 非収録のため `dotrs::System::Xml::*` を明示インポート）環境を前提とし、パニック誘発や直接添字・範囲スライスを使用しません。

## xmlquota_usage
[仕様を見る](../../../docs/System.Xml/types/XmlQuota.md#フィールド一覧)

```rust
use dotrs::System::Xml::{
    DtdPolicy, XDocument, XmlErrorKind, XmlQuota, XmlReaderSettings,
};

fn is_quota_exceeded(xml: &str, settings: &XmlReaderSettings) -> bool {
    match XDocument::parse_with_settings(xml, settings) {
        Err(err) => err.kind() == XmlErrorKind::QuotaExceeded,
        Ok(_) => false,
    }
}

fn verify_xml_quota_defenses() -> (bool, bool, bool, bool, bool) {
    // 1. 要素ネスト深さ上限
    let mut q_depth = XmlQuota::new();
    q_depth.max_depth = 3;
    let depth_blocked = is_quota_exceeded(
        "<a><b><c><d/></c></b></a>",
        &XmlReaderSettings::new().with_quota(q_depth),
    );

    // 2. 属性数・名前長・文書長・ノード数の上限
    let mut q_attr = XmlQuota::new();
    q_attr.max_attributes_per_element = 2;
    let attr_blocked = is_quota_exceeded(
        r#"<r a="1" b="2" c="3"/>"#,
        &XmlReaderSettings::new().with_quota(q_attr),
    );

    let mut q_name = XmlQuota::new();
    q_name.max_name_length = 4;
    let name_blocked = is_quota_exceeded(
        "<abcdef/>",
        &XmlReaderSettings::new().with_quota(q_name),
    );

    let mut q_chars = XmlQuota::new();
    q_chars.max_characters_in_document = 10;
    let chars_blocked = is_quota_exceeded(
        "<root>1234567890</root>",
        &XmlReaderSettings::new().with_quota(q_chars),
    );

    // 3. 内部実体展開を許可した場合でも Billion Laughs を即時遮断
    let lol_xml = concat!(
        "<!DOCTYPE lolz [",
        "<!ENTITY lol \"lol\">",
        "<!ENTITY lol2 \"&lol;&lol;&lol;&lol;&lol;&lol;&lol;&lol;&lol;&lol;\">",
        "<!ENTITY lol3 \"&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;&lol2;\">",
        "<!ENTITY lol4 \"&lol3;&lol3;&lol3;&lol3;&lol3;&lol3;&lol3;&lol3;&lol3;&lol3;\">",
        "]><lolz>&lol4;</lolz>",
    );
    let mut q_entity = XmlQuota::new();
    q_entity.max_entity_expansions = 50;
    q_entity.max_characters_from_entities = 2_000;
    q_entity.max_entity_depth = 3;
    let entity_blocked = is_quota_exceeded(
        lol_xml,
        &XmlReaderSettings::new()
            .with_dtd_policy(DtdPolicy::AllowInternalEntities)
            .with_quota(q_entity),
    );

    (depth_blocked, attr_blocked, name_blocked, chars_blocked, entity_blocked)
}
```

## new
[仕様を見る](../../../docs/System.Xml/types/XmlQuota.md#new)

```rust
use dotrs::System::Xml::XmlQuota;

const STRICT_QUOTA: XmlQuota = XmlQuota {
    max_depth: 32,
    max_characters_in_document: 1_048_576,
    max_entity_expansions: 100,
    max_characters_from_entities: 8_192,
    max_entity_depth: 4,
    max_attributes_per_element: 64,
    max_name_length: 256,
    max_nodes: 10_000,
};

fn quota_new_example() -> bool {
    const DEFAULT_QUOTA: XmlQuota = XmlQuota::new();
    DEFAULT_QUOTA == XmlQuota::default()
        && DEFAULT_QUOTA.max_depth == 256
        && DEFAULT_QUOTA.max_characters_in_document == 67_108_864
        && DEFAULT_QUOTA.max_entity_expansions == 10_000
        && DEFAULT_QUOTA.max_characters_from_entities == 1_048_576
        && DEFAULT_QUOTA.max_entity_depth == 16
        && DEFAULT_QUOTA.max_attributes_per_element == 1_024
        && DEFAULT_QUOTA.max_name_length == 65_536
        && DEFAULT_QUOTA.max_nodes == 1_000_000
        && STRICT_QUOTA.max_depth == 32
}
```
