[サンプル集トップ](../../index.md) > [runtime](../index.md) > BareMetalFileStat ｜ [仕様リファレンスへ戻る](../../../docs/runtime/types/BareMetalFileStat.md)

# BareMetalFileStat コード例

## file

[仕様を見る](../../../docs/runtime/types/BareMetalFileStat.md#file)

```rust
use dotrs::runtime::BareMetalFileStat;

pub fn make_file_stat() -> BareMetalFileStat {
    BareMetalFileStat::file(1024)
}
```

## directory

[仕様を見る](../../../docs/runtime/types/BareMetalFileStat.md#directory)

```rust
use dotrs::runtime::BareMetalFileStat;

pub fn make_dir_stat() -> BareMetalFileStat {
    BareMetalFileStat::directory()
}
```

## with_readonly

[仕様を見る](../../../docs/runtime/types/BareMetalFileStat.md#with_readonly)

```rust
use dotrs::runtime::BareMetalFileStat;

pub fn make_readonly_file_stat() -> BareMetalFileStat {
    BareMetalFileStat::file(256).with_readonly(true)
}
```

## with_modified_unix_nanos

[仕様を見る](../../../docs/runtime/types/BareMetalFileStat.md#with_modified_unix_nanos)

```rust
use dotrs::runtime::BareMetalFileStat;

pub fn make_timestamped_stat() -> BareMetalFileStat {
    BareMetalFileStat::file(512).with_modified_unix_nanos(1_700_000_000_000_000_000)
}
```

## len

[仕様を見る](../../../docs/runtime/types/BareMetalFileStat.md#len)

```rust
use dotrs::runtime::BareMetalFileStat;

pub fn stat_len(stat: BareMetalFileStat) -> u64 {
    stat.len()
}
```

## is_empty

[仕様を見る](../../../docs/runtime/types/BareMetalFileStat.md#is_empty)

```rust
use dotrs::runtime::BareMetalFileStat;

pub fn stat_is_empty(stat: BareMetalFileStat) -> bool {
    stat.is_empty()
}
```

## is_file

[仕様を見る](../../../docs/runtime/types/BareMetalFileStat.md#is_file)

```rust
use dotrs::runtime::BareMetalFileStat;

pub fn stat_is_file(stat: BareMetalFileStat) -> bool {
    stat.is_file()
}
```

## is_dir

[仕様を見る](../../../docs/runtime/types/BareMetalFileStat.md#is_dir)

```rust
use dotrs::runtime::BareMetalFileStat;

pub fn stat_is_dir(stat: BareMetalFileStat) -> bool {
    stat.is_dir()
}
```

## is_readonly

[仕様を見る](../../../docs/runtime/types/BareMetalFileStat.md#is_readonly)

```rust
use dotrs::runtime::BareMetalFileStat;

pub fn stat_is_readonly(stat: BareMetalFileStat) -> bool {
    stat.is_readonly()
}
```

## modified_unix_nanos

[仕様を見る](../../../docs/runtime/types/BareMetalFileStat.md#modified_unix_nanos)

```rust
use dotrs::runtime::BareMetalFileStat;

pub fn stat_modified(stat: BareMetalFileStat) -> Option<i128> {
    stat.modified_unix_nanos()
}
```
