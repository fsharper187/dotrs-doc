[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > SlhDsa ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/SlhDsa.md)

# SlhDsa コード例

`SlhDsa` の全 39 公開メソッドに対するコンパイル可能な Panic-Free コード例です（`feature = "pqc"` が必要です）。

## generate_key
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#generate_key)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa, SlhDsaAlgorithm};

fn example() -> CryptoResult<SlhDsa> {
    SlhDsa::generate_key(SlhDsaAlgorithm::SlhDsaSha2_128f)
}
```

## import_private_seed
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#import_private_seed)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa, SlhDsaAlgorithm};

fn example(seed: &[u8; 48]) -> CryptoResult<SlhDsa> {
    SlhDsa::import_private_seed(SlhDsaAlgorithm::SlhDsaShake128f, seed)
}
```

## import_public_key
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#import_public_key)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa, SlhDsaAlgorithm};

fn example(pk: &[u8]) -> CryptoResult<SlhDsa> {
    SlhDsa::import_public_key(SlhDsaAlgorithm::SlhDsaSha2_128f, pk)
}
```

## import_secret_key
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#import_secret_key)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa, SlhDsaAlgorithm};

fn example(sk: &[u8]) -> CryptoResult<SlhDsa> {
    SlhDsa::import_secret_key(SlhDsaAlgorithm::SlhDsaSha2_128f, sk)
}
```

## import_private_key
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#import_private_key)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa, SlhDsaAlgorithm};

fn example(sk: &[u8]) -> CryptoResult<SlhDsa> {
    SlhDsa::import_private_key(SlhDsaAlgorithm::SlhDsaSha2_128f, sk)
}
```

## algorithm
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#algorithm)

```rust
use dotrs::System::Security::Cryptography::{SlhDsa, SlhDsaAlgorithm};

fn example(key: &SlhDsa) -> SlhDsaAlgorithm {
    key.algorithm()
}
```

## has_private_key
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#has_private_key)

```rust
use dotrs::System::Security::Cryptography::SlhDsa;

fn example(key: &SlhDsa) -> bool {
    key.has_private_key()
}
```

## export_public_key
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#export_public_key)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::SlhDsa;

fn example(key: &SlhDsa) -> Vec<u8> {
    key.export_public_key()
}
```

## export_secret_key
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#export_secret_key)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa, Zeroizing};

fn example(key: &SlhDsa) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.export_secret_key()
}
```

## export_private_key
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#export_private_key)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa, Zeroizing};

fn example(key: &SlhDsa) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.export_private_key()
}
```

## export_private_seed
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#export_private_seed)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa, Zeroizing};

fn example(key: &SlhDsa) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.export_private_seed()
}
```

## sign_data
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#sign_data)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa};

fn example(key: &SlhDsa) -> CryptoResult<Vec<u8>> {
    key.sign_data(b"hello slh-dsa")
}
```

## sign_data_with_context
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#sign_data_with_context)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa};

fn example(key: &SlhDsa) -> CryptoResult<Vec<u8>> {
    key.sign_data_with_context(b"payload", b"domain-ctx")
}
```

## sign_deterministic
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#sign_deterministic)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa};

fn example(key: &SlhDsa) -> CryptoResult<Vec<u8>> {
    // None 指定時は addrnd = PK.seed の決定論モード
    key.sign_deterministic(b"payload", b"ctx", None)
}
```

## sign_internal
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#sign_internal)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa};

fn example(key: &MLRef, msg_prime: &[u8], addrnd: &[u8]) -> CryptoResult<Vec<u8>> {
    key.sign_internal(msg_prime, addrnd)
}

type MLRef = SlhDsa;
```

## sign_pre_hash
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#sign_pre_hash)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, PqcPreHashAlgorithm, SlhDsa};

fn example(key: &SlhDsa, digest: &[u8]) -> CryptoResult<Vec<u8>> {
    key.sign_pre_hash(digest, PqcPreHashAlgorithm::Sha256, b"prehash-ctx")
}
```

## sign_pre_hash_deterministic
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#sign_pre_hash_deterministic)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, PqcPreHashAlgorithm, SlhDsa};

fn example(key: &SlhDsa, digest: &[u8]) -> CryptoResult<Vec<u8>> {
    key.sign_pre_hash_deterministic(digest, PqcPreHashAlgorithm::Shake128, b"", None)
}
```

## sign_data_pre_hash
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#sign_data_pre_hash)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, PqcPreHashAlgorithm, SlhDsa};

fn example(key: &SlhDsa) -> CryptoResult<Vec<u8>> {
    key.sign_data_pre_hash(b"large-msg", PqcPreHashAlgorithm::Sha3_256, b"ctx")
}
```

