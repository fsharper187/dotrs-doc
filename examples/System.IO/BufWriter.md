[サンプル集トップ](../index.md) > [System.IO](./index.md) > BufWriter ｜ [仕様リファレンスへ戻る](../../docs/System.IO/BufWriter.md)

# BufWriter コード例

`BufWriter<W>` の全固有メソッドおよびトレイト実装メソッドの Panic-Free なコード例です。

## new
[仕様を見る](../../docs/System.IO/BufWriter.md#new)

```rust
use dotrs::prelude::*;

fn new_example() -> usize {
    let bw = BufWriter::new(Vec::new());
    bw.capacity() // 8192 (8 KiB)
}
```

## with_capacity
[仕様を見る](../../docs/System.IO/BufWriter.md#with_capacity)

```rust
use dotrs::prelude::*;

fn with_capacity_example() -> (usize, usize) {
    let custom = BufWriter::with_capacity(64, Vec::new());
    // 0 指定時は 1 に安全クランプされる
    let clamped = BufWriter::with_capacity(0, Vec::new());
    (custom.capacity(), clamped.capacity()) // (64, 1)
}
```

## get_ref
[仕様を見る](../../docs/System.IO/BufWriter.md#get_ref)

```rust
use dotrs::prelude::*;

fn get_ref_example() -> IoResult<usize> {
    let mut bw = BufWriter::with_capacity(8, Vec::new());
    bw.write_all(b"ABC")?;
    // まだバッファに滞留しているため下位 Vec は空
    Ok(bw.get_ref().len()) // 0
}
```

## get_mut
[仕様を見る](../../docs/System.IO/BufWriter.md#get_mut)

```rust
use dotrs::prelude::*;

fn get_mut_example() -> IoResult<Vec<u8>> {
    let mut bw = BufWriter::with_capacity(8, Vec::new());
    bw.write_all(b"part1_")?;
    bw.flush_buf()?;
    bw.get_mut().extend_from_slice(b"part2");
    bw.into_inner() // b"part1_part2"
}
```

## buffer
[仕様を見る](../../docs/System.IO/BufWriter.md#buffer)

```rust
use dotrs::prelude::*;

fn buffer_example() -> IoResult<(usize, usize)> {
    let mut bw = BufWriter::with_capacity(4, Vec::new());
    bw.write_all(b"AB")?;
    let before = bw.buffer().len(); // 2
    // 次の 3 バイトで容量 4 を超えるため、先に "AB" が書き出され "CDE" がバッファに残る
    bw.write_all(b"CDE")?;
    let after = bw.buffer().len(); // 3
    Ok((before, after))
}
```

## capacity
[仕様を見る](../../docs/System.IO/BufWriter.md#capacity)

```rust
use dotrs::prelude::*;

fn capacity_example() -> usize {
    let bw = BufWriter::with_capacity(256, Vec::new());
    bw.capacity() // 256
}
```

## flush_buf
[仕様を見る](../../docs/System.IO/BufWriter.md#flush_buf)

```rust
use dotrs::prelude::*;

fn flush_buf_example() -> IoResult<usize> {
    let mut bw = BufWriter::with_capacity(16, Vec::new());
    bw.write_all(b"pending")?;
    bw.flush_buf()?;
    Ok(bw.get_ref().len()) // 7
}
```

## into_inner
[仕様を見る](../../docs/System.IO/BufWriter.md#into_inner)

```rust
use dotrs::prelude::*;

fn into_inner_example() -> IoResult<Vec<u8>> {
    let mut bw = BufWriter::with_capacity(16, Vec::new());
    bw.write_all(b"hello ")?;
    bw.write_all(b"dotrs")?;
    // 残余バッファを自動フラッシュして Vec<u8> を取り出す
    bw.into_inner() // b"hello dotrs"
}
```

## write
[仕様を見る](../../docs/System.IO/BufWriter.md#write)

```rust
use dotrs::prelude::*;

fn write_example() -> IoResult<Vec<u8>> {
    let mut bw = BufWriter::with_capacity(4, Vec::new());
    let n = bw.write(b"hi")?;
    if n == 2 {
        // 容量 4 以上の入力は先行バッファをフラッシュ後、直接書き出される
        bw.write_all(b"_LARGE_PAYLOAD")?;
    }
    bw.into_inner()
}
```

## flush
[仕様を見る](../../docs/System.IO/BufWriter.md#flush)

```rust
use dotrs::prelude::*;

fn flush_example() -> IoResult<Vec<u8>> {
    let mut bw = BufWriter::with_capacity(32, Vec::new());
    bw.write_all(b"record\n")?;
    bw.flush()?;
    bw.into_inner()
}
```

## seek
[仕様を見る](../../docs/System.IO/BufWriter.md#seek)

```rust
use dotrs::prelude::*;

fn seek_example() -> IoResult<Vec<u8>> {
    let mut bw = BufWriter::with_capacity(16, Cursor::new(Vec::new()));
    bw.write_all(b"HELLO____")?;
    // seek 前に内部バッファが自動フラッシュされる
    bw.seek(SeekFrom::Start(5))?;
    bw.write_all(b"_RS!")?;
    let cur = bw.into_inner()?;
    Ok(cur.into_inner()) // b"HELLO_RS!"
}
```

## write_async
[仕様を見る](../../docs/System.IO/BufWriter.md#write_async)

```rust
use dotrs::prelude::*;

fn write_async_example() -> IoResult<Vec<u8>> {
    block_on(async {
        let mut bw = BufWriter::with_capacity(4, Vec::new());
        let _ = bw.write_async(b"hi").await?;
        bw.write_all_async(b"!ASYNC_BIG").await?;
        bw.flush_async().await?;
        bw.into_inner()
    })
}
```

## flush_async
[仕様を見る](../../docs/System.IO/BufWriter.md#flush_async)

```rust
use dotrs::prelude::*;

fn flush_async_example() -> IoResult<Vec<u8>> {
    block_on(async {
        let mut bw = BufWriter::with_capacity(16, Vec::new());
        bw.write_all_async(b"async_buffered").await?;
        bw.flush_async().await?;
        bw.into_inner()
    })
}
```
