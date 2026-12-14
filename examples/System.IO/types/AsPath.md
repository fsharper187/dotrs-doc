[サンプル集トップ](../../index.md) > [System.IO](../index.md) > AsPath ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/AsPath.md)

# AsPath コード例

`AsPath` トレイトを用いた汎用パス受け取り関数と独自型への実装例です。

## as_path
[仕様を見る](../../../docs/System.IO/types/AsPath.md#as_path)

```rust
use dotrs::prelude::*;

fn inspect_extension(target: impl AsPath) -> Option<String> {
    let p = target.as_path();
    p.extension().map(String::from)
}

struct ConfigFilePath(&'static str);

impl AsPath for ConfigFilePath {
    fn as_path(&self) -> Path<'_> {
        Path::new(self.0)
    }
}

fn as_path_example() -> bool {
    let owned = String::from("/var/log/app.log");
    let buf = PathBuf::from("/tmp/sample.txt");
    let custom = ConfigFilePath("config.json");

    inspect_extension("settings.toml").as_deref() == Some("toml")
        && inspect_extension(&owned).as_deref() == Some("log")
        && inspect_extension(&buf).as_deref() == Some("txt")
        && inspect_extension(custom).as_deref() == Some("json")
}
```
