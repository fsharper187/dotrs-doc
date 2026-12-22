[仕様トップ](../../index.md) > [System.Text.Toml](../index.md) > TomlError ｜ [この型のコード例一覧へ](../../../examples/System.Text.Toml/types/TomlError.md)

# TomlError / TomlErrorKind / TomlResult

`TomlError` は、エラー種別・位置情報（1 始まりの行・列および 0 始まりバイトオフセット）・ドットキーパス・元の `IoErrorKind`・日本語詳細メッセージを保持する TOML 共通エラー型です。本ページでは `TomlErrorKind` 列挙型と `TomlResult<T>` 型エイリアスもあわせて定義します。

* **名前空間：** `dotrs::System::Text::Toml`
* **対応する .NET 11 型：** なし（`dotrs` 独自型）
* **必要な Cargo Feature：** `toml`（`dotrs::prelude` 非収録のため明示 `use` が必要）

> [!NOTE]
> `.NET 11` に TOML 専用の例外・エラー型は存在しません。`dotrs` は例外ではなく `TomlResult<T>`（`Result<T, TomlError>`）による Panic-Free エラー伝播を採用しています。
>
> * **`Display` 出力形式：** `TOML {kind.as_jp()}:` に続いて、`line` と `column` の双方が `Some` の場合のみ ` ({line}行目 {col}列目)`、`key_path` が `Some(path)` の場合に ` [パス: {path}]`、末尾に ` {message}` を出力します（`byte_offset` は表示文字列には含めず、`byte_offset()` メソッドで取得します）。
> * **`IoError` 双方向変換：** `From<IoError> for TomlError` および `From<TomlError> for IoError` の双方を実装しており、`?` 演算子で I/O 層と相互運用できます。`TomlError` → `IoError` 変換では、`IoError` が静的メッセージ（`&'static str`）を要求するため、動的 `message` ではなく `TomlErrorKind` ごとの固定日本語メッセージが格納されます。

## 収録型一覧

| 型名 | 種別 | 概要 |
| :--- | :--- | :--- |
| `TomlError` | 構造体 | 位置情報・キーパス・日本語メッセージを備えた TOML エラー（全フィールド非公開・13 メソッド） |
| `TomlErrorKind` | 列挙型 | TOML 処理におけるエラー種別（20 バリアント・1 `const fn`） |
| `TomlResult<T>` | 型エイリアス | `pub type TomlResult<T> = Result<T, TomlError>;` |

---

## TomlResult\<T\>

```rust
pub type TomlResult<T> = Result<T, TomlError>;
```

`TomlError` をエラー型とする名前空間共通の `Result` エイリアスです。

---

## TomlError

### 実装トレイト一覧（`TomlError`）

* `Clone`, `Debug`, `PartialEq`, `Eq`（`#[derive]`）
* `core::fmt::Display`（形式: `TOML {kind.as_jp()}:[ ({line}行目 {col}列目)][ [パス: {path}]] {message}`）
* `core::error::Error`
* `From<dotrs::System::IO::IoError>`
* `Into<dotrs::System::IO::IoError>`（`impl From<TomlError> for IoError`）

### `IoError` → `TomlError` 変換規則

| 元の `IoErrorKind` | 変換後の `TomlErrorKind` | `io_error_kind()` | `message()` |
| :--- | :--- | :--- | :--- |
| `IoErrorKind::InvalidUtf8` | `TomlErrorKind::InvalidUtf8` | `Some(IoErrorKind::InvalidUtf8)` | `err.message()` が `Some(m)` なら `m`、`None` なら `format!("{io_kind:?}")` |
| `IoErrorKind::UnexpectedEof` | `TomlErrorKind::UnexpectedEof` | `Some(IoErrorKind::UnexpectedEof)` | `err.message()` が `Some(m)` なら `m`、`None` なら `format!("{io_kind:?}")` |
| 上記以外 | `TomlErrorKind::Io` | `Some(元の IoErrorKind)` | `err.message()` が `Some(m)` なら `m`、`None` なら `format!("{io_kind:?}")` |

### `TomlError` → `IoError` 変換規則

`err.io_error_kind()` が `Some(k)` の場合は `k` をそのまま `IoErrorKind` として使用します。`None` の場合は以下の対応で決定されます。

