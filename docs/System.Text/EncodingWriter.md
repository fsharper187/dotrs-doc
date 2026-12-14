[仕様トップ](../index.md) > [System.Text](./index.md) > EncodingWriter ｜ [このクラスのコード例一覧へ](../../examples/System.Text/EncodingWriter.md)

# EncodingWriter

UTF-8 文字列または分割された UTF-8 バイト列を受け取り、指定した文字エンコーディング（全 13 種）へ逐次エンコードして任意の `Write` ストリームへ書き込むジェネリックストリーミングライター `EncodingWriter<W>` です。`Write::write` で UTF-8 マルチバイト文字の途中で区切られた入力が渡されても、内部に保留バッファ（最大 4 バイト）を保持して文字単位を復元したうえでターゲットエンコーディングへ変換します。

* **名前空間：** `dotrs::System::Text`（`dotrs::prelude::EncodingWriter` でも再公開）
* **対応する .NET 11 型：** `System.IO.StreamWriter`（文字コード逐次エンコード部）
* **必要な Cargo Feature：** `encoding`（既定で有効）

```rust
pub struct EncodingWriter<W> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **明示的な終了処理 `finish(self)` の推奨：** `EncodingWriter<W>` は `Drop` による暗黙的フラッシュを行いません。`Iso2022Jp`（`ESC ( B`）・`Cp930`/`Cp939`（`SI: 0x0F`）のシフト状態を初期 ASCII/SBCS へ戻す処理、UTF-8 未完結バイト端数の検証、`Utf8Bom` で 1 バイトも書いていない場合の BOM（`EF BB BF`）書き出し、および下位ライターの `flush()` を確実に行うため、書き込み完了時は必ず [`finish()`](#finish) を呼び出してください。
> * **厳密モードと置換モードの切替：** 厳密モード（`new`）では不正な UTF-8 入力で `IoErrorKind::InvalidUtf8`、表現不能文字で `IoErrorKind::InvalidData` を返します。置換モード（`new_lossy`）では、不正 UTF-8 バイト列を `U+FFFD` として変換処理に流し（非 UTF 系エンコーディングでは `?` 等へフォールバック）、変換不能文字を `?`（EBCDIC では `0x6F`）へ置き換えます。
> * **ロールバック保証：** チャンク変換中にエラーが発生した場合、内部ステージバッファ・BOM 書き込み済みフラグ・シフト状態はチャンク処理開始前の状態へロールバックされます。
> * **部分書き込み（Short Write）対応：** 下位ライターの `Write::write` が要求バイト数より少ないバイト数しか書き込まなかった場合でも、ステージバッファの残余をループで完全に書き出します（`Ok(0)` 時は `IoErrorKind::WriteZero`、スライス長超過時は `IoErrorKind::InvalidData`）。

## 実装トレイト一覧

| トレイト | 型制約 | 提供メソッド / 備考 |
| :--- | :--- | :--- |
| `Write` | `W: Write` | `write`, `flush`（およびデフォルト実装 `write_all`） |

## メソッド一覧

### 固有メソッド

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new StreamWriter(Stream, Encoding)` | `Self` | 既定オプション・厳密モードでライターを生成します | [例](../../examples/System.Text/EncodingWriter.md#new) |
| `new_lossy` | `EncoderReplacementFallback` 相当 | `Self` | 既定オプション・置換モードでライターを生成します | [例](../../examples/System.Text/EncodingWriter.md#new_lossy) |
| `with_options` | `new StreamWriter(Stream, Encoding, ...)` | `Self` | [`EncodingOptions`](./types/EncodingOptions.md) と厳密/置換モードを指定して生成します | [例](../../examples/System.Text/EncodingWriter.md#with_options) |
| `encoding` | `StreamWriter.Encoding` | [`Encoding`](./Encoding.md) | 設定されている出力文字エンコーディングを返します（`const fn`） | [例](../../examples/System.Text/EncodingWriter.md#encoding) |
| `write_str` | `StreamWriter.Write(string)` | [`IoResult<()>`](../System.IO/types/IoError.md) | `&str` を直接エンコードして内部ライターへ書き込みます | [例](../../examples/System.Text/EncodingWriter.md#write_str) |
| `flush_shift_state` | 独自拡張 | [`IoResult<()>`](../System.IO/types/IoError.md) | `Iso2022Jp` (`ESC ( B`) や `Cp930`/`Cp939` (`SI: 0x0F`) のシフト状態を初期状態へ戻します | [例](../../examples/System.Text/EncodingWriter.md#flush_shift_state) |
| `finish` | `StreamWriter.Dispose` / `Close` 相当 | [`IoResult<W>`](../System.IO/types/IoError.md) | 未完結 UTF-8 を検証し、BOM・シフト終端を確定してフラッシュ後に内部ライター `W` を返します | [例](../../examples/System.Text/EncodingWriter.md#finish) |

### トレイト実装メソッド

| メソッド | 実装トレイト | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `write` | `Write` (`W: Write`) | [`IoResult<usize>`](../System.IO/types/IoError.md) | UTF-8 バイト列を境界またぎ対応でエンコードし書き込みます | [例](../../examples/System.Text/EncodingWriter.md#write) |
| `flush` | `Write` (`W: Write`) | [`IoResult<()>`](../System.IO/types/IoError.md) | 保留中の変換済み出力を書き出し、下位ライターの `flush()` を呼び出します | [例](../../examples/System.Text/EncodingWriter.md#flush) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Text/EncodingWriter.md#new)

```rust
pub fn new(writer: W, encoding: Encoding) -> Self
```

`EncodingOptions::new()`・厳密モード（`lossy = false`）で `EncodingWriter<W>` を生成します。

* **引数：**
  * `writer: W` — エンコード済みバイト列の書き込み先ライター
  * `encoding: Encoding` — 出力先文字エンコーディング
* **戻り値：** 新しい `EncodingWriter<W>`

### new_lossy
[コード例を見る](../../examples/System.Text/EncodingWriter.md#new_lossy)

```rust
pub fn new_lossy(writer: W, encoding: Encoding) -> Self
```

`EncodingOptions::new()`・置換モード（`lossy = true`）で `EncodingWriter<W>` を生成します。変換できない文字は `?`（EBCDIC 系では `0x6F`）へ置き換えられます。

* **引数：**
  * `writer: W` — 書き込み先ライター
  * `encoding: Encoding` — 出力先文字エンコーディング
* **戻り値：** 置換モードの `EncodingWriter<W>`

### with_options
[コード例を見る](../../examples/System.Text/EncodingWriter.md#with_options)

```rust
pub fn with_options(
    writer: W,
    encoding: Encoding,
    options: EncodingOptions,
    lossy: bool,
) -> Self
```

[`EncodingOptions`](./types/EncodingOptions.md)（エンコード時の互換異体字自動受理設定等）と厳密/置換モードを指定して `EncodingWriter<W>` を生成します。

* **引数：**
  * `writer: W` — 書き込み先ライター
  * `encoding: Encoding` — 出力先文字エンコーディング
  * `options: EncodingOptions` — エンコード動作詳細オプション
  * `lossy: bool` — `true` の場合は変換不可文字等を置換、`false` の場合は即エラー
* **戻り値：** 指定設定の `EncodingWriter<W>`

### encoding
[コード例を見る](../../examples/System.Text/EncodingWriter.md#encoding)

```rust
pub const fn encoding(&self) -> Encoding
```

このライターに設定されている出力文字エンコーディングを返します。

* **引数：** なし
* **戻り値：** 設定中の [`Encoding`](./Encoding.md)

### write_str
[コード例を見る](../../examples/System.Text/EncodingWriter.md#write_str)

```rust
// impl<W: Write> EncodingWriter<W>
pub fn write_str(&mut self, text: &str) -> IoResult<()>
```

有効な UTF-8 文字列スライス `text` をエンコードして内部ライターへ書き込みます。直前の `Write::write` で未完結の UTF-8 バイト断片が残っていた場合、境界検証（厳密モードなら `InvalidUtf8` エラー、置換モードなら `U+FFFD` 補完）を先に解決してから `text` を書き込みます。

* **引数：**
  * `text: &str` — 書き込む UTF-8 文字列
* **戻り値：** 成功時は `Ok(())`
* **境界挙動：**
  * `Iso2022Jp` や `Cp930` / `Cp939` では複数回の `write_str` 間でシフト状態が維持されるため、連続する漢字・DBCS 書き込み時に冗長なエスケープや `SO`/`SI` が重複出力されません。
* **エラー条件：** 厳密モードで表現不能文字が含まれる場合（`IoErrorKind::InvalidData`）、未完結 UTF-8 断片が残っていた場合（`IoErrorKind::InvalidUtf8`）、または下位ライターの書き込みエラー時に失敗します

### flush_shift_state
[コード例を見る](../../examples/System.Text/EncodingWriter.md#flush_shift_state)

```rust
// impl<W: Write> EncodingWriter<W>
pub fn flush_shift_state(&mut self) -> IoResult<()>
```

`Iso2022Jp`（現在 ASCII 状態以外なら `ESC ( B` を出力）および `Cp930` / `Cp939`（DBCS シフト中なら `SI: 0x0F` を出力）のシフト状態を初期 ASCII / SBCS 状態へ戻し、ステージバッファを下位ライターへ書き出します。それ以外のエンコーディングではステージバッファの書き出しと未完結 UTF-8 端数の解決のみを行います。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
* **境界挙動：** レコード境界や行区切りでいったんシフト状態をリセットしたい場合に有効です（下位ライターの `flush()` 自体は呼ばず、書き出しまでを行います）。

### finish
[コード例を見る](../../examples/System.Text/EncodingWriter.md#finish)

```rust
// impl<W: Write> EncodingWriter<W>
pub fn finish(mut self) -> IoResult<W>
```

ストリーム書き込みを完了し、以下を順番に実行したうえで内部ライター `W` を返却します。

1. 保留中のステージデータを下位ライターへ書き出す。
2. 未完結の UTF-8 マルチバイト端数が残っている場合、厳密モードなら `IoErrorKind::InvalidUtf8` エラー、置換モードなら `U+FFFD` としてエンコード出力する。
3. `Encoding::Utf8Bom` でまだ BOM が出力されていなければ（空入力のまま `finish` した場合等）、`EF BB BF` を出力する。
4. `Iso2022Jp` / `Cp930` / `Cp939` でシフト状態が開いたままなら終端シーケンス（`ESC ( B` / `SI`）を出力する。
5. ステージデータをすべて書き出し、最後に下位ライターの `flush()` を呼び出す。

* **引数：** なし
* **戻り値：** すべて正常完了した場合は `Ok(W)`
* **エラー条件：** 未完結 UTF-8 断片の検出（`InvalidUtf8`）、置換文字エンコードエラー（`InvalidData`）、下位ライターへの書き込み・`flush` 失敗時にエラーを返します

### write
[コード例を見る](../../examples/System.Text/EncodingWriter.md#write)

```rust
// impl<W: Write> Write for EncodingWriter<W>
fn write(&mut self, buf: &[u8]) -> IoResult<usize>
```

UTF-8 バイト列 `buf` をエンコードして内部ライターへ書き込みます。`buf` の末尾に UTF-8 マルチバイト文字の途中までしか含まれない場合は最大 3 バイトを内部保留し、次の `write` で後続バイトと結合してデコード・エンコードします。

* **引数：**
  * `buf: &[u8]` — 書き込む UTF-8 バイト列
* **戻り値：** 受け付けた入力バイト数 `Ok(buf.len())`（`buf.is_empty()` 時は `Ok(0)`）
* **境界挙動：** 受け付けた UTF-8 バイトがすべて有効または保留可能である限り `Ok(buf.len())` を返します（エンコード後の出力バイト長ではなく、消費した入力 UTF-8 バイト長を返します）。
* **エラー条件：** 厳密モードで不正な UTF-8 バイト列や変換不可文字が含まれる場合、または下位ライターへの書き込みに失敗した場合はエラーを返します

### flush
[コード例を見る](../../examples/System.Text/EncodingWriter.md#flush)

```rust
// impl<W: Write> Write for EncodingWriter<W>
fn flush(&mut self) -> IoResult<()>
```

内部ステージバッファに残っている変換済みバイト列を下位ライターへ書き出したあと、下位ライターの `flush()` を呼び出します。

* **引数：** なし
* **戻り値：** 成功時は `Ok(())`
* **境界挙動：** `flush` は途中の UTF-8 保留バイトやシフト状態を強制終了しません（シフト状態を閉じるには [`flush_shift_state`](#flush_shift_state) または [`finish`](#finish) を使用してください）。
