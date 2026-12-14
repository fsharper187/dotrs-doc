[仕様トップ](../index.md) > [System](./index.md) > TimeOnly ｜ [このクラスのコード例一覧へ](../../examples/System/TimeOnly.md)

# TimeOnly

日付およびタイムゾーンを持たない `00:00:00.000000000` 〜 `23:59:59.999999999` の時刻（ナノ秒精度）を表す値型構造体です。定期バッチの実行時刻・営業時間判定・24 時間周期の経過時間計算、および [`DateOnly`](./DateOnly.md) との組み合わせに使用します。

* **名前空間：** `dotrs::System::TimeOnly`（`dotrs::prelude::TimeOnly` でも再公開）
* **対応する .NET 11 型：** `System.TimeOnly`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **ナノ秒精度の内部表現：** .NET の `TimeOnly` は 100 ナノ秒（1 tick）単位ですが、`dotrs` の `TimeOnly` は午前 0 時からの経過ナノ秒（`0..86_400_000_000_000` の `u64`）を直接保持し、1 ナノ秒精度に対応します。
> * **例外の廃止と `Option` 返却：** `from_hms`, `from_hms_milli`, `from_hms_nano`, `from_nanos_since_midnight`, `try_parse` は範囲外や書式不正時に例外を送出せず `None` を返します（`FromStr` は `Result<TimeOnly, ()>` を返します）。
> * **24 時間折り返し加算の明示化：** .NET の `TimeOnly.Add(TimeSpan, out int wrappedDays)` に相当する機能を [`add_wrapping`](#add_wrapping)（`(TimeOnly, i64)` 返却）と [`add`](#add)（時刻のみ返却）として提供します。また、`saturating_add` により極端に大きな [`TimeSpan`](./TimeSpan.md) に対してもオーバーフローパニックを起こしません。
> * **経過時間メソッドの命名：** .NET の `t1 - t2` 演算子（24 時間折り返し経過時間）に相当する機能は [`elapsed_since`](#elapsed_since) メソッドとして明示的に提供します。

## 実装トレイト

| トレイト | 挙動の概要 |
| :--- | :--- |
| `Copy`, `Clone`, `Debug` | 8 バイトの値型として安価にコピー可能 |
| `Default` | 午前 0 時 `00:00:00`（`TimeOnly::MIDNIGHT`）を返却 |
| `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash` | 午前 0 時からの経過ナノ秒（`0..86_400_000_000_000`）で比較・ハッシュ化 |
| `core::fmt::Display` | ナノ秒が 0 なら `HH:MM:SS`、ミリ秒割り切れ時は `HH:MM:SS.mmm`、それ以外は `HH:MM:SS.nnnnnnnnn` |
| `core::str::FromStr` | `Err = ()` として `TimeOnly::try_parse` を呼び出して解析 |

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `TimeOnly::MIDNIGHT` | `TimeOnly` | 1 日の開始時刻 `00:00:00.000000000`（`nanos = 0`） |
| `TimeOnly::MAX` | `TimeOnly` | 1 日の最大時刻 `23:59:59.999999999`（`nanos = 86_399_999_999_999`） |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_hms` | `new TimeOnly(hour, minute, second)` | `Option<TimeOnly>` | 時・分・秒から検証付きで生成 | [例](../../examples/System/TimeOnly.md#from_hms) |
| `from_hms_milli` | `new TimeOnly(hour, minute, second, millisecond)` | `Option<TimeOnly>` | 時・分・秒・ミリ秒から生成 | [例](../../examples/System/TimeOnly.md#from_hms_milli) |
| `from_hms_nano` | `new TimeOnly(hour, minute, second, millisecond, microsecond)` 拡張 | `Option<TimeOnly>` | 時・分・秒・ナノ秒から生成 | [例](../../examples/System/TimeOnly.md#from_hms_nano) |
| `from_nanos_since_midnight` | `new TimeOnly(long ticks)` 相当（ナノ秒単位） | `Option<TimeOnly>` | 午前 0 時からの経過ナノ秒から生成 | [例](../../examples/System/TimeOnly.md#from_nanos_since_midnight) |
| `nanos_since_midnight` | `TimeOnly.Ticks` 相当（ナノ秒単位） | `u64` | 午前 0 時からの経過ナノ秒を取得 | [例](../../examples/System/TimeOnly.md#nanos_since_midnight) |
| `hour` | `TimeOnly.Hour` | `u8` | 時（`0..=23`）を取得 | [例](../../examples/System/TimeOnly.md#hour) |
| `minute` | `TimeOnly.Minute` | `u8` | 分（`0..=59`）を取得 | [例](../../examples/System/TimeOnly.md#minute) |
| `second` | `TimeOnly.Second` | `u8` | 秒（`0..=59`）を取得 | [例](../../examples/System/TimeOnly.md#second) |
| `millisecond` | `TimeOnly.Millisecond` | `u16` | ミリ秒部分（`0..=999`）を取得 | [例](../../examples/System/TimeOnly.md#millisecond) |
| `nanosecond` | `TimeOnly.Microsecond` / `Nanosecond` 統合 | `u32` | 秒未満のナノ秒部分（`0..=999_999_999`）を取得 | [例](../../examples/System/TimeOnly.md#nanosecond) |
| `add_wrapping` | `TimeOnly.Add(TimeSpan, out int wrappedDays)` | `(TimeOnly, i64)` | `TimeSpan` を加算し折り返し時刻と日またぎ回数を返却 | [例](../../examples/System/TimeOnly.md#add_wrapping) |
| `add` | `TimeOnly.Add(TimeSpan)` | `TimeOnly` | `TimeSpan` を加算し 24 時間折り返し後の時刻を返却 | [例](../../examples/System/TimeOnly.md#add) |
| `elapsed_since` | `TimeOnly - TimeOnly` 演算子 | `TimeSpan` | `earlier` から `self` までの正の折り返し経過時間を算出 | [例](../../examples/System/TimeOnly.md#elapsed_since) |
| `to_iso8601` | `TimeOnly.ToString("O")` 相当 | `String` | ISO 8601 時刻文字列へ変換 | [例](../../examples/System/TimeOnly.md#to_iso8601) |
| `try_parse` | `TimeOnly.TryParse`（ISO 時刻書式） | `Option<TimeOnly>` | `"HH:MM"` / `"HH:MM:SS"` / 小数秒付き時刻をパース | [例](../../examples/System/TimeOnly.md#try_parse) |

## メソッド詳細

### from_hms

[コード例を見る](../../examples/System/TimeOnly.md#from_hms)

```rust
pub const fn from_hms(hour: u8, minute: u8, second: u8) -> Option<Self>
```

時・分・秒（秒未満は `0`）から `TimeOnly` を生成します。

* **引数：**
  * `hour: u8` — 時（`0..=23`）
  * `minute: u8` — 分（`0..=59`）
  * `second: u8` — 秒（`0..=59`）
* **戻り値：** すべての範囲が妥当であれば `Some(TimeOnly)`、範囲外（例：`hour = 24` や `second = 60`）であれば `None`。
* **エラー条件 / 境界挙動：** うるう秒（`60`）や `24:00:00` は受け付けず `None` を返します。

### from_hms_milli

[コード例を見る](../../examples/System/TimeOnly.md#from_hms_milli)

```rust
pub const fn from_hms_milli(hour: u8, minute: u8, second: u8, milli: u16) -> Option<Self>
```

時・分・秒・ミリ秒から `TimeOnly` を生成します。

* **引数：**
  * `hour: u8` — 時（`0..=23`）
  * `minute: u8` — 分（`0..=59`）
  * `second: u8` — 秒（`0..=59`）
  * `milli: u16` — ミリ秒（`0..=999`）
* **戻り値：** すべての範囲が妥当であれば `Some(TimeOnly)`、`milli > 999` または時分秒が範囲外であれば `None`。
* **エラー条件 / 境界挙動：** 範囲外入力に対してパニックせず `None` を返します。

### from_hms_nano

[コード例を見る](../../examples/System/TimeOnly.md#from_hms_nano)

```rust
pub const fn from_hms_nano(hour: u8, minute: u8, second: u8, nano: u32) -> Option<Self>
```

時・分・秒・ナノ秒から `TimeOnly` を生成します。

* **引数：**
  * `hour: u8` — 時（`0..=23`）
  * `minute: u8` — 分（`0..=59`）
  * `second: u8` — 秒（`0..=59`）
  * `nano: u32` — 秒未満のナノ秒（`0..=999_999_999`）
* **戻り値：** すべての範囲が妥当であれば `Some(TimeOnly)`、`nano >= 1_000_000_000` または時分秒が範囲外であれば `None`。
* **エラー条件 / 境界挙動：** 範囲外入力に対してパニックせず `None` を返します。

### from_nanos_since_midnight

[コード例を見る](../../examples/System/TimeOnly.md#from_nanos_since_midnight)

```rust
pub const fn from_nanos_since_midnight(nanos: u64) -> Option<Self>
```

午前 0 時（`00:00:00`）からの経過ナノ秒数から `TimeOnly` を構築します。

* **引数：**
  * `nanos: u64` — 経過ナノ秒（`0..86_400_000_000_000`）
* **戻り値：** 1 日未満（`nanos < 86_400_000_000_000`）であれば `Some(TimeOnly)`、それ以上であれば `None`。
* **エラー条件 / 境界挙動：** `86_400_000_000_000`（ちょうど 24 時間）を指定した場合は `None` を返します。

### nanos_since_midnight

[コード例を見る](../../examples/System/TimeOnly.md#nanos_since_midnight)

```rust
pub const fn nanos_since_midnight(&self) -> u64
```

午前 0 時（`00:00:00`）からの経過ナノ秒数を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 経過ナノ秒数（`0..=86_399_999_999_999`）。
* **エラー条件 / 境界挙動：** 常に 1 日未満の値を返します。

### hour

[コード例を見る](../../examples/System/TimeOnly.md#hour)

```rust
pub const fn hour(&self) -> u8
```

時刻の「時」（`0..=23`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 24 時間制の時（`0..=23`）。
* **エラー条件 / 境界挙動：** 常に `0..=23` の値を返します。

### minute

[コード例を見る](../../examples/System/TimeOnly.md#minute)

```rust
pub const fn minute(&self) -> u8
```

時刻の「分」（`0..=59`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 分（`0..=59`）。
* **エラー条件 / 境界挙動：** 常に `0..=59` の値を返します。

### second

[コード例を見る](../../examples/System/TimeOnly.md#second)

```rust
pub const fn second(&self) -> u8
```

時刻の「秒」（`0..=59`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 秒（`0..=59`）。
* **エラー条件 / 境界挙動：** 常に `0..=59` の値を返します。

### millisecond

[コード例を見る](../../examples/System/TimeOnly.md#millisecond)

```rust
pub const fn millisecond(&self) -> u16
```

秒未満のミリ秒成分（`0..=999`）を返します。マイクロ秒・ナノ秒成分は切り捨てられます。

* **引数：** なし（`&self`）。
* **戻り値：** ミリ秒成分（`0..=999`）。
* **エラー条件 / 境界挙動：** 常に `0..=999` の値を返します。

### nanosecond

[コード例を見る](../../examples/System/TimeOnly.md#nanosecond)

```rust
pub const fn nanosecond(&self) -> u32
```

秒未満のナノ秒成分全体（`0..=999_999_999`）を返します。たとえば `.250` 秒の時刻では `250_000_000` が返ります。

* **引数：** なし（`&self`）。
* **戻り値：** 秒未満のナノ秒（`0..=999_999_999`）。
* **エラー条件 / 境界挙動：** 常に `0..=999_999_999` の値を返します。

### add_wrapping

[コード例を見る](../../examples/System/TimeOnly.md#add_wrapping)

```rust
pub fn add_wrapping(self, delta: TimeSpan) -> (Self, i64)
```

現在の時刻に時間間隔 [`TimeSpan`](./TimeSpan.md) を加算し、24 時間周期で折り返した後の時刻と、日またぎ回数（負数を含む `i64`）のタプルを返します。

* **引数：**
  * `delta: TimeSpan` — 加算する時間間隔（負数で過去方向へ巻き戻し）
* **戻り値：** `(折り返し後の TimeOnly, 日またぎ回数)`。たとえば `23:30:00` に `+1時間` を足すと `(00:30:00, 1)`、`00:30:00` に `-1時間` を足すと `(23:30:00, -1)` になります。
* **エラー条件 / 境界挙動：** 内部演算は `saturating_add` と `div_euclid` / `rem_euclid` を使用し、日またぎ回数は `i64::MIN..=i64::MAX` にクランプされるためパニックしません。

### add

[コード例を見る](../../examples/System/TimeOnly.md#add)

```rust
pub fn add(self, delta: TimeSpan) -> Self
```

現在の時刻に [`TimeSpan`](./TimeSpan.md) を加算し、24 時間周期で折り返した後の時刻のみを返します。内部で [`add_wrapping`](#add_wrapping) の第 1 要素を返します。

* **引数：**
  * `delta: TimeSpan` — 加算する時間間隔（負数で減算）
* **戻り値：** 折り返し後の `TimeOnly`。
* **エラー条件 / 境界挙動：** 日をまたいだ場合でもパニックせず `00:00:00` 〜 `23:59:59.999999999` の範囲内へ折り返します。

### elapsed_since

[コード例を見る](../../examples/System/TimeOnly.md#elapsed_since)

```rust
pub fn elapsed_since(self, earlier: Self) -> TimeSpan
```

基準時刻 `earlier` から `self` までの経過時間を、日またぎ（24 時間折り返し）を考慮した正の [`TimeSpan`](./TimeSpan.md) として返します。

* **引数：**
  * `earlier: TimeOnly` — 開始時刻
* **戻り値：** `self >= earlier` なら `self - earlier`、`self < earlier`（日をまたいで `earlier` の翌日に `self` がある想定）なら `24時間 - earlier + self` の時間間隔。
* **エラー条件 / 境界挙動：** 同じ時刻同士を渡した場合は `TimeSpan::ZERO` を返します。戻り値は常に `0` 以上 `24 時間` 未満になります。

### to_iso8601

[コード例を見る](../../examples/System/TimeOnly.md#to_iso8601)

```rust
pub fn to_iso8601(&self) -> String
```

時刻を ISO 8601 時刻文字列に変換します（`Display` 実装と同一形式です）。

* **引数：** なし（`&self`）。
* **戻り値：** `nanosecond() == 0` なら `"HH:MM:SS"`、ミリ秒で割り切れる場合は `"HH:MM:SS.mmm"`（小数 3 桁）、それ以外は `"HH:MM:SS.nnnnnnnnn"`（小数 9 桁）。
* **エラー条件 / 境界挙動：** 例外・パニックは発生しません。

### try_parse

[コード例を見る](../../examples/System/TimeOnly.md#try_parse)

```rust
pub fn try_parse(text: &str) -> Option<Self>
```

ISO 8601 系の時刻文字列をパースして `TimeOnly` を返します。前後の空白は `trim()` で除去されます。

* **受理される書式：**
  * `"HH:MM"`（5 文字。秒・ナノ秒は `0` として扱われます）
  * `"HH:MM:SS"`（8 文字。ナノ秒は `0` として扱われます）
  * `"HH:MM:SS.f..."`（小数点以下 1〜9 桁の ASCII 数字。たとえば `.5` は 500 ミリ秒、`.123456789` は 123,456,789 ナノ秒として解析されます）
* **引数：**
  * `text: &str` — 解析対象の時刻文字列
* **戻り値：** 妥当な書式かつ有効な時刻であれば `Some(TimeOnly)`、不正な書式や範囲外の値であれば `None`。
* **エラー条件 / 境界挙動：**
  * 小数点が末尾にあるだけの `"12:00:00."` や、小数部 10 桁以上、1 桁の時分秒（例：`"9:05"`）、午前/午後表記（`"09:05 AM"`）は `None` となります。
  * `str::parse::<TimeOnly>()`（`FromStr`）も内部で同じ処理を呼び出し、失敗時は `Err(())` を返します。
