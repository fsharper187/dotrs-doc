[サンプル集トップ](../../index.md) > [System.IO](../index.md) > AsyncWrite ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/AsyncWrite.md)

# AsyncWrite コード例

`AsyncWrite` トレイトの全メソッドのコンパイル可能な Panic-Free コード例です。

## write_async
[仕様を見る](../../../docs/System.IO/types/AsyncWrite.md#write_async)

```rust
use dotrs::prelude::*;

async fn send_chunk(out: &mut impl AsyncWrite, data: &[u8]) -> IoResult<usize> {
    out.write_async(data).await
}

fn example() -> IoResult<Vec<u8>> {
    block_on(async {
        let mut mem = Vec::new();
        let _ = send_chunk(&mut mem, b"PING").await?;
        Ok(mem)
    })
}
```

## flush_async
[仕様を見る](../../../docs/System.IO/types/AsyncWrite.md#flush_async)

```rust
use dotrs::prelude::*;

fn example() -> IoResult<Vec<u8>> {
    block_on(async {
        let mut writer = BufWriter::new(Vec::new());
        writer.write_all_async(b"ASYNC_LINE\n").await?;
        writer.flush_async().await?;
        writer.into_inner()
    })
}
```

## write_all_async
[仕様を見る](../../../docs/System.IO/types/AsyncWrite.md#write_all_async)

```rust
use dotrs::prelude::*;

async fn write_packet(out: &mut impl AsyncWrite, payload: &[u8]) -> IoResult<()> {
    let len_bytes = (payload.len() as u32).to_be_bytes();
    out.write_all_async(&len_bytes).await?;
    out.write_all_async(payload).await?;
    out.flush_async().await
}

fn example() -> IoResult<Vec<u8>> {
    block_on(async {
        let mut mem = Vec::new();
        write_packet(&mut mem, b"hello").await?;
        Ok(mem)
    })
}
```
