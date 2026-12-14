[仕様トップ](../../index.md) > [System.IO](../index.md) > Seek ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/Seek.md)

# Seek トレイト

ストリーム内の現在読み書き位置（バイトオフセット）を移動・照会するためのトレイトです。ファイルやインメモリカーソル等、ランダムアクセス可能な型のみが実装します。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::Seek` でも再公開）
* **対応する .NET 11 型：** `System.IO.Stream.Seek` / `Stream.Position`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **シーク可能型の静的分離：** .NET の `Stream` ではソケットやパイプ等でも `Seek` メソッドが存在し実行時に `NotSupportedException` が発生しますが、`dotrs` では `File` や `Cursor` 等シーク可能な型のみが `Seek` トレイトを実装するため、非対応ストリームへのシーク呼び出しはコンパイルエラーになります。
> * **戻り値は常に新しい絶対位置：** `seek`・`stream_position` は先頭からの絶対バイト位置を `IoResult<u64>` として返します（`.NET` の `long` ではなく非負の `u64`）。
> * **基準位置型：** `.NET` の `(long offset, SeekOrigin origin)` の 2 引数ではなく、位置基準とオフセットを一体化した列挙型 [`SeekFrom`](./SeekFrom.md) を 1 引数で受け取ります。

---

## トレイト定義と実装型

```rust
pub trait Seek {
    fn seek(&mut self, pos: SeekFrom) -> IoResult<u64>;
    fn rewind(&mut self) -> IoResult<()> { /* デフォルト実装あり */ }
    fn stream_position(&mut self) -> IoResult<u64> { /* デフォルト実装あり */ }
}
```

### 主な実装型

* `&mut S`（`S: Seek + ?Sized`）— 可変参照のままトレイト境界へ委譲
* [`BufReader<R>`](../BufReader.md)（`R: Seek`）— バッファ範囲内の相対シークは OS シークを発生させず内部カーソル移動のみで高速処理
* [`BufWriter<W>`](../BufWriter.md)（`W: Write + Seek`）— シーク前に内部バッファを自動フラッシュしてから位置移動
* [`Cursor<T>`](../Cursor.md) / [`SliceCursor<'_>`](../SliceCursor.md) — インメモリストリーム
* [`File`](../File.md)（`feature = "fs"`）— OS ファイルストリーム

---

## メソッド一覧

| メソッド | 種別 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `seek` | 必須 | `Stream.Seek(long, SeekOrigin)` | [`IoResult<u64>`](./IoError.md) | 指定した基準位置とオフセットへストリーム位置を移動し、新しい絶対位置を返します | [例](../../../examples/System.IO/types/Seek.md#seek) |
| `rewind` | デフォルト | `Stream.Position = 0` | [`IoResult<()>`](./IoError.md) | ストリームの現在位置を先頭（オフセット `0`）へ戻します | [例](../../../examples/System.IO/types/Seek.md#rewind) |
| `stream_position` | デフォルト | `Stream.Position` 取得 | [`IoResult<u64>`](./IoError.md) | 現在位置を変更せずに先頭からの絶対バイト位置を返します | [例](../../../examples/System.IO/types/Seek.md#stream_position) |

---

## メソッド詳細

### seek
[コード例を見る](../../../examples/System.IO/types/Seek.md#seek)

```rust
fn seek(&mut self, pos: SeekFrom) -> IoResult<u64>
```

[`SeekFrom`](./SeekFrom.md) で指定された基準位置（`Start` / `End` / `Current`）とオフセットに従って読み書き位置を移動し、移動後の先頭からの絶対位置（バイト単位）を返します。このメソッドは実装型が必ず提供します。

* **引数：**
  * `pos: SeekFrom` — 基準位置とオフセットの指定
* **戻り値：** 移動後の先頭からの絶対バイト位置 `Ok(new_pos)`
* **エラー条件：**
  * 移動先が 0 未満（負の位置）になる場合やオーバーフローする場合：[`IoErrorKind::InvalidInput`](./IoError.md) 等の [`IoError`](./IoError.md)
  * `BufWriter` 等で事前フラッシュに失敗した場合や下位シーク失敗時の [`IoError`](./IoError.md)

### rewind
[コード例を見る](../../../examples/System.IO/types/Seek.md#rewind)

```rust
fn rewind(&mut self) -> IoResult<()>
```

`self.seek(SeekFrom::Start(0)).map(|_| ())` を呼び出し、ストリーム位置を先頭（オフセット `0`）へ巻き戻します。

* **引数：** なし
* **戻り値：** 先頭への移動に成功した場合は `Ok(())`
* **エラー条件：** `seek(SeekFrom::Start(0))` が返した [`IoError`](./IoError.md)

### stream_position
[コード例を見る](../../../examples/System.IO/types/Seek.md#stream_position)

```rust
fn stream_position(&mut self) -> IoResult<u64>
```

`self.seek(SeekFrom::Current(0))` を呼び出し、現在位置を動かさずに先頭からの絶対バイト位置を取得します。

* **引数：** なし
* **戻り値：** 現在の絶対バイト位置 `Ok(pos)`
* **エラー条件：** `seek(SeekFrom::Current(0))` が返した [`IoError`](./IoError.md)
