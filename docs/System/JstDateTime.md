[仕様トップ](../index.md) > [System](./index.md) > JstDateTime ｜ [このクラスのコード例一覧へ](../../examples/System/JstDateTime.md)

# JstDateTime

日本標準時（JST: UTC+09:00 固定）専用の日時型です。内部では UTC 基準の Unix ナノ秒数（`i128`）を保持しつつ、年月日時分秒や曜日・[`DateOnly`](./DateOnly.md)・[`TimeOnly`](./TimeOnly.md)・ISO 8601 表示などは常に UTC+09:00 として扱います。

* **名前空間：** `dotrs::System::JstDateTime`（`dotrs::prelude::JstDateTime` でも再公開）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。`.NET` では `TimeZoneInfo` + `DateTimeOffset` で表現）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **OS タイムゾーン非依存の JST 専用型：** `.NET` では OS のタイムゾーンデータベースから `"Tokyo Standard Time"` / `"Asia/Tokyo"` を都度解決する必要がありますが、`dotrs` では日本業務システムでの利用頻度を踏まえ、固定オフセット `+09:00`（`OFFSET_MINUTES = 540`）を型として独立させています。OS 設定が UTC や他のタイムゾーンであっても常に同一の挙動になります。
> * **ローカル表記専用パーサーの分離：** `parse_iso8601` はオフセット指定付き（`Z` または `±HH:MM` / `±HHMM`）のみを受理して JST 瞬間へ変換し、オフセット表記のない日本ローカル日時文字列（例: `"2026-12-01 19:40:30"`）には専用メソッド `parse_local_jst` を用意しています。`FromStr`（`.parse()`）はその双方を順に試行します。
> * **飽和加算・減算：** `add_*` メソッドおよび `+` / `-` 演算子は飽和演算（`saturating_*`）を行い、オーバーフロー時もパニックしません。
> * **RFC 3339 厳格準拠の時刻範囲（`24:00:00` の拒否）：** `.NET 11`（`DateTime.TryParse` / `DateTimeOffset.TryParse`）は `"24:00:00"` を翌日 `00:00:00` として受理しますが、`dotrs` は RFC 3339 標準に厳格準拠し、`hour` は `00`〜`23` のみを有効として `"24:00:00"` をエラー（`None`）として拒否します。

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `JstDateTime::OFFSET_MINUTES` | `i16` | `540`（UTC+09:00 に相当する分数） |

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Copy`, `Clone`, `Debug` | ナノ秒表現のコピー・複製・デバッグ出力 |
| `Default` | `utc_nanos = 0` すなわち `1970-01-01T09:00:00+09:00` を返します |
| `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash` | 内部の UTC ナノ秒値（`i128`）による等価判定・全順序比較・ハッシュ計算 |
| `Add<TimeSpan>` (`Output = Self`) | [`TimeSpan`](./TimeSpan.md) を飽和加算した `JstDateTime` を返します |
| `Sub<TimeSpan>` (`Output = Self`) | `TimeSpan` を飽和減算した `JstDateTime` を返します |
| `Sub<JstDateTime>` (`Output = TimeSpan`) | 2 つの `JstDateTime` の差分（`saturating_sub`）を `TimeSpan` で返します |
| `core::fmt::Display` | `to_offset_date_time().fmt(f)` へ委譲し、`"YYYY-MM-DDTHH:MM:SS[.(mmm|nnnnnnnnn)]+09:00"` 形式で出力します |
| `core::str::FromStr` (`Err = ()`) | `parse_iso8601(s)` を試行し、一致しない場合は `parse_local_jst(s)` を試行します。どちらも失敗すると `Err(())` を返します |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `now` | `TimeZoneInfo.ConvertTimeFromUtc(DateTime.UtcNow, JST)` 相当 | `Self` | 現在の日本標準時を取得 | [例](../../examples/System/JstDateTime.md#now) |
| `from_utc` | なし（dotrs 拡張） | `Self` | [`UtcDateTime`](./UtcDateTime.md) から JST へ変換 | [例](../../examples/System/JstDateTime.md#from_utc) |
| `to_utc` | `DateTimeOffset.UtcDateTime` 相当 | `UtcDateTime` | 同じ絶対瞬間の [`UtcDateTime`](./UtcDateTime.md) へ変換 | [例](../../examples/System/JstDateTime.md#to_utc) |
| `to_offset_date_time` | なし（dotrs 拡張） | `OffsetDateTime` | `+09:00` 固定の [`OffsetDateTime`](./OffsetDateTime.md) へ変換 | [例](../../examples/System/JstDateTime.md#to_offset_date_time) |
| `from_ymd_hms` | `new DateTimeOffset(y, m, d, h, min, s, +9h)` 相当 | `Option<Self>` | JST の年月日時分秒から検証付き生成 | [例](../../examples/System/JstDateTime.md#from_ymd_hms) |
| `from_ymd_hms_nano` | なし（dotrs 拡張） | `Option<Self>` | JST の年月日時分秒＋ナノ秒から検証付き生成 | [例](../../examples/System/JstDateTime.md#from_ymd_hms_nano) |
| `unix_secs` | `DateTimeOffset.ToUnixTimeSeconds` | `i64` | Unix 秒（切り下げ）を取得 | [例](../../examples/System/JstDateTime.md#unix_secs) |
| `unix_millis` | `DateTimeOffset.ToUnixTimeMilliseconds` | `i64` | Unix ミリ秒（切り下げ）を取得 | [例](../../examples/System/JstDateTime.md#unix_millis) |
| `unix_nanos` | なし（dotrs 拡張） | `i128` | Unix ナノ秒（UTC 基準）を取得 | [例](../../examples/System/JstDateTime.md#unix_nanos) |
| `subsec_nanos` | `DateTimeOffset.Nanosecond` 拡張相当 | `u32` | 秒未満のナノ秒（`0..1_000_000_000`）を取得 | [例](../../examples/System/JstDateTime.md#subsec_nanos) |
| `subsec_millis` | `DateTimeOffset.Millisecond` | `u16` | 秒未満のミリ秒（`0..1_000`）を取得 | [例](../../examples/System/JstDateTime.md#subsec_millis) |
| `to_ymd_hms` | なし（dotrs 拡張） | `(i32, u8, u8, u8, u8, u8)` | JST の `(年, 月, 日, 時, 分, 秒)` へ分解 | [例](../../examples/System/JstDateTime.md#to_ymd_hms) |
| `date` | `DateOnly.FromDateTime(dto.DateTime)` | `DateOnly` | JST での日付部を取得 | [例](../../examples/System/JstDateTime.md#date) |
| `time` | `TimeOnly.FromDateTime(dto.DateTime)` | `TimeOnly` | JST での時刻部を取得 | [例](../../examples/System/JstDateTime.md#time) |
| `year` | `DateTimeOffset.Year` | `i32` | JST での西暦年を取得 | [例](../../examples/System/JstDateTime.md#year) |
| `month` | `DateTimeOffset.Month` | `u8` | JST での月（`1..=12`）を取得 | [例](../../examples/System/JstDateTime.md#month) |
| `day` | `DateTimeOffset.Day` | `u8` | JST での日（`1..=31`）を取得 | [例](../../examples/System/JstDateTime.md#day) |
| `hour` | `DateTimeOffset.Hour` | `u8` | JST での時（`0..=23`）を取得 | [例](../../examples/System/JstDateTime.md#hour) |
| `minute` | `DateTimeOffset.Minute` | `u8` | JST での分（`0..=59`）を取得 | [例](../../examples/System/JstDateTime.md#minute) |
| `second` | `DateTimeOffset.Second` | `u8` | JST での秒（`0..=59`）を取得 | [例](../../examples/System/JstDateTime.md#second) |
| `day_of_week` | `DateTimeOffset.DayOfWeek` | `DayOfWeek` | JST での曜日を取得 | [例](../../examples/System/JstDateTime.md#day_of_week) |
| `day_of_year` | `DateTimeOffset.DayOfYear` | `u16` | JST での年初からの通算日数を取得 | [例](../../examples/System/JstDateTime.md#day_of_year) |
| `add_days` | `DateTimeOffset.AddDays` | `Self` | 指定日数を加算 | [例](../../examples/System/JstDateTime.md#add_days) |
| `add_hours` | `DateTimeOffset.AddHours` | `Self` | 指定時間を加算 | [例](../../examples/System/JstDateTime.md#add_hours) |
| `add_minutes` | `DateTimeOffset.AddMinutes` | `Self` | 指定分数を加算 | [例](../../examples/System/JstDateTime.md#add_minutes) |
| `add_secs` | `DateTimeOffset.AddSeconds` | `Self` | 指定秒数を加算 | [例](../../examples/System/JstDateTime.md#add_secs) |
| `add_millis` | `DateTimeOffset.AddMilliseconds` | `Self` | 指定ミリ秒数を加算 | [例](../../examples/System/JstDateTime.md#add_millis) |
| `to_iso8601` | `dto.ToString("O")` 相当 | `String` | `+09:00` 付き ISO 8601 文字列へ変換 | [例](../../examples/System/JstDateTime.md#to_iso8601) |
| `parse_iso8601` | `DateTimeOffset.TryParse` 相当 | `Option<Self>` | オフセット付き ISO 8601 文字列を JST へ変換 | [例](../../examples/System/JstDateTime.md#parse_iso8601) |
| `parse_local_jst` | なし（dotrs 拡張） | `Option<Self>` | オフセット表記のない日時文字列を JST として解析 | [例](../../examples/System/JstDateTime.md#parse_local_jst) |

## メソッド詳細

### now

[コード例を見る](../../examples/System/JstDateTime.md#now)

```rust
pub fn now() -> Self
```

OS のシステムクロックから現在の日本標準時（JST）を取得します。

* **引数：** なし。
* **戻り値：** 現在時刻を表す `JstDateTime`。

---

### from_utc

[コード例を見る](../../examples/System/JstDateTime.md#from_utc)

```rust
pub const fn from_utc(utc: UtcDateTime) -> Self
```

[`UtcDateTime`](./UtcDateTime.md) を同じ絶対瞬間の `JstDateTime` へ変換します。

* **引数：** `utc` — 変換元の UTC 日時。
* **戻り値：** `JstDateTime`。

---

### to_utc

[コード例を見る](../../examples/System/JstDateTime.md#to_utc)

```rust
pub const fn to_utc(&self) -> UtcDateTime
```

同じ絶対瞬間を表す [`UtcDateTime`](./UtcDateTime.md) へ変換します。

* **引数：** なし（`&self`）。
* **戻り値：** `UtcDateTime`。

---

### to_offset_date_time

[コード例を見る](../../examples/System/JstDateTime.md#to_offset_date_time)

```rust
pub const fn to_offset_date_time(&self) -> OffsetDateTime
```

オフセット `+09:00`（`540` 分）を保持する [`OffsetDateTime`](./OffsetDateTime.md) へ変換します。

* **引数：** なし（`&self`）。
* **戻り値：** `OffsetDateTime`。

---

### from_ymd_hms

[コード例を見る](../../examples/System/JstDateTime.md#from_ymd_hms)

```rust
pub fn from_ymd_hms(
    year: i32,
    month: u8,
    day: u8,
    hour: u8,
    minute: u8,
    second: u8,
) -> Option<Self>
```

JST の年月日時分秒を指定して `JstDateTime` を生成します（ナノ秒は `0`）。

* **引数：** `year`（`1..=9999`）、`month`（`1..=12`）、`day`（`1..=該当月の日数`）、`hour`（`0..=23`）、`minute`（`0..=59`）、`second`（`0..=59`）。
* **戻り値：** 有効な日時であれば `Some(JstDateTime)`。
* **エラー条件：** いずれかの要素が有効範囲外の場合は `None` を返します。

---

### from_ymd_hms_nano

[コード例を見る](../../examples/System/JstDateTime.md#from_ymd_hms_nano)

```rust
pub fn from_ymd_hms_nano(
    year: i32,
    month: u8,
    day: u8,
    hour: u8,
    minute: u8,
    second: u8,
    nano: u32,
) -> Option<Self>
```

JST の年月日時分秒およびナノ秒を指定して `JstDateTime` を生成します。

* **引数：** `from_ymd_hms` の各引数に加え、`nano`（`0..=999_999_999`）。
* **戻り値：** 有効な日時であれば `Some(JstDateTime)`。
* **エラー条件：** 年月日時分秒のいずれかが不正、または `nano >= 1_000_000_000` の場合は `None` を返します。

---

### unix_secs

[コード例を見る](../../examples/System/JstDateTime.md#unix_secs)

```rust
pub const fn unix_secs(&self) -> i64
```

UTC 基準の Unix エポックからの経過秒数（負の方向へ切り下げ）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `unix_nanos.div_euclid(1_000_000_000) as i64`。

---

### unix_millis

[コード例を見る](../../examples/System/JstDateTime.md#unix_millis)

```rust
pub const fn unix_millis(&self) -> i64
```

UTC 基準の Unix エポックからの経過ミリ秒数（負の方向へ切り下げ）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `unix_nanos.div_euclid(1_000_000) as i64`。

---

### unix_nanos

[コード例を見る](../../examples/System/JstDateTime.md#unix_nanos)

```rust
pub const fn unix_nanos(&self) -> i128
```

UTC 基準の Unix エポックからの経過ナノ秒数を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `i128` の Unix ナノ秒。

---

### subsec_nanos

[コード例を見る](../../examples/System/JstDateTime.md#subsec_nanos)

```rust
pub const fn subsec_nanos(&self) -> u32
```

1 秒未満の端数ナノ秒（`0..=999_999_999`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** ユークリッド剰余に基づく非負のサブ秒ナノ秒数。

---

### subsec_millis

[コード例を見る](../../examples/System/JstDateTime.md#subsec_millis)

```rust
pub const fn subsec_millis(&self) -> u16
```

1 秒未満の端数ミリ秒（`0..=999`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `(self.subsec_nanos() / 1_000_000) as u16`。

---

### to_ymd_hms

[コード例を見る](../../examples/System/JstDateTime.md#to_ymd_hms)

```rust
pub fn to_ymd_hms(&self) -> (i32, u8, u8, u8, u8, u8)
```

JST（UTC+09:00）における `(year, month, day, hour, minute, second)` のタプルを返します。

* **引数：** なし（`&self`）。
* **戻り値：** JST の `(年, 月, 日, 時, 分, 秒)`。

---

### date

[コード例を見る](../../examples/System/JstDateTime.md#date)

```rust
pub fn date(&self) -> DateOnly
```

JST（UTC+09:00）での日付部分を [`DateOnly`](./DateOnly.md) として返します。

* **引数：** なし（`&self`）。
* **戻り値：** `DateOnly`（有効暦範囲外は `DateOnly::MIN` / `DateOnly::MAX` へクランプ）。

---

### time

[コード例を見る](../../examples/System/JstDateTime.md#time)

```rust
pub fn time(&self) -> TimeOnly
```

JST（UTC+09:00）での時刻部分を [`TimeOnly`](./TimeOnly.md) として返します。

* **引数：** なし（`&self`）。
* **戻り値：** `TimeOnly`。

---

### year

[コード例を見る](../../examples/System/JstDateTime.md#year)

```rust
pub fn year(&self) -> i32
```

JST における西暦年を返します。

* **引数：** なし（`&self`）。
* **戻り値：** JST での西暦年。

---

### month

[コード例を見る](../../examples/System/JstDateTime.md#month)

```rust
pub fn month(&self) -> u8
```

JST における月（`1..=12`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** JST での月番号。

---

### day

[コード例を見る](../../examples/System/JstDateTime.md#day)

```rust
pub fn day(&self) -> u8
```

JST における日（`1..=31`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** JST での日番号。

---

### hour

[コード例を見る](../../examples/System/JstDateTime.md#hour)

```rust
pub fn hour(&self) -> u8
```

JST における時（`0..=23`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** JST での時。

---

### minute

[コード例を見る](../../examples/System/JstDateTime.md#minute)

```rust
pub fn minute(&self) -> u8
```

JST における分（`0..=59`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** JST での分。

---

### second

[コード例を見る](../../examples/System/JstDateTime.md#second)

```rust
pub fn second(&self) -> u8
```

JST における秒（`0..=59`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** JST での秒。

---

### day_of_week

[コード例を見る](../../examples/System/JstDateTime.md#day_of_week)

```rust
pub fn day_of_week(&self) -> DayOfWeek
```

JST 日付における曜日を [`DayOfWeek`](./types/DayOfWeek.md) で返します。

* **引数：** なし（`&self`）。
* **戻り値：** JST での曜日列挙値。

---

### day_of_year

[コード例を見る](../../examples/System/JstDateTime.md#day_of_year)

```rust
pub fn day_of_year(&self) -> u16
```

JST 日付における 1 月 1 日からの通算日数を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `1..=365`（平年）または `1..=366`（うるう年）。

---

### add_days

[コード例を見る](../../examples/System/JstDateTime.md#add_days)

```rust
pub fn add_days(self, days: i64) -> Self
```

指定した日数（負の値で減算）を加算した `JstDateTime` を返します。

* **引数：** `days` — 加算する日数。
* **戻り値：** 飽和加算された `JstDateTime`。

---

### add_hours

[コード例を見る](../../examples/System/JstDateTime.md#add_hours)

```rust
pub fn add_hours(self, hours: i64) -> Self
```

指定した時間数（負の値で減算）を加算した `JstDateTime` を返します。

* **引数：** `hours` — 加算する時間数。
* **戻り値：** 飽和加算された `JstDateTime`。

---

### add_minutes

[コード例を見る](../../examples/System/JstDateTime.md#add_minutes)

```rust
pub fn add_minutes(self, minutes: i64) -> Self
```

指定した分数（負の値で減算）を加算した `JstDateTime` を返します。

* **引数：** `minutes` — 加算する分数。
* **戻り値：** 飽和加算された `JstDateTime`。

---

### add_secs

[コード例を見る](../../examples/System/JstDateTime.md#add_secs)

```rust
pub fn add_secs(self, secs: i64) -> Self
```

指定した秒数（負の値で減算）を加算した `JstDateTime` を返します。

* **引数：** `secs` — 加算する秒数。
* **戻り値：** 飽和加算された `JstDateTime`。

---

### add_millis

[コード例を見る](../../examples/System/JstDateTime.md#add_millis)

```rust
pub fn add_millis(self, millis: i64) -> Self
```

指定したミリ秒数（負の値で減算）を加算した `JstDateTime` を返します。

* **引数：** `millis` — 加算するミリ秒数。
* **戻り値：** 飽和加算された `JstDateTime`。

---

### to_iso8601

[コード例を見る](../../examples/System/JstDateTime.md#to_iso8601)

```rust
pub fn to_iso8601(&self) -> String
```

`+09:00` オフセット付きの ISO 8601 形式文字列を生成します（例: `"2026-12-01T19:40:30+09:00"`）。

* **引数：** なし（`&self`）。
* **戻り値：** `Display` 実装と同一の ISO 8601 文字列。

---

### parse_iso8601

[コード例を見る](../../examples/System/JstDateTime.md#parse_iso8601)

```rust
pub fn parse_iso8601(text: &str) -> Option<Self>
```

`'Z'` または `±HH:MM` / `±HHMM` オフセット付きの ISO 8601 文字列を [`OffsetDateTime::parse_iso8601`](./OffsetDateTime.md#parse_iso8601) でパースし、同じ絶対瞬間を表す `JstDateTime` へ変換します。

* **引数：** `text` — オフセット付きの ISO 8601 文字列（前後空白の自動トリムなし）。
* **戻り値：** 有効な場合は `Some(JstDateTime)`。
* **エラー条件：** オフセット指定がない場合や形式・日時が不正な場合は `None` を返します。オフセットなしのローカル表記を JST として読む場合は [`parse_local_jst`](#parse_local_jst) を使用してください。

---

### parse_local_jst

[コード例を見る](../../examples/System/JstDateTime.md#parse_local_jst)

```rust
pub fn parse_local_jst(text: &str) -> Option<Self>
```

オフセット表記のない日時文字列（例: `"2026-12-01 19:40:30"`, `"2026-12-01T19:40:30.250"`）を日本標準時（UTC+09:00）としてパースします（前後空白はトリムされます）。

* **引数：** `text` — `"YYYY-MM-DD[T|t| ]HH:MM:SS[.fffffffff]"` 形式の文字列（末尾にタイムゾーン記号を含まないこと）。
* **戻り値：** パースおよび暦検証に成功した場合は `Some(JstDateTime)`。
* **エラー条件：** 末尾に余分な文字がある場合（`Z` や `+09:00` が付いている場合を含む）または無効な日時の場合は `None` を返します。
