[サンプル集トップ](../index.md) > [System](./index.md) > Version ｜ [仕様リファレンスへ戻る](../../docs/System/Version.md)

# Version コード例

`dotrs::System::Version` の生成、各要素の取得、文字列構文解析、および順序比較のサンプル集です。

## new
[仕様を見る](../../docs/System/Version.md#new)

```rust
use dotrs::prelude::*;

fn create_two_part_version() {
    const V: Version = Version::new(2, 5);
    let formatted = V.to_string(); // "2.5"
    Console::write_line(&format!("version = {formatted}"));
}
```

## with_build
[仕様を見る](../../docs/System/Version.md#with_build)

```rust
use dotrs::prelude::*;

fn create_three_part_version() {
    let v = Version::with_build(1, 2, 3);
    Console::write_line(&format!("version = {v}")); // "1.2.3"
}
```

## with_revision
[仕様を見る](../../docs/System/Version.md#with_revision)

```rust
use dotrs::prelude::*;

fn create_four_part_version() {
    let v = Version::with_revision(1, 2, 0, 14);
    Console::write_line(&format!("version = {v}")); // "1.2.0.14"
}
```

## major
[仕様を見る](../../docs/System/Version.md#major)

```rust
use dotrs::prelude::*;

fn read_major() {
    let v = Version::with_build(3, 1, 0);
    let major = v.major(); // 3
    Console::write_line(&format!("major = {major}"));
}
```

## minor
[仕様を見る](../../docs/System/Version.md#minor)

```rust
use dotrs::prelude::*;

fn read_minor() {
    let v = Version::with_build(3, 1, 0);
    let minor = v.minor(); // 1
    Console::write_line(&format!("minor = {minor}"));
}
```

## build
[仕様を見る](../../docs/System/Version.md#build)

```rust
use dotrs::prelude::*;

fn read_build() {
    let two_part = Version::new(1, 0);
    let three_part = Version::with_build(1, 0, 42);

    if let Some(b) = three_part.build() {
        Console::write_line(&format!("build = {b}"));
    }
    if two_part.build().is_none() {
        Console::write_line("2 要素バージョンには build がありません");
    }
}
```

## revision
[仕様を見る](../../docs/System/Version.md#revision)

```rust
use dotrs::prelude::*;

fn read_revision() {
    let v = Version::with_revision(1, 2, 3, 9);
    match v.revision() {
        Some(rev) => Console::write_line(&format!("revision = {rev}")),
        None => Console::write_line("revision は未設定です"),
    }
}
```

## parse
[仕様を見る](../../docs/System/Version.md#parse)

```rust
use dotrs::System::VersionParseError;
use dotrs::prelude::*;

fn parse_and_compare() -> Result<(), VersionParseError> {
    let min_req = Version::parse("1.2.0")?;
    let current = " 1.2.0.1 ".parse::<Version>()?;

    if current > min_req {
        Console::write_line(&format!("{current} は {min_req} より新しいバージョンです"));
    }

    if let Err(err) = Version::parse("1.+2") {
        Console::write_line(&format!("構文解析エラー: {err}"));
    }
    Ok(())
}
```

## try_parse
[仕様を見る](../../docs/System/Version.md#try_parse)

```rust
use dotrs::prelude::*;

fn try_parse_versions() {
    let inputs = ["1.2", "1.2.0", "invalid", "1.2.3.4.5"];
    for input in inputs {
        match Version::try_parse(input) {
            Some(v) => Console::write_line(&format!("有効: {v}")),
            None => Console::write_line(&format!("無効: {input}")),
        }
    }
}
```
