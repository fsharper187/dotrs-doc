[仕様トップ](../index.md) > [System](./index.md) > SemVer ｜ [このクラスのコード例一覧へ](../../examples/System/SemVer.md)

# SemVer

Semantic Versioning 2.0.0（SemVer 2.0.0）仕様に完全準拠したバージョン表現・比較・互換性判定型です。`major.minor.patch[-pre_release][+build_metadata]` の構造を保持します。

* **名前空間：** `dotrs::System`（`dotrs::prelude` にも再公開）
* **対応する .NET 11 型：** `なし（dotrs 独自拡張：Semantic Versioning 2.0.0 準拠）`
* **必要な Cargo Feature：** `なし（常時有効）`

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点（`SemVer` 設計規約）**
> * **厳格な SemVer 2.0.0 構文検証：** `major`・`minor`・`patch`（`u64`）の 3 要素が必須であり、数値部および数値のみのプレリリース識別子（例：`01`）における先行ゼロを拒否します（英数字混在の `01a` やビルドメタデータの `001` は許可されます）。
> * **ビルドメタデータの扱い：** SemVer 2.0.0 規約に従い、`==`（`PartialEq`）・`Hash`・`<` / `>`（`Ord` / `PartialOrd`）では `build_metadata` を比較対象から除外します。ビルドメタデータまで含めた完全一致を判定したい場合は [`exact_eq`](#exact_eq) を使用してください。
> * **プレリリース優先順位：** 通常リリース（`pre_release` なし）はプレリリース版より常に大きく、プレリリース識別子は `.` 分割後に「数値識別子は数値として比較」「数値識別子 < 英数字識別子」「先頭からの一致時は識別子数が多い方が大」の規則で厳密比較します。
> * **後方互換性判定：** [`is_compatible_with`](#is_compatible_with) により、`major >= 1` のメジャー一致互換と `major == 0` のマイナー一致互換を 1 メソッドで判定できます。

## 実装トレイト

| トレイト | 挙動の概要 |
| :--- | :--- |
| `Clone`, `Debug` | 複製およびデバッグ出力に対応します。 |
| `PartialEq`, `Eq`, `Hash` | `major`, `minor`, `patch`, `pre_release` の 4 要素のみで比較・ハッシュ化します（`build_metadata` は無視されます）。 |
| `Ord`, `PartialOrd` | SemVer 2.0.0 の優先順位規則（`major` → `minor` → `patch` → `pre_release`、ビルドメタデータ無視）で全順序比較を行います。 |
| `core::fmt::Display` | `"{major}.{minor}.{patch}"` に続けて `pre_release` があれば `-{pre_release}`、`build_metadata` があれば `+{build_metadata}` を連結して出力します。 |
| `core::str::FromStr` | `Err = VersionParseError` として `SemVer::parse(s)` に委譲します。 |

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | なし（dotrs 独自拡張） | `SemVer` | メジャー・マイナー・パッチ番号から生成 | [例](../../examples/System/SemVer.md#new) |
| `with_pre_release` | なし（dotrs 独自拡張） | `Option<SemVer>` | プレリリース識別子を検証して設定 | [例](../../examples/System/SemVer.md#with_pre_release) |
| `with_build_metadata` | なし（dotrs 独自拡張） | `Option<SemVer>` | ビルドメタデータを検証して設定 | [例](../../examples/System/SemVer.md#with_build_metadata) |
| `major` | なし（dotrs 独自拡張） | `u64` | メジャー番号を取得 | [例](../../examples/System/SemVer.md#major) |
| `minor` | なし（dotrs 独自拡張） | `u64` | マイナー番号を取得 | [例](../../examples/System/SemVer.md#minor) |
| `patch` | なし（dotrs 独自拡張） | `u64` | パッチ番号を取得 | [例](../../examples/System/SemVer.md#patch) |
| `pre_release` | なし（dotrs 独自拡張） | `Option<&str>` | プレリリース識別子を取得 | [例](../../examples/System/SemVer.md#pre_release) |
| `build_metadata` | なし（dotrs 独自拡張） | `Option<&str>` | ビルドメタデータを取得 | [例](../../examples/System/SemVer.md#build_metadata) |
| `is_prerelease` | なし（dotrs 独自拡張） | `bool` | プレリリース版であるかを判定 | [例](../../examples/System/SemVer.md#is_prerelease) |
| `is_compatible_with` | なし（dotrs 独自拡張） | `bool` | 要求バージョンとの後方互換性を判定 | [例](../../examples/System/SemVer.md#is_compatible_with) |
| `exact_eq` | なし（dotrs 独自拡張） | `bool` | ビルドメタデータまで含めた完全一致を判定 | [例](../../examples/System/SemVer.md#exact_eq) |
| `parse` | なし（dotrs 独自拡張） | `Result<SemVer, VersionParseError>` | SemVer 2.0.0 文字列を構文解析 | [例](../../examples/System/SemVer.md#parse) |
| `try_parse` | なし（dotrs 独自拡張） | `Option<SemVer>` | SemVer 2.0.0 文字列を構文解析し失敗時は `None` を返却 | [例](../../examples/System/SemVer.md#try_parse) |

## メソッド詳細

### new
[コード例を見る](../../examples/System/SemVer.md#new)

```rust
pub const fn new(major: u64, minor: u64, patch: u64) -> Self
```

メジャー・マイナー・パッチ番号を指定して `SemVer` を生成します。`pre_release` と `build_metadata` は `None` に初期化されます。`const fn` であるため定数定義でも利用できます。

* **引数：** `major`（メジャー番号）、`minor`（マイナー番号）、`patch`（パッチ番号）
* **戻り値：** 新しい `SemVer`
* **境界挙動：** `u64` の全範囲を受け付けます。

### with_pre_release
[コード例を見る](../../examples/System/SemVer.md#with_pre_release)

```rust
pub fn with_pre_release(mut self, pre_release: &str) -> Option<Self>
```

プレリリース識別子（先頭の `'-'` を除いた部分、例：`"alpha.1"`）を SemVer 2.0.0 規約に従って検証し、設定した `SemVer` を返します。

* **引数：** `pre_release`（プレリリース識別子文字列）
* **戻り値：** 妥当な場合は `Some(Self)`、規約違反時は `None`
* **エラー条件：** 空文字列、`.` で区切ったいずれかの識別子が空、ASCII 英数字と `'-'` 以外の文字を含む場合、または数値のみの識別子が `0` 以外で先頭が `'0'` の場合（例：`"01"`）に `None` を返します。

### with_build_metadata
[コード例を見る](../../examples/System/SemVer.md#with_build_metadata)

```rust
pub fn with_build_metadata(mut self, build_metadata: &str) -> Option<Self>
```

ビルドメタデータ（先頭の `'+'` を除いた部分、例：`"build.001"`）を SemVer 2.0.0 規約に従って検証し、設定した `SemVer` を返します。

* **引数：** `build_metadata`（ビルドメタデータ文字列）
* **戻り値：** 妥当な場合は `Some(Self)`、規約違反時は `None`
* **エラー条件：** 空文字列、`.` で区切ったいずれかの識別子が空、または ASCII 英数字と `'-'` 以外の文字を含む場合に `None` を返します（数値識別子の先行ゼロは許可されます）。

### major
[コード例を見る](../../examples/System/SemVer.md#major)

```rust
pub const fn major(&self) -> u64
```

メジャー番号を返します。

* **引数：** なし（`&self`）
* **戻り値：** メジャー番号（`u64`）

### minor
[コード例を見る](../../examples/System/SemVer.md#minor)

```rust
pub const fn minor(&self) -> u64
```

マイナー番号を返します。

* **引数：** なし（`&self`）
* **戻り値：** マイナー番号（`u64`）

### patch
[コード例を見る](../../examples/System/SemVer.md#patch)

```rust
pub const fn patch(&self) -> u64
```

パッチ番号を返します。

* **引数：** なし（`&self`）
* **戻り値：** パッチ番号（`u64`）

### pre_release
[コード例を見る](../../examples/System/SemVer.md#pre_release)

```rust
pub fn pre_release(&self) -> Option<&str>
```

プレリリース識別子（`'-'` を除いたスライス）を返します。

* **引数：** なし（`&self`）
* **戻り値：** 設定されている場合は `Some(&str)`、通常リリースの場合は `None`

### build_metadata
[コード例を見る](../../examples/System/SemVer.md#build_metadata)

```rust
pub fn build_metadata(&self) -> Option<&str>
```

ビルドメタデータ（`'+'` を除いたスライス）を返します。

* **引数：** なし（`&self`）
* **戻り値：** 設定されている場合は `Some(&str)`、未設定の場合は `None`

### is_prerelease
[コード例を見る](../../examples/System/SemVer.md#is_prerelease)

```rust
pub const fn is_prerelease(&self) -> bool
```

プレリリース識別子が設定されているかを返します。

* **引数：** なし（`&self`）
* **戻り値：** プレリリース版であれば `true`、通常リリースであれば `false`

### is_compatible_with
[コード例を見る](../../examples/System/SemVer.md#is_compatible_with)

```rust
pub fn is_compatible_with(&self, required: &Self) -> bool
```

このバージョン `self` が要求バージョン `required` に対して SemVer 互換性を満たすかを判定します。

* **引数：** `required`（最低要求バージョン）
* **戻り値：**
  * `required.major == 0` の場合：`self.major == 0 && self.minor == required.minor && self >= required`
  * `required.major >= 1` の場合：`self.major == required.major && self >= required`
* **境界挙動：** 同一メジャー（`0.x` では同一マイナー）内でより新しいバージョンであれば互換とみなします。プレリリース版の大小判定には通常の `Ord`（`>=`）が適用されます。

### exact_eq
[コード例を見る](../../examples/System/SemVer.md#exact_eq)

```rust
pub fn exact_eq(&self, other: &Self) -> bool
```

通常の `==` 比較（`build_metadata` を無視）と異なり、ビルドメタデータ（`+...`）まで含めた厳密一致を判定します。

* **引数：** `other`（比較対象の `SemVer`）
* **戻り値：** `self == other && self.build_metadata == other.build_metadata`

### parse
[コード例を見る](../../examples/System/SemVer.md#parse)

```rust
pub fn parse(text: &str) -> Result<Self, VersionParseError>
```

SemVer 2.0.0 形式の文字列を構文解析します。入力前後の空白文字は `trim()` で除去されます。解析順序として最初に `'+'` でビルドメタデータを分離し、次に残りの文字列から最初の `'-'` でプレリリース識別子を分離し、最後にコア部 `major.minor.patch` を検証します。

* **引数：** `text`（SemVer 2.0.0 文字列スライス）
* **戻り値：** 解析成功時は `Ok(SemVer)`、失敗時は `Err(VersionParseError)`
* **エラー条件：**
  * 空文字列または空白のみの場合：`VersionParseError::Empty`
  * ビルドメタデータが空、または不正な識別子を含む場合：`VersionParseError::InvalidBuildMetadata`
  * プレリリース識別子が空、不正な文字を含む、または数値識別子に先行ゼロがある場合：`VersionParseError::InvalidPreRelease`
  * コア部が空または要素数が 3 以外の場合：`VersionParseError::InvalidNumber`（コア部空）または `VersionParseError::InvalidComponentCount`（`.` 分割数が 3 以外）
  * `major` / `minor` / `patch` に先行ゼロ（`"01"` 等）、非 ASCII 数字、または `u64::MAX` 超過がある場合：`VersionParseError::InvalidNumber`

### try_parse
[コード例を見る](../../examples/System/SemVer.md#try_parse)

```rust
pub fn try_parse(text: &str) -> Option<Self>
```

SemVer 2.0.0 文字列を構文解析し、失敗時は `None` を返します。

* **引数：** `text`（SemVer 2.0.0 文字列スライス）
* **戻り値：** 解析成功時は `Some(SemVer)`、失敗時は `None`
* **エラー条件：** `parse` が `Err` を返す入力に対して `None` を返します。
