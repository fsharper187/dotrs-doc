[仕様トップ](../../index.md) > [System.IO](../index.md) > AsyncWrite ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/AsyncWrite.md)

# AsyncWrite

バイト列を非同期に書き込むための基本トレイトです。ファイル・TCP/TLS ストリーム・バッファ付きライター・`Vec<u8>` 等を統一インターフェースで抽象化します。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::AsyncWrite` でも再公開）
* **対応する .NET 11 型：** `System.IO.Stream`（`WriteAsync` / `FlushAsync` 系メソッド群）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **Rust ネイティブ `async fn` トレイト：** `ReadOnlyMemory<byte>` や `ValueTask` を介する .NET と異なり、`&[u8]` を直接受け取る `async fn` として定義されています。
> * **`Vec<u8>` への直接実装：** `Vec<u8>` がそのまま `AsyncWrite` を実装しており、`write_async` は追記して `Ok(buf.len())` を返し、`flush_async` は `Ok(())` を返します。テストやインメモリ構築時にラッパーなしで非同期ライター関数へ渡せます。
> * **Panic-Free な戻り値長チェック：** `write_all_async` は下位 `write_async` が返した書き込みバイト数 `n` が `buf.len()` を超えていないかを `buf.get(n..)` で検証し、超過時はパニックせず `IoErrorKind::InvalidData` を返します。

---

## トレイト定義と実装型

```rust
pub trait AsyncWrite {
    async fn write_async(&mut self, buf: &[u8]) -> IoResult<usize>;
    async fn flush_async(&mut self) -> IoResult<()>;
    async fn write_all_async(&mut self, buf: &[u8]) -> IoResult<()> { /* デフォルト実装あり */ }
}
```

### 主な実装型

* `&mut W`（`W: AsyncWrite + ?Sized`）— 可変参照のまま非同期トレイト境界へ委譲
* `Vec<u8>` — インメモリ追記バッファ
* [`BufWriter<W>`](../BufWriter.md)（`W: Write + AsyncWrite`）— 内部バッファリング付き非同期ライター
* [`File`](../File.md)（`feature = "fs"`）— `Task::run` ベースの非同期ファイルストリーム

---

## メソッド一覧

| メソッド | 種別 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `write_async` | 必須 | `Stream.WriteAsync(ReadOnlyMemory<byte>)` | [`IoResult<usize>`](./IoError.md) | `buf` の先頭から書き込める分だけ非同期で書き込み、実書き込みバイト数を返します | [例](../../../examples/System.IO/types/AsyncWrite.md#write_async) |
| `flush_async` | 必須 | `Stream.FlushAsync()` | [`IoResult<()>`](./IoError.md) | 内部バッファ等の未書き出しデータを非同期で出力先へフラッシュします | [例](../../../examples/System.IO/types/AsyncWrite.md#flush_async) |
| `write_all_async` | デフォルト | `Stream.WriteAsync`（全量保証） | [`IoResult<()>`](./IoError.md) | `buf` の全バイトを書き終えるまで `write_async` を非同期で繰り返し実行します | [例](../../../examples/System.IO/types/AsyncWrite.md#write_all_async) |

---

## メソッド詳細

### write_async
[コード例を見る](../../../examples/System.IO/types/AsyncWrite.md#write_async)

```rust
async fn write_async(&mut self, buf: &[u8]) -> IoResult<usize>
```

`buf` に含まれるバイト列を出力先へ非同期に書き込み、実際に書き込まれたバイト数を返します。このメソッドは実装型が必ず提供します。

* **引数：**
  * `buf: &[u8]` — 書き込むバイト列
* **戻り値：** 書き込まれたバイト数 `Ok(n)`（`0 <= n <= buf.len()`）
* **境界挙動：** 1 回の呼び出しで部分書き込みとなる場合があるため、全量を確実に送信するには [`write_all_async`](#write_all_async) を使用してください
* **エラー条件：** 下位の非同期入出力エラー（[`IoError`](./IoError.md)）

### flush_async
[コード例を見る](../../../examples/System.IO/types/AsyncWrite.md#flush_async)

```rust
async fn flush_async(&mut self) -> IoResult<()>
```

[`BufWriter`](../BufWriter.md) 等の内部バッファに滞留している未送信データを非同期で出力先へ書き出し、フラッシュを完了させます。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** フラッシュ中に発生した [`IoError`](./IoError.md)

### write_all_async
[コード例を見る](../../../examples/System.IO/types/AsyncWrite.md#write_all_async)

```rust
async fn write_all_async(&mut self, mut buf: &[u8]) -> IoResult<()>
```

`buf` が空になるまで `write_async(...).await` を繰り返し呼び出し、全バイトの書き込みを試みます。

* **引数：**
  * `buf: &[u8]` — 全量を書き込むバイト列
* **戻り値：** 全バイトの書き込みに成功した場合は `Ok(())`
* **境界挙動：** `buf` が空スライス（`len == 0`）の場合は `write_async` を呼ばず即座に `Ok(())` を返します
* **エラー条件：**
  * 書き込み途中で `write_async` が `Ok(0)` を返した場合：[`IoErrorKind::WriteZero`](./IoError.md)
  * `write_async` が `buf.len()` を超える値を返した場合：[`IoErrorKind::InvalidData`](./IoError.md)
  * その他 `write_async` が返した [`IoError`](./IoError.md)
