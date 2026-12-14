[仕様トップ](../../index.md) > [System.IO](../index.md) > PollingWatcherOptions ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/PollingWatcherOptions.md)

# PollingWatcherOptions

[`PollingWatcher`](../PollingWatcher.md) によるスナップショット差分監視の動作条件（再帰監視・最大階層深さ・書き込み安定待機時間）を指定するビルダー対応の設定構造体です。

* **名前空間：** `dotrs::System::IO::PollingWatcherOptions`
* **対応する .NET 11 型：** なし（dotrs 独自拡張）
* **必要な Cargo Feature：** `fs`（既定で有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **独自オプション型：** `.NET 11` にポーリングベースの組み込み監視 API は存在しないため、`PollingWatcherOptions` は `dotrs` 独自の値型です。
> * **イミュータブルなビルダー連鎖と `const fn`：** `new` およびすべての `with_*` メソッドが `const fn` として実装されており、コンパイル時定数としても初期化できます。
> * **`recursive = false` と `max_depth` の相互作用：** `recursive` が `false` の場合、`max_depth` の値が `Some(0)` であれば深さ `0`（空スナップショット）、それ以外の値（`None` や `Some(64)` 等）であれば実効深さ `Some(1)`（ルート直下のみ）として扱われます。

## フィールド一覧

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `recursive` | `bool` | `true` | サブディレクトリを再帰的に監視するかどうかを指定します。`false` にするとルート直下のエントリのみが監視対象になります |
| `max_depth` | `Option<usize>` | `Some(64)` | 再帰監視時の最大階層深さを指定します。`Some(0)` では子エントリを走査せず、`Some(1)` ではルート直下のみを走査します。`None` を指定すると深さ上限なしで走査します |
| `settle_time` | `Option<TimeSpan>` | `None` | ファイルの新規作成・更新イベントを発火するまでにサイズと更新日時が変化しないまま待機する安定時間（[`TimeSpan`](../../System/TimeSpan.md)）を指定します。`None` または `0` は即時検出モードになり、負の値を指定すると [`PollingWatcher::create`](../PollingWatcher.md#create) 時に `IoErrorKind::InvalidInput` となります |

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 設定値のコピー・複製・デバッグ出力 |
| `PartialEq`, `Eq` | 全フィールドの完全一致による等価比較 |
| `Default` | `PollingWatcherOptions::new()` と同一の既定値を返します |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | なし（dotrs 独自拡張） | `Self` | 既定値でオプションを生成 | [例](../../../examples/System.IO/types/PollingWatcherOptions.md#new) |
| `with_recursive` | なし（dotrs 独自拡張） | `Self` | 再帰監視フラグを設定したオプションを返却 | [例](../../../examples/System.IO/types/PollingWatcherOptions.md#with_recursive) |
| `with_max_depth` | なし（dotrs 独自拡張） | `Self` | 最大走査深さを設定したオプションを返却 | [例](../../../examples/System.IO/types/PollingWatcherOptions.md#with_max_depth) |
| `with_settle_time` | なし（dotrs 独自拡張） | `Self` | 書き込み安定待機時間を設定したオプションを返却 | [例](../../../examples/System.IO/types/PollingWatcherOptions.md#with_settle_time) |

## メソッド詳細

### new

[コード例を見る](../../../examples/System.IO/types/PollingWatcherOptions.md#new)

```rust
pub const fn new() -> Self
```

既定値（`recursive = true`, `max_depth = Some(64)`, `settle_time = None`）で `PollingWatcherOptions` を生成します。

* **引数：** なし。
* **戻り値：** 既定値で初期化された `PollingWatcherOptions`。

---

### with_recursive

[コード例を見る](../../../examples/System.IO/types/PollingWatcherOptions.md#with_recursive)

```rust
pub const fn with_recursive(mut self, recursive: bool) -> Self
```

`recursive` フィールドを更新した `PollingWatcherOptions` を返します。

* **引数：** `recursive` — サブディレクトリを再帰監視する場合は `true`、ルート直下のみ監視する場合は `false`。
* **戻り値：** 更新された `PollingWatcherOptions`。

---

### with_max_depth

[コード例を見る](../../../examples/System.IO/types/PollingWatcherOptions.md#with_max_depth)

```rust
pub const fn with_max_depth(mut self, max_depth: Option<usize>) -> Self
```

`max_depth` フィールドを更新した `PollingWatcherOptions` を返します。

* **引数：** `max_depth` — 最大階層深さ（`None` で無制限、`Some(0)` で走査無効、`Some(n)` で深さ `n` まで）。
* **戻り値：** 更新された `PollingWatcherOptions`。

---

### with_settle_time

[コード例を見る](../../../examples/System.IO/types/PollingWatcherOptions.md#with_settle_time)

```rust
pub const fn with_settle_time(mut self, settle_time: Option<TimeSpan>) -> Self
```

`settle_time` フィールドを更新した `PollingWatcherOptions` を返します。

* **引数：** `settle_time` — 書き込み完了を待つ安定待機時間（`None` または `TimeSpan::ZERO` で即時検出）。負の値を設定した場合は [`PollingWatcher::create`](../PollingWatcher.md#create) 時にエラーとなります。
* **戻り値：** 更新された `PollingWatcherOptions`。
