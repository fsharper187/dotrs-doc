[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > SlhDsa ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/SlhDsa.md)

# SlhDsa

NIST FIPS 205（SLH-DSA）ステートレスハッシュ電子署名の Pure Safe Rust 実装です。[`SlhDsaAlgorithm`](./types/SlhDsaAlgorithm.md) の全 12 パラメータセット（SHA2 系 6 種 ＋ SHAKE 系 6 種）をサポートし、Pure / Context（`0..=255`B）/ 決定論 / `HashSLH-DSA`（PreHash）のすべてのモードを備えます。

秘密鍵および最大 49,856 バイトの署名バッファはすべてヒープ上に確保され、FORS / XMSS 木計算も非再帰反復スタックで実行されるため、Alpine `musl` 等の小スタック環境でも安全に動作します。秘密鍵は `Drop` 時に自動ゼロ消去されます。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Security.Cryptography.SlhDsa`
* **必要な Cargo Feature：** `pqc`（`crypto` を自動有効化。`default` および `offline` に含まれます）
* **導出・実装トレイト：** `core::fmt::Debug`（`algorithm` / `has_private_key` のみ出力し秘密鍵を秘匿）
* **関連補助型：** [`SlhDsaAlgorithm`](./types/SlhDsaAlgorithm.md), [`PqcPreHashAlgorithm`](./types/PqcPreHashAlgorithm.md)

> [!NOTE]
> **セキュリティ検証・相互運用仕様**
> * **§11.1 / §11.2 アドレス圧縮・ハッシュ切替：** `SLH-DSA-SHAKE-*` は 32B 非圧縮 `ADRS`、`SLH-DSA-SHA2-128s/f` は 22B 圧縮 `ADRS^c`＋Cat 1 SHA-256、`SLH-DSA-SHA2-192s/f, 256s/f` は 22B 圧縮 `ADRS^c`＋Cat 3/5 SHA-256/SHA-512 混合で実装しています。
> * **トップ XMSS ルート整合性検証：** `import_secret_key` 時は `PK.root` を再計算し、格納値との定数時間一致を検証します。
> * **RFC 9909 PKCS#8 ＆ SPKI 互換：** PKCS#8 は外側 `OCTET STRING` 直下に生 `4n` バイト秘密鍵を格納します。`AlgorithmIdentifier.parameters` は常に ABSENT 必須です。
> * **環境非依存の完全動作：** Windows CNG（`.NET 11`）で `SlhDsa.IsSupported == false` となる環境でも、`dotrs` は Pure Safe Rust 実装のため全 3 環境で全 12 セットが同一動作します。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `generate_key` | `SlhDsa.GenerateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | CSPRNG で新規 SLH-DSA 鍵ペアを生成します | [例](../../examples/System.Security.Cryptography/SlhDsa.md#generate_key) |
| `import_private_seed` | 独自拡張 | [`CryptoResult<Self>`](./types/CryptoError.md) | `3n`B シードから決定論的に鍵ペアを導出します | [例](../../examples/System.Security.Cryptography/SlhDsa.md#import_private_seed) |
| `import_public_key` | `ImportSlhDsaPublicKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | `2n`B 公開鍵（`PK.seed \|\| PK.root`）を読み込みます | [例](../../examples/System.Security.Cryptography/SlhDsa.md#import_public_key) |
| `import_secret_key` | `ImportSlhDsaPrivateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | `PK.root` 検証付きで `4n`B 秘密鍵を読み込みます | [例](../../examples/System.Security.Cryptography/SlhDsa.md#import_secret_key) |
| `import_private_key` | `ImportSlhDsaPrivateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | `import_secret_key` エイリアス | [例](../../examples/System.Security.Cryptography/SlhDsa.md#import_private_key) |
| `algorithm` | `SlhDsa.Algorithm` | [`SlhDsaAlgorithm`](./types/SlhDsaAlgorithm.md) | アルゴリズム種別を返します（`const fn`） | [例](../../examples/System.Security.Cryptography/SlhDsa.md#algorithm) |
| `has_private_key` | 独自拡張 | `bool` | 秘密鍵保持有無を返します（`const fn`） | [例](../../examples/System.Security.Cryptography/SlhDsa.md#has_private_key) |
| `export_public_key` | `ExportSlhDsaPublicKey` | `Vec<u8>` | `2n`B 公開鍵を出力します | [例](../../examples/System.Security.Cryptography/SlhDsa.md#export_public_key) |
| `export_secret_key` | `ExportSlhDsaPrivateKey` | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | `4n`B 秘密鍵を出力します | [例](../../examples/System.Security.Cryptography/SlhDsa.md#export_secret_key) |
| `export_private_key` | `ExportSlhDsaPrivateKey` | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | `export_secret_key` エイリアス | [例](../../examples/System.Security.Cryptography/SlhDsa.md#export_private_key) |
| `export_private_seed` | 独自拡張 | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | `3n`B 秘密シードを出力します | [例](../../examples/System.Security.Cryptography/SlhDsa.md#export_private_seed) |
| `sign_data` | `SignData` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 空コンテキストの Pure Hedged 署名 | [例](../../examples/System.Security.Cryptography/SlhDsa.md#sign_data) |
| `sign_data_with_context` | `SignData(data, ctx)` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | コンテキスト付き Pure Hedged 署名 | [例](../../examples/System.Security.Cryptography/SlhDsa.md#sign_data_with_context) |
| `sign_deterministic` | 独自拡張（KAT 用） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 決定論（`None`=`PK.seed`）または明示 `opt_rand` 指定署名 | [例](../../examples/System.Security.Cryptography/SlhDsa.md#sign_deterministic) |
| `sign_internal` | 独自拡張（ACVP 用） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 事前構築済み `M'` と `addrnd` による内部署名 | [例](../../examples/System.Security.Cryptography/SlhDsa.md#sign_internal) |
| `sign_pre_hash` | `SignPreHash` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | `HashSLH-DSA`（PreHash）Hedged 署名 | [例](../../examples/System.Security.Cryptography/SlhDsa.md#sign_pre_hash) |
| `sign_pre_hash_deterministic` | 独自拡張（KAT 用） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | `HashSLH-DSA`（PreHash）決定論署名 | [例](../../examples/System.Security.Cryptography/SlhDsa.md#sign_pre_hash_deterministic) |
| `sign_data_pre_hash` | 独自拡張 | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | メッセージをプリハッシュ化して `HashSLH-DSA` 署名 | [例](../../examples/System.Security.Cryptography/SlhDsa.md#sign_data_pre_hash) |
| `verify_data` | `VerifyData` | [`CryptoResult<bool>`](./types/CryptoError.md) | 空コンテキスト Pure 署名検証 | [例](../../examples/System.Security.Cryptography/SlhDsa.md#verify_data) |
| `verify_data_with_context` | `VerifyData(data, sig, ctx)` | [`CryptoResult<bool>`](./types/CryptoError.md) | コンテキスト付き Pure 署名検証 | [例](../../examples/System.Security.Cryptography/SlhDsa.md#verify_data_with_context) |
| `verify_internal` | 独自拡張（ACVP 用） | `bool` | 事前構築済み `M'` に対する内部署名検証 | [例](../../examples/System.Security.Cryptography/SlhDsa.md#verify_internal) |
| `verify_pre_hash` | `VerifyPreHash` | [`CryptoResult<bool>`](./types/CryptoError.md) | `HashSLH-DSA`（PreHash）署名検証 | [例](../../examples/System.Security.Cryptography/SlhDsa.md#verify_pre_hash) |
| `verify_data_pre_hash` | 独自拡張 | [`CryptoResult<bool>`](./types/CryptoError.md) | メッセージをプリハッシュ化して `HashSLH-DSA` 検証 | [例](../../examples/System.Security.Cryptography/SlhDsa.md#verify_data_pre_hash) |
| `from_spki_der` | `ImportSubjectPublicKeyInfo` | [`CryptoResult<Self>`](./types/CryptoError.md) | X.509 SPKI DER 読み込み | [例](../../examples/System.Security.Cryptography/SlhDsa.md#from_spki_der) |
| `from_spki_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | X.509 SPKI PEM 読み込み | [例](../../examples/System.Security.Cryptography/SlhDsa.md#from_spki_pem) |
| `from_pkcs8_der` | `ImportPkcs8PrivateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | RFC 9909 PKCS#8 DER 読み込み | [例](../../examples/System.Security.Cryptography/SlhDsa.md#from_pkcs8_der) |
| `from_pkcs8_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | RFC 9909 PKCS#8 PEM 読み込み | [例](../../examples/System.Security.Cryptography/SlhDsa.md#from_pkcs8_pem) |
| `from_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | PEM ラベル自動判別読み込み | [例](../../examples/System.Security.Cryptography/SlhDsa.md#from_pem) |
| `to_spki_der` | `ExportSubjectPublicKeyInfo` | `Vec<u8>` | X.509 SPKI DER 出力 | [例](../../examples/System.Security.Cryptography/SlhDsa.md#to_spki_der) |
| `to_spki_pem` | `ExportSubjectPublicKeyInfoPem` | `String` | X.509 SPKI PEM 出力 | [例](../../examples/System.Security.Cryptography/SlhDsa.md#to_spki_pem) |
| `to_pkcs8_der` | `ExportPkcs8PrivateKey` | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | RFC 9909 PKCS#8 DER 出力 | [例](../../examples/System.Security.Cryptography/SlhDsa.md#to_pkcs8_der) |
| `to_pkcs8_pem` | `ExportPkcs8PrivateKeyPem` | [`CryptoResult<Zeroizing<String>>`](./Zeroizing.md) | RFC 9909 PKCS#8 PEM 出力 | [例](../../examples/System.Security.Cryptography/SlhDsa.md#to_pkcs8_pem) |
| `import_subject_public_key_info` | `ImportSubjectPublicKeyInfo` | [`CryptoResult<Self>`](./types/CryptoError.md) | `from_spki_der` エイリアス | [例](../../examples/System.Security.Cryptography/SlhDsa.md#import_subject_public_key_info) |
| `import_pkcs8_private_key` | `ImportPkcs8PrivateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | `from_pkcs8_der` エイリアス | [例](../../examples/System.Security.Cryptography/SlhDsa.md#import_pkcs8_private_key) |
| `import_from_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | `from_pem` エイリアス | [例](../../examples/System.Security.Cryptography/SlhDsa.md#import_from_pem) |
| `export_subject_public_key_info` | `ExportSubjectPublicKeyInfo` | `Vec<u8>` | `to_spki_der` エイリアス | [例](../../examples/System.Security.Cryptography/SlhDsa.md#export_subject_public_key_info) |
| `export_subject_public_key_info_pem` | `ExportSubjectPublicKeyInfoPem` | `String` | `to_spki_pem` エイリアス | [例](../../examples/System.Security.Cryptography/SlhDsa.md#export_subject_public_key_info_pem) |
| `export_pkcs8_private_key` | `ExportPkcs8PrivateKey` | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | `to_pkcs8_der` エイリアス | [例](../../examples/System.Security.Cryptography/SlhDsa.md#export_pkcs8_private_key) |
| `export_pkcs8_private_key_pem` | `ExportPkcs8PrivateKeyPem` | [`CryptoResult<Zeroizing<String>>`](./Zeroizing.md) | `to_pkcs8_pem` エイリアス | [例](../../examples/System.Security.Cryptography/SlhDsa.md#export_pkcs8_private_key_pem) |

## メソッド詳細

### generate_key
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#generate_key)

```rust
pub fn generate_key(alg: SlhDsaAlgorithm) -> CryptoResult<Self>
```

### import_private_seed
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#import_private_seed)

```rust
pub fn import_private_seed(alg: SlhDsaAlgorithm, seed: &[u8]) -> CryptoResult<Self>
```

### import_public_key
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#import_public_key)

```rust
pub fn import_public_key(alg: SlhDsaAlgorithm, pk_bytes: &[u8]) -> CryptoResult<Self>
```

### import_secret_key
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#import_secret_key)

```rust
pub fn import_secret_key(alg: SlhDsaAlgorithm, sk_bytes: &[u8]) -> CryptoResult<Self>
```

### import_private_key
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#import_private_key)

```rust
pub fn import_private_key(alg: SlhDsaAlgorithm, sk_bytes: &[u8]) -> CryptoResult<Self>
```

### algorithm
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#algorithm)

```rust
pub const fn algorithm(&self) -> SlhDsaAlgorithm
```

### has_private_key
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#has_private_key)

```rust
pub const fn has_private_key(&self) -> bool
```

### export_public_key
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#export_public_key)

```rust
pub fn export_public_key(&self) -> Vec<u8>
```

### export_secret_key
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#export_secret_key)

```rust
pub fn export_secret_key(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

### export_private_key
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#export_private_key)

```rust
pub fn export_private_key(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

### export_private_seed
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#export_private_seed)

```rust
pub fn export_private_seed(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

### sign_data
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#sign_data)

```rust
pub fn sign_data(&self, data: &[u8]) -> CryptoResult<Vec<u8>>
```

### sign_data_with_context
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#sign_data_with_context)

```rust
pub fn sign_data_with_context(&self, data: &[u8], context: &[u8]) -> CryptoResult<Vec<u8>>
```

### sign_deterministic
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#sign_deterministic)

```rust
pub fn sign_deterministic(
    &self,
    data: &[u8],
    context: &[u8],
    opt_rand: Option<&[u8]>,
) -> CryptoResult<Vec<u8>>
```

### sign_internal
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#sign_internal)

```rust
pub fn sign_internal(&self, msg_prime: &[u8], addrnd: &[u8]) -> CryptoResult<Vec<u8>>
```

### sign_pre_hash
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#sign_pre_hash)

```rust
pub fn sign_pre_hash(
    &self,
    hash: &[u8],
    hash_alg: PqcPreHashAlgorithm,
    context: &[u8],
) -> CryptoResult<Vec<u8>>
```

### sign_pre_hash_deterministic
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#sign_pre_hash_deterministic)

```rust
pub fn sign_pre_hash_deterministic(
    &self,
    hash: &[u8],
    hash_alg: PqcPreHashAlgorithm,
    context: &[u8],
    opt_rand: Option<&[u8]>,
) -> CryptoResult<Vec<u8>>
```

### sign_data_pre_hash
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#sign_data_pre_hash)

```rust
pub fn sign_data_pre_hash(
    &self,
    data: &[u8],
    hash_alg: PqcPreHashAlgorithm,
    context: &[u8],
) -> CryptoResult<Vec<u8>>
```

### verify_data
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#verify_data)

```rust
pub fn verify_data(&self, data: &[u8], signature: &[u8]) -> CryptoResult<bool>
```

### verify_data_with_context
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#verify_data_with_context)

```rust
pub fn verify_data_with_context(
    &self,
    data: &[u8],
    signature: &[u8],
    context: &[u8],
) -> CryptoResult<bool>
```

### verify_internal
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#verify_internal)

```rust
pub fn verify_internal(&self, msg_prime: &[u8], signature: &[u8]) -> bool
```

### verify_pre_hash
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#verify_pre_hash)

```rust
pub fn verify_pre_hash(
    &self,
    hash: &[u8],
    signature: &[u8],
    hash_alg: PqcPreHashAlgorithm,
    context: &[u8],
) -> CryptoResult<bool>
```

### verify_data_pre_hash
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#verify_data_pre_hash)

```rust
pub fn verify_data_pre_hash(
    &self,
    data: &[u8],
    signature: &[u8],
    hash_alg: PqcPreHashAlgorithm,
    context: &[u8],
) -> CryptoResult<bool>
```

### from_spki_der
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#from_spki_der)

```rust
pub fn from_spki_der(der: &[u8]) -> CryptoResult<Self>
```

### from_spki_pem
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#from_spki_pem)

```rust
pub fn from_spki_pem(pem: &str) -> CryptoResult<Self>
```

### from_pkcs8_der
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#from_pkcs8_der)

```rust
pub fn from_pkcs8_der(der: &[u8]) -> CryptoResult<Self>
```

### from_pkcs8_pem
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#from_pkcs8_pem)

```rust
pub fn from_pkcs8_pem(pem: &str) -> CryptoResult<Self>
```

### from_pem
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#from_pem)

```rust
pub fn from_pem(pem: &str) -> CryptoResult<Self>
```

### to_spki_der
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#to_spki_der)

```rust
pub fn to_spki_der(&self) -> Vec<u8>
```

### to_spki_pem
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#to_spki_pem)

```rust
pub fn to_spki_pem(&self) -> String
```

### to_pkcs8_der
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#to_pkcs8_der)

```rust
pub fn to_pkcs8_der(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

### to_pkcs8_pem
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#to_pkcs8_pem)

```rust
pub fn to_pkcs8_pem(&self) -> CryptoResult<Zeroizing<String>>
```

### import_subject_public_key_info
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#import_subject_public_key_info)

```rust
pub fn import_subject_public_key_info(der: &[u8]) -> CryptoResult<Self>
```

### import_pkcs8_private_key
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#import_pkcs8_private_key)

```rust
pub fn import_pkcs8_private_key(der: &[u8]) -> CryptoResult<Self>
```

### import_from_pem
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#import_from_pem)

```rust
pub fn import_from_pem(pem: &str) -> CryptoResult<Self>
```

### export_subject_public_key_info
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#export_subject_public_key_info)

```rust
pub fn export_subject_public_key_info(&self) -> Vec<u8>
```

### export_subject_public_key_info_pem
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#export_subject_public_key_info_pem)

```rust
pub fn export_subject_public_key_info_pem(&self) -> String
```

### export_pkcs8_private_key
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#export_pkcs8_private_key)

```rust
pub fn export_pkcs8_private_key(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

### export_pkcs8_private_key_pem
[コード例を見る](../../examples/System.Security.Cryptography/SlhDsa.md#export_pkcs8_private_key_pem)

```rust
pub fn export_pkcs8_private_key_pem(&self) -> CryptoResult<Zeroizing<String>>
```
