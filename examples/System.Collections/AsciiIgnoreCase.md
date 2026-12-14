[サンプル集トップ](../index.md) > [System.Collections](./index.md) > AsciiIgnoreCase ｜ [仕様リファレンスへ戻る](../../docs/System.Collections/AsciiIgnoreCase.md)

# AsciiIgnoreCase コード例

`AsciiIgnoreCase<S>` の全公開メソッドと、比較・ハッシュ・`Dictionary` / `HashSet` との連携例です。

## new
[仕様を見る](../../docs/System.Collections/AsciiIgnoreCase.md#new)

```rust
use core::cmp::Ordering;
use dotrs::prelude::*;

fn new_example() -> bool {
    const HEADER: AsciiIgnoreCase<&str> = AsciiIgnoreCase::new("Content-Type");
    let lower = AsciiIgnoreCase::new(String::from("content-type"));
    let host = AsciiIgnoreCase::new("Host");

    // 異なる内部型 (&str と String) でも比較でき、元の表記も維持される
    HEADER == lower && HEADER.cmp(&AsciiIgnoreCase::new("host")) == Ordering::Less && host.0 == "Host"
}
```

## into_inner
[仕様を見る](../../docs/System.Collections/AsciiIgnoreCase.md#into_inner)

```rust
use dotrs::prelude::*;

fn into_inner_example() -> String {
    let wrapped = AsciiIgnoreCase::new(String::from("X-Custom-Header"));
    wrapped.into_inner() // "X-Custom-Header"
}
```

## as_str
[仕様を見る](../../docs/System.Collections/AsciiIgnoreCase.md#as_str)

```rust
use dotrs::prelude::*;

fn as_str_example() -> bool {
    let mut headers: Dictionary<AsciiIgnoreCase<String>, i32> = Dictionary::new();
    headers.insert_str("Content-Length", 128);

    let mut set: HashSet<AsciiIgnoreCase<String>> = HashSet::new();
    set.insert_str("Accept-Encoding");

    let key = AsciiIgnoreCase::new("Accept");
    key.as_str() == "Accept"
        && headers.get_str("content-length") == Some(&128)
        && set.contains_str("accept-encoding")
}
```
