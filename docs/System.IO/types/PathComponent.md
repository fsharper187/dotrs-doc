[仕様トップ](../../index.md) > [System.IO](../index.md) > PathComponent ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/PathComponent.md)

# PathComponent (`PathComponent<'a>`, `PathComponents<'a>`)

[`Path::components`](../Path.md#components) および [`PathBuf::components`](./PathBuf.md#components) が返すパス要素イテレータ `PathComponents<'a>` と、各要素を表す列挙型 `PathComponent<'a>` です。Windows 形式（`\`・ドライブプレフィックス・UNC パス）と POSIX 形式（`/`）の双方を OS 非依存で統一走査します。

* **名前空間：** `dotrs::System::IO`
* **対応する .NET 11 型：** なし（`dotrs` 独自拡張。Rust 標準 `std::path::Component` / `std::path::Components` の UTF-8 クロスプラットフォーム正規化版に相当）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **OS を問わないドライブ / UNC / 区切り統一解析：** Windows だけでなく Linux 上で実行した場合でも、`"D:\\a//./b\\..\\file.txt"` や `"\\\\srv\\share\\dir"` といったパスを `Prefix` / `RootDir` / `ParentDir` / `Normal` として正確に分解します。
> * **走査時の `.` と連続区切りの自動正規化：** パスの先頭に出現する `.`（例：`"./x/y"`）のみ `CurDir` を出力し、パス途中の `./`（例：`"a/./b"`）および連続区切り（`//` や `\\`）や末尾区切りは走査時に自動的に読み飛ばされます。
> * **`as_path` / `as_str` による残余パス取得：** 途中まで走査した残りの未走査パス文字列を `as_str()` / `as_path()` でゼロコピー取得できます（[`Path::strip_prefix`](../Path.md#strip_prefix) 内部でも活用されています）。

---

## 型定義・バリアント一覧

### `PathComponent<'a>`

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub enum PathComponent<'a> {
    Prefix(&'a str),
    RootDir,
    CurDir,
    ParentDir,
    Normal(&'a str),
}
```

* **導出トレイト：** `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`

| バリアント | ペイロード | 説明 |
| :--- | :--- | :--- |
| `Prefix` | `&'a str` | Windows ドライブレター（例：`"D:"`）または UNC サーバー・共有名プレフィックス（例：`"\\\\srv\\share"`） |
| `RootDir` | なし | ルートディレクトリ区切り（`/` または `\`。UNC パスでは `Prefix` の直後に必ず 1 回出力されます） |
| `CurDir` | なし | カレントディレクトリ要素（`.`）。パス先頭に出現した場合に出力されます |
| `ParentDir` | なし | 親ディレクトリ要素（`..`） |
| `Normal` | `&'a str` | 通常のディレクトリ名またはファイル名セグメント |

### `PathComponents<'a>`

```rust
#[derive(Clone, Debug)]
pub struct PathComponents<'a> { /* 内部フィールド非公開 */ }
```

* **実装トレイト：** `Clone`, `Debug`, `Iterator<Item = PathComponent<'a>>`, `FusedIterator`

---

## メソッド一覧

| 型 | メソッド | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `PathComponents<'a>` | `as_path` | [`Path<'a>`](../Path.md) | まだ走査していない残余パスを [`Path<'a>`](../Path.md) として返します | [例](../../../examples/System.IO/types/PathComponent.md#path_components_as_path) |
| `PathComponents<'a>` | `as_str` | `&'a str` | まだ走査していない残余パス文字列スライスを返します | [例](../../../examples/System.IO/types/PathComponent.md#path_components_as_str) |
| `PathComponents<'a>` | `next` (`Iterator`) | `Option<PathComponent<'a>>` | 次の論理パスコンポーネントを取り出します | [例](../../../examples/System.IO/types/PathComponent.md#path_components_next) |

---

## メソッド詳細

### path_components_as_path
[コード例を見る](../../../examples/System.IO/types/PathComponent.md#path_components_as_path)

```rust
// PathComponents<'a>
pub fn as_path(&self) -> Path<'a>
```

まだ `next()` で取り出していない残余パス文字列をラップした [`Path<'a>`](../Path.md) を返します（`Path::new(self.as_str())`）。

* **引数：** なし
* **戻り値：** 未走査部分の [`Path<'a>`](../Path.md)

### path_components_as_str
[コード例を見る](../../../examples/System.IO/types/PathComponent.md#path_components_as_str)

```rust
// PathComponents<'a>
pub fn as_str(&self) -> &'a str
```

まだ `next()` で取り出していない残余パス文字列スライスを返します。

* **引数：** なし
* **戻り値：** 未走査部分の文字列スライス `&'a str`
* **境界挙動：** 走査途中で本体セグメント状態にある場合は末尾の余分な区切り文字（`/` や `\`）を取り除いた文字列を返します。終端まで走査完了した後は空文字列 `""` を返します

### path_components_next
[コード例を見る](../../../examples/System.IO/types/PathComponent.md#path_components_next)

```rust
// impl<'a> Iterator for PathComponents<'a>
fn next(&mut self) -> Option<PathComponent<'a>>
```

先頭から順に次の論理パスコンポーネントを 1 つ取り出します。`FusedIterator` を実装しているため、一度 `None` を返した後は何度呼び出しても `None` を返します。

* **引数：** なし
* **戻り値：** 次のコンポーネント `Some(PathComponent<'a>)`（終端到達時または空パス時は `None`）
* **境界挙動：**
  * 空文字列 `""` に対しては最初から `None` を返します。
  * `"\\\\srv\\share\\dir"` のような UNC パスは `Prefix("\\\\srv\\share")` → `RootDir` → `Normal("dir")` の順に返します。
  * `"D:foo\\bar"` のようなドライブ相対パスは `RootDir` を挟まず `Prefix("D:")` → `Normal("foo")` → `Normal("bar")` の順に返します。
