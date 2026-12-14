[仕様トップ](../../index.md) > [System.Threading](../index.md) > WaitTimeoutResult ｜ [この型のコード例一覧へ](../../../examples/System.Threading/types/WaitTimeoutResult.md)

# WaitTimeoutResult

[`Condvar::wait_timeout`](../Condvar.md#wait_timeout) が返す待機結果型です。条件変数の待機が指定時間の経過によってタイムアウトしたか、通知またはその他の理由で復帰したかを判別するために使用します。

* **名前空間：** `dotrs::System::Threading::WaitTimeoutResult`
* **対応する .NET 11 型：** なし（`Monitor.Wait(object, TimeSpan)` が直接返す `bool` 戻り値をラップした Rust 標準 `std::sync::WaitTimeoutResult` 互換型）
* **必要な Cargo Feature：** なし（常時有効）

```rust
#[repr(transparent)]
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct WaitTimeoutResult(pub(crate) bool);
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **意味の明確なラッパー型：** .NET の `Monitor.Wait(object, TimeSpan)` は「通知を受け取ったら `true`、タイムアウトしたら `false`」という真偽値を返しますが、`dotrs` では意味の取り違えを防ぐため `WaitTimeoutResult` 型で返却し、[`timed_out()`](#timed_out) メソッドが「タイムアウト時に `true`」を返します（`std::sync::WaitTimeoutResult` と同一規約）。
> * **内部フィールドは `pub(crate)`：** `#[repr(transparent)]` の `bool` ラッパーですが内部フィールドは非公開（`pub(crate)`）であり、利用側は [`timed_out()`](#timed_out) 経由で判定します。

---

## トレイト実装一覧

| トレイト | 条件 | 振る舞い・仕様 |
| :--- | :--- | :--- |
| `Clone`, `Copy` | 導出 | 1 バイトの `bool` 値として軽量にコピーできます |
| `Debug` | 導出 | タイムアウト状態をデバッグ出力します |
| `PartialEq`, `Eq` | 導出 | タイムアウト有無が一致するかを比較します |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `timed_out` | `!Monitor.Wait(object, TimeSpan)` 相当 | `bool` | タイムアウトによって待機が終了した場合に `true` を返します | [例](../../../examples/System.Threading/types/WaitTimeoutResult.md#timed_out) |

---

## メソッド詳細

### timed_out
[コード例を見る](../../../examples/System.Threading/types/WaitTimeoutResult.md#timed_out)

```rust
pub const fn timed_out(&self) -> bool
```

指定した待機時間内に通知が得られず、タイムアウトによって [`Condvar::wait_timeout`](../Condvar.md#wait_timeout) が戻った場合に `true` を返します。

* **引数：** なし
* **戻り値：** タイムアウトした場合は `true`、通知またはその他（疑似起床等）で待機を終了した場合は `false`
