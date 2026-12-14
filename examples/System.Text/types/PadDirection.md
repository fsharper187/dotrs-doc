[サンプル集トップ](../../index.md) > [System.Text](../index.md) > PadDirection ｜ [仕様リファレンスへ戻る](../../../docs/System.Text/types/PadDirection.md)

# PadDirection コード例

`PadDirection` のコンパイル可能な Panic-Free コード例です（`feature = "encoding"`）。

## basic_usage
[仕様を見る](../../../docs/System.Text/types/PadDirection.md)

```rust
use dotrs::System::Text::{Encoding, EncodingError, FieldPad, PadDirection};

fn format_record_fields(name: &str, amount: &str) -> Result<Vec<u8>, EncodingError> {
    let mut record = Vec::new();
    // 名称は左詰め・末尾空白埋め
    record.extend_from_slice(&Encoding::ShiftJis.encode_fixed_field(
        name,
        20,
        PadDirection::Right,
        FieldPad::Space,
    )?);
    // 金額は右詰め・先頭ゼロ埋め
    record.extend_from_slice(&Encoding::ShiftJis.encode_fixed_field(
        amount,
        8,
        PadDirection::Left,
        FieldPad::Zero,
    )?);
    Ok(record)
}
```
