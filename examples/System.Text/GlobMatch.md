[サンプル集トップ](../index.md) > [System.Text](./index.md) > GlobMatch ｜ [仕様リファレンスへ戻る](../../docs/System.Text/GlobMatch.md)

# GlobMatch コード例

## glob_match

[仕様を見る](../../docs/System.Text/GlobMatch.md#glob_match)

```rust
use dotrs::System::Text::glob_match;

fn match_text_patterns() -> bool {
    let ext = glob_match("*.rs", "main.rs");
    let jp = glob_match("あ?う", "あいう");
    let range = glob_match("[a-z][0-9]", "k7");
    let negated = glob_match("[!0-9]", "a");
    let escaped = glob_match("escaped\\*lit", "escaped*lit");
    ext && jp && range && negated && escaped
}
```

## glob_match_ignore_ascii_case

[仕様を見る](../../docs/System.Text/GlobMatch.md#glob_match_ignore_ascii_case)

```rust
use dotrs::System::Text::glob_match_ignore_ascii_case;

fn match_case_insensitive() -> bool {
    glob_match_ignore_ascii_case("*.JSON", "config.json")
        && glob_match_ignore_ascii_case("[A-F][0-9]", "e9")
}
```

## path_glob_match

[仕様を見る](../../docs/System.Text/GlobMatch.md#path_glob_match)

```rust
use dotrs::System::Text::path_glob_match;

fn match_paths() -> bool {
    let nested = path_glob_match("src/**/*.rs", "src\\text\\glob.rs");
    let zero_dir = path_glob_match("src/**/*.rs", "src/lib.rs");
    let single_seg = !path_glob_match("src/*.rs", "src/text/mod.rs");
    let normalized = path_glob_match("./src//text/./glob.rs", "src/text/glob.rs");
    nested && zero_dir && single_seg && normalized
}
```

## path_glob_match_ignore_ascii_case

[仕様を見る](../../docs/System.Text/GlobMatch.md#path_glob_match_ignore_ascii_case)

```rust
use dotrs::System::Text::path_glob_match_ignore_ascii_case;

fn match_paths_ignore_case() -> bool {
    path_glob_match_ignore_ascii_case("App\\Config\\**\\*.INI", "app/config/prod/db.ini")
        && path_glob_match_ignore_ascii_case("DOCS/*.MD", "docs/readme.md")
}
```
