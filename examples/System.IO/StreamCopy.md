[サンプル集トップ](../index.md) > [System.IO](./index.md) > StreamCopy ｜ [仕様リファレンスへ戻る](../../docs/System.IO/StreamCopy.md)

# StreamCopy コード例

`dotrs::System::IO::copy` および `dotrs::System::IO::copy_async` の Panic-Free なコード例です。

## copy
[仕様を見る](../../docs/System.IO/StreamCopy.md#copy)

```rust
use dotrs::System::IO;
use dotrs::prelude::*;

fn copy_example() -> IoResult<(u64, Vec<u8>)> {
    let payload: Vec<u8> = (0..20_000usize).map(|i| (i % 251) as u8).collect();
    let mut reader = Cursor::new(payload.as_slice());
    let mut writer = BufWriter::new(Vec::new());

    let copied = IO::copy(&mut reader, &mut writer)?;
    // BufWriter へコピーした場合はフラッシュ（または into_inner）で出力を確定させる
    let out = writer.into_inner()?;
    Ok((copied, out))
}

fn copy_limited_with_take() -> IoResult<Vec<u8>> {
    let mut limited = b"HEADER_BODY_TAIL".take(11);
    let mut out = Vec::new();
    let _ = IO::copy(&mut limited, &mut out)?;
    Ok(out) // b"HEADER_BODY"
}
```

## copy_async
[仕様を見る](../../docs/System.IO/StreamCopy.md#copy_async)

```rust
use dotrs::System::IO;
use dotrs::prelude::*;

fn copy_async_example() -> IoResult<(u64, Vec<u8>)> {
    block_on(async {
        let mut reader = Cursor::new(b"ASYNC_STREAM_COPY_PAYLOAD".as_slice());
        let mut writer = Cursor::new(Vec::new());

        let copied = IO::copy_async(&mut reader, &mut writer).await?;
        writer.flush_async().await?;
        Ok((copied, writer.into_inner()))
    })
}
```
