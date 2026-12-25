[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > MLDsa ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/MLDsa.md)

# MLDsa

NIST FIPS 204（ML-DSA）耐量子電子署名の Pure Safe Rust 実装です。[`MLDsaAlgorithm`](./types/MLDsaAlgorithm.md) の全 3 パラメータセット（`MLDsa44` / `MLDsa65` / `MLDsa87`）をサポートし、Pure / Context（`0..=255`B）/ 決定論 / External `mu`（64B）/ `HashML-DSA`（PreHash）のすべてのモードを備えます。

行列 `A`・多項式ベクタ・秘密鍵はすべてヒープ確保（Alpine `musl` 小スタック保護）し、秘密成分は `Drop` 時に自動ゼロ消去されます。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Security.Cryptography.MLDsa`
* **必要な Cargo Feature：** `pqc`（`crypto` を自動有効化。`default` および `offline` に含まれます）
* **導出・実装トレイト：** `core::fmt::Debug`（`algorithm` / `has_private_key` / `has_private_seed` のみ出力し秘密情報を秘匿）
* **関連補助型：** [`MLDsaAlgorithm`](./types/MLDsaAlgorithm.md), [`PqcPreHashAlgorithm`](./types/PqcPreHashAlgorithm.md)

> [!NOTE]
> **セキュリティ検証・相互運用仕様**
> * **Fiat-Shamir with Aborts 変換と厳格な §7.2 `sigDecode`：** 署名検証時はヒント総数 `<= omega`・インデックス狭義単調増加・未使用パディング領域のゼロ・ノルム境界を厳格に検査し、非正規エンコード署名を拒否します。
> * **拡張秘密鍵整合性検査：** `import_secret_key` 時は `s1` / `s2` 係数範囲、`t0'` の再導出、および公開鍵ハッシュ `tr` の定数時間一致を検証します。
> * **IETF LAMPS RFC 9881 PKCS#8 ＆ SPKI 互換：** PKCS#8 は `seed` / `expandedKey` / `both` の全 3 形式 `CHOICE` をインポートできます。`AlgorithmIdentifier.parameters` は常に ABSENT 必須です。
> * **Windows CNG `.NET 11` との差異：** `sign_mu` / `verify_mu` は `dotrs` 単体で全 3 環境動作します。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `generate_key` | `MLDsa.GenerateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | CSPRNG で新規 ML-DSA 鍵ペアを生成します | [例](../../examples/System.Security.Cryptography/MLDsa.md#generate_key) |
| `import_private_seed` | `ImportMLDsaPrivateSeed` | [`CryptoResult<Self>`](./types/CryptoError.md) | 32B 秘密シード `xi` から鍵ペアを決定論導出します | [例](../../examples/System.Security.Cryptography/MLDsa.md#import_private_seed) |
| `import_public_key` | `ImportMLDsaPublicKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | 公開鍵バイト列を読み込みます | [例](../../examples/System.Security.Cryptography/MLDsa.md#import_public_key) |
| `import_secret_key` | `ImportMLDsaPrivateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | `s1/s2`/`t0'`/`tr` 検査付きで拡張秘密鍵を読み込みます | [例](../../examples/System.Security.Cryptography/MLDsa.md#import_secret_key) |
| `import_private_key` | `ImportMLDsaPrivateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | `import_secret_key` エイリアス | [例](../../examples/System.Security.Cryptography/MLDsa.md#import_private_key) |
| `algorithm` | `MLDsa.Algorithm` | [`MLDsaAlgorithm`](./types/MLDsaAlgorithm.md) | アルゴリズム種別を返します（`const fn`） | [例](../../examples/System.Security.Cryptography/MLDsa.md#algorithm) |
| `has_private_key` | 独自拡張 | `bool` | 秘密鍵保持有無を返します（`const fn`） | [例](../../examples/System.Security.Cryptography/MLDsa.md#has_private_key) |
| `has_private_seed` | 独自拡張 | `bool` | 32B 秘密シード保持有無を返します（`const fn`） | [例](../../examples/System.Security.Cryptography/MLDsa.md#has_private_seed) |
| `export_public_key` | `ExportMLDsaPublicKey` | `Vec<u8>` | 公開鍵バイト列を出力します | [例](../../examples/System.Security.Cryptography/MLDsa.md#export_public_key) |
| `export_secret_key` | `ExportMLDsaPrivateKey` | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | 拡張秘密鍵バイト列を出力します | [例](../../examples/System.Security.Cryptography/MLDsa.md#export_secret_key) |
| `export_private_key` | `ExportMLDsaPrivateKey` | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | `export_secret_key` エイリアス | [例](../../examples/System.Security.Cryptography/MLDsa.md#export_private_key) |
| `export_private_seed` | `ExportMLDsaPrivateSeed` | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | 32B 秘密シードを出力します | [例](../../examples/System.Security.Cryptography/MLDsa.md#export_private_seed) |
| `sign_data` | `SignData` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 空コンテキストの Pure Hedged 署名 | [例](../../examples/System.Security.Cryptography/MLDsa.md#sign_data) |
| `sign_data_with_context` | `SignData(data, ctx)` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | コンテキスト（`0..=255`B）付き Pure Hedged 署名 | [例](../../examples/System.Security.Cryptography/MLDsa.md#sign_data_with_context) |
| `sign_deterministic` | 独自拡張（KAT 用） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 明示乱数 `rnd`（決定論時は `[0u8; 32]`）指定 Pure 署名 | [例](../../examples/System.Security.Cryptography/MLDsa.md#sign_deterministic) |
| `sign_internal` | 独自拡張（ACVP 用） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 事前構築済み `M'` と `rnd` による内部署名 | [例](../../examples/System.Security.Cryptography/MLDsa.md#sign_internal) |
| `sign_mu` | `SignMu` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 外部 `mu`（64B）に対する Hedged 署名 | [例](../../examples/System.Security.Cryptography/MLDsa.md#sign_mu) |
| `sign_mu_with_rnd` | 独自拡張（KAT 用） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 外部 `mu`（64B）と明示乱数 `rnd` による署名 | [例](../../examples/System.Security.Cryptography/MLDsa.md#sign_mu_with_rnd) |
| `sign_pre_hash` | `SignPreHash` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | `HashML-DSA`（PreHash）Hedged 署名 | [例](../../examples/System.Security.Cryptography/MLDsa.md#sign_pre_hash) |
| `sign_pre_hash_deterministic` | 独自拡張（KAT 用） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | `HashML-DSA`（PreHash）決定論署名 | [例](../../examples/System.Security.Cryptography/MLDsa.md#sign_pre_hash_deterministic) |
| `sign_data_pre_hash` | 独自拡張 | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | メッセージをプリハッシュ化して `HashML-DSA` 署名 | [例](../../examples/System.Security.Cryptography/MLDsa.md#sign_data_pre_hash) |
| `verify_data` | `VerifyData` | [`CryptoResult<bool>`](./types/CryptoError.md) | 空コンテキスト Pure 署名検証 | [例](../../examples/System.Security.Cryptography/MLDsa.md#verify_data) |
| `verify_data_with_context` | `VerifyData(data, sig, ctx)` | [`CryptoResult<bool>`](./types/CryptoError.md) | コンテキスト付き Pure 署名検証 | [例](../../examples/System.Security.Cryptography/MLDsa.md#verify_data_with_context) |
| `verify_internal` | 独自拡張（ACVP 用） | `bool` | 事前構築済み `M'` に対する内部署名検証 | [例](../../examples/System.Security.Cryptography/MLDsa.md#verify_internal) |
| `verify_mu` | `VerifyMu` | [`CryptoResult<bool>`](./types/CryptoError.md) | 外部 `mu`（64B）に対する署名検証 | [例](../../examples/System.Security.Cryptography/MLDsa.md#verify_mu) |
| `verify_pre_hash` | `VerifyPreHash` | [`CryptoResult<bool>`](./types/CryptoError.md) | `HashML-DSA`（PreHash）署名検証 | [例](../../examples/System.Security.Cryptography/MLDsa.md#verify_pre_hash) |
| `verify_data_pre_hash` | 独自拡張 | [`CryptoResult<bool>`](./types/CryptoError.md) | メッセージをプリハッシュ化して `HashML-DSA` 検証 | [例](../../examples/System.Security.Cryptography/MLDsa.md#verify_data_pre_hash) |
| `from_spki_der` | `ImportSubjectPublicKeyInfo` | [`CryptoResult<Self>`](./types/CryptoError.md) | X.509 SPKI DER 読み込み | [例](../../examples/System.Security.Cryptography/MLDsa.md#from_spki_der) |
| `from_spki_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | X.509 SPKI PEM 読み込み | [例](../../examples/System.Security.Cryptography/MLDsa.md#from_spki_pem) |
| `from_pkcs8_der` | `ImportPkcs8PrivateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#8 DER（3 形式 `CHOICE`）読み込み | [例](../../examples/System.Security.Cryptography/MLDsa.md#from_pkcs8_der) |
| `from_pkcs8_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#8 PEM 読み込み | [例](../../examples/System.Security.Cryptography/MLDsa.md#from_pkcs8_pem) |
| `from_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | PEM ラベル自動判別読み込み | [例](../../examples/System.Security.Cryptography/MLDsa.md#from_pem) |
| `to_spki_der` | `ExportSubjectPublicKeyInfo` | `Vec<u8>` | X.509 SPKI DER 出力 | [例](../../examples/System.Security.Cryptography/MLDsa.md#to_spki_der) |
| `to_spki_pem` | `ExportSubjectPublicKeyInfoPem` | `String` | X.509 SPKI PEM 出力 | [例](../../examples/System.Security.Cryptography/MLDsa.md#to_spki_pem) |
| `to_pkcs8_der` | `ExportPkcs8PrivateKey` | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | PKCS#8 DER 出力 | [例](../../examples/System.Security.Cryptography/MLDsa.md#to_pkcs8_der) |
| `to_pkcs8_both_der` | 独自拡張 | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | PKCS#8 `both` 形式 DER 出力 | [例](../../examples/System.Security.Cryptography/MLDsa.md#to_pkcs8_both_der) |
| `to_pkcs8_pem` | `ExportPkcs8PrivateKeyPem` | [`CryptoResult<Zeroizing<String>>`](./Zeroizing.md) | PKCS#8 PEM 出力 | [例](../../examples/System.Security.Cryptography/MLDsa.md#to_pkcs8_pem) |
| `import_subject_public_key_info` | `ImportSubjectPublicKeyInfo` | [`CryptoResult<Self>`](./types/CryptoError.md) | `from_spki_der` エイリアス | [例](../../examples/System.Security.Cryptography/MLDsa.md#import_subject_public_key_info) |
| `import_pkcs8_private_key` | `ImportPkcs8PrivateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | `from_pkcs8_der` エイリアス | [例](../../examples/System.Security.Cryptography/MLDsa.md#import_pkcs8_private_key) |
| `import_from_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | `from_pem` エイリアス | [例](../../examples/System.Security.Cryptography/MLDsa.md#import_from_pem) |
| `export_subject_public_key_info` | `ExportSubjectPublicKeyInfo` | `Vec<u8>` | `to_spki_der` エイリアス | [例](../../examples/System.Security.Cryptography/MLDsa.md#export_subject_public_key_info) |
| `export_subject_public_key_info_pem` | `ExportSubjectPublicKeyInfoPem` | `String` | `to_spki_pem` エイリアス | [例](../../examples/System.Security.Cryptography/MLDsa.md#export_subject_public_key_info_pem) |
| `export_pkcs8_private_key` | `ExportPkcs8PrivateKey` | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | `to_pkcs8_der` エイリアス | [例](../../examples/System.Security.Cryptography/MLDsa.md#export_pkcs8_private_key) |
| `export_pkcs8_private_key_pem` | `ExportPkcs8PrivateKeyPem` | [`CryptoResult<Zeroizing<String>>`](./Zeroizing.md) | `to_pkcs8_pem` エイリアス | [例](../../examples/System.Security.Cryptography/MLDsa.md#export_pkcs8_private_key_pem) |

## メソッド詳細

### generate_key
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#generate_key)

```rust
pub fn generate_key(alg: MLDsaAlgorithm) -> CryptoResult<Self>
```

### import_private_seed
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#import_private_seed)

```rust
pub fn import_private_seed(alg: MLDsaAlgorithm, seed: &[u8]) -> CryptoResult<Self>
```

### import_public_key
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#import_public_key)

```rust
pub fn import_public_key(alg: MLDsaAlgorithm, pk_bytes: &[u8]) -> CryptoResult<Self>
```

### import_secret_key
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#import_secret_key)

```rust
pub fn import_secret_key(alg: MLDsaAlgorithm, sk_bytes: &[u8]) -> CryptoResult<Self>
```

### import_private_key
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#import_private_key)

```rust
pub fn import_private_key(alg: MLDsaAlgorithm, sk_bytes: &[u8]) -> CryptoResult<Self>
```

### algorithm
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#algorithm)

```rust
pub const fn algorithm(&self) -> MLDsaAlgorithm
```

### has_private_key
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#has_private_key)

```rust
pub const fn has_private_key(&self) -> bool
```

### has_private_seed
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#has_private_seed)

```rust
pub const fn has_private_seed(&self) -> bool
```

### export_public_key
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#export_public_key)

```rust
pub fn export_public_key(&self) -> Vec<u8>
```

### export_secret_key
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#export_secret_key)

```rust
pub fn export_secret_key(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

### export_private_key
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#export_private_key)

```rust
pub fn export_private_key(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

### export_private_seed
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#export_private_seed)

```rust
pub fn export_private_seed(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

### sign_data
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#sign_data)

```rust
pub fn sign_data(&self, data: &[u8]) -> CryptoResult<Vec<u8>>
```

### sign_data_with_context
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#sign_data_with_context)

```rust
pub fn sign_data_with_context(&self, data: &[u8], context: &[u8]) -> CryptoResult<Vec<u8>>
```

### sign_deterministic
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#sign_deterministic)

```rust
pub fn sign_deterministic(
    &self,
    data: &[u8],
    context: &[u8],
    rnd: &[u8; 32],
) -> CryptoResult<Vec<u8>>
```

### sign_internal
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#sign_internal)

```rust
pub fn sign_internal(&self, msg_prime: &[u8], rnd: &[u8; 32]) -> CryptoResult<Vec<u8>>
```

### sign_mu
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#sign_mu)

```rust
pub fn sign_mu(&self, external_mu: &[u8]) -> CryptoResult<Vec<u8>>
```

### sign_mu_with_rnd
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#sign_mu_with_rnd)

```rust
pub fn sign_mu_with_rnd(&self, external_mu: &[u8], rnd: &[u8; 32]) -> CryptoResult<Vec<u8>>
```

### sign_pre_hash
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#sign_pre_hash)

```rust
pub fn sign_pre_hash(
    &self,
    hash: &[u8],
    hash_alg: PqcPreHashAlgorithm,
    context: &[u8],
) -> CryptoResult<Vec<u8>>
```

### sign_pre_hash_deterministic
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#sign_pre_hash_deterministic)

```rust
pub fn sign_pre_hash_deterministic(
    &self,
    hash: &[u8],
    hash_alg: PqcPreHashAlgorithm,
    context: &[u8],
    rnd: &[u8; 32],
) -> CryptoResult<Vec<u8>>
```

### sign_data_pre_hash
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#sign_data_pre_hash)

```rust
pub fn sign_data_pre_hash(
    &self,
    data: &[u8],
    hash_alg: PqcPreHashAlgorithm,
    context: &[u8],
) -> CryptoResult<Vec<u8>>
```

### verify_data
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#verify_data)

```rust
pub fn verify_data(&self, data: &[u8], signature: &[u8]) -> CryptoResult<bool>
```

### verify_data_with_context
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#verify_data_with_context)

```rust
pub fn verify_data_with_context(
    &self,
    data: &[u8],
    signature: &[u8],
    context: &[u8],
) -> CryptoResult<bool>
```

### verify_internal
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#verify_internal)

```rust
pub fn verify_internal(&self, msg_prime: &[u8], signature: &[u8]) -> bool
```

### verify_mu
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#verify_mu)

```rust
pub fn verify_mu(&self, external_mu: &[u8], signature: &[u8]) -> CryptoResult<bool>
```

### verify_pre_hash
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#verify_pre_hash)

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
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#verify_data_pre_hash)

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
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#from_spki_der)

```rust
pub fn from_spki_der(der: &[u8]) -> CryptoResult<Self>
```

### from_spki_pem
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#from_spki_pem)

```rust
pub fn from_spki_pem(pem: &str) -> CryptoResult<Self>
```

### from_pkcs8_der
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#from_pkcs8_der)

```rust
pub fn from_pkcs8_der(der: &[u8]) -> CryptoResult<Self>
```

### from_pkcs8_pem
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#from_pkcs8_pem)

```rust
pub fn from_pkcs8_pem(pem: &str) -> CryptoResult<Self>
```

### from_pem
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#from_pem)

```rust
pub fn from_pem(pem: &str) -> CryptoResult<Self>
```

### to_spki_der
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#to_spki_der)

```rust
pub fn to_spki_der(&self) -> Vec<u8>
```

### to_spki_pem
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#to_spki_pem)

```rust
pub fn to_spki_pem(&self) -> String
```

### to_pkcs8_der
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#to_pkcs8_der)

```rust
pub fn to_pkcs8_der(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

### to_pkcs8_both_der
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#to_pkcs8_both_der)

```rust
pub fn to_pkcs8_both_der(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

### to_pkcs8_pem
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#to_pkcs8_pem)

```rust
pub fn to_pkcs8_pem(&self) -> CryptoResult<Zeroizing<String>>
```

### import_subject_public_key_info
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#import_subject_public_key_info)

```rust
pub fn import_subject_public_key_info(der: &[u8]) -> CryptoResult<Self>
```

### import_pkcs8_private_key
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#import_pkcs8_private_key)

```rust
pub fn import_pkcs8_private_key(der: &[u8]) -> CryptoResult<Self>
```

### import_from_pem
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#import_from_pem)

```rust
pub fn import_from_pem(pem: &str) -> CryptoResult<Self>
```

### export_subject_public_key_info
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#export_subject_public_key_info)

```rust
pub fn export_subject_public_key_info(&self) -> Vec<u8>
```

### export_subject_public_key_info_pem
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#export_subject_public_key_info_pem)

```rust
pub fn export_subject_public_key_info_pem(&self) -> String
```

### export_pkcs8_private_key
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#export_pkcs8_private_key)

```rust
pub fn export_pkcs8_private_key(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

### export_pkcs8_private_key_pem
[コード例を見る](../../examples/System.Security.Cryptography/MLDsa.md#export_pkcs8_private_key_pem)

```rust
pub fn export_pkcs8_private_key_pem(&self) -> CryptoResult<Zeroizing<String>>
```
