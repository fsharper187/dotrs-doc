[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > Hmac ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/Hmac.md)

# HmacSha256 / HmacSha384 / HmacSha512 / HmacSha1

RFC 2104 / RFC 4231 / RFC 2202 準拠の HMAC（Hash-based Message Authentication Code）計算機群です。ワンショット計算（`mac`）・定数時間タグ検証（`verify` / `verify_tag`）・ストリーミング分割更新（`update` + `finalize` / `finalize_reset` / `reset`）をサポートし、鍵ブロックおよび内部ハッシュの中間ダイジェストを適時ゼロ消去します。

* **名前空間：** `dotrs::System::Security::Cryptography`（`HmacSha256` と `HmacSha512` は `dotrs::prelude` でも再公開、`HmacSha384` と `HmacSha1` は `dotrs::System::Security::Cryptography` からインポート）
* **対応する .NET 11 型：** `System.Security.Cryptography.HMACSHA256`, `System.Security.Cryptography.HMACSHA384`, `System.Security.Cryptography.HMACSHA512`, `System.Security.Cryptography.HMACSHA1`
* **必要な Cargo Feature：** `crypto`

```rust
pub struct HmacSha256 { /* 内部フィールド非公開 */ }
pub struct HmacSha384 { /* 内部フィールド非公開 */ }
pub struct HmacSha512 { /* 内部フィールド非公開 */ }
pub struct HmacSha1   { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **アルゴリズム別独立構造体と固定長配列返却：** .NET では `HMAC` 基底クラスを継承して `byte[]` をヒープ割り当て返却しますが、`dotrs` では各アルゴリズムが独立したゼロアロケーション構造体として定義され、`finalize` / `finalize_reset` / `mac` は固定長配列（`[u8; 32]` / `[u8; 48]` / `[u8; 64]` / `[u8; 20]`）をスタック上に直接返却します。
> * **定数時間検証の組み込み（`verify` / `verify_tag`）：** .NET では `HMAC.HashData` でタグを計算した後に `CryptographicOperations.FixedTimeEquals` を別途呼び出しますが、`dotrs` では内部で [`fixed_time_eq`](./Zeroizing.md#fixed_time_eq) を用いて検証し、失敗時に [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返す専用メソッドを備えています。
> * **秘密鍵保護の `Debug` 出力：** 4 型すべてで `fmt::Debug` は鍵状態や内部ダイジェストを露出せず、`"<TypeName>([REDACTED])"`（例：`"HmacSha256([REDACTED])"`）を出力します。また `Clone` 実装により、初期化済みの鍵状態から複数メッセージの HMAC を低コストに分岐計算できます。
> * **`HmacSha1` の互換用途限定：** SHA-1 は衝突攻撃に対して脆弱であるため、`HmacSha1` はレガシープロトコルおよび PBKDF2-HMAC-SHA1 互換用途に限定されます。新規のメッセージ認証には `HmacSha256` / `HmacSha384` / `HmacSha512` を使用してください。
> * **SHA-3 系 HMAC：** `HmacSha3_256` / `HmacSha3_384` / `HmacSha3_512` は [`HmacSha3`](./HmacSha3.md) で提供されます。

---

## 定数一覧

| 型 | 定数 | 型 | 値 | 説明 |
| :--- | :--- | :--- | :--- | :--- |
| `HmacSha256` | `BLOCK_SIZE` | `usize` | `64` | 内部 `Sha256` のブロックサイズ（バイト単位） |
| `HmacSha256` | `TAG_SIZE` | `usize` | `32` | 生成される認証タグのサイズ（バイト単位） |
| `HmacSha384` | `BLOCK_SIZE` | `usize` | `128` | 内部 `Sha384` のブロックサイズ（バイト単位） |
| `HmacSha384` | `TAG_SIZE` | `usize` | `48` | 生成される認証タグのサイズ（バイト単位） |
| `HmacSha512` | `BLOCK_SIZE` | `usize` | `128` | 内部 `Sha512` のブロックサイズ（バイト単位） |
| `HmacSha512` | `TAG_SIZE` | `usize` | `64` | 生成される認証タグのサイズ（バイト単位） |
| `HmacSha1` | `BLOCK_SIZE` | `usize` | `64` | 内部 `Sha1` のブロックサイズ（バイト単位） |
| `HmacSha1` | `TAG_SIZE` | `usize` | `20` | 生成される認証タグのサイズ（バイト単位） |

---

## 実装トレイト一覧

4 型すべてに以下のトレイトが実装されています。

* `Clone` — 初期化済み鍵状態やストリーミング途中の状態を複製します。
* `core::fmt::Debug` — `"HmacSha256([REDACTED])"` / `"HmacSha384([REDACTED])"` / `"HmacSha512([REDACTED])"` / `"HmacSha1([REDACTED])"` を出力します。

---

## メソッド一覧

### `HmacSha256` メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `HmacSha256::new` | `new HMACSHA256(byte[])` | `HmacSha256` | 指定した秘密鍵からインスタンスを生成します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha256_new) |
| `update` | `IncrementalHash.AppendData` | `()` | メッセージチャンクを追加して状態を更新します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha256_update) |
| `finalize` | `IncrementalHash.GetHashAndReset` 相当 | `[u8; 32]` | 計算を確定して 32 バイトのタグを返します（内部状態消去） | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha256_finalize) |
| `finalize_reset` | `IncrementalHash.GetCurrentHash` + リセット | `[u8; 32]` | タグを返し、同一鍵の初期状態へリセットします | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha256_finalize_reset) |
| `reset` | 独自拡張 | `()` | 内部状態を同一鍵の初期状態へリセットします | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha256_reset) |
| `verify` | 独自拡張（定数時間比較） | [`CryptoResult<()>`](./types/CryptoError.md) | ストリーミング計算したタグと期待値を定数時間比較します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha256_verify) |
| `HmacSha256::mac` | `HMACSHA256.HashData` | `[u8; 32]` | 鍵とデータからタグをワンショット計算します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha256_mac) |
| `HmacSha256::verify_tag` | `HMACSHA256.HashData` + `FixedTimeEquals` | [`CryptoResult<()>`](./types/CryptoError.md) | 鍵・データから計算したタグと期待値を定数時間比較します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha256_verify_tag) |

### `HmacSha384` メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `HmacSha384::new` | `new HMACSHA384(byte[])` | `HmacSha384` | 指定した秘密鍵からインスタンスを生成します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha384_new) |
| `update` | `IncrementalHash.AppendData` | `()` | メッセージチャンクを追加して状態を更新します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha384_update) |
| `finalize` | `IncrementalHash.GetHashAndReset` 相当 | `[u8; 48]` | 計算を確定して 48 バイトのタグを返します（内部状態消去） | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha384_finalize) |
| `finalize_reset` | `IncrementalHash.GetCurrentHash` + リセット | `[u8; 48]` | タグを返し、同一鍵の初期状態へリセットします | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha384_finalize_reset) |
| `reset` | 独自拡張 | `()` | 内部状態を同一鍵の初期状態へリセットします | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha384_reset) |
| `verify` | 独自拡張（定数時間比較） | [`CryptoResult<()>`](./types/CryptoError.md) | ストリーミング計算したタグと期待値を定数時間比較します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha384_verify) |
| `HmacSha384::mac` | `HMACSHA384.HashData` | `[u8; 48]` | 鍵とデータからタグをワンショット計算します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha384_mac) |
| `HmacSha384::verify_tag` | `HMACSHA384.HashData` + `FixedTimeEquals` | [`CryptoResult<()>`](./types/CryptoError.md) | 鍵・データから計算したタグと期待値を定数時間比較します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha384_verify_tag) |

### `HmacSha512` メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `HmacSha512::new` | `new HMACSHA512(byte[])` | `HmacSha512` | 指定した秘密鍵からインスタンスを生成します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha512_new) |
| `update` | `IncrementalHash.AppendData` | `()` | メッセージチャンクを追加して状態を更新します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha512_update) |
| `finalize` | `IncrementalHash.GetHashAndReset` 相当 | `[u8; 64]` | 計算を確定して 64 バイトのタグを返します（内部状態消去） | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha512_finalize) |
| `finalize_reset` | `IncrementalHash.GetCurrentHash` + リセット | `[u8; 64]` | タグを返し、同一鍵の初期状態へリセットします | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha512_finalize_reset) |
| `reset` | 独自拡張 | `()` | 内部状態を同一鍵の初期状態へリセットします | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha512_reset) |
| `verify` | 独自拡張（定数時間比較） | [`CryptoResult<()>`](./types/CryptoError.md) | ストリーミング計算したタグと期待値を定数時間比較します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha512_verify) |
| `HmacSha512::mac` | `HMACSHA512.HashData` | `[u8; 64]` | 鍵とデータからタグをワンショット計算します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha512_mac) |
| `HmacSha512::verify_tag` | `HMACSHA512.HashData` + `FixedTimeEquals` | [`CryptoResult<()>`](./types/CryptoError.md) | 鍵・データから計算したタグと期待値を定数時間比較します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha512_verify_tag) |

### `HmacSha1` メソッド一覧（レガシー/PBKDF2 互換限定）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `HmacSha1::new` | `new HMACSHA1(byte[])` | `HmacSha1` | 指定した秘密鍵からインスタンスを生成します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha1_new) |
| `update` | `IncrementalHash.AppendData` | `()` | メッセージチャンクを追加して状態を更新します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha1_update) |
| `finalize` | `IncrementalHash.GetHashAndReset` 相当 | `[u8; 20]` | 計算を確定して 20 バイトのタグを返します（内部状態消去） | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha1_finalize) |
| `finalize_reset` | `IncrementalHash.GetCurrentHash` + リセット | `[u8; 20]` | タグを返し、同一鍵の初期状態へリセットします | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha1_finalize_reset) |
| `reset` | 独自拡張 | `()` | 内部状態を同一鍵の初期状態へリセットします | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha1_reset) |
| `verify` | 独自拡張（定数時間比較） | [`CryptoResult<()>`](./types/CryptoError.md) | ストリーミング計算したタグと期待値を定数時間比較します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha1_verify) |
| `HmacSha1::mac` | `HMACSHA1.HashData` | `[u8; 20]` | 鍵とデータからタグをワンショット計算します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha1_mac) |
| `HmacSha1::verify_tag` | `HMACSHA1.HashData` + `FixedTimeEquals` | [`CryptoResult<()>`](./types/CryptoError.md) | 鍵・データから計算したタグと期待値を定数時間比較します | [例](../../examples/System.Security.Cryptography/Hmac.md#hmacsha1_verify_tag) |

---

## メソッド詳細

### hmacsha256_new

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha256_new)

```rust
pub fn new(key: &[u8]) -> Self
```

指定された秘密鍵 `key` から `HmacSha256` インスタンスを生成します。

* **引数：**
  * `key: &[u8]` — 任意の長さの秘密鍵バイト列
* **戻り値：** 初期化された `HmacSha256` インスタンス
* **境界挙動：**
  * `key.len() > 64`（`BLOCK_SIZE` 超過）の場合は事前に `Sha256::hash(key)` で 32 バイトへ圧縮し、元ハッシュ値の一時バッファを `zeroize_bytes` で消去してからパディングします。
  * `key` が空スライスや 64 バイト未満の場合は、残りのブロック領域を `0x00` でパディングします。内部で生成した `ipad` / `opad` ブロックも初期化完了直後にゼロクリアされます。

### hmacsha256_update

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha256_update)

```rust
pub fn update(&mut self, data: &[u8])
```

メッセージデータのチャンクを追加し、内部ハッシュ状態をストリーミング更新します。

* **引数：**
  * `data: &[u8]` — 認証対象データのチャンク（空スライス可）
* **戻り値：** `()`

### hmacsha256_finalize

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha256_finalize)

```rust
pub fn finalize(mut self) -> [u8; 32]
```

これまでの `update` 内容を確定して 32 バイトの HMAC-SHA-256 認証タグを返します。`self` を消費し、計算完了時に内部ハッシュ状態と中間ダイジェストはゼロ消去されます。

* **引数：** `self`（所有権を移動）
* **戻り値：** 32 バイト（`HmacSha256::TAG_SIZE`）の認証タグ `[u8; 32]`

### hmacsha256_finalize_reset

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha256_finalize_reset)

```rust
pub fn finalize_reset(&mut self) -> [u8; 32]
```

現在のメッセージに対する HMAC-SHA-256 認証タグを計算して返却し、同時に `self` の内部状態を同一鍵の初期状態へリセットします。同一鍵で連続して複数のメッセージを認証する場合に鍵スケジュール（ipad/opad）の再計算を省けます。

* **引数：** `&mut self`
* **戻り値：** 32 バイトの認証タグ `[u8; 32]`

### hmacsha256_reset

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha256_reset)

```rust
pub fn reset(&mut self)
```

それまでに `update` された未確定データを破棄し、インスタンスを同一鍵の初期状態へ戻します。

* **引数：** `&mut self`
* **戻り値：** `()`

### hmacsha256_verify

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha256_verify)

```rust
pub fn verify(self, expected_tag: &[u8]) -> CryptoResult<()>
```

内部状態を確定してタグを算出し、期待されるタグ `expected_tag` と [`fixed_time_eq`](./Zeroizing.md#fixed_time_eq) による定数時間比較で検証します。計算後の一時タグバッファは検証直後にゼロクリアされます。

* **引数：**
  * `expected_tag: &[u8]` — 検証対象の期待タグ（通常 32 バイト）
* **戻り値：** 一致した場合は `Ok(())`
* **エラー条件：** `expected_tag` の長さが 32 バイトでない場合、または値が一致しない場合は [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します。

### hmacsha256_mac

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha256_mac)

```rust
pub fn mac(key: &[u8], data: &[u8]) -> [u8; 32]
```

指定された秘密鍵 `key` とメッセージ `data` から HMAC-SHA-256 認証タグをワンショットで計算します。

* **引数：**
  * `key: &[u8]` — 秘密鍵バイト列
  * `data: &[u8]` — 認証対象データ全体
* **戻り値：** 32 バイトの認証タグ `[u8; 32]`

### hmacsha256_verify_tag

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha256_verify_tag)

```rust
pub fn verify_tag(key: &[u8], data: &[u8], expected_tag: &[u8]) -> CryptoResult<()>
```

`key` と `data` からワンショットで HMAC-SHA-256 を算出し、`expected_tag` と定数時間で比較検証します。

* **引数：**
  * `key: &[u8]` — 秘密鍵バイト列
  * `data: &[u8]` — 認証対象データ全体
  * `expected_tag: &[u8]` — 検証対象の認証タグ
* **戻り値：** 一致した場合は `Ok(())`
* **エラー条件：** 長さ不一致またはタグ不一致時に [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します。

---

### hmacsha384_new

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha384_new)

```rust
pub fn new(key: &[u8]) -> Self
```

指定された秘密鍵 `key` から `HmacSha384` インスタンスを生成します。

* **引数：**
  * `key: &[u8]` — 任意の長さの秘密鍵バイト列
* **戻り値：** 初期化された `HmacSha384` インスタンス
* **境界挙動：** `key.len() > 128`（`BLOCK_SIZE` 超過）の場合は `Sha384::hash(key)` で 48 バイトへ圧縮してからパディングし、一時鍵バッファをすべてゼロ消去します。

### hmacsha384_update

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha384_update)

```rust
pub fn update(&mut self, data: &[u8])
```

メッセージチャンクを追加し、`HmacSha384` の内部状態を更新します。

* **引数：**
  * `data: &[u8]` — 認証対象データのチャンク
* **戻り値：** `()`

### hmacsha384_finalize

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha384_finalize)

```rust
pub fn finalize(mut self) -> [u8; 48]
```

計算を確定して 48 バイトの HMAC-SHA-384 認証タグを返します（完了時に内部状態は消去されます）。

* **引数：** `self`
* **戻り値：** 48 バイト（`HmacSha384::TAG_SIZE`）の認証タグ `[u8; 48]`

### hmacsha384_finalize_reset

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha384_finalize_reset)

```rust
pub fn finalize_reset(&mut self) -> [u8; 48]
```

計算を確定して 48 バイトの認証タグを返し、同一鍵の初期状態へリセットします。

* **引数：** `&mut self`
* **戻り値：** 48 バイトの認証タグ `[u8; 48]`

### hmacsha384_reset

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha384_reset)

```rust
pub fn reset(&mut self)
```

内部状態を同一鍵の初期状態へリセットし、途中の `update` 入力を破棄します。

* **引数：** `&mut self`
* **戻り値：** `()`

### hmacsha384_verify

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha384_verify)

```rust
pub fn verify(self, expected_tag: &[u8]) -> CryptoResult<()>
```

算出した 48 バイトタグと `expected_tag` を定数時間で比較検証します。

* **引数：**
  * `expected_tag: &[u8]` — 検証対象の認証タグ（48 バイト）
* **戻り値：** 一致時は `Ok(())`
* **エラー条件：** 長さ不一致またはタグ不一致時に [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します。

### hmacsha384_mac

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha384_mac)

```rust
pub fn mac(key: &[u8], data: &[u8]) -> [u8; 48]
```

指定された鍵 `key` とデータ `data` から HMAC-SHA-384 タグをワンショットで計算します。

* **引数：**
  * `key: &[u8]` — 秘密鍵バイト列
  * `data: &[u8]` — 認証対象データ
* **戻り値：** 48 バイトの認証タグ `[u8; 48]`

### hmacsha384_verify_tag

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha384_verify_tag)

```rust
pub fn verify_tag(key: &[u8], data: &[u8], expected_tag: &[u8]) -> CryptoResult<()>
```

`key` と `data` から HMAC-SHA-384 を計算し、`expected_tag` と定数時間で比較検証します。

* **引数：**
  * `key: &[u8]` — 秘密鍵バイト列
  * `data: &[u8]` — 認証対象データ
  * `expected_tag: &[u8]` — 検証対象の認証タグ
* **戻り値：** 一致時は `Ok(())`
* **エラー条件：** 不一致または長さ不一致時は [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します。

---

### hmacsha512_new

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha512_new)

```rust
pub fn new(key: &[u8]) -> Self
```

指定された秘密鍵 `key` から `HmacSha512` インスタンスを生成します。

* **引数：**
  * `key: &[u8]` — 任意の長さの秘密鍵バイト列
* **戻り値：** 初期化された `HmacSha512` インスタンス
* **境界挙動：** `key.len() > 128`（`BLOCK_SIZE` 超過）の場合は `Sha512::hash(key)` で 64 バイトへ圧縮してからパディングし、一時鍵バッファをすべてゼロ消去します。

### hmacsha512_update

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha512_update)

```rust
pub fn update(&mut self, data: &[u8])
```

メッセージチャンクを追加し、`HmacSha512` の内部状態を更新します。

* **引数：**
  * `data: &[u8]` — 認証対象データのチャンク
* **戻り値：** `()`

### hmacsha512_finalize

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha512_finalize)

```rust
pub fn finalize(mut self) -> [u8; 64]
```

計算を確定して 64 バイトの HMAC-SHA-512 認証タグを返します（完了時に内部状態は消去されます）。

* **引数：** `self`
* **戻り値：** 64 バイト（`HmacSha512::TAG_SIZE`）の認証タグ `[u8; 64]`

### hmacsha512_finalize_reset

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha512_finalize_reset)

```rust
pub fn finalize_reset(&mut self) -> [u8; 64]
```

計算を確定して 64 バイトの認証タグを返し、同一鍵の初期状態へリセットします。

* **引数：** `&mut self`
* **戻り値：** 64 バイトの認証タグ `[u8; 64]`

### hmacsha512_reset

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha512_reset)

```rust
pub fn reset(&mut self)
```

内部状態を同一鍵の初期状態へリセットし、途中の `update` 入力を破棄します。

* **引数：** `&mut self`
* **戻り値：** `()`

### hmacsha512_verify

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha512_verify)

```rust
pub fn verify(self, expected_tag: &[u8]) -> CryptoResult<()>
```

算出した 64 バイトタグと `expected_tag` を定数時間で比較検証します。

* **引数：**
  * `expected_tag: &[u8]` — 検証対象の認証タグ（64 バイト）
* **戻り値：** 一致時は `Ok(())`
* **エラー条件：** 長さ不一致またはタグ不一致時に [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します。

### hmacsha512_mac

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha512_mac)

```rust
pub fn mac(key: &[u8], data: &[u8]) -> [u8; 64]
```

指定された鍵 `key` とデータ `data` から HMAC-SHA-512 タグをワンショットで計算します。

* **引数：**
  * `key: &[u8]` — 秘密鍵バイト列
  * `data: &[u8]` — 認証対象データ
* **戻り値：** 64 バイトの認証タグ `[u8; 64]`

### hmacsha512_verify_tag

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha512_verify_tag)

```rust
pub fn verify_tag(key: &[u8], data: &[u8], expected_tag: &[u8]) -> CryptoResult<()>
```

`key` と `data` から HMAC-SHA-512 を計算し、`expected_tag` と定数時間で比較検証します。

* **引数：**
  * `key: &[u8]` — 秘密鍵バイト列
  * `data: &[u8]` — 認証対象データ
  * `expected_tag: &[u8]` — 検証対象の認証タグ
* **戻り値：** 一致時は `Ok(())`
* **エラー条件：** 不一致または長さ不一致時は [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します。

---

### hmacsha1_new

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha1_new)

```rust
pub fn new(key: &[u8]) -> Self
```

指定された秘密鍵 `key` から `HmacSha1` インスタンスを生成します（レガシープロトコルおよび PBKDF2-HMAC-SHA1 互換用途限定）。新規の認証用途には `HmacSha256` / `HmacSha384` / `HmacSha512` を使用してください。

* **引数：**
  * `key: &[u8]` — 任意の長さの秘密鍵バイト列
* **戻り値：** 初期化された `HmacSha1` インスタンス
* **境界挙動：** `key.len() > 64`（`BLOCK_SIZE` 超過）の場合は `Sha1::hash(key)` で 20 バイトへ圧縮してからパディングし、一時鍵バッファをすべてゼロ消去します。

### hmacsha1_update

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha1_update)

```rust
pub fn update(&mut self, data: &[u8])
```

メッセージチャンクを追加し、`HmacSha1` の内部状態を更新します。

* **引数：**
  * `data: &[u8]` — 認証対象データのチャンク
* **戻り値：** `()`

### hmacsha1_finalize

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha1_finalize)

```rust
pub fn finalize(mut self) -> [u8; 20]
```

計算を確定して 20 バイトの HMAC-SHA-1 認証タグを返します（完了時に内部状態は消去されます）。

* **引数：** `self`
* **戻り値：** 20 バイト（`HmacSha1::TAG_SIZE`）の認証タグ `[u8; 20]`

### hmacsha1_finalize_reset

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha1_finalize_reset)

```rust
pub fn finalize_reset(&mut self) -> [u8; 20]
```

計算を確定して 20 バイトの認証タグを返し、同一鍵の初期状態へリセットします。

* **引数：** `&mut self`
* **戻り値：** 20 バイトの認証タグ `[u8; 20]`

### hmacsha1_reset

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha1_reset)

```rust
pub fn reset(&mut self)
```

内部状態を同一鍵の初期状態へリセットし、途中の `update` 入力を破棄します。

* **引数：** `&mut self`
* **戻り値：** `()`

### hmacsha1_verify

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha1_verify)

```rust
pub fn verify(self, expected_tag: &[u8]) -> CryptoResult<()>
```

算出した 20 バイトタグと `expected_tag` を定数時間で比較検証します。

* **引数：**
  * `expected_tag: &[u8]` — 検証対象の認証タグ（20 バイト）
* **戻り値：** 一致時は `Ok(())`
* **エラー条件：** 長さ不一致またはタグ不一致時に [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します。

### hmacsha1_mac

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha1_mac)

```rust
pub fn mac(key: &[u8], data: &[u8]) -> [u8; 20]
```

指定された鍵 `key` とデータ `data` から HMAC-SHA-1 タグをワンショットで計算します（レガシー/PBKDF2 互換限定）。

* **引数：**
  * `key: &[u8]` — 秘密鍵バイト列
  * `data: &[u8]` — 認証対象データ
* **戻り値：** 20 バイトの認証タグ `[u8; 20]`

### hmacsha1_verify_tag

[コード例を見る](../../examples/System.Security.Cryptography/Hmac.md#hmacsha1_verify_tag)

```rust
pub fn verify_tag(key: &[u8], data: &[u8], expected_tag: &[u8]) -> CryptoResult<()>
```

`key` と `data` から HMAC-SHA-1 を計算し、`expected_tag` と定数時間で比較検証します（レガシー/PBKDF2 互換限定）。

* **引数：**
  * `key: &[u8]` — 秘密鍵バイト列
  * `data: &[u8]` — 認証対象データ
  * `expected_tag: &[u8]` — 検証対象の認証タグ
* **戻り値：** 一致時は `Ok(())`
* **エラー条件：** 不一致または長さ不一致時は [`CryptoErrorKind::AuthenticationFailed`](./types/CryptoError.md) を返します。
