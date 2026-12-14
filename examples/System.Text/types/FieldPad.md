[サンプル集トップ](../../index.md) > [System.Text](../index.md) > FieldPad ｜ [仕様リファレンスへ戻る](../../../docs/System.Text/types/FieldPad.md)

# FieldPad コード例

`FieldPad` のコンパイル可能な Panic-Free コード例です（`feature = "encoding"`）。

## basic_usage
[仕様を見る](../../../docs/System.Text/types/FieldPad.md)

```rust
use dotrs::System::Text::{Encoding, EncodingError, FieldPad, PadDirection};

fn build_various_padded_fields() -> Result<(Vec<u8>, Vec<u8>, Vec<u8>), EncodingError> {
    // 1. EBCDIC Cp930 全角空白パディング（端数 1 バイトは 0x40 で自動補完）
    let fw = Encoding::Cp930.encode_fixed_field(
        "A",
        8,
        PadDirection::Right,
        FieldPad::FullwidthSpace,
    )?;
    // 2. Shift_JIS 右詰め・ゼロ埋め
    let zero = Encoding::ShiftJis.encode_fixed_field(
        "75",
        6,
        PadDirection::Left,
        FieldPad::Zero,
    )?;
    // 3. カスタム 1 バイトパディング（ASCII '*' = 0x2A）
    let star = Encoding::Ascii.encode_fixed_field(
        "OK",
        5,
        PadDirection::Right,
        FieldPad::CustomSbcs(b'*'),
    )?;
    Ok((fw, zero, star))
}
```
