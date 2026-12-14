[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > AesGcm ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/AesGcm.md)

# Aes128Gcm / Aes256Gcm

NIST SP 800-38D 準拠の定数時間ビットスライス AES とテーブルレス GHASH で実装された、AES-128-GCM および AES-256-GCM 認証付き暗号（AEAD）です。S-Box および GHASH における秘密依存の配列ルックアップと分岐を完全に排除し、キャッシュタイミング攻撃に対して耐性を持ちます。復号時に認証タグ検証へ失敗した場合は呼び出し元バッファを全ゼロ消去し、ドロップ時にもラウンド鍵と GHASH サブ鍵を自動ゼロクリアします。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude::{Aes128Gcm, Aes256Gcm}` でも再公開）
* **対応する .NET 11 型：** `System.Security.Cryptography.AesGcm`
* **必要な Cargo Feature：** `crypto`

```rust
pub struct Aes128Gcm { /* 内部フィールド非公開 */ }
pub struct Aes256Gcm { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **鍵長別の独立型（128 bit / 256 bit）：** .NET の `AesGcm` はコンストラクタに渡した鍵長（16 / 24 / 32 バイト）で動作を切り替えますが、`dotrs` ではセキュリティ強度を型レベルで明示するため `Aes128Gcm`（16 バイト鍵）と `Aes256Gcm`（32 バイト鍵）に分離しています（AES-192-GCM は提供しません）。
> * **96 bit ナンス・128 bit タグ固定：** 最も安全な標準構成である 12 バイトナンス（`NONCE_SIZE = 12`）および 16 バイト認証タグ（`TAG_SIZE = 16`）を固定型 `&[u8; 12]` / `[u8; 16]` で強制し、短いタグや非標準ナンス長による脆弱性混入をコンパイル時に防止します。
> * **分離タグ版（`*_in_place_detached`）と連結ベクタ版（`encrypt` / `decrypt`）の両立：** インプレースで暗号文を上書きしタグを別返却するゼロアロケーション API に加え、`ciphertext || tag` 形式の `Vec<u8>` を返す高レベル API も提供します。
> * **CSPRNG 鍵・ナンス生成ユーティリティ：** `create_random` / `generate_key` / `generate_nonce` を内蔵し、OS の暗号論的乱数生成器による鍵・ナンス生成を行えます。
> * **検証失敗時のバッファゼロ化と `Debug` 秘匿：** `decrypt_in_place_detached` でタグ検証に失敗した場合、未認証の復号断片や暗号文を残さないよう呼び出し元の `buffer` 全体を `0x00` でゼロ消去します。`Debug` 出力も常に `"Aes128Gcm([REDACTED])"` / `"Aes256Gcm([REDACTED])"` となります。

---

## 定数一覧

### `Aes128Gcm` 定数一覧

| 定数 | 型 | 値 | 説明 |
| :--- | :--- | :--- | :--- |
| `Aes128Gcm::KEY_SIZE` | `usize` | `16` | 暗号鍵のサイズ（16 バイト / 128 ビット） |
| `Aes128Gcm::NONCE_SIZE` | `usize` | `12` | ナンスのサイズ（12 バイト / 96 ビット） |
| `Aes128Gcm::TAG_SIZE` | `usize` | `16` | GCM 認証タグのサイズ（16 バイト / 128 ビット） |

### `Aes256Gcm` 定数一覧

| 定数 | 型 | 値 | 説明 |
| :--- | :--- | :--- | :--- |
| `Aes256Gcm::KEY_SIZE` | `usize` | `32` | 暗号鍵のサイズ（32 バイト / 256 ビット） |
| `Aes256Gcm::NONCE_SIZE` | `usize` | `12` | ナンスのサイズ（12 バイト / 96 ビット） |
| `Aes256Gcm::TAG_SIZE` | `usize` | `16` | GCM 認証タグのサイズ（16 バイト / 128 ビット） |

---

## 実装トレイト一覧

`Aes128Gcm` および `Aes256Gcm` は以下のトレイトを実装しています。

* `Clone` — 展開済みラウンド鍵および GHASH サブ鍵を複製します。
* `core::fmt::Debug` — `"Aes128Gcm([REDACTED])"` / `"Aes256Gcm([REDACTED])"` を出力します。
* `Drop` — インスタンス破棄時にラウンド鍵と GHASH サブ鍵 `h` を自動ゼロ消去します。

---

## メソッド一覧

### `Aes128Gcm` メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `Aes128Gcm::new` | `new AesGcm(byte[16], 16)` | `Aes128Gcm` | 16 バイト固定長鍵からインスタンスを生成します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_new) |
| `Aes128Gcm::from_key_slice` | `new AesGcm(ReadOnlySpan<byte>, 16)` | [`CryptoResult<Self>`](./types/CryptoError.md) | バイトスライスの長さを検証して生成します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_from_key_slice) |
| `Aes128Gcm::create_random` | 独自拡張 | [`CryptoResult<Self>`](./types/CryptoError.md) | OS 乱数で新しいランダム鍵のインスタンスを生成します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_create_random) |
| `Aes128Gcm::generate_key` | 独自拡張 | [`CryptoResult<Zeroizing<[u8; 16]>>`](./Zeroizing.md) | OS 乱数で 16 バイトの新しい暗号鍵を生成します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_generate_key) |
| `Aes128Gcm::generate_nonce` | 独自拡張 | [`CryptoResult<[u8; 12]>`](./types/CryptoError.md) | OS 乱数で 12 バイトの新しいナンスを生成します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_generate_nonce) |
| `encrypt_in_place_detached` | `AesGcm.Encrypt(nonce, pt, ct, tag, aad)` | [`CryptoResult<[u8; 16]>`](./types/CryptoError.md) | バッファをインプレース暗号化し分離タグを返します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_encrypt_in_place_detached) |
| `decrypt_in_place_detached` | `AesGcm.Decrypt(nonce, ct, tag, pt, aad)` | [`CryptoResult<()>`](./types/CryptoError.md) | 分離タグを検証してバッファをインプレース復号します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_decrypt_in_place_detached) |
| `encrypt` | 独自拡張（連結返却版） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 暗号化し末尾に 16 バイトタグを連結して返します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_encrypt) |
| `decrypt` | 独自拡張（連結検証版） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | タグ付き暗号文を検証して復号し平文を返します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_decrypt) |

