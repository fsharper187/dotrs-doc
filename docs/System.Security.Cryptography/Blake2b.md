[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > Blake2b ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/Blake2b.md)

# Blake2b

IETF RFC 7693 準拠の BLAKE2b 暗号学的ハッシュおよび鍵付き MAC 計算機です。64 ビット ARX 12 ラウンド・128 バイト遅延ブロック圧縮で実装されており、`1..=64` バイトの可変長出力および `0..=64` バイトの鍵付き認証タグ計算・定数時間検証をサポートします。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張 — `.NET 11` 標準 BCL 非搭載）
* **必要な Cargo Feature：** `crypto`
* **導出・実装トレイト：** `Clone`, `Default`, `core::fmt::Debug`, `Drop`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **可変長ハッシュと Keyed MAC を単一型に統合：** `new()` は標準 BLAKE2b-512（64 バイト・鍵なし）を返し、`create_with_output_len` / `create_keyed` で任意出力長（`1..=64` B）および鍵（`0..=64` B）を構成できます。
> * **定数時間検証の組み込み：** `verify` / `verify_tag` は内部で [`fixed_time_eq`](./Zeroizing.md#fixed_time_eq) を用いて比較し、不一致時は [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します。
> * **自動ゼロ化と `Debug` 秘匿：** `finalize` / `reset` / `Drop` 時に内部状態・バッファ・初期鍵をゼロ消去し、`Debug` 出力は常に `"Blake2b([REDACTED])"` とします。

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `BLOCK_SIZE` | `usize` | `128` — BLAKE2b 圧縮ブロックサイズ（バイト単位） |
| `OUTPUT_SIZE` | `usize` | `64` — 標準 BLAKE2b-512 の出力サイズ（バイト単位） |
| `MAX_OUTPUT_SIZE` | `usize` | `64` — 最大出力サイズ（バイト単位） |
| `MAX_KEY_SIZE` | `usize` | `64` — 最大鍵サイズ（バイト単位） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | なし（独自拡張） | `Self` | 標準 64B 出力・鍵なしの `Blake2b` を生成します（`const fn`） | [例](../../examples/System.Security.Cryptography/Blake2b.md#new) |
| `create_with_output_len` | なし（独自拡張） | [`CryptoResult<Self>`](./types/CryptoError.md) | 出力長（`1..=64`B）・鍵なしで生成します | [例](../../examples/System.Security.Cryptography/Blake2b.md#create_with_output_len) |
| `create_keyed` | なし（独自拡張） | [`CryptoResult<Self>`](./types/CryptoError.md) | 鍵（`0..=64`B）・出力長（`1..=64`B）で生成します | [例](../../examples/System.Security.Cryptography/Blake2b.md#create_keyed) |
| `output_len` | なし（独自拡張） | `usize` | 設定されている出力ダイジェスト長を返します（`const fn`） | [例](../../examples/System.Security.Cryptography/Blake2b.md#output_len) |
| `update` | なし（独自拡張） | `()` | 入力バイト列を追加して状態を更新します | [例](../../examples/System.Security.Cryptography/Blake2b.md#update) |
| `finalize` | なし（独自拡張） | `Vec<u8>` | 計算を確定して `output_len` バイトを返し、状態を消去します | [例](../../examples/System.Security.Cryptography/Blake2b.md#finalize) |
| `finalize_into` | なし（独自拡張） | [`CryptoResult<()>`](./types/CryptoError.md) | 計算を確定して `out` へ書き込みます | [例](../../examples/System.Security.Cryptography/Blake2b.md#finalize_into) |
| `finalize_reset` | なし（独自拡張） | `Vec<u8>` | 計算を確定し、初期鍵・出力長を維持してリセットします | [例](../../examples/System.Security.Cryptography/Blake2b.md#finalize_reset) |
| `reset` | なし（独自拡張） | `()` | 初期鍵・出力長を維持したまま状態をリセットします | [例](../../examples/System.Security.Cryptography/Blake2b.md#reset) |
| `verify` | なし（独自拡張） | [`CryptoResult<()>`](./types/CryptoError.md) | 計算した MAC タグと期待値を定数時間比較します | [例](../../examples/System.Security.Cryptography/Blake2b.md#verify) |
| `hash` | なし（独自拡張） | `[u8; 64]` | BLAKE2b-512（64B）をワンショット計算します | [例](../../examples/System.Security.Cryptography/Blake2b.md#hash) |
| `hash_256` | なし（独自拡張） | `[u8; 32]` | BLAKE2b-256（32B）をワンショット計算します | [例](../../examples/System.Security.Cryptography/Blake2b.md#hash_256) |
| `hash_with_output_len` | なし（独自拡張） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 任意出力長（`1..=64`B）のハッシュをワンショット計算します | [例](../../examples/System.Security.Cryptography/Blake2b.md#hash_with_output_len) |
| `mac` | なし（独自拡張） | [`CryptoResult<Vec<u8>>`](./types/CryptoError.md) | 鍵付き BLAKE2b MAC をワンショット計算します | [例](../../examples/System.Security.Cryptography/Blake2b.md#mac) |
| `verify_tag` | なし（独自拡張） | [`CryptoResult<()>`](./types/CryptoError.md) | 鍵付き BLAKE2b MAC を計算し期待値と定数時間検証します | [例](../../examples/System.Security.Cryptography/Blake2b.md#verify_tag) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Security.Cryptography/Blake2b.md#new)

```rust
pub const fn new() -> Self
```

標準 64 バイト出力（BLAKE2b-512）・鍵なしのインスタンスを生成します。`Default::default()` と等価です。

### create_with_output_len
[コード例を見る](../../examples/System.Security.Cryptography/Blake2b.md#create_with_output_len)

```rust
pub fn create_with_output_len(output_len: usize) -> CryptoResult<Self>
```

指定出力長（`1..=64` バイト）・鍵なしの `Blake2b` を生成します。

* **エラー条件：** `output_len == 0` または `output_len > 64` の場合は [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### create_keyed
[コード例を見る](../../examples/System.Security.Cryptography/Blake2b.md#create_keyed)

```rust
pub fn create_keyed(key: &[u8], output_len: usize) -> CryptoResult<Self>
```

指定鍵（`0..=64` バイト）および出力長（`1..=64` バイト）で `Blake2b` を生成します。鍵長が 0 の場合は鍵なしハッシュとして初期化されます。

* **エラー条件：**
  * `output_len == 0` または `output_len > 64`：[`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md)
  * `key.len() > 64`：[`CryptoErrorKind::InvalidKeyLength`](./types/CryptoError.md)

### output_len
[コード例を見る](../../examples/System.Security.Cryptography/Blake2b.md#output_len)

```rust
pub const fn output_len(&self) -> usize
```

設定されている出力ダイジェスト長（バイト単位）を返します。

### update
[コード例を見る](../../examples/System.Security.Cryptography/Blake2b.md#update)

```rust
pub fn update(&mut self, data: &[u8])
```

入力バイト列を追加して状態を更新します。遅延 128 バイトブロック圧縮により最終ブロックフラグを厳密に管理します。

### finalize
[コード例を見る](../../examples/System.Security.Cryptography/Blake2b.md#finalize)

```rust
pub fn finalize(mut self) -> Vec<u8>
```

計算を確定して `output_len` バイトのダイジェストを返し、内部状態・バッファ・初期鍵をゼロ消去します。

### finalize_into
[コード例を見る](../../examples/System.Security.Cryptography/Blake2b.md#finalize_into)

```rust
pub fn finalize_into(mut self, out: &mut [u8]) -> CryptoResult<()>
```

計算を確定して `out` へ書き込みます。

* **エラー条件：** `out.len() != self.output_len()` の場合は `out` をゼロ消去して [`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md) を返します。

### finalize_reset
[コード例を見る](../../examples/System.Security.Cryptography/Blake2b.md#finalize_reset)

```rust
pub fn finalize_reset(&mut self) -> Vec<u8>
```

計算を確定してダイジェストを返し、初期鍵・出力長設定を維持して状態をリセットします。

### reset
[コード例を見る](../../examples/System.Security.Cryptography/Blake2b.md#reset)

```rust
pub fn reset(&mut self)
```

初期鍵・出力長設定を維持したまま内部状態をリセットします。

### verify
[コード例を見る](../../examples/System.Security.Cryptography/Blake2b.md#verify)

```rust
pub fn verify(self, expected_tag: &[u8]) -> CryptoResult<()>
```

計算した MAC タグを `expected_tag` と定数時間で比較検証します。不一致または長さ不一致時は [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します。

### hash
[コード例を見る](../../examples/System.Security.Cryptography/Blake2b.md#hash)

```rust
pub fn hash(data: &[u8]) -> [u8; 64]
```

入力バイト列の BLAKE2b-512（64 バイト）をワンショットで計算します。

### hash_256
[コード例を見る](../../examples/System.Security.Cryptography/Blake2b.md#hash_256)

```rust
pub fn hash_256(data: &[u8]) -> [u8; 32]
```

入力バイト列の BLAKE2b-256（32 バイト）をワンショットで計算します。

### hash_with_output_len
[コード例を見る](../../examples/System.Security.Cryptography/Blake2b.md#hash_with_output_len)

```rust
pub fn hash_with_output_len(data: &[u8], output_len: usize) -> CryptoResult<Vec<u8>>
```

任意出力長（`1..=64` バイト）の BLAKE2b ハッシュをワンショットで計算します。

### mac
[コード例を見る](../../examples/System.Security.Cryptography/Blake2b.md#mac)

```rust
pub fn mac(key: &[u8], data: &[u8], output_len: usize) -> CryptoResult<Vec<u8>>
```

指定された鍵（`0..=64` バイト）・データ・出力長（`1..=64` バイト）から BLAKE2b 鍵付き MAC をワンショットで計算します。

### verify_tag
[コード例を見る](../../examples/System.Security.Cryptography/Blake2b.md#verify_tag)

```rust
pub fn verify_tag(key: &[u8], data: &[u8], expected_tag: &[u8]) -> CryptoResult<()>
```

指定された鍵・データから BLAKE2b MAC（出力長 = `expected_tag.len()`）を計算し、`expected_tag` と定数時間で検証します。

* **エラー条件：**
  * `expected_tag` が空または 64 バイト超過：[`CryptoErrorKind::InvalidOutputLength`](./types/CryptoError.md)
  * `key.len() > 64`：[`CryptoErrorKind::InvalidKeyLength`](./types/CryptoError.md)
  * タグ不一致：[`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md)
