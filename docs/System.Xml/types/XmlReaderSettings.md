[仕様トップ](../../index.md) > [System.Xml](../index.md) > XmlReaderSettings ｜ [この型のコード例一覧へ](../../../examples/System.Xml/types/XmlReaderSettings.md)

# XmlReaderSettings / ConformanceLevel / DtdPolicy / BomPolicy

[`XmlReader`](../XmlReader.md) の解析モード・セキュリティ方針・BOM 扱い・フィルタ・名前空間処理・DoS 防御クォータを構成する設定構造体と補助列挙型です。

* **名前空間：** `dotrs::System::Xml::{XmlReaderSettings, ConformanceLevel, DtdPolicy, BomPolicy}`（`dotrs::prelude` には収録されないため明示的にインポートします）
* **対応する .NET 11 型：** `System.Xml.XmlReaderSettings` / `System.Xml.ConformanceLevel` / `System.Xml.DtdProcessing`（`DtdPolicy` に相当） / なし（`BomPolicy` は `dotrs` 独自拡張）
* **必要な Cargo Feature：** `xml`（`encoding` と `fs` を自動有効化）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **既定セキュア設計（XXE・Billion Laughs 防御）：** `XmlReaderSettings::new()` の既定値は `dtd_policy: DtdPolicy::Prohibit` であり、`<!DOCTYPE` の出現時点で即時 `XmlErrorKind::DtdProhibited` を返します。`DtdPolicy::AllowInternalEntities` を明示選択した場合でも、外部 `SYSTEM`/`PUBLIC` DTD・外部実体宣言・`NDATA` 解析対象外実体・パラメータ実体（`<!ENTITY % ...>` および `%` 参照）・`<!NOTATION` 宣言はすべて `XmlErrorKind::ExternalEntityProhibited` で遮断し、内部一般実体のみを循環検出（`CyclicEntity`）および `XmlQuota` 上限監視付きで展開します。
> * **BOM ポリシーの明示制御：** 既定は `BomPolicy::AutoSkip`（UTF-8 / UTF-16LE / UTF-16BE BOM を自動判別して除去し、`XmlReader::detected_encoding()` と `raw_bom()` に記録）です。`BomPolicy::Reject` では UTF-32 BOM を含むすべての先頭 BOM を `XmlErrorKind::UnexpectedBom` で即時拒否します（`AutoSkip` 時でも UTF-32 BOM は `UnsupportedEncoding` で拒否されます）。
> * **`ConformanceLevel::Auto` の現行挙動：** v1.2 の `XmlReader` では、単一ルート要素必須・ルート要素外のテキスト/CDATA 禁止・複数ルート禁止の検証が `conformance_level == ConformanceLevel::Document` の場合にのみ適用されます。そのため現行の `XmlReader` では `ConformanceLevel::Auto` は `ConformanceLevel::Fragment` と同等に振る舞います。
> * **`check_characters = false` 時の境界：** テキスト・属性値・コメント・PI・CDATA・DTD リテラルの生文字に対する `is_xml_char` 検証はスキップされますが、数値文字参照（`&#...;` / `&#x...;`）については設定値にかかわらず `cp == 0` および非許容 XML 文字（サロゲート・`U+000B`・`U+FFFE`・`U+FFFF` 等）を常に `InvalidCharacter` で拒否します。
> * **全メソッドが `const fn`：** `XmlReaderSettings::new()` および全 9 種の `with_*` ビルダーメソッドは `pub const fn`（`XmlQuota::new()` も `const fn`）であり、`const` 定数コンテキストで設定を構築できます。

---

## 定義

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub enum ConformanceLevel {
    #[default]
    Document,
    Fragment,
    Auto,
}

#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub enum DtdPolicy {
    #[default]
    Prohibit,
    Ignore,
    AllowInternalEntities,
}

#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub enum BomPolicy {
    #[default]
    AutoSkip,
    Reject,
}

