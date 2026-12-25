[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > RsaParameters ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/RsaParameters.md)

# RsaParameters コード例

## from_public
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaParameters.md#from_public)

```rust
use dotrs::prelude::vec;
use dotrs::System::Security::Cryptography::RsaParameters;

fn example() -> bool {
    let params = RsaParameters::from_public(vec![0x81u8; 256], vec![0x01, 0x00, 0x01]);
    !params.has_private_key()
}
```

## has_private_key
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaParameters.md#has_private_key)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, Rsa};

fn example() -> CryptoResult<(bool, bool)> {
    let key = Rsa::generate(2048)?;
    let pub_params = key.export_parameters(false)?;
    let priv_params = key.export_parameters(true)?;
    Ok((pub_params.has_private_key(), priv_params.has_private_key()))
}
```
