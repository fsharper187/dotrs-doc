[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > SlhDsaAlgorithm ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/SlhDsaAlgorithm.md)

# SlhDsaAlgorithm コード例

## name
[仕様を見る](../../../docs/System.Security.Cryptography/types/SlhDsaAlgorithm.md#name)

```rust
use dotrs::System::Security::Cryptography::SlhDsaAlgorithm;

fn example() -> &'static str {
    SlhDsaAlgorithm::SlhDsaSha2_128f.name()
}
```

## security_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/SlhDsaAlgorithm.md#security_bytes)

```rust
use dotrs::System::Security::Cryptography::SlhDsaAlgorithm;

fn example() -> usize {
    SlhDsaAlgorithm::SlhDsaShake256s.security_bytes()
}
```

## public_key_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/SlhDsaAlgorithm.md#public_key_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::SlhDsaAlgorithm;

fn example() -> usize {
    SlhDsaAlgorithm::SlhDsaSha2_128f.public_key_size_in_bytes()
}
```

## secret_key_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/SlhDsaAlgorithm.md#secret_key_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::SlhDsaAlgorithm;

fn example() -> usize {
    SlhDsaAlgorithm::SlhDsaSha2_128f.secret_key_size_in_bytes()
}
```

## private_key_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/SlhDsaAlgorithm.md#private_key_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::SlhDsaAlgorithm;

fn example() -> usize {
    SlhDsaAlgorithm::SlhDsaSha2_128f.private_key_size_in_bytes()
}
```

## private_seed_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/SlhDsaAlgorithm.md#private_seed_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::SlhDsaAlgorithm;

fn example() -> usize {
    SlhDsaAlgorithm::SlhDsaSha2_128f.private_seed_size_in_bytes()
}
```

## signature_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/SlhDsaAlgorithm.md#signature_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::SlhDsaAlgorithm;

fn example() -> usize {
    SlhDsaAlgorithm::SlhDsaShake256f.signature_size_in_bytes()
}
```

## oid_str
[仕様を見る](../../../docs/System.Security.Cryptography/types/SlhDsaAlgorithm.md#oid_str)

```rust
use dotrs::System::Security::Cryptography::SlhDsaAlgorithm;

fn example() -> &'static str {
    SlhDsaAlgorithm::SlhDsaSha2_128f.oid_str()
}
```
