[仕様トップ](../../index.md) > [System.Logging](../index.md) > LogLevel ｜ [この型のコード例一覧へ](../../../examples/System.Logging/types/LogLevel.md)

# LogLevel

ログメッセージの重要度レベルを表す列挙型です。数値（`u8`）および大小比較（`Ord`）において、値が大きいほど重大なレベルを表します。

* **名前空間：** `dotrs::System::Logging`（エイリアス：`dotrs::System::Diagnostics::Logging`）
* **対応する .NET 11 型：** `Microsoft.Extensions.Logging.LogLevel`
* **必要な Cargo Feature：** なし（常時有効、`dotrs::prelude::*` に含まれます）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * バリアント構成および `0` 〜 `6` の数値対応は .NET 11 の `Microsoft.Extensions.Logging.LogLevel` と同一です。
> * `dotrs` では 1 行コンソールログ整形用の 3 文字短縮ラベルを返す [`short_label`](#short_label) と、正式名称を返す `const fn` の [`as_str`](#as_str) を追加しています。
> * `Display` トレイトを実装しており、`format!("{level}")` で [`as_str`](#as_str) と同じ名称が出力されます。

## 型定義・バリアント一覧

```rust
#[repr(u8)]
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub enum LogLevel {
    Trace = 0,
    Debug = 1,
    Information = 2,
    Warning = 3,
    Error = 4,
    Critical = 5,
    None = 6,
}
```

| バリアント | `repr(u8)` 値 | `as_str()` | `short_label()` | 意味・用途 |
| :--- | :---: | :--- | :--- | :--- |
| `Trace` | `0` | `"Trace"` | `"TRC"` | 最も詳細なトレース・開発時の詳細追跡ログ |
| `Debug` | `1` | `"Debug"` | `"DBG"` | 開発・デバッグ時に有用な内部状態ログ |
| `Information` | `2` | `"Information"` | `"INF"` | アプリケーションの通常の動作・ライフサイクル記録 |
| `Warning` | `3` | `"Warning"` | `"WRN"` | 即時停止は不要だが注意・監視が必要な異常やフォールバック |
| `Error` | `4` | `"Error"` | `"ERR"` | 現在の操作やリクエストが失敗したことを示すエラー |
| `Critical` | `5` | `"Critical"` | `"CRT"` | プロセス継続に影響する致命的障害 |
| `None` | `6` | `"None"` | `"NON"` | ログ出力を無効化するためのセンチネル値 |

## トレイト実装

* `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`（`Trace < Debug < Information < Warning < Error < Critical < None`）
* `core::fmt::Display`（[`as_str`](#as_str) の文字列をそのまま出力）

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `as_str` | `Enum.ToString()` 相当 | `&'static str` | ログレベルの正式名称文字列を返します | [例](../../../examples/System.Logging/types/LogLevel.md#as_str) |
| `short_label` | なし（dotrs 独自拡張） | `&'static str` | ログ行プレフィックス用の 3 文字大文字略称を返します | [例](../../../examples/System.Logging/types/LogLevel.md#short_label) |
| `fmt` | `ToString()` 相当 | `fmt::Result` | `Display` フォーマットとして正式名称を書き込みます | [例](../../../examples/System.Logging/types/LogLevel.md#fmt) |

## メソッド詳細

### as_str

[コード例を見る](../../../examples/System.Logging/types/LogLevel.md#as_str)

```rust
pub const fn as_str(self) -> &'static str
```

ログレベルの正式名称（`"Trace"`, `"Debug"`, `"Information"`, `"Warning"`, `"Error"`, `"Critical"`, `"None"`）を返します。`const fn` のため定数式でも利用できます。

* **引数：** `self: LogLevel`
* **戻り値：** 静的ライフタイムを持つ正式名称文字列スライス。

### short_label

[コード例を見る](../../../examples/System.Logging/types/LogLevel.md#short_label)

```rust
pub const fn short_label(self) -> &'static str
```

[`ConsoleLogger`](../ConsoleLogger.md) 等のプレフィックス表示向け 3 文字短縮ラベル（`"TRC"`, `"DBG"`, `"INF"`, `"WRN"`, `"ERR"`, `"CRT"`, `"NON"`）を返します。`const fn` のため定数式でも利用できます。

* **引数：** `self: LogLevel`
* **戻り値：** 3 文字の静的 ASCII 文字列スライス。

### fmt

[コード例を見る](../../../examples/System.Logging/types/LogLevel.md#fmt)

```rust
fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result
```

`core::fmt::Display` トレイトの実装です。内部で `f.write_str(self.as_str())` を呼び出します。

* **引数：**
  * `f: &mut fmt::Formatter<'_>`: 出力先フォーマッタ。
* **戻り値：** 書き込みに成功した場合は `Ok(())`、フォーマット先の書き込みに失敗した場合は `Err(fmt::Error)`。