### `Aes256Gcm` メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `Aes256Gcm::new` | `new AesGcm(byte[32], 16)` | `Aes256Gcm` | 32 バイト固定長鍵からインスタンスを生成します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_new) |
| `Aes256Gcm::from_key_slice` | `new AesGcm(ReadOnlySpan<byte>, 16)` | [`CryptoResult<Self>`](./types/CryptoError.md) | バイトスライスの長さを検証して生成します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_from_key_slice) |
| `Aes256Gcm::create_random` | 独自拡張 | [`CryptoResult<Self>`](./types/CryptoError.md) | OS 乱数で新しいランダム鍵のインスタンスを生成します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_create_random) |
| `Aes256Gcm::generate_key` | 独自拡張 | [`CryptoResult<Zeroizing<[u8; 32]>>`](./Zeroizing.md) | OS 乱数で 32 バイトの新しい暗号鍵を生成します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_generate_key) |
| `Aes256Gcm::generate_nonce` | 独自拡張 | [`CryptoResult<[u8; 12]>`](./types/CryptoError.md) | OS 乱数で 12 バイトの新しいナンスを生成します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_generate_nonce) |
| `encrypt_in_place_detached` | `AesGcm.Encrypt(nonce, pt, ct, tag, aad)` | [`CryptoResult<[u8; 16]>`](./types/CryptoError.md) | バッファをインプレース暗号化し分離タグを返します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_encrypt_in_place_detached) |
| `decrypt_in_place_detached` | `AesGcm.Decrypt(nonce, ct, tag, pt, aad)` | [`CryptoResult<()>`](./types/CryptoError.md) | 分離タグを検証してバッファをインプレース復号します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_decrypt_in_place_detached) |
| `encrypt` | 独自拡張（連結返却版） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 暗号化し末尾に 16 バイトタグを連結して返します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_encrypt) |
| `decrypt` | 独自拡張（連結検証版） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | タグ付き暗号文を検証して復号し平文を返します | [例](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_decrypt) |

---

## メソッド詳細

### aes128gcm_new

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_new)

```rust
pub fn new(key: &[u8; 16]) -> Self
```

16 バイトの固定長鍵から AES-128 ラウンド鍵および GHASH サブ鍵 $H$ を展開し、`Aes128Gcm` インスタンスを生成します。

* **引数：**
  * `key: &[u8; 16]` — 16 バイト（128 ビット）の暗号鍵
* **戻り値：** 初期化された `Aes128Gcm` インスタンス

### aes128gcm_from_key_slice

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_from_key_slice)

```rust
pub fn from_key_slice(key: &[u8]) -> CryptoResult<Self>
```

