[サンプル集トップ](../../index.md) > [System.IO](../index.md) > PathComponent ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/PathComponent.md)

# PathComponent コード例

`PathComponent<'a>` と `PathComponents<'a>` の全公開メソッドの Panic-Free なコード例です。

## path_components_as_path
[仕様を見る](../../../docs/System.IO/types/PathComponent.md#path_components_as_path)

```rust
use dotrs::prelude::*;

fn path_components_as_path_example() -> Option<&'static str> {
    let mut comps = Path::new("/var/log/app.log/").components();
    // RootDir と "var" を消費した後の残余パスを Path として取得
    let _ = comps.next()?;
    let _ = comps.next()?;
    let rest: Path<'_> = comps.as_path();
    Some(rest.as_str()) // "log/app.log"
}
```

## path_components_as_str
[仕様を見る](../../../docs/System.IO/types/PathComponent.md#path_components_as_str)

```rust
use dotrs::prelude::*;

fn path_components_as_str_example() -> bool {
    let mut comps = Path::new("sub/dir/file.txt").components();
    let _ = comps.next(); // Normal("sub")
    let remaining = comps.as_str(); // "dir/file.txt"
    while comps.next().is_some() {}
    remaining == "dir/file.txt" && comps.as_str().is_empty()
}
```

## path_components_next
[仕様を見る](../../../docs/System.IO/types/PathComponent.md#path_components_next)

```rust
use dotrs::System::IO::PathComponent;
use dotrs::prelude::*;

fn path_components_next_example() -> bool {
    let mut comps = Path::new("D:\\a//./b\\..\\file.txt").components();
    let mut labels = Vec::new();
    while let Some(comp) = comps.next() {
        match comp {
            PathComponent::Prefix(p) => labels.push(format!("Prefix:{p}")),
            PathComponent::RootDir => labels.push(String::from("Root")),
            PathComponent::CurDir => labels.push(String::from("Cur")),
            PathComponent::ParentDir => labels.push(String::from("Parent")),
            PathComponent::Normal(s) => labels.push(format!("Normal:{s}")),
        }
    }
    labels.len() == 6
}
```
