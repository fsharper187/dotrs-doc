[サンプル集トップ](../../index.md) > [System.Text](../index.md) > EncodeMap ｜ [仕様リファレンスへ戻る](../../../docs/System.Text/types/EncodeMap.md)

# EncodeMap コード例

`EncodeMap<'a>` のコンパイル可能な Panic-Free コード例です（`feature = "encoding"`）。

## from_sorted_slice
[仕様を見る](../../../docs/System.Text/types/EncodeMap.md#from_sorted_slice)

```rust
use dotrs::System::Text::{EncodeMap, Encoding, EncodingError};

// Unicode スカラー値昇順 ('髙': U+9AD9 < '﨑': U+FA11)
static KANJI_FALLBACK: &[(char, &str)] = &[('髙', "高"), ('﨑', "崎")];
static KANJI_MAP: EncodeMap<'static> = EncodeMap::from_sorted_slice(KANJI_FALLBACK);

fn encode_euc_safe(text: &str) -> Result<Vec<u8>, EncodingError> {
    Encoding::EucJp.encode_with_map(text, &KANJI_MAP)
}
```

## from_entries
[仕様を見る](../../../docs/System.Text/types/EncodeMap.md#from_entries)

```rust
use dotrs::System::Text::{EncodeMap, Encoding, EncodingError};

fn encode_latin1_with_unsorted_map(text: &str) -> Result<Vec<u8>, EncodingError> {
    let entries = [('😀', ":grin:"), ('あ', "a")];
    let map = EncodeMap::from_entries(&entries);
    Encoding::Latin1.encode_with_map(text, &map)
}
```

## lookup
[仕様を見る](../../../docs/System.Text/types/EncodeMap.md#lookup)

```rust
use dotrs::System::Text::EncodeMap;

fn resolve_char<'a>(map: &EncodeMap<'a>, ch: char) -> &'a str {
    map.lookup(ch).unwrap_or("?")
}
```
