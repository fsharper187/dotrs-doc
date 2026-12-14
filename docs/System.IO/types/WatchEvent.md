[仕様トップ](../../index.md) > [System.IO](../index.md) > WatchEvent ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/WatchEvent.md)

# WatchEvent / WatchEventKind

[`PollingWatcher`](../PollingWatcher.md) および [`FileSystemWatcher`](../FileSystemWatcher.md) のフォルダ監視で検出された変更イベントを表す型群です。変更種別を示す列挙型 `WatchEventKind` と、対象パス・旧パスを保持する構造体 `WatchEvent` で構成されます。

* **名前空間：** `dotrs::System::IO::WatchEvent` / `dotrs::System::IO::WatchEventKind`
* **対応する .NET 11 型：** `System.IO.WatcherChangeTypes`（`WatchEventKind`）、`System.IO.FileSystemEventArgs` / `System.IO.RenamedEventArgs`（`WatchEvent`）
* **必要な Cargo Feature：** `fs`（既定で有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **継承階層から単一値型への統合：** `.NET 11` では `FileSystemEventArgs` を基底クラスとして `RenamedEventArgs` が派生しますが、`dotrs` では `old_path: Option<PathBuf>` を持つ単一の値型 `WatchEvent` に統合されています。
> * **非ビットフラグ列挙型：** `.NET 11` の `WatcherChangeTypes` はビットフラグ（`[Flags]`）として定義され `Changed` や `All` を持ちますが、`dotrs` の `WatchEventKind` は単一の変更種別を表す 4 バリアント（`Created` / `Modified` / `Removed` / `Renamed`）の Rust 列挙型です。
> * **監視方式ごとの `Renamed` の扱い：** カーネル通知を用いる [`FileSystemWatcher`](../FileSystemWatcher.md) はリネーム時に `WatchEventKind::Renamed` と `old_path: Some(...)` を生成します。一方、スナップショット差分を用いる [`PollingWatcher`](../PollingWatcher.md) はリネームを `Removed` と `Created` の組み合わせとして報告するため、`Renamed` を生成しません。

## WatchEventKind バリアント一覧

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum WatchEventKind {
    Created,
    Modified,
    Removed,
    Renamed,
}
```

| バリアント | 意味 | `old_path` の状態 |
| :--- | :--- | :--- |
| `Created` | ファイルまたはディレクトリが新規作成された、または監視ルート外から移動してきた | `None` |
| `Modified` | ファイルの内容またはサイズ・更新日時が変更された | `None` |
| `Removed` | ファイルまたはディレクトリが削除された、または監視ルート外へ移動した | `None` |
| `Renamed` | 監視ルート内でファイルまたはディレクトリの名前・パスが変更された（[`FileSystemWatcher`](../FileSystemWatcher.md) のみ） | `Some(旧パス)` |

### WatchEventKind トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | バリアントのコピー・複製・デバッグ出力 |
| `PartialEq`, `Eq`, `Hash` | バリアント同値性判定および `HashSet` / `Dictionary` キーとしての利用 |

---

## WatchEvent フィールド一覧

```rust
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct WatchEvent {
    pub kind: WatchEventKind,
    pub path: PathBuf,
    pub old_path: Option<PathBuf>,
}
```

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `kind` | `WatchEventKind` | 検出された変更イベントの種別 |
| `path` | [`PathBuf`](../Path.md) | 変更対象のエントリのパス（`Renamed` の場合は変更後の新しいパス） |
| `old_path` | `Option<PathBuf>` | `WatchEventKind::Renamed` における変更前の旧パス。それ以外の種別では常に `None` |

### WatchEvent トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Debug` | イベント値の複製・デバッグ出力 |
| `PartialEq`, `Eq` | `kind`・`path`・`old_path` の全フィールド一致による等価比較 |
