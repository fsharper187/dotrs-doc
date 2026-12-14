[仕様トップ](../index.md) > [System.IO.Hashing](./index.md) > Crc32 ｜ [このクラスのコード例一覧へ](../../examples/System.IO.Hashing/Crc32.md)

# Crc32

IEEE 802.3 多項式（`0xEDB8_8320`）に基づく Pure Safe Rust の CRC-32 チェックサム計算機です。静的 256 エントリ参照テーブルを用いて、追加ヒープ確保なしでワンショット計算および分割ストリーミング計算を実行できます。

* **名前空間：** `dotrs::System::IO::Hashing::Crc32`
* **対応する .NET 11 型：** `System.IO.Hashing.Crc32`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **軽量 `Copy` 値型と直接数値・固定長配列返却：** .NET の `NonCryptographicHashAlgorithm` 基底クラスを継承する参照型（`Append` / `GetCurrentHash` / `TryGetCurrentHash` で `byte[]` や `Span<byte>` へ出力）とは異なり、`dotrs` の `Crc32` は `Copy` 可能な軽量値型として設計されており、ヒープ確保なしで `u32` や `[u8; 4]` を直接返します。
> * **エンディアン明示 API：** .NET の `HashToUInt32` や `GetHashAndReset` に加え、リトルエンディアン（`finalize_le_bytes` / `hash_le_bytes`）とビッグエンディアン（`finalize_be_bytes` / `hash_be_bytes`）の出力メソッドを明示的に分離して提供しています。
> * **チェイン再開と `const fn`：** `with_initial(initial)` により既存の CRC-32 値から計算を継続できます。また `new`・`with_initial`・`current_hash_u32`・`finalize`・`finalize_le_bytes`・`finalize_be_bytes` はすべて `const fn` です。

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct Crc32 { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：** `Default`（`Crc32::new()` を返します）

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new Crc32()` | `Self` | 初期状態のインスタンスを生成（`const fn`） | [例](../../examples/System.IO.Hashing/Crc32.md#new) |
| `with_initial` | なし（dotrs 独自拡張） | `Self` | 既存の CRC-32 値からチェイン計算を再開（`const fn`） | [例](../../examples/System.IO.Hashing/Crc32.md#with_initial) |
| `update` | `Append(ReadOnlySpan<byte>)` | `()` | 入力バイト列を追加して内部状態を更新 | [例](../../examples/System.IO.Hashing/Crc32.md#update) |
| `reset` | `Reset()` | `()` | 内部状態を初期状態へリセット | [例](../../examples/System.IO.Hashing/Crc32.md#reset) |
| `current_hash_u32` | `GetCurrentHashAsUInt32()` | `u32` | 現在の確定前ハッシュ値を `u32` で取得（`const fn`） | [例](../../examples/System.IO.Hashing/Crc32.md#current_hash_u32) |
| `finalize` | `GetCurrentHashAsUInt32()` 相当 | `u32` | 計算を確定して CRC-32 値（`u32`）を返却（`const fn`） | [例](../../examples/System.IO.Hashing/Crc32.md#finalize) |
| `finalize_le_bytes` | `GetCurrentHash()` 相当 | `[u8; 4]` | 計算を確定してリトルエンディアン 4 バイト配列を返却（`const fn`） | [例](../../examples/System.IO.Hashing/Crc32.md#finalize_le_bytes) |
| `finalize_be_bytes` | `GetCurrentHash()` 相当 | `[u8; 4]` | 計算を確定してビッグエンディアン 4 バイト配列を返却（`const fn`） | [例](../../examples/System.IO.Hashing/Crc32.md#finalize_be_bytes) |
| `hash_to_u32` | `Crc32.HashToUInt32(ReadOnlySpan<byte>)` | `u32` | バイト列の CRC-32 値をワンショットで計算 | [例](../../examples/System.IO.Hashing/Crc32.md#hash_to_u32) |
| `hash_le_bytes` | `Crc32.Hash(ReadOnlySpan<byte>)` 相当 | `[u8; 4]` | バイト列の CRC-32 値をリトルエンディアン 4 バイト配列で返却 | [例](../../examples/System.IO.Hashing/Crc32.md#hash_le_bytes) |
| `hash_be_bytes` | `Crc32.Hash(ReadOnlySpan<byte>)` 相当 | `[u8; 4]` | バイト列の CRC-32 値をビッグエンディアン 4 バイト配列で返却 | [例](../../examples/System.IO.Hashing/Crc32.md#hash_be_bytes) |

---

## メソッド詳細

### new

[コード例を見る](../../examples/System.IO.Hashing/Crc32.md#new)

```rust
pub const fn new() -> Self
```

初期状態の `Crc32` インスタンスを生成します（内部状態を `!0u32` で初期化します）。`const` コンテキストでも呼び出し可能です。

* **引数：** なし
* **戻り値：** 初期状態の `Crc32`
* **境界挙動：** 何も `update` せずに `finalize()` を呼び出すと `0x0000_0000` を返します。

### with_initial

[コード例を見る](../../examples/System.IO.Hashing/Crc32.md#with_initial)

```rust
pub const fn with_initial(initial: u32) -> Self
```

既に計算済みの CRC-32 値 `initial` から続きのデータをチェイン計算するための `Crc32` インスタンスを生成します。

* **引数：**
  * `initial: u32` — 先行データの CRC-32 ハッシュ値
* **戻り値：** `initial` を引き継いだ `Crc32`（内部状態 `!initial`）
* **境界挙動：** `with_initial(0)` は `new()` と同等の状態になります。先行チャンクで `current_hash_u32()` を取得し、後続チャンクで `with_initial(mid)` から `update` した結果は、全体を一度に `update` した結果と一致します。

### update

[コード例を見る](../../examples/System.IO.Hashing/Crc32.md#update)

```rust
pub fn update(&mut self, data: &[u8])
```

入力バイト列 `data` を 1 バイトずつ処理し、CRC-32 の内部状態を更新します。任意の回数・任意のチャンク境界で分割呼び出しできます。

* **引数：**
  * `data: &[u8]` — 追加するバイトスライス
* **戻り値：** なし
* **境界挙動：** 空スライス `&[]` を渡しても状態は変化しません。

### reset

[コード例を見る](../../examples/System.IO.Hashing/Crc32.md#reset)

```rust
pub fn reset(&mut self)
```

内部状態を初期状態（`!0u32`）へ戻し、インスタンスを新しい計算に再利用できるようにします。

* **引数：** なし
* **戻り値：** なし

### current_hash_u32

[コード例を見る](../../examples/System.IO.Hashing/Crc32.md#current_hash_u32)

```rust
pub const fn current_hash_u32(&self) -> u32
```

現在の内部状態に対する CRC-32 値（`!self.state`）を非破壊で取得します。

* **引数：** なし
* **戻り値：** 現時点までのデータに対する CRC-32 値（`u32`）

### finalize

[コード例を見る](../../examples/System.IO.Hashing/Crc32.md#finalize)

```rust
pub const fn finalize(self) -> u32
```

計算を確定し、CRC-32 ハッシュ値（`u32`）を返します。

* **引数：** なし
* **戻り値：** 確定した CRC-32 ハッシュ値（`u32`）
* **境界挙動：** `Crc32` は `Copy` を実装しているため、呼び出し後もコピー元の変数を継続利用する場合はそのまま残ります。インスタンスを再利用して新しい計算を始めたい場合は `reset()` を呼び出してください。

### finalize_le_bytes

[コード例を見る](../../examples/System.IO.Hashing/Crc32.md#finalize_le_bytes)

```rust
pub const fn finalize_le_bytes(self) -> [u8; 4]
```

計算を確定し、リトルエンディアンの 4 バイト配列（`finalize().to_le_bytes()`）を返します。

* **引数：** なし
* **戻り値：** リトルエンディアン表現の `[u8; 4]`

### finalize_be_bytes

[コード例を見る](../../examples/System.IO.Hashing/Crc32.md#finalize_be_bytes)

```rust
pub const fn finalize_be_bytes(self) -> [u8; 4]
```

計算を確定し、ビッグエンディアンの 4 バイト配列（`finalize().to_be_bytes()`）を返します。

* **引数：** なし
* **戻り値：** ビッグエンディアン表現の `[u8; 4]`

### hash_to_u32

[コード例を見る](../../examples/System.IO.Hashing/Crc32.md#hash_to_u32)

```rust
pub fn hash_to_u32(data: &[u8]) -> u32
```

バイトスライス `data` 全体の CRC-32 ハッシュ値（`u32`）をワンショットで計算します。

* **引数：**
  * `data: &[u8]` — 対象のバイトスライス
* **戻り値：** CRC-32 ハッシュ値（`u32`）
* **境界挙動：** `b""` で `0x0000_0000`、標準テストベクタ `b"123456789"` で `0xCBF4_3926` を返します。

### hash_le_bytes

[コード例を見る](../../examples/System.IO.Hashing/Crc32.md#hash_le_bytes)

```rust
pub fn hash_le_bytes(data: &[u8]) -> [u8; 4]
```

バイトスライス `data` の CRC-32 ハッシュ値をリトルエンディアンの 4 バイト配列で返します。

* **引数：**
  * `data: &[u8]` — 対象のバイトスライス
* **戻り値：** リトルエンディアン表現の `[u8; 4]`（`b"123456789"` では `[0x26, 0x39, 0xF4, 0xCB]`）

### hash_be_bytes

[コード例を見る](../../examples/System.IO.Hashing/Crc32.md#hash_be_bytes)

```rust
pub fn hash_be_bytes(data: &[u8]) -> [u8; 4]
```

バイトスライス `data` の CRC-32 ハッシュ値をビッグエンディアンの 4 バイト配列で返します。

* **引数：**
  * `data: &[u8]` — 対象のバイトスライス
* **戻り値：** ビッグエンディアン表現の `[u8; 4]`（`b"123456789"` では `[0xCB, 0xF4, 0x39, 0x26]`）
