[仕様トップ](../../index.md) > [System.Xml](../index.md) > XmlQuota ｜ [この型のコード例一覧へ](../../../examples/System.Xml/types/XmlQuota.md)

# XmlQuota

非信頼 XML 入力に対する DoS 攻撃・巨大実体展開（Billion Laughs）・過大なネスト／属性／ノード割り当てを防御するための上限設定構造体です。[`XmlReaderSettings`](./XmlReaderSettings.md) の `quota` フィールドや、[`XDocument`](../XDocument.md)・[`XmlIoAndConvert`](../XmlIoAndConvert.md) の設定付き読込 API を通じて適用されます。

* **名前空間：** `dotrs::System::Xml::XmlQuota`（`dotrs::prelude` には収録されないため明示的にインポートします）
* **対応する .NET 11 型：** `System.Xml.XmlDictionaryReaderQuotas` および `XmlReaderSettings.MaxCharactersInDocument` / `MaxCharactersFromEntities` 相当（`dotrs` 統合拡張）
* **必要な Cargo Feature：** `xml`（`encoding` と `fs` を自動有効化）
* **導出・実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Default`（`Default::default()` は [`new`](#new) を呼び出します。`Hash` は実装されていません）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **設定項目の一元統合：** `.NET` では `XmlReaderSettings` と `XmlDictionaryReaderQuotas` に分散していた各種上限値を、全 8 公開フィールドを持つ単一の `Copy` 構造体 `XmlQuota` に統合しています。
> * **Billion Laughs（指数展開 DoS）の多層遮断：** 既定の `DtdPolicy::Prohibit` によりそもそも `<!DOCTYPE` は禁止されますが、`DtdPolicy::AllowInternalEntities` を明示選択した場合でも、`max_entity_expansions`（累積展開回数）・`max_characters_from_entities`（累積展開文字数）・`max_entity_depth`（ネスト展開深さ）の 3 軸と循環参照検出（`CyclicEntity`）で指数展開攻撃を即時遮断します。いずれの上限を超過しても `XmlErrorKind::QuotaExceeded` が返ります。
> * **`const fn` による静的構成と部分上書き：** 全フィールドが `pub` であり、[`new`](#new) が `const fn` のため、`let mut q = XmlQuota::new(); q.max_depth = 32;` のような個別調整だけでなく、`const` 定数コンテキストでも構築できます。
> * **ストリーム読込時の事前保護：** `XmlReader::create_from_reader_with_settings` では、`max_characters_in_document` が `0` より大きい場合、UTF-16 等のマルチバイト列を途中で切断しないよう `max_characters_in_document.saturating_mul(4).saturating_add(4)` バイトの粗上限で読み込みを制限し、デコード後の UTF-8 バイト長に対して `max_characters_in_document` の厳密検査を行います。

---

## 定義

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct XmlQuota {
    /// 要素ネストの最大深さ（既定 `256`）
    pub max_depth: usize,
    /// 文書全体の最大文字／バイト数（既定 `67_108_864`、`0` で無制限）
    pub max_characters_in_document: usize,
    /// 実体参照の累積展開回数上限（既定 `10_000`）
    pub max_entity_expansions: usize,
    /// 実体参照展開で生成される累積文字数上限（既定 `1_048_576`）
    pub max_characters_from_entities: usize,
    /// 実体参照のネスト展開深さ上限（既定 `16`）
    pub max_entity_depth: usize,
    /// 1 要素あたりの最大属性数（既定 `1_024`）
    pub max_attributes_per_element: usize,
    /// 要素名・属性名・接頭辞の最大バイト長（既定 `65_536`）
    pub max_name_length: usize,
    /// ツリー構築時の最大ノード数（既定 `1_000_000`）
    pub max_nodes: usize,
}
```

---

## フィールド一覧

全 8 公開フィールドの一覧です。超過時はすべて `XmlErrorKind::QuotaExceeded` エラーを返します。

[コード例を見る](../../../examples/System.Xml/types/XmlQuota.md#xmlquota_usage)

| フィールド | 型 | 既定値 | 説明・防御対象 |
| :--- | :--- | :--- | :--- |
| `max_depth` | `usize` | `256` | 要素ネストの最大深さ。極端に深い入れ子構造を遮断します |
| `max_characters_in_document` | `usize` | `67_108_864`（64 MiB） | 文書全体の最大文字／バイト数。`0` を指定すると無制限になります |
| `max_entity_expansions` | `usize` | `10_000` | `DtdPolicy::AllowInternalEntities` 時の実体参照の累積展開回数上限。Billion Laughs 攻撃を遮断します |
| `max_characters_from_entities` | `usize` | `1_048_576`（1 MiB） | `DtdPolicy::AllowInternalEntities` 時の実体参照展開で生成される累積文字数上限。メモリ枯渇を遮断します |
| `max_entity_depth` | `usize` | `16` | `DtdPolicy::AllowInternalEntities` 時の実体参照ネスト展開深さ上限 |
| `max_attributes_per_element` | `usize` | `1_024` | 1 要素あたりの最大属性数 |
| `max_name_length` | `usize` | `65_536`（64 KiB） | 要素名・属性名・名前空間接頭辞（`Name` / `NCName` / `QName`）の最大バイト長。`0` を指定すると長さ上限検査をスキップします |
| `max_nodes` | `usize` | `1_000_000` | `XDocument` 等のツリー構築時の最大ノード数 |

---

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 値型として複製・コピー・デバッグ出力します |
| `Default` | [`XmlQuota::new()`](#new) と同一の既定安全クォータを返します |
| `PartialEq`, `Eq` | 全 8 フィールドの完全一致で等値比較します |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `XmlDictionaryReaderQuotas.Max` 等とは異なり安全な既定値を返す（`const fn`） | `Self` | 全 8 フィールドが安全な既定上限に設定された `XmlQuota` を返します | [例](../../../examples/System.Xml/types/XmlQuota.md#new) |

---

## メソッド詳細

### new
[コード例を見る](../../../examples/System.Xml/types/XmlQuota.md#new)

```rust
pub const fn new() -> Self
```

DoS・巨大展開防御用の既定安全クォータを設定した `XmlQuota` を構築します。

* **引数：** なし
* **戻り値：** 以下の既定値を持つ `XmlQuota`
  * `max_depth`: `256`
  * `max_characters_in_document`: `67_108_864`
  * `max_entity_expansions`: `10_000`
  * `max_characters_from_entities`: `1_048_576`
  * `max_entity_depth`: `16`
  * `max_attributes_per_element`: `1_024`
  * `max_name_length`: `65_536`
  * `max_nodes`: `1_000_000`
* **エラー・境界挙動：** 失敗しません（`const fn`）。`Default::default()` も内部で本関数を呼び出します。
