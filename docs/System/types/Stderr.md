[仕様トップ](../../index.md) > [System](../index.md) > Stderr ｜ [この型のコード例一覧へ](../../../examples/System/types/Stderr.md)

# Stderr

標準エラー出力ストリームを表すゼロサイズ構造体です。[`Console::stderr()`](../Console.md#stderr) または `Stderr::new()` から取得し、文字列の書き込みおよび [`Write`](../../System.IO/types/Write.md) / [`AsyncWrite`](../../System.IO/types/AsyncWrite.md) トレイトを介した同期・非同期バイト出力を提供します。

* **名前空間：** `dotrs::System`
* **対応する .NET 11 型：** `System.IO.Stream` / `System.IO.TextWriter`（`Console.OpenStandardError()`・`Console.Error` に相当）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **構造体定義とエラー返却：** `#[derive(Clone, Copy, Debug, Default)] pub struct Stderr;` として定義されています。[`Console::write_error`](../Console.md#write_error) がエラーを無視するのに対し、`Stderr::write_str`・`Write::write`・`Write::flush` 等はすべて `IoResult`（[`IoError`](../../System.IO/types/IoError.md)）を返します。
> * **端末出力と非端末出力：** Windows で標準エラー出力が対話コンソールの場合は `write_str` が `WriteConsoleW` で UTF-16 出力を行い、パイプ・ファイルリダイレクト時は UTF-8 バイト列を書き込みます。
> * **非対応デバイスに対する `flush`：** コンソール端末・TTY・パイプ・NUL デバイス（`/dev/null`）などカーネルがフラッシュ非対応のハンドルではエラーにせず `Ok(())` を返します。

## 実装トレイト一覧

| トレイト | 主な提供機能 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug`, `Default` | 値コピー・デバッグ出力・既定生成（`Stderr::new()` と等価） |
| [`Write`](../../System.IO/types/Write.md) | `write`, `flush`（必須実装）および `write_all`（デフォルト実装） |
| [`AsyncWrite`](../../System.IO/types/AsyncWrite.md) | `write_async`, `flush_async`（必須実装）および `write_all_async`（デフォルト実装） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `Console.OpenStandardError` / `Error` | `Stderr` | 標準エラー出力ストリームハンドルを生成 | [例](../../../examples/System/types/Stderr.md#new) |
| `write_str` | `Console.Error.Write(string)` | `IoResult<()>` | UTF-8 文字列全体を標準エラー出力へ書き込み | [例](../../../examples/System/types/Stderr.md#write_str) |
| `write` | `Stream.Write` | `IoResult<usize>` | `Write` トレイト実装によるバイト列の同期書き込み | [例](../../../examples/System/types/Stderr.md#write) |
| `flush` | `Stream.Flush` | `IoResult<()>` | `Write` トレイト実装による標準エラー出力のフラッシュ | [例](../../../examples/System/types/Stderr.md#flush) |
| `write_async` | `Stream.WriteAsync` | `IoResult<usize>` | `AsyncWrite` トレイト実装によるバイト列の非同期書き込み | [例](../../../examples/System/types/Stderr.md#write_async) |
| `flush_async` | `Stream.FlushAsync` | `IoResult<()>` | `AsyncWrite` トレイト実装による標準エラー出力の非同期フラッシュ | [例](../../../examples/System/types/Stderr.md#flush_async) |

## メソッド詳細

### new

[コード例を見る](../../../examples/System/types/Stderr.md#new)

```rust
pub const fn new() -> Self
```

`Stderr` インスタンスを生成する定数コンストラクタです。[`Console::stderr()`](../Console.md#stderr) や `Stderr::default()` と同一のハンドルを返します。

* **引数：** なし。
* **戻り値：** 新しい `Stderr` 値。
* **エラー条件 / 境界挙動：** 失敗しないため `const fn` としてコンパイル時評価可能です。

### write_str

[コード例を見る](../../../examples/System/types/Stderr.md#write_str)

```rust
pub fn write_str(&mut self, text: &str) -> IoResult<()>
```

UTF-8 文字列 `text` 全体を標準エラー出力へ書き込みます。

* **引数：**
  * `&mut self` — `Stderr` への可変参照。
  * `text: &str` — 出力する UTF-8 文字列。
* **戻り値：** すべての書き込みが完了した場合は `Ok(())`、失敗時は [`IoError`](../../System.IO/types/IoError.md)。
* **エラー条件 / 境界挙動：**
  * `text.is_empty()` の場合は書き込みを行わず即座に `Ok(())` を返します。
  * Windows で標準エラー出力ハンドルが `NULL` の場合はエラーにせず `Ok(())` を返します。対話コンソール時は `WriteConsoleW`（最大 32,768 UTF-16 単位ずつ分割）、非コンソール時は `WriteFile` で全バイト書き込みます。
  * Linux では `EINTR` を自動リトライしながら全バイト書き込みます。

### write

[コード例を見る](../../../examples/System/types/Stderr.md#write)

```rust
impl Write for Stderr {
    fn write(&mut self, buf: &[u8]) -> IoResult<usize>
}
```

[`Write`](../../System.IO/types/Write.md) トレイトの実装として、バイト列 `buf` を標準エラー出力へ同期書き込みし、書き込んだバイト数を返します。

* **引数：**
  * `&mut self` — `Stderr` への可変参照。
  * `buf: &[u8]` — 書き込むバイト列。
* **戻り値：** 実際に書き込まれたバイト数 `IoResult<usize>`。
* **エラー条件 / 境界挙動：**
  * `buf.is_empty()` の場合は `Ok(0)` を返します。
  * Windows で標準エラー出力ハンドルが `NULL` の場合は `Ok(buf.len())` を返します。
  * 全バイト確実に書き込む場合は `Write::write_all` を使用してください。

### flush

[コード例を見る](../../../examples/System/types/Stderr.md#flush)

```rust
impl Write for Stderr {
    fn flush(&mut self) -> IoResult<()>
}
```

[`Write`](../../System.IO/types/Write.md) トレイトの実装として、標準エラー出力の OS バッファをフラッシュします。

* **引数：**
  * `&mut self` — `Stderr` への可変参照。
* **戻り値：** 成功時は `Ok(())`、失敗時は `IoError`。
* **エラー条件 / 境界挙動：**
  * Windows の対話コンソール・NUL デバイス・非対応パイプ（エラーコード `1`, `5`, `6`）や、Linux のパイプ・TTY・`/dev/null`（`EINVAL`, `EROFS`, `EBADF`）ではエラーにせず `Ok(())` を返します。

### write_async

[コード例を見る](../../../examples/System/types/Stderr.md#write_async)

```rust
impl AsyncWrite for Stderr {
    async fn write_async(&mut self, buf: &[u8]) -> IoResult<usize>
}
```

[`AsyncWrite`](../../System.IO/types/AsyncWrite.md) トレイトの実装として、バイト列 `buf` を非同期で標準エラー出力へ書き込みます。

* **引数：**
  * `&mut self` — `Stderr` への可変参照。
  * `buf: &[u8]` — 書き込むバイト列。
* **戻り値：** 書き込まれたバイト数 `IoResult<usize>`。
* **エラー条件 / 境界挙動：**
  * `buf.is_empty()` の場合はスレッドオフロードを行わず即座に `Ok(0)` を返します。
  * それ以外の場合は `buf` を所有権付きバッファへ複製し、[`Task::run`](../../System.Threading/Task.md) 上で OS 書き込みを実行します。全バイト出力には `AsyncWrite::write_all_async` が利用できます。

### flush_async

[コード例を見る](../../../examples/System/types/Stderr.md#flush_async)

```rust
impl AsyncWrite for Stderr {
    async fn flush_async(&mut self) -> IoResult<()>
}
```

[`AsyncWrite`](../../System.IO/types/AsyncWrite.md) トレイトの実装として、標準エラー出力の OS バッファを非同期でフラッシュします。

* **引数：**
  * `&mut self` — `Stderr` への可変参照。
* **戻り値：** 成功時は `Ok(())`、失敗時は `IoError`。
* **エラー条件 / 境界挙動：** 同期版 [`flush`](#flush) と同一の規則に従い、非対応デバイスでの無害なエラーコードは `Ok(())` として吸収します。
