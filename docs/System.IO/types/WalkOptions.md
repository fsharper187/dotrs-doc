[仕様トップ](../../index.md) > [System.IO](../index.md) > WalkOptions ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/WalkOptions.md)

# WalkOptions

`Directory::walk_dir_with_options` でディレクトリ配下を非再帰走査する際の動作（シンボリックリンク追従と最大階層深さ）を指定する設定構造体です。

* **名前空間：** `dotrs::System::IO::WalkOptions`
* **対応する .NET 11 型：** `System.IO.EnumerationOptions`（走査深さ・リンク追従設定に相当）
* **必要な Cargo Feature：** `fs`（既定で有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **走査オプションの簡潔化：** `.NET 11` の `EnumerationOptions` はワイルドカード一致・バッファサイズ・属性スキップ等を含むクラスですが、`dotrs` では `follow_symlinks` と `max_depth` のみに絞った軽量な `Copy` 値型として定義されています。
> * **循環シンボリックリンク保護の組み込み：** `follow_symlinks = true` の場合でも、走査エンジン側で訪問済みディレクトリ（`(dev, ino)` ペアまたは正規化パス）を記録して重複・循環ディレクトリの再訪を自動的に停止します。
> * **既定の深さ上限：** `WalkOptions::new()`（および `Default::default()`）の既定値は `follow_symlinks = false`、`max_depth = Some(256)` であり、極端に深い階層による予期せぬ長時間走査を防ぎます。

## フィールド一覧

| フィールド | 型 | 既定値 | 説明 |
| :--- | :--- | :--- | :--- |
| `follow_symlinks` | `bool` | `false` | ディレクトリを指すシンボリックリンク先を辿って配下を走査するかどうかを指定します。`true` の場合、訪問済みディレクトリの識別子または正規化パスを追跡して循環を防止します |
| `max_depth` | `Option<usize>` | `Some(256)` | 走査する最大階層深さを指定します。`Some(0)` では子エントリを走査せず空の `Vec` を返し、`Some(1)` ではルート直下（`depth = 1`）のみを返します。`None` を指定すると深さ上限なしで走査します |

## トレイト実装一覧

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 設定値のコピー・複製・デバッグ出力 |
| `PartialEq`, `Eq` | `follow_symlinks` と `max_depth` の完全一致による等価比較 |
| `Default` | `WalkOptions::new()` と同じ既定値（`follow_symlinks: false, max_depth: Some(256)`）を返します |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `EnumerationOptions()` コンストラクタ相当 | `Self` | 既定の走査オプションを生成 | [例](../../../examples/System.IO/types/WalkOptions.md#new) |

## メソッド詳細

### new

[コード例を見る](../../../examples/System.IO/types/WalkOptions.md#new)

```rust
pub const fn new() -> Self
```

既定の設定（`follow_symlinks: false`, `max_depth: Some(256)`）で `WalkOptions` を生成します。

* **引数：** なし。
* **戻り値：** 既定値で初期化された `WalkOptions`。`const fn` のため定数コンテキストでも構築できます。
