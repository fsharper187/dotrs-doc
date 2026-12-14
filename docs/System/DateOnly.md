[仕様トップ](../index.md) > [System](./index.md) > DateOnly ｜ [このクラスのコード例一覧へ](../../examples/System/DateOnly.md)

# DateOnly

時刻およびタイムゾーンを持たない純粋な暦日（`0001-01-01` 〜 `9999-12-31`）を表す値型構造体です。生年月日・請求日・営業日計算・日付単体の ISO 8601 変換、および [`TimeOnly`](./TimeOnly.md) との組み合わせによる [`UtcDateTime`](./UtcDateTime.md) / [`JstDateTime`](./JstDateTime.md) の生成に使用します。

* **名前空間：** `dotrs::System::DateOnly`（`dotrs::prelude::DateOnly` でも再公開）
* **対応する .NET 11 型：** `System.DateOnly`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **例外の廃止と `Option` 返却：** `from_ymd`, `try_parse`, `add_days`, `add_months`, `add_years` はすべて、不正な日付や `0001-01-01` 〜 `9999-12-31` の範囲外になる場合にパニックや例外を出さず `None` を返します（`FromStr` は `Result<DateOnly, ()>` を返します）。
> * **`Default` 値の違い：** .NET の `default(DateOnly)`（`DateOnly.MinValue`）は `0001-01-01` ですが、`dotrs` の `DateOnly::default()` は内部表現 `days_since_unix_epoch = 0` に相当する `1970-01-01` を返します。最小値が必要な場合は [`DateOnly::MIN`](#定数一覧) を使用してください。
> * **日付の差分計算とタイムゾーン明示：** 2 つの日付の経過日数は `days_since` により `i64` で取得できます。また、時刻との結合メソッドは [`and_time_utc`](#and_time_utc) と [`and_time_jst`](#and_time_jst) に明確に分離されており、タイムゾーンの取り違えを防ぎます。
> * **`const fn` 対応：** 構築・分解・加減算・曜日算出・日時結合の大半のメソッドが `const fn` として実装されており、コンパイル時定数式で利用可能です。

## 実装トレイト

| トレイト | 挙動の概要 |
| :--- | :--- |
| `Copy`, `Clone`, `Debug` | 4 バイトの値型として安価にコピー可能 |
| `Default` | Unix エポック基準日 `1970-01-01` を返却 |
| `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash` | 暦日（`days_since_unix_epoch`）の前後関係で比較・ハッシュ化 |
| `core::fmt::Display` | ISO 8601 拡張形式 `YYYY-MM-DD`（例：`2026-12-01`）で出力 |
| `core::str::FromStr` | `Err = ()` として `DateOnly::try_parse` を呼び出して解析 |

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `DateOnly::MIN` | `DateOnly` | 表現可能な最小暦日 `0001-01-01`（`days_since_unix_epoch = -719_162`） |
| `DateOnly::MAX` | `DateOnly` | 表現可能な最大暦日 `9999-12-31`（`days_since_unix_epoch = 2_932_896`） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_ymd` | `new DateOnly(year, month, day)` | `Option<DateOnly>` | 年・月・日から検証付きで生成 | [例](../../examples/System/DateOnly.md#from_ymd) |
| `today_utc` | `DateOnly.FromDateTime(DateTime.UtcNow)` | `DateOnly` | 現在の UTC 日付を取得 | [例](../../examples/System/DateOnly.md#today_utc) |
| `today_jst` | なし（dotrs 独自拡張） | `DateOnly` | 現在の JST（`+09:00`）日付を取得 | [例](../../examples/System/DateOnly.md#today_jst) |
| `to_ymd` | `Deconstruct(out year, out month, out day)` | `(i32, u8, u8)` | `(year, month, day)` のタプルへ分解 | [例](../../examples/System/DateOnly.md#to_ymd) |
| `year` | `DateOnly.Year` | `i32` | 年（`1..=9999`）を取得 | [例](../../examples/System/DateOnly.md#year) |
| `month` | `DateOnly.Month` | `u8` | 月（`1..=12`）を取得 | [例](../../examples/System/DateOnly.md#month) |
| `day` | `DateOnly.Day` | `u8` | 日（`1..=31`）を取得 | [例](../../examples/System/DateOnly.md#day) |
| `day_of_week` | `DateOnly.DayOfWeek` | `DayOfWeek` | 曜日を取得 | [例](../../examples/System/DateOnly.md#day_of_week) |
| `day_of_year` | `DateOnly.DayOfYear` | `u16` | 年内通算日数（`1..=366`）を取得 | [例](../../examples/System/DateOnly.md#day_of_year) |
| `days_in_month` | `DateTime.DaysInMonth(year, month)` | `u8` | 指定した年月の日数を取得 | [例](../../examples/System/DateOnly.md#days_in_month) |
| `add_days` | `DateOnly.AddDays(int)` | `Option<DateOnly>` | 指定日数を加算（範囲外時は `None`） | [例](../../examples/System/DateOnly.md#add_days) |
| `add_months` | `DateOnly.AddMonths(int)` | `Option<DateOnly>` | 月数を加算（月末日クランプ付き） | [例](../../examples/System/DateOnly.md#add_months) |
| `add_years` | `DateOnly.AddYears(int)` | `Option<DateOnly>` | 年数を加算（うるう日クランプ付き） | [例](../../examples/System/DateOnly.md#add_years) |
| `days_since` | `DayNumber - other.DayNumber` | `i64` | `other` から `self` までの符号付き日数差を算出 | [例](../../examples/System/DateOnly.md#days_since) |
| `days_since_unix_epoch` | `DateOnly.DayNumber`（基準日差異あり） | `i32` | `1970-01-01` を `0` とする符号付き通算日数を取得 | [例](../../examples/System/DateOnly.md#days_since_unix_epoch) |
| `and_time_utc` | `DateOnly.ToDateTime(time, DateTimeKind.Utc)` | `UtcDateTime` | `TimeOnly` と結合して `UtcDateTime` を生成 | [例](../../examples/System/DateOnly.md#and_time_utc) |
| `and_time_jst` | なし（dotrs 独自拡張） | `JstDateTime` | `TimeOnly` と結合して `JstDateTime` を生成 | [例](../../examples/System/DateOnly.md#and_time_jst) |
| `to_iso8601` | `DateOnly.ToString("O")` | `String` | ISO 8601 形式（`"YYYY-MM-DD"`）へ変換 | [例](../../examples/System/DateOnly.md#to_iso8601) |
| `try_parse` | `DateOnly.TryParseExact(s, "yyyy-MM-dd", ...)` | `Option<DateOnly>` | `"YYYY-MM-DD"` 文字列をパース | [例](../../examples/System/DateOnly.md#try_parse) |

## メソッド詳細

### from_ymd

[コード例を見る](../../examples/System/DateOnly.md#from_ymd)

```rust
pub const fn from_ymd(year: i32, month: u8, day: u8) -> Option<Self>
```

グレゴリオ暦の年・月・日から `DateOnly` を生成します。うるう年（400 年周期規則）を考慮して各月の最終日を検証します。

* **引数：**
  * `year: i32` — 西暦年（`1..=9999`）
  * `month: u8` — 月（`1..=12`）
  * `day: u8` — 日（`1..=days_in_month(year, month)`）
* **戻り値：** 有効な暦日であれば `Some(DateOnly)`、範囲外または存在しない日付（例：`2026-02-29` や `2026-04-31`）であれば `None`。
* **エラー条件 / 境界挙動：** パニックせず `Option` で不正入力を通知します。`year < 1` や `year > 9999`、`day == 0` も `None` となります。

### today_utc

[コード例を見る](../../examples/System/DateOnly.md#today_utc)

```rust
pub fn today_utc() -> Self
```

OS から取得した現在時刻に基づき、UTC（協定世界時）における本日の日付を返します。内部で [`UtcDateTime::now().date()`](./UtcDateTime.md#date) を呼び出します。

* **引数：** なし。
* **戻り値：** 現在の UTC 日付を表す `DateOnly`。
* **エラー条件 / 境界挙動：** 例外・パニックは発生しません。

### today_jst

[コード例を見る](../../examples/System/DateOnly.md#today_jst)

```rust
pub fn today_jst() -> Self
```

OS から取得した現在時刻に基づき、JST（日本標準時、`+09:00`）における本日の日付を返します。内部で [`JstDateTime::now().date()`](./JstDateTime.md#date) を呼び出します。

* **引数：** なし。
* **戻り値：** 現在の JST 日付を表す `DateOnly`。
* **エラー条件 / 境界挙動：** 例外・パニックは発生しません。UTC で深夜帯の場合、日付変更により `today_utc()` より 1 日進むことがあります。

### to_ymd

[コード例を見る](../../examples/System/DateOnly.md#to_ymd)

```rust
pub const fn to_ymd(&self) -> (i32, u8, u8)
```

保持している暦日を `(year, month, day)` のタプルに分解して返します。

* **引数：** なし（`&self`）。
* **戻り値：** `(年, 月, 日)` の 3 要素タプル（`year` は `1..=9999`、`month` は `1..=12`、`day` は `1..=31`）。
* **エラー条件 / 境界挙動：** 常に有効な範囲内のタプルを返します。

### year

[コード例を見る](../../examples/System/DateOnly.md#year)

```rust
pub const fn year(&self) -> i32
```

暦日の西暦年（`1..=9999`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 西暦年（`i32`）。
* **エラー条件 / 境界挙動：** 常に `1..=9999` の値を返します。

### month

[コード例を見る](../../examples/System/DateOnly.md#month)

```rust
pub const fn month(&self) -> u8
```

暦日の月（`1..=12`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 月番号（`1` = 1 月 〜 `12` = 12 月）。
* **エラー条件 / 境界挙動：** 常に `1..=12` の値を返します。

### day

[コード例を見る](../../examples/System/DateOnly.md#day)

```rust
pub const fn day(&self) -> u8
```

暦日の日（`1..=31`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 月内の日付（`1..=31`）。
* **エラー条件 / 境界挙動：** 常に `1..=31` の値を返します。

### day_of_week

[コード例を見る](../../examples/System/DateOnly.md#day_of_week)

```rust
pub const fn day_of_week(&self) -> DayOfWeek
```

この日付に対応する曜日（[`DayOfWeek`](./types/DayOfWeek.md)）を算出して返します。`1970-01-01` が木曜日（`DayOfWeek::Thursday`）であることを基準にユークリッド剰余で計算します。

* **引数：** なし（`&self`）。
* **戻り値：** 対応する [`DayOfWeek`](./types/DayOfWeek.md) バリアント。
* **エラー条件 / 境界挙動：** `DateOnly::MIN` 〜 `DateOnly::MAX` の全範囲で安全に曜日を算出します。

### day_of_year

[コード例を見る](../../examples/System/DateOnly.md#day_of_year)

```rust
pub const fn day_of_year(&self) -> u16
```

1 月 1 日を `1` とする年内通算日数（平年は `1..=365`、うるう年は `1..=366`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 年内通算日数（`1..=366`）。
* **エラー条件 / 境界挙動：** うるう年の 12 月 31 日は `366`、平年の 12 月 31 日は `365` になります。

### days_in_month

[コード例を見る](../../examples/System/DateOnly.md#days_in_month)

```rust
pub const fn days_in_month(year: i32, month: u8) -> u8
```

指定した年・月における日数（`28`, `29`, `30`, `31`）を返します。2 月についてはグレゴリオ暦のうるう年判定（4 で割り切れ 100 で割り切れない、または 400 で割り切れる）を適用します。

* **引数：**
  * `year: i32` — 対象の西暦年
  * `month: u8` — 対象の月（`1..=12`）
* **戻り値：** 対象月の日数。
* **エラー条件 / 境界挙動：** `month` が `1..=12` の範囲外（`0` や `13` 以上）の場合はパニックせず `0` を返します。

### add_days

[コード例を見る](../../examples/System/DateOnly.md#add_days)

```rust
pub const fn add_days(self, days: i64) -> Option<Self>
```

現在の日付に `days` 日（負数を渡すと減算）を加えた新しい `DateOnly` を返します。

* **引数：**
  * `days: i64` — 加算する日数（負数で過去方向へ移動）
* **戻り値：** 加算後の `DateOnly`。`i64` オーバーフローまたは結果が `DateOnly::MIN`（`0001-01-01`）〜 `DateOnly::MAX`（`9999-12-31`）の範囲外になる場合は `None`。
* **エラー条件 / 境界挙動：** 範囲外になってもパニックやクランプを行わず `None` を返します。

### add_months

[コード例を見る](../../examples/System/DateOnly.md#add_months)

```rust
pub const fn add_months(self, months: i32) -> Option<Self>
```

現在の日付に `months` ヶ月（負数で減算）を加えた新しい `DateOnly` を返します。元の「日」が加算先月の末日を超える場合（例：`1月31日 + 1ヶ月`）は、加算先月の最終日（平年なら `2月28日`、うるう年なら `2月29日`）へ安全にクランプします。

* **引数：**
  * `months: i32` — 加算する月数（負数で過去方向へ移動）
* **戻り値：** 加算後の `DateOnly`。結果の年が `1..=9999` の範囲外になる場合は `None`。
* **エラー条件 / 境界挙動：** 年をまたぐ加算・減算も `div_euclid` / `rem_euclid` により正確に計算されます。

### add_years

[コード例を見る](../../examples/System/DateOnly.md#add_years)

```rust
pub const fn add_years(self, years: i32) -> Option<Self>
```

現在の日付に `years` 年（負数で減算）を加えた新しい `DateOnly` を返します。うるう日（`2月29日`）から平年へ移動する場合は `2月28日` へ安全にクランプします。

* **引数：**
  * `years: i32` — 加算する年数（負数で過去方向へ移動）
* **戻り値：** 加算後の `DateOnly`。`i32` オーバーフローまたは結果の年が `1..=9999` の範囲外になる場合は `None`。
* **エラー条件 / 境界挙動：** クランプにより無効な `2月29日` が生成されることはありません。

### days_since

[コード例を見る](../../examples/System/DateOnly.md#days_since)

```rust
pub const fn days_since(self, other: Self) -> i64
```

`other` から `self` までの経過日数を符号付き 64 ビット整数で返します（`self` が `other` より未来なら正、過去なら負、同日なら `0`）。

* **引数：**
  * `other: DateOnly` — 基準となる比較対象の日付
* **戻り値：** `self - other` の日数差（`i64`）。
* **エラー条件 / 境界挙動：** 内部表現が `i32` のため `DateOnly::MIN` と `DateOnly::MAX` の間でもオーバーフローしません。

### days_since_unix_epoch

[コード例を見る](../../examples/System/DateOnly.md#days_since_unix_epoch)

```rust
pub const fn days_since_unix_epoch(self) -> i32
```

Unix エポック日（`1970-01-01` = `0`）からの符号付き経過日数を返します。

* **引数：** なし（`self`）。
* **戻り値：** `1970-01-01` 基準の経過日数（`1969-12-31` は `-1`、`1970-01-02` は `1`）。
* **エラー条件 / 境界挙動：** 常に `-719_162..=2_932_896` の範囲内の値を返します。

### and_time_utc

[コード例を見る](../../examples/System/DateOnly.md#and_time_utc)

```rust
pub const fn and_time_utc(self, time: TimeOnly) -> UtcDateTime
```

この日付（`self`）と指定時刻（`time`）を UTC として結合し、[`UtcDateTime`](./UtcDateTime.md) を生成します。

* **引数：**
  * `time: TimeOnly` — 結合する時刻（[`TimeOnly`](./TimeOnly.md)）
* **戻り値：** UTC 日時を表す [`UtcDateTime`](./UtcDateTime.md)（ナノ秒精度まで保持）。
* **エラー条件 / 境界挙動：** 常に有効な [`UtcDateTime`](./UtcDateTime.md) を返します。

### and_time_jst

[コード例を見る](../../examples/System/DateOnly.md#and_time_jst)

```rust
pub const fn and_time_jst(self, time: TimeOnly) -> JstDateTime
```

この日付（`self`）と指定時刻（`time`）を JST（日本標準時、`+09:00`）の壁時計日時として結合し、[`JstDateTime`](./JstDateTime.md) を生成します。

* **引数：**
  * `time: TimeOnly` — 結合する JST 時刻（[`TimeOnly`](./TimeOnly.md)）
* **戻り値：** JST 日時を表す [`JstDateTime`](./JstDateTime.md)（内部の UTC 時刻は `-9` 時間補正されます）。
* **エラー条件 / 境界挙動：** 常に有効な [`JstDateTime`](./JstDateTime.md) を返します。

### to_iso8601

[コード例を見る](../../examples/System/DateOnly.md#to_iso8601)

```rust
pub fn to_iso8601(&self) -> String
```

日付を ISO 8601 拡張形式の文字列 `"YYYY-MM-DD"` に変換します（`Display` 実装と同一形式です）。

* **引数：** なし（`&self`）。
* **戻り値：** `"YYYY-MM-DD"` 形式の `String`（年は 4 桁ゼロ埋め、月・日は 2 桁ゼロ埋め）。
* **エラー条件 / 境界挙動：** 例外・パニックは発生しません。

### try_parse

[コード例を見る](../../examples/System/DateOnly.md#try_parse)

```rust
pub fn try_parse(text: &str) -> Option<Self>
```

ISO 8601 拡張形式（`"YYYY-MM-DD"`）の文字列から `DateOnly` を解析します。前後の空白は `trim()` で除去されます。

* **引数：**
  * `text: &str` — 解析対象の日付文字列
* **戻り値：** 厳密な 10 文字 `"YYYY-MM-DD"`（トリム後）かつ有効な暦日であれば `Some(DateOnly)`、それ以外は `None`。
* **エラー条件 / 境界挙動：**
  * `YYYY/MM/DD` のようなスラッシュ区切りや、桁数が足りない表記（例：`"2026-1-1"`）、存在しない日付（例：`"2026-02-29"`）は `None` を返します。
  * `str::parse::<DateOnly>()`（`FromStr`）も内部で同じ処理を呼び出し、失敗時は `Err(())` を返します。
