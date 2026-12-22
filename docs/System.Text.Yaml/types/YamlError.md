[仕様トップ](../../index.md) > [System.Text.Yaml](../index.md) > YamlError ｜ [この型のコード例一覧へ](../../../examples/System.Text.Yaml/types/YamlError.md)

# YamlError / YamlErrorKind / YamlResult

`YamlError` は、エラー種別・位置情報（1 始まりの行・列および 0 始まりバイトオフセット）・関連キーパス・元の `IoErrorKind`・日本語詳細メッセージを保持する YAML 共通エラー型です。本ページでは `YamlErrorKind` 列挙型（26 バリアント）と `YamlResult<T>` 型エイリアスもあわせて定義します。

* **名前空間：** `dotrs::System::Text::Yaml`
* **対応する .NET 11 型：** なし（`dotrs` 独自型）
* **必要な Cargo Feature：** `yaml`（`dotrs::prelude` 非収録のため明示 `use` が必要）

> [!NOTE]
> `.NET 11` に YAML 専用の例外・エラー型は存在しません。`dotrs` は例外ではなく `YamlResult<T>`（`Result<T, YamlError>`）による Panic-Free エラー伝播を採用しています。
>
> * **`Display` 出力形式：** `YAML {kind.as_jp()}:` に続いて、`line` と `column` の双方が `Some` の場合のみ ` ({line}行目 {col}列目)`、`key_path` が `Some(path)` の場合に ` [パス: {path}]`、末尾に ` {message}` を出力します（`byte_offset` は表示文字列には含めず、`byte_offset()` メソッドで取得します）。
> * **`IoError` 双方向変換：** `From<IoError> for YamlError` および `From<YamlError> for IoError` の双方を実装しており、`?` 演算子で I/O 層と相互運用できます。`YamlError` → `IoError` 変換では、`IoError` が静的メッセージ（`&'static str`）を要求するため、動的 `message` ではなく `YamlErrorKind` ごとの固定日本語メッセージが格納されます。

## 収録型一覧

| 型名 | 種別 | 概要 |
| :--- | :--- | :--- |
| `YamlError` | 構造体 | 位置情報・キーパス・日本語メッセージを備えた YAML エラー（全フィールド非公開・13 メソッド） |
| `YamlErrorKind` | 列挙型 | YAML 処理におけるエラー種別（26 バリアント・1 `const fn`） |
| `YamlResult<T>` | 型エイリアス | `pub type YamlResult<T> = Result<T, YamlError>;` |

---

## YamlResult\<T\>

```rust
pub type YamlResult<T> = Result<T, YamlError>;
```

`YamlError` をエラー型とする名前空間共通の `Result` エイリアスです。

---

## YamlError

### 実装トレイト一覧（`YamlError`）

* `Clone`, `Debug`, `PartialEq`, `Eq`（`#[derive]`）
* `core::fmt::Display`（形式: `YAML {kind.as_jp()}:[ ({line}行目 {col}列目)][ [パス: {path}]] {message}`）
* `core::error::Error`
* `From<dotrs::System::IO::IoError>`
* `Into<dotrs::System::IO::IoError>`（`impl From<YamlError> for IoError`）

### `IoError` → `YamlError` 変換規則

| 元の `IoErrorKind` | 変換後の `YamlErrorKind` | `io_error_kind()` | `message()` |
| :--- | :--- | :--- | :--- |
| `IoErrorKind::InvalidUtf8` | `YamlErrorKind::InvalidUtf8` | `Some(IoErrorKind::InvalidUtf8)` | `err.message()` が `Some(m)` なら `m`、`None` なら `format!("{io_kind:?}")` |
| `IoErrorKind::UnexpectedEof` | `YamlErrorKind::UnexpectedEof` | `Some(IoErrorKind::UnexpectedEof)` | `err.message()` が `Some(m)` なら `m`、`None` なら `format!("{io_kind:?}")` |
| 上記以外 | `YamlErrorKind::Io` | `Some(元の IoErrorKind)` | `err.message()` が `Some(m)` なら `m`、`None` なら `format!("{io_kind:?}")` |

