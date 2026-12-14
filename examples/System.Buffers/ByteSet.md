[サンプル集トップ](../index.md) > [System.Buffers](./index.md) > ByteSet ｜ [仕様リファレンスへ戻る](../../docs/System.Buffers/ByteSet.md)

# ByteSet コード例

`ByteSet` の全 17 公開メソッドおよび定義済み定数のコンパイル可能なコード例です。

## empty
[仕様を見る](../../docs/System.Buffers/ByteSet.md#empty)

```rust
use dotrs::prelude::*;

fn empty_example() -> bool {
    const EMPTY_SET: ByteSet = ByteSet::empty();
    EMPTY_SET == ByteSet::EMPTY && !EMPTY_SET.contains(b'a')
}
```

## is_empty
[仕様を見る](../../docs/System.Buffers/ByteSet.md#is_empty)

```rust
use dotrs::prelude::*;

fn is_empty_example() -> bool {
    let empty = ByteSet::EMPTY;
    let non_empty = ByteSet::ASCII_DIGITS;
    empty.is_empty() && !non_empty.is_empty()
}
```

## from_bytes
[仕様を見る](../../docs/System.Buffers/ByteSet.md#from_bytes)

```rust
use dotrs::prelude::*;

fn from_bytes_example() -> bool {
    const DELIMITERS: ByteSet = ByteSet::from_bytes(b",;\t|");
    DELIMITERS.contains(b',') && DELIMITERS.contains(b'|') && !DELIMITERS.contains(b' ')
}
```

## from_ascii_str
[仕様を見る](../../docs/System.Buffers/ByteSet.md#from_ascii_str)

```rust
use dotrs::prelude::*;

fn from_ascii_str_example() -> Option<usize> {
    const PUNCT: ByteSet = ByteSet::from_ascii_str(".,:;!?");
    PUNCT.index_of_any_str("hello, world!")
}
```

## from_range
[仕様を見る](../../docs/System.Buffers/ByteSet.md#from_range)

```rust
use dotrs::prelude::*;

fn from_range_example() -> bool {
    const LOWER: ByteSet = ByteSet::from_range(b'a', b'z');
    const INVALID: ByteSet = ByteSet::from_range(200, 100);
    LOWER.contains(b'm') && !LOWER.contains(b'M') && INVALID.is_empty()
}
```

## insert
[仕様を見る](../../docs/System.Buffers/ByteSet.md#insert)

```rust
use dotrs::prelude::*;

fn insert_example() -> bool {
    const IDENT_CHARS: ByteSet = ByteSet::ASCII_ALPHANUMERIC.insert(b'_').insert(b'-');
    IDENT_CHARS.contains(b'_') && IDENT_CHARS.contains(b'9')
}
```

## remove
[仕様を見る](../../docs/System.Buffers/ByteSet.md#remove)

```rust
use dotrs::prelude::*;

fn remove_example() -> bool {
    const DIGITS_NO_ZERO: ByteSet = ByteSet::ASCII_DIGITS.remove(b'0');
    !DIGITS_NO_ZERO.contains(b'0') && DIGITS_NO_ZERO.contains(b'1')
}
```

## union
[仕様を見る](../../docs/System.Buffers/ByteSet.md#union)

```rust
use dotrs::prelude::*;

fn union_example() -> bool {
    const SET_A: ByteSet = ByteSet::from_bytes(b"abc");
    const SET_B: ByteSet = ByteSet::from_bytes(b"cde");
    let merged = SET_A.union(SET_B);
    merged.contains(b'a') && merged.contains(b'c') && merged.contains(b'e')
}
```

## intersection
[仕様を見る](../../docs/System.Buffers/ByteSet.md#intersection)

```rust
use dotrs::prelude::*;

fn intersection_example() -> bool {
    const SET_A: ByteSet = ByteSet::from_bytes(b"abc");
    const SET_B: ByteSet = ByteSet::from_bytes(b"bcd");
    let common = SET_A.intersection(SET_B);
    common == ByteSet::from_bytes(b"bc")
}
```

## complement
[仕様を見る](../../docs/System.Buffers/ByteSet.md#complement)

```rust
use dotrs::prelude::*;

fn complement_example() -> bool {
    let non_digits = ByteSet::ASCII_DIGITS.complement();
    !non_digits.contains(b'5') && non_digits.contains(b'A') && non_digits.contains(0xFF)
}
```

## contains
[仕様を見る](../../docs/System.Buffers/ByteSet.md#contains)

```rust
use dotrs::prelude::*;

fn contains_example() -> bool {
    ByteSet::ASCII_HEX_DIGITS.contains(b'f')
        && ByteSet::ASCII_HEX_DIGITS.contains(b'F')
        && !ByteSet::ASCII_HEX_DIGITS.contains(b'g')
}
```

## index_of_any
[仕様を見る](../../docs/System.Buffers/ByteSet.md#index_of_any)

```rust
use dotrs::prelude::*;

fn index_of_any_example() -> Option<usize> {
    let payload = b"status=200 OK";
    ByteSet::ASCII_DIGITS.index_of_any(payload) // Some(7)
}
```

## index_of_any_except
[仕様を見る](../../docs/System.Buffers/ByteSet.md#index_of_any_except)

```rust
use dotrs::prelude::*;

fn trim_leading_whitespace(input: &[u8]) -> &[u8] {
    match ByteSet::ASCII_WHITESPACE.index_of_any_except(input) {
        Some(pos) => input.get(pos..).unwrap_or(b""),
        None => b"",
    }
}
```

## last_index_of_any
[仕様を見る](../../docs/System.Buffers/ByteSet.md#last_index_of_any)

```rust
use dotrs::prelude::*;

fn last_index_of_any_example() -> Option<usize> {
    let payload = b"123abc456def";
    ByteSet::ASCII_DIGITS.last_index_of_any(payload) // Some(8)
}
```

## contains_any
[仕様を見る](../../docs/System.Buffers/ByteSet.md#contains_any)

```rust
use dotrs::prelude::*;

fn contains_any_example() -> bool {
    let line = b"key:value";
    let sep = ByteSet::from_bytes(b":=");
    sep.contains_any(line)
}
```

## index_of_any_str
[仕様を見る](../../docs/System.Buffers/ByteSet.md#index_of_any_str)

```rust
use dotrs::prelude::*;

fn split_at_first_delimiter(text: &str) -> (&str, &str) {
    const DELIM: ByteSet = ByteSet::from_ascii_str(":=");
    if let Some(pos) = DELIM.index_of_any_str(text) {
        if let (Some(head), Some(tail)) = (text.get(..pos), text.get(pos + 1..)) {
            return (head, tail);
        }
    }
    (text, "")
}
```

## contains_any_str
[仕様を見る](../../docs/System.Buffers/ByteSet.md#contains_any_str)

```rust
use dotrs::prelude::*;

fn has_ascii_control_or_whitespace(text: &str) -> bool {
    ByteSet::ASCII_WHITESPACE.contains_any_str(text)
}
```
