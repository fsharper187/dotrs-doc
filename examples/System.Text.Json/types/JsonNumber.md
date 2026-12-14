[サンプル集トップ](../../index.md) > [System.Text.Json](../index.md) > JsonNumber ｜ [仕様リファレンスへ戻る](../../../docs/System.Text.Json/types/JsonNumber.md)

# JsonNumber コード例

`JsonNumber` の全 9 公開メソッドの、`.unwrap()` 等を使わない Panic-Free なコンパイル可能コード例です。

## from_u64
[仕様を見る](../../../docs/System.Text.Json/types/JsonNumber.md#from_u64)

```rust
use dotrs::prelude::*;

fn from_u64_example() -> bool {
    const MAX_U64: JsonNumber = JsonNumber::from_u64(u64::MAX);
    MAX_U64.as_u64() == Some(u64::MAX) && MAX_U64.as_i64().is_none()
}
```

## from_i64
[仕様を見る](../../../docs/System.Text.Json/types/JsonNumber.md#from_i64)

```rust
use dotrs::prelude::*;

fn from_i64_example() -> bool {
    const MIN_I64: JsonNumber = JsonNumber::from_i64(i64::MIN);
    const POS_ONE: JsonNumber = JsonNumber::from_i64(1);
    MIN_I64.as_i64() == Some(i64::MIN) && POS_ONE == JsonNumber::from_u64(1)
}
```

## from_f64
[仕様を見る](../../../docs/System.Text.Json/types/JsonNumber.md#from_f64)

```rust
use dotrs::prelude::*;

fn from_f64_example() -> bool {
    const VALID: Option<JsonNumber> = JsonNumber::from_f64(3.0);
    const INVALID_NAN: Option<JsonNumber> = JsonNumber::from_f64(f64::NAN);
    const INVALID_INF: Option<JsonNumber> = JsonNumber::from_f64(f64::INFINITY);

    VALID.is_some() && INVALID_NAN.is_none() && INVALID_INF.is_none()
}
```

## is_u64
[仕様を見る](../../../docs/System.Text.Json/types/JsonNumber.md#is_u64)

```rust
use dotrs::prelude::*;

fn is_u64_example() -> bool {
    let pos = JsonNumber::from_i64(100);
    let neg = JsonNumber::from_i64(-100);
    pos.is_u64() && !neg.is_u64()
}
```

## is_i64
[仕様を見る](../../../docs/System.Text.Json/types/JsonNumber.md#is_i64)

```rust
use dotrs::prelude::*;

fn is_i64_example() -> bool {
    let fits = JsonNumber::from_u64(i64::MAX as u64);
    let too_large = JsonNumber::from_u64(u64::MAX);
    fits.is_i64() && !too_large.is_i64()
}
```

## is_f64
[仕様を見る](../../../docs/System.Text.Json/types/JsonNumber.md#is_f64)

```rust
use dotrs::prelude::*;

fn is_f64_example() -> bool {
    if let Some(num) = JsonNumber::from_f64(0.25) {
        num.is_f64() && !JsonNumber::from_u64(1).is_f64()
    } else {
        false
    }
}
```

## as_u64
[仕様を見る](../../../docs/System.Text.Json/types/JsonNumber.md#as_u64)

```rust
use dotrs::prelude::*;

fn as_u64_example() -> Option<u64> {
    let num = JsonNumber::from_u64(42);
    num.as_u64()
}
```

## as_i64
[仕様を見る](../../../docs/System.Text.Json/types/JsonNumber.md#as_i64)

```rust
use dotrs::prelude::*;

fn as_i64_example() -> Option<i64> {
    let num = JsonNumber::from_i64(-273);
    num.as_i64()
}
```

## as_f64
[仕様を見る](../../../docs/System.Text.Json/types/JsonNumber.md#as_f64)

```rust
use dotrs::prelude::*;

fn as_f64_example() -> f64 {
    let int_num = JsonNumber::from_i64(25);
    int_num.as_f64()
}
```
