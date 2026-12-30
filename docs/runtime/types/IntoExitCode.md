[仕様トップ](../../index.md) > [runtime](../index.md) > IntoExitCode ｜ [この型のコード例一覧へ](../../../examples/runtime/types/IntoExitCode.md)

# IntoExitCode

`dotrs::entry!` および `dotrs::async_entry!` に渡すエントリポイント関数の戻り値を、OS のプロセス終了コード（`u32`）へ統一的に変換するためのトレイトです。

* **名前空間：** `dotrs::runtime`
* **対応する .NET 11 型：** なし（.NET の `Main` メソッドにおける `void` / `int` 戻り値規約に相当）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * `.NET` では `Main` の戻り値として `void` / `int`（および非同期 `Task` / `Task<int>`）のみが規定されており、未捕捉例外発生時はランタイムがスタックトレースを出して終了します。
> * `dotrs` では例外機構を持たない代わりに、`Result<T, E>`（`E: core::fmt::Display`）を `IntoExitCode` の実装対象とすることで、`?` 演算子を使った自然なエラー伝播をエントリポイント関数から直接返せる設計としています。`Err(err)` の場合は標準エラー出力へ `Error: {err}` を出力して終了コード `1` を返します。

## 実装されている型一覧

| 実装型 | `into_exit_code` の変換仕様 | 用途 |
| :--- | :--- | :--- |
| `()` | 常に `0` を返します | 失敗しない単純な処理の正常終了 |
| `u32` | 自身の値をそのまま返します | 任意の符号なし終了コードを明示指定する場合 |
| `i32` | `self as u32` としてビット表現を保ったまま `u32` へ変換して返します | C / POSIX / .NET 流の `i32` 終了コードを返す場合 |
| `Result<T, E>` (`T: IntoExitCode`, `E: Display`) | `Ok(value)` なら `value.into_exit_code()`、`Err(err)` なら標準エラー出力へ `Error: {err}` を改行付きで書き出して `1` を返します | `?` 演算子でエラーを返し、呼び出し元の共通フォーマットで終了させる場合 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `into_exit_code` | なし | `u32` | 値を OS プロセス終了コードへ変換 | [例](../../../examples/runtime/types/IntoExitCode.md#into_exit_code) |

## メソッド詳細

### into_exit_code

[コード例を見る](../../../examples/runtime/types/IntoExitCode.md#into_exit_code)

```rust
pub trait IntoExitCode {
    fn into_exit_code(self) -> u32;
}
```

エントリポイント関数の戻り値 `self` を消費し、OS へ返却するプロセス終了コード（`u32`）を生成します。

* **引数：**
  * `self` — 終了コードへ変換する値。
* **戻り値：** OS へ渡す `u32` 終了コード。
* **エラー条件 / 境界挙動：**
  * `Result<T, E>` が `Err(err)` の場合、内部の `Console::write_error_line(&format!("Error: {err}"))` により標準エラー出力へエラー文言を書き込み、`1` を返します。標準エラー出力への書き込みに失敗してもパニックせず `1` を返します。
  * `i32` に負数（例：`-1`）を指定した場合は `self as u32` により `0xFFFF_FFFF`（`4294967295`）へ変換されます（Linux `_exit(code as i32)` では下位 8 ビットがプロセス終了ステータス、UEFI `efi_main` では `0` が `EFI_SUCCESS`・非 `0` がエラー `EFI_STATUS`、純ベアメタル `none` では登録済み `exit_handler` へ `code as i32` として渡されます）。
