[サンプル集トップ](../index.md) > [System](./index.md) > Decimal ｜ [仕様リファレンスへ戻る](../../docs/System/Decimal.md)

# Decimal コード例

## from_parts

[仕様を見る](../../docs/System/Decimal.md#from_parts)

```rust
use dotrs::prelude::*;

const CONST_DEC: Option<Decimal> = Decimal::from_parts(1250, 0, 0, false, 2);

fn run() -> Option<()> {
    let d = Decimal::from_parts(-123456, 789, 1, true, 5)?;
    let _c = CONST_DEC?;
    let _invalid = Decimal::from_parts(1, 0, 0, false, 29); // None (scale > 28)
    let _ = d;
    Some(())
}
```

## to_parts

[仕様を見る](../../docs/System/Decimal.md#to_parts)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let d = Decimal::from_parts(100, 2, 3, true, 4)?;
    let (lo, mid, hi, is_negative, scale) = d.to_parts();
    let _summary = (lo, mid, hi, is_negative, scale);
    Some(())
}
```

## from_u32_parts

[仕様を見る](../../docs/System/Decimal.md#from_u32_parts)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let d = Decimal::from_u32_parts(u32::MAX, 42, 7, false, 28)?;
    let _invalid = Decimal::from_u32_parts(1, 0, 0, false, 29); // None
    let _ = d;
    Some(())
}
```

## to_u32_parts

[仕様を見る](../../docs/System/Decimal.md#to_u32_parts)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let d = Decimal::from_u32_parts(u32::MAX, 42, 7, false, 28)?;
    let (lo, mid, hi, is_negative, scale) = d.to_u32_parts();
    let _ = (lo, mid, hi, is_negative, scale);
    Some(())
}
```

## from_bits

[仕様を見る](../../docs/System/Decimal.md#from_bits)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let bits = Decimal::new(1999, 2)?.to_bits();
    let restored = Decimal::from_bits(bits)?;
    // 予約ビットが非ゼロの不正配列は None
    let _invalid_flags = Decimal::from_bits([1, 0, 0, 0x0000_0001]);
    let _ = restored;
    Some(())
}
```

## to_bits

[仕様を見る](../../docs/System/Decimal.md#to_bits)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let d = Decimal::from_parts(12345, 0, 0, true, 2)?;
    let [lo, mid, hi, flags] = d.to_bits();
    let _ = (lo, mid, hi, flags);
    Some(())
}
```

## from_i128_with_scale

[仕様を見る](../../docs/System/Decimal.md#from_i128_with_scale)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let d = Decimal::from_i128_with_scale(-1_000_000_000_000_000_000_000_000_000, 27)?;
    // 96 bit を超える仮数は None
    let _overflow = Decimal::from_i128_with_scale(1i128 << 96, 0);
    let _ = d;
    Some(())
}
```

## from_u128_with_scale

[仕様を見る](../../docs/System/Decimal.md#from_u128_with_scale)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let d = Decimal::from_u128_with_scale(123_456_789_012_345_678_901_234, true, 6)?;
    let _overflow = Decimal::from_u128_with_scale(1u128 << 96, false, 0); // None
    let _ = d;
    Some(())
}
```

## new

[仕様を見る](../../docs/System/Decimal.md#new)

```rust
use dotrs::prelude::*;

const TAX_RATE: Option<Decimal> = Decimal::new(10, 2); // 0.10

fn run() -> Option<()> {
    let price = Decimal::new(1250, 2)?; // 12.50
    let rate = TAX_RATE?;
    let _tax = price.checked_mul(rate)?;
    Some(())
}
```

## from_i64

[仕様を見る](../../docs/System/Decimal.md#from_i64)

```rust
use dotrs::prelude::*;

const MIN_I64_DEC: Decimal = Decimal::from_i64(i64::MIN);

fn run() {
    let _d = Decimal::from_i64(-42);
    let _min = MIN_I64_DEC;
}
```

## from_u64

[仕様を見る](../../docs/System/Decimal.md#from_u64)

```rust
use dotrs::prelude::*;

const MAX_U64_DEC: Decimal = Decimal::from_u64(u64::MAX);

fn run() {
    let _d = Decimal::from_u64(100_000);
    let _max = MAX_U64_DEC;
}
```

## scale

[仕様を見る](../../docs/System/Decimal.md#scale)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let d = Decimal::try_parse("12.50")?;
    let _s: u8 = d.scale(); // 2
    Some(())
}
```

## is_zero

[仕様を見る](../../docs/System/Decimal.md#is_zero)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let zero_scaled = Decimal::new(0, 2)?;
    let neg_zero = Decimal::from_parts(0, 0, 0, true, 2)?;
    let _a = zero_scaled.is_zero(); // true
    let _b = neg_zero.is_zero(); // true
    let _c = Decimal::ONE.is_zero(); // false
    Some(())
}
```

## is_negative

[仕様を見る](../../docs/System/Decimal.md#is_negative)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let neg_zero = Decimal::from_parts(0, 0, 0, true, 2)?;
    let _nz = neg_zero.is_negative(); // false
    let _m1 = Decimal::MINUS_ONE.is_negative(); // true
    Some(())
}
```

## is_integer

[仕様を見る](../../docs/System/Decimal.md#is_integer)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let d200 = Decimal::new(200, 2)?; // 2.00
    let d150 = Decimal::new(150, 2)?; // 1.50
    let _a = d200.is_integer(); // true
    let _b = d150.is_integer(); // false
    Some(())
}
```

## signum

[仕様を見る](../../docs/System/Decimal.md#signum)

```rust
use dotrs::prelude::*;

fn run() {
    let _neg = Decimal::MINUS_ONE.signum(); // -1
    let _zero = Decimal::ZERO.signum(); // 0
    let _pos = Decimal::TEN.signum(); // 1
}
```

## abs

[仕様を見る](../../docs/System/Decimal.md#abs)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let neg = Decimal::try_parse("-12.34")?;
    let _pos = neg.abs(); // 12.34
    Some(())
}
```

## mantissa_u128

[仕様を見る](../../docs/System/Decimal.md#mantissa_u128)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let d = Decimal::try_parse("-12.34")?;
    let _raw: u128 = d.mantissa_u128(); // 1234
    Some(())
}
```

## mantissa_i128

[仕様を見る](../../docs/System/Decimal.md#mantissa_i128)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let d = Decimal::try_parse("-12.34")?;
    let _signed: i128 = d.mantissa_i128(); // -1234
    Some(())
}
```

## normalize

[仕様を見る](../../docs/System/Decimal.md#normalize)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let d = Decimal::new(150, 2)?; // 1.50 (scale == 2)
    let norm = d.normalize(); // 1.5 (scale == 1)
    let _s = norm.scale();
    Some(())
}
```

## checked_neg

[仕様を見る](../../docs/System/Decimal.md#checked_neg)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let pos = Decimal::new(42, 0)?;
    let _neg = pos.checked_neg()?; // -42
    let _zero = Decimal::ZERO.checked_neg()?; // 0
    Some(())
}
```

## checked_add

[仕様を見る](../../docs/System/Decimal.md#checked_add)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let a = Decimal::new(1, 1)?; // 0.1
    let b = Decimal::new(2, 1)?; // 0.2
    let _sum = a.checked_add(b)?; // 0.3
    let _overflow = Decimal::MAX.checked_add(Decimal::ONE); // None
    Some(())
}
```

## checked_sub

[仕様を見る](../../docs/System/Decimal.md#checked_sub)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let a = Decimal::new(100, 2)?; // 1.00
    let b = Decimal::new(35, 2)?; // 0.35
    let _diff = a.checked_sub(b)?; // 0.65
    let _underflow = Decimal::MIN.checked_sub(Decimal::ONE); // None
    Some(())
}
```

## checked_mul

[仕様を見る](../../docs/System/Decimal.md#checked_mul)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let a = Decimal::new(25, 1)?; // 2.5
    let b = Decimal::new(1, 28)?; // 1e-28
    // 28 桁超過部分は ToEven で丸められる -> 2e-28
    let _rounded = a.checked_mul(b)?;
    let _overflow = Decimal::MAX.checked_mul(Decimal::TWO); // None
    Some(())
}
```

## saturating_add

[仕様を見る](../../docs/System/Decimal.md#saturating_add)

```rust
use dotrs::prelude::*;

fn run() {
    let _sat_max = Decimal::MAX.saturating_add(Decimal::ONE); // Decimal::MAX
    let _normal = Decimal::TEN.saturating_add(Decimal::TWO); // 12
}
```

## saturating_sub

[仕様を見る](../../docs/System/Decimal.md#saturating_sub)

```rust
use dotrs::prelude::*;

fn run() {
    let _sat_min = Decimal::MIN.saturating_sub(Decimal::ONE); // Decimal::MIN
    let _normal = Decimal::TEN.saturating_sub(Decimal::TWO); // 8
}
```

## saturating_mul

[仕様を見る](../../docs/System/Decimal.md#saturating_mul)

```rust
use dotrs::prelude::*;

fn run() {
    let _sat_max = Decimal::MAX.saturating_mul(Decimal::TWO); // Decimal::MAX
    let _sat_min = Decimal::MAX.saturating_mul(-Decimal::TWO); // Decimal::MIN
}
```

## checked_div

[仕様を見る](../../docs/System/Decimal.md#checked_div)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let three = Decimal::from_i64(3);
    let _two_thirds = Decimal::TWO.checked_div(three)?; // 0.6666666666666666666666666667
    let _div_by_zero = Decimal::ONE.checked_div(Decimal::ZERO); // None
    Some(())
}
```

## checked_div_with_rounding

[仕様を見る](../../docs/System/Decimal.md#checked_div_with_rounding)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let three = Decimal::from_i64(3);
    let _trunc = Decimal::TWO.checked_div_with_rounding(three, MidpointRounding::ToZero)?;
    let _even = Decimal::TWO.checked_div_with_rounding(three, MidpointRounding::ToEven)?;
    Some(())
}
```

## checked_rem

[仕様を見る](../../docs/System/Decimal.md#checked_rem)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let a = Decimal::try_parse("-10.5")?;
    let three = Decimal::from_i64(3);
    let _rem = a.checked_rem(three)?; // -1.5
    let _div_zero = a.checked_rem(Decimal::ZERO); // None
    Some(())
}
```

## round

[仕様を見る](../../docs/System/Decimal.md#round)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let a = Decimal::try_parse("12.345")?;
    let b = Decimal::try_parse("12.355")?;
    let _ra = a.round(2); // 12.34 (ToEven)
    let _rb = b.round(2); // 12.36 (ToEven)
    Some(())
}
```

## round_with_mode

[仕様を見る](../../docs/System/Decimal.md#round_with_mode)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let v = Decimal::try_parse("-2.5")?;
    let _even = v.round_with_mode(0, MidpointRounding::ToEven); // -2
    let _away = v.round_with_mode(0, MidpointRounding::AwayFromZero); // -3
    let _floor = v.round_with_mode(0, MidpointRounding::ToNegativeInfinity); // -3
    let _ceil = v.round_with_mode(0, MidpointRounding::ToPositiveInfinity); // -2
    Some(())
}
```

## trunc

[仕様を見る](../../docs/System/Decimal.md#trunc)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let v = Decimal::try_parse("-2.75")?;
    let _t = v.trunc(); // -2
    Some(())
}
```

## floor

[仕様を見る](../../docs/System/Decimal.md#floor)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let v = Decimal::try_parse("-2.75")?;
    let _f = v.floor(); // -3
    Some(())
}
```

## ceil

[仕様を見る](../../docs/System/Decimal.md#ceil)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let v = Decimal::try_parse("-2.75")?;
    let _c = v.ceil(); // -2
    Some(())
}
```

## fract

[仕様を見る](../../docs/System/Decimal.md#fract)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let v = Decimal::try_parse("-2.75")?;
    let _frac = v.fract(); // -0.75
    Some(())
}
```

## to_i64

[仕様を見る](../../docs/System/Decimal.md#to_i64)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let d = Decimal::try_parse("-42.9")?;
    let _i = d.to_i64()?; // -42
    let _out_of_range = Decimal::MAX.to_i64(); // None
    Some(())
}
```

## to_u64

[仕様を見る](../../docs/System/Decimal.md#to_u64)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let small_neg = Decimal::try_parse("-0.9")?;
    let _zero = small_neg.to_u64()?; // 0
    let _neg_one = Decimal::MINUS_ONE.to_u64(); // None
    Some(())
}
```

## to_i128

[仕様を見る](../../docs/System/Decimal.md#to_i128)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let d = Decimal::try_parse("12345678901234567890.75")?;
    let _i = d.to_i128()?; // 12345678901234567890
    Some(())
}
```

## try_from_f64

[仕様を見る](../../docs/System/Decimal.md#try_from_f64)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let _d = Decimal::try_from_f64(0.1)?; // 0.1
    let _nan = Decimal::try_from_f64(f64::NAN); // None
    let _inf = Decimal::try_from_f64(f64::INFINITY); // None
    Some(())
}
```

## to_f64

[仕様を見る](../../docs/System/Decimal.md#to_f64)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let d = Decimal::try_parse("12.5")?;
    let _f: f64 = d.to_f64(); // 12.5
    Some(())
}
```

## try_parse

[仕様を見る](../../docs/System/Decimal.md#try_parse)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let _a = Decimal::try_parse("12.50")?;
    let _b = Decimal::try_parse("1.25e-3")?; // 0.00125
    let _bad = Decimal::try_parse("abc"); // None
    Some(())
}
```

## parse

[仕様を見る](../../docs/System/Decimal.md#parse)

```rust
use dotrs::prelude::*;
use dotrs::System::DecimalParseError;

fn run() -> Result<Decimal, DecimalParseError> {
    let parsed = Decimal::parse("  -123.450  ")?;
    if let Err(err) = Decimal::parse("79228162514264337593543950336") {
        let _is_overflow = err == DecimalParseError::Overflow;
    }
    Ok(parsed)
}
```

## trait_arithmetic_ops

[仕様を見る](../../docs/System/Decimal.md#trait_arithmetic_ops)

```rust
use dotrs::prelude::*;

fn run() {
    let mut acc = Decimal::from_i64(10);
    acc += &Decimal::TWO;
    acc -= Decimal::ONE;
    acc *= Decimal::TWO;
    acc /= Decimal::TWO;
    acc %= Decimal::TEN;

    let _neg = -acc;
    let _ref_sum = &Decimal::TEN + &Decimal::TWO;
    // 演算子はゼロ除算やオーバーフローでパニックせず飽和／ZERO を返す
    let _sat_max = Decimal::MAX + Decimal::ONE;
    let _div_zero = Decimal::ONE / Decimal::ZERO;
    let _rem_zero = Decimal::ONE % Decimal::ZERO;
}
```

## trait_conversions

[仕様を見る](../../docs/System/Decimal.md#trait_conversions)

```rust
use core::convert::TryFrom;
use dotrs::prelude::*;
use dotrs::System::DecimalParseError;

fn run() -> Result<(), DecimalParseError> {
    let _def = Decimal::default(); // 0
    let _from_i32 = Decimal::from(-42_i32);
    let _from_u64 = Decimal::from(42_u64);
    let _from_usize = Decimal::from(100_usize);

    let _try_i128 = Decimal::try_from(-123_i128); // Ok
    let _try_u128_over = Decimal::try_from(1u128 << 96); // Err(())

    let _parsed: Decimal = "12345.6789".parse()?;
    Ok(())
}
```

## trait_comparison_and_hash

[仕様を見る](../../docs/System/Decimal.md#trait_comparison_and_hash)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let d150 = Decimal::new(150, 2)?; // 1.50
    let d15 = Decimal::new(15, 1)?; // 1.5
    let neg_zero = Decimal::from_parts(0, 0, 0, true, 2)?;

    let mut dict: Dictionary<Decimal, &str> = Dictionary::new();
    dict.insert(d150, "one-point-five");
    dict.insert(neg_zero, "zero");

    // 正規化値で比較・ハッシュ化されるため別スケールでも同一キーとして参照可能
    let _found_15 = dict.get(&d15);
    let _found_zero = dict.get(&Decimal::ZERO);
    let _ordered = Decimal::from_i64(-5) < d15;
    Some(())
}
```

## trait_formatting

[仕様を見る](../../docs/System/Decimal.md#trait_formatting)

```rust
use dotrs::prelude::*;

fn run() -> Option<()> {
    let d = Decimal::try_parse("12.50")?;
    let neg_zero = Decimal::try_parse("-0.00")?;
    let _disp = format!("{d}"); // "12.50"
    let _zero_disp = format!("{neg_zero}"); // "0.00" (負符号は付かない)
    let _dbg = format!("{d:?}"); // "Decimal(12.50)"
    Some(())
}
```

## trait_json

[仕様を見る](../../docs/System/Decimal.md#trait_json)

```rust
use dotrs::prelude::*;

// Cargo.toml で feature = "json" が有効な場合
fn run() -> JsonResult<()> {
    let big = Decimal::try_parse("12345678901234567890.123456789")
        .ok_or_else(|| JsonError::invalid_value("invalid decimal"))?;

    // 29 桁精度を維持するため JSON 文字列としてシリアライズされる
    let json_text = JsonSerializer::serialize(&big)?;
    let _restored: Decimal = JsonSerializer::deserialize(&json_text)?;

    // JSON 数値からのデシリアライズもサポート
    let _from_number: Decimal = JsonSerializer::deserialize("19.99")?;

    // JsonValue への変換 (json! マクロでも利用可能)
    let obj = json!({ "price": big });
    let _ = obj;
    Ok(())
}
```
