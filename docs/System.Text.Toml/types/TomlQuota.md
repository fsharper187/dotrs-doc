[仕様トップ](../../index.md) > [System.Text.Toml](../index.md) > TomlQuota ｜ [この型のコード例一覧へ](../../../examples/System.Text.Toml/types/TomlQuota.md)

# TomlQuota

`TomlQuota` は、過大な入力データや極端に深いネスト構造によるスタックオーバーフロー・メモリ枯渇を防ぐための安全上限設定を保持する値型です。

* **名前空間：** `dotrs::System::Text::Toml`
* **対応する .NET 11 型：** なし（`dotrs` 独自型）
* **必要な Cargo Feature：** `toml`（`dotrs::prelude` 非収録のため明示 `use` が必要）

> [!NOTE]
> `.NET 11` に TOML クォータ設定の標準型はありません。`dotrs` の TOML パーサは非再帰実装と `TomlQuota` の二段構えで DoS 耐性を確保します。
>
> * **`max_bytes` の事前遮断：** `read_*_from_reader_with` 等のストリーム読み込み関数では、4,096 バイト単位で `checked_add` しながら読み取り量を監視し、上限を超えた瞬間に読み込みを打ち切って `TomlErrorKind::QuotaExceeded` を返します（無限ストリームに対しても即座に停止します）。
> * **`max_depth` の共通適用：** テーブル見出し階層・ドットキー階層・配列ネスト・インラインテーブルネストのすべてに共通で適用されます。
> * **`max_array_len` の共通適用：** 通常の配列 `[...]` およびテーブル配列 `[[...]]` の双方に適用されます。
> * 全定数・生成・設定メソッドが `const` / `const fn` のため、コンパイル時に設定を確定できます。

## 定数一覧

| 定数 | 型 | 値 | 説明 |
| :--- | :--- | :--- | :--- |
| `DEFAULT_MAX_BYTES` | `usize` | `16 * 1024 * 1024`（`16_777_216` / 16 MiB） | 既定の最大入力バイト数 |
| `DEFAULT_MAX_DEPTH` | `usize` | `128` | 既定の最大ネスト深度 |
| `DEFAULT_MAX_KEYS` | `usize` | `65_536` | 既定の最大キー定義数 |
| `DEFAULT_MAX_ARRAY_LEN` | `usize` | `65_536` | 既定の最大配列・テーブル配列要素数 |

## 構造体フィールド一覧

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `max_bytes` | `usize` | `TomlQuota::DEFAULT_MAX_BYTES`（16 MiB） | 許可する最大入力バイト数 |
| `max_depth` | `usize` | `TomlQuota::DEFAULT_MAX_DEPTH`（`128`） | 許可する最大ネスト深度（ヘッダ階層・ドットキー・配列・インラインテーブル共通） |
| `max_keys` | `usize` | `TomlQuota::DEFAULT_MAX_KEYS`（`65_536`） | 許可する最大キー定義数 |
| `max_array_len` | `usize` | `TomlQuota::DEFAULT_MAX_ARRAY_LEN`（`65_536`） | 単一配列およびテーブル配列の最大要素数 |

## 実装トレイト一覧

* `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`（`#[derive]`）
* `Default`（`Self::new()` を返却）

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new()` | なし（独自） | `Self` | 既定値で新しい `TomlQuota` を生成（`const fn`） | [例](../../../examples/System.Text.Toml/types/TomlQuota.md#new) |
| `with_max_bytes(self, max_bytes)` | なし（独自） | `Self` | 最大入力バイト数を設定（`const fn`） | [例](../../../examples/System.Text.Toml/types/TomlQuota.md#with_max_bytes) |
| `with_max_depth(self, max_depth)` | なし（独自） | `Self` | 最大ネスト深度を設定（`const fn`） | [例](../../../examples/System.Text.Toml/types/TomlQuota.md#with_max_depth) |
| `with_max_keys(self, max_keys)` | なし（独自） | `Self` | 最大キー数を設定（`const fn`） | [例](../../../examples/System.Text.Toml/types/TomlQuota.md#with_max_keys) |
| `with_max_array_len(self, max_array_len)` | なし（独自） | `Self` | 最大配列要素数を設定（`const fn`） | [例](../../../examples/System.Text.Toml/types/TomlQuota.md#with_max_array_len) |

## メソッド詳細

### new

```rust
pub const fn new() -> Self
```

* **引数：** なし
* **戻り値：** 4 つのフィールドをそれぞれ `DEFAULT_MAX_BYTES`、`DEFAULT_MAX_DEPTH`、`DEFAULT_MAX_KEYS`、`DEFAULT_MAX_ARRAY_LEN` で初期化した `TomlQuota`
* **エラー / 境界挙動：** 失敗しません。`TomlQuota::default()` と同一であり、`const` 文脈で呼び出せます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlQuota.md#new)

### with_max_bytes

```rust
pub const fn with_max_bytes(mut self, max_bytes: usize) -> Self
```

* **引数：** `max_bytes: usize` — 許可する最大入力バイト数
* **戻り値：** `max_bytes` フィールドを更新した新しい `TomlQuota`
* **エラー / 境界挙動：** 失敗しません。入力文字列やストリーム読み取りバイト数が `max_bytes` を超過すると、`TomlErrorKind::QuotaExceeded` が返されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlQuota.md#with_max_bytes)

### with_max_depth

```rust
pub const fn with_max_depth(mut self, max_depth: usize) -> Self
```

* **引数：** `max_depth: usize` — 許可する最大ネスト深度
* **戻り値：** `max_depth` フィールドを更新した新しい `TomlQuota`
* **エラー / 境界挙動：** 失敗しません。ヘッダ階層・ドットキー・配列・インラインテーブルのネスト深度が上限を超えると、`TomlErrorKind::QuotaExceeded` が返されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlQuota.md#with_max_depth)

### with_max_keys

```rust
pub const fn with_max_keys(mut self, max_keys: usize) -> Self
```

* **引数：** `max_keys: usize` — 許可する最大キー定義数
* **戻り値：** `max_keys` フィールドを更新した新しい `TomlQuota`
* **エラー / 境界挙動：** 失敗しません。入力ドキュメント内のキー定義数が上限を超えると、`TomlErrorKind::QuotaExceeded` が返されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlQuota.md#with_max_keys)

### with_max_array_len

```rust
pub const fn with_max_array_len(mut self, max_array_len: usize) -> Self
```

* **引数：** `max_array_len: usize` — 単一配列およびテーブル配列の最大要素数
* **戻り値：** `max_array_len` フィールドを更新した新しい `TomlQuota`
* **エラー / 境界挙動：** 失敗しません。配列またはテーブル配列の要素数が上限を超えると、`TomlErrorKind::QuotaExceeded` が返されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlQuota.md#with_max_array_len)
