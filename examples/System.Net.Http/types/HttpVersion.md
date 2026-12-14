[サンプル集トップ](../../index.md) > [System.Net.Http](../index.md) > HttpVersion ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Http/types/HttpVersion.md)

# HttpVersion コード例

`HttpVersion` の定数・フィールド・トレイトおよび `new` メソッドに関する Panic-Free なコンパイル可能コード例です。

## new
[仕様を見る](../../../docs/System.Net.Http/types/HttpVersion.md#new)

```rust
use dotrs::prelude::*;

fn http_version_example() -> (String, bool, u8, u8) {
    const CUSTOM_V2: HttpVersion = HttpVersion::new(2, 0);
    let default_v = HttpVersion::default();
    let is_http11_or_newer = default_v >= HttpVersion::HTTP_11;
    let formatted = format!("{} vs {}", HttpVersion::HTTP_10, CUSTOM_V2);
    (formatted, is_http11_or_newer, default_v.major, default_v.minor)
}
```
