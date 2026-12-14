[サンプル集トップ](../../index.md) > [System.Text.RegularExpressions](../index.md) > ValueMatch ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.RegularExpressions/types/ValueMatch.md)

# ValueMatch コード例

`ValueMatch<'t>` および `ValueMatches<'r, 't>` のコンパイル可能な Panic-Free コード例です（`feature = "regex"`）。

## valuematch_as_str
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/ValueMatch.md#valuematch_as_str)

```rust
use dotrs::prelude::*;

fn collect_matched_strings(text: &str) -> Result<Vec<String>, RegexError> {
    let re = Regex::create(r"[ア-ンー]+")?;
    Ok(re
        .enumerate_matches(text)
        .map(|vm| String::from(vm.as_str()))
        .collect())
}
```

## valuematch_start
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/ValueMatch.md#valuematch_start)

```rust
use dotrs::prelude::*;

fn collect_start_offsets(text: &str) -> Result<Vec<usize>, RegexError> {
    let re = Regex::create(r"\d+")?;
    Ok(re.enumerate_matches(text).map(|vm| vm.start()).collect())
}
```

## valuematch_end
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/ValueMatch.md#valuematch_end)

```rust
use dotrs::prelude::*;

fn collect_byte_spans(text: &str) -> Result<Vec<(usize, usize)>, RegexError> {
    let re = Regex::create(r"[a-z]+")?;
    Ok(re
        .enumerate_matches(text)
        .map(|vm| (vm.start(), vm.end()))
        .collect())
}
```

## valuematch_len
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/ValueMatch.md#valuematch_len)

```rust
use dotrs::prelude::*;

fn total_matched_bytes(text: &str) -> Result<usize, RegexError> {
    let re = Regex::create(r"\S+")?;
    Ok(re.enumerate_matches(text).map(|vm| vm.len()).sum())
}
```

## valuematch_is_empty
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/ValueMatch.md#valuematch_is_empty)

```rust
use dotrs::prelude::*;

fn count_non_empty_matches(text: &str) -> Result<usize, RegexError> {
    let re = Regex::create(r"a*")?;
    Ok(re
        .enumerate_matches(text)
        .filter(|vm| !vm.is_empty())
        .count())
}
```

## valuematches_next
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/ValueMatch.md#valuematches_next)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::RegularExpressions::ValueMatches;

fn take_first_three_values(text: &str) -> Result<Vec<String>, RegexError> {
    let re = Regex::create(r"\w+")?;
    let mut iter: ValueMatches<'_, '_> = re.enumerate_matches(text);
    let mut out = Vec::new();
    while out.len() < 3
        && let Some(vm) = iter.next()
    {
        out.push(String::from(vm.as_str()));
    }
    Ok(out)
}
```
