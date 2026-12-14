[サンプル集トップ](../../index.md) > [System.Text.RegularExpressions](../index.md) > RegexMatch ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.RegularExpressions/types/RegexMatch.md)

# RegexMatch コード例

`RegexMatch<'t>` および `RegexMatches<'r, 't>` のコンパイル可能な Panic-Free コード例です（`feature = "regex"`）。

## regexmatch_success
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_success)

```rust
use dotrs::prelude::*;

fn is_match_successful(m: &RegexMatch<'_>) -> bool {
    m.success()
}
```

## regexmatch_index
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_index)

```rust
use dotrs::prelude::*;

fn first_match_byte_offset(text: &str) -> Result<Option<usize>, RegexError> {
    let re = Regex::create(r"\d+")?;
    Ok(re.match_first(text).map(|m| m.index()))
}
```

## regexmatch_length
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_length)

```rust
use dotrs::prelude::*;

fn first_match_byte_len(text: &str) -> Result<Option<usize>, RegexError> {
    let re = Regex::create(r"[あ-ん]+")?;
    Ok(re.match_first(text).map(|m| m.length()))
}
```

## regexmatch_end
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_end)

```rust
use dotrs::prelude::*;

fn slice_after_first_match<'t>(text: &'t str) -> Result<Option<&'t str>, RegexError> {
    let re = Regex::create(r"prefix:")?;
    let Some(m) = re.match_first(text) else {
        return Ok(None);
    };
    Ok(text.get(m.end()..))
}
```

## regexmatch_is_empty
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_is_empty)

```rust
use dotrs::prelude::*;

fn check_zero_length_match(text: &str) -> Result<bool, RegexError> {
    let re = Regex::create(r"^")?;
    Ok(re.match_first(text).is_some_and(|m| m.is_empty()))
}
```

## regexmatch_value
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_value)

```rust
use dotrs::prelude::*;

fn first_matched_str<'t>(text: &'t str) -> Result<Option<&'t str>, RegexError> {
    let re = Regex::create(r"[A-Z]+-\d+")?;
    Ok(re.match_first(text).map(|m| m.value()))
}
```

## regexmatch_groups
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_groups)

```rust
use dotrs::prelude::*;

fn collect_all_group_values(text: &str) -> Result<Vec<String>, RegexError> {
    let re = Regex::create(r"(\w+)=(\d+)")?;
    let Some(m) = re.match_first(text) else {
        return Ok(Vec::new());
    };
    Ok(m.groups().iter().map(|g| String::from(g.value())).collect())
}
```

## regexmatch_group
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_group)

```rust
use dotrs::prelude::*;

fn extract_optional_middle(text: &str) -> Result<Option<String>, RegexError> {
    let re = Regex::create(r"(a)(b)?(c)")?;
    let Some(m) = re.match_first(text) else {
        return Ok(None);
    };
    match m.group(2) {
        Some(g) if g.success() => Ok(Some(String::from(g.value()))),
        _ => Ok(None),
    }
}
```

## regexmatch_named_group
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexMatch.md#regexmatch_named_group)

```rust
use dotrs::prelude::*;

fn extract_host_and_port(url: &str) -> Result<Option<(String, String)>, RegexError> {
    let re = Regex::create(r"(?<host>[a-zA-Z0-9.-]+):(?<port>\d+)")?;
    let Some(m) = re.match_first(url) else {
        return Ok(None);
    };
    let host = m.named_group("host").map_or("", |g| g.value());
    let port = m.named_group("port").map_or("", |g| g.value());
    Ok(Some((String::from(host), String::from(port))))
}
```

## regexmatches_next
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexMatch.md#regexmatches_next)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::RegularExpressions::RegexMatches;

fn iterate_regex_matches(text: &str) -> Result<Vec<(usize, String)>, RegexError> {
    let re = Regex::create(r"(?<tag>[a-z]+)\d+")?;
    let mut iter: RegexMatches<'_, '_> = re.matches(text);
    let mut results = Vec::new();
    while let Some(m) = iter.next() {
        if let Some(tag) = m.named_group("tag") {
            results.push((m.index(), String::from(tag.value())));
        }
    }
    Ok(results)
}
```