## verify_data
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#verify_data)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa};

fn example(key: &SlhDsa, sig: &[u8]) -> CryptoResult<bool> {
    key.verify_data(b"hello slh-dsa", sig)
}
```

## verify_data_with_context
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#verify_data_with_context)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa};

fn example(key: &SlhDsa, sig: &[u8]) -> CryptoResult<bool> {
    key.verify_data_with_context(b"payload", sig, b"domain-ctx")
}
```

## verify_internal
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#verify_internal)

```rust
use dotrs::System::Security::Cryptography::SlhDsa;

fn example(key: &SlhDsa, msg_prime: &[u8], sig: &[u8]) -> bool {
    key.verify_internal(msg_prime, sig)
}
```

## verify_pre_hash
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#verify_pre_hash)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, PqcPreHashAlgorithm, SlhDsa};

fn example(key: &SlhDsa, digest: &[u8], sig: &[u8]) -> CryptoResult<bool> {
    key.verify_pre_hash(digest, sig, PqcPreHashAlgorithm::Sha256, b"prehash-ctx")
}
```

## verify_data_pre_hash
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#verify_data_pre_hash)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, PqcPreHashAlgorithm, SlhDsa};

fn example(key: &SlhDsa, sig: &[u8]) -> CryptoResult<bool> {
    key.verify_data_pre_hash(b"large-msg", sig, PqcPreHashAlgorithm::Sha3_256, b"ctx")
}
```

## from_spki_der
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#from_spki_der)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa};

fn example(der: &[u8]) -> CryptoResult<SlhDsa> {
    SlhDsa::from_spki_der(der)
}
```

## from_spki_pem
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#from_spki_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa};

fn example(pem: &str) -> CryptoResult<SlhDsa> {
    SlhDsa::from_spki_pem(pem)
}
```

## from_pkcs8_der
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#from_pkcs8_der)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa};

fn example(der: &[u8]) -> CryptoResult<SlhDsa> {
    SlhDsa::from_pkcs8_der(der)
}
```

## from_pkcs8_pem
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#from_pkcs8_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa};

fn example(pem: &str) -> CryptoResult<SlhDsa> {
    SlhDsa::from_pkcs8_pem(pem)
}
```

## from_pem
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#from_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa};

fn example(pem: &str) -> CryptoResult<SlhDsa> {
    SlhDsa::from_pem(pem)
}
```

## to_spki_der
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#to_spki_der)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::SlhDsa;

fn example(key: &SlhDsa) -> Vec<u8> {
    key.to_spki_der()
}
```

## to_spki_pem
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#to_spki_pem)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::SlhDsa;

fn example(key: &SlhDsa) -> String {
    key.to_spki_pem()
}
```

## to_pkcs8_der
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#to_pkcs8_der)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa, Zeroizing};

fn example(key: &SlhDsa) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.to_pkcs8_der()
}
```

## to_pkcs8_pem
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#to_pkcs8_pem)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa, Zeroizing};

fn example(key: &SlhDsa) -> CryptoResult<Zeroizing<String>> {
    key.to_pkcs8_pem()
}
```

## import_subject_public_key_info
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#import_subject_public_key_info)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa};

fn example(der: &[u8]) -> CryptoResult<SlhDsa> {
    SlhDsa::import_subject_public_key_info(der)
}
```

## import_pkcs8_private_key
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#import_pkcs8_private_key)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa};

fn example(der: &[u8]) -> CryptoResult<SlhDsa> {
    SlhDsa::import_pkcs8_private_key(der)
}
```

## import_from_pem
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#import_from_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa};

fn example(pem: &str) -> CryptoResult<SlhDsa> {
    SlhDsa::import_from_pem(pem)
}
```

## export_subject_public_key_info
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#export_subject_public_key_info)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::SlhDsa;

fn example(key: &SlhDsa) -> Vec<u8> {
    key.export_subject_public_key_info()
}
```

## export_subject_public_key_info_pem
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#export_subject_public_key_info_pem)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::SlhDsa;

fn example(key: &SlhDsa) -> String {
    key.export_subject_public_key_info_pem()
}
```

## export_pkcs8_private_key
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#export_pkcs8_private_key)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa, Zeroizing};

fn example(key: &SlhDsa) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.export_pkcs8_private_key()
}
```

## export_pkcs8_private_key_pem
[仕様を見る](../../docs/System.Security.Cryptography/SlhDsa.md#export_pkcs8_private_key_pem)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::{CryptoResult, SlhDsa, Zeroizing};

fn example(key: &SlhDsa) -> CryptoResult<Zeroizing<String>> {
    key.export_pkcs8_private_key_pem()
}
```