任意長バイトスライス `key` が正確に 16 バイトであるかを検証したうえで `Aes128Gcm` インスタンスを生成します。HKDF や PBKDF2 等でスライスとして導出した鍵を受け取る際に便利です。

* **引数：**
  * `key: &[u8]` — 暗号鍵のバイトスライス（16 バイト必須）
* **戻り値：** `Ok(Aes128Gcm)`
* **エラー条件：** `key.len() != 16` の場合は [`CryptoErrorKind::InvalidKeyLength`](./types/CryptoError.md) を返します。

### aes128gcm_create_random

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_create_random)

```rust
pub fn create_random() -> CryptoResult<Self>
```

内部で [`Aes128Gcm::generate_key`](#aes128gcm_generate_key) を呼び出し、OS の暗号論的乱数生成器（CSPRNG）から生成した新しい 16 バイト鍵でインスタンスを構築します。

* **引数：** なし
* **戻り値：** `Ok(Aes128Gcm)`
* **エラー条件：** OS からの乱数取得に失敗した場合は [`CryptoErrorKind::RandomGenerationFailed`](./types/CryptoError.md) を返します。

### aes128gcm_generate_key

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_generate_key)

```rust
pub fn generate_key() -> CryptoResult<Zeroizing<[u8; 16]>>
```

OS の暗号論的乱数生成器を用いて 16 バイトの新しい暗号鍵を生成し、自動ゼロ化ラッパー [`Zeroizing<[u8; 16]>`](./Zeroizing.md) に格納して返します。

* **引数：** なし
* **戻り値：** `Ok(Zeroizing<[u8; 16]>)`
* **エラー条件：** OS からの乱数取得に失敗した場合は [`CryptoErrorKind::RandomGenerationFailed`](./types/CryptoError.md) を返します。

### aes128gcm_generate_nonce

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_generate_nonce)

```rust
pub fn generate_nonce() -> CryptoResult<[u8; 12]>
```

OS の暗号論的乱数生成器を用いて 12 バイト（96 ビット）の新しいナンスを生成します。同一の鍵に対して同じナンスを絶対に再利用してはなりません。

* **引数：** なし
* **戻り値：** `Ok([u8; 12])`
* **エラー条件：** OS からの乱数取得に失敗した場合は [`CryptoErrorKind::RandomGenerationFailed`](./types/CryptoError.md) を返します。

### aes128gcm_encrypt_in_place_detached

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_encrypt_in_place_detached)

```rust
pub fn encrypt_in_place_detached(
    &self,
    nonce: &[u8; 12],
    aad: &[u8],
    buffer: &mut [u8],
) -> CryptoResult<[u8; 16]>
```

`buffer` 内の平文をインプレース（メモリ追加割り当てなし）で AES-128-GCM 暗号化し、追加認証データ `aad` と暗号文全体に対する 16 バイトの認証タグを返します。

* **引数：**
  * `nonce: &[u8; 12]` — 12 バイトのナンス（同一鍵で一意であること）
  * `aad: &[u8]` — 暗号化しないが改ざん検知対象に含める追加認証データ（空スライス可）
  * `buffer: &mut [u8]` — 暗号化対象の平文（関数完了後、暗号文で上書きされます）
* **戻り値：** 16 バイトの認証タグ `Ok([u8; 16])`
* **境界挙動：** `buffer` が空スライスの場合でも、空暗号文と `aad` に基づく正規の GCM 認証タグを返します。
* **エラー条件：** `buffer.len() > (1u64 << 36) - 32` または `aad.len()` のビット長換算が `u64` をオーバーフローする場合は [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### aes128gcm_decrypt_in_place_detached

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_decrypt_in_place_detached)

```rust
pub fn decrypt_in_place_detached(
    &self,
    nonce: &[u8; 12],
    aad: &[u8],
    buffer: &mut [u8],
    tag: &[u8; 16],
) -> CryptoResult<()>
```

`nonce`・`aad`・`buffer`（暗号文）に対して期待される GHASH タグを算出し、渡された `tag` と定数時間比較（[`fixed_time_eq`](./Zeroizing.md#fixed_time_eq)）したうえで、正当な場合のみ `buffer` を平文へインプレース復号します。

* **引数：**
  * `nonce: &[u8; 12]` — 暗号化時に使用した 12 バイトのナンス
  * `aad: &[u8]` — 暗号化時に使用した追加認証データ
  * `buffer: &mut [u8]` — 復号対象の暗号文（成功時は平文、検証失敗時は全 `0x00` に上書きされます）
  * `tag: &[u8; 16]` — 16 バイトの認証タグ
* **戻り値：** 検証および復号に成功した場合は `Ok(())`
* **境界挙動：** 認証タグ検証に失敗した場合は復号処理を行わず、**呼び出し元 `buffer` 全体を `0x00` でゼロクリア** してからエラーを返します。
* **エラー条件：**
  * タグ検証に失敗した場合：[`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md)
  * 入力長が SP 800-38D の上限を超える場合：[`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md)

### aes128gcm_encrypt

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_encrypt)

