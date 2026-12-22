[仕様トップ](../index.md) > [System.Formats.Tar](./index.md) > TarWriter ｜ [このクラスのコード例一覧へ](../../examples/System.Formats.Tar/TarWriter.md)

# TarWriter

ストリーミング形式で TAR アーカイブ（POSIX.1-2001 PAX または厳格 USTAR）を書き出すライター `TarWriter<W>` です。同期 [`Write`](../System.IO/types/Write.md) および非同期 [`AsyncWrite`](../System.IO/types/AsyncWrite.md) に対応し、メモリ保持データの一括書込と [`Read`](../System.IO/types/Read.md) からのストリーミング書込、ならびに終端 1,024 バイトゼロブロック出力を提供します。

* **名前空間：** `dotrs::System::Formats::Tar::TarWriter`（`dotrs::prelude` 非収録のため明示 `use` が必要）
* **対応する .NET 11 型：** `System.Formats.Tar.TarWriter`
* **必要な Cargo Feature：** `compression`（`dotrs` 経由で `tar`・`gzip`・`zstd`・`fs`・`encoding` がすべて自動有効。`dotrs-compression` 単体利用時は `tar` フィーチャ必須）

```rust
pub struct TarWriter<W> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **明示的な `finish()` / `finish_async()` 呼び出しが必須：** `.NET 11` の `TarWriter` は `Dispose()` / `DisposeAsync()` 時に終端ブロックを書き出しますが、`dotrs` の `TarWriter<W>` は `Drop` 実装を持ちません。必ず [`finish`](#finish) または [`finish_async`](#finish_async) を呼び出して 1,024 バイト（512 バイト × 2）の終端ゼロブロック出力とフラッシュを行ってください。呼び出さずに破棄すると不完全な TAR アーカイブになります。
> * **所有権モデルによる `leaveOpen` の代替：** `leaveOpen: bool` 引数の代わりに、内部ストリーム `W` の所有権を `TarWriter<W>` へムーブし、[`finish`](#finish) / [`finish_async`](#finish_async) / [`into_inner`](#into_inner) で返却します。
> * **`TarFormat::Pax`（既定）の自動拡張昇格：** 以下のいずれかが USTAR 制限を超える場合、またはカスタム `pax_attributes` を持つ場合、本エントリの直前に `'x'` 拡張ヘッダ（エントリ名は `"PaxHeaders.0/"` + ASCII サニタイズ済み最大 87 バイト、mode `0o644`、uid/gid/mtime `0`）が自動的に出力されます。
>   * `name`：非 ASCII、または `prefix <= 155B` ＋ `/` ＋ `name <= 100B` へ分割不可 → PAX `path`
>   * `link_name`：非 ASCII、または `100B` 超 → PAX `linkpath`
>   * `user_name` / `group_name`：非 ASCII、または `32B` 超 → PAX `uname` / `gname`
>   * ペイロード長：`0o77_777_777_777`（`8 GiB - 1`）超 → PAX `size`
>   * `uid` / `gid`：`0o7_777_777`（`2,097,151`）超 → PAX `uid` / `gid`
>   * `modified_time`：`unix_secs() < 0`、`0o77_777_777_777` 超、または `subsec_nanos() != 0` → PAX `mtime`（最大 9 桁ナノ秒精度）
>   * フォールバックとなる USTAR 本体ヘッダでは、制限超過の文字列は NUL・制御文字・非 ASCII を `'_'` へ置換し切り詰め（空になる場合は `"_"`、`name` / `linkname` 最大 100B、`uname` / `gname` 最大 32B）、制限超過の数値（`size` / `uid` / `gid` / `mtime`）は `0` で埋められます。なお構造化フィールドから自動生成されたキーと同じキーが `entry.pax_attributes()` にある場合は、構造化フィールド側の値が優先出力されます。
> * **`TarFormat::Ustar` の厳格検証：** 上記の制限超過や `entry.pax_attributes()` の非空を検出した場合、黙って切り詰めず `CompressionErrorKind::InvalidParameter` を返して拒否します。
> * **ヘッダ共通仕様：** USTAR の `mode` は `0o7_777_777` でマスクされ、`devmajor` / `devminor` は常に `0` として出力されます。
> * **`write_entry` と `write_entry_from_reader` のデータ長参照元：** [`write_entry`](#write_entry) / [`write_entry_async`](#write_entry_async) は `entry.data()` とその実長（`entry.data().len()`）を使用し、`entry.length()` は参照しません。一方 [`write_entry_from_reader`](#write_entry_from_reader) は `entry.length()` を宣言サイズとして扱い、`data_reader` から `8 KiB` チャンクで直接転送します（非同期版の `write_entry_from_reader_async` は提供されません）。
> * **例外廃止と圧縮ストリーム連携：** すべてのエラーを [`CompressionResult<T>`](../System.IO.Compression/types/CompressionError.md#compressionresultt) で返却します。`.tar.gz` / `.tar.zst` をストリーム作成する場合は `GZipStream` / `ZstandardStream` を `W` として渡し、`TarWriter::finish()` 後に圧縮ストリームの `finish()` も呼び出してください。

---

## 実装トレイト一覧

`TarWriter<W>` に対する明示的な標準トレイト実装および `#[derive(...)]` はありません（`W` が `Send` / `Sync` の場合、`TarWriter<W>` も自動的に `Send` / `Sync` を実装します）。

