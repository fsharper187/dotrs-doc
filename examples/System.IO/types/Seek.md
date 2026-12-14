[サンプル集トップ](../../index.md) > [System.IO](../index.md) > Seek ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/Seek.md)

# Seek コード例

`Seek` トレイトの全メソッドのコンパイル可能な Panic-Free コード例です。

## seek
[仕様を見る](../../../docs/System.IO/types/Seek.md#seek)

```rust
use dotrs::prelude::*;

fn patch_cursor() -> IoResult<String> {
    let mut cursor = Cursor::new(Vec::new());
    cursor.write_all(b"HELLO____WORLD")?;
    cursor.seek(SeekFrom::Start(5))?;
    cursor.write_all(b"_RS_")?;
    cursor.seek(SeekFrom::Start(0))?;
    let mut out = String::new();
    let _ = cursor.read_to_string(&mut out)?;
    Ok(out) // "HELLO_RS_WORLD"
}
```

## rewind
[仕様を見る](../../../docs/System.IO/types/Seek.md#rewind)

```rust
use dotrs::prelude::*;

fn read_twice(cursor: &mut Cursor<&[u8]>) -> IoResult<(Vec<u8>, Vec<u8>)> {
    let mut first = Vec::new();
    let _ = cursor.read_to_end(&mut first)?;
    cursor.rewind()?;
    let mut second = Vec::new();
    let _ = cursor.read_to_end(&mut second)?;
    Ok((first, second))
}
```

## stream_position
[仕様を見る](../../../docs/System.IO/types/Seek.md#stream_position)

```rust
use dotrs::prelude::*;

fn measure_written(cursor: &mut Cursor<Vec<u8>>) -> IoResult<u64> {
    cursor.write_all(b"abc123")?;
    cursor.stream_position() // Ok(6)
}
```
