[仕様トップ](../../index.md) > [System](../index.md) > DayOfWeek ｜ [この型のコード例一覧へ](../../../examples/System/types/DayOfWeek.md)

# DayOfWeek

曜日を表す列挙型です。[`DateOnly::day_of_week`](../DateOnly.md#day_of_week)、[`UtcDateTime::day_of_week`](../UtcDateTime.md#day_of_week)、[`JstDateTime::day_of_week`](../JstDateTime.md#day_of_week)、[`OffsetDateTime::day_of_week`](../OffsetDateTime.md#day_of_week) の戻り値として使用されます。

* **名前空間：** `dotrs::System::DayOfWeek`（`dotrs::prelude::DayOfWeek` でも再公開）
* **対応する .NET 11 型：** `System.DayOfWeek`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`#[repr(u8)]` の採用：** .NET の `System.DayOfWeek` は `int`（`i32`）基底ですが、`dotrs` ではメモリ効率の高い `#[repr(u8)]` 列挙型（`Sunday = 0` 〜 `Saturday = 6`）としています。
> * **数値変換ヘルパの分離：** 日曜起算番号（`0..=6`）を取得する [`number_from_sunday`](#number_from_sunday) と、ISO 8601 基準の月曜起算番号（月曜 `1` 〜 日曜 `7`）を取得する [`iso_weekday_number`](#iso_weekday_number) の 2 つの `const fn` メソッドを型自身に備えており、手動の `as` キャストや曜日計算ミスを防止します。

## バリアント一覧

`#[repr(u8)]` で定義された全 7 バリアントです。

| バリアント | 内部値 (`u8`) | ISO 8601 番号 | 意味 |
| :--- | :---: | :---: | :--- |
| `Sunday` | `0` | `7` | 日曜日 |
| `Monday` | `1` | `1` | 月曜日 |
| `Tuesday` | `2` | `2` | 火曜日 |
| `Wednesday` | `3` | `3` | 水曜日 |
| `Thursday` | `4` | `4` | 木曜日 |
| `Friday` | `5` | `5` | 金曜日 |
| `Saturday` | `6` | `6` | 土曜日 |

## 実装トレイト

* `Copy`, `Clone`, `Debug`
* `PartialEq`, `Eq`
* `PartialOrd`, `Ord`（`Sunday < Monday < ... < Saturday` の判別子順）
* `Hash`

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `number_from_sunday` | `(int)DayOfWeek` キャスト相当 | `u8` | 日曜日を `0` とする曜日番号（`0..=6`）を取得 | [例](../../../examples/System/types/DayOfWeek.md#number_from_sunday) |
| `iso_weekday_number` | なし（ISO 8601 拡張） | `u8` | 月曜日を `1`、日曜日を `7` とする曜日番号を取得 | [例](../../../examples/System/types/DayOfWeek.md#iso_weekday_number) |

## メソッド詳細

### number_from_sunday

[コード例を見る](../../../examples/System/types/DayOfWeek.md#number_from_sunday)

```rust
pub const fn number_from_sunday(self) -> u8
```

日曜日を `0`、土曜日を `6` とする曜日番号（`0..=6`）を返します。`#[repr(u8)]` の判別子値と一致します。

* **引数：** なし（`self`）。
* **戻り値：** `Sunday = 0`, `Monday = 1`, `Tuesday = 2`, `Wednesday = 3`, `Thursday = 4`, `Friday = 5`, `Saturday = 6` の `u8` 値。
* **エラー条件 / 境界挙動：** 常に `0..=6` の範囲を返し、`const` コンテキストでも評価できます。

### iso_weekday_number

[コード例を見る](../../../examples/System/types/DayOfWeek.md#iso_weekday_number)

```rust
pub const fn iso_weekday_number(self) -> u8
```

ISO 8601 規格に準拠した曜日番号（月曜 `1` 〜 日曜 `7`）を返します。

* **引数：** なし（`self`）。
* **戻り値：** `Monday = 1`, `Tuesday = 2`, `Wednesday = 3`, `Thursday = 4`, `Friday = 5`, `Saturday = 6`, `Sunday = 7` の `u8` 値。
* **エラー条件 / 境界挙動：** 常に `1..=7` の範囲を返し、`const` コンテキストでも評価できます。