---

## メソッド一覧

`TarWriter<W>` が提供する公開メソッド（全 11 件）です。

| メソッド | 対象境界 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `new` | `impl<W>` | `new TarWriter(Stream)` | `Self` | 既定の `TarFormat::Pax` でライターを生成します | [例](../../examples/System.Formats.Tar/TarWriter.md#new) |
| `with_format` | `impl<W>` | `new TarWriter(Stream, TarEntryFormat)` | `Self` | 出力フォーマット（`Pax` / `Ustar`）を指定して生成します | [例](../../examples/System.Formats.Tar/TarWriter.md#with_format) |
| `format` | `impl<W>` | `Format` | `TarFormat` | 設定されている出力フォーマット種別を返します（`const fn`） | [例](../../examples/System.Formats.Tar/TarWriter.md#format) |
| `into_inner` | `impl<W>` | なし（所有権返却） | `W` | 終端ブロックを書かずにライターを消費して `W` を取り出します | [例](../../examples/System.Formats.Tar/TarWriter.md#into_inner) |
| `get_ref` | `impl<W>` | なし（参照取得） | `&W` | 内部ストリームへの不変参照を返します（`const fn`） | [例](../../examples/System.Formats.Tar/TarWriter.md#get_ref) |
| `get_mut` | `impl<W>` | なし（可変参照取得） | `&mut W` | 内部ストリームへの可変参照を返します | [例](../../examples/System.Formats.Tar/TarWriter.md#get_mut) |
| `write_entry` | `impl<W: Write>` | `WriteEntry(TarEntry)` | `CompressionResult<()>` | エントリのヘッダとメモリ保持データを同期出力します | [例](../../examples/System.Formats.Tar/TarWriter.md#write_entry) |
| `write_entry_from_reader` | `impl<W: Write>` | `WriteEntry(fileName, entryName)` 相当 | `CompressionResult<()>` | ヘッダと `Read` からのデータを同期ストリーミング出力します | [例](../../examples/System.Formats.Tar/TarWriter.md#write_entry_from_reader) |
| `finish` | `impl<W: Write>` | `Dispose()` 相当 | `CompressionResult<W>` | 1,024 バイト終端ゼロブロックを出力・フラッシュして `W` を返します | [例](../../examples/System.Formats.Tar/TarWriter.md#finish) |
| `write_entry_async` | `impl<W: AsyncWrite>` | `WriteEntryAsync(TarEntry, ct)` | `CompressionResult<()>`（`async`） | エントリのヘッダとメモリ保持データを非同期出力します | [例](../../examples/System.Formats.Tar/TarWriter.md#write_entry_async) |
| `finish_async` | `impl<W: AsyncWrite>` | `DisposeAsync()` 相当 | `CompressionResult<W>`（`async`） | 1,024 バイト終端ゼロブロックを非同期出力・フラッシュして `W` を返します | [例](../../examples/System.Formats.Tar/TarWriter.md#finish_async) |

---

## メソッド詳細

### new
[コード例を見る](../../examples/System.Formats.Tar/TarWriter.md#new)

```rust
pub const fn new(writer: W) -> Self
```

既定の出力フォーマット `TarFormat::Pax`（POSIX.1-2001 PAX：必要に応じて `'x'` 拡張ヘッダを自動付与）で新しい `TarWriter<W>` を構築します。

* **引数：**
  * `writer: W` — 出力先ストリーム（同期書込時は [`Write`](../System.IO/types/Write.md)、非同期書込時は [`AsyncWrite`](../System.IO/types/AsyncWrite.md) を実装する型）
* **戻り値：** 初期化された `TarWriter<W>`（`const fn`、ヒープ確保なし）
* **エラー条件：** なし

### with_format
[コード例を見る](../../examples/System.Formats.Tar/TarWriter.md#with_format)

```rust
pub const fn with_format(writer: W, format: TarFormat) -> Self
```

出力フォーマット（`TarFormat::Pax` または厳格な `TarFormat::Ustar`）を指定して `TarWriter<W>` を構築します。

* **引数：**
  * `writer: W` — 出力先ストリーム
  * `format: TarFormat` — 使用する TAR ヘッダフォーマット（`Pax` または `Ustar`）
* **戻り値：** 指定フォーマットで初期化された `TarWriter<W>`（`const fn`）
* **エラー条件：** なし

### format
[コード例を見る](../../examples/System.Formats.Tar/TarWriter.md#format)

```rust
pub const fn format(&self) -> TarFormat
```

このライターに設定されている出力フォーマット種別を返します。

* **引数：** `&self`
* **戻り値：** `TarFormat::Pax` または `TarFormat::Ustar`（`const fn`）
* **エラー条件：** なし

### into_inner
[コード例を見る](../../examples/System.Formats.Tar/TarWriter.md#into_inner)

```rust
pub fn into_inner(self) -> W
```

`TarWriter<W>` を消費して内部ストリーム `W` を取り出します。終端ゼロブロックの出力やフラッシュは行わないため、通常は [`finish`](#finish) または [`finish_async`](#finish_async) を使用してください。

* **引数：** `self`
* **戻り値：** 内部ストリーム `W`
* **エラー条件：** なし（エラー時の途中破棄やテスト用の生出力確認に適しています）

### get_ref
[コード例を見る](../../examples/System.Formats.Tar/TarWriter.md#get_ref)

```rust
pub const fn get_ref(&self) -> &W
```

内部ストリーム `W` への不変参照を返します。出力済みバイト数の確認などに利用できます。

* **引数：** `&self`
* **戻り値：** 内部ストリームへの不変参照 `&W`（`const fn`）
* **エラー条件：** なし

### get_mut
[コード例を見る](../../examples/System.Formats.Tar/TarWriter.md#get_mut)

```rust
pub fn get_mut(&mut self) -> &mut W
```

内部ストリーム `W` への可変参照を返します。

* **引数：** `&mut self`
* **戻り値：** 内部ストリームへの可変参照 `&mut W`
* **備考：** 書き込み途中で内部ストリームへ直接データを書き込むと TAR の 512 バイトブロック構造が破損するため注意してください。

### write_entry
[コード例を見る](../../examples/System.Formats.Tar/TarWriter.md#write_entry)

```rust
impl<W: Write> TarWriter<W> {
    pub fn write_entry(&mut self, entry: &TarEntry) -> CompressionResult<()>
}
```

エントリのヘッダ（`TarFormat::Pax` で必要な場合は `'x'` 拡張ヘッダを含む）、`entry.data()` のバイト列、および 512 バイト境界までのゼロパディングを同期出力します。ペイロード長には `entry.length()` ではなく `entry.data().len()` が用いられます。

* **引数：**
  * `&mut self`
  * `entry: &TarEntry` — 書き込むメタデータとメモリ保持データを格納したエントリ
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * `TarFormat::Ustar` 指定時に ASCII・パス長・リンク長・ユーザー/グループ名長・サイズ（8 GiB 未満）・UID/GID・負/サブ秒時刻・PAX 属性のいずれかの制約に違反した場合：`CompressionErrorKind::InvalidParameter`
  * 既に完了済みのライターへの書き込み、または USTAR ヘッダ生成制約違反：`CompressionErrorKind::InvalidParameter`
  * 下位 [`Write`](../System.IO/types/Write.md) が返した I/O エラー：[`CompressionError`](../System.IO.Compression/types/CompressionError.md#compressionerror)

### write_entry_from_reader
[コード例を見る](../../examples/System.Formats.Tar/TarWriter.md#write_entry_from_reader)

```rust
impl<W: Write> TarWriter<W> {
    pub fn write_entry_from_reader(
        &mut self,
        entry: &TarEntry,
        data_reader: &mut dyn Read,
    ) -> CompressionResult<()>
}
```

`entry.length()` を宣言ペイロード長としてヘッダを出力し、`data_reader` から `8 KiB` バッファでデータを逐次読み取りながら下位ストリームへ同期転送します。最後に 512 バイト境界までのゼロパディングを書き出します。大容量ファイルなどをメモリへ全量展開せず格納する場合に適しています。

* **引数：**
  * `&mut self`
  * `entry: &TarEntry` — メタデータおよび `entry.set_length(...)` で宣言済みのペイロード長を持つエントリ（`entry.data()` の内容は無視されます）
  * `data_reader: &mut dyn Read` — 書き込むデータ本体の読み取り元（[`Read`](../System.IO/types/Read.md)）
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：**
  * `TarFormat::Ustar` 制約違反または完了済み状態：`CompressionErrorKind::InvalidParameter`
  * `data_reader` が宣言サイズ `entry.length()` を読み切る前に `Ok(0)`（EOF）を返した場合：`CompressionErrorKind::UnexpectedEof`（ヘッダおよび一部データは出力先に書き込み済みとなる点に注意）
  * 下位 `Read` / `Write` が返した I/O エラー：[`CompressionError`](../System.IO.Compression/types/CompressionError.md#compressionerror)（`IoErrorKind::Interrupted` の自動再試行は行わず透過返却）
* **備考：** `data_reader` に宣言サイズを超えるデータがある場合でも、先頭 `entry.length()` バイトのみ読み取って終了します。

### finish
[コード例を見る](../../examples/System.Formats.Tar/TarWriter.md#finish)

```rust
impl<W: Write> TarWriter<W> {
    pub fn finish(mut self) -> CompressionResult<W>
}
```

アーカイブ終端マーカーとなる `1,024` バイト（512 バイト × 2）のゼロブロックを出力して `flush()` を呼び出し、内部ストリーム `W` を返却します。

* **引数：** `self`（ライターを消費します）
* **戻り値：** 終端確定およびフラッシュ済みの内部ストリーム `Ok(W)`
* **エラー条件：** 下位 [`Write`](../System.IO/types/Write.md) の書き込み・フラッシュエラーは [`CompressionError`](../System.IO.Compression/types/CompressionError.md#compressionerror) として返却されます。

### write_entry_async
[コード例を見る](../../examples/System.Formats.Tar/TarWriter.md#write_entry_async)

```rust
impl<W: AsyncWrite> TarWriter<W> {
    pub async fn write_entry_async(&mut self, entry: &TarEntry) -> CompressionResult<()>
}
```

エントリのヘッダ（必要時の PAX `'x'` 拡張ヘッダを含む）、`entry.data()` のバイト列、および 512 バイト境界ゼロパディングを [`AsyncWrite::write_all_async`](../System.IO/types/AsyncWrite.md) で非同期出力します。フォーマット検証とペイロード長の扱いは [`write_entry`](#write_entry) と同一です。

* **引数：**
  * `&mut self`
  * `entry: &TarEntry` — 書き込むエントリ
* **戻り値：** 成功時は `Ok(())`
* **エラー条件：** [`write_entry`](#write_entry) と同一です（下位エラーは [`AsyncWrite`](../System.IO/types/AsyncWrite.md) 由来）。

### finish_async
[コード例を見る](../../examples/System.Formats.Tar/TarWriter.md#finish_async)

```rust
impl<W: AsyncWrite> TarWriter<W> {
    pub async fn finish_async(mut self) -> CompressionResult<W>
}
```

`1,024` バイトの終端ゼロブロックを `write_all_async` で出力し、`flush_async` を完了したうえで内部ストリーム `W` を返却します。

* **引数：** `self`（ライターを消費します）
* **戻り値：** 終端確定およびフラッシュ済みの内部ストリーム `Ok(W)`
* **エラー条件：** 下位 [`AsyncWrite`](../System.IO/types/AsyncWrite.md) の書き込み・フラッシュエラーは [`CompressionError`](../System.IO.Compression/types/CompressionError.md#compressionerror) として返却されます。
