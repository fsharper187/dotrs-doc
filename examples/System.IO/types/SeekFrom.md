[サンプル集トップ](../../index.md) > [System.IO](../index.md) > SeekFrom ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/SeekFrom.md)

# SeekFrom コード例

`SeekFrom` の各バリアント（`Start`, `End`, `Current`）を使ったシーク操作のコンパイル可能な Panic-Free コード例です。

## basic_usage
[仕様を見る](../../../docs/System.IO/types/SeekFrom.md)

```rust
use dotrs::prelude::*;

fn inspect_positions() -> IoResult<(u64, u64, u64, [u8; 2])> {
    let mut cursor = Cursor::new(b"0123456789".as_slice());

    // 先頭から 2 バイト目へ移動
    let pos_start = cursor.seek(SeekFrom::Start(2))?;
    // 現在位置からさらに +3 バイト移動（位置 5）
    let pos_cur = cursor.seek(SeekFrom::Current(3))?;
    // 末尾から -2 バイト手前へ移動（位置 8）
    let pos_end = cursor.seek(SeekFrom::End(-2))?;

    let mut tail = [0u8; 2];
    cursor.read_exact(&mut tail)?;
    Ok((pos_start, pos_cur, pos_end, tail))
}
```
