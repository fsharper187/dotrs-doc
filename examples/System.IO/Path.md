[サンプル集トップ](../index.md) > [System.IO](./index.md) > Path ｜ [仕様リファレンスへ戻る](../../docs/System.IO/Path.md)

# Path コード例

`Path<'a>` の全 23 公開メソッドおよび定数 `MAIN_SEPARATOR` の Panic-Free なコード例です。

## new
[仕様を見る](../../docs/System.IO/Path.md#new)

```rust
use dotrs::prelude::*;

fn new_example() -> &'static str {
    const CONFIG_PATH: Path<'static> = Path::new("/var/log/app.log");
    CONFIG_PATH.as_str()
}
```

## as_str
[仕様を見る](../../docs/System.IO/Path.md#as_str)

```rust
use dotrs::prelude::*;

fn as_str_example() -> &'static str {
    let p = Path::new("config.json");
    p.as_str() // "config.json"
}
```

## to_path_buf
[仕様を見る](../../docs/System.IO/Path.md#to_path_buf)

```rust
use dotrs::prelude::*;

fn to_path_buf_example() -> PathBuf {
    let p = Path::new("/tmp/sample");
    let mut owned = p.to_path_buf();
    owned.push("data.bin");
    owned
}
```

## is_absolute
[仕様を見る](../../docs/System.IO/Path.md#is_absolute)

```rust
use dotrs::prelude::*;

fn is_absolute_example() -> bool {
    Path::new("/var/log/app.log").is_absolute()
        && Path::new("D:\\work\\app").is_absolute()
        && !Path::new("sub/config.json").is_absolute()
        && !Path::new("D:rel.txt").is_absolute()
}
```

## is_relative
[仕様を見る](../../docs/System.IO/Path.md#is_relative)

```rust
use dotrs::prelude::*;

fn is_relative_example() -> bool {
    Path::new("sub/config.json").is_relative()
        && !Path::new("/tmp/sample.txt").is_relative()
}
```

## components
[仕様を見る](../../docs/System.IO/Path.md#components)

```rust
use dotrs::System::IO::PathComponent;
use dotrs::prelude::*;

fn components_example() -> Vec<PathComponent<'static>> {
    Path::new("D:\\a//./b\\..\\file.txt").components().collect()
}
```

## normalize
[仕様を見る](../../docs/System.IO/Path.md#normalize)

```rust
use dotrs::System::IO::MAIN_SEPARATOR;
use dotrs::prelude::*;

fn normalize_example() -> (PathBuf, char) {
    let normalized = Path::new("/a/./b/../c/").normalize();
    // 論理正規化後の区切り文字には MAIN_SEPARATOR が使われる
    (normalized, MAIN_SEPARATOR)
}
```

## starts_with
[仕様を見る](../../docs/System.IO/Path.md#starts_with)

```rust
use dotrs::prelude::*;

fn starts_with_example() -> bool {
    let p = Path::new("/var/app/sub");
    let boundary_safe = !Path::new("/var/app2").starts_with("/var/app");
    let win_case_insensitive = Path::new("D:\\Dev\\App\\main.rs").starts_with("d:/Dev/App");
    p.starts_with("/var/app") && boundary_safe && win_case_insensitive
}
```

## ends_with
[仕様を見る](../../docs/System.IO/Path.md#ends_with)

```rust
use dotrs::prelude::*;

fn ends_with_example() -> bool {
    let p = Path::new("/a/b/c.txt");
    p.ends_with("b/c.txt") && !Path::new("/a/b/xc.txt").ends_with("c.txt")
}
```

## strip_prefix
[仕様を見る](../../docs/System.IO/Path.md#strip_prefix)

```rust
use dotrs::prelude::*;

fn strip_prefix_example() -> Option<&'static str> {
    let p = Path::new("/var/app/sub/file.txt");
    let stripped = p.strip_prefix("/var/app")?;
    Some(stripped.as_str()) // "sub/file.txt"
}
```

## relative_to
[仕様を見る](../../docs/System.IO/Path.md#relative_to)

```rust
use dotrs::prelude::*;

fn relative_to_example() -> Option<PathBuf> {
    let target = Path::new("/a/b/c.txt");
    let rel = target.relative_to("/a/d/e")?;
    // 異なるドライブ間など算出不能時は None
    if Path::new("D:\\a").relative_to("E:\\a").is_none() {
        return Some(rel);
    }
    None
}
```

## file_name
[仕様を見る](../../docs/System.IO/Path.md#file_name)

```rust
use dotrs::prelude::*;

fn file_name_example() -> Option<&'static str> {
    Path::new("/var/log/app.log").file_name() // Some("app.log")
}
```

## file_stem
[仕様を見る](../../docs/System.IO/Path.md#file_stem)

```rust
use dotrs::prelude::*;

fn file_stem_example() -> bool {
    Path::new("/var/log/app.log").file_stem() == Some("app")
        && Path::new(".gitignore").file_stem() == Some(".gitignore")
}
```

## extension
[仕様を見る](../../docs/System.IO/Path.md#extension)

```rust
use dotrs::prelude::*;

fn extension_example() -> bool {
    Path::new("report.xlsx").extension() == Some("xlsx")
        && Path::new(".gitignore").extension().is_none()
}
```

## parent
[仕様を見る](../../docs/System.IO/Path.md#parent)

```rust
use dotrs::prelude::*;

fn parent_example() -> Option<&'static str> {
    let parent = Path::new("/var/log/app.log").parent()?;
    Some(parent.as_str()) // "/var/log"
}
```

## join
[仕様を見る](../../docs/System.IO/Path.md#join)

```rust
use dotrs::prelude::*;

fn join_example() -> PathBuf {
    let base = Path::new("/var/log");
    base.join("app.log")
}
```

## with_extension
[仕様を見る](../../docs/System.IO/Path.md#with_extension)

```rust
use dotrs::prelude::*;

fn with_extension_example() -> (PathBuf, PathBuf) {
    let p = Path::new("sub/report.xlsx");
    let csv = p.with_extension(".csv");
    let no_ext = p.with_extension("");
    (csv, no_ext)
}
```

## exists
[仕様を見る](../../docs/System.IO/Path.md#exists)

```rust
use dotrs::prelude::*;

fn exists_example() -> IoResult<bool> {
    let tmp = Path::temp_dir()?;
    Ok(tmp.as_path().exists())
}
```

## is_file
[仕様を見る](../../docs/System.IO/Path.md#is_file)

```rust
use dotrs::prelude::*;

fn is_file_example(path: Path<'_>) -> bool {
    path.is_file()
}
```

## is_dir
[仕様を見る](../../docs/System.IO/Path.md#is_dir)

```rust
use dotrs::prelude::*;

fn is_dir_example() -> IoResult<bool> {
    let tmp = Path::temp_dir()?;
    Ok(tmp.as_path().is_dir())
}
```

## canonicalize
[仕様を見る](../../docs/System.IO/Path.md#canonicalize)

```rust
use dotrs::prelude::*;

fn canonicalize_example() -> IoResult<PathBuf> {
    let tmp = Path::temp_dir()?;
    tmp.as_path().join(".").as_path().canonicalize()
}
```

## combine
[仕様を見る](../../docs/System.IO/Path.md#combine)

```rust
use dotrs::prelude::*;

fn combine_example() -> PathBuf {
    Path::combine("/var/log", "sub/app.log")
}
```

## temp_dir
[仕様を見る](../../docs/System.IO/Path.md#temp_dir)

```rust
use dotrs::prelude::*;

fn temp_dir_example() -> IoResult<PathBuf> {
    let tmp = Path::temp_dir()?;
    Ok(tmp.join("dotrs_work"))
}
```
