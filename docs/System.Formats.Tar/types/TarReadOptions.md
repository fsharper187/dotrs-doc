[仕様トップ](../../index.md) > [System.Formats.Tar](../index.md) > TarReadOptions ｜ [この型のコード例一覧へ](../../../examples/System.Formats.Tar/types/TarReadOptions.md)

# TarReadOptions

[`TarReader`](../TarReader.md) の初期化時に指定する、ファイル名デコード方針・異体字スタイル・エントリサイズ上限クォータ・ストリーム保持フラグをまとめた軽量設定構造体です。

* **名前空間：** `dotrs::System::Formats::Tar::TarReadOptions`（`dotrs::prelude` には含まれないため明示的にインポートします）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。`System.Formats.Tar.TarReader` の `leaveOpen` 引数と独自デコード・防御設定を統合）
* **必要な Cargo Feature：** `compression`（`dotrs-compression` 単体利用時は `tar`。`glyph_style` および `with_glyph_style` は `encoding` feature 条件付きだが、`dotrs` の `compression` feature では自動有効化）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・境界設計**
> * **事前クォータ検査によるメモリ枯渇防御：** `max_entry_bytes` を設定すると、エントリのペイロード用バッファを確保する**前に**ヘッダ（USTAR / base-256 または PAX `size` 属性）から解決したサイズを検査し、上限超過時は [`CompressionErrorKind::QuotaExceeded`](../../System.IO.Compression/types/CompressionError.md) を返して即時遮断します。なお、PAX / GNU 拡張ヘッダ自体は本オプションにかかわらず常に固定上限 1 MiB（`1,048,576` バイト）が適用されます。
> * **文字コード自動判別と異体字スタイル：** `filename_encoding` は既定で `FilenameEncoding::Auto`（[`System::IO::Compression`](../../System.IO.Compression/index.md) 共通）となり、UTF-8・Shift_JIS (CP932)・EUC-JP・CP437 の多段階自動判別に対応します。PAX 拡張の `path` / `linkpath` / `uname` / `gname` が存在する場合は UTF-8 の PAX 値が優先されます。Shift_JIS / EUC-JP デコード時の 7 組互換記号の統一スタイルは [`GlyphStyle`](../../System.Text/types/GlyphStyle.md) で制御できます。
> * **`leave_open` の現在の挙動：** `leave_open` は下位ストリーム保持意図を示す公開オプションフィールドです。現在の [`TarReader<R>`](../TarReader.md) は `Drop` を実装せず内部ストリーム `R` の所有権を常に保持したまま `into_inner(self)` で取り出せる設計のため、`TarReader` 破棄による自動クローズは発生しません。
> * **全メソッドが `const fn`：** ビルダー形式の全 5 メソッドが `const fn` のため、定数式（`const` / `static`）でも構築できます。