| `TomlErrorKind` | 変換後の `IoErrorKind`（`io_kind` が `None` の場合） | 固定日本語メッセージ |
| :--- | :--- | :--- |
| `SyntaxError` | `IoErrorKind::InvalidData` | `"TOML 構文エラーが発生しました"` |
| `UnexpectedEof` | `IoErrorKind::UnexpectedEof` | `"TOML 入力が予期せず終了しました"` |
| `UnexpectedBom` | `IoErrorKind::InvalidData` | `"TOML 入力先頭に不正な BOM が含まれています"` |
| `InvalidControlChar` | `IoErrorKind::InvalidData` | `"TOML 入力に禁止制御文字が含まれています"` |
| `InvalidEscape` | `IoErrorKind::InvalidData` | `"TOML 文字列のエスケープが不正です"` |
| `InvalidNumber` | `IoErrorKind::InvalidData` | `"TOML 数値リテラルが不正です"` |
| `NumberOverflow` | `IoErrorKind::InvalidData` | `"TOML 整数値が i64 の範囲を超えました"` |
| `InvalidDateTime` | `IoErrorKind::InvalidData` | `"TOML 日時リテラルが不正です"` |
| `DuplicateKey` | `IoErrorKind::InvalidData` | `"TOML キーが重複定義されています"` |
| `TableRedefinition` | `IoErrorKind::InvalidData` | `"TOML テーブルが不正に再定義されています"` |
| `InlineTableFrozen` | `IoErrorKind::InvalidData` | `"インラインテーブルは変更できません"` |
| `KeyConflict` | `IoErrorKind::InvalidData` | `"TOML キーの種別が衝突しています"` |
| `InvalidPath` | `IoErrorKind::InvalidInput` | `"TOML ドットパスの構文が不正です"` |
| `KeyNotFound` | `IoErrorKind::NotFound` | `"指定された TOML キーが見つかりません"` |
| `UnknownKey` | `IoErrorKind::InvalidData` | `"未知の TOML キーが含まれています"` |
| `TypeMismatch` | `IoErrorKind::InvalidData` | `"TOML 値の型が一致しません"` |
| `ValueOutOfRange` | `IoErrorKind::InvalidInput` | `"TOML 値が許可範囲外です"` |
| `QuotaExceeded` | `IoErrorKind::InvalidData` | `"TOML 入力または構造がクォータ上限を超過しました"` |
| `InvalidUtf8` | `IoErrorKind::InvalidUtf8` | `"TOML 入力が有効な UTF-8 ではありません"` |
| `Io` | `IoErrorKind::InvalidData` | `"TOML 入出力エラーが発生しました"` |

### メソッド一覧（`TomlError`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new(kind, message)` | なし（独自） | `Self` | 種別とメッセージからエラーを生成 | [例](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_new) |
| `with_position(self, line, column, byte_offset)` | なし（独自） | `Self` | 1 始まりの行・列と 0 始まりバイト位置を付与 | [例](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_with_position) |
| `with_key_path(self, key_path)` | なし（独自） | `Self` | 対象ドットキーパスを付与 | [例](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_with_key_path) |
| `prepend_key_segment(self, segment)` | なし（独自） | `Self` | 親キーセグメントを先頭へ連結（必要時クォート） | [例](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_prepend_key_segment) |
| `with_position_if_absent(self, line, column, byte_offset)` | なし（独自） | `Self` | 位置情報が未設定の場合のみ設定 | [例](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_with_position_if_absent) |
| `with_io_kind(self, io_kind)` | なし（独自） | `Self` | 元の `IoErrorKind` を付与 | [例](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_with_io_kind) |
| `kind(&self)` | なし（独自） | `TomlErrorKind` | エラー種別を返す（`const fn`） | [例](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_kind) |
| `message(&self)` | なし（独自） | `&str` | 日本語の詳細メッセージを返す | [例](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_message) |
| `line(&self)` | なし（独自） | `Option<usize>` | 1 始まりの発生行番号を返す（`const fn`） | [例](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_line) |
| `column(&self)` | なし（独自） | `Option<usize>` | 1 始まりの発生列番号を返す（`const fn`） | [例](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_column) |
| `byte_offset(&self)` | なし（独自） | `Option<usize>` | 0 始まりのバイトオフセットを返す（`const fn`） | [例](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_byte_offset) |
| `key_path(&self)` | なし（独自） | `Option<&str>` | 関連するドットキーパスを返す | [例](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_key_path) |
| `io_error_kind(&self)` | なし（独自） | `Option<IoErrorKind>` | I/O 起因時の元 `IoErrorKind` を返す（`const fn`） | [例](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_io_error_kind) |

---

## TomlErrorKind

TOML 処理におけるエラー種別を表す列挙型です。

