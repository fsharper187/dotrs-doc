[仕様トップ](../../index.md) > [System.Xml](../index.md) > XmlError ｜ [この型のコード例一覧へ](../../../examples/System.Xml/types/XmlError.md)

# XmlError / XmlErrorKind / XmlResult

XML の構文解析・整形式検査・DTD/XXE 防御・文字コード判別・書き出し・型変換・XPath 検索・ファイル/ストリーム I/O で発生するエラーと結果型を定義するモジュール要素群です。位置情報・要素パス・日本語メッセージ・元 `IoErrorKind` を保持する [`XmlError`](#xmlerror)、全 32 種のエラー分類 [`XmlErrorKind`](#xmlerrorkind)、および結果型エイリアス [`XmlResult<T>`](#xmlresult) を収録しています。

* **名前空間：** `dotrs::System::Xml::{XmlError, XmlErrorKind, XmlResult}`（`dotrs::prelude` には収録されないため明示的にインポートします）
* **対応する .NET 11 型：** `System.Xml.XmlException`（`XmlErrorKind`・`XmlResult<T>` は `dotrs` 独自拡張）
* **必要な Cargo Feature：** `xml`（`encoding` と `fs` を自動有効化）
* **導出・実装トレイト（`XmlError`）：** `Clone`, `Debug`, `PartialEq`, `Eq`, `core::fmt::Display`, `core::error::Error`, `From<IoError>`, `Into<IoError>`（`From<XmlError> for IoError`）
* **導出トレイト（`XmlErrorKind`）：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash`（`Default` は実装されていません）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **例外スローの完全廃止：** `.NET` の `XmlException` 送出とは異なり、`dotrs::System::Xml` のすべての失敗可能 API は `XmlResult<T>`（`Result<T, XmlError>`）を返します。
> * **型安全な 32 種エラー分類：** メッセージ文字列解析に頼らず、`err.kind()`（[`XmlErrorKind`](#xmlerrorkind)）を `match` することで、XXE/DTD 遮断・BOM/宣言矛盾・循環実体・クォータ超過・XPath 不正等を網羅的に判別できます。
> * **位置・バイトオフセット・要素パスの診断情報：** 1 始まりの `line()` / `column()`、0 始まりの `byte_offset()`、および `/configuration/system.web/compilation/bad` のような要素パス `path()` を任意で保持できます。
> * **`IoError` との双方向 `From` 変換：** [`IoError`](../../System.IO/types/IoError.md) との相互変換が実装されているため、ストリーム・ファイル処理と XML 処理の間で `?` 演算子によるエラー伝播がシームレスに行えます。ただし `From<XmlError> for IoError` では、メッセージに `err.message()` ではなく `err.kind.as_jp()` の静的日本語ラベルが渡される点に注意してください。
> * **`with_path_if_absent` と `with_non_empty_path_if_absent` の差異：** [`with_path_if_absent`](#xmlerror_with_path_if_absent) は `self.path` が `None` であれば空文字列を渡した場合でも `Some("")` を設定します。空文字列を無視したい場合は [`with_non_empty_path_if_absent`](#xmlerror_with_non_empty_path_if_absent) を使用してください。

---

## XmlResult

```rust
pub type XmlResult<T> = Result<T, XmlError>;
```

`dotrs::System::Xml` 名前空間で失敗し得るすべての関数・メソッドが返す共通の結果型エイリアスです。成功時は `Ok(T)`、失敗時は `Err(XmlError)` を返します。

[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlresult_usage)

---

## XmlErrorKind

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum XmlErrorKind {
    SyntaxError,
    UnexpectedEof,
    UnexpectedBom,
    InvalidCharacter,
    InvalidName,
    InvalidNamespace,
    UndefinedPrefix,
    DuplicateAttribute,
    MismatchedEndTag,
    UnclosedElement,
    InvalidComment,
    InvalidProcessingInstruction,
    InvalidCData,
    InvalidXmlDeclaration,
    DtdProhibited,
    ExternalEntityProhibited,
    UndefinedEntity,
    CyclicEntity,
    MultipleRootElements,
    MissingRootElement,
    UnexpectedContentOutsideRoot,
    EncodingMismatch,
    UnsupportedEncoding,
    InvalidEncoding,
    InvalidValue,
    ValueOutOfRange,
    TypeMismatch,
    InvalidPath,
    PathNotFound,
    InvalidOperation,
    QuotaExceeded,
    Io,
}
```

### バリアント一覧

全 32 バリアントと [`as_jp`](#xmlerrorkind_as_jp) が返す日本語表示名の一覧です。

[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerrorkind_usage)

| バリアント | `as_jp()` の戻り値 | 主な発生条件 |
| :--- | :--- | :--- |
| `SyntaxError` | `"構文エラー"` | 属性値内の生 `'<'`、大文字接頭辞 `&#X41;` など XML 構文違反全般 |
| `UnexpectedEof` | `"予期しない入力終端"` | タグ・属性・コメント・実体参照などの途中で入力が終了した（`IoErrorKind::UnexpectedEof` からの変換含む） |
| `UnexpectedBom` | `"不正な先頭 BOM"` | `BomPolicy::Reject` 指定時に UTF-8 / UTF-16 / UTF-32 の先頭 BOM が検出された |
| `InvalidCharacter` | `"XML 非許容文字"` | 生バイトまたは数値文字参照で XML 1.0 非許容文字（`U+0000`・`U+000B`・サロゲート・`U+FFFE`・`U+FFFF` 等）が出現した |
| `InvalidName` | `"不正な XML 名前"` | 空の要素名/属性名、不正な `NameStartChar` / `NCName` / `QName`（複数コロンや先頭・末尾コロン等） |
| `InvalidNamespace` | `"不正な名前空間宣言"` | `xml` / `xmlns` 予約名前空間 URI 規約違反など不正な名前空間宣言 |
| `UndefinedPrefix` | `"未定義の名前空間接頭辞"` | スコープ内で宣言されていない接頭辞が要素名・属性名・XPath 等で使用された |
| `DuplicateAttribute` | `"属性名の重複"` | 同一要素内に同名（または名前空間解決後に同値）の属性が複数指定された |
| `MismatchedEndTag` | `"開始・終了タグの不一致"` | 開始タグと終了タグの名前が一致しない（実体展開内の不整合含む） |
| `UnclosedElement` | `"未閉じの要素"` | 対応する終了タグが存在しないまま文書終端に到達した |
| `InvalidComment` | `"不正なコメント表記"` | コメント本文に `"--"` が含まれる、または末尾が `"--->"` 等で不正 |
| `InvalidProcessingInstruction` | `"不正な処理命令"` | 処理命令の未閉じ、ターゲット名が `"XML"`（予約名）、本文内に `"?>"` を含む |
| `InvalidCData` | `"不正な CDATA 区間または終端列"` | 通常テキスト内に `"]]>"` が出現、または `XmlWriter::write_cdata` に `"]]>"` が渡された |
| `InvalidXmlDeclaration` | `"不正な XML 宣言"` | 先頭以外・先頭空白後・大文字 `<?XML` などの不正な XML 宣言 |
| `DtdProhibited` | `"DTD が禁止されています"` | 既定の `DtdPolicy::Prohibit` 状態で `<!DOCTYPE` が出現した |
| `ExternalEntityProhibited` | `"外部実体またはパラメータ実体が禁止されています"` | `SYSTEM`/`PUBLIC` 外部 DTD・外部実体・`NDATA`・パラメータ実体（`%`）・`<!NOTATION` 宣言が検出された |
| `UndefinedEntity` | `"未定義の実体参照"` | 定義済み 5 実体以外の未登録実体参照（`DtdPolicy::Ignore` 時のカスタム実体含む）が出現した |
| `CyclicEntity` | `"循環実体参照"` | 自己循環（`&a;` → `&a;`）または相互循環（`&a;` ↔ `&b;`）の実体参照が検出された |
| `MultipleRootElements` | `"複数のルート要素が存在します"` | `ConformanceLevel::Document` で複数のトップレベル要素が存在する |
| `MissingRootElement` | `"ルート要素が存在しません"` | `ConformanceLevel::Document` でルート要素が 1 つも存在しない |
| `UnexpectedContentOutsideRoot` | `"ルート要素外に不正なコンテンツがあります"` | `ConformanceLevel::Document` でルート要素外に空白以外のテキストや CDATA が存在する |
| `EncodingMismatch` | `"BOM と XML 宣言の文字コードが矛盾しています"` | BOM や UTF-16 自動判別結果と XML 宣言 `encoding="..."` 属性が矛盾している |
| `UnsupportedEncoding` | `"未対応の文字エンコーディング"` | UTF-32 BOM、未知の `encoding` ラベル、または `encoding` Feature 無効時の日本語文字コード |
| `InvalidEncoding` | `"不正な文字コードバイト列"` | 指定文字コードとして不正なバイト列または表現不能文字（`IoErrorKind::InvalidUtf8` からの変換含む） |
| `InvalidValue` | `"不正な値"` | `XmlConvert` や `FromXml` 等で文字列の形式が不正 |
| `ValueOutOfRange` | `"値が表現範囲を超過しています"` | 数値・日時等の変換で対象型の表現範囲を超過した |
| `TypeMismatch` | `"型の不一致"` | 期待したノード種別や型と一致しなかった |
| `InvalidPath` | `"不正な XPath / パス表記"` | XPath 式や要素/属性パスの構文が不正 |
| `PathNotFound` | `"指定された要素または属性が見つかりません"` | 必須の要素・属性・パス先が見つからなかった |
| `InvalidOperation` | `"現在の状態では許可されない操作です"` | `XmlWriter` や `XmlReader` の現在状態で許可されない操作を呼び出した |
| `QuotaExceeded` | `"上限クォータ超過"` | [`XmlQuota`](./XmlQuota.md) のいずれかの上限値を超過した |
| `Io` | `"入出力エラー"` | ファイル・ストリーム操作で発生した下位 I/O エラー（`InvalidUtf8` / `UnexpectedEof` 以外） |

### XmlErrorKind メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `xmlerrorkind_as_jp` (`XmlErrorKind::as_jp`) | 独自拡張 | `&'static str` | エラー種別に対応する日本語表示名を返します（`const fn`） | [例](../../../examples/System.Xml/types/XmlError.md#xmlerrorkind_as_jp) |

---

## XmlError

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct XmlError { /* private fields */ }
```

エラー分類（[`XmlErrorKind`](#xmlerrorkind)）・日本語詳細メッセージ・発生位置（1 始まり行・1 始まり列・0 始まりバイトオフセット）・要素パス・元 `IoErrorKind` を保持するエラー構造体です。

### トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Debug` | エラー値を複製・デバッグ出力します |
| `PartialEq`, `Eq` | 保持する全フィールド（`kind`, `message`, `line`, `column`, `byte_offset`, `path`, `io_kind`）の完全一致で比較します |
| `core::fmt::Display` | `"XML {kind.as_jp()}:"` に続き、`line` と `column` が**両方 `Some`** なら `" ({line}行目 {col}列目)"`、`byte_offset` が `Some` なら `" [offset={off}]"`、`path` が非空の `Some` なら `" [パス: {path}]"` を付与し、末尾に `" {message}"` を出力します |
| `core::error::Error` | 標準エラー型として `?` やエラーハンドリングと連携します（`source()` の上書きなし） |
| `From<IoError>` | `IoErrorKind::InvalidUtf8` → `XmlErrorKind::InvalidEncoding`、`IoErrorKind::UnexpectedEof` → `XmlErrorKind::UnexpectedEof`、その他 → `XmlErrorKind::Io` へ変換し、元 `IoErrorKind` を保持します。メッセージは `err.message()` が `Some` ならその内容、`None` なら `format!("{io_kind:?}")` を使用します |
| `From<XmlError> for IoError` | 元の `io_kind` が `Some` ならそのまま使用し、`None` なら `InvalidEncoding` → `InvalidUtf8`、`UnexpectedEof` → `UnexpectedEof`、`PathNotFound` → `NotFound`、`InvalidPath` / `ValueOutOfRange` → `InvalidInput`、その他 → `InvalidData` へ変換します。`IoError::new(kind, err.kind.as_jp())` として生成されるため、詳細 `message()` や位置・パス情報は引き継がれません |

### XmlError メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `xmlerror_new` (`XmlError::new`) | `XmlException(string)` | `Self` | 種別と詳細メッセージから新しいエラーを生成します | [例](../../../examples/System.Xml/types/XmlError.md#xmlerror_new) |
| `xmlerror_with_position` (`XmlError::with_position`) | `XmlException(string, ..., int, int)` | `Self` | 1 始まり行・列と 0 始まりバイトオフセットを設定します | [例](../../../examples/System.Xml/types/XmlError.md#xmlerror_with_position) |
| `xmlerror_with_position_if_absent` (`XmlError::with_position_if_absent`) | 独自拡張 | `Self` | 位置情報（`line`）が未設定の場合のみ設定します | [例](../../../examples/System.Xml/types/XmlError.md#xmlerror_with_position_if_absent) |
| `xmlerror_with_path` (`XmlError::with_path`) | 独自拡張 | `Self` | 関連する要素パスを設定します | [例](../../../examples/System.Xml/types/XmlError.md#xmlerror_with_path) |
| `xmlerror_with_path_if_absent` (`XmlError::with_path_if_absent`) | 独自拡張 | `Self` | 要素パスが未設定（`None`）の場合のみ設定します | [例](../../../examples/System.Xml/types/XmlError.md#xmlerror_with_path_if_absent) |
| `xmlerror_with_non_empty_path_if_absent` (`XmlError::with_non_empty_path_if_absent`) | 独自拡張 | `Self` | 要素パスが未設定かつ非空文字列の場合のみ設定します | [例](../../../examples/System.Xml/types/XmlError.md#xmlerror_with_non_empty_path_if_absent) |
| `xmlerror_prepend_path_segment` (`XmlError::prepend_path_segment`) | 独自拡張 | `Self` | 親要素・属性セグメントを要素パスの先頭へ連結します | [例](../../../examples/System.Xml/types/XmlError.md#xmlerror_prepend_path_segment) |
| `xmlerror_with_io_kind` (`XmlError::with_io_kind`) | 独自拡張 | `Self` | 元の `IoErrorKind` を付与します | [例](../../../examples/System.Xml/types/XmlError.md#xmlerror_with_io_kind) |
| `xmlerror_kind` (`XmlError::kind`) | 独自拡張 | `XmlErrorKind` | エラー種別を返します（`const fn`） | [例](../../../examples/System.Xml/types/XmlError.md#xmlerror_kind) |
| `xmlerror_message` (`XmlError::message`) | `Message` | `&str` | 日本語の詳細メッセージを返します | [例](../../../examples/System.Xml/types/XmlError.md#xmlerror_message) |
| `xmlerror_line` (`XmlError::line`) | `LineNumber`（1 始まり） | `Option<usize>` | 1 始まりの発生行番号を返します（`const fn`） | [例](../../../examples/System.Xml/types/XmlError.md#xmlerror_line) |
| `xmlerror_column` (`XmlError::column`) | `LinePosition`（1 始まり） | `Option<usize>` | 1 始まりの発生列番号を返します（`const fn`） | [例](../../../examples/System.Xml/types/XmlError.md#xmlerror_column) |
| `xmlerror_byte_offset` (`XmlError::byte_offset`) | 独自拡張 | `Option<usize>` | 0 始まりのバイトオフセットを返します（`const fn`） | [例](../../../examples/System.Xml/types/XmlError.md#xmlerror_byte_offset) |
| `xmlerror_path` (`XmlError::path`) | 独自拡張 | `Option<&str>` | 関連する要素パスを返します | [例](../../../examples/System.Xml/types/XmlError.md#xmlerror_path) |
| `xmlerror_io_error_kind` (`XmlError::io_error_kind`) | 独自拡張 | `Option<IoErrorKind>` | I/O 起因の場合の元 `IoErrorKind` を返します（`const fn`） | [例](../../../examples/System.Xml/types/XmlError.md#xmlerror_io_error_kind) |

---

## メソッド詳細

### xmlerrorkind_as_jp
[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerrorkind_as_jp)

```rust
pub const fn as_jp(self) -> &'static str
```

エラー種別に対応する日本語表示名を返します。返り値の一覧は [バリアント一覧](#バリアント一覧) を参照してください。

* **引数：** `self`（エラー分類）
* **戻り値：** 静的日本語文字列リテラル `&'static str`
* **エラー・境界挙動：** 失敗しません（`const fn`）。

### xmlerror_new
[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerror_new)

```rust
pub fn new(kind: XmlErrorKind, message: impl Into<String>) -> Self
```

エラー種別と詳細メッセージから新しい `XmlError` を生成します。位置情報・パス・`io_kind` はすべて `None` で初期化されます。

* **引数：**
  * `kind: XmlErrorKind` — エラーの種別
  * `message: impl Into<String>` — 日本語の詳細メッセージ
* **戻り値：** 新しい `XmlError`

### xmlerror_with_position
[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerror_with_position)

```rust
pub fn with_position(mut self, line: usize, column: usize, byte_offset: usize) -> Self
```

1 始まりの行番号・列番号および 0 始まりのバイトオフセットを設定（既存値がある場合は上書き）します。

* **引数：**
  * `line: usize` — 1 始まりの行番号
  * `column: usize` — 1 始まりの列番号
  * `byte_offset: usize` — 0 始まりのバイトオフセット
* **戻り値：** 位置情報が設定された `Self`

### xmlerror_with_position_if_absent
[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerror_with_position_if_absent)

```rust
pub fn with_position_if_absent(
    mut self,
    line: usize,
    column: usize,
    byte_offset: usize,
) -> Self
```

`self.line` が `None`（未設定）の場合にのみ、`line`・`column`・`byte_offset` の 3 項目をまとめて設定します。すでに位置情報が設定されている場合は変更しません。

* **引数：**
  * `line: usize` — 1 始まりの行番号
  * `column: usize` — 1 始まりの列番号
  * `byte_offset: usize` — 0 始まりのバイトオフセット
* **戻り値：** 更新後（または未変更）の `Self`

### xmlerror_with_path
[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerror_with_path)

```rust
pub fn with_path(mut self, path: impl Into<String>) -> Self
```

関連する要素パスを設定（既存値がある場合は上書き）します。

* **引数：**
  * `path: impl Into<String>` — 要素パス（例：`"/configuration/appSettings/add"`）
* **戻り値：** パスが設定された `Self`

### xmlerror_with_path_if_absent
[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerror_with_path_if_absent)

```rust
pub fn with_path_if_absent(mut self, path: impl Into<String>) -> Self
```

要素パスが未設定（`None`）の場合にのみ、`path` を設定します。

* **引数：**
  * `path: impl Into<String>` — 要素パス
* **戻り値：** 更新後（または未変更）の `Self`
* **エラー・境界挙動：** 既存パスが `None` であれば、渡された `path` が空文字列 `""` でも `Some("")` として設定されます（`Display` 出力では空文字列パスは省略されます）。空文字列を無視して `None` を維持したい場合は [`with_non_empty_path_if_absent`](#xmlerror_with_non_empty_path_if_absent) を使用してください。

### xmlerror_with_non_empty_path_if_absent
[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerror_with_non_empty_path_if_absent)

```rust
pub fn with_non_empty_path_if_absent(mut self, path: &str) -> Self
```

要素パスが未設定（`None`）かつ引数が非空文字列（`!path.is_empty()`）の場合にのみ要素パスを設定します。空文字列が渡された場合は何もしません。

* **引数：**
  * `path: &str` — 要素パス（空文字列は無視）
* **戻り値：** 更新後（または未変更）の `Self`

### xmlerror_prepend_path_segment
[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerror_prepend_path_segment)

```rust
pub fn prepend_path_segment(mut self, segment: &str) -> Self
```

親要素または属性セグメントを現在の要素パスの先頭へ連結します。再帰的な `FromXml` デコード等でエラーが伝播する際、ルートからの完全パスを組み立てるために使用されます。

* **引数：**
  * `segment: &str` — 先頭に付加する要素名・属性名セグメント（先頭の `'/'` は自動除去）
* **戻り値：** パスが更新された `Self`
* **エラー・境界挙動：**
  * `segment` の先頭 `'/'` をすべて除去した結果が空文字列になる場合は、何も変更せず `self` を返します。
  * 既存パスが `Some(existing)` かつ非空の場合は、既存パスの先頭 `'/'` を除去して `"/{seg}/{tail}"` に整形します。
  * 既存パスが `None` または空文字列の場合は `"/{seg}"` に設定します。

### xmlerror_with_io_kind
[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerror_with_io_kind)

```rust
pub fn with_io_kind(mut self, io_kind: IoErrorKind) -> Self
```

元の [`IoErrorKind`](../../System.IO/types/IoError.md) を付与します。`From<XmlError> for IoError` 変換時にこの値が優先的に使用されます。

* **引数：**
  * `io_kind: IoErrorKind` — 下位 I/O エラーの種別
* **戻り値：** `io_kind` が付与された `Self`

### xmlerror_kind
[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerror_kind)

```rust
pub const fn kind(&self) -> XmlErrorKind
```

エラー分類 [`XmlErrorKind`](#xmlerrorkind) を値で返します。

* **引数：** なし
* **戻り値：** `XmlErrorKind`
* **エラー・境界挙動：** 失敗しません（`const fn`）。

### xmlerror_message
[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerror_message)

```rust
pub fn message(&self) -> &str
```

保持している日本語の詳細メッセージ文字列への参照を返します。

* **引数：** なし
* **戻り値：** `&str`

### xmlerror_line
[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerror_line)

```rust
pub const fn line(&self) -> Option<usize>
```

1 始まりのエラー発生行番号を返します。位置情報を持たないエラーでは `None` を返します。

* **引数：** なし
* **戻り値：** `Option<usize>`
* **エラー・境界挙動：** 失敗しません（`const fn`）。

### xmlerror_column
[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerror_column)

```rust
pub const fn column(&self) -> Option<usize>
```

1 始まりのエラー発生列番号を返します。位置情報を持たないエラーでは `None` を返します。

* **引数：** なし
* **戻り値：** `Option<usize>`
* **エラー・境界挙動：** 失敗しません（`const fn`）。

### xmlerror_byte_offset
[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerror_byte_offset)

```rust
pub const fn byte_offset(&self) -> Option<usize>
```

0 始まりのバイトオフセットを返します。位置情報を持たないエラーでは `None` を返します。

* **引数：** なし
* **戻り値：** `Option<usize>`
* **エラー・境界挙動：** 失敗しません（`const fn`）。

### xmlerror_path
[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerror_path)

```rust
pub fn path(&self) -> Option<&str>
```

関連する要素パス（存在する場合）への参照を返します。未設定時は `None` を返します。

* **引数：** なし
* **戻り値：** `Option<&str>`

### xmlerror_io_error_kind
[コード例を見る](../../../examples/System.Xml/types/XmlError.md#xmlerror_io_error_kind)

```rust
pub const fn io_error_kind(&self) -> Option<IoErrorKind>
```

I/O 起因のエラーである場合の元 `IoErrorKind` を返します。I/O 起因でない場合は `None` を返します。

* **引数：** なし
* **戻り値：** `Option<IoErrorKind>`
* **エラー・境界挙動：** 失敗しません（`const fn`）。
