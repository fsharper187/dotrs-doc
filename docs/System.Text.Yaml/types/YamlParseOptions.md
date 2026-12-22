[仕様トップ](../../index.md) > [System.Text.Yaml](../index.md) > YamlParseOptions ｜ [この型のコード例一覧へ](../../../examples/System.Text.Yaml/types/YamlParseOptions.md)

# YamlParseOptions / YamlSchema / BomPolicy / DuplicateKeyPolicy / MergeKeyPolicy / UnknownTagPolicy

`YamlParseOptions` は、YAML パーサのスカラー型解決スキーマ・先頭 BOM 方針・重複キー方針・マージキー `<<` 方針・未知カスタムタグ方針・安全上限クォータをまとめて設定する値型です。本ページでは関連する 5 つの列挙型もあわせて定義します。

* **名前空間：** `dotrs::System::Text::Yaml`
* **対応する .NET 11 型：** なし（`dotrs` 独自型）
* **必要な Cargo Feature：** `yaml`（`dotrs::prelude` 非収録のため明示 `use` が必要）

> [!NOTE]
> `.NET 11` に YAML パーサオプションの標準型はありません。`YamlParseOptions` および関連する 5 列挙型はすべて `Copy` + `Eq` な軽量値型で、`YamlParseOptions` の全生成・設定メソッドが `const fn` として実装されているため、`const` 定数として事前構築して再利用できます。
>
> **セキュリティ・既定挙動：**
>
> * 既定スキーマは **`YamlSchema::Core`**（YAML 1.2.2 Core Schema 厳格準拠）です。`NO` / `yes` / `on` / `off` / `0123` / `10:30` 等は文字列のまま保持され、`2026-12-21` のような裸の日付文字列も文字列として保持されます（自動日時解決が必要な場合は `YamlSchema::CoreWithTimestamp` を指定してください）。
> * 既定の `bom_policy` は **`BomPolicy::Skip`** で先頭 UTF-8 BOM のみをスキップします。**UTF-16 / UTF-32 BOM は `BomPolicy` の設定にかかわらず常に `YamlErrorKind::UnexpectedBom` で拒否されます。**
> * 既定の `duplicate_key_policy` は **`DuplicateKeyPolicy::Reject`** で、同一マッピング内の明示キー重複を即座に `YamlErrorKind::DuplicateKey` で拒否します。
> * 既定の `merge_key_policy` は **`MergeKeyPolicy::Enabled`** で、クォート無し `<<: *base` および `<<: [*b1, *b2]` の継承解決を行います。
> * 既定の `unknown_tag_policy` は **`UnknownTagPolicy::Preserve`** で、未知のカスタムタグに対してコード実行を一切行わず `YamlValue::Tagged` にタグ名と値を安全に保持します。
> * 既定の `quota` は `YamlQuota::new()`（入力 16 MiB / 深度 128 / 総ノード 200,000 / エイリアス展開 50,000 / 文書 1,024 / スカラー 8 MiB）が適用されます。

## 収録型一覧

| 型名 | 種別 | 概要 |
| :--- | :--- | :--- |
| `YamlParseOptions` | 構造体 | YAML パーサ設定オプション（6 フィールド・7 `const fn`） |
| `YamlSchema` | 列挙型 | YAML 1.2.2 スカラー型解決スキーマ（4 バリアント） |
| `BomPolicy` | 列挙型 | 入力先頭 BOM の扱い方針（2 バリアント） |
| `DuplicateKeyPolicy` | 列挙型 | 同一マッピング内の明示キー重複時の処理方針（3 バリアント） |
| `MergeKeyPolicy` | 列挙型 | マージキー（クォート無し `<<`）の処理方針（2 バリアント） |
| `UnknownTagPolicy` | 列挙型 | 未知のカスタムタグ（`!Ref` / `!env` 等）の扱い方針（2 バリアント） |

---

## YamlParseOptions

### 構造体フィールド一覧

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `schema` | `YamlSchema` | `YamlSchema::Core` | YAML 1.2.2 スカラー型解決スキーマ |
| `bom_policy` | `BomPolicy` | `BomPolicy::Skip` | 入力先頭 UTF-8 BOM の処理方針（UTF-16 / UTF-32 BOM は常に拒否） |
| `duplicate_key_policy` | `DuplicateKeyPolicy` | `DuplicateKeyPolicy::Reject` | 同一マッピング内の明示キー重複時の処理方針 |
| `merge_key_policy` | `MergeKeyPolicy` | `MergeKeyPolicy::Enabled` | クォート無しマージキー `<<` の処理方針 |
| `unknown_tag_policy` | `UnknownTagPolicy` | `UnknownTagPolicy::Preserve` | 未知のカスタムタグの処理方針 |
| `quota` | `YamlQuota` | `YamlQuota::new()` | 過大入力・深いネスト・Billion Laughs 展開を防ぐ安全上限設定 |

