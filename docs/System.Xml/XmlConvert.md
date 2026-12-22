[仕様トップ](../index.md) > [System.Xml](./index.md) > XmlConvert ｜ [このクラスのコード例一覧へ](../../examples/System.Xml/XmlConvert.md)

# XmlConvert

XML 1.0 第 5 版および Namespaces in XML 1.0 に準拠した名前の可逆エスケープ／復元・妥当性検証、および W3C XML Schema（XSD）字句空間と Rust プリミティブ型・`dotrs` 日時 5 型・[`TimeSpan`](../System/TimeSpan.md) の相互変換を提供するユニット構造体です。

* **名前空間：** `dotrs::System::Xml::XmlConvert`（`dotrs::prelude` 非収録のため `use dotrs::System::Xml::XmlConvert;` のように明示的にインポートします）
* **対応する .NET 11 型：** `System.Xml.XmlConvert`
* **必要な Cargo Feature：** `xml`（`dotrs` では `encoding` および `fs` が自動的に有効化されます。`default` / `offline` Feature に含まれます）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・セキュリティ設計**
> * **例外廃止・Panic-Free 設計：** 検証系（`verify_*`）および文字列解析系（`to_*`）は例外を送出せず `XmlResult<T>`（`Result<T, XmlError>`）を返します。名前エスケープ／復元系（`encode_name`, `encode_local_name`, `decode_name`）および整形系（`format_*`）は失敗せず直接値を返します。
> * **ゼロアロケーション検証と長さ上限（DoS 防御）：** `verify_name` / `verify_nc_name` は入力スライス `&str` をそのまま借用して返すためメモリ割り当てを行いません。また、過大入力によるリソース枯渇を防ぐため UTF-8 バイト長の上限 **65,536 バイト** を設け、超過時は `XmlErrorKind::QuotaExceeded` を返します。
> * **大文字 16 進エスケープと非 BMP 文字：** `encode_name` / `encode_local_name` は不正文字および既存 `_xHHHH_` / `_xHHHHHHHH_` 衝突パターン先頭の `_` を大文字 16 進（`_xHHHH_` / `_x005F_`）でエスケープします。非 BMP 文字（`U+10000`〜`U+10FFFF`）は `.NET` の UTF-16 サロゲートペア表記ではなく 8 桁大文字 16 進 `_xHHHHHHHH_` として出力します。一方 `decode_name` は大文字・小文字双方の 4 桁／8 桁表記に加え、UTF-16 サロゲートペア連接表記（例：`"_xD83D__xDE00_"` / `"_xd83d__xde00_"`）も復元できます。
> * **XML 1.0 空白のみのトリム：** `to_*` 系メソッドが除去する前後空白は XML 1.0 規定の 4 文字（`' '`, `'\t'`, `'\r'`, `'\n'`）のみです。ノーブレークスペース（`U+00A0`）や全角空白（`U+3000`）は除去されないため不正値として扱われます。
> * **XSD 字句の厳格化：**
>   * `to_boolean` は `"true"`, `"false"`, `"1"`, `"0"` のみを受理し、`"TRUE"` や `"False"` 等を拒否します。
>   * `to_f32` / `to_f64` は非有限値として大文字小文字を含め完全一致の `"INF"`, `"-INF"`, `"NaN"` のみを受理し、`"+INF"`, `"Infinity"`, `"inf"`, `"nan"`, 16 進表記等の Rust 独自形式を拒否します。
> * **エラー種別の統一：** `to_*` 系の全変換失敗（桁あふれ・範囲外を含む）は `XmlErrorKind::InvalidValue` を返します。`verify_name` / `verify_nc_name` は空文字列・不正文字で `XmlErrorKind::InvalidName`、65,536 バイト超過で `XmlErrorKind::QuotaExceeded` を返します。`verify_xml_chars` は非許容文字検出時に `XmlErrorKind::InvalidCharacter` を返します。
> * **日時・期間型の分離と `format_*` 命名：** `.NET` の `XmlConvert.ToString(...)` オーバーロード群は、Rust にオーバーロードがないため `format_*` として型別に分離しています。また曖昧な `DateTime` / `XmlDateTimeSerializationMode` は廃止し、[`UtcDateTime`](../System/UtcDateTime.md)・[`OffsetDateTime`](../System/OffsetDateTime.md)・[`JstDateTime`](../System/JstDateTime.md)（独自拡張）・[`DateOnly`](../System/DateOnly.md)・[`TimeOnly`](../System/TimeOnly.md) の 5 型へ分離しています。`to_time_span` は XSD `duration` の年・月を固定換算（`1Y` = 365 日、`1M` = 30 日）し、小数秒はナノ秒精度（9 桁、10 桁目以降は切り捨て）で [`TimeSpan`](../System/TimeSpan.md) へ変換します。
> * **未収録の `.NET` メンバー：** `ToByte`, `ToSByte`, `ToInt16`, `ToUInt16`, `ToUInt32`, `ToDecimal`, `ToChar`, `ToGuid`, `EncodeNmToken`, `VerifyNMTOKEN`, `VerifyPublicId`, `VerifyTOKEN`, `VerifyWhitespace` 等は収録していません。

