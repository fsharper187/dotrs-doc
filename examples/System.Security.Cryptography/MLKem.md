[サンプル集トップ](../index.md) > [System.Security.Cryptography](./index.md) > MLKem ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/MLKem.md)

# MLKem コード例

`MLKem` の全 30 公開メソッドに対するコンパイル可能な Panic-Free コード例です（`feature = "pqc"` が必要です）。

## generate_key
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#generate_key)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem, MLKemAlgorithm};

fn example() -> CryptoResult<MLKem> {
    MLKem::generate_key(MLKemAlgorithm::MLKem768)
}
```

## import_private_seed
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#import_private_seed)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem, MLKemAlgorithm};

fn example(seed: &[u8; 64]) -> CryptoResult<MLKem> {
    MLKem::import_private_seed(MLKemAlgorithm::MLKem512, seed)
}
```

## import_encapsulation_key
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#import_encapsulation_key)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem, MLKemAlgorithm};

fn example(ek: &[u8]) -> CryptoResult<MLKem> {
    MLKem::import_encapsulation_key(MLKemAlgorithm::MLKem768, ek)
}
```

## import_decapsulation_key
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#import_decapsulation_key)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem, MLKemAlgorithm};

fn example(dk: &[u8]) -> CryptoResult<MLKem> {
    MLKem::import_decapsulation_key(MLKemAlgorithm::MLKem768, dk)
}
```

## algorithm
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#algorithm)

```rust
use dotrs::System::Security::Cryptography::{MLKem, MLKemAlgorithm};

fn example(key: &MLKem) -> MLKemAlgorithm {
    key.algorithm()
}
```

## has_private_key
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#has_private_key)

```rust
use dotrs::System::Security::Cryptography::MLKem;

fn example(key: &MLKem) -> bool {
    key.has_private_key()
}
```

## has_private_seed
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#has_private_seed)

```rust
use dotrs::System::Security::Cryptography::MLKem;

fn example(key: &MLKem) -> bool {
    key.has_private_seed()
}
```

## export_encapsulation_key
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#export_encapsulation_key)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::MLKem;

fn example(key: &MLKem) -> Vec<u8> {
    key.export_encapsulation_key()
}
```

## export_decapsulation_key
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#export_decapsulation_key)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem, Zeroizing};

fn example(key: &MLKem) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.export_decapsulation_key()
}
```

## export_private_seed
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#export_private_seed)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem, Zeroizing};

fn example(key: &MLKem) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.export_private_seed()
}
```

## encapsulate
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#encapsulate)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem, MLKemAlgorithm};

fn example() -> CryptoResult<bool> {
    let receiver = MLKem::generate_key(MLKemAlgorithm::MLKem768)?;
    let sender = MLKem::import_encapsulation_key(
        MLKemAlgorithm::MLKem768,
        &receiver.export_encapsulation_key(),
    )?;
    let (ct, ss_sender): (Vec<u8>, Vec<u8>) = sender.encapsulate()?;
    let ss_receiver = receiver.decapsulate(&ct)?;
    Ok(ss_sender == ss_receiver)
}
```

## encapsulate_deterministic
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#encapsulate_deterministic)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem};

fn example(pub_key: &MLKem, m: &[u8; 32]) -> CryptoResult<(Vec<u8>, Vec<u8>)> {
    pub_key.encapsulate_deterministic(m)
}
```

## decapsulate
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#decapsulate)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem};

fn example(priv_key: &MLKem, ciphertext: &[u8]) -> CryptoResult<Vec<u8>> {
    priv_key.decapsulate(ciphertext)
}
```

## from_spki_der
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#from_spki_der)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem};

fn example(der: &[u8]) -> CryptoResult<MLKem> {
    MLKem::from_spki_der(der)
}
```

## from_spki_pem
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#from_spki_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem};

fn example(pem: &str) -> CryptoResult<MLKem> {
    MLKem::from_spki_pem(pem)
}
```

## from_pkcs8_der
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#from_pkcs8_der)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem};

fn example(der: &[u8]) -> CryptoResult<MLKem> {
    MLKem::from_pkcs8_der(der)
}
```

## from_pkcs8_pem
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#from_pkcs8_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem};

fn example(pem: &str) -> CryptoResult<MLKem> {
    MLKem::from_pkcs8_pem(pem)
}
```

## from_pem
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#from_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem};

fn example(pem: &str) -> CryptoResult<MLKem> {
    MLKem::from_pem(pem)
}
```

## to_spki_der
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#to_spki_der)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::MLKem;

fn example(key: &MLKem) -> Vec<u8> {
    key.to_spki_der()
}
```

## to_spki_pem
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#to_spki_pem)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::MLKem;

fn example(key: &MLKem) -> String {
    key.to_spki_pem()
}
```

## to_pkcs8_der
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#to_pkcs8_der)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem, Zeroizing};

fn example(key: &MLKem) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.to_pkcs8_der()
}
```

## to_pkcs8_both_der
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#to_pkcs8_both_der)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem, Zeroizing};

fn example(key: &MLKem) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.to_pkcs8_both_der()
}
```

## to_pkcs8_pem
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#to_pkcs8_pem)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem, Zeroizing};

fn example(key: &MLKem) -> CryptoResult<Zeroizing<String>> {
    key.to_pkcs8_pem()
}
```

## import_subject_public_key_info
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#import_subject_public_key_info)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem};

fn example(der: &[u8]) -> CryptoResult<MLKem> {
    MLKem::import_subject_public_key_info(der)
}
```

## import_pkcs8_private_key
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#import_pkcs8_private_key)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem};

fn example(der: &[u8]) -> CryptoResult<MLKem> {
    MLKem::import_pkcs8_private_key(der)
}
```

## import_from_pem
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#import_from_pem)

```rust
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem};

fn example(pem: &str) -> CryptoResult<MLKem> {
    MLKem::import_from_pem(pem)
}
```

## export_subject_public_key_info
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#export_subject_public_key_info)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::MLKem;

fn example(key: &MLKem) -> Vec<u8> {
    key.export_subject_public_key_info()
}
```

## export_subject_public_key_info_pem
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#export_subject_public_key_info_pem)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::MLKem;

fn example(key: &MLKem) -> String {
    key.export_subject_public_key_info_pem()
}
```

## export_pkcs8_private_key
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#export_pkcs8_private_key)

```rust
use dotrs::prelude::Vec;
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem, Zeroizing};

fn example(key: &MLKem) -> CryptoResult<Zeroizing<Vec<u8>>> {
    key.export_pkcs8_private_key()
}
```

## export_pkcs8_private_key_pem
[仕様を見る](../../docs/System.Security.Cryptography/MLKem.md#export_pkcs8_private_key_pem)

```rust
use dotrs::prelude::String;
use dotrs::System::Security::Cryptography::{CryptoResult, MLKem, Zeroizing};

fn example(key: &MLKem) -> CryptoResult<Zeroizing<String>> {
    key.export_pkcs8_private_key_pem()
}
```