### 実装トレイト一覧（`YamlParseOptions`）

* `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`（`#[derive]`）
* `Default`（`Self::new()` を返却）

### メソッド一覧（`YamlParseOptions`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new()` | なし（独自） | `Self` | 既定オプションを生成（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_new) |
| `with_schema(self, schema)` | なし（独自） | `Self` | スカラー型解決スキーマを設定（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_schema) |
| `with_bom_policy(self, bom_policy)` | なし（独自） | `Self` | 先頭 BOM 方針を設定（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_bom_policy) |
| `with_duplicate_key_policy(self, policy)` | なし（独自） | `Self` | 重複キー方針を設定（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_duplicate_key_policy) |
| `with_merge_key_policy(self, policy)` | なし（独自） | `Self` | マージキー `<<` 方針を設定（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_merge_key_policy) |
| `with_unknown_tag_policy(self, policy)` | なし（独自） | `Self` | 未知カスタムタグ方針を設定（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_unknown_tag_policy) |
| `with_quota(self, quota)` | なし（独自） | `Self` | 安全上限クォータを設定（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_quota) |

---

## YamlSchema

YAML 1.2.2 スカラー型解決スキーマを表す列挙型です。

* **実装トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#yamlschema_usage)

### バリアント一覧（`YamlSchema`）

| バリアント | 既定 | 説明 |
| :--- | :--- | :--- |
| `Core` | 既定（`#[default]`） | YAML 1.2.2 Core Schema 厳格準拠（`null`/`Null`/`NULL`/`~`/空値、`true`/`True`/`TRUE`/`false`/`False`/`FALSE`、10/8/16 進整数、浮動小数点/`.inf`/`-.inf`/`.nan` を型解決し、`NO`/`yes`/`on`/`off`/`0123`/`10:30`/裸の日付等は文字列保持） |
| `CoreWithTimestamp` | — | Core Schema に加え、未クォート Plain スカラーの RFC 3339 / YAML Timestamp を `YamlValue::DateTime` へ自動解決 |
| `Json` | — | YAML 1.2.2 JSON Schema（合法 JSON 値のみ受理し、未クォートの任意文字列や `~` を `YamlErrorKind::SyntaxError` で拒否） |
| `Failsafe` | — | YAML 1.2.2 Failsafe Schema（タグ未指定の全スカラーを文字列として保持） |

---

## BomPolicy

入力先頭 BOM の扱い方針を表す列挙型です。

* **実装トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#bompolicy_usage)

### バリアント一覧（`BomPolicy`）

| バリアント | 既定 | 説明 |
| :--- | :--- | :--- |
| `Skip` | 既定（`#[default]`） | 先頭 UTF-8 BOM をスキップして継続（UTF-16 / UTF-32 BOM は常に `YamlErrorKind::UnexpectedBom` で拒否） |
| `Reject` | — | 先頭 UTF-8 BOM も `YamlErrorKind::UnexpectedBom` で拒否 |

---

## DuplicateKeyPolicy

同一マッピング内の明示キー重複時の処理方針を表す列挙型です。

* **実装トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#duplicatekeypolicy_usage)

### バリアント一覧（`DuplicateKeyPolicy`）

| バリアント | 既定 | 説明 |
| :--- | :--- | :--- |
| `Reject` | 既定（`#[default]`） | 重複キーを即座に `YamlErrorKind::DuplicateKey` で拒否 |
| `Overwrite` | — | 後方出現の値で上書きする |
| `KeepFirst` | — | 先頭出現の値を保持し後続を無視する |

---

## MergeKeyPolicy

マージキー（クォート無し `<<`）の処理方針を表す列挙型です。

* **実装トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#mergekeypolicy_usage)

### バリアント一覧（`MergeKeyPolicy`）

| バリアント | 既定 | 説明 |
| :--- | :--- | :--- |
| `Enabled` | 既定（`#[default]`） | `<<: *base` および `<<: [*b1, *b2]` の継承解決を有効化 |
| `Disabled` | — | `<<` を通常キーとして扱う |

---

## UnknownTagPolicy

未知のカスタムタグ（`!Ref` / `!env` 等）の扱い方針を表す列挙型です。

* **実装トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#unknowntagpolicy_usage)

### バリアント一覧（`UnknownTagPolicy`）

| バリアント | 既定 | 説明 |
| :--- | :--- | :--- |
| `Preserve` | 既定（`#[default]`） | コード実行せず `YamlValue::Tagged` にタグ名と値を保持 |
| `Reject` | — | 未知のカスタムタグを `YamlErrorKind::UnknownTag` で拒否 |

