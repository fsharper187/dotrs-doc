[仕様トップ](../../index.md) > [System.Diagnostics](../index.md) > ProcessEncoding ｜ [この型のコード例一覧へ](../../../examples/System.Diagnostics/types/ProcessEncoding.md)

# ProcessEncoding

子プロセスの標準出力・標準エラー出力バイト列をデコード、あるいは標準入力へ渡す文字列をエンコードする際に用いる明示的文字コード指定型です。`feature = "encoding"` を併用すると [`System::Text::Encoding`](../../System.Text/Encoding.md) の全 13 エンコーディングと双方向に統合されます。

* **名前空間：** `dotrs::System::Diagnostics`（`dotrs::prelude::ProcessEncoding` でも再公開）
* **対応する .NET 11 型：** `System.Diagnostics.ProcessStartInfo.StandardOutputEncoding` / `System.Text.Encoding` 相当（`dotrs` 独自型）
* **必要な Cargo Feature：** `process`（`from_encoding`・`to_encoding`・`From` / `TryFrom` 変換は `encoding` feature 併用時に有効）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **生バイト保持と遅延デコード：** .NET では起動前に `StandardOutputEncoding` を指定しますが、`dotrs` では [`ProcessOutput`](./ProcessOutput.md) が生バイト列（`Vec<u8>`）を保持し、デコード時に `ProcessEncoding` を明示指定します。
> * **BOM なし UTF-16LE や CP932 等の実用プリセット：** Windows の `wsl.exe --status` 等が出力する BOM なし UTF-16LE（`Utf16Le`）、コンソールコードページ（`Console`）、Shift-JIS / EUC-JP / ISO-2022-JP / IBM EBCDIC（`CP930` / `CP939`）の定数を標準提供します。
> * **`encoding` feature による純粋 Rust エンコーダ統合：** `encoding` feature 無効時でも UTF-8 / UTF-16 / ASCII / Latin-1 と OS コードページデコードが動作し、`encoding` feature 有効時は [`Encoding`](../../System.Text/Encoding.md) と `From` / `TryFrom` で相互変換して全対応文字コードの厳密・非厳密双方向変換を行えます（[`EncodingError`](../../System.Text/types/EncodingError.md) は自動で [`IoError`](../../System.IO/types/IoError.md) へ変換されます）。

## バリアント一覧

| バリアント | ペイロード | 説明 |
| :--- | :--- | :--- |
| `Utf8`（`#[default]`） | なし | UTF-8（先頭に UTF-8 BOM `0xEF 0xBB 0xBF` がある場合は除去） |
| `Utf16Le` | なし | UTF-16 リトルエンディアン（先頭 BOM `0xFF 0xFE` があれば除去） |
| `Utf16Be` | なし | UTF-16 ビッグエンディアン（先頭 BOM `0xFE 0xFF` があれば除去） |
| `Console` | なし | 現在の OS コンソール出力コードページ（日本語 Windows 環境では既定で CP932） |
| `CodePage` | `u32` | 明示的な Windows コードページ番号（例: `932`, `51932`, `65001`） |

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `SHIFT_JIS` | `ProcessEncoding` | `ProcessEncoding::CodePage(932)`（日本語 Shift-JIS / Windows-31J） |
| `ASCII` | `ProcessEncoding` | `ProcessEncoding::CodePage(20127)`（US-ASCII） |
| `LATIN1` | `ProcessEncoding` | `ProcessEncoding::CodePage(28591)`（Latin-1 / ISO-8859-1） |
| `ISO_2022_JP` | `ProcessEncoding` | `ProcessEncoding::CodePage(50220)`（ISO-2022-JP / JIS） |
| `EUC_JP` | `ProcessEncoding` | `ProcessEncoding::CodePage(51932)`（EUC-JP） |
| `CP930` | `ProcessEncoding` | `ProcessEncoding::CodePage(930)`（IBM EBCDIC カタカナ拡張 / CCSID 290+300） |
| `CP939` | `ProcessEncoding` | `ProcessEncoding::CodePage(939)`（IBM EBCDIC 英小文字拡張 / CCSID 1027+300） |

## トレイト実装（`feature = "encoding"` 有効時）

