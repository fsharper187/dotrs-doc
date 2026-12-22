[仕様トップ](../../index.md) > [System.Text.Yaml](../index.md) > YamlValueTypes ｜ [この型のコード例一覧へ](../../../examples/System.Text.Yaml/types/YamlValueTypes.md)

# YamlValueTypes（YamlValueKind / YamlTagged）

[`YamlValue`](../YamlValue.md) を構成する補助型 [`YamlValueKind`](#yamlvaluekind)（10 種の値種別識別子）および [`YamlTagged`](#yamltagged)（カスタムタグ付き YAML 値のラッパー構造体）を定義するリファレンスページです。

* **名前空間：** `dotrs::System::Text::Yaml`（`dotrs::prelude` 非収録のため、明示的な `use dotrs::System::Text::Yaml::{YamlTagged, YamlValueKind};` が必要）
* **対応する .NET 11 型：** なし（`dotrs` 独自型。参考：`YamlValueKind` は `System.Text.Json.JsonValueKind` に相当する YAML 値種別識別子、`YamlTagged` は YAML 1.2.2 のカスタムタグ表現用独自構造体）
* **必要な Cargo Feature：** `yaml`（デフォルト有効・`offline` にも収録。`dotrs` では `yaml` 有効時に `fs` および `dotrs-yaml/fs` も自動的に有効化）
* **収録型：**
  * `YamlValueKind` — 導出トレイト：`Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`
  * `YamlTagged` — 導出トレイト：`Clone`, `Debug`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`.NET 11` 非標準の独自型：** `.NET 11` の標準ライブラリには YAML 名前空間・型が存在しないため、`dotrs` 独自の第 1 層 YAML 値モデル（[`YamlValue`](../YamlValue.md)）の補助型として設計されています。
> * **10 種値モデルと 1 対 1 対応（`YamlValueKind`）：** YAML 1.2.2 Core Schema および拡張日時・カスタムタグを含む全 10 バリアント（`Null`, `Boolean`, `Integer`, `UnsignedInteger`, `Float`, `String`, `DateTime`, `Sequence`, `Mapping`, `Tagged`）に対応します。整数は `i64`（`Integer`）と `i64::MAX` を超える `u64`（`UnsignedInteger`）を明確に区別します。
> * **Panic-Free な日本語ラベル取得（`YamlValueKind::as_jp`）：** 全バリアントが無ペイロードの `Copy` 列挙子であり、`const fn` の [`as_jp`](#yamlvaluekind_as_jp) によってヒープ確保・パニックなしで日本語表示名を取得できます。
> * **カスタムタグの安全な保持（`YamlTagged`）：** 未知のカスタムタグ（例：`!custom`）を扱う際、[`YamlValue::Tagged`](../YamlValue.md#定義とバリアント一覧) に `Box<YamlTagged>` として格納することで、`YamlValue` 列挙型本体のスタックサイズ肥大を防いでいます。`YamlTagged` は内部の `value: YamlValue` が `Float(f64)` を保持し得るため、`PartialEq` / `Eq` / `Hash` / `Copy` / `Default` は実装していません。タグ付き値同士を比較する場合は [`YamlValue::structural_eq`](../YamlValue.md#structural_eq) または `YamlValue` の `==`（`PartialEq`）を使用してください。

## 収録型一覧

### YamlValueKind

[`YamlValue`](../YamlValue.md) が保持する値の種類を表す無ペイロードの列挙型です。[`YamlValue::kind`](../YamlValue.md#kind) の戻り値として取得できます。

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum YamlValueKind {
    Null,
    Boolean,
    Integer,
    UnsignedInteger,
    Float,
    String,
    DateTime,
    Sequence,
    Mapping,
    Tagged,
}
```

#### バリアント一覧（YamlValueKind）

[構築・パターンマッチ例を見る](../../../examples/System.Text.Yaml/types/YamlValueTypes.md#yamlvaluekind_usage)

| バリアント | 対応する [`YamlValue`](../YamlValue.md) バリアント | `as_jp()` の戻り値 | 説明 |
| :--- | :--- | :--- | :--- |
| `Null` | `YamlValue::Null` | `"Null"` | Null 値（`null` / `Null` / `NULL` / `~` / 空値） |
| `Boolean` | `YamlValue::Boolean(bool)` | `"真偽値"` | 真偽値（`true` / `false`） |
| `Integer` | `YamlValue::Integer(i64)` | `"整数 (i64)"` | 64 ビット符号付き整数（`i64::MIN..=i64::MAX`） |
| `UnsignedInteger` | `YamlValue::UnsignedInteger(u64)` | `"符号なし整数 (u64)"` | `i64::MAX` を超える 64 ビット符号なし整数（手動構築時は全 `u64` 値） |
| `Float` | `YamlValue::Float(f64)` | `"浮動小数点"` | IEEE 754 倍精度浮動小数点数（`+0.0` / `-0.0` / `±inf` / `NaN` を保持） |
| `String` | `YamlValue::String(String)` | `"文字列"` | UTF-8 文字列 |
| `DateTime` | `YamlValue::DateTime(YamlDateTime)` | `"日時"` | RFC 3339 / YAML Timestamp 日時（4 種） |
| `Sequence` | `YamlValue::Sequence(Vec<YamlValue>)` | `"シーケンス"` | 順序付き YAML シーケンス |
| `Mapping` | `YamlValue::Mapping(YamlMapping)` | `"マッピング"` | 挿入順保持・複合キー対応の [`YamlMapping`](../YamlMapping.md) |
| `Tagged` | `YamlValue::Tagged(Box<YamlTagged>)` | `"タグ付き値"` | カスタムタグ文字列と内包値を保持する [`YamlTagged`](#yamltagged) |

#### 実装トレイト一覧（YamlValueKind）

| トレイト | 実装種別 | 動作概要 |
| :--- | :--- | :--- |
| `Clone` | 導出（`#[derive]`） | 識別子を複製 |
| `Copy` | 導出（`#[derive]`） | 値コピーで受け渡し可能 |
| `Debug` | 導出（`#[derive]`） | バリアント名をデバッグ出力 |
| `PartialEq` | 導出（`#[derive]`） | バリアント単位の等価比較 |
| `Eq` | 導出（`#[derive]`） | 全反射・対称・推移を満たす同値関係 |
| `Hash` | 導出（`#[derive]`） | `Dictionary` や `HashSet` のキーとして利用可能 |

---

### YamlTagged

YAML のカスタムタグ（例：`!custom`、`!expr`、`tag:example.com,2026:point`）と、そのタグが付与された内包 [`YamlValue`](../YamlValue.md) を組で保持する構造体です。

```rust
#[derive(Clone, Debug)]
pub struct YamlTagged {
    pub tag: String,
    pub value: YamlValue,
}
```

#### フィールド一覧（YamlTagged）

[構築・フィールド参照例を見る](../../../examples/System.Text.Yaml/types/YamlValueTypes.md#yamltagged_usage)

| フィールド | 型 | 可視性 | 説明 |
| :--- | :--- | :--- | :--- |
| `tag` | `String` | `pub` | YAML タグ文字列（例：`"!custom"`、`"!point"`） |
| `value` | [`YamlValue`](../YamlValue.md) | `pub` | タグが付与された内包 YAML 値 |

#### 実装トレイト一覧（YamlTagged）

| トレイト | 実装種別 | 動作概要 |
| :--- | :--- | :--- |
| `Clone` | 導出（`#[derive]`） | `tag` 文字列と内包 `value` を再帰的に複製 |
| `Debug` | 導出（`#[derive]`） | `tag` と `value` をデバッグ出力 |

※ `YamlTagged` から [`YamlValue`](../YamlValue.md) への変換として、`YamlValue` 側で `From<YamlTagged> for YamlValue`（`YamlValue::Tagged(Box::new(v))` へ変換）が実装されています。また、`PartialEq` / `Eq` / `Hash` / `Copy` / `Default` は実装されていません。

## メソッド一覧

| 型 | メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `YamlValueKind` | `as_jp` | 独自拡張 | `&'static str` | 種別の日本語表示名を返します（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlValueTypes.md#yamlvaluekind_as_jp) |
| `YamlTagged` | `new` | 独自拡張 | `Self` | タグ文字列と内包値から新しいタグ付き値を生成します | [例](../../../examples/System.Text.Yaml/types/YamlValueTypes.md#yamltagged_new) |

## メソッド詳細

### yamlvaluekind_as_jp
[コード例を見る](../../../examples/System.Text.Yaml/types/YamlValueTypes.md#yamlvaluekind_as_jp)

```rust
pub const fn as_jp(self) -> &'static str
```

`YamlValueKind` の値に対応する日本語の種別名を静的文字列スライスとして返します。`const fn` のため、コンパイル時定数式でも呼び出せます。

* **引数：**
  * `self` — 対象の `YamlValueKind` 値（`Copy` 渡し）
* **戻り値：** バリアントに応じた以下の固定文字列
  * `YamlValueKind::Null` → `"Null"`
  * `YamlValueKind::Boolean` → `"真偽値"`
  * `YamlValueKind::Integer` → `"整数 (i64)"`
  * `YamlValueKind::UnsignedInteger` → `"符号なし整数 (u64)"`
  * `YamlValueKind::Float` → `"浮動小数点"`
  * `YamlValueKind::String` → `"文字列"`
  * `YamlValueKind::DateTime` → `"日時"`
  * `YamlValueKind::Sequence` → `"シーケンス"`
  * `YamlValueKind::Mapping` → `"マッピング"`
  * `YamlValueKind::Tagged` → `"タグ付き値"`
* **エラー・境界挙動：** エラー・パニック・ヒープ確保は発生しません。

### yamltagged_new
[コード例を見る](../../../examples/System.Text.Yaml/types/YamlValueTypes.md#yamltagged_new)

```rust
pub fn new(tag: impl Into<String>, value: YamlValue) -> Self
```

指定されたタグ文字列と内包 [`YamlValue`](../YamlValue.md) から新しい `YamlTagged` インスタンスを生成します。

* **引数：**
  * `tag: impl Into<String>` — YAML タグ文字列（`&str` や `String` を受け入れ、`tag.into()` で格納）
  * `value: YamlValue` — タグが付与される内包 YAML 値
* **戻り値：** `tag` と `value` を格納した新しい `YamlTagged` 値
* **エラー・境界挙動：** 本メソッドはタグ文字列の構文検証を行わずそのまま格納します。YAML 文字列としてシリアライズ・再パースする際のタグ形式検証はパーサ／シリアライザ側で実施されます。

## 関連 API

* [`YamlValue`](../YamlValue.md) / [`YamlValue::kind`](../YamlValue.md#kind) / [`YamlValue::as_tagged`](../YamlValue.md#as_tagged) / [`YamlValue::as_tagged_mut`](../YamlValue.md#as_tagged_mut) / [`YamlValue::is_tagged`](../YamlValue.md#is_tagged)
* [`YamlValue::structural_eq`](../YamlValue.md#structural_eq)（`YamlTagged` を内包した値同士の比較）
* [`YamlMapping`](../YamlMapping.md) / [`YamlDateTime`](../YamlDateTime.md)