---

## メソッド詳細

### yamlparseoptions_new

```rust
pub const fn new() -> Self
```

* **引数：** なし
* **戻り値：** 既定設定（`schema: YamlSchema::Core`、`bom_policy: BomPolicy::Skip`、`duplicate_key_policy: DuplicateKeyPolicy::Reject`、`merge_key_policy: MergeKeyPolicy::Enabled`、`unknown_tag_policy: UnknownTagPolicy::Preserve`、`quota: YamlQuota::new()`）を持つ `YamlParseOptions`
* **エラー / 境界挙動：** 失敗しません。`const fn` のためコンパイル時定数として構築できます。`YamlParseOptions::default()` と同一です。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_new)

### yamlparseoptions_with_schema

```rust
pub const fn with_schema(mut self, schema: YamlSchema) -> Self
```

* **引数：** `schema: YamlSchema` — スカラー型解決に使用するスキーマ
* **戻り値：** `schema` フィールドを更新した新しい `YamlParseOptions`
* **エラー / 境界挙動：** 失敗しません。`YamlSchema::Json` 指定時に未クォート任意文字列や `~` が入力されるとパース時に `YamlErrorKind::SyntaxError` が返されます。クォート済みリテラル（`"true"`, `'123'`, `"null"` 等）はスキーマにかかわらず常に文字列です。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_schema)

### yamlparseoptions_with_bom_policy

```rust
pub const fn with_bom_policy(mut self, bom_policy: BomPolicy) -> Self
```

* **引数：** `bom_policy: BomPolicy` — 入力先頭 BOM の処理方針
* **戻り値：** `bom_policy` フィールドを更新した新しい `YamlParseOptions`
* **エラー / 境界挙動：** 失敗しません。`BomPolicy::Reject` では先頭 UTF-8 BOM も `YamlErrorKind::UnexpectedBom` となります。UTF-16 / UTF-32 BOM は方針にかかわらず常に `YamlErrorKind::UnexpectedBom` で拒否されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_bom_policy)

### yamlparseoptions_with_duplicate_key_policy

```rust
pub const fn with_duplicate_key_policy(mut self, policy: DuplicateKeyPolicy) -> Self
```

* **引数：** `policy: DuplicateKeyPolicy` — 同一マッピング内の明示キー重複時の処理方針
* **戻り値：** `duplicate_key_policy` フィールドを更新した新しい `YamlParseOptions`
* **エラー / 境界挙動：** 失敗しません。`DuplicateKeyPolicy::Reject` 設定時に明示キー重複を検出すると、パース時に `YamlErrorKind::DuplicateKey` が返されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_duplicate_key_policy)

### yamlparseoptions_with_merge_key_policy

```rust
pub const fn with_merge_key_policy(mut self, policy: MergeKeyPolicy) -> Self
```

* **引数：** `policy: MergeKeyPolicy` — クォート無しマージキー `<<` の処理方針
* **戻り値：** `merge_key_policy` フィールドを更新した新しい `YamlParseOptions`
* **エラー / 境界挙動：** 失敗しません。`MergeKeyPolicy::Enabled` 時にマージキーの値としてマッピングでもマッピングのシーケンスでもない値が渡された場合は、`YamlErrorKind::InvalidMergeValue` が返されます。クォート付きの `"<<"` は常に通常キーです。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_merge_key_policy)

### yamlparseoptions_with_unknown_tag_policy

```rust
pub const fn with_unknown_tag_policy(mut self, policy: UnknownTagPolicy) -> Self
```

* **引数：** `policy: UnknownTagPolicy` — 未知のカスタムタグの処理方針
* **戻り値：** `unknown_tag_policy` フィールドを更新した新しい `YamlParseOptions`
* **エラー / 境界挙動：** 失敗しません。`UnknownTagPolicy::Reject` 設定時に未知のカスタムタグを検出すると、パース時に `YamlErrorKind::UnknownTag` が返されます。`Preserve` ではタグ名と値を `YamlValue::Tagged` に保持し、コード実行は一切行いません。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_unknown_tag_policy)

### yamlparseoptions_with_quota

```rust
pub const fn with_quota(mut self, quota: YamlQuota) -> Self
```

* **引数：** `quota: YamlQuota` — 適用する安全上限クォータ
* **戻り値：** `quota` フィールドを更新した新しい `YamlParseOptions`
* **エラー / 境界挙動：** 失敗しません。パース時またはストリーム読み込み時に指定上限を超過すると、`YamlErrorKind::QuotaExceeded` が返されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlParseOptions.md#yamlparseoptions_with_quota)
