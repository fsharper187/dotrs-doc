[サンプル集トップ](../../index.md) > [System.Text.Toml](../index.md) > TomlQuota ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Toml/types/TomlQuota.md)

# TomlQuota コード例

`TomlQuota` の既定値確認・`const fn` 構築・パースおよび無限ストリームに対する `QuotaExceeded` 遮断例です（要 `feature = "toml"`）。

## new

[仕様を見る](../../../docs/System.Text.Toml/types/TomlQuota.md#new)

```rust
use dotrs::System::Text::Toml::TomlQuota;

const DEFAULT_QUOTA: TomlQuota = TomlQuota::new();

fn demo_new() -> bool {
    DEFAULT_QUOTA == TomlQuota::default()
        && DEFAULT_QUOTA.max_bytes == TomlQuota::DEFAULT_MAX_BYTES
        && DEFAULT_QUOTA.max_depth == TomlQuota::DEFAULT_MAX_DEPTH
        && DEFAULT_QUOTA.max_keys == TomlQuota::DEFAULT_MAX_KEYS
        && DEFAULT_QUOTA.max_array_len == TomlQuota::DEFAULT_MAX_ARRAY_LEN
}
```

## with_max_bytes

[仕様を見る](../../../docs/System.Text.Toml/types/TomlQuota.md#with_max_bytes)

```rust
use dotrs::System::IO::{IoResult, Read};
use dotrs::System::Text::Toml::{
    ParseOptions, TomlErrorKind, TomlQuota, parse_with, read_table_from_reader_with,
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

fn demo_with_max_bytes() -> bool {
    // 文字列入力のバイト上限超過
    let str_opts = ParseOptions::new().with_quota(TomlQuota::new().with_max_bytes(8));
    let str_blocked = match parse_with("key = \"0123456789\"\n", &str_opts) {
        Err(err) => err.kind() == TomlErrorKind::QuotaExceeded,
        Ok(_) => false,
    };

    // 無限ストリーム読み込みの事前遮断（4,096 バイト単位で即停止）
    let mut inf = InfiniteReader { calls: 0 };
    let stream_opts = ParseOptions::new().with_quota(TomlQuota::new().with_max_bytes(4096));
    let stream_blocked = match read_table_from_reader_with(&mut inf, &stream_opts) {
        Err(err) => err.kind() == TomlErrorKind::QuotaExceeded && inf.calls <= 3,
        Ok(_) => false,
    };

    str_blocked && stream_blocked
}
```

## with_max_depth

[仕様を見る](../../../docs/System.Text.Toml/types/TomlQuota.md#with_max_depth)

```rust
use dotrs::System::Text::Toml::{ParseOptions, TomlErrorKind, TomlQuota, parse_with};

fn demo_with_max_depth() -> bool {
    let opts = ParseOptions::new().with_quota(TomlQuota::new().with_max_depth(3));
    let shallow_ok = parse_with("a.b = 1\n", &opts).is_ok();
    let deep_arr_blocked = match parse_with("x = [[[[1]]]]\n", &opts) {
        Err(err) => err.kind() == TomlErrorKind::QuotaExceeded,
        Ok(_) => false,
    };
    shallow_ok && deep_arr_blocked
}
```

## with_max_keys

[仕様を見る](../../../docs/System.Text.Toml/types/TomlQuota.md#with_max_keys)

```rust
use dotrs::System::Text::Toml::{ParseOptions, TomlErrorKind, TomlQuota, parse_with};

fn demo_with_max_keys() -> bool {
    let opts = ParseOptions::new().with_quota(TomlQuota::new().with_max_keys(3));
    let within_ok = parse_with("a = 1\nb = 2\nc = 3\n", &opts).is_ok();
    let over_blocked = match parse_with("a = 1\nb = 2\nc = 3\nd = 4\n", &opts) {
        Err(err) => err.kind() == TomlErrorKind::QuotaExceeded,
        Ok(_) => false,
    };
    within_ok && over_blocked
}
```

## with_max_array_len

[仕様を見る](../../../docs/System.Text.Toml/types/TomlQuota.md#with_max_array_len)

```rust
use dotrs::System::Text::Toml::{ParseOptions, TomlErrorKind, TomlQuota, parse_with};

fn demo_with_max_array_len() -> bool {
    let opts = ParseOptions::new().with_quota(TomlQuota::new().with_max_array_len(3));
    let within_ok = parse_with("items = [1, 2, 3]\n", &opts).is_ok();
    let over_blocked = match parse_with("items = [1, 2, 3, 4]\n", &opts) {
        Err(err) => err.kind() == TomlErrorKind::QuotaExceeded,
        Ok(_) => false,
    };
    within_ok && over_blocked
}
```
