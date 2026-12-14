[仕様トップ](../../index.md) > [System.Text](../index.md) > KeyValueFormat ｜ [この型のコード例一覧へ](../../../examples/System.Text/types/KeyValueFormat.md)

# KeyValueFormat

[`KeyValueDocument`](../KeyValueDocument.md) および [`KeyValueText`](../KeyValueDocument.md#keyvaluetext_parse_to_dictionary) で解析・出力するキー・値テキスト形式の種別を表す列挙型です。

* **名前空間：** `dotrs::System::Text::KeyValueFormat`
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * .NET 標準ライブラリには INI / `.env` / Java `.properties` 形式を統一的に識別する列挙型は存在しません。`dotrs` では 3 形式の構文ルール（コメント記号・セクション有無・エスケープ規則・既定区切り記号）をこの列挙型で明示的に切り替えます。

---

## 定義

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub enum KeyValueFormat {
    #[default]
    Ini,
    DotEnv,
    Properties,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`

---

## バリアント一覧

| バリアント | 既定値 | 既定区切り文字 | 構文仕様の要点 |
| :--- | :---: | :--- | :--- |
| `Ini` | ○ (`#[default]`) | `" = "` | `;` / `#` 行コメント、`[section]` セクションヘッダ、`key = value`、単一/二重引用符（`;` / `#` インラインコメント可） |
| `DotEnv` | - | `"="` | `#` 行コメント、任意の `export ` 接頭辞、単一引用符生文字、二重引用符エスケープ（`\n`, `\r`, `\t`, `\"`, `\\`, `\$`）、非引用符値での空白後 `#` インラインコメント（セクション非対応） |
| `Properties` | - | `"="` | `#` / `!` 行コメント、`=` / `:` / 空白区切り、行末奇数 `\` 継続行（次行先頭空白除去）、`\n` / `\r` / `\t` / `\f` / `\uXXXX`（サロゲートペア含む）エスケープ（セクション非対応） |

---

## 関連 API

* [`KeyValueDocument::new`](../KeyValueDocument.md#keyvaluedocument_new)
* [`KeyValueDocument::parse_with_format`](../KeyValueDocument.md#keyvaluedocument_parse_with_format)
* [`KeyValueDocument::format`](../KeyValueDocument.md#keyvaluedocument_format)
* [`KeyValueText::parse_to_dictionary`](../KeyValueDocument.md#keyvaluetext_parse_to_dictionary)