### `YamlError` → `IoError` 変換規則

`err.io_error_kind()` が `Some(k)` の場合は `k` をそのまま `IoErrorKind` として使用します。`None` の場合は以下の対応表で決定されます。

| `YamlErrorKind` | 変換後の `IoErrorKind`（`io_kind` が `None` の場合） | 固定日本語メッセージ |
| :--- | :--- | :--- |
| `SyntaxError` | `IoErrorKind::InvalidData` | `"YAML 構文エラーが発生しました"` |
| `UnexpectedEof` | `IoErrorKind::UnexpectedEof` | `"YAML 入力が予期せず終了しました"` |
| `UnexpectedBom` | `IoErrorKind::InvalidData` | `"YAML 入力先頭に不正な BOM が含まれています"` |
| `InvalidControlChar` | `IoErrorKind::InvalidData` | `"YAML 入力に禁止制御文字または非文字が含まれています"` |
| `InvalidTabIndentation` | `IoErrorKind::InvalidData` | `"YAML の字下げ領域にタブ文字が含まれています"` |
| `InvalidIndentation` | `IoErrorKind::InvalidData` | `"YAML のインデントが不正です"` |
| `InvalidEscape` | `IoErrorKind::InvalidData` | `"YAML 文字列のエスケープが不正です"` |
| `InvalidDirective` | `IoErrorKind::InvalidData` | `"YAML ディレクティブが不正です"` |
| `InvalidTag` | `IoErrorKind::InvalidData` | `"YAML タグ表記が不正です"` |
| `UnknownTag` | `IoErrorKind::InvalidData` | `"未知の YAML カスタムタグが検出されました"` |
| `InvalidNumber` | `IoErrorKind::InvalidData` | `"YAML 数値リテラルが不正です"` |
| `NumberOutOfRange` | `IoErrorKind::InvalidData` | `"YAML 数値が表現範囲を超過しました"` |
| `InvalidDateTime` | `IoErrorKind::InvalidData` | `"YAML 日時リテラルが不正です"` |
| `MultipleDocuments` | `IoErrorKind::InvalidData` | `"単一文書 API に複数 YAML ドキュメントが渡されました"` |
| `DuplicateKey` | `IoErrorKind::InvalidData` | `"YAML マッピング内でキーが重複定義されています"` |
| `InvalidMergeValue` | `IoErrorKind::InvalidData` | `"YAML マージキー << の値が不正です"` |
| `UndefinedAlias` | `IoErrorKind::InvalidData` | `"未定義の YAML エイリアスが参照されました"` |
| `CyclicAlias` | `IoErrorKind::InvalidData` | `"YAML エイリアスに循環参照が検出されました"` |
| `InvalidPath` | `IoErrorKind::InvalidInput` | `"YAML 探索パスの構文が不正です"` |
| `KeyNotFound` | `IoErrorKind::NotFound` | `"指定された YAML キーまたは要素が見つかりません"` |
| `UnknownKey` | `IoErrorKind::InvalidData` | `"未知の YAML キーが含まれています"` |
| `TypeMismatch` | `IoErrorKind::InvalidData` | `"YAML 値の型が一致しません"` |
| `ValueOutOfRange` | `IoErrorKind::InvalidInput` | `"YAML 値が許可範囲外です"` |
| `QuotaExceeded` | `IoErrorKind::InvalidData` | `"YAML 入力または展開数がクォータ上限を超過しました"` |
| `InvalidUtf8` | `IoErrorKind::InvalidUtf8` | `"YAML 入力が有効な UTF-8 ではありません"` |
| `Io` | `IoErrorKind::InvalidData` | `"YAML 入出力エラーが発生しました"` |

