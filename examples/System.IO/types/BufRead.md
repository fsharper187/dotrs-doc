[サンプル集トップ](../../index.md) > [System.IO](../index.md) > BufRead ｜ [仕様リファレンスへ戻る](../../../docs/System.IO/types/BufRead.md)

# BufRead コード例

`BufRead` トレイトの全メソッドのコンパイル可能な Panic-Free コード例です。

## fill_buf
[仕様を見る](../../../docs/System.IO/types/BufRead.md#fill_buf)

```rust
use dotrs::prelude::*;

fn peek_first_byte(reader: &mut impl BufRead) -> IoResult<Option<u8>> {
    let available = reader.fill_buf()?;
    Ok(available.first().copied())
}

fn example() -> IoResult<Option<u8>> {
    let mut br = BufReader::new(b"ABC".as_slice());
    peek_first_byte(&mut br) // Ok(Some(b'A'))
}
```

## consume
[仕様を見る](../../../docs/System.IO/types/BufRead.md#consume)

```rust
use dotrs::prelude::*;

fn skip_leading_spaces(reader: &mut impl BufRead) -> IoResult<()> {
    loop {
        let buf = reader.fill_buf()?;
        if buf.is_empty() {
            return Ok(());
        }
        let spaces = buf.iter().take_while(|&&b| b == b' ').count();
        if spaces == 0 {
            return Ok(());
        }
        reader.consume(spaces);
    }
}
```

## read_until
[仕様を見る](../../../docs/System.IO/types/BufRead.md#read_until)

```rust
use dotrs::prelude::*;

fn read_nul_records(input: &[u8]) -> IoResult<Vec<Vec<u8>>> {
    let mut reader = BufReader::new(input);
    let mut records = Vec::new();
    loop {
        let mut rec = Vec::new();
        let n = reader.read_until(b'\0', &mut rec)?;
        if n == 0 {
            break;
        }
        records.push(rec);
    }
    Ok(records)
}
```

## read_line
[仕様を見る](../../../docs/System.IO/types/BufRead.md#read_line)

```rust
use dotrs::prelude::*;

fn collect_non_empty_lines(input: &[u8]) -> IoResult<Vec<String>> {
    let mut reader = BufReader::new(input);
    let mut result = Vec::new();
    let mut line = String::new();
    loop {
        line.clear();
        let n = reader.read_line(&mut line)?;
        if n == 0 {
            break;
        }
        let trimmed = line.trim_end_matches(['\r', '\n']);
        if !trimmed.is_empty() {
            result.push(String::from(trimmed));
        }
    }
    Ok(result)
}
```

## lines
[仕様を見る](../../../docs/System.IO/types/BufRead.md#lines)

```rust
use dotrs::prelude::*;

fn parse_config_lines(input: &[u8]) -> IoResult<Vec<String>> {
    let reader = BufReader::new(input);
    let mut lines = Vec::new();
    for line_res in reader.lines() {
        let line = line_res?;
        if !line.starts_with('#') {
            lines.push(line);
        }
    }
    Ok(lines)
}
```
