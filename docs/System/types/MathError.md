[仕様トップ](../../index.md) > [System](../index.md) > MathError ｜ [この型のコード例一覧へ](../../../examples/System/types/MathError.md)

# MathError / MathErrorKind

`Math` および `System::Numerics` などの数学演算・数値解析 API で発生した失敗情報とその分類を表すエラー型です。

* **名前空間：** `dotrs::System::MathError`, `dotrs::System::MathErrorKind`（`dotrs::prelude` には含まれないため明示的にインポートします）
* **対応する .NET 11 型：** 独自拡張（.NET 11 の `ArgumentOutOfRangeException` / `DivideByZeroException` / `OverflowException` / `FormatException` / `ArithmeticException` 等の例外を `#![no_std]` 向けに構造化したエラー型）
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **.NET 11 からの仕様変更・相違点・設計方針**
> * **例外スローから `Result<T, MathError>` への置換：** `.NET` ではゼロ除算・オーバーフロー・定義域エラー等で例外を送出しますが、`dotrs` ではパニックを発生させず、`Result<T, MathError>` の `Err` 値として呼び出し元へ返却します。
> * **ヒープ確保ゼロ・`const fn` 対応：** メッセージを `&'static str` として保持し、内部フィールドは非公開です。`Copy` を実装しており、ヒープアロケーションなしで `const` コンテキストでも構築・検査できます。
> * **`Display` 出力形式：** `Display` 実装は `数学演算エラー: <message>` の形式で日本語メッセージを出力します。
> * **共通エラー分類：** `Math` の `try_clamp`・`div_rem_i32`・`div_rem_i64`・`div_rem_i128` に加え、`numerics` Feature 有効時の `System::Numerics` 名前空間（行列分解・大整数演算・文字列パース等）でも同じ `MathError` / `MathErrorKind` が使用されます。

---

