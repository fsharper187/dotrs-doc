[仕様トップ](../../index.md) > [System.Diagnostics](../index.md) > ExitStatus ｜ [この型のコード例一覧へ](../../../examples/System.Diagnostics/types/ExitStatus.md)

# ExitStatus

終了した子プロセスの終了コードを表す軽量な値型（`Copy`）です。[`Process::run`](../Process.md#run)・[`Process::wait`](../Process.md#wait) の戻り値や [`ProcessOutput::status`](./ProcessOutput.md) として取得できます。

* **名前空間：** `dotrs::System::Diagnostics`
* **対応する .NET 11 型：** `System.Diagnostics.Process.ExitCode` 相当（`dotrs` 独自値型）
* **必要な Cargo Feature：** `process`
* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `core::fmt::Display`（`"ExitStatus(<code()>)"` 形式で出力）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`i32`（.NET `ExitCode` 互換）と `u32`（OS 生コード）の両方を保持・参照可能：** 内部では OS 由来の `u32` を保持し、`code()` で符号付き 32 ビット整数（`i32`）、`raw_code()` で符号なし 32 ビット整数（`u32`）を取得できます。Windows の `0xC0000005` 等の上位ビットが立つ終了コードも情報を失わずに比較・検査できます。
> * **全メソッドが `const fn`：** `from_raw`・`code`・`raw_code`・`success` のすべてがコンパイル時定数式で利用可能です。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_raw` | 独自拡張 | `Self` | OS 生の 32 ビット符号なし終了コードから構築します（`const fn`） | [例](../../../examples/System.Diagnostics/types/ExitStatus.md#from_raw) |
| `code` | `Process.ExitCode` | `i32` | 符号付き 32 ビット終了コードを返します（`const fn`） | [例](../../../examples/System.Diagnostics/types/ExitStatus.md#code) |
| `raw_code` | 独自拡張 | `u32` | OS 生の 32 ビット符号なし終了コードを返します（`const fn`） | [例](../../../examples/System.Diagnostics/types/ExitStatus.md#raw_code) |
| `success` | `ExitCode == 0` 相当 | `bool` | 終了コードが `0`（正常終了）であるかを返します（`const fn`） | [例](../../../examples/System.Diagnostics/types/ExitStatus.md#success) |

## メソッド詳細

### from_raw
[コード例を見る](../../../examples/System.Diagnostics/types/ExitStatus.md#from_raw)

```rust
pub const fn from_raw(code: u32) -> Self
```

OS 生の 32 ビット符号なし終了コードから `ExitStatus` を生成します。

* **引数：** `code` — 生の 32 ビット終了コード（`u32`）
* **戻り値：** `ExitStatus`

### code
[コード例を見る](../../../examples/System.Diagnostics/types/ExitStatus.md#code)

```rust
pub const fn code(self) -> i32
```

内部の終了コードを符号付き 32 ビット整数 `i32` へ変換して返します（.NET の `Process.ExitCode` に相当）。

* **引数：** なし
* **戻り値：** 符号付き 32 ビット終了コード（`i32`）

### raw_code
[コード例を見る](../../../examples/System.Diagnostics/types/ExitStatus.md#raw_code)

```rust
pub const fn raw_code(self) -> u32
```

OS から取得した生の 32 ビット符号なし終了コードをそのまま返します。

* **引数：** なし
* **戻り値：** 符号なし 32 ビット終了コード（`u32`）

### success
[コード例を見る](../../../examples/System.Diagnostics/types/ExitStatus.md#success)

```rust
pub const fn success(self) -> bool
```

終了コードが `0`（正常終了）であるかを判定します。

* **引数：** なし
* **戻り値：** 終了コードが `0` であれば `true`、0 以外であれば `false`
