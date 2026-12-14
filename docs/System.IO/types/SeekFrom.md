[仕様トップ](../../index.md) > [System.IO](../index.md) > SeekFrom ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/SeekFrom.md)

# SeekFrom

[`Seek::seek`](./Seek.md#seek) へ渡すシーク基準位置とバイトオフセットの組を表す列挙型です。ファイルやインメモリカーソル（[`Cursor`](../Cursor.md) / [`SliceCursor`](../SliceCursor.md)）の現在位置を移動する際に使用します。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::SeekFrom` でも再公開）
* **対応する .NET 11 型：** `System.IO.SeekOrigin`（および `offset` 引数との組み合わせ）
* **必要な Cargo Feature：** なし（常時有効）
* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **基準位置とオフセットの統合：** .NET では `stream.Seek(long offset, SeekOrigin origin)` のように基準位置列挙体（`SeekOrigin::Begin` / `Current` / `End`）とオフセットを別々の引数で渡しますが、`dotrs` では各バリアントがオフセット値そのものをペイロードとして保持するため、不整合な組み合わせを型レベルで防げます。
> * **先頭基準は非負の `u64`：** `SeekFrom::Start(u64)` は先頭からの絶対オフセットであるため符号なし 64 bit 整数を採用しており、`SeekOrigin.Begin` に負数を渡して実行時例外になるミスをコンパイル時に防止します。

---

## 型定義・バリアント一覧

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum SeekFrom {
    Start(u64),
    End(i64),
    Current(i64),
}
```

| バリアント | ペイロード | 対応する .NET 11 基準 | 意味 |
| :--- | :--- | :--- | :--- |
| `Start` | `u64` | `SeekOrigin.Begin` | ストリーム先頭（オフセット `0`）からの絶対バイト位置を指定します |
| `End` | `i64` | `SeekOrigin.End` | ストリーム末尾（現在サイズ）からの相対バイトオフセットを指定します（通常は負数または `0`） |
| `Current` | `i64` | `SeekOrigin.Current` | 現在の読み書き位置からの相対バイトオフセット（正・負・`0`）を指定します |

> [!NOTE]
> `SeekFrom` に固有の公開メソッドはありません。[`Seek::seek`](./Seek.md#seek)・[`Seek::rewind`](./Seek.md#rewind)・[`Seek::stream_position`](./Seek.md#stream_position) と組み合わせて使用します。
