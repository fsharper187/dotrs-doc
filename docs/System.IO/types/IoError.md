[仕様トップ](../../index.md) > [System.IO](../index.md) > IoError ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/IoError.md)

# IoError (`IoError`, `IoErrorKind`, `IoResult<T>`)

`dotrs::System::IO` 全体およびファイル・ネットワーク・プロセス・一部のユーティリティ機能で共通して使用される入出力エラー型群です。[`IoError`](#ioerror) がエラー種別・OS 生エラーコード・静的メッセージのいずれかまたは組み合わせを保持し、[`IoErrorKind`](#ioerrorkind) が抽象化された原因分類、[`IoResult<T>`](#ioresultt) が `Result<T, IoError>` の型エイリアスを表します。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::{IoError, IoErrorKind, IoResult}` でも再公開）
* **対応する .NET 11 型：** `System.IO.IOException`（および派生例外 `FileNotFoundException`, `DirectoryNotFoundException`, `EndOfStreamException` 等）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外スローを廃止し `Result<T, IoError>` で返却：** `dotrs` は `panic = "abort"` 環境向けに設計されているため、`FileNotFoundException` や `IOException` 等の例外を送出せず、すべての失敗を `IoResult<T>`（`Result<T, IoError>`）として返します。
> * **ヒープ確保なしの軽量構造と完全 `const fn` API：** `IoError` のメッセージは `&'static str`（`Option<&'static str>`）として保持され、ヒープへの文字列確保を行いません。`new`・`from_os_error`・`kind`・`raw_os_error`・`message` のすべてが `const fn` として定義されています。
> * **詳細エラー分類の統合：** .NET では例外クラス階層（`UnauthorizedAccessException`, `EndOfStreamException`, `OperationCanceledException`, `TimeoutException` 等）で表現されるエラー要因を、単一の列挙型 `IoErrorKind`（23 バリアント）で統一的に分岐できます。
> * **非同期エラーからの自動変換：** `From<OperationCanceledError>` と `From<TimeoutError>` を実装しているため、非同期 I/O 関数内で `?` 演算子によりシームレスに `IoError` へ変換できます。

---

## 型定義一覧

### `IoError`

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct IoError { /* 内部フィールド非公開 */ }
```

入出力エラーの実体を表す構造体です。エラー分類（`IoErrorKind`）に加え、OS 起因のエラーでは生エラーコード（`Option<u32>`）、`dotrs` 内部やユーザーコードで構築されたエラーでは静的説明文（`Option<&'static str>`）を保持します。

* **導出トレイト：** `Clone`, `Debug`, `PartialEq`, `Eq`
* **トレイト実装：**
  * `impl core::fmt::Display for IoError`
    * メッセージ保持時：`"{kind:?}: {msg}"`（例：`NotFound: 指定ファイルが存在しません`）
    * OS エラーコード保持時：`"{kind:?} (OS error {code})"`（例：`NotFound (OS error 2)`）
    * いずれも未保持の場合：`"{kind:?}"`
  * `impl core::error::Error for IoError`
  * `impl From<OperationCanceledError> for IoError`（`IoErrorKind::OperationCanceled`, メッセージ `"操作はキャンセルされました"` に変換。[`OperationCanceledError`](../../System.Threading/types/OperationCanceledError.md) 参照）
  * `impl From<TimeoutError> for IoError`（`IoErrorKind::TimedOut`, メッセージ `"操作がタイムアウトしました"` に変換。[`TimeoutError`](../../System.Threading/types/TaskCombinatorTypes.md) 参照）

### `IoErrorKind`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum IoErrorKind {
    NotFound,
    PermissionDenied,
    AlreadyExists,
    DirectoryNotEmpty,
    BrokenPipe,
    ConnectionRefused,
    ConnectionReset,
    ConnectionAborted,
    NotConnected,
    AddrInUse,
    AddrNotAvailable,
    HostNotFound,
    TimedOut,
    OperationCanceled,
    WouldBlock,
    Interrupted,
    AuthenticationFailed,
    InvalidData,
    InvalidInput,
    InvalidUtf8,
    UnexpectedEof,
    WriteZero,
    Other,
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

#### バリアント一覧

| バリアント | ペイロード | 意味 / 発生条件 |
| :--- | :--- | :--- |
| `NotFound` | なし | ファイル・ディレクトリ・エントリ等が見つからない |
| `PermissionDenied` | なし | アクセス権限不足により操作が拒否された |
| `AlreadyExists` | なし | 既に存在するファイルやリソースを新規作成しようとした |
| `DirectoryNotEmpty` | なし | 空でないディレクトリを非再帰的に削除しようとした |
| `BrokenPipe` | なし | 読み取り側が閉じられたパイプやソケットへ書き込もうとした |
| `ConnectionRefused` | なし | 接続先ホスト/ポートにより接続が拒否された |
| `ConnectionReset` | なし | ピアによって接続がリセットされた |
| `ConnectionAborted` | なし | 接続がローカルまたはネットワーク上で中断された |
| `NotConnected` | なし | 未接続のソケットやストリームに対して送受信を試みた |
| `AddrInUse` | なし | 指定されたアドレス/ポートが既に使用されている |
| `AddrNotAvailable` | なし | 指定されたローカルアドレスが利用できない |
| `HostNotFound` | なし | 名前解決（DNS 等）で対象ホストが見つからない |
| `TimedOut` | なし | 操作が規定時間内に完了せずタイムアウトした |
| `OperationCanceled` | なし | キャンセルトークン等により操作がキャンセルされた |
| `WouldBlock` | なし | ノンブロッキング操作が即座に完了せず待機が必要 |
| `Interrupted` | なし | OS シグナル等によりシステムコールが一時中断された（リトライ可能） |
| `AuthenticationFailed` | なし | TLS・プロキシ・認証処理に失敗した |
| `InvalidData` | なし | 受信データや形式がプロトコル/仕様上不正である |
| `InvalidInput` | なし | 呼び出し元の引数やパラメータが不正である |
| `InvalidUtf8` | なし | 読み取りデータに有効な UTF-8 ではないバイト列が含まれている |
| `UnexpectedEof` | なし | 要求バイト数を読み切る前にストリーム終端（EOF）へ到達した |
| `WriteZero` | なし | 書き込み呼び出しが `Ok(0)` を返し書き込みが進まなかった |
| `Other` | なし | 上記のいずれにも分類されないその他のエラー |

### `IoResult<T>`

```rust
pub type IoResult<T> = Result<T, IoError>;
```

`dotrs::System::IO` 全体で返り値として使用される `Result<T, IoError>` の型エイリアスです。

---

## メソッド一覧

`IoError` が提供する公開メソッド一覧です（`IoErrorKind` および `IoResult<T>` に固有メソッドはありません）。

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new IOException(string)` | `Self` | `IoErrorKind` と静的メッセージからエラーを生成します（`const fn`） | [例](../../../examples/System.IO/types/IoError.md#ioerror_new) |
| `from_os_error` | `Marshal.GetExceptionForHR` 相当 | `Self` | OS の生エラーコードから原因を自動分類して生成します（`const fn`） | [例](../../../examples/System.IO/types/IoError.md#ioerror_from_os_error) |
| `kind` | 派生例外型判定に相当 | `IoErrorKind` | エラー分類（`IoErrorKind`）を返します（`const fn`） | [例](../../../examples/System.IO/types/IoError.md#ioerror_kind) |
| `raw_os_error` | `Exception.HResult` 相当 | `Option<u32>` | OS 由来のエラーコード（存在する場合）を返します（`const fn`） | [例](../../../examples/System.IO/types/IoError.md#ioerror_raw_os_error) |
| `message` | `Exception.Message` | `Option<&'static str>` | `IoError::new` 等で設定された静的メッセージを返します（`const fn`） | [例](../../../examples/System.IO/types/IoError.md#ioerror_message) |

---

## メソッド詳細

### ioerror_new
[コード例を見る](../../../examples/System.IO/types/IoError.md#ioerror_new)

```rust
pub const fn new(kind: IoErrorKind, message: &'static str) -> Self
```

指定したエラー分類 `kind` と静的説明メッセージ `message` を持つ `IoError` を生成します。`os_code` は `None` に設定されます。`const` コンテキストでも呼び出せます。

* **引数：**
  * `kind: IoErrorKind` — エラーの分類
  * `message: &'static str` — 静的ライフタイムを持つ説明メッセージ
* **戻り値：** 指定された種別とメッセージを保持する `IoError`

### ioerror_from_os_error
[コード例を見る](../../../examples/System.IO/types/IoError.md#ioerror_from_os_error)

```rust
pub const fn from_os_error(code: u32) -> Self
```

プラットフォーム層（`dotrs_pal::classify_os_error`）を通じて OS の生エラーコード `code` を `IoErrorKind` へ自動分類し、`os_code` に `Some(code)` を格納した `IoError` を生成します。`message` は `None` に設定されます。`const` コンテキストでも評価可能です。

* **引数：**
  * `code: u32` — OS が返したエラーコード（Windows の Win32 エラーコード、Linux の `errno` 値等）
* **戻り値：** 分類された `IoErrorKind` と元の `code` を保持する `IoError`
* **境界挙動：** 定義済み分類に該当しないエラーコードが渡された場合、`kind()` は `IoErrorKind::Other` になり、`raw_os_error()` には元の `Some(code)` がそのまま保持されます

### ioerror_kind
[コード例を見る](../../../examples/System.IO/types/IoError.md#ioerror_kind)

```rust
pub const fn kind(&self) -> IoErrorKind
```

このエラーの分類（`IoErrorKind`）を返します。`match` 式で原因に応じたリカバリや再試行判定を行う際に使用します。

* **引数：** なし
* **戻り値：** このエラーの `IoErrorKind`

### ioerror_raw_os_error
[コード例を見る](../../../examples/System.IO/types/IoError.md#ioerror_raw_os_error)

```rust
pub const fn raw_os_error(&self) -> Option<u32>
```

OS エラーに由来する `IoError` の場合に元の生エラーコードを返します。

* **引数：** なし
* **戻り値：** `IoError::from_os_error` 等で生成された場合は `Some(code)`、`IoError::new` 等で生成された場合は `None`

### ioerror_message
[コード例を見る](../../../examples/System.IO/types/IoError.md#ioerror_message)

```rust
pub const fn message(&self) -> Option<&'static str>
```

このエラーに設定されている静的説明メッセージを返します。

* **引数：** なし
* **戻り値：** `IoError::new` や `From` 変換で生成された場合は `Some(msg)`、`IoError::from_os_error` で生成された場合は `None`
