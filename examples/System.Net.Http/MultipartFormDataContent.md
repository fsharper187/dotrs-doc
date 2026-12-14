[サンプル集トップ](../index.md) > [System.Net.Http](./index.md) > MultipartFormDataContent ｜ [仕様リファレンスへ戻る](../../docs/System.Net.Http/MultipartFormDataContent.md)

# MultipartFormDataContent コード例

`dotrs::System::Net::Http::MultipartFormDataContent` の全公開メソッドに対応するコンパイル可能な Panic-Free コード例です。

## create
[仕様を見る](../../docs/System.Net.Http/MultipartFormDataContent.md#create)

```rust
use dotrs::prelude::*;

fn new_random_multipart() -> IoResult<MultipartFormDataContent> {
    MultipartFormDataContent::create()
}
```

## with_boundary
[仕様を見る](../../docs/System.Net.Http/MultipartFormDataContent.md#with_boundary)

```rust
use dotrs::prelude::*;

fn new_fixed_multipart() -> HttpResult<MultipartFormDataContent> {
    MultipartFormDataContent::with_boundary("dotrs-boundary-001")
}
```

## boundary
[仕様を見る](../../docs/System.Net.Http/MultipartFormDataContent.md#boundary)

```rust
use dotrs::prelude::*;

fn inspect_boundary() -> IoResult<()> {
    let mp = MultipartFormDataContent::create()?;
    Console::write_line(mp.boundary());
    Ok(())
}
```

## content_type_header
[仕様を見る](../../docs/System.Net.Http/MultipartFormDataContent.md#content_type_header)

```rust
use dotrs::prelude::*;

fn build_content_type() -> HttpResult<String> {
    let mp = MultipartFormDataContent::with_boundary("fixed-01")?;
    Ok(mp.content_type_header())
}
```

## len
[仕様を見る](../../docs/System.Net.Http/MultipartFormDataContent.md#len)

```rust
use dotrs::prelude::*;

fn count_parts() -> HttpResult<usize> {
    let mut mp = MultipartFormDataContent::with_boundary("b1")?;
    mp.add_text("field1", "alpha")?
        .add_text("field2", "beta")?;
    Ok(mp.len())
}
```

## is_empty
[仕様を見る](../../docs/System.Net.Http/MultipartFormDataContent.md#is_empty)

```rust
use dotrs::prelude::*;

fn check_empty_multipart() -> HttpResult<bool> {
    let mp = MultipartFormDataContent::with_boundary("b1")?;
    Ok(mp.is_empty())
}
```

## add_text
[仕様を見る](../../docs/System.Net.Http/MultipartFormDataContent.md#add_text)

```rust
use dotrs::prelude::*;

fn add_text_fields() -> HttpResult<MultipartFormDataContent> {
    let mut mp = MultipartFormDataContent::with_boundary("text-mp")?;
    mp.add_text("title", "日本語タイトル")?
        .add_text("author", "dotrs")?;
    Ok(mp)
}
```

## add_bytes
[仕様を見る](../../docs/System.Net.Http/MultipartFormDataContent.md#add_bytes)

```rust
use dotrs::prelude::*;

fn add_binary_file() -> HttpResult<MultipartFormDataContent> {
    let mut mp = MultipartFormDataContent::with_boundary("bin-mp")?;
    mp.add_bytes(
        "attachment",
        Some("sample.bin"),
        Some("application/octet-stream"),
        vec![0xDE, 0xAD, 0xBE, 0xEF],
    )?;
    Ok(mp)
}
```

## add_stream
[仕様を見る](../../docs/System.Net.Http/MultipartFormDataContent.md#add_stream)

```rust
use dotrs::prelude::*;

fn add_streaming_file() -> HttpResult<MultipartFormDataContent> {
    let data = b"stream-upload-bytes".to_vec();
    let len = data.len() as u64;
    let stream = StreamContent::from_sized_reader(Cursor::new(data), len);

    let mut mp = MultipartFormDataContent::with_boundary("stream-mp")?;
    mp.add_stream("upload", Some("payload.dat"), None, stream)?;
    Ok(mp)
}
```

## to_http_content
[仕様を見る](../../docs/System.Net.Http/MultipartFormDataContent.md#to_http_content)

```rust
use dotrs::prelude::*;

fn render_in_memory_multipart() -> HttpResult<HttpContent> {
    let mut mp = MultipartFormDataContent::with_boundary("mem-mp")?;
    mp.add_text("name", "dotrs")?
        .add_bytes("data", Some("hello.txt"), Some("text/plain"), b"hello".to_vec())?;
    mp.to_http_content()
}
```

## into_http_content
[仕様を見る](../../docs/System.Net.Http/MultipartFormDataContent.md#into_http_content)

```rust
use dotrs::prelude::*;

fn consume_into_http_content() -> HttpResult<HttpContent> {
    let mut mp = MultipartFormDataContent::with_boundary("consume-mp")?;
    mp.add_text("mode", "sync")?;
    mp.into_http_content()
}
```

## into_stream_content
[仕様を見る](../../docs/System.Net.Http/MultipartFormDataContent.md#into_stream_content)

```rust
use dotrs::prelude::*;

fn convert_to_streaming_body() -> HttpResult<StreamContent> {
    let mut mp = MultipartFormDataContent::with_boundary("mixed-mp")?;
    mp.add_text("meta", "v1")?
        .add_stream(
            "file",
            Some("chunked.bin"),
            Some("application/octet-stream"),
            StreamContent::from_reader(Cursor::new(b"unknown-length".to_vec())),
        )?;
    Ok(mp.into_stream_content())
}
```
