[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > MLKem ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/MLKem.md)

# MLKem

NIST FIPS 203（ML-KEM）耐量子鍵カプセル化メカニズム（KEM）の Pure Safe Rust 実装です。[`MLKemAlgorithm`](./types/MLKemAlgorithm.md) の全 3 パラメータセット（`MLKem512` / `MLKem768` / `MLKem1024`）をサポートし、OS 暗号・TLS ライブラリに一切依存せず全 3 環境で同一の動作を保証します。

秘密鍵・秘密シード・復号中間値はすべてヒープ上に確保し、`Drop` 時に自動でゼロ消去されます。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Security.Cryptography.MLKem`
* **必要な Cargo Feature：** `pqc`（`crypto` を自動有効化。`default` および `offline` に含まれます）
* **導出・実装トレイト：** `core::fmt::Debug`（`algorithm` / `has_private_key` / `has_private_seed` のみ出力し秘密情報を秘匿）
* **関連補助型：** [`MLKemAlgorithm`](./types/MLKemAlgorithm.md)

> [!NOTE]
> **セキュリティ検証・相互運用仕様**
> * **FIPS 203 §7.2 / §7.3 厳格鍵検証：** 公開鍵（`ek`）インポート時は全 12-bit 係数が `< 3329` であることを検証し、秘密鍵（`dk`）インポート時は末尾に格納された `Sha3_256(ek)` の定数時間一致検証を実施します。
> * **Fujisaki-Okamoto 変換と暗黙拒否（Implicit Rejection）：** `decapsulate` は FIPS 203 Algorithm 18 に従い、長さが正当な改ざん暗号文に対してエラーではなく決定論的な擬似乱数共有秘密を定数時間ビットマスク選択で返します。
> * **IETF LAMPS RFC 9881 / RFC 9935 PKCS#8 ＆ SPKI 互換：** PKCS#8 は `seed`（`[0] IMPLICIT`）・`expandedKey`（`OCTET STRING`）・`both`（`SEQUENCE { seed, expandedKey }`）の全 3 形式 `CHOICE` をインポートできます。`to_pkcs8_der` はシード保持時は `seed` 形式、非保持時は `expandedKey` 形式で出力し、`to_pkcs8_both_der` はシード保持時に `both` 形式で出力します。
> * **`AlgorithmIdentifier.parameters` 省略必須：** 全アルゴリズムで `parameters` は常に ABSENT とし、`NULL`（`05 00`）等の付与は `InvalidAsn1Der` で拒否します。
> * **`.NET 11` 命名エイリアス同梱：** `import_subject_public_key_info` / `export_pkcs8_private_key_pem` 等の `.NET 11` 対応エイリアスメソッドを備えます。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `generate_key` | `MLKem.GenerateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | CSPRNG で新規 ML-KEM 鍵ペアを生成します | [例](../../examples/System.Security.Cryptography/MLKem.md#generate_key) |
| `import_private_seed` | `ImportPrivateSeed` | [`CryptoResult<Self>`](./types/CryptoError.md) | 64B 秘密シード（`d \|\| z`）から鍵ペアを決定論導出します | [例](../../examples/System.Security.Cryptography/MLKem.md#import_private_seed) |
| `import_encapsulation_key` | `ImportEncapsulationKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | §7.2 モジュラス検査付きで公開鍵 `ek` を読み込みます | [例](../../examples/System.Security.Cryptography/MLKem.md#import_encapsulation_key) |
| `import_decapsulation_key` | `ImportDecapsulationKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | §7.2/§7.3 整合検査付きで秘密鍵 `dk` を読み込みます | [例](../../examples/System.Security.Cryptography/MLKem.md#import_decapsulation_key) |
| `algorithm` | `MLKem.Algorithm` | [`MLKemAlgorithm`](./types/MLKemAlgorithm.md) | アルゴリズム種別を返します（`const fn`） | [例](../../examples/System.Security.Cryptography/MLKem.md#algorithm) |
| `has_private_key` | 独自拡張 | `bool` | 秘密鍵 `dk` を保持しているかを返します（`const fn`） | [例](../../examples/System.Security.Cryptography/MLKem.md#has_private_key) |
| `has_private_seed` | 独自拡張 | `bool` | 元の 64B 秘密シードを保持しているかを返します（`const fn`） | [例](../../examples/System.Security.Cryptography/MLKem.md#has_private_seed) |
| `export_encapsulation_key` | `ExportEncapsulationKey` | `Vec<u8>` | 公開鍵 `ek` バイト列を出力します | [例](../../examples/System.Security.Cryptography/MLKem.md#export_encapsulation_key) |
| `export_decapsulation_key` | `ExportDecapsulationKey` | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | 秘密鍵 `dk` バイト列を出力します | [例](../../examples/System.Security.Cryptography/MLKem.md#export_decapsulation_key) |
| `export_private_seed` | `ExportPrivateSeed` | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | 64B 秘密シード（`d \|\| z`）を出力します | [例](../../examples/System.Security.Cryptography/MLKem.md#export_private_seed) |
| `encapsulate` | `Encapsulate` | [`CryptoResult<(Vec<u8>, Vec<u8>)>`](./types/CryptoError.md) | `(ciphertext, shared_secret)` をカプセル化生成します | [例](../../examples/System.Security.Cryptography/MLKem.md#encapsulate) |
| `encapsulate_deterministic` | 独自拡張（KAT 用） | [`CryptoResult<(Vec<u8>, Vec<u8>)>`](./types/CryptoError.md) | 32B 乱数 `m` 明示指定で決定論カプセル化します | [例](../../examples/System.Security.Cryptography/MLKem.md#encapsulate_deterministic) |
| `decapsulate` | `Decapsulate` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 暗黙拒否（定数時間）付きで 32B 共有秘密を復元します | [例](../../examples/System.Security.Cryptography/MLKem.md#decapsulate) |
| `from_spki_der` | `ImportSubjectPublicKeyInfo` | [`CryptoResult<Self>`](./types/CryptoError.md) | X.509 SPKI DER から公開鍵を読み込みます | [例](../../examples/System.Security.Cryptography/MLKem.md#from_spki_der) |
| `from_spki_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | X.509 SPKI PEM から公開鍵を読み込みます | [例](../../examples/System.Security.Cryptography/MLKem.md#from_spki_pem) |
| `from_pkcs8_der` | `ImportPkcs8PrivateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#8 DER（3 形式 `CHOICE`）を読み込みます | [例](../../examples/System.Security.Cryptography/MLKem.md#from_pkcs8_der) |
| `from_pkcs8_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#8 PEM から秘密鍵を読み込みます | [例](../../examples/System.Security.Cryptography/MLKem.md#from_pkcs8_pem) |
| `from_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | PEM ラベル自動判別で鍵を読み込みます | [例](../../examples/System.Security.Cryptography/MLKem.md#from_pem) |
| `to_spki_der` | `ExportSubjectPublicKeyInfo` | `Vec<u8>` | X.509 SPKI DER へ出力します | [例](../../examples/System.Security.Cryptography/MLKem.md#to_spki_der) |
| `to_spki_pem` | `ExportSubjectPublicKeyInfoPem` | `String` | X.509 SPKI PEM へ出力します | [例](../../examples/System.Security.Cryptography/MLKem.md#to_spki_pem) |
| `to_pkcs8_der` | `ExportPkcs8PrivateKey` | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | PKCS#8 DER（`seed` / `expandedKey`）へ出力します | [例](../../examples/System.Security.Cryptography/MLKem.md#to_pkcs8_der) |
| `to_pkcs8_both_der` | 独自拡張 | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | PKCS#8 `both` 形式 DER へ出力します | [例](../../examples/System.Security.Cryptography/MLKem.md#to_pkcs8_both_der) |
| `to_pkcs8_pem` | `ExportPkcs8PrivateKeyPem` | [`CryptoResult<Zeroizing<String>>`](./Zeroizing.md) | PKCS#8 PEM へ出力します | [例](../../examples/System.Security.Cryptography/MLKem.md#to_pkcs8_pem) |
| `import_subject_public_key_info` | `ImportSubjectPublicKeyInfo` | [`CryptoResult<Self>`](./types/CryptoError.md) | `from_spki_der` エイリアス | [例](../../examples/System.Security.Cryptography/MLKem.md#import_subject_public_key_info) |
| `import_pkcs8_private_key` | `ImportPkcs8PrivateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | `from_pkcs8_der` エイリアス | [例](../../examples/System.Security.Cryptography/MLKem.md#import_pkcs8_private_key) |
| `import_from_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | `from_pem` エイリアス | [例](../../examples/System.Security.Cryptography/MLKem.md#import_from_pem) |
| `export_subject_public_key_info` | `ExportSubjectPublicKeyInfo` | `Vec<u8>` | `to_spki_der` エイリアス | [例](../../examples/System.Security.Cryptography/MLKem.md#export_subject_public_key_info) |
| `export_subject_public_key_info_pem` | `ExportSubjectPublicKeyInfoPem` | `String` | `to_spki_pem` エイリアス | [例](../../examples/System.Security.Cryptography/MLKem.md#export_subject_public_key_info_pem) |
| `export_pkcs8_private_key` | `ExportPkcs8PrivateKey` | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | `to_pkcs8_der` エイリアス | [例](../../examples/System.Security.Cryptography/MLKem.md#export_pkcs8_private_key) |
| `export_pkcs8_private_key_pem` | `ExportPkcs8PrivateKeyPem` | [`CryptoResult<Zeroizing<String>>`](./Zeroizing.md) | `to_pkcs8_pem` エイリアス | [例](../../examples/System.Security.Cryptography/MLKem.md#export_pkcs8_private_key_pem) |

## メソッド詳細

### generate_key
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#generate_key)

```rust
pub fn generate_key(alg: MLKemAlgorithm) -> CryptoResult<Self>
```

OS CSPRNG で 64 バイト秘密シードを生成し、ML-KEM 鍵ペアを構築します。

### import_private_seed
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#import_private_seed)

```rust
pub fn import_private_seed(alg: MLKemAlgorithm, seed: &[u8]) -> CryptoResult<Self>
```

64 バイトの秘密シード（`d || z`）から決定論的に鍵ペアを導出します。

### import_encapsulation_key
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#import_encapsulation_key)

```rust
pub fn import_encapsulation_key(alg: MLKemAlgorithm, ek: &[u8]) -> CryptoResult<Self>
```

FIPS 203 §7.2 モジュラス厳格検査（各 12-bit 係数 `< 3329`）付きで公開鍵 `ek` を読み込みます。

### import_decapsulation_key
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#import_decapsulation_key)

```rust
pub fn import_decapsulation_key(alg: MLKemAlgorithm, dk: &[u8]) -> CryptoResult<Self>
```

FIPS 203 §7.2/§7.3 整合検査（`ek` モジュラス検査および `Sha3_256(ek)` 定数時間一致）付きで秘密鍵 `dk` を読み込みます。

### algorithm
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#algorithm)

```rust
pub const fn algorithm(&self) -> MLKemAlgorithm
```

### has_private_key
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#has_private_key)

```rust
pub const fn has_private_key(&self) -> bool
```

### has_private_seed
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#has_private_seed)

```rust
pub const fn has_private_seed(&self) -> bool
```

### export_encapsulation_key
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#export_encapsulation_key)

```rust
pub fn export_encapsulation_key(&self) -> Vec<u8>
```

### export_decapsulation_key
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#export_decapsulation_key)

```rust
pub fn export_decapsulation_key(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

### export_private_seed
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#export_private_seed)

```rust
pub fn export_private_seed(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

### encapsulate
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#encapsulate)

```rust
pub fn encapsulate(&self) -> CryptoResult<(Vec<u8>, Vec<u8>)>
```

OS CSPRNG から 32 バイト乱数 `m` を生成してカプセル化し、`(ciphertext, shared_secret)` を返します。

### encapsulate_deterministic
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#encapsulate_deterministic)

```rust
pub fn encapsulate_deterministic(&self, m: &[u8]) -> CryptoResult<(Vec<u8>, Vec<u8>)>
```

明示指定の 32 バイト乱数 `m` で決定論的にカプセル化します（`m.len() != 32` 時は `InvalidParameter`）。

### decapsulate
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#decapsulate)

```rust
pub fn decapsulate(&self, ciphertext: &[u8]) -> CryptoResult<Vec<u8>>
```

暗号文をデカプセル化し、32 バイト共有秘密を返します。暗号文長異常・公開鍵のみ保持時はエラーを返し、長さが正当な改ざん暗号文に対しては Fujisaki-Okamoto 変換の暗黙拒否（Algorithm 18）により定数時間で擬似乱数共有秘密を返します。

### from_spki_der
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#from_spki_der)

```rust
pub fn from_spki_der(der: &[u8]) -> CryptoResult<Self>
```

### from_spki_pem
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#from_spki_pem)

```rust
pub fn from_spki_pem(pem: &str) -> CryptoResult<Self>
```

### from_pkcs8_der
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#from_pkcs8_der)

```rust
pub fn from_pkcs8_der(der: &[u8]) -> CryptoResult<Self>
```

### from_pkcs8_pem
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#from_pkcs8_pem)

```rust
pub fn from_pkcs8_pem(pem: &str) -> CryptoResult<Self>
```

### from_pem
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#from_pem)

```rust
pub fn from_pem(pem: &str) -> CryptoResult<Self>
```

### to_spki_der
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#to_spki_der)

```rust
pub fn to_spki_der(&self) -> Vec<u8>
```

### to_spki_pem
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#to_spki_pem)

```rust
pub fn to_spki_pem(&self) -> String
```

### to_pkcs8_der
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#to_pkcs8_der)

```rust
pub fn to_pkcs8_der(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

### to_pkcs8_both_der
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#to_pkcs8_both_der)

```rust
pub fn to_pkcs8_both_der(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

### to_pkcs8_pem
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#to_pkcs8_pem)

```rust
pub fn to_pkcs8_pem(&self) -> CryptoResult<Zeroizing<String>>
```

### import_subject_public_key_info
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#import_subject_public_key_info)

```rust
pub fn import_subject_public_key_info(der: &[u8]) -> CryptoResult<Self>
```

### import_pkcs8_private_key
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#import_pkcs8_private_key)

```rust
pub fn import_pkcs8_private_key(der: &[u8]) -> CryptoResult<Self>
```

### import_from_pem
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#import_from_pem)

```rust
pub fn import_from_pem(pem: &str) -> CryptoResult<Self>
```

### export_subject_public_key_info
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#export_subject_public_key_info)

```rust
pub fn export_subject_public_key_info(&self) -> Vec<u8>
```

### export_subject_public_key_info_pem
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#export_subject_public_key_info_pem)

```rust
pub fn export_subject_public_key_info_pem(&self) -> String
```

### export_pkcs8_private_key
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#export_pkcs8_private_key)

```rust
pub fn export_pkcs8_private_key(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

### export_pkcs8_private_key_pem
[コード例を見る](../../examples/System.Security.Cryptography/MLKem.md#export_pkcs8_private_key_pem)

```rust
pub fn export_pkcs8_private_key_pem(&self) -> CryptoResult<Zeroizing<String>>
```
