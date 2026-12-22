[仕様トップ](../../index.md) > [System.Text.Yaml](../index.md) > YamlQuota ｜ [この型のコード例一覧へ](../../../examples/System.Text.Yaml/types/YamlQuota.md)

# YamlQuota

`YamlQuota` は、過大な入力データ・極端に深いネスト構造・Billion Laughs（多段エイリアス増幅）・過大なドキュメント数やスカラー長によるスタックオーバーフローおよびメモリ枯渇を防ぐための安全上限設定を保持する値型です。

* **名前空間：** `dotrs::System::Text::Yaml`
* **対応する .NET 11 型：** なし（`dotrs` 独自型）
* **必要な Cargo Feature：** `yaml`（`dotrs::prelude` 非収録のため明示 `use` が必要）

> [!NOTE]
> `.NET 11` に YAML クォータ設定の標準型はありません。`dotrs` の YAML パーサは非再帰実装と `YamlQuota` の 6 種上限によって DoS 耐性を確保します。
>
> * **`max_input_bytes` の事前遮断：** `read_from_with_options` / `read_all_from_with_options` 等のストリーム読み込み関数は、4,096 バイト単位で `checked_add` しながら読み取りバイト数を監視し、上限を超過した瞬間に読み込みを打ち切って `YamlErrorKind::QuotaExceeded` を返します。また読み込み長が 2〜4 バイトに達した時点および読み込み完了時に UTF-16 / UTF-32 BOM を検査し、`YamlErrorKind::UnexpectedBom` で拒否します。
> * **`max_alias_expansions` による Billion Laughs 遮断：** エイリアス参照および `<<` マージ展開で複製される累計ノード数をメモリ確保前に検証し、指数的増幅を即時 `YamlErrorKind::QuotaExceeded` で遮断します。
> * **`max_depth` の共通適用：** Block / Flow の双方でネスト深度を非再帰的に検証し、200 階層以上の深い入れ子でもスタックオーバーフローを起こさず `YamlErrorKind::QuotaExceeded` で遮断します。
> * 全定数・生成・設定メソッドが `const` / `const fn` のため、コンパイル時に設定を確定できます。

## 定数一覧

| 定数 | 型 | 値 | 説明 |
| :--- | :--- | :--- | :--- |
| `DEFAULT_MAX_INPUT_BYTES` | `usize` | `16 * 1024 * 1024`（`16_777_216` / 16 MiB） | 既定の最大入力バイト数 |
| `DEFAULT_MAX_DEPTH` | `usize` | `128` | 既定の最大ネスト深度 |
| `DEFAULT_MAX_NODES` | `usize` | `200_000` | 既定の総ノード数上限 |
| `DEFAULT_MAX_ALIAS_EXPANSIONS` | `usize` | `50_000` | 既定のエイリアス・マージ展開累計ノード数上限 |
| `DEFAULT_MAX_DOCUMENTS` | `usize` | `1_024` | 既定のマルチドキュメントストリーム最大文書数 |
| `DEFAULT_MAX_SCALAR_BYTES` | `usize` | `8 * 1024 * 1024`（`8_388_608` / 8 MiB） | 既定の単一スカラー値最大バイト長 |

## 構造体フィールド一覧

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `max_input_bytes` | `usize` | `YamlQuota::DEFAULT_MAX_INPUT_BYTES`（16 MiB） | 許可する最大入力バイト数 |
| `max_depth` | `usize` | `YamlQuota::DEFAULT_MAX_DEPTH`（`128`） | 許可する最大ネスト深度 |
| `max_nodes` | `usize` | `YamlQuota::DEFAULT_MAX_NODES`（`200_000`） | 許可する総ノード数 |
| `max_alias_expansions` | `usize` | `YamlQuota::DEFAULT_MAX_ALIAS_EXPANSIONS`（`50_000`） | エイリアス・マージ展開で複製される累計ノード数上限 |
| `max_documents` | `usize` | `YamlQuota::DEFAULT_MAX_DOCUMENTS`（`1_024`） | マルチドキュメントストリームの最大文書数 |
| `max_scalar_bytes` | `usize` | `YamlQuota::DEFAULT_MAX_SCALAR_BYTES`（8 MiB） | 単一スカラー値の最大バイト長 |

## 実装トレイト一覧

