[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > Argon2Quota ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/Argon2Quota.md)

# Argon2Quota コード例

## new
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Quota.md#new)

```rust
use dotrs::System::Security::Cryptography::Argon2Quota;

const DEFAULT_QUOTA: Argon2Quota = Argon2Quota::new();

fn example() -> bool {
    DEFAULT_QUOTA == Argon2Quota::default()
        && DEFAULT_QUOTA.max_memory_kib == 262_144
        && DEFAULT_QUOTA.max_time_cost == 16
        && DEFAULT_QUOTA.max_parallelism == 16
        && DEFAULT_QUOTA.max_output_len == 128
}
```

## with_max_memory_kib
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Quota.md#with_max_memory_kib)

```rust
use dotrs::System::Security::Cryptography::Argon2Quota;

const Q: Argon2Quota = Argon2Quota::new().with_max_memory_kib(65_536);

fn example() -> u32 {
    Q.max_memory_kib
}
```

## with_max_time_cost
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Quota.md#with_max_time_cost)

```rust
use dotrs::System::Security::Cryptography::Argon2Quota;

const Q: Argon2Quota = Argon2Quota::new().with_max_time_cost(8);

fn example() -> u32 {
    Q.max_time_cost
}
```

## with_max_parallelism
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Quota.md#with_max_parallelism)

```rust
use dotrs::System::Security::Cryptography::Argon2Quota;

const Q: Argon2Quota = Argon2Quota::new().with_max_parallelism(4);

fn example() -> u32 {
    Q.max_parallelism
}
```

## with_max_output_len
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Quota.md#with_max_output_len)

```rust
use dotrs::System::Security::Cryptography::Argon2Quota;

const Q: Argon2Quota = Argon2Quota::new().with_max_output_len(64);

fn example() -> usize {
    Q.max_output_len
}
```

## check
[仕様を見る](../../../docs/System.Security.Cryptography/types/Argon2Quota.md#check)

```rust
use dotrs::System::Security::Cryptography::{Argon2Params, Argon2Quota, CryptoResult};

fn example() -> CryptoResult<()> {
    let params = Argon2Params::owasp_recommended();
    let quota = Argon2Quota::new().with_max_memory_kib(32_768);
    quota.check(&params, params.output_len())
}
```
