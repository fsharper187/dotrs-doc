[サンプル集トップ](../../index.md) > [System.Text.Yaml](../index.md) > YamlValueTypes ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Yaml/types/YamlValueTypes.md)

# YamlValueTypes コード例

[`YamlValueKind`](../../../docs/System.Text.Yaml/types/YamlValueTypes.md#yamlvaluekind)（全 10 バリアント・`as_jp`）および [`YamlTagged`](../../../docs/System.Text.Yaml/types/YamlValueTypes.md#yamltagged)（フィールド操作・`new`）の、`#![no_std]` + `alloc`・Panic-Free なコード例です。

## yamlvaluekind_usage
[仕様を見る](../../../docs/System.Text.Yaml/types/YamlValueTypes.md#yamlvaluekind)

```rust
use dotrs::System::Text::Yaml::{YamlValue, YamlValueKind};

fn classify_yaml_value(value: &YamlValue) -> &'static str {
    match value.kind() {
        YamlValueKind::Null => "空値",
        YamlValueKind::Boolean => "フラグ",
        YamlValueKind::Integer | YamlValueKind::UnsignedInteger => "整数系",
        YamlValueKind::Float => "小数",
        YamlValueKind::String => "テキスト",
        YamlValueKind::DateTime => "日時",
        YamlValueKind::Sequence => "配列",
        YamlValueKind::Mapping => "辞書",
        YamlValueKind::Tagged => "タグ付き",
    }
}

fn yamlvaluekind_usage_example() -> bool {
    let int_val = YamlValue::from(42i64);
    let big_val = YamlValue::from(u64::MAX);
    let same = int_val.kind() == YamlValueKind::Integer;
    let diff = big_val.kind() != int_val.kind();
    same
        && diff
        && classify_yaml_value(&int_val) == "整数系"
        && classify_yaml_value(&big_val) == "整数系"
}
```

## yamlvaluekind_as_jp
[仕様を見る](../../../docs/System.Text.Yaml/types/YamlValueTypes.md#yamlvaluekind_as_jp)

```rust
use dotrs::System::Text::Yaml::YamlValueKind;

fn yamlvaluekind_as_jp_example() -> bool {
    const ALL_KINDS: [YamlValueKind; 10] = [
        YamlValueKind::Null,
        YamlValueKind::Boolean,
        YamlValueKind::Integer,
        YamlValueKind::UnsignedInteger,
        YamlValueKind::Float,
        YamlValueKind::String,
        YamlValueKind::DateTime,
        YamlValueKind::Sequence,
        YamlValueKind::Mapping,
        YamlValueKind::Tagged,
    ];

    const NULL_LABEL: &str = YamlValueKind::Null.as_jp();
    const UINT_LABEL: &str = YamlValueKind::UnsignedInteger.as_jp();
    const TAGGED_LABEL: &str = YamlValueKind::Tagged.as_jp();

    let all_non_empty = ALL_KINDS.iter().all(|k| !k.as_jp().is_empty());
    all_non_empty
        && NULL_LABEL == "Null"
        && UINT_LABEL == "符号なし整数 (u64)"
        && TAGGED_LABEL == "タグ付き値"
}
```

## yamltagged_usage
[仕様を見る](../../../docs/System.Text.Yaml/types/YamlValueTypes.md#yamltagged)

```rust
use alloc::string::String;
use dotrs::System::Text::Yaml::{YamlTagged, YamlValue};

fn yamltagged_usage_example() -> bool {
    let mut tagged = YamlTagged {
        tag: String::from("!port"),
        value: YamlValue::from(8080i64),
    };

    // 公開フィールドの読み取りと更新
    tagged.value = YamlValue::from(9090i64);
    let cloned = tagged.clone();

    // From<YamlTagged> for YamlValue で Tagged バリアントへ変換
    let wrapped = YamlValue::from(tagged);
    let wrapped_clone = YamlValue::from(cloned);

    let matches_fields = match wrapped.as_tagged() {
        Some(t) => t.tag == "!port" && t.value.as_i64() == Some(9090),
        None => false,
    };

    matches_fields && wrapped.structural_eq(&wrapped_clone)
}
```

## yamltagged_new
[仕様を見る](../../../docs/System.Text.Yaml/types/YamlValueTypes.md#yamltagged_new)

```rust
use alloc::string::String;
use dotrs::System::Text::Yaml::{YamlTagged, YamlValue, YamlValueKind};

fn yamltagged_new_example() -> bool {
    let from_str_tag = YamlTagged::new("!env", YamlValue::from("production"));
    let from_owned_tag = YamlTagged::new(String::from("!count"), YamlValue::from(3i64));

    let v1 = YamlValue::from(from_str_tag);
    let v2 = YamlValue::from(from_owned_tag);

    v1.kind() == YamlValueKind::Tagged
        && v1
            .as_tagged()
            .is_some_and(|t| t.tag == "!env" && t.value.as_str() == Some("production"))
        && v2
            .as_tagged()
            .is_some_and(|t| t.tag == "!count" && t.value.as_i64() == Some(3))
}
```
