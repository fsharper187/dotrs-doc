[仕様トップ](../../index.md) > [System.Xml](../index.md) > XmlNodeTypes ｜ [この型のコード例一覧へ](../../../examples/System.Xml/types/XmlNodeTypes.md)

# XmlNodeType / XmlSpace

[`XmlReader`](../XmlReader.md) が現在位置で公開するノード種別（`XmlNodeType`）と、`xml:space` 属性の継承状態（`XmlSpace`）を表す列挙型です。

* **名前空間：** `dotrs::System::Xml::{XmlNodeType, XmlSpace}`（`dotrs::prelude` には収録されないため明示的にインポートします）
* **対応する .NET 11 型：** `System.Xml.XmlNodeType` / `System.Xml.XmlSpace`
* **必要な Cargo Feature：** `xml`（`encoding` と `fs` を自動有効化）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・境界設計**
> * **バリアント構成の厳選：** `XmlNodeType` はストリーミングリーダーおよびツリー処理で必要な 12 バリアントで構成されており、`.NET` の `EntityReference`、`Entity`、`Document`、`DocumentFragment`、`Notation`、`EndEntity`、`CDATA` 以外のレガシー DTD ノードは持ちません（内部一般実体は読み取り時に自動展開されます）。
> * **`XmlNodeType::Attribute` の扱い：** `.NET` との整合のためバリアント自体は定義されていますが、`XmlReader::read()` は属性ノードへカーソル移動しません。属性は要素または XML 宣言ノード上で [`XmlReader::attributes`](../XmlReader.md#attributes) / [`get_attribute`](../XmlReader.md#get_attribute) / [`get_attribute_ns`](../XmlReader.md#get_attribute_ns) / [`attribute_count`](../XmlReader.md#attribute_count) を通じて参照します。
> * **`xml:space` の継承と無視設定の相互作用：** 要素に `xml:space="preserve"` が指定されている場合、その要素配下の空白のみテキストは `XmlNodeType::SignificantWhitespace` として発行され、`XmlReaderSettings::ignore_whitespace` が `true` でもスキップされません。`xml:space="default"` は通常空白（`XmlNodeType::Whitespace`）へ戻します。`"preserve"` / `"default"` 以外の値が指定された場合は親要素から継承した状態を維持します。
> * **`EndElement`・空要素でのスコープ保持：** `XmlReader::xml_space()` は `EndElement` および空要素（`is_empty_element() == true`）の滞在中も当該要素自身の `xml:space` 状態を保持し、次の `read()` 呼び出し先頭で親スコープへ復元します。

---

## 定義

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub enum XmlNodeType {
    #[default]
    None,
    Element,
    Attribute,
    Text,
    CDATA,
    ProcessingInstruction,
    Comment,
    DocumentType,
    Whitespace,
    SignificantWhitespace,
    EndElement,
    XmlDeclaration,
}

#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub enum XmlSpace {
    #[default]
    None,
    Default,
    Preserve,
}
```

---

## バリアント一覧

### `XmlNodeType`（全 12 件）

[コード例を見る](../../../examples/System.Xml/types/XmlNodeTypes.md#xmlnodetype_usage)

| バリアント | 既定 | 対応する .NET 11 値 | 説明・`XmlReader` での公開状態 |
| :--- | :--- | :--- | :--- |
| `None` | はい | `XmlNodeType.None` | 初期状態（最初の `read()` 呼び出し前）または入力終端到達後。`name`・`value` 等はすべて空文字列 |
| `Element` | いいえ | `XmlNodeType.Element` | 開始タグ `<elem ...>` または空要素 `<elem .../>`。`name`・`local_name`・`prefix`・`namespace_uri`・`attributes`・`is_empty_element` が設定され、`value` は空文字列。`depth` は親要素の深さ（ルートは `0`） |
| `Attribute` | いいえ | `XmlNodeType.Attribute` | `.NET` 整合用の定義。現在の `XmlReader::read()` では発行されない |
| `Text` | いいえ | `XmlNodeType.Text` | 空白以外の文字を含むテキストノード。`value` には §2.11 改行正規化（`\r\n`/`\r` → `\n`）および文字参照・内部一般実体展開後の連結文字列が入る。`depth` は現在の親要素数 |
| `CDATA` | いいえ | `XmlNodeType.CDATA` | `<![CDATA[ ... ]]>` 区間。`value` には §2.11 改行正規化済みの本文が入る（実体展開は行われない）。`depth` は現在の親要素数 |
| `ProcessingInstruction` | いいえ | `XmlNodeType.ProcessingInstruction` | 処理命令 `<?target data?>`。`name` と `local_name` にターゲット名、`value` に §2.11 改行正規化済みのデータ部が入る。`XmlReaderSettings::ignore_processing_instructions` が `true` の場合はスキップ |
| `Comment` | いいえ | `XmlNodeType.Comment` | コメント `<!-- ... -->`。`value` に §2.11 改行正規化済みのコメント本文が入る。`XmlReaderSettings::ignore_comments` が `true` の場合はスキップ |
| `DocumentType` | いいえ | `XmlNodeType.DocumentType` | `<!DOCTYPE ...>` 宣言。`DtdPolicy::AllowInternalEntities` 時のみ発行される（`Prohibit` はエラー、`Ignore` は非発行）。`name`・`local_name` にルート要素名、`value` と `doctype_internal_subset()` に内部サブセット文字列が入る（`depth` は `0`） |
| `Whitespace` | いいえ | `XmlNodeType.Whitespace` | `xml:space != XmlSpace::Preserve` の範囲における空白文字（`' '` / `'\t'` / `'\r'` / `'\n'`）のみのテキスト。`XmlReaderSettings::ignore_whitespace` が `true` の場合はスキップ |
| `SignificantWhitespace` | いいえ | `XmlNodeType.SignificantWhitespace` | `xml:space == XmlSpace::Preserve` の範囲における空白のみのテキスト。`ignore_whitespace` が `true` でも保持される |
| `EndElement` | いいえ | `XmlNodeType.EndElement` | 終了タグ `</elem>`。対応する開始要素の `name`・`local_name`・`prefix`・`namespace_uri`・`xml_space`・`xml_lang` を保持し、`depth` は開始タグと同じ値（`elements.len() - 1`） |
| `XmlDeclaration` | いいえ | `XmlNodeType.XmlDeclaration` | 文書先頭の `<?xml ...?>` 宣言。`name` と `local_name` は `"xml"`、`value` は改行正規化・前後空白トリム済みの宣言本体、`depth` は `0`。`attributes()` に `version`（および指定時は `encoding`・`standalone`）が擬似属性として格納される |

### `XmlSpace`（全 3 件）

[コード例を見る](../../../examples/System.Xml/types/XmlNodeTypes.md#xmlspace_usage)

| バリアント | 既定 | 対応する .NET 11 値 | 説明 |
| :--- | :--- | :--- | :--- |
| `None` | はい | `XmlSpace.None` | 現在の要素および祖先に `xml:space` 属性の有効な指定が存在しない状態 |
| `Default` | いいえ | `XmlSpace.Default` | `xml:space="default"` が有効な状態。空白のみテキストは `XmlNodeType::Whitespace` として発行される |
| `Preserve` | いいえ | `XmlSpace.Preserve` | `xml:space="preserve"` が有効な状態。空白のみテキストは `XmlNodeType::SignificantWhitespace` として発行され、`ignore_whitespace = true` でも保持される |

---

## トレイト実装一覧

### `XmlNodeType`

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 値型としてコピー・複製・デバッグ出力します |
| `Default` | `XmlNodeType::None` を返します |
| `PartialEq`, `Eq`, `Hash` | バリアント単位で等値比較・ハッシュ化します |

### `XmlSpace`

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 値型としてコピー・複製・デバッグ出力します |
| `Default` | `XmlSpace::None` を返します |
| `PartialEq`, `Eq`, `Hash` | バリアント単位で等値比較・ハッシュ化します |

> 両型とも固有メソッドは持たず、`PartialOrd`、`Ord`、`Display` は実装していません。
