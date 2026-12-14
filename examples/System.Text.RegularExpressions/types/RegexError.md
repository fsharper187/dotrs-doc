[サンプル集トップ](../../index.md) > [System.Text.RegularExpressions](../index.md) > RegexError ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.RegularExpressions/types/RegexError.md)

# RegexError コード例

`RegexError` および `RegexErrorKind` のコンパイル可能な Panic-Free コード例です（`feature = "regex"`）。

## regexerror_new
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexError.md#regexerror_new)

```rust
use dotrs::System::Text::RegularExpressions::{RegexError, RegexErrorKind};

const CUSTOM_ERR: RegexError = RegexError::new(
    RegexErrorKind::InvalidQuantifier,
    4,
    "量指定子の範囲指定が不正です",
);

fn sample_error() -> RegexError {
    CUSTOM_ERR
}
```

## regexerror_kind
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexError.md#regexerror_kind)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::RegularExpressions::RegexErrorKind;

fn classify_regex_error(pattern: &str) -> &'static str {
    match Regex::create(pattern) {
        Ok(_) => "valid",
        Err(err) => match err.kind() {
            RegexErrorKind::EmptyGroupName => "empty group name",
            RegexErrorKind::InvalidGroupName => "invalid group name",
            RegexErrorKind::DuplicateGroupName => "duplicate group name",
            RegexErrorKind::UnclosedParenthesis => "unclosed parenthesis",
            RegexErrorKind::UnmatchedClosingParenthesis => "unmatched closing parenthesis",
            RegexErrorKind::UnclosedCharClass => "unclosed char class",
            RegexErrorKind::InvalidCharRange => "invalid char range",
            RegexErrorKind::InvalidEscape => "invalid escape",
            RegexErrorKind::InvalidHexEscape => "invalid hex escape",
            RegexErrorKind::InvalidQuantifier => "invalid quantifier",
            RegexErrorKind::QuantifierTargetMissing => "quantifier target missing",
            RegexErrorKind::NestingTooDeep => "nesting too deep",
            RegexErrorKind::PatternTooLarge => "pattern too large",
            RegexErrorKind::UnsupportedFeature => "unsupported feature",
        },
    }
}
```

## regexerror_offset
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexError.md#regexerror_offset)

```rust
use dotrs::prelude::*;

fn inspect_syntax_error_offset(pattern: &str) -> Option<usize> {
    Regex::create(pattern).err().map(|e| e.offset())
}
```

## regexerror_message
[仕様を見る](../../../docs/System.Text.RegularExpressions/types/RegexError.md#regexerror_message)

```rust
use dotrs::prelude::*;

fn format_compile_error(pattern: &str) -> String {
    match Regex::create(pattern) {
        Ok(_) => String::from("ok"),
        Err(err) => format!("offset={}: {}", err.offset(), err.message()),
    }
}
```
