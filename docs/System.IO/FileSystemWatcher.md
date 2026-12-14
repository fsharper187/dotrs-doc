[仕様トップ](../index.md) > [System.IO](./index.md) > FileSystemWatcher ｜ [このクラスのコード例一覧へ](../../examples/System.IO/FileSystemWatcher.md)

# FileSystemWatcher

OS カーネルのファイルシステム変更通知機能（Windows では `ReadDirectoryChangesW`、Linux では `inotify`）を用いて、低負荷かつリアルタイムにディレクトリ変更を監視する型です。

* **名前空間：** `dotrs::System::IO::FileSystemWatcher`（`dotrs::prelude::FileSystemWatcher` でも再公開）
* **対応する .NET 11 型：** `System.IO.FileSystemWatcher`
* **必要な Cargo Feature：** `fs-watch`（`fs` を含み、既定で有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **コールバックイベントからプル型 API への刷新：** `.NET 11` の `FileSystemWatcher` は `Created` / `Changed` / `Deleted` / `Renamed` イベントハンドラと `EnableRaisingEvents` を用いたプッシュ型 API ですが、`dotrs` では Rust の所有権と安全性に適合したプル型メソッド（`try_next_event` / `next_event_timeout` / `next_event` / `next_event_async` / `next_event_with_token_async`）を提供します。
> * **生成時の即時検証と例外廃止：** 監視ルートが存在しない場合やディレクトリでない場合は、`create` 呼び出し時点で即座に `Err(IoError)`（`IoErrorKind::NotFound` や `IoErrorKind::InvalidInput`）を返します。
> * **内部キューによる 1 件ずつの取り出し：** OS から 1 回のシステムコールで複数イベントのバッチが届いた場合でも、内部の `VecDeque<WatchEvent>` に蓄積して呼び出しごとに 1 件ずつ順番に返します。
> * **プラットフォーム差異の吸収と非追従リンク：** Windows では `ReadDirectoryChangesW`、Linux では `inotify` を使用し、Linux で `recursive = true` の場合は新規作成・移動で出現したサブディレクトリの監視登録と取りこぼし防止のキャッチアップ走査を自動で行います。なお、シンボリックリンクが指す先ディレクトリは再帰監視対象へ自動登録されません。
> * **明示的な終了と安全なキャンセル：** `close(&self)` または `Drop` によって OS ハンドル・FD を停止でき、待機中の同期・非同期メソッドを即座に起床させます。スナップショット方式の簡易監視が必要な場合は [`PollingWatcher`](./PollingWatcher.md) を利用してください。

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Drop` | インスタンス破棄時に `self.close()` を呼び出し、待機中タスクの起床と OS 監視リソースの解放を行います |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create` | `FileSystemWatcher(string)` コンストラクタ相当 | `IoResult<Self>` | 指定ディレクトリのカーネル監視を開始 | [例](../../examples/System.IO/FileSystemWatcher.md#create) |
| `root` | `FileSystemWatcher.Path` | `Path<'_>` | 監視対象のルートディレクトリパスを取得 | [例](../../examples/System.IO/FileSystemWatcher.md#root) |
| `try_next_event` | なし（dotrs 拡張） | `IoResult<Option<WatchEvent>>` | 待機せず到着済みまたは待機中の次イベントを 1 件取得 | [例](../../examples/System.IO/FileSystemWatcher.md#try_next_event) |
| `next_event_timeout` | `WaitForChanged(WatcherChangeTypes, TimeSpan)` 相当 | `IoResult<Option<WatchEvent>>` | 指定タイムアウトまで待機して次イベントを 1 件取得 | [例](../../examples/System.IO/FileSystemWatcher.md#next_event_timeout) |
| `next_event` | `WaitForChanged(WatcherChangeTypes)` 相当 | `IoResult<WatchEvent>` | 次の変更イベントが到着するまで同期で待機して取得 | [例](../../examples/System.IO/FileSystemWatcher.md#next_event) |
| `next_event_async` | なし（dotrs 拡張） | `IoResult<WatchEvent>`（`Future`） | 次の変更イベントが到着するまで非同期で待機して取得 | [例](../../examples/System.IO/FileSystemWatcher.md#next_event_async) |
| `next_event_with_token_async` | なし（dotrs 拡張） | `IoResult<WatchEvent>`（`Future`） | キャンセル監視付きで次の変更イベントを非同期待機 | [例](../../examples/System.IO/FileSystemWatcher.md#next_event_with_token_async) |
| `close` | `FileSystemWatcher.Dispose` 相当 | `()` | 監視を終了し待機中の受信処理を即座に起床 | [例](../../examples/System.IO/FileSystemWatcher.md#close) |

## メソッド詳細

### create

[コード例を見る](../../examples/System.IO/FileSystemWatcher.md#create)

```rust
pub fn create(root: impl AsPath, options: FileSystemWatcherOptions) -> IoResult<Self>
```

指定されたルートディレクトリに対し、OS カーネルレベルの監視を開始します。

* **引数：**
  * `root` — 監視対象となる既存ディレクトリのパス（`AsPath` トレイト実装型）。
  * `options` — サブディレクトリ再帰監視の有無を指定する [`FileSystemWatcherOptions`](./types/FileSystemWatcherOptions.md)。
* **戻り値：** 監視を開始した `IoResult<FileSystemWatcher>`。
* **エラー条件 / 境界挙動：**
  * `root` が存在しない場合は `IoErrorKind::NotFound`、ディレクトリ以外のファイル等である場合は `IoErrorKind::InvalidInput` を返します。
  * OS の監視リソース上限（Linux の `inotify` インスタンス数・ウォッチャ上限など）やアクセス権限不足により開始できない場合は、対応する `IoError` を返します。

---

### root

[コード例を見る](../../examples/System.IO/FileSystemWatcher.md#root)

```rust
pub fn root(&self) -> Path<'_>
```

監視開始時に指定されたルートディレクトリのパスを返します。

* **引数：** なし（`&self`）。
* **戻り値：** 監視ルートを指す [`Path<'_>`](./Path.md)。

---

### try_next_event

[コード例を見る](../../examples/System.IO/FileSystemWatcher.md#try_next_event)

```rust
pub fn try_next_event(&mut self) -> IoResult<Option<WatchEvent>>
```

スレッドをブロックせずに、内部キューまたは OS カーネルから到着済みの次の変更イベントを 1 件取り出します。

* **引数：** なし（`&mut self`）。
* **戻り値：** イベントがある場合は `Ok(Some(WatchEvent))`、未到着の場合は `Ok(None)`。
* **エラー条件 / 境界挙動：**
  * 既に [`close`](#close) された監視インスタンスで内部キューが空の場合は `IoErrorKind::OperationCanceled` を返します。内部キューに未読イベントが残っている間は先頭から順に取り出して返します。

---

### next_event_timeout

[コード例を見る](../../examples/System.IO/FileSystemWatcher.md#next_event_timeout)

```rust
pub fn next_event_timeout(&mut self, timeout: TimeSpan) -> IoResult<Option<WatchEvent>>
```

指定されたタイムアウト時間を上限として次の変更イベントの到着を同期で待機し、1 件返します。

* **引数：** `timeout` — 最大待機時間を表す [`TimeSpan`](../System/TimeSpan.md)。
* **戻り値：** イベントが取得できた場合は `Ok(Some(WatchEvent))`、タイムアウト期限に到達した場合は `Ok(None)`。
* **エラー条件 / 境界挙動：**
  * `timeout.is_negative()` が `true` の場合は `IoErrorKind::InvalidInput` を返します。
  * `timeout` が `0` ナノ秒の場合は [`try_next_event`](#try_next_event) に委譲します。
  * 待機中に別スレッドから [`close`](#close) が呼ばれた場合、または既に閉じられており内部キューが空の場合は `IoErrorKind::OperationCanceled` を返します。

---

### next_event

[コード例を見る](../../examples/System.IO/FileSystemWatcher.md#next_event)

```rust
pub fn next_event(&mut self) -> IoResult<WatchEvent>
```

次の変更イベントが到着するまで現在のスレッドをブロックして待機し、1 件返します。

* **引数：** なし（`&mut self`）。
* **戻り値：** 検出された [`WatchEvent`](./types/WatchEvent.md) を含む [`IoResult`](./types/IoError.md)。
* **エラー条件 / 境界挙動：**
  * 待機中または呼び出し前に [`close`](#close) が呼ばれて監視が終了した場合（内部キューが空のとき）は `IoErrorKind::OperationCanceled` を返します。

---

### next_event_async

[コード例を見る](../../examples/System.IO/FileSystemWatcher.md#next_event_async)

```rust
pub async fn next_event_async(&mut self) -> IoResult<WatchEvent>
```

次の変更イベントが到着するまで非同期で待機し、1 件返します。内部では `CancellationToken::none()` を渡して [`next_event_with_token_async`](#next_event_with_token_async) を呼び出します。

* **引数：** なし（`&mut self`）。
* **戻り値：** 検出された [`WatchEvent`](./types/WatchEvent.md) を含む [`IoResult`](./types/IoError.md)。
* **エラー条件 / 境界挙動：** [`close`](#close) により監視が閉じられた場合は `IoErrorKind::OperationCanceled` を返します。

---

### next_event_with_token_async

[コード例を見る](../../examples/System.IO/FileSystemWatcher.md#next_event_with_token_async)

```rust
pub async fn next_event_with_token_async(
    &mut self,
    token: &CancellationToken,
) -> IoResult<WatchEvent>
```

[`CancellationToken`](../System.Threading/types/CancellationToken.md) によるキャンセル監視付きで、次の変更イベントが到着するまで非同期で待機して 1 件返します。

* **引数：** `token` — キャンセル通知を受け取る [`CancellationToken`](../System.Threading/types/CancellationToken.md)。
* **戻り値：** 検出された [`WatchEvent`](./types/WatchEvent.md) を含む [`IoResult`](./types/IoError.md)。
* **エラー条件 / 境界挙動：**
  * 呼び出し時点または待機中に `token` がキャンセルされると、OS の待機ハンドル（Win32 `WatchCancel` イベント / Linux `eventfd`）を即座にシグナルしてワーカースレッドを停止させ、`IoErrorKind::OperationCanceled` を返します。キャンセル直前にワーカーが受信していたイベントは内部キューへ退避されるため、次回以降の受信で取りこぼしません。
  * [`close`](#close) により監視が閉じられている場合も `IoErrorKind::OperationCanceled` を返します。

---

### close

[コード例を見る](../../examples/System.IO/FileSystemWatcher.md#close)

```rust
pub fn close(&self)
```

ディレクトリ監視を終了し、別の呼び出しやタスクで待機中のイベント受信処理（同期・非同期を問わず）を即座に起床させます。

* **引数：** なし（`&self`）。共有参照 `&self` で呼び出せるため、`Arc<FileSystemWatcher>` や他スレッドからの停止通知にも使用できます。
* **戻り値：** なし（`()`）。
* **境界挙動：** 既に閉じられている場合に再度呼び出しても安全に無視されます。内部キューに残っている未読イベントを取り出した後は、すべての取得メソッドが `IoErrorKind::OperationCanceled` を返すようになります。
