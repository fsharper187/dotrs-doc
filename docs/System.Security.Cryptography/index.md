[仕様トップ](../index.md) > System.Security.Cryptography ｜ [この名前空間のコード例一覧へ](../../examples/System.Security.Cryptography/index.md)

# System.Security.Cryptography

`dotrs::System::Security::Cryptography` は、外部クレート依存ゼロ・`#![no_std]` + `alloc` 環境で動作する Pure Safe Rust 暗号プリミティブ群を提供する名前空間です。OS の暗号論的擬似乱数生成器（CSPRNG）、自動ゼロ消去ラッパー、暗号学的ハッシュ、HMAC / HKDF / PBKDF2、AEAD 認証付き暗号（AES-GCM / ChaCha20-Poly1305）、楕円曲線署名・鍵共有（NIST P-256 / `secp256k1` / Ed25519 / X25519）、および PEM / ASN.1 DER 鍵入出力を備えています。

* **必要な Cargo Feature：** `crypto`（すべての型・関数・定数は `feature = "crypto"` 有効時のみ提供されます）
* **prelude 再公開：** `use dotrs::prelude::*;` により、`RandomNumberGenerator`, `Zeroizing`, `Sha256`, `Sha512`, `HmacSha256`, `HmacSha512`, `HkdfSha256`, `Aes128Gcm`, `Aes256Gcm`, `ChaCha20Poly1305`, `P256SigningKey`, `P256VerifyingKey`, `Ed25519SigningKey`, `Ed25519VerifyingKey`, `X25519SecretKey`, `X25519PublicKey`, `PrivateKey`, `PublicKey`, `CryptoError`, `CryptoResult` がインポートされます。その他の型（`Sha384`, `Sha1`, `Ripemd160`, `HmacSha384`, `HmacSha1`, `HkdfSha384`, `HkdfSha512`, `Pbkdf2`, `Secp256k1SigningKey` 群、署名型、`*_ecdh` 関数群等）は `dotrs::System::Security::Cryptography::*` から明示的にインポートします。

## 収録型・機能一覧