#[derive(Clone, Debug, PartialEq, Eq)]
pub struct XmlReaderSettings {
    pub conformance_level: ConformanceLevel,
    pub dtd_policy: DtdPolicy,
    pub bom_policy: BomPolicy,
    pub check_characters: bool,
    pub ignore_whitespace: bool,
    pub ignore_comments: bool,
    pub ignore_processing_instructions: bool,
    pub process_namespaces: bool,
    pub quota: XmlQuota,
}
```

---

## フィールド・バリアント一覧

### `XmlReaderSettings` フィールド（9 件）

[コード例を見る](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_usage)

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `conformance_level` | `ConformanceLevel` | `ConformanceLevel::Document` | 入力 XML の準拠レベル（文書全体またはフラグメント） |
| `dtd_policy` | `DtdPolicy` | `DtdPolicy::Prohibit` | `<!DOCTYPE` および内部実体宣言のセキュリティ方針 |
| `bom_policy` | `BomPolicy` | `BomPolicy::AutoSkip` | 入力先頭 BOM の自動除去／拒否方針 |
| `check_characters` | `bool` | `true` | XML 1.0 第 5 版の許容文字規則による生文字検査を行うか |
| `ignore_whitespace` | `bool` | `false` | `XmlNodeType::Whitespace` ノードを読み飛ばすか（`SignificantWhitespace` は保持） |
| `ignore_comments` | `bool` | `false` | `XmlNodeType::Comment` ノードを読み飛ばすか |
| `ignore_processing_instructions` | `bool` | `false` | `XmlNodeType::ProcessingInstruction` ノードを読み飛ばすか |
| `process_namespaces` | `bool` | `true` | Namespaces in XML 1.0 による `QName` 分割・接頭辞解決・予約 URI 検証・展開属性名重複検査を行うか |
| `quota` | `XmlQuota` | `XmlQuota::new()` | 深さ・文書長・実体展開・属性数・名前長・ノード数の DoS 防御上限設定 |

### `ConformanceLevel` バリアント（3 件）

[コード例を見る](../../../examples/System.Xml/types/XmlReaderSettings.md#conformancelevel_usage)

| バリアント | 既定 | 説明 |
| :--- | :--- | :--- |
| `Document` | はい | 単一のルート要素を要求する完全な XML 文書。ルート要素欠如（`MissingRootElement`）・複数ルート（`MultipleRootElements`）・ルート外の空白以外テキストおよび CDATA（`UnexpectedContentOutsideRoot`）を拒否 |
| `Fragment` | いいえ | 複数のトップレベル要素やルート外テキスト・CDATA を許容する XML フラグメント |
| `Auto` | いいえ | 入力内容に応じた文書／フラグメント自動判別用バリアント（現行 v1.2 の `XmlReader` では `Document` 専用チェックを適用しないため `Fragment` と同等に動作） |

### `DtdPolicy` バリアント（3 件）

[コード例を見る](../../../examples/System.Xml/types/XmlReaderSettings.md#dtdpolicy_usage)

| バリアント | 既定 | 説明 |
| :--- | :--- | :--- |
| `Prohibit` | はい | `<!DOCTYPE` の出現時点で即時 `XmlErrorKind::DtdProhibited` エラーを返す（`.NET` の `DtdProcessing.Prohibit` 相当） |
| `Ignore` | いいえ | 外部通信・ファイル読込を一切行わず、`<!DOCTYPE ...>` の基本構文（引用符・コメント・PI・許容文字）を確認した上で読み飛ばし、`DocumentType` ノードを発行しない（`.NET` の `DtdProcessing.Ignore` 相当）。カスタム実体参照は未定義のままとなり `UndefinedEntity` となる |
| `AllowInternalEntities` | いいえ | 内部サブセット内の純粋な一般実体宣言（`<!ENTITY name "value">`、同名宣言は先頭定義優先）のみ登録・展開し、`DocumentType` ノードを発行する。外部 `SYSTEM`/`PUBLIC` DTD・外部実体・`NDATA`・パラメータ実体（`%`）・`<!NOTATION` は `ExternalEntityProhibited` で拒否し、`<!ELEMENT`/`<!ATTLIST` は `%` 検査後に読み飛ばす |

### `BomPolicy` バリアント（2 件）

[コード例を見る](../../../examples/System.Xml/types/XmlReaderSettings.md#bompolicy_usage)

| バリアント | 既定 | 説明 |
| :--- | :--- | :--- |
| `AutoSkip` | はい | 入力先頭の UTF-8 / UTF-16LE / UTF-16BE の BOM を自動判別して除去し、`XmlReader::detected_encoding()` と `raw_bom()` に保持する（UTF-32 BOM は `UnsupportedEncoding` で拒否） |
| `Reject` | いいえ | 入力先頭に BOM（文字列入力の `'\u{FEFF}'`、バイト列入力の UTF-8 / UTF-16LE / UTF-16BE / UTF-32 の BOM）が存在した場合、`XmlErrorKind::UnexpectedBom` エラーで即時拒否する |

---

## トレイト実装一覧

### `XmlReaderSettings`

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone` | 全 9 フィールド（`quota` を含む）を複製します |
| `Debug` | 構造体名と全フィールドのデバッグ表現を出力します |
| `Default` | 手動実装。`XmlReaderSettings::new()` と同一の既定安全設定を返します |
| `PartialEq`, `Eq` | 全 9 フィールドの完全一致で比較します |

