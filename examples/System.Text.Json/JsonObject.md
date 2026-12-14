[サンプル集トップ](../index.md) > [System.Text.Json](./index.md) > JsonObject ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Json/JsonObject.md)

# JsonObject コード例

`JsonObject` の全 14 公開メソッドおよび `Index<&str>` 実装の、`.unwrap()` 等を使わない Panic-Free なコンパイル可能コード例です。

## new
[仕様を見る](../../docs/System.Text.Json/JsonObject.md#new)

```rust
use dotrs::prelude::*;

fn new_example() -> JsonObject {
    const EMPTY: JsonObject = JsonObject::new();
    EMPTY
}
```

## with_capacity
[仕様を見る](../../docs/System.Text.Json/JsonObject.md#with_capacity)

```rust
use dotrs::prelude::*;

fn with_capacity_example() -> JsonObject {
    let mut obj = JsonObject::with_capacity(4);
    obj.insert("id", 1);
    obj.insert("name", "node-01");
    obj
}
```

## len
[仕様を見る](../../docs/System.Text.Json/JsonObject.md#len)

```rust
use dotrs::prelude::*;

fn len_example() -> usize {
    let mut obj = JsonObject::new();
    obj.insert("a", 1);
    obj.insert("b", 2);
    obj.len()
}
```

## count
[仕様を見る](../../docs/System.Text.Json/JsonObject.md#count)

```rust
use dotrs::prelude::*;

fn count_example() -> usize {
    let mut obj = JsonObject::new();
    obj.insert("host", "localhost");
    obj.count()
}
```

## is_empty
[仕様を見る](../../docs/System.Text.Json/JsonObject.md#is_empty)

```rust
use dotrs::prelude::*;

fn is_empty_example() -> bool {
    let obj = JsonObject::new();
    obj.is_empty()
}
```

## clear
[仕様を見る](../../docs/System.Text.Json/JsonObject.md#clear)

```rust
use dotrs::prelude::*;

fn clear_example() -> bool {
    let mut obj = JsonObject::new();
    obj.insert("temp", true);
    obj.clear();
    obj.is_empty()
}
```

## insert
[仕様を見る](../../docs/System.Text.Json/JsonObject.md#insert)

```rust
use dotrs::prelude::*;

fn insert_example() -> (Option<JsonValue>, Option<JsonValue>) {
    let mut obj = JsonObject::new();
    let first = obj.insert("port", 8080);
    // 既存キーの上書きは元の位置を保ったまま古い値を返す
    let updated = obj.insert("port", 8443);
    (first, updated)
}
```

## get
[仕様を見る](../../docs/System.Text.Json/JsonObject.md#get)

```rust
use dotrs::prelude::*;

fn get_example() -> Option<u64> {
    let mut obj = JsonObject::new();
    obj.insert("timeout", 30u64);
    obj.get("timeout").and_then(JsonValue::as_u64)
}
```

## get_ignore_case
[仕様を見る](../../docs/System.Text.Json/JsonObject.md#get_ignore_case)

```rust
use dotrs::prelude::*;

fn get_ignore_case_example() -> bool {
    let mut obj = JsonObject::new();
    obj.insert("Content-Type", "application/json");
    obj.get_ignore_case("content-type").and_then(JsonValue::as_str) == Some("application/json")
}
```

## get_mut
[仕様を見る](../../docs/System.Text.Json/JsonObject.md#get_mut)

```rust
use dotrs::prelude::*;

fn get_mut_example() -> Option<i64> {
    let mut obj = JsonObject::new();
    obj.insert("counter", 1);
    if let Some(val) = obj.get_mut("counter") {
        *val = JsonValue::from(2);
    }
    obj.get("counter").and_then(JsonValue::as_i64)
}
```

## contains_key
[仕様を見る](../../docs/System.Text.Json/JsonObject.md#contains_key)

```rust
use dotrs::prelude::*;

fn contains_key_example() -> bool {
    let mut obj = JsonObject::new();
    obj.insert("remark", JsonValue::Null);
    obj.contains_key("remark") && !obj.contains_key("missing")
}
```

## remove
[仕様を見る](../../docs/System.Text.Json/JsonObject.md#remove)

```rust
use dotrs::prelude::*;

fn remove_example() -> (Option<JsonValue>, bool) {
    let mut obj = JsonObject::new();
    obj.insert("secret", "token-xyz");
    let removed = obj.remove("secret");
    (removed, !obj.contains_key("secret"))
}
```

## iter
[仕様を見る](../../docs/System.Text.Json/JsonObject.md#iter)

```rust
use dotrs::prelude::*;

fn iter_example() -> Vec<String> {
    let mut obj = JsonObject::new();
    obj.insert("third", 3);
    obj.insert("first", 1);
    obj.insert("second", 2);

    obj.iter().map(|(k, _)| k.clone()).collect()
}
```

## iter_mut
[仕様を見る](../../docs/System.Text.Json/JsonObject.md#iter_mut)

```rust
use dotrs::prelude::*;

fn iter_mut_example() -> JsonObject {
    let mut obj = JsonObject::new();
    obj.insert("a", 10);
    obj.insert("b", 20);

    for (_, v) in obj.iter_mut() {
        if let Some(n) = v.as_i64() {
            *v = JsonValue::from(n * 2);
        }
    }
    obj
}
```

## index_str
[仕様を見る](../../docs/System.Text.Json/JsonObject.md#index_str)

```rust
use dotrs::prelude::*;

fn index_str_example() -> bool {
    let mut obj = JsonObject::new();
    obj.insert("active", true);
    obj["active"].as_bool() == Some(true) && obj["missing"].is_null()
}
```
