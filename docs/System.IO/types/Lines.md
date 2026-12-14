[仕様トップ](../../index.md) > [System.IO](../index.md) > Lines ｜ [この型のコード例一覧へ](../../../examples/System.IO/types/Lines.md)

# Lines (`Lines<B>`)

[`BufRead::lines`](./BufRead.md#lines) が返す行単位イテレータ構造体です。内部リーダーから 1 行ずつ読み取り、各行末尾の改行文字（`\n` および `\r\n`）を自動的に取り除いた `IoResult<String>` を順に返します。

* **名前空間：** `dotrs::System::IO`（`dotrs::prelude` には含まれないため、`BufRead::lines` 経由で生成するか `dotrs::System::IO::Lines` を明示インポートして使用します）
* **対応する .NET 11 型：** `System.IO.StreamReader.ReadLine` の反復呼び出し / `File.ReadLines`
* **必要な Cargo Feature：** なし（常時有効）
* **導出トレイト：** `Debug`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **`Result<String, IoError>` を返す Rust イテレータ：** .NET の `File.ReadLines` は反復中に例外をスローしますが、`dotrs` の `Lines<B>` は `Iterator<Item = IoResult<String>>` を実装しており、`for line in reader.lines()` 内で `?` 演算子やパターンマッチにより安全にエラーハンドリングできます。
> * **CRLF / LF の統一除去：** [`BufRead::read_line`](./BufRead.md#read_line) 自体は末尾の `\n` / `\r\n` を保持しますが、`Lines<B>` は `next()` 内で末尾の `\n` と直前の `\r` を除去するため、Windows（CRLF）と Linux（LF）の改行差異を吸収して 1 行の内容だけを返します。
> * **UTF-8 不正の即時報告：** 有効な UTF-8 ではないバイト列を含む行に到達した場合は置換文字へ丸めず `Some(Err(IoError))`（`IoErrorKind::InvalidUtf8`）を返します。

---

## 型定義

```rust
#[derive(Debug)]
pub struct Lines<B> { /* 内部フィールド非公開 */ }
```

`Lines<B>` の生成は [`BufRead::lines(self)`](./BufRead.md#lines) を使用します。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `get_ref` | 独自拡張 | `&B` | 内部の `BufRead` リーダーへの不変参照を返します（`const fn`） | [例](../../../examples/System.IO/types/Lines.md#get_ref) |
| `get_mut` | 独自拡張 | `&mut B` | 内部の `BufRead` リーダーへの可変参照を返します | [例](../../../examples/System.IO/types/Lines.md#get_mut) |
| `into_inner` | 独自拡張 | `B` | イテレータを消費して内部の `BufRead` リーダーを取り出します | [例](../../../examples/System.IO/types/Lines.md#into_inner) |

---

## トレイト実装

* **`impl<B: BufRead> Iterator for Lines<B>`**（`type Item = IoResult<String>;`）
  * `next(&mut self) -> Option<IoResult<String>>`：内部リーダーに対して `read_line` を呼び出し、戻り値が `Ok(0)`（EOF）であれば `None` を返します。1 バイト以上読み取った場合は末尾の `\n` および直前の `\r` を除去して `Some(Ok(line))` を返します。I/O エラーまたは UTF-8 デコードエラー発生時は `Some(Err(e))` を返します。

---

## メソッド詳細

### get_ref
[コード例を見る](../../../examples/System.IO/types/Lines.md#get_ref)

```rust
pub const fn get_ref(&self) -> &B
```

イテレータが内部に保持している `BufRead` リーダーへの不変参照を返します。

* **引数：** なし
* **戻り値：** 内部リーダーへの参照 `&B`

### get_mut
[コード例を見る](../../../examples/System.IO/types/Lines.md#get_mut)

```rust
pub fn get_mut(&mut self) -> &mut B
```

イテレータが内部に保持している `BufRead` リーダーへの可変参照を返します。

* **引数：** なし
* **戻り値：** 内部リーダーへの可変参照 `&mut B`

### into_inner
[コード例を見る](../../../examples/System.IO/types/Lines.md#into_inner)

```rust
pub fn into_inner(self) -> B
```

`Lines<B>` イテレータを消費し、内部に保持していた `BufRead` リーダーの所有権を取り出して返します。特定行（例：空行やヘッダ終端）まで読み取った後に、残りをバイナリとして読み続けたい場合に便利です。

* **引数：** なし
* **戻り値：** 内部リーダー `B`
