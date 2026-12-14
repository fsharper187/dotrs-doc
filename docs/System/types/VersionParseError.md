[仕様トップ](../../index.md) > [System](../index.md) > VersionParseError ｜ [この型のコード例一覧へ](../../../examples/System/types/VersionParseError.md)

# VersionParseError

[`Version::parse`](../Version.md#parse) および [`SemVer::parse`](../SemVer.md#parse)（ならびにそれぞれの `FromStr` 実装）で発生する構文解析エラー列挙型です。

* **名前空間：** `dotrs::System`
* **対応する .NET 11 型：** `System.FormatException` / `System.ArgumentException`（パース失敗エラーの専用型）
* **必要な Cargo Feature：** `なし（常時有効）`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> `.NET` の `Version.Parse` は不正入力に対して `ArgumentNullException`・`ArgumentException`・`FormatException`・`OverflowException` の複数例外を送出しますが、`dotrs` では例外を廃止し、パニックしない 5 バリアントの `Copy` 列挙型 `VersionParseError` で原因を明確に分類します。

## バリアント一覧

| バリアント | `Display` メッセージ | 発生条件 |
| :--- | :--- | :--- |
| `Empty` | `"バージョン文字列が空です"` | 入力文字列が空、または空白文字のみの場合 |
| `InvalidComponentCount` | `"バージョン文字列の要素数が不正です"` | `Version` で `.` 区切りの要素数が 1 以下または 5 以上の場合、`SemVer` でコア部の要素数が 3 以外の場合 |
| `InvalidNumber` | `"バージョン番号の数値形式が不正です"` | 数値要素が空、ASCII 数字以外の文字を含む、`u32`/`u64` オーバーフロー、または `SemVer` のコア部における先行ゼロ（例：`01`）が検出された場合 |
| `InvalidPreRelease` | `"プレリリース識別子の形式が不正です"` | `SemVer` の `-` 以降のプレリリース識別子が空、許可文字（ASCII 英数字・`-`）以外を含む、または数値識別子に先行ゼロがある場合 |
| `InvalidBuildMetadata` | `"ビルドメタデータの形式が不正です"` | `SemVer` の `+` 以降のビルドメタデータが空、または許可文字（ASCII 英数字・`-`）以外の文字を含む場合 |

## 実装トレイト

* `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`
* `core::fmt::Display`
* `core::error::Error`
