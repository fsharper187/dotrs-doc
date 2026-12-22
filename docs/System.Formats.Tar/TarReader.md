[仕様トップ](../index.md) > [System.Formats.Tar](./index.md) > TarReader ｜ [このクラスのコード例一覧へ](../../examples/System.Formats.Tar/TarReader.md)

# TarReader

ストリーミング形式で TAR アーカイブ（USTAR / POSIX.1-2001 PAX / GNU 拡張ヘッダ）を先頭から順次読み取るリーダー `TarReader<R>` です。同期 [`Read`](../System.IO/types/Read.md) および非同期 [`AsyncRead`](../System.IO/types/AsyncRead.md) の双方に対応し、512 バイトブロック単位のヘッダ検証・拡張属性マージ・エントリサイズ上限ガード・macOS 由来メタデータ検出を備えます。

* **名前空間：** `dotrs::System::Formats::Tar::TarReader`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Formats.Tar.TarReader`
* **必要な Cargo Feature：** `compression`（`dotrs` 経由で `tar`・`gzip`・`zstd`・`fs`・`encoding` がすべて自動有効。`dotrs-compression` 単体利用時は `tar` フィーチャ必須、`TarReadOptions::glyph_style` は `encoding` フィーチャ有効時のみ）

```rust
pub struct TarReader<R> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **所有権モデルと `leave_open`：** `.NET 11` の `TarReader(Stream, leaveOpen)` と異なり、`TarReader<R>` は内部ストリーム `R` の所有権を保持します。`Drop` 実装による自動クローズは行わず、読み取り後に内部ストリームを取り出す場合は [`into_inner`](#into_inner) を使用します。なお `TarReadOptions` の `leave_open` フィールドはオプション値として保持されますが、`TarReader<R>` 本体ではストリーム破棄挙動への分岐には使用されません。
> * **ペイロードの全量メモリ読込とサイズ上限ガード：** `.NET 11` の `TarEntry.DataStream` による逐次読取とは異なり、[`get_next_entry`](#get_next_entry) / [`get_next_entry_async`](#get_next_entry_async) は各エントリのペイロード全体を `TarEntry` 内の `Vec<u8>` へ読み込みます（初期確保容量は最大 `64 KiB` に抑え、`8 KiB` チャンクで順次読み取り）。DoS / OOM 対策として、`TarReadOptions::max_entry_bytes` が設定されている場合は確保前にサイズを比較し、超過時に `CompressionErrorKind::QuotaExceeded` を返します。また PAX / GNU 拡張ヘッダ（`'x'` / `'X'` / `'g'` / `'L'` / `'K'`）には固定上限 `1 MiB`（`1,048,576` バイト）が強制されます。
> * **対応ヘッダ仕様と拡張属性優先順位：**
>   * 512 バイト固定ブロック（USTAR `ustar\0` / `ustar `）のチェックサムを検証し、符号なし・符号付き双方の合計値を受け入れます。USTAR の `prefix`（最大 155 バイト）＋ `/` ＋ `name`（最大 100 バイト）の結合および GNU base-256 符号付き・符号なし数値表現（負のタイムスタンプや 8 GiB 以上のサイズを含む）に対応します。
>   * 拡張ヘッダは POSIX.1-2001 PAX のローカル（`'x'` / `'X'`：直後 1 エントリのみ有効）およびグローバル（`'g'`：以降全エントリへ継承、同一キーは後続で上書き）、ならびに GNU 長大ファイル名（`'L'`）・長大リンク名（`'K'`）を解釈します。
>   * フィールド解決の優先順位は、`size`（ローカル PAX → グローバル PAX → 生ヘッダ）、`path`（統合 PAX → GNU `'L'` → 生ヘッダ）、`linkpath`（統合 PAX → GNU `'K'` → 空でない生ヘッダ）、`uname` / `gname`（統合 PAX → 空でない生ヘッダ）、`uid` / `gid`（統合 PAX → 生ヘッダ）、`mtime`（統合 PAX の負値・最大 9 桁ナノ秒精度対応 → 生ヘッダの Unix 秒）です。PAX レコードは厳格な UTF-8 として解析し、GNU `'L'` / `'K'` と生ヘッダ文字列は `TarReadOptions::filename_encoding`（および `glyph_style`）で復号します。
>   * 統合された PAX 属性はそのまま `entry.pax_attributes()` へ格納され、ローカル `'x'` / `'X'` が同名のグローバル `'g'` キーを上書きします。
> * **終端ゼロブロックとエラー境界：** 先頭の 512 バイトゼロブロックを検出すると続く任意の第 2 ブロックを検査し、第 2 ブロックが EOF（単一ゼロ終端）またはゼロブロックであれば正常終了（`Ok(None)`）、非ゼロブロックであれば `CorruptData` を返します。拡張ヘッダの直後にゼロブロックが来た場合は `CorruptData`、EOF に達した場合は `UnexpectedEof`、ヘッダブロック途中で EOF に達した場合は `UnexpectedEof` となります。一度終端に達した後の再呼び出しは冪等に `Ok(None)` を返します。ヘッダ読み取り中の `IoErrorKind::Interrupted` は自動的に再試行されます。
> * **macOS 由来判定と NFD 正規化：** `com.apple.*` をキーに含む PAX 属性、または `__MACOSX` セグメント・`._*` ファイル名・`.DS_Store` のいずれかを検出すると [`is_macos_origin`](#is_macos_origin) が `true` になり、以降維持されます。`TarReader<R>` 自体は `entry.name()` の結合濁点・半濁点を自動変換しないため、必要に応じて `entry.composed_name()` または自動正規化付きの [`TarFile::extract_to_directory_with_options`](./TarFile.md#extract_to_directory_with_options) を利用してください。
> * **例外廃止と `CompressionResult`：** `.NET 11` の `InvalidDataException` / `EndOfStreamException` 等の例外送出を行わず、すべての失敗を [`CompressionResult<T>`](../System.IO.Compression/types/CompressionError.md#compressionresultt) で返却します。圧縮済み `.tar.gz` / `.tar.zst` をストリームで読む場合は `GZipStream` / `ZstandardStream` を `R` に渡してください。

---

## 実装トレイト一覧

`TarReader<R>` に対する明示的な標準トレイト実装および `#[derive(...)]` はありません（`R` が `Send` / `Sync` の場合、`TarReader<R>` も自動的に `Send` / `Sync` を実装します）。

---

## メソッド一覧

`TarReader<R>` が提供する公開メソッド（全 8 件）です。

| メソッド | 対象境界 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `new` | `impl<R>` | `new TarReader(Stream)` | `Self` | 既定の `TarReadOptions` でリーダーを生成します | [例](../../examples/System.Formats.Tar/TarReader.md#new) |
| `with_options` | `impl<R>` | `new TarReader(Stream, leaveOpen)` 相当 | `Self` | 指定の `TarReadOptions` でリーダーを生成します | [例](../../examples/System.Formats.Tar/TarReader.md#with_options) |
| `is_macos_origin` | `impl<R>` | なし（dotrs 独自拡張） | `bool` | macOS 由来メタデータの検出有無を返します（`const fn`） | [例](../../examples/System.Formats.Tar/TarReader.md#is_macos_origin) |
| `into_inner` | `impl<R>` | なし（所有権返却） | `R` | リーダーを消費して内部ストリーム `R` を取り出します | [例](../../examples/System.Formats.Tar/TarReader.md#into_inner) |
| `get_ref` | `impl<R>` | なし（参照取得） | `&R` | 内部ストリームへの不変参照を返します（`const fn`） | [例](../../examples/System.Formats.Tar/TarReader.md#get_ref) |
| `get_mut` | `impl<R>` | なし（可変参照取得） | `&mut R` | 内部ストリームへの可変参照を返します | [例](../../examples/System.Formats.Tar/TarReader.md#get_mut) |
| `get_next_entry` | `impl<R: Read>` | `GetNextEntry(bool)` | `CompressionResult<Option<TarEntry>>` | 次の TAR エントリを同期読み取りします | [例](../../examples/System.Formats.Tar/TarReader.md#get_next_entry) |
| `get_next_entry_async` | `impl<R: AsyncRead>` | `GetNextEntryAsync(bool, ct)` | `CompressionResult<Option<TarEntry>>`（`async`） | 次の TAR エントリを非同期読み取りします | [例](../../examples/System.Formats.Tar/TarReader.md#get_next_entry_async) |

---

## メソッド詳細

### new
[コード例を見る](../../examples/System.Formats.Tar/TarReader.md#new)

```rust
pub const fn new(reader: R) -> Self
```

`TarReadOptions::new()`（文字コード自動判別 `FilenameEncoding::Auto`・`GlyphStyle::Standard`・エントリサイズ上限なし・`leave_open = false`）を用いて新しい `TarReader<R>` を構築します。

* **引数：**
  * `reader: R` — TAR バイト列を読み取る下位ストリーム（同期読取時は [`Read`](../System.IO/types/Read.md)、非同期読取時は [`AsyncRead`](../System.IO/types/AsyncRead.md) を実装する型）
* **戻り値：** 既定オプションで初期化された `TarReader<R>`（`const fn`、ヒープ確保なし）
* **エラー条件：** なし（ヘッダ検証は最初のエントリ読み取り時に実行されます）

### with_options
[コード例を見る](../../examples/System.Formats.Tar/TarReader.md#with_options)

```rust
pub const fn with_options(reader: R, options: TarReadOptions) -> Self
```

ファイル名文字コード・異体字スタイル・1 エントリあたりの最大バイト数などを指定した `TarReadOptions` を用いて `TarReader<R>` を構築します。

* **引数：**
  * `reader: R` — TAR バイト列を読み取る下位ストリーム
  * `options: TarReadOptions` — デコード方式（`filename_encoding`、および `encoding` フィーチャ有効時の `glyph_style`）・メモリ保護上限（`max_entry_bytes`）・`leave_open` をまとめた設定値
* **戻り値：** 指定オプションを保持した `TarReader<R>`（`const fn`）
* **エラー条件：** なし

### is_macos_origin
[コード例を見る](../../examples/System.Formats.Tar/TarReader.md#is_macos_origin)

```rust
pub const fn is_macos_origin(&self) -> bool
```

読み取り済みの拡張ヘッダまたはエントリ名から、macOS 由来メタデータ（`com.apple.*` をキーに含む PAX 属性、`__MACOSX` パスセグメント、`._*` AppleDouble ファイル、`.DS_Store`）が検出されたかを返します。

* **引数：** `&self`
* **戻り値：** 一度でも macOS 由来メタデータを検出していれば `true`、未検出なら `false`
* **備考：** 読み取り前の初期状態では `false` です。PAX グローバル（`'g'`）・ローカル（`'x'` / `'X'`）ヘッダまたはエントリが処理された時点で `true` へ遷移し、その後 `false` に戻ることはありません。

### into_inner
[コード例を見る](../../examples/System.Formats.Tar/TarReader.md#into_inner)

```rust
pub fn into_inner(self) -> R
```

`TarReader<R>` を消費し、内部で保持していたストリーム `R` の所有権を呼び出し元へ返却します。

* **引数：** `self`
* **戻り値：** 内部ストリーム `R`
* **エラー条件：** なし（ストリームの追加読み取りやシーク巻き戻しは行いません）

### get_ref
[コード例を見る](../../examples/System.Formats.Tar/TarReader.md#get_ref)

```rust
pub const fn get_ref(&self) -> &R
```

内部ストリーム `R` への不変参照を返します。読み取りカーソル位置や残容量の確認などに利用できます。

* **引数：** `&self`
* **戻り値：** 内部ストリームへの不変参照 `&R`（`const fn`）
* **エラー条件：** なし

### get_mut
[コード例を見る](../../examples/System.Formats.Tar/TarReader.md#get_mut)

```rust
pub fn get_mut(&mut self) -> &mut R
```

内部ストリーム `R` への可変参照を返します。

* **引数：** `&mut self`
* **戻り値：** 内部ストリームへの可変参照 `&mut R`
* **備考：** `TarReader<R>` 経由の読み取り途中で内部ストリームの現在位置を外部から変更すると、以降の 512 バイトブロック境界が崩れて `CorruptData` や `UnexpectedEof` の原因となるため注意してください。

### get_next_entry
[コード例を見る](../../examples/System.Formats.Tar/TarReader.md#get_next_entry)

```rust
impl<R: Read> TarReader<R> {
    pub fn get_next_entry(&mut self) -> CompressionResult<Option<TarEntry>>
}
```

下位ストリーム（[`Read`](../System.IO/types/Read.md)）から次の TAR エントリを同期読み取りします。途中に現れた PAX（`'x'` / `'X'` / `'g'`）や GNU（`'L'` / `'K'`）拡張ヘッダは内部で自動的に吸収・適用され、実エントリに到達した時点で `Ok(Some(entry))` を返します。

* **引数：** `&mut self`
* **戻り値：**
  * 次のエントリを取得できた場合：`Ok(Some(TarEntry))`（ペイロード全体は `entry.data()` / `entry.into_data()` で取得可能）
  * アーカイブ終端（ゼロブロックまたはクリーンな EOF）に到達した場合：`Ok(None)`（以降の呼び出しも `Ok(None)`）
* **エラー条件：**
  * チェックサム不一致・空チェックサム・不正な 8 進数 / GNU base-256 表現・不正な PAX レコード構文 / 非 UTF-8 PAX キー値・PAX `size` / `uid` / `gid` / `mtime` のパース失敗・空のエントリ名・拡張ヘッダ直後の終端ゼロブロック・第 1 終端ゼロブロック直後の非ゼロブロック：`CompressionErrorKind::CorruptData`
  * PAX / GNU 拡張ヘッダが `1 MiB` 超、エントリサイズが `TarReadOptions::max_entry_bytes` 超、または `usize` のアドレス空間上限超：`CompressionErrorKind::QuotaExceeded`
  * 512 バイトヘッダブロック途中・拡張ヘッダ直後・ペイロードやパディング途中での EOF：`CompressionErrorKind::UnexpectedEof`
  * 指定文字コード（`FilenameEncoding::Utf8` 等）でのエントリ名 / リンク名 / ユーザー名 / グループ名の復号失敗：`CompressionErrorKind::EncodingFailed`
  * 下位 [`Read`](../System.IO/types/Read.md) が返した I/O エラー：[`CompressionError`](../System.IO.Compression/types/CompressionError.md#compressionerror)（ヘッダブロック読み取り中の `IoErrorKind::Interrupted` は自動再試行）

### get_next_entry_async
[コード例を見る](../../examples/System.Formats.Tar/TarReader.md#get_next_entry_async)

```rust
impl<R: AsyncRead> TarReader<R> {
    pub async fn get_next_entry_async(&mut self) -> CompressionResult<Option<TarEntry>>
}
```

下位ストリーム（[`AsyncRead`](../System.IO/types/AsyncRead.md)）から `read_async` / `read_exact_async` を用いて次の TAR エントリを非同期読み取りします。ヘッダ検証・拡張ヘッダ適用・終端判定・エラー分類の仕様は [`get_next_entry`](#get_next_entry) と同一です。

* **引数：** `&mut self`
* **戻り値：** 次のエントリ取得時は `Ok(Some(TarEntry))`、終端到達時は `Ok(None)`
* **エラー条件：** [`get_next_entry`](#get_next_entry) と同一です（下位 I/O は [`AsyncRead`](../System.IO/types/AsyncRead.md) 由来のエラーを [`CompressionError`](../System.IO.Compression/types/CompressionError.md#compressionerror) へ変換）。