---

## 定義

```rust
pub struct XmlConvert;
```

---

## トレイト実装一覧

`XmlConvert` は関連関数のみを提供するユニット構造体であり、標準トレイト（`Clone`, `Copy`, `Debug`, `Default`, `PartialEq`, `Eq`, `Hash`, `Display` 等）は実装していません。

---

## メソッド一覧

### 名前エスケープ・復元（3 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `encode_name` | `XmlConvert.EncodeName(string)` | `String` | XML `Name`（`:` 許容）として不正な文字を `_xHHHH_` / `_xHHHHHHHH_` へ可逆変換 | [例](../../examples/System.Xml/XmlConvert.md#encode_name) |
| `encode_local_name` | `XmlConvert.EncodeLocalName(string)` | `String` | XML `NCName`（`:` も対象）として不正な文字を可逆変換 | [例](../../examples/System.Xml/XmlConvert.md#encode_local_name) |
| `decode_name` | `XmlConvert.DecodeName(string)` | `String` | `_xHHHH_` / `_xHHHHHHHH_` および UTF-16 サロゲートペア表記を復元 | [例](../../examples/System.Xml/XmlConvert.md#decode_name) |

### 妥当性検証（3 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `verify_name` | `XmlConvert.VerifyName(string)` | `XmlResult<&str>` | 文字列が XML 1.0 `Name` として有効か検証（上限 65,536 バイト） | [例](../../examples/System.Xml/XmlConvert.md#verify_name) |
| `verify_nc_name` | `XmlConvert.VerifyNCName(string)` | `XmlResult<&str>` | 文字列が Namespaces in XML 1.0 `NCName` として有効か検証（上限 65,536 バイト） | [例](../../examples/System.Xml/XmlConvert.md#verify_nc_name) |
| `verify_xml_chars` | `XmlConvert.VerifyXmlChars(string)` | `XmlResult<&str>` | 全文字が XML 1.0 許容文字（`Char`）か検証 | [例](../../examples/System.Xml/XmlConvert.md#verify_xml_chars) |

### 真偽値・整数変換（8 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `to_boolean` | `XmlConvert.ToBoolean(string)` | `XmlResult<bool>` | XSD `boolean`（`"true"`, `"false"`, `"1"`, `"0"`）を厳格解析 | [例](../../examples/System.Xml/XmlConvert.md#to_boolean) |
| `format_boolean` | `XmlConvert.ToString(bool)` | `&'static str` | `bool` を `"true"` または `"false"` へ変換（`const fn`） | [例](../../examples/System.Xml/XmlConvert.md#format_boolean) |
| `to_i32` | `XmlConvert.ToInt32(string)` | `XmlResult<i32>` | XSD `int`（`i32`）を解析 | [例](../../examples/System.Xml/XmlConvert.md#to_i32) |
| `format_i32` | `XmlConvert.ToString(int)` | `String` | `i32` を 10 進文字列へ整形 | [例](../../examples/System.Xml/XmlConvert.md#format_i32) |
| `to_i64` | `XmlConvert.ToInt64(string)` | `XmlResult<i64>` | XSD `long`（`i64`）を解析 | [例](../../examples/System.Xml/XmlConvert.md#to_i64) |
| `format_i64` | `XmlConvert.ToString(long)` | `String` | `i64` を 10 進文字列へ整形 | [例](../../examples/System.Xml/XmlConvert.md#format_i64) |
| `to_u64` | `XmlConvert.ToUInt64(string)` | `XmlResult<u64>` | XSD `unsignedLong`（`u64`）を解析 | [例](../../examples/System.Xml/XmlConvert.md#to_u64) |
| `format_u64` | `XmlConvert.ToString(ulong)` | `String` | `u64` を 10 進文字列へ整形 | [例](../../examples/System.Xml/XmlConvert.md#format_u64) |

### 浮動小数点変換（4 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `to_f32` | `XmlConvert.ToSingle(string)` | `XmlResult<f32>` | XSD `float`（`"INF"`, `"-INF"`, `"NaN"` 対応）を厳格解析 | [例](../../examples/System.Xml/XmlConvert.md#to_f32) |
| `format_f32` | `XmlConvert.ToString(float)` | `String` | `f32` を XSD 形式（`"INF"`, `"-INF"`, `"NaN"`, `"-0"` 対応）へ整形 | [例](../../examples/System.Xml/XmlConvert.md#format_f32) |
| `to_f64` | `XmlConvert.ToDouble(string)` | `XmlResult<f64>` | XSD `double`（`"INF"`, `"-INF"`, `"NaN"` 対応）を厳格解析 | [例](../../examples/System.Xml/XmlConvert.md#to_f64) |
| `format_f64` | `XmlConvert.ToString(double)` | `String` | `f64` を XSD 形式（`"INF"`, `"-INF"`, `"NaN"`, `"-0"` 対応）へ整形 | [例](../../examples/System.Xml/XmlConvert.md#format_f64) |

### 日時・日付・時刻・期間変換（12 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `to_utc_date_time` | `XmlConvert.ToDateTime(string, Utc)` 相当 | `XmlResult<UtcDateTime>` | ISO 8601 日時文字列を [`UtcDateTime`](../System/UtcDateTime.md) へ変換 | [例](../../examples/System.Xml/XmlConvert.md#to_utc_date_time) |
| `format_utc_date_time` | `XmlConvert.ToString(DateTime, Utc)` 相当 | `String` | [`UtcDateTime`](../System/UtcDateTime.md) を ISO 8601 文字列へ整形 | [例](../../examples/System.Xml/XmlConvert.md#format_utc_date_time) |
| `to_offset_date_time` | `XmlConvert.ToDateTimeOffset(string)` | `XmlResult<OffsetDateTime>` | ISO 8601 オフセット付き日時文字列を [`OffsetDateTime`](../System/OffsetDateTime.md) へ変換 | [例](../../examples/System.Xml/XmlConvert.md#to_offset_date_time) |
| `format_offset_date_time` | `XmlConvert.ToString(DateTimeOffset)` | `String` | [`OffsetDateTime`](../System/OffsetDateTime.md) を ISO 8601 文字列へ整形 | [例](../../examples/System.Xml/XmlConvert.md#format_offset_date_time) |
| `to_jst_date_time` | なし（`dotrs` 独自拡張） | `XmlResult<JstDateTime>` | ISO 8601 または日本ローカル日時文字列を [`JstDateTime`](../System/JstDateTime.md) へ変換 | [例](../../examples/System.Xml/XmlConvert.md#to_jst_date_time) |
| `format_jst_date_time` | なし（`dotrs` 独自拡張） | `String` | [`JstDateTime`](../System/JstDateTime.md) を ISO 8601 文字列へ整形 | [例](../../examples/System.Xml/XmlConvert.md#format_jst_date_time) |
| `to_date_only` | なし（`dotrs` 独自拡張） | `XmlResult<DateOnly>` | XSD `date` 文字列を [`DateOnly`](../System/DateOnly.md) へ変換 | [例](../../examples/System.Xml/XmlConvert.md#to_date_only) |
| `format_date_only` | なし（`dotrs` 独自拡張） | `String` | [`DateOnly`](../System/DateOnly.md) を ISO 8601 日付文字列へ整形 | [例](../../examples/System.Xml/XmlConvert.md#format_date_only) |
| `to_time_only` | なし（`dotrs` 独自拡張） | `XmlResult<TimeOnly>` | XSD `time` 文字列を [`TimeOnly`](../System/TimeOnly.md) へ変換 | [例](../../examples/System.Xml/XmlConvert.md#to_time_only) |
| `format_time_only` | なし（`dotrs` 独自拡張） | `String` | [`TimeOnly`](../System/TimeOnly.md) を ISO 8601 時刻文字列へ整形 | [例](../../examples/System.Xml/XmlConvert.md#format_time_only) |
| `to_time_span` | `XmlConvert.ToTimeSpan(string)` | `XmlResult<TimeSpan>` | ISO 8601 期間表記を [`TimeSpan`](../System/TimeSpan.md) へ変換 | [例](../../examples/System.Xml/XmlConvert.md#to_time_span) |
| `format_time_span` | `XmlConvert.ToString(TimeSpan)` | `String` | [`TimeSpan`](../System/TimeSpan.md) を ISO 8601 期間表記へ整形 | [例](../../examples/System.Xml/XmlConvert.md#format_time_span) |

---

## メソッド詳細

### encode_name

```rust
pub fn encode_name(name: &str) -> String
```

XML 1.0 第 5 版の `Name`（コロン `:` を許容）として不正な文字を `_xHHHH_` / `_xHHHHHHHH_` 形式へ可逆変換します。

* **引数：** `name` — エンコード対象の元文字列。
* **戻り値：** XML `Name` として安全なエスケープ済み `String`（空文字列入力時は空文字列 `""`）。
* **変換ルール・境界挙動：**
  * 先頭文字は XML 1.0 `NameStartChar`（`:` を含む）、2 文字目以降は `NameChar`（`:` を含む）で判定します。
  * 非 BMP 文字（コードポイント `>= 0x10000`）は `NameStartChar` 範囲内であっても常に 8 桁大文字 16 進の `_xHHHHHHHH_` へ変換されます（例：`"item\u{1F680}"` → `"item_x0001F680_"`）。
  * BMP 内の不正文字（空白・記号・先頭数字等）は 4 桁大文字 16 進の `_xHHHH_` へ変換されます（例：`"order details"` → `"order_x0020_details"`、`"123item"` → `"_x0031_23item"`）。
  * 元文字列に `_x` + ASCII 16 進 4 桁または 8 桁（大小文字不問）+ `_` が既に含まれている場合は、可逆性を保つため先頭の `'_'` を `"_x005F_"` へ退避します（例：`"a_x0020_b"` → `"a_x005F_x0020_b"`）。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#encode_name)

### encode_local_name

```rust
pub fn encode_local_name(name: &str) -> String
```

Namespaces in XML 1.0 の `NCName`（コロン `:` もエスケープ対象）として不正な文字を可逆変換します。

* **引数：** `name` — エンコード対象のローカル名文字列。
* **戻り値：** XML `NCName` として安全なエスケープ済み `String`（空文字列入力時は空文字列 `""`）。
* **変換ルール・境界挙動：**
  * 先頭文字は `NCNameStartChar`（`:` を除外）、2 文字目以降は `NCNameChar`（`:` を除外）で判定します。コロン `:` は `"_x003A_"` へ変換されます。
  * 非 BMP 文字の 8 桁大文字 16 進変換（`_xHHHHHHHH_`）、BMP 内不正文字の 4 桁大文字 16 進変換（`_xHHHH_`）、および既存エスケープ衝突パターン先頭 `'_'` の `"_x005F_"` 退避は [`encode_name`](#encode_name) と同一です。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#encode_local_name)

### decode_name

```rust
pub fn decode_name(name: &str) -> String
```

[`encode_name`](#encode_name) / [`encode_local_name`](#encode_local_name) でエスケープされた `_xHHHH_` / `_xHHHHHHHH_` および UTF-16 サロゲートペア連接表記を元の文字列へ復元します。

* **引数：** `name` — デコード対象のエスケープ済み文字列。
* **戻り値：** 復元後の `String`。失敗することはありません。
* **変換ルール・境界挙動：**
  * `"_x"` に続く ASCII 16 進 4 桁 + `"_"`（7 バイト）を優先して判定し、一致しない場合に 8 桁 + `"_"`（11 バイト）を判定します。16 進文字は大文字・小文字の双方を受理します。
  * 復号値が上位サロゲート（`0xD800..=0xDBFF`）であり、直後に下位サロゲート（`0xDC00..=0xDFFF`）のエスケープ列が続く場合は、両者を結合して非 BMP 文字へ復元します（例：`"_xd83d__xde00_"` / `"_xD83D__xDE00_"` → `"\u{1F600}"`）。
  * 単独サロゲートや `0x10FFFF` 超など Unicode スカラー値（`char::from_u32`）として無効なエスケープ列は変換せず、先頭の `'_'` をそのまま出力して 1 文字分進み後続処理を継続します。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#decode_name)

### verify_name

```rust
pub fn verify_name(name: &str) -> XmlResult<&str>
```

文字列が XML 1.0 第 5 版の `Name`（コロン `:` を許容）として有効かを検証し、有効であれば入力スライスをそのまま返します。

* **引数：** `name` — 検証対象の文字列。
* **戻り値：** 検証に成功した場合は入力と同じ借用スライス `Ok(name)`。
* **エラー条件・境界挙動：**
  * 空文字列 `""`、先頭文字が `NameStartChar` 以外、または 2 文字目以降に `NameChar` 以外が含まれる場合は `Err(XmlErrorKind::InvalidName)` を返します。
  * UTF-8 バイト長が `65,536` バイトを超える場合は `Err(XmlErrorKind::QuotaExceeded)` を返します。
  * XML 1.0 の `Name` 規則に基づく検証のため、`QName` と異なり複数コロンや先頭・末尾コロンも許容されます。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#verify_name)

### verify_nc_name

```rust
pub fn verify_nc_name(name: &str) -> XmlResult<&str>
```

文字列が Namespaces in XML 1.0 の `NCName`（コロン `:` を除外）として有効かを検証し、有効であれば入力スライスをそのまま返します。

* **引数：** `name` — 検証対象のローカル名文字列。
* **戻り値：** 検証に成功した場合は入力と同じ借用スライス `Ok(name)`。
* **エラー条件・境界挙動：**
  * 空文字列 `""`、先頭文字が `NCNameStartChar` 以外、または 2 文字目以降に `NCNameChar` 以外（`:` を含む）が含まれる場合は `Err(XmlErrorKind::InvalidName)` を返します。
  * UTF-8 バイト長が `65,536` バイトを超える場合は `Err(XmlErrorKind::QuotaExceeded)` を返します。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#verify_nc_name)

### verify_xml_chars

```rust
pub fn verify_xml_chars(text: &str) -> XmlResult<&str>
```

文字列内の全文字が XML 1.0 第 5 版の許容文字（`Char`：`0x9`, `0xA`, `0xD`, `0x20..=0xD7FF`, `0xE000..=0xFFFD`, `0x10000..=0x10FFFF`）であるかを検証し、そのまま返します。

* **引数：** `text` — 検証対象の文字列。
* **戻り値：** 検証に成功した場合は入力と同じ借用スライス `Ok(text)`。空文字列 `""` は有効です。
* **エラー条件・境界挙動：**
  * NUL（`\x00`）等の制御文字（`0x00..=0x08`, `0x0B`, `0x0C`, `0x0E..=0x1F`）や非文字 `U+FFFE` / `U+FFFF` が含まれる場合は `Err(XmlErrorKind::InvalidCharacter)` を返します。
  * [`verify_name`](#verify_name) / [`verify_nc_name`](#verify_nc_name) と異なり、65,536 バイトの長さ上限はありません。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#verify_xml_chars)

### to_boolean

```rust
pub fn to_boolean(s: &str) -> XmlResult<bool>
```

XSD `boolean` 字句空間の文字列を厳格に解析し、`bool` を返します。

* **引数：** `s` — 解析対象の文字列。前後の XML 1.0 空白（`' '`, `'\t'`, `'\r'`, `'\n'`）は無視されます。
* **戻り値：** `"true"` / `"1"` は `Ok(true)`、`"false"` / `"0"` は `Ok(false)`。
* **エラー条件・境界挙動：**
  * `"TRUE"`, `"False"`, `"+1"`, 空文字列、XML 1.0 以外の空白を含む文字列など、上記 4 種以外はすべて `Err(XmlErrorKind::InvalidValue)` を返します。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#to_boolean)

### format_boolean

```rust
pub const fn format_boolean(value: bool) -> &'static str
```

`bool` 値を XSD `boolean` の正規文字列リテラルへ変換します。`const fn` のためコンパイル時定数式でも利用できます。

* **引数：** `value` — 変換対象の真偽値。
* **戻り値：** `true` のとき `"true"`、`false` のとき `"false"`（静的ライフタイム、メモリ割り当てなし）。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#format_boolean)

### to_i32

```rust
pub fn to_i32(s: &str) -> XmlResult<i32>
```

XSD `int` 表現の文字列を 32 ビット符号付き整数（`i32`）へ変換します。

* **引数：** `s` — 解析対象の文字列。前後の XML 1.0 空白は無視されます。
* **戻り値：** 解析に成功した `Ok(i32)`。
* **エラー条件・境界挙動：**
  * トリム後 `str::parse::<i32>()` で解析します。書式不正、空文字列、小数・指数表記、桁区切り（`_`）、および `i32::MIN..=i32::MAX` の範囲外はいずれも `Err(XmlErrorKind::InvalidValue)` を返します。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#to_i32)

### format_i32

```rust
pub fn format_i32(value: i32) -> String
```

`i32` を 10 進表記の文字列へ整形します。

* **引数：** `value` — 整形対象の整数値。
* **戻り値：** `format!("{value}")` による 10 進文字列 `String`。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#format_i32)

### to_i64

```rust
pub fn to_i64(s: &str) -> XmlResult<i64>
```

XSD `long` 表現の文字列を 64 ビット符号付き整数（`i64`）へ変換します。

* **引数：** `s` — 解析対象の文字列。前後の XML 1.0 空白は無視されます。
* **戻り値：** 解析に成功した `Ok(i64)`。
* **エラー条件・境界挙動：**
  * トリム後 `str::parse::<i64>()` で解析します。書式不正、空文字列、および `i64::MIN..=i64::MAX` の範囲外はいずれも `Err(XmlErrorKind::InvalidValue)` を返します。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#to_i64)

### format_i64

```rust
pub fn format_i64(value: i64) -> String
```

`i64` を 10 進表記の文字列へ整形します。

* **引数：** `value` — 整形対象の整数値。
* **戻り値：** `format!("{value}")` による 10 進文字列 `String`。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#format_i64)

### to_u64

```rust
pub fn to_u64(s: &str) -> XmlResult<u64>
```

XSD `unsignedLong` 表現の文字列を 64 ビット符号なし整数（`u64`）へ変換します。

* **引数：** `s` — 解析対象の文字列。前後の XML 1.0 空白は無視されます。
* **戻り値：** 解析に成功した `Ok(u64)`。
* **エラー条件・境界挙動：**
  * トリム後 `str::parse::<u64>()` で解析します。負値（例：`"-1"`）、書式不正、空文字列、および `u64::MAX` 超過はいずれも `Err(XmlErrorKind::InvalidValue)` を返します。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#to_u64)

### format_u64

```rust
pub fn format_u64(value: u64) -> String
```

`u64` を 10 進表記の文字列へ整形します。

* **引数：** `value` — 整形対象の符号なし整数値。
* **戻り値：** `format!("{value}")` による 10 進文字列 `String`。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#format_u64)

### to_f32

```rust
pub fn to_f32(s: &str) -> XmlResult<f32>
```

XSD `float` 字句空間の文字列を厳格に解析し、単精度浮動小数点数（`f32`）へ変換します。

* **引数：** `s` — 解析対象の文字列。前後の XML 1.0 空白は無視されます。
* **戻り値：** `"INF"` は `Ok(f32::INFINITY)`、`"-INF"` は `Ok(f32::NEG_INFINITY)`、`"NaN"` は `Ok(f32::NAN)`、それ以外の妥当な 10 進／指数表記は `Ok(f32)`。
* **エラー条件・境界挙動：**
  * 先頭任意符号（`'+'` / `'-'`）の後に ASCII 数字・`'.'`・`'e'`・`'E'`・`'+'`・`'-'` のみで構成され、少なくとも 1 桁の ASCII 数字を含む字句のみを `str::parse::<f32>()` へ渡します。
  * `"+INF"`, `"Infinity"`, `"inf"`, `"nan"`, 16 進浮動小数点表記、空文字列、符号単独、不正な小数点／指数表記はすべて `Err(XmlErrorKind::InvalidValue)` を返します。
  * 有効な 10 進表記で `f32` 表現可能範囲を超える値は、`str::parse::<f32>()` の仕様に従い `±f32::INFINITY` へ丸められます。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#to_f32)

### format_f32

```rust
pub fn format_f32(value: f32) -> String
```

`f32` を XSD `float` 形式の文字列へ整形します。

* **引数：** `value` — 整形対象の浮動小数点数。
* **戻り値：** 特殊値および通常値を整形した `String`。
* **境界挙動：**
  * `NaN` → `"NaN"`、正の無限大 → `"INF"`、負の無限大 → `"-INF"`、負のゼロ（`-0.0`）→ `"-0"`、正のゼロ（`+0.0`）→ `"0"`、その他の有限値は `format!("{value}")` の最短往復 10 進表現を返します。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#format_f32)

### to_f64

```rust
pub fn to_f64(s: &str) -> XmlResult<f64>
```

XSD `double` 字句空間の文字列を厳格に解析し、倍精度浮動小数点数（`f64`）へ変換します。

* **引数：** `s` — 解析対象の文字列。前後の XML 1.0 空白は無視されます。
* **戻り値：** `"INF"` は `Ok(f64::INFINITY)`、`"-INF"` は `Ok(f64::NEG_INFINITY)`、`"NaN"` は `Ok(f64::NAN)`、それ以外の妥当な 10 進／指数表記は `Ok(f64)`。
* **エラー条件・境界挙動：**
  * 字句検証および `"+INF"`, `"Infinity"`, `"inf"`, `"nan"`, 16 進表記等の拒否ルールは [`to_f32`](#to_f32) と同一で、失敗時は `Err(XmlErrorKind::InvalidValue)` を返します。
  * 有効な 10 進表記で `f64` 表現可能範囲を超える値は、`str::parse::<f64>()` の仕様に従い `±f64::INFINITY` へ丸められます。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#to_f64)

### format_f64

```rust
pub fn format_f64(value: f64) -> String
```

`f64` を XSD `double` 形式の文字列へ整形します。

* **引数：** `value` — 整形対象の倍精度浮動小数点数。
* **戻り値：** 特殊値および通常値を整形した `String`。
* **境界挙動：**
  * `NaN` → `"NaN"`、正の無限大 → `"INF"`、負の無限大 → `"-INF"`、負のゼロ（`-0.0`）→ `"-0"`、正のゼロ（`+0.0`）→ `"0"`、その他の有限値は `format!("{value}")` の最短往復 10 進表現を返します。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#format_f64)

### to_utc_date_time

```rust
pub fn to_utc_date_time(s: &str) -> XmlResult<UtcDateTime>
```

ISO 8601 日時文字列を [`UtcDateTime`](../System/UtcDateTime.md) へ変換します。

* **引数：** `s` — 解析対象の文字列。前後の XML 1.0 空白は無視されます。
* **戻り値：** 解析に成功した `Ok(UtcDateTime)`。
* **エラー条件・境界挙動：**
  * まず `UtcDateTime::parse_iso8601(trimmed)` を試行し、一致しない場合は `OffsetDateTime::parse_iso8601(trimmed)` の結果を `.to_utc()` して UTC へ変換します。
  * いずれの形式にも適合しない場合（`24:00:00` 等の範囲外時刻を含む）は `Err(XmlErrorKind::InvalidValue)` を返します。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#to_utc_date_time)

### format_utc_date_time

```rust
pub fn format_utc_date_time(value: UtcDateTime) -> String
```

[`UtcDateTime`](../System/UtcDateTime.md) を ISO 8601 文字列（`YYYY-MM-DDTHH:MM:SSZ` 等）へ整形します。

* **引数：** `value` — 整形対象の UTC 日時。
* **戻り値：** `value.to_iso8601()` の結果 `String`。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#format_utc_date_time)

### to_offset_date_time

```rust
pub fn to_offset_date_time(s: &str) -> XmlResult<OffsetDateTime>
```

ISO 8601 オフセット付き日時文字列を [`OffsetDateTime`](../System/OffsetDateTime.md) へ変換します。

* **引数：** `s` — 解析対象の文字列。前後の XML 1.0 空白は無視されます。
* **戻り値：** 解析に成功した `Ok(OffsetDateTime)`。
* **エラー条件・境界挙動：**
  * トリム後 `OffsetDateTime::parse_iso8601(trimmed)` を呼び出します。
  * オフセット欠落・範囲外（`-14:00`〜`+14:00` 外）・書式不正の場合は `Err(XmlErrorKind::InvalidValue)` を返します。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#to_offset_date_time)

### format_offset_date_time

```rust
pub fn format_offset_date_time(value: OffsetDateTime) -> String
```

[`OffsetDateTime`](../System/OffsetDateTime.md) を ISO 8601 文字列（オフセット 0 は `Z`、それ以外は `±HH:MM`）へ整形します。

* **引数：** `value` — 整形対象のオフセット付き日時。
* **戻り値：** `value.to_iso8601()` の結果 `String`。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#format_offset_date_time)

### to_jst_date_time

```rust
pub fn to_jst_date_time(s: &str) -> XmlResult<JstDateTime>
```

ISO 8601 日時文字列またはオフセット表記のない日本ローカル日時文字列を [`JstDateTime`](../System/JstDateTime.md) へ変換します（`dotrs` 独自拡張）。

* **引数：** `s` — 解析対象の文字列。前後の XML 1.0 空白は無視されます。
* **戻り値：** 解析に成功した `Ok(JstDateTime)`。
* **エラー条件・境界挙動：**
  * まず `JstDateTime::parse_iso8601(trimmed)`（オフセット付き表記）を試行し、一致しない場合は `JstDateTime::parse_local_jst(trimmed)`（日本ローカル表記）を試行します。
  * いずれにも適合しない場合は `Err(XmlErrorKind::InvalidValue)` を返します。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#to_jst_date_time)

### format_jst_date_time

```rust
pub fn format_jst_date_time(value: JstDateTime) -> String
```

[`JstDateTime`](../System/JstDateTime.md) を `+09:00` 付きの ISO 8601 文字列へ整形します（`dotrs` 独自拡張）。

* **引数：** `value` — 整形対象の JST 日時。
* **戻り値：** `value.to_iso8601()` の結果 `String`。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#format_jst_date_time)

### to_date_only

```rust
pub fn to_date_only(s: &str) -> XmlResult<DateOnly>
```

XSD `date` 表現の文字列を [`DateOnly`](../System/DateOnly.md) へ変換します（`dotrs` 独自拡張）。

* **引数：** `s` — 解析対象の文字列。前後の XML 1.0 空白は無視されます。
* **戻り値：** 解析に成功した `Ok(DateOnly)`。
* **エラー条件・境界挙動：**
  * トリム後 `DateOnly::try_parse(trimmed)` を呼び出します。不正な暦日や書式不正の場合は `Err(XmlErrorKind::InvalidValue)` を返します。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#to_date_only)

### format_date_only

```rust
pub fn format_date_only(value: DateOnly) -> String
```

[`DateOnly`](../System/DateOnly.md) を ISO 8601 拡張形式（`YYYY-MM-DD`）へ整形します（`dotrs` 独自拡張）。

* **引数：** `value` — 整形対象の日付。
* **戻り値：** `value.to_iso8601()` の結果 `String`。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#format_date_only)

### to_time_only

```rust
pub fn to_time_only(s: &str) -> XmlResult<TimeOnly>
```

XSD `time` 表現の文字列を [`TimeOnly`](../System/TimeOnly.md) へ変換します（`dotrs` 独自拡張）。

* **引数：** `s` — 解析対象の文字列。前後の XML 1.0 空白は無視されます。
* **戻り値：** 解析に成功した `Ok(TimeOnly)`。
* **エラー条件・境界挙動：**
  * トリム後 `TimeOnly::try_parse(trimmed)` を呼び出します。範囲外の時刻や書式不正の場合は `Err(XmlErrorKind::InvalidValue)` を返します。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#to_time_only)

### format_time_only

```rust
pub fn format_time_only(value: TimeOnly) -> String
```

[`TimeOnly`](../System/TimeOnly.md) を ISO 8601 時刻文字列（`HH:MM:SS` / `HH:MM:SS.mmm` / `HH:MM:SS.nnnnnnnnn`）へ整形します（`dotrs` 独自拡張）。

* **引数：** `value` — 整形対象の時刻。
* **戻り値：** `value.to_iso8601()` の結果 `String`。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#format_time_only)

### to_time_span

```rust
pub fn to_time_span(s: &str) -> XmlResult<TimeSpan>
```

ISO 8601 期間表記 `[-]P[nY][nM][nD][T[nH][nM][n[.f...]S]]` を [`TimeSpan`](../System/TimeSpan.md) へ変換します。

* **引数：** `s` — 解析対象の文字列。前後の XML 1.0 空白は無視されます。
* **戻り値：** ナノ秒精度で変換された `Ok(TimeSpan)`。
* **エラー条件・境界挙動：**
  * 先頭符号は任意 `'-'` のみ受理します（`'+'` は拒否）。`"P"` のみ、`"PT"`、`"P1DT"` のように成分が欠けた入力や、順序違反（例：`"P1D1Y"`, `"PT1M1H"`）・重複単位は拒否します。
  * 日付部は整数のみで、`1Y` = 365 日、`1M` = 30 日、`1D` = 24 時間として固定換算します。
  * 時刻部の `H`・`M` は整数のみ（小数不可）、`S` は小数点以下 1 桁以上を伴う小数秒に対応し、9 桁（ナノ秒）まで反映して 10 桁目以降は切り捨てます。
  * 内部の `i128` ナノ秒計算はすべて `checked_*` 演算を使用し、オーバーフローまたは構文不正時は `Err(XmlErrorKind::InvalidValue)` を返します。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#to_time_span)

### format_time_span

```rust
pub fn format_time_span(value: TimeSpan) -> String
```

[`TimeSpan`](../System/TimeSpan.md) を ISO 8601 期間表記（例：`"PT1H30M"`, `"-P2DT3H4M5.5S"`, `"PT0S"`）へ整形します。

* **引数：** `value` — 整形対象の時間間隔。
* **戻り値：** ISO 8601 期間文字列 `String`。
* **境界挙動：**
  * `value.total_nanos() == 0` の場合は常に `"PT0S"` を返します。
  * 負値は `unsigned_abs()` を用いて安全に絶対値化したうえで先頭に `'-'` を付与します（`i128::MIN` でもオーバーフローしません）。
  * 日（86,400 秒）・時（3,600 秒）・分（60 秒）・秒・サブ秒ナノ秒へ分解し、年（`Y`）・月（`M`）単位は出力しません。値が 0 の要素は省略され、時刻要素がすべて 0 の場合は `'T'` も省略されます（例：1 日ちょうど → `"P1D"`）。
  * ナノ秒端数がある場合は最大 9 桁で末尾の `0` を除去して付加します（例：500 ms → `"PT0.5S"`、5 ns → `"PT0.000000005S"`）。

[コード例を見る](../../examples/System.Xml/XmlConvert.md#format_time_span)
