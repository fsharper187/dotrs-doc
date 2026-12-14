[サンプル集トップ](../index.md) > [System.IO](./index.md) > BufReader ｜ [仕様リファレンスへ戻る](../../docs/System.IO/BufReader.md)

# BufReader コード例

`BufReader<R>` の全固有メソッドおよびトレイト実装メソッドの Panic-Free なコード例です。

## new
[仕様を見る](../../docs/System.IO/BufReader.md#new)

```rust
use dotrs::prelude::*;

fn new_example() -> usize {
    let reader = BufReader::new(b"hello".as_slice());
    reader.capacity() // 8192 (8 KiB)
}
```

## with_capacity
[仕様を見る](../../docs/System.IO/BufReader.md#with_capacity)

```rust
use dotrs::prelude::*;

fn with_capacity_example() -> (usize, usize) {
    let custom = BufReader::with_capacity(64, b"data".as_slice());
    // 0 指定時は 1 に安全クランプされる
    let clamped = BufReader::with_capacity(0, b"data".as_slice());
    (custom.capacity(), clamped.capacity()) // (64, 1)
}
```

## get_ref
[仕様を見る](../../docs/System.IO/BufReader.md#get_ref)

```rust
use dotrs::prelude::*;

fn get_ref_example() -> u64 {
    let cur = Cursor::new(b"ABCDE".as_slice());
    let br = BufReader::new(cur);
    br.get_ref().position() // 0
}
```

## get_mut
[仕様を見る](../../docs/System.IO/BufReader.md#get_mut)

```rust
use dotrs::prelude::*;

fn get_mut_example() -> usize {
    let mut br = BufReader::new(Cursor::new(vec![1u8, 2, 3]));
    br.get_mut().get_mut().push(4);
    br.get_ref().get_ref().len() // 4
}
```

## buffer
[仕様を見る](../../docs/System.IO/BufReader.md#buffer)

```rust
use dotrs::prelude::*;

fn buffer_example() -> IoResult<usize> {
    let mut br = BufReader::with_capacity(16, b"ABCDEFGH".as_slice());
    let mut two = [0u8; 2];
    br.read_exact(&mut two)?;
    // 8 バイト全体が先読みされ、未読 6 バイトが buffer() に残る
    Ok(br.buffer().len()) // 6
}
```

## capacity
[仕様を見る](../../docs/System.IO/BufReader.md#capacity)

```rust
use dotrs::prelude::*;

fn capacity_example() -> usize {
    let br = BufReader::with_capacity(128, b"sample".as_slice());
    br.capacity() // 128
}
```

## into_inner
[仕様を見る](../../docs/System.IO/BufReader.md#into_inner)

```rust
use dotrs::prelude::*;

fn into_inner_example() -> IoResult<u64> {
    let mut br = BufReader::with_capacity(4, Cursor::new(b"123456".as_slice()));
    let mut first2 = [0u8; 2];
    br.read_exact(&mut first2)?;
    let inner_cursor = br.into_inner();
    // 4 バイト先読み済みのため内部カーソルは 4 に進んでいる
    Ok(inner_cursor.position())
}
```

## read
[仕様を見る](../../docs/System.IO/BufReader.md#read)

```rust
use dotrs::prelude::*;

fn read_example() -> IoResult<String> {
    let mut br = BufReader::with_capacity(4, b"buffered_text".as_slice());
    let mut out = String::new();
    let _ = br.read_to_string(&mut out)?;
    Ok(out)
}
```

## fill_buf
[仕様を見る](../../docs/System.IO/BufReader.md#fill_buf)

```rust
use dotrs::prelude::*;

fn fill_buf_example() -> IoResult<Vec<String>> {
    let br = BufReader::with_capacity(8, "1行目\r\n2行目\n".as_bytes());
    br.lines().collect::<IoResult<Vec<String>>>()
}
```

## consume
[仕様を見る](../../docs/System.IO/BufReader.md#consume)

```rust
use dotrs::prelude::*;

fn consume_example() -> IoResult<String> {
    let mut br = BufReader::with_capacity(8, b"HDR:PAYLOAD".as_slice());
    let avail_len = br.fill_buf()?.len();
    if avail_len >= 4 {
        br.consume(4);
    }
    let mut body = String::new();
    let _ = br.read_to_string(&mut body)?;
    Ok(body) // "PAYLOAD"
}
```

## seek
[仕様を見る](../../docs/System.IO/BufReader.md#seek)

```rust
use dotrs::prelude::*;

fn seek_example() -> IoResult<(u64, u8)> {
    let mut br = BufReader::with_capacity(16, Cursor::new(b"0123456789".as_slice()));
    let mut head = [0u8; 3];
    br.read_exact(&mut head)?;
    // バッファ範囲内なので下位カーソルのシークなしで 1 バイト巻き戻せる
    let pos = br.seek(SeekFrom::Current(-1))?; // 2
    let mut one = [0u8; 1];
    br.read_exact(&mut one)?;
    let byte = one.first().copied().unwrap_or(0); // b'2'
    Ok((pos, byte))
}
```

## read_async
[仕様を見る](../../docs/System.IO/BufReader.md#read_async)

```rust
use dotrs::prelude::*;

fn read_async_example() -> IoResult<String> {
    block_on(async {
        let mut br = BufReader::with_capacity(4, Cursor::new(b"ASYNC_BUF_READ".as_slice()));
        let mut out = String::new();
        let _ = br.read_to_string_async(&mut out).await?;
        Ok(out)
    })
}
```
