[サンプル集トップ](../../index.md) > [System.Security.Cryptography](../index.md) > RsaEncryptionPadding ｜ [仕様リファレンスへ戻る](../../../docs/System.Security.Cryptography/types/RsaEncryptionPadding.md)

# RsaEncryptionPadding コード例

## pkcs1
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaEncryptionPadding.md#pkcs1)

```rust
use dotrs::System::Security::Cryptography::RsaEncryptionPadding;

const P: RsaEncryptionPadding = RsaEncryptionPadding::pkcs1();
```

## oaep
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep)

```rust
use dotrs::System::Security::Cryptography::{RsaEncryptionPadding, RsaHashAlgorithm};

const P: RsaEncryptionPadding = RsaEncryptionPadding::oaep(RsaHashAlgorithm::Sha256);
```

## oaep_sha1
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha1)

```rust
use dotrs::System::Security::Cryptography::RsaEncryptionPadding;

const P: RsaEncryptionPadding = RsaEncryptionPadding::oaep_sha1();
```

## oaep_sha256
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha256)

```rust
use dotrs::System::Security::Cryptography::RsaEncryptionPadding;

const P: RsaEncryptionPadding = RsaEncryptionPadding::oaep_sha256();
```

## oaep_sha384
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha384)

```rust
use dotrs::System::Security::Cryptography::RsaEncryptionPadding;

const P: RsaEncryptionPadding = RsaEncryptionPadding::oaep_sha384();
```

## oaep_sha512
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha512)

```rust
use dotrs::System::Security::Cryptography::RsaEncryptionPadding;

const P: RsaEncryptionPadding = RsaEncryptionPadding::oaep_sha512();
```

## oaep_sha3_256
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha3_256)

```rust
use dotrs::System::Security::Cryptography::RsaEncryptionPadding;

const P: RsaEncryptionPadding = RsaEncryptionPadding::oaep_sha3_256();
```

## oaep_sha3_384
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha3_384)

```rust
use dotrs::System::Security::Cryptography::RsaEncryptionPadding;

const P: RsaEncryptionPadding = RsaEncryptionPadding::oaep_sha3_384();
```

## oaep_sha3_512
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_sha3_512)

```rust
use dotrs::System::Security::Cryptography::RsaEncryptionPadding;

const P: RsaEncryptionPadding = RsaEncryptionPadding::oaep_sha3_512();
```

## oaep_with_label
[仕様を見る](../../../docs/System.Security.Cryptography/types/RsaEncryptionPadding.md#oaep_with_label)

```rust
use dotrs::prelude::vec;
use dotrs::System::Security::Cryptography::{RsaEncryptionPadding, RsaHashAlgorithm};

fn example() -> RsaEncryptionPadding {
    RsaEncryptionPadding::oaep_with_label(RsaHashAlgorithm::Sha256, vec![1, 2, 3])
}
```
