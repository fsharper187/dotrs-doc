[仕様トップ](../../index.md) > [System.IO](../index.md) > BufRead ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/BufRead.md)

# BufRead

内部バッファを直接参照できる同期リーダー向けの拡張トレイトです。[`Read`](./Read.md) をスーパートレイトとして継承し、余分なコピーを抑えながら区切りバイト単位（`read_until`）や行単位（`read_line` / `lines`）の読み取りを提供します。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::BufRead` でも再公開）
* **対応する .NET 11 型：** `System.IO.StreamReader`（バッファ参照・行読み取り操作群）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **バイナリ安全かつゼロコピーな内部バッファ公開：** .NET の `StreamReader` はテキスト文字（`char`）中心に隠蔽されていますが、`dotrs` の `BufRead` は `fill_buf` / `consume` によって内部未読バイトスライス `&[u8]` を直接参照でき、任意区切り文字の走査や独自パーサーをゼロコピーで構築できます。
> * **`read_line` の末尾改行保持と UTF-8 非破壊検証：** `read_line` は末尾の `\n`（および `\r\n`）を文字列内に保持したまま返し、UTF-8 として不正なバイト列が含まれていた場合は `IoErrorKind::InvalidUtf8` を返して呼び出し元の `buf: &mut String` を変更しません（末尾の `\n` / `\r\n` を除去して反復したい場合は [`lines`](#lines) を使用します）。
> * **インメモリ型への直接実装：** `BufReader<R>` に加え、`&[u8]`・`Cursor<T>`（`T: AsRef<[u8]>`）・`SliceCursor<'_>`・`Take<R>`（`R: BufRead`）が直接 `BufRead` を実装しているため、追加のラップなしで `read_line` や `lines` を呼び出せます。

---

## トレイト定義と実装型

```rust
pub trait BufRead: Read {
    fn fill_buf(&mut self) -> IoResult<&[u8]>;
    fn consume(&mut self, amt: usize);
    fn read_until(&mut self, byte: u8, buf: &mut Vec<u8>) -> IoResult<usize> { /* デフォルト実装あり */ }
    fn read_line(&mut self, buf: &mut String) -> IoResult<usize> { /* デフォルト実装あり */ }
    fn lines(self) -> Lines<Self> where Self: Sized { /* デフォルト実装あり */ }
}
```

### 主な実装型

* `&mut B`（`B: BufRead + ?Sized`）— 可変参照のままトレイト境界へ委譲
* `&[u8]` — スライス全体を未読バッファとして直接公開
* [`BufReader<R>`](../BufReader.md)（`R: Read`）— 任意の `Read` に対する汎用バッファ付きリーダー
* [`Cursor<T>`](../Cursor.md)（`T: AsRef<[u8]>`）— インメモリカーソル
* [`SliceCursor<'_>`](../SliceCursor.md) — 借用スライスカーソル
* [`Take<R>`](./Take.md)（`R: BufRead`）— 上限バイト数制限付きアダプタ

---

## メソッド一覧

