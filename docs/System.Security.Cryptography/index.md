[仕様トップ](../index.md) > System.Security.Cryptography ｜ [この名前空間のコード例一覧へ](../../examples/System.Security.Cryptography/index.md)

# System.Security.Cryptography

`dotrs::System::Security::Cryptography` は、外部クレート依存ゼロ・`#![no_std]` + `alloc` 環境で動作する Pure Safe Rust 暗号プリミティブ群を提供する名前空間です。OS の暗号論的擬似乱数生成器（CSPRNG）、自動ゼロ消去ラッパー、暗号学的ハッシュ（SHA-2 / SHA-3 / Keccak-256 / SHAKE / RIPEMD-160 / BLAKE2b）、HMAC / HKDF / PBKDF2 / Argon2id、AEAD 認証付き暗号（AES-GCM / ChaCha20-Poly1305）、定数時間ビットスライス AES-CBC、楕円曲線署名・鍵共有（NIST P-256 / `secp256k1` / Ed25519 / X25519）、PEM / ASN.1 DER 鍵入出力、Pure Safe Rust RSA（2048 / 3072 / 4096-bit）、および耐量子暗号 PQC（FIPS 203 `MLKem` / FIPS 204 `MLDsa` / FIPS 205 `SlhDsa`）を備えています。

* **必要な Cargo Feature：**
  * 基本暗号プリミティブ（`dotrs-crypto`）：`crypto`
  * RSA 一式（`dotrs-rsa`）：`rsa`（`crypto` を自動有効化）
  * 耐量子暗号一式（`dotrs-pqc`）：`pqc`（`crypto` を自動有効化）
  * これら 3 Feature はすべて `default` および非通信メタ Feature `offline` に包含され、OS 暗号・TLS ライブラリ（`ncrypt.dll` / `crypt32.dll` / `secur32.dll` / `libssl` / `libcrypto`）を一切リンクしません。
* **prelude 再公開：** `use dotrs::prelude::*;` により、`RandomNumberGenerator`, `Zeroizing`, `Sha256`, `Sha512`, `HmacSha256`, `HmacSha512`, `HkdfSha256`, `Aes128Gcm`, `Aes256Gcm`, `ChaCha20Poly1305`, `P256SigningKey`, `P256VerifyingKey`, `Ed25519SigningKey`, `Ed25519VerifyingKey`, `X25519SecretKey`, `X25519PublicKey`, `PrivateKey`, `PublicKey`, `CryptoError`, `CryptoResult` がインポートされます。v1.3 追加型（`Sha3_*`, `Keccak256`, `Shake*`, `HmacSha3_*`, `Blake2b`, `Argon2*`, `AesCbc`, `Rsa*`, `MLKem*`, `MLDsa*`, `SlhDsa*`, `PqcPreHashAlgorithm`）およびその他の型は `dotrs::System::Security::Cryptography::*` から明示的にインポートします。

