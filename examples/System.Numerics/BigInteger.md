[サンプル集トップ](../index.md) > [System.Numerics](./index.md) > BigInteger ｜ [仕様リファレンスへ戻る](../../docs/System.Numerics/BigInteger.md)

# BigInteger コード例

任意精度符号付き整数 `dotrs::System::Numerics::BigInteger` の定数・標準トレイト・演算子および全 57 メソッドのコード例です。使用時は Cargo Feature `numerics`（既定有効）と明示的な `use` 宣言が必要です。

## 定数と基本演算

[仕様を見る](../../docs/System.Numerics/BigInteger.md#定数一覧)

```rust
use dotrs::System::Numerics::BigInteger;

const ZERO_VAL: BigInteger = BigInteger::ZERO;
const ONE_VAL: BigInteger = BigInteger::ONE;
const MINUS_ONE_VAL: BigInteger = BigInteger::MINUS_ONE;

fn run() {
    let _z = ZERO_VAL.is_zero(); // true
    let _o = ONE_VAL.is_one(); // true
    let _m = MINUS_ONE_VAL.sign(); // -1
    let _def = BigInteger::default(); // 0
}
```

## 演算子と標準トレイト

[仕様を見る](../../docs/System.Numerics/BigInteger.md#トレイト実装)

```rust
use alloc::format;
use alloc::string::ToString;
use dotrs::System::MathError;
use dotrs::System::Numerics::BigInteger;

fn run() -> Result<(), MathError> {
    // From<12整数型> と算術・参照演算子
    let a = BigInteger::from(100i32);
    let b = BigInteger::from(250u64);
    let mut acc = &a + &b; // 350
    acc += BigInteger::from(50u8); // 400
    acc -= &a; // 300
    acc *= BigInteger::from(2i16); // 600
    let _neg = -&acc; // -600
    let _prod = &a * b; // 25000

    // FromStr と Display
    let huge: BigInteger = "  -123456789012345678901234567890  ".parse()?;
    let _text = huge.to_string(); // "-123456789012345678901234567890"
    let _formatted = format!("{huge}");

    // 2 の補数ビット演算子（値同士または参照同士で呼び出す）
    let x = BigInteger::from(-12345i32);
    let y = BigInteger::from(6789i32);
    let _de_morgan = !(&x | &y) == (!&x) & (!&y); // true
    let _xor_zero = (&x ^ &x).is_zero(); // true
    let _mask = BigInteger::from(-1i32) & BigInteger::from(0x55i32); // 0x55

    // 左シフト・算術右シフト（型接尾辞 u32 または usize を明示する）
    let _shl = BigInteger::ONE << 128u32;
    let _shr_neg = BigInteger::from(-9i32) >> 2usize; // -3
    let _shr_converge = (BigInteger::from(-1i32) >> 10u32) == BigInteger::MINUS_ONE; // true
    Ok(())
}
```

## from_i8

[仕様を見る](../../docs/System.Numerics/BigInteger.md#from_i8)

```rust
use dotrs::System::Numerics::BigInteger;

const LOW: BigInteger = BigInteger::from_i8(i8::MIN);
const HIGH: BigInteger = BigInteger::from_i8(i8::MAX);

fn run() {
    let _a = LOW.try_to_i8(); // Some(-128)
    let _b = HIGH.try_to_i8(); // Some(127)
}
```

## from_i16

[仕様を見る](../../docs/System.Numerics/BigInteger.md#from_i16)

```rust
use dotrs::System::Numerics::BigInteger;

const VAL: BigInteger = BigInteger::from_i16(-12345);

fn run() {
    let _v = VAL.try_to_i16(); // Some(-12345)
}
```

## from_i32

[仕様を見る](../../docs/System.Numerics/BigInteger.md#from_i32)

```rust
use dotrs::System::Numerics::BigInteger;

const VAL: BigInteger = BigInteger::from_i32(-1_000_000);

fn run() {
    let _v = VAL.try_to_i32(); // Some(-1000000)
}
```

## from_i64

[仕様を見る](../../docs/System.Numerics/BigInteger.md#from_i64)

```rust
use dotrs::System::Numerics::BigInteger;

const VAL: BigInteger = BigInteger::from_i64(i64::MIN);

fn run() {
    let _v = VAL.try_to_i64(); // Some(i64::MIN)
}
```

## from_isize

[仕様を見る](../../docs/System.Numerics/BigInteger.md#from_isize)

```rust
use dotrs::System::Numerics::BigInteger;

const VAL: BigInteger = BigInteger::from_isize(-4096);

fn run() {
    let _v = VAL.try_to_isize(); // Some(-4096)
}
```

## from_i128

[仕様を見る](../../docs/System.Numerics/BigInteger.md#from_i128)

```rust
use dotrs::System::Numerics::BigInteger;

const MIN_128: BigInteger = BigInteger::from_i128(i128::MIN);
const MAX_128: BigInteger = BigInteger::from_i128(i128::MAX);

fn run() {
    let _a = MIN_128.try_to_i128(); // Some(i128::MIN)
    let _b = MAX_128.try_to_i128(); // Some(i128::MAX)
    let _z = BigInteger::from_i128(0).is_zero(); // true
}
```

## from_u8

[仕様を見る](../../docs/System.Numerics/BigInteger.md#from_u8)

```rust
use dotrs::System::Numerics::BigInteger;

const VAL: BigInteger = BigInteger::from_u8(u8::MAX);

fn run() {
    let _v = VAL.try_to_u8(); // Some(255)
}
```

## from_u16

[仕様を見る](../../docs/System.Numerics/BigInteger.md#from_u16)

```rust
use dotrs::System::Numerics::BigInteger;

const VAL: BigInteger = BigInteger::from_u16(65535);

fn run() {
    let _v = VAL.try_to_u16(); // Some(65535)
}
```

## from_u32

[仕様を見る](../../docs/System.Numerics/BigInteger.md#from_u32)

```rust
use dotrs::System::Numerics::BigInteger;

const VAL: BigInteger = BigInteger::from_u32(0xCAFE_BABE);

fn run() {
    let _v = VAL.try_to_u32(); // Some(0xCAFE_BABE)
}
```

## from_u64

[仕様を見る](../../docs/System.Numerics/BigInteger.md#from_u64)

```rust
use dotrs::System::Numerics::BigInteger;

const VAL: BigInteger = BigInteger::from_u64(u64::MAX);

fn run() {
    let _v = VAL.try_to_u64(); // Some(u64::MAX)
}
```

## from_usize

[仕様を見る](../../docs/System.Numerics/BigInteger.md#from_usize)

```rust
use dotrs::System::Numerics::BigInteger;

const VAL: BigInteger = BigInteger::from_usize(1024);

fn run() {
    let _v = VAL.try_to_usize(); // Some(1024)
}
```

## from_u128

[仕様を見る](../../docs/System.Numerics/BigInteger.md#from_u128)

```rust
use dotrs::System::Numerics::BigInteger;

const VAL: BigInteger = BigInteger::from_u128(u128::MAX);

fn run() {
    let _v = VAL.try_to_u128(); // Some(u128::MAX)
    let _over = (&VAL + BigInteger::ONE).try_to_u128(); // None（ヒープ拡張）
}
```

## is_zero

[仕様を見る](../../docs/System.Numerics/BigInteger.md#is_zero)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _a = BigInteger::ZERO.is_zero(); // true
    let _b = BigInteger::from(-0i32).is_zero(); // true
    let _c = BigInteger::ONE.is_zero(); // false
}
```

## is_one

[仕様を見る](../../docs/System.Numerics/BigInteger.md#is_one)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _a = BigInteger::ONE.is_one(); // true
    let _b = BigInteger::MINUS_ONE.is_one(); // false
    let _c = BigInteger::ZERO.is_one(); // false
}
```

## is_even

[仕様を見る](../../docs/System.Numerics/BigInteger.md#is_even)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _a = BigInteger::ZERO.is_even(); // true
    let _b = BigInteger::from(-2i32).is_even(); // true
    let _c = BigInteger::from(-1i32).is_even(); // false
    let _d = (BigInteger::ONE << 200u32).is_even(); // true
}
```

## sign

[仕様を見る](../../docs/System.Numerics/BigInteger.md#sign)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let s_neg = BigInteger::MINUS_ONE.sign(); // -1
    let s_zero = BigInteger::ZERO.sign(); // 0
    let s_pos = BigInteger::ONE.sign(); // 1
    let _all = (s_neg, s_zero, s_pos);
}
```

## is_power_of_two

[仕様を見る](../../docs/System.Numerics/BigInteger.md#is_power_of_two)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _t = (BigInteger::ONE << 200u32).is_power_of_two(); // true
    let _one = BigInteger::ONE.is_power_of_two(); // true
    let _zero = BigInteger::ZERO.is_power_of_two(); // false
    let _neg = BigInteger::from(-8i32).is_power_of_two(); // false
}
```

## abs

[仕様を見る](../../docs/System.Numerics/BigInteger.md#abs)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let min_i128 = BigInteger::from(i128::MIN);
    let positive = min_i128.abs();
    let _fits_u128 = positive.try_to_u128(); // Some(1u128 << 127)
    let _z = BigInteger::ZERO.abs(); // 0
}
```

## min

[仕様を見る](../../docs/System.Numerics/BigInteger.md#min)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let a = BigInteger::from(-50i32);
    let b = BigInteger::from(10i32);
    let _m = a.min(&b); // &-50
}
```

## max

[仕様を見る](../../docs/System.Numerics/BigInteger.md#max)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let a = BigInteger::from(-50i32);
    let b = BigInteger::from(10i32);
    let _m = a.max(&b); // &10
}
```

## try_clamp

[仕様を見る](../../docs/System.Numerics/BigInteger.md#try_clamp)

```rust
use dotrs::System::MathErrorKind;
use dotrs::System::Numerics::BigInteger;

fn run() {
    let clamped = BigInteger::from(42i32).try_clamp(&BigInteger::from(10i32), &BigInteger::from(20i32));
    let _ok = clamped == Ok(BigInteger::from(20i32)); // true

    let bad = BigInteger::from(1i32).try_clamp(&BigInteger::from(5i32), &BigInteger::from(2i32));
    if let Err(err) = bad {
        let _is_invalid = err.kind() == MathErrorKind::InvalidRange; // true
    }
}
```

## try_to_u128

[仕様を見る](../../docs/System.Numerics/BigInteger.md#try_to_u128)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let u_max = BigInteger::from(u128::MAX);
    let _ok = u_max.try_to_u128(); // Some(u128::MAX)
    let _over = (&u_max + BigInteger::ONE).try_to_u128(); // None
    let _neg = BigInteger::MINUS_ONE.try_to_u128(); // None
}
```

## try_to_i128

[仕様を見る](../../docs/System.Numerics/BigInteger.md#try_to_i128)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _min = BigInteger::from(i128::MIN).try_to_i128(); // Some(i128::MIN)
    let _max = BigInteger::from(i128::MAX).try_to_i128(); // Some(i128::MAX)
    let _over = BigInteger::from(u128::MAX).try_to_i128(); // None
}
```

## try_to_u64

[仕様を見る](../../docs/System.Numerics/BigInteger.md#try_to_u64)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _ok = BigInteger::from(u64::MAX).try_to_u64(); // Some(u64::MAX)
    let _neg = BigInteger::MINUS_ONE.try_to_u64(); // None
}
```

## try_to_u32

[仕様を見る](../../docs/System.Numerics/BigInteger.md#try_to_u32)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _ok = BigInteger::from(u32::MAX).try_to_u32(); // Some(u32::MAX)
    let _over = BigInteger::from(u64::MAX).try_to_u32(); // None
}
```

## try_to_u16

[仕様を見る](../../docs/System.Numerics/BigInteger.md#try_to_u16)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _ok = BigInteger::from(65535u32).try_to_u16(); // Some(65535)
    let _over = BigInteger::from(65536u32).try_to_u16(); // None
}
```

## try_to_u8

[仕様を見る](../../docs/System.Numerics/BigInteger.md#try_to_u8)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _ok = BigInteger::from(255u32).try_to_u8(); // Some(255)
    let _over = BigInteger::from(256u32).try_to_u8(); // None
}
```

## try_to_usize

[仕様を見る](../../docs/System.Numerics/BigInteger.md#try_to_usize)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _ok = BigInteger::from(4096u32).try_to_usize(); // Some(4096)
    let _neg = BigInteger::from(-1i32).try_to_usize(); // None
}
```

## try_to_i64

[仕様を見る](../../docs/System.Numerics/BigInteger.md#try_to_i64)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _ok = BigInteger::from(i64::MIN).try_to_i64(); // Some(i64::MIN)
    let _over = BigInteger::from(u64::MAX).try_to_i64(); // None
}
```

## try_to_i32

[仕様を見る](../../docs/System.Numerics/BigInteger.md#try_to_i32)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _ok = BigInteger::from(-123_456i32).try_to_i32(); // Some(-123456)
    let _over = BigInteger::from(i64::MAX).try_to_i32(); // None
}
```

## try_to_i16

[仕様を見る](../../docs/System.Numerics/BigInteger.md#try_to_i16)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _ok = BigInteger::from(-32768i32).try_to_i16(); // Some(-32768)
    let _over = BigInteger::from(32768i32).try_to_i16(); // None
}
```

## try_to_i8

[仕様を見る](../../docs/System.Numerics/BigInteger.md#try_to_i8)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _ok = BigInteger::from(-128i32).try_to_i8(); // Some(-128)
    let _over = BigInteger::from(128i32).try_to_i8(); // None
}
```

## try_to_isize

[仕様を見る](../../docs/System.Numerics/BigInteger.md#try_to_isize)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _ok = BigInteger::from(-1024i32).try_to_isize(); // Some(-1024)
    let _over = BigInteger::from(u128::MAX).try_to_isize(); // None
}
```

## to_f64

[仕様を見る](../../docs/System.Numerics/BigInteger.md#to_f64)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _exact = BigInteger::from(123456i32).to_f64(); // 123456.0
    let _pos_inf = (BigInteger::ONE << 1024u32).to_f64(); // +Infinity
    let _neg_inf = (-(BigInteger::ONE << 1024u32)).to_f64(); // -Infinity
    let _zero = BigInteger::ZERO.to_f64(); // +0.0
}
```

## get_bit_length

[仕様を見る](../../docs/System.Numerics/BigInteger.md#get_bit_length)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _b0 = BigInteger::ZERO.get_bit_length(); // 0
    let _bm1 = BigInteger::MINUS_ONE.get_bit_length(); // 0
    let _b127 = BigInteger::from(127i32).get_bit_length(); // 7
    let _bm128 = BigInteger::from(-128i32).get_bit_length(); // 7
    let _b128 = BigInteger::from(128i32).get_bit_length(); // 8
    let _bm129 = BigInteger::from(-129i32).get_bit_length(); // 8
}
```

## from_bytes_le

[仕様を見る](../../docs/System.Numerics/BigInteger.md#from_bytes_le)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _empty = BigInteger::from_bytes_le(&[], false); // 0
    let _signed_neg = BigInteger::from_bytes_le(&[0x7Fu8, 0xFFu8], false); // -129
    let _signed_pos = BigInteger::from_bytes_le(&[0x80u8, 0x00u8], false); // 128
    let _unsigned = BigInteger::from_bytes_le(&[0x80u8], true); // 128
}
```

## from_bytes_be

[仕様を見る](../../docs/System.Numerics/BigInteger.md#from_bytes_be)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _signed_neg = BigInteger::from_bytes_be(&[0xFFu8, 0x7Fu8], false); // -129
    let _signed_pos = BigInteger::from_bytes_be(&[0x00u8, 0x80u8], false); // 128
    let _unsigned = BigInteger::from_bytes_be(&[0x80u8], true); // 128
}
```

## try_to_bytes_le

[仕様を見る](../../docs/System.Numerics/BigInteger.md#try_to_bytes_le)

```rust
use alloc::vec::Vec;
use dotrs::System::MathErrorKind;
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _pos_signed: Result<Vec<u8>, _> = BigInteger::from(128i32).try_to_bytes_le(false); // Ok([0x80, 0x00])
    let _pos_unsigned = BigInteger::from(128i32).try_to_bytes_le(true); // Ok([0x80])
    let _neg_signed = BigInteger::from(-129i32).try_to_bytes_le(false); // Ok([0x7F, 0xFF])

    if let Err(err) = BigInteger::MINUS_ONE.try_to_bytes_le(true) {
        let _overflow = err.kind() == MathErrorKind::Overflow; // true
    }
}
```

## to_bytes_le

[仕様を見る](../../docs/System.Numerics/BigInteger.md#to_bytes_le)

```rust
use alloc::vec;
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _pos = BigInteger::from(255i32).to_bytes_le(false); // [0xFF, 0x00]
    let _u = BigInteger::from(255i32).to_bytes_le(true); // [0xFF]
    // 負数に is_unsigned == true を渡した場合は符号付き表現へフォールバックする
    let _fallback = BigInteger::MINUS_ONE.to_bytes_le(true) == vec![0xFFu8]; // true
}
```

## try_to_bytes_be

[仕様を見る](../../docs/System.Numerics/BigInteger.md#try_to_bytes_be)

```rust
use dotrs::System::MathErrorKind;
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _pos_signed = BigInteger::from(128i32).try_to_bytes_be(false); // Ok([0x00, 0x80])
    let _neg_signed = BigInteger::from(-129i32).try_to_bytes_be(false); // Ok([0xFF, 0x7F])

    if let Err(err) = BigInteger::from(-5i32).try_to_bytes_be(true) {
        let _overflow = err.kind() == MathErrorKind::Overflow; // true
    }
}
```

## to_bytes_be

[仕様を見る](../../docs/System.Numerics/BigInteger.md#to_bytes_be)

```rust
use alloc::vec;
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _pos = BigInteger::from(255i32).to_bytes_be(false); // [0x00, 0xFF]
    let _u = BigInteger::from(255i32).to_bytes_be(true); // [0xFF]
    // 負数に is_unsigned == true を渡した場合は符号付き表現へフォールバックする
    let _fallback = BigInteger::from(-129i32).to_bytes_be(true) == vec![0xFFu8, 0x7Fu8]; // true
}
```

## get_byte_count

[仕様を見る](../../docs/System.Numerics/BigInteger.md#get_byte_count)

```rust
use dotrs::System::MathErrorKind;
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _signed = BigInteger::from(128i32).get_byte_count(false); // Ok(2)
    let _unsigned = BigInteger::from(128i32).get_byte_count(true); // Ok(1)
    let _zero = BigInteger::ZERO.get_byte_count(true); // Ok(1)

    if let Err(err) = BigInteger::MINUS_ONE.get_byte_count(true) {
        let _overflow = err.kind() == MathErrorKind::Overflow; // true
    }
}
```

## div_rem

[仕様を見る](../../docs/System.Numerics/BigInteger.md#div_rem)

```rust
use dotrs::System::MathErrorKind;
use dotrs::System::Numerics::BigInteger;

fn run() {
    let a = BigInteger::from(-17i32);
    let b = BigInteger::from(5i32);
    if let Ok((q, r)) = a.div_rem(&b) {
        // q == -3, r == -2（0 方向切り捨て商・被除数と同符号剰余）
        let _identity = &q * &b + &r == a; // true
    }

    if let Err(err) = a.div_rem(&BigInteger::ZERO) {
        let _div_zero = err.kind() == MathErrorKind::DivideByZero; // true
    }
}
```

## checked_div

[仕様を見る](../../docs/System.Numerics/BigInteger.md#checked_div)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _q = BigInteger::from(-17i32).checked_div(&BigInteger::from(5i32)); // Some(-3)
    let _zero = BigInteger::from(10i32).checked_div(&BigInteger::ZERO); // None
}
```

## checked_rem

[仕様を見る](../../docs/System.Numerics/BigInteger.md#checked_rem)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _r = BigInteger::from(-17i32).checked_rem(&BigInteger::from(5i32)); // Some(-2)
    let _zero = BigInteger::from(10i32).checked_rem(&BigInteger::ZERO); // None
}
```

## pow

[仕様を見る](../../docs/System.Numerics/BigInteger.md#pow)

```rust
use dotrs::System::MathError;
use dotrs::System::Numerics::BigInteger;

fn run() -> Result<(), MathError> {
    let p = BigInteger::from(10i32).pow(100)?;
    let _bits = p.get_bit_length(); // 333
    let _zero_pow_zero = BigInteger::ZERO.pow(0)?; // 1
    Ok(())
}
```

## mod_pow

[仕様を見る](../../docs/System.Numerics/BigInteger.md#mod_pow)

```rust
use dotrs::System::MathErrorKind;
use dotrs::System::Numerics::BigInteger;

fn run() {
    let modulus = (BigInteger::ONE << 1024u32) - BigInteger::from(105u32);
    let _rsa = BigInteger::mod_pow(&BigInteger::from(2i32), &BigInteger::from(65537u32), &modulus);

    // 負の底の符号挙動（.NET 11 互換）
    let _neg_base = BigInteger::mod_pow(
        &BigInteger::from(-2i32),
        &BigInteger::from(3i32),
        &BigInteger::from(5i32),
    ); // Ok(-3)

    // エラー分類
    if let Err(err) = BigInteger::mod_pow(&BigInteger::from(2i32), &BigInteger::MINUS_ONE, &BigInteger::from(7i32)) {
        let _domain = err.kind() == MathErrorKind::DomainError; // true
    }
    if let Err(err) = BigInteger::mod_pow(&BigInteger::from(2i32), &BigInteger::from(3i32), &BigInteger::ZERO) {
        let _div_zero = err.kind() == MathErrorKind::DivideByZero; // true
    }
}
```

## greatest_common_divisor

[仕様を見る](../../docs/System.Numerics/BigInteger.md#greatest_common_divisor)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _g1 = BigInteger::greatest_common_divisor(&BigInteger::from(-48i32), &BigInteger::from(18i32)); // 6
    let _g2 = BigInteger::greatest_common_divisor(&BigInteger::ZERO, &BigInteger::from(-7i32)); // 7
    let _g3 = BigInteger::greatest_common_divisor(&BigInteger::ZERO, &BigInteger::ZERO); // 0
}
```

## mul_schoolbook_for_verify

[仕様を見る](../../docs/System.Numerics/BigInteger.md#mul_schoolbook_for_verify)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let a = (BigInteger::from(0x1234_5678_9ABC_DEF0u64) << 1200u32) + BigInteger::from(987_654_321u64);
    let b = (BigInteger::from(0xCAFE_BABE_DEAD_BEEFu64) << 1100u32) + BigInteger::from(123_456_789u64);
    let prod_karatsuba = &a * &b;
    let prod_schoolbook = a.mul_schoolbook_for_verify(&b);
    let _same = prod_karatsuba == prod_schoolbook; // true
}
```

## ln

[仕様を見る](../../docs/System.Numerics/BigInteger.md#ln)

```rust
use dotrs::System::MathError;
use dotrs::System::Numerics::BigInteger;

fn run() -> Result<(), MathError> {
    let huge = BigInteger::from(10i32).pow(800)?;
    let _ln_huge = huge.ln(); // オーバーフローせず高精度に算出
    let _one = BigInteger::ONE.ln(); // 0.0
    let _zero = BigInteger::ZERO.ln(); // -Infinity
    let _neg = BigInteger::MINUS_ONE.ln(); // NaN
    Ok(())
}
```

## log

[仕様を見る](../../docs/System.Numerics/BigInteger.md#log)

```rust
use dotrs::System::MathError;
use dotrs::System::Numerics::BigInteger;

fn run() -> Result<(), MathError> {
    let v = BigInteger::from(10i32).pow(100)?;
    let _log10 = v.log(10.0); // 約 100.0
    let _log3 = v.log(3.0); // 底 3 の対数
    let _one_low = BigInteger::ONE.log(0.0); // -0.0
    let _one_inf = BigInteger::ONE.log(f64::INFINITY); // +0.0
    let _invalid_base = v.log(1.0); // NaN
    Ok(())
}
```

## log2

[仕様を見る](../../docs/System.Numerics/BigInteger.md#log2)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let p2 = BigInteger::ONE << 512u32;
    let _exact = p2.log2(); // 512.0（2 のべき乗は厳密値）
    let _zero = BigInteger::ZERO.log2(); // -Infinity
    let _neg = BigInteger::MINUS_ONE.log2(); // NaN
}
```

## log10

[仕様を見る](../../docs/System.Numerics/BigInteger.md#log10)

```rust
use dotrs::System::MathError;
use dotrs::System::Numerics::BigInteger;

fn run() -> Result<(), MathError> {
    let v = BigInteger::from(10i32).pow(100)?;
    let _approx = v.log10(); // 約 100.0
    let _zero = BigInteger::ZERO.log10(); // -Infinity
    let _neg = BigInteger::MINUS_ONE.log10(); // NaN
    Ok(())
}
```

## try_parse

[仕様を見る](../../docs/System.Numerics/BigInteger.md#try_parse)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _ok = BigInteger::try_parse("  +12345678901234567890  "); // Some(...)
    let _ng = BigInteger::try_parse("12a"); // None
}
```

## parse

[仕様を見る](../../docs/System.Numerics/BigInteger.md#parse)

```rust
use dotrs::System::{MathError, MathErrorKind};
use dotrs::System::Numerics::BigInteger;

fn run() -> Result<(), MathError> {
    let value = BigInteger::parse("  -1234567890123456789012345678901234567890  ")?;
    let _neg = value.sign(); // -1

    if let Err(err) = BigInteger::parse("12_34") {
        let _fmt_err = err.kind() == MathErrorKind::FormatError; // true
    }
    Ok(())
}
```

## parse_hex

[仕様を見る](../../docs/System.Numerics/BigInteger.md#parse_hex)

```rust
use dotrs::System::MathErrorKind;
use dotrs::System::Numerics::BigInteger;

fn run() {
    let _pos_signed = BigInteger::parse_hex("0FF", false); // Ok(255)
    let _pos_unsigned = BigInteger::parse_hex("FF", true); // Ok(255)
    let _neg_one = BigInteger::parse_hex("F", false); // Ok(-1)
    let _neg_129 = BigInteger::parse_hex("F7F", false); // Ok(-129)

    // "0x" / "0X" 接頭辞は NumberStyles.HexNumber 準拠で拒否される
    if let Err(err) = BigInteger::parse_hex("0x12", false) {
        let _fmt_err = err.kind() == MathErrorKind::FormatError; // true
    }
}
```

## to_hex_string

[仕様を見る](../../docs/System.Numerics/BigInteger.md#to_hex_string)

```rust
use dotrs::System::Numerics::BigInteger;

fn run() {
    let v = BigInteger::from(0xFFu32);
    let _signed_pos = v.to_hex_string(false); // "0FF"
    let _unsigned_pos = v.to_hex_string(true); // "FF"
    let _neg_one = BigInteger::MINUS_ONE.to_hex_string(false); // "F"
    let _neg_129 = BigInteger::from(-129i32).to_hex_string(false); // "F7F"
    let _zero = BigInteger::ZERO.to_hex_string(false); // "0"
}
```
