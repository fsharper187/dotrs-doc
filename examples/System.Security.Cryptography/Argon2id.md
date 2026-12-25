[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > Argon2id ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/Argon2id.md)

# Argon2id コード例

`Argon2id` の全 9 公開メソッドに対するコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

## derive_key
[仕様を見る](../../docs/System.Security.Cryptography/Argon2id.md#derive_key)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{
    Argon2Params, Argon2id, CryptoResult, Zeroizing,
};

fn example() -> CryptoResult<Zeroizing<Vec<u8>>> {
    let params = Argon2Params::create(64, 2, 1, 32)?;
    Argon2id::derive_key(b"correct-horse-battery-staple", b"unique-salt-16b!", &params)
}
```

## derive_key_with_quota
[仕様を見る](../../docs/System.Security.Cryptography/Argon2id.md#derive_key_with_quota)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{
    Argon2Params, Argon2Quota, Argon2id, CryptoResult, Zeroizing,
};

fn example() -> CryptoResult<Zeroizing<Vec<u8>>> {
    let params = Argon2Params::create(64, 2, 1, 32)?;
    let quota = Argon2Quota::new().with_max_memory_kib(1024).with_max_time_cost(4);
    Argon2id::derive_key_with_quota(b"password", b"salt-12345678", &params, &quota)
}
```

## derive_key_into
[仕様を見る](../../docs/System.Security.Cryptography/Argon2id.md#derive_key_into)

```rust
use dotrs::System::Security::Cryptography::{Argon2Params, Argon2id, CryptoResult, Zeroizing};

fn example() -> CryptoResult<Zeroizing<[u8; 32]>> {
    let params = Argon2Params::create(64, 2, 1, 32)?;
    let mut out = Zeroizing::new([0u8; 32]);
    Argon2id::derive_key_into(b"password", b"salt-12345678", &params, out.as_mut())?;
    Ok(out)
}
```

## derive_key_into_with_quota
[仕様を見る](../../docs/System.Security.Cryptography/Argon2id.md#derive_key_into_with_quota)

```rust
use dotrs::System::Security::Cryptography::{
    Argon2Params, Argon2Quota, Argon2id, CryptoResult, Zeroizing,
};

fn example() -> CryptoResult<Zeroizing<[u8; 32]>> {
    let params = Argon2Params::create(64, 2, 1, 32)?;
    let quota = Argon2Quota::new().with_max_output_len(64);
    let mut out = Zeroizing::new([0u8; 32]);
    Argon2id::derive_key_into_with_quota(
        b"password",
        b"salt-12345678",
        &params,
        &quota,
        out.as_mut(),
    )?;
    Ok(out)
}
```

## hash_password_phc
[仕様を見る](../../docs/System.Security.Cryptography/Argon2id.md#hash_password_phc)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::{Argon2Params, Argon2id, CryptoResult};

fn example() -> CryptoResult<String> {
    let params = Argon2Params::owasp_recommended();
    Argon2id::hash_password_phc(b"user-passphrase", &params)
}
```

## hash_password_phc_with_salt
[仕様を見る](../../docs/System.Security.Cryptography/Argon2id.md#hash_password_phc_with_salt)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::{Argon2Params, Argon2id, CryptoResult};

fn example() -> CryptoResult<String> {
    let params = Argon2Params::create(64, 2, 1, 32)?;
    Argon2id::hash_password_phc_with_salt(b"passphrase", b"somesalt01234567", &params)
}
```

## hash_password_phc_with_salt_and_quota
[仕様を見る](../../docs/System.Security.Cryptography/Argon2id.md#hash_password_phc_with_salt_and_quota)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::{Argon2Params, Argon2Quota, Argon2id, CryptoResult};

fn example() -> CryptoResult<String> {
    let params = Argon2Params::create(64, 2, 1, 32)?;
    let quota = Argon2Quota::new().with_max_memory_kib(1024);
    Argon2id::hash_password_phc_with_salt_and_quota(
        b"passphrase",
        b"somesalt01234567",
        &params,
        &quota,
    )
}
```

## verify_phc
[仕様を見る](../../docs/System.Security.Cryptography/Argon2id.md#verify_phc)

```rust
use dotrs::System::Security::Cryptography::{Argon2Params, Argon2id, CryptoResult};

fn example() -> CryptoResult<(bool, bool)> {
    let params = Argon2Params::create(64, 2, 1, 32)?;
    let phc = Argon2id::hash_password_phc(b"secret-pw", &params)?;
    let ok = Argon2id::verify_phc(b"secret-pw", &phc)?;
    let ng = Argon2id::verify_phc(b"wrong-pw", &phc)?;
    Ok((ok, ng))
}
```

## verify_phc_with_quota
[仕様を見る](../../docs/System.Security.Cryptography/Argon2id.md#verify_phc_with_quota)

```rust
use dotrs::System::Security::Cryptography::{
    Argon2Params, Argon2Quota, Argon2id, CryptoErrorKind, CryptoResult,
};

fn example() -> CryptoResult<bool> {
    let params = Argon2Params::create(64, 2, 1, 32)?;
    let phc = Argon2id::hash_password_phc(b"secret-pw", &params)?;
    let strict_quota = Argon2Quota::new().with_max_memory_kib(32);

    // メモリコスト 64 KiB は上限 32 KiB 超過のため確保前にエラーで遮断される
    let blocked = match Argon2id::verify_phc_with_quota(b"secret-pw", &phc, &strict_quota) {
        Err(e) => e.kind() == CryptoErrorKind::InvalidParameter,
        Ok(_) => false,
    };
    Ok(blocked)
}
```
