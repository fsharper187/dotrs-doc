[サンプル集トップ](../../index.md) > [System.Text.Toml](../index.md) > TomlValueKind ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Toml/types/TomlValueKind.md)

# TomlValueKind コード例

`TomlValueKind` の `as_jp` メソッド、全 7 バリアントの構築、および網羅的な `match` 分岐を行う `#![no_std]` + `alloc`・Panic-Free なコード例です。

## as_jp
[仕様を見る](../../../docs/System.Text.Toml/types/TomlValueKind.md#as_jp)

```rust
use dotrs::System::Text::Toml::{TomlValue, TomlValueKind};

fn as_jp_example() -> bool {
    const INT_LABEL: &str = TomlValueKind::Integer.as_jp();
    let v = TomlValue::from("dotrs");
    INT_LABEL == "整数"
        && v.kind().as_jp() == "文字列"
        && TomlValueKind::Float.as_jp() == "浮動小数点"
        && TomlValueKind::Boolean.as_jp() == "真偽値"
        && TomlValueKind::DateTime.as_jp() == "日時"
        && TomlValueKind::Array.as_jp() == "配列"
        && TomlValueKind::Table.as_jp() == "テーブル"
}
```

## tomlvaluekind_usage
[仕様を見る](../../../docs/System.Text.Toml/types/TomlValueKind.md#バリアント一覧)

```rust
use alloc::format;
use alloc::string::String;
use alloc::vec;
use dotrs::System::DateOnly;
use dotrs::System::Text::Toml::{TomlTable, TomlValue, TomlValueKind};

fn describe_expected(actual: TomlValueKind, expected: TomlValueKind) -> String {
    if actual == expected {
        format!("一致: {}", actual.as_jp())
    } else {
        format!(
            "型不一致: {} を期待しましたが {} でした",
            expected.as_jp(),
            actual.as_jp()
        )
    }
}

fn kind_category(kind: TomlValueKind) -> &'static str {
    match kind {
        TomlValueKind::String
        | TomlValueKind::Integer
        | TomlValueKind::Float
        | TomlValueKind::Boolean
        | TomlValueKind::DateTime => "スカラー",
        TomlValueKind::Array | TomlValueKind::Table => "コンテナ",
    }
}

fn build_and_match_all_variants() -> bool {
    let mut table = TomlTable::new();
    table.insert("name", "dotrs");

    let mut samples = vec![
        TomlValue::from("text"),
        TomlValue::from(42i64),
        TomlValue::from(3.5f64),
        TomlValue::from(true),
        TomlValue::from(vec![TomlValue::from(1i64)]),
        TomlValue::from(table),
    ];
    if let Some(date) = DateOnly::from_ymd(2026, 12, 21) {
        samples.push(TomlValue::from(date));
    }

    let scalar_count = samples
        .iter()
        .filter(|v| kind_category(v.kind()) == "スカラー")
        .count();
    let msg = describe_expected(TomlValueKind::String, TomlValueKind::Integer);

    scalar_count == 5 && msg == "型不一致: 整数 を期待しましたが 文字列 でした"
}
```
