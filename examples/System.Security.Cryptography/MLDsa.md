[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > MLDsa ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/MLDsa.md)

# MLDsa コード例

`MLDsa` の全 44 公開メソッドに対するコンパイル可能な Panic-Free コード例です（`feature = "pqc"` が必要です）。

## generate_key
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#generate_key)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, MLDsaAlgorithm};

fn example() -> CryptoResult<MLDsa> {
    MLDsa::generate_key(MLDsaAlgorithm::MLDsa65)
}
```

## import_private_seed
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#import_private_seed)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, MLDsaAlgorithm};

fn example(seed: &[u8; 32]) -> CryptoResult<MLDsa> {
    MLDsa::import_private_seed(MLDsaAlgorithm::MLDsa44, seed)
}
```

## import_public_key
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#import_public_key)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, MLDsaAlgorithm};

fn example(pk: &[u8]) -> CryptoResult<MLDsa> {
    MLDsa::import_public_key(MLDsaAlgorithm::MLDsa65, pk)
}
```

## import_secret_key
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#import_secret_key)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, MLDsaAlgorithm};

fn example(sk: &[u8]) -> CryptoResult<MLDsa> {
    MLDsa::import_secret_key(MLDsaAlgorithm::MLDsa65, sk)
}
```

## import_private_key
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#import_private_key)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, MLDsaAlgorithm};

fn example(sk: &[u8]) -> CryptoResult<MLDsa> {
    MLDsa::import_private_key(MLDsaAlgorithm::MLDsa65, sk)
}
```

## algorithm
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#algorithm)

```rust
use dotrs::System::Security::Cryptography::{MLDsa, MLDsaAlgorithm};

fn example(key: &MLDsa) -> MLDsaAlgorithm {
    key.algorithm()
}
```

## has_private_key
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#has_private_key)

```rust
use dotrs::System::Security::Cryptography::MLDsa;

fn example(key: &MLDsa) -> bool {
    key.has_private_key()
}
```

## has_private_seed
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#has_private_seed)

```rust
use dotrs::System::Security::Cryptography::MLDsa;

fn example(key: &MLDsa) -> bool {
    key.has_private_seed()
}
```

## export_public_key
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#export_public_key)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::MLDsa;

fn example(key: &MLDsa) -> Vec<u8> {
    key.export_public_key()
}
```

## export_secret_key
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#export_secret_key)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, Zeroizing};

fn example(key: &MLDsa) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.export_secret_key()
}
```

## export_private_key
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#export_private_key)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, Zeroizing};

fn example(key: &MLDsa) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.export_private_key()
}
```

## export_private_seed
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#export_private_seed)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, Zeroizing};

fn example(key: &MLDsa) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.export_private_seed()
}
```

## sign_data
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#sign_data)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(key: &MLDsa) -> CryptoResult<Vec<u8>> {
    key.sign_data(b"hello ml-dsa")
}
```

## sign_data_with_context
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#sign_data_with_context)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(key: &MLDsa) -> CryptoResult<Vec<u8>> {
    key.sign_data_with_context(b"payload", b"app-context-v1")
}
```

## sign_deterministic
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#sign_deterministic)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(key: &MLDsa) -> CryptoResult<Vec<u8>> {
    let rnd = [0u8; 32];
    key.sign_deterministic(b"payload", b"ctx", &rnd)
}
```

## sign_internal
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#sign_internal)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(key: &MLDsa, msg_prime: &[u8]) -> CryptoResult<Vec<u8>> {
    key.sign_internal(msg_prime, &[0u8; 32])
}
```

## sign_mu
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#sign_mu)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(key: &MLDsa, external_mu: &[u8; 64]) -> CryptoResult<Vec<u8>> {
    key.sign_mu(external_mu)
}
```

## sign_mu_with_rnd
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#sign_mu_with_rnd)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(key: &MLDsa, external_mu: &[u8; 64]) -> CryptoResult<Vec<u8>> {
    key.sign_mu_with_rnd(external_mu, &[0u8; 32])
}
```

## sign_pre_hash
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#sign_pre_hash)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, PqcPreHashAlgorithm};

fn example(key: &MLDsa, digest: &[u8]) -> CryptoResult<Vec<u8>> {
    key.sign_pre_hash(digest, PqcPreHashAlgorithm::Sha3_256, b"prehash-ctx")
}
```

## sign_pre_hash_deterministic
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#sign_pre_hash_deterministic)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, PqcPreHashAlgorithm};

fn example(key: &MLDsa, digest: &[u8]) -> CryptoResult<Vec<u8>> {
    key.sign_pre_hash_deterministic(digest, PqcPreHashAlgorithm::Sha256, b"", &[0u8; 32])
}
```

## sign_data_pre_hash
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#sign_data_pre_hash)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, PqcPreHashAlgorithm};

fn example(key: &MLDsa) -> CryptoResult<Vec<u8>> {
    key.sign_data_pre_hash(b"large-message", PqcPreHashAlgorithm::Shake256, b"ctx")
}
```

