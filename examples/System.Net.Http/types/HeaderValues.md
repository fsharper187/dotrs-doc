[サンプル集トップ](../../index.md) > [System.Net.Http](../index.md) > HeaderValues ｜ [仕様リファレンスへ戻る](../../../docs/System.Net.Http/types/HeaderValues.md)

# HeaderValues コード例

`HeaderValues<'a>` の `Iterator::next` および複数値ヘッダー列挙に関する Panic-Free なコンパイル可能コード例です。

## next
[仕様を見る](../../../docs/System.Net.Http/types/HeaderValues.md#next)

```rust
use dotrs::System::Net::Http::HeaderValues;
use dotrs::prelude::*;

fn collect_set_cookies<'a>(headers: &'a HttpHeaders) -> Vec<&'a str> {
    let mut values: HeaderValues<'a> = headers.get_all("Set-Cookie");
    let mut collected = Vec::new();
    while let Some(v) = values.next() {
        collected.push(v);
    }
    collected
}

fn header_values_roundtrip() -> HttpResult<Vec<String>> {
    let mut headers = HttpHeaders::new();
    headers.try_add("Set-Cookie", "sid=abc; HttpOnly")?;
    headers.try_add("set-cookie", "theme=dark; Path=/")?;

    let items: Vec<String> = headers.get_all("SET-COOKIE").map(String::from).collect();
    Ok(items)
}
```
