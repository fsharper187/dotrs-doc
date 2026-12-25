[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > Keccak256 ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/Keccak256.md)

# Keccak256

Ethereum 互換の元仕様 Keccak-256 ハッシュ計算機です。Pure Safe Rust で実装されており、Keccak-f[1600] スポンジ構造（rate = 136 バイト、ドメイン分離サフィックス **`0x01`**）により 256 ビット（32 バイト）のダイジェストを算出します。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張 — `.NET 11` 標準 BCL 非搭載）
* **必要な Cargo Feature：** `crypto`
* **導出・実装トレイト：** `Clone`, `Default`, `core::fmt::Debug`, `Drop`

> [!NOTE]
> **`Sha3_256`（NIST FIPS 202）との重要な違い**
> * **ドメイン分離サフィックスの差異：** `Keccak256` は Ethereum 互換の旧パディング規則（開始バイト **`0x01`**、最終バイト `|= 0x80`）を使用します。NIST FIPS 202 準拠の [`Sha3_256`](./Sha3_256.md)（開始バイト **`0x06`**、最終バイト `|= 0x80`）とは**同じ入力でも完全に異なる 32 バイトダイジェストを出力します**。
> * **用途の選択：** Ethereum アドレス計算・Solidity `keccak256` 互換用途には `Keccak256` を、NIST 標準準拠の汎用ハッシュには [`Sha3_256`](./Sha3_256.md) を使用してください。
> * **`Debug` 出力のマスク化：** 常に `"Keccak256([REDACTED])"` を出力します。

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `BLOCK_SIZE` | `usize` | `136` — Keccak-256 のブロックサイズ（スポンジ rate・バイト単位） |
| `OUTPUT_SIZE` | `usize` | `32` — 生成されるダイジェスト出力サイズ（バイト単位 / 256 bit） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | なし（独自拡張） | `Self` | 初期状態の `Keccak256` インスタンスを生成します（`const fn`） | [例](../../examples/System.Security.Cryptography/Keccak256.md#new) |
| `update` | なし（独自拡張） | `()` | 入力バイト列を追加してハッシュ状態を更新します | [例](../../examples/System.Security.Cryptography/Keccak256.md#update) |
| `finalize` | なし（独自拡張） | `[u8; 32]` | 計算を確定して 32 バイトのダイジェストを返し、状態を消去します | [例](../../examples/System.Security.Cryptography/Keccak256.md#finalize) |
| `finalize_reset` | なし（独自拡張） | `[u8; 32]` | ダイジェストを返したうえでインスタンスを初期状態へリセットします | [例](../../examples/System.Security.Cryptography/Keccak256.md#finalize_reset) |
| `reset` | なし（独自拡張） | `()` | 内部状態とバッファをゼロ消去して初期状態へ戻します | [例](../../examples/System.Security.Cryptography/Keccak256.md#reset) |
| `hash` | なし（独自拡張） | `[u8; 32]` | 入力バイト列の Keccak-256 ダイジェストをワンショットで計算します | [例](../../examples/System.Security.Cryptography/Keccak256.md#hash) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Security.Cryptography/Keccak256.md#new)

```rust
pub const fn new() -> Self
```

rate = `136`・ドメイン分離サフィックス = `0x01` で初期化された `Keccak256` インスタンスを生成します。`Default::default()` と等価です。

* **引数：** なし
* **戻り値：** 初期状態の `Keccak256` インスタンス

### update
[コード例を見る](../../examples/System.Security.Cryptography/Keccak256.md#update)

```rust
pub fn update(&mut self, data: &[u8])
```

入力バイト列 `data` をスポンジ状態へ吸収します。

* **引数：**
  * `data: &[u8]` — 追加する入力バイト列
* **戻り値：** なし
* **境界挙動：** 空スライスの場合は何もせず即座に戻ります。

### finalize
[コード例を見る](../../examples/System.Security.Cryptography/Keccak256.md#finalize)

```rust
pub fn finalize(mut self) -> [u8; Self::OUTPUT_SIZE]
```

Keccak-256 パディング（`0x01`〜`0x80`）を適用して 32 バイトのダイジェストを返し、内部状態をゼロ消去します。

* **引数：** なし（`self` を消費）
* **戻り値：** 32 バイトの Keccak-256 ダイジェスト配列 `[u8; 32]`

### finalize_reset
[コード例を見る](../../examples/System.Security.Cryptography/Keccak256.md#finalize_reset)

```rust
pub fn finalize_reset(&mut self) -> [u8; Self::OUTPUT_SIZE]
```

計算を確定して 32 バイトのダイジェストを返し、内部状態をゼロ消去して初期状態へリセットします。

* **引数：** なし
* **戻り値：** 32 バイトの Keccak-256 ダイジェスト配列 `[u8; 32]`

### reset
[コード例を見る](../../examples/System.Security.Cryptography/Keccak256.md#reset)

```rust
pub fn reset(&mut self)
```

内部状態とバッファをゼロ消去し、初期状態へ戻します。

* **引数：** なし
* **戻り値：** なし

### hash
[コード例を見る](../../examples/System.Security.Cryptography/Keccak256.md#hash)

```rust
pub fn hash(data: &[u8]) -> [u8; Self::OUTPUT_SIZE]
```

入力バイト列 `data` の Keccak-256 ダイジェストをワンショットで計算します。

* **引数：**
  * `data: &[u8]` — ハッシュを計算する入力バイト列
* **戻り値：** 32 バイトの Keccak-256 ダイジェスト配列 `[u8; 32]`
