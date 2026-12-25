[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > Argon2Params ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/Argon2Params.md)

# Argon2Params コード例

## create
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Params.md#create)

```rust
use dotrs::System::Security::Cryptography::{Argon2Params, CryptoResult};

fn example() -> CryptoResult<Argon2Params> {
    Argon2Params::create(64, 2, 1, 32)
}
```

## owasp_recommended
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Params.md#owasp_recommended)

```rust
use dotrs::System::Security::Cryptography::Argon2Params;

const OWASP: Argon2Params = Argon2Params::owasp_recommended();

fn example() -> (u32, u32, u32, usize) {
    (
        OWASP.m_cost_kib(),
        OWASP.t_cost(),
        OWASP.p_cost(),
        OWASP.output_len(),
    )
}
```

## rfc9106_second_recommended
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Params.md#rfc9106_second_recommended)

```rust
use dotrs::System::Security::Cryptography::Argon2Params;

const RFC_REC: Argon2Params = Argon2Params::rfc9106_second_recommended();

fn example() -> (u32, u32, u32, usize) {
    (
        RFC_REC.m_cost_kib(),
        RFC_REC.t_cost(),
        RFC_REC.p_cost(),
        RFC_REC.output_len(),
    )
}
```

## with_secret
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Params.md#with_secret)

```rust
use dotrs::System::Security::Cryptography::{Argon2Params, CryptoResult};

fn example() -> CryptoResult<Argon2Params> {
    Ok(Argon2Params::create(64, 2, 1, 32)?.with_secret(b"server-pepper"))
}
```

## with_associated_data
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Params.md#with_associated_data)

```rust
use dotrs::System::Security::Cryptography::{Argon2Params, CryptoResult};

fn example() -> CryptoResult<Argon2Params> {
    Ok(Argon2Params::create(64, 2, 1, 32)?.with_associated_data(b"tenant-id"))
}
```

## m_cost_kib
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Params.md#m_cost_kib)

```rust
use dotrs::System::Security::Cryptography::Argon2Params;

fn example() -> u32 {
    Argon2Params::owasp_recommended().m_cost_kib()
}
```

## t_cost
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Params.md#t_cost)

```rust
use dotrs::System::Security::Cryptography::Argon2Params;

fn example() -> u32 {
    Argon2Params::owasp_recommended().t_cost()
}
```

## p_cost
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Params.md#p_cost)

```rust
use dotrs::System::Security::Cryptography::Argon2Params;

fn example() -> u32 {
    Argon2Params::owasp_recommended().p_cost()
}
```

## output_len
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Params.md#output_len)

```rust
use dotrs::System::Security::Cryptography::Argon2Params;

fn example() -> usize {
    Argon2Params::owasp_recommended().output_len()
}
```

## secret
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Params.md#secret)

```rust
use dotrs::System::Security::Cryptography::{Argon2Params, CryptoResult};

fn example() -> CryptoResult<usize> {
    let params = Argon2Params::create(64, 2, 1, 32)?.with_secret(b"pepper");
    Ok(params.secret().len())
}
```

## associated_data
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Params.md#associated_data)

```rust
use dotrs::System::Security::Cryptography::{Argon2Params, CryptoResult};

fn example() -> CryptoResult<usize> {
    let params = Argon2Params::create(64, 2, 1, 32)?.with_associated_data(b"ctx");
    Ok(params.associated_data().len())
}
```
