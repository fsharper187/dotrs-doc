[サンプル集トップ](../index.md) > [System.Text.Json](./index.md) > JsonLinesReader ｜ [仕様リファレンスへ戻る](../../docs/System.Text.Json/JsonLinesReader.md)

# JsonLinesReader コード例

`JsonLinesReader<R>` の全 8 公開メソッドに関する Panic-Free なコンパイル可能コード例です。

## new
[仕様を見る](../../docs/System.Text.Json/JsonLinesReader.md#new)

```rust
use dotrs::prelude::*;

fn lines_new_example() -> JsonResult<Vec<i64>> {
    let payload = b"10\n20\n30\n";
    let mut reader = JsonLinesReader::new(Cursor::new(payload.as_slice()));
    let mut out = Vec::new();
    while let Some(v) = reader.next_item::<i64>()? {
        out.push(v);
    }
    Ok(out)
}
```

## with_options
[仕様を見る](../../docs/System.Text.Json/JsonLinesReader.md#with_options)

```rust
use dotrs::prelude::*;

fn lines_with_options_example() -> JsonResult<Vec<i64>> {
    let payload = b"// header comment\n[1, 2,]\n[3,]\n";
    let opts = JsonOptions::new()
        .with_allow_comments(true)
        .with_allow_trailing_commas(true);
    let mut reader = JsonLinesReader::with_options(Cursor::new(payload.as_slice()), opts);

    let mut sum = Vec::new();
    while let Some(arr) = reader.next_item::<Vec<i64>>()? {
        sum.extend(arr);
    }
    Ok(sum)
}
```

## line_number
[仕様を見る](../../docs/System.Text.Json/JsonLinesReader.md#line_number)

```rust
use dotrs::prelude::*;

fn lines_line_number_example() -> JsonResult<(usize, usize, usize)> {
    let payload = "\u{FEFF}\r\n  \n{\"id\":1}\r\n\n{\"id\":2}".as_bytes();
    let mut reader = JsonLinesReader::new(Cursor::new(payload));

    let initial = reader.line_number();
    let _first = reader.next_value()?;
    let line1 = reader.line_number();
    let _second = reader.next_value()?;
    let line2 = reader.line_number();

    Ok((initial, line1, line2))
}
```

## into_inner
[仕様を見る](../../docs/System.Text.Json/JsonLinesReader.md#into_inner)

```rust
use dotrs::prelude::*;

fn lines_into_inner_example() -> JsonResult<usize> {
    let payload = b"{\"ok\":true}\n";
    let mut reader = JsonLinesReader::new(Cursor::new(payload.as_slice()));
    let _ = reader.next_value()?;
    let inner_cursor = reader.into_inner();
    Ok(inner_cursor.position() as usize)
}
```

## next_value
[仕様を見る](../../docs/System.Text.Json/JsonLinesReader.md#next_value)

```rust
use dotrs::prelude::*;

fn lines_next_value_example() -> JsonResult<Option<u64>> {
    let payload = b"{\"count\":42}\n{\"count\":99}\n";
    let mut reader = JsonLinesReader::new(Cursor::new(payload.as_slice()));

    let first = reader.next_value()?;
    Ok(first
        .as_ref()
        .and_then(|v| v.pointer("/count"))
        .and_then(JsonValue::as_u64))
}
```

## next_item
[仕様を見る](../../docs/System.Text.Json/JsonLinesReader.md#next_item)

```rust
use dotrs::prelude::*;

#[derive(Debug, PartialEq, Eq)]
struct LogEntry {
    seq: u32,
    msg: String,
}

impl_json_struct!(LogEntry {
    seq: u32,
    msg: String,
});

fn lines_next_item_example() -> JsonResult<Vec<LogEntry>> {
    let payload = b"{\"seq\":1,\"msg\":\"start\"}\n{\"seq\":2,\"msg\":\"done\"}\n";
    let mut reader = JsonLinesReader::new(Cursor::new(payload.as_slice()));
    let mut items = Vec::new();
    while let Some(item) = reader.next_item::<LogEntry>()? {
        items.push(item);
    }
    Ok(items)
}
```

## next_value_async
[仕様を見る](../../docs/System.Text.Json/JsonLinesReader.md#next_value_async)

```rust
use dotrs::prelude::*;

fn lines_next_value_async_example() -> JsonResult<Vec<String>> {
    block_on(async {
        let payload = b"{\"name\":\"alpha\"}\n{\"name\":\"beta\"}\n";
        let mut reader = JsonLinesReader::new(Cursor::new(payload.as_slice()));
        let mut names = Vec::new();
        while let Some(val) = reader.next_value_async().await? {
            if let Some(name) = val.pointer("/name").and_then(JsonValue::as_str) {
                names.push(String::from(name));
            }
        }
        Ok(names)
    })
}
```

## next_item_async
[仕様を見る](../../docs/System.Text.Json/JsonLinesReader.md#next_item_async)

```rust
use dotrs::prelude::*;

#[derive(Debug, PartialEq, Eq)]
struct EventItem {
    id: u64,
    ok: bool,
}

impl_json_struct!(EventItem {
    id: u64,
    ok: bool,
});

fn lines_next_item_async_example() -> JsonResult<Vec<EventItem>> {
    block_on(async {
        let mut out = Vec::new();
        JsonSerializer::write_line_async(
            &mut out,
            &EventItem { id: 1, ok: true },
        )
        .await?;
        JsonSerializer::write_line_async(
            &mut out,
            &EventItem { id: 2, ok: false },
        )
        .await?;

        let mut reader = JsonLinesReader::new(Cursor::new(out));
        let mut items = Vec::new();
        while let Some(item) = reader.next_item_async::<EventItem>().await? {
            items.push(item);
        }
        Ok(items)
    })
}
```
