[仕様トップ](../index.md) > [System.IO](./index.md) > PollingWatcher ｜ [このクラスのコード例一覧へ](../../examples/System.IO/PollingWatcher.md)

# PollingWatcher

Pure Safe Rust によるスナップショット差分検出と書き込み安定待機（`settle_time`）を備えたフォルダ監視型です。OS 固有のファイル通知 API に依存せず、Windows と Linux の双方で同一の決定論的アルゴリズムによって変更を検出します。

* **名前空間：** `dotrs::System::IO::PollingWatcher`（`dotrs::prelude::PollingWatcher` でも再公開）
* **対応する .NET 11 型：** なし（dotrs 独自拡張）
* **必要な Cargo Feature：** `fs`（既定で有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **OS 通知 API を使わないスナップショット差分方式：** `.NET 11` には組み込みのポーリングベース監視クラスが存在しません。`PollingWatcher` はディレクトリ走査によるファイル一覧・サイズ・最終更新日時（`modified_unix_nanos`）のスナップショット比較で変更を検出するため、ネットワーク共有や仮想ファイルシステムなどカーネル通知が届きにくい環境でも動作します。
> * **`Renamed` イベントの非生成：** スナップショットの前後比較による検出であるため、ファイルやディレクトリの改名・移動は `WatchEventKind::Removed` と `WatchEventKind::Created` の組として報告され、`WatchEventKind::Renamed` は生成されません。リネームのペアリングが必要な場合は [`FileSystemWatcher`](./FileSystemWatcher.md) を利用してください。
> * **書き込み安定待機（`settle_time`）の組み込み：** [`PollingWatcherOptions::settle_time`](./types/PollingWatcherOptions.md) に正の時間を指定すると、ファイルの新規作成および内容変更について、サイズと更新日時が指定時間変化せず安定した時点で初めて `Created` / `Modified` を発火します。安定待機中に削除された一時ファイルは `Created` を発火せず抑止されます。
> * **シンボリックリンクの扱い：** 各エントリのメタデータ取得に非追従（`symlink_metadata`）を使用し、`is_dir` 判定ではシンボリックリンク自体をディレクトリとして再帰走査しません（循環リンクによる無限走査を防ぎます）。
> * **非同期ポーリングとキャンセル：** `next_events_async` / `next_events_with_token_async` によりワーカースレッド（`Task::run`）上でスナップショットを取得しつつ、[`CancellationToken`](../System.Threading/types/CancellationToken.md) による即時中断に対応しています。

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create` | なし（dotrs 独自拡張） | `IoResult<Self>` | 指定ディレクトリの初期スナップショットを取得して監視を開始 | [例](../../examples/System.IO/PollingWatcher.md#create) |
| `root` | `FileSystemWatcher.Path` 相当 | `Path<'_>` | 監視対象のルートディレクトリパスを取得 | [例](../../examples/System.IO/PollingWatcher.md#root) |
| `poll_events` | なし（dotrs 独自拡張） | `IoResult<Vec<WatchEvent>>` | 前回以降の変更イベントをスナップショット差分で同期検出 | [例](../../examples/System.IO/PollingWatcher.md#poll_events) |
| `next_events_async` | なし（dotrs 独自拡張） | `IoResult<Vec<WatchEvent>>`（`Future`） | 変更イベントが 1 件以上検出されるまで指定間隔で非同期待機 | [例](../../examples/System.IO/PollingWatcher.md#next_events_async) |
| `next_events_with_token_async` | なし（dotrs 独自拡張） | `IoResult<Vec<WatchEvent>>`（`Future`） | キャンセル監視付きで変更イベントが検出されるまで非同期待機 | [例](../../examples/System.IO/PollingWatcher.md#next_events_with_token_async) |

## メソッド詳細

### create

[コード例を見る](../../examples/System.IO/PollingWatcher.md#create)

```rust
pub fn create(root: impl AsPath, options: PollingWatcherOptions) -> IoResult<Self>
```

指定されたルートディレクトリとオプションで初期スナップショットを取得し、新しい `PollingWatcher` を作成します。

* **引数：**
  * `root` — 監視対象となる既存ディレクトリのパス（`AsPath` トレイト実装型）。
  * `options` — 再帰設定・最大走査深さ・安定待機時間を指定する [`PollingWatcherOptions`](./types/PollingWatcherOptions.md)。
* **戻り値：** 初期スナップショットを保持した `IoResult<PollingWatcher>`。
* **エラー条件 / 境界挙動：**
  * `options.settle_time` に負の [`TimeSpan`](../System/TimeSpan.md) を指定した場合は `IoErrorKind::InvalidInput` を返します。`Some(TimeSpan::ZERO)` は `None` と同様に即時検出モードとして扱われます。
  * `root` が存在しない場合は `IoErrorKind::NotFound`、ディレクトリ以外のファイル等である場合は `IoErrorKind::InvalidInput` を返します。
  * `!options.recursive` の場合は `options.max_depth` が `Some(0)` のとき深さ `0`、それ以外のときは深さ `1`（ルート直下のみ）に制限されます。`max_depth == Some(0)` の場合は空のスナップショットで初期化されます。

---

### root

[コード例を見る](../../examples/System.IO/PollingWatcher.md#root)

```rust
pub fn root(&self) -> Path<'_>
```

監視開始時に指定されたルートディレクトリのパスを返します。

* **引数：** なし（`&self`）。
* **戻り値：** 監視ルートを指す [`Path<'_>`](./Path.md)。

---

### poll_events

[コード例を見る](../../examples/System.IO/PollingWatcher.md#poll_events)

```rust
pub fn poll_events(&mut self) -> IoResult<Vec<WatchEvent>>
```

現在のディレクトリ状態をスナップショット取得し、前回確認以降に確定した変更イベント一覧を返します。

* **引数：** なし（`&mut self`）。
* **戻り値：** 検出された [`WatchEvent`](./types/WatchEvent.md) の `Vec` を含む [`IoResult`](./types/IoError.md)。変化がない場合や、すべての新規・更新ファイルが `settle_time` の待機中である場合は空の `Vec` を返します。返却される一覧はパスの辞書順、同一パス内では `Removed` → `Created` → `Modified` → `Renamed` の順にソートされます。
* **エラー条件 / 境界挙動：**
  * **即時検出モード（`settle_time` が `None` または `0`）：** ファイル・ディレクトリの追加は `Created`、消滅は `Removed`、ファイルのサイズまたは更新日時の変化は `Modified`、同一パスでファイルとディレクトリが入れ替わった場合は `Removed` と `Created` の両方を報告します（ディレクトリのタイムスタンプ変化のみでは `Modified` を発火しません）。
  * **安定待機モード（`settle_time > 0`）：** `Removed` およびディレクトリの増減・種別変化は即時発火します。ファイルの新規作成および更新は `size` と `modified_nanos` が変化しなくなってから `settle_time` 以上経過した後の `poll_events` 呼び出し時に確定イベントとして発火します。待機中にファイルが削除された場合、または確定済みの元の状態（サイズ・更新日時）へ戻った場合はイベントを発火しません。
  * ルートディレクトリが削除されたりアクセス不能になった場合は `IoError` を返します。走査途中で配下エントリやサブディレクトリが消滅した場合（`IoErrorKind::NotFound`）はエラーにせずスキップします。

---

### next_events_async

[コード例を見る](../../examples/System.IO/PollingWatcher.md#next_events_async)

```rust
pub async fn next_events_async(&mut self, poll_interval: TimeSpan) -> IoResult<Vec<WatchEvent>>
```

変更イベントが 1 件以上確定するまで、指定されたポーリング間隔で非同期に待機します。内部では `CancellationToken::none()` を渡して [`next_events_with_token_async`](#next_events_with_token_async) を呼び出します。

* **引数：** `poll_interval` — スナップショット取得間に待機する間隔を表す [`TimeSpan`](../System/TimeSpan.md)。
* **戻り値：** 1 件以上の [`WatchEvent`](./types/WatchEvent.md) を含む [`IoResult`](./types/IoError.md)。
* **エラー条件 / 境界挙動：** `poll_interval` に負の時間を指定した場合は `IoErrorKind::InvalidInput` を返します。`0` 以上かつ `1ms` 未満を指定した場合は最小 `1ms` 間隔に切り上げられます。

---

### next_events_with_token_async

[コード例を見る](../../examples/System.IO/PollingWatcher.md#next_events_with_token_async)

```rust
pub async fn next_events_with_token_async(
    &mut self,
    poll_interval: TimeSpan,
    token: &CancellationToken,
) -> IoResult<Vec<WatchEvent>>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) によるキャンセル監視を行いながら、変更イベントが 1 件以上確定するまで指定間隔で非同期ポーリング待機します。

* **引数：**
  * `poll_interval` — スナップショット取得間に待機する間隔（[`TimeSpan`](../System/TimeSpan.md)）。
  * `token` — キャンセル通知を受け取る [`CancellationToken`](../System.Threading/types/CancellationToken.md)。
* **戻り値：** 1 件以上の [`WatchEvent`](./types/WatchEvent.md) を含む [`IoResult`](./types/IoError.md)。
* **エラー条件 / 境界挙動：**
  * `poll_interval.is_negative()` が `true` の場合は即座に `IoErrorKind::InvalidInput` を返します。`total_millis()` は `u32` へクランプされ、最小 `1` ミリ秒（`1..=u32::MAX`）として待機します。
  * ループの先頭・スナップショット取得タスクの待機中・ポーリング間スリープ中のいずれのタイミングでも、`token` がキャンセルされると `IoErrorKind::OperationCanceled` を返します。
  * ルートディレクトリの消失や権限エラーなどが発生した場合は、対応する `IoError` を返します。
