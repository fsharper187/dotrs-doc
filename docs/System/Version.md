[仕様トップ](../index.md) > [System](./index.md) > Version ｜ [このクラスのコード例一覧へ](../../examples/System/Version.md)

# Version

2〜4 要素の数値バージョン番号（`major.minor[.build[.revision]]`）を表す不変の値型です。コンポーネント数やソフトウェアリリースのバージョン表記・比較・パースに使用します。

* **名前空間：** `dotrs::System`（`dotrs::prelude` にも再公開）
* **対応する .NET 11 型：** `System.Version`
* **必要な Cargo Feature：** `なし（常時有効）`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **符号なし 32 ビット整数と `Option<u32>` 表現：** `.NET` の `System.Version` は各要素を `int`（`i32`）で保持し、未指定の `Build`・`Revision` を `-1` で表しますが、`dotrs` では各要素を `u32`、未指定の `build`・`revision` を `Option<u32>`（`None`）で表現します。
> * **例外廃止と Panic-Free 構文解析：** `FormatException` / `OverflowException` / `ArgumentOutOfRangeException` の代わりに、[`VersionParseError`](./types/VersionParseError.md) を返す `parse` / `FromStr` および `Option<Version>` を返す `try_parse` を提供します。前後の空白は `trim()` で除去され、符号付き表記（`+1` や `-1`）は `VersionParseError::InvalidNumber` として拒否されます。
> * **要素数の明示：** 2 要素は `Version::new`、3 要素は `Version::with_build`、4 要素は `Version::with_revision` で生成します。Semantic Versioning 2.0.0（プレリリース識別子やビルドメタデータ）が必要な場合は [`SemVer`](./SemVer.md) を使用してください。

## 実装トレイト

