[サンプル集トップ](../index.md) > [System.IO](./index.md) > Cursor ｜ [仕様リファレンスへ戻る](../../docs/System.IO/Cursor.md)

# Cursor コード例

`Cursor<T>` の全固有メソッドおよびトレイト実装メソッドの Panic-Free なコード例です。

## new
[仕様を見る](../../docs/System.IO/Cursor.md#new)

```rust
use dotrs::prelude::*;

fn new_example() -> u64 {
    const SLICE_CUR: Cursor<&'static [u8]> = Cursor::new(b"ABC");
    let vec_cur = Cursor::new(Vec::<u8>::new());
    SLICE_CUR.position() + vec_cur.position() // 0
}
```

## position
[仕様を見る](../../docs/System.IO/Cursor.md#position)

```rust
use dotrs::prelude::*;

fn position_example() -> IoResult<u64> {
    let mut cur = Cursor::new(b"hello".as_slice());
    let mut buf = [0u8; 2];
    let _ = cur.read(&mut buf)?;
    Ok(cur.position()) // 2
}
```

## set_position
[仕様を見る](../../docs/System.IO/Cursor.md#set_position)

```rust
use dotrs::prelude::*;

fn set_position_example() -> IoResult<Vec<u8>> {
    let mut cur = Cursor::new(vec![1u8, 2]);
    // 終端 (2) より先の位置 4 へ移動して書き込むと間が 0 で埋められる
    cur.set_position(4);
    cur.write_all(&[9, 8])?;
    Ok(cur.into_inner()) // [1, 2, 0, 0, 9, 8]
}
```

## get_ref
[仕様を見る](../../docs/System.IO/Cursor.md#get_ref)

```rust
use dotrs::prelude::*;

fn get_ref_example() -> IoResult<usize> {
    let mut cur = Cursor::new(Vec::new());
    cur.write_all(b"payload")?;
    Ok(cur.get_ref().len()) // 7
}
```

## get_mut
[仕様を見る](../../docs/System.IO/Cursor.md#get_mut)

```rust
use dotrs::prelude::*;

fn get_mut_example() -> Vec<u8> {
    let mut cur = Cursor::new(vec![10u8, 20, 30]);
    cur.get_mut().push(40);
    cur.into_inner() // [10, 20, 30, 40]
}
```

## into_inner
[仕様を見る](../../docs/System.IO/Cursor.md#into_inner)

```rust
use dotrs::prelude::*;

fn into_inner_example() -> IoResult<Vec<u8>> {
    let mut cur = Cursor::new(Vec::new());
    cur.write_all(b"dotrs")?;
    Ok(cur.into_inner())
}
```

## read
[仕様を見る](../../docs/System.IO/Cursor.md#read)

```rust
use dotrs::prelude::*;

fn read_example() -> IoResult<String> {
    let mut cur = Cursor::new(b"HELLO_WORLD".as_slice());
    let mut head = [0u8; 5];
    let n = cur.read(&mut head)?;
    let slice = head.get(..n).unwrap_or(&[]);
    Ok(String::from_utf8_lossy(slice).into_owned())
}
```

## fill_buf
[仕様を見る](../../docs/System.IO/Cursor.md#fill_buf)

```rust
use dotrs::prelude::*;

fn fill_buf_example() -> IoResult<usize> {
    let mut cur = Cursor::new(b"alpha\nbeta".as_slice());
    cur.set_position(6);
    let rem = cur.fill_buf()?;
    Ok(rem.len()) // 4 ("beta")
}
```

## consume
[仕様を見る](../../docs/System.IO/Cursor.md#consume)

```rust
use dotrs::prelude::*;

fn consume_example() -> IoResult<String> {
    let mut cur = Cursor::new(b"SKIP_ME_OK".as_slice());
    let avail = cur.fill_buf()?.len();
    if avail >= 8 {
        cur.consume(8);
    }
    let mut rest = String::new();
    let _ = cur.read_to_string(&mut rest)?;
    Ok(rest) // "OK"
}
```

## read_async
[仕様を見る](../../docs/System.IO/Cursor.md#read_async)

```rust
use dotrs::prelude::*;

fn read_async_example() -> IoResult<String> {
    block_on(async {
        let mut cur = Cursor::new(b"ASYNC_CURSOR".as_slice());
        let mut text = String::new();
        let _ = cur.read_to_string_async(&mut text).await?;
        Ok(text)
    })
}
```

## seek
[仕様を見る](../../docs/System.IO/Cursor.md#seek)

```rust
use dotrs::prelude::*;

fn seek_example() -> IoResult<String> {
    let mut cur = Cursor::new(Vec::new());
    cur.write_all(b"HELLO____WORLD")?;
    cur.seek(SeekFrom::Start(5))?;
    cur.write_all(b"_RS_")?;
    cur.rewind()?;

    let mut out = String::new();
    let _ = cur.read_to_string(&mut out)?;
    // 負の位置へのシークは InvalidInput エラー
    let neg_res = cur.seek(SeekFrom::Current(-100));
    if neg_res.is_err() {
        return Ok(out); // "HELLO_RS_WORLD"
    }
    Ok(out)
}
```

## write
[仕様を見る](../../docs/System.IO/Cursor.md#write)

```rust
use dotrs::prelude::*;

fn write_example() -> IoResult<Vec<u8>> {
    let mut cur = Cursor::new(Vec::new());
    let written = cur.write(b"ABC")?;
    if written == 3 {
        cur.write_all(b"XYZ")?;
    }
    Ok(cur.into_inner()) // b"ABCXYZ"
}
```

## flush
[仕様を見る](../../docs/System.IO/Cursor.md#flush)

```rust
use dotrs::prelude::*;

fn flush_example() -> IoResult<()> {
    let mut cur = Cursor::new(Vec::new());
    cur.write_all(b"data")?;
    cur.flush()
}
```

## write_async
[仕様を見る](../../docs/System.IO/Cursor.md#write_async)

```rust
use dotrs::prelude::*;

fn write_async_example() -> IoResult<Vec<u8>> {
    block_on(async {
        let mut cur = Cursor::new(Vec::new());
        let _ = cur.write_async(b"ASYNC_").await?;
        cur.write_all_async(b"WRITE").await?;
        Ok(cur.into_inner())
    })
}
```

## flush_async
[仕様を見る](../../docs/System.IO/Cursor.md#flush_async)

```rust
use dotrs::prelude::*;

fn flush_async_example() -> IoResult<()> {
    block_on(async {
        let mut cur = Cursor::new(Vec::new());
        cur.write_all_async(b"buffered").await?;
        cur.flush_async().await
    })
}
```