* `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`（`#[derive]`）
* `Default`（`Self::new()` を返却）

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new()` | なし（独自） | `Self` | 既定値で新しい `YamlQuota` を生成（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlQuota.md#new) |
| `with_max_input_bytes(self, max_input_bytes)` | なし（独自） | `Self` | 最大入力バイト数を設定（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlQuota.md#with_max_input_bytes) |
| `with_max_depth(self, max_depth)` | なし（独自） | `Self` | 最大ネスト深度を設定（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlQuota.md#with_max_depth) |
| `with_max_nodes(self, max_nodes)` | なし（独自） | `Self` | 総ノード数上限を設定（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlQuota.md#with_max_nodes) |
| `with_max_alias_expansions(self, max_alias_expansions)` | なし（独自） | `Self` | エイリアス展開累計ノード数上限を設定（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlQuota.md#with_max_alias_expansions) |
| `with_max_documents(self, max_documents)` | なし（独自） | `Self` | 最大ドキュメント数を設定（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlQuota.md#with_max_documents) |
| `with_max_scalar_bytes(self, max_scalar_bytes)` | なし（独自） | `Self` | 単一スカラー最大バイト数を設定（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlQuota.md#with_max_scalar_bytes) |

## メソッド詳細

### new

```rust
pub const fn new() -> Self
```

* **引数：** なし
* **戻り値：** 6 つのフィールドをそれぞれ `DEFAULT_MAX_INPUT_BYTES`、`DEFAULT_MAX_DEPTH`、`DEFAULT_MAX_NODES`、`DEFAULT_MAX_ALIAS_EXPANSIONS`、`DEFAULT_MAX_DOCUMENTS`、`DEFAULT_MAX_SCALAR_BYTES` で初期化した `YamlQuota`
* **エラー / 境界挙動：** 失敗しません。`YamlQuota::default()` と同一であり、`const` 文脈で呼び出せます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlQuota.md#new)

### with_max_input_bytes

```rust
pub const fn with_max_input_bytes(mut self, max_input_bytes: usize) -> Self
```

* **引数：** `max_input_bytes: usize` — 許可する最大入力バイト数
* **戻り値：** `max_input_bytes` フィールドを更新した新しい `YamlQuota`
* **エラー / 境界挙動：** 失敗しません。入力文字列長または `Read` ストリームから読み込んだ累計バイト数が上限を超えると、`YamlErrorKind::QuotaExceeded` が返されます。ストリーム読み込みでは 4,096 バイト単位の読み取りごとに `checked_add` で判定され、無限ストリームに対しても即時停止します。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlQuota.md#with_max_input_bytes)

### with_max_depth

```rust
pub const fn with_max_depth(mut self, max_depth: usize) -> Self
```

* **引数：** `max_depth: usize` — 許可する最大ネスト深度
* **戻り値：** `max_depth` フィールドを更新した新しい `YamlQuota`
* **エラー / 境界挙動：** 失敗しません。Block / Flow のネスト深度が上限を超えると、`YamlErrorKind::QuotaExceeded` が返されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlQuota.md#with_max_depth)

### with_max_nodes

```rust
pub const fn with_max_nodes(mut self, max_nodes: usize) -> Self
```

* **引数：** `max_nodes: usize` — 許可する総ノード数
* **戻り値：** `max_nodes` フィールドを更新した新しい `YamlQuota`
* **エラー / 境界挙動：** 失敗しません。ドキュメント内の総ノード数が上限を超えると、`YamlErrorKind::QuotaExceeded` が返されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlQuota.md#with_max_nodes)

### with_max_alias_expansions

```rust
pub const fn with_max_alias_expansions(mut self, max_alias_expansions: usize) -> Self
```

* **引数：** `max_alias_expansions: usize` — エイリアス・マージ展開で複製される累計ノード数上限
* **戻り値：** `max_alias_expansions` フィールドを更新した新しい `YamlQuota`
* **エラー / 境界挙動：** 失敗しません。エイリアス参照やマージキー `<<` 展開による累計複製ノード数が上限を超過すると、メモリ確保前に `YamlErrorKind::QuotaExceeded` で即時遮断されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlQuota.md#with_max_alias_expansions)

### with_max_documents

```rust
pub const fn with_max_documents(mut self, max_documents: usize) -> Self
```

* **引数：** `max_documents: usize` — マルチドキュメントストリームの最大文書数
* **戻り値：** `max_documents` フィールドを更新した新しい `YamlQuota`
* **エラー / 境界挙動：** 失敗しません。`parse_all_with_options` 等でストリーム内の文書数が上限に到達した後に次の文書を検出すると、`YamlErrorKind::QuotaExceeded` が返されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlQuota.md#with_max_documents)

### with_max_scalar_bytes

```rust
pub const fn with_max_scalar_bytes(mut self, max_scalar_bytes: usize) -> Self
```

* **引数：** `max_scalar_bytes: usize` — 単一スカラー値の最大バイト長
* **戻り値：** `max_scalar_bytes` フィールドを更新した新しい `YamlQuota`
* **エラー / 境界挙動：** 失敗しません。単一スカラーのバイト長が上限を超えると、`YamlErrorKind::QuotaExceeded` が返されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlQuota.md#with_max_scalar_bytes)