| 主役型 / 機能 | Rust パス | 対応する .NET 11 型 | 必要な Feature | 概要 |
| :--- | :--- | :--- | :--- | :--- |
| [RandomNumberGenerator](./RandomNumberGenerator.md) | `dotrs::System::Security::Cryptography::RandomNumberGenerator` | `System.Security.Cryptography.RandomNumberGenerator` | `crypto` | OS の CSPRNG を用いた乱数バイト列・固定長配列・偏りなし範囲整数生成 |
| [Sha256](./Sha256.md) | `dotrs::System::Security::Cryptography::Sha256` | `System.Security.Cryptography.SHA256` | `crypto` | FIPS 180-4 準拠 SHA-256（ワンショットおよびストリーミングハッシュ計算） |
| [Sha384](./Sha384.md) | `dotrs::System::Security::Cryptography::Sha384` | `System.Security.Cryptography.SHA384` | `crypto` | FIPS 180-4 準拠 SHA-384（384-bit ダイジェスト計算） |
| [Sha512](./Sha512.md) | `dotrs::System::Security::Cryptography::Sha512` | `System.Security.Cryptography.SHA512` | `crypto` | FIPS 180-4 準拠 SHA-512（512-bit ダイジェスト計算） |
| [Sha1](./Sha1.md) | `dotrs::System::Security::Cryptography::Sha1` | `System.Security.Cryptography.SHA1` | `crypto` | FIPS 180-4 準拠 SHA-1（WebSocket / PBKDF2 等のレガシープロトコル互換限定） |
| [Ripemd160](./Ripemd160.md) | `dotrs::System::Security::Cryptography::Ripemd160` | なし（dotrs 独自拡張） | `crypto` | ISO/IEC 10118-3 準拠 RIPEMD-160（160-bit ダイジェスト計算） |
| [Zeroizing](./Zeroizing.md) | `dotrs::System::Security::Cryptography::{Zeroizing, fixed_time_eq, zeroize_bytes}` | `CryptographicOperations` + RAII 独自拡張 | `crypto` | スコープ終了時の自動ゼロ消去ラッパー、定数時間バイト比較、DSE 抑止ゼロ化 |
| [Hmac](./Hmac.md) | `dotrs::System::Security::Cryptography::{HmacSha256, HmacSha384, HmacSha512, HmacSha1}` | `System.Security.Cryptography.HMACSHA*` | `crypto` | RFC 2104 / 4231 準拠 HMAC 計算および定数時間タグ検証 |
| [Hkdf](./Hkdf.md) | `dotrs::System::Security::Cryptography::{HkdfSha256, HkdfSha384, HkdfSha512}` | `System.Security.Cryptography.HKDF` | `crypto` | RFC 5869 準拠 HKDF（Extract / Expand / ワンショット鍵導出） |
| [Pbkdf2](./Pbkdf2.md) | `dotrs::System::Security::Cryptography::Pbkdf2` | `System.Security.Cryptography.Rfc2898DeriveBytes` | `crypto` | RFC 8018 準拠 PBKDF2-HMAC（SHA-256 / 384 / 512 / SHA-1 互換）鍵導出 |
| [AesGcm](./AesGcm.md) | `dotrs::System::Security::Cryptography::{Aes128Gcm, Aes256Gcm}` | `System.Security.Cryptography.AesGcm` | `crypto` | 定数時間ビットスライス AES-128-GCM / AES-256-GCM 認証付き暗号（AEAD） |
| [ChaCha20Poly1305](./ChaCha20Poly1305.md) | `dotrs::System::Security::Cryptography::ChaCha20Poly1305` | `System.Security.Cryptography.ChaCha20Poly1305` | `crypto` | RFC 8439 準拠定数時間 ChaCha20-Poly1305 認証付き暗号（AEAD） |
| [P256SigningKey](./P256SigningKey.md) | `dotrs::System::Security::Cryptography::{P256SigningKey, p256_ecdh}` | `System.Security.Cryptography.ECDsa` / `ECDiffieHellman` | `crypto` | NIST P-256 秘密鍵、RFC 6979 ECDSA 署名、ECDH 鍵共有、PKCS#8 / SEC1 入出力 |
| [Secp256k1SigningKey](./Secp256k1SigningKey.md) | `dotrs::System::Security::Cryptography::{Secp256k1SigningKey, secp256k1_ecdh}` | `System.Security.Cryptography.ECDsa` 相当（独自曲線対応） | `crypto` | `secp256k1` 秘密鍵、RFC 6979 + BIP-62 Low-S ECDSA 署名、ECDH 鍵共有、PKCS#8 / SEC1 入出力 |
| [Ed25519SigningKey](./Ed25519SigningKey.md) | `dotrs::System::Security::Cryptography::Ed25519SigningKey` | なし（dotrs 独自拡張 / RFC 8032） | `crypto` | RFC 8032 準拠 Ed25519 秘密鍵・決定論的署名および PKCS#8 入出力 |
| [X25519SecretKey](./X25519SecretKey.md) | `dotrs::System::Security::Cryptography::{X25519SecretKey, x25519_diffie_hellman}` | なし（dotrs 独自拡張 / RFC 7748） | `crypto` | RFC 7748 準拠 X25519 秘密鍵・ECDH 鍵共有および PKCS#8 入出力 |
| [PrivateKey](./PrivateKey.md) | `dotrs::System::Security::Cryptography::{PrivateKey, decode_pem_secret, encode_pem_secret}` | `AsymmetricAlgorithm`（PKCS#8 / SEC1） | `crypto` | アルゴリズム統一型の秘密鍵列挙型と PKCS#8 / SEC1 PEM・DER 自動判別入出力 |
| [PublicKey](./PublicKey.md) | `dotrs::System::Security::Cryptography::{PublicKey, decode_pem, encode_pem}` | `AsymmetricAlgorithm`（SPKI） | `crypto` | アルゴリズム統一型の公開鍵列挙型と SPKI PEM・DER 自動判別入出力 |

> [!NOTE]
> **補助型・詳細型について**
> 各アルゴリズムに対応する検証鍵・公開鍵（`P256VerifyingKey`, `Secp256k1VerifyingKey`, `Ed25519VerifyingKey`, `X25519PublicKey`）、署名型（`P256Signature`, `Secp256k1Signature`, `Ed25519Signature`）、および共通エラー型・トレイト（`CryptoError`, `CryptoErrorKind`, `CryptoResult`, `Zeroize`, `KeyAlgorithm`）は、それぞれの主役型ページから詳細仕様ページへリンクされています。
