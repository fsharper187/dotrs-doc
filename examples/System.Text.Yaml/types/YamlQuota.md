[サンプル集トップ](../../index.md) > [System.Text.Yaml](../index.md) > YamlQuota ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Yaml/types/YamlQuota.md)

# YamlQuota コード例

`YamlQuota` の既定値確認・`const fn` 構築・Billion Laughs 遮断・無限ストリームに対する `QuotaExceeded` 遮断例です（要 `feature = "yaml"`）。

## new

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlQuota.md#new)

```rust
use dotrs::System::Text::Yaml::YamlQuota;

const DEFAULT_QUOTA: YamlQuota = YamlQuota::new();

fn demo_new() -> bool {
    DEFAULT_QUOTA == YamlQuota::default()
        && DEFAULT_QUOTA.max_input_bytes == YamlQuota::DEFAULT_MAX_INPUT_BYTES
        && DEFAULT_QUOTA.max_depth == YamlQuota::DEFAULT_MAX_DEPTH
        && DEFAULT_QUOTA.max_nodes == YamlQuota::DEFAULT_MAX_NODES
        && DEFAULT_QUOTA.max_alias_expansions == YamlQuota::DEFAULT_MAX_ALIAS_EXPANSIONS
        && DEFAULT_QUOTA.max_documents == YamlQuota::DEFAULT_MAX_DOCUMENTS
        && DEFAULT_QUOTA.max_scalar_bytes == YamlQuota::DEFAULT_MAX_SCALAR_BYTES
}
```

## with_max_input_bytes

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlQuota.md#with_max_input_bytes)

```rust
use dotrs::System::IO::{IoResult, Read};
use dotrs::System::Text::Yaml::{
    YamlErrorKind, YamlParseOptions, YamlQuota, parse_with_options, read_from_with_options,
};

struct InfiniteReader {
    calls: usize,
}

impl Read for InfiniteReader {
    fn read(&mut self, buf: &mut [u8]) -> IoResult<usize> {
        self.calls = self.calls.saturating_add(1);
        buf.fill(b'a');
        Ok(buf.len())
    }
}

fn demo_with_max_input_bytes() -> bool {
    // 文字列入力のバイト上限超過
    let str_opts = YamlParseOptions::new().with_quota(YamlQuota::new().with_max_input_bytes(8));
    let str_blocked = match parse_with_options("long_key: value\n", &str_opts) {
        Err(err) => err.kind() == YamlErrorKind::QuotaExceeded,
        Ok(_) => false,
    };

    // 無限ストリーム読み込みの事前遮断（4,096 バイト単位で即停止）
    let mut inf = InfiniteReader { calls: 0 };
    let stream_opts =
        YamlParseOptions::new().with_quota(YamlQuota::new().with_max_input_bytes(4096));
    let stream_blocked = match read_from_with_options(&mut inf, &stream_opts) {
        Err(err) => err.kind() == YamlErrorKind::QuotaExceeded && inf.calls <= 3,
        Ok(_) => false,
    };

    str_blocked && stream_blocked
}
```

## with_max_depth

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlQuota.md#with_max_depth)

```rust
use alloc::string::String;
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlParseOptions, YamlQuota, parse_with_options};

fn demo_with_max_depth() -> bool {
    let mut deep_flow = String::new();
    for _ in 0..40 {
        deep_flow.push('[');
    }
    deep_flow.push('1');
    for _ in 0..40 {
        deep_flow.push(']');
    }
    let opts = YamlParseOptions::new().with_quota(YamlQuota::new().with_max_depth(16));
    match parse_with_options(&deep_flow, &opts) {
        Err(err) => err.kind() == YamlErrorKind::QuotaExceeded,
        Ok(_) => false,
    }
}
```

## with_max_nodes

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlQuota.md#with_max_nodes)

```rust
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlParseOptions, YamlQuota, parse_with_options};

fn demo_with_max_nodes() -> bool {
    let opts = YamlParseOptions::new().with_quota(YamlQuota::new().with_max_nodes(3));
    match parse_with_options("[1, 2, 3, 4]", &opts) {
        Err(err) => err.kind() == YamlErrorKind::QuotaExceeded,
        Ok(_) => false,
    }
}
```

## with_max_alias_expansions

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlQuota.md#with_max_alias_expansions)

```rust
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlParseOptions, YamlQuota, parse_with_options};

fn demo_with_max_alias_expansions() -> bool {
    let laughs = "\
a: &a [lol, lol, lol, lol, lol, lol, lol, lol, lol]
b: &b [*a, *a, *a, *a, *a, *a, *a, *a, *a]
c: &c [*b, *b, *b, *b, *b, *b, *b, *b, *b]
d: &d [*c, *c, *c, *c, *c, *c, *c, *c, *c]
e: &e [*d, *d, *d, *d, *d, *d, *d, *d, *d]
";
    let opts = YamlParseOptions::new().with_quota(YamlQuota::new().with_max_alias_expansions(500));
    match parse_with_options(laughs, &opts) {
        Err(err) => err.kind() == YamlErrorKind::QuotaExceeded,
        Ok(_) => false,
    }
}
```

## with_max_documents

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlQuota.md#with_max_documents)

```rust
use dotrs::System::Text::Yaml::{
    YamlErrorKind, YamlParseOptions, YamlQuota, parse_all_with_options,
};

fn demo_with_max_documents() -> bool {
    let opts = YamlParseOptions::new().with_quota(YamlQuota::new().with_max_documents(2));
    match parse_all_with_options("---\n1\n---\n2\n---\n3\n", &opts) {
        Err(err) => err.kind() == YamlErrorKind::QuotaExceeded,
        Ok(_) => false,
    }
}
```

## with_max_scalar_bytes

[仕様を見る](../../../docs/System.Text.Yaml/types/YamlQuota.md#with_max_scalar_bytes)

```rust
use dotrs::System::Text::Yaml::{YamlErrorKind, YamlParseOptions, YamlQuota, parse_with_options};

fn demo_with_max_scalar_bytes() -> bool {
    let opts = YamlParseOptions::new().with_quota(YamlQuota::new().with_max_scalar_bytes(4));
    let within_ok = parse_with_options("k: abcd\n", &opts).is_ok();
    let over_blocked = match parse_with_options("k: abcdef\n", &opts) {
        Err(err) => err.kind() == YamlErrorKind::QuotaExceeded,
        Ok(_) => false,
    };
    within_ok && over_blocked
}
```
