[仕様トップ](../index.md) > [System.Text](./index.md) > EncodingReader ｜ [このクラスのコード例一覧へ](../../examples/System.Text/EncodingReader.md)

# EncodingReader

任意の `Read` ストリームから指定した文字エンコーディング（全 13 種）を逐次デコードし、UTF-8 バイト列または `String` として読み取るジェネリックストリーミングリーダー `EncodingReader<R>` です。下位リーダーの `read` がマルチバイト文字・サロゲートペア・エスケープシーケンス・BOM の途中で分割されても、内部の保留バッファ（最大 8 バイト）とシフト状態で境界をまたいで正しく復元します。

* **名前空間：** `dotrs::System::Text`（`dotrs::prelude::EncodingReader` でも再公開）
* **対応する .NET 11 型：** `System.IO.StreamReader`（文字コード逐次デコード部）
* **必要な Cargo Feature：** `encoding`（既定で有効）

```rust
pub struct EncodingReader<R> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **UTF-8 バイトストリームとしての `Read` 実装：** `EncodingReader<R>` は `dotrs::System::IO::Read` を実装しており、`read(&mut buf)` を呼び出すとデコード済み UTF-8 バイト列を返します。既存の `BufReader` 等と組み合わせて `lines()` や行単位読み取りへそのまま接続できます。
> * **厳密モード（`new`）と置換モード（`new_lossy`）の明示切替：** `new` で生成した場合は不正バイト列・未定義コード・EOF 途切れで即座に [`IoError`](../System.IO/types/IoError.md)（UTF-8 系は `InvalidUtf8`、その他は `InvalidData`）を返します。`new_lossy` の場合は `U+FFFD` へ置換して読み取りを継続します。
> * **BOM 処理の統一挙動：** `EncodingOptions::strip_bom_on_decode` が `true`（既定）の場合、`Utf8` 指定時でも先頭 UTF-8 BOM（`EF BB BF`）を自動検出し除去します（`Utf8Bom`・`Utf16Le`・`Utf16Be`・`Utf32Le`・`Utf32Be` も各 BOM を除去）。1 バイトずつ読み込むストリームでも先頭 BOM 一致中は保留して正確に判定します。
> * **ステートフル符号化・補助漢字のストリーミング対応：** `Iso2022Jp` の `ESC ( B` / `ESC ( J` / `ESC ( I` / `ESC $ B` / `ESC $ @`、`Cp930`/`Cp939` の `SO (0x0E)` / `SI (0x0F)`、および `EucJp` 3 バイト補助漢字（`0x8F`）をチャンク跨ぎで保持し、EBCDIC で `SO` が閉じられないまま EOF に達した場合も厳密モードではエラーとして検出します。
> * **注意（`BufReader` との組合せ・戻り値サイズ保護）：** 下位リーダー `R::read` が要求スライス長を超える不正な読み取りサイズを返した場合、パニックせず `IoErrorKind::InvalidData` を返します。

## 実装トレイト一覧

| トレイト | 型制約 | 提供メソッド / 備考 |
| :--- | :--- | :--- |
| `Read` | `R: Read` | `read`（およびデフォルト実装 `read_exact`, `read_to_end`, `read_to_string`, `take`） |

## メソッド一覧

### 固有メソッド

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new StreamReader(Stream, Encoding)` | `Self` | 既定オプション・厳密モードでリーダーを生成します | [例](../../examples/System.Text/EncodingReader.md#new) |
| `new_lossy` | `DecoderReplacementFallback` 相当 | `Self` | 既定オプション・`U+FFFD` 置換モードでリーダーを生成します | [例](../../examples/System.Text/EncodingReader.md#new_lossy) |
| `with_options` | `new StreamReader(Stream, Encoding, ...)` | `Self` | [`EncodingOptions`](./types/EncodingOptions.md) と厳密/置換モードを指定して生成します | [例](../../examples/System.Text/EncodingReader.md#with_options) |
| `encoding` | `StreamReader.CurrentEncoding` | [`Encoding`](./Encoding.md) | 設定されている入力文字エンコーディングを返します（`const fn`） | [例](../../examples/System.Text/EncodingReader.md#encoding) |
| `into_inner` | 独自拡張 | `R` | リーダーを消費して内部の `R` を取り出します | [例](../../examples/System.Text/EncodingReader.md#into_inner) |
| `read_to_string` | `StreamReader.ReadToEnd` | [`IoResult<usize>`](../System.IO/types/IoError.md) | ストリーム終端まで逐次デコードして `out` へ追記し、読み取った UTF-8 バイト数を返します | [例](../../examples/System.Text/EncodingReader.md#read_to_string) |

### トレイト実装メソッド

| メソッド | 実装トレイト | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `read` | `Read` (`R: Read`) | [`IoResult<usize>`](../System.IO/types/IoError.md) | デコード済み UTF-8 バイト列を `buf` へ読み取ります | [例](../../examples/System.Text/EncodingReader.md#read) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Text/EncodingReader.md#new)

```rust
pub fn new(reader: R, encoding: Encoding) -> Self
```

`EncodingOptions::new()`・厳密モード（`lossy = false`）で `EncodingReader<R>` を生成します。

* **引数：**
  * `reader: R` — エンコード済みバイト列を提供する入力リーダー
  * `encoding: Encoding` — 入力バイト列の文字エンコーディング
* **戻り値：** 新しい `EncodingReader<R>`

### new_lossy
[コード例を見る](../../examples/System.Text/EncodingReader.md#new_lossy)

```rust
pub fn new_lossy(reader: R, encoding: Encoding) -> Self
```

`EncodingOptions::new()`・置換モード（`lossy = true`）で `EncodingReader<R>` を生成します。不正なバイト列・未定義コード・文字境界途中で終了した EOF は `U+FFFD`（UTF-8 `EF BF BD`）へ置き換えられます。

* **引数：**
  * `reader: R` — 入力リーダー
  * `encoding: Encoding` — 入力バイト列の文字エンコーディング
* **戻り値：** 置換モードの `EncodingReader<R>`

### with_options
[コード例を見る](../../examples/System.Text/EncodingReader.md#with_options)

```rust
pub fn with_options(
    reader: R,
    encoding: Encoding,
    options: EncodingOptions,
    lossy: bool,
) -> Self
```

[`EncodingOptions`](./types/EncodingOptions.md)（先頭 BOM 除去の有無、異体字デコード方針 [`GlyphStyle`](./types/GlyphStyle.md)）とエラー時の厳密/置換モードを指定して `EncodingReader<R>` を生成します。

* **引数：**
  * `reader: R` — 入力リーダー
  * `encoding: Encoding` — 入力バイト列の文字エンコーディング
  * `options: EncodingOptions` — デコード動作詳細オプション
  * `lossy: bool` — `true` の場合は不正シーケンスを `U+FFFD` 置換、`false` の場合は即エラー
* **戻り値：** 指定設定の `EncodingReader<R>`

### encoding
[コード例を見る](../../examples/System.Text/EncodingReader.md#encoding)

```rust
pub const fn encoding(&self) -> Encoding
```

このリーダーに設定されている文字エンコーディングを返します。

* **引数：** なし
* **戻り値：** 設定中の [`Encoding`](./Encoding.md)

### into_inner
[コード例を見る](../../examples/System.Text/EncodingReader.md#into_inner)

```rust
pub fn into_inner(self) -> R
```

`EncodingReader<R>` を消費し、内部に保持していた下位リーダー `R` を返します。

* **引数：** なし
* **戻り値：** 内部リーダー `R`
* **境界挙動：** デコード途中で内部バッファに先読み・保留されていた未読データがある場合は破棄されます

### read_to_string
[コード例を見る](../../examples/System.Text/EncodingReader.md#read_to_string)

```rust
// impl<R: Read> EncodingReader<R>
pub fn read_to_string(&mut self, out: &mut String) -> IoResult<usize>
```

下位リーダーが EOF（`read` が `0` を返す）に達するまでチャンク単位で逐次デコードし、有効な UTF-8 文字列を検証したうえで `out` の末尾へ追記します。

* **引数：**
  * `out: &mut String` — デコード結果の追記先文字列バッファ
* **戻り値：** 今回 `out` へ新たに追記した UTF-8 バイト数（`Ok(usize)`）
* **境界挙動：**
  * 下位リーダーの `read` が小刻みなバイト数（例：1 バイトずつ）しか返さなくても、マルチバイト境界・BOM・シフト状態は内部で保持され完全な文字列が得られます。
  * 入力が空または既に EOF 済みの場合、`out` には何も追記せず `Ok(0)` を返します。
* **エラー条件：**
  * 下位リーダーの I/O エラーはそのまま返ります。
  * 厳密モード時に不正シーケンス・未定義コード・文字途中で切れた EOF に達した場合、[`IoErrorKind::InvalidUtf8`](../System.IO/types/IoError.md)（`Utf8`/`Utf8Bom`）または `IoErrorKind::InvalidData`（その他のエンコーディング）を返します。

### read
[コード例を見る](../../examples/System.Text/EncodingReader.md#read)

```rust
// impl<R: Read> Read for EncodingReader<R>
fn read(&mut self, buf: &mut [u8]) -> IoResult<usize>
```

内部デコードバッファから UTF-8 バイト列を `buf` へコピーします。内部バッファが空の場合は下位リーダーから最大 1,032 バイト単位の作業バッファへ読み込んでデコードを行います。

* **引数：**
  * `buf: &mut [u8]` — デコード済み UTF-8 バイト列の格納先スライス
* **戻り値：** `buf` へ書き込んだバイト数（EOF 到達時または `buf.is_empty()` 時は `Ok(0)`）
* **境界挙動：**
  * `buf.is_empty()` の場合は下位リーダーを呼び出さず `Ok(0)` を返します。
  * デコード結果の 1 文字（UTF-8 で 1〜4 バイト）より小さい `buf` を渡した場合でも、残りの UTF-8 バイト列は内部バッファに保持され、次回の `read` 呼び出しで順次返却されます。
* **エラー条件：**
  * 下位リーダーの I/O エラー、下位リーダーがスロット長を超えるサイズを返した場合（`IoErrorKind::InvalidData`）、厳密モードでの不正バイト・途切れ EOF（`InvalidUtf8` または `InvalidData`）時にエラーを返します。
