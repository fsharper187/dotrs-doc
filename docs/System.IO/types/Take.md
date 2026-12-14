[仕様トップ](../../index.md) > [System.IO](../index.md) > Take ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/Take.md)

# Take (`Take<R>`)

[`Read::take`](./Read.md#take) によって生成される、読み取り可能な最大バイト数を制限するアダプタ構造体です。残余上限バイト数に達した時点で、下位リーダーにデータが残っていても自動的に EOF（`Ok(0)`）を返します。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude` には含まれないため、`Read::take` 経由で生成するか `dotrs::System::IO::Take` を明示インポートして使用します）
* **対応する .NET 11 型：** なし（Rust 標準 `std::io::Take` に準拠した独自拡張。用途上は固定長部分ストリームラッパー相当）
* **必要な Cargo Feature：** なし（常時有効）
* **導出トレイト：** `Debug`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **ゼロアロケーションの読み取り上限アダプタ：** .NET で一定長だけ読み取る場合は呼び出し側で残余長を手動管理するかカスタム `Stream` ラッパーを用意する必要がありますが、`dotrs` では `reader.take(limit)` だけで同期（`Read`）・バッファ読み取り（`BufRead`）・非同期（`AsyncRead`）のすべてに対応した制限付きリーダーを構築できます。
> * **Panic-Free な上限計算と消費クランプ：** `read` / `read_async` は残余上限 `limit` と `buf.len()` の小さい方へ安全に切り詰めてから下位リーダーへ渡し、返却長が上限を超えた場合は `IoErrorKind::InvalidData` を返します。また `BufRead::consume` でも残余 `limit` を超えないようにクランプしてから下位リーダーの `consume` を呼び出します。

---

## 型定義

```rust
#[derive(Debug)]
pub struct Take<R> { /* 内部フィールド非公開 */ }
```

`Take<R>` の生成は [`Read::take(self, limit: u64)`](./Read.md#take) を使用します。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `limit` | 独自拡張 | `u64` | 残りの読み取り可能バイト数を返します（`const fn`） | [例](../../../examples/System.IO/types/Take.md#limit) |
| `set_limit` | 独自拡張 | `()` | 残りの読み取り可能バイト数を新しい値へ更新します | [例](../../../examples/System.IO/types/Take.md#set_limit) |
| `get_ref` | 独自拡張 | `&R` | 内部リーダーへの不変参照を返します（`const fn`） | [例](../../../examples/System.IO/types/Take.md#get_ref) |
| `get_mut` | 独自拡張 | `&mut R` | 内部リーダーへの可変参照を返します | [例](../../../examples/System.IO/types/Take.md#get_mut) |
| `into_inner` | 独自拡張 | `R` | `Take<R>` を消費して内部リーダーを取り出します | [例](../../../examples/System.IO/types/Take.md#into_inner) |

---

## トレイト実装

* **`impl<R: Read> Read for Take<R>`**（[`Read`](./Read.md)）
  * `read(&mut self, buf: &mut [u8])`：`limit == 0` または `buf.is_empty()` の場合は `Ok(0)` を返します。それ以外は `min(limit, buf.len())` の先頭スライスに対して `inner.read` を呼び出し、読み取ったバイト数分だけ `limit` を飽和減算（`saturating_sub`）します。下位が上限を超える値を返した場合は `IoErrorKind::InvalidData` を返します。
* **`impl<R: BufRead> BufRead for Take<R>`**（[`BufRead`](./BufRead.md)）
  * `fill_buf(&mut self)`：`limit == 0` の場合は `Ok(&[])` を返し、それ以外は `inner.fill_buf()?` の結果を最大 `limit` バイトにスライスして返します。
  * `consume(&mut self, amt: usize)`：`amt` を現在の `limit` 以下へクランプし、`limit` から減算したうえで同じクランプ後のバイト数だけを `inner.consume` へ渡します。
* **`impl<R: AsyncRead> AsyncRead for Take<R>`**（[`AsyncRead`](./AsyncRead.md)）
  * `read_async(&mut self, buf: &mut [u8])`：同期版 `Read::read` と同様に残余 `limit` に切り詰めて `inner.read_async` を待機し、読み取ったバイト数分だけ `limit` を減算します。

---

## メソッド詳細

### limit
[コード例を見る](../../../examples/System.IO/types/Take.md#limit)

```rust
pub const fn limit(&self) -> u64
```

このアダプタが今後さらに読み取りを許可している残余バイト数を返します。

* **引数：** なし
* **戻り値：** 残り読み取り可能バイト数（`u64`）

### set_limit
[コード例を見る](../../../examples/System.IO/types/Take.md#set_limit)

```rust
pub fn set_limit(&mut self, limit: u64)
```

残りの読み取り可能バイト数を指定した値 `limit` へ変更します。チャンク形式プロトコル等で同じ下位リーダーを使い回しながら次のチャンク長を設定したい場合等に利用できます。

* **引数：**
  * `limit: u64` — 新しく設定する残り読み取り可能バイト数
* **戻り値：** なし

### get_ref
[コード例を見る](../../../examples/System.IO/types/Take.md#get_ref)

```rust
pub const fn get_ref(&self) -> &R
```

ラップしている内部リーダーへの不変参照を返します。

* **引数：** なし
* **戻り値：** 内部リーダーへの参照 `&R`

### get_mut
[コード例を見る](../../../examples/System.IO/types/Take.md#get_mut)

```rust
pub fn get_mut(&mut self) -> &mut R
```

ラップしている内部リーダーへの可変参照を返します。内部リーダーを直接操作すると `Take` の残り `limit` 値には反映されない点に注意してください。

* **引数：** なし
* **戻り値：** 内部リーダーへの可変参照 `&mut R`

### into_inner
[コード例を見る](../../../examples/System.IO/types/Take.md#into_inner)

```rust
pub fn into_inner(self) -> R
```

`Take<R>` アダプタを消費し、保持していた内部リーダー `R` の所有権を取り出して返します。制限バイト数だけ読み切った後に、後続のストリーム処理を継続する際に使用します。

* **引数：** なし
* **戻り値：** 内部リーダー `R`