## 定義

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct TarReadOptions {
    pub filename_encoding: FilenameEncoding,
    #[cfg(feature = "encoding")]
    pub glyph_style: GlyphStyle,
    pub max_entry_bytes: Option<u64>,
    pub leave_open: bool,
}
```

## フィールド一覧（4 件）

| フィールド | 型 | Feature 条件 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- | :--- |
| `filename_encoding` | `FilenameEncoding` | 常時（`tar`） | `FilenameEncoding::Auto` | エントリ名・リンク名・ユーザー名・グループ名の文字コード解釈方針（[`System::IO::Compression`](../../System.IO.Compression/index.md) 共通型） |
| `glyph_style` | [`GlyphStyle`](../../System.Text/types/GlyphStyle.md) | `encoding`（`dotrs` の `compression` で自動有効） | `GlyphStyle::Standard` | Shift_JIS / EUC-JP デコード時の 7 組互換記号・異体字スタイル方針 |
| `max_entry_bytes` | `Option<u64>` | 常時（`tar`） | `None` | 1 エントリあたりの許容最大バイト数（超過時はバッファ確保前に `QuotaExceeded`）。`None` は上限なし |
| `leave_open` | `bool` | 常時（`tar`） | `false` | 破棄時に下位ストリームを閉じず保持するかどうかを表す設定フラグ |

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 軽量設定型としてコピー・複製・デバッグ出力します |
| `PartialEq`, `Eq` | 全公開フィールドの等価比較を行います |
| `Default` | `TarReadOptions::new()` と同一の既定値を返します |

> `PartialOrd`, `Ord`, `Hash`, `Display` は実装していません。

## メソッド一覧（全 5 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | なし（独自拡張） | `Self` | 既定値の `TarReadOptions` を生成する（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarReadOptions.md#new) |
| `with_filename_encoding` | なし（独自拡張） | `Self` | ファイル名・リンク名のデコード方式を設定する（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarReadOptions.md#with_filename_encoding) |
| `with_glyph_style` | なし（独自拡張） | `Self` | Shift_JIS / EUC-JP デコード時の異体字スタイルを設定する（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarReadOptions.md#with_glyph_style) |
| `with_max_entry_bytes` | なし（独自拡張） | `Self` | 1 エントリあたりの許容最大バイト数を設定する（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarReadOptions.md#with_max_entry_bytes) |
| `with_leave_open` | `TarReader(..., leaveOpen)` 相当 | `Self` | 下位ストリーム保持フラグを設定する（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarReadOptions.md#with_leave_open) |

## メソッド詳細

### new

[コード例を見る](../../../examples/System.Formats.Tar/types/TarReadOptions.md#new)

```rust
pub const fn new() -> Self
```

既定値（`filename_encoding = FilenameEncoding::Auto`、`glyph_style = GlyphStyle::Standard`、`max_entry_bytes = None`、`leave_open = false`）のオプションを生成します。

* **引数：** なし。
* **戻り値：** 既定設定の `TarReadOptions`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。`Default::default()` も本メソッドへ委譲します。

---

### with_filename_encoding

[コード例を見る](../../../examples/System.Formats.Tar/types/TarReadOptions.md#with_filename_encoding)

```rust
pub const fn with_filename_encoding(mut self, encoding: FilenameEncoding) -> Self
```

エントリ名・リンク名・ユーザー名・グループ名のデコード方式を設定して返します。

* **引数：** `encoding: FilenameEncoding` — [`System::IO::Compression`](../../System.IO.Compression/index.md) の文字コード判別方針（`Auto`, `Utf8`, `ShiftJis`, `EucJp`, `Cp437`）。
* **戻り値：** `filename_encoding` を更新した `TarReadOptions`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。PAX 拡張ヘッダ（`path`, `linkpath`, `uname`, `gname`）が存在する項目は本設定にかかわらず UTF-8 として解決されます。

---

### with_glyph_style

[コード例を見る](../../../examples/System.Formats.Tar/types/TarReadOptions.md#with_glyph_style)

```rust
#[cfg(feature = "encoding")]
pub const fn with_glyph_style(mut self, style: GlyphStyle) -> Self
```

Shift_JIS / EUC-JP デコード時に適用する 7 組互換記号・異体字スタイル方針を設定して返します。

* **引数：** `style: GlyphStyle` — [`dotrs::System::Text::GlyphStyle`](../../System.Text/types/GlyphStyle.md)（`Standard`, `PreferWindows31J`, `PreferJisStandard`）。
* **戻り値：** `glyph_style` を更新した `TarReadOptions`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。`dotrs` の `compression` feature では `encoding` も自動有効化されます（`dotrs-compression` 単体で `encoding` を無効にした場合は公開されません）。

---

### with_max_entry_bytes

[コード例を見る](../../../examples/System.Formats.Tar/types/TarReadOptions.md#with_max_entry_bytes)

```rust
pub const fn with_max_entry_bytes(mut self, max_bytes: Option<u64>) -> Self
```

1 エントリあたりの許容最大バイト数を設定して返します。

* **引数：** `max_bytes: Option<u64>` — 許容上限バイト数。`None` を渡すと制限なしになります（`Some(0)` の場合は 0 バイト超の全エントリを拒否）。
* **戻り値：** `max_entry_bytes` を更新した `TarReadOptions`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。読み取り時に解決されたエントリサイズが上限を超過すると、ペイロード確保前に [`CompressionErrorKind::QuotaExceeded`](../../System.IO.Compression/types/CompressionError.md) が返されます。PAX / GNU 拡張ヘッダのサイズ上限（1 MiB）は変更できません。

---

### with_leave_open

[コード例を見る](../../../examples/System.Formats.Tar/types/TarReadOptions.md#with_leave_open)

```rust
pub const fn with_leave_open(mut self, leave_open: bool) -> Self
```

破棄時に下位ストリームを閉じず保持するかどうかを表す `leave_open` フラグを設定して返します。

* **引数：** `leave_open: bool` — 保持フラグ値。
* **戻り値：** `leave_open` を更新した `TarReadOptions`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。現在の [`TarReader<R>`](../TarReader.md) は `Drop` を実装せず、常に `into_inner()` で下位ストリームを回収可能です。
