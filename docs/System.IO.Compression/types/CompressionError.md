[仕様トップ](../../index.md) > [System.IO.Compression](../index.md) > CompressionError ｜ [この型のコード例一覧へ](../../../examples/System.IO.Compression/types/CompressionError.md)

# CompressionError (`CompressionError`, `CompressionErrorKind`, `CompressionResult<T>`)

`dotrs::System::IO::Compression` および関連アーカイブ機能全体で使用される共通エラー型群です。[`CompressionError`](#compressionerror) がエラー分類・固定日本語メッセージ・元の [`IoErrorKind`](../../System.IO/types/IoError.md#ioerrorkind)・OS 生エラーコードを保持し、[`CompressionErrorKind`](#compressionerrorkind) が 12 種類の原因分類、[`CompressionResult<T>`](#compressionresultt) が `Result<T, CompressionError>` の型エイリアスを表します。

* **名前空間：** `dotrs::System::IO::Compression::{CompressionError, CompressionErrorKind, CompressionResult}`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.IO.InvalidDataException` / `System.IO.IOException` / `System.ArgumentException` 等に相当（dotrs 共通エラー型）
* **必要な Cargo Feature：** `compression`（`dotrs` クレートの `default` / `offline` に含まれます。`default-features = false` 指定時は `features = ["compression"]` が必要）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外廃止と `Result` 統合：** `InvalidDataException`・`EndOfStreamException`・`ArgumentException`・`IOException`・`OperationCanceledException` などの例外送出を行わず、すべての失敗を `CompressionResult<T>` として返却します。
> * **完全 `const fn`・ヒープ確保ゼロのエラー構築：** メッセージは `&'static str` として保持され、全 6 公開メソッド（`new` / `from_io` / `kind` / `message` / `io_error_kind` / `raw_os_error`）が `const fn` です。
> * **セキュリティ・境界分類の一級化：** 展開爆弾（`QuotaExceeded`）・危険なパスやシンボリックリンク（`UnsafePath`）・ウィンドウ上限超過（`WindowLimitExceeded`）・辞書不一致（`DictionaryMismatch`）・文字コード変換失敗（`EncodingFailed`）を専用バリアントとして区別できます。
> * **双方向 I/O・キャンセル変換：** `From<IoError>`、`From<OperationCanceledError>`、`From<CompressionError> for IoError` を実装しているため、[`Read`](../../System.IO/types/Read.md) / [`Write`](../../System.IO/types/Write.md) や非同期関数内で `?` 演算子による透過変換が行えます。

---

## 型定義一覧

### `CompressionErrorKind`

[コード例を見る](../../../examples/System.IO.Compression/types/CompressionError.md#compressionerrorkind_usage)

圧縮・解凍・アーカイブ処理で発生するエラーの分類列挙型です。固有のメソッドはありません。

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum CompressionErrorKind {
    CorruptData,
    ChecksumMismatch,
    UnexpectedEof,
    InvalidParameter,
    UnsupportedMethod,
    UnsupportedFeature,
    DictionaryMismatch,
    WindowLimitExceeded,
    QuotaExceeded,
    UnsafePath,
    EncodingFailed,
    Io,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

#### バリアント一覧（全 12 件）

| バリアント | ペイロード | `Display` 日本語ラベル | 意味 / 発生条件 |
| :--- | :--- | :--- | :--- |
| `CorruptData` | なし | `破損データ` | データ形式の破損または仕様違反を検出しました。 |
| `ChecksumMismatch` | なし | `チェックサム不一致` | チェックサム（CRC-32 / Adler-32 / xxHash64）が一致しません。 |
| `UnexpectedEof` | なし | `予期しないEOF` | データの途中で予期しない入力終端 (EOF) に達しました。 |
| `InvalidParameter` | なし | `無効なパラメータ` | 指定された引数やオプションが無効です。 |
| `UnsupportedMethod` | なし | `未対応の圧縮方式` | 未対応の圧縮方式が指定されました。 |
| `UnsupportedFeature` | なし | `未対応の機能` | 未対応の機能またはフラグが検出されました。 |
| `DictionaryMismatch` | なし | `辞書不一致` | 辞書 ID または辞書データが一致しません。 |
| `WindowLimitExceeded` | なし | `ウィンドウ上限超過` | 展開ウィンドウサイズの上限を超過しました。 |
| `QuotaExceeded` | なし | `展開クォータ超過` | アーカイブ展開クォータ（件数・サイズ・圧縮率）の上限を超過しました。 |
| `UnsafePath` | なし | `安全でないパス` | パストラバーサル・予約デバイス名・危険なシンボリックリンクなど安全でないパスです。 |
| `EncodingFailed` | なし | `文字コード変換失敗` | ファイル名・コメントの文字コード変換に失敗しました。 |
| `Io` | なし | `入出力エラー` | 下位の入出力 (I/O) またはキャンセルによるエラーです。 |

### `CompressionError`

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct CompressionError { /* 内部フィールド非公開 */ }
```

* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：**（変換動作のコード例は [`compressionerror_conversions`](../../../examples/System.IO.Compression/types/CompressionError.md#compressionerror_conversions) を参照）
  * `impl core::fmt::Display for CompressionError`
    * `io_kind` と `os_code` の両方あり：`"圧縮エラー [{label} / {io_kind:?} (OS error {code})]: {message}"`
    * `io_kind` のみあり：`"圧縮エラー [{label} / {io_kind:?}]: {message}"`
    * `os_code` のみあり：`"圧縮エラー [{label} (OS error {code})]: {message}"`
    * いずれも `None`：`"圧縮エラー [{label}]: {message}"`
  * `impl core::error::Error for CompressionError`
  * `impl From<IoError> for CompressionError` — [`CompressionError::from_io`](#compressionerror_from_io) へ委譲します。
  * `impl From<OperationCanceledError> for CompressionError` — [`OperationCanceledError`](../../System.Threading/types/OperationCanceledError.md) を `IoError::from(err)` 経由で `from_io` へ渡します（結果は `kind() == CompressionErrorKind::Io`、`io_error_kind() == Some(IoErrorKind::OperationCanceled)`、`message() == "操作はキャンセルされました"`）。
  * `impl From<CompressionError> for IoError` — [`IoError`](../../System.IO/types/IoError.md) へ以下の規則で変換します。
    * `UnexpectedEof` → `IoError::new(IoErrorKind::UnexpectedEof, message)`
    * `InvalidParameter` → `IoError::new(IoErrorKind::InvalidInput, message)`
    * `Io` → `os_code` が `Some(code)` なら `IoError::from_os_error(code)`（`IoError::message()` は `None`）、それ以外で `io_kind` が `Some(k)` なら `IoError::new(k, message)`、どちらも `None` なら `IoError::new(IoErrorKind::Other, message)`
    * その他 9 バリアント（`CorruptData` / `ChecksumMismatch` / `UnsupportedMethod` / `UnsupportedFeature` / `DictionaryMismatch` / `WindowLimitExceeded` / `QuotaExceeded` / `UnsafePath` / `EncodingFailed`）→ `IoError::new(IoErrorKind::InvalidData, message)`

### `CompressionResult<T>`

[コード例を見る](../../../examples/System.IO.Compression/types/CompressionError.md#compressionresult_usage)

```rust
pub type CompressionResult<T> = Result<T, CompressionError>;
```

`CompressionError` をエラー型とする共通 `Result` エイリアスです。固有のメソッドはありません。

---

## メソッド一覧

`CompressionError` が提供する公開メソッド（全 6 件、すべて `const fn`）です。`CompressionErrorKind` および `CompressionResult<T>` に固有メソッドはありません。

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new InvalidDataException(string)` 等 | `Self` | 分類と固定日本語メッセージから生成（`const fn`） | [例](../../../examples/System.IO.Compression/types/CompressionError.md#compressionerror_new) |
| `from_io` | `IOException` 変換相当 | `Self` | `IoError` を分類・詳細を保持して変換（`const fn`） | [例](../../../examples/System.IO.Compression/types/CompressionError.md#compressionerror_from_io) |
| `kind` | 例外型判定に相当 | `CompressionErrorKind` | エラー分類を取得（`const fn`） | [例](../../../examples/System.IO.Compression/types/CompressionError.md#compressionerror_kind) |
| `message` | `Exception.Message` | `&'static str` | 固定日本語メッセージを取得（`const fn`） | [例](../../../examples/System.IO.Compression/types/CompressionError.md#compressionerror_message) |
| `io_error_kind` | `InnerException` 種別相当 | `Option<IoErrorKind>` | 下位 I/O エラー由来の場合は元の `IoErrorKind` を返却（`const fn`） | [例](../../../examples/System.IO.Compression/types/CompressionError.md#compressionerror_io_error_kind) |
| `raw_os_error` | `Exception.HResult` 相当 | `Option<u32>` | OS エラーコードが付随する場合はその値を返却（`const fn`） | [例](../../../examples/System.IO.Compression/types/CompressionError.md#compressionerror_raw_os_error) |

---

## メソッド詳細

### compressionerror_new

[コード例を見る](../../../examples/System.IO.Compression/types/CompressionError.md#compressionerror_new)

```rust
pub const fn new(kind: CompressionErrorKind, message: &'static str) -> Self
```

指定したエラー分類 `kind` と固定日本語メッセージ `message` から `CompressionError` を生成します。`io_error_kind()` と `raw_os_error()` はいずれも `None` に設定されます。`const` コンテキストでも評価可能です。

* **引数：**
  * `kind: CompressionErrorKind` — エラーの分類
  * `message: &'static str` — 静的ライフタイムの説明メッセージ
* **戻り値：** 新しい `CompressionError`

### compressionerror_from_io

[コード例を見る](../../../examples/System.IO.Compression/types/CompressionError.md#compressionerror_from_io)

```rust
pub const fn from_io(err: IoError) -> Self
```

[`dotrs::System::IO::IoError`](../../System.IO/types/IoError.md) から `CompressionError` へ変換します。`io_error_kind()` には `Some(err.kind())`、`raw_os_error()` には `err.raw_os_error()` が保持されます。`const fn` です。

* **引数：**
  * `err: IoError` — 変換元の入出力エラー
* **戻り値：** 変換後の `CompressionError`
* **分類マッピングと既定メッセージ：**
  * `IoErrorKind::UnexpectedEof` → `CompressionErrorKind::UnexpectedEof`（既定文言：`"予期しない入力終端 (EOF) に達しました"`）
  * `IoErrorKind::InvalidData | IoErrorKind::InvalidUtf8` → `CompressionErrorKind::CorruptData`（既定文言：`"破損したデータまたは不正な文字シーケンスを検出しました"`）
  * `IoErrorKind::InvalidInput` → `CompressionErrorKind::InvalidParameter`（既定文言：`"無効な引数が指定されました"`）
  * その他すべて → `CompressionErrorKind::Io`（既定文言：`"入出力エラーが発生しました"`）
* **境界挙動：** `err.message()` が `Some(msg)` の場合は `msg` がそのまま採用され、`None`（`IoError::from_os_error` 由来等）の場合は上記の既定日本語メッセージが使われます。

### compressionerror_kind

[コード例を見る](../../../examples/System.IO.Compression/types/CompressionError.md#compressionerror_kind)

```rust
pub const fn kind(&self) -> CompressionErrorKind
```

エラーの分類（[`CompressionErrorKind`](#compressionerrorkind)）を返します。`const fn` です。

* **引数：** なし
* **戻り値：** このエラーの `CompressionErrorKind`

### compressionerror_message

[コード例を見る](../../../examples/System.IO.Compression/types/CompressionError.md#compressionerror_message)

```rust
pub const fn message(&self) -> &'static str
```

エラーに保持されている固定日本語メッセージを返します。`const fn` です。

* **引数：** なし
* **戻り値：** 説明文字列（`&'static str`。`IoError::message()` と異なり `Option` ではなく常に文字列を返します）

### compressionerror_io_error_kind

[コード例を見る](../../../examples/System.IO.Compression/types/CompressionError.md#compressionerror_io_error_kind)

```rust
pub const fn io_error_kind(&self) -> Option<IoErrorKind>
```

下位 I/O エラーやキャンセルエラーに由来する `CompressionError` の場合、変換元の [`IoErrorKind`](../../System.IO/types/IoError.md#ioerrorkind) を返します。`const fn` です。

* **引数：** なし
* **戻り値：** `from_io` / `From<IoError>` / `From<OperationCanceledError>` 経由の場合は `Some(io_kind)`、`new` 経由の場合は `None`

### compressionerror_raw_os_error

[コード例を見る](../../../examples/System.IO.Compression/types/CompressionError.md#compressionerror_raw_os_error)

```rust
pub const fn raw_os_error(&self) -> Option<u32>
```

OS エラーコードが付随している場合にその生数値を返します。`const fn` です。

* **引数：** なし
* **戻り値：** `IoError::from_os_error` 由来のエラーを含む場合は `Some(code)`、それ以外は `None`