| メソッド | 種別 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `fill_buf` | 必須 | 独自拡張（内部バッファ取得） | [`IoResult<&[u8]>`](./IoError.md) | 内部バッファに保持されている未読バイトスライスを返し、空なら補充します | [例](../../../examples/System.IO/types/BufRead.md#fill_buf) |
| `consume` | 必須 | 独自拡張（消費位置進行） | `()` | `fill_buf` で読み取った先頭 `amt` バイトを消費済みとして進めます | [例](../../../examples/System.IO/types/BufRead.md#consume) |
| `read_until` | デフォルト | 独自拡張（区切りバイト読込） | [`IoResult<usize>`](./IoError.md) | 指定バイト `byte` が出現するか EOF に達するまで読み取って `buf` へ追記します | [例](../../../examples/System.IO/types/BufRead.md#read_until) |
| `read_line` | デフォルト | `TextReader.ReadLine` | [`IoResult<usize>`](./IoError.md) | 1 行分（末尾 `\n` 含む）を読み取って UTF-8 検証し `buf` へ追記します | [例](../../../examples/System.IO/types/BufRead.md#read_line) |
| `lines` | デフォルト | `File.ReadLines` 相当 | [`Lines<Self>`](./Lines.md) | 改行（`\n` / `\r\n`）を除去しながら 1 行ずつ返すイテレータへ変換します | [例](../../../examples/System.IO/types/BufRead.md#lines) |

---

## メソッド詳細

### fill_buf
[コード例を見る](../../../examples/System.IO/types/BufRead.md#fill_buf)

```rust
fn fill_buf(&mut self) -> IoResult<&[u8]>
```

内部バッファの現在未読領域を返します。内部バッファが空の場合は下位ストリームからデータを補充して返します。読み取ったバイトを実際に消費するには対になる [`consume`](#consume) を呼び出してください。

* **引数：** なし
* **戻り値：** 内部バッファ内の利用可能なバイトスライス `Ok(&[u8])`（EOF に到達した場合は空スライス `Ok(&[])`）
* **エラー条件：** 下位ストリームからの補充時に発生した [`IoError`](./IoError.md)

### consume
[コード例を見る](../../../examples/System.IO/types/BufRead.md#consume)

```rust
fn consume(&mut self, amt: usize)
```

直前の `fill_buf` で参照した内部バッファの先頭 `amt` バイトを消費済みとしてマークし、カーソルを前進させます。

* **引数：**
  * `amt: usize` — 消費するバイト数（通常は直前の `fill_buf` が返したスライス長以下の値）
* **戻り値：** なし
* **境界挙動：** 標準実装（`BufReader`, `&[u8]`, `Cursor`, `SliceCursor`, `Take`）では未読残量を超える `amt` が渡されてもパニックせず、残量上限までクランプして消費します

### read_until
[コード例を見る](../../../examples/System.IO/types/BufRead.md#read_until)

```rust
fn read_until(&mut self, byte: u8, buf: &mut Vec<u8>) -> IoResult<usize>
```

区切りバイト `byte` が出現するまで（その `byte` 自身も含む）、またはストリーム終端（EOF）に達するまで `fill_buf` と `consume` を繰り返しながら `buf` の末尾へバイト列を追記します。

* **引数：**
  * `byte: u8` — 停止条件となる区切りバイト値
  * `buf: &mut Vec<u8>` — 読み取ったバイト列を追記するベクタ
* **戻り値：** 今回新たに読み取って追記した合計バイト数 `Ok(total)`（既に EOF の場合は `Ok(0)`。オーバーフロー時は `usize::MAX` へ飽和）
* **境界挙動：** `fill_buf` が `IoErrorKind::Interrupted` を返した場合は自動的にリトライします
* **エラー条件：** `Interrupted` 以外の [`IoError`](./IoError.md)

### read_line
[コード例を見る](../../../examples/System.IO/types/BufRead.md#read_line)

```rust
fn read_line(&mut self, buf: &mut String) -> IoResult<usize>
```

改行バイト `b'\n'` が出現するか EOF に達するまで読み取り、有効な UTF-8 であることを検証したうえで `buf` へ追記します。読み取った行の末尾に含まれる `\n`（または `\r\n`）はそのまま保持されます。

* **引数：**
  * `buf: &mut String` — 読み取った 1 行を追記する文字列バッファ（1 行ごとに新規読込する場合は呼び出し前に `buf.clear()` を行ってください）
* **戻り値：** 今回読み取ったバイト数 `Ok(n)`（EOF の場合は `Ok(0)` となり、`buf` は変更されません）
* **エラー条件：**
  * 読み取ったバイト列が有効な UTF-8 でない場合：[`IoErrorKind::InvalidUtf8`](./IoError.md)（`buf` は変更されません）
  * 読み取り中に発生した [`IoError`](./IoError.md)

### lines
[コード例を見る](../../../examples/System.IO/types/BufRead.md#lines)

```rust
fn lines(self) -> Lines<Self>
where
    Self: Sized,
```

リーダー自身を消費し、各行の末尾の `\n` および `\r\n` を除去しながら `IoResult<String>` を順に生成するイテレータ [`Lines<Self>`](./Lines.md) を返します。

* **引数：** なし（`self` を所有権で受け取ります）
* **戻り値：** 行イテレータ [`Lines<Self>`](./Lines.md)
