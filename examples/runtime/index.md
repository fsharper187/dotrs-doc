[サンプル集トップ](../index.md) > runtime ｜ [仕様リファレンスへ戻る](../../docs/runtime/index.md)

# runtime コード例一覧

`dotrs::runtime` モジュールおよびルートエントリマクロ群（`dotrs::entry!`, `dotrs::async_entry!`）の実践コード例です。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| Runtime | [Runtime](./Runtime.md) | [仕様](../../docs/runtime/Runtime.md) | `entry!`、`async_entry!`、`SystemAllocator`、`exit_process`、`now_micros` |
| IntoExitCode（補助トレイト） | [IntoExitCode](./types/IntoExitCode.md) | [仕様](../../docs/runtime/types/IntoExitCode.md) | `()`, `u32`, `i32`, `Result<T, E>` からの終了コード変換 |
