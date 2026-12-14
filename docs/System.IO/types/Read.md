[仕様トップ](../../index.md) > [System.IO](../index.md) > Read ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/Read.md)

# Read トレイト

バイト列を同期的に読み取るための基本トレイトです。ファイル・インメモリカーソル・バッファ付きリーダー・ネットワークストリーム・`&[u8]` スライス等を統一インターフェースで抽象化します。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::Read` でも再公開）
* **対応する .NET 11 型：** `System.IO.Stream`（読み取り操作群）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **読み取り専用トレイトとしての分離：** .NET の `Stream` は読み取り・書き込み・シークを単一抽象クラスに統合して実行時 `CanRead` 等と `NotSupportedException` で判定しますが、`dotrs` では [`Read`](./Read.md)・[`Write`](./Write.md)・[`Seek`](./Seek.md) を独立トレイトに分離し、読み取り不可の型へ読み取り呼び出しを行うミスをコンパイル時に防止します。
> * **`&[u8]` の直接実装：** バイトスライス `&[u8]` がそのまま `Read` を実装しているため、`MemoryStream` のラッパーを作らずにゼロコピーの読み取りストリームとして関数へ渡せます。
> * **Panic-Free な戻り値長チェック：** `read_exact`・`read_to_end` では下位 `read` が返したバイト数 `n` に対して `buf.get_mut(n..)` / `chunk.get(..n)` による境界検査を行い、バッファ長超過時はパニックせず `IoErrorKind::InvalidData` を返します。
> * **UTF-8 不正時の非破壊保証：** `read_to_string` は一時 `Vec<u8>` へ全バイトを読み取ってから UTF-8 検証を行うため、不正バイト列（`IoErrorKind::InvalidUtf8`）で失敗しても呼び出し元の `out: &mut String` は変更されません。

---

## トレイト定義と実装型

```rust
pub trait Read {
    fn read(&mut self, buf: &mut [u8]) -> IoResult<usize>;
    fn read_exact(&mut self, buf: &mut [u8]) -> IoResult<()> { /* デフォルト実装あり */ }
    fn read_to_end(&mut self, out: &mut Vec<u8>) -> IoResult<usize> { /* デフォルト実装あり */ }
    fn read_to_string(&mut self, out: &mut String) -> IoResult<usize> { /* デフォルト実装あり */ }
    fn take(self, limit: u64) -> Take<Self> where Self: Sized { /* デフォルト実装あり */ }
}
```

### 主な実装型

* `&mut R`（`R: Read + ?Sized`）— 可変参照のままトレイト境界へ委譲
* `&[u8]` — ゼロコピーで先頭スライスを進めながら読み取り
* [`Take<R>`](./Take.md)（`R: Read`）— 最大読み取りバイト数を制限するアダプタ
* [`BufReader<R>`](../BufReader.md)（`R: Read`）— 内部バッファリング付きリーダー
* [`Cursor<T>`](../Cursor.md) / [`SliceCursor<'_>`](../SliceCursor.md) — インメモリストリーム
* [`File`](../File.md)（`feature = "fs"`）— OS ファイルストリーム

---

## メソッド一覧

