[仕様トップ](../../index.md) > [System.Text](../index.md) > EncodingError ｜ [この型のコード例一覧へ](../../../examples/System.Text/types/EncodingError.md)

# EncodingError (`EncodingError`, `EncodingErrorKind`)

文字コードのエンコード・デコードおよび固定長レコード整形で発生する詳細エラーを表す構造体 [`EncodingError`](#encodingerror) と、その原因分類を表す列挙型 [`EncodingErrorKind`](#encodingerrorkind) です。入力先頭からのバイトオフセット・問題のバイト長/UTF-8 長・発生元エンコーディング・日本語理由メッセージを保持します。

* **名前空間：** `dotrs::System::Text`（`EncodingError` は `dotrs::prelude::EncodingError` でも再公開）
* **対応する .NET 11 型：** `System.Text.EncoderFallbackException` / `System.Text.DecoderFallbackException`
* **必要な Cargo Feature：** `encoding`（既定で有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外ではなく `Result<_, EncodingError>` で返却：** 変換失敗時に例外を送出せず、構造化された `EncodingError` を `Err` として返します。
> * **統一的な位置情報（`offset` と `length`）：** デコードエラー時は入力バイト列先頭からのバイト位置と問題のシーケンス長（途切れ EOF の残余長を含む）、エンコードエラー時は入力 `&str` 先頭からの UTF-8 バイト位置と `ch.len_utf8()` を正確に報告します。
> * **`IoError` へのシームレスな自動変換：** `From<EncodingError> for IoError` を実装しており、`Encoding::Utf8` / `Encoding::Utf8Bom` の `InvalidByteSequence`・`UnexpectedEof` は [`IoErrorKind::InvalidUtf8`](../../System.IO/types/IoError.md) に、それ以外のエンコーディング・エラー種別は `IoErrorKind::InvalidData` に自動分類されます。
> * **静的メッセージによるヒープ確保ゼロ：** `message()` は `&'static str` を返し、追加の文字列確保を行いません。

---

## 型定義一覧

### `EncodingError`

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct EncodingError { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：**
  * `impl core::fmt::Display for EncodingError`
    * `UnmappableChar(ch)` 時：`"文字コード変換エラー ({encoding}, offset={offset}, len={length}, char=U+{cp:04X}): {message}"`
    * その他の種別時：`"文字コード変換エラー ({encoding}, {kind:?}, offset={offset}, len={length}): {message}"`
  * `impl core::error::Error for EncodingError`
  * `impl From<EncodingError> for IoError`

### `EncodingErrorKind`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum EncodingErrorKind {
    InvalidByteSequence,
    UnexpectedEof,
    UnmappableChar(char),
    UndefinedCode,
    InvalidConfiguration,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

#### バリアント一覧

| バリアント | ペイロード | 意味 / 発生条件 |
| :--- | :--- | :--- |
| `InvalidByteSequence` | なし | エンコーディングの文法・バイト範囲として不正なバイト列（例：孤立サロゲート、不正 UTF-8、範囲外先行/後続バイト、二重 `SO`・孤立 `SI` 等）が検出された |
| `UnexpectedEof` | なし | マルチバイト文字、サロゲートペア、エスケープシーケンス、または `SO` シフト状態が閉じられる前にデータ終端へ到達した |
| `UnmappableChar` | `char` | エンコード時に対象エンコーディングで表現できない文字（`ch`）が含まれていた |
| `UndefinedCode` | なし | バイト構文上は有効な範囲だが、文字テーブル上で文字が割り当てられていない未定義コード領域（例：JIS X 0208 / 0212 / CP932 / EBCDIC の空き領域）だった |
| `InvalidConfiguration` | なし | 固定長レコード整形でアライメント不正（UTF-16 の奇数バイト長等）や不正な `FieldPad::CustomSbcs` 指定等の設定エラーが発生した |

---

## メソッド一覧 (`EncodingError`)

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new DecoderFallbackException(...)` | `Self` | 詳細情報を指定して `EncodingError` を生成します（`const fn`） | [例](../../../examples/System.Text/types/EncodingError.md#encodingerror_new) |
| `kind` | 例外型・`CharUnknown` 相当 | `EncodingErrorKind` | エラー分類を返します（`const fn`） | [例](../../../examples/System.Text/types/EncodingError.md#encodingerror_kind) |
| `encoding` | 独自拡張 | [`Encoding`](../Encoding.md) | 発生元のエンコーディングを返します（`const fn`） | [例](../../../examples/System.Text/types/EncodingError.md#encodingerror_encoding) |
| `offset` | `Index` | `usize` | エラー発生位置（入力先頭からのバイトオフセット）を返します（`const fn`） | [例](../../../examples/System.Text/types/EncodingError.md#encodingerror_offset) |
| `length` | `BytesUnknown.Length` 相当 | `usize` | 問題のバイト長または文字の UTF-8 バイト長を返します（`const fn`） | [例](../../../examples/System.Text/types/EncodingError.md#encodingerror_length) |
| `message` | `Exception.Message` | `&'static str` | 静的エラー理由メッセージを返します（`const fn`） | [例](../../../examples/System.Text/types/EncodingError.md#encodingerror_message) |

## メソッド詳細 (`EncodingError`)

### encodingerror_new
[コード例を見る](../../../examples/System.Text/types/EncodingError.md#encodingerror_new)

```rust
pub const fn new(
    kind: EncodingErrorKind,
    encoding: Encoding,
    offset: usize,
    length: usize,
    message: &'static str,
) -> Self
```

エラー種別・発生元エンコーディング・オフセット・長さ・理由メッセージを指定して `EncodingError` を生成します。

* **引数：**
  * `kind: EncodingErrorKind` — エラーの分類
  * `encoding: Encoding` — 発生元エンコーディング
  * `offset: usize` — 入力先頭からのバイトオフセット
  * `length: usize` — 問題のシーケンス長または文字の UTF-8 バイト長
  * `message: &'static str` — 説明メッセージ
* **戻り値：** 新しい `EncodingError`

### encodingerror_kind
[コード例を見る](../../../examples/System.Text/types/EncodingError.md#encodingerror_kind)

```rust
pub const fn kind(&self) -> EncodingErrorKind
```

このエラーの原因分類 [`EncodingErrorKind`](#encodingerrorkind) を返します。

* **引数：** なし
* **戻り値：** `EncodingErrorKind`

### encodingerror_encoding
[コード例を見る](../../../examples/System.Text/types/EncodingError.md#encodingerror_encoding)

```rust
pub const fn encoding(&self) -> Encoding
```

エラーが発生した [`Encoding`](../Encoding.md) を返します。

* **引数：** なし
* **戻り値：** [`Encoding`](../Encoding.md)

### encodingerror_offset
[コード例を見る](../../../examples/System.Text/types/EncodingError.md#encodingerror_offset)

```rust
pub const fn offset(&self) -> usize
```

入力データ先頭からのエラー発生バイトオフセットを返します。

* **引数：** なし
* **戻り値：** バイトオフセット（0 始まり）

### encodingerror_length
[コード例を見る](../../../examples/System.Text/types/EncodingError.md#encodingerror_length)

```rust
pub const fn length(&self) -> usize
```

問題となったシーケンスのバイト長（`UnmappableChar` 時は対象 `char` の UTF-8 バイト長、EBCDIC の未閉じ `SO` 末尾 EOF 時は `0` 等）を返します。

* **引数：** なし
* **戻り値：** バイト長

### encodingerror_message
[コード例を見る](../../../examples/System.Text/types/EncodingError.md#encodingerror_message)

```rust
pub const fn message(&self) -> &'static str
```

エラー理由を表す日本語の静的説明メッセージを返します。

* **引数：** なし
* **戻り値：** `&'static str`
