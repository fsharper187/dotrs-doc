[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > Shake128 ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/Shake128.md)

# Shake128

NIST FIPS 202 準拠の SHAKE128 拡張可能出力関数（XOF）です。Pure Safe Rust で実装されており、Keccak-f[1600] スポンジ構造（rate = 168 バイト、ドメイン分離サフィックス `0x1F`）により任意長の擬似乱数出力ストリームを生成します。

ワンショット抽出（`hash` / `hash_into` / `hash_to_vec`）と、ストリーミング吸収（`update` / `try_update`）→ 自動遷移・分割連続抽出（`squeeze` / `squeeze_to_vec` / `finalize_boxed`）の双方に対応しています。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Security.Cryptography.Shake128`
* **必要な Cargo Feature：** `crypto`
* **導出・実装トレイト：** `Clone`, `Default`, `core::fmt::Debug`, `Drop`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外なしの分割連続 `squeeze`：** `squeeze` を何回に分けて呼び出しても、一括抽出したバイト列と完全に同一のストリームが得られます。
> * **`update` と `try_update` の分離：** 搾り出し（`squeeze`）開始後に `update` を呼び出した場合、状態破壊を防ぐため吸収を無視します。例外相当のエラー検知が必要な場合は [`CryptoResult<()>`](./types/CryptoError.md) を返す `try_update` を使用してください。
> * **自動ゼロ化と `Debug` 秘匿：** `reset` および `Drop` 時に内部スポンジ状態をゼロ消去し、`Debug` 出力は常に `"Shake128([REDACTED])"` とします。

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `BLOCK_SIZE` | `usize` | `168` — SHAKE128 のブロックサイズ（スポンジ rate・バイト単位） |
| `RATE` | `usize` | `168` — スポンジ rate（バイト単位） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new Shake128()` | `Self` | 初期状態の `Shake128` インスタンスを生成します（`const fn`） | [例](../../examples/System.Security.Cryptography/Shake128.md#new) |
| `is_squeezing` | 独自拡張 | `bool` | 搾り出しフェーズへ遷移済みかを返します（`const fn`） | [例](../../examples/System.Security.Cryptography/Shake128.md#is_squeezing) |
| `update` | `AppendData(ReadOnlySpan<byte>)` | `()` | 入力バイト列を追加吸収します（squeeze 開始後は無視） | [例](../../examples/System.Security.Cryptography/Shake128.md#update) |
| `try_update` | `AppendData`（エラー検出版） | [`CryptoResult<()>`](./types/CryptoError.md) | 入力を吸収し、squeeze 開始後はエラーを返します | [例](../../examples/System.Security.Cryptography/Shake128.md#try_update) |
| `squeeze` | `GetHashAndReset` / `Read` 相当 | `()` | 必要に応じて自動遷移し、`out` の長さだけ連続抽出します | [例](../../examples/System.Security.Cryptography/Shake128.md#squeeze) |
| `squeeze_to_vec` | 独自拡張 | `Vec<u8>` | 必要に応じて自動遷移し、`output_len` バイトを `Vec<u8>` で抽出します | [例](../../examples/System.Security.Cryptography/Shake128.md#squeeze_to_vec) |
| `finalize_boxed` | `GetCurrentHash(int)`（消費版） | `Vec<u8>` | 計算を確定して `output_len` バイトを抽出し、状態を消去します | [例](../../examples/System.Security.Cryptography/Shake128.md#finalize_boxed) |
| `reset` | `Reset` | `()` | 内部状態をゼロ消去し、吸収フェーズ初期状態へ戻します | [例](../../examples/System.Security.Cryptography/Shake128.md#reset) |
| `hash` | `Shake128.HashData`（固定長配列版） | `[u8; N]` | ワンショットで固定長 `N` バイトの XOF 出力を返します | [例](../../examples/System.Security.Cryptography/Shake128.md#hash) |
| `hash_into` | `Shake128.HashData(src, dst)` | `()` | ワンショットで `out` の長さ分の XOF 出力を書き込みます | [例](../../examples/System.Security.Cryptography/Shake128.md#hash_into) |
| `hash_to_vec` | `Shake128.HashData(src, int)` | `Vec<u8>` | ワンショットで `output_len` バイトの XOF 出力を返します | [例](../../examples/System.Security.Cryptography/Shake128.md#hash_to_vec) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Security.Cryptography/Shake128.md#new)

```rust
pub const fn new() -> Self
```

rate = `168`・ドメイン分離サフィックス = `0x1F` で初期化された `Shake128` インスタンスを生成します。

* **引数：** なし
* **戻り値：** 吸収フェーズ初期状態の `Shake128` インスタンス

### is_squeezing
[コード例を見る](../../examples/System.Security.Cryptography/Shake128.md#is_squeezing)

```rust
pub const fn is_squeezing(&self) -> bool
```

インスタンスが搾り出し（`squeeze`）フェーズへ遷移済みかどうかを返します。

* **引数：** `&self`
* **戻り値：** 遷移済みの場合は `true`、吸収フェーズの場合は `false`

### update
[コード例を見る](../../examples/System.Security.Cryptography/Shake128.md#update)

```rust
pub fn update(&mut self, data: &[u8])
```

入力バイト列 `data` を吸収します。既に `squeeze` 開始後の場合は状態破壊を防ぐため吸収を無視します。

* **引数：**
  * `data: &[u8]` — 吸収する入力バイト列
* **戻り値：** なし

### try_update
[コード例を見る](../../examples/System.Security.Cryptography/Shake128.md#try_update)

```rust
pub fn try_update(&mut self, data: &[u8]) -> CryptoResult<()>
```

入力バイト列 `data` を吸収します。既に `squeeze` 開始後の場合は [`CryptoErrorKind::InvalidParameter`](./types/CryptoError.md) を返します。

* **引数：**
  * `data: &[u8]` — 吸収する入力バイト列
* **戻り値：** 吸収成功時は `Ok(())`
* **エラー条件：** `squeeze` 開始後に呼び出された場合：[`CryptoErrorKind::InvalidParameter`](./types/CryptoError.md)

### squeeze
[コード例を見る](../../examples/System.Security.Cryptography/Shake128.md#squeeze)

```rust
pub fn squeeze(&mut self, out: &mut [u8])
```

吸収フェーズ中であれば FIPS 202 `0x1F`〜`0x80` パディングを適用して搾り出しフェーズへ自動遷移し、`out` の長さだけ出力バイト列を連続抽出します。

* **引数：**
  * `out: &mut [u8]` — 抽出先バッファ（空スライス可）
* **戻り値：** なし
* **境界挙動：** 複数回に分割して呼び出しても、一括抽出と完全に同一のストリームになります。

### squeeze_to_vec
[コード例を見る](../../examples/System.Security.Cryptography/Shake128.md#squeeze_to_vec)

```rust
pub fn squeeze_to_vec(&mut self, output_len: usize) -> Vec<u8>
```

必要に応じて搾り出しフェーズへ自動遷移し、`output_len` バイトを新しい `Vec<u8>` として連続抽出します。

* **引数：**
  * `output_len: usize` — 抽出バイト数
* **戻り値：** 抽出された `output_len` バイトの `Vec<u8>`

### finalize_boxed
[コード例を見る](../../examples/System.Security.Cryptography/Shake128.md#finalize_boxed)

```rust
pub fn finalize_boxed(mut self, output_len: usize) -> Vec<u8>
```

計算を確定して `output_len` バイトを抽出し、`Drop` 時に内部状態をゼロ消去します。

* **引数：**
  * `output_len: usize` — 抽出バイト数
* **戻り値：** 抽出された `Vec<u8>`

### reset
[コード例を見る](../../examples/System.Security.Cryptography/Shake128.md#reset)

```rust
pub fn reset(&mut self)
```

内部状態とバッファをゼロ消去し、吸収フェーズの初期状態へ戻します。

* **引数：** なし
* **戻り値：** なし

### hash
[コード例を見る](../../examples/System.Security.Cryptography/Shake128.md#hash)

```rust
pub fn hash<const N: usize>(data: &[u8]) -> [u8; N]
```

入力バイト列 `data` から固定長 `N` バイトの SHAKE128 出力をワンショットで生成します。

* **引数：**
  * `data: &[u8]` — 入力バイト列
* **戻り値：** `N` バイトの固定長配列 `[u8; N]`

### hash_into
[コード例を見る](../../examples/System.Security.Cryptography/Shake128.md#hash_into)

```rust
pub fn hash_into(data: &[u8], out: &mut [u8])
```

入力バイト列 `data` から `out` の長さ分の SHAKE128 出力をワンショットで書き込みます。

* **引数：**
  * `data: &[u8]` — 入力バイト列
  * `out: &mut [u8]` — 出力先バッファ
* **戻り値：** なし

### hash_to_vec
[コード例を見る](../../examples/System.Security.Cryptography/Shake128.md#hash_to_vec)

```rust
pub fn hash_to_vec(data: &[u8], output_len: usize) -> Vec<u8>
```

入力バイト列 `data` から `output_len` バイトの SHAKE128 出力を `Vec<u8>` として生成します。

* **引数：**
  * `data: &[u8]` — 入力バイト列
  * `output_len: usize` — 出力バイト数
* **戻り値：** 抽出された `Vec<u8>`
