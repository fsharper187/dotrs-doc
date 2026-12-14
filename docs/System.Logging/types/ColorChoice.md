[仕様トップ](../../index.md) > [System.Logging](../index.md) > ColorChoice ｜ [この型のコード例一覧へ](../../../examples/System.Logging/types/ColorChoice.md)

# ColorChoice

[`ConsoleLogger`](../ConsoleLogger.md) における ANSI カラー出力の制御ポリシーを表す列挙型です。

* **名前空間：** `dotrs::System::Logging`（エイリアス：`dotrs::System::Diagnostics::Logging`）
* **対応する .NET 11 型：** `Microsoft.Extensions.Logging.Console.LoggerColorBehavior`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * .NET 11 の `LoggerColorBehavior` は `Default`, `Enabled`, `Disabled` の 3 値ですが、`dotrs` では意図を明確にするため `Auto`（既定）・`Always`・`Never` として定義しています。
> * `Auto` 選択時は、出力先ストリーム（stdout または stderr）が端末（TTY）であることに加え、標準環境変数 `NO_COLOR`（非空値で設定されている場合はカラー出力を抑止）も自動判定します。

## 型定義・バリアント一覧

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub enum ColorChoice {
    #[default]
    Auto,
    Always,
    Never,
}
```

| バリアント | 既定値 | 動作 |
| :--- | :---: | :--- |
| `Auto` | 既定（`#[default]`） | `NO_COLOR` が非空値で未設定かつ出力先ストリームが TTY の場合のみ ANSI カラーを出力します |
| `Always` | - | TTY 判定や `NO_COLOR` の有無にかかわらず常に ANSI カラーエスケープシーケンスを出力します |
| `Never` | - | TTY 環境であっても ANSI カラーエスケープシーケンスを一切出力しません |

## トレイト実装

* `Clone`, `Copy`, `Debug`, `Default`（`ColorChoice::Auto`）, `PartialEq`, `Eq`, `Hash`
