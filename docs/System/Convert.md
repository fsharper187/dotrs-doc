[仕様トップ](../index.md) > [System](./index.md) > Convert ｜ [このクラスのコード例一覧へ](../../examples/System/Convert.md)

# Convert

任意のバイト列とテキスト表現（標準 Base64・URL 安全 Base64Url・16 進文字列）の相互変換を提供する静的ユーティリティ型です。

* **名前空間：** `dotrs::System::Convert`（`dotrs::prelude::Convert` でも再公開）
* **対応する .NET 11 型：** `System.Convert`（Base64 / Base64Url / Hex 変換 API 群）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **提供範囲：** 本型はバイナリ⇔テキスト変換（Base64、Base64Url、Hex）に特化しています。プリミティブ数値や日時・文字列間の変換は、Rust 標準の `FromStr` / `TryFrom` や `UtcDateTime::parse_iso8601` 等の各型メソッドを使用してください。
> * **例外廃止と `ConvertError` 返却：** デコード関数（`from_base64`, `from_base64_url`, `from_hex`）は `FormatException` を送出せず、`Result<Vec<u8>, ConvertError>` を返します。
> * **RFC 4648 に基づく厳格なパディング検証：** `from_base64` および `from_base64_url` は、パディング位置・個数（最大 2 個）に加えて、最終量子内の未使用下位ビットがすべてゼロであるか（canonical encoding）も検証し、違反時は [`ConvertError::InvalidPadding`](./types/ConvertError.md) を返します。
> * **Base64Url の標準搭載：** RFC 4648 §5 の Base64Url 変換（`to_base64_url_string` / `from_base64_url`）を備えており、`from_base64_url` はパディング `=` あり・なし双方を受理します。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `to_base64_string(bytes)` | `Convert.ToBase64String` | `String` | RFC 4648 標準 Base64 文字列（`=` あり）へ変換 | [例](../../examples/System/Convert.md#to_base64_string) |
| `from_base64(text)` | `Convert.FromBase64String` | `Result<Vec<u8>, `[`ConvertError`](./types/ConvertError.md)`>` | RFC 4648 標準 Base64 をデコード | [例](../../examples/System/Convert.md#from_base64) |
| `to_base64_url_string(bytes)` | `Base64Url.EncodeToString` 相当 | `String` | URL 安全 Base64Url（`=` なし）へ変換 | [例](../../examples/System/Convert.md#to_base64_url_string) |
| `from_base64_url(text)` | `Base64Url.DecodeFromChars` 相当 | `Result<Vec<u8>, `[`ConvertError`](./types/ConvertError.md)`>` | Base64Url（`=` あり・なし両対応）をデコード | [例](../../examples/System/Convert.md#from_base64_url) |
| `to_hex_string(bytes)` | `Convert.ToHexString` | `String` | 大文字 16 進文字列へ変換 | [例](../../examples/System/Convert.md#to_hex_string) |
| `to_hex_string_lower(bytes)` | `Convert.ToHexStringLower` | `String` | 小文字 16 進文字列へ変換 | [例](../../examples/System/Convert.md#to_hex_string_lower) |
| `from_hex(text)` | `Convert.FromHexString` | `Result<Vec<u8>, `[`ConvertError`](./types/ConvertError.md)`>` | 16 進文字列をバイト列へデコード | [例](../../examples/System/Convert.md#from_hex) |

---

## メソッド詳細

### to_base64_string

[コード例を見る](../../examples/System/Convert.md#to_base64_string)

```rust
pub fn to_base64_string(bytes: &[u8]) -> String
```

RFC 4648 標準アルファベット（`A-Z`, `a-z`, `0-9`, `+`, `/`）を使用し、4 文字単位となるよう末尾にパディング `=` を付与した Base64 文字列を生成します。

* **引数：**
  * `bytes: &[u8]` — エンコード対象のバイト列
* **戻り値：** Base64 エンコードされた `String`
* **境界挙動：** 空スライス `&[]` に対しては空文字列 `""` を返します。

### from_base64

[コード例を見る](../../examples/System/Convert.md#from_base64)

```rust
pub fn from_base64(text: &str) -> Result<Vec<u8>, ConvertError>
```

RFC 4648 標準 Base64 文字列をデコードしてバイト列を返します。入力中の ASCII 空白文字（`' '`, `'\t'`, `'\r'`, `'\n'`）は自動的に無視して連結デコードします。

* **引数：**
  * `text: &str` — デコード対象の標準 Base64 文字列
* **戻り値：** 成功時は `Ok(Vec<u8>)`、失敗時は `Err(`[`ConvertError`](./types/ConvertError.md)`)`
* **エラー条件 / 境界挙動：**
  * 空白除去後が空文字列の場合は `Ok(Vec::new())` を返します。
  * アルファベットおよび `=` 以外の文字（Base64Url の `-`, `_` 等）を含む場合は `ConvertError::InvalidCharacter`。
  * 空白除去後の長さが 4 の倍数でない場合は `ConvertError::InvalidLength`。
  * `=` が 3 文字以上ある・途中に現れる・非パディング残余ビットが非ゼロ（例：`"AB=="`, `"AAB="`, `"===="`）場合は `ConvertError::InvalidPadding`。

### to_base64_url_string

[コード例を見る](../../examples/System/Convert.md#to_base64_url_string)

```rust
pub fn to_base64_url_string(bytes: &[u8]) -> String
```

RFC 4648 §5 の URL 安全 Base64Url アルファベット（`+` の代わりに `-`、`/` の代わりに `_`）を使用し、パディング `=` を付与しない文字列へ変換します。JWT や URL クエリパラメータ等への埋め込みに適しています。

* **引数：**
  * `bytes: &[u8]` — エンコード対象のバイト列
* **戻り値：** パディングなし Base64Url `String`
* **境界挙動：** 空スライス `&[]` に対しては空文字列 `""` を返します。

### from_base64_url

[コード例を見る](../../examples/System/Convert.md#from_base64_url)

```rust
pub fn from_base64_url(text: &str) -> Result<Vec<u8>, ConvertError>
```

Base64Url 文字列をデコードします。パディング `=` が付いていない形式と付いている形式の双方を受理します。`from_base64` とは異なり、空白文字の自動読み飛ばしは行いません。

* **引数：**
  * `text: &str` — デコード対象の Base64Url 文字列
* **戻り値：** 成功時は `Ok(Vec<u8>)`、失敗時は `Err(`[`ConvertError`](./types/ConvertError.md)`)`
* **エラー条件 / 境界挙動：**
  * 空文字列 `""` の場合は `Ok(Vec::new())` を返します。
  * Base64Url アルファベット（`A-Z`, `a-z`, `0-9`, `-`, `_`）および `=` 以外の文字（標準 Base64 の `+`, `/` や空白等）を含む場合は `ConvertError::InvalidCharacter`。
  * `=` を含むにもかかわらず全体の長さが 4 の倍数でない場合は `ConvertError::InvalidPadding`。
  * `text.len() % 4 == 1` の場合は Base64 表現として成立しないため `ConvertError::InvalidLength`。
  * `=` の位置や個数が不正、または残余ビットが非ゼロの場合は `ConvertError::InvalidPadding`。

### to_hex_string

[コード例を見る](../../examples/System/Convert.md#to_hex_string)

```rust
pub fn to_hex_string(bytes: &[u8]) -> String
```

バイト列の各バイトを 2 桁の大文字 16 進文字（`0-9A-F`）に変換して連結します。

* **引数：**
  * `bytes: &[u8]` — エンコード対象のバイト列
* **戻り値：** 要素数 `bytes.len() * 2` の大文字 16 進 `String`
* **境界挙動：** 空スライス `&[]` に対しては空文字列 `""` を返します。

### to_hex_string_lower

[コード例を見る](../../examples/System/Convert.md#to_hex_string_lower)

```rust
pub fn to_hex_string_lower(bytes: &[u8]) -> String
```

バイト列の各バイトを 2 桁の小文字 16 進文字（`0-9a-f`）に変換して連結します。

* **引数：**
  * `bytes: &[u8]` — エンコード対象のバイト列
* **戻り値：** 要素数 `bytes.len() * 2` の小文字 16 進 `String`
* **境界挙動：** 空スライス `&[]` に対しては空文字列 `""` を返します。

### from_hex

[コード例を見る](../../examples/System/Convert.md#from_hex)

```rust
pub fn from_hex(text: &str) -> Result<Vec<u8>, ConvertError>
```

16 進文字列（大文字 `A-F`・小文字 `a-f` 混在可）を 2 文字 1 バイトとしてデコードします。空白文字や `"0x"` プレフィックスの読み飛ばしは行いません。

* **引数：**
  * `text: &str` — デコード対象の 16 進文字列
* **戻り値：** 成功時は `Ok(Vec<u8>)`、失敗時は `Err(`[`ConvertError`](./types/ConvertError.md)`)`
* **エラー条件 / 境界挙動：**
  * 空文字列 `""` の場合は `Ok(Vec::new())` を返します。
  * 長さが奇数（`len % 2 != 0`）の場合は `ConvertError::InvalidLength`。
  * 16 進文字以外の文字を含む場合は `ConvertError::InvalidCharacter`。