### メソッド一覧（`YamlError`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new(kind, message)` | なし（独自） | `Self` | 種別とメッセージから新しいエラーを生成 | [例](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_new) |
| `with_position(self, line, column, byte_offset)` | なし（独自） | `Self` | 1 始まりの行・列と 0 始まりバイトオフセットを付与 | [例](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_with_position) |
| `with_position_if_absent(self, line, column, byte_offset)` | なし（独自） | `Self` | 位置情報が未設定の場合にのみ設定 | [例](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_with_position_if_absent) |
| `with_key_path(self, key_path)` | なし（独自） | `Self` | 関連するキーパスを付与 | [例](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_with_key_path) |
| `prepend_key_segment(self, segment)` | なし（独自） | `Self` | 親キーセグメントまたは添字を先頭へ連結（必要時クォート） | [例](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_prepend_key_segment) |
| `with_io_kind(self, io_kind)` | なし（独自） | `Self` | 元の `IoErrorKind` を付与 | [例](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_with_io_kind) |
| `kind(&self)` | なし（独自） | `YamlErrorKind` | エラー種別を返す（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_kind) |
| `message(&self)` | なし（独自） | `&str` | 日本語の詳細メッセージを返す | [例](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_message) |
| `line(&self)` | なし（独自） | `Option<usize>` | 1 始まりの発生行番号を返す（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_line) |
| `column(&self)` | なし（独自） | `Option<usize>` | 1 始まりの発生列番号を返す（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_column) |
| `byte_offset(&self)` | なし（独自） | `Option<usize>` | 0 始まりのバイトオフセットを返す（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_byte_offset) |
| `key_path(&self)` | なし（独自） | `Option<&str>` | 関連する探索キーパスを返す | [例](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_key_path) |
| `io_error_kind(&self)` | なし（独自） | `Option<IoErrorKind>` | I/O 起因の場合の元 `IoErrorKind` を返す（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_io_error_kind) |

---

## YamlErrorKind

YAML 処理におけるエラー種別を表す列挙型です。