| トレイト | 挙動の概要 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | 値コピーおよびデバッグ出力に対応します。 |
| `PartialEq`, `Eq`, `Hash` | `major`, `minor`, `build`, `revision`（`Option<u32>` を含む 4 要素すべて）の一致で比較・ハッシュ化します。`1.2` と `1.2.0` は等価ではありません。 |
| `Ord`, `PartialOrd` | `major` → `minor` → `build` → `revision` の順に辞書式比較します。`Option` の大小により `None < Some(0)` となるため、`1.2 < 1.2.0 < 1.2.0.0 < 1.2.0.1` の順で比較されます。 |
| `core::fmt::Display` | 保持要素数に応じて `"{major}.{minor}"`、`"{major}.{minor}.{build}"`、または `"{major}.{minor}.{build}.{revision}"` を出力します。 |
| `core::str::FromStr` | `Err = VersionParseError` として `Version::parse(s)` に委譲します。 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `Version(int, int)` | `Version` | メジャー・マイナー番号から 2 要素の `Version` を生成 | [例](../../examples/System/Version.md#new) |
| `with_build` | `Version(int, int, int)` | `Version` | ビルド番号を含む 3 要素の `Version` を生成 | [例](../../examples/System/Version.md#with_build) |
| `with_revision` | `Version(int, int, int, int)` | `Version` | リビジョン番号を含む 4 要素の `Version` を生成 | [例](../../examples/System/Version.md#with_revision) |
| `major` | `Major` | `u32` | メジャー番号を取得 | [例](../../examples/System/Version.md#major) |
| `minor` | `Minor` | `u32` | マイナー番号を取得 | [例](../../examples/System/Version.md#minor) |
| `build` | `Build` | `Option<u32>` | ビルド番号を取得 | [例](../../examples/System/Version.md#build) |
| `revision` | `Revision` | `Option<u32>` | リビジョン番号を取得 | [例](../../examples/System/Version.md#revision) |
| `parse` | `Version.Parse` | `Result<Version, VersionParseError>` | バージョン文字列を構文解析 | [例](../../examples/System/Version.md#parse) |
| `try_parse` | `Version.TryParse` | `Option<Version>` | バージョン文字列を構文解析し失敗時は `None` を返却 | [例](../../examples/System/Version.md#try_parse) |

## メソッド詳細

### new
[コード例を見る](../../examples/System/Version.md#new)

```rust
pub const fn new(major: u32, minor: u32) -> Self
```

メジャー番号とマイナー番号のみを持つ 2 要素の `Version` を生成します。`build` および `revision` は `None` に初期化されます。`const fn` であるため定数コンテキストでも使用できます。

* **引数：** `major`（メジャー番号）、`minor`（マイナー番号）
* **戻り値：** 2 要素の `Version`
* **境界挙動：** `u32` の全範囲（`0..=u32::MAX`）を受け付けます。

### with_build
[コード例を見る](../../examples/System/Version.md#with_build)

```rust
pub const fn with_build(major: u32, minor: u32, build: u32) -> Self
```

ビルド番号を含む 3 要素の `Version` を生成します。`revision` は `None` に初期化されます。

* **引数：** `major`（メジャー番号）、`minor`（マイナー番号）、`build`（ビルド番号）
* **戻り値：** 3 要素の `Version`
* **境界挙動：** `u32` の全範囲（`0..=u32::MAX`）を受け付けます。

### with_revision
[コード例を見る](../../examples/System/Version.md#with_revision)

```rust
pub const fn with_revision(major: u32, minor: u32, build: u32, revision: u32) -> Self
```

リビジョン番号を含む 4 要素の `Version` を生成します。

* **引数：** `major`（メジャー番号）、`minor`（マイナー番号）、`build`（ビルド番号）、`revision`（リビジョン番号）
* **戻り値：** 4 要素の `Version`
* **境界挙動：** `u32` の全範囲（`0..=u32::MAX`）を受け付けます。

### major
[コード例を見る](../../examples/System/Version.md#major)

```rust
pub const fn major(&self) -> u32
```

メジャー番号を返します。

* **引数：** なし（`&self`）
* **戻り値：** メジャー番号（`u32`）

### minor
[コード例を見る](../../examples/System/Version.md#minor)

```rust
pub const fn minor(&self) -> u32
```

マイナー番号を返します。

* **引数：** なし（`&self`）
* **戻り値：** マイナー番号（`u32`）

### build
[コード例を見る](../../examples/System/Version.md#build)

```rust
pub const fn build(&self) -> Option<u32>
```

ビルド番号を返します。2 要素として生成またはパースされた場合は `None` を返します。

* **引数：** なし（`&self`）
* **戻り値：** `Some(u32)` または未設定時は `None`

### revision
[コード例を見る](../../examples/System/Version.md#revision)

```rust
pub const fn revision(&self) -> Option<u32>
```

リビジョン番号を返します。2 要素または 3 要素として生成・パースされた場合は `None` を返します。

* **引数：** なし（`&self`）
* **戻り値：** `Some(u32)` または未設定時は `None`

### parse
[コード例を見る](../../examples/System/Version.md#parse)

```rust
pub fn parse(text: &str) -> Result<Self, VersionParseError>
```

`major.minor[.build[.revision]]` 形式のバージョン文字列を構文解析します。入力前後の空白文字は `trim()` で除去されます。

* **引数：** `text`（バージョン文字列スライス）
* **戻り値：** 解析成功時は `Ok(Version)`、失敗時は `Err(VersionParseError)`
* **エラー条件：**
  * 空文字列または空白のみの場合：`VersionParseError::Empty`
  * `.` 区切りの要素数が 1 個以下または 5 個以上の場合：`VersionParseError::InvalidComponentCount`
  * 各要素が空、ASCII 数字以外の文字（`+` や `-` を含む）を含む、または `u32::MAX` を超過する場合：`VersionParseError::InvalidNumber`

### try_parse
[コード例を見る](../../examples/System/Version.md#try_parse)

```rust
pub fn try_parse(text: &str) -> Option<Self>
```

バージョン文字列を構文解析し、失敗時はエラー種別を破棄して `None` を返します。

* **引数：** `text`（バージョン文字列スライス）
* **戻り値：** 解析成功時は `Some(Version)`、失敗時は `None`
* **エラー条件：** `parse` が `Err` を返す入力に対して `None` を返します。
