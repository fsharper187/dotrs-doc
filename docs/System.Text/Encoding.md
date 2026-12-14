[仕様トップ](../index.md) > [System.Text](./index.md) > Encoding ｜ [このクラスのコード例一覧へ](../../examples/System.Text/Encoding.md)

# Encoding (`Encoding`, `normalize_japanese_symbols`)

外部クレート依存ゼロ・Pure Safe Rust で実装された全 13 種の文字エンコーディング変換・自動推定・固定長レコード整形エンジン `Encoding` と、日本語互換記号（7 組）を正規化する関数 `normalize_japanese_symbols` です。UTF 系・ASCII・Latin-1 に加え、Shift_JIS (CP932)・EUC-JP (JIS X 0208 / 0212)・ISO-2022-JP・IBM EBCDIC 日本語漢字コード（CP930 / CP939）をサポートします。

* **名前空間：** `dotrs::System::Text`（`dotrs::prelude::Encoding` でも再公開、`normalize_japanese_symbols` は `dotrs::System::Text::normalize_japanese_symbols`）
* **対応する .NET 11 型：** `System.Text.Encoding`
* **必要な Cargo Feature：** `encoding`（既定で有効）
* **導出トレイト（`Encoding`）：** `Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`

```rust
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Hash)]
pub enum Encoding {
    #[default]
    Utf8,
    Utf8Bom,
    Utf16Le,
    Utf16Be,
    Utf32Le,
    Utf32Be,
    Ascii,
    Latin1,
    ShiftJis,
    EucJp,
    Iso2022Jp,
    Cp930,
    Cp939,
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **継承階層を持たない軽量 `Copy` 列挙型：** .NET の抽象クラス `System.Text.Encoding` と派生クラス群（`UTF8Encoding` 等）を廃し、1 バイトの `Copy` な列挙型 `Encoding` として設計されています。各変換処理は `EncodingOptions` やフォールバック引数で挙動を切り替えます。
> * **失敗時の `Result<_, EncodingError>` 返却：** `decode`・`encode` は既定で厳密（Strict）モードであり、不正バイト列・途切れ EOF・表現不能文字・未定義コードに対して例外を投げず、入力先頭からのバイト位置と長さ付きの [`EncodingError`](./types/EncodingError.md) を返します。置換時は `*_lossy` / `*_replace`、動的解決には `*_with_map` / `*_with_hook` を使用します。
> * **日本語 7 組記号の互換異体字吸収とスタイル選択：** 波ダッシュ/全角チルダ（`U+301C`/`U+FF5E`）、負号/全角マイナス（`U+2212`/`U+FF0D`）、平行記号（`U+2016`/`U+2225`）、セント（`U+00A2`/`U+FFE0`）、ポンド（`U+00A3`/`U+FFE1`）、否定（`U+00AC`/`U+FFE2`）、ダッシュ/ホリゾンタルバー（`U+2014`/`U+2015`）の 7 組を、既定の [`EncodingOptions`](./types/EncodingOptions.md) でエンコード時に自動受理し、デコード時は [`GlyphStyle`](./types/GlyphStyle.md) で変換先スタイルを制御できます。
> * **EBCDIC (CP930 / CP939) と固定長レコード API：** .NET 標準では追加プロバイダが必要な IBM930（カタカナ拡張）・IBM939（英小文字拡張）を標準搭載し、メインフレーム／汎用機連携向けの文字境界・シフト整合性保護切り詰め（`truncate_encoded_bytes`）および固定長パディング（`encode_fixed_field`）を提供します。
> * **UTF-8 の仕様外バイト・BOM 除去：** デコード時は既定で先頭 BOM（`EncodingOptions::strip_bom_on_decode == true`）を自動除去します。`Encoding::Utf8` でも先頭 `EF BB BF` が存在すれば除去されます。

## バリアント一覧

| バリアント | IANA / IBM 名 (`name`) | コードページ (`code_page`) | BOM (`bom_bytes`) | 説明 |
| :--- | :--- | :--- | :--- | :--- |
| `Utf8`（既定） | `"utf-8"` | `Some(65001)` | `b""` | BOM なし UTF-8 |
| `Utf8Bom` | `"utf-8-bom"` | `Some(65001)` | `b"\xEF\xBB\xBF"` | エンコード時に UTF-8 BOM を先頭付与 |
| `Utf16Le` | `"utf-16le"` | `Some(1200)` | `b"\xFF\xFE"` | リトルエンディアン UTF-16（エンコード時は BOM なし） |
| `Utf16Be` | `"utf-16be"` | `Some(1201)` | `b"\xFE\xFF"` | ビッグエンディアン UTF-16（エンコード時は BOM なし） |
| `Utf32Le` | `"utf-32le"` | `Some(12000)` | `b"\xFF\xFE\x00\x00"` | リトルエンディアン UTF-32（エンコード時は BOM なし） |
| `Utf32Be` | `"utf-32be"` | `Some(12001)` | `b"\x00\x00\xFE\xFF"` | ビッグエンディアン UTF-32（エンコード時は BOM なし） |
| `Ascii` | `"us-ascii"` | `Some(20127)` | `b""` | 7-bit US-ASCII (`0x00..=0x7F`) |
| `Latin1` | `"iso-8859-1"` | `Some(28591)` | `b""` | ISO-8859-1（`0x00..=0xFF` と `U+0000..=U+00FF` の全 256 符号位置を 1:1 対応） |
| `ShiftJis` | `"shift_jis"` | `Some(932)` | `b""` | Windows-31J (CP932) 準拠 Shift_JIS（半角カナ・NEC/IBM 拡張・外字 PUA `U+E000..=U+E757` 対応） |
| `EucJp` | `"euc-jp"` | `Some(51932)` | `b""` | EUC-JP（ASCII・JIS X 0208・半角カナ `0x8E`・JIS X 0212 補助漢字 `0x8F` デコード対応） |
| `Iso2022Jp` | `"iso-2022-jp"` | `Some(50220)` | `b""` | 7-bit JIS（`ESC ( B`, `ESC ( J`, `ESC ( I`, `ESC $ B`, `ESC $ @` 対応） |
| `Cp930` | `"IBM930"` | `Some(930)` | `b""` | 日本語 EBCDIC カタカナ拡張（SBCS CP290 + DBCS CCSID 300、`SO`/`SI` シフト制御） |
| `Cp939` | `"IBM939"` | `Some(939)` | `b""` | 日本語 EBCDIC 英小文字拡張（SBCS CP1027 + DBCS CCSID 300、`SO`/`SI` シフト制御） |

## メソッド・関数一覧

### メタデータ・解決 (`Encoding`)

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `name` | `Encoding.WebName` | `&'static str` | IANA / IBM 標準のエンコーディング名を返します（`const fn`） | [例](../../examples/System.Text/Encoding.md#name) |
| `from_name` | `Encoding.GetEncoding(string)` | `Option<Self>` | ラベル文字列（大小文字・前後空白無視）からエンコーディングを解決します | [例](../../examples/System.Text/Encoding.md#from_name) |
| `code_page` | `Encoding.CodePage` | `Option<u32>` | Windows / IBM 互換のコードページ番号を返します（`const fn`） | [例](../../examples/System.Text/Encoding.md#code_page) |
| `from_code_page` | `Encoding.GetEncoding(int)` | `Option<Self>` | コードページ番号からエンコーディングを解決します（`const fn`） | [例](../../examples/System.Text/Encoding.md#from_code_page) |
| `bom_bytes` | `Encoding.GetPreamble` | `&'static [u8]` | 対応する BOM バイト列（存在しない場合は空スライス）を返します（`const fn`） | [例](../../examples/System.Text/Encoding.md#bom_bytes) |
| `is_single_byte` | `Encoding.IsSingleByte` | `bool` | 1 バイト固定長エンコーディング（`Ascii` / `Latin1`）かを返します（`const fn`） | [例](../../examples/System.Text/Encoding.md#is_single_byte) |
| `is_ebcdic` | 独自拡張 | `bool` | EBCDIC 系（`Cp930` / `Cp939`）であるかを返します（`const fn`） | [例](../../examples/System.Text/Encoding.md#is_ebcdic) |

### 自動判定 (`Encoding`)

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `detect` | 独自拡張 | `Self` | バイト列から文字エンコーディングを自動推定して返します | [例](../../examples/System.Text/Encoding.md#detect) |
| `detect_detailed` | 独自拡張 | [`DetectedEncoding`](./types/DetectedEncoding.md) | 信頼度（`0..=100`）および BOM 有無付きで自動推定します | [例](../../examples/System.Text/Encoding.md#detect_detailed) |

### デコード (`Encoding`)

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `decode` | `Encoding.GetString(byte[])` | `Result<String, EncodingError>` | 既定オプション・厳密モードでバイト列を文字列へデコードします | [例](../../examples/System.Text/Encoding.md#decode) |
| `decode_strict` | `Encoding.GetEncoding(..., ExceptionFallback)` | `Result<String, EncodingError>` | 既定オプション・厳密モードでデコードします（`decode` の明示的別名） | [例](../../examples/System.Text/Encoding.md#decode_strict) |
| `decode_with_options` | 独自拡張 | `Result<String, EncodingError>` | 指定した [`EncodingOptions`](./types/EncodingOptions.md) で厳密デコードします | [例](../../examples/System.Text/Encoding.md#decode_with_options) |
| `decode_lossy` | `DecoderReplacementFallback("\uFFFD")` | `String` | 不正シーケンス・未定義コードを `U+FFFD` へ置換してデコードします | [例](../../examples/System.Text/Encoding.md#decode_lossy) |
| `decode_replace` | `DecoderReplacementFallback` | `String` | 不正シーケンス・未定義コードを指定した文字列へ置換してデコードします | [例](../../examples/System.Text/Encoding.md#decode_replace) |
| `decode_with_map` | 独自拡張 | `Result<String, EncodingError>` | [`DecodeMap`](./types/DecodeMap.md) で外字・未定義バイト列を置換しながらデコードします | [例](../../examples/System.Text/Encoding.md#decode_with_map) |
| `decode_with_hook` | `DecoderFallbackBuffer` 相当 | `Result<String, EncodingError>` | 不正・未定義バイト列を動的フッククロージャへ委譲しながらデコードします | [例](../../examples/System.Text/Encoding.md#decode_with_hook) |

### エンコード (`Encoding`)

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `encode` | `Encoding.GetBytes(string)` | `Result<Vec<u8>, EncodingError>` | 既定オプション・厳密モードで文字列をバイト列へエンコードします | [例](../../examples/System.Text/Encoding.md#encode) |
| `encode_strict` | `Encoding.GetEncoding(..., ExceptionFallback)` | `Result<Vec<u8>, EncodingError>` | 既定オプション・厳密モードでエンコードします（`encode` の明示的別名） | [例](../../examples/System.Text/Encoding.md#encode_strict) |
| `encode_with_options` | 独自拡張 | `Result<Vec<u8>, EncodingError>` | 指定した [`EncodingOptions`](./types/EncodingOptions.md) で厳密エンコードします | [例](../../examples/System.Text/Encoding.md#encode_with_options) |
| `encode_lossy` | `EncoderReplacementFallback("?")` | `Vec<u8>` | 表現不能文字を `'?'`（EBCDIC は `0x6F`）へ置換してエンコードします | [例](../../examples/System.Text/Encoding.md#encode_lossy) |
| `encode_replace` | `EncoderReplacementFallback` | `Result<Vec<u8>, EncodingError>` | 表現不能文字を指定文字列へ置換してエンコードします | [例](../../examples/System.Text/Encoding.md#encode_replace) |
| `encode_with_map` | 独自拡張 | `Result<Vec<u8>, EncodingError>` | [`EncodeMap`](./types/EncodeMap.md) で外字・表現不能文字を置換しながらエンコードします | [例](../../examples/System.Text/Encoding.md#encode_with_map) |
| `encode_with_hook` | `EncoderFallbackBuffer` 相当 | `Result<Vec<u8>, EncodingError>` | 表現不能文字を [`EncodeSink`](./types/EncodeSink.md) 経由の動的フックへ委譲してエンコードします | [例](../../examples/System.Text/Encoding.md#encode_with_hook) |

### 固定長レコード切り詰め・パディング (`Encoding`)

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `valid_truncate_len` | 独自拡張 | `Result<usize, EncodingError>` | 文字境界・シフト整合性を壊さずそのまま切り取れる最大バイト長を返します | [例](../../examples/System.Text/Encoding.md#valid_truncate_len) |
| `truncate_encoded_bytes` | 独自拡張 | `Result<Vec<u8>, EncodingError>` | `max_bytes` 以内で安全に切り詰め、必要なら `SI` / `ESC ( B` を自動付与します | [例](../../examples/System.Text/Encoding.md#truncate_encoded_bytes) |
| `encode_fixed_field` | 独自拡張 | `Result<Vec<u8>, EncodingError>` | 厳密モードでエンコード後、境界安全切り詰めとパディングを行い厳密に `byte_len` バイトを生成します | [例](../../examples/System.Text/Encoding.md#encode_fixed_field) |
| `encode_fixed_field_lossy` | 独自拡張 | `Vec<u8>` | 置換モードで固定長レコードを生成します（境界端数時は `0x00` 補完） | [例](../../examples/System.Text/Encoding.md#encode_fixed_field_lossy) |

### 日本語記号正規化関数

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `normalize_japanese_symbols` | 独自拡張 | `String` | 日本語 7 組の互換記号を指定 [`GlyphStyle`](./types/GlyphStyle.md) へ統一します | [例](../../examples/System.Text/Encoding.md#normalize_japanese_symbols) |

---

## メソッド・関数詳細

### name
[コード例を見る](../../examples/System.Text/Encoding.md#name)

```rust
pub const fn name(self) -> &'static str
```

このエンコーディングに対応する IANA 標準名（EBCDIC 系は IBM 標準名）を返します。

* **引数：** なし
* **戻り値：** `"utf-8"`, `"utf-8-bom"`, `"utf-16le"`, `"utf-16be"`, `"utf-32le"`, `"utf-32be"`, `"us-ascii"`, `"iso-8859-1"`, `"shift_jis"`, `"euc-jp"`, `"iso-2022-jp"`, `"IBM930"`, `"IBM939"` のいずれか

### from_name
[コード例を見る](../../examples/System.Text/Encoding.md#from_name)

```rust
pub fn from_name(label: &str) -> Option<Self>
```

エンコーディング名やコードページ名などのラベル文字列から `Encoding` を解決します。前後の ASCII 空白文字を除去し、ASCII 大文字・小文字を区別せずに照合します。

* **引数：**
  * `label: &str` — エンコーディングのラベル文字列
* **戻り値：** 一致した場合は `Some(Encoding)`、未知のラベルの場合は `None`
* **境界挙動：** トリム後の長さが 0 バイト、32 バイト超過、または非 ASCII 文字を含む場合は `None` を返します。主なエイリアスは以下のとおりです：
  * `Utf8`: `"utf-8"`, `"utf8"`, `"unicode-1-1-utf-8"`, `"cp65001"`
  * `Utf8Bom`: `"utf-8-bom"`, `"utf8-bom"`, `"utf-8-sig"`, `"utf8-sig"`, `"utf8bom"`
  * `Utf16Le`: `"utf-16le"`, `"utf16le"`, `"utf-16"`, `"utf16"`, `"ucs-2"`, `"ucs-2le"`, `"ucs2"`, `"unicode"`, `"cp1200"`
  * `Utf16Be`: `"utf-16be"`, `"utf16be"`, `"ucs-2be"`, `"unicodefffe"`, `"cp1201"`
  * `Utf32Le`: `"utf-32le"`, `"utf32le"`, `"utf-32"`, `"utf32"`, `"ucs-4le"`, `"cp12000"`
  * `Utf32Be`: `"utf-32be"`, `"utf32be"`, `"ucs-4be"`, `"cp12001"`
  * `Ascii`: `"us-ascii"`, `"ascii"`, `"ansi_x3.4-1968"`, `"iso-ir-6"`, `"cp367"`, `"ibm367"`, `"csascii"`, `"cp20127"`
  * `Latin1`: `"iso-8859-1"`, `"iso_8859-1"`, `"iso8859-1"`, `"iso88591"`, `"latin1"`, `"latin-1"`, `"l1"`, `"cp819"`, `"ibm819"`, `"csisolatin1"`, `"cp28591"`
  * `ShiftJis`: `"shift_jis"`, `"shift-jis"`, `"sjis"`, `"s-jis"`, `"cp932"`, `"windows-31j"`, `"ms932"`, `"cswindows31j"`, `"csshiftjis"`, `"x-sjis"`, `"ms_kanji"`
  * `EucJp`: `"euc-jp"`, `"euc_jp"`, `"eucjp"`, `"x-euc-jp"`, `"cseucpkdfmtjapanese"`, `"cp51932"`
  * `Iso2022Jp`: `"iso-2022-jp"`, `"iso2022-jp"`, `"iso2022jp"`, `"csiso2022jp"`, `"jis"`, `"cp50220"`
  * `Cp930`: `"ibm930"`, `"cp930"`, `"ibm-930"`, `"cp-930"`, `"ccsid930"`, `"ccsid-930"`, `"csibm930"`, `"cp50930"`, `"50930"`
  * `Cp939`: `"ibm939"`, `"cp939"`, `"ibm-939"`, `"cp-939"`, `"ccsid939"`, `"ccsid-939"`, `"csibm939"`, `"cp50939"`, `"50939"`

### code_page
[コード例を見る](../../examples/System.Text/Encoding.md#code_page)

```rust
pub const fn code_page(self) -> Option<u32>
```

Windows / IBM 互換のコードページ番号を返します（全 13 バリアントで `Some(_)` を返します）。

* **引数：** なし
* **戻り値：** 対応するコードページ番号（`Utf8` / `Utf8Bom` は `65001`、`Cp930` は `930`、`Cp939` は `939` 等）

### from_code_page
[コード例を見る](../../examples/System.Text/Encoding.md#from_code_page)

```rust
pub const fn from_code_page(cp: u32) -> Option<Self>
```

コードページ番号から `Encoding` を解決します。

* **引数：**
  * `cp: u32` — コードページ番号
* **戻り値：** 対応する `Some(Encoding)`（`65001` は `Utf8`、`930` / `50930` は `Cp930`、`939` / `50939` は `Cp939`）、未対応番号は `None`

### bom_bytes
[コード例を見る](../../examples/System.Text/Encoding.md#bom_bytes)

```rust
pub const fn bom_bytes(self) -> &'static [u8]
```

このエンコーディングに対応するバイトオーダーマーク（BOM）のバイト列を返します。BOM を持たないエンコーディングでは空スライス `b""` を返します。

* **引数：** なし
* **戻り値：** `Utf8Bom` (`EF BB BF`)・`Utf16Le` (`FF FE`)・`Utf16Be` (`FE FF`)・`Utf32Le` (`FF FE 00 00`)・`Utf32Be` (`00 00 FE FF`) の BOM スライス、それ以外は `b""`

### is_single_byte
[コード例を見る](../../examples/System.Text/Encoding.md#is_single_byte)

```rust
pub const fn is_single_byte(self) -> bool
```

1 文字が常に 1 バイトの固定長エンコーディング（`Ascii` または `Latin1`）であるかを返します。

* **引数：** なし
* **戻り値：** `Ascii` または `Latin1` の場合 `true`、それ以外は `false`

### is_ebcdic
[コード例を見る](../../examples/System.Text/Encoding.md#is_ebcdic)

```rust
pub const fn is_ebcdic(self) -> bool
```

EBCDIC 系エンコーディング（`Cp930` または `Cp939`）であるかを返します。

* **引数：** なし
* **戻り値：** `Cp930` または `Cp939` の場合 `true`、それ以外は `false`

### detect
[コード例を見る](../../examples/System.Text/Encoding.md#detect)

```rust
pub fn detect(bytes: &[u8]) -> Self
```

バイト列から最も可能性の高い `Encoding` を自動推定します。詳細は [`detect_detailed`](#detect_detailed) と同一の 4 段階判定ロジックを使用します。

* **引数：**
  * `bytes: &[u8]` — 判定対象のバイト列
* **戻り値：** 推定された `Encoding`

### detect_detailed
[コード例を見る](../../examples/System.Text/Encoding.md#detect_detailed)

```rust
pub fn detect_detailed(bytes: &[u8]) -> DetectedEncoding
```

バイト列から文字エンコーディングを信頼度（`0..=100`）および BOM 有無付きで自動推定します。以下の 4 段階で判定します：

1. **Stage 1（BOM 判定・信頼度 100）：** 4 バイト UTF-32 BOM（`Utf32Le` / `Utf32Be`）を 2 バイト UTF-16LE BOM より先に判定し、続いて `Utf8Bom`・`Utf16Le`・`Utf16Be` の BOM を検査します。
2. **Stage 2（空入力・ISO-2022-JP・NUL なし ASCII）：** 空バイト列は `Utf8`（信頼度 `50`）、`ESC ( B` / `ESC ( J` / `ESC ( I` / `ESC $ B` / `ESC $ @` を含み厳密デコード可能な 7-bit データは `Iso2022Jp`（信頼度 `98`）、NUL なしの純粋 ASCII は `Ascii`（信頼度 `95`）を返します。
3. **Stage 3（NUL 含有時の BOM なし UTF-32 / UTF-16）：** `0x00` を含む場合は 4 バイト境界スカラー値チェック（`Utf32Le` / `Utf32Be`、信頼度 `92`）および 2 バイト周期チェック（`Utf16Le` / `Utf16Be`、信頼度 `90`）を評価し、それでも一致しない純 ASCII は `Ascii`（信頼度 `85`）とします。
4. **Stage 4（UTF-8・Shift_JIS・EUC-JP・純日本語 UTF-16 スコアリング）：** 非 ASCII 文字を含む有効な UTF-8 は `Utf8`（信頼度 `97..=99`）。それ以外は Shift_JIS・EUC-JP・NUL なし日本語 UTF-16 をスコアリングして最高スコアを採用し（信頼度 `75..=95`、純日本語 UTF-16 は `88`）、いずれにも一致しない場合は `Latin1`（信頼度 `40`）へフォールバックします。

* **引数：**
  * `bytes: &[u8]` — 判定対象のバイト列
* **戻り値：** [`DetectedEncoding`](./types/DetectedEncoding.md)
* **境界挙動：** EBCDIC（`Cp930` / `Cp939`）はバイト値域が Shift_JIS / Latin-1 と重複するため自動推定の対象外です（必要な場合は明示指定してください）。

### decode
[コード例を見る](../../examples/System.Text/Encoding.md#decode)

```rust
pub fn decode(self, bytes: &[u8]) -> Result<String, EncodingError>
```

既定の [`EncodingOptions::new()`](./types/EncodingOptions.md#new)・厳密モードでバイト列を UTF-8 `String` へデコードします。

* **引数：**
  * `bytes: &[u8]` — デコードする入力バイト列
* **戻り値：** 成功時は `Ok(String)`
* **エラー条件：** 不正なバイト列（`InvalidByteSequence`）、文字途中で終了した入力（`UnexpectedEof`）、未定義コード（`UndefinedCode`）が含まれる場合は [`EncodingError`](./types/EncodingError.md) を返します

### decode_strict
[コード例を見る](../../examples/System.Text/Encoding.md#decode_strict)

```rust
pub fn decode_strict(self, bytes: &[u8]) -> Result<String, EncodingError>
```

[`decode`](#decode) と完全に同一の挙動を持つ明示的別名です。厳密モードでバイト列をデコードします。

* **引数：**
  * `bytes: &[u8]` — デコードする入力バイト列
* **戻り値：** 成功時は `Ok(String)`、不正データ時は `Err(EncodingError)`

### decode_with_options
[コード例を見る](../../examples/System.Text/Encoding.md#decode_with_options)

```rust
pub fn decode_with_options(
    self,
    bytes: &[u8],
    options: EncodingOptions,
) -> Result<String, EncodingError>
```

[`EncodingOptions`](./types/EncodingOptions.md)（先頭 BOM 自動除去の有効/無効、日本語記号デコード時の [`GlyphStyle`](./types/GlyphStyle.md)）を指定し、厳密モードでデコードします。

* **引数：**
  * `bytes: &[u8]` — デコードする入力バイト列
  * `options: EncodingOptions` — デコード詳細オプション
* **戻り値：** 成功時は `Ok(String)`、不正データ時は `Err(EncodingError)`

### decode_lossy
[コード例を見る](../../examples/System.Text/Encoding.md#decode_lossy)

```rust
pub fn decode_lossy(self, bytes: &[u8]) -> String
```

不正なバイトシーケンス、未定義コード、文字途中で切れた末尾バイトを Unicode 置換文字 `U+FFFD`（`"\u{FFFD}"`）に置き換えてデコードします。エラーを返さず常に文字列を返します。

* **引数：**
  * `bytes: &[u8]` — デコードする入力バイト列
* **戻り値：** デコード済み `String`（不正箇所は `"\u{FFFD}"`）
* **境界挙動：** Shift_JIS や EUC-JP で 2 バイト目の位置に ASCII バイト（`<= 0x7F`）が現れた場合は先行 1 バイトのみを `U+FFFD` に置換し、ASCII バイト自体は次の文字として正しく回復解釈します。

### decode_replace
[コード例を見る](../../examples/System.Text/Encoding.md#decode_replace)

```rust
pub fn decode_replace(self, bytes: &[u8], replacement: &str) -> String
```

不正バイトシーケンス・未定義コード・途中 EOF を任意の代替文字列 `replacement` へ置き換えてデコードします。

* **引数：**
  * `bytes: &[u8]` — デコードする入力バイト列
  * `replacement: &str` — 不正箇所に挿入する代替 UTF-8 文字列
* **戻り値：** デコード済み `String`

### decode_with_map
[コード例を見る](../../examples/System.Text/Encoding.md#decode_with_map)

```rust
pub fn decode_with_map(
    self,
    bytes: &[u8],
    map: &DecodeMap<'_>,
) -> Result<String, EncodingError>
```

[`DecodeMap`](./types/DecodeMap.md) を参照しながらデコードします。不正・未定義シーケンスに遭遇した際、および `ShiftJis`（外字 PUA ポインタ `8836..=10715`）や `Cp930` / `Cp939`（EBCDIC DBCS PUA `U+E000..=U+F8FF`）を解釈する際に `map` に登録されたバイト列に一致すると対応する文字列へ置換します。

* **引数：**
  * `bytes: &[u8]` — デコードする入力バイト列
  * `map: &DecodeMap<'_>` — バイト列から文字列への置換マップ
* **戻り値：** 成功時は `Ok(String)`
* **エラー条件：** 不正・未定義シーケンスが `map` に登録されていない場合は元の [`EncodingError`](./types/EncodingError.md) を返します

### decode_with_hook
[コード例を見る](../../examples/System.Text/Encoding.md#decode_with_hook)

```rust
pub fn decode_with_hook<F>(self, bytes: &[u8], mut hook: F) -> Result<String, EncodingError>
where
    F: FnMut(UnmappedBytes<'_>) -> Result<String, EncodingError>,
```

不正・未定義・EOF 途切れのバイト列に遭遇するたびに動的クロージャ `hook` を呼び出して代替文字列を生成しながらデコードします。

* **引数：**
  * `bytes: &[u8]` — デコードする入力バイト列
  * `hook: F` — [`UnmappedBytes`](./types/EncodeSink.md#unmappedbytes) を受け取り `Result<String, EncodingError>` を返すクロージャ
* **戻り値：** 成功時は `Ok(String)`
* **エラー条件：** `hook` が `Err(EncodingError)` を返した場合は即座に中断してそのエラーを返します

### encode
[コード例を見る](../../examples/System.Text/Encoding.md#encode)

```rust
pub fn encode(self, text: &str) -> Result<Vec<u8>, EncodingError>
```

既定の [`EncodingOptions::new()`](./types/EncodingOptions.md#new)・厳密モードで UTF-8 文字列をターゲットエンコーディングのバイト列へ変換します。

* **引数：**
  * `text: &str` — エンコードする UTF-8 文字列
* **戻り値：** 成功時は `Ok(Vec<u8>)`（`Utf8Bom` の場合は先頭 `EF BB BF` 付き、`Iso2022Jp` は末尾で ASCII `ESC ( B` へ、`Cp930`/`Cp939` は `SI: 0x0F` へ復帰）
* **エラー条件：** ターゲットエンコーディングで表現できない文字が含まれる場合は [`EncodingErrorKind::UnmappableChar`](./types/EncodingError.md)（`offset` は入力 `text` 先頭からの UTF-8 バイト位置、`length` は `ch.len_utf8()`）を返します

### encode_strict
[コード例を見る](../../examples/System.Text/Encoding.md#encode_strict)

```rust
pub fn encode_strict(self, text: &str) -> Result<Vec<u8>, EncodingError>
```

[`encode`](#encode) と完全に同一の挙動を持つ明示的別名です。

* **引数：**
  * `text: &str` — エンコードする UTF-8 文字列
* **戻り値：** 成功時は `Ok(Vec<u8>)`、変換不可文字がある場合は `Err(EncodingError)`

### encode_with_options
[コード例を見る](../../examples/System.Text/Encoding.md#encode_with_options)

```rust
pub fn encode_with_options(
    self,
    text: &str,
    options: EncodingOptions,
) -> Result<Vec<u8>, EncodingError>
```

[`EncodingOptions`](./types/EncodingOptions.md)（特に日本語 7 組記号の互換異体字を自動受理するかを制御する `accept_compat_variants_on_encode`）を指定して厳密エンコードします。

* **引数：**
  * `text: &str` — エンコードする UTF-8 文字列
  * `options: EncodingOptions` — エンコード詳細オプション
* **戻り値：** 成功時は `Ok(Vec<u8>)`、変換不可文字がある場合は `Err(EncodingError)`

### encode_lossy
[コード例を見る](../../examples/System.Text/Encoding.md#encode_lossy)

```rust
pub fn encode_lossy(self, text: &str) -> Vec<u8>
```

ターゲットエンコーディングで表現できない文字を ASCII の `'?'`（EBCDIC `Cp930`/`Cp939` では SBCS `0x6F`）に置き換えてエンコードします。

* **引数：**
  * `text: &str` — エンコードする UTF-8 文字列
* **戻り値：** エンコードされたバイト列 `Vec<u8>`

### encode_replace
[コード例を見る](../../examples/System.Text/Encoding.md#encode_replace)

```rust
pub fn encode_replace(self, text: &str, replacement: &str) -> Result<Vec<u8>, EncodingError>
```

ターゲットエンコーディングで表現できない文字を指定した代替文字列 `replacement` へ置き換えてエンコードします。

* **引数：**
  * `text: &str` — エンコードする UTF-8 文字列
  * `replacement: &str` — 代替として埋め込む文字列
* **戻り値：** 成功時は `Ok(Vec<u8>)`
* **エラー条件：** `replacement` 自体に対象エンコーディングで表現できない文字が含まれている場合は `Err(EncodingError)`（`UnmappableChar`）を返します

### encode_with_map
[コード例を見る](../../examples/System.Text/Encoding.md#encode_with_map)

```rust
pub fn encode_with_map(
    self,
    text: &str,
    map: &EncodeMap<'_>,
) -> Result<Vec<u8>, EncodingError>
```

[`EncodeMap`](./types/EncodeMap.md) を参照しながらエンコードします。表現できない文字に遭遇した際、および `ShiftJis` / `Cp930` / `Cp939` の外字 PUA 文字（`ShiftJis` は `U+E000..=U+E757`、EBCDIC は `U+E000..=U+F8FF`）を変換する際に `map` に登録された代替文字列を厳密エンコードして出力します。

* **引数：**
  * `text: &str` — エンコードする UTF-8 文字列
  * `map: &EncodeMap<'_>` — 文字から代替文字列への置換マップ
* **戻り値：** 成功時は `Ok(Vec<u8>)`
* **エラー条件：** 未変換文字が `map` に登録されていない場合、または `map` の置換文字列が対象エンコーディングで表現できない場合は `Err(EncodingError)` を返します

### encode_with_hook
[コード例を見る](../../examples/System.Text/Encoding.md#encode_with_hook)

```rust
pub fn encode_with_hook<F>(self, text: &str, mut hook: F) -> Result<Vec<u8>, EncodingError>
where
    F: FnMut(UnmappedChar, &mut EncodeSink<'_>) -> Result<(), EncodingError>,
```

ターゲットエンコーディングで表現できない文字に遭遇するたびに動的フック `hook` を呼び出し、[`EncodeSink`](./types/EncodeSink.md) を通じてシフト状態（`Iso2022Jp` エスケープ状態や EBCDIC `SO`/`SI`）を壊さずに代替文字列や生 SBCS/DBCS バイト列を出力します。

* **引数：**
  * `text: &str` — エンコードする UTF-8 文字列
  * `hook: F` — [`UnmappedChar`](./types/EncodeSink.md#unmappedchar) と `&mut EncodeSink<'_>` を受け取るクロージャ
* **戻り値：** 成功時は `Ok(Vec<u8>)`
* **エラー条件：** `hook` または `EncodeSink` への書き込みが `Err(EncodingError)` を返した場合はそのエラーを返します

### valid_truncate_len
[コード例を見る](../../examples/System.Text/Encoding.md#valid_truncate_len)

```rust
pub fn valid_truncate_len(&self, bytes: &[u8], max_bytes: usize) -> Result<usize, EncodingError>
```

既にエンコード済みのバイト列 `bytes` について、`max_bytes` バイト以内で文字境界・サロゲートペア・BOM・シフト状態を破壊せずに「スライス `&bytes[..len]` としてそのまま安全に切り取れる」最大バイト長 `len` を返します。

* **引数：**
  * `bytes: &[u8]` — エンコード済みバイト列
  * `max_bytes: usize` — 切り詰め上限バイト数
* **戻り値：** 安全に切り取れる先頭からのバイト長 `Ok(usize)`
* **境界挙動：**
  * `Utf8Bom` で `max_bytes < 3` かつ先頭 BOM がある場合は `Ok(0)` を返します（BOM 途中で切らないため）。
  * `Utf16Le` / `Utf16Be` は 2 バイト単位かつサロゲートペア 4 バイト途中で分割しません。`Utf32Le` / `Utf32Be` は 4 バイト単位で切り詰めます。
  * `Cp930` / `Cp939` では `SI (0x0F)` で閉じられた最後の SBCS 境界位置、`Iso2022Jp` では `ESC ( B` で閉じられた最後の ASCII 境界位置を返します。
* **エラー条件：** 走査した範囲内に不正バイト列・未定義コード・途中 EOF がある場合は `Err(EncodingError)` を返します

### truncate_encoded_bytes
[コード例を見る](../../examples/System.Text/Encoding.md#truncate_encoded_bytes)

```rust
pub fn truncate_encoded_bytes(
    &self,
    bytes: &[u8],
    max_bytes: usize,
) -> Result<Vec<u8>, EncodingError>
```

エンコード済みバイト列 `bytes` を `max_bytes` 以内で安全に切り詰めた `Vec<u8>` を返します。`Cp930` / `Cp939` の DBCS 途中や `Iso2022Jp` の非 ASCII 状態で切り詰める場合、終端シーケンス（`SI: 0x0F` または `ESC ( B`）を含めても `max_bytes` 以内に収まる最大の文字境界まで採用し、終端シーケンスを自動付与して返します（空の `SO`+`SI` 対は出力しません）。

* **引数：**
  * `bytes: &[u8]` — エンコード済みバイト列
  * `max_bytes: usize` — 最大出力バイト数
* **戻り値：** シフト状態も完結した安全な切り詰め後バイト列 `Ok(Vec<u8>)`
* **エラー条件：** 走査範囲内に不正バイト列・未定義コード・途中 EOF がある場合は `Err(EncodingError)` を返します

### encode_fixed_field
[コード例を見る](../../examples/System.Text/Encoding.md#encode_fixed_field)

```rust
pub fn encode_fixed_field(
    &self,
    text: &str,
    byte_len: usize,
    direction: PadDirection,
    pad: FieldPad,
) -> Result<Vec<u8>, EncodingError>
```

文字列 `text` を厳密モードでエンコードしたうえで、`byte_len` を超える場合は [`truncate_encoded_bytes`](#truncate_encoded_bytes) により文字境界・`SO`/`SI`・`ESC ( B` を保って切り詰め、不足する場合は [`PadDirection`](./types/PadDirection.md) の方向へ [`FieldPad`](./types/FieldPad.md) で埋めて **厳密に `byte_len` バイト** の固定長レコードバイト列を生成します。

* **引数：**
  * `text: &str` — フィールド文字列
  * `byte_len: usize` — 出力する固定長レコードの厳密なバイト長
  * `direction: PadDirection` — パディング付加方向（[`PadDirection::Right`](./types/PadDirection.md) で左詰め・末尾埋め、[`PadDirection::Left`](./types/PadDirection.md) で右詰め・先頭埋め）
  * `pad: FieldPad` — パディング文字種別（[`FieldPad`](./types/FieldPad.md) 参照）
* **戻り値：** 厳密に `byte_len` バイトの `Ok(Vec<u8>)`
* **境界挙動：**
  * `Encoding::Utf8Bom` で `PadDirection::Left` を指定した場合、パディングは先頭 BOM（`EF BB BF`）の直後に挿入され BOM 位置が先頭に保たれます。
  * `FieldPad::FullwidthSpace` 指定時に残りバイト数へ全角空白が収まらない端数（例：UTF-8 で残り 1〜2 バイト、Shift_JIS で残り 1 バイト、EBCDIC で残り 3 バイト以下、ISO-2022-JP で残り 7 バイト以下）は半角空白で安全補完されます。
* **エラー条件：**
  * `Utf16Le` / `Utf16Be` で `byte_len` が 2 の倍数でない場合、または `Utf32Le` / `Utf32Be` で `byte_len` が 4 の倍数でない場合は `EncodingErrorKind::InvalidConfiguration` を返します。
  * `Ascii` / `Latin1` で `FieldPad::FullwidthSpace` を指定した場合は `UnmappableChar('\u{3000}')` を返します。
  * `FieldPad::CustomSbcs(b)` にエンコーディング上不正なバイト（例：EBCDIC に `0x0E`/`0x0F`、UTF-8/ASCII に `> 0x7F` 等）を指定した場合は `InvalidConfiguration` を返します。

### encode_fixed_field_lossy
[コード例を見る](../../examples/System.Text/Encoding.md#encode_fixed_field_lossy)

```rust
pub fn encode_fixed_field_lossy(
    &self,
    text: &str,
    byte_len: usize,
    direction: PadDirection,
    pad: FieldPad,
) -> Vec<u8>
```

[`encode_fixed_field`](#encode_fixed_field) の置換版です。表現できない文字は `'?'` へ置換され、`FieldPad::FullwidthSpace` が使用不能な `Ascii`/`Latin1` や不正な `CustomSbcs` 指定時も半角空白パディングへ安全にフォールバックします。また `Utf16*` / `Utf32*` に 2 または 4 の倍数でない `byte_len` が渡されてもエラーにせず、単位サイズ境界へ丸めてパディングしたうえで末尾を `0x00` で埋めて厳密に `byte_len` バイトを返します。

* **引数：**
  * `text: &str` — フィールド文字列
  * `byte_len: usize` — 出力する固定長レコードのバイト長
  * `direction: PadDirection` — パディング方向
  * `pad: FieldPad` — パディング文字種別
* **戻り値：** 厳密に `byte_len` バイトの `Vec<u8>`

### normalize_japanese_symbols
[コード例を見る](../../examples/System.Text/Encoding.md#normalize_japanese_symbols)

```rust
// dotrs::System::Text::normalize_japanese_symbols
pub fn normalize_japanese_symbols(text: &str, style: GlyphStyle) -> String
```

文字列中の日本語 7 組互換記号（`〜`/`～`, `−`/`－`, `‖`/`∥`, `¢`/`￠`, `£`/`￡`, `¬`/`￢`, `—`/`―`）を、指定された [`GlyphStyle`](./types/GlyphStyle.md) へ一括統一します。

* **引数：**
  * `text: &str` — 正規化対象の UTF-8 文字列
  * `style: GlyphStyle` — 統一先の記号スタイル方針
* **戻り値：** 正規化後の `String`
* **境界挙動：** `style == GlyphStyle::Standard` の場合、または `text.is_ascii()` が `true` の場合は変換を行わず入力の複製 `String::from(text)` を返します。`PreferWindows31J` 指定時は `～ － ∥ ￠ ￡ ￢ ―` 側へ、`PreferJisStandard` 指定時は `〜 − ‖ ¢ £ ¬ —` 側へ変換します。
