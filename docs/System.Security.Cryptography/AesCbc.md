[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > AesCbc ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/AesCbc.md)

# AesCbc

NIST FIPS 197 / SP 800-38A 準拠の定数時間ビットスライス AES（128 / 192 / 256-bit）CBC モード暗号化・復号実装です。S-Box テーブル参照を一切使わず、2 ブロック並列復号および早期分岐ゼロの定数時間パディング検証（`constant_time_unpad`）を備えています。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Security.Cryptography.Aes`（`EncryptCbc` / `DecryptCbc`）
* **必要な Cargo Feature：** `crypto`
* **導出・実装トレイト：** `Clone`, `core::fmt::Debug`, `Drop`

> [!NOTE]
> **セキュリティ・`.NET 11` との相違点**
> * **定数時間ビットスライス実装とパディングサイドチャネル攻撃耐性：** AES 順・逆変換はテーブルルックアップを一切排除したビットスライスで実行されます。PKCS#7 パディング解除は秘密値に依存する早期分岐を行わない全 16 バイト定数時間ビットマスク走査を行い、検証失敗時は復号バッファ全体をゼロ消去してから [`CryptoErrorKind::InvalidParameter`](./types/CryptoError.md) を返します。
> * **鍵長 128 / 192 / 256-bit 全対応：** 固定長構築（`new_128` / `new_192` / `new_256`）およびスライス検証構築（`from_key_slice` / `create`）の双方を提供します。
> * **既定モードは PKCS#7：** `encrypt` / `decrypt` は PKCS#7 パディング付き（`encrypt_pkcs7` / `decrypt_pkcs7` と等価）です。NoPadding 版（`*_no_padding` / `*_no_padding_in_place`）は空入力（0 バイト）も許容します。
> * **注意（認証付き暗号の推奨）：** CBC 単体は改ざん検知機能を持ちません。新規プロトコルやネットワーク通信には [`Aes128Gcm` / `Aes256Gcm`](./AesGcm.md) または [`ChaCha20Poly1305`](./ChaCha20Poly1305.md) を優先してください。
> * **秘密保護：** `Drop` 時に全ラウンド鍵をゼロ消去し、`Debug` 出力は常に `"AesCbc([REDACTED])"` とします。

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `BLOCK_SIZE` | `usize` | `16` — AES ブロックサイズ（バイト単位） |
| `IV_SIZE` | `usize` | `16` — IV（初期化ベクトル）サイズ（バイト単位） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new_128` | `Aes.Create()` (128-bit) | `Self` | 16 バイト鍵（AES-128-CBC）で生成します | [例](../../examples/System.Security.Cryptography/AesCbc.md#new_128) |
| `new_192` | `Aes.Create()` (192-bit) | `Self` | 24 バイト鍵（AES-192-CBC）で生成します | [例](../../examples/System.Security.Cryptography/AesCbc.md#new_192) |
| `new_256` | `Aes.Create()` (256-bit) | `Self` | 32 バイト鍵（AES-256-CBC）で生成します | [例](../../examples/System.Security.Cryptography/AesCbc.md#new_256) |
| `from_key_slice` | `Aes.Key = ...` | [`CryptoResult<Self>`](./types/CryptoError.md) | 鍵長（16 / 24 / 32B）を検証して生成します | [例](../../examples/System.Security.Cryptography/AesCbc.md#from_key_slice) |
| `create` | `Aes.Key = ...` | [`CryptoResult<Self>`](./types/CryptoError.md) | `from_key_slice` のエイリアスです | [例](../../examples/System.Security.Cryptography/AesCbc.md#create) |
| `generate_iv` | `Aes.GenerateIV()` | [`CryptoResult<[u8; 16]>`](./types/CryptoError.md) | OS CSPRNG で 16 バイト IV を生成します | [例](../../examples/System.Security.Cryptography/AesCbc.md#generate_iv) |
| `key_size` | `Aes.KeySize / 8` | `usize` | 保持している鍵長（16 / 24 / 32B）を返します（`const fn`） | [例](../../examples/System.Security.Cryptography/AesCbc.md#key_size) |
| `encrypt` | `Aes.EncryptCbc(..., PKCS7)` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | PKCS#7 パディング付きで暗号化します | [例](../../examples/System.Security.Cryptography/AesCbc.md#encrypt) |
| `decrypt` | `Aes.DecryptCbc(..., PKCS7)` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 定数時間パディング検証付きで復号します | [例](../../examples/System.Security.Cryptography/AesCbc.md#decrypt) |
| `encrypt_pkcs7` | `Aes.EncryptCbc(..., PKCS7)` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | PKCS#7 パディング付きで暗号化します | [例](../../examples/System.Security.Cryptography/AesCbc.md#encrypt_pkcs7) |
| `decrypt_pkcs7` | `Aes.DecryptCbc(..., PKCS7)` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 定数時間パディング検証付きで復号します | [例](../../examples/System.Security.Cryptography/AesCbc.md#decrypt_pkcs7) |
| `encrypt_no_padding` | `Aes.EncryptCbc(..., None)` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | NoPadding で暗号化します（空入力可） | [例](../../examples/System.Security.Cryptography/AesCbc.md#encrypt_no_padding) |
| `encrypt_no_padding_in_place` | `Aes.EncryptCbc` (in-place) | [`CryptoResult<()>`](./types/CryptoError.md) | NoPadding でインプレース暗号化します | [例](../../examples/System.Security.Cryptography/AesCbc.md#encrypt_no_padding_in_place) |
| `decrypt_no_padding` | `Aes.DecryptCbc(..., None)` | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | NoPadding で復号します（空入力可） | [例](../../examples/System.Security.Cryptography/AesCbc.md#decrypt_no_padding) |
| `decrypt_no_padding_in_place` | `Aes.DecryptCbc` (in-place) | [`CryptoResult<()>`](./types/CryptoError.md) | NoPadding でインプレース復号します | [例](../../examples/System.Security.Cryptography/AesCbc.md#decrypt_no_padding_in_place) |
| `encrypt_cbc_pkcs7` | `Aes.EncryptCbc`（静的版） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | ワンショット PKCS#7 暗号化を行います | [例](../../examples/System.Security.Cryptography/AesCbc.md#encrypt_cbc_pkcs7) |
| `decrypt_cbc_pkcs7` | `Aes.DecryptCbc`（静的版） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | ワンショット PKCS#7 復号を行います | [例](../../examples/System.Security.Cryptography/AesCbc.md#decrypt_cbc_pkcs7) |
| `encrypt_cbc_no_padding` | `Aes.EncryptCbc`（静的版） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | ワンショット NoPadding 暗号化を行います | [例](../../examples/System.Security.Cryptography/AesCbc.md#encrypt_cbc_no_padding) |
| `decrypt_cbc_no_padding` | `Aes.DecryptCbc`（静的版） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | ワンショット NoPadding 復号を行います | [例](../../examples/System.Security.Cryptography/AesCbc.md#decrypt_cbc_no_padding) |

## メソッド詳細

### new_128
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#new_128)

```rust
pub fn new_128(key: &[u8; 16]) -> Self
```

16 バイト鍵（AES-128-CBC）でインスタンスを生成します。

### new_192
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#new_192)

```rust
pub fn new_192(key: &[u8; 24]) -> Self
```

24 バイト鍵（AES-192-CBC）でインスタンスを生成します。

### new_256
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#new_256)

```rust
pub fn new_256(key: &[u8; 32]) -> Self
```

32 バイト鍵（AES-256-CBC）でインスタンスを生成します。

### from_key_slice
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#from_key_slice)

```rust
pub fn from_key_slice(key: &[u8]) -> CryptoResult<Self>
```

鍵長（16 / 24 / 32 バイト）を検証して `AesCbc` を生成します。

* **エラー条件：** それ以外の鍵長は [`CryptoErrorKind::InvalidKeyLength`](./types/CryptoError.md) を返します。

### create
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#create)

```rust
pub fn create(key: &[u8]) -> CryptoResult<Self>
```

`from_key_slice` のエイリアスです。

### generate_iv
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#generate_iv)

```rust
pub fn generate_iv() -> CryptoResult<[u8; 16]>
```

OS の CSPRNG を用いて 16 バイトのランダム IV を生成します。

### key_size
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#key_size)

```rust
pub const fn key_size(&self) -> usize
```

保持している鍵長（`16` / `24` / `32` バイト）を返します。

### encrypt
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#encrypt)

```rust
pub fn encrypt(&self, iv: &[u8], plaintext: &[u8]) -> CryptoResult<Vec<u8>>
```

PKCS#7 パディング付きで AES-CBC 暗号化します（`encrypt_pkcs7` 委譲）。

### decrypt
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#decrypt)

```rust
pub fn decrypt(&self, iv: &[u8], ciphertext: &[u8]) -> CryptoResult<Vec<u8>>
```

定数時間 PKCS#7 パディング検証付きで AES-CBC 復号します（`decrypt_pkcs7` 委譲）。

### encrypt_pkcs7
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#encrypt_pkcs7)

```rust
pub fn encrypt_pkcs7(&self, iv: &[u8], plaintext: &[u8]) -> CryptoResult<Vec<u8>>
```

PKCS#7 パディングを付加して AES-CBC 暗号化します。

* **エラー条件：** IV 長が 16 バイトでない場合は [`CryptoErrorKind::InvalidNonceLength`](./types/CryptoError.md) を返します。

### decrypt_pkcs7
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#decrypt_pkcs7)

```rust
pub fn decrypt_pkcs7(&self, iv: &[u8], ciphertext: &[u8]) -> CryptoResult<Vec<u8>>
```

AES-CBC 復号後に定数時間パディング検証（constant-time unpadding）を実行して PKCS#7 パディングを除去します。検証失敗時は復号バッファ全体をゼロ消去します。

* **エラー条件：**
  * IV 長が 16 バイトでない場合：[`CryptoErrorKind::InvalidNonceLength`](./types/CryptoError.md)
  * 空入力・非 16 バイト倍数・パディング検証失敗：[`CryptoErrorKind::InvalidParameter`](./types/CryptoError.md)

### encrypt_no_padding
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#encrypt_no_padding)

```rust
pub fn encrypt_no_padding(&self, iv: &[u8], plaintext: &[u8]) -> CryptoResult<Vec<u8>>
```

パディングなしで AES-CBC 暗号化します。空入力（0 バイト）は空出力を返します。

### encrypt_no_padding_in_place
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#encrypt_no_padding_in_place)

```rust
pub fn encrypt_no_padding_in_place(&self, iv: &[u8], buffer: &mut [u8]) -> CryptoResult<()>
```

パディングなしでインプレース暗号化します。`buffer.len()` は 16 バイト倍数である必要があります。

### decrypt_no_padding
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#decrypt_no_padding)

```rust
pub fn decrypt_no_padding(&self, iv: &[u8], ciphertext: &[u8]) -> CryptoResult<Vec<u8>>
```

パディングなしで AES-CBC 復号します。空入力（0 バイト）は空出力を返します。

### decrypt_no_padding_in_place
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#decrypt_no_padding_in_place)

```rust
pub fn decrypt_no_padding_in_place(&self, iv: &[u8], buffer: &mut [u8]) -> CryptoResult<()>
```

パディングなしでインプレース復号します。`buffer.len()` は 16 バイト倍数である必要があります。

### encrypt_cbc_pkcs7
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#encrypt_cbc_pkcs7)

```rust
pub fn encrypt_cbc_pkcs7(key: &[u8], iv: &[u8], plaintext: &[u8]) -> CryptoResult<Vec<u8>>
```

ワンショットで PKCS#7 パディング付き AES-CBC 暗号化を行います。

### decrypt_cbc_pkcs7
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#decrypt_cbc_pkcs7)

```rust
pub fn decrypt_cbc_pkcs7(key: &[u8], iv: &[u8], ciphertext: &[u8]) -> CryptoResult<Vec<u8>>
```

ワンショットで定数時間パディング検証付き AES-CBC 復号を行います。

### encrypt_cbc_no_padding
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#encrypt_cbc_no_padding)

```rust
pub fn encrypt_cbc_no_padding(key: &[u8], iv: &[u8], plaintext: &[u8]) -> CryptoResult<Vec<u8>>
```

ワンショットで NoPadding AES-CBC 暗号化を行います。

### decrypt_cbc_no_padding
[コード例を見る](../../examples/System.Security.Cryptography/AesCbc.md#decrypt_cbc_no_padding)

```rust
pub fn decrypt_cbc_no_padding(key: &[u8], iv: &[u8], ciphertext: &[u8]) -> CryptoResult<Vec<u8>>
```

ワンショットで NoPadding AES-CBC 復号を行います。
