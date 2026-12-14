[仕様トップ](../../index.md) > [System.Logging](../index.md) > LogRecord ｜ [この型のコード例一覧へ](../../../examples/System.Logging/types/LogRecord.md)

# LogRecord

1 件の構造化ログイベントを表す、ヒープ割り当てを行わない（ゼロ確保の）ログレコード構造体です。

* **名前空間：** `dotrs::System::Logging`（エイリアス：`dotrs::System::Diagnostics::Logging`）
* **対応する .NET 11 型：** なし（dotrs 独自拡張）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点**
> * .NET 11 の `ILogger.Log` は状態オブジェクト `TState` とフォーマット関数を分離して受け渡しますが、`dotrs` では Rust の `core::fmt::Arguments<'a>`（`format_args!(...)`）、借用文字列ターゲット、任意タイムスタンプ、構造化キー・バリューペアのスライスを 1 つの軽量な値型 `LogRecord<'a>` へ集約しています。
> * すべてのフィールドは借用または `Copy` 型で構成されており、`Clone` および `Copy` を実装しています。

## 型定義・公開フィールド一覧

```rust
#[derive(Clone, Copy, Debug)]
pub struct LogRecord<'a> {
    pub level: LogLevel,
    pub target: &'a str,
    pub message: fmt::Arguments<'a>,
    pub timestamp: Option<UtcDateTime>,
    pub key_values: &'a [(&'a str, &'a str)],
}
```

| フィールド | 型 | 既定値（`new` 時） | 説明 |
| :--- | :--- | :--- | :--- |
| `level` | [`LogLevel`](./LogLevel.md) | 引数 `level` | ログイベントの重要度レベル |
| `target` | `&'a str` | 引数 `target` | 発生元モジュールやコンポーネントを表すターゲット名（空文字可） |
| `message` | `core::fmt::Arguments<'a>` | 引数 `message` | `format_args!(...)` 等で構築されたフォーマット済みメッセージ本文 |
| `timestamp` | `Option<UtcDateTime>` | `None` | 明示的な UTC 時刻（[`UtcDateTime`](../../System/UtcDateTime.md)）。`None` 時は出力側が現在時刻を補完します |
| `key_values` | `&'a [(&'a str, &'a str)]` | `&[]` | 構造化ログとして付帯する `(キー, 値)` ペアのスライス |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | なし（dotrs 独自拡張） | `Self` | レベル・ターゲット・メッセージから `LogRecord<'a>` を生成します | [例](../../../examples/System.Logging/types/LogRecord.md#new) |
| `with_timestamp` | なし（dotrs 独自拡張） | `Self` | 明示的な [`UtcDateTime`](../../System/UtcDateTime.md) タイムスタンプを設定します | [例](../../../examples/System.Logging/types/LogRecord.md#with_timestamp) |
| `with_key_values` | なし（dotrs 独自拡張） | `Self` | 構造化キー・バリュー属性スライスを設定します | [例](../../../examples/System.Logging/types/LogRecord.md#with_key_values) |

## メソッド詳細

### new

[コード例を見る](../../../examples/System.Logging/types/LogRecord.md#new)

```rust
pub const fn new(level: LogLevel, target: &'a str, message: fmt::Arguments<'a>) -> Self
```

指定されたログレベル・ターゲット名・メッセージ本文から新しい `LogRecord<'a>` を生成します。`const fn` のため定数文脈でも構築可能です。

* **引数：**
  * `level: LogLevel`: ログの重要度レベル。
  * `target: &'a str`: ログ発生元の識別名（例：`"http.server"`）。空文字列 `""` も指定可能です。
  * `message: fmt::Arguments<'a>`: `core::format_args!(...)` で生成したメッセージ。
* **戻り値：** `timestamp = None`、`key_values = &[]` で初期化された `LogRecord<'a>`。

### with_timestamp

[コード例を見る](../../../examples/System.Logging/types/LogRecord.md#with_timestamp)

```rust
pub const fn with_timestamp(mut self, ts: UtcDateTime) -> Self
```

ログレコードへ明示的な UTC タイムスタンプを設定します。主に決定論的な出力検証や過去イベントの再記録に利用します。

* **引数：**
  * `ts: UtcDateTime`: 設定する UTC 日時（[`UtcDateTime`](../../System/UtcDateTime.md)）。
* **戻り値：** `timestamp` が `Some(ts)` に設定された `LogRecord<'a>`。

### with_key_values

[コード例を見る](../../../examples/System.Logging/types/LogRecord.md#with_key_values)

```rust
pub const fn with_key_values(mut self, kvs: &'a [(&'a str, &'a str)]) -> Self
```

構造化ログとして出力するキーと値のペア配列スライスを設定します。

* **引数：**
  * `kvs: &'a [(&'a str, &'a str)]`: `(キー, 値)` タプルの借用スライス。
* **戻り値：** `key_values` が `kvs` に設定された `LogRecord<'a>`。
* **境界挙動：** スライスが空 `&[]` の場合、構造化属性は何も出力されません。[`ConsoleLogger`](../ConsoleLogger.md) で整形する際は、値に空白・制御文字・`"`・`\`・`=` が含まれる場合および空文字の場合に自動的にクォートおよびエスケープされます。