## 定義

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum MathErrorKind {
    DomainError,
    DivideByZero,
    Overflow,
    InvalidRange,
    SingularMatrix,
    FormatError,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct MathError {
    kind: MathErrorKind,
    message: &'static str,
}
```

`MathError` のフィールド（`kind`, `message`）は非公開のため、構築には [`MathError::new`](#matherror_new)、参照には [`MathError::kind`](#matherror_kind) および [`MathError::message`](#matherror_message) を使用します。

---

## バリアント一覧

### matherrorkind_usage

[コード例を見る](../../../examples/System/types/MathError.md#matherrorkind_usage)

`MathErrorKind` は数学演算・数値解析で発生し得るエラーの種別を表す全 6 バリアントの列挙型です。`match` 式で網羅的に分岐してエラー種別ごとの復旧・通知処理を実装できます。

| バリアント | 説明 | 主な発生例 |
| :--- | :--- | :--- |
| `DomainError` | 関数の定義域外の引数が渡されたことを表します。 | 負数に対する平方根や無効な数学パラメータ（数値解析 API 等） |
| `DivideByZero` | ゼロ除算が発生したことを表します。 | [`Math::div_rem_i32`](../Math.md#div_rem_i32) / [`Math::div_rem_i64`](../Math.md#div_rem_i64) / [`Math::div_rem_i128`](../Math.md#div_rem_i128) で除数 `b == 0` |
| `Overflow` | 演算結果が表現範囲を超過（オーバーフロー）したことを表します。 | `div_rem_i32(i32::MIN, -1)`・`div_rem_i64(i64::MIN, -1)`・`div_rem_i128(i128::MIN, -1)` |
| `InvalidRange` | 引数の範囲指定または幾何パラメータが不正であることを表します。 | [`Math::try_clamp`](../Math.md#try_clamp) で `min > max` |
| `SingularMatrix` | 特異行列のため逆行列または分解が存在しないことを表します。 | `System::Numerics` の逆行列算出等で非正則行列が渡された場合 |
| `FormatError` | 数値文字列またはバイト列の形式が不正であることを表します。 | 数値解析・多倍長整数等のパース失敗時 |

---

## トレイト実装

### `MathError`

| トレイト | 振る舞い |
| :--- | :--- |
| `Clone`, `Copy` | 種別と静的文字列参照を値コピーとして軽量に複製 |
| `Debug` | 構造体とフィールド内容をデバッグ出力 |
| `PartialEq`, `Eq` | `kind` と `message` の双方で等値比較 |
| `core::fmt::Display` | `数学演算エラー: {message}` 形式で出力 |
| `core::error::Error` | 標準エラートレイトを実装（`?` 演算子や汎用エラー変換に対応） |

> `MathError` は `Hash` および `Default` を実装していません。エラー種別をハッシュキーに使う場合は [`kind()`](#matherror_kind) が返す `MathErrorKind` を使用してください。

### `MathErrorKind`

| トレイト | 振る舞い |
| :--- | :--- |
| `Clone`, `Copy` | バリアント値を軽量に複製 |
| `Debug` | バリアント名をデバッグ出力 |
| `PartialEq`, `Eq` | エラー種別の一致比較 |
| `Hash` | ハッシュ集合・辞書のキーとして利用可能 |

> `MathErrorKind` は `Default`・`Display`・`core::error::Error` を実装していません。人間向けのメッセージ表示には `MathError` の `Display` または [`MathError::message`](#matherror_message) を使用してください。

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `MathError::new` | 独自拡張 | `MathError` | 指定された種別と静的メッセージから `MathError` を生成する | [例](../../../examples/System/types/MathError.md#matherror_new) |
| `MathError::kind` | 独自拡張 | `MathErrorKind` | 格納されているエラー種別を返す | [例](../../../examples/System/types/MathError.md#matherror_kind) |
| `MathError::message` | `Exception.Message` 相当 | `&'static str` | 格納されている静的エラーメッセージを返す | [例](../../../examples/System/types/MathError.md#matherror_message) |

---

## メソッド詳細

### matherror_new

[コード例を見る](../../../examples/System/types/MathError.md#matherror_new)

```rust
pub const fn new(kind: MathErrorKind, message: &'static str) -> Self
```

指定された [`MathErrorKind`](#matherrorkind_usage) と静的文字列参照から新しい `MathError` を生成します。`const fn` のため、コンパイル時定数としても構築できます。

* **引数：**
  * `kind: MathErrorKind` — エラーの分類種別
  * `message: &'static str` — エラーの原因を説明する静的文字列（空文字列も許容）
* **戻り値：** 指定した種別とメッセージを保持する `MathError`
* **エラー・境界挙動：** パニックせず、ヒープアロケーションも行いません。`Display` 出力時には先頭に `"数学演算エラー: "` が付与されます。

### matherror_kind

[コード例を見る](../../../examples/System/types/MathError.md#matherror_kind)

```rust
pub const fn kind(&self) -> MathErrorKind
```

`MathError` に格納されているエラー種別（[`MathErrorKind`](#matherrorkind_usage)）を返します。`const fn` です。

* **引数：**
  * `&self` — 対象の `MathError` 参照
* **戻り値：** 保持している `MathErrorKind` のコピー
* **エラー・境界挙動：** パニックせず、常に `self` の構築時に指定されたバリアントを返します。

### matherror_message

[コード例を見る](../../../examples/System/types/MathError.md#matherror_message)

```rust
pub const fn message(&self) -> &'static str
```

`MathError` に格納されている静的エラーメッセージを返します。`const fn` です。

* **引数：**
  * `&self` — 対象の `MathError` 参照
* **戻り値：** 保持している `&'static str` メッセージ（`"数学演算エラー: "` 接頭辞は含まれません）
* **エラー・境界挙動：** パニックせず、`MathError::new` またはライブラリ関数が設定した元の文字列スライスをそのまま返します。

---

## 関連 API

* [`Math::try_clamp`](../Math.md#try_clamp)
* [`Math::div_rem_i32`](../Math.md#div_rem_i32)
* [`Math::div_rem_i64`](../Math.md#div_rem_i64)
* [`Math::div_rem_i128`](../Math.md#div_rem_i128)
