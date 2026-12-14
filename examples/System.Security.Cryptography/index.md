[サンプル集トップ](../index.md) > System.Security.Cryptography ｜ [仕様リファレンスへ戻る](../../docs/System.Security.Cryptography/index.md)

# System.Security.Cryptography コード例一覧

`dotrs::System::Security::Cryptography` 名前空間（`feature = "crypto"`）の主役 18 機能および関連補助型に対応するコンパイル可能な Panic-Free コード例ページ一覧です。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `RandomNumberGenerator` | [RandomNumberGenerator](./RandomNumberGenerator.md) | [仕様](../../docs/System.Security.Cryptography/RandomNumberGenerator.md) | 乱数スライス充填、固定長配列生成、偏りなし範囲乱数 |
| `Sha256` | [Sha256](./Sha256.md) | [仕様](../../docs/System.Security.Cryptography/Sha256.md) | ワンショット `hash`、分割 `update`、`finalize_reset`、状態複製 |
| `Sha384` | [Sha384](./Sha384.md) | [仕様](../../docs/System.Security.Cryptography/Sha384.md) | 48 バイト SHA-384 ダイジェスト計算・再利用 |
| `Sha512` | [Sha512](./Sha512.md) | [仕様](../../docs/System.Security.Cryptography/Sha512.md) | 64 バイト SHA-512 ダイジェスト計算・再利用 |
| `Sha1` | [Sha1](./Sha1.md) | [仕様](../../docs/System.Security.Cryptography/Sha1.md) | レガシープロトコル互換用途の 20 バイト SHA-1 計算 |
| `Ripemd160` | [Ripemd160](./Ripemd160.md) | [仕様](../../docs/System.Security.Cryptography/Ripemd160.md) | 20 バイト RIPEMD-160 計算および `HASH160` パターン |
| `Zeroizing` / `fixed_time_eq` / `zeroize_bytes` | [Zeroizing](./Zeroizing.md) | [仕様](../../docs/System.Security.Cryptography/Zeroizing.md) | RAII 自動消去ラッパー、定数時間比較、強制ゼロ化 |
| `HmacSha256` / `384` / `512` / `1` | [Hmac](./Hmac.md) | [仕様](../../docs/System.Security.Cryptography/Hmac.md) | ワンショット MAC、ストリーミング更新、定数時間タグ検証 |
| `HkdfSha256` / `384` / `512` | [Hkdf](./Hkdf.md) | [仕様](../../docs/System.Security.Cryptography/Hkdf.md) | Extract / Expand 分離利用と固定長鍵一括導出 |
| `Pbkdf2` | [Pbkdf2](./Pbkdf2.md) | [仕様](../../docs/System.Security.Cryptography/Pbkdf2.md) | パスワードからのストレッチング鍵導出（SHA-256/384/512/1） |
| `Aes128Gcm` / `Aes256Gcm` | [AesGcm](./AesGcm.md) | [仕様](../../docs/System.Security.Cryptography/AesGcm.md) | ランダム鍵/ナンス生成、インプレース AEAD、連結形式 AEAD |
| `ChaCha20Poly1305` | [ChaCha20Poly1305](./ChaCha20Poly1305.md) | [仕様](../../docs/System.Security.Cryptography/ChaCha20Poly1305.md) | ChaCha20-Poly1305 暗号化・認証タグ検証・改ざん時ゼロ化 |
| `P256SigningKey` / `p256_ecdh` | [P256SigningKey](./P256SigningKey.md) | [仕様](../../docs/System.Security.Cryptography/P256SigningKey.md) | P-256 鍵生成、RFC 6979 署名、ECDH 鍵共有、PKCS#8 / SEC1 変換 |
| `Secp256k1SigningKey` / `secp256k1_ecdh` | [Secp256k1SigningKey](./Secp256k1SigningKey.md) | [仕様](../../docs/System.Security.Cryptography/Secp256k1SigningKey.md) | `secp256k1` 鍵生成、BIP-62 Low-S 署名、ECDH、PKCS#8 / SEC1 変換 |
| `Ed25519SigningKey` | [Ed25519SigningKey](./Ed25519SigningKey.md) | [仕様](../../docs/System.Security.Cryptography/Ed25519SigningKey.md) | Ed25519 鍵生成・署名・検証・PKCS#8 入出力 |
| `X25519SecretKey` / `x25519_diffie_hellman` | [X25519SecretKey](./X25519SecretKey.md) | [仕様](../../docs/System.Security.Cryptography/X25519SecretKey.md) | X25519 鍵生成・クランプ処理・ECDH 鍵共有・PKCS#8 入出力 |
| `PrivateKey` / `decode_pem_secret` / `encode_pem_secret` | [PrivateKey](./PrivateKey.md) | [仕様](../../docs/System.Security.Cryptography/PrivateKey.md) | 統一秘密鍵列挙型による PKCS#8 / SEC1 PEM・DER 読み書き |
| `PublicKey` / `decode_pem` / `encode_pem` | [PublicKey](./PublicKey.md) | [仕様](../../docs/System.Security.Cryptography/PublicKey.md) | 統一公開鍵列挙型による SPKI PEM・DER 読み書き |

## 主な補助型のコード例

* [`CryptoError` / `CryptoErrorKind` / `CryptoResult`](./types/CryptoError.md) — エラー種別分岐と静的メッセージ取得
* [`Zeroize`](./types/Zeroize.md) — 各種コンテナおよび独自構造体でのゼロ消去実装
* [`P256VerifyingKey`](./types/P256VerifyingKey.md) — NIST P-256 公開鍵の SEC1 / SPKI 入出力と ECDSA 署名検証
* [`P256Signature`](./types/P256Signature.md) — NIST P-256 署名の 64B / DER 変換と Low-S 検査・正規化
* [`Secp256k1VerifyingKey`](./types/Secp256k1VerifyingKey.md) — `secp256k1` 公開鍵の SEC1 / SPKI 入出力と BIP-62 Low-S 厳格検証
* [`Secp256k1Signature`](./types/Secp256k1Signature.md) — `secp256k1` 署名の 64B / DER 変換と Low-S 検査・正規化
