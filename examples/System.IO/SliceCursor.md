[サンプル集トップ](../index.md) > [System.IO](./index.md) > SliceCursor ｜ [仕様リファレンスへ戻る](../../docs/System.IO/SliceCursor.md)

# SliceCursor コード例

`SliceCursor<'a>` の全 39 公開メソッドの Panic-Free なコード例です。

## new
[仕様を見る](../../docs/System.IO/SliceCursor.md#new)

```rust
use dotrs::prelude::*;

fn new_example() -> usize {
    const CUR: SliceCursor<'static> = SliceCursor::new(b"\x01\x02\x03");
    CUR.len()
}
```

## as_slice
[仕様を見る](../../docs/System.IO/SliceCursor.md#as_slice)

```rust
use dotrs::prelude::*;

fn as_slice_example() -> IoResult<(usize, usize)> {
    let mut cur = SliceCursor::new(b"ABCD");
    let _ = cur.read_u8()?;
    // 位置が進んでも元のスライス全体にアクセスできる
    Ok((cur.as_slice().len(), cur.remaining())) // (4, 3)
}
```

## position
[仕様を見る](../../docs/System.IO/SliceCursor.md#position)

```rust
use dotrs::prelude::*;

fn position_example() -> IoResult<usize> {
    let mut cur = SliceCursor::new(b"\x10\x20\x30");
    let _ = cur.read_u16_be()?;
    Ok(cur.position()) // 2
}
```

## len
[仕様を見る](../../docs/System.IO/SliceCursor.md#len)

```rust
use dotrs::prelude::*;

fn len_example() -> usize {
    let cur = SliceCursor::new(b"12345");
    cur.len() // 5
}
```

## remaining
[仕様を見る](../../docs/System.IO/SliceCursor.md#remaining)

```rust
use dotrs::prelude::*;

fn remaining_example() -> IoResult<usize> {
    let mut cur = SliceCursor::new(b"12345");
    cur.skip(2)?;
    Ok(cur.remaining()) // 3
}
```

## is_empty
[仕様を見る](../../docs/System.IO/SliceCursor.md#is_empty)

```rust
use dotrs::prelude::*;

fn is_empty_example() -> IoResult<bool> {
    let mut cur = SliceCursor::new(b"X");
    let _ = cur.read_u8()?;
    Ok(cur.is_empty()) // true
}
```

## set_position
[仕様を見る](../../docs/System.IO/SliceCursor.md#set_position)

```rust
use dotrs::prelude::*;

fn set_position_example() -> IoResult<u8> {
    let mut cur = SliceCursor::new(b"\xAA\xBB\xCC");
    cur.set_position(2)?;
    let byte = cur.read_u8()?; // 0xCC
    // 範囲外の位置指定時は位置が維持され InvalidInput が返る
    if let Err(err) = cur.set_position(99) {
        if err.kind() == IoErrorKind::InvalidInput {
            return Ok(byte);
        }
    }
    Ok(byte)
}
```

## remaining_slice
[仕様を見る](../../docs/System.IO/SliceCursor.md#remaining_slice)

```rust
use dotrs::prelude::*;

fn remaining_slice_example() -> IoResult<&'static [u8]> {
    let mut cur = SliceCursor::new(b"HDR:BODY");
    cur.skip(4)?;
    Ok(cur.remaining_slice()) // b"BODY"
}
```

## peek_u8
[仕様を見る](../../docs/System.IO/SliceCursor.md#peek_u8)

```rust
use dotrs::prelude::*;

fn peek_u8_example() -> Option<u8> {
    let cur = SliceCursor::new(b"\x7FELF");
    let first = cur.peek_u8(); // Some(0x7F)
    // カーソル位置は 0 のまま進まない
    if cur.position() == 0 {
        return first;
    }
    None
}
```

## peek_slice
[仕様を見る](../../docs/System.IO/SliceCursor.md#peek_slice)

```rust
use dotrs::prelude::*;

fn peek_slice_example() -> bool {
    let cur = SliceCursor::new(b"PNG\r\n");
    cur.peek_slice(3) == Some(b"PNG".as_slice()) && cur.position() == 0
}
```

## skip
[仕様を見る](../../docs/System.IO/SliceCursor.md#skip)

```rust
use dotrs::prelude::*;

fn skip_example() -> IoResult<u8> {
    let mut cur = SliceCursor::new(b"\x00\x00\x00\x42");
    cur.skip(3)?;
    cur.read_u8() // Ok(0x42)
}
```

## read_exact_slice
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_exact_slice)

```rust
use dotrs::prelude::*;

fn read_exact_slice_example() -> IoResult<&'static [u8]> {
    let mut cur = SliceCursor::new(b"MAGIC_PAYLOAD");
    let magic = cur.read_exact_slice(5)?;
    if magic == b"MAGIC" {
        return Ok(cur.remaining_slice()); // b"_PAYLOAD"
    }
    Ok(&[])
}
```

## read_until
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_until)

```rust
use dotrs::prelude::*;

fn read_until_example() -> Option<(&'static [u8], &'static [u8])> {
    let mut cur = SliceCursor::new(b"Content-Type: application/json");
    let key = cur.read_until(b':')?;
    let val = cur.remaining_slice();
    Some((key, val)) // (b"Content-Type", b" application/json")
}
```

## read_u8
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_u8)

```rust
use dotrs::prelude::*;

fn read_u8_example() -> IoResult<u8> {
    let mut cur = SliceCursor::new(&[0xFE]);
    cur.read_u8() // Ok(254)
}
```

## read_i8
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_i8)

```rust
use dotrs::prelude::*;

fn read_i8_example() -> IoResult<i8> {
    let mut cur = SliceCursor::new(&[(-12i8) as u8]);
    cur.read_i8() // Ok(-12)
}
```

## read_u16_le
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_u16_le)

```rust
use dotrs::prelude::*;

fn read_u16_le_example() -> IoResult<u16> {
    let bytes = 0x1234u16.to_le_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_u16_le() // Ok(0x1234)
}
```

## read_u16_be
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_u16_be)

```rust
use dotrs::prelude::*;

fn read_u16_be_example() -> IoResult<u16> {
    let bytes = 0x5678u16.to_be_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_u16_be() // Ok(0x5678)
}
```

## read_i16_le
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_i16_le)

```rust
use dotrs::prelude::*;

fn read_i16_le_example() -> IoResult<i16> {
    let bytes = (-1234i16).to_le_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_i16_le() // Ok(-1234)
}
```

## read_i16_be
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_i16_be)

```rust
use dotrs::prelude::*;

fn read_i16_be_example() -> IoResult<i16> {
    let bytes = (-5678i16).to_be_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_i16_be() // Ok(-5678)
}
```

## read_u32_le
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_u32_le)

```rust
use dotrs::prelude::*;

fn read_u32_le_example() -> IoResult<u32> {
    let bytes = 0xDEAD_BEEFu32.to_le_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_u32_le() // Ok(0xDEAD_BEEF)
}
```

## read_u32_be
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_u32_be)

```rust
use dotrs::prelude::*;

fn read_u32_be_example() -> IoResult<u32> {
    let bytes = 0xCAFE_BABEu32.to_be_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_u32_be() // Ok(0xCAFE_BABE)
}
```

## read_i32_le
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_i32_le)

