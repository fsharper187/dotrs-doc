[サンプル集トップ](../../index.md) > [System.IO](../index.md) > Read ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/Read.md)

# Read コード例

`Read` トレイトの全メソッドのコンパイル可能な Panic-Free コード例です。

## read
[仕様を見る](../../../docs/System.IO/types/Read.md#read)

```rust
use dotrs::prelude::*;

fn read_chunk(src: &mut impl Read) -> IoResult<Vec<u8>> {
    let mut buf = [0u8; 8];
    let n = src.read(&mut buf)?;
    Ok(buf.get(..n).unwrap_or(&[]).to_vec())
}

fn example() -> IoResult<Vec<u8>> {
    let mut data: &[u8] = b"hello";
    read_chunk(&mut data)
}
```

## read_exact
[仕様を見る](../../../docs/System.IO/types/Read.md#read_exact)

```rust
use dotrs::prelude::*;

fn read_magic(src: &mut impl Read) -> IoResult<[u8; 4]> {
    let mut magic = [0u8; 4];
    src.read_exact(&mut magic)?;
    Ok(magic)
}

fn example() -> bool {
    let mut short: &[u8] = b"AB";
    matches!(
        read_magic(&mut short).err().map(|e| e.kind()),
        Some(IoErrorKind::UnexpectedEof)
    )
}
```

## read_to_end
[仕様を見る](../../../docs/System.IO/types/Read.md#read_to_end)

```rust
use dotrs::prelude::*;

fn example() -> IoResult<(usize, Vec<u8>)> {
    let mut src: &[u8] = b"payload";
    let mut out = Vec::from(b"prefix:".as_slice());
    let n = src.read_to_end(&mut out)?;
    Ok((n, out))
}
```

## read_to_string
[仕様を見る](../../../docs/System.IO/types/Read.md#read_to_string)

```rust
use dotrs::prelude::*;

fn example() -> IoResult<String> {
    let mut src: &[u8] = "日本語テキスト".as_bytes();
    let mut text = String::new();
    let _ = src.read_to_string(&mut text)?;
    Ok(text)
}
```

## take
[仕様を見る](../../../docs/System.IO/types/Read.md#take)

```rust
use dotrs::prelude::*;

fn example() -> IoResult<String> {
    let src: &[u8] = b"0123456789";
    let mut limited = src.take(4);
    let mut head = String::new();
    let _ = limited.read_to_string(&mut head)?;
    Ok(head) // "0123"
}
```