* **実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`

### バリアント一覧（`TomlErrorKind`・全 20 種）

| バリアント | `as_jp()` の戻り値 | 主な発生場面 |
| :--- | :--- | :--- |
| `SyntaxError` | `"構文エラー"` | `=` 欠落、不正なテーブル見出し、余分なトークン等の構文違反 |
| `UnexpectedEof` | `"予期しない入力終端"` | 文字列・配列・テーブル等が閉じずに EOF へ到達、または I/O での `UnexpectedEof` |
| `UnexpectedBom` | `"不正な先頭 BOM"` | `BomPolicy::Reject` 設定時に先頭 UTF-8 BOM を検出 |
| `InvalidControlChar` | `"禁止制御文字"` | 文字列やコメント等に許可されない制御文字が出現 |
| `InvalidEscape` | `"不正なエスケープシーケンス"` | 未定義エスケープ、桁不足 Unicode エスケープ、サロゲート指定 |
| `InvalidNumber` | `"不正な数値リテラル"` | 先頭ゼロ・不正な基数接頭辞・アンダースコア位置違反等 |
| `NumberOverflow` | `"数値オーバーフロー"` | 整数リテラルが `i64` の表現範囲を超過 |
| `InvalidDateTime` | `"不正な日時リテラル"` | 実在しない暦日・範囲外時刻・`LeapSecondPolicy::Reject` 時の秒 `60` |
| `DuplicateKey` | `"キーの重複定義"` | 同一テーブル内での重複キー定義 |
| `TableRedefinition` | `"テーブルの再定義"` | 明示テーブルの再定義や不整合な見出し再指定 |
| `InlineTableFrozen` | `"インラインテーブルは変更不可"` | 確定済みインラインテーブルへの追記・変更試行 |
| `KeyConflict` | `"キー種別の衝突"` | スカラーキーをテーブルとして辿る等、キー種別の衝突 |
| `InvalidPath` | `"不正なドットパス"` | 空パス・末尾ドット・未閉鎖クォート等の不正ドットパス |
| `KeyNotFound` | `"キーが見つかりません"` | 必須キーや `try_get` 対象キーの不在 |
| `UnknownKey` | `"未知のキー"` | `TomlTableDecoder::finish_strict` 等で未処理の未知キーを検出 |
| `TypeMismatch` | `"型の不一致"` | 期待型と異なる `TomlValue` 種別が与えられた場合 |
| `ValueOutOfRange` | `"値が範囲外です"` | 整数幅・`DateOnly` 年範囲・`TimeOnly` 閏秒等への変換時の範囲外 |
| `QuotaExceeded` | `"上限クォータ超過"` | `TomlQuota` または `SerializeOptions::max_depth` の上限超過 |
| `InvalidUtf8` | `"不正な UTF-8 バイト列"` | 入力バイト列・ストリームが有効な UTF-8 でない場合 |
| `Io` | `"入出力エラー"` | ファイル・ストリーム I/O 失敗（`InvalidUtf8` / `UnexpectedEof` 以外） |

### メソッド一覧（`TomlErrorKind`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `as_jp(self)` | なし（独自） | `&'static str` | 種別に対応する日本語表示名を返す（`const fn`） | [例](../../../examples/System.Text.Toml/types/TomlError.md#tomlerrorkind_as_jp) |

---

## メソッド詳細

### tomlerror_new

```rust
pub fn new(kind: TomlErrorKind, message: impl Into<String>) -> Self
```

* **引数：**
  * `kind: TomlErrorKind` — エラー種別
  * `message: impl Into<String>` — 日本語の詳細メッセージ
* **戻り値：** 位置情報・`key_path`・`io_kind` がすべて `None` の新しい `TomlError`
* **エラー / 境界挙動：** 失敗しません。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_new)

### tomlerror_with_position

```rust
pub fn with_position(mut self, line: usize, column: usize, byte_offset: usize) -> Self
```

* **引数：**
  * `line: usize` — 1 始まりの発生行番号
  * `column: usize` — 1 始まりの発生列番号
  * `byte_offset: usize` — 0 始まりのバイトオフセット
* **戻り値：** 位置情報を上書き設定した `TomlError`
* **エラー / 境界挙動：** 失敗しません。既に位置情報が設定済みであっても新しい値で上書きします。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_with_position)

### tomlerror_with_key_path

```rust
pub fn with_key_path(mut self, key_path: impl Into<String>) -> Self
```

* **引数：** `key_path: impl Into<String>` — エラー発生対象を表すドットキーパス文字列
* **戻り値：** `key_path` を設定した `TomlError`
* **エラー / 境界挙動：** 失敗しません。既存の `key_path` は上書きされます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_with_key_path)

