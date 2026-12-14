[仕様トップ](../../index.md) > [System.IO](../index.md) > FileSystemWatcherOptions ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/FileSystemWatcherOptions.md)

# FileSystemWatcherOptions

[`FileSystemWatcher`](../FileSystemWatcher.md) で OS カーネルレベルのフォルダ監視を開始する際の動作設定を指定する構造体です。

* **名前空間：** `dotrs::System::IO::FileSystemWatcherOptions`
* **対応する .NET 11 型：** `System.IO.FileSystemWatcher.IncludeSubdirectories` 等に相当する構築時設定
* **必要な Cargo Feature：** `fs-watch`（`fs` を含み、既定で有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **構築時オプションへの集約：** `.NET 11` の `FileSystemWatcher` は生成後に可変プロパティ（`IncludeSubdirectories`・`Filter`・`NotifyFilter` 等）を設定しますが、`dotrs` では監視開始前に不変設定として `FileSystemWatcherOptions` を構築し、[`FileSystemWatcher::create`](../FileSystemWatcher.md#create) へ渡します。
> * **`const fn` 対応の軽量値型：** すべての生成・設定メソッドが `const fn` であり、定数コンテキストでの構築にも対応しています。

## フィールド一覧

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `recursive` | `bool` | `true` | サブディレクトリ配下の変更も再帰的に監視するかどうかを指定します。`false` にすると監視ルート直下の変更のみが通知されます |

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 設定値のコピー・複製・デバッグ出力 |
| `PartialEq`, `Eq` | `recursive` フィールドの一致による等価比較 |
| `Default` | `FileSystemWatcherOptions::new()` と同一の既定値（`recursive: true`）を返します |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | なし（dotrs 独自構築API） | `Self` | 既定値（`recursive = true`）でオプションを生成 | [例](../../../examples/System.IO/types/FileSystemWatcherOptions.md#new) |
| `with_recursive` | `IncludeSubdirectories` プロパティ相当 | `Self` | 再帰監視フラグを設定したオプションを返却 | [例](../../../examples/System.IO/types/FileSystemWatcherOptions.md#with_recursive) |

## メソッド詳細

### new

[コード例を見る](../../../examples/System.IO/types/FileSystemWatcherOptions.md#new)

```rust
pub const fn new() -> Self
```

既定値（`recursive = true`）で `FileSystemWatcherOptions` を生成します。

* **引数：** なし。
* **戻り値：** 既定値で初期化された `FileSystemWatcherOptions`。

---

### with_recursive

[コード例を見る](../../../examples/System.IO/types/FileSystemWatcherOptions.md#with_recursive)

```rust
pub const fn with_recursive(mut self, recursive: bool) -> Self
```

`recursive` フィールドを更新した `FileSystemWatcherOptions` を返します。

* **引数：** `recursive` — サブディレクトリを再帰監視する場合は `true`、ルート直下のみ監視する場合は `false`。
* **戻り値：** 更新された `FileSystemWatcherOptions`。