| トレイト | 変換方向 | 挙動 |
| :--- | :--- | :--- |
| `From<Encoding>` | [`Encoding`](../../System.Text/Encoding.md) → `ProcessEncoding` | `Self::from_encoding(encoding)` を呼び出して対応するバリアントへ無失敗変換します |
| `TryFrom<ProcessEncoding>` | `ProcessEncoding` → [`Encoding`](../../System.Text/Encoding.md) | `Error = IoError`。`to_encoding()` が `Some(enc)` なら `Ok(enc)`、`None` の場合は `IoErrorKind::InvalidInput` を返します |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_encoding` | 独自拡張（`encoding` feature） | `Self` | [`Encoding`](../../System.Text/Encoding.md) から `ProcessEncoding` を構築します（`const fn`） | [例](../../../examples/System.Diagnostics/types/ProcessEncoding.md#from_encoding) |
| `to_encoding` | 独自拡張（`encoding` feature） | `Option<`[`Encoding`](../../System.Text/Encoding.md)`>` | 対応する [`Encoding`](../../System.Text/Encoding.md) へ解決します | [例](../../../examples/System.Diagnostics/types/ProcessEncoding.md#to_encoding) |
| `decode` | `Encoding.GetString(byte[])` 相当 | [`IoResult`](../../System.IO/types/IoError.md)`<String>` | 指定エンコーディングでバイト列を厳密にデコードします | [例](../../../examples/System.Diagnostics/types/ProcessEncoding.md#decode) |
| `decode_lossy` | 置換フォールバックデコード相当 | `String` | 不正バイト列を `U+FFFD` へ置換してデコードします | [例](../../../examples/System.Diagnostics/types/ProcessEncoding.md#decode_lossy) |
| `encode` | `Encoding.GetBytes(string)` 相当 | [`IoResult`](../../System.IO/types/IoError.md)`<Vec<u8>>` | 指定エンコーディングで文字列を厳密にエンコードします | [例](../../../examples/System.Diagnostics/types/ProcessEncoding.md#encode) |
| `encode_lossy` | 置換フォールバックエンコード相当 | `Vec<u8>` | 表現できない文字を代替バイトへ置換してエンコードします | [例](../../../examples/System.Diagnostics/types/ProcessEncoding.md#encode_lossy) |

## メソッド詳細

### from_encoding
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessEncoding.md#from_encoding)

```rust
#[cfg(feature = "encoding")]
pub const fn from_encoding(encoding: Encoding) -> Self
```

[`System::Text::Encoding`](../../System.Text/Encoding.md) から対応する `ProcessEncoding` を構築します。`Utf8` / `Utf8Bom` は `Utf8`、`Utf16Le` / `Utf16Be` は同名バリアント、`Utf32Le` は `CodePage(12000)`、`Utf32Be` は `CodePage(12001)`、その他は各定数コードページへ対応付けられます。

* **引数：** `encoding` — 変換元の [`Encoding`](../../System.Text/Encoding.md)
* **戻り値：** 対応する `ProcessEncoding`

### to_encoding
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessEncoding.md#to_encoding)

```rust
#[cfg(feature = "encoding")]
pub fn to_encoding(self) -> Option<Encoding>
```

`ProcessEncoding` を対応する [`System::Text::Encoding`](../../System.Text/Encoding.md) へ解決します。`Console` の場合は現在の OS コンソールコードページから `Encoding::from_code_page` で解決します。

* **引数：** なし
* **戻り値：** 対応する [`Encoding`](../../System.Text/Encoding.md) が存在すれば `Some(Encoding)`、非対応の OS 固有コードページであれば `None`

### decode
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessEncoding.md#decode)

```rust
pub fn decode(self, bytes: &[u8]) -> IoResult<String>
```

指定されたエンコーディングで `bytes` を厳密に UTF-8 `String` へデコードします。`encoding` feature が有効で `to_encoding()` が `Some` の場合は [`Encoding::decode`](../../System.Text/Encoding.md#decode) に委譲し、[`EncodingError`](../../System.Text/types/EncodingError.md) を [`IoError`](../../System.IO/types/IoError.md) へ変換して返します。

* **引数：** `bytes` — デコード対象の生バイトスライス
* **戻り値：** デコード済み文字列 `String`
* **エラー条件：** 不正なバイト列や奇数長の UTF-16・不正サロゲートを含む場合は `IoErrorKind::InvalidUtf8` または `IoErrorKind::InvalidData`、非対応コードページや OS デコード失敗時は対応する [`IoError`](../../System.IO/types/IoError.md) を返します。

### decode_lossy
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessEncoding.md#decode_lossy)

```rust
pub fn decode_lossy(self, bytes: &[u8]) -> String
```

不正なバイト列や不正サロゲートが含まれていてもエラーにせず、置換文字（`U+FFFD`）へ置き換えて `String` を返します。先頭 BOM がある `Utf8` / `Utf16Le` / `Utf16Be` では BOM が除去されます。

* **引数：** `bytes` — デコード対象の生バイトスライス
* **戻り値：** デコード済み文字列 `String`

### encode
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessEncoding.md#encode)

```rust
pub fn encode(self, text: &str) -> IoResult<Vec<u8>>
```

指定されたエンコーディングで `text` を厳密にバイト列へエンコードします。`encoding` feature が有効な場合は対応する全 [`Encoding`](../../System.Text/Encoding.md)（Shift-JIS・EUC-JP・ISO-2022-JP・CP930・CP939・UTF-32 等を含む）へエンコードでき、無効時は UTF-8・UTF-16LE/BE・ASCII・Latin-1 をインライン処理します。

* **引数：** `text` — エンコード対象の UTF-8 文字列スライス
* **戻り値：** エンコードされたバイト列 `Vec<u8>`
* **エラー条件：** 対象文字集合で表現できない文字が含まれる場合は `IoErrorKind::InvalidData`、指定コードページがエンコード非対応（または `encoding` feature が未有効）の場合は `IoErrorKind::InvalidInput` を返します。

### encode_lossy
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessEncoding.md#encode_lossy)

```rust
pub fn encode_lossy(self, text: &str) -> Vec<u8>
```

指定されたエンコーディングで `text` をバイト列へエンコードします。対象文字集合で表現できない文字や非対応コードページが含まれる場合もエラーにせず、代替バイト（`'?'` 等）へ置き換えて返します。

* **引数：** `text` — エンコード対象の UTF-8 文字列スライス
* **戻り値：** エンコードされたバイト列 `Vec<u8>`
