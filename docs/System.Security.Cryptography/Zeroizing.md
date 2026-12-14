[仕様トップ](../index.md) > [System.Security.Cryptography](./index.md) > Zeroizing ｜ [このクラスのコード例一覧へ](../../examples/System.Security.Cryptography/Zeroizing.md)

# Zeroizing / fixed_time_eq / zeroize_bytes

秘密鍵・パスワード・共有シークレットなどの機密メモリをスコープ終了時（`Drop` 時）に自動ゼロ消去する RAII ラッパー構造体 `Zeroizing<T>` と、定数時間バイト比較関数 `fixed_time_eq`、およびコンパイラ最適化（Dead Store Elimination）を抑止してバイト列を確実にゼロ化する関数 `zeroize_bytes` です。

* **名前空間：** `dotrs::System::Security::Cryptography`（`Zeroizing` は `dotrs::prelude::Zeroizing` でも再公開、`fixed_time_eq` と `zeroize_bytes` は `dotrs::System::Security::Cryptography` からインポート）
* **対応する .NET 11 型：** `System.Security.Cryptography.CryptographicOperations`（`FixedTimeEquals`, `ZeroMemory`）および `dotrs` 独自の RAII 自動消去ラッパー `Zeroizing<T>`
* **必要な Cargo Feature：** `crypto`

```rust
pub struct Zeroizing<T: Zeroize> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **RAII による自動ゼロ化（`Zeroizing<T>`）：** .NET では `CryptographicOperations.ZeroMemory(Span<byte>)` を `try/finally` 等で手動呼び出しする必要がありますが、`dotrs` では [`Zeroize`](./types/Zeroize.md) を実装した任意の型（`[u8; N]`、`Vec<u8>`、`String`、`Box<[u8]>` 等）を `Zeroizing<T>` で包むことで、`Drop` 時に自動でゼロクリアされます。
> * **秘密情報のログ漏洩防止（`Debug`）：** `Zeroizing<T>` の `fmt::Debug` 実装は内部の型や値にかかわらず常に `"Zeroizing([REDACTED])"` を出力し、デバッグログやエラー出力への機密データ露出を防止します。
> * **最適化抑止（DSE 対策）：** `zeroize_bytes` は `#[inline(never)]`・`core::hint::black_box`・`compiler_fence(Ordering::SeqCst)` を組み合わせ、リリースビルドでもゼロ書き込み命令が最適化で削除されないよう保護します。
> * **定数時間比較（`fixed_time_eq`）：** `CryptographicOperations.FixedTimeEquals` に相当し、長さが一致する場合は途中で差異があっても早期終了せず全バイトを走査します（長さが異なる場合は即座に `false` を返します）。

---

## 実装トレイト一覧

`Zeroizing<T: Zeroize>` は以下のトレイトを実装しています。

| トレイト | 条件 | 挙動の概要 |
| :--- | :--- | :--- |
| `Deref` (`Target = T`) | `T: Zeroize` | 内部値への不変参照 `&T` を提供します |
| `DerefMut` | `T: Zeroize` | 内部値への可変参照 `&mut T` を提供します |
| `AsRef<T>` | `T: Zeroize` | `&T` として参照変換します |
| `AsMut<T>` | `T: Zeroize` | `&mut T` として可変参照変換します |
| `From<T>` | `T: Zeroize` | `Zeroizing::new(value)` により `T` から変換します |
| `Clone` | `T: Zeroize + Clone` | 内部値を複製し、新しい `Zeroizing<T>` で包みます |
| `Default` | `T: Zeroize + Default` | `T::default()` を生成して `Zeroizing<T>` で包みます |
| [`Zeroize`](./types/Zeroize.md) | `T: Zeroize` | 明示的に `zeroize()` を呼び出して内部値を即座にゼロクリアします |
| `Drop` | `T: Zeroize` | 値が破棄される際に自動的に `self.value.zeroize()` を実行します |
| `core::fmt::Debug` | `T: Zeroize` | 常に `"Zeroizing([REDACTED])"` を出力します |

---

## メソッド・関数一覧