| メソッド | 種別 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `read` | 必須 | `Stream.Read(Span<byte>)` | [`IoResult<usize>`](./IoError.md) | 読み取れる範囲のバイト列を `buf` へ読み込み、読み取りバイト数を返します | [例](../../../examples/System.IO/types/Read.md#read) |
| `read_exact` | デフォルト | `Stream.ReadExactly(Span<byte>)` | [`IoResult<()>`](./IoError.md) | `buf` を満たすまで繰り返し読み取り、途中で終端に達した場合はエラーを返します | [例](../../../examples/System.IO/types/Read.md#read_exact) |
| `read_to_end` | デフォルト | `Stream.CopyTo` 等価 | [`IoResult<usize>`](./IoError.md) | 終端（EOF）まで全バイトを読み取って `out` の末尾へ追記します | [例](../../../examples/System.IO/types/Read.md#read_to_end) |
| `read_to_string` | デフォルト | `StreamReader.ReadToEnd` | [`IoResult<usize>`](./IoError.md) | 終端（EOF）まで読み取って UTF-8 検証し、`out` へ追記します | [例](../../../examples/System.IO/types/Read.md#read_to_string) |
| `take` | デフォルト | 独自拡張（制限アダプタ） | [`Take<Self>`](./Take.md) | 最大 `limit` バイトまでしか読み取らないアダプタでラップします | [例](../../../examples/System.IO/types/Read.md#take) |

---

## メソッド詳細

### read
[コード例を見る](../../../examples/System.IO/types/Read.md#read)

```rust
fn read(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

ストリームからバイト列を読み取り、`buf` の先頭から最大 `buf.len()` バイトまで格納して、実際に読み取ったバイト数を返します。このメソッドは実装型が必ず提供します。

* **引数：**
  * `buf: &mut [u8]` — 読み取ったデータを格納する可変バイトスライス
* **戻り値：** 読み取ったバイト数 `Ok(n)`（`0 <= n <= buf.len()`）
* **境界挙動：**
  * `Ok(0)` は通常ストリームの終端（EOF）到達、または `buf.is_empty()` が渡されたことを示します
  * 1 回の呼び出しで `buf.len()` 未満のバイト数（部分読み取り）を返すことが許されています
* **エラー条件：** 下位の入出力エラー（[`IoError`](./IoError.md)）

### read_exact
[コード例を見る](../../../examples/System.IO/types/Read.md#read_exact)

```rust
fn read_exact(&mut self, mut buf: &mut [u8]) -> IoResult<()>
```

`buf` の全要素が埋まるまで `read` を繰り返し呼び出します。固定長ヘッダやバイナリレコードの読み取りに使用します。

* **引数：**
  * `buf: &mut [u8]` — 正確に `buf.len()` バイトだけ読み取る対象バッファ
* **戻り値：** バッファ全量の読み取りに成功した場合は `Ok(())`
* **境界挙動：** `buf` が空スライス（`len == 0`）の場合は `read` を呼ばず即座に `Ok(())` を返します
* **エラー条件：**
  * バッファを満たす前に `read` が `Ok(0)` を返した場合：[`IoErrorKind::UnexpectedEof`](./IoError.md)
  * `read` が `buf.len()` を超える値を返した場合：[`IoErrorKind::InvalidData`](./IoError.md)
  * その他 `read` が返した [`IoError`](./IoError.md)（既定実装では `Interrupted` の自動再試行を行わないため、必要な場合は呼び出し側または [`BufReader`](../BufReader.md) 側で処理します）

### read_to_end
[コード例を見る](../../../examples/System.IO/types/Read.md#read_to_end)

```rust
fn read_to_end(&mut self, out: &mut Vec<u8>) -> IoResult<usize>
```

内部の 4096 バイトチャンクバッファを用いて `read` が `Ok(0)` を返すまで読み取りを続け、取得したバイト列を `out` の末尾へ追加します。

* **引数：**
  * `out: &mut Vec<u8>` — 読み取った全バイトを追記するベクタ（既存内容は保持され、末尾に追加されます）
* **戻り値：** 今回新たに読み取って追記した合計バイト数 `Ok(total)`（オーバーフロー時は `usize::MAX` へ飽和）
* **エラー条件：**
  * `read` がチャンク長を超える値を返した場合：[`IoErrorKind::InvalidData`](./IoError.md)
  * 読み取り途中で `read` が返した [`IoError`](./IoError.md)（それ以前に読み取ったバイト列は `out` に残ります）

### read_to_string
[コード例を見る](../../../examples/System.IO/types/Read.md#read_to_string)

```rust
fn read_to_string(&mut self, out: &mut String) -> IoResult<usize>
```

`read_to_end` で終端まで全バイトを一時 `Vec<u8>` へ読み取ったうえで有効な UTF-8 かを検証し、成功した場合のみ `out` へ追記します。

* **引数：**
  * `out: &mut String` — デコードした UTF-8 文字列を追記する `String`
* **戻り値：** 今回読み取ったバイト数 `Ok(n)`
* **エラー条件：**
  * 読み取ったバイト列が有効な UTF-8 でない場合：[`IoErrorKind::InvalidUtf8`](./IoError.md)（この場合 `out` は変更されません）
  * 読み取り途中で発生した [`IoError`](./IoError.md)

### take
[コード例を見る](../../../examples/System.IO/types/Read.md#take)

```rust
fn take(self, limit: u64) -> Take<Self>
where
    Self: Sized,
```

リーダー自身を消費し、最大 `limit` バイトまでしか読み取らないアダプタ [`Take<Self>`](./Take.md) を生成して返します。Content-Length 指定付きのボディ読み取りやサイズ上限付きパースに便利です。

* **引数：**
  * `limit: u64` — 許可する最大読み取りバイト数
* **戻り値：** 読み取り上限付きの [`Take<Self>`](./Take.md)