* **実装トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`

### バリアント一覧（`YamlErrorKind`・全 26 種）

| バリアント | `as_jp()` の戻り値 | 主な発生場面 |
| :--- | :--- | :--- |
| `SyntaxError` | `"構文エラー"` | コロン欠落・不正トークン・`YamlSchema::Json` での未クォート文字列や `~` 等 |
| `UnexpectedEof` | `"予期しない入力終端"` | 文字列・Flow コレクション等の未閉鎖まま EOF 到達、または I/O での `UnexpectedEof` |
| `UnexpectedBom` | `"不正な先頭 BOM"` | `BomPolicy::Reject` 時の先頭 UTF-8 BOM、または常時拒否対象の UTF-16 / UTF-32 BOM |
| `InvalidControlChar` | `"禁止制御文字または非文字"` | 生 NUL (`0x00`)・許可されない制御文字・非文字（`U+FFFE` / `U+FFFF`）を検出 |
| `InvalidTabIndentation` | `"字下げ領域のタブ文字"` | ブロック構造の字下げ領域にタブ文字 `\t` を検出 |
| `InvalidIndentation` | `"不正なインデント"` | 不整合なインデントレベル、またはブロックスカラーの明示インデント `0` 指定等 |
| `InvalidEscape` | `"不正なエスケープシーケンス"` | 未対応エスケープ、上位/下位サロゲート（`\uD800`〜`\uDFFF`）、範囲外 `\U00110000` 等 |
| `InvalidDirective` | `"不正なディレクティブ"` | `%YAML 2.0`（メジャー番号が `1` 以外）、同一文書内重複 `%YAML`、境界外配置等 |
| `InvalidTag` | `"不正なタグ表記"` | 不正な構文の YAML タグ表記 |
| `UnknownTag` | `"未知のカスタムタグ"` | `UnknownTagPolicy::Reject` 設定時に未知のカスタムタグ（`!Ref` 等）を検出 |
| `InvalidNumber` | `"不正な数値リテラル"` | 不正な基数表記や構文エラーを含む数値リテラル |
| `NumberOutOfRange` | `"数値が表現範囲を超過しています"` | `i64::MIN - 1` や `u64::MAX + 1`、16 進 `u64` 桁あふれ等 |
| `InvalidDateTime` | `"不正な日時リテラル"` | 実在しない暦日や不正な時刻・オフセット表記 |
| `MultipleDocuments` | `"複数ドキュメントが含まれています"` | 単一文書 API（`parse` 等）に 2 文書以上の YAML ストリームを入力 |
| `DuplicateKey` | `"キーの重複定義"` | `DuplicateKeyPolicy::Reject`（既定）時に同一マッピング内で明示キーが重複 |
| `InvalidMergeValue` | `"不正なマージキー値"` | `<<` マージキーの値にマッピングまたはマッピング配列以外が指定された場合 |
| `UndefinedAlias` | `"未定義のエイリアス"` | 対応するアンカー `&name` が定義されていない `*name` 参照 |
| `CyclicAlias` | `"循環エイリアス参照"` | 自己循環（`a: &a [*a]`）または相互/祖先循環エイリアス参照 |
| `InvalidPath` | `"不正な探索パス"` | 空パス・末尾ドット・未閉鎖クォート・非数値シーケンス添字等 |
| `KeyNotFound` | `"キーまたは要素が見つかりません"` | `try_get` 対象キーの不在、または `set_path` 時のシーケンス添字範囲外 |
| `UnknownKey` | `"未知のキー"` | `YamlMappingDecoder` 厳格デコード等で未処理の未知キーを検出 |
| `TypeMismatch` | `"型の不一致"` | 期待型と異なる `YamlValue` 種別が渡された場合 |
| `ValueOutOfRange` | `"値が許可範囲外です"` | 整数幅・日時変換等で値が許可範囲を超過した場合 |
| `QuotaExceeded` | `"上限クォータ超過"` | `YamlQuota`（入力長・深度・ノード数・エイリアス展開・文書数・スカラー長）または `YamlEmitOptions::max_depth` の超過 |
| `InvalidUtf8` | `"不正な UTF-8 バイト列"` | 入力バイト列・ストリームが有効な UTF-8 でない場合 |
| `Io` | `"入出力エラー"` | ファイル・ストリーム I/O 失敗（`InvalidUtf8` / `UnexpectedEof` 以外） |

### メソッド一覧（`YamlErrorKind`）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `as_jp(self)` | なし（独自） | `&'static str` | 種別に対応する日本語表示名を返す（`const fn`） | [例](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerrorkind_as_jp) |

---

## メソッド詳細

### yamlerror_new

```rust
pub fn new(kind: YamlErrorKind, message: impl Into<String>) -> Self
```

* **引数：**
  * `kind: YamlErrorKind` — エラー種別
  * `message: impl Into<String>` — 日本語の詳細メッセージ
* **戻り値：** 位置情報・`key_path`・`io_kind` がすべて `None` の新しい `YamlError`
* **エラー / 境界挙動：** 失敗しません。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_new)

### yamlerror_with_position

```rust
pub fn with_position(mut self, line: usize, column: usize, byte_offset: usize) -> Self
```

* **引数：**
  * `line: usize` — 1 始まりの発生行番号
  * `column: usize` — 1 始まりの発生列番号
  * `byte_offset: usize` — 0 始まりのバイトオフセット
* **戻り値：** 位置情報を上書き設定した `YamlError`
* **エラー / 境界挙動：** 失敗しません。既に位置情報が設定済みであっても新しい値で上書きします。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_with_position)

### yamlerror_with_position_if_absent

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
* **戻り値：** `self.line` が `None` の場合にのみ 3 つの位置情報を設定した `YamlError`
* **エラー / 境界挙動：** 失敗しません。既に `self.line` が `Some(_)` の場合は既存の位置情報を維持します。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_with_position_if_absent)

### yamlerror_with_key_path

```rust
pub fn with_key_path(mut self, key_path: impl Into<String>) -> Self
```

