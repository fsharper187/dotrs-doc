[仕様トップ](../../index.md) > [System.Logging](../index.md) > NullLogger ｜ [この型のコード例一覧へ](../../../examples/System.Logging/types/NullLogger.md)

# NullLogger

すべてのログレベルを無効として扱い、渡されたすべてのログレコードを何もせず破棄する無操作（No-Op）の [`Logger`](../Logger.md) 実装です。

* **名前空間：** `dotrs::System::Logging`（エイリアス：`dotrs::System::Diagnostics::Logging`）
* **対応する .NET 11 型：** `Microsoft.Extensions.Logging.Abstractions.NullLogger`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * `NullLogger` はフィールドを持たないユニット構造体（`Copy` / `Default`）として定義されており、動的確保なしで値として生成・コピーできるほか、共有可能な静的インスタンス [`NULL_LOGGER`](#定数静的変数一覧) も提供しています。
> * [`GlobalLogging`](../GlobalLogging.md) において、グローバルロガーが未設定の初期状態では内部スロットに `NullLogger` が保持されます。またテスト後などにグローバルロガーをリセットする用途でも利用されます。

## 型定義・定数・静的変数一覧

```rust
#[derive(Clone, Copy, Debug, Default)]
pub struct NullLogger;

pub static NULL_LOGGER: NullLogger = NullLogger;
```

### 定数・静的変数一覧

| 識別子 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `NULL_LOGGER` | `static NullLogger` | `&dyn Logger` 等として即座に借用・共有できる静的 `NullLogger` インスタンス |

## トレイト実装

* `Clone`, `Copy`, `Debug`, `Default`
* [`Logger`](../Logger.md)

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `is_enabled` | `NullLogger.IsEnabled` | `bool` | どのレベルに対しても常に `false` を返します | [例](../../../examples/System.Logging/types/NullLogger.md#is_enabled) |
| `log` | `NullLogger.Log` | `()` | 何も出力せず即座に戻ります | [例](../../../examples/System.Logging/types/NullLogger.md#log) |

## メソッド詳細

### is_enabled

[コード例を見る](../../../examples/System.Logging/types/NullLogger.md#is_enabled)

```rust
fn is_enabled(&self, _level: LogLevel) -> bool
```

[`Logger`](../Logger.md) トレイトの実装です。引数として渡された [`LogLevel`](./LogLevel.md) の値にかかわらず常に `false` を返します。

* **引数：**
  * `_level: LogLevel`: 判定対象レベル（無視されます）。
* **戻り値：** 常に `false`。

### log

[コード例を見る](../../../examples/System.Logging/types/NullLogger.md#log)

```rust
fn log(&self, _record: &LogRecord<'_>)
```

[`Logger`](../Logger.md) トレイトの実装です。渡された [`LogRecord<'_>`](./LogRecord.md) に対して何も処理を行わず即座に返却します。

* **引数：**
  * `_record: &LogRecord<'_>`: ログレコード（無視されます）。
* **戻り値：** なし（`()`）。