## 収録型・機能一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [RandomNumberGenerator](./RandomNumberGenerator.md) | `dotrs::System::Security::Cryptography::RandomNumberGenerator` | `System.Security.Cryptography.RandomNumberGenerator` | `crypto` | OS の CSPRNG を用いた乱数バイト列・固定長配列・偏りなし範囲整数生成 |
| [Sha256](./Sha256.md) | `dotrs::System::Security::Cryptography::Sha256` | `System.Security.Cryptography.SHA256` | `crypto` | FIPS 180-4 準拠 SHA-256（ワンショットおよびストリーミングハッシュ計算） |
| [Sha384](./Sha384.md) | `dotrs::System::Security::Cryptography::Sha384` | `System.Security.Cryptography.SHA384` | `crypto` | FIPS 180-4 準拠 SHA-384（384-bit ダイジェスト計算） |
| [Sha512](./Sha512.md) | `dotrs::System::Security::Cryptography::Sha512` | `System.Security.Cryptography.SHA512` | `crypto` | FIPS 180-4 準拠 SHA-512（512-bit ダイジェスト計算） |
| [Sha1](./Sha1.md) | `dotrs::System::Security::Cryptography::Sha1` | `System.Security.Cryptography.SHA1` | `crypto` | FIPS 180-4 準拠 SHA-1（WebSocket / PBKDF2 等のレガシープロトコル互換限定） |
| [Ripemd160](./Ripemd160.md) | `dotrs::System::Security::Cryptography::Ripemd160` | なし（dotrs 独自拡張） | `crypto` | ISO/IEC 10118-3 準拠 RIPEMD-160（160-bit ダイジェスト計算） |
| [Sha3_256](./Sha3_256.md) | `dotrs::System::Security::Cryptography::Sha3_256` | `System.Security.Cryptography.SHA3_256` | `crypto` | FIPS 202 準拠 SHA3-256（rate = 136B、ドメイン分離 `0x06`） |
| [Sha3_384](./Sha3_384.md) | `dotrs::System::Security::Cryptography::Sha3_384` | `System.Security.Cryptography.SHA3_384` | `crypto` | FIPS 202 準拠 SHA3-384（rate = 104B、ドメイン分離 `0x06`） |
| [Sha3_512](./Sha3_512.md) | `dotrs::System::Security::Cryptography::Sha3_512` | `System.Security.Cryptography.SHA3_512` | `crypto` | FIPS 202 準拠 SHA3-512（rate = 72B、ドメイン分離 `0x06`） |
| [Keccak256](./Keccak256.md) | `dotrs::System::Security::Cryptography::Keccak256` | なし（dotrs 独自拡張） | `crypto` | Ethereum 互換 Keccak-256（rate = 136B、ドメイン分離 `0x01`） |
| [Shake128](./Shake128.md) | `dotrs::System::Security::Cryptography::Shake128` | `System.Security.Cryptography.Shake128` | `crypto` | FIPS 202 準拠 SHAKE128 XOF（rate = 168B、分割連続 `squeeze`） |
| [Shake256](./Shake256.md) | `dotrs::System::Security::Cryptography::Shake256` | `System.Security.Cryptography.Shake256` | `crypto` | FIPS 202 準拠 SHAKE256 XOF（rate = 136B、分割連続 `squeeze`） |
| [Blake2b](./Blake2b.md) | `dotrs::System::Security::Cryptography::Blake2b` | なし（dotrs 独自拡張） | `crypto` | RFC 7693 準拠 BLAKE2b（1..=64B 可変出力長・Keyed MAC・定数時間検証） |
| [Zeroizing](./Zeroizing.md) | `dotrs::System::Security::Cryptography::{Zeroizing, fixed_time_eq, zeroize_bytes}` | `CryptographicOperations` + RAII 独自拡張 | `crypto` | スコープ終了時の自動ゼロ消去ラッパー、定数時間バイト比較、DSE 抑止ゼロ化 |
| [Hmac](./Hmac.md) | `dotrs::System::Security::Cryptography::{HmacSha256, HmacSha384, HmacSha512, HmacSha1}` | `System.Security.Cryptography.HMACSHA*` | `crypto` | RFC 2104 / 4231 準拠 HMAC 計算および定数時間タグ検証 |
| [HmacSha3](./HmacSha3.md) | `dotrs::System::Security::Cryptography::{HmacSha3_256, HmacSha3_384, HmacSha3_512}` | `System.Security.Cryptography.HMACSHA3_*` | `crypto` | FIPS 202 スポンジ rate（136B / 104B / 72B）準拠 HMAC-SHA3 および定数時間検証 |
| [Hkdf](./Hkdf.md) | `dotrs::System::Security::Cryptography::{HkdfSha256, HkdfSha384, HkdfSha512}` | `System.Security.Cryptography.HKDF` | `crypto` | RFC 5869 準拠 HKDF（Extract / Expand / ワンショット鍵導出） |
| [Pbkdf2](./Pbkdf2.md) | `dotrs::System::Security::Cryptography::Pbkdf2` | `System.Security.Cryptography.Rfc2898DeriveBytes` | `crypto` | RFC 8018 準拠 PBKDF2-HMAC（SHA-256 / 384 / 512 / SHA-1 互換）鍵導出 |
| [Argon2id](./Argon2id.md) | `dotrs::System::Security::Cryptography::Argon2id` | なし（dotrs 独自拡張） | `crypto` | RFC 9106 準拠 Argon2id（PHC エンコード・定数時間照合・確保前クォータ防御） |
| [AesGcm](./AesGcm.md) | `dotrs::System::Security::Cryptography::{Aes128Gcm, Aes256Gcm}` | `System.Security.Cryptography.AesGcm` | `crypto` | 定数時間ビットスライス AES-128-GCM / AES-256-GCM 認証付き暗号（AEAD） |
| [AesCbc](./AesCbc.md) | `dotrs::System::Security::Cryptography::AesCbc` | `System.Security.Cryptography.Aes` (CBC) | `crypto` | 定数時間ビットスライス AES-128/192/256-CBC（定数時間パディング検証・NoPadding） |
| [ChaCha20Poly1305](./ChaCha20Poly1305.md) | `dotrs::System::Security::Cryptography::ChaCha20Poly1305` | `System.Security.Cryptography.ChaCha20Poly1305` | `crypto` | RFC 8439 準拠定数時間 ChaCha20-Poly1305 認証付き暗号（AEAD） |
| [P256SigningKey](./P256SigningKey.md) | `dotrs::System::Security::Cryptography::{P256SigningKey, p256_ecdh}` | `System.Security.Cryptography.ECDsa` / `ECDiffieHellman` | `crypto` | NIST P-256 秘密鍵、RFC 6979 ECDSA 署名、ECDH 鍵共有、PKCS#8 / SEC1 入出力 |
| [Secp256k1SigningKey](./Secp256k1SigningKey.md) | `dotrs::System::Security::Cryptography::{Secp256k1SigningKey, secp256k1_ecdh}` | `System.Security.Cryptography.ECDsa` 相当（独自曲線対応） | `crypto` | `secp256k1` 秘密鍵、RFC 6979 + BIP-62 Low-S ECDSA 署名、ECDH 鍵共有、PKCS#8 / SEC1 入出力 |
| [Ed25519SigningKey](./Ed25519SigningKey.md) | `dotrs::System::Security::Cryptography::Ed25519SigningKey` | なし（dotrs 独自拡張 / RFC 8032） | `crypto` | RFC 8032 準拠 Ed25519 秘密鍵・決定論的署名および PKCS#8 入出力 |
| [X25519SecretKey](./X25519SecretKey.md) | `dotrs::System::Security::Cryptography::{X25519SecretKey, x25519_diffie_hellman}` | なし（dotrs 独自拡張 / RFC 7748） | `crypto` | RFC 7748 準拠 X25519 秘密鍵・ECDH 鍵共有および PKCS#8 入出力 |
| [PrivateKey](./PrivateKey.md) | `dotrs::System::Security::Cryptography::{PrivateKey, decode_pem_secret, encode_pem_secret}` | `AsymmetricAlgorithm`（PKCS#8 / SEC1） | `crypto` | 楕円曲線 4 種統一秘密鍵列挙型と PKCS#8 / SEC1 PEM・DER 自動判別入出力 |
| [PublicKey](./PublicKey.md) | `dotrs::System::Security::Cryptography::{PublicKey, decode_pem, encode_pem}` | `AsymmetricAlgorithm`（SPKI） | `crypto` | 楕円曲線 4 種統一公開鍵列挙型と SPKI PEM・DER 自動判別入出力 |
| [Rsa](./Rsa.md) | `dotrs::System::Security::Cryptography::Rsa` | `System.Security.Cryptography.RSA` | `rsa` | 2048/3072/4096-bit 定数時間 RSA（CRT＋ブラインディング・OAEP/PKCS#1/PSS・DER/PEM） |
| [MLKem](./MLKem.md) | `dotrs::System::Security::Cryptography::MLKem` | `System.Security.Cryptography.MLKem` | `pqc` | FIPS 203 ML-KEM（512 / 768 / 1024・暗黙拒否・RFC 9881/9935 DER/PEM） |
| [MLDsa](./MLDsa.md) | `dotrs::System::Security::Cryptography::MLDsa` | `System.Security.Cryptography.MLDsa` | `pqc` | FIPS 204 ML-DSA（44 / 65 / 87・Pure/Context/`mu`/PreHash・RFC 9881 DER/PEM） |
| [SlhDsa](./SlhDsa.md) | `dotrs::System::Security::Cryptography::SlhDsa` | `System.Security.Cryptography.SlhDsa` | `pqc` | FIPS 205 SLH-DSA（全 12 セット・Pure/Context/PreHash・RFC 9909 DER/PEM） |

> [!NOTE]
> **補助型・詳細型について**
> 各アルゴリズムに対応する検証鍵・公開鍵・署名型（`P256VerifyingKey`, `Secp256k1VerifyingKey`, `Ed25519VerifyingKey`, `X25519PublicKey`, `P256Signature`, `Secp256k1Signature`, `Ed25519Signature`）、Argon2id 設定型（`Argon2Params`, `Argon2Quota`）、RSA 設定・パラメータ型（`RsaParameters`, `RsaHashAlgorithm`, `RsaEncryptionPadding`, `RsaSignaturePadding`）、PQC パラメータ・プリハッシュ識別型（`MLKemAlgorithm`, `MLDsaAlgorithm`, `SlhDsaAlgorithm`, `PqcPreHashAlgorithm`）、および共通エラー型・トレイト（`CryptoError`, `CryptoErrorKind`, `CryptoResult`, `Zeroize`, `KeyAlgorithm`）は、それぞれの主役型ページから詳細仕様ページ（`types/`）へリンクされています。
