[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > ChaCha20Poly1305 ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md)

# ChaCha20Poly1305

RFC 8439 準拠の ChaCha20-Poly1305 認証付き暗号（AEAD）です。ARX（Add-Rotate-XOR）演算および 5 × 26-bit リムによる Poly1305 整数演算のみで構成され、ハードウェア AES 命令が存在しない環境でも高速かつキャッシュタイミング攻撃に対して本質的に安全な定数時間動作を実現します。復号時の認証タグ検証に失敗した場合は呼び出し元バッファ全体をゼロ消去し、ドロップ時にも内部の鍵配列を自動ゼロクリアします。

* **名前空間：** `dotrs::System::Security::Cryptography::ChaCha20Poly1305`（`dotrs::prelude::ChaCha20Poly1305` でも再公開）
* **対応する .NET 11 型：** `System.Security.Cryptography.ChaCha20Poly1305`
* **必要な Cargo Feature：** `crypto`

```rust
pub struct ChaCha20Poly1305 { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **連結形式（`encrypt` / `decrypt`）と分離タグ形式（`*_in_place_detached`）の双方を提供：** .NET の `ChaCha20Poly1305` は分離された暗号文バッファ・タグバッファを要求する `Encrypt` / `Decrypt` のみを提供しますが、`dotrs` ではインプレース暗号化/復号に加えて `ciphertext || tag` を 1 本の `Vec<u8>` で扱う高レベルメソッドも提供しています。
> * **固定長キー・ナンス・タグ型による安全性：** 鍵長（32 バイト）・ナンス長（12 バイト）・タグ長（16 バイト）を固定長配列参照 `&[u8; 32]` / `&[u8; 12]` / `&[u8; 16]` で受け取る設計とし、不正な長さの混入をコンパイル時に防止します（任意長スライス鍵には [`from_key_slice`](#from_key_slice) を用意しています）。
> * **CSPRNG 鍵・ナンス生成の標準搭載：** `create_random` / `generate_key` / `generate_nonce` により、OS の暗号論的乱数生成器を直接利用して鍵やナンスを安全に払い出せます。
> * **検証失敗時のバッファゼロ化と `Debug` 秘匿：** `decrypt_in_place_detached` で認証タグ検証に失敗すると、呼び出し元の `buffer` 全体を `0x00` でゼロクリアしてから [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します。`Debug` 出力は常に `"ChaCha20Poly1305([REDACTED])"` です。

---

## 定数一覧

| 定数 | 型 | 値 | 説明 |
| :--- | :--- | :--- | :--- |
| `ChaCha20Poly1305::KEY_SIZE` | `usize` | `32` | 暗号鍵のサイズ（32 バイト / 256 ビット） |
| `ChaCha20Poly1305::NONCE_SIZE` | `usize` | `12` | ナンスのサイズ（12 バイト / 96 ビット） |
| `ChaCha20Poly1305::TAG_SIZE` | `usize` | `16` | Poly1305 認証タグのサイズ（16 バイト / 128 ビット） |

---

## 実装トレイト一覧

* `Clone` — 32-bit ワード配列化された鍵状態を複製します。
* `core::fmt::Debug` — `"ChaCha20Poly1305([REDACTED])"` を出力します。
* `Drop` — インスタンス破棄時に内部の鍵ワード配列 `[u32; 8]` をゼロ消去します。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `ChaCha20Poly1305::new` | `new ChaCha20Poly1305(byte[32])` | `ChaCha20Poly1305` | 32 バイト固定長鍵からインスタンスを生成します | [例](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#new) |
| `ChaCha20Poly1305::from_key_slice` | `new ChaCha20Poly1305(ReadOnlySpan<byte>)` | [`CryptoResult<Self>`](./types/CryptoError.md) | 任意長スライスから長さを検証して生成します | [例](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#from_key_slice) |
| `ChaCha20Poly1305::create_random` | 独自拡張 | [`CryptoResult<Self>`](./types/CryptoError.md) | OS 乱数で新しいランダム鍵のインスタンスを生成します | [例](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#create_random) |
| `ChaCha20Poly1305::generate_key` | 独自拡張 | [`CryptoResult<Zeroizing<[u8; 32]>>`](./Zeroizing.md) | OS 乱数で 32 バイトの新しい暗号鍵を生成します | [例](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#generate_key) |
| `ChaCha20Poly1305::generate_nonce` | 独自拡張 | [`CryptoResult<[u8; 12]>`](./types/CryptoError.md) | OS 乱数で 12 バイトの新しいナンスを生成します | [例](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#generate_nonce) |
| `encrypt_in_place_detached` | `ChaCha20Poly1305.Encrypt` | [`CryptoResult<[u8; 16]>`](./types/CryptoError.md) | バッファをインプレース暗号化し分離タグを返します | [例](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#encrypt_in_place_detached) |
| `decrypt_in_place_detached` | `ChaCha20Poly1305.Decrypt` | [`CryptoResult<()>`](./types/CryptoError.md) | 分離タグを検証してバッファをインプレース復号します | [例](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#decrypt_in_place_detached) |
| `encrypt` | 独自拡張（連結返却版） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 暗号化し末尾に 16 バイトタグを連結して返します | [例](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#encrypt) |
| `decrypt` | 独自拡張（連結検証版） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | タグ付き暗号文を検証して復号し平文を返します | [例](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#decrypt) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#new)

```rust
pub fn new(key: &[u8; 32]) -> Self
```

32 バイト（256 ビット）の固定長鍵から `ChaCha20Poly1305` インスタンスを生成します。

* **引数：**
  * `key: &[u8; 32]` — 32 バイトの暗号鍵
* **戻り値：** 初期化された `ChaCha20Poly1305` インスタンス

### from_key_slice

[コード例を見る](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#from_key_slice)

```rust
pub fn from_key_slice(key: &[u8]) -> CryptoResult<Self>
```

任意長バイトスライス `key` が正確に 32 バイトであることを検証し、`ChaCha20Poly1305` インスタンスを生成します。

* **引数：**
  * `key: &[u8]` — 暗号鍵のバイトスライス（32 バイト必須）
* **戻り値：** `Ok(ChaCha20Poly1305)`
* **エラー条件：** `key.len() != 32` の場合は [`CryptoErrorKind::InvalidKeyLength`](./types/CryptoError.md) を返します。

### create_random

[コード例を見る](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#create_random)

```rust
pub fn create_random() -> CryptoResult<Self>
```

OS の暗号論的乱数生成器（CSPRNG）を用いて 32 バイトのランダム鍵を生成し、`ChaCha20Poly1305` インスタンスを構築します。

* **引数：** なし
* **戻り値：** `Ok(ChaCha20Poly1305)`
* **エラー条件：** OS からの乱数取得に失敗した場合は [`CryptoErrorKind::RandomGenerationFailed`](./types/CryptoError.md) を返します。

### generate_key

[コード例を見る](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#generate_key)

```rust
pub fn generate_key() -> CryptoResult<Zeroizing<[u8; 32]>>
```

OS の暗号論的乱数生成器を用いて 32 バイトの新しい暗号鍵を生成し、[`Zeroizing<[u8; 32]>`](./Zeroizing.md) でラップして返します。

* **引数：** なし
* **戻り値：** `Ok(Zeroizing<[u8; 32]>)`
* **エラー条件：** OS からの乱数取得に失敗した場合は [`CryptoErrorKind::RandomGenerationFailed`](./types/CryptoError.md) を返します。

### generate_nonce

[コード例を見る](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#generate_nonce)

```rust
pub fn generate_nonce() -> CryptoResult<[u8; 12]>
```

OS の暗号論的乱数生成器を用いて 12 バイト（96 ビット）の新しいナンスを生成します。同一の鍵で同じナンスを再利用しないでください。

* **引数：** なし
* **戻り値：** `Ok([u8; 12])`
* **エラー条件：** OS からの乱数取得に失敗した場合は [`CryptoErrorKind::RandomGenerationFailed`](./types/CryptoError.md) を返します。

### encrypt_in_place_detached

[コード例を見る](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#encrypt_in_place_detached)

```rust
pub fn encrypt_in_place_detached(
    &self,
    nonce: &[u8; 12],
    aad: &[u8],
    buffer: &mut [u8],
) -> CryptoResult<[u8; 16]>
```

`buffer` 内の平文をインプレース（追加ヒープ割り当てなし）で暗号化し、RFC 8439 §2.8 手順に従って算出された 16 バイトの Poly1305 認証タグを返します。

* **引数：**
  * `nonce: &[u8; 12]` — 12 バイトのナンス
  * `aad: &[u8]` — 暗号化せずに認証のみ行う追加認証データ（空スライス可）
  * `buffer: &mut [u8]` — 暗号化対象の平文（処理後に暗号文で上書きされます）
* **戻り値：** 16 バイトの認証タグ `Ok([u8; 16])`
* **境界挙動：** `buffer` が空スライスの場合も、有効な AAD に対する Poly1305 認証タグを返します。
* **エラー条件：** `buffer.len() > (u32::MAX as u64 - 1) * 64`（32-bit ブロックカウンタ上限超過）の場合は [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### decrypt_in_place_detached

[コード例を見る](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#decrypt_in_place_detached)

```rust
pub fn decrypt_in_place_detached(
    &self,
    nonce: &[u8; 12],
    aad: &[u8],
    buffer: &mut [u8],
    tag: &[u8; 16],
) -> CryptoResult<()>
```

分離された認証タグ `tag` を [`fixed_time_eq`](./Zeroizing.md#fixed_time_eq) により定数時間で検証したうえで、`buffer` をインプレースで復号します。

* **引数：**
  * `nonce: &[u8; 12]` — 暗号化時に使用した 12 バイトのナンス
  * `aad: &[u8]` — 暗号化時に使用した追加認証データ
  * `buffer: &mut [u8]` — 復号対象の暗号文（成功時は平文、検証失敗時は全 `0x00` に上書きされます）
  * `tag: &[u8; 16]` — 16 バイトの認証タグ
* **戻り値：** 検証および復号に成功した場合は `Ok(())`
* **境界挙動：** 認証タグ検証に失敗した場合は復号を実行せず、**`buffer` 全体を `0x00` でゼロ消去** してからエラーを返します。
* **エラー条件：**
  * 認証タグ検証に失敗した場合：[`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md)
  * `buffer.len()` が 32-bit カウンタ上限を超える場合：[`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md)

### encrypt

[コード例を見る](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#encrypt)

```rust
pub fn encrypt(&self, nonce: &[u8; 12], aad: &[u8], plaintext: &[u8]) -> CryptoResult<Vec<u8>>
```

`plaintext` を ChaCha20-Poly1305 で暗号化し、暗号文の末尾に 16 バイトの認証タグを連結した `Vec<u8>`（`ciphertext || tag`、合計長 `plaintext.len() + 16`）を返します。

* **引数：**
  * `nonce: &[u8; 12]` — 12 バイトのナンス
  * `aad: &[u8]` — 追加認証データ
  * `plaintext: &[u8]` — 平文バイト列（空スライス可）
* **戻り値：** 暗号文と 16 バイトタグを連結した `Ok(Vec<u8>)`
* **エラー条件：** 入力長が 32-bit カウンタ上限または `usize` 合計長上限を超える場合は [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### decrypt

[コード例を見る](../../examples/System.Security.Cryptography/ChaCha20Poly1305.md#decrypt)

```rust
pub fn decrypt(
    &self,
    nonce: &[u8; 12],
    aad: &[u8],
    ciphertext_and_tag: &[u8],
) -> CryptoResult<Vec<u8>>
```

[`encrypt`](#encrypt) が生成した `ciphertext || tag` 形式の入力データから末尾 16 バイトの認証タグを分離して定数時間で検証し、正当な場合のみ平文 `Vec<u8>` を復号して返します。

* **引数：**
  * `nonce: &[u8; 12]` — 暗号化時に使用した 12 バイトのナンス
  * `aad: &[u8]` — 暗号化時に使用した追加認証データ
  * `ciphertext_and_tag: &[u8]` — 暗号文と末尾 16 バイトの認証タグを連結したデータ
* **戻り値：** 復号された平文 `Ok(Vec<u8>)`
* **エラー条件：**
  * `ciphertext_and_tag.len() < 16` の場合：[`CryptoErrorKind::InvalidTagLength`](./types/CryptoError.md)
  * 認証タグ検証に失敗した場合：[`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md)
  * 暗号文長が 32-bit カウンタ上限を超える場合：[`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md)
