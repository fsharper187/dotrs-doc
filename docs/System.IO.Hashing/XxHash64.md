[仕様トップ](../index.md) > [System.IO.Hashing](./index.md) > XxHash64 ｜ [このクラスのコード例一覧へ](../../examples/System.IO.Hashing/XxHash64.md)

# XxHash64

公式 xxHash64 仕様に準拠した Pure Safe Rust の高速・非暗号 64 bit ハッシュ計算機です。32 バイトストライプの 4 レーンアキュムレータと 32 バイト固定長内部バッファにより、ヒープ確保なしで任意サイズ分割のストリーミング計算およびワンショット計算を行えます。

* **名前空間：** `dotrs::System::IO::Hashing::XxHash64`
* **対応する .NET 11 型：** `System.IO.Hashing.XxHash64`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **直接 `u64` / `[u8; 8]` 返却：** .NET の `NonCryptographicHashAlgorithm` 基底クラス準拠 API（`byte[]` や `Span<byte>` への書き込み）と異なり、`u64` およびエンディアン明示の固定長配列 `[u8; 8]`（`finalize_le_bytes` / `finalize_be_bytes`）を直接返します。
> * **シード値の保持と切り替え：** `with_seed(seed)` で初期化したインスタンスは `reset()` 呼び出し時もそのシード値を維持し、`reset_with_seed(seed)` で別のシード値へ切り替えられます。
> * **`Copy` 非実装と非破壊参照：** 内部に 32 バイトバッファを持つため `Copy` は実装せず `Clone` のみ実装しています。`finalize*` は所有権を消費するため、途中の値を確認する場合は `current_hash_u64(&self)` または `clone()` を使用してください。
> * **非暗号用途限定：** xxHash64 はチェックサム・ハッシュ分布・データ重複排除向けの高速ハッシュであり、暗号学的衝突耐性は持ちません。セキュリティ用途には `System::Security::Cryptography::Sha256` 等を使用してください。

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct XxHash64 { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：** `Default`（`XxHash64::new()` を返します）

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new XxHash64()` | `Self` | シード `0` で初期化して生成（`const fn`） | [例](../../examples/System.IO.Hashing/XxHash64.md#new) |
| `with_seed` | `new XxHash64(long seed)` | `Self` | 指定シード値 `u64` で初期化して生成（`const fn`） | [例](../../examples/System.IO.Hashing/XxHash64.md#with_seed) |
| `update` | `Append(ReadOnlySpan<byte>)` | `()` | 入力バイト列を追加して内部状態を更新 | [例](../../examples/System.IO.Hashing/XxHash64.md#update) |
| `reset` | `Reset()` | `()` | 現在のシード値を維持したまま初期状態へリセット | [例](../../examples/System.IO.Hashing/XxHash64.md#reset) |
| `reset_with_seed` | なし（dotrs 独自拡張） | `()` | 新しいシード値を設定して初期状態へリセット | [例](../../examples/System.IO.Hashing/XxHash64.md#reset_with_seed) |
| `current_hash_u64` | `GetCurrentHashAsUInt64()` | `u64` | 現在の状態から非破壊で xxHash64 値（`u64`）を算出 | [例](../../examples/System.IO.Hashing/XxHash64.md#current_hash_u64) |
| `finalize` | `GetCurrentHashAsUInt64()` 相当 | `u64` | 計算を確定して xxHash64 値（`u64`）を返却 | [例](../../examples/System.IO.Hashing/XxHash64.md#finalize) |
| `finalize_le_bytes` | `GetCurrentHash()` 相当 | `[u8; 8]` | 計算を確定してリトルエンディアン 8 バイト配列を返却 | [例](../../examples/System.IO.Hashing/XxHash64.md#finalize_le_bytes) |
| `finalize_be_bytes` | `GetCurrentHash()` 相当 | `[u8; 8]` | 計算を確定してビッグエンディアン 8 バイト配列を返却 | [例](../../examples/System.IO.Hashing/XxHash64.md#finalize_be_bytes) |
| `hash_to_u64` | `XxHash64.HashToUInt64(ReadOnlySpan<byte>)` | `u64` | シード `0` でバイト列の xxHash64 値をワンショット計算 | [例](../../examples/System.IO.Hashing/XxHash64.md#hash_to_u64) |
| `hash_with_seed_to_u64` | `XxHash64.HashToUInt64(ReadOnlySpan<byte>, long)` | `u64` | 指定シード値でバイト列の xxHash64 値をワンショット計算 | [例](../../examples/System.IO.Hashing/XxHash64.md#hash_with_seed_to_u64) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.IO.Hashing/XxHash64.md#new)

```rust
pub const fn new() -> Self
```

シード値 `0` で初期化した `XxHash64` インスタンスを生成します（`Self::with_seed(0)` と同等）。`const` コンテキストでも呼び出し可能です。

* **引数：** なし
* **戻り値：** シード `0` で初期化された `XxHash64`

### with_seed

[コード例を見る](../../examples/System.IO.Hashing/XxHash64.md#with_seed)

```rust
pub const fn with_seed(seed: u64) -> Self
```

指定した 64 bit シード値 `seed` で初期化した `XxHash64` インスタンスを生成します。

* **引数：**
  * `seed: u64` — ハッシュ計算に用いる 64 bit シード値
* **戻り値：** `seed` で初期化された `XxHash64`

### update

[コード例を見る](../../examples/System.IO.Hashing/XxHash64.md#update)

```rust
pub fn update(&mut self, data: &[u8])
```

入力バイト列 `data` を追加して内部状態を更新します。32 バイト単位のストライプ処理と内部バッファリングにより、入力をどのように分割して呼び出しても一括計算とビット単位で同一のハッシュを生成します。

* **引数：**
  * `data: &[u8]` — 追加するバイトスライス
* **戻り値：** なし
* **境界挙動：** 空スライス `&[]` を渡した場合は何もせず即座に戻ります。`total_len` の加算には `wrapping_add` を使用し、オーバーフローによるパニックは発生しません。

### reset

[コード例を見る](../../examples/System.IO.Hashing/XxHash64.md#reset)

```rust
pub fn reset(&mut self)
```

インスタンスが保持しているシード値をそのまま維持した状態で、内部の累積長・アキュムレータ・バッファを初期状態へリセットします。

* **引数：** なし
* **戻り値：** なし

### reset_with_seed

[コード例を見る](../../examples/System.IO.Hashing/XxHash64.md#reset_with_seed)

```rust
pub fn reset_with_seed(&mut self, seed: u64)
```

新しいシード値 `seed` を設定して内部状態を初期化します（`*self = Self::with_seed(seed)` と同等）。

* **引数：**
  * `seed: u64` — 新たに設定する 64 bit シード値
* **戻り値：** なし

### current_hash_u64

[コード例を見る](../../examples/System.IO.Hashing/XxHash64.md#current_hash_u64)

```rust
pub fn current_hash_u64(&self) -> u64
```

現在の内部状態（アキュムレータおよび 32 バイト未満の端数バッファ）を破壊せずに、現時点までの xxHash64 ハッシュ値（`u64`）を算出して返します。

* **引数：** なし
* **戻り値：** 現時点までのデータに対する xxHash64 値（`u64`）
* **境界挙動：** 呼び出し後も同じインスタンスへ `update` を続けて追加できます。

### finalize

[コード例を見る](../../examples/System.IO.Hashing/XxHash64.md#finalize)

```rust
pub fn finalize(self) -> u64
```

`self` を消費して xxHash64 ハッシュ値（`u64`）を確定・返却します。

* **引数：** なし
* **戻り値：** 確定した xxHash64 ハッシュ値（`u64`）

### finalize_le_bytes

[コード例を見る](../../examples/System.IO.Hashing/XxHash64.md#finalize_le_bytes)

```rust
pub fn finalize_le_bytes(self) -> [u8; 8]
```

`self` を消費して計算を確定し、リトルエンディアンの 8 バイト配列（`finalize().to_le_bytes()`）を返します。

* **引数：** なし
* **戻り値：** リトルエンディアン表現の `[u8; 8]`

### finalize_be_bytes

[コード例を見る](../../examples/System.IO.Hashing/XxHash64.md#finalize_be_bytes)

```rust
pub fn finalize_be_bytes(self) -> [u8; 8]
```

`self` を消費して計算を確定し、ビッグエンディアンの 8 バイト配列（`finalize().to_be_bytes()`）を返します。

* **引数：** なし
* **戻り値：** ビッグエンディアン表現の `[u8; 8]`

### hash_to_u64

[コード例を見る](../../examples/System.IO.Hashing/XxHash64.md#hash_to_u64)

```rust
pub fn hash_to_u64(data: &[u8]) -> u64
```

シード値 `0` を用いて、バイトスライス `data` 全体の xxHash64 ハッシュ値（`u64`）をワンショットで計算します。

* **引数：**
  * `data: &[u8]` — 対象のバイトスライス
* **戻り値：** xxHash64 ハッシュ値（`u64`）
* **境界挙動：** 公式テストベクタとして `b""` で `0xEF46_DB37_51D8_E999`、`b"abc"` で `0x44BC_2CF5_AD77_0999` を返します。

### hash_with_seed_to_u64

[コード例を見る](../../examples/System.IO.Hashing/XxHash64.md#hash_with_seed_to_u64)

```rust
pub fn hash_with_seed_to_u64(data: &[u8], seed: u64) -> u64
```

指定したシード値 `seed` を用いて、バイトスライス `data` 全体の xxHash64 ハッシュ値（`u64`）をワンショットで計算します。

* **引数：**
  * `data: &[u8]` — 対象のバイトスライス
  * `seed: u64` — 64 bit シード値
* **戻り値：** xxHash64 ハッシュ値（`u64`）
* **境界挙動：** `b""` と `seed = 0x9E37_79B1` の場合、`0xAC75_FDA2_929B_17EF` を返します。
