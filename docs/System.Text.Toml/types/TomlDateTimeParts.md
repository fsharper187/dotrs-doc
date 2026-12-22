[仕様トップ](../../index.md) > [System.Text.Toml](../index.md) > TomlDateTimeParts ｜ [この型のコード例一覧へ](../../../examples/System.Text.Toml/types/TomlDateTimeParts.md)

# TomlDate / TomlTime / TomlOffset

[`TomlDateTime`](../TomlDateTime.md) を構成する暦日（`TomlDate`）・時刻（`TomlTime`）・RFC 3339 UTC オフセット（`TomlOffset`）の 3 つの補助値型です。

* **名前空間：** `dotrs::System::Text::Toml::{TomlDate, TomlTime, TomlOffset}`（`dotrs::prelude` には含まれないため明示的にインポートします）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。`TomlDate` は [`DateOnly`](../../System/DateOnly.md)、`TomlTime` は [`TimeOnly`](../../System/TimeOnly.md)、`TomlOffset` は [`OffsetDateTime`](../../System/OffsetDateTime.md) のオフセット成分に相当）
* **必要な Cargo Feature：** `toml`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・境界設計**
> * **公開フィールドによる直接構築と検証付きコンストラクタ：** `TomlDate` と `TomlTime` は全フィールドが `pub` の軽量値型です。外部入力から構築する場合は実カレンダー・範囲検証を行う [`TomlDate::create`](#tomldate_create) / [`TomlTime::create`](#tomltime_create) を使用してください。
> * **年 `0000` と `u16` 範囲の扱い：** `TomlDate::create` はグレゴリオ暦規則で月と月末日（28〜31）のみを検証し、`year` 自体は `u16` 全値を受理します（`0` は 400 の倍数のため閏年扱い）。一方、[`TomlDate::to_date_only`](#tomldate_to_date_only) は `DateOnly` の制約に合わせて `1..=9999` のみを受理し、範囲外は `TomlErrorKind::ValueOutOfRange` を返します。
> * **閏秒 `:60` の保持と丸め変換：** `TomlTime` は `LeapSecondPolicy::Allow` 指定時に `second == 60` を保持できます。厳密変換 [`TomlTime::to_time_only`](#tomltime_to_time_only) は `:60` で `ValueOutOfRange` を返し、[`TomlTime::to_time_only_clamped_leap`](#tomltime_to_time_only_clamped_leap) は `:59` へ安全に丸めます。
> * **`TomlOffset::Z` と `Custom { minutes: 0 }` の区別：** [`TomlOffset::create`](#tomloffset_create) は `(false, 0, 0)` や `(true, 0, 0)` に対しても `TomlOffset::Z` ではなく `TomlOffset::Custom { minutes: 0 }` を返します。導出された `PartialEq` では `Z` と `Custom { minutes: 0 }` は等しくない（`Display` も `"Z"` と `"+00:00"` で異なる）ため、数値的なオフセット比較には [`TomlOffset::total_minutes`](#tomloffset_total_minutes) を使用してください。

---

## 定義

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct TomlDate {
    pub year: u16,
    pub month: u8,
    pub day: u8,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct TomlTime {
    pub hour: u8,
    pub minute: u8,
    pub second: u8,
    pub nanosecond: u32,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum TomlOffset {
    Z,
    Custom { minutes: i16 },
}
```

---

## フィールド・バリアント一覧

### `TomlDate` フィールド（3 件）

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `year` | `u16` | 西暦年（RFC 3339 文字列パースでは `0000..=9999`、`to_date_only` では `1..=9999` が必須） |
| `month` | `u8` | 月（`1..=12`） |
| `day` | `u8` | 日（対象年月の末日までの `1..=28` / `29` / `30` / `31`） |

### `TomlTime` フィールド（4 件）

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `hour` | `u8` | 時（`0..=23`） |
| `minute` | `u8` | 分（`0..=59`） |
| `second` | `u8` | 秒（`0..=59`、閏秒保持時は `60`） |
| `nanosecond` | `u32` | 秒未満のナノ秒（`0..=999_999_999`） |

### `TomlOffset` バリアント（2 件）

| バリアント | 保持値 | 説明 |
| :--- | :--- | :--- |
| `Z` | なし | UTC（`Z` / `z`）。`total_minutes()` は `0`、`Display` は `"Z"` |
| `Custom` | `{ minutes: i16 }` | 固定オフセット `±HH:MM`（分単位 `-1439..=1439`）。`Display` は `minutes < 0` なら `"-HH:MM"`、それ以外は `"+HH:MM"` |

---

## トレイト実装一覧

### `TomlDate`

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 軽量値型としてコピー・複製・デバッグ出力します |
| `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash` | `year`, `month`, `day` の定義順（辞書順）で比較・順序付け・ハッシュ化します |
| `core::fmt::Display` | `"{:04}-{:02}-{:02}"` 形式でゼロ埋め出力します（例：`2026-12-21`） |

### `TomlTime`

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 軽量値型としてコピー・複製・デバッグ出力します |
| `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash` | `hour`, `minute`, `second`, `nanosecond` の定義順で比較・順序付け・ハッシュ化します |
| `core::fmt::Display` | `"{:02}:{:02}:{:02}"` 形式で出力し、`nanosecond != 0` の場合のみ末尾ゼロを除いた最小 1 桁〜最大 9 桁の `.frac` を付加します |

### `TomlOffset`

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 軽量値型としてコピー・複製・デバッグ出力します |
| `PartialEq`, `Eq`, `Hash` | バリアントおよび `minutes` 値の構造的一致で比較・ハッシュ化します（`Z != Custom { minutes: 0 }`） |
| `core::fmt::Display` | `Z` は `"Z"`、`Custom { minutes }` は `"{sign}{hh:02}:{mm:02}"` 形式で出力します |

> 3 型とも `Default` は実装していません。`TomlOffset` は `PartialOrd`・`Ord` も実装していません（オフセットの大小比較が必要な場合は [`total_minutes`](#tomloffset_total_minutes) の戻り値 `i16` を比較してください）。

---

## メソッド一覧（全 7 件）

| 型 | メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TomlDate` | `create` | `new DateOnly(y, m, d)` 相当 | `TomlResult<Self>` | 実カレンダー検証を行って `TomlDate` を生成する | [例](../../../examples/System.Text.Toml/types/TomlDateTimeParts.md#tomldate_create) |
| `TomlDate` | `to_date_only` | 独自拡張 | `TomlResult<DateOnly>` | [`DateOnly`](../../System/DateOnly.md) へ変換する | [例](../../../examples/System.Text.Toml/types/TomlDateTimeParts.md#tomldate_to_date_only) |
| `TomlTime` | `create` | `new TimeOnly(...)` 相当 | `TomlResult<Self>` | 時刻範囲と閏秒方針を検証して `TomlTime` を生成する | [例](../../../examples/System.Text.Toml/types/TomlDateTimeParts.md#tomltime_create) |
| `TomlTime` | `to_time_only` | 独自拡張 | `TomlResult<TimeOnly>` | [`TimeOnly`](../../System/TimeOnly.md) へ厳密変換する（`:60` はエラー） | [例](../../../examples/System.Text.Toml/types/TomlDateTimeParts.md#tomltime_to_time_only) |
| `TomlTime` | `to_time_only_clamped_leap` | 独自拡張 | `TomlResult<TimeOnly>` | 閏秒 `:60` を `:59` へ丸めて `TimeOnly` へ変換する | [例](../../../examples/System.Text.Toml/types/TomlDateTimeParts.md#tomltime_to_time_only_clamped_leap) |
| `TomlOffset` | `total_minutes` | `DateTimeOffset.TotalOffsetMinutes` 相当 | `i16` | オフセットを分単位で返す（`const fn`） | [例](../../../examples/System.Text.Toml/types/TomlDateTimeParts.md#tomloffset_total_minutes) |
| `TomlOffset` | `create` | 独自拡張 | `TomlResult<Self>` | 符号・時・分から `TomlOffset::Custom` を生成する | [例](../../../examples/System.Text.Toml/types/TomlDateTimeParts.md#tomloffset_create) |

---

## メソッド詳細

### tomldate_create

[コード例を見る](../../../examples/System.Text.Toml/types/TomlDateTimeParts.md#tomldate_create)

```rust
// impl TomlDate
pub fn create(year: u16, month: u8, day: u8) -> TomlResult<Self>
```

グレゴリオ暦（4 年周期・100 年例外・400 年周期）の閏年判定を含めた実カレンダー検証を行って `TomlDate` を生成します。

* **引数：**
  * `year: u16` — 西暦年（`u16` 全値が渡り得ます。`year == 0` は 400 の倍数のため 2 月は 29 日まで）
  * `month: u8` — 月（`1..=12`）
  * `day: u8` — 日（対象年月の末日までの `1..=max_day`）
* **戻り値：** 有効な暦日であれば `Ok(TomlDate)`、無効であれば `Err(TomlError)`。
* **エラー条件 / 境界挙動：** `month == 0`、`month > 12`、`day == 0`、または月末日超過（例：`1900-02-29`、`2026-02-29`、`2026-04-31`）の場合に `TomlErrorKind::InvalidDateTime` を返します。

### tomldate_to_date_only

[コード例を見る](../../../examples/System.Text.Toml/types/TomlDateTimeParts.md#tomldate_to_date_only)

```rust
// impl TomlDate
pub fn to_date_only(self) -> TomlResult<DateOnly>
```

[`dotrs::System::DateOnly`](../../System/DateOnly.md) へ変換します。

* **引数：** なし（`self`、`Copy`）
* **戻り値：** 変換成功時は `Ok(DateOnly)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** `self.year == 0` または `self.year > 9999` の場合は `TomlErrorKind::ValueOutOfRange`、公開フィールドを直接変更して不正な月日になっている場合は `TomlErrorKind::InvalidDateTime` を返します。

### tomltime_create

[コード例を見る](../../../examples/System.Text.Toml/types/TomlDateTimeParts.md#tomltime_create)

```rust
// impl TomlTime
pub fn create(
    hour: u8,
    minute: u8,
    second: u8,
    nanosecond: u32,
    leap_policy: LeapSecondPolicy,
) -> TomlResult<Self>
```

時刻範囲と閏秒ポリシーを検証して `TomlTime` を生成します。

* **引数：**
  * `hour: u8` — 時（`0..=23`）
  * `minute: u8` — 分（`0..=59`）
  * `second: u8` — 秒（`0..=59`、または `leap_policy` に応じて `60`）
  * `nanosecond: u32` — 秒未満のナノ秒（`0..=999_999_999`）
  * `leap_policy: LeapSecondPolicy` — `second == 60` 時の処理方針（`Allow`：保持、`ClampTo59`：`59` 秒へ丸め、`Reject`：エラー）
* **戻り値：** 妥当な時刻であれば `Ok(TomlTime)`、範囲外または拒否された閏秒であれば `Err(TomlError)`。
* **エラー条件 / 境界挙動：** `hour > 23`、`minute > 59`、`second > 60`、`nanosecond >= 1_000_000_000`、および `LeapSecondPolicy::Reject` 時の `second == 60` はすべて `TomlErrorKind::InvalidDateTime` を返します。

### tomltime_to_time_only

[コード例を見る](../../../examples/System.Text.Toml/types/TomlDateTimeParts.md#tomltime_to_time_only)

```rust
// impl TomlTime
pub fn to_time_only(self) -> TomlResult<TimeOnly>
```

[`dotrs::System::TimeOnly`](../../System/TimeOnly.md) へ厳密変換します。

* **引数：** なし（`self`、`Copy`）
* **戻り値：** 変換成功時は `Ok(TimeOnly)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** `self.second == 60`（閏秒）の場合は `TomlErrorKind::ValueOutOfRange` を返します。公開フィールド経由で時・分・秒・ナノ秒が範囲外となっている場合は `TomlErrorKind::InvalidDateTime` を返します。

### tomltime_to_time_only_clamped_leap

[コード例を見る](../../../examples/System.Text.Toml/types/TomlDateTimeParts.md#tomltime_to_time_only_clamped_leap)

```rust
// impl TomlTime
pub fn to_time_only_clamped_leap(self) -> TomlResult<TimeOnly>
```

閏秒 `:60` を `59` 秒へ安全に丸めて [`dotrs::System::TimeOnly`](../../System/TimeOnly.md) へ変換します。

* **引数：** なし（`self`、`Copy`）
* **戻り値：** 変換成功時は `Ok(TimeOnly)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** `self.second == 60` を `59` に丸めて変換します。時・分・秒（丸め後）・ナノ秒が範囲外の場合は `TomlErrorKind::InvalidDateTime` を返します。

### tomloffset_total_minutes

[コード例を見る](../../../examples/System.Text.Toml/types/TomlDateTimeParts.md#tomloffset_total_minutes)

```rust
// impl TomlOffset
pub const fn total_minutes(self) -> i16
```

UTC オフセットを符号付きの分単位（`-1439..=1439`）で返します。

* **引数：** なし（`self`、`Copy`）
* **戻り値：** `TomlOffset::Z` の場合は `0`、`TomlOffset::Custom { minutes }` の場合は `minutes`（例：`+09:00` なら `540`、`-07:00` なら `-420`）。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。

### tomloffset_create

[コード例を見る](../../../examples/System.Text.Toml/types/TomlDateTimeParts.md#tomloffset_create)

```rust
// impl TomlOffset
pub fn create(negative: bool, hours: u8, mins: u8) -> TomlResult<Self>
```

符号・時・分から範囲検証付きで `TomlOffset::Custom` を生成します。

* **引数：**
  * `negative: bool` — 負オフセット（`-HH:MM`）であれば `true`、正オフセット（`+HH:MM`）であれば `false`
  * `hours: u8` — 時（`0..=23`）
  * `mins: u8` — 分（`0..=59`）
* **戻り値：** 有効であれば `Ok(TomlOffset::Custom { minutes })`（`-1439..=1439`）、範囲外であれば `Err(TomlError)`。
* **エラー条件 / 境界挙動：** `hours > 23` または `mins > 59`（例：`+24:00`、`-05:60`）は `TomlErrorKind::InvalidDateTime` を返します。`(false, 0, 0)` および `(true, 0, 0)` はどちらも `TomlOffset::Custom { minutes: 0 }` を返します（`TomlOffset::Z` にはなりません）。
