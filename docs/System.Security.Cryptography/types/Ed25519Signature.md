[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > Ed25519Signature ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/Ed25519Signature.md)

# Ed25519Signature

RFC 8032 Ed25519 の 64 バイト署名データ（`R || S`：前半 32 バイトが曲線点 $R$ の圧縮表現、後半 32 バイトがスカラー $S$ のリトルエンディアン表現）を保持する構造体です。

* **名前空間：** `dotrs::System::Security::Cryptography`（`dotrs::prelude` には含まれないため `dotrs::System::Security::Cryptography::Ed25519Signature` からインポートします）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** `crypto`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct Ed25519Signature { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **型安全な 64 バイト固定ラッパー：** 生の `byte[]` ではなく固定長 `[u8; 64]` を内包した独立型として定義されており、署名と通常バイト列との取り違えを防ぎます。
> * **検証の責務分離：** `Ed25519Signature::from_bytes` および `from_slice` はバイト列長（64 バイト）の保持・確認のみを行い、スカラー $S < L$ や点 $R$ のカノニカル性チェックは [`Ed25519VerifyingKey::verify`](./Ed25519VerifyingKey.md#verify) 実行時に厳格に行われます。

---

## 定数一覧

| 定数 | 型 | 値 | 説明 |
| :--- | :--- | :--- | :--- |
| `Ed25519Signature::SIGNATURE_SIZE` | `usize` | `64` | Ed25519 署名のバイト長（64 バイト = `R` 32 バイト + `S` 32 バイト） |

---

## 実装トレイト一覧

`Ed25519Signature` は以下のトレイトを実装しています。

* `Clone`, `Copy` — 64 バイトの署名配列を値コピーします。
* `core::fmt::Debug` — 構造体内容をデバッグ出力します。
* `PartialEq`, `Eq` — 2 つの署名のバイト表現が一致するかを比較します。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `Ed25519Signature::from_bytes` | 独自拡張 | `Self` | 64 バイト固定長配列から Ed25519 署名を生成します | [例](../../../examples/System.Security.Cryptography/types/Ed25519Signature.md#from_bytes) |
| `Ed25519Signature::from_slice` | 独自拡張 | [`CryptoResult<Self>`](./CryptoError.md) | バイトスライス長を検証して Ed25519 署名を生成します | [例](../../../examples/System.Security.Cryptography/types/Ed25519Signature.md#from_slice) |
| `to_bytes` | 独自拡張 | `[u8; 64]` | 64 バイトの署名配列を返します | [例](../../../examples/System.Security.Cryptography/types/Ed25519Signature.md#to_bytes) |

---

## メソッド詳細

### from_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/Ed25519Signature.md#from_bytes)

```rust
pub fn from_bytes(bytes: &[u8; 64]) -> Self
```

64 バイト固定長配列 `bytes`（`R || S`）から `Ed25519Signature` を構築します。

* **引数：**
  * `bytes: &[u8; 64]` — 64 バイトの署名データ
* **戻り値：** 構築された `Ed25519Signature`
* **境界挙動：** 構築段階では $R$ や $S$ の値域チェックを行わないため失敗しません。非正規表現は [`Ed25519VerifyingKey::verify`](./Ed25519VerifyingKey.md#verify) によって拒否されます。

### from_slice

[コード例を見る](../../../examples/System.Security.Cryptography/types/Ed25519Signature.md#from_slice)

```rust
pub fn from_slice(bytes: &[u8]) -> CryptoResult<Self>
```

任意長バイトスライス `bytes` の長さが `SIGNATURE_SIZE`（64 バイト）であることを検証したうえで `Ed25519Signature` を生成します。

* **引数：**
  * `bytes: &[u8]` — 64 バイトの署名バイトスライス
* **戻り値：** `Ok(Ed25519Signature)`
* **エラー条件：** `bytes.len() != 64` の場合は [`CryptoErrorKind::InvalidSignature`](./CryptoError.md) を返します。

### to_bytes

[コード例を見る](../../../examples/System.Security.Cryptography/types/Ed25519Signature.md#to_bytes)

```rust
pub fn to_bytes(&self) -> [u8; 64]
```

保持している 64 バイト（`R || S`）の署名配列をコピーして返します。

* **引数：** `&self`
* **戻り値：** 64 バイトの署名配列 `[u8; 64]`
