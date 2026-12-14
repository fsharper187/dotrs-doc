[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > RandomNumberGenerator ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/RandomNumberGenerator.md)

# RandomNumberGenerator コード例

`RandomNumberGenerator` の全 4 公開メソッドに対するコンパイル可能な Panic-Free コード例です（`feature = "crypto"` が必要です）。

## fill_bytes
[仕様を見る](../../docs/System.Security.Cryptography/RandomNumberGenerator.md#fill_bytes)

```rust
use dotrs::prelude::*;

fn fill_salt_example() -> CryptoResult<[u8; 16]> {
    let mut salt = [0u8; 16];
    RandomNumberGenerator::fill_bytes(&mut salt)?;
    Ok(salt)
}
```

## get_bytes
[仕様を見る](../../docs/System.Security.Cryptography/RandomNumberGenerator.md#get_bytes)

```rust
use dotrs::prelude::*;

fn generate_session_token_bytes() -> CryptoResult<Vec<u8>> {
    let token = RandomNumberGenerator::get_bytes(32)?;
    Ok(token)
}
```

## get_array
[仕様を見る](../../docs/System.Security.Cryptography/RandomNumberGenerator.md#get_array)

```rust
use dotrs::prelude::*;

fn generate_key_and_nonce() -> CryptoResult<(Zeroizing<[u8; 32]>, [u8; 12])> {
    let key = Zeroizing::new(RandomNumberGenerator::get_array::<32>()?);
    let nonce = RandomNumberGenerator::get_array::<12>()?;
    Ok((key, nonce))
}
```

## get_u32_below
[仕様を見る](../../docs/System.Security.Cryptography/RandomNumberGenerator.md#get_u32_below)

```rust
use dotrs::prelude::*;
use dotrs::System::Security::Cryptography::CryptoErrorKind;

fn roll_dice_and_check_zero() -> CryptoResult<(u32, bool)> {
    // 0..6 の一様乱数に +1 して 1..=6 のサイコロを得る
    let dice = RandomNumberGenerator::get_u32_below(6)? + 1;

    // upper_bound == 0 はパニックせず InvalidParameter エラーを返す
    let invalid_is_err = match RandomNumberGenerator::get_u32_below(0) {
        Ok(_) => false,
        Err(err) => err.kind() == CryptoErrorKind::InvalidParameter,
    };

    Ok((dice, invalid_is_err))
}
```
