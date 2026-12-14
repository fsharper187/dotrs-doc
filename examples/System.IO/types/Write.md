[サンプル集トップ](../../index.md) > [System.IO](../index.md) > Write ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/Write.md)

# Write コード例

`Write` トレイトの全メソッドのコンパイル可能な Panic-Free コード例です。

## write
[仕様を見る](../../../docs/System.IO/types/Write.md#write)

```rust
use dotrs::prelude::*;

fn write_once(out: &mut impl Write) -> IoResult<usize> {
    out.write(b"HEADER")
}

fn example() -> IoResult<Vec<u8>> {
    let mut mem = Vec::new();
    let _ = write_once(&mut mem)?;
    Ok(mem)
}
```

## flush
[仕様を見る](../../../docs/System.IO/types/Write.md#flush)

```rust
use dotrs::prelude::*;

fn write_and_flush(out: &mut impl Write, data: &[u8]) -> IoResult<()> {
    out.write_all(data)?;
    out.flush()
}

fn example() -> IoResult<Vec<u8>> {
    let mut buffered = BufWriter::new(Vec::new());
    write_and_flush(&mut buffered, b"buffered line\n")?;
    buffered.into_inner()
}
```

## write_all
[仕様を見る](../../../docs/System.IO/types/Write.md#write_all)

```rust
use dotrs::prelude::*;

fn write_record(out: &mut impl Write) -> IoResult<()> {
    out.write_all(b"HEADER:")?;
    out.write_all("日本語データ".as_bytes())?;
    out.flush()
}

fn example() -> IoResult<Vec<u8>> {
    let mut mem = Vec::new();
    write_record(&mut mem)?;
    Ok(mem)
}
```
