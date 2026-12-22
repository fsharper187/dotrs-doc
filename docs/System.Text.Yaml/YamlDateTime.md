[仕様トップ](../index.md) > [System.Text.Yaml](./index.md) > YamlDateTime ｜ [このクラスのコード例一覧へ](../../examples/System.Text.Yaml/YamlDateTime.md)

# YamlDateTime

RFC 3339 および YAML Timestamp（`!!timestamp` / `YamlSchema::CoreWithTimestamp`）が定める 4 種類の日時値（オフセット付き日時・ローカル日時・ローカル日付・ローカル時刻）を表現する列挙型です。[`YamlDate`](./types/YamlDateTimeParts.md)・[`YamlTime`](./types/YamlDateTimeParts.md)・[`YamlOffset`](./types/YamlDateTimeParts.md) を構成要素として保持し、`dotrs::System` の日時型 5 種との双方向変換に対応します。

* **名前空間：** `dotrs::System::Text::Yaml::YamlDateTime`（`dotrs::prelude` には含まれないため `use dotrs::System::Text::Yaml::YamlDateTime;` または `use dotrs::System::Text::Yaml::*;` で明示的にインポートします）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。`.NET` では `DateTimeOffset`・`DateTime`・`DateOnly`・`TimeOnly` に分散）
* **必要な Cargo Feature：** `yaml`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・設計方針**
> * **4 種の日時を単一列挙型で厳密区別：** オフセット付き日時・ローカル日時・ローカル日付・ローカル時刻を 4 バリアントで型レベルに区別します。オフセットを持たない `LocalDateTime` へ暗黙にローカルタイムゾーンや UTC を仮定する変換は提供しません。
> * **閏秒 `:60` の非受理：** `TomlDateTime` と異なり、`YamlDateTime`（および内部の `YamlTime`）は秒 `00..=59` のみを受理し、閏秒 `:60` は `YamlErrorKind::InvalidDateTime` として拒否します。
> * **年範囲・オフセット範囲の差異：** [`YamlOffset`](./types/YamlDateTimeParts.md) は `±23:59`（`-1439..=1439` 分）を保持でき、[`parse`](#parse) は年 `0000` も受理しますが、[`OffsetDateTime`](../System/OffsetDateTime.md) / [`UtcDateTime`](../System/UtcDateTime.md) / [`JstDateTime`](../System/JstDateTime.md) / [`DateOnly`](../System/DateOnly.md) への変換では年 `1..=9999` が必須です。オフセット付き日時への変換ではさらに `-14:00..=+14:00`（`OffsetDateTime::MIN_OFFSET_MINUTES..=OffsetDateTime::MAX_OFFSET_MINUTES`、すなわち `-840..=840` 分）が必須であり、範囲外は `YamlErrorKind::ValueOutOfRange` を返します。
> * **YAML Timestamp の空白区切りと小数秒切り捨て：** 日付と時刻の区切りには `T` / `t` / 単一半角スペース `' '` を受理し、時刻とオフセットの間の空白（`' '` / `'\t'`）はスキップします（例：`"2026-12-21 05:50:10 +09:00"`）。ただし日付と時刻の間の連続スペース（`"  "`）は拒否します。10 桁以上の小数秒はオーバーフローせずに先頭 9 桁ナノ秒へ切り捨てられます。
> * **等価比較の基準：** `PartialEq`・`Eq`・`Hash` は構造的なフィールド比較です。例えば `2026-12-20T20:50:10Z` と `2026-12-21T05:50:10+09:00`、および `YamlOffset::Z` と `YamlOffset::Custom { minutes: 0 }` は異なる値として比較されます。UTC 絶対瞬間で比較したい場合は [`OffsetDateTime`](../System/OffsetDateTime.md) または [`UtcDateTime`](../System/UtcDateTime.md) へ変換してください。

---

## 定義

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum YamlDateTime {
    OffsetDateTime {
        date: YamlDate,
        time: YamlTime,
        offset: YamlOffset,
    },
    LocalDateTime {
        date: YamlDate,
        time: YamlTime,
    },
    LocalDate(YamlDate),
    LocalTime(YamlTime),
}
```

構成要素の詳細は [`YamlDate` / `YamlTime` / `YamlOffset`](./types/YamlDateTimeParts.md) を参照してください。

---

## バリアント一覧（4 件）

| バリアント | 保持値 | RFC 3339 / YAML Timestamp 形式 | 変換可能な `dotrs::System` 型 |
| :--- | :--- | :--- | :--- |
| `OffsetDateTime` | `{ date: YamlDate, time: YamlTime, offset: YamlOffset }` | `YYYY-MM-DDTHH:MM:SS[.f][空白](Z\|z\|±HH:MM)`（日付と時刻の区切りは `T` / `t` / 単一空白） | [`OffsetDateTime`](../System/OffsetDateTime.md), [`UtcDateTime`](../System/UtcDateTime.md), [`JstDateTime`](../System/JstDateTime.md) |
| `LocalDateTime` | `{ date: YamlDate, time: YamlTime }` | `YYYY-MM-DDTHH:MM:SS[.f]`（オフセットなし） | なし（暗黙タイムゾーン仮定を防止。各構成要素 `date` / `time` を直接参照） |
| `LocalDate` | `(YamlDate)` | `YYYY-MM-DD` | [`DateOnly`](../System/DateOnly.md) |
| `LocalTime` | `(YamlTime)` | `HH:MM:SS[.f]`（秒の省略 `HH:MM` は不可） | [`TimeOnly`](../System/TimeOnly.md) |

---

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 軽量値型としてコピー・複製・デバッグ出力します |
| `PartialEq`, `Eq`, `Hash` | バリアントおよび保持フィールド（`date`, `time`, `offset`）の構造的一致で比較・ハッシュ化します |
| `core::fmt::Display` | 正規 RFC 3339 形式（`OffsetDateTime`: `"{date}T{time}{offset}"`、`LocalDateTime`: `"{date}T{time}"`、`LocalDate`: `"{date}"`、`LocalTime`: `"{time}"`）で出力します |
| `From<OffsetDateTime>` | [`OffsetDateTime`](../System/OffsetDateTime.md) から `OffsetDateTime` バリアントへ変換します。オフセット `0` 分は `YamlOffset::Z`、非 0 は `YamlOffset::Custom { minutes }` に写像します（年は `0..=u16::MAX` にクランプ） |
| `From<UtcDateTime>` | [`UtcDateTime`](../System/UtcDateTime.md) から `offset: YamlOffset::Z` の `OffsetDateTime` バリアントへ変換します（年は `0..=u16::MAX` にクランプ） |
| `From<JstDateTime>` | [`JstDateTime`](../System/JstDateTime.md) から `dt.to_offset_date_time()` 経由で `offset: YamlOffset::Custom { minutes: 540 }` の `OffsetDateTime` バリアントへ変換します |
| `From<DateOnly>` | [`DateOnly`](../System/DateOnly.md) から `LocalDate` バリアントへ変換します（年は `0..=u16::MAX` にクランプ） |
| `From<TimeOnly>` | [`TimeOnly`](../System/TimeOnly.md) から `LocalTime` バリアントへ変換します |
| `TryFrom<YamlDateTime>` / `TryFrom<&YamlDateTime>` for [`OffsetDateTime`](../System/OffsetDateTime.md) | `Error = YamlError`。[`to_offset_date_time`](#to_offset_date_time) へ委譲します |
| `TryFrom<YamlDateTime>` / `TryFrom<&YamlDateTime>` for [`UtcDateTime`](../System/UtcDateTime.md) | `Error = YamlError`。[`to_utc_date_time`](#to_utc_date_time) へ委譲します |
| `TryFrom<YamlDateTime>` / `TryFrom<&YamlDateTime>` for [`JstDateTime`](../System/JstDateTime.md) | `Error = YamlError`。[`to_jst_date_time`](#to_jst_date_time) へ委譲します |
| `TryFrom<YamlDateTime>` / `TryFrom<&YamlDateTime>` for [`DateOnly`](../System/DateOnly.md) | `Error = YamlError`。[`to_date_only`](#to_date_only) へ委譲します |
| `TryFrom<YamlDateTime>` / `TryFrom<&YamlDateTime>` for [`TimeOnly`](../System/TimeOnly.md) | `Error = YamlError`。[`to_time_only`](#to_time_only) へ委譲します |

> `YamlDateTime` は `Default`・`PartialOrd`・`Ord`・`FromStr` を実装していません。文字列からの解析には [`parse`](#parse) を使用してください。

---

## メソッド一覧（全 7 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `parse` | `DateTimeOffset.Parse` 相当 | `YamlResult<Self>` | RFC 3339 / YAML Timestamp 文字列を厳格解析する | [例](../../examples/System.Text.Yaml/YamlDateTime.md#parse) |
| `to_offset_date_time` | 独自拡張 | `YamlResult<OffsetDateTime>` | [`OffsetDateTime`](../System/OffsetDateTime.md) へ変換する | [例](../../examples/System.Text.Yaml/YamlDateTime.md#to_offset_date_time) |
| `to_utc_date_time` | 独自拡張 | `YamlResult<UtcDateTime>` | [`UtcDateTime`](../System/UtcDateTime.md) へ変換する | [例](../../examples/System.Text.Yaml/YamlDateTime.md#to_utc_date_time) |
| `to_jst_date_time` | 独自拡張 | `YamlResult<JstDateTime>` | [`JstDateTime`](../System/JstDateTime.md) へ変換する | [例](../../examples/System.Text.Yaml/YamlDateTime.md#to_jst_date_time) |
| `to_date_only` | 独自拡張 | `YamlResult<DateOnly>` | [`DateOnly`](../System/DateOnly.md) へ変換する（`LocalDate` 必須） | [例](../../examples/System.Text.Yaml/YamlDateTime.md#to_date_only) |
| `to_time_only` | 独自拡張 | `YamlResult<TimeOnly>` | [`TimeOnly`](../System/TimeOnly.md) へ変換する（`LocalTime` 必須） | [例](../../examples/System.Text.Yaml/YamlDateTime.md#to_time_only) |
| `to_rfc3339` | 独自拡張 | `String` | 正規 RFC 3339 文字列へ変換する | [例](../../examples/System.Text.Yaml/YamlDateTime.md#to_rfc3339) |

---

## メソッド詳細

### parse

[コード例を見る](../../examples/System.Text.Yaml/YamlDateTime.md#parse)

```rust
pub fn parse(text: &str) -> YamlResult<Self>
```

RFC 3339 / YAML Timestamp 形式の文字列を厳格解析し、形式に応じた 4 バリアントのいずれかを返します。

* **引数：**
  * `text: &str` — 解析対象の日時文字列
* **戻り値：** 有効な日時であれば `Ok(YamlDateTime)`、形式違反または範囲外であれば `Err(YamlError)`（`InvalidDateTime`）。
* **エラー条件 / 境界挙動：**
  * 10 バイト以上かつ 4・7 バイト目が `'-'` の場合は日付開始として解釈します。末尾まで余りがなければ `LocalDate` を返します。
  * 日付の直後の区切り文字は `'T'` / `'t'` / 単一半角スペース `' '` のみ許可します（それ以外は `InvalidDateTime`）。区切り後に時刻がない場合や連続スペースがある場合も `InvalidDateTime` を返します。
  * 時刻部分は `HH:MM:SS[.frac]` 形式（秒必須、時 `00..=23`・分 `00..=59`・秒 `00..=59`）を要求します。小数点 `.` の直後に数字が 1 桁もない場合は `InvalidDateTime`、10 桁以上の小数秒はオーバーフローせずに先頭 9 桁ナノ秒へ切り捨てられます。
  * 時刻の後ろにある `' '` または `'\t'` はスキップされます。残りが空なら `LocalDateTime`、非空なら `Z` / `z` または `±HH:MM`（6 バイト、コロン必須、時 `00..=23`・分 `00..=59`）として厳格検証し `OffsetDateTime` を返します。
  * 先頭が `YYYY-MM-DD` 形式でない場合は `LocalTime` として解析します。末尾に余分な文字がある場合は `InvalidDateTime` を返します。
  * グレゴリオ暦に基づく閏年・月末日検査を行い、非閏年の `2026-02-29` や `1900-02-29`、`2026-13-01`、`25:00:00` 等はすべて `InvalidDateTime` を返します。

### to_offset_date_time

[コード例を見る](../../examples/System.Text.Yaml/YamlDateTime.md#to_offset_date_time)

```rust
pub fn to_offset_date_time(&self) -> YamlResult<OffsetDateTime>
```

[`dotrs::System::OffsetDateTime`](../System/OffsetDateTime.md) へ変換します。`TryFrom<YamlDateTime>` および `TryFrom<&YamlDateTime>` も本メソッドを呼び出します。

* **引数：** なし（`&self`）
* **戻り値：** 変換成功時は `Ok(OffsetDateTime)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：**
  * `OffsetDateTime` バリアント以外（`LocalDateTime` / `LocalDate` / `LocalTime`）は `YamlErrorKind::TypeMismatch`。
  * `date.year == 0` または `date.year > 9999` は `YamlErrorKind::ValueOutOfRange`。
  * `offset.total_minutes()` が `OffsetDateTime::MIN_OFFSET_MINUTES..=OffsetDateTime::MAX_OFFSET_MINUTES`（`-840..=840`、すなわち `-14:00..=+14:00`）の範囲外の場合は `YamlErrorKind::ValueOutOfRange`。
  * 公開フィールドを直接変更して不正な月日・時刻になっている場合など `OffsetDateTime::from_ymd_hms_nano_offset` が `None` を返した場合は `YamlErrorKind::InvalidDateTime`。

### to_utc_date_time

[コード例を見る](../../examples/System.Text.Yaml/YamlDateTime.md#to_utc_date_time)

```rust
pub fn to_utc_date_time(&self) -> YamlResult<UtcDateTime>
```

[`dotrs::System::UtcDateTime`](../System/UtcDateTime.md) へ変換します。`TryFrom<YamlDateTime>` および `TryFrom<&YamlDateTime>` も本メソッドを呼び出します。

* **引数：** なし（`&self`）
* **戻り値：** 元のオフセットを UTC 絶対瞬間へ換算した `Ok(UtcDateTime)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** 内部で [`to_offset_date_time`](#to_offset_date_time) の結果に `.to_utc()` を適用します。バリアント不一致は `TypeMismatch`、年範囲 `1..=9999` 外およびオフセット `-14:00..=+14:00` 外は `ValueOutOfRange`、不正な暦日・時刻は `InvalidDateTime` を返します。

### to_jst_date_time

[コード例を見る](../../examples/System.Text.Yaml/YamlDateTime.md#to_jst_date_time)

```rust
pub fn to_jst_date_time(&self) -> YamlResult<JstDateTime>
```

[`dotrs::System::JstDateTime`](../System/JstDateTime.md)（UTC+09:00 固定）へ変換します。`TryFrom<YamlDateTime>` および `TryFrom<&YamlDateTime>` も本メソッドを呼び出します。

* **引数：** なし（`&self`）
* **戻り値：** 元の絶対瞬間を JST（`+09:00`）へ換算した `Ok(JstDateTime)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** 内部で [`to_offset_date_time`](#to_offset_date_time) の結果に `.to_jst()` を適用します。バリアント不一致は `TypeMismatch`、年範囲 `1..=9999` 外およびオフセット `-14:00..=+14:00` 外は `ValueOutOfRange`、不正な暦日・時刻は `InvalidDateTime` を返します。

### to_date_only

[コード例を見る](../../examples/System.Text.Yaml/YamlDateTime.md#to_date_only)

```rust
pub fn to_date_only(&self) -> YamlResult<DateOnly>
```

`LocalDate` バリアントを [`dotrs::System::DateOnly`](../System/DateOnly.md) へ変換します。`TryFrom<YamlDateTime>` および `TryFrom<&YamlDateTime>` も本メソッドを呼び出します。

* **引数：** なし（`&self`）
* **戻り値：** 変換成功時は `Ok(DateOnly)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** `LocalDate` 以外のバリアントは `YamlErrorKind::TypeMismatch`、`year == 0` または `year > 9999` は `YamlErrorKind::ValueOutOfRange`、不正な暦日は `YamlErrorKind::InvalidDateTime` を返します。

### to_time_only

[コード例を見る](../../examples/System.Text.Yaml/YamlDateTime.md#to_time_only)

```rust
pub fn to_time_only(&self) -> YamlResult<TimeOnly>
```

`LocalTime` バリアントを [`dotrs::System::TimeOnly`](../System/TimeOnly.md) へ変換します。`TryFrom<YamlDateTime>` および `TryFrom<&YamlDateTime>` も本メソッドを呼び出します。

* **引数：** なし（`&self`）
* **戻り値：** 変換成功時は `Ok(TimeOnly)`、失敗時は `Err(YamlError)`。
* **エラー条件 / 境界挙動：** `LocalTime` 以外のバリアントは `YamlErrorKind::TypeMismatch`、公開フィールドを直接変更した範囲外時刻などは `YamlErrorKind::InvalidDateTime` を返します。

### to_rfc3339

[コード例を見る](../../examples/System.Text.Yaml/YamlDateTime.md#to_rfc3339)

```rust
pub fn to_rfc3339(&self) -> String
```

正規 RFC 3339 文字列（`Display` 実装と同一出力）へ変換します。

* **引数：** なし（`&self`）
* **戻り値：** 日付と時刻の間を大文字 `'T'` で区切り、ナノ秒は末尾ゼロを省略した最小 1〜9 桁（`0` の場合は小数点なし）で整形した `String`。`YamlOffset::Z` は `"Z"`、`YamlOffset::Custom { minutes }` は `"±HH:MM"` を出力します。
* **エラー条件 / 境界挙動：** 失敗しません。
