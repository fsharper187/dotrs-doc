[サンプル集トップ](../index.md) > [System.Text.RegularExpressions](./index.md) > Regex ｜ [仕様リファレンスへ戻る](../../docs/System.Text.RegularExpressions/Regex.md)

# Regex コード例

`Regex` のコンパイル可能な Panic-Free コード例です（`feature = "regex"`）。

## create
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#create)

```rust
use dotrs::prelude::*;

fn compile_digits_regex() -> Result<Regex, RegexError> {
    Regex::create(r"^\d{4}-\d{2}-\d{2}$")
}
```

## create_with_options
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#create_with_options)

```rust
use dotrs::prelude::*;

fn compile_case_insensitive_multiline() -> Result<Regex, RegexError> {
    let opts = RegexOptions::IGNORE_CASE | RegexOptions::MULTILINE;
    Regex::create_with_options(r"^error:\s*(?<msg>.+)$", opts)
}
```

## pattern
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#pattern)

```rust
use dotrs::prelude::*;

fn inspect_pattern() -> Result<bool, RegexError> {
    let re = Regex::create(r"[あ-ん]+")?;
    Ok(re.pattern() == "[あ-ん]+")
}
```

## options
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#options)

```rust
use dotrs::prelude::*;

fn has_multiline_flag() -> Result<bool, RegexError> {
    let re = Regex::create_with_options(r"^item", RegexOptions::MULTILINE)?;
    Ok(re.options().contains(RegexOptions::MULTILINE))
}
```

## group_names
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#group_names)

```rust
use dotrs::prelude::*;

fn list_capture_names() -> Result<Vec<String>, RegexError> {
    let re = Regex::create(r"(?<year>\d{4})-(\d{2})")?;
    Ok(re.group_names().to_vec()) // ["0", "year", "2"]
}
```

## group_index
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#group_index)

```rust
use dotrs::prelude::*;

fn find_year_group_index() -> Result<Option<usize>, RegexError> {
    let re = Regex::create(r"(?<year>\d{4})-(?<month>\d{2})")?;
    Ok(re.group_index("year")) // Some(1)
}
```

## is_match
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#is_match)

```rust
use dotrs::prelude::*;

fn contains_hex_color(text: &str) -> Result<bool, RegexError> {
    let re = Regex::create(r"#[0-9a-fA-F]{6}\b")?;
    Ok(re.is_match(text))
}
```

## count
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#count)

```rust
use dotrs::prelude::*;

fn count_words(text: &str) -> Result<usize, RegexError> {
    let re = Regex::create(r"\b\w+\b")?;
    Ok(re.count(text))
}
```

## enumerate_matches
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#enumerate_matches)

```rust
use dotrs::prelude::*;

fn collect_all_tokens(text: &str) -> Result<Vec<String>, RegexError> {
    let re = Regex::create(r"[a-zA-Z0-9_]+")?;
    let tokens = re
        .enumerate_matches(text)
        .map(|vm| String::from(vm.as_str()))
        .collect();
    Ok(tokens)
}
```

## match_first
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#match_first)

```rust
use dotrs::prelude::*;

fn extract_first_date(text: &str) -> Result<Option<(String, String)>, RegexError> {
    let re = Regex::create(r"(?<y>\d{4})-(?<m>\d{2})")?;
    let Some(m) = re.match_first(text) else {
        return Ok(None);
    };
    let year = m.named_group("y").map_or("", |g| g.value());
    let month = m.named_group("m").map_or("", |g| g.value());
    Ok(Some((String::from(year), String::from(month))))
}
```

## matches
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#matches)

```rust
use dotrs::prelude::*;

fn extract_all_key_values(text: &str) -> Result<Vec<(String, String)>, RegexError> {
    let re = Regex::create(r"(?<k>[a-z]+)=(?<v>\d+)")?;
    let mut pairs = Vec::new();
    for m in re.matches(text) {
        if let (Some(k), Some(v)) = (m.named_group("k"), m.named_group("v")) {
            pairs.push((String::from(k.value()), String::from(v.value())));
        }
    }
    Ok(pairs)
}
```

## replace
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#replace)

```rust
use dotrs::prelude::*;

fn reformat_dates(text: &str) -> Result<String, RegexError> {
    let re = Regex::create(r"(?<y>\d{4})-(?<m>\d{2})-(?<d>\d{2})")?;
    Ok(re.replace(text, "${y}年${m}月${d}日"))
}
```

## replace_count
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#replace_count)

```rust
use dotrs::prelude::*;

fn mask_first_two_numbers(text: &str) -> Result<String, RegexError> {
    let re = Regex::create(r"\d+")?;
    Ok(re.replace_count(text, "***", 2))
}
```

## replace_with
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#replace_with)

```rust
use dotrs::prelude::*;

fn double_numbers(text: &str) -> Result<String, RegexError> {
    let re = Regex::create(r"\d+")?;
    let out = re.replace_with(text, |m| match m.value().parse::<i64>() {
        Ok(n) => format!("{}", n.saturating_mul(2)),
        Err(_) => String::from(m.value()),
    });
    Ok(out)
}
```

## split
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#split)

```rust
use dotrs::prelude::*;

fn split_whitespace_and_commas(text: &str) -> Result<Vec<String>, RegexError> {
    let re = Regex::create(r"[,\s]+")?;
    Ok(re.split(text).into_iter().map(String::from).collect())
}
```

## split_count
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#split_count)

```rust
use dotrs::prelude::*;

fn split_head_and_rest(text: &str) -> Result<Vec<String>, RegexError> {
    let re = Regex::create(r":\s*")?;
    Ok(re.split_count(text, 2).into_iter().map(String::from).collect())
}
```

## escape
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#escape)

```rust
use dotrs::prelude::*;

fn build_literal_matcher(literal: &str) -> Result<Regex, RegexError> {
    let escaped = Regex::escape(literal);
    Regex::create(&escaped)
}
```

## unescape
[仕様を見る](../../docs/System.Text.RegularExpressions/Regex.md#unescape)

```rust
use dotrs::prelude::*;

fn decode_escaped_literal(escaped: &str) -> Result<String, RegexError> {
    Regex::unescape(escaped)
}
```