```rust
pub fn encrypt(&self, nonce: &[u8; 12], aad: &[u8], plaintext: &[u8]) -> CryptoResult<Vec<u8>>
```

`plaintext` を AES-128-GCM で暗号化し、暗号文の末尾に 16 バイトの認証タグを連結した `Vec<u8>`（`ciphertext || tag`、長さ `plaintext.len() + 16`）を返します。

* **引数：**
  * `nonce: &[u8; 12]` — 12 バイトのナンス
  * `aad: &[u8]` — 追加認証データ
  * `plaintext: &[u8]` — 平文バイト列（空スライス可）
* **戻り値：** 暗号文と 16 バイトタグを連結した `Ok(Vec<u8>)`
* **エラー条件：** 入力長が SP 800-38D 上限または `usize` 合計長上限を超える場合は [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### aes128gcm_decrypt

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes128gcm_decrypt)

```rust
pub fn decrypt(
    &self,
    nonce: &[u8; 12],
    aad: &[u8],
    ciphertext_and_tag: &[u8],
) -> CryptoResult<Vec<u8>>
```

[`Aes128Gcm::encrypt`](#aes128gcm_encrypt) が生成した `ciphertext || tag` 形式のバイト列から末尾 16 バイトの認証タグを分離して定数時間検証し、検証に成功した場合のみ平文 `Vec<u8>` を割り当てて復号します。

* **引数：**
  * `nonce: &[u8; 12]` — 暗号化時に使用した 12 バイトのナンス
  * `aad: &[u8]` — 暗号化時に使用した追加認証データ
  * `ciphertext_and_tag: &[u8]` — 暗号文と末尾 16 バイトのタグを連結したデータ
* **戻り値：** 復号された平文 `Ok(Vec<u8>)`
* **エラー条件：**
  * `ciphertext_and_tag.len() < 16` の場合：[`CryptoErrorKind::InvalidTagLength`](./types/CryptoError.md)
  * 認証タグ検証に失敗した場合：[`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md)
  * 入力長が SP 800-38D 上限を超える場合：[`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md)

---

### aes256gcm_new

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_new)

```rust
pub fn new(key: &[u8; 32]) -> Self
```

32 バイトの固定長鍵から AES-256 ラウンド鍵および GHASH サブ鍵 $H$ を展開し、`Aes256Gcm` インスタンスを生成します。

* **引数：**
  * `key: &[u8; 32]` — 32 バイト（256 ビット）の暗号鍵
* **戻り値：** 初期化された `Aes256Gcm` インスタンス

### aes256gcm_from_key_slice

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_from_key_slice)

```rust
pub fn from_key_slice(key: &[u8]) -> CryptoResult<Self>
```

任意長バイトスライス `key` が正確に 32 バイトであるかを検証したうえで `Aes256Gcm` インスタンスを生成します。

* **引数：**
  * `key: &[u8]` — 暗号鍵のバイトスライス（32 バイト必須）
* **戻り値：** `Ok(Aes256Gcm)`
* **エラー条件：** `key.len() != 32` の場合は [`CryptoErrorKind::InvalidKeyLength`](./types/CryptoError.md) を返します。

### aes256gcm_create_random

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_create_random)

```rust
pub fn create_random() -> CryptoResult<Self>
```

OS の暗号論的乱数生成器を用いて新しい 32 バイトランダム鍵を生成し、`Aes256Gcm` インスタンスを構築します。

* **引数：** なし
* **戻り値：** `Ok(Aes256Gcm)`
* **エラー条件：** OS からの乱数取得に失敗した場合は [`CryptoErrorKind::RandomGenerationFailed`](./types/CryptoError.md) を返します。

### aes256gcm_generate_key

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_generate_key)

```rust
pub fn generate_key() -> CryptoResult<Zeroizing<[u8; 32]>>
```

OS の暗号論的乱数生成器を用いて 32 バイトの新しい暗号鍵を生成し、[`Zeroizing<[u8; 32]>`](./Zeroizing.md) として返します。

