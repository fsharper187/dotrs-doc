[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > HmacSha3 ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/HmacSha3.md)

# HmacSha3_256 / HmacSha3_384 / HmacSha3_512

RFC 2104 / NIST FIPS 202 準拠の HMAC-SHA3 計算機群です。各 SHA-3 関数のスポンジ rate（**136B / 104B / 72B**）を内部ブロック長として採用し、ワンショット計算（`mac`）・定数時間タグ検証（`verify` / `verify_tag`）・ストリーミング分割更新（`update` + `finalize` / `finalize_reset` / `reset`）をサポートします。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Security.Cryptography.HMACSHA3_256`, `System.Security.Cryptography.HMACSHA3_384`, `System.Security.Cryptography.HMACSHA3_512`
* **必要な Cargo Feature：** `crypto`

```rust
pub struct HmacSha3_256 { /* 内部フィールド非公開 */ }
pub struct HmacSha3_384 { /* 内部フィールド非公開 */ }
pub struct HmacSha3_512 { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **スポンジ rate 準拠ブロック長：** `HmacSha3_256` は `136` バイト、`HmacSha3_384` は `104` バイト、`HmacSha3_512` は `72` バイトを内部ブロック長（`BLOCK_SIZE`）とし、これを超える長さの鍵は内部ハッシュで圧縮してからパディングします。
> * **固定長配列返却と定数時間検証：** `finalize` / `finalize_reset` / `mac` はヒープ割り当てなしの固定長配列（`[u8; 32]` / `[u8; 48]` / `[u8; 64]`）を返し、`verify` / `verify_tag` は内部で [`fixed_time_eq`](./Zeroizing.md#fixed_time_eq) による定数時間比較を行い不一致時に [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します。
> * **秘密保護とゼロ消去：** `Clone`・`Drop`（`inner` / `inner_init` / `outer_init` をゼロ化）および秘匿 `Debug` 出力（`"<TypeName>([REDACTED])"`）を実装します。
> * SHA-2 / SHA-1 系の HMAC は [`Hmac`](./Hmac.md) を参照してください。

---

## 定数一覧

| 型 | 定数 | 型 | 値 | 説明 |
| :--- | :--- | :--- | :--- | :--- |
| `HmacSha3_256` | `BLOCK_SIZE` | `usize` | `136` | 内部 [`Sha3_256`](./Sha3_256.md) のブロックサイズ（スポンジ rate・バイト単位） |
| `HmacSha3_256` | `TAG_SIZE` | `usize` | `32` | 生成される認証タグのサイズ（バイト単位） |
| `HmacSha3_384` | `BLOCK_SIZE` | `usize` | `104` | 内部 [`Sha3_384`](./Sha3_384.md) のブロックサイズ（スポンジ rate・バイト単位） |
| `HmacSha3_384` | `TAG_SIZE` | `usize` | `48` | 生成される認証タグのサイズ（バイト単位） |
| `HmacSha3_512` | `BLOCK_SIZE` | `usize` | `72` | 内部 [`Sha3_512`](./Sha3_512.md) のブロックサイズ（スポンジ rate・バイト単位） |
| `HmacSha3_512` | `TAG_SIZE` | `usize` | `64` | 生成される認証タグのサイズ（バイト単位） |

---

## 実装トレイト一覧

3 型すべてに以下のトレイトが実装されています。

* `Clone` — 初期化済み鍵状態やストリーミング途中の状態を複製します。
* `core::fmt::Debug` — `"HmacSha3_256([REDACTED])"` / `"HmacSha3_384([REDACTED])"` / `"HmacSha3_512([REDACTED])"` を出力します。
* `Drop` — 破棄時に内部ハッシュ状態をすべてゼロ消去します。

---

## メソッド一覧

### `HmacSha3_256` メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `HmacSha3_256::new` | `new HMACSHA3_256(byte[])` | `HmacSha3_256` | 指定した秘密鍵からインスタンスを生成します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_new) |
| `update` | `IncrementalHash.AppendData` | `()` | メッセージチャンクを追加して状態を更新します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_update) |
| `finalize` | `IncrementalHash.GetHashAndReset` 相当 | `[u8; 32]` | 計算を確定して 32 バイトのタグを返します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_finalize) |
| `finalize_reset` | `IncrementalHash.GetHashAndReset` | `[u8; 32]` | タグを返し、同一鍵の初期状態へリセットします | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_finalize_reset) |
| `reset` | 独自拡張 | `()` | 内部状態を同一鍵の初期状態へリセットします | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_reset) |
| `verify` | 独自拡張（定数時間比較） | [`CryptoResult<()>`](./types/CryptoError.md) | 計算したタグと期待値を定数時間比較します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_verify) |
| `HmacSha3_256::mac` | `HMACSHA3_256.HashData` | `[u8; 32]` | 鍵とデータからタグをワンショット計算します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_mac) |
| `HmacSha3_256::verify_tag` | `HMACSHA3_256.HashData` + `FixedTimeEquals` | [`CryptoResult<()>`](./types/CryptoError.md) | 計算したタグと期待値を定数時間比較します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_verify_tag) |

