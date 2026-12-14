[サンプル集トップ](../../index.md) > [System](../index.md) > QueryParams ｜ [仕様リファレンスへ戻る](../../../docs/System/types/QueryParams.md)

# QueryParams コード例

`dotrs::System::QueryParams` の解析、重複キー管理、およびパーセントエンコード出力のサンプル集です。

## new
[仕様を見る](../../../docs/System/types/QueryParams.md#new)

```rust
use dotrs::prelude::*;

fn create_empty_params() {
    let params = QueryParams::new();
    Console::write_line(&format!("is_empty = {}", params.is_empty()));
}
```

## with_capacity
[仕様を見る](../../../docs/System/types/QueryParams.md#with_capacity)

```rust
use dotrs::prelude::*;

fn create_with_capacity() {
    let mut params = QueryParams::with_capacity(4);
    params.append("q", "dotrs").append("page", "1");
    Console::write_line(&format!("encoded = {params}"));
}
```

## parse
[仕様を見る](../../../docs/System/types/QueryParams.md#parse)

```rust
use dotrs::prelude::*;

fn parse_url_query() -> Result<(), UriError> {
    // URL クエリでは '+' はスペースへ変換されず '+' のまま保持されます
    let params = QueryParams::parse("?msg=hello+world%21&flag")?;
    Console::write_line(&format!("msg = {:?}", params.get("msg")));   // Some("hello+world!")
    Console::write_line(&format!("flag = {:?}", params.get("flag"))); // Some("")
    Ok(())
}
```

## parse_form_urlencoded
[仕様を見る](../../../docs/System/types/QueryParams.md#parse_form_urlencoded)

```rust
use dotrs::prelude::*;

fn parse_form_body() -> Result<(), UriError> {
    // フォームデータでは '+' が半角スペースへ、%2B が '+' へ変換されます
    let form = QueryParams::parse_form_urlencoded(
        "msg=hello+world%21&k=%E6%97%A5%E6%9C%AC%E8%AA%9E&plus=1%2B1",
    )?;
    Console::write_line(&format!(
        "msg={:?}, k={:?}, plus={:?}",
        form.get("msg"),
        form.get("k"),
        form.get("plus")
    ));
    Ok(())
}
```

## append
[仕様を見る](../../../docs/System/types/QueryParams.md#append)

```rust
use dotrs::prelude::*;

fn append_duplicate_keys() {
    let mut params = QueryParams::new();
    params.append("tag", "rust").append("tag", "no_std");
    Console::write_line(&format!("tags = {:?}", params.get_all("tag")));
}
```

## set
[仕様を見る](../../../docs/System/types/QueryParams.md#set)

```rust
use dotrs::prelude::*;

fn set_single_key() {
    let mut params = QueryParams::new();
    params.append("tag", "old1").append("tag", "old2").append("page", "1");
    params.set("tag", "latest");
    Console::write_line(&format!("encoded = {}", params.to_encoded_string())); // "tag=latest&page=1"
}
```

## remove
[仕様を見る](../../../docs/System/types/QueryParams.md#remove)

```rust
use dotrs::prelude::*;

fn remove_key() {
    let mut params = QueryParams::new();
    params.append("a", "1").append("b", "2").append("a", "3");
    let removed = params.remove("a"); // true (2件とも削除)
    Console::write_line(&format!("removed={removed}, remaining={}", params.len()));
}
```

## get
[仕様を見る](../../../docs/System/types/QueryParams.md#get)

```rust
use dotrs::prelude::*;

fn get_first_value() {
    let mut params = QueryParams::new();
    params.append("mode", "fast").append("mode", "safe");
    if let Some(first) = params.get("mode") {
        Console::write_line(&format!("first mode = {first}")); // "fast"
    }
}
```

## get_all
[仕様を見る](../../../docs/System/types/QueryParams.md#get_all)

```rust
use dotrs::prelude::*;

fn get_all_values() {
    let mut params = QueryParams::new();
    params.append("id", "10").append("id", "20");
    let ids = params.get_all("id");
    Console::write_line(&format!("ids = {ids:?}")); // ["10", "20"]
}
```

## contains
[仕様を見る](../../../docs/System/types/QueryParams.md#contains)

```rust
use dotrs::prelude::*;

fn check_contains() {
    let mut params = QueryParams::new();
    params.append("token", "abc");
    Console::write_line(&format!("has token = {}", params.contains("token")));
}
```

## len
[仕様を見る](../../../docs/System/types/QueryParams.md#len)

```rust
use dotrs::prelude::*;

fn count_pairs() {
    let mut params = QueryParams::new();
    params.append("k", "1").append("k", "2");
    Console::write_line(&format!("len = {}", params.len())); // 2
}
```

## is_empty
[仕様を見る](../../../docs/System/types/QueryParams.md#is_empty)

```rust
use dotrs::prelude::*;

fn check_empty() {
    let mut params = QueryParams::new();
    params.append("x", "1");
    params.clear();
    Console::write_line(&format!("is_empty = {}", params.is_empty())); // true
}
```

## clear
[仕様を見る](../../../docs/System/types/QueryParams.md#clear)

```rust
use dotrs::prelude::*;

fn clear_all_params() {
    let mut params = QueryParams::new();
    params.append("page", "1").append("sort", "asc");
    params.clear();
    Console::write_line(&format!("len after clear = {}", params.len()));
}
```

## iter
[仕様を見る](../../../docs/System/types/QueryParams.md#iter)

```rust
use dotrs::prelude::*;

fn iterate_params() {
    let mut params = QueryParams::new();
    params.append("q", "rust").append("lang", "ja");
    for (k, v) in params.iter() {
        Console::write_line(&format!("{k} = {v}"));
    }
}
```

## to_encoded_string
[仕様を見る](../../../docs/System/types/QueryParams.md#to_encoded_string)

```rust
use dotrs::prelude::*;

fn serialize_query() {
    let mut params = QueryParams::new();
    params.append("q", "Rust 標準 & a=b").append("page", "1");
    let query_str = params.to_encoded_string();
    Console::write_line(&format!("?{query_str}"));
}
```
