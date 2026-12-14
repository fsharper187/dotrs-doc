[仕様トップ](../../index.md) > [System.Text](../index.md) > KeyValueError ｜ [この型のコード例一覧へ](../../../examples/System.Text/types/KeyValueError.md)

# KeyValueError

[`KeyValueDocument`](../KeyValueDocument.md) および [`KeyValueText`](../KeyValueDocument.md#keyvaluetext_parse_ini) が INI / `.env` / `.properties` テキストの解析に失敗した際に返すエラー構造体です。エラーが発生した 1 始まりの行番号と静的ライフタイムのエラーメッセージを保持します。

* **名前空間：** `dotrs::System::Text::KeyValueError`
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * **例外スローなしの値返却：** 解析失敗時は例外を投げず `Result<T, KeyValueError>` として返却します。
> * **ヒープ確保なしの `const fn` 構築：** エラーメッセージは `&'static str` として保持されるため動的メモリ割り当てを行いません。`new`・`line`・`message` の全メソッドが `const fn` です。

---

## 型定義・トレイト実装

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct KeyValueError { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：**
  * `core::fmt::Display`：
    * `line > 0` の場合：`"キー・値テキスト解析エラー ({line} 行目): {message}"`
    * `line == 0` の場合：`"キー・値テキスト解析エラー: {message}"`
  * `core::error::Error`

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | なし | `Self` | 行番号と静的メッセージからエラーを生成（`const fn`） | [例](../../../examples/System.Text/types/KeyValueError.md#new) |
| `line` | なし | `usize` | エラー発生行番号を取得（`const fn`） | [例](../../../examples/System.Text/types/KeyValueError.md#line) |
| `message` | なし | `&'static str` | 静的エラーメッセージを取得（`const fn`） | [例](../../../examples/System.Text/types/KeyValueError.md#message) |

---

## メソッド詳細

### new

[コード例を見る](../../../examples/System.Text/types/KeyValueError.md#new)

```rust
pub const fn new(line: usize, message: &'static str) -> Self
```

行番号 `line` と静的メッセージ `message` から `KeyValueError` を生成します。

* **引数：**
  * `line: usize` — 1 始まりの行番号（特定行に対応しない場合は `0`）
  * `message: &'static str` — 静的ライフタイムのエラーメッセージ
* **戻り値：** 新しい `KeyValueError`

### line

[コード例を見る](../../../examples/System.Text/types/KeyValueError.md#line)

```rust
pub const fn line(&self) -> usize
```

エラーが発生した行番号を返します。

* **引数：** なし
* **戻り値：** 1 始まりの行番号（行番号情報なしの場合は `0`）

### message

[コード例を見る](../../../examples/System.Text/types/KeyValueError.md#message)

```rust
pub const fn message(&self) -> &'static str
```

エラーの原因を表す静的メッセージを返します。

* **引数：** なし
* **戻り値：** 静的エラーメッセージ文字列