### `HmacSha3_384` メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `HmacSha3_384::new` | `new HMACSHA3_384(byte[])` | `HmacSha3_384` | 指定した秘密鍵からインスタンスを生成します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_new) |
| `update` | `IncrementalHash.AppendData` | `()` | メッセージチャンクを追加して状態を更新します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_update) |
| `finalize` | `IncrementalHash.GetHashAndReset` 相当 | `[u8; 48]` | 計算を確定して 48 バイトのタグを返します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_finalize) |
| `finalize_reset` | `IncrementalHash.GetHashAndReset` | `[u8; 48]` | タグを返し、同一鍵の初期状態へリセットします | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_finalize_reset) |
| `reset` | 独自拡張 | `()` | 内部状態を同一鍵の初期状態へリセットします | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_reset) |
| `verify` | 独自拡張（定数時間比較） | [`CryptoResult<()>`](./types/CryptoError.md) | 計算したタグと期待値を定数時間比較します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_verify) |
| `HmacSha3_384::mac` | `HMACSHA3_384.HashData` | `[u8; 48]` | 鍵とデータからタグをワンショット計算します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_mac) |
| `HmacSha3_384::verify_tag` | `HMACSHA3_384.HashData` + `FixedTimeEquals` | [`CryptoResult<()>`](./types/CryptoError.md) | 計算したタグと期待値を定数時間比較します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_verify_tag) |

### `HmacSha3_512` メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `HmacSha3_512::new` | `new HMACSHA3_512(byte[])` | `HmacSha3_512` | 指定した秘密鍵からインスタンスを生成します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_new) |
| `update` | `IncrementalHash.AppendData` | `()` | メッセージチャンクを追加して状態を更新します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_update) |
| `finalize` | `IncrementalHash.GetHashAndReset` 相当 | `[u8; 64]` | 計算を確定して 64 バイトのタグを返します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_finalize) |
| `finalize_reset` | `IncrementalHash.GetHashAndReset` | `[u8; 64]` | タグを返し、同一鍵の初期状態へリセットします | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_finalize_reset) |
| `reset` | 独自拡張 | `()` | 内部状態を同一鍵の初期状態へリセットします | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_reset) |
| `verify` | 独自拡張（定数時間比較） | [`CryptoResult<()>`](./types/CryptoError.md) | 計算したタグと期待値を定数時間比較します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_verify) |
| `HmacSha3_512::mac` | `HMACSHA3_512.HashData` | `[u8; 64]` | 鍵とデータからタグをワンショット計算します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_mac) |
| `HmacSha3_512::verify_tag` | `HMACSHA3_512.HashData` + `FixedTimeEquals` | [`CryptoResult<()>`](./types/CryptoError.md) | 計算したタグと期待値を定数時間比較します | [例](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_verify_tag) |

---

## メソッド詳細

### hmacsha3_256_new
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_new)

```rust
pub fn new(key: &[u8]) -> Self
```

指定された秘密鍵 `key`（136 バイト超過時は `Sha3_256::hash` で圧縮）から `HmacSha3_256` を生成します。

### hmacsha3_256_update
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_update)

```rust
pub fn update(&mut self, data: &[u8])
```

メッセージチャンクを追加して状態を更新します。

### hmacsha3_256_finalize
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_finalize)

```rust
pub fn finalize(mut self) -> [u8; 32]
```

計算を確定して 32 バイトタグを返し、内部状態をゼロ消去します。

### hmacsha3_256_finalize_reset
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_finalize_reset)

```rust
pub fn finalize_reset(&mut self) -> [u8; 32]
```

32 バイトタグを返し、同一鍵の初期状態へリセットします。

### hmacsha3_256_reset
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_reset)

```rust
pub fn reset(&mut self)
```

内部状態を同一鍵の初期状態へリセットします。

