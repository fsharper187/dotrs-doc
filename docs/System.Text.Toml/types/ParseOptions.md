[仕様トップ](../../index.md) > [System.Text.Toml](../index.md) > ParseOptions ｜ [この型のコード例一覧へ](../../../examples/System.Text.Toml/types/ParseOptions.md)

# ParseOptions / TomlVersion / BomPolicy / LeapSecondPolicy

`ParseOptions` は TOML パーサの準拠バージョン・先頭 BOM 処理方針・RFC 3339 閏秒処理方針・安全上限クォータをまとめて設定する値型です。本ページでは関連する列挙型 `TomlVersion`、`BomPolicy`、`LeapSecondPolicy` もあわせて定義します。

* **名前空間：** `dotrs::System::Text::Toml`
* **対応する .NET 11 型：** なし（`dotrs` 独自型）
* **必要な Cargo Feature：** `toml`（`dotrs::prelude` 非収録のため明示 `use` が必要）

> [!NOTE]
> `.NET 11` に TOML パーサオプションの標準型はありません。`ParseOptions` および各列挙型はすべて `Copy` + `Eq` な軽量値型で、全生成・設定メソッドが `const fn` として実装されているため、`const` 定数として事前構築して再利用できます。
>
> **セキュリティ・既定挙動：**
>
> * 既定バージョンは **`TomlVersion::V1_0`** です。**TOML v1.1.0** 拡張（インラインテーブル内改行・末尾カンマ、`\e`、`\xHH`、秒省略時刻）は `ParseOptions::v1_1()` または `with_version(TomlVersion::V1_1)` によるオプトインでのみ許可されます。
> * 既定の `quota` は `TomlQuota::new()`（最大 16 MiB / 深度 128 / キー 65,536 / 配列 65,536）が適用され、過大入力や深いネストによるスタックオーバーフロー・メモリ枯渇を防止します。
> * `BomPolicy::Skip`（既定）は入力先頭の UTF-8 BOM（`0xEF, 0xBB, 0xBF`）を除去して継続し、`BomPolicy::Reject` は行 1・列 1 の `TomlErrorKind::UnexpectedBom` として拒否します。
> * `LeapSecondPolicy::Allow`（既定）は RFC 3339 閏秒（秒 `60`）を保持します。厳密な時刻型へ変換したい場合は `ClampTo59` または `Reject` を選択してください。

## 収録型一覧

| 型名 | 種別 | 概要 |
| :--- | :--- | :--- |
| `ParseOptions` | 構造体 | TOML パーサの総合オプション（4 フィールド・7 `const fn`） |
| `TomlVersion` | 列挙型 | 準拠する TOML 仕様バージョン（2 バリアント） |
| `BomPolicy` | 列挙型 | 入力先頭 UTF-8 BOM の扱い方針（2 バリアント） |
| `LeapSecondPolicy` | 列挙型 | RFC 3339 閏秒（秒 `60`）の扱い方針（3 バリアント） |

---

## ParseOptions

### 構造体フィールド一覧

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `version` | `TomlVersion` | `TomlVersion::V1_0` | パース時に準拠する TOML 仕様バージョン |
| `bom_policy` | `BomPolicy` | `BomPolicy::Skip` | 入力先頭 UTF-8 BOM（`0xEF, 0xBB, 0xBF`）の処理方針 |
| `leap_second_policy` | `LeapSecondPolicy` | `LeapSecondPolicy::Allow` | RFC 3339 閏秒（秒 `60`）の処理方針 |
| `quota` | `TomlQuota` | `TomlQuota::new()` | 過大入力・深いネストを防ぐ安全上限設定 |

### 実装トレイト一覧（`ParseOptions`）

* `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`（`#[derive]`）
* `Default`（`Self::new()` を返却）