### `Zeroizing<T>` メソッド

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `Zeroizing::new` | 独自拡張（コンストラクタ） | `Zeroizing<T>` | 秘密値をラップし、ドロップ時に自動ゼロ化される `Zeroizing<T>` を生成します | [例](../../examples/System.Security.Cryptography/Zeroizing.md#new) |

### モジュール公開関数

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `fixed_time_eq` | `CryptographicOperations.FixedTimeEquals` | `bool` | 2 つのバイトスライスが等しいかを定数時間で比較します | [例](../../examples/System.Security.Cryptography/Zeroizing.md#fixed_time_eq) |
| `zeroize_bytes` | `CryptographicOperations.ZeroMemory` | `()` | 最適化による消去を抑止しつつバイトスライスをゼロクリアします | [例](../../examples/System.Security.Cryptography/Zeroizing.md#zeroize_bytes) |

---

## メソッド・関数詳細

### new

[コード例を見る](../../examples/System.Security.Cryptography/Zeroizing.md#new)

```rust
pub const fn new(value: T) -> Self
```

指定された秘密値 `value` を所有し、ドロップ時（スコープ脱出時や上書き時）に自動的に [`Zeroize::zeroize`](./types/Zeroize.md#zeroize) を実行する `Zeroizing<T>` を生成します。`const fn` であるため、`static` や `const` コンテキストでも構築できます。

* **引数：**
  * `value: T` — [`Zeroize`](./types/Zeroize.md) を実装した保護対象の値（`[u8; N]`、`Vec<u8>`、`String`、`Box<[u8]>` 等）
* **戻り値：** 保護された `Zeroizing<T>` ラッパー
* **境界挙動：**
  * `Deref` / `DerefMut` および `AsRef<T>` / `AsMut<T>` により、ラップしたままスライスや配列参照を他の暗号 API へ渡せます。
  * 値を明示的に早期消去したい場合は、[`Zeroize::zeroize`](./types/Zeroize.md#zeroize) を直接呼び出すことも可能です（ただし変数自身はドロップ時まで生存するため、スコープ終了時にも再度ゼロ化が走ります）。

### fixed_time_eq

[コード例を見る](../../examples/System.Security.Cryptography/Zeroizing.md#fixed_time_eq)

```rust
pub fn fixed_time_eq(a: &[u8], b: &[u8]) -> bool
```

2 つのバイトスライス `a` と `b` の内容が等しいかを定数時間で比較します。認証タグ（HMAC / Poly1305 / GHASH）やシークレットトークンの検証時に、先頭一致バイト数によるタイミングサイドチャネル攻撃を防ぐ目的で使用します。

* **引数：**
  * `a: &[u8]` — 比較対象のバイトスライス 1
  * `b: &[u8]` — 比較対象のバイトスライス 2
* **戻り値：** `a` と `b` の長さが等しく、かつ全バイトが一致する場合のみ `true`、それ以外は `false`
* **境界挙動：**
  * `a.len() != b.len()` の場合は即座に `false` を返します（長さ自体は定数時間比較の対象外です）。
  * `a.len() == b.len()` かつ双方が空スライス（長さ `0`）の場合は `true` を返します。
  * 長さが等しい場合は先頭・中間・末尾のいずれに差異があっても `black_box` を用いて全バイトを XOR 累積したうえで 1 回だけ判定します。

### zeroize_bytes

[コード例を見る](../../examples/System.Security.Cryptography/Zeroizing.md#zeroize_bytes)

```rust
pub fn zeroize_bytes(buf: &mut [u8])
```

Dead Store Elimination（死後ストア削除）最適化を抑止しつつ、バイトスライス `buf` の全要素を `0u8` で上書き消去します。

* **引数：**
  * `buf: &mut [u8]` — ゼロクリア対象の可変バイトスライス
* **戻り値：** `()`
* **境界挙動：**
  * `buf` が空スライスであっても安全に呼び出せます（何もしません）。
  * `#[inline(never)]`・`buf.fill(0)`・`core::hint::black_box(buf)`・`compiler_fence(Ordering::SeqCst)` の組み合わせにより、後続で使用されないローカル配列であってもメモリ上書きが確実に実行されます。
