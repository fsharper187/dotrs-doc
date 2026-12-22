[仕様トップ](../index.md) > [System.Text.Toml](./index.md) > TomlDateTime ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Toml/TomlDateTime.md)

# TomlDateTime

RFC 3339 および TOML 仕様が定める 4 種類の日時値（オフセット付き日時・ローカル日時・ローカル日付・ローカル時刻）を表現する列挙型です。[`TomlDate`](./types/TomlDateTimeParts.md)・[`TomlTime`](./types/TomlDateTimeParts.md)・[`TomlOffset`](./types/TomlDateTimeParts.md) を構成要素として保持し、`dotrs::System` の日時型 5 種との双方向変換に対応します。

* **名前空間：** `dotrs::System::Text::Toml::TomlDateTime`（`dotrs::prelude` には含まれないため `use dotrs::System::Text::Toml::TomlDateTime;` 等で明示的にインポートします）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。`.NET` では `DateTimeOffset`・`DateTime`・`DateOnly`・`TimeOnly` に分散）
* **必要な Cargo Feature：** `toml`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・設計方針**
> * **4 種の日時を単一列挙型で厳密区別：** TOML 仕様の Offset Date-Time / Local Date-Time / Local Date / Local Time を 4 バリアントで型レベルに区別します。オフセットを持たない `LocalDateTime` へ暗黙にローカルタイムゾーンや UTC を仮定する変換は提供しません。
> * **閏秒 `:60` の保持と丸め変換の分離：** RFC 3339 に準拠して `LeapSecondPolicy::Allow`（既定）時は秒 `60` をそのまま保持できます。`dotrs::System` の日時型は閏秒 `:60` を表現できないため、厳密変換（`to_*`）は `TomlErrorKind::ValueOutOfRange` を返し、明示的な丸め変換（`to_*_clamped_leap`）のみが `:60` を `:59` へ安全に丸めます。
> * **年範囲・オフセット範囲の差異：** `TomlOffset` は `±23:59`（`-1439..=1439` 分）を保持でき、RFC 3339 文字列パースは年 `0000` も受理しますが、[`OffsetDateTime`](../System/OffsetDateTime.md) / [`UtcDateTime`](../System/UtcDateTime.md) / [`JstDateTime`](../System/JstDateTime.md) / [`DateOnly`](../System/DateOnly.md) への変換では年 `1..=9999` が必須であり、オフセット付き日時変換ではさらに `-14:00..=+14:00`（`MIN_OFFSET_MINUTES..=MAX_OFFSET_MINUTES`、すなわち `-840..=840` 分）が必須です。範囲外は `TomlErrorKind::ValueOutOfRange` を返します。
> * **小数秒 9 桁安全切り捨て：** 10 桁以上の小数秒（例：`12:34:56.123456789987`）はオーバーフローせずに先頭 9 桁ナノ秒へ切り捨てられます。
> * **等価比較の基準：** `PartialEq`・`Eq`・`Hash` は構造的なフィールド比較です。例えば `1979-05-27T07:32:00Z` と `1979-05-27T16:32:00+09:00`、および `TomlOffset::Z` と `TomlOffset::Custom { minutes: 0 }` は異なる値として比較されます。UTC 絶対瞬間で比較したい場合は [`OffsetDateTime`](../System/OffsetDateTime.md) へ変換してください。

---