### メソッド一覧（`ParseOptions`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new()` | なし（独自） | `Self` | 既定オプション（TOML v1.0.0 厳格準拠）を生成（`const fn`） | [例](../../../examples/System.Text.Toml/types/ParseOptions.md#parseoptions_new) |
| `v1_0()` | なし（独自） | `Self` | TOML v1.0.0 厳格準拠オプションを生成（`const fn`） | [例](../../../examples/System.Text.Toml/types/ParseOptions.md#parseoptions_v1_0) |
| `v1_1()` | なし（独自） | `Self` | TOML v1.1.0 拡張許可オプションを生成（`const fn`） | [例](../../../examples/System.Text.Toml/types/ParseOptions.md#parseoptions_v1_1) |
| `with_version(self, version)` | なし（独自） | `Self` | 準拠 TOML バージョンを設定（`const fn`） | [例](../../../examples/System.Text.Toml/types/ParseOptions.md#parseoptions_with_version) |
| `with_bom_policy(self, bom_policy)` | なし（独自） | `Self` | 先頭 BOM 処理方針を設定（`const fn`） | [例](../../../examples/System.Text.Toml/types/ParseOptions.md#parseoptions_with_bom_policy) |
| `with_leap_second_policy(self, policy)` | なし（独自） | `Self` | RFC 3339 閏秒処理方針を設定（`const fn`） | [例](../../../examples/System.Text.Toml/types/ParseOptions.md#parseoptions_with_leap_second_policy) |
| `with_quota(self, quota)` | なし（独自） | `Self` | 安全上限クォータを設定（`const fn`） | [例](../../../examples/System.Text.Toml/types/ParseOptions.md#parseoptions_with_quota) |

---

## TomlVersion

パース時に準拠する TOML 仕様バージョンを表す列挙型です。

* **実装トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/ParseOptions.md#tomlversion_usage)

### バリアント一覧（`TomlVersion`）

| バリアント | 既定 | 説明 |
| :--- | :--- | :--- |
| `V1_0` | 既定（`#[default]`） | TOML v1.0.0 厳格準拠 |
| `V1_1` | — | TOML v1.1.0 拡張許可（インラインテーブル改行・末尾カンマ、`\e`、`\xHH`、秒省略時刻） |

---

## BomPolicy

入力先頭の UTF-8 BOM（`0xEF, 0xBB, 0xBF`）の扱い方針を表す列挙型です。

* **実装トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/ParseOptions.md#bompolicy_usage)

### バリアント一覧（`BomPolicy`）

| バリアント | 既定 | 説明 |
| :--- | :--- | :--- |
| `Skip` | 既定（`#[default]`） | 先頭 BOM をスキップしてパースを継続 |
| `Reject` | — | 先頭 BOM を `TomlErrorKind::UnexpectedBom`（行 1・列 1）として拒否 |

---

## LeapSecondPolicy

RFC 3339 閏秒（秒 `60`）の扱い方針を表す列挙型です。

* **実装トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/ParseOptions.md#leapsecondpolicy_usage)

### バリアント一覧（`LeapSecondPolicy`）

| バリアント | 既定 | 説明 |
| :--- | :--- | :--- |
| `Allow` | 既定（`#[default]`） | `TomlDateTime` 内に秒 `60` として保持（RFC 3339 準拠） |
| `ClampTo59` | — | パース時に秒 `59` へ安全に丸める |
| `Reject` | — | 秒 `60` を `TomlErrorKind::InvalidDateTime` として拒否 |

---

## メソッド詳細

### parseoptions_new

```rust
pub const fn new() -> Self
```

* **引数：** なし
* **戻り値：** 既定設定（`version: TomlVersion::V1_0`、`bom_policy: BomPolicy::Skip`、`leap_second_policy: LeapSecondPolicy::Allow`、`quota: TomlQuota::new()`）を持つ `ParseOptions`
* **エラー / 境界挙動：** 失敗しません。`const fn` のためコンパイル時定数として生成できます。`ParseOptions::default()` と同一です。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/ParseOptions.md#parseoptions_new)

### parseoptions_v1_0

```rust
pub const fn v1_0() -> Self
```

* **引数：** なし
* **戻り値：** TOML v1.0.0 厳格準拠設定を持つ `ParseOptions`（内部で `Self::new()` を返却）
* **エラー / 境界挙動：** 失敗しません。TOML v1.1.0 固有構文（インラインテーブル内改行・末尾カンマ、`\e`、`\xHH`、秒省略時刻）を含む入力はパース時にエラーとなります。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/ParseOptions.md#parseoptions_v1_0)

### parseoptions_v1_1

```rust
pub const fn v1_1() -> Self
```

* **引数：** なし
* **戻り値：** `version` を `TomlVersion::V1_1` に設定し、その他のフィールドを既定値とした `ParseOptions`
* **エラー / 境界挙動：** 失敗しません。`bom_policy` は `Skip`、`leap_second_policy` は `Allow`、`quota` は `TomlQuota::new()` のままです。なお第 1 層正規シリアライザ（`to_string` / `to_string_with`）は常時 TOML v1.0.0 形式で出力します。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/ParseOptions.md#parseoptions_v1_1)

### parseoptions_with_version

```rust
pub const fn with_version(mut self, version: TomlVersion) -> Self
```

* **引数：** `version: TomlVersion` — 準拠する TOML 仕様バージョン
* **戻り値：** `version` フィールドを更新した新しい `ParseOptions`
* **エラー / 境界挙動：** 失敗しません。他フィールドの値は維持されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/ParseOptions.md#parseoptions_with_version)

### parseoptions_with_bom_policy

```rust
pub const fn with_bom_policy(mut self, bom_policy: BomPolicy) -> Self
```

* **引数：** `bom_policy: BomPolicy` — 入力先頭 UTF-8 BOM の処理方針
* **戻り値：** `bom_policy` フィールドを更新した新しい `ParseOptions`
* **エラー / 境界挙動：** 失敗しません。`BomPolicy::Reject` 設定時、先頭に `0xEF, 0xBB, 0xBF` が現れるとパース時に行 1・列 1 の `TomlErrorKind::UnexpectedBom` が返されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/ParseOptions.md#parseoptions_with_bom_policy)

### parseoptions_with_leap_second_policy

```rust
pub const fn with_leap_second_policy(mut self, policy: LeapSecondPolicy) -> Self
```

* **引数：** `policy: LeapSecondPolicy` — RFC 3339 閏秒（秒 `60`）の処理方針
* **戻り値：** `leap_second_policy` フィールドを更新した新しい `ParseOptions`
* **エラー / 境界挙動：** 失敗しません。`LeapSecondPolicy::Reject` 設定時、秒 `60` を含む時刻・日時リテラルは `TomlErrorKind::InvalidDateTime` となります。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/ParseOptions.md#parseoptions_with_leap_second_policy)

### parseoptions_with_quota

```rust
pub const fn with_quota(mut self, quota: TomlQuota) -> Self
```

* **引数：** `quota: TomlQuota` — 適用する安全上限設定
* **戻り値：** `quota` フィールドを更新した新しい `ParseOptions`
* **エラー / 境界挙動：** 失敗しません。パース時またはストリーム読み込み時に指定クォータを超過すると `TomlErrorKind::QuotaExceeded` が返されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/ParseOptions.md#parseoptions_with_quota)