```rust
use dotrs::prelude::*;

fn read_i32_le_example() -> IoResult<i32> {
    let bytes = (-123_456i32).to_le_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_i32_le() // Ok(-123_456)
}
```

## read_i32_be
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_i32_be)

```rust
use dotrs::prelude::*;

fn read_i32_be_example() -> IoResult<i32> {
    let bytes = (-654_321i32).to_be_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_i32_be() // Ok(-654_321)
}
```

## read_u64_le
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_u64_le)

```rust
use dotrs::prelude::*;

fn read_u64_le_example() -> IoResult<u64> {
    let bytes = 0x0102_0304_0506_0708u64.to_le_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_u64_le() // Ok(0x0102_0304_0506_0708)
}
```

## read_u64_be
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_u64_be)

```rust
use dotrs::prelude::*;

fn read_u64_be_example() -> IoResult<u64> {
    let bytes = 0x1112_1314_1516_1718u64.to_be_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_u64_be() // Ok(0x1112_1314_1516_1718)
}
```

## read_i64_le
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_i64_le)

```rust
use dotrs::prelude::*;

fn read_i64_le_example() -> IoResult<i64> {
    let bytes = (-9_876_543_210i64).to_le_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_i64_le() // Ok(-9_876_543_210)
}
```

## read_i64_be
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_i64_be)

