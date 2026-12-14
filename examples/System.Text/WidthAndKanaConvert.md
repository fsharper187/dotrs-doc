[サンプル集トップ](../index.md) > [System.Text](./index.md) > WidthAndKanaConvert ｜ [仕様リファレンスへ戻る](../../docs/System.Text/WidthAndKanaConvert.md)

# WidthAndKanaConvert コード例

## to_fullwidth

[仕様を見る](../../docs/System.Text/WidthAndKanaConvert.md#to_fullwidth)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::to_fullwidth;

fn convert_all_full() -> String {
    to_fullwidth("ABC 123! ｶﾞｷﾞﾊﾟ") // "ＡＢＣ　１２３！　ガギパ"
}
```

## to_fullwidth_with

[仕様を見る](../../docs/System.Text/WidthAndKanaConvert.md#to_fullwidth_with)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::to_fullwidth_with;

fn convert_selective_full() -> (String, String) {
    let digits_only = to_fullwidth_with("A12-34", WidthTargets::DIGITS); // "A１２-３４"
    let currency = to_fullwidth_with("$¢¥", WidthTargets::CURRENCY_SYMBOLS); // "＄￠￥"
    (digits_only, currency)
}
```

## to_halfwidth

[仕様を見る](../../docs/System.Text/WidthAndKanaConvert.md#to_halfwidth)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::to_halfwidth;

fn convert_all_half() -> String {
    to_halfwidth("ＡＢＣ　１２３！　ガギパ") // "ABC 123! ｶﾞｷﾞﾊﾟ"
}
```

## to_halfwidth_with

[仕様を見る](../../docs/System.Text/WidthAndKanaConvert.md#to_halfwidth_with)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{to_fullwidth_with, to_halfwidth_with};

fn normalize_business_text(input: &str) -> String {
    // 英数字・記号・空白は半角、カタカナは全角に統一する業務正規化
    let step1 = to_halfwidth_with(input, WidthTargets::ASCII);
    to_fullwidth_with(&step1, WidthTargets::KATAKANA)
}
```

## halfwidth_katakana_to_fullwidth

[仕様を見る](../../docs/System.Text/WidthAndKanaConvert.md#halfwidth_katakana_to_fullwidth)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::halfwidth_katakana_to_fullwidth;

fn kana_to_full() -> String {
    halfwidth_katakana_to_fullwidth("東京ABC ｶﾞｷﾞﾊﾟｳﾞ｡｢｣") // "東京ABC ガギパヴ。「」"
}
```

## fullwidth_katakana_to_halfwidth

[仕様を見る](../../docs/System.Text/WidthAndKanaConvert.md#fullwidth_katakana_to_halfwidth)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::fullwidth_katakana_to_halfwidth;

fn kana_to_half() -> String {
    fullwidth_katakana_to_halfwidth("東京ABC ガギパヴ。「」") // "東京ABC ｶﾞｷﾞﾊﾟｳﾞ｡｢｣"
}
```

## hiragana_to_katakana

[仕様を見る](../../docs/System.Text/WidthAndKanaConvert.md#hiragana_to_katakana)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::hiragana_to_katakana;

fn to_kata() -> String {
    hiragana_to_katakana("あいうえおゔゝゞー東京ABC") // "アイウエオヴヽヾー東京ABC"
}
```

## katakana_to_hiragana

[仕様を見る](../../docs/System.Text/WidthAndKanaConvert.md#katakana_to_hiragana)

```rust
use dotrs::prelude::*;
use dotrs::System::Text::katakana_to_hiragana;

fn to_hira() -> String {
    katakana_to_hiragana("アイウエオヴヽヾーヷ東京ABC") // "あいうえおゔゝゞーヷ東京ABC"
}
```
