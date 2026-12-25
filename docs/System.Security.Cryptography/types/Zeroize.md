[仕様トップ](../../index.md) > [System.Security.Cryptography](../index.md) > Zeroize ｜ [この型のコード例一覧へ](../../../examples/System.Security.Cryptography/types/Zeroize.md)

# Zeroize トレイト

秘密鍵・パスワード・一時鍵素材などを保持するメモリ領域を安全にゼロ消去するためのトレイトです。コンパイラによる最適化（Dead Store Elimination）での書き込み命令削除を抑止しながらバッファをクリアし、[`Zeroizing<T>`](../Zeroizing.md) の RAII 自動消去の基盤として機能します。

* **名前空間：** `dotrs::System::Security::Cryptography::Zeroize`（`dotrs::prelude` には含まれないため `dotrs::System::Security::Cryptography::Zeroize` からインポートします）
* **対応する .NET 11 型：** なし（`dotrs` 独自トレイト。機能面では `CryptographicOperations.ZeroMemory` を型安全・コンテナ対応に拡張したものに相当）
* **必要な Cargo Feature：** `crypto`

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **型汎用なゼロ化インターフェース：** .NET の `CryptographicOperations.ZeroMemory` は `Span<byte>` のみを対象としますが、`Zeroize` トレイトはバイトスライスだけでなく `u32` / `u64` スライス・固定長配列・`Box<T>`・`Vec<u8>`・`String` まで統一的にゼロ消去できます。
> * **`Vec<u8>` の予約済み余剰領域（キャパシティ）ゼロ化：** `Vec<u8>` に対する `Zeroize` 実装は、現在の `len()` 部分だけでなく確保済み `capacity()` 全体を `0` で埋めてから `clear()` します。再確保（reallocation）を一切発生させずに、以前に縮小・クリアされた履歴領域まで確実に消去します。
> * **`String` の安全な消去：** `String` に対する `Zeroize` 実装は、`core::mem::take(self).into_bytes().zeroize()` を実行することで UTF-8 不変条件を維持したまま元のヒープバッファ全体をゼロクリアして空文字列化します。

---

## トレイト定義と実装型

```rust
pub trait Zeroize {
    fn zeroize(&mut self);
}
```

### 実装型一覧

| 型 | ゼロ化時の挙動 |
| :--- | :--- |
| `[u8]` | [`zeroize_bytes`](../Zeroizing.md#zeroize_bytes) によりスライス全体を `0u8` で消去します |
| `[u32]` | 内部の `zeroize_u32s` により最適化抑止付きで全要素を `0u32` で消去します |
| `[u64]` | 内部の `zeroize_u64s` により最適化抑止付きで全要素を `0u64` で消去します |
| `[u8; N]` | 任意の固定長 `const N: usize` 配列をバイトスライスとして全要素 `0u8` で消去します |
| `[u32; N]` | 任意の固定長 `const N: usize` 配列を全要素 `0u32` で消去します |
| `[u64; N]` | 任意の固定長 `const N: usize` 配列を全要素 `0u64` で消去します |
| `Box<T>`（`T: Zeroize + ?Sized`） | ヒープ上の内部値 `T` に対して `zeroize()` を委譲します（`Box<[u8]>` 等に対応） |
| `Vec<u8>` | `capacity() > 0` の場合、既存の全要素を `0` で埋め、`resize(cap, 0)` により未使用キャパシティ領域まで含めて `zeroize_bytes` で消去した後、`clear()` します |
| `String` | `core::mem::take(self).into_bytes().zeroize()` により内部バイト列のキャパシティ全体を再確保なしで消去し、自身を空文字列にします |
| [`Zeroizing<T>`](../Zeroizing.md)（`T: Zeroize`） | ラップしている内部値に対して `zeroize()` を委譲します |
| [`RsaParameters`](./RsaParameters.md)（`feature = "rsa"`） | 保持している秘密鍵 6 成分（`d`, `p`, `q`, `dp`, `dq`, `inverse_q`）を `Vec<u8>::zeroize()` で消去します（公開成分 `modulus`, `exponent` は対象外） |

---

## メソッド一覧

| メソッド | 種別 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `zeroize` | 必須 | `CryptographicOperations.ZeroMemory` 相当 | `()` | 保持しているメモリ内容を最適化抑止付きでゼロクリアします | [例](../../../examples/System.Security.Cryptography/types/Zeroize.md#zeroize) |

---

## メソッド詳細

### zeroize

[コード例を見る](../../../examples/System.Security.Cryptography/types/Zeroize.md#zeroize)

```rust
fn zeroize(&mut self)
```

この型が保持している機密メモリ領域をゼロクリアします。呼び出し後に値が破棄される場合でも、コンパイラの死後ストア削除（Dead Store Elimination）によって書き込みが消されないよう `black_box` およびメモリフェンスで保護されます。

* **引数：** `&mut self` — ゼロ消去対象の値への可変参照
* **戻り値：** `()`
* **境界挙動：**
  * 空のスライス・空の `Vec<u8>`（`capacity() == 0`）・空の `String` に対して呼び出しても安全に何もしません。
  * `Vec<u8>` は `len()` が `0` でも `capacity() > 0` であれば確保済みバッファ全体がゼロ化されます。`capacity()` 自体は維持され、ヒープの再確保は発生しません。
  * 自作の構造体に機密フィールドを持たせる場合は、`Zeroize` を手動実装して全機密フィールドへ `zeroize()` を伝播させることで、[`Zeroizing<MySecret>`](../Zeroizing.md) に格納して利用できます。