* **引数：** なし
* **戻り値：** `Ok(Zeroizing<[u8; 32]>)`
* **エラー条件：** OS からの乱数取得に失敗した場合は [`CryptoErrorKind::RandomGenerationFailed`](./types/CryptoError.md) を返します。

### aes256gcm_generate_nonce

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_generate_nonce)

```rust
pub fn generate_nonce() -> CryptoResult<[u8; 12]>
```

OS の暗号論的乱数生成器を用いて 12 バイトの新しいナンスを生成します。

* **引数：** なし
* **戻り値：** `Ok([u8; 12])`
* **エラー条件：** OS からの乱数取得に失敗した場合は [`CryptoErrorKind::RandomGenerationFailed`](./types/CryptoError.md) を返します。

### aes256gcm_encrypt_in_place_detached

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_encrypt_in_place_detached)

```rust
pub fn encrypt_in_place_detached(
    &self,
    nonce: &[u8; 12],
    aad: &[u8],
    buffer: &mut [u8],
) -> CryptoResult<[u8; 16]>
```

`buffer` 内の平文をインプレースで AES-256-GCM 暗号化し、16 バイトの認証タグを返します。

* **引数：**
  * `nonce: &[u8; 12]` — 12 バイトのナンス
  * `aad: &[u8]` — 追加認証データ
  * `buffer: &mut [u8]` — 暗号化対象の平文バッファ（暗号文で上書きされます）
* **戻り値：** 16 バイトの認証タグ `Ok([u8; 16])`
* **エラー条件：** 入力長が SP 800-38D の上限を超える場合は [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### aes256gcm_decrypt_in_place_detached

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_decrypt_in_place_detached)

```rust
pub fn decrypt_in_place_detached(
    &self,
    nonce: &[u8; 12],
    aad: &[u8],
    buffer: &mut [u8],
    tag: &[u8; 16],
) -> CryptoResult<()>
```

分離タグ `tag` を定数時間で検証したうえで、`buffer` をインプレースで AES-256-GCM 復号します。

* **引数：**
  * `nonce: &[u8; 12]` — 12 バイトのナンス
  * `aad: &[u8]` — 追加認証データ
  * `buffer: &mut [u8]` — 復号対象の暗号文バッファ（成功時は平文、検証失敗時は全 `0x00` に上書きされます）
  * `tag: &[u8; 16]` — 16 バイトの認証タグ
* **戻り値：** 検証および復号に成功した場合は `Ok(())`
* **境界挙動：** タグ検証失敗時は復号を行わず、`buffer` 全体を `0x00` でゼロクリアした後にエラーを返します。
* **エラー条件：**
  * タグ検証失敗時：[`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md)
  * 入力長が SP 800-38D の上限を超える場合：[`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md)

### aes256gcm_encrypt

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_encrypt)

```rust
pub fn encrypt(&self, nonce: &[u8; 12], aad: &[u8], plaintext: &[u8]) -> CryptoResult<Vec<u8>>
```

`plaintext` を AES-256-GCM で暗号化し、末尾に 16 バイトの認証タグを連結した `Vec<u8>` を返します。

* **引数：**
  * `nonce: &[u8; 12]` — 12 バイトのナンス
  * `aad: &[u8]` — 追加認証データ
  * `plaintext: &[u8]` — 平文バイト列
* **戻り値：** 暗号文と 16 バイトタグを連結した `Ok(Vec<u8>)`
* **エラー条件：** 入力長が SP 800-38D 上限または `usize` 合計長上限を超える場合は [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### aes256gcm_decrypt

[コード例を見る](../../examples/System.Security.Cryptography/AesGcm.md#aes256gcm_decrypt)

```rust
pub fn decrypt(
    &self,
    nonce: &[u8; 12],
    aad: &[u8],
    ciphertext_and_tag: &[u8],
) -> CryptoResult<Vec<u8>>
```

認証タグ付きの暗号文（`ciphertext || tag`）を検証して AES-256-GCM 復号し、平文 `Vec<u8>` を返します。

* **引数：**
  * `nonce: &[u8; 12]` — 12 バイトのナンス
  * `aad: &[u8]` — 追加認証データ
  * `ciphertext_and_tag: &[u8]` — 暗号文と末尾 16 バイトのタグを連結したデータ
* **戻り値：** 復号された平文 `Ok(Vec<u8>)`
* **エラー条件：**
  * `ciphertext_and_tag.len() < 16` の場合：[`CryptoErrorKind::InvalidTagLength`](./types/CryptoError.md)
  * 認証タグ検証失敗時：[`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md)
  * 入力長が SP 800-38D 上限を超える場合：[`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md)
