[仕様トップ](../index.md) > [System.Collections](./index.md) > AsciiIgnoreCase ｜ [このクラスのコード例一覧へ](../../examples/System.Collections/AsciiIgnoreCase.md)

# AsciiIgnoreCase

文字列型 `S`（`String` や `&str` 等）をラップし、元の文字ケースを保持したまま ASCII 大文字・小文字（`A`〜`Z` / `a`〜`z`）を区別せずに等価比較・順序比較・ハッシュ化を行う `#[repr(transparent)]` ラッパー型です。HTTP ヘッダ名や設定キーなど、ロケール非依存の大文字・小文字非区別キーを [`Dictionary`](./Dictionary.md)・[`OrderedDictionary`](./OrderedDictionary.md)・[`HashSet`](./HashSet.md)・`SortedDictionary` 等で扱う際に使用します。

* **名前空間：** `dotrs::System::Collections`（`dotrs::prelude::AsciiIgnoreCase` でも再公開）
* **対応する .NET 11 型：** `System.StringComparer.OrdinalIgnoreCase`
* **必要な Cargo Feature：** なし（常時有効）
* **レイアウト：** `#[repr(transparent)] pub struct AsciiIgnoreCase<S>(pub S);`
* **関連型：** [`Dictionary`](./Dictionary.md), [`HashSet`](./HashSet.md), [`OrderedDictionary`](./OrderedDictionary.md)

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **コンパレータ委譲ではなくラッパー型による型安全設計：** .NET の `Dictionary<string, V>(StringComparer.OrdinalIgnoreCase)` のように辞書インスタンスへ比較器を渡す設計ではなく、キー型自体を `AsciiIgnoreCase<String>` や `AsciiIgnoreCase<&str>` にすることで、大文字・小文字を区別しないことが型シグネチャ上で明示されます。
> * **ロケール（`CultureInfo`）非依存・ASCII 規則固定：** 非 ASCII 文字（Unicode 文字）は大文字・小文字変換せずバイト単位で厳密比較します。`PartialOrd` / `Ord` / `Hash` は各バイトに `u8::to_ascii_lowercase()` を適用した結果に基づきます。
> * **異種文字列型との直接比較（`PartialEq<AsciiIgnoreCase<T>>` / `PartialOrd<AsciiIgnoreCase<T>>`）：** `AsciiIgnoreCase<String>` と `AsciiIgnoreCase<&str>` のように内部型 `S` と `T` が異なっていても、`AsRef<str>` を実装していれば直接 `==` や `<` で比較できます。
> * **元の文字列（大文字・小文字）を保持：** `Display` や `as_str` / `into_inner` / `.0` で取り出した文字列は小文字化されず、最初に格納された表記をそのまま保持します。
> * **`Dictionary` / `HashSet` でのゼロ確保 `&str` 専用 API：** `Dictionary<AsciiIgnoreCase<String>, V>` には `insert_str` / `try_add_str` / `get_str` / `try_get_str` / `get_or_str` / `get_mut_str` / `contains_key_str` / `remove_str`、`HashSet<AsciiIgnoreCase<String>>` には `insert_str` / `contains_str` / `remove_str` が実装されており、`String` へのコピー確保なしで検索・操作できます。

## フィールド一覧

| フィールド | 型 | 説明 |
| :--- | :--- | :--- |
| `0` | `pub S` | ラップされた内部文字列値（タプル構造体フィールド。パターンマッチや `.0` で直接アクセス可能） |

## 実装トレイト一覧

| トレイト | 型制約 | 動作概要 |
| :--- | :--- | :--- |
| `Clone` | `S: Clone` | 内部文字列を複製 |
| `Copy` | `S: Copy` | `&str` 等をラップしている場合にコピー可能 |
| `Default` | `S: Default` | `S::default()` をラップして生成 |
| `fmt::Debug` | `S: fmt::Debug` | `AsciiIgnoreCase(...)` 形式で出力 |
| `fmt::Display` | `S: AsRef<str>` | 保持している元の文字列をそのまま出力 |
| `PartialEq<AsciiIgnoreCase<T>>` | `S: AsRef<str>, T: AsRef<str>` | `eq_ignore_ascii_case` による ASCII 大文字・小文字非区別比較 |
| `Eq` | `S: AsRef<str>` | 同値関係のマーカー実装 |
| `PartialOrd<AsciiIgnoreCase<T>>` | `S: AsRef<str>, T: AsRef<str>` | `to_ascii_lowercase()` 変換後のバイト列辞書順比較 |
| `Ord` | `S: AsRef<str>` | `to_ascii_lowercase()` 変換後のバイト列全順序比較 |
| `Hash` | `S: AsRef<str>` | 各バイトの `to_ascii_lowercase()` と終端マーカー `0xFFu8` をハッシュ化 |
| `AsRef<str>` | `S: AsRef<str>` | 内部文字列の `&str` スライスを返却 |
| `From<S>` | なし | `AsciiIgnoreCase::from(s)` による変換構築 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | 独自拡張 | `Self` | 文字列をラップした `AsciiIgnoreCase<S>` を生成します（`const fn`） | [例](../../examples/System.Collections/AsciiIgnoreCase.md#new) |
| `into_inner` | 独自拡張 | `S` | ラッパーを消費して内部値 `S` を取り出します | [例](../../examples/System.Collections/AsciiIgnoreCase.md#into_inner) |
| `as_str` | 独自拡張 | `&str` | 内部文字列への `&str` 参照を返します | [例](../../examples/System.Collections/AsciiIgnoreCase.md#as_str) |

## メソッド詳細

### new
[コード例を見る](../../examples/System.Collections/AsciiIgnoreCase.md#new)

```rust
pub const fn new(inner: S) -> Self
```

指定した文字列値 `inner` をラップした `AsciiIgnoreCase<S>` を生成します。`const fn` であるため、`AsciiIgnoreCase<&'static str>` の定数定義にも利用できます。

* **引数：**
  * `inner: S` — ラップする文字列値（`String`、`&str` 等）
* **戻り値：** `AsciiIgnoreCase(inner)`

### into_inner
[コード例を見る](../../examples/System.Collections/AsciiIgnoreCase.md#into_inner)

```rust
pub fn into_inner(self) -> S
```

`AsciiIgnoreCase<S>` の所有権を消費し、内部に保持していた値 `S`（元の文字ケースを保持した値）を取り出します。

* **引数：** なし（`self` をムーブ）
* **戻り値：** 内部に格納されていた値 `S`

### as_str
[コード例を見る](../../examples/System.Collections/AsciiIgnoreCase.md#as_str)

```rust
pub fn as_str(&self) -> &str
where
    S: AsRef<str>
```

内部に保持している元の文字列への `&str` スライス参照を返します。

* **引数：** なし
* **戻り値：** 元の表記を保持した `&str`
