[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > PqcPreHashAlgorithm ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/PqcPreHashAlgorithm.md)

# PqcPreHashAlgorithm コード例

## name
[仕様を見る](../../../docs/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#name)

```rust
use dotrs::System::Security::Cryptography::PqcPreHashAlgorithm;

fn example() -> &'static str {
    PqcPreHashAlgorithm::Sha3_256.name()
}
```

## output_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#output_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::PqcPreHashAlgorithm;

fn example() -> (usize, usize) {
    (
        PqcPreHashAlgorithm::Shake128.output_size_in_bytes(),
        PqcPreHashAlgorithm::Shake256.output_size_in_bytes(),
    )
}
```

## oid_str
[仕様を見る](../../../docs/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#oid_str)

```rust
use dotrs::System::Security::Cryptography::PqcPreHashAlgorithm;

fn example() -> &'static str {
    PqcPreHashAlgorithm::Sha256.oid_str()
}
```

## der_oid_tlv
[仕様を見る](../../../docs/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#der_oid_tlv)

```rust
use dotrs::System::Security::Cryptography::PqcPreHashAlgorithm;

fn example() -> &'static [u8; 11] {
    PqcPreHashAlgorithm::Sha3_512.der_oid_tlv()
}
```

## from_oid_str
[仕様を見る](../../../docs/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#from_oid_str)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, PqcPreHashAlgorithm};

fn example() -> CryptoResult<PqcPreHashAlgorithm> {
    PqcPreHashAlgorithm::from_oid_str("2.16.840.1.101.3.4.2.8")
}
```

## hash_message
[仕様を見る](../../../docs/System.Security.Cryptography/types/PqcPreHashAlgorithm.md#hash_message)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{PqcPreHashAlgorithm, Zeroizing};

fn example() -> Zeroizing<Vec<u8>> {
    PqcPreHashAlgorithm::Shake256.hash_message(b"document-body")
}
```
