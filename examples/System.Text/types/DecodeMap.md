[サンプル集トップ](../../index.md) > [System.Text](../index.md) > DecodeMap ｜ [仕様リファレンスへ戻る](../../../docs/System.Text/types/DecodeMap.md)

# DecodeMap コード例

`DecodeMap<'a>` のコンパイル可能な Panic-Free コード例です（`feature = "encoding"`）。

## from_sorted_slice
[仕様を見る](../../../docs/System.Text/types/DecodeMap.md#from_sorted_slice)

```rust
use dotrs::System::Text::{DecodeMap, Encoding, EncodingError};

static SORTED_GAIJI: &[(&[u8], &str)] = &[
    (b"\xF0\x40", "[外字1]"),
    (b"\xF0\x41", "[外字2]"),
];
static GAIJI_MAP: DecodeMap<'static> = DecodeMap::from_sorted_slice(SORTED_GAIJI);

fn decode_sjis_gaiji(bytes: &[u8]) -> Result<String, EncodingError> {
    Encoding::ShiftJis.decode_with_map(bytes, &GAIJI_MAP)
}
```

## from_entries
[仕様を見る](../../../docs/System.Text/types/DecodeMap.md#from_entries)

```rust
use dotrs::System::Text::{DecodeMap, Encoding, EncodingError};

fn decode_unsorted_map(bytes: &[u8]) -> Result<String, EncodingError> {
    let entries = [(b"\xFF".as_slice(), "<FF>"), (b"\x80".as_slice(), "<EUR>")];
    let map = DecodeMap::from_entries(&entries);
    Encoding::Ascii.decode_with_map(bytes, &map)
}
```

## lookup
[仕様を見る](../../../docs/System.Text/types/DecodeMap.md#lookup)

```rust
use dotrs::System::Text::DecodeMap;

fn find_replacement<'a>(map: &DecodeMap<'a>, seq: &[u8]) -> &'a str {
    map.lookup(seq).unwrap_or("\u{FFFD}")
}
```
