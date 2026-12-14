[仕様トップ](../../index.md) > [System.Diagnostics](../index.md) > Stdio ｜ [この型のコード例一覧へ](../../../examples/System.Diagnostics/types/Stdio.md)

# Stdio

子プロセスの標準入力（`stdin`）・標準出力（`stdout`）・標準エラー出力（`stderr`）を親プロセスまたは OS デバイスへどのように接続するかを指定する列挙型です。[`ProcessStartInfo`](./ProcessStartInfo.md) の [`stdin`](./ProcessStartInfo.md#stdin)・[`stdout`](./ProcessStartInfo.md#stdout)・[`stderr`](./ProcessStartInfo.md#stderr) へ渡して使用します。

* **名前空間：** `dotrs::System::Diagnostics`（`dotrs::prelude::Stdio` でも再公開）
* **対応する .NET 11 型：** `System.Diagnostics.ProcessStartInfo.RedirectStandardInput` / `RedirectStandardOutput` / `RedirectStandardError`（`bool`）相当（`dotrs` 独自列挙型）
* **必要な Cargo Feature：** `process`
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **3 状態列挙型による明示的な接続指定：** .NET では `bool` の `RedirectStandard*` プロパティで「親と共有するかパイプにするか」のみを指定しますが、`dotrs` では Rust の `std::process::Stdio` と同様に `Inherit`・`Piped`・`Null` の 3 状態を明示指定できます。
> * **起動メソッド別の既定値：** [`ProcessStartInfo`](./ProcessStartInfo.md) で明示設定しなかった場合、[`Process::start`](../Process.md#start) / [`Process::run`](../Process.md#run) では 3 ストリームすべてに `Stdio::Inherit` が使われ、[`Process::output`](../Process.md#output) / [`Process::output_async`](../Process.md#output_async) では `stdin` に `Stdio::Null`、`stdout` と `stderr` に `Stdio::Piped` が既定値として適用されます。

## バリアント一覧

| バリアント | ペイロード | 説明 |
| :--- | :--- | :--- |
| `Inherit`（`#[default]`） | なし | 親プロセスの標準入出力をそのまま共有します（`start` / `run` の既定値）。[`Process`](../Process.md) 上の対応フィールドは `None` になります |
| `Piped` | なし | 親プロセスと子プロセスの間を匿名パイプで接続します（`output` の `stdout` / `stderr` 既定値）。[`Process`](../Process.md) 上の対応フィールド（`stdin` / `stdout` / `stderr`）が `Some(...)` になります |
| `Null` | なし | OS のヌルデバイス（Windows の `NUL`・Linux の `/dev/null`）へ接続し、入力を即 EOF・出力を破棄します（`output` の `stdin` 既定値）。[`Process`](../Process.md) 上の対応フィールドは `None` になります |
