[仕様トップ](../../index.md) > [System.Diagnostics](../index.md) > ProcessOutput ｜ [この型のコード例一覧へ](../../../examples/System.Diagnostics/types/ProcessOutput.md)

# ProcessOutput

完了した子プロセスの終了ステータス（[`ExitStatus`](./ExitStatus.md)）と、標準出力・標準エラー出力の生バイト列（`Vec<u8>`）を格納する結果構造体です。[`Process::output`](../Process.md#output) や [`Process::wait_with_output`](../Process.md#wait_with_output) 等の戻り値として返されます。

* **名前空間：** `dotrs::System::Diagnostics`
* **対応する .NET 11 型：** `System.Diagnostics.Process` の出力取得結果相当（`dotrs` 独自構造体）
* **必要な Cargo Feature：** `process`
* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **バイナリ安全・遅延デコード：** 出力を最初から文字コード変換せず `Vec<u8>` の生バイト列として保持するため、バイナリデータ出力や任意の文字コードでの後段変換に対応できます。
> * **ゼロアロケーション UTF-8 参照（BOM 除去付き）：** `stdout_str` / `stderr_str` は先頭に UTF-8 BOM（`0xEF 0xBB 0xBF`）がある場合にそれを除いた上で、`&str` としてヒープ確保なしで参照します。
> * **明示的文字コード変換：** [`ProcessEncoding`](./ProcessEncoding.md) を指定して厳密変換（`stdout_string` / `stderr_string`）または置換文字付き変換（`stdout_string_lossy` / `stderr_string_lossy`）を実行できます。

## フィールド一覧

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `status` | [`ExitStatus`](./ExitStatus.md) | 完了した子プロセスの終了ステータス |
| `stdout` | `Vec<u8>` | 子プロセスの標準出力から読み取られた生バイト列 |
| `stderr` | `Vec<u8>` | 子プロセスの標準エラー出力から読み取られた生バイト列 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `success` | `ExitCode == 0` 相当 | `bool` | 終了コードが `0`（正常終了）であるかを返します（`const fn`） | [例](../../../examples/System.Diagnostics/types/ProcessOutput.md#success) |
| `exit_code` | `Process.ExitCode` 相当 | `i32` | 符号付き 32 ビット終了コードを返します（`const fn`） | [例](../../../examples/System.Diagnostics/types/ProcessOutput.md#exit_code) |
| `stdout_str` | 独自拡張 | [`IoResult`](../../System.IO/types/IoError.md)`<&str>` | 標準出力を BOM 除去・ゼロ確保で UTF-8 `&str` 参照します | [例](../../../examples/System.Diagnostics/types/ProcessOutput.md#stdout_str) |
| `stderr_str` | 独自拡張 | [`IoResult`](../../System.IO/types/IoError.md)`<&str>` | 標準エラー出力を BOM 除去・ゼロ確保で UTF-8 `&str` 参照します | [例](../../../examples/System.Diagnostics/types/ProcessOutput.md#stderr_str) |
| `stdout_string` | `StandardOutput.ReadToEnd()` 相当 | [`IoResult`](../../System.IO/types/IoError.md)`<String>` | 指定した [`ProcessEncoding`](./ProcessEncoding.md) で標準出力を厳密デコードします | [例](../../../examples/System.Diagnostics/types/ProcessOutput.md#stdout_string) |
| `stderr_string` | `StandardError.ReadToEnd()` 相当 | [`IoResult`](../../System.IO/types/IoError.md)`<String>` | 指定した [`ProcessEncoding`](./ProcessEncoding.md) で標準エラー出力を厳密デコードします | [例](../../../examples/System.Diagnostics/types/ProcessOutput.md#stderr_string) |
| `stdout_string_lossy` | 独自拡張 | `String` | 指定した [`ProcessEncoding`](./ProcessEncoding.md) で標準出力を置換文字付きデコードします | [例](../../../examples/System.Diagnostics/types/ProcessOutput.md#stdout_string_lossy) |
| `stderr_string_lossy` | 独自拡張 | `String` | 指定した [`ProcessEncoding`](./ProcessEncoding.md) で標準エラー出力を置換文字付きデコードします | [例](../../../examples/System.Diagnostics/types/ProcessOutput.md#stderr_string_lossy) |

## メソッド詳細

### success
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessOutput.md#success)

```rust
pub const fn success(&self) -> bool
```

`self.status.success()` と同等で、終了コードが `0` であるかを返します。

* **引数：** なし
* **戻り値：** 正常終了（終了コード `0`）であれば `true`、それ以外は `false`

### exit_code
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessOutput.md#exit_code)

```rust
pub const fn exit_code(&self) -> i32
```

`self.status.code()` と同等で、符号付き 32 ビット整数としての終了コードを返します。

* **引数：** なし
* **戻り値：** 終了コード（`i32`）

### stdout_str
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessOutput.md#stdout_str)

```rust
pub fn stdout_str(&self) -> IoResult<&str>
```

`self.stdout` の先頭にある UTF-8 BOM（`[0xEF, 0xBB, 0xBF]`）を取り除いた残りのバイト列を、ゼロアロケーションで UTF-8 文字列スライス `&str` として検証・参照します。

* **引数：** なし
* **戻り値：** 有効な UTF-8 であれば `Ok(&str)`
* **エラー条件：** 有効な UTF-8 ではない場合、`IoErrorKind::InvalidUtf8` を返します。

### stderr_str
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessOutput.md#stderr_str)

```rust
pub fn stderr_str(&self) -> IoResult<&str>
```

`self.stderr` の先頭にある UTF-8 BOM（`[0xEF, 0xBB, 0xBF]`）を取り除いた残りのバイト列を、ゼロアロケーションで UTF-8 文字列スライス `&str` として検証・参照します。

* **引数：** なし
* **戻り値：** 有効な UTF-8 であれば `Ok(&str)`
* **エラー条件：** 有効な UTF-8 ではない場合、`IoErrorKind::InvalidUtf8` を返します。

### stdout_string
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessOutput.md#stdout_string)

```rust
pub fn stdout_string(&self, encoding: ProcessEncoding) -> IoResult<String>
```

`encoding.decode(&self.stdout)` を呼び出し、指定した [`ProcessEncoding`](./ProcessEncoding.md) で標準出力を厳密に `String` へデコードします。

* **引数：** `encoding` — デコードに用いる [`ProcessEncoding`](./ProcessEncoding.md)
* **戻り値：** デコード済み `String`
* **エラー条件：** デコードに失敗した場合は対応する [`IoError`](../../System.IO/types/IoError.md) を返します。

### stderr_string
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessOutput.md#stderr_string)

```rust
pub fn stderr_string(&self, encoding: ProcessEncoding) -> IoResult<String>
```

`encoding.decode(&self.stderr)` を呼び出し、指定した [`ProcessEncoding`](./ProcessEncoding.md) で標準エラー出力を厳密に `String` へデコードします。

* **引数：** `encoding` — デコードに用いる [`ProcessEncoding`](./ProcessEncoding.md)
* **戻り値：** デコード済み `String`
* **エラー条件：** デコードに失敗した場合は対応する [`IoError`](../../System.IO/types/IoError.md) を返します。

### stdout_string_lossy
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessOutput.md#stdout_string_lossy)

```rust
pub fn stdout_string_lossy(&self, encoding: ProcessEncoding) -> String
```

`encoding.decode_lossy(&self.stdout)` を呼び出し、不正なバイト列を置換文字（`U+FFFD`）へ置き換えながら標準出力を `String` へデコードします。

* **引数：** `encoding` — デコードに用いる [`ProcessEncoding`](./ProcessEncoding.md)
* **戻り値：** デコード済み `String`

### stderr_string_lossy
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessOutput.md#stderr_string_lossy)

```rust
pub fn stderr_string_lossy(&self, encoding: ProcessEncoding) -> String
```

`encoding.decode_lossy(&self.stderr)` を呼び出し、不正なバイト列を置換文字（`U+FFFD`）へ置き換えながら標準エラー出力を `String` へデコードします。

* **引数：** `encoding` — デコードに用いる [`ProcessEncoding`](./ProcessEncoding.md)
* **戻り値：** デコード済み `String`
