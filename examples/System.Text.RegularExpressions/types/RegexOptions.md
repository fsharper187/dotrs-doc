[サンプル集トップ](../../index.md) > [System.Text.RegularExpressions](../index.md) > RegexOptions ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.RegularExpressions/types/RegexOptions.md)

# RegexOptions コード例

`RegexOptions` のコンパイル可能な Panic-Free コード例です（`feature = "regex"`）。

## contains
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexOptions.md#contains)

```rust
use dotrs::prelude::*;

fn is_multiline_ignore_case(opts: RegexOptions) -> bool {
    opts.contains(RegexOptions::MULTILINE | RegexOptions::IGNORE_CASE)
}
```

## union
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexOptions.md#union)

```rust
use dotrs::prelude::*;

const LOG_OPTS: RegexOptions = RegexOptions::IGNORE_CASE.union(RegexOptions::MULTILINE);

fn build_log_regex() -> Result<Regex, RegexError> {
    Regex::create_with_options(r"^warn:", LOG_OPTS)
}
```

## without
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexOptions.md#without)

```rust
use dotrs::prelude::*;

fn strip_multiline(opts: RegexOptions) -> RegexOptions {
    opts.without(RegexOptions::MULTILINE)
}
```

## is_empty
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexOptions.md#is_empty)

```rust
use dotrs::prelude::*;

fn has_no_options(re: &Regex) -> bool {
    re.options().is_empty()
}
```
