[仕様トップ](../../index.md) > [System.Diagnostics](../index.md) > ChildStreams ｜ [この型のコード例一覧へ](../../../examples/System.Diagnostics/types/ChildStreams.md)

# ChildStreams（`ChildStdin` / `ChildStdout` / `ChildStderr`）

[`ProcessStartInfo`](./ProcessStartInfo.md) で [`Stdio::Piped`](./Stdio.md) を指定して [`Process`](../Process.md) を起動した際に、[`Process::stdin`](../Process.md)・[`Process::stdout`](../Process.md)・[`Process::stderr`](../Process.md) から取得できる子プロセス標準入出力パイプストリーム型群です。それぞれ `dotrs::System::IO` の同期・非同期ストリームトレイト（`Read` / `Write` / `AsyncRead` / `AsyncWrite`）を実装しています。

* **名前空間：** `dotrs::System::Diagnostics`
* **収録型：** `ChildStdin`, `ChildStdout`, `ChildStderr`
* **対応する .NET 11 型：** `System.Diagnostics.Process.StandardInput` / `StandardOutput` / `StandardError` 相当
* **必要な Cargo Feature：** `process`
* **実装トレイト：**
  * `ChildStdin`：`core::fmt::Debug`, `dotrs::System::IO::Write`, `dotrs::System::IO::AsyncWrite`
  * `ChildStdout`：`core::fmt::Debug`, `dotrs::System::IO::Read`, `dotrs::System::IO::AsyncRead`
  * `ChildStderr`：`core::fmt::Debug`, `dotrs::System::IO::Read`, `dotrs::System::IO::AsyncRead`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **エンコーディング非依存の純粋バイトストリーム：** .NET の `StandardInput` / `StandardOutput` / `StandardError` は `StreamWriter` / `StreamReader`（テキスト層）ですが、`dotrs` の `ChildStdin` / `ChildStdout` / `ChildStderr` はすべて生バイト列（`&[u8]` / `&mut [u8]`）を扱うパイプストリームです。文字コード変換が必要な場合は [`ProcessEncoding`](./ProcessEncoding.md) や `EncodingReader` / `EncodingWriter` と組み合わせて使用します。
