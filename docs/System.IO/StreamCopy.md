[仕様トップ](../index.md) > [System.IO](./index.md) > StreamCopy ｜ [このクラスのコード例一覧へ](../../examples/System.IO/StreamCopy.md)

# StreamCopy (`copy`, `copy_async`)

任意の読み取りストリーム（`Read` / `AsyncRead`）から書き込みストリーム（`Write` / `AsyncWrite`）へ全データを最後まで転送するストリームコピー関数群 `copy` および `copy_async` です。`dotrs::System::IO` 名前空間直下の自由関数として提供されます。

* **名前空間：** `dotrs::System::IO`
* **対応する .NET 11 API：** `System.IO.Stream.CopyTo` / `System.IO.Stream.CopyToAsync`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **自由関数としての提供と転送バイト数返却：** .NET では `Stream.CopyTo(Stream)` が戻り値なしのインスタンスメソッドですが、`dotrs` では `Read` と `Write`（または `AsyncRead` と `AsyncWrite`）を実装する任意の型同士を接続する自由関数 `copy` / `copy_async` として提供し、転送に成功した総バイト数を `IoResult<u64>` で返します。
> * **`?Sized` トレイトオブジェクト対応：** 型パラメータ `R` と `W` に `?Sized` 境界が付与されているため、`&mut dyn Read` や `&mut dyn Write` のようなトレイトオブジェクトに対しても直接渡せます。
> * **8 KiB 固定スタックバッファ（ヒープ確保ゼロ）と単相化抑制：** 内部では `COPY_BUF_SIZE`（`8 * 1024` = 8,192 バイト）のスタック配列 `[u8; 8192]` のみを使用し、ヒープ割り当てを行いません。同期版 `copy` は内部で `&mut dyn Read` / `&mut dyn Write` を受ける共有ループへ委譲し、呼び出し組み合わせごとのコードサイズ肥大化を抑制します。
> * **`Interrupted` 自動再試行と境界異常保護：** 読み取り側・書き込み側ともに `IoErrorKind::Interrupted` を自動で再試行します。書き込み中に `Ok(0)` が返された場合は [`IoErrorKind::WriteZero`](./types/IoError.md)、読み書き戻り値がバッファ長を超えた場合は [`IoErrorKind::InvalidData`](./types/IoError.md) を返します。
> * **末尾フラッシュは自動実行しない：** 転送完了後に `writer.flush()` / `flush_async()` は呼び出しません。[`BufWriter<W>`](./BufWriter.md) 等のバッファリングライターへコピーした場合は、呼び出し側で必要に応じて明示的にフラッシュしてください。

## 公開関数一覧

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `copy` | `Stream.CopyTo(Stream)` | [`IoResult<u64>`](./types/IoError.md) | 同期 `Read` から `Write` へ EOF まで全データをコピーし、総転送バイト数を返します | [例](../../examples/System.IO/StreamCopy.md#copy) |
| `copy_async` | `Stream.CopyToAsync(Stream)` | [`IoResult<u64>`](./types/IoError.md) | 非同期 `AsyncRead` から `AsyncWrite` へ EOF まで全データをコピーし、総転送バイト数を返します | [例](../../examples/System.IO/StreamCopy.md#copy_async) |

## 関数詳細

### copy
[コード例を見る](../../examples/System.IO/StreamCopy.md#copy)

```rust
pub fn copy<R: Read + ?Sized, W: Write + ?Sized>(
    mut reader: &mut R,
    mut writer: &mut W,
) -> IoResult<u64>
```

`reader` が EOF（`Ok(0)`）を返すまで `8,192` バイト単位のスタックバッファ経由で繰り返し読み取り、読み取ったすべてのチャンクを `writer` へ全量書き込みます（部分書き込みが発生した場合は残余スライスをすべて書き切るまでループします）。

* **引数：**
  * `reader: &mut R` — 読み取り元ストリーム（`Read` 実装型または `dyn Read`）
  * `writer: &mut W` — 書き込み先ストリーム（`Write` 実装型または `dyn Write`）
* **戻り値：** コピーして書き込みを完了した総バイト数（`Ok(u64)`）
* **境界挙動：**
  * `reader` が最初から EOF（`Ok(0)`）を返した場合は `writer.write` を呼ばずに `Ok(0)` を返します。
  * `reader.read` または `writer.write` で `IoErrorKind::Interrupted` が発生した場合は、エラーを返さず自動で再試行します。
  * `Read::take` アダプタと組み合わせることで、コピー上限バイト数を制限した部分転送が可能です。
* **エラー条件：**
  * 書き込み途中で `writer.write` が `Ok(0)` を返した場合、[`IoErrorKind::WriteZero`](./types/IoError.md) を返します。
  * `reader.read` または `writer.write` が受け渡したスライス長を超える不正なサイズを返した場合、[`IoErrorKind::InvalidData`](./types/IoError.md) を返します。
  * その他の I/O エラーは発生時点で即座に呼び出し元へ返却します。

### copy_async
[コード例を見る](../../examples/System.IO/StreamCopy.md#copy_async)

```rust
pub async fn copy_async<R: AsyncRead + ?Sized, W: AsyncWrite + ?Sized>(
    reader: &mut R,
    writer: &mut W,
) -> IoResult<u64>
```

`reader` から `read_async` で EOF まで繰り返し読み取り、読み取った全データを `writer.write_async` へ書き出します。同期版 [`copy`](#copy) と同じく `8,192` バイトのスタックバッファと全量書き込みループを使用します。

* **引数：**
  * `reader: &mut R` — 非同期読み取り元ストリーム（`AsyncRead` 実装型または `dyn AsyncRead`）
  * `writer: &mut W` — 非同期書き込み先ストリーム（`AsyncWrite` 実装型または `dyn AsyncWrite`）
* **戻り値：** コピーして書き込みを完了した総バイト数（`Ok(u64)`）
* **境界挙動：**
  * `reader.read_async` または `writer.write_async` で `IoErrorKind::Interrupted` が発生した場合は自動で再試行します。
  * 転送完了後、`writer.flush_async()` は自動では呼び出しません。
* **エラー条件：**
  * `writer.write_async` が `Ok(0)` を返した場合は [`IoErrorKind::WriteZero`](./types/IoError.md) を返します。
  * 読み書き戻り値がスライス長を超えた場合は [`IoErrorKind::InvalidData`](./types/IoError.md) を返します。
  * その他のエラーは発生時点でそのまま返却します。
