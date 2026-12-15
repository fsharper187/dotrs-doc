[仕様トップ](../index.md) > [System](./index.md) > UtcDateTime ｜ [このクラスのコード例一覧へ](../../examples/System/UtcDateTime.md)

# UtcDateTime

タイムゾーンの混在やサマータイム（DST）によるバグを型レベルで排除した、協定世界時（UTC）専用の絶対時刻型です。内部では Unix エポック（`1970-01-01T00:00:00Z`）からのナノ秒数（`i128`）を保持します。

* **名前空間：** `dotrs::System::UtcDateTime`（`dotrs::prelude::UtcDateTime` でも再公開）
* **対応する .NET 11 型：** `System.DateTime`（`DateTimeKind.Utc` 相当）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **曖昧な `DateTime` / `DateTimeKind` の廃止：** `.NET` の `DateTime` はローカル・UTC・未指定の種別をランタイム値として持つため誤用が起きやすいのに対し、`dotrs` では UTC 専用（`UtcDateTime`）、日本標準時専用（[`JstDateTime`](./JstDateTime.md)）、任意固定オフセット付き（[`OffsetDateTime`](./OffsetDateTime.md)）、日付のみ（[`DateOnly`](./DateOnly.md)）、時刻のみ（[`TimeOnly`](./TimeOnly.md)）へ型を分離しています。
> * **ナノ秒精度と負エポックの正確な端数計算：** 内部は 1 ナノ秒単位の `i128` であり、`unix_secs()` / `unix_millis()` はユークリッド除算（`div_euclid`）、`subsec_nanos()` はユークリッド剰余（`rem_euclid`）を使用するため、1970 年より前の日時（例：`1969-12-31T23:59:59.250Z`）でも秒・ミリ秒・サブ秒端数が常に整合します。
> * **HTTP-date 変換の内蔵：** RFC 9110 / RFC 1123（IMF-fixdate）形式の `to_http_date()` / `parse_http_date()` を標準搭載しています。
> * **飽和加算・減算：** `add_*` メソッドおよび `+` / `-` 演算子はすべて飽和演算（`saturating_*`）を行い、オーバーフロー時もパニックしません。
> * **RFC 3339 厳格準拠の時刻範囲（`24:00:00` の拒否）：** `.NET 11`（`DateTime.TryParse`）は ISO 8601 文字列中の `"24:00:00"` を翌日 `00:00:00` として受理しますが、`dotrs` は RFC 3339 標準に厳格準拠し、`hour` は `00`〜`23` のみを有効として `"24:00:00"` などの範囲外時刻をエラー（`None`）として拒否します。

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `UtcDateTime::UNIX_EPOCH` | `Self` | `1970-01-01T00:00:00Z`（`unix_nanos = 0`）。`Default::default()` と同一です |

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Copy`, `Clone`, `Debug` | ナノ秒表現のコピー・複製・デバッグ出力 |
| `Default` | `UtcDateTime::UNIX_EPOCH` を返します |
| `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash` | Unix ナノ秒値（`i128`）による等価判定・全順序比較・ハッシュ計算 |
| `Add<TimeSpan>` (`Output = Self`) | `TimeSpan` を飽和加算した `UtcDateTime` を返します |
| `Sub<TimeSpan>` (`Output = Self`) | `TimeSpan` を飽和減算した `UtcDateTime` を返します |
| `Sub<UtcDateTime>` (`Output = TimeSpan`) | 2 つの `UtcDateTime` の差分（`saturating_sub`）を [`TimeSpan`](./TimeSpan.md) で返します |
| `core::fmt::Display` | ISO 8601 / RFC 3339 形式で出力します。サブ秒が `0` なら `YYYY-MM-DDTHH:MM:SSZ`、ミリ秒単位で割り切れるなら `.mmmZ`、それ以外は `.nnnnnnnnnZ` を付与します |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `now` | `DateTime.UtcNow` | `Self` | OS から現在の UTC 時刻を取得 | [例](../../examples/System/UtcDateTime.md#now) |
| `from_unix_secs` | `DateTimeOffset.FromUnixTimeSeconds` 相当 | `Self` | Unix 秒から生成 | [例](../../examples/System/UtcDateTime.md#from_unix_secs) |
| `from_unix_millis` | `DateTimeOffset.FromUnixTimeMilliseconds` 相当 | `Self` | Unix ミリ秒から生成 | [例](../../examples/System/UtcDateTime.md#from_unix_millis) |
| `from_unix_nanos` | なし（dotrs 拡張） | `Self` | Unix ナノ秒（`i128`）から生成 | [例](../../examples/System/UtcDateTime.md#from_unix_nanos) |
| `from_ymd_hms` | `new DateTime(y, m, d, h, min, s, Utc)` | `Option<Self>` | 年月日時分秒から検証付き生成 | [例](../../examples/System/UtcDateTime.md#from_ymd_hms) |
| `from_ymd_hms_nano` | なし（dotrs 拡張） | `Option<Self>` | 年月日時分秒＋ナノ秒から検証付き生成 | [例](../../examples/System/UtcDateTime.md#from_ymd_hms_nano) |
| `unix_secs` | `DateTimeOffset.ToUnixTimeSeconds` 相当 | `i64` | Unix 秒（切り下げ）を取得 | [例](../../examples/System/UtcDateTime.md#unix_secs) |
| `unix_millis` | `DateTimeOffset.ToUnixTimeMilliseconds` 相当 | `i64` | Unix ミリ秒（切り下げ）を取得 | [例](../../examples/System/UtcDateTime.md#unix_millis) |
| `unix_nanos` | なし（dotrs 拡張） | `i128` | Unix ナノ秒を取得 | [例](../../examples/System/UtcDateTime.md#unix_nanos) |
| `subsec_nanos` | `DateTime.Nanosecond` 拡張相当 | `u32` | 秒未満のナノ秒（`0..1_000_000_000`）を取得 | [例](../../examples/System/UtcDateTime.md#subsec_nanos) |
| `subsec_millis` | `DateTime.Millisecond` | `u16` | 秒未満のミリ秒（`0..1_000`）を取得 | [例](../../examples/System/UtcDateTime.md#subsec_millis) |
| `to_ymd_hms` | なし（dotrs 拡張） | `(i32, u8, u8, u8, u8, u8)` | `(年, 月, 日, 時, 分, 秒)` へ一括分解 | [例](../../examples/System/UtcDateTime.md#to_ymd_hms) |
| `year` | `DateTime.Year` | `i32` | 西暦年を取得 | [例](../../examples/System/UtcDateTime.md#year) |
| `month` | `DateTime.Month` | `u8` | 月（`1..=12`）を取得 | [例](../../examples/System/UtcDateTime.md#month) |
| `day` | `DateTime.Day` | `u8` | 日（`1..=31`）を取得 | [例](../../examples/System/UtcDateTime.md#day) |
| `hour` | `DateTime.Hour` | `u8` | 時（`0..=23`）を取得 | [例](../../examples/System/UtcDateTime.md#hour) |
| `minute` | `DateTime.Minute` | `u8` | 分（`0..=59`）を取得 | [例](../../examples/System/UtcDateTime.md#minute) |
| `second` | `DateTime.Second` | `u8` | 秒（`0..=59`）を取得 | [例](../../examples/System/UtcDateTime.md#second) |
| `day_of_week` | `DateTime.DayOfWeek` | `DayOfWeek` | 曜日を取得 | [例](../../examples/System/UtcDateTime.md#day_of_week) |
| `day_of_year` | `DateTime.DayOfYear` | `u16` | 年初からの通算日数（`1..=366`）を取得 | [例](../../examples/System/UtcDateTime.md#day_of_year) |
| `date` | `DateOnly.FromDateTime` | `DateOnly` | 日付部を取得（範囲外はクランプ） | [例](../../examples/System/UtcDateTime.md#date) |
| `time` | `TimeOnly.FromDateTime` | `TimeOnly` | 時刻部を取得（範囲外はクランプ） | [例](../../examples/System/UtcDateTime.md#time) |
| `to_jst` | なし（dotrs 拡張） | `JstDateTime` | [`JstDateTime`](./JstDateTime.md)（UTC+09:00）へ変換 | [例](../../examples/System/UtcDateTime.md#to_jst) |
| `to_offset` | `new DateTimeOffset(dt)` 相当 | `Option<OffsetDateTime>` | 指定オフセット分の [`OffsetDateTime`](./OffsetDateTime.md) へ変換 | [例](../../examples/System/UtcDateTime.md#to_offset) |
| `to_local` | `DateTime.ToLocalTime` | `OffsetDateTime` | OS ローカルオフセットの [`OffsetDateTime`](./OffsetDateTime.md) へ変換 | [例](../../examples/System/UtcDateTime.md#to_local) |
| `add_days` | `DateTime.AddDays` | `Self` | 指定日数を加算 | [例](../../examples/System/UtcDateTime.md#add_days) |
| `add_hours` | `DateTime.AddHours` | `Self` | 指定時間を加算 | [例](../../examples/System/UtcDateTime.md#add_hours) |
| `add_minutes` | `DateTime.AddMinutes` | `Self` | 指定分数を加算 | [例](../../examples/System/UtcDateTime.md#add_minutes) |
| `add_secs` | `DateTime.AddSeconds` | `Self` | 指定秒数を加算 | [例](../../examples/System/UtcDateTime.md#add_secs) |
| `add_millis` | `DateTime.AddMilliseconds` | `Self` | 指定ミリ秒数を加算 | [例](../../examples/System/UtcDateTime.md#add_millis) |
| `to_iso8601` | `dt.ToString("O")` 相当 | `String` | ISO 8601（UTC `'Z'`）文字列へ変換 | [例](../../examples/System/UtcDateTime.md#to_iso8601) |
| `parse_iso8601` | `DateTime.TryParse`（UTC `'Z'` 限定） | `Option<Self>` | 末尾 `'Z'` / `'z'` の ISO 8601 文字列を解析 | [例](../../examples/System/UtcDateTime.md#parse_iso8601) |
| `to_http_date` | `dt.ToString("r")` | `String` | RFC 9110 / 1123 HTTP-date 文字列へ変換 | [例](../../examples/System/UtcDateTime.md#to_http_date) |
| `parse_http_date` | `DateTime.TryParseExact(..., "r")` | `Option<Self>` | RFC 1123 HTTP-date 文字列を厳密解析 | [例](../../examples/System/UtcDateTime.md#parse_http_date) |
| `is_leap_year` | `DateTime.IsLeapYear` | `bool` | 指定年がうるう年かどうかを判定 | [例](../../examples/System/UtcDateTime.md#is_leap_year) |

## メソッド詳細

### now

[コード例を見る](../../examples/System/UtcDateTime.md#now)

```rust
pub fn now() -> Self
```

OS のシステムクロックから現在の UTC 時刻を取得します。

* **引数：** なし。
* **戻り値：** 現在時刻を表す `UtcDateTime`。

---

### from_unix_secs

[コード例を見る](../../examples/System/UtcDateTime.md#from_unix_secs)

```rust
pub const fn from_unix_secs(secs: i64) -> Self
```

Unix エポックからの経過秒数（負の値も可）から `UtcDateTime` を生成します。

* **引数：** `secs` — Unix 秒。
* **戻り値：** 対応する `UtcDateTime`。

---

### from_unix_millis

[コード例を見る](../../examples/System/UtcDateTime.md#from_unix_millis)

```rust
pub const fn from_unix_millis(millis: i64) -> Self
```

Unix エポックからの経過ミリ秒数（負の値も可）から `UtcDateTime` を生成します。

* **引数：** `millis` — Unix ミリ秒。
* **戻り値：** 対応する `UtcDateTime`。

---

### from_unix_nanos

[コード例を見る](../../examples/System/UtcDateTime.md#from_unix_nanos)

```rust
pub const fn from_unix_nanos(nanos: i128) -> Self
```

Unix エポックからの経過ナノ秒数（`i128`）から直接 `UtcDateTime` を生成します。

* **引数：** `nanos` — Unix ナノ秒。
* **戻り値：** 対応する `UtcDateTime`。

---

### from_ymd_hms

[コード例を見る](../../examples/System/UtcDateTime.md#from_ymd_hms)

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

UTC の年月日時分秒を指定して `UtcDateTime` を生成します（ナノ秒は `0`）。

* **引数：** `year`（`1..=9999`）、`month`（`1..=12`）、`day`（`1..=該当月の日数`）、`hour`（`0..=23`）、`minute`（`0..=59`）、`second`（`0..=59`）。
* **戻り値：** 有効な日時であれば `Some(UtcDateTime)`。
* **エラー条件：** いずれかの要素が有効範囲外（非うるう年の 2 月 29 日など）の場合は `None` を返します。

---

### from_ymd_hms_nano

[コード例を見る](../../examples/System/UtcDateTime.md#from_ymd_hms_nano)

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

UTC の年月日時分秒およびナノ秒を指定して `UtcDateTime` を生成します。

* **引数：** `from_ymd_hms` の各引数に加え、`nano`（`0..=999_999_999`）。
* **戻り値：** 有効な日時であれば `Some(UtcDateTime)`。
* **エラー条件：** 年月日時分秒のいずれかが不正、または `nano >= 1_000_000_000` の場合は `None` を返します。

---

### unix_secs

[コード例を見る](../../examples/System/UtcDateTime.md#unix_secs)

```rust
pub const fn unix_secs(&self) -> i64
```

Unix エポックからの経過秒数（負の方向へ切り下げ）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `unix_nanos.div_euclid(1_000_000_000) as i64`。
* **境界挙動：** たとえば `1969-12-31T23:59:59.250Z` は `-1` を返します。

---

### unix_millis

[コード例を見る](../../examples/System/UtcDateTime.md#unix_millis)

```rust
pub const fn unix_millis(&self) -> i64
```

Unix エポックからの経過ミリ秒数（負の方向へ切り下げ）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `unix_nanos.div_euclid(1_000_000) as i64`。

---

### unix_nanos

[コード例を見る](../../examples/System/UtcDateTime.md#unix_nanos)

```rust
pub const fn unix_nanos(&self) -> i128
```

Unix エポックからの経過ナノ秒数をそのまま返します。

* **引数：** なし（`&self`）。
* **戻り値：** `i128` の Unix ナノ秒。

---

### subsec_nanos

[コード例を見る](../../examples/System/UtcDateTime.md#subsec_nanos)

```rust
pub const fn subsec_nanos(&self) -> u32
```

1 秒未満の端数ナノ秒（常に非負 `0..=999_999_999`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** ユークリッド剰余に基づく非負のサブ秒ナノ秒数。

---

### subsec_millis

[コード例を見る](../../examples/System/UtcDateTime.md#subsec_millis)

```rust
pub const fn subsec_millis(&self) -> u16
```

1 秒未満の端数ミリ秒（`0..=999`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `(self.subsec_nanos() / 1_000_000) as u16`。

---

### to_ymd_hms

[コード例を見る](../../examples/System/UtcDateTime.md#to_ymd_hms)

```rust
pub fn to_ymd_hms(&self) -> (i32, u8, u8, u8, u8, u8)
```

UTC 日時を `(year, month, day, hour, minute, second)` のタプルへ分解して返します。

* **引数：** なし（`&self`）。
* **戻り値：** `(年, 月, 日, 時, 分, 秒)` の 6 要素タプル。個別に `year()` 等を何度も呼ぶより効率的です。

---

### year

[コード例を見る](../../examples/System/UtcDateTime.md#year)

```rust
pub fn year(&self) -> i32
```

UTC における西暦年を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 西暦年。

---

### month

[コード例を見る](../../examples/System/UtcDateTime.md#month)

```rust
pub fn month(&self) -> u8
```

UTC における月（`1..=12`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 月番号。

---

### day

[コード例を見る](../../examples/System/UtcDateTime.md#day)

```rust
pub fn day(&self) -> u8
```

UTC における日（`1..=31`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 日番号。

---

### hour

[コード例を見る](../../examples/System/UtcDateTime.md#hour)

```rust
pub fn hour(&self) -> u8
```

UTC における時（`0..=23`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 時。

---

### minute

[コード例を見る](../../examples/System/UtcDateTime.md#minute)

```rust
pub fn minute(&self) -> u8
```

UTC における分（`0..=59`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 分。

---

### second

[コード例を見る](../../examples/System/UtcDateTime.md#second)

```rust
pub fn second(&self) -> u8
```

UTC における秒（`0..=59`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 秒。

---

### day_of_week

[コード例を見る](../../examples/System/UtcDateTime.md#day_of_week)

```rust
pub fn day_of_week(&self) -> DayOfWeek
```

UTC 日付における曜日を [`DayOfWeek`](./types/DayOfWeek.md) で返します。

* **引数：** なし（`&self`）。
* **戻り値：** 曜日列挙値（例：`1970-01-01` は `DayOfWeek::Thursday`）。

---

### day_of_year

[コード例を見る](../../examples/System/UtcDateTime.md#day_of_year)

```rust
pub fn day_of_year(&self) -> u16
```

その年の 1 月 1 日を `1` とした年間通算日数を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `1..=365`（平年）または `1..=366`（うるう年）。

---

### date

[コード例を見る](../../examples/System/UtcDateTime.md#date)

```rust
pub fn date(&self) -> DateOnly
```

UTC の日付部分を [`DateOnly`](./DateOnly.md) として取り出します。

* **引数：** なし（`&self`）。
* **戻り値：** `DateOnly`。
* **境界挙動：** `0001-01-01` 未満または `9999-12-31` を超えるエポック日数は `DateOnly::MIN` / `DateOnly::MAX` へクランプされます。

---

### time

[コード例を見る](../../examples/System/UtcDateTime.md#time)

```rust
pub fn time(&self) -> TimeOnly
```

UTC の時刻部分（ナノ秒精度）を [`TimeOnly`](./TimeOnly.md) として取り出します。

* **引数：** なし（`&self`）。
* **戻り値：** `TimeOnly`。
* **境界挙動：** `from_day_nanos_clamped` を使用するため安全に値域内へ収まります。

---

### to_jst

[コード例を見る](../../examples/System/UtcDateTime.md#to_jst)

```rust
pub const fn to_jst(self) -> JstDateTime
```

同じ絶対瞬間を表す [`JstDateTime`](./JstDateTime.md)（UTC+09:00）へ変換します。

* **引数：** `self`。
* **戻り値：** 日本標準時表現の `JstDateTime`。

---

### to_offset

[コード例を見る](../../examples/System/UtcDateTime.md#to_offset)

```rust
pub const fn to_offset(self, offset_minutes: i16) -> Option<OffsetDateTime>
```

指定した分単位の UTC オフセットを付与した [`OffsetDateTime`](./OffsetDateTime.md) を生成します。

* **引数：** `offset_minutes` — UTC オフセット（分、`OffsetDateTime::MIN_OFFSET_MINUTES`〜`OffsetDateTime::MAX_OFFSET_MINUTES` すなわち `-840..=840`）。
* **戻り値：** 範囲内であれば `Some(OffsetDateTime)`。
* **エラー条件：** `offset_minutes` が `-840..=840` の範囲外の場合は `None` を返します。

---

### to_local

[コード例を見る](../../examples/System/UtcDateTime.md#to_local)

```rust
pub fn to_local(self) -> OffsetDateTime
```

OS から取得した現在のローカル UTC オフセット（[`local_utc_offset_minutes`](./OffsetDateTime.md#local_utc_offset_minutes)）を適用した [`OffsetDateTime`](./OffsetDateTime.md) を返します。

* **引数：** `self`。
* **戻り値：** ローカルオフセット付きの `OffsetDateTime`。
* **境界挙動：** オフセット値は `-840..=840` 分へクランプされます。

---

### add_days

[コード例を見る](../../examples/System/UtcDateTime.md#add_days)

```rust
pub fn add_days(self, days: i64) -> Self
```

指定した日数（負の値で減算）を加算した `UtcDateTime` を返します。

* **引数：** `days` — 加算する日数（1 日 = 24 時間）。
* **戻り値：** 飽和加算された `UtcDateTime`。

---

### add_hours

[コード例を見る](../../examples/System/UtcDateTime.md#add_hours)

```rust
pub fn add_hours(self, hours: i64) -> Self
```

指定した時間数（負の値で減算）を加算した `UtcDateTime` を返します。

* **引数：** `hours` — 加算する時間数。
* **戻り値：** 飽和加算された `UtcDateTime`。

---

### add_minutes

[コード例を見る](../../examples/System/UtcDateTime.md#add_minutes)

```rust
pub fn add_minutes(self, minutes: i64) -> Self
```

指定した分数（負の値で減算）を加算した `UtcDateTime` を返します。

* **引数：** `minutes` — 加算する分数。
* **戻り値：** 飽和加算された `UtcDateTime`。

---

### add_secs

[コード例を見る](../../examples/System/UtcDateTime.md#add_secs)

```rust
pub fn add_secs(self, secs: i64) -> Self
```

指定した秒数（負の値で減算）を加算した `UtcDateTime` を返します。

* **引数：** `secs` — 加算する秒数。
* **戻り値：** 飽和加算された `UtcDateTime`。

---

### add_millis

[コード例を見る](../../examples/System/UtcDateTime.md#add_millis)

```rust
pub fn add_millis(self, millis: i64) -> Self
```

指定したミリ秒数（負の値で減算）を加算した `UtcDateTime` を返します。

* **引数：** `millis` — 加算するミリ秒数。
* **戻り値：** 飽和加算された `UtcDateTime`。

---

### to_iso8601

[コード例を見る](../../examples/System/UtcDateTime.md#to_iso8601)

```rust
pub fn to_iso8601(&self) -> String
```

ISO 8601 / RFC 3339（UTC）形式の文字列を生成します（例: `"2026-12-01T10:40:30Z"`、端数がある場合は `.250Z` や `.123456789Z`）。

* **引数：** なし（`&self`）。
* **戻り値：** `Display` 実装と同一の ISO 8601 文字列。

---

### parse_iso8601

[コード例を見る](../../examples/System/UtcDateTime.md#parse_iso8601)

```rust
pub fn parse_iso8601(text: &str) -> Option<Self>
```

末尾が `'Z'` または `'z'` の ISO 8601 UTC 日時文字列をパースします。

* **引数：** `text` — `"YYYY-MM-DD[T|t| ]HH:MM:SS[.fffffffff]Z"` 形式の文字列（前後空白の自動トリムは行いません）。
* **戻り値：** パースおよび暦検証に成功した場合は `Some(UtcDateTime)`。
* **エラー条件：** 形式不一致、末尾が `'Z'` / `'z'` 以外（`+09:00` など別オフセットは [`OffsetDateTime::parse_iso8601`](./OffsetDateTime.md#parse_iso8601) を使用）、小数部が 0 桁または 10 桁以上、あるいは存在しない暦日時の場合は `None` を返します。

---

### to_http_date

[コード例を見る](../../examples/System/UtcDateTime.md#to_http_date)

```rust
pub fn to_http_date(&self) -> String
```

RFC 9110 / RFC 1123（IMF-fixdate）形式の HTTP-date 文字列を生成します（例: `"Tue, 01 Dec 2026 10:40:30 GMT"`）。

* **引数：** なし（`&self`）。
* **戻り値：** 29 文字の HTTP-date 文字列（サブ秒端数は含まれません）。

---

### parse_http_date

[コード例を見る](../../examples/System/UtcDateTime.md#parse_http_date)

```rust
pub fn parse_http_date(text: &str) -> Option<Self>
```

IMF-fixdate（RFC 1123）形式の HTTP-date 文字列を厳密にパースします（前後空白はトリムされます）。

* **引数：** `text` — `"Wdy, DD Mon YYYY HH:MM:SS GMT"` 形式（29 バイト、英語 3 文字曜日・英語 3 文字月名、末尾 `" GMT"` 固定）。
* **戻り値：** 形式および曜日整合性を含め有効であれば `Some(UtcDateTime)`。
* **エラー条件：** フォーマット不一致、無効な日付・時刻、または指定された曜日が実際の日付の曜日と一致しない場合は `None` を返します。

---

### is_leap_year

[コード例を見る](../../examples/System/UtcDateTime.md#is_leap_year)

```rust
pub const fn is_leap_year(year: i32) -> bool
```

指定された西暦年がグレゴリオ暦のうるう年であるかどうかを判定します。

* **引数：** `year` — 西暦年。
* **戻り値：** 4 で割り切れ 100 で割り切れない年、または 400 で割り切れる年であれば `true`。
