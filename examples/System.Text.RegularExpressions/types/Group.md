[サンプル集トップ](../../index.md) > [System.Text.RegularExpressions](../index.md) > Group ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.RegularExpressions/types/Group.md)

# Group コード例

`Group<'t>` のコンパイル可能な Panic-Free コード例です（`feature = "regex"`）。

## success
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/Group.md#success)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::RegularExpressions::Group;

fn check_group_matched(g: &Group<'_>) -> bool {
    g.success()
}
```

## index
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/Group.md#index)

```rust
use dotrs::prelude::*;

fn capture_start_offset(text: &str) -> Result<Option<usize>, RegexError> {
    let re = Regex::create(r"id=(?<id>\d+)")?;
    Ok(re
        .match_first(text)
        .and_then(|m| m.named_group("id").map(|g| g.index())))
}
```

## length
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/Group.md#length)

```rust
use dotrs::prelude::*;

fn capture_byte_length(text: &str) -> Result<Option<usize>, RegexError> {
    let re = Regex::create(r"name=(?<name>[あ-ん]+)")?;
    Ok(re
        .match_first(text)
        .and_then(|m| m.named_group("name").map(|g| g.length())))
}
```

## end
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/Group.md#end)

```rust
use dotrs::prelude::*;

fn capture_byte_range(text: &str) -> Result<Option<(usize, usize)>, RegexError> {
    let re = Regex::create(r"\[(?<inner>[^\]]+)\]")?;
    Ok(re
        .match_first(text)
        .and_then(|m| m.named_group("inner").map(|g| (g.index(), g.end()))))
}
```

## is_empty
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/Group.md#is_empty)

```rust
use dotrs::prelude::*;

fn is_captured_empty(text: &str) -> Result<bool, RegexError> {
    let re = Regex::create(r"val=(?<v>.*)")?;
    Ok(re
        .match_first(text)
        .is_some_and(|m| m.named_group("v").is_some_and(|g| g.is_empty())))
}
```

## value
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/Group.md#value)

```rust
use dotrs::prelude::*;

fn read_captured_value(text: &str) -> Result<Option<String>, RegexError> {
    let re = Regex::create(r"v(?<ver>\d+\.\d+)")?;
    Ok(re
        .match_first(text)
        .and_then(|m| m.named_group("ver").map(|g| String::from(g.value()))))
}
```

## name
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/Group.md#name)

```rust
use dotrs::prelude::*;

fn list_matched_group_names(text: &str) -> Result<Vec<(String, String)>, RegexError> {
    let re = Regex::create(r"(?<year>\d{4})-(\d{2})")?;
    let Some(m) = re.match_first(text) else {
        return Ok(Vec::new());
    };
    let pairs = m
        .groups()
        .iter()
        .filter(|g| g.success())
        .map(|g| (String::from(g.name()), String::from(g.value())))
        .collect();
    Ok(pairs)
}
```