## 定義

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum TomlDateTime {
    OffsetDateTime {
        date: TomlDate,
        time: TomlTime,
        offset: TomlOffset,
    },
    LocalDateTime {
        date: TomlDate,
        time: TomlTime,
    },
    LocalDate(TomlDate),
    LocalTime(TomlTime),
}
```

構成要素の詳細は [`TomlDate` / `TomlTime` / `TomlOffset`](./types/TomlDateTimeParts.md) を参照してください。

---

## バリアント一覧

| バリアント | 保持値 | TOML / RFC 3339 形式 | 変換可能な `dotrs::System` 型 |
| :--- | :--- | :--- | :--- |
| `OffsetDateTime` | `{ date: TomlDate, time: TomlTime, offset: TomlOffset }` | `YYYY-MM-DDTHH:MM:SS[.f](Z\|±HH:MM)`（区切りは `T` / `t` / 単一空白） | [`OffsetDateTime`](../System/OffsetDateTime.md), [`UtcDateTime`](../System/UtcDateTime.md), [`JstDateTime`](../System/JstDateTime.md) |
| `LocalDateTime` | `{ date: TomlDate, time: TomlTime }` | `YYYY-MM-DDTHH:MM:SS[.f]`（オフセットなし） | なし（暗黙 TZ 仮定を防止。各構成要素 `date` / `time` を直接参照） |
| `LocalDate` | `(TomlDate)` | `YYYY-MM-DD` | [`DateOnly`](../System/DateOnly.md) |
| `LocalTime` | `(TomlTime)` | `HH:MM:SS[.f]`（v1.1 では `HH:MM` も可） | [`TimeOnly`](../System/TimeOnly.md) |

---

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 値型として安価にコピー・複製・デバッグ出力します |
| `PartialEq`, `Eq`, `Hash` | バリアントおよび保持フィールド（`date`, `time`, `offset`）の構造的一致で比較・ハッシュ化します |
| `core::fmt::Display` | 正規 RFC 3339 形式（`OffsetDateTime`: `"{date}T{time}{offset}"`、`LocalDateTime`: `"{date}T{time}"`、`LocalDate`: `"{date}"`、`LocalTime`: `"{time}"`）で出力します |
| `From<OffsetDateTime>` | `OffsetDateTime` variant へ変換します。オフセット `0` 分は `TomlOffset::Z`、非 0 は `TomlOffset::Custom { minutes }` に写像します（年は `0..=u16::MAX` にクランプ） |
| `From<UtcDateTime>` | `offset: TomlOffset::Z` の `OffsetDateTime` variant へ変換します（年は `0..=u16::MAX` にクランプ） |
| `From<JstDateTime>` | `dt.to_offset_date_time()` 経由で `offset: TomlOffset::Custom { minutes: 540 }` の `OffsetDateTime` variant へ変換します |
| `From<DateOnly>` | `LocalDate` variant へ変換します（年は `0..=u16::MAX` にクランプ） |
| `From<TimeOnly>` | `LocalTime` variant へ変換します |
| `TryFrom<TomlDateTime>` / `TryFrom<&TomlDateTime>` for [`OffsetDateTime`](../System/OffsetDateTime.md) | `Error = TomlError`。[`to_offset_date_time`](#to_offset_date_time) へ委譲します |
| `TryFrom<TomlDateTime>` / `TryFrom<&TomlDateTime>` for [`UtcDateTime`](../System/UtcDateTime.md) | `Error = TomlError`。[`to_utc_date_time`](#to_utc_date_time) へ委譲します |
| `TryFrom<TomlDateTime>` / `TryFrom<&TomlDateTime>` for [`JstDateTime`](../System/JstDateTime.md) | `Error = TomlError`。[`to_jst_date_time`](#to_jst_date_time) へ委譲します |
| `TryFrom<TomlDateTime>` / `TryFrom<&TomlDateTime>` for [`DateOnly`](../System/DateOnly.md) | `Error = TomlError`。[`to_date_only`](#to_date_only) へ委譲します |
| `TryFrom<TomlDateTime>` / `TryFrom<&TomlDateTime>` for [`TimeOnly`](../System/TimeOnly.md) | `Error = TomlError`。[`to_time_only`](#to_time_only) へ委譲します |

> `TomlDateTime` は `Default`・`PartialOrd`・`Ord`・`FromStr` を実装していません。文字列からの解析には [`parse_with`](#parse_with) を使用してください。

---

## メソッド一覧（全 11 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `parse_with` | 独自拡張 | `TomlResult<Self>` | バージョンと閏秒方針を指定して RFC 3339 文字列を解析する | [例](../../examples/System.Text.Toml/TomlDateTime.md#parse_with) |
| `to_offset_date_time` | 独自拡張 | `TomlResult<OffsetDateTime>` | [`OffsetDateTime`](../System/OffsetDateTime.md) へ厳密変換する | [例](../../examples/System.Text.Toml/TomlDateTime.md#to_offset_date_time) |
| `to_offset_date_time_clamped_leap` | 独自拡張 | `TomlResult<OffsetDateTime>` | 閏秒 `:60` を `:59` へ丸めて `OffsetDateTime` へ変換する | [例](../../examples/System.Text.Toml/TomlDateTime.md#to_offset_date_time_clamped_leap) |
| `to_utc_date_time` | 独自拡張 | `TomlResult<UtcDateTime>` | [`UtcDateTime`](../System/UtcDateTime.md) へ厳密変換する | [例](../../examples/System.Text.Toml/TomlDateTime.md#to_utc_date_time) |
| `to_utc_date_time_clamped_leap` | 独自拡張 | `TomlResult<UtcDateTime>` | 閏秒 `:60` を `:59` へ丸めて `UtcDateTime` へ変換する | [例](../../examples/System.Text.Toml/TomlDateTime.md#to_utc_date_time_clamped_leap) |
| `to_jst_date_time` | 独自拡張 | `TomlResult<JstDateTime>` | [`JstDateTime`](../System/JstDateTime.md) へ厳密変換する | [例](../../examples/System.Text.Toml/TomlDateTime.md#to_jst_date_time) |
| `to_jst_date_time_clamped_leap` | 独自拡張 | `TomlResult<JstDateTime>` | 閏秒 `:60` を `:59` へ丸めて `JstDateTime` へ変換する | [例](../../examples/System.Text.Toml/TomlDateTime.md#to_jst_date_time_clamped_leap) |
| `to_date_only` | 独自拡張 | `TomlResult<DateOnly>` | [`DateOnly`](../System/DateOnly.md) へ変換する（`LocalDate` 必須） | [例](../../examples/System.Text.Toml/TomlDateTime.md#to_date_only) |
| `to_time_only` | 独自拡張 | `TomlResult<TimeOnly>` | [`TimeOnly`](../System/TimeOnly.md) へ厳密変換する（`LocalTime` 必須） | [例](../../examples/System.Text.Toml/TomlDateTime.md#to_time_only) |
| `to_time_only_clamped_leap` | 独自拡張 | `TomlResult<TimeOnly>` | 閏秒 `:60` を `:59` へ丸めて `TimeOnly` へ変換する | [例](../../examples/System.Text.Toml/TomlDateTime.md#to_time_only_clamped_leap) |
| `to_rfc3339` | 独自拡張 | `String` | 正規 RFC 3339 文字列へ変換する | [例](../../examples/System.Text.Toml/TomlDateTime.md#to_rfc3339) |

---

## メソッド詳細

### parse_with

[コード例を見る](../../examples/System.Text.Toml/TomlDateTime.md#parse_with)

```rust
pub fn parse_with(
    text: &str,
    version: TomlVersion,
    leap_policy: LeapSecondPolicy,
) -> TomlResult<Self>
```

RFC 3339 / TOML 形式の日時文字列を解析し、形式に応じた 4 バリアントのいずれかを返します。

* **引数：**
  * `text: &str` — 解析対象の日時文字列
  * `version: TomlVersion` — `V1_0`（秒指定必須）または `V1_1`（秒省略時は `00` 秒として受理）
  * `leap_policy: LeapSecondPolicy` — 閏秒 `:60` の扱い（`Allow`：保持、`ClampTo59`：`59` 秒へ丸め、`Reject`：拒否）
* **戻り値：** 有効な日時であれば `Ok(TomlDateTime)`、形式違反・範囲外であれば `Err(TomlError)`（`InvalidDateTime`）。
* **エラー条件 / 境界挙動：**
  * 先頭が `YYYY-MM-DD` の場合は、末尾まで無ければ `LocalDate`、単一の `T` / `t` / 半角スペース `' '` の後に時刻が続けばオフセットの有無に応じて `OffsetDateTime` または `LocalDateTime` と判定します。連続スペース（`"  "`）は拒否します。
  * 先頭が日付形式でない場合は `LocalTime` として解析します。末尾に余分な文字がある場合は `InvalidDateTime` を返します。
  * グレゴリオ暦に基づく閏年・月末日検査（`1900-02-29`・`2026-04-31` 等を拒否）、時 `00..=23`・分 `00..=59`・秒 `00..=60` 検査、オフセット `Z` / `z` または `±HH:MM`（コロン必須、時 `00..=23`・分 `00..=59`）検査を行います。
  * 小数秒の小数点直後に数字が 1 桁も無い場合は `InvalidDateTime` を返します。10 桁以上の小数秒はオーバーフローせずに先頭 9 桁ナノ秒へ切り捨てられます。

### to_offset_date_time

[コード例を見る](../../examples/System.Text.Toml/TomlDateTime.md#to_offset_date_time)

```rust
pub fn to_offset_date_time(&self) -> TomlResult<OffsetDateTime>
```

[`dotrs::System::OffsetDateTime`](../System/OffsetDateTime.md) へ厳密変換します。`TryFrom<TomlDateTime>` および `TryFrom<&TomlDateTime>` も本メソッドを呼び出します。

* **引数：** なし（`&self`）
* **戻り値：** 変換成功時は `Ok(OffsetDateTime)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：**
  * `OffsetDateTime` バリアント以外（`LocalDateTime` / `LocalDate` / `LocalTime`）は `TypeMismatch`。
  * `date.year` が `0` または `10000` 以上は `ValueOutOfRange`。
  * `time.second == 60`（閏秒）は `ValueOutOfRange`。
  * `offset.total_minutes()` が `-840..=840`（`-14:00..=+14:00`）の範囲外の場合は `ValueOutOfRange`。