> `XmlReaderSettings` は `Copy`、`Hash`、`PartialOrd`、`Ord`、`Display` を実装していません。

### `ConformanceLevel` / `DtdPolicy` / `BomPolicy`

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 軽量列挙値としてコピー・複製・デバッグ出力します |
| `Default` | `ConformanceLevel::Document`、`DtdPolicy::Prohibit`、`BomPolicy::AutoSkip` を返します |
| `PartialEq`, `Eq`, `Hash` | バリアント単位で等値比較・ハッシュ化します |

> 3 列挙型とも固有メソッドを持たず、`PartialOrd`、`Ord`、`Display` は実装していません。

---

## メソッド一覧（全 10 件）

すべてのメソッドは `XmlReaderSettings` 上の `pub const fn` です。

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new XmlReaderSettings()` | `Self` | 既定の安全な読み込み設定を生成する | [例](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_new) |
| `with_conformance_level` | `ConformanceLevel` プロパティ設定 | `Self` | `conformance_level` を設定した新しい設定を返す | [例](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_conformance_level) |
| `with_dtd_policy` | `DtdProcessing` プロパティ設定 | `Self` | `dtd_policy` を設定した新しい設定を返す | [例](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_dtd_policy) |
| `with_bom_policy` | 独自拡張 | `Self` | `bom_policy` を設定した新しい設定を返す | [例](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_bom_policy) |
| `with_check_characters` | `CheckCharacters` プロパティ設定 | `Self` | `check_characters` を設定した新しい設定を返す | [例](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_check_characters) |
| `with_ignore_whitespace` | `IgnoreWhitespace` プロパティ設定 | `Self` | `ignore_whitespace` を設定した新しい設定を返す | [例](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_ignore_whitespace) |
| `with_ignore_comments` | `IgnoreComments` プロパティ設定 | `Self` | `ignore_comments` を設定した新しい設定を返す | [例](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_ignore_comments) |
| `with_ignore_processing_instructions` | `IgnoreProcessingInstructions` プロパティ設定 | `Self` | `ignore_processing_instructions` を設定した新しい設定を返す | [例](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_ignore_processing_instructions) |
| `with_process_namespaces` | 独自拡張（名前空間解決の切替） | `Self` | `process_namespaces` を設定した新しい設定を返す | [例](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_process_namespaces) |
| `with_quota` | `MaxCharactersInDocument` 等 + 独自拡張 | `Self` | `quota` を設定した新しい設定を返す | [例](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_quota) |

---

## メソッド詳細

### xmlreadersettings_new

[コード例を見る](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_new)

```rust
pub const fn new() -> Self
```

既定の安全な読み込み設定を生成します（`ConformanceLevel::Document`・`DtdPolicy::Prohibit`・`BomPolicy::AutoSkip`・`check_characters: true`・全 `ignore_*`: `false`・`process_namespaces: true`・`quota: XmlQuota::new()`）。

* **引数：** なし
* **戻り値：** 既定値で初期化された `XmlReaderSettings`
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。

### xmlreadersettings_with_conformance_level

[コード例を見る](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_conformance_level)

```rust
pub const fn with_conformance_level(mut self, level: ConformanceLevel) -> Self
```

準拠レベル（`conformance_level`）を変更した `XmlReaderSettings` を返します。

* **引数：** `level: ConformanceLevel` — 文書全体（`Document`）、フラグメント（`Fragment`）、または `Auto`
* **戻り値：** 更新後の `XmlReaderSettings`
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。`Auto` は現行 `XmlReader` では `Fragment` と同等に振る舞います。

### xmlreadersettings_with_dtd_policy

[コード例を見る](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_dtd_policy)

```rust
pub const fn with_dtd_policy(mut self, policy: DtdPolicy) -> Self
```

DTD および内部実体宣言のセキュリティ方針（`dtd_policy`）を変更した `XmlReaderSettings` を返します。

* **引数：** `policy: DtdPolicy` — `Prohibit`、`Ignore`、または `AllowInternalEntities`
* **戻り値：** 更新後の `XmlReaderSettings`
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。`AllowInternalEntities` 指定時も外部実体・パラメータ実体・`NDATA`・`<!NOTATION` は引き続き拒否されます。

### xmlreadersettings_with_bom_policy

[コード例を見る](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_bom_policy)

```rust
pub const fn with_bom_policy(mut self, policy: BomPolicy) -> Self
```

先頭 BOM の取り扱い方針（`bom_policy`）を変更した `XmlReaderSettings` を返します。

* **引数：** `policy: BomPolicy` — `AutoSkip` または `Reject`
* **戻り値：** 更新後の `XmlReaderSettings`
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。

### xmlreadersettings_with_check_characters

[コード例を見る](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_check_characters)

```rust
pub const fn with_check_characters(mut self, check: bool) -> Self
```

XML 1.0 第 5 版の許容文字検査の有効／無効（`check_characters`）を変更した `XmlReaderSettings` を返します。

* **引数：** `check: bool` — `true` で生文字に対する許容文字検査を有効化、`false` で省略
* **戻り値：** 更新後の `XmlReaderSettings`
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。`false` を指定しても、数値文字参照（`&#...;` / `&#x...;`）内の `0` や非許容コードポイントは引き続き拒否されます。

