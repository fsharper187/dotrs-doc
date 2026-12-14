[仕様トップ](../index.md) > [System](./index.md) > TimeSpan ｜ [このクラスのコード例一覧へ](../../examples/System/TimeSpan.md)

# TimeSpan

符号付きナノ秒精度（内部表現 `i128`）で時間間隔を表す値型です。日時型（[`UtcDateTime`](./UtcDateTime.md)・[`JstDateTime`](./JstDateTime.md)・[`OffsetDateTime`](./OffsetDateTime.md)・[`TimeOnly`](./TimeOnly.md)）との加減算や、時刻差分の表現に使用します。

* **名前空間：** `dotrs::System::TimeSpan`（`dotrs::prelude::TimeSpan` でも再公開）
* **対応する .NET 11 型：** `System.TimeSpan`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **内部精度の違い：** `.NET 11` の `TimeSpan` は 100 ナノ秒単位の `Ticks`（`Int64`）ですが、`dotrs` では **1 ナノ秒単位の符号付き 128 ビット整数（`i128`）** を採用しています。そのため `microseconds` / `nanoseconds` 要素や `from_nanos` / `total_nanos` でナノ秒精度をそのまま扱えます。
> * **オーバーフロー時の例外廃止：** 加減算（`+`, `+=`, `-`, `-=`）、単項マイナス（`-`）、`abs()` はすべて飽和演算（`saturating_*`）で動作し、`OverflowException` に相当するパニックを発生させません。
> * **文字列パースの拡張と `Option` 返却：** `try_parse` は失敗時に例外を投げず `Option<Self>` を返し、`FromStr`（`.parse()`）は `Result<Self, ()>` を返します。また、コロン区切り表記（`"[D.]HH:MM[:SS[.fffffffff]]"`）に加えて、`"10s"`・`"500ms"`・`"100µs"`・`"2h"`・`"1.5d"` のような単位付き表記も受理します。
> * **`core::time::Duration` との相互変換：** Rust 標準の非負 `core::time::Duration` へ変換する `to_duration`（負値または `secs > u64::MAX` の場合は `None`）および `From<Duration>` を備えています。

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `TimeSpan::ZERO` | `Self` | ゼロ時間の間隔（`0` ナノ秒）。`Default::default()` と同一です |

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Copy`, `Clone`, `Debug` | ナノ秒値のコピー・複製・デバッグ出力 |
| `Default` | `TimeSpan::ZERO` を返します |
| `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash` | 内部のナノ秒値 `i128` による等価判定・全順序比較・ハッシュ計算 |
| `Add<TimeSpan>`, `AddAssign<TimeSpan>` | 飽和加算（`saturating_add`）により時間間隔を加算します |
| `Sub<TimeSpan>`, `SubAssign<TimeSpan>` | 飽和減算（`saturating_sub`）により時間間隔を減算します |
| `Neg` | 符号を反転します（`saturating_neg` により `i128::MIN` は `i128::MAX` へ飽和） |
| `From<core::time::Duration>` | 非負の `Duration` をナノ秒精度の `TimeSpan` へ変換します |
| `core::str::FromStr` (`Err = ()`) | `try_parse` と同じ規則でパースし、失敗時は `Err(())` を返します |
| `core::fmt::Display` | 日数が 1 以上なら `"{sign}{days}.{hours:02}:{mins:02}:{secs:02}.{millis:03}"`、0 なら `"{sign}{hours:02}:{mins:02}:{secs:02}.{millis:03}"` 形式で出力します（ミリ秒未満は切り捨て） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_nanos` | `TimeSpan.FromTicks` 相当 | `Self` | ナノ秒数から生成 | [例](../../examples/System/TimeSpan.md#from_nanos) |
| `from_micros` | `TimeSpan.FromMicroseconds` | `Self` | マイクロ秒数から生成 | [例](../../examples/System/TimeSpan.md#from_micros) |
| `from_millis` | `TimeSpan.FromMilliseconds` | `Self` | ミリ秒数から生成 | [例](../../examples/System/TimeSpan.md#from_millis) |
| `from_secs` | `TimeSpan.FromSeconds` | `Self` | 秒数から生成 | [例](../../examples/System/TimeSpan.md#from_secs) |
| `from_minutes` | `TimeSpan.FromMinutes` | `Self` | 分数から生成 | [例](../../examples/System/TimeSpan.md#from_minutes) |
| `from_hours` | `TimeSpan.FromHours` | `Self` | 時間数から生成 | [例](../../examples/System/TimeSpan.md#from_hours) |
| `from_days` | `TimeSpan.FromDays` | `Self` | 日数から生成 | [例](../../examples/System/TimeSpan.md#from_days) |
| `total_nanos` | `TimeSpan.Ticks` 相当 | `i128` | 合計ナノ秒数を取得 | [例](../../examples/System/TimeSpan.md#total_nanos) |
| `total_micros` | `TimeSpan.TotalMicroseconds`（整数版） | `i64` | 合計マイクロ秒数（0 方向切り捨て）を取得 | [例](../../examples/System/TimeSpan.md#total_micros) |
| `total_millis` | `TimeSpan.TotalMilliseconds`（整数版） | `i64` | 合計ミリ秒数（0 方向切り捨て）を取得 | [例](../../examples/System/TimeSpan.md#total_millis) |
| `total_secs` | `TimeSpan.TotalSeconds`（整数版） | `i64` | 合計秒数（0 方向切り捨て）を取得 | [例](../../examples/System/TimeSpan.md#total_secs) |
| `total_secs_f64` | `TimeSpan.TotalSeconds` | `f64` | 小数を含む合計秒数を取得 | [例](../../examples/System/TimeSpan.md#total_secs_f64) |
| `total_minutes_f64` | `TimeSpan.TotalMinutes` | `f64` | 小数を含む合計分数を取得 | [例](../../examples/System/TimeSpan.md#total_minutes_f64) |
| `total_hours_f64` | `TimeSpan.TotalHours` | `f64` | 小数を含む合計時間数を取得 | [例](../../examples/System/TimeSpan.md#total_hours_f64) |
| `total_days_f64` | `TimeSpan.TotalDays` | `f64` | 小数を含む合計日数を取得 | [例](../../examples/System/TimeSpan.md#total_days_f64) |
| `days` | `TimeSpan.Days` | `i64` | 日要素を取得 | [例](../../examples/System/TimeSpan.md#days) |
| `hours` | `TimeSpan.Hours` | `i32` | 時要素（`-23..=23`）を取得 | [例](../../examples/System/TimeSpan.md#hours) |
| `minutes` | `TimeSpan.Minutes` | `i32` | 分要素（`-59..=59`）を取得 | [例](../../examples/System/TimeSpan.md#minutes) |
| `seconds` | `TimeSpan.Seconds` | `i32` | 秒要素（`-59..=59`）を取得 | [例](../../examples/System/TimeSpan.md#seconds) |
| `milliseconds` | `TimeSpan.Milliseconds` | `i32` | ミリ秒要素（`-999..=999`）を取得 | [例](../../examples/System/TimeSpan.md#milliseconds) |
| `microseconds` | `TimeSpan.Microseconds` | `i32` | マイクロ秒要素（`-999..=999`）を取得 | [例](../../examples/System/TimeSpan.md#microseconds) |
| `nanoseconds` | `TimeSpan.Nanoseconds` | `i32` | ナノ秒要素（`-999..=999`）を取得 | [例](../../examples/System/TimeSpan.md#nanoseconds) |
| `is_negative` | なし（dotrs 拡張） | `bool` | 負の時間間隔かどうかを判定 | [例](../../examples/System/TimeSpan.md#is_negative) |
| `abs` | `TimeSpan.Duration()` | `Self` | 絶対値の時間間隔を取得 | [例](../../examples/System/TimeSpan.md#abs) |
| `to_duration` | なし（Rust 連携） | `Option<Duration>` | 非負範囲で `core::time::Duration` へ変換 | [例](../../examples/System/TimeSpan.md#to_duration) |
| `try_parse` | `TimeSpan.TryParse` | `Option<Self>` | 文字列から時間間隔を解析 | [例](../../examples/System/TimeSpan.md#try_parse) |

## メソッド詳細

### from_nanos

[コード例を見る](../../examples/System/TimeSpan.md#from_nanos)

```rust
pub const fn from_nanos(nanos: i128) -> Self
```

指定されたナノ秒数から `TimeSpan` を生成します。

* **引数：** `nanos` — 時間間隔を表すナノ秒数（負の値も指定可能）。
* **戻り値：** 生成された `TimeSpan`。
* **境界挙動：** `i128` 全域をそのまま保持するため、生成時のオーバーフローは発生しません。

---

### from_micros

[コード例を見る](../../examples/System/TimeSpan.md#from_micros)

```rust
pub const fn from_micros(micros: i64) -> Self
```

指定されたマイクロ秒数（`1_000` ナノ秒単位）から `TimeSpan` を生成します。

* **引数：** `micros` — マイクロ秒数。
* **戻り値：** `micros * 1_000` ナノ秒を表す `TimeSpan`。
* **境界挙動：** 計算は `i128` へ拡張して行われるため、`i64::MIN`〜`i64::MAX` の全範囲でオーバーフローしません。

---

### from_millis

[コード例を見る](../../examples/System/TimeSpan.md#from_millis)

```rust
pub const fn from_millis(millis: i64) -> Self
```

指定されたミリ秒数（`1_000_000` ナノ秒単位）から `TimeSpan` を生成します。

* **引数：** `millis` — ミリ秒数。
* **戻り値：** `millis * 1_000_000` ナノ秒を表す `TimeSpan`。
* **境界挙動：** `i128` へ拡張して乗算するため、`i64` の全範囲でオーバーフローしません。

---

### from_secs

[コード例を見る](../../examples/System/TimeSpan.md#from_secs)

```rust
pub const fn from_secs(secs: i64) -> Self
```

指定された秒数（`1_000_000_000` ナノ秒単位）から `TimeSpan` を生成します。

* **引数：** `secs` — 秒数。
* **戻り値：** `secs * 1_000_000_000` ナノ秒を表す `TimeSpan`。
* **境界挙動：** `i128` へ拡張して乗算するため、`i64` の全範囲でオーバーフローしません。

---

### from_minutes

[コード例を見る](../../examples/System/TimeSpan.md#from_minutes)

```rust
pub const fn from_minutes(minutes: i64) -> Self
```

指定された分数（`60_000_000_000` ナノ秒単位）から `TimeSpan` を生成します。

* **引数：** `minutes` — 分数。
* **戻り値：** `minutes * 60_000_000_000` ナノ秒を表す `TimeSpan`。
* **境界挙動：** `i128` へ拡張して乗算するため、`i64` の全範囲でオーバーフローしません。

---

### from_hours

[コード例を見る](../../examples/System/TimeSpan.md#from_hours)

```rust
pub const fn from_hours(hours: i64) -> Self
```

指定された時間数（`3_600_000_000_000` ナノ秒単位）から `TimeSpan` を生成します。

* **引数：** `hours` — 時間数。
* **戻り値：** `hours * 3_600_000_000_000` ナノ秒を表す `TimeSpan`。
* **境界挙動：** `i128` へ拡張して乗算するため、`i64` の全範囲でオーバーフローしません。

---

### from_days

[コード例を見る](../../examples/System/TimeSpan.md#from_days)

```rust
pub const fn from_days(days: i64) -> Self
```

指定された日数（1 日 = 24 時間 = `86_400_000_000_000` ナノ秒単位）から `TimeSpan` を生成します。

* **引数：** `days` — 日数。
* **戻り値：** `days * 86_400_000_000_000` ナノ秒を表す `TimeSpan`。
* **境界挙動：** `i128` へ拡張して乗算するため、`i64` の全範囲でオーバーフローしません。

---

### total_nanos

[コード例を見る](../../examples/System/TimeSpan.md#total_nanos)

```rust
pub const fn total_nanos(&self) -> i128
```

この時間間隔の合計ナノ秒数を `i128` で返します。

* **引数：** なし（`&self`）。
* **戻り値：** 符号付き合計ナノ秒数。

---

### total_micros

[コード例を見る](../../examples/System/TimeSpan.md#total_micros)

```rust
pub const fn total_micros(&self) -> i64
```

この時間間隔の合計マイクロ秒数（0 方向への整数除算）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `(self.total_nanos() / 1_000) as i64`。
* **境界挙動：** マイクロ秒換算で `i64` の範囲を超える極端に大きい値を保持している場合は `as i64` によるビット切り詰めが発生します。

---

### total_millis

[コード例を見る](../../examples/System/TimeSpan.md#total_millis)

```rust
pub const fn total_millis(&self) -> i64
```

この時間間隔の合計ミリ秒数（0 方向への整数除算）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `(self.total_nanos() / 1_000_000) as i64`。
* **境界挙動：** ミリ秒換算で `i64` の範囲を超える値を保持している場合は `as i64` によるビット切り詰めが発生します。

---

### total_secs

[コード例を見る](../../examples/System/TimeSpan.md#total_secs)

```rust
pub const fn total_secs(&self) -> i64
```

この時間間隔の合計秒数（0 方向への整数除算）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `(self.total_nanos() / 1_000_000_000) as i64`。
* **境界挙動：** 秒換算で `i64` の範囲を超える値を保持している場合は `as i64` によるビット切り詰めが発生します。

---

### total_secs_f64

[コード例を見る](../../examples/System/TimeSpan.md#total_secs_f64)

```rust
pub fn total_secs_f64(&self) -> f64
```

この時間間隔を小数部も含めた合計秒数（`f64`）として返します。

* **引数：** なし（`&self`）。
* **戻り値：** 整数秒部と端数ナノ秒部（`/ 1_000_000_000.0`）を加算した `f64` 値。

---

### total_minutes_f64

[コード例を見る](../../examples/System/TimeSpan.md#total_minutes_f64)

```rust
pub fn total_minutes_f64(&self) -> f64
```

この時間間隔を小数部も含めた合計分数（`f64`）として返します。

* **引数：** なし（`&self`）。
* **戻り値：** 整数分部と端数ナノ秒部（`/ 60_000_000_000.0`）を加算した `f64` 値。

---

### total_hours_f64

[コード例を見る](../../examples/System/TimeSpan.md#total_hours_f64)

```rust
pub fn total_hours_f64(&self) -> f64
```

この時間間隔を小数部も含めた合計時間数（`f64`）として返します。

* **引数：** なし（`&self`）。
* **戻り値：** 整数時間部と端数ナノ秒部（`/ 3_600_000_000_000.0`）を加算した `f64` 値。

---

### total_days_f64

[コード例を見る](../../examples/System/TimeSpan.md#total_days_f64)

```rust
pub fn total_days_f64(&self) -> f64
```

この時間間隔を小数部も含めた合計日数（`f64`）として返します。

* **引数：** なし（`&self`）。
* **戻り値：** 整数日部と端数ナノ秒部（`/ 86_400_000_000_000.0`）を加算した `f64` 値。

---

### days

[コード例を見る](../../examples/System/TimeSpan.md#days)

```rust
pub const fn days(&self) -> i64
```

この時間間隔を「日・時・分・秒・ミリ秒・マイクロ秒・ナノ秒」へ分解したときの日要素を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 整数日数（負の時間間隔では負の値）。

---

### hours

[コード例を見る](../../examples/System/TimeSpan.md#hours)

```rust
pub const fn hours(&self) -> i32
```

この時間間隔の日未満における「時」要素を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `-23..=23` の範囲の整数（負の時間間隔では 0 または負の値）。

---

### minutes

[コード例を見る](../../examples/System/TimeSpan.md#minutes)

```rust
pub const fn minutes(&self) -> i32
```

この時間間隔の「分」要素を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `-59..=59` の範囲の整数（負の時間間隔では 0 または負の値）。

---

### seconds

[コード例を見る](../../examples/System/TimeSpan.md#seconds)

```rust
pub const fn seconds(&self) -> i32
```

この時間間隔の「秒」要素を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `-59..=59` の範囲の整数（負の時間間隔では 0 または負の値）。

---

### milliseconds

[コード例を見る](../../examples/System/TimeSpan.md#milliseconds)

```rust
pub const fn milliseconds(&self) -> i32
```

この時間間隔の「ミリ秒」要素を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `-999..=999` の範囲の整数（負の時間間隔では 0 または負の値）。

---

### microseconds

[コード例を見る](../../examples/System/TimeSpan.md#microseconds)

```rust
pub const fn microseconds(&self) -> i32
```

この時間間隔の「マイクロ秒」要素（ミリ秒未満の部分）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `-999..=999` の範囲の整数（負の時間間隔では 0 または負の値）。

---

### nanoseconds

[コード例を見る](../../examples/System/TimeSpan.md#nanoseconds)

```rust
pub const fn nanoseconds(&self) -> i32
```

この時間間隔の「ナノ秒」要素（マイクロ秒未満の部分）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `-999..=999` の範囲の整数（負の時間間隔では 0 または負の値）。

---

### is_negative

[コード例を見る](../../examples/System/TimeSpan.md#is_negative)

```rust
pub const fn is_negative(&self) -> bool
```

時間間隔が負（`0` ナノ秒未満）であるかどうかを返します。

* **引数：** なし（`&self`）。
* **戻り値：** `total_nanos() < 0` なら `true`、`0` 以上なら `false`。

---

### abs

[コード例を見る](../../examples/System/TimeSpan.md#abs)

```rust
pub const fn abs(&self) -> Self
```

時間間隔の絶対値を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 非負の `TimeSpan`。
* **境界挙動：** 内部で `saturating_abs()` を使用するため、`i128::MIN` の場合はパニックせず `i128::MAX` ナノ秒へ飽和します。

---

### to_duration

[コード例を見る](../../examples/System/TimeSpan.md#to_duration)

```rust
pub const fn to_duration(&self) -> Option<Duration>
```

時間間隔が非負かつ `core::time::Duration` の表現範囲内に収まる場合に変換して返します。

* **引数：** なし（`&self`）。
* **戻り値：** 変換可能な場合は `Some(Duration)`。
* **エラー条件 / 境界挙動：** 負の値（`is_negative() == true`）または秒部が `u64::MAX` を超える場合は `None` を返します。

---

### try_parse

[コード例を見る](../../examples/System/TimeSpan.md#try_parse)

```rust
pub fn try_parse(text: &str) -> Option<Self>
```

コロン区切り形式または単位付き数値形式の文字列をパースして `TimeSpan` を生成します。

* **引数：** `text` — パース対象の文字列（前後の空白はトリムされます）。
  * **コロン区切り形式：** `"[+|-][D.]HH:MM[:SS[.fffffffff]]"`（例: `"01:30:00"`, `"-1.02:03:04.500"`, `"00:00:01.002003004"`）。`HH` は `0..=23`（2 桁以内）、`MM` と `SS` は `0..=59`（2 桁以内）、小数部は 1〜9 桁の数字を受け付けます。
  * **単位付き形式：** `"[+|-]<数値>[ <単位>]"`。利用可能な単位は `"ns"`, `"us"`, `"µs"`, `"μs"`, `"ms"`, `"s"`, `"m"`, `"h"`, `"d"` です。小数点を含む場合、小数部は 1〜9 桁のみ許可され、`"ns"` に小数を付ける形式（例: `"1.5ns"`）は無効です。
* **戻り値：** パースに成功した場合は `Some(TimeSpan)`。
* **エラー条件 / 境界挙動：** 空文字列、符号のみ、単位なし数値（例: `"10"`）、範囲外の時・分・秒、非対応単位、または `i128` 演算のオーバーフロー時は `None` を返します。
