[サンプル集トップ](../../index.md) > [System.IO](../index.md) > Take ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/Take.md)

# Take コード例

`Take<R>` の全公開メソッドのコンパイル可能な Panic-Free コード例です。

## limit
[仕様を見る](../../../docs/System.IO/types/Take.md#limit)

```rust
use dotrs::System::IO::Take;
use dotrs::prelude::*;

fn check_remaining_limit() -> IoResult<(u64, u64)> {
    let mut limited: Take<&[u8]> = b"abcdef".as_slice().take(4);
    let before = limited.limit();
    let mut buf = [0u8; 2];
    limited.read_exact(&mut buf)?;
    let after = limited.limit();
    Ok((before, after)) // (4, 2)
}
```

## set_limit
[仕様を見る](../../../docs/System.IO/types/Take.md#set_limit)

```rust
use dotrs::prelude::*;

fn read_two_chunks() -> IoResult<(Vec<u8>, Vec<u8>)> {
    let mut limited = b"AAABBBB".as_slice().take(3);
    let mut first = Vec::new();
    let _ = limited.read_to_end(&mut first)?; // b"AAA"

    limited.set_limit(4);
    let mut second = Vec::new();
    let _ = limited.read_to_end(&mut second)?; // b"BBBB"
    Ok((first, second))
}
```

## get_ref
[仕様を見る](../../../docs/System.IO/types/Take.md#get_ref)

```rust
use dotrs::prelude::*;

fn inspect_underlying() -> usize {
    let limited = b"0123456789".as_slice().take(5);
    limited.get_ref().len() // 10
}
```

## get_mut
[仕様を見る](../../../docs/System.IO/types/Take.md#get_mut)

```rust
use dotrs::prelude::*;

fn seek_inner_cursor() -> IoResult<Vec<u8>> {
    let cursor = Cursor::new(b"HEADER_PAYLOAD".as_slice());
    let mut limited = cursor.take(7);
    limited.get_mut().seek(SeekFrom::Start(7))?;
    let mut payload = Vec::new();
    let _ = limited.read_to_end(&mut payload)?;
    Ok(payload) // b"PAYLOAD"
}
```

## into_inner
[仕様を見る](../../../docs/System.IO/types/Take.md#into_inner)

```rust
use dotrs::prelude::*;

fn read_head_then_rest() -> IoResult<(String, String)> {
    let mut limited = b"HEAD:TAIL".as_slice().take(5);
    let mut head = String::new();
    let _ = limited.read_to_string(&mut head)?;

    let mut rest_reader = limited.into_inner();
    let mut tail = String::new();
    let _ = rest_reader.read_to_string(&mut tail)?;
    Ok((head, tail)) // ("HEAD:", "TAIL")
}
```