## verify_data
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#verify_data)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(key: &MLDsa, sig: &[u8]) -> CryptoResult<bool> {
    key.verify_data(b"hello ml-dsa", sig)
}
```

## verify_data_with_context
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#verify_data_with_context)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(key: &MLDsa, sig: &[u8]) -> CryptoResult<bool> {
    key.verify_data_with_context(b"payload", sig, b"app-context-v1")
}
```

## verify_internal
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#verify_internal)

```rust
use dotrs::System::Security::Cryptography::MLDsa;

fn example(key: &MLDsa, msg_prime: &[u8], sig: &[u8]) -> bool {
    key.verify_internal(msg_prime, sig)
}
```

## verify_mu
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#verify_mu)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(key: &MLDsa, external_mu: &[u8; 64], sig: &[u8]) -> CryptoResult<bool> {
    key.verify_mu(external_mu, sig)
}
```

## verify_pre_hash
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#verify_pre_hash)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, PqcPreHashAlgorithm};

fn example(key: &MLDsa, digest: &[u8], sig: &[u8]) -> CryptoResult<bool> {
    key.verify_pre_hash(digest, sig, PqcPreHashAlgorithm::Sha3_256, b"prehash-ctx")
}
```

## verify_data_pre_hash
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#verify_data_pre_hash)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, PqcPreHashAlgorithm};

fn example(key: &MLDsa, sig: &[u8]) -> CryptoResult<bool> {
    key.verify_data_pre_hash(b"large-message", sig, PqcPreHashAlgorithm::Shake256, b"ctx")
}
```

## from_spki_der
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#from_spki_der)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(der: &[u8]) -> CryptoResult<MLDsa> {
    MLDsa::from_spki_der(der)
}
```

## from_spki_pem
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#from_spki_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(pem: &str) -> CryptoResult<MLDsa> {
    MLDsa::from_spki_pem(pem)
}
```

## from_pkcs8_der
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#from_pkcs8_der)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(der: &[u8]) -> CryptoResult<MLDsa> {
    MLDsa::from_pkcs8_der(der)
}
```

## from_pkcs8_pem
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#from_pkcs8_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(pem: &str) -> CryptoResult<MLDsa> {
    MLDsa::from_pkcs8_pem(pem)
}
```

## from_pem
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#from_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(pem: &str) -> CryptoResult<MLDsa> {
    MLDsa::from_pem(pem)
}
```

## to_spki_der
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#to_spki_der)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::MLDsa;

fn example(key: &MLDsa) -> Vec<u8> {
    key.to_spki_der()
}
```

## to_spki_pem
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#to_spki_pem)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::MLDsa;

fn example(key: &MLDsa) -> String {
    key.to_spki_pem()
}
```

## to_pkcs8_der
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#to_pkcs8_der)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, Zeroizing};

fn example(key: &MLDsa) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.to_pkcs8_der()
}
```

## to_pkcs8_both_der
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#to_pkcs8_both_der)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, Zeroizing};

fn example(key: &MLDsa) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.to_pkcs8_both_der()
}
```

## to_pkcs8_pem
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#to_pkcs8_pem)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, Zeroizing};

fn example(key: &MLDsa) -> CryptoResult<Zeroizing<String>> {
    key.to_pkcs8_pem()
}
```

## import_subject_public_key_info
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#import_subject_public_key_info)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(der: &[u8]) -> CryptoResult<MLDsa> {
    MLDsa::import_subject_public_key_info(der)
}
```

## import_pkcs8_private_key
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#import_pkcs8_private_key)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(der: &[u8]) -> CryptoResult<MLDsa> {
    MLDsa::import_pkcs8_private_key(der)
}
```

## import_from_pem
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#import_from_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa};

fn example(pem: &str) -> CryptoResult<MLDsa> {
    MLDsa::import_from_pem(pem)
}
```

## export_subject_public_key_info
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#export_subject_public_key_info)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::MLDsa;

fn example(key: &MLDsa) -> Vec<u8> {
    key.export_subject_public_key_info()
}
```

## export_subject_public_key_info_pem
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#export_subject_public_key_info_pem)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::MLDsa;

fn example(key: &MLDsa) -> String {
    key.export_subject_public_key_info_pem()
}
```

## export_pkcs8_private_key
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#export_pkcs8_private_key)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, Zeroizing};

fn example(key: &MLDsa) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.export_pkcs8_private_key()
}
```

## export_pkcs8_private_key_pem
[仕様を見る](../../docs/System.Security.Cryptography/MLDsa.md#export_pkcs8_private_key_pem)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::{CryptoResult, MLDsa, Zeroizing};

fn example(key: &MLDsa) -> CryptoResult<Zeroizing<String>> {
    key.export_pkcs8_private_key_pem()
}
```
