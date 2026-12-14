[サンプル集トップ](../../index.md) > [System.IO](../index.md) > Lines ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/Lines.md)

# Lines コード例

`Lines<B>` のイテレーションおよび全公開メソッドのコンパイル可能な Panic-Free コード例です。

## get_ref
[仕様を見る](../../../docs/System.IO/types/Lines.md#get_ref)

```rust
use dotrs::System::IO::Lines;
use dotrs::prelude::*;

fn inspect_buffered_lines() -> IoResult<Vec<String>> {
    let mut lines: Lines<BufReader<&[u8]>> = BufReader::new(b"first\r\nsecond\n".as_slice()).lines();
    let _buf_cap = lines.get_ref().capacity();

    let mut out = Vec::new();
    for item in &mut lines {
        out.push(item?);
    }
    Ok(out)
}
```

## get_mut
[仕様を見る](../../../docs/System.IO/types/Lines.md#get_mut)

```rust
use dotrs::prelude::*;

fn read_first_line_then_peek() -> IoResult<(Option<String>, usize)> {
    let mut lines = BufReader::new(b"line1\nline2\n".as_slice()).lines();
    let first = match lines.next() {
        Some(res) => Some(res?),
        None => None,
    };
    let remaining_buffered = lines.get_mut().fill_buf()?.len();
    Ok((first, remaining_buffered))
}
```

## into_inner
[仕様を見る](../../../docs/System.IO/types/Lines.md#into_inner)

```rust
use dotrs::prelude::*;

fn split_header_and_body() -> IoResult<(Vec<String>, Vec<u8>)> {
    let data = b"Content-Type: text/plain\r\n\r\nBODY_BYTES";
    let mut lines = BufReader::new(data.as_slice()).lines();

    let mut headers = Vec::new();
    for line_res in &mut lines {
        let line = line_res?;
        if line.is_empty() {
            break;
        }
        headers.push(line);
    }

    let mut reader = lines.into_inner();
    let mut body = Vec::new();
    let _ = reader.read_to_end(&mut body)?;
    Ok((headers, body))
}
```
