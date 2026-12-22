[サンプル集トップ](../../index.md) > [System](../index.md) > MathError ｜ [仕様リファレンスへ戻る](../../../docs/System/types/MathError.md)

# MathError / MathErrorKind コード例

## matherror_new

[仕様を見る](../../../docs/System/types/MathError.md#matherror_new)

```rust
use dotrs::prelude::*;
use dotrs::System::{MathError, MathErrorKind};

const INVALID_RANGE_ERR: MathError =
    MathError::new(MathErrorKind::InvalidRange, "最小値が最大値を上回っています");

fn run() {
    let custom = MathError::new(MathErrorKind::DomainError, "負数は指定できません");
    Console::write_line(&format!("{INVALID_RANGE_ERR}"));
    Console::write_line(&format!("{custom}"));
}
```

## matherror_kind

[仕様を見る](../../../docs/System/types/MathError.md#matherror_kind)

```rust
use dotrs::System::{Math, MathErrorKind};

fn run() {
    let err_opt = Math::div_rem_i32(10, 0).err();
    if let Some(err) = err_opt {
        let _is_div_zero = err.kind() == MathErrorKind::DivideByZero; // true
    }

    if let Err(err) = Math::try_clamp(5.0, 10.0, 2.0) {
        let _kind = err.kind(); // MathErrorKind::InvalidRange
    }
}
```

## matherror_message

[仕様を見る](../../../docs/System/types/MathError.md#matherror_message)

```rust
use dotrs::prelude::*;
use dotrs::System::Math;

fn run() {
    if let Err(err) = Math::div_rem_i64(i64::MIN, -1) {
        let raw_msg = err.message(); // "64ビット整数除算がオーバーフローしました"
        Console::write_line(raw_msg);
        Console::write_line(&format!("{err}")); // "数学演算エラー: 64ビット整数除算がオーバーフローしました"
    }
}
```

## matherrorkind_usage

[仕様を見る](../../../docs/System/types/MathError.md#matherrorkind_usage)

```rust
use dotrs::System::{Math, MathError, MathErrorKind};

fn describe_kind(err: MathError) -> &'static str {
    match err.kind() {
        MathErrorKind::DomainError => "定義域外の引数",
        MathErrorKind::DivideByZero => "ゼロ除算",
        MathErrorKind::Overflow => "オーバーフロー",
        MathErrorKind::InvalidRange => "不正な範囲指定",
        MathErrorKind::SingularMatrix => "特異行列",
        MathErrorKind::FormatError => "形式エラー",
    }
}

fn run() -> Result<(), &'static str> {
    let results = [
        Math::div_rem_i32(7, 0).map(|_| 0.0),
        Math::div_rem_i32(i32::MIN, -1).map(|_| 0.0),
        Math::try_clamp(1.0, 5.0, 2.0),
    ];

    for res in results {
        if let Err(err) = res {
            let _label = describe_kind(err);
        }
    }

    let ok_val = Math::try_clamp(3.0, 0.0, 5.0).map_err(describe_kind)?;
    let _v = ok_val; // 3.0
    Ok(())
}
```
