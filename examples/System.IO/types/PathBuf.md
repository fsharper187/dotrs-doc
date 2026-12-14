[サンプル集トップ](../../index.md) > [System.IO](../index.md) > PathBuf ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/PathBuf.md)

# PathBuf コード例

`PathBuf` の全 25 公開メソッドの Panic-Free なコード例です。

## new
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#new)

```rust
use dotrs::prelude::*;

fn new_example() -> bool {
    const EMPTY: PathBuf = PathBuf::new();
    EMPTY.as_str().is_empty()
}
```

## as_path
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#as_path)

```rust
use dotrs::prelude::*;

fn as_path_example() -> Option<&'static str> {
    let buf = PathBuf::from("/var/log/app.log");
    let borrowed: Path<'_> = buf.as_path();
    if borrowed.is_absolute() {
        return Some("absolute");
    }
    None
}
```

## as_str
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#as_str)

```rust
use dotrs::prelude::*;

fn as_str_example() -> usize {
    let buf = PathBuf::from("config.json");
    buf.as_str().len() // 11
}
```

## into_string
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#into_string)

```rust
use dotrs::prelude::*;

fn into_string_example() -> String {
    let mut buf = PathBuf::from("/tmp");
    buf.push("sample.txt");
    buf.into_string()
}
```

## push
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#push)

```rust
use dotrs::prelude::*;

fn push_example() -> PathBuf {
    let mut buf = PathBuf::from("/var/log");
    buf.push("app");
    buf.push("server.log");
    // 絶対パスを push すると全体が置き換わる
    let mut replaced = buf.clone();
    replaced.push("/tmp/override.log");
    replaced
}
```

## pop
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#pop)

```rust
use dotrs::prelude::*;

fn pop_example() -> (bool, String) {
    let mut buf = PathBuf::from("/var/log/app.log");
    let popped = buf.pop(); // true -> "/var/log"
    (popped, buf.into_string())
}
```

## set_extension
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#set_extension)

```rust
use dotrs::prelude::*;

fn set_extension_example() -> (bool, String) {
    let mut buf = PathBuf::from("/var/log/app.log");
    let changed = buf.set_extension("txt"); // true -> "/var/log/app.txt"
    (changed, buf.into_string())
}
```

## join
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#join)

```rust
use dotrs::prelude::*;

fn join_example() -> PathBuf {
    let root = PathBuf::from("/var/log");
    root.join("daily/app.log")
}
```

## with_extension
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#with_extension)

```rust
use dotrs::prelude::*;

fn with_extension_example() -> PathBuf {
    let buf = PathBuf::from("report.xlsx");
    buf.with_extension(".csv")
}
```

## file_name
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#file_name)

```rust
use dotrs::prelude::*;

fn file_name_example() -> bool {
    let buf = PathBuf::from("/tmp/sample.txt");
    buf.file_name() == Some("sample.txt")
}
```

## file_stem
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#file_stem)

```rust
use dotrs::prelude::*;

fn file_stem_example() -> bool {
    let buf = PathBuf::from("/tmp/sample.txt");
    buf.file_stem() == Some("sample")
}
```

## extension
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#extension)

```rust
use dotrs::prelude::*;

fn extension_example() -> bool {
    let buf = PathBuf::from("/tmp/sample.txt");
    buf.extension() == Some("txt")
}
```

## parent
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#parent)

```rust
use dotrs::prelude::*;

fn parent_example() -> bool {
    let buf = PathBuf::from("/var/log/app.log");
    buf.parent().map(|p| p.as_str()) == Some("/var/log")
}
```

## is_absolute
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#is_absolute)

```rust
use dotrs::prelude::*;

fn is_absolute_example() -> bool {
    PathBuf::from("/var/log/app.log").is_absolute()
}
```

## is_relative
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#is_relative)

```rust
use dotrs::prelude::*;

fn is_relative_example() -> bool {
    PathBuf::from("config.json").is_relative()
}
```

## components
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#components)

```rust
use dotrs::System::IO::PathComponent;
use dotrs::prelude::*;

fn components_example() -> usize {
    let buf = PathBuf::from("/var/./log/../log/app.log");
    let count = buf
        .components()
        .filter(|c| matches!(c, PathComponent::Normal(_)))
        .count();
    count
}
```

## normalize
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#normalize)

```rust
use dotrs::prelude::*;

fn normalize_example() -> PathBuf {
    let buf = PathBuf::from("/var/log/../cache/./app.log");
    buf.normalize()
}
```

## starts_with
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#starts_with)

```rust
use dotrs::prelude::*;

fn starts_with_example() -> bool {
    let buf = PathBuf::from("/var/log/app.log");
    buf.starts_with("/var/log") && !buf.starts_with("/var/lo")
}
```

## ends_with
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#ends_with)

```rust
use dotrs::prelude::*;

fn ends_with_example() -> bool {
    let buf = PathBuf::from("/var/log/app.log");
    buf.ends_with("log/app.log")
}
```

## strip_prefix
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#strip_prefix)

```rust
use dotrs::prelude::*;

fn strip_prefix_example() -> bool {
    let buf = PathBuf::from("/var/log/app.log");
    buf.strip_prefix("/var").map(|p| p.as_str()) == Some("log/app.log")
}
```

## relative_to
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#relative_to)

```rust
use dotrs::prelude::*;

fn relative_to_example() -> Option<String> {
    let target = PathBuf::from("/var/log/app.log");
    let rel = target.relative_to("/var/cache")?;
    Some(rel.into_string())
}
```

## exists
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#exists)

```rust
use dotrs::prelude::*;

fn exists_example() -> IoResult<bool> {
    let tmp = Path::temp_dir()?;
    Ok(tmp.exists())
}
```

## is_file
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#is_file)

```rust
use dotrs::prelude::*;

fn is_file_example(path: &PathBuf) -> bool {
    path.is_file()
}
```

## is_dir
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#is_dir)

```rust
use dotrs::prelude::*;

fn is_dir_example() -> IoResult<bool> {
    let tmp = Path::temp_dir()?;
    Ok(tmp.is_dir())
}
```

## canonicalize
[仕様を見る](../../../docs/System.IO/types/PathBuf.md#canonicalize)

```rust
use dotrs::prelude::*;

fn canonicalize_example() -> IoResult<PathBuf> {
    let mut tmp = Path::temp_dir()?;
    tmp.push(".");
    tmp.canonicalize()
}
```
