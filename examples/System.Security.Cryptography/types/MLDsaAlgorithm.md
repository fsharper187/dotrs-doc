[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > MLDsaAlgorithm ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/MLDsaAlgorithm.md)

# MLDsaAlgorithm コード例

## name
[仕様を見る](../../../docs/System.Security.Cryptography/types/MLDsaAlgorithm.md#name)

```rust
use dotrs::System::Security::Cryptography::MLDsaAlgorithm;

fn example() -> &'static str {
    MLDsaAlgorithm::MLDsa65.name()
}
```

## public_key_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/MLDsaAlgorithm.md#public_key_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::MLDsaAlgorithm;

fn example() -> usize {
    MLDsaAlgorithm::MLDsa65.public_key_size_in_bytes()
}
```

## secret_key_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/MLDsaAlgorithm.md#secret_key_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::MLDsaAlgorithm;

fn example() -> usize {
    MLDsaAlgorithm::MLDsa65.secret_key_size_in_bytes()
}
```

## private_key_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/MLDsaAlgorithm.md#private_key_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::MLDsaAlgorithm;

fn example() -> usize {
    MLDsaAlgorithm::MLDsa65.private_key_size_in_bytes()
}
```

## signature_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/MLDsaAlgorithm.md#signature_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::MLDsaAlgorithm;

fn example() -> usize {
    MLDsaAlgorithm::MLDsa87.signature_size_in_bytes()
}
```

## private_seed_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/MLDsaAlgorithm.md#private_seed_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::MLDsaAlgorithm;

fn example() -> usize {
    MLDsaAlgorithm::MLDsa44.private_seed_size_in_bytes()
}
```

## mu_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/MLDsaAlgorithm.md#mu_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::MLDsaAlgorithm;

fn example() -> usize {
    MLDsaAlgorithm::MLDsa44.mu_size_in_bytes()
}
```

## oid_str
[仕様を見る](../../../docs/System.Security.Cryptography/types/MLDsaAlgorithm.md#oid_str)

```rust
use dotrs::System::Security::Cryptography::MLDsaAlgorithm;

fn example() -> &'static str {
    MLDsaAlgorithm::MLDsa65.oid_str()
}
```
