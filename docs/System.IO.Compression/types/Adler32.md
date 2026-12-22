[仕様トップ](../../index.md) > [System.IO.Compression](../index.md) > Adler32 ｜ [この型のコード例一覧へ](../../../examples/System.IO.Compression/types/Adler32.md)

# Adler32

RFC 1950 準拠の Adler-32 チェックサム計算器です。[`ZLibStream`](../ZLibStream.md) や [`ZLibEncoder` / `ZLibDecoder`](./DeflateCodecs.md) のデータ整合性検証および事前定義辞書識別子（`DICTID`）の計算に使用されます。

* **名前空間：** `dotrs::System::IO::Compression`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自公開型。`.NET 11` では `ZLibStream` 内部計算のみで公開型は存在しない）
* **必要な Cargo Feature：** `compression`（`dotrs` 経由で `deflate` 等全 6 サブ Feature・`fs`・`encoding` が自動有効）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`（加えて `Default` を手動実装）

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct Adler32 { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点と設計**
> * **公開ユーティリティとしての切り出し：** `.NET 11` の `System.IO.Hashing` にも Adler-32 は含まれていませんが、`dotrs` では ZLib の `DICTID` 生成や分割チェックサム継続計算を安全に行えるよう独立型として公開しています。
> * **完全 Safe・オーバーフロー防止：** 内部状態（`s1`, `s2`）は `u32` で保持され、`update` は `5552` バイトごとのチャンク単位で `wrapping_add` した後に素数 `65521` の剰余を取るため、長大データでも桁あふれしません。
> * **軽量値型・`const fn` 対応：** 構造体サイズは `8` バイトで `Copy` を実装しており、`new` / `with_initial` / `current_hash_u32` / `finalize` はすべて `const fn` として利用できます。

## 実装トレイト一覧

| トレイト | 型制約 | 備考 |
| :--- | :--- | :--- |
| `Clone`, `Copy` | なし | 途中状態をゼロコストで複製し分岐計算が可能 |
| `Debug` | なし | 内部状態（`s1`, `s2`）のデバッグ表現を出力 |
| `PartialEq`, `Eq` | なし | 2 つの計算器の内部状態一致を比較 |
| `Default` | なし | `Adler32::new()`（初期値 `s1 = 1, s2 = 0`、ハッシュ値 `1`）を返却 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 初期値（`s1 = 1, s2 = 0`）で計算器を生成します（`const fn`） | [例](../../../examples/System.IO.Compression/types/Adler32.md#new) |
| `with_initial` | 独自拡張 | `Self` | 既存の Adler-32 値から状態を引き継いで生成します（`const fn`） | [例](../../../examples/System.IO.Compression/types/Adler32.md#with_initial) |
| `update` | 独自拡張 | `()` | 入力バイト列でチェックサムを逐次更新します | [例](../../../examples/System.IO.Compression/types/Adler32.md#update) |
| `reset` | 独自拡張 | `()` | 内部状態を初期値（`1`）へリセットします | [例](../../../examples/System.IO.Compression/types/Adler32.md#reset) |
| `current_hash_u32` | 独自拡張 | `u32` | 計算を継続可能なまま現時点のハッシュ値を返します（`const fn`） | [例](../../../examples/System.IO.Compression/types/Adler32.md#current_hash_u32) |
| `finalize` | 独自拡張 | `u32` | 計算器を消費して確定ハッシュ値を返します（`const fn`） | [例](../../../examples/System.IO.Compression/types/Adler32.md#finalize) |
| `hash_to_u32` | 独自拡張 | `u32` | バイト列全体の Adler-32 値を一括計算します | [例](../../../examples/System.IO.Compression/types/Adler32.md#hash_to_u32) |

## メソッド詳細

### new
[コード例を見る](../../../examples/System.IO.Compression/types/Adler32.md#new)

```rust
pub const fn new() -> Self
```

RFC 1950 規定の初期状態（`s1 = 1`, `s2 = 0`）で新しい `Adler32` を生成します。`const` コンテキストでも呼び出せます。

* **引数：** なし
* **戻り値：** 初期ハッシュ値 `1` の `Adler32`

### with_initial
[コード例を見る](../../../examples/System.IO.Compression/types/Adler32.md#with_initial)

```rust
pub const fn with_initial(initial: u32) -> Self
```

既存の Adler-32 ハッシュ値（上位 16 ビットに `s2`、下位 16 ビットに `s1` を格納した形式）を引き継いで計算器を生成します。途中保存したハッシュ値から後続チャンクの更新を再開する用途に適しています。

* **引数：**
  * `initial: u32` — 引き継ぐ Adler-32 値
* **戻り値：** 正規化済み状態（`s1 = (initial & 0xFFFF) % 65521`, `s2 = ((initial >> 16) & 0xFFFF) % 65521`）の `Adler32`
* **境界挙動：** 各 16 ビット半値に `65521` の剰余を適用するため、範囲外のビット列が渡されても安全な範囲に収まります。

### update
[コード例を見る](../../../examples/System.IO.Compression/types/Adler32.md#update)

```rust
pub fn update(&mut self, data: &[u8])
```

入力バイト列を先頭から処理して内部のチェックサム状態を更新します。内部では `5552` バイト単位に分割し、各チャンク終了時に `65521` で剰余を取ることで `u32` オーバーフローを防ぎながら高速に計算します。

* **引数：**
  * `data: &[u8]` — チェックサムへ取り込むバイトスライス
* **戻り値：** なし
* **境界挙動：** `data` が空スライス `&[]` の場合は何も変更せず即座に復帰します。

### reset
[コード例を見る](../../../examples/System.IO.Compression/types/Adler32.md#reset)

```rust
pub fn reset(&mut self)
```

内部状態を初期値（`s1 = 1`, `s2 = 0`、ハッシュ値 `1`）へ戻し、別のデータ列の計算に再利用できるようにします。

* **引数：** なし
* **戻り値：** なし

### current_hash_u32
[コード例を見る](../../../examples/System.IO.Compression/types/Adler32.md#current_hash_u32)

```rust
pub const fn current_hash_u32(&self) -> u32
```

計算器の内部状態を保持したまま、現時点の Adler-32 値 `(s2 << 16) | s1` を返します。呼び出し後も引き続き [`update`](#update) でデータを追記できます。

* **引数：** なし
* **戻り値：** 現時点の Adler-32 ハッシュ値（`u32`）

### finalize
[コード例を見る](../../../examples/System.IO.Compression/types/Adler32.md#finalize)

```rust
pub const fn finalize(self) -> u32
```

計算器を値渡しで受け取って計算を確定し、最終の Adler-32 値 `(s2 << 16) | s1` を返します（`Adler32` は `Copy` を実装しているため、元の変数を維持したい場合にも値コピーされます）。

* **引数：** なし（`self` を値受け取り）
* **戻り値：** 確定した Adler-32 ハッシュ値（`u32`）

### hash_to_u32
[コード例を見る](../../../examples/System.IO.Compression/types/Adler32.md#hash_to_u32)

```rust
pub fn hash_to_u32(data: &[u8]) -> u32
```

単一バイトスライス全体の Adler-32 チェックサムを一括で算出します。`b""` に対しては `1`、`b"Wikipedia"` に対しては `0x11E6_0398` を返します。

* **引数：**
  * `data: &[u8]` — ハッシュ対象のバイトスライス
* **戻り値：** `data` 全体の Adler-32 ハッシュ値（`u32`）
