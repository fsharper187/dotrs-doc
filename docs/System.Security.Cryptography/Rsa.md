[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > Rsa ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/Rsa.md)

# Rsa

Pure Safe Rust・定数時間モンゴメリ乗算・CRT（中国人剰余定理）＋ CSPRNG RSA ブラインディングを備えた RSA 鍵型です。2048 / 3072 / 4096-bit 鍵の生成、`2048..=4096`-bit（8 bit 単位）鍵のインポート、暗号化 / 復号（OAEP / PKCS#1 v1.5）、署名 / 検証（PKCS#1 v1.5 / PSS）、および PKCS#1 / X.509 SPKI / PKCS#8 の DER・PEM 入出力を提供します。

OS ネイティブの暗号・TLS ライブラリ（`ncrypt.dll` / `crypt32.dll` / `libcrypto`）を一切リンクせず、Windows / Linux (`glibc`) / Linux (`musl`) の全 3 環境で同一の動作を保証します。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Security.Cryptography.RSA`
* **必要な Cargo Feature：** `rsa`（`crypto` を自動有効化。`default` および `offline` に含まれます）
* **導出・実装トレイト：** `Clone`, `core::fmt::Debug`（`key_size_bits` / `has_private_key` のみ出力し秘密成分を非表示。内部 `CtUint` は `Drop` 時に自動ゼロ化）
* **関連補助型：** [`RsaParameters`](./types/RsaParameters.md), [`RsaHashAlgorithm`](./types/RsaHashAlgorithm.md), [`RsaEncryptionPadding`](./types/RsaEncryptionPadding.md), [`RsaSignaturePadding`](./types/RsaSignaturePadding.md)

> [!NOTE]
> **セキュリティ防御・`.NET 11` との仕様上の要点**
> * **定数時間・フォールト攻撃対策：** 多倍長整数および 4-bit 固定窓テーブルはすべてヒープ確保（Alpine `musl` 小スタック保護）とし、秘密鍵演算では CSPRNG 乱数 $r \in [2, n - 1]$（$\gcd(r, n) = 1$）による RSA ブラインディングを常時適用します。署名生成時は出力前に公開指数による再検証（$s^e \equiv \mathrm{EM} \pmod n$）を実行します（Bellcore フォールト攻撃対策）。
> * **パディングサイドチャネル攻撃耐性：** `decrypt` の OAEP および PKCS#1 v1.5 アンパッドはいずれも早期リターンゼロの定数時間ビットマスク走査（`constant_time_oaep_unpad` / `constant_time_pkcs1_unpad`）を実施し、Bleichenbacher 型・Manger 型の復号サイドチャネル攻撃に対して単一の汎用エラー [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します。
> * **SHA-3 PKCS#1 v1.5 相互運用性：** 署名生成時は RFC 9688 準拠の `AlgorithmIdentifier.parameters` 省略（ABSENT）形式で `DigestInfo` を構築し、検証時は ABSENT 版および Windows CNG 等が出力する明示 `NULL`（`05 00`）版の双方を完全構築 `EM'` 比較（`fixed_time_eq`）により定数時間評価します。
> * **意図的なセキュリティ境界：** 1024-bit 等の 2048-bit 未満の脆弱鍵は拒否します。また `from_parameters` は `d` 単独指定（CRT なし）および CRT 全 5 成分指定の双方を受理し、CRT 不整合や部分欠落、先頭 `0x00` を持つ `modulus` / `exponent` を拒否します。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `generate` | `RSA.Create(int)` | [`CryptoResult<Self>`](./types/CryptoError.md) | 2048 / 3072 / 4096-bit 鍵ペア（$e = 65537$）を生成します | [例](../../examples/System.Security.Cryptography/Rsa.md#generate) |
| `from_parameters` | `RSA.ImportParameters` | [`CryptoResult<Self>`](./types/CryptoError.md) | [`RsaParameters`](./types/RsaParameters.md) を厳格検証して構築します | [例](../../examples/System.Security.Cryptography/Rsa.md#from_parameters) |
| `key_size_bits` | `RSA.KeySize` | `usize` | 鍵長（ビット単位）を返します（`const fn`） | [例](../../examples/System.Security.Cryptography/Rsa.md#key_size_bits) |
| `modulus_byte_len` | `KeySize / 8` | `usize` | モジュラスのバイト長 `k` を返します（`const fn`） | [例](../../examples/System.Security.Cryptography/Rsa.md#modulus_byte_len) |
| `has_private_key` | 独自拡張 | `bool` | 秘密鍵を保持しているかを返します（`const fn`） | [例](../../examples/System.Security.Cryptography/Rsa.md#has_private_key) |
| `export_parameters` | `RSA.ExportParameters` | [`CryptoResult<RsaParameters>`](./types/RsaParameters.md) | ビッグエンディアン鍵パラメータを出力します | [例](../../examples/System.Security.Cryptography/Rsa.md#export_parameters) |
| `from_pkcs1_public_der` | `ImportRSAPublicKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#1 公開鍵 DER から読み込みます | [例](../../examples/System.Security.Cryptography/Rsa.md#from_pkcs1_public_der) |
| `from_pkcs1_public_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#1 公開鍵 PEM から読み込みます | [例](../../examples/System.Security.Cryptography/Rsa.md#from_pkcs1_public_pem) |
| `from_spki_der` | `ImportSubjectPublicKeyInfo` | [`CryptoResult<Self>`](./types/CryptoError.md) | X.509 SPKI DER から読み込みます | [例](../../examples/System.Security.Cryptography/Rsa.md#from_spki_der) |
| `from_spki_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | X.509 SPKI PEM から読み込みます | [例](../../examples/System.Security.Cryptography/Rsa.md#from_spki_pem) |
| `from_pkcs1_private_der` | `ImportRSAPrivateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#1 秘密鍵 DER から読み込みます | [例](../../examples/System.Security.Cryptography/Rsa.md#from_pkcs1_private_der) |
| `from_pkcs1_private_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#1 秘密鍵 PEM から読み込みます | [例](../../examples/System.Security.Cryptography/Rsa.md#from_pkcs1_private_pem) |
| `from_pkcs8_der` | `ImportPkcs8PrivateKey` | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#8 秘密鍵 DER から読み込みます | [例](../../examples/System.Security.Cryptography/Rsa.md#from_pkcs8_der) |
| `from_pkcs8_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | PKCS#8 秘密鍵 PEM から読み込みます | [例](../../examples/System.Security.Cryptography/Rsa.md#from_pkcs8_pem) |
| `from_pem` | `ImportFromPem` | [`CryptoResult<Self>`](./types/CryptoError.md) | 4 種 RSA PEM ラベルを自動判別して読み込みます | [例](../../examples/System.Security.Cryptography/Rsa.md#from_pem) |
| `to_pkcs1_public_der` | `ExportRSAPublicKey` | `Vec<u8>` | PKCS#1 公開鍵 DER へ出力します | [例](../../examples/System.Security.Cryptography/Rsa.md#to_pkcs1_public_der) |
| `to_pkcs1_public_pem` | `ExportRSAPublicKeyPem` | `String` | PKCS#1 公開鍵 PEM へ出力します | [例](../../examples/System.Security.Cryptography/Rsa.md#to_pkcs1_public_pem) |
| `to_spki_der` | `ExportSubjectPublicKeyInfo` | `Vec<u8>` | X.509 SPKI DER へ出力します | [例](../../examples/System.Security.Cryptography/Rsa.md#to_spki_der) |
| `to_spki_pem` | `ExportSubjectPublicKeyInfoPem` | `String` | X.509 SPKI PEM へ出力します | [例](../../examples/System.Security.Cryptography/Rsa.md#to_spki_pem) |
| `to_pkcs1_private_der` | `ExportRSAPrivateKey` | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | PKCS#1 秘密鍵 DER へ出力します | [例](../../examples/System.Security.Cryptography/Rsa.md#to_pkcs1_private_der) |
| `to_pkcs1_private_pem` | `ExportRSAPrivateKeyPem` | [`CryptoResult<Zeroizing<String>>`](./Zeroizing.md) | PKCS#1 秘密鍵 PEM へ出力します | [例](../../examples/System.Security.Cryptography/Rsa.md#to_pkcs1_private_pem) |
| `to_pkcs8_der` | `ExportPkcs8PrivateKey` | [`CryptoResult<Zeroizing<Vec<u8>>>`](./Zeroizing.md) | PKCS#8 秘密鍵 DER へ出力します | [例](../../examples/System.Security.Cryptography/Rsa.md#to_pkcs8_der) |
| `to_pkcs8_pem` | `ExportPkcs8PrivateKeyPem` | [`CryptoResult<Zeroizing<String>>`](./Zeroizing.md) | PKCS#8 秘密鍵 PEM へ出力します | [例](../../examples/System.Security.Cryptography/Rsa.md#to_pkcs8_pem) |
| `encrypt` | `RSA.Encrypt` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | OAEP または PKCS#1 v1.5 で平文を暗号化します | [例](../../examples/System.Security.Cryptography/Rsa.md#encrypt) |
| `encrypt_oaep_with_seed` | 独自拡張（決定論検証用） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 明示シードを指定して決定論的 OAEP 暗号化します | [例](../../examples/System.Security.Cryptography/Rsa.md#encrypt_oaep_with_seed) |
| `decrypt` | `RSA.Decrypt` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | CRT＋ブラインディング・定数時間アンパッドで復号します | [例](../../examples/System.Security.Cryptography/Rsa.md#decrypt) |
| `sign_data` | `RSA.SignData` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | データをハッシュ化して RSA 署名を生成します | [例](../../examples/System.Security.Cryptography/Rsa.md#sign_data) |
| `sign_hash` | `RSA.SignHash` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 事前計算ハッシュに RSA 署名を生成します | [例](../../examples/System.Security.Cryptography/Rsa.md#sign_hash) |
| `sign_pss_with_salt` | 独自拡張（決定論検証用） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 明示ソルト指定で決定論的 RSA-PSS 署名を生成します | [例](../../examples/System.Security.Cryptography/Rsa.md#sign_pss_with_salt) |
| `sign_hash_pss_with_salt` | 独自拡張（決定論検証用） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 明示ソルト指定で事前計算ハッシュに PSS 署名します | [例](../../examples/System.Security.Cryptography/Rsa.md#sign_hash_pss_with_salt) |
| `verify_data` | `RSA.VerifyData` | [`CryptoResult<bool>`](./types/CryptoError.md) | データをハッシュ化して RSA 署名を検証します | [例](../../examples/System.Security.Cryptography/Rsa.md#verify_data) |
| `verify_hash` | `RSA.VerifyHash` | [`CryptoResult<bool>`](./types/CryptoError.md) | 事前計算ハッシュに対する RSA 署名を検証します | [例](../../examples/System.Security.Cryptography/Rsa.md#verify_hash) |

## メソッド詳細

### generate
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#generate)

```rust
pub fn generate(key_size_bits: usize) -> CryptoResult<Self>
```

指定ビット長（`2048` / `3072` / `4096`）の RSA 鍵ペア（公開指数 $e = 65537$）を新規生成します。FIPS 186-5 準拠の素数間隔条件およびペアワイズ整合性検証を実施します。

### from_parameters
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#from_parameters)

```rust
pub fn from_parameters(params: &RsaParameters) -> CryptoResult<Self>
```

[`RsaParameters`](./types/RsaParameters.md) を厳格検証（`2048..=4096`-bit・8 bit 単位・先頭 `0x00` 禁止・奇数 `n`・奇数 `e >= 3` かつ `e < n`・CRT 整合性・ペアワイズテスト）して `Rsa` を構築します。

### key_size_bits
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#key_size_bits)

```rust
pub const fn key_size_bits(&self) -> usize
```

鍵長（ビット単位）を返します。

### modulus_byte_len
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#modulus_byte_len)

```rust
pub const fn modulus_byte_len(&self) -> usize
```

モジュラスのバイト長 `k` を返します。

### has_private_key
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#has_private_key)

```rust
pub const fn has_private_key(&self) -> bool
```

秘密鍵を保持しているかを返します。

### export_parameters
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#export_parameters)

```rust
pub fn export_parameters(
    &self,
    include_private_parameters: bool,
) -> CryptoResult<RsaParameters>
```

`include_private_parameters` が `true` の場合は秘密成分を含む [`RsaParameters`](./types/RsaParameters.md)（公開鍵のみのインスタンス時は `InvalidPrivateKey`）を、`false` の場合は公開成分のみを返します。

### from_pkcs1_public_der
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#from_pkcs1_public_der)

```rust
pub fn from_pkcs1_public_der(der: &[u8]) -> CryptoResult<Self>
```

PKCS#1 `RSAPublicKey` DER から公開鍵を読み込みます。

### from_pkcs1_public_pem
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#from_pkcs1_public_pem)

```rust
pub fn from_pkcs1_public_pem(pem: &str) -> CryptoResult<Self>
```

`-----BEGIN RSA PUBLIC KEY-----` PEM から公開鍵を読み込みます。

### from_spki_der
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#from_spki_der)

```rust
pub fn from_spki_der(der: &[u8]) -> CryptoResult<Self>
```

X.509 `SubjectPublicKeyInfo` DER から公開鍵を読み込みます。

### from_spki_pem
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#from_spki_pem)

```rust
pub fn from_spki_pem(pem: &str) -> CryptoResult<Self>
```

`-----BEGIN PUBLIC KEY-----` PEM から公開鍵を読み込みます。

### from_pkcs1_private_der
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#from_pkcs1_private_der)

```rust
pub fn from_pkcs1_private_der(der: &[u8]) -> CryptoResult<Self>
```

PKCS#1 `RSAPrivateKey` DER から秘密鍵を読み込みます。

### from_pkcs1_private_pem
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#from_pkcs1_private_pem)

```rust
pub fn from_pkcs1_private_pem(pem: &str) -> CryptoResult<Self>
```

`-----BEGIN RSA PRIVATE KEY-----` PEM から秘密鍵を読み込みます。

### from_pkcs8_der
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#from_pkcs8_der)

```rust
pub fn from_pkcs8_der(der: &[u8]) -> CryptoResult<Self>
```

PKCS#8 `PrivateKeyInfo` DER から秘密鍵を読み込みます。

### from_pkcs8_pem
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#from_pkcs8_pem)

```rust
pub fn from_pkcs8_pem(pem: &str) -> CryptoResult<Self>
```

`-----BEGIN PRIVATE KEY-----` PEM から秘密鍵を読み込みます。

### from_pem
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#from_pem)

```rust
pub fn from_pem(pem: &str) -> CryptoResult<Self>
```

4 種 RSA PEM ラベル（`RSA PUBLIC KEY` / `PUBLIC KEY` / `RSA PRIVATE KEY` / `PRIVATE KEY`）を自動判別して読み込みます。`ENCRYPTED PRIVATE KEY` は `UnsupportedAlgorithm` を返します。

### to_pkcs1_public_der
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#to_pkcs1_public_der)

```rust
pub fn to_pkcs1_public_der(&self) -> Vec<u8>
```

PKCS#1 `RSAPublicKey` DER へエクスポートします。

### to_pkcs1_public_pem
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#to_pkcs1_public_pem)

```rust
pub fn to_pkcs1_public_pem(&self) -> String
```

PKCS#1 公開鍵 PEM（`-----BEGIN RSA PUBLIC KEY-----`）へエクスポートします。

### to_spki_der
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#to_spki_der)

```rust
pub fn to_spki_der(&self) -> Vec<u8>
```

X.509 `SubjectPublicKeyInfo` DER へエクスポートします。

### to_spki_pem
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#to_spki_pem)

```rust
pub fn to_spki_pem(&self) -> String
```

X.509 SPKI PEM（`-----BEGIN PUBLIC KEY-----`）へエクスポートします。

### to_pkcs1_private_der
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#to_pkcs1_private_der)

```rust
pub fn to_pkcs1_private_der(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

PKCS#1 `RSAPrivateKey` DER へエクスポートします（秘密鍵＋CRT 保持必須）。

### to_pkcs1_private_pem
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#to_pkcs1_private_pem)

```rust
pub fn to_pkcs1_private_pem(&self) -> CryptoResult<Zeroizing<String>>
```

PKCS#1 秘密鍵 PEM（`-----BEGIN RSA PRIVATE KEY-----`）へエクスポートします。

### to_pkcs8_der
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#to_pkcs8_der)

```rust
pub fn to_pkcs8_der(&self) -> CryptoResult<Zeroizing<Vec<u8>>>
```

PKCS#8 `PrivateKeyInfo` DER へエクスポートします（秘密鍵＋CRT 保持必須）。

### to_pkcs8_pem
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#to_pkcs8_pem)

```rust
pub fn to_pkcs8_pem(&self) -> CryptoResult<Zeroizing<String>>
```

PKCS#8 秘密鍵 PEM（`-----BEGIN PRIVATE KEY-----`）へエクスポートします。

### encrypt
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#encrypt)

```rust
pub fn encrypt(
    &self,
    plaintext: &[u8],
    padding: RsaEncryptionPadding,
) -> CryptoResult<Vec<u8>>
```

平文を [`RsaEncryptionPadding`](./types/RsaEncryptionPadding.md)（OAEP または PKCS#1 v1.5）で RSA 暗号化します。

### encrypt_oaep_with_seed
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#encrypt_oaep_with_seed)

```rust
pub fn encrypt_oaep_with_seed(
    &self,
    plaintext: &[u8],
    hash: RsaHashAlgorithm,
    label: &[u8],
    seed: &[u8],
) -> CryptoResult<Vec<u8>>
```

明示シード（`hash.output_size()` バイト）を指定して決定論的に RSA-OAEP 暗号化します（KAT・適合テスト用）。

### decrypt
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#decrypt)

```rust
pub fn decrypt(
    &self,
    ciphertext: &[u8],
    padding: RsaEncryptionPadding,
) -> CryptoResult<Vec<u8>>
```

暗号文を CRT＋ブラインディングおよび定数時間パディング検証で RSA 復号します。長さ不正・`c >= n`・パディング検証失敗はすべて単一の汎用エラー [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します（公開鍵のみのインスタンス時は `InvalidPrivateKey`）。

### sign_data
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#sign_data)

```rust
pub fn sign_data(
    &self,
    data: &[u8],
    hash_alg: RsaHashAlgorithm,
    padding: RsaSignaturePadding,
) -> CryptoResult<Vec<u8>>
```

データを `hash_alg` でハッシュ化し、Bellcore 公開指数再検証付きで RSA 署名を生成します。

### sign_hash
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#sign_hash)

```rust
pub fn sign_hash(
    &self,
    hash: &[u8],
    hash_alg: RsaHashAlgorithm,
    padding: RsaSignaturePadding,
) -> CryptoResult<Vec<u8>>
```

事前計算済みハッシュ値に対して RSA 署名を生成します。

### sign_pss_with_salt
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#sign_pss_with_salt)

```rust
pub fn sign_pss_with_salt(
    &self,
    data: &[u8],
    hash_alg: RsaHashAlgorithm,
    salt: &[u8],
) -> CryptoResult<Vec<u8>>
```

明示ソルトを指定して決定論的に RSA-PSS 署名（生データ入力）を生成します。

### sign_hash_pss_with_salt
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#sign_hash_pss_with_salt)

```rust
pub fn sign_hash_pss_with_salt(
    &self,
    hash: &[u8],
    hash_alg: RsaHashAlgorithm,
    salt: &[u8],
) -> CryptoResult<Vec<u8>>
```

明示ソルトを指定して決定論的に RSA-PSS 署名（事前計算ハッシュ入力）を生成します。

### verify_data
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#verify_data)

```rust
pub fn verify_data(
    &self,
    data: &[u8],
    signature: &[u8],
    hash_alg: RsaHashAlgorithm,
    padding: RsaSignaturePadding,
) -> CryptoResult<bool>
```

データをハッシュ化して RSA 署名を検証します。

### verify_hash
[コード例を見る](../../examples/System.Security.Cryptography/Rsa.md#verify_hash)

```rust
pub fn verify_hash(
    &self,
    hash: &[u8],
    signature: &[u8],
    hash_alg: RsaHashAlgorithm,
    padding: RsaSignaturePadding,
) -> CryptoResult<bool>
```

事前計算ハッシュに対する RSA 署名を検証します。`hash.len() != hash_alg.output_size()` の場合は `InvalidParameter` を返し、署名長異常や `s >= n`、署名不一致時は `Ok(false)` を返します。
