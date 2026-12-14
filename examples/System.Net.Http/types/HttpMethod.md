[サンプル集トップ](../../index.md) > [System.Net.Http](../index.md) > HttpMethod ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Http/types/HttpMethod.md)

# HttpMethod コード例

`HttpMethod` のバリアント分岐および全 2 公開メソッドに関する Panic-Free なコンパイル可能コード例です。

## as_str
[仕様を見る](../../../docs/System.Net.Http/types/HttpMethod.md#as_str)

```rust
use dotrs::prelude::*;

fn http_method_as_str_example() -> (&'static str, &'static str) {
    const GET_STR: &str = HttpMethod::Get.as_str();
    let patch_str = HttpMethod::Patch.as_str();
    (GET_STR, patch_str)
}
```

## parse
[仕様を見る](../../../docs/System.Net.Http/types/HttpMethod.md#parse)

```rust
use dotrs::prelude::*;

fn http_method_parse_example(raw: &str) -> HttpResult<&'static str> {
    let method = HttpMethod::parse(raw)?;
    match method {
        HttpMethod::Get | HttpMethod::Head => Ok("読み取り系メソッド"),
        HttpMethod::Post | HttpMethod::Put | HttpMethod::Patch | HttpMethod::Delete => {
            Ok("更新系メソッド")
        }
        HttpMethod::Options | HttpMethod::Trace | HttpMethod::Connect => Ok("制御系メソッド"),
    }
}
```
