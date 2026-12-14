[仕様トップ](../../index.md) > [System.IO](../index.md) > Write ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/Write.md)

# Write トレイト

バイト列を同期的に書き込むための基本トレイトです。ファイル・インメモリバッファ（`Vec<u8>` / `Cursor<Vec<u8>>`）・バッファ付きライター・ソケット等を統一インターフェースで抽象化します。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::Write` でも再公開）
* **対応する .NET 11 型：** `System.IO.Stream`（書き込み・フラッシュ操作群）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **書き込み専用トレイトとしての分離：** .NET の `Stream` と異なり、書き込み能力は `Write` トレイトとして独立しているため、書き込み非対応の型（`&[u8]` や読み取り専用ハンドル等）に対する書き込み呼び出しをコンパイル時に検出できます。
> * **`Vec<u8>` への直接実装：** `Vec<u8>` がそのまま `Write` を実装しているため、`MemoryStream` のラッパーを生成せずに動的バッファへ直接書き込めます（`write` は末尾に追記して常に `Ok(buf.len())` を返し、`flush` は常に `Ok(())` を返します）。
> * **Panic-Free な戻り値長チェック：** `write_all` は下位 `write` が返した書き込みバイト数 `n` が `buf.len()` を超えていないかを `buf.get(n..)` で検査し、超過時はパニックせず `IoErrorKind::InvalidData` を返します。

---

## トレイト定義と実装型

```rust
pub trait Write {
    fn write(&mut self, buf: &[u8]) -> IoResult<usize>;
    fn flush(&mut self) -> IoResult<()>;
    fn write_all(&mut self, buf: &[u8]) -> IoResult<()> { /* デフォルト実装あり */ }
}
```

### 主な実装型

* `&mut W`（`W: Write + ?Sized`）— 可変参照のままトレイト境界へ委譲
* `Vec<u8>` — インメモリ追記バッファ（`MemoryStream` 相当）
* [`BufWriter<W>`](../BufWriter.md)（`W: Write`）— 内部バッファリング付きライター
* [`Cursor<Vec<u8>>`](../Cursor.md) — シーク可能なインメモリ読み書きストリーム
* [`File`](../File.md)（`feature = "fs"`）— OS ファイルストリーム

---

## メソッド一覧

| メソッド | 種別 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `write` | 必須 | `Stream.Write(ReadOnlySpan<byte>)` | [`IoResult<usize>`](./IoError.md) | `buf` の先頭から書き込める分だけ書き込み、実書き込みバイト数を返します | [例](../../../examples/System.IO/types/Write.md#write) |
| `flush` | 必須 | `Stream.Flush()` | [`IoResult<()>`](./IoError.md) | 内部バッファ等に滞留している未書き出しデータを出力先へ反映します | [例](../../../examples/System.IO/types/Write.md#flush) |
| `write_all` | デフォルト | `Stream.Write`（全量保証） | [`IoResult<()>`](./IoError.md) | `buf` の全バイトを書き終えるまで `write` を繰り返し実行します | [例](../../../examples/System.IO/types/Write.md#write_all) |

---

## メソッド詳細

### write
[コード例を見る](../../../examples/System.IO/types/Write.md#write)

```rust
fn write(&mut self, buf: &[u8]) -> IoResult<usize>
```

`buf` に含まれるバイト列を出力先へ書き込み、実際に書き込まれたバイト数を返します。このメソッドは実装型が必ず提供します。

* **引数：**
  * `buf: &[u8]` — 書き込むバイト列
* **戻り値：** 書き込まれたバイト数 `Ok(n)`（`0 <= n <= buf.len()`）
* **境界挙動：** 1 回の呼び出しで `buf.len()` 未満（部分書き込み）となる場合があるため、全量を確実に書き込むには [`write_all`](#write_all) を使用してください
* **エラー条件：** 下位の入出力エラー（[`IoError`](./IoError.md)）

### flush
[コード例を見る](../../../examples/System.IO/types/Write.md#flush)

```rust
fn flush(&mut self) -> IoResult<()>
```

[`BufWriter`](../BufWriter.md) 等の出力バッファに保持されている未送信データをすべて下位出力先へ書き出し、下位ストリームのフラッシュを実行します。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** バッファ書き出し中または下位 `flush` 呼び出し中の [`IoError`](./IoError.md)

### write_all
[コード例を見る](../../../examples/System.IO/types/Write.md#write_all)

```rust
fn write_all(&mut self, mut buf: &[u8]) -> IoResult<()>
```

`buf` が空になるまで `write` をループ呼び出しし、全バイトの書き込みを試みます。

* **引数：**
  * `buf: &[u8]` — 全量を書き込むバイト列
* **戻り値：** すべてのバイトが書き込まれた場合は `Ok(())`
* **境界挙動：** `buf` が空スライス（`len == 0`）の場合は `write` を呼ばず即座に `Ok(())` を返します
* **エラー条件：**
  * 書き込み途中で `write` が `Ok(0)` を返した場合：[`IoErrorKind::WriteZero`](./IoError.md)
  * `write` が `buf.len()` を超える値を返した場合：[`IoErrorKind::InvalidData`](./IoError.md)
  * その他 `write` が返した [`IoError`](./IoError.md)
