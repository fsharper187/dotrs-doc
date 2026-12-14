[仕様トップ](../../index.md) > [System.Net.Http](../index.md) > HeaderValues ｜ [この型のコード例一覧へ](../../../examples/System.Net.Http/types/HeaderValues.md)

# HeaderValues

[`HttpHeaders`](../HttpHeaders.md) の `get_all` メソッドが返す、特定のヘッダー名に一致する全ヘッダー値を順次取り出すための借用イテレータ `HeaderValues<'a>` です。

* **名前空間：** `dotrs::System::Net::Http`
* **対応する .NET 11 型：** `System.Net.Http.Headers.HttpHeaders.GetValues` の戻り値（`IEnumerable<string>`）
* **必要な Cargo Feature：** `net`
* **導出・実装トレイト：** `Clone`, `Debug`, `Iterator<Item = &'a str>`

```rust
#[derive(Clone, Debug)]
pub struct HeaderValues<'a> { /* 内部フィールド非公開 */ }
```

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **ゼロアロケーション借用イテレータ：** .NET の `GetValues` は対象ヘッダーが存在しない場合に `InvalidOperationException` をスローし、存在時はコレクションを確保して返しますが、`dotrs` の `HeaderValues<'a>` は `HttpHeaders` の内部スライスと検索名 `&'a str` への参照を保持するだけで追加割り当てを行いません。一致するヘッダーが無い場合は単に 0 要素のイテレータとして `None` を返します。
> * **ASCII 大文字・小文字非区別の一致判定：** `Set-Cookie` と `set-cookie` のように大文字・小文字表記が混在して追加された複数ヘッダーも、すべて登録順に列挙します。
> * **標準 `Iterator` トレイト実装：** `Item = &'a str` の `Iterator` を実装しており、`for` ループ・`.collect()`・`.count()`・`.next()` 等でそのまま利用できます（`ExactSizeIterator` や `DoubleEndedIterator` は未実装です）。

## 実装トレイト

| トレイト | 関連型 / 挙動の概要 |
| :--- | :--- |
| `Clone`, `Debug` | イテレータの現在位置ごと軽量に複製およびデバッグ出力できます。 |
| `Iterator` | `type Item = &'a str`。ヘッダー名が ASCII 大文字・小文字非区別で一致するエントリの値スライスを登録順に返します。 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `next` | `IEnumerator<string>.MoveNext` / `Current` | `Option<&'a str>` | 一致する次のヘッダー値スライスを取得します | [例](../../../examples/System.Net.Http/types/HeaderValues.md#next) |

## メソッド詳細

### next
[コード例を見る](../../../examples/System.Net.Http/types/HeaderValues.md#next)

```rust
// impl<'a> Iterator for HeaderValues<'a>
fn next(&mut self) -> Option<&'a str>
```

内部のヘッダーエントリ列を先頭から順に進め、`eq_ignore_ascii_case` で指定名と一致した次のエントリの値（`&'a str`）を返します。終端に達した場合は `None` を返します。

* **引数：** なし
* **戻り値：** 一致する次のヘッダー値スライス `Option<&'a str>`