### hmacsha3_256_verify
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_verify)

```rust
pub fn verify(self, expected_tag: &[u8]) -> CryptoResult<()>
```

算出した 32 バイトタグと `expected_tag` を定数時間で比較し、不一致または長さ不一致時は [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します。

### hmacsha3_256_mac
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_mac)

```rust
pub fn mac(key: &[u8], data: &[u8]) -> [u8; 32]
```

指定された鍵とデータに対する HMAC-SHA3-256 タグをワンショットで計算します。

### hmacsha3_256_verify_tag
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_256_verify_tag)

```rust
pub fn verify_tag(key: &[u8], data: &[u8], expected_tag: &[u8]) -> CryptoResult<()>
```

ワンショットで算出した HMAC-SHA3-256 タグと `expected_tag` を定数時間で検証します。

---

### hmacsha3_384_new
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_new)

```rust
pub fn new(key: &[u8]) -> Self
```

指定された秘密鍵 `key`（104 バイト超過時は `Sha3_384::hash` で圧縮）から `HmacSha3_384` を生成します。

### hmacsha3_384_update
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_update)

```rust
pub fn update(&mut self, data: &[u8])
```

メッセージチャンクを追加して状態を更新します。

### hmacsha3_384_finalize
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_finalize)

```rust
pub fn finalize(mut self) -> [u8; 48]
```

計算を確定して 48 バイトタグを返し、内部状態をゼロ消去します。

### hmacsha3_384_finalize_reset
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_finalize_reset)

```rust
pub fn finalize_reset(&mut self) -> [u8; 48]
```

48 バイトタグを返し、同一鍵の初期状態へリセットします。

### hmacsha3_384_reset
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_reset)

```rust
pub fn reset(&mut self)
```

内部状態を同一鍵の初期状態へリセットします。

### hmacsha3_384_verify
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_verify)

```rust
pub fn verify(self, expected_tag: &[u8]) -> CryptoResult<()>
```

算出した 48 バイトタグと `expected_tag` を定数時間で比較し、不一致または長さ不一致時は [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します。

### hmacsha3_384_mac
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_mac)

```rust
pub fn mac(key: &[u8], data: &[u8]) -> [u8; 48]
```

指定された鍵とデータに対する HMAC-SHA3-384 タグをワンショットで計算します。

### hmacsha3_384_verify_tag
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_384_verify_tag)

```rust
pub fn verify_tag(key: &[u8], data: &[u8], expected_tag: &[u8]) -> CryptoResult<()>
```

ワンショットで算出した HMAC-SHA3-384 タグと `expected_tag` を定数時間で検証します。

---

### hmacsha3_512_new
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_new)

```rust
pub fn new(key: &[u8]) -> Self
```

指定された秘密鍵 `key`（72 バイト超過時は `Sha3_512::hash` で圧縮）から `HmacSha3_512` を生成します。

### hmacsha3_512_update
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_update)

```rust
pub fn update(&mut self, data: &[u8])
```

メッセージチャンクを追加して状態を更新します。

### hmacsha3_512_finalize
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_finalize)

```rust
pub fn finalize(mut self) -> [u8; 64]
```

計算を確定して 64 バイトタグを返し、内部状態をゼロ消去します。

### hmacsha3_512_finalize_reset
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_finalize_reset)

```rust
pub fn finalize_reset(&mut self) -> [u8; 64]
```

64 バイトタグを返し、同一鍵の初期状態へリセットします。

### hmacsha3_512_reset
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_reset)

```rust
pub fn reset(&mut self)
```

内部状態を同一鍵の初期状態へリセットします。

### hmacsha3_512_verify
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_verify)

```rust
pub fn verify(self, expected_tag: &[u8]) -> CryptoResult<()>
```

算出した 64 バイトタグと `expected_tag` を定数時間で比較し、不一致または長さ不一致時は [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します。

### hmacsha3_512_mac
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_mac)

```rust
pub fn mac(key: &[u8], data: &[u8]) -> [u8; 64]
```

指定された鍵とデータに対する HMAC-SHA3-512 タグをワンショットで計算します。

### hmacsha3_512_verify_tag
[コード例を見る](../../examples/System.Security.Cryptography/HmacSha3.md#hmacsha3_512_verify_tag)

```rust
pub fn verify_tag(key: &[u8], data: &[u8], expected_tag: &[u8]) -> CryptoResult<()>
```

ワンショットで算出した HMAC-SHA3-512 タグと `expected_tag` を定数時間で検証します。
