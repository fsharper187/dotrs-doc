[サンプル集トップ](../../index.md) > [System.Diagnostics](../index.md) > ProcessEncoding ｜ [仕様リファレンスへ戻る](../../../docs/System.Diagnostics/types/ProcessEncoding.md)

# ProcessEncoding コード例

`ProcessEncoding` の全 6 公開メソッドのコンパイル可能なコード例です（`feature = "process"` が必要です）。

## from_encoding
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessEncoding.md#from_encoding)

```rust
use dotrs::prelude::*;

fn from_encoding_example() -> bool {
    const EUC: ProcessEncoding = ProcessEncoding::from_encoding(Encoding::EucJp);
    let jis: ProcessEncoding = Encoding::Iso2022Jp.into();
    EUC == ProcessEncoding::EUC_JP && jis == ProcessEncoding::ISO_2022_JP
}
```

## to_encoding
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessEncoding.md#to_encoding)

```rust
use dotrs::prelude::*;

fn to_encoding_example() -> bool {
    let sjis = ProcessEncoding::SHIFT_JIS.to_encoding();
    let cp930 = ProcessEncoding::CodePage(50930).to_encoding();
    let unsupported = ProcessEncoding::CodePage(850).to_encoding();
    sjis == Some(Encoding::ShiftJis)
        && cp930 == Some(Encoding::Cp930)
        && unsupported.is_none()
}
```

## decode
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessEncoding.md#decode)

```rust
use dotrs::prelude::*;

fn decode_example() -> IoResult<bool> {
    let bom_utf8 = b"\xEF\xBB\xBFhello";
    let text = ProcessEncoding::Utf8.decode(bom_utf8)?;

    let invalid_sjis = ProcessEncoding::SHIFT_JIS.decode(&[0x81]);
    Ok(text == "hello" && invalid_sjis.is_err())
}
```

## decode_lossy
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessEncoding.md#decode_lossy)

```rust
use dotrs::prelude::*;

fn decode_lossy_example() -> String {
    let broken_utf8 = b"ok:\xFF\xFE!";
    ProcessEncoding::Utf8.decode_lossy(broken_utf8)
}
```

## encode
[仕様を見る](../../../docs/System.Diagnostics/types/ProcessEncoding.md#encode)

```rust
use dotrs::prelude::*;

fn encode_example() -> IoResult<bool> {
    let raw = ProcessEncoding::SHIFT_JIS.encode("日本語_SJIS")?;
    let restored = ProcessEncoding::SHIFT_JIS.decode(&raw)?;
    Ok(restored == "日本語_SJIS")
}
```

## encode_lossy
[仕様を見る](../../../examples/System.Diagnostics/types/ProcessEncoding.md#encode_lossy)

```rust
use dotrs::prelude::*;

fn encode_lossy_example() -> bool {
    let bytes = ProcessEncoding::ASCII.encode_lossy("AあB");
    bytes == b"A?B"
}
```
