[仕様トップ](../../index.md) > [System.Text.Toml](../index.md) > TomlValueKind ｜ [この型のコード例一覧へ](../../../examples/System.Text.Toml/types/TomlValueKind.md)

# TomlValueKind

[`TomlValue`](../TomlValue.md) が保持している TOML 値の種別を表す列挙型です。[`TomlValue::kind`](../TomlValue.md#kind) の戻り値として取得でき、`as_jp` メソッドでエラーメッセージやログ表示に適した日本語名を取り出せます。

* **名前空間：** `dotrs::System::Text::Toml`（`dotrs::prelude` 非収録のため、明示的な `use dotrs::System::Text::Toml::TomlValueKind;` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自型。参考：`System.Text.Json.JsonValueKind` に相当する TOML 値種別識別子）
* **必要な Cargo Feature：** `toml`（デフォルト有効。`dotrs` では `toml` 有効時に `fs` および `dotrs-toml/fs` も自動的に有効化）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`.NET 11` 非標準の独自型：** `.NET 11` の標準ライブラリには TOML 処理用の名前空間・型が存在しないため、`dotrs` 独自の第 1 層 TOML モデルとして設計されています。
> * **7 種の値モデルへの完全対応：** TOML 仕様（v1.0 / v1.1）が定義する文字列・整数・浮動小数点・真偽値・日時・配列・テーブルの 7 種と 1 対 1 で対応します。真偽値は `True` / `False` に分けず単一の `Boolean` バリアントに統合し、日時 4 種（オフセット付き日時・ローカル日時・ローカル日付・ローカル時刻）は単一の `DateTime` バリアントにまとめています。
> * **Panic-Free 設計と日本語種別名：** 全バリアントが `Copy` 可能な無ペイロード列挙子であり、`const fn` の [`as_jp`](#as_jp) によってヒープ確保なしで日本語ラベルを取得できます。

## 定義

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum TomlValueKind {
    String,
    Integer,
    Float,
    Boolean,
    DateTime,
    Array,
    Table,
}
```

## バリアント一覧

[構築・パターンマッチ例を見る](../../../examples/System.Text.Toml/types/TomlValueKind.md#tomlvaluekind_usage)

| バリアント | 対応する [`TomlValue`](../TomlValue.md) バリアント | `as_jp()` の戻り値 | 説明 |
| :--- | :--- | :--- | :--- |
| `String` | `TomlValue::String(String)` | `"文字列"` | UTF-8 文字列 |
| `Integer` | `TomlValue::Integer(i64)` | `"整数"` | 64 ビット符号付き整数 |
| `Float` | `TomlValue::Float(f64)` | `"浮動小数点"` | IEEE 754 倍精度浮動小数点数（`nan` / `±inf` を含む） |
| `Boolean` | `TomlValue::Boolean(bool)` | `"真偽値"` | 真偽値（`true` / `false`） |
| `DateTime` | `TomlValue::DateTime(TomlDateTime)` | `"日時"` | RFC 3339 準拠の TOML 日時 4 種 |
| `Array` | `TomlValue::Array(Vec<TomlValue>)` | `"配列"` | 順序付き TOML 配列 |
| `Table` | `TomlValue::Table(TomlTable)` | `"テーブル"` | キー定義順を保持する [`TomlTable`](../TomlTable.md) |

## 実装トレイト一覧

| トレイト | 実装種別 | 動作概要 |
| :--- | :--- | :--- |
| `Clone` | 導出（`#[derive]`） | 識別子を複製 |
| `Copy` | 導出（`#[derive]`） | 値コピーで受け渡し可能 |
| `Debug` | 導出（`#[derive]`） | バリアント名をデバッグ出力 |
| `PartialEq` | 導出（`#[derive]`） | バリアント単位の等価比較 |
| `Eq` | 導出（`#[derive]`） | 全反射・対称・推移を満たす同値関係 |
| `Hash` | 導出（`#[derive]`） | `Dictionary` や `HashSet` のキーとして利用可能 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `as_jp` | 独自拡張 | `&'static str` | 種別の日本語名を返します（`const fn`） | [例](../../../examples/System.Text.Toml/types/TomlValueKind.md#as_jp) |

## メソッド詳細

### as_jp
[コード例を見る](../../../examples/System.Text.Toml/types/TomlValueKind.md#as_jp)

```rust
pub const fn as_jp(self) -> &'static str
```

`TomlValueKind` の値に対応する日本語の種別名を静的文字列スライスとして返します。`const fn` のため、コンパイル時定数式でも呼び出せます。

* **引数：**
  * `self` — 対象の `TomlValueKind` 値（`Copy` 渡し）
* **戻り値：** バリアントに応じた以下の固定文字列
  * `TomlValueKind::String` → `"文字列"`
  * `TomlValueKind::Integer` → `"整数"`
  * `TomlValueKind::Float` → `"浮動小数点"`
  * `TomlValueKind::Boolean` → `"真偽値"`
  * `TomlValueKind::DateTime` → `"日時"`
  * `TomlValueKind::Array` → `"配列"`
  * `TomlValueKind::Table` → `"テーブル"`
* **エラー・境界挙動：** エラー・パニック・ヒープ確保は発生しません。

## 関連 API

* [`TomlValue::kind`](../TomlValue.md#kind)
* [`TomlValue`](../TomlValue.md) の型判定メソッド群：[`is_str`](../TomlValue.md#is_str) / [`is_integer`](../TomlValue.md#is_integer) / [`is_float`](../TomlValue.md#is_float) / [`is_bool`](../TomlValue.md#is_bool) / [`is_datetime`](../TomlValue.md#is_datetime) / [`is_array`](../TomlValue.md#is_array) / [`is_table`](../TomlValue.md#is_table)
