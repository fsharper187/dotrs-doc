[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > RsaHashAlgorithm ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/RsaHashAlgorithm.md)

# RsaHashAlgorithm コード例

## output_size
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaHashAlgorithm.md#output_size)

```rust
use dotrs::System::Security::Cryptography::RsaHashAlgorithm;

fn example() -> (usize, usize) {
    (
        RsaHashAlgorithm::Sha256.output_size(),
        RsaHashAlgorithm::Sha3_512.output_size(),
    )
}
```

## name
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaHashAlgorithm.md#name)

```rust
use dotrs::System::Security::Cryptography::RsaHashAlgorithm;

fn example() -> &'static str {
    RsaHashAlgorithm::Sha3_256.name()
}
```

## hash
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaHashAlgorithm.md#hash)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::RsaHashAlgorithm;

fn example() -> Vec<u8> {
    RsaHashAlgorithm::Sha256.hash(b"abc")
}
```
