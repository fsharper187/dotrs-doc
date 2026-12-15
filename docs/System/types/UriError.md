[仕様トップ](../../index.md) > [System](../index.md) > UriError ｜ [この型のコード例一覧へ](../../../examples/System/types/UriError.md)

# UriError

[`Uri`](../Uri.md)・[`UriBuilder`](../UriBuilder.md)・[`QueryParams`](./QueryParams.md) の解析、構築、パーセントデコード、および `file://` URI とローカルパスの相互変換時に発生するエラー列挙型です。

* **名前空間：** `dotrs::System`（`dotrs::prelude` にも再公開）
* **対応する .NET 11 型：** `System.UriFormatException`
* **必要な Cargo Feature：** `net`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> `.NET` では不正な URI 文字列や変換失敗に対して `UriFormatException`（または `ArgumentException` / `InvalidOperationException`）を送出しますが、`dotrs` ではパニックを完全に排した 10 バリアントの `Copy` 列挙型 `UriError` により、呼び出し側が原因別に安全な分岐処理を記述できます。

## バリアント一覧

| バリアント | `Display` メッセージ | 発生条件 |
| :--- | :--- | :--- |
| `Empty` | `"URI が空です"` | `Uri::parse` に空文字列が渡された場合 |
| `MissingScheme` | `"URI スキーム ('://') が含まれていません"` | `"://"` が含まれない場合、または `UriBuilder::build` でスキームが空の場合 |
| `InvalidScheme` | `"URI スキームの形式が不正です"` | スキーム先頭が ASCII 英字でない、または残りに ASCII 英数字・`+`・`-`・`.` 以外の文字を含む場合 |
| `EmptyHost` | `"URI のホスト名が空です"` | `"file"` 以外のスキームでホスト部が空の場合 |
| `InvalidHost` | `"URI のホスト名または IPv6 アドレスが不正です"` | ブラケットなし IPv6、不正な IPv6 構文、余剰な `[` / `]`、または `UriBuilder` のホスト部への禁止文字（`/`, `?`, `#`, `@`）混入時 |
| `InvalidPort` | `"URI のポート番号が不正です"` | `:` の後の空でないポート文字列が `u16`（`0..=65535`）として解析できない場合（RFC 3986 §3.2.3 に基づき空ポート `:` はポート省略として正規化） |
| `InvalidCharacter` | `"URI に使用できない制御文字または空白が含まれています"` | `0x00..=0x20` / `0x7F`（CRLF・タブ・空白等）の検出時、または `UriBuilder` の `user_info`・`path`・`query` への区切り文字混入時 |
| `InvalidPercentEncoding` | `"パーセントエンコーディング ('%XX') が不正です"` | `'%'` の後に 2 桁の有効な 16 進数文字が続かない場合 |
| `InvalidUtf8` | `"パーセントデコード結果が有効な UTF-8 ではありません"` | パーセントデコード後のバイト列が有効な UTF-8 として解釈できない場合 |
| `InvalidFilePath` | `"ファイルパスと file:// URI の相互変換に失敗しました"` | `Uri::from_file_path` / `Uri::to_file_path` で相対パス、不正な UNC、非 `file://` スキーム、制御文字・`%00`・区切り文字混入等が検出された場合 |

## 実装トレイト

* `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`
* `core::fmt::Display`
* `core::error::Error`
