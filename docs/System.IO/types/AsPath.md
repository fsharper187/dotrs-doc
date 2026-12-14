[仕様トップ](../../index.md) > [System.IO](../index.md) > AsPath ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/AsPath.md)

# AsPath

文字列スライス・所有文字列・[`Path<'a>`](../Path.md)・[`PathBuf`](./PathBuf.md) を統一的なパス参照 [`Path<'_>`](../Path.md) として受け取るための変換トレイト `AsPath` です。`File`・`Directory`・`Path::join`・`PathBuf::push` などのパス入力引数で広く利用されています。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude::AsPath` でも再公開）
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張トレイト）
* **必要な Cargo Feature：** なし（常時有効）

```rust
pub trait AsPath {
    fn as_path(&self) -> Path<'_>;
}
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **オーバーロード不要の多態パス引数：** .NET では `string` と `ReadOnlySpan<char>` 等でメソッドオーバーロードを定義する必要がありますが、`dotrs` では `impl AsPath` を境界に指定するだけで、`"config.json"`（`&str`）・`String`・[`Path<'_>`](../Path.md)・[`PathBuf`](./PathBuf.md) およびそれらの参照を変換コストゼロで同一メソッドへ渡せます。
> * **Rust 標準 `AsRef<std::path::Path>` との相違：** `#![no_std]` 環境では `std::path::Path`（`OsStr` ベース）が存在しないため、UTF-8 文字列前提の独自トレイト `AsPath` を導入しています。

## 標準実装型一覧

| 実装型 | `as_path(&self)` の動作 |
| :--- | :--- |
| `str` | `Path::new(self)` を返却 |
| `&str` | `Path::new(self)` を返却 |
| `String` | `Path::new(self)` を返却 |
| `&String` | `Path::new(self)` を返却 |
| `Path<'_>` | `*self` をコピー返却 |
| `&Path<'_>` | `**self` をコピー返却 |
| `PathBuf` | `Path::new(self.as_str())` を返却 |
| `&PathBuf` | `Path::new(self.as_str())` を返却 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `as_path` | 独自拡張 | [`Path<'_>`](../Path.md) | 対象の値からゼロアロケーションで [`Path<'_>`](../Path.md) 参照を取得します | [例](../../../examples/System.IO/types/AsPath.md#as_path) |

## メソッド詳細

### as_path
[コード例を見る](../../../examples/System.IO/types/AsPath.md#as_path)

```rust
fn as_path(&self) -> Path<'_>
```

レシーバが保持しているパス文字列から借用スライス [`Path<'_>`](../Path.md) を生成して返します。メモリアロケーションや文字列の正規化は行いません。

* **引数：** なし
* **戻り値：** 元の文字列を参照する [`Path<'_>`](../Path.md)
* **境界挙動：** 独自のラッパー型に対して `impl AsPath for MyPathWrapper` を実装することで、`Path::join`・`File::open`・`Directory::create_all` 等へ直接渡せるようになります