### xmlreadersettings_with_ignore_whitespace

[コード例を見る](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_ignore_whitespace)

```rust
pub const fn with_ignore_whitespace(mut self, ignore: bool) -> Self
```

`XmlNodeType::Whitespace` ノードをスキップするかどうか（`ignore_whitespace`）を変更した `XmlReaderSettings` を返します。

* **引数：** `ignore: bool` — `true` で通常空白ノードを読み飛ばす
* **戻り値：** 更新後の `XmlReaderSettings`
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。`xml:space="preserve"` 範囲内の `XmlNodeType::SignificantWhitespace` は `true` でも保持されます。

### xmlreadersettings_with_ignore_comments

[コード例を見る](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_ignore_comments)

```rust
pub const fn with_ignore_comments(mut self, ignore: bool) -> Self
```

`XmlNodeType::Comment` ノードをスキップするかどうか（`ignore_comments`）を変更した `XmlReaderSettings` を返します。

* **引数：** `ignore: bool` — `true` でコメントノードを読み飛ばす
* **戻り値：** 更新後の `XmlReaderSettings`
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。読み飛ばす場合でもコメント構文（`--` 禁止・`--->` 禁止・終端 `-->` 必須）と `check_characters` 検査は通常どおり実施されます。

### xmlreadersettings_with_ignore_processing_instructions

[コード例を見る](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_ignore_processing_instructions)

```rust
pub const fn with_ignore_processing_instructions(mut self, ignore: bool) -> Self
```

`XmlNodeType::ProcessingInstruction` ノードをスキップするかどうか（`ignore_processing_instructions`）を変更した `XmlReaderSettings` を返します。

* **引数：** `ignore: bool` — `true` で処理命令ノードを読み飛ばす
* **戻り値：** 更新後の `XmlReaderSettings`
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。読み飛ばす場合でも PI 構文（ターゲット名検証・`xml` 大小文字無視拒否・終端 `?>` 必須）および `check_characters` 検査は通常どおり実施されます。文書先頭の `XmlDeclaration` ノードは対象外です。

### xmlreadersettings_with_process_namespaces

[コード例を見る](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_process_namespaces)

```rust
pub const fn with_process_namespaces(mut self, process: bool) -> Self
```

Namespaces in XML 1.0 の名前空間解決と検証を行うかどうか（`process_namespaces`）を変更した `XmlReaderSettings` を返します。

* **引数：** `process: bool` — `true` で接頭辞分割・URI 解決・予約 `xml`/`xmlns` 規則検査・展開属性名重複検査・`NCName` 検証を実施、`false` でコロンを含む名前も XML 1.0 `Name` としてそのまま扱う
* **戻り値：** 更新後の `XmlReaderSettings`
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。`false` の場合、要素および属性の `prefix` と `namespace_uri` は常に空文字列となり、`local_name` には `name` と同じ文字列が格納されます。

### xmlreadersettings_with_quota

[コード例を見る](../../../examples/System.Xml/types/XmlReaderSettings.md#xmlreadersettings_with_quota)

```rust
pub const fn with_quota(mut self, quota: XmlQuota) -> Self
```

DoS・巨大実体展開防御用のクォータ設定（`quota`）を差し替えた `XmlReaderSettings` を返します。

* **引数：** `quota: XmlQuota` — 要素深さ・文書長・実体展開回数/文字数/深さ・属性数・名前長・最大ノード数を保持する設定値
* **戻り値：** 更新後の `XmlReaderSettings`
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。`XmlQuota` の各数値上限を `0` に設定した場合、該当項目の上限検査は無効化されます。
