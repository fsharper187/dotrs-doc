[仕様トップ](../index.md) > [System](./index.md) > OffsetDateTime ｜ [このクラスのコード例一覧へ](../../examples/System/OffsetDateTime.md)

# OffsetDateTime

UTC 基準の絶対瞬間（`i128` ナノ秒）と固定 UTC オフセット（`-14:00`〜`+14:00`、分単位 `i16`）を併せて保持する日時型です。本ページでは `OffsetDateTime` 構造体に加え、OS ローカルオフセットを取得するモジュール関数 [`local_utc_offset`](#local_utc_offset) および [`local_utc_offset_minutes`](#local_utc_offset_minutes) もあわせて解説します。

* **名前空間：** `dotrs::System::{OffsetDateTime, local_utc_offset, local_utc_offset_minutes}`（`OffsetDateTime` は `dotrs::prelude::OffsetDateTime` でも再公開）
* **対応する .NET 11 型：** `System.DateTimeOffset`（関数群は `TimeZoneInfo.Local.GetUtcOffset` 相当）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **オフセット範囲と飽和加算：** 許容されるオフセット範囲は `-840..=840` 分（`-14:00`〜`+14:00`）で `.NET` と同じですが、範囲外を指定したコンストラクタ（`from_utc`, `from_ymd_hms_offset`, `from_ymd_hms_nano_offset`, `with_offset`）は例外ではなく `None` を返します。また `add_*` および `+` / `-` 演算子は飽和演算（`saturating_*`）を行います。
> * **等価判定と順序比較の基準：** `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash` はすべて **UTC 絶対瞬間のみ** を基準に動作します（例：`2026-12-01T00:00:00Z` と `2026-12-01T09:00:00+09:00` は `==` が `true` になり、同じハッシュ値になります）。オフセット値まで含めた厳密一致を判定する場合は `exact_eq` を使用してください。
> * **`Display` でのオフセット 0 表記：** `offset_minutes == 0` の場合、ISO 8601 フォーマットは `"+00:00"` ではなく `"Z"` を出力します。`parse_iso8601` は `"Z"` / `"z"`、`±HH:MM`、`±HHMM` のすべてを受理します。
> * **OS ローカルオフセット取得関数の提供：** `dotrs::System::local_utc_offset_minutes()` と `dotrs::System::local_utc_offset()` により、実行環境の現在のローカル UTC オフセットを `-840..=840` 分へ安全にクランプされた値として取得できます。
> * **RFC 3339 厳格準拠の時刻範囲（`24:00:00` の拒否）：** `.NET 11`（`DateTimeOffset.TryParse`）は ISO 8601 文字列中の `"24:00:00"` を翌日 `00:00:00` として受理しますが、`dotrs` は RFC 3339 標準に厳格準拠し、`hour` は `00`〜`23` のみを有効として `"24:00:00"` などの範囲外時刻をエラー（`None`）として拒否します。

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `OffsetDateTime::MIN_OFFSET_MINUTES` | `i16` | `-840`（`-14:00` に相当する最小オフセット分） |
| `OffsetDateTime::MAX_OFFSET_MINUTES` | `i16` | `840`（`+14:00` に相当する最大オフセット分） |

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Copy`, `Clone`, `Debug` | 時刻値とオフセットのコピー・複製・デバッグ出力 |
| `Default` | `1970-01-01T00:00:00Z`（`utc_nanos = 0`, `offset_minutes = 0`）を返します |
| `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash` | オフセット値ではなく **UTC 絶対瞬間（`utc_nanos`）のみ** で比較・ハッシュ計算を行います |
| `Add<TimeSpan>` (`Output = Self`) | 保持している `offset_minutes` を維持したまま [`TimeSpan`](./TimeSpan.md) を飽和加算します |
| `Sub<TimeSpan>` (`Output = Self`) | 保持している `offset_minutes` を維持したまま `TimeSpan` を飽和減算します |
| `Sub<OffsetDateTime>` (`Output = TimeSpan`) | 2 つの `OffsetDateTime` の UTC 絶対瞬間の差分（`saturating_sub`）を `TimeSpan` で返します |
| `core::fmt::Display` | ローカル時刻表記を `"YYYY-MM-DDTHH:MM:SS"` 形式で出力し、端数があれば `.mmm` または `.nnnnnnnnn` を付与、末尾にオフセット 0 なら `"Z"`、それ以外は `"±HH:MM"` を出力します |
| `core::str::FromStr` (`Err = ()`) | `OffsetDateTime::parse_iso8601(s)` に委譲し、失敗時は `Err(())` を返します |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `now_utc` | `DateTimeOffset.UtcNow` | `Self` | オフセット `0`（UTC）で現在時刻を取得 | [例](../../examples/System/OffsetDateTime.md#now_utc) |
| `now_local` | `DateTimeOffset.Now` | `Self` | OS ローカルオフセット付きで現在時刻を取得 | [例](../../examples/System/OffsetDateTime.md#now_local) |
| `from_utc` | `new DateTimeOffset(utcDt)` 相当 | `Option<Self>` | [`UtcDateTime`](./UtcDateTime.md) とオフセット分から生成 | [例](../../examples/System/OffsetDateTime.md#from_utc) |
| `from_ymd_hms_offset` | `new DateTimeOffset(y, m, d, h, min, s, offset)` | `Option<Self>` | ローカル年月日時分秒とオフセット分から生成 | [例](../../examples/System/OffsetDateTime.md#from_ymd_hms_offset) |
| `from_ymd_hms_nano_offset` | なし（dotrs 拡張） | `Option<Self>` | ローカル年月日時分秒＋ナノ秒とオフセット分から生成 | [例](../../examples/System/OffsetDateTime.md#from_ymd_hms_nano_offset) |
| `to_utc` | `DateTimeOffset.UtcDateTime` | `UtcDateTime` | [`UtcDateTime`](./UtcDateTime.md) へ変換 | [例](../../examples/System/OffsetDateTime.md#to_utc) |
| `to_jst` | なし（dotrs 拡張） | `JstDateTime` | [`JstDateTime`](./JstDateTime.md) へ変換 | [例](../../examples/System/OffsetDateTime.md#to_jst) |
| `with_offset` | `DateTimeOffset.ToOffset` | `Option<Self>` | 同一絶対瞬間のまま別オフセットへ変換 | [例](../../examples/System/OffsetDateTime.md#with_offset) |
| `offset_minutes` | `DateTimeOffset.TotalOffsetMinutes` | `i16` | オフセット（分）を取得 | [例](../../examples/System/OffsetDateTime.md#offset_minutes) |
| `offset` | `DateTimeOffset.Offset` | `TimeSpan` | オフセットを [`TimeSpan`](./TimeSpan.md) として取得 | [例](../../examples/System/OffsetDateTime.md#offset) |
| `unix_secs` | `DateTimeOffset.ToUnixTimeSeconds` | `i64` | Unix 秒（切り下げ）を取得 | [例](../../examples/System/OffsetDateTime.md#unix_secs) |
| `unix_millis` | `DateTimeOffset.ToUnixTimeMilliseconds` | `i64` | Unix ミリ秒（切り下げ）を取得 | [例](../../examples/System/OffsetDateTime.md#unix_millis) |
| `unix_nanos` | なし（dotrs 拡張） | `i128` | Unix ナノ秒（UTC 基準）を取得 | [例](../../examples/System/OffsetDateTime.md#unix_nanos) |
| `subsec_nanos` | `DateTimeOffset.Nanosecond` 拡張相当 | `u32` | 秒未満のナノ秒（`0..1_000_000_000`）を取得 | [例](../../examples/System/OffsetDateTime.md#subsec_nanos) |
| `subsec_millis` | `DateTimeOffset.Millisecond` | `u16` | 秒未満のミリ秒（`0..1_000`）を取得 | [例](../../examples/System/OffsetDateTime.md#subsec_millis) |
| `to_ymd_hms` | なし（dotrs 拡張） | `(i32, u8, u8, u8, u8, u8)` | オフセット適用後の `(年, 月, 日, 時, 分, 秒)` へ分解 | [例](../../examples/System/OffsetDateTime.md#to_ymd_hms) |
| `date` | `DateOnly.FromDateTime(dto.DateTime)` | `DateOnly` | オフセット適用後の日付部を取得 | [例](../../examples/System/OffsetDateTime.md#date) |
| `time` | `TimeOnly.FromDateTime(dto.DateTime)` | `TimeOnly` | オフセット適用後の時刻部を取得 | [例](../../examples/System/OffsetDateTime.md#time) |
| `year` | `DateTimeOffset.Year` | `i32` | オフセット適用後の西暦年を取得 | [例](../../examples/System/OffsetDateTime.md#year) |
| `month` | `DateTimeOffset.Month` | `u8` | オフセット適用後の月（`1..=12`）を取得 | [例](../../examples/System/OffsetDateTime.md#month) |
| `day` | `DateTimeOffset.Day` | `u8` | オフセット適用後の日（`1..=31`）を取得 | [例](../../examples/System/OffsetDateTime.md#day) |
| `hour` | `DateTimeOffset.Hour` | `u8` | オフセット適用後の時（`0..=23`）を取得 | [例](../../examples/System/OffsetDateTime.md#hour) |
| `minute` | `DateTimeOffset.Minute` | `u8` | オフセット適用後の分（`0..=59`）を取得 | [例](../../examples/System/OffsetDateTime.md#minute) |
| `second` | `DateTimeOffset.Second` | `u8` | オフセット適用後の秒（`0..=59`）を取得 | [例](../../examples/System/OffsetDateTime.md#second) |
| `day_of_week` | `DateTimeOffset.DayOfWeek` | `DayOfWeek` | オフセット適用後の曜日を取得 | [例](../../examples/System/OffsetDateTime.md#day_of_week) |
| `day_of_year` | `DateTimeOffset.DayOfYear` | `u16` | オフセット適用後の年初通算日数を取得 | [例](../../examples/System/OffsetDateTime.md#day_of_year) |
| `exact_eq` | `DateTimeOffset.EqualsExact` | `bool` | UTC 瞬間とオフセット値の双方の一致を判定 | [例](../../examples/System/OffsetDateTime.md#exact_eq) |
| `add_days` | `DateTimeOffset.AddDays` | `Self` | オフセットを維持して日数を加算 | [例](../../examples/System/OffsetDateTime.md#add_days) |
| `add_hours` | `DateTimeOffset.AddHours` | `Self` | オフセットを維持して時間数を加算 | [例](../../examples/System/OffsetDateTime.md#add_hours) |
| `add_minutes` | `DateTimeOffset.AddMinutes` | `Self` | オフセットを維持して分数を加算 | [例](../../examples/System/OffsetDateTime.md#add_minutes) |
| `add_secs` | `DateTimeOffset.AddSeconds` | `Self` | オフセットを維持して秒数を加算 | [例](../../examples/System/OffsetDateTime.md#add_secs) |
| `add_millis` | `DateTimeOffset.AddMilliseconds` | `Self` | オフセットを維持してミリ秒数を加算 | [例](../../examples/System/OffsetDateTime.md#add_millis) |
| `to_iso8601` | `dto.ToString("O")` 相当 | `String` | ISO 8601 形式文字列へ変換 | [例](../../examples/System/OffsetDateTime.md#to_iso8601) |
| `parse_iso8601` | `DateTimeOffset.TryParse` 相当 | `Option<Self>` | オフセット付き ISO 8601 文字列を解析 | [例](../../examples/System/OffsetDateTime.md#parse_iso8601) |

## 関数一覧（`dotrs::System`）

| 関数 | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `local_utc_offset_minutes` | `TimeZoneInfo.Local.GetUtcOffset(...).TotalMinutes` 相当 | `i16` | 現在の OS ローカルタイムゾーンの UTC オフセット（分）を取得 | [例](../../examples/System/OffsetDateTime.md#local_utc_offset_minutes) |
| `local_utc_offset` | `TimeZoneInfo.Local.GetUtcOffset(...)` 相当 | `TimeSpan` | 現在の OS ローカルタイムゾーンの UTC オフセットを `TimeSpan` で取得 | [例](../../examples/System/OffsetDateTime.md#local_utc_offset) |

## メソッド・関数詳細

### now_utc

[コード例を見る](../../examples/System/OffsetDateTime.md#now_utc)

```rust
pub fn now_utc() -> Self
```

現在の UTC 時刻をオフセット `0`（`Z`）の `OffsetDateTime` として取得します。

* **引数：** なし。
* **戻り値：** 現在時刻（`offset_minutes = 0`）の `OffsetDateTime`。

---

### now_local

[コード例を見る](../../examples/System/OffsetDateTime.md#now_local)

```rust
pub fn now_local() -> Self
```

現在の UTC 時刻と OS のローカル UTC オフセット（`local_utc_offset_minutes()`）を持つ `OffsetDateTime` を取得します。

* **引数：** なし。
* **戻り値：** 現在のローカル時刻を表す `OffsetDateTime`。

---

### from_utc

[コード例を見る](../../examples/System/OffsetDateTime.md#from_utc)

```rust
pub const fn from_utc(utc: UtcDateTime, offset_minutes: i16) -> Option<Self>
```

[`UtcDateTime`](./UtcDateTime.md) に分単位の UTC オフセットを関連付けて `OffsetDateTime` を生成します。

* **引数：** `utc` — 基準の UTC 瞬間、`offset_minutes` — UTC オフセット（`-840..=840`）。
* **戻り値：** 範囲内であれば `Some(OffsetDateTime)`。
* **エラー条件：** `offset_minutes < -840` または `offset_minutes > 840` の場合は `None` を返します。

---

### from_ymd_hms_offset

[コード例を見る](../../examples/System/OffsetDateTime.md#from_ymd_hms_offset)

```rust
pub fn from_ymd_hms_offset(
    year: i32,
    month: u8,
    day: u8,
    hour: u8,
    minute: u8,
    second: u8,
    offset_minutes: i16,
) -> Option<Self>
```

指定オフセット上でのローカル年月日時分秒を指定して `OffsetDateTime` を生成します（ナノ秒は `0`）。

* **引数：** `year`（`1..=9999`）、`month`（`1..=12`）、`day`（`1..=該当月の日数`）、`hour`（`0..=23`）、`minute`（`0..=59`）、`second`（`0..=59`）、`offset_minutes`（`-840..=840`）。
* **戻り値：** 有効であれば `Some(OffsetDateTime)`。
* **エラー条件：** オフセットまたは年月日時分秒のいずれかが範囲外の場合は `None` を返します。

---

### from_ymd_hms_nano_offset

[コード例を見る](../../examples/System/OffsetDateTime.md#from_ymd_hms_nano_offset)

```rust
pub fn from_ymd_hms_nano_offset(
    year: i32,
    month: u8,
    day: u8,
    hour: u8,
    minute: u8,
    second: u8,
    nano: u32,
    offset_minutes: i16,
) -> Option<Self>
```

指定オフセット上でのローカル年月日時分秒・ナノ秒から `OffsetDateTime` を生成します。

* **引数：** `from_ymd_hms_offset` の引数に加え、`nano`（`0..=999_999_999`）。
* **戻り値：** 有効であれば `Some(OffsetDateTime)`。
* **エラー条件：** オフセット・暦日時・ナノ秒（`>= 1_000_000_000`）のいずれかが不正な場合は `None` を返します。

---

### to_utc

[コード例を見る](../../examples/System/OffsetDateTime.md#to_utc)

```rust
pub const fn to_utc(&self) -> UtcDateTime
```

この時刻と同じ絶対瞬間を表す [`UtcDateTime`](./UtcDateTime.md) を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `UtcDateTime`。

---

### to_jst

[コード例を見る](../../examples/System/OffsetDateTime.md#to_jst)

```rust
pub const fn to_jst(&self) -> JstDateTime
```

この時刻と同じ絶対瞬間を表す [`JstDateTime`](./JstDateTime.md)（UTC+09:00）へ変換します。

* **引数：** なし（`&self`）。
* **戻り値：** `JstDateTime`。

---

### with_offset

[コード例を見る](../../examples/System/OffsetDateTime.md#with_offset)

```rust
pub const fn with_offset(&self, offset_minutes: i16) -> Option<Self>
```

UTC 絶対瞬間を変更せずに、異なるオフセット表記へ変換した新しい `OffsetDateTime` を返します。

* **引数：** `offset_minutes` — 変換後のオフセット（分、`-840..=840`）。
* **戻り値：** 有効範囲内であれば `Some(OffsetDateTime)`。
* **エラー条件：** `offset_minutes` が `-840..=840` の範囲外の場合は `None` を返します。

---

### offset_minutes

[コード例を見る](../../examples/System/OffsetDateTime.md#offset_minutes)

```rust
pub const fn offset_minutes(&self) -> i16
```

保持している UTC オフセットを分単位の整数で返します。

* **引数：** なし（`&self`）。
* **戻り値：** `-840..=840` の `i16`。

---

### offset

[コード例を見る](../../examples/System/OffsetDateTime.md#offset)

```rust
pub const fn offset(&self) -> TimeSpan
```

保持している UTC オフセットを [`TimeSpan`](./TimeSpan.md) として返します。

* **引数：** なし（`&self`）。
* **戻り値：** `TimeSpan::from_minutes(self.offset_minutes() as i64)`。

---

### unix_secs

[コード例を見る](../../examples/System/OffsetDateTime.md#unix_secs)

```rust
pub const fn unix_secs(&self) -> i64
```

UTC 絶対瞬間における Unix 秒（負の方向へ切り下げ）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `i64` の Unix 秒。

---

### unix_millis

[コード例を見る](../../examples/System/OffsetDateTime.md#unix_millis)

```rust
pub const fn unix_millis(&self) -> i64
```

UTC 絶対瞬間における Unix ミリ秒（負の方向へ切り下げ）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `i64` の Unix ミリ秒。

---

### unix_nanos

[コード例を見る](../../examples/System/OffsetDateTime.md#unix_nanos)

```rust
pub const fn unix_nanos(&self) -> i128
```

UTC 絶対瞬間における Unix ナノ秒を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `i128` の Unix ナノ秒。

---

### subsec_nanos

[コード例を見る](../../examples/System/OffsetDateTime.md#subsec_nanos)

```rust
pub const fn subsec_nanos(&self) -> u32
```

1 秒未満の端数ナノ秒（`0..=999_999_999`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 非負のサブ秒ナノ秒数。

---

### subsec_millis

[コード例を見る](../../examples/System/OffsetDateTime.md#subsec_millis)

```rust
pub const fn subsec_millis(&self) -> u16
```

1 秒未満の端数ミリ秒（`0..=999`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `(self.subsec_nanos() / 1_000_000) as u16`。

---

### to_ymd_hms

[コード例を見る](../../examples/System/OffsetDateTime.md#to_ymd_hms)

```rust
pub fn to_ymd_hms(&self) -> (i32, u8, u8, u8, u8, u8)
```

保持しているオフセットを適用したローカル日時を `(year, month, day, hour, minute, second)` へ分解して返します。

* **引数：** なし（`&self`）。
* **戻り値：** オフセット適用後の `(年, 月, 日, 時, 分, 秒)`。

---

### date

[コード例を見る](../../examples/System/OffsetDateTime.md#date)

```rust
pub fn date(&self) -> DateOnly
```

オフセット適用後の日付部分を [`DateOnly`](./DateOnly.md) として返します。

* **引数：** なし（`&self`）。
* **戻り値：** `DateOnly`（暦範囲外は `DateOnly::MIN` / `DateOnly::MAX` へクランプ）。

---

### time

[コード例を見る](../../examples/System/OffsetDateTime.md#time)

```rust
pub fn time(&self) -> TimeOnly
```

オフセット適用後の時刻部分を [`TimeOnly`](./TimeOnly.md) として返します。

* **引数：** なし（`&self`）。
* **戻り値：** `TimeOnly`。

---

### year

[コード例を見る](../../examples/System/OffsetDateTime.md#year)

```rust
pub fn year(&self) -> i32
```

オフセット適用後の西暦年を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 西暦年。

---

### month

[コード例を見る](../../examples/System/OffsetDateTime.md#month)

```rust
pub fn month(&self) -> u8
```

オフセット適用後の月（`1..=12`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 月番号。

---

### day

[コード例を見る](../../examples/System/OffsetDateTime.md#day)

```rust
pub fn day(&self) -> u8
```

オフセット適用後の日（`1..=31`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 日番号。

---

### hour

[コード例を見る](../../examples/System/OffsetDateTime.md#hour)

```rust
pub fn hour(&self) -> u8
```

オフセット適用後の時（`0..=23`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 時。

---

### minute

[コード例を見る](../../examples/System/OffsetDateTime.md#minute)

```rust
pub fn minute(&self) -> u8
```

オフセット適用後の分（`0..=59`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 分。

---

### second

[コード例を見る](../../examples/System/OffsetDateTime.md#second)

```rust
pub fn second(&self) -> u8
```

オフセット適用後の秒（`0..=59`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 秒。

---

### day_of_week

[コード例を見る](../../examples/System/OffsetDateTime.md#day_of_week)

```rust
pub fn day_of_week(&self) -> DayOfWeek
```

オフセット適用後の日付における曜日を [`DayOfWeek`](./types/DayOfWeek.md) で返します。

* **引数：** なし（`&self`）。
* **戻り値：** 曜日列挙値。

---

### day_of_year

[コード例を見る](../../examples/System/OffsetDateTime.md#day_of_year)

```rust
pub fn day_of_year(&self) -> u16
```

オフセット適用後の日付における 1 月 1 日からの通算日数を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `1..=365`（平年）または `1..=366`（うるう年）。

---

### exact_eq

[コード例を見る](../../examples/System/OffsetDateTime.md#exact_eq)

```rust
pub fn exact_eq(&self, other: &Self) -> bool
```

UTC 絶対瞬間（`unix_nanos`）とオフセット値（`offset_minutes`）の**双方**が完全に一致する場合にのみ `true` を返します。

* **引数：** `other` — 比較対象の `OffsetDateTime`。
* **戻り値：** 瞬間・オフセットともに一致すれば `true`、そうでなければ `false`。

---

### add_days

[コード例を見る](../../examples/System/OffsetDateTime.md#add_days)

```rust
pub fn add_days(self, days: i64) -> Self
```

`offset_minutes` を維持したまま指定日数を飽和加算した `OffsetDateTime` を返します。

* **引数：** `days` — 加算する日数（負の値で減算）。
* **戻り値：** 加算後の `OffsetDateTime`。

---

### add_hours

[コード例を見る](../../examples/System/OffsetDateTime.md#add_hours)

```rust
pub fn add_hours(self, hours: i64) -> Self
```

`offset_minutes` を維持したまま指定時間数を飽和加算した `OffsetDateTime` を返します。

* **引数：** `hours` — 加算する時間数（負の値で減算）。
* **戻り値：** 加算後の `OffsetDateTime`。

---

### add_minutes

[コード例を見る](../../examples/System/OffsetDateTime.md#add_minutes)

```rust
pub fn add_minutes(self, minutes: i64) -> Self
```

`offset_minutes` を維持したまま指定分数を飽和加算した `OffsetDateTime` を返します。

* **引数：** `minutes` — 加算する分数（負の値で減算）。
* **戻り値：** 加算後の `OffsetDateTime`。

---

### add_secs

[コード例を見る](../../examples/System/OffsetDateTime.md#add_secs)

```rust
pub fn add_secs(self, secs: i64) -> Self
```

`offset_minutes` を維持したまま指定秒数を飽和加算した `OffsetDateTime` を返します。

* **引数：** `secs` — 加算する秒数（負の値で減算）。
* **戻り値：** 加算後の `OffsetDateTime`。

---

### add_millis

[コード例を見る](../../examples/System/OffsetDateTime.md#add_millis)

```rust
pub fn add_millis(self, millis: i64) -> Self
```

`offset_minutes` を維持したまま指定ミリ秒数を飽和加算した `OffsetDateTime` を返します。

* **引数：** `millis` — 加算するミリ秒数（負の値で減算）。
* **戻り値：** 加算後の `OffsetDateTime`。

---

### to_iso8601

[コード例を見る](../../examples/System/OffsetDateTime.md#to_iso8601)

```rust
pub fn to_iso8601(&self) -> String
```

オフセット付きの ISO 8601 / RFC 3339 文字列を生成します（例: `"2026-12-01T09:00:00+09:00"`、`offset_minutes == 0` の場合は `"2026-12-01T00:00:00Z"`）。

* **引数：** なし（`&self`）。
* **戻り値：** `Display` 実装と同一の ISO 8601 文字列。

---

### parse_iso8601

[コード例を見る](../../examples/System/OffsetDateTime.md#parse_iso8601)

```rust
pub fn parse_iso8601(text: &str) -> Option<Self>
```

オフセット表記付きの ISO 8601 文字列をパースします（前後空白の自動トリムは行いません）。

* **引数：** `text` — `"YYYY-MM-DD[T|t| ]HH:MM:SS[.fffffffff](Z|z|±HH:MM|±HHMM)"` 形式の文字列。
* **戻り値：** 形式・暦日時・オフセット（分部が `0..=59`、合計オフセットが `-840..=840`）がすべて有効であれば `Some(OffsetDateTime)`。
* **エラー条件：** オフセット表記が欠落している場合、オフセットが `-14:00`〜`+14:00` の範囲外（例: `"+15:00"`）の場合、小数部が 0 桁または 10 桁以上の場合、または無効な暦日時の場合は `None` を返します。

---

### local_utc_offset_minutes

[コード例を見る](../../examples/System/OffsetDateTime.md#local_utc_offset_minutes)

```rust
pub fn local_utc_offset_minutes() -> i16
```

OS から現在のローカルタイムゾーンにおける UTC オフセットを分単位で取得します。

* **引数：** なし。
* **戻り値：** `-840..=840` の範囲へクランプされた UTC オフセット分（例：日本環境では `540`）。

---

### local_utc_offset

[コード例を見る](../../examples/System/OffsetDateTime.md#local_utc_offset)

```rust
pub fn local_utc_offset() -> TimeSpan
```

OS から現在のローカルタイムゾーンにおける UTC オフセットを [`TimeSpan`](./TimeSpan.md) として取得します。

* **引数：** なし。
* **戻り値：** `TimeSpan::from_minutes(local_utc_offset_minutes() as i64)`。
