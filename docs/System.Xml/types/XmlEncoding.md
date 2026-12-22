[仕様トップ](../../index.md) > [System.Xml](../index.md) > XmlEncoding ｜ [この型のコード例一覧へ](../../../examples/System.Xml/types/XmlEncoding.md)

# XmlEncoding

XML 入出力（[`XmlReader`](../XmlReader.md)・[`XmlWriter`](../XmlWriter.md)・[`XDocument`](../XDocument.md)・[`XmlIoAndConvert`](../XmlIoAndConvert.md)）で扱う文字エンコーディングおよび BOM 有無を表す列挙型です。

* **名前空間：** `dotrs::System::Xml::XmlEncoding`（`dotrs::prelude` には収録されないため明示的にインポートします）
* **対応する .NET 11 型：** なし（`System.Text.Encoding` の XML 用厳選サブセットに相当する `dotrs` 独自拡張）
* **必要な Cargo Feature：** `xml`（`encoding` と `fs` を自動有効化）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`（`Default` は `XmlEncoding::Utf8`）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **日本語レガシー文字コードの自動判別・出力：** `dotrs` の `xml` Feature は `encoding` Feature を自動有効化するため、`Shift_JIS`（CP932 / Windows-31J）・`EUC-JP`・`ISO-2022-JP` を追加設定なしで読み書きできます。なおクレート内部構成上、`dotrs-xml` 単体を `encoding` Feature 無効で使用した場合のみ、これら 3 種のエンコード／デコードは `XmlErrorKind::UnsupportedEncoding` を返します。
> * **UTF-32 BOM の安全拒否：** バイト列読込時の自動判別で先頭に UTF-32LE BOM（`FF FE 00 00`）または UTF-32BE BOM（`00 00 FE FF`）を検出した場合は、`BomPolicy::Reject` 時に `XmlErrorKind::UnexpectedBom`、それ以外は `XmlErrorKind::UnsupportedEncoding` を返します。
> * **BOM・XML 宣言の厳格突合：** BOM 付き UTF-8 / UTF-16LE / UTF-16BE および BOM なし UTF-16（先頭 `3C 00` / `00 3C`）で入力されたバイト列は、先頭 XML 宣言の `encoding="..."` と矛盾する場合に `XmlErrorKind::EncodingMismatch` を返します。また、ASCII 互換の先頭バイト列で XML 宣言に UTF-16 系が指定されている場合も `XmlErrorKind::EncodingMismatch` で拒否されます。
> * **ASCII 互換宣言スキャンの上限：** BOM なし ASCII 互換バイト列からの宣言抽出は、先頭 256 バイト以内に `?>` が完結し、かつ宣言部がすべて ASCII（`<= 0x7F`）である場合にのみ実行されます。宣言がない場合は `XmlEncoding::Utf8` としてデコードされます。
> * **書き出し時の XML 宣言自動整合：** バイト列書き出し時は、先頭 XML 宣言の `encoding` 属性値が対象 `XmlEncoding` の [`header_name`](#header_name) へ自動的に書き換えられた上で符号化されます。UTF-16 系 4 バリアントはいずれも XML 宣言に `"UTF-16"` を出力します。
> * **`from_label` は BOM なしバリアントを返す：** [`from_label`](#from_label) はラベル文字列のみから判定するため、`*Bom` 付きバリアント（`Utf8Bom`・`Utf16LeBom`・`Utf16BeBom`）は返しません。

---

## 定義

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub enum XmlEncoding {
    /// UTF-8（BOM なし・既定）
    #[default]
    Utf8,
    /// UTF-8（BOM あり）
    Utf8Bom,
    /// UTF-16LE（BOM なし）
    Utf16Le,
    /// UTF-16LE（BOM あり）
    Utf16LeBom,
    /// UTF-16BE（BOM なし）
    Utf16Be,
    /// UTF-16BE（BOM あり）
    Utf16BeBom,
    /// Shift_JIS（CP932 / Windows-31J）
    ShiftJis,
    /// EUC-JP
    EucJp,
    /// ISO-2022-JP
    Iso2022Jp,
    /// ISO-8859-1（Latin-1）
    Latin1,
    /// US-ASCII
    Ascii,
}
```

---

## バリアント一覧

全 11 バリアントの一覧です。

