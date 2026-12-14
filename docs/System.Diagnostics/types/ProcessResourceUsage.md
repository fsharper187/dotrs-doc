[仕様トップ](../../index.md) > [System.Diagnostics](../index.md) > ProcessResourceUsage ｜ [この型のコード例一覧へ](../../../examples/System.Diagnostics/types/ProcessResourceUsage.md)

# ProcessResourceUsage

現在実行中の自プロセスのメモリ使用量（ワーキングセット／ピーク使用量）および CPU 消費時間（ユーザー／カーネル）のスナップショットを表す値型（`Copy`）です。[`Process::current_resource_usage`](../Process.md#current_resource_usage) の戻り値として取得します。

* **名前空間：** `dotrs::System::Diagnostics`（`dotrs::prelude::ProcessResourceUsage` でも再公開）
* **対応する .NET 11 型：** `System.Diagnostics.Process.WorkingSet64` / `PeakWorkingSet64` / `UserProcessorTime` / `PrivilegedProcessorTime` / `TotalProcessorTime` 相当（`dotrs` 独自統合構造体）
* **必要な Cargo Feature：** `process`
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **スナップショット値型への統合：** .NET では `Process.GetCurrentProcess()` のプロパティを参照するたびに内部キャッシュや `Refresh()` を意識する必要がありますが、`dotrs` では 1 回の OS 問い合わせで PID・メモリ・CPU 時間を一括取得した不変のスナップショット構造体 `ProcessResourceUsage` として返します。
> * **非負の符号なしバイト数：** `working_set_bytes` および `peak_working_set_bytes` は `i64` ではなく `u64` で保持されます。

## フィールド一覧

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `pid` | `u32` | 取得対象プロセス（自プロセス）のプロセス ID |
| `working_set_bytes` | `u64` | 現在のワーキングセット（物理メモリ使用量／RSS、バイト単位） |
| `peak_working_set_bytes` | `u64` | プロセス起動以降のピークワーキングセット（バイト単位） |
| `user_cpu_time` | [`TimeSpan`](../../System/TimeSpan.md) | ユーザーモードで消費された CPU 時間 |
| `system_cpu_time` | [`TimeSpan`](../../System/TimeSpan.md) | カーネル（システム）モードで消費された CPU 時間 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `total_cpu_time` | `Process.TotalProcessorTime` | [`TimeSpan`](../../System/TimeSpan.md) | ユーザー CPU 時間とカーネル CPU 時間の合計を返します | [例](../../../examples/System.Diagnostics/types/ProcessResourceUsage.md#total_cpu_time) |

## メソッド詳細

### total_cpu_time
[コード例を見る](../../../examples/System.Diagnostics/types/ProcessResourceUsage.md#total_cpu_time)

```rust
pub fn total_cpu_time(&self) -> TimeSpan
```

`self.user_cpu_time + self.system_cpu_time` を計算し、ユーザーモードとカーネル（システム）モードの合計 CPU 消費時間を [`TimeSpan`](../../System/TimeSpan.md) として返します。

* **引数：** なし
* **戻り値：** 合計 CPU 時間を表す [`TimeSpan`](../../System/TimeSpan.md)