### tomlerror_prepend_key_segment

```rust
pub fn prepend_key_segment(mut self, segment: &str) -> Self
```

* **引数：** `segment: &str` — 先頭へ連結する親キーセグメント
* **戻り値：** `segment` を TOML キー表記へ整形して先頭へ連結した `TomlError`
* **エラー / 境界挙動：** 失敗しません。`segment` が裸キー（非空の ASCII 英数字・`_`・`-` のみ）ならそのまま、空白やドット等の特殊文字を含む場合は基本文字列（`"..."`）へクォート・エスケープされます。既存の `key_path` が空でない `Some(existing)` なら `"{formatted}.{existing}"`、`None` または空文字列なら `formatted` に設定されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_prepend_key_segment)

### tomlerror_with_position_if_absent

```rust
pub fn with_position_if_absent(
    mut self,
    line: usize,
    column: usize,
    byte_offset: usize,
) -> Self
```

* **引数：**
  * `line: usize` — 1 始まりの発生行番号
  * `column: usize` — 1 始まりの発生列番号
  * `byte_offset: usize` — 0 始まりのバイトオフセット
* **戻り値：** `self.line` が `None` の場合にのみ 3 つの位置情報を設定した `TomlError`
* **エラー / 境界挙動：** 失敗しません。既に `self.line` が `Some(_)` の場合は既存の位置情報を保持します。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_with_position_if_absent)

### tomlerror_with_io_kind

```rust
pub fn with_io_kind(mut self, io_kind: IoErrorKind) -> Self
```

* **引数：** `io_kind: IoErrorKind` — 元の `dotrs::System::IO::IoErrorKind`
* **戻り値：** `io_kind` を付与した `TomlError`
* **エラー / 境界挙動：** 失敗しません。後から `IoError::from(err)` で戻す際は、ここで設定した `io_kind` が優先して復元されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_with_io_kind)

### tomlerror_kind

```rust
pub const fn kind(&self) -> TomlErrorKind
```

* **引数：** `&self`
* **戻り値：** エラー種別（`TomlErrorKind`）
* **エラー / 境界挙動：** 失敗しません。`const fn` です。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_kind)

### tomlerror_message

```rust
pub fn message(&self) -> &str
```

* **引数：** `&self`
* **戻り値：** 保持している日本語の詳細メッセージスライス（`&str`）
* **エラー / 境界挙動：** 失敗しません。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_message)

### tomlerror_line

```rust
pub const fn line(&self) -> Option<usize>
```

* **引数：** `&self`
* **戻り値：** 1 始まりの発生行番号。未設定時は `None`
* **エラー / 境界挙動：** 失敗しません。`const fn` です。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_line)

### tomlerror_column

```rust
pub const fn column(&self) -> Option<usize>
```

* **引数：** `&self`
* **戻り値：** 1 始まりの発生列番号。未設定時は `None`
* **エラー / 境界挙動：** 失敗しません。`const fn` です。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_column)

### tomlerror_byte_offset

```rust
pub const fn byte_offset(&self) -> Option<usize>
```

* **引数：** `&self`
* **戻り値：** 0 始まりのバイトオフセット。未設定時は `None`
* **エラー / 境界挙動：** 失敗しません。`const fn` です。`Display` 出力には含まれないため、バイト位置が必要な場合は本メソッドを参照してください。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_byte_offset)

### tomlerror_key_path

```rust
pub fn key_path(&self) -> Option<&str>
```

* **引数：** `&self`
* **戻り値：** 関連するドットキーパスのスライス。未設定時は `None`
* **エラー / 境界挙動：** 失敗しません。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_key_path)

### tomlerror_io_error_kind

```rust
pub const fn io_error_kind(&self) -> Option<IoErrorKind>
```

* **引数：** `&self`
* **戻り値：** I/O 起因の場合の元 `IoErrorKind`。未設定時は `None`
* **エラー / 境界挙動：** 失敗しません。`const fn` です。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlError.md#tomlerror_io_error_kind)

### tomlerrorkind_as_jp

```rust
pub const fn as_jp(self) -> &'static str
```

* **引数：** `self: TomlErrorKind` — 対象のエラー種別
* **戻り値：** 種別に対応する日本語表示名（上表「バリアント一覧」の値を返却）
* **エラー / 境界挙動：** 失敗しません。`const fn` のため定数式で利用できます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Toml/types/TomlError.md#tomlerrorkind_as_jp)