> * **ドロップによる EOF 通知：** `ChildStdin` は所有権を持っており、`.take()` で取り出して書き込みを終えた後に `drop`（スコープ離脱）すると OS パイプの書き込み端が閉じられ、子プロセスの標準入力へ即座に EOF が通知されます。[`Process::wait`](../Process.md#wait) 等は未取得の `stdin` を自動でドロップします。
> * **`Arc<Mutex<...>>` による同期・非同期両対応：** 各ストリームは内部パイプを `Arc<Mutex<...>>` で保護しており、`AsyncRead` / `AsyncWrite` 実装ではブロッキング I/O をワーカースレッドプール（`Task::run`）へオフロードしてイベントループのブロックを防ぎます。

## 収録型一覧

| 型 | 役割 | 実装している I/O トレイト |
| :--- | :--- | :--- |
| `ChildStdin` | 子プロセスの標準入力への書き込みパイプ（ドロップで EOF 通知） | `Write`, `AsyncWrite` |
| `ChildStdout` | 子プロセスの標準出力からの読み取りパイプ | `Read`, `AsyncRead` |
| `ChildStderr` | 子プロセスの標準エラー出力からの読み取りパイプ | `Read`, `AsyncRead` |

## メソッド一覧

`ChildStdin`・`ChildStdout`・`ChildStderr` には固有メソッドはなく、各 I/O トレイトの実装メソッドおよびそのデフォルト提供メソッド（`write_all`・`read_exact`・`read_to_string`・`write_all_async`・`read_exact_async`・`read_to_string_async` 等）を利用します。

| 型 / メソッド | トレイト実装 | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `ChildStdin::write` | `Write::write` | [`IoResult`](../../System.IO/types/IoError.md)`<usize>` | バッファのバイト列を標準入力パイプへ同期書き込みします | [例](../../../examples/System.Diagnostics/types/ChildStreams.md#childstdin_write) |
| `ChildStdin::flush` | `Write::flush` | [`IoResult`](../../System.IO/types/IoError.md)`<()>` | 標準入力パイプのバッファを同期フラッシュします | [例](../../../examples/System.Diagnostics/types/ChildStreams.md#childstdin_flush) |
| `ChildStdin::write_async` | `AsyncWrite::write_async` | [`IoResult`](../../System.IO/types/IoError.md)`<usize>` | バッファのバイト列を標準入力パイプへ非同期書き込みします | [例](../../../examples/System.Diagnostics/types/ChildStreams.md#childstdin_write_async) |
| `ChildStdin::flush_async` | `AsyncWrite::flush_async` | [`IoResult`](../../System.IO/types/IoError.md)`<()>` | 標準入力パイプの非同期フラッシュを完了します | [例](../../../examples/System.Diagnostics/types/ChildStreams.md#childstdin_flush_async) |
| `ChildStdout::read` | `Read::read` | [`IoResult`](../../System.IO/types/IoError.md)`<usize>` | 標準出力パイプから最大 `buf.len()` バイトを同期読み取りします | [例](../../../examples/System.Diagnostics/types/ChildStreams.md#childstdout_read) |
| `ChildStdout::read_to_end` | `Read::read_to_end` | [`IoResult`](../../System.IO/types/IoError.md)`<usize>` | 標準出力パイプを EOF まで同期読み取りして `Vec<u8>` へ追記します | [例](../../../examples/System.Diagnostics/types/ChildStreams.md#childstdout_read_to_end) |
| `ChildStdout::read_async` | `AsyncRead::read_async` | [`IoResult`](../../System.IO/types/IoError.md)`<usize>` | 標準出力パイプから最大 `buf.len()` バイトを非同期読み取りします | [例](../../../examples/System.Diagnostics/types/ChildStreams.md#childstdout_read_async) |
| `ChildStdout::read_to_end_async` | `AsyncRead::read_to_end_async` | [`IoResult`](../../System.IO/types/IoError.md)`<usize>` | 標準出力パイプを EOF まで非同期読み取りして `Vec<u8>` へ追記します | [例](../../../examples/System.Diagnostics/types/ChildStreams.md#childstdout_read_to_end_async) |
| `ChildStderr::read` | `Read::read` | [`IoResult`](../../System.IO/types/IoError.md)`<usize>` | 標準エラーパイプから最大 `buf.len()` バイトを同期読み取りします | [例](../../../examples/System.Diagnostics/types/ChildStreams.md#childstderr_read) |
| `ChildStderr::read_to_end` | `Read::read_to_end` | [`IoResult`](../../System.IO/types/IoError.md)`<usize>` | 標準エラーパイプを EOF まで同期読み取りして `Vec<u8>` へ追記します | [例](../../../examples/System.Diagnostics/types/ChildStreams.md#childstderr_read_to_end) |
| `ChildStderr::read_async` | `AsyncRead::read_async` | [`IoResult`](../../System.IO/types/IoError.md)`<usize>` | 標準エラーパイプから最大 `buf.len()` バイトを非同期読み取りします | [例](../../../examples/System.Diagnostics/types/ChildStreams.md#childstderr_read_async) |
| `ChildStderr::read_to_end_async` | `AsyncRead::read_to_end_async` | [`IoResult`](../../System.IO/types/IoError.md)`<usize>` | 標準エラーパイプを EOF まで非同期読み取りして `Vec<u8>` へ追記します | [例](../../../examples/System.Diagnostics/types/ChildStreams.md#childstderr_read_to_end_async) |

## メソッド詳細

### childstdin_write
[コード例を見る](../../../examples/System.Diagnostics/types/ChildStreams.md#childstdin_write)

```rust
// impl Write for ChildStdin
fn write(&mut self, buf: &[u8]) -> IoResult<usize>
```

`buf` の先頭から子プロセスの標準入力パイプへ同期書き込みし、実際に書き込まれたバイト数を返します。全バイトを確実に書き込む場合は `Write::write_all` を利用できます。

* **引数：** `buf` — 書き込むバイトスライス
* **戻り値：** 書き込まれたバイト数（`usize`）
* **エラー条件：** 子プロセスが既にパイプを閉じて終了している場合（`BrokenPipe`）や OS 書き込みエラー時に [`IoError`](../../System.IO/types/IoError.md) を返します。

### childstdin_flush
[コード例を見る](../../../examples/System.Diagnostics/types/ChildStreams.md#childstdin_flush)

```rust
// impl Write for ChildStdin
fn flush(&mut self) -> IoResult<()>
```

標準入力パイプに対する書き込みバッファをフラッシュします。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** OS パイプフラッシュが失敗した場合に [`IoError`](../../System.IO/types/IoError.md) を返します。

### childstdin_write_async
[コード例を見る](../../../examples/System.Diagnostics/types/ChildStreams.md#childstdin_write_async)

```rust
// impl AsyncWrite for ChildStdin
async fn write_async(&mut self, buf: &[u8]) -> IoResult<usize>
```

`buf` を複製してバックグラウンドタスク上で標準入力パイプへ非同期書き込みし、書き込まれたバイト数を返します。`buf` が空の場合はタスクを起動せず即座に `Ok(0)` を返します。

* **引数：** `buf` — 書き込むバイトスライス
* **戻り値：** 書き込まれたバイト数（`usize`）
* **エラー条件：** パイプ破損（`BrokenPipe`）や OS 書き込みエラー時に [`IoError`](../../System.IO/types/IoError.md) を返します。

### childstdin_flush_async
[コード例を見る](../../../examples/System.Diagnostics/types/ChildStreams.md#childstdin_flush_async)

```rust
// impl AsyncWrite for ChildStdin
async fn flush_async(&mut self) -> IoResult<()>
```

`AsyncWrite` トレイト要件を満たす非同期フラッシュメソッドです。OS パイプに対して即座に `Ok(())` を返します。

* **引数：** なし
* **戻り値：** `Ok(())`

### childstdout_read
[コード例を見る](../../../examples/System.Diagnostics/types/ChildStreams.md#childstdout_read)

```rust
// impl Read for ChildStdout
fn read(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

子プロセスの標準出力パイプから最大 `buf.len()` バイトを同期読み取りし、`buf` へ格納します。

* **引数：** `buf` — 読み取り先バッファ
* **戻り値：** 読み取られたバイト数（`0` は EOF に到達したことを示します）
* **エラー条件：** OS パイプ読み取りエラー時に [`IoError`](../../System.IO/types/IoError.md) を返します。

### childstdout_read_to_end
[コード例を見る](../../../examples/System.Diagnostics/types/ChildStreams.md#childstdout_read_to_end)

```rust
// impl Read for ChildStdout
fn read_to_end(&mut self, out: &mut Vec<u8>) -> IoResult<usize>
```

標準出力パイプから EOF に達するまで 4,096 バイト単位で繰り返し同期読み取りし、`out` の末尾へ追記します。戻り値は今回新たに読み取られた合計バイト数です。

* **引数：** `out` — 読み取りデータを追記する `Vec<u8>`
* **戻り値：** EOF までに新しく読み取られた合計バイト数（`usize`）
* **エラー条件：** 読み取り途中の OS エラーまたは内部長整合性エラー時に [`IoError`](../../System.IO/types/IoError.md) を返します。

### childstdout_read_async
[コード例を見る](../../../examples/System.Diagnostics/types/ChildStreams.md#childstdout_read_async)

```rust
// impl AsyncRead for ChildStdout
async fn read_async(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

ワーカースレッド上で標準出力パイプから最大 `buf.len()` バイトを非同期読み取りし、`buf` へコピーします。`buf` が空の場合はタスクを起動せず即座に `Ok(0)` を返します。

* **引数：** `buf` — 読み取り先バッファ
* **戻り値：** 読み取られたバイト数（`0` は EOF）
* **エラー条件：** 読み取り失敗時に [`IoError`](../../System.IO/types/IoError.md) を返します。

### childstdout_read_to_end_async
[コード例を見る](../../../examples/System.Diagnostics/types/ChildStreams.md#childstdout_read_to_end_async)

```rust
// impl AsyncRead for ChildStdout
async fn read_to_end_async(&mut self, out: &mut Vec<u8>) -> IoResult<usize>
```

標準出力パイプを EOF までバックグラウンドで非同期読み取りし、`out` の末尾へ追記します。

* **引数：** `out` — 読み取りデータを追記する `Vec<u8>`
* **戻り値：** 新たに読み取られた合計バイト数（`usize`）
* **エラー条件：** 読み取り途中の OS エラー時に [`IoError`](../../System.IO/types/IoError.md) を返します。

### childstderr_read
[コード例を見る](../../../examples/System.Diagnostics/types/ChildStreams.md#childstderr_read)

```rust
// impl Read for ChildStderr
fn read(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

子プロセスの標準エラー出力パイプから最大 `buf.len()` バイトを同期読み取りし、`buf` へ格納します。

* **引数：** `buf` — 読み取り先バッファ
* **戻り値：** 読み取られたバイト数（`0` は EOF）
* **エラー条件：** OS パイプ読み取りエラー時に [`IoError`](../../System.IO/types/IoError.md) を返します。

### childstderr_read_to_end
[コード例を見る](../../../examples/System.Diagnostics/types/ChildStreams.md#childstderr_read_to_end)

```rust
// impl Read for ChildStderr
fn read_to_end(&mut self, out: &mut Vec<u8>) -> IoResult<usize>
```

標準エラー出力パイプから EOF に達するまで 4,096 バイト単位で繰り返し同期読み取りし、`out` の末尾へ追記します。

* **引数：** `out` — 読み取りデータを追記する `Vec<u8>`
* **戻り値：** 新たに読み取られた合計バイト数（`usize`）
* **エラー条件：** 読み取り途中の OS エラー時に [`IoError`](../../System.IO/types/IoError.md) を返します。

### childstderr_read_async
[コード例を見る](../../../examples/System.Diagnostics/types/ChildStreams.md#childstderr_read_async)

```rust
// impl AsyncRead for ChildStderr
async fn read_async(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

ワーカースレッド上で標準エラー出力パイプから最大 `buf.len()` バイトを非同期読み取りし、`buf` へコピーします。`buf` が空の場合は即座に `Ok(0)` を返します。

* **引数：** `buf` — 読み取り先バッファ
* **戻り値：** 読み取られたバイト数（`0` は EOF）
* **エラー条件：** 読み取り失敗時に [`IoError`](../../System.IO/types/IoError.md) を返します。

### childstderr_read_to_end_async
[コード例を見る](../../../examples/System.Diagnostics/types/ChildStreams.md#childstderr_read_to_end_async)

```rust
// impl AsyncRead for ChildStderr
async fn read_to_end_async(&mut self, out: &mut Vec<u8>) -> IoResult<usize>
```

標準エラー出力パイプを EOF までバックグラウンドで非同期読み取りし、`out` の末尾へ追記します。

* **引数：** `out` — 読み取りデータを追記する `Vec<u8>`
* **戻り値：** 新たに読み取られた合計バイト数（`usize`）
* **エラー条件：** 読み取り途中の OS エラー時に [`IoError`](../../System.IO/types/IoError.md) を返します。