[コード例を見る](../../../examples/System.Xml/types/XmlEncoding.md#xmlencoding_usage)

| バリアント | 既定 | `header_name()` | 出力先頭 BOM | 説明 |
| :--- | :--- | :--- | :--- | :--- |
| `Utf8` | はい | `"UTF-8"` | なし（※） | UTF-8（BOM なし）。既定値。※`XmlWriterSettings::write_utf8_bom = true` の場合のみ `EF BB BF` を前置 |
| `Utf8Bom` | いいえ | `"UTF-8"` | `EF BB BF` | UTF-8（BOM あり） |
| `Utf16Le` | いいえ | `"UTF-16"` | なし | UTF-16 リトルエンディアン（BOM なし）。読込時は先頭 `3C 00 3F 00` または `3C 00` で自動判別 |
| `Utf16LeBom` | いいえ | `"UTF-16"` | `FF FE` | UTF-16 リトルエンディアン（BOM あり） |
| `Utf16Be` | いいえ | `"UTF-16"` | なし | UTF-16 ビッグエンディアン（BOM なし）。読込時は先頭 `00 3C 00 3F` または `00 3C` で自動判別 |
| `Utf16BeBom` | いいえ | `"UTF-16"` | `FE FF` | UTF-16 ビッグエンディアン（BOM あり） |
| `ShiftJis` | いいえ | `"Shift_JIS"` | なし | Shift_JIS（CP932 / Windows-31J 拡張文字対応） |
| `EucJp` | いいえ | `"EUC-JP"` | なし | EUC-JP |
| `Iso2022Jp` | いいえ | `"ISO-2022-JP"` | なし | ISO-2022-JP |
| `Latin1` | いいえ | `"ISO-8859-1"` | なし | ISO-8859-1（Latin-1） |
| `Ascii` | いいえ | `"US-ASCII"` | なし | US-ASCII |

---

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 値型として複製・コピー・デバッグ出力します |
| `Default` | `XmlEncoding::Utf8` を返します |
| `PartialEq`, `Eq`, `Hash` | バリアント単位（BOM 有無およびエンディアンも区別）で等値比較・ハッシュ化します |

---

## メソッド一覧（全 2 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `header_name` | `Encoding.WebName` 相当 | `&'static str` | XML 宣言の `encoding="..."` 属性に出力する標準名を返します（`const fn`） | [例](../../../examples/System.Xml/types/XmlEncoding.md#header_name) |
| `from_label` | `Encoding.GetEncoding(string)` 相当 | `Option<Self>` | 大小文字・前後 XML 空白を無視して宣言ラベルから `XmlEncoding` を解決します | [例](../../../examples/System.Xml/types/XmlEncoding.md#from_label) |

---

## メソッド詳細

### header_name
[コード例を見る](../../../examples/System.Xml/types/XmlEncoding.md#header_name)

```rust
pub const fn header_name(self) -> &'static str
```

XML 宣言の `encoding="..."` 属性に出力する標準エンコーディング名を返します。

* **引数：** `self`（対象エンコーディング）
* **戻り値：** 静的文字列リテラル
  * `Utf8` / `Utf8Bom` → `"UTF-8"`
  * `Utf16Le` / `Utf16LeBom` / `Utf16Be` / `Utf16BeBom` → `"UTF-16"`
  * `ShiftJis` → `"Shift_JIS"`
  * `EucJp` → `"EUC-JP"`
  * `Iso2022Jp` → `"ISO-2022-JP"`
  * `Latin1` → `"ISO-8859-1"`
  * `Ascii` → `"US-ASCII"`
* **エラー・境界挙動：** 失敗しません（`const fn`）。BOM 有無や UTF-16 エンディアンはいずれも正規化され、`"UTF-8"` または `"UTF-16"` が返ります。

### from_label
[コード例を見る](../../../examples/System.Xml/types/XmlEncoding.md#from_label)

```rust
pub fn from_label(label: &str) -> Option<Self>
```

XML 宣言の `encoding` 属性値などのラベル文字列を、前後の XML 1.0 空白（`' '`・`'\t'`・`'\r'`・`'\n'`）および ASCII 大小文字の差異を無視して `XmlEncoding` に解決します。ヒープ確保は一切行わず、32 バイトのスタックバッファ上で正規化して照合します。

* **引数：**
  * `label: &str` — エンコーディング宣言ラベル（例：`"Shift_JIS"`, `"windows-31j"`, `"UTF-16BE"`, `" latin1 "`）
* **戻り値：** 解決成功時は `Some(XmlEncoding)`、非対応・不正時は `None`
* **対応ラベル一覧（全 57 種、小文字正規化後）：**
  * `Utf8`（4 種）：`"utf-8"`, `"utf8"`, `"unicode-1-1-utf-8"`, `"cp65001"`
  * `Utf16Le`（7 種）：`"utf-16"`, `"utf16"`, `"utf-16le"`, `"utf16le"`, `"ucs-2"`, `"ucs-2le"`, `"unicode"`
  * `Utf16Be`（4 種）：`"utf-16be"`, `"utf16be"`, `"ucs-2be"`, `"unicodefffe"`
  * `ShiftJis`（11 種）：`"shift_jis"`, `"shift-jis"`, `"sjis"`, `"s-jis"`, `"cp932"`, `"windows-31j"`, `"ms932"`, `"cswindows31j"`, `"csshiftjis"`, `"x-sjis"`, `"ms_kanji"`
  * `EucJp`（6 種）：`"euc-jp"`, `"euc_jp"`, `"eucjp"`, `"x-euc-jp"`, `"cseucpkdfmtjapanese"`, `"cp51932"`
  * `Iso2022Jp`（6 種）：`"iso-2022-jp"`, `"iso2022-jp"`, `"iso2022jp"`, `"csiso2022jp"`, `"jis"`, `"cp50220"`
  * `Latin1`（11 種）：`"iso-8859-1"`, `"iso_8859-1"`, `"iso8859-1"`, `"iso88591"`, `"latin1"`, `"latin-1"`, `"l1"`, `"cp819"`, `"ibm819"`, `"csisolatin1"`, `"cp28591"`
  * `Ascii`（8 種）：`"us-ascii"`, `"ascii"`, `"ansi_x3.4-1968"`, `"iso-ir-6"`, `"cp367"`, `"ibm367"`, `"csascii"`, `"cp20127"`
* **エラー・境界挙動：**
  * 前後の XML 空白除去後に空文字列、33 バイト以上、または非 ASCII 文字を含む場合は `None` を返します。
  * 上記一覧に含まれないラベル（例：`"utf-32"`・`"ebcdic"` 等）は `None` を返します。
  * `*Bom` 付きバリアント（`Utf8Bom`・`Utf16LeBom`・`Utf16BeBom`）は返りません。