### to_offset_date_time_clamped_leap

[コード例を見る](../../examples/System.Text.Toml/TomlDateTime.md#to_offset_date_time_clamped_leap)

```rust
pub fn to_offset_date_time_clamped_leap(&self) -> TomlResult<OffsetDateTime>
```

閏秒 `:60` を `59` 秒へ安全に丸めて [`dotrs::System::OffsetDateTime`](../System/OffsetDateTime.md) へ変換します。

* **引数：** なし（`&self`）
* **戻り値：** 変換成功時は `Ok(OffsetDateTime)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** 閏秒 `:60` を `59` 秒として変換する点を除き、[`to_offset_date_time`](#to_offset_date_time) と同一の検証（バリアント不一致で `TypeMismatch`、年範囲 `1..=9999` 外およびオフセット `-14:00..=+14:00` 外で `ValueOutOfRange`）を行います。

### to_utc_date_time

[コード例を見る](../../examples/System.Text.Toml/TomlDateTime.md#to_utc_date_time)

```rust
pub fn to_utc_date_time(&self) -> TomlResult<UtcDateTime>
```

[`dotrs::System::UtcDateTime`](../System/UtcDateTime.md) へ厳密変換します。`TryFrom<TomlDateTime>` および `TryFrom<&TomlDateTime>` も本メソッドを呼び出します。

* **引数：** なし（`&self`）
* **戻り値：** 元のオフセットを UTC 絶対瞬間へ換算した `Ok(UtcDateTime)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** 内部で [`to_offset_date_time`](#to_offset_date_time) の結果に `.to_utc()` を適用します。したがってバリアント不一致は `TypeMismatch`、年範囲外・閏秒 `:60`・オフセット `-14:00..=+14:00` 外は `ValueOutOfRange` となります。

### to_utc_date_time_clamped_leap

[コード例を見る](../../examples/System.Text.Toml/TomlDateTime.md#to_utc_date_time_clamped_leap)

```rust
pub fn to_utc_date_time_clamped_leap(&self) -> TomlResult<UtcDateTime>
```

閏秒 `:60` を `59` 秒へ丸めて [`dotrs::System::UtcDateTime`](../System/UtcDateTime.md) へ変換します。

* **引数：** なし（`&self`）
* **戻り値：** 変換成功時は `Ok(UtcDateTime)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** 内部で [`to_offset_date_time_clamped_leap`](#to_offset_date_time_clamped_leap) の結果に `.to_utc()` を適用します。バリアント不一致は `TypeMismatch`、年範囲外・オフセット範囲外は `ValueOutOfRange` を返します。

### to_jst_date_time

[コード例を見る](../../examples/System.Text.Toml/TomlDateTime.md#to_jst_date_time)

```rust
pub fn to_jst_date_time(&self) -> TomlResult<JstDateTime>
```

[`dotrs::System::JstDateTime`](../System/JstDateTime.md)（UTC+09:00 固定）へ厳密変換します。`TryFrom<TomlDateTime>` および `TryFrom<&TomlDateTime>` も本メソッドを呼び出します。

* **引数：** なし（`&self`）
* **戻り値：** 元の絶対瞬間を JST（`+09:00`）へ換算した `Ok(JstDateTime)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** 内部で [`to_offset_date_time`](#to_offset_date_time) の結果に `.to_jst()` を適用します。バリアント不一致は `TypeMismatch`、年範囲外・閏秒 `:60`・オフセット範囲外は `ValueOutOfRange` を返します。

### to_jst_date_time_clamped_leap

[コード例を見る](../../examples/System.Text.Toml/TomlDateTime.md#to_jst_date_time_clamped_leap)

```rust
pub fn to_jst_date_time_clamped_leap(&self) -> TomlResult<JstDateTime>
```

閏秒 `:60` を `59` 秒へ丸めて [`dotrs::System::JstDateTime`](../System/JstDateTime.md) へ変換します。

* **引数：** なし（`&self`）
* **戻り値：** 変換成功時は `Ok(JstDateTime)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** 内部で [`to_offset_date_time_clamped_leap`](#to_offset_date_time_clamped_leap) の結果に `.to_jst()` を適用します。バリアント不一致は `TypeMismatch`、年範囲外・オフセット範囲外は `ValueOutOfRange` を返します。

### to_date_only

[コード例を見る](../../examples/System.Text.Toml/TomlDateTime.md#to_date_only)

```rust
pub fn to_date_only(&self) -> TomlResult<DateOnly>
```

`LocalDate` バリアントを [`dotrs::System::DateOnly`](../System/DateOnly.md) へ変換します。`TryFrom<TomlDateTime>` および `TryFrom<&TomlDateTime>` も本メソッドを呼び出します。

* **引数：** なし（`&self`）
* **戻り値：** 変換成功時は `Ok(DateOnly)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** `LocalDate` 以外のバリアントは `TypeMismatch`、`year == 0` または `year > 9999` は `ValueOutOfRange`、不正な暦日は `InvalidDateTime` を返します。

### to_time_only

[コード例を見る](../../examples/System.Text.Toml/TomlDateTime.md#to_time_only)

```rust
pub fn to_time_only(&self) -> TomlResult<TimeOnly>
```

`LocalTime` バリアントを [`dotrs::System::TimeOnly`](../System/TimeOnly.md) へ厳密変換します。`TryFrom<TomlDateTime>` および `TryFrom<&TomlDateTime>` も本メソッドを呼び出します。

* **引数：** なし（`&self`）
* **戻り値：** 変換成功時は `Ok(TimeOnly)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** `LocalTime` 以外のバリアントは `TypeMismatch`、閏秒 `:60` は `ValueOutOfRange`、その他の範囲外時刻は `InvalidDateTime` を返します。

### to_time_only_clamped_leap

[コード例を見る](../../examples/System.Text.Toml/TomlDateTime.md#to_time_only_clamped_leap)

```rust
pub fn to_time_only_clamped_leap(&self) -> TomlResult<TimeOnly>
```

`LocalTime` バリアントの閏秒 `:60` を `59` 秒へ安全に丸めて [`dotrs::System::TimeOnly`](../System/TimeOnly.md) へ変換します。

* **引数：** なし（`&self`）
* **戻り値：** 変換成功時は `Ok(TimeOnly)`、失敗時は `Err(TomlError)`。
* **エラー条件 / 境界挙動：** `LocalTime` 以外のバリアントは `TypeMismatch`、時・分・秒（丸め後）・ナノ秒の範囲外は `InvalidDateTime` を返します。

### to_rfc3339

[コード例を見る](../../examples/System.Text.Toml/TomlDateTime.md#to_rfc3339)

```rust
pub fn to_rfc3339(&self) -> String
```

正規 RFC 3339 文字列（`Display` 実装と同一出力）へ変換します。

* **引数：** なし（`&self`）
* **戻り値：** 日付と時刻の間を大文字 `'T'` で区切り、ナノ秒は末尾ゼロを省略した最小桁（0 の場合は小数点なし）で整形した `String`。`TomlOffset::Z` は `"Z"`、`TomlOffset::Custom { minutes }` は `"±HH:MM"` を出力します。
* **エラー条件 / 境界挙動：** 失敗しません。
