[サンプル集トップ](../index.md) > [System](./index.md) > Guid ｜ [仕様リファレンスへ戻る](../../docs/System/Guid.md)

# Guid コード例

## create

[仕様を見る](../../docs/System/Guid.md#create)

```rust
use dotrs::prelude::*;

fn create_v4_pair() -> IoResult<(Guid, Guid)> {
    let g1 = Guid::create()?;
    let g2 = Guid::create()?;
    Console::write_line(&format!("UUID v4 #1: {g1}"));
    Console::write_line(&format!("UUID v4 #2: {g2}"));
    Ok((g1, g2))
}
```

## create_v7

[仕様を見る](../../docs/System/Guid.md#create_v7)

```rust
use dotrs::prelude::*;

fn create_monotonic_v7_ids() -> IoResult<Vec<Guid>> {
    let mut ids = Vec::with_capacity(4);
    for _ in 0..4 {
        ids.push(Guid::create_v7()?);
    }
    for window in ids.windows(2) {
        if let [prev, next] = window {
            let ordered = prev < next;
            Console::write_line(&format!("{prev} < {next} : {ordered}"));
        }
    }
    Ok(ids)
}
```

## create_v7_with_timestamp

[仕様を見る](../../docs/System/Guid.md#create_v7_with_timestamp)

```rust
use dotrs::prelude::*;

fn create_v7_for_fixed_time() -> IoResult<Option<Guid>> {
    let Some(utc) = UtcDateTime::from_ymd_hms(2026, 12, 11, 0, 0, 0) else {
        return Ok(None);
    };
    let guid = Guid::create_v7_with_timestamp(utc)?;
    Console::write_line(&format!("指定時刻 UUID v7: {guid}"));
    Ok(Some(guid))
}
```

## version

[仕様を見る](../../docs/System/Guid.md#version)

```rust
use dotrs::prelude::*;

fn inspect_guid_versions() -> IoResult<()> {
    let v4 = Guid::create()?;
    let v7 = Guid::create_v7()?;
    Console::write_line(&format!("v4 version = {}", v4.version()));
    Console::write_line(&format!("v7 version = {}", v7.version()));
    Console::write_line(&format!("empty version = {}", Guid::EMPTY.version()));
    Ok(())
}
```

## timestamp_millis_v7

[仕様を見る](../../docs/System/Guid.md#timestamp_millis_v7)

```rust
use dotrs::prelude::*;

fn extract_v7_timestamp() -> IoResult<()> {
    let v4 = Guid::create()?;
    let v7 = Guid::create_v7()?;
    Console::write_line(&format!("v4 ts = {:?}", v4.timestamp_millis_v7()));
    if let Some(ts_ms) = v7.timestamp_millis_v7() {
        Console::write_line(&format!("v7 unix millis = {ts_ms}"));
    }
    Ok(())
}
```

## to_string_n

[仕様を見る](../../docs/System/Guid.md#to_string_n)

```rust
use dotrs::prelude::*;

fn format_compact_guid() -> IoResult<String> {
    let guid = Guid::create()?;
    let compact = guid.to_string_n();
    Console::write_line(&format!("N format (len={}): {compact}", compact.len()));
    Ok(compact)
}
```

## to_string_b

[仕様を見る](../../docs/System/Guid.md#to_string_b)

```rust
use dotrs::prelude::*;

fn format_braced_guid() -> IoResult<String> {
    let guid = Guid::create()?;
    let braced = guid.to_string_b();
    Console::write_line(&format!("B format (len={}): {braced}", braced.len()));
    Ok(braced)
}
```

## from_bytes

[仕様を見る](../../docs/System/Guid.md#from_bytes)

```rust
use dotrs::prelude::*;

const SAMPLE_GUID: Guid = Guid::from_bytes([
    0x00, 0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77,
    0x88, 0x99, 0xaa, 0xbb, 0xcc, 0xdd, 0xee, 0xff,
]);

fn show_const_guid() {
    Console::write_line(&format!("from_bytes: {SAMPLE_GUID}"));
}
```

## as_bytes

[仕様を見る](../../docs/System/Guid.md#as_bytes)

```rust
use dotrs::prelude::*;

fn inspect_first_byte(guid: &Guid) {
    let bytes: &[u8; 16] = guid.as_bytes();
    if let Some(first) = bytes.first() {
        Console::write_line(&format!("先頭バイト: 0x{first:02X}"));
    }
}
```

## to_bytes

[仕様を見る](../../docs/System/Guid.md#to_bytes)

```rust
use dotrs::prelude::*;

fn copy_guid_bytes() -> IoResult<[u8; 16]> {
    let guid = Guid::create()?;
    let raw: [u8; 16] = guid.to_bytes();
    let restored = Guid::from_bytes(raw);
    Console::write_line(&format!("復元一致: {}", restored == guid));
    Ok(raw)
}
```

## is_empty

[仕様を見る](../../docs/System/Guid.md#is_empty)

```rust
use dotrs::prelude::*;

fn check_empty_guid() -> IoResult<()> {
    let empty = Guid::default();
    let generated = Guid::create()?;
    Console::write_line(&format!(
        "EMPTY={}, generated={}",
        empty.is_empty(),
        generated.is_empty()
    ));
    Ok(())
}
```

## try_parse

[仕様を見る](../../docs/System/Guid.md#try_parse)

```rust
use dotrs::prelude::*;

fn parse_various_guid_formats() {
    let inputs = [
        "00112233-4455-6677-8899-aabbccddeeff",
        "00112233445566778899AABBCCDDEEFF",
        " {00112233-4455-6677-8899-aabbccddeeff} ",
        "(00112233-4455-6677-8899-aabbccddeeff)",
        "{00112233-4455-6677-8899-aabbccddeeff)",
    ];
    for text in inputs {
        match Guid::try_parse(text) {
            Some(g) => Console::write_line(&format!("パース成功: {g}")),
            None => Console::write_line(&format!("パース失敗: {text}")),
        }
    }
}
```