```rust
use dotrs::prelude::*;

fn read_i64_be_example() -> IoResult<i64> {
    let bytes = (-1_234_567_890i64).to_be_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_i64_be() // Ok(-1_234_567_890)
}
```

## read_u128_le
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_u128_le)

```rust
use dotrs::prelude::*;

fn read_u128_le_example() -> IoResult<u128> {
    let bytes = 0x0123_4567_89AB_CDEF_FEDC_BA98_7654_3210u128.to_le_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_u128_le()
}
```

## read_u128_be
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_u128_be)

```rust
use dotrs::prelude::*;

fn read_u128_be_example() -> IoResult<u128> {
    let bytes = 0xFEDC_BA98_7654_3210_0123_4567_89AB_CDEFu128.to_be_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_u128_be()
}
```

## read_i128_le
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_i128_le)

```rust
use dotrs::prelude::*;

fn read_i128_le_example() -> IoResult<i128> {
    let bytes = (-987_654_321_012_345i128).to_le_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_i128_le()
}
```

## read_i128_be
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_i128_be)

```rust
use dotrs::prelude::*;

fn read_i128_be_example() -> IoResult<i128> {
    let bytes = (-123_456_789_012_345i128).to_be_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_i128_be()
}
```

## read_f32_le
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_f32_le)

```rust
use dotrs::prelude::*;

fn read_f32_le_example() -> IoResult<f32> {
    let bytes = 1.5f32.to_le_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_f32_le() // Ok(1.5)
}
```

## read_f32_be
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_f32_be)

```rust
use dotrs::prelude::*;

fn read_f32_be_example() -> IoResult<f32> {
    let bytes = (-2.25f32).to_be_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_f32_be() // Ok(-2.25)
}
```

## read_f64_le
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_f64_le)

```rust
use dotrs::prelude::*;

fn read_f64_le_example() -> IoResult<f64> {
    let bytes = 3.5f64.to_le_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_f64_le() // Ok(3.5)
}
```

## read_f64_be
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_f64_be)

```rust
use dotrs::prelude::*;

fn read_f64_be_example() -> IoResult<f64> {
    let bytes = (-4.75f64).to_be_bytes();
    let mut cur = SliceCursor::new(&bytes);
    cur.read_f64_be() // Ok(-4.75)
}
```

## read
[仕様を見る](../../docs/System.IO/SliceCursor.md#read)

```rust
use dotrs::prelude::*;

fn read_example() -> IoResult<Vec<u8>> {
    let mut cur = SliceCursor::new(b"SLICE_READ");
    let mut out = Vec::new();
    let _ = cur.read_to_end(&mut out)?;
    Ok(out)
}
```

## fill_buf
[仕様を見る](../../docs/System.IO/SliceCursor.md#fill_buf)

```rust
use dotrs::prelude::*;

fn fill_buf_example() -> IoResult<Vec<String>> {
    let cur = SliceCursor::new(b"line1\nline2");
    cur.lines().collect::<IoResult<Vec<String>>>()
}
```

## consume
[仕様を見る](../../docs/System.IO/SliceCursor.md#consume)

```rust
use dotrs::prelude::*;

fn consume_example() -> IoResult<usize> {
    let mut cur = SliceCursor::new(b"abcdef");
    let avail = cur.fill_buf()?.len();
    if avail >= 3 {
        cur.consume(3);
    }
    Ok(cur.remaining()) // 3
}
```

## read_async
[仕様を見る](../../docs/System.IO/SliceCursor.md#read_async)

```rust
use dotrs::prelude::*;

fn read_async_example() -> IoResult<String> {
    block_on(async {
        let mut cur = SliceCursor::new(b"ASYNC_SLICE");
        let mut text = String::new();
        let _ = cur.read_to_string_async(&mut text).await?;
        Ok(text)
    })
}
```
