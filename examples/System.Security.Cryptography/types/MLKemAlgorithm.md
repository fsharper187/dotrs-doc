[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > MLKemAlgorithm ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/MLKemAlgorithm.md)

# MLKemAlgorithm コード例

## name
[仕様を見る](../../../docs/System.Security.Cryptography/types/MLKemAlgorithm.md#name)

```rust
use dotrs::System::Security::Cryptography::MLKemAlgorithm;

fn example() -> &'static str {
    MLKemAlgorithm::MLKem768.name()
}
```

## encapsulation_key_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/MLKemAlgorithm.md#encapsulation_key_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::MLKemAlgorithm;

fn example() -> usize {
    MLKemAlgorithm::MLKem768.encapsulation_key_size_in_bytes()
}
```

## decapsulation_key_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/MLKemAlgorithm.md#decapsulation_key_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::MLKemAlgorithm;

fn example() -> usize {
    MLKemAlgorithm::MLKem768.decapsulation_key_size_in_bytes()
}
```

## ciphertext_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/MLKemAlgorithm.md#ciphertext_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::MLKemAlgorithm;

fn example() -> usize {
    MLKemAlgorithm::MLKem768.ciphertext_size_in_bytes()
}
```

## shared_secret_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/MLKemAlgorithm.md#shared_secret_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::MLKemAlgorithm;

fn example() -> usize {
    MLKemAlgorithm::MLKem1024.shared_secret_size_in_bytes()
}
```

## private_seed_size_in_bytes
[仕様を見る](../../../docs/System.Security.Cryptography/types/MLKemAlgorithm.md#private_seed_size_in_bytes)

```rust
use dotrs::System::Security::Cryptography::MLKemAlgorithm;

fn example() -> usize {
    MLKemAlgorithm::MLKem512.private_seed_size_in_bytes()
}
```

## oid_str
[仕様を見る](../../../docs/System.Security.Cryptography/types/MLKemAlgorithm.md#oid_str)

```rust
use dotrs::System::Security::Cryptography::MLKemAlgorithm;

fn example() -> &'static str {
    MLKemAlgorithm::MLKem768.oid_str()
}
```
