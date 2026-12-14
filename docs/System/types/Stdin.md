[仕様トップ](../../index.md) > [System](../index.md) > Stdin ｜ [この型のコード例一覧へ](../../../examples/System/types/Stdin.md)

# Stdin

標準入力ストリームを表すゼロサイズ構造体です。[`Console::stdin()`](../Console.md#stdin) または `Stdin::new()` から取得し、行単位の同期・非同期読み取りに加え、[`Read`](../../System.IO/types/Read.md) および [`AsyncRead`](../../System.IO/types/AsyncRead.md) トレイトを介したバイトストリーム読み取りを提供します。

* **名前空間：** `dotrs::System`
* **対応する .NET 11 型：** `System.IO.Stream` / `System.IO.TextReader`（`Console.OpenStandardInput()`・`Console.In` に相当）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **構造体定義：** `#[derive(Clone, Copy, Debug, Default)] pub struct Stdin;` として定義されており、状態はプロセス全体で共有される PAL 内部の排他ロック付き入力バッファ（`GLOBAL_STDIN`）で管理されます。そのため、複数の `Stdin` 値（または [`Console::read_line`](../Console.md#read_line) と [`Read::read`](#read)）を混在して呼び出してもパイプ受信時の行跨ぎバイトが取りこぼされません。
> * **EOF とエラー表現：** `read_line` は EOF 到達時に `Ok(None)` を返し、不正な UTF-8 入力時は `IoErrorKind::InvalidUtf8` を含む [`IoError`](../../System.IO/types/IoError.md) を返します。
> * **非同期読み取り：** `read_line_async` および `AsyncRead::read_async` は内部で [`Task::run`](../../System.Threading/Task.md) を用いてブロッキング OS 読み取りをワーカースレッドへオフロードします。

## 実装トレイト一覧

| トレイト | 主な提供機能 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug`, `Default` | 値コピー・デバッグ出力・既定生成（`Stdin::new()` と等価） |
| [`Read`](../../System.IO/types/Read.md) | `read`（必須実装）および `read_exact`, `read_to_end`, `read_to_string`, `take`（デフォルト実装） |
| [`AsyncRead`](../../System.IO/types/AsyncRead.md) | `read_async`（必須実装）および `read_exact_async`, `read_to_end_async`, `read_to_string_async`（デフォルト実装） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `Console.OpenStandardInput` / `In` | `Stdin` | 標準入力ストリームハンドルを生成 | [例](../../../examples/System/types/Stdin.md#new) |
| `read_line` | `Console.In.ReadLine` | `IoResult<Option<String>>` | 1 行を同期読み取り（改行除去・EOF 時 `Ok(None)`） | [例](../../../examples/System/types/Stdin.md#read_line) |
| `read_line_async` | `Console.In.ReadLineAsync` | `IoResult<Option<String>>` | 1 行を非同期読み取り（改行除去・EOF 時 `Ok(None)`） | [例](../../../examples/System/types/Stdin.md#read_line_async) |
| `read` | `Stream.Read` | `IoResult<usize>` | `Read` トレイト実装によるバイト列の同期読み取り | [例](../../../examples/System/types/Stdin.md#read) |
| `read_async` | `Stream.ReadAsync` | `IoResult<usize>` | `AsyncRead` トレイト実装によるバイト列の非同期読み取り | [例](../../../examples/System/types/Stdin.md#read_async) |

## メソッド詳細

### new

[コード例を見る](../../../examples/System/types/Stdin.md#new)

```rust
pub const fn new() -> Self
```

`Stdin` インスタンスを生成する定数コンストラクタです。[`Console::stdin()`](../Console.md#stdin) や `Stdin::default()` と同一のハンドルを返します。

* **引数：** なし。
* **戻り値：** 新しい `Stdin` 値。
* **エラー条件 / 境界挙動：** 失敗しないため `const fn` としてコンパイル時評価可能です。

### read_line

[コード例を見る](../../../examples/System/types/Stdin.md#read_line)

```rust
pub fn read_line(&mut self) -> IoResult<Option<String>>
```

標準入力から 1 行を読み取り、末尾の `\r\n` または `\n` を除去した文字列を返します。

* **引数：**
  * `&mut self` — `Stdin` への可変参照。
* **戻り値：**
  * `Ok(Some(line))` — 読み取った 1 行（改行文字は含まれません）。改行なしで EOF に到達した場合でも 1 バイト以上読み取れていれば `Ok(Some(line))`（末尾に `\r` があれば除去）を返します。
  * `Ok(None)` — 1 バイトも読み取れないまま入力終端（EOF、Windows コンソール時は Ctrl+Z `0x1A` やパイプ終了、Linux 時は `EBADF` や `read == 0`）に到達した場合。
* **エラー条件 / 境界挙動：**
  * 入力バイト列が有効な UTF-8 でない場合は `IoErrorKind::InvalidUtf8` の [`IoError`](../../System.IO/types/IoError.md) を返します（Windows 対話コンソール時は `ReadConsoleW` 経由で UTF-16 から損失置換付きデコードされます）。
  * OS の読み取りエラー発生時は対応する `IoError` を返します。

### read_line_async

[コード例を見る](../../../examples/System/types/Stdin.md#read_line_async)

```rust
pub async fn read_line_async(&mut self) -> IoResult<Option<String>>
```

`Task::run` を用いてワーカースレッド上で [`read_line`](#read_line) を実行し、標準入力から非同期で 1 行読み取ります。

* **引数：**
  * `&mut self` — `Stdin` への可変参照。
* **戻り値：** 解決値として `IoResult<Option<String>>` を返す `Future`（仕様・EOF・UTF-8 エラー条件は [`read_line`](#read_line) と同一です）。
* **エラー条件 / 境界挙動：**
  * `read_line` と同じく、EOF 時は `Ok(None)`、不正 UTF-8 時は `IoErrorKind::InvalidUtf8` を返します。

### read

[コード例を見る](../../../examples/System/types/Stdin.md#read)

```rust
impl Read for Stdin {
    fn read(&mut self, buf: &mut [u8]) -> IoResult<usize>
}
```

[`Read`](../../System.IO/types/Read.md) トレイトの実装として、標準入力から最大 `buf.len()` バイトを同期的に読み取ります。

* **引数：**
  * `&mut self` — `Stdin` への可変参照。
  * `buf: &mut [u8]` — 読み取り先バイトスライス。
* **戻り値：** 実際に `buf` へ書き込んだバイト数 `IoResult<usize>`。EOF 到達時は `Ok(0)` を返します。
* **エラー条件 / 境界挙動：**
  * `buf.is_empty()` の場合は OS 読み取りを呼び出さず即座に `Ok(0)` を返します。
  * Linux で `EINTR` が発生した場合は内部でリトライし、`EBADF` の場合は `Ok(0)` として安全に終端扱いします。
  * `Read` トレイトのデフォルトメソッドである `read_exact`、`read_to_end`、`read_to_string`、`take` もすべて利用可能です。

### read_async

[コード例を見る](../../../examples/System/types/Stdin.md#read_async)

```rust
impl AsyncRead for Stdin {
    async fn read_async(&mut self, buf: &mut [u8]) -> IoResult<usize>
}
```

[`AsyncRead`](../../System.IO/types/AsyncRead.md) トレイトの実装として、標準入力から最大 `buf.len()` バイトを非同期で読み取ります。

* **引数：**
  * `&mut self` — `Stdin` への可変参照。
  * `buf: &mut [u8]` — 読み取り先バイトスライス。
* **戻り値：** 実際に `buf` へ書き込んだバイト数 `IoResult<usize>`（EOF 時は `Ok(0)`）。
* **エラー条件 / 境界挙動：**
  * `buf.is_empty()` の場合はスレッドオフロードを行わず即座に `Ok(0)` を返します。
  * 内部で `Task::run` により一時バッファへ読み取った後に `buf` へ安全にコピーします。万一読み取りサイズが `buf.len()` を超えた場合はパニックせず `IoErrorKind::InvalidData` を返します。
  * `AsyncRead` トレイトのデフォルトメソッドである `read_exact_async`、`read_to_end_async`、`read_to_string_async` もすべて利用可能です。