* **引数：** `key_path: impl Into<String>` — 関連するキーパス文字列
* **戻り値：** `key_path` を設定した `YamlError`
* **エラー / 境界挙動：** 失敗しません。既存の `key_path` は上書きされます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_with_key_path)

### yamlerror_prepend_key_segment

```rust
pub fn prepend_key_segment(mut self, segment: &str) -> Self
```

* **引数：** `segment: &str` — 先頭へ連結する親キーセグメントまたは添字
* **戻り値：** `segment` をドットパス表示形式へ整形して先頭へ連結した `YamlError`
* **エラー / 境界挙動：** 失敗しません。`segment` が空文字列、または `.` / `\` / `"` / `'` のいずれかを含む場合は二重引用符で囲み（`"` と `\` はバックスラッシュエスケープ）、それ以外はそのまま整形されます。既存の `key_path` が空でない `Some(existing)` なら `"{formatted}.{existing}"`、`None` または空文字列なら `formatted` が格納されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_prepend_key_segment)

### yamlerror_with_io_kind

```rust
pub fn with_io_kind(mut self, io_kind: IoErrorKind) -> Self
```

* **引数：** `io_kind: IoErrorKind` — 元の `dotrs::System::IO::IoErrorKind`
* **戻り値：** `io_kind` を付与した `YamlError`
* **エラー / 境界挙動：** 失敗しません。後から `IoError::from(err)` で変換する際、ここで設定された `io_kind` が優先して復元されます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_with_io_kind)

### yamlerror_kind

```rust
pub const fn kind(&self) -> YamlErrorKind
```

* **引数：** `&self`
* **戻り値：** エラー種別（`YamlErrorKind`）
* **エラー / 境界挙動：** 失敗しません。`const fn` です。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_kind)

### yamlerror_message

```rust
pub fn message(&self) -> &str
```

* **引数：** `&self`
* **戻り値：** 日本語の詳細メッセージスライス（`&str`）
* **エラー / 境界挙動：** 失敗しません。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_message)

### yamlerror_line

```rust
pub const fn line(&self) -> Option<usize>
```

* **引数：** `&self`
* **戻り値：** 1 始まりの発生行番号。未設定時は `None`
* **エラー / 境界挙動：** 失敗しません。`const fn` です。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_line)

### yamlerror_column

```rust
pub const fn column(&self) -> Option<usize>
```

* **引数：** `&self`
* **戻り値：** 1 始まりの発生列番号。未設定時は `None`
* **エラー / 境界挙動：** 失敗しません。`const fn` です。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_column)

### yamlerror_byte_offset

```rust
pub const fn byte_offset(&self) -> Option<usize>
```

* **引数：** `&self`
* **戻り値：** 0 始まりのバイトオフセット。未設定時は `None`
* **エラー / 境界挙動：** 失敗しません。`const fn` です。`Display` 出力には含まれないため、バイト位置が必要な場合は本メソッドを参照してください。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_byte_offset)

### yamlerror_key_path

```rust
pub fn key_path(&self) -> Option<&str>
```

* **引数：** `&self`
* **戻り値：** 関連する探索キーパスのスライス。未設定時は `None`
* **エラー / 境界挙動：** 失敗しません。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_key_path)

### yamlerror_io_error_kind

```rust
pub const fn io_error_kind(&self) -> Option<IoErrorKind>
```

* **引数：** `&self`
* **戻り値：** I/O 起因の場合の元 `IoErrorKind`。未設定時は `None`
* **エラー / 境界挙動：** 失敗しません。`const fn` です。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerror_io_error_kind)

### yamlerrorkind_as_jp

```rust
pub const fn as_jp(self) -> &'static str
```

* **引数：** `self: YamlErrorKind` — 対象のエラー種別
* **戻り値：** 種別に対応する日本語表示名（上表「バリアント一覧」の値を返却）
* **エラー / 境界挙動：** 失敗しません。`const fn` のため定数式で利用できます。
* **コード例：** [コード例を見る](../../../examples/System.Text.Yaml/types/YamlError.md#yamlerrorkind_as_jp)
