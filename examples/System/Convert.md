[サンプル集トップ](../index.md) > [System](./index.md) > Convert ｜ [仕様リファレンスへ戻る](../../docs/System/Convert.md)

# Convert コード例

## to_base64_string

[仕様を見る](../../docs/System/Convert.md#to_base64_string)

```rust
use dotrs::prelude::*;

fn encode_standard_base64() {
    let encoded = Convert::to_base64_string(b"Hello, dotrs!");
    Console::write_line(&format!("Base64: {encoded}"));
}
```

## from_base64

[仕様を見る](../../docs/System/Convert.md#from_base64)

```rust
use dotrs::prelude::*;

fn decode_standard_base64() -> Result<Vec<u8>, dotrs::System::ConvertError> {
    let decoded = Convert::from_base64("SGVs\r\n bG8=\t ")?;
    if let Ok(text) = core::str::from_utf8(&decoded) {
        Console::write_line(&format!("デコード文字列: {text}"));
    }
    Ok(decoded)
}
```

## to_base64_url_string

[仕様を見る](../../docs/System/Convert.md#to_base64_url_string)

```rust
use dotrs::prelude::*;

fn encode_base64_url() {
    let raw = [0xFB_u8, 0xFF];
    let encoded = Convert::to_base64_url_string(&raw);
    Console::write_line(&format!("Base64Url: {encoded}"));
}
```

## from_base64_url

[仕様を見る](../../docs/System/Convert.md#from_base64_url)

```rust
use dotrs::prelude::*;

fn decode_base64_url() -> Result<(Vec<u8>, Vec<u8>), dotrs::System::ConvertError> {
    let no_pad = Convert::from_base64_url("-_8")?;
    let with_pad = Convert::from_base64_url("-_8=")?;
    Console::write_line(&format!("同一結果: {}", no_pad == with_pad));
    Ok((no_pad, with_pad))
}
```

## to_hex_string

[仕様を見る](../../docs/System/Convert.md#to_hex_string)

```rust
use dotrs::prelude::*;

fn encode_upper_hex() {
    let raw = [0x0A_u8, 0xFE, 0x19];
    let hex = Convert::to_hex_string(&raw);
    Console::write_line(&format!("大文字 Hex: {hex}"));
}
```

## to_hex_string_lower

[仕様を見る](../../docs/System/Convert.md#to_hex_string_lower)

```rust
use dotrs::prelude::*;

fn encode_lower_hex() {
    let raw = [0x0A_u8, 0xFE, 0x19];
    let hex = Convert::to_hex_string_lower(&raw);
    Console::write_line(&format!("小文字 Hex: {hex}"));
}
```

## from_hex

[仕様を見る](../../docs/System/Convert.md#from_hex)

```rust
use dotrs::prelude::*;

fn decode_hex_bytes() -> Result<Vec<u8>, dotrs::System::ConvertError> {
    let bytes = Convert::from_hex("0aFe19")?;
    Console::write_line(&format!("バイト列: {bytes:?}"));
    Ok(bytes)
}
```
