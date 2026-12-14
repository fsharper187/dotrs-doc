[サンプル集トップ](../../index.md) > [System.IO](../index.md) > AsyncRead ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/AsyncRead.md)

# AsyncRead コード例

`AsyncRead` トレイトの全メソッドのコンパイル可能な Panic-Free コード例です。

## read_async
[仕様を見る](../../../docs/System.IO/types/AsyncRead.md#read_async)

```rust
use dotrs::prelude::*;

async fn read_chunk_async(src: &mut impl AsyncRead) -> IoResult<Vec<u8>> {
    let mut buf = [0u8; 16];
    let n = src.read_async(&mut buf).await?;
    Ok(buf.get(..n).unwrap_or(&[]).to_vec())
}

fn example() -> IoResult<Vec<u8>> {
    block_on(async {
        let mut data: &[u8] = b"async-hello";
        read_chunk_async(&mut data).await
    })
}
```

## read_exact_async
[仕様を見る](../../../docs/System.IO/types/AsyncRead.md#read_exact_async)

```rust
use dotrs::prelude::*;

async fn read_frame_len(src: &mut impl AsyncRead) -> IoResult<u32> {
    let mut raw = [0u8; 4];
    src.read_exact_async(&mut raw).await?;
    Ok(u32::from_be_bytes(raw))
}

fn example() -> IoResult<u32> {
    block_on(async {
        let mut data: &[u8] = &[0x00, 0x00, 0x01, 0x00];
        read_frame_len(&mut data).await // Ok(256)
    })
}
```

## read_to_end_async
[仕様を見る](../../../docs/System.IO/types/AsyncRead.md#read_to_end_async)

```rust
use dotrs::prelude::*;

fn example() -> IoResult<Vec<u8>> {
    block_on(async {
        let mut src: &[u8] = b"stream-body";
        let mut out = Vec::new();
        let _ = src.read_to_end_async(&mut out).await?;
        Ok(out)
    })
}
```

## read_to_string_async
[仕様を見る](../../../docs/System.IO/types/AsyncRead.md#read_to_string_async)

```rust
use dotrs::prelude::*;

fn example() -> IoResult<String> {
    block_on(async {
        let mut src: &[u8] = "非同期テキスト".as_bytes();
        let mut text = String::new();
        let _ = src.read_to_string_async(&mut text).await?;
        Ok(text)
    })
}
```
