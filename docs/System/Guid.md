[仕様トップ](../index.md) > [System](./index.md) > Guid ｜ [このクラスのコード例一覧へ](../../examples/System/Guid.md)

# Guid

128 ビットの一意識別子（UUID v4 / UUID v7 / 任意の 16 バイト列）を表す値型構造体です。OS の暗号論的乱数による UUID v4・時刻単調増加型 UUID v7 の生成、各種 16 進書式（`D` / `N` / `B` / `P`）の相互変換と安全なパースを提供します。

* **名前空間：** `dotrs::System::Guid`（`dotrs::prelude::Guid` でも再公開）
* **対応する .NET 11 型：** `System.Guid`
* **必要な Cargo Feature：** なし（常時有効）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点**
> * **生成コンストラクタの命名とエラー設計：** `.NET` の `Guid.NewGuid()` / `Guid.CreateVersion7()` に相当するメソッドは、OS 乱数取得に失敗し得るため命名規約に従い `Guid::create()` / `Guid::create_v7()` として `IoResult<Guid>` を返します（旧 `new_guid` は廃止）。
> * **例外の廃止と `Option` 返却：** `Guid.Parse` に相当する例外スロー関数は設けず、`Guid::try_parse(text) -> Option<Guid>` または `FromStr`（`Result<Guid, ()>`）で安全に失敗を扱います。
> * **内部バイト順序の統一：** `from_bytes` / `as_bytes` / `to_bytes` は RFC 9562（ビッグエンディアン標準バイト順）の `[u8; 16]` をそのまま保持します。`.NET` 既定の混合エンディアン（`Data1`/`Data2`/`Data3` リトルエンディアン）ではなく、そのまま 16 進文字列の各桁順・辞書順比較（`Ord`）と一致します。
> * **UUID v7 の拡張メソッド：** `.NET 9+` 相当の `create_v7` に加え、テストや決定論的検証向けの `create_v7_with_timestamp`、バージョン番号取得 `version()`、v7 タイムスタンプ抽出 `timestamp_millis_v7()` を備えています。

---

## 定数一覧

| 定数 | 型 | 値 / 説明 |
| :--- | :--- | :--- |
| `EMPTY` | `Guid` | すべてゼロ（`[0u8; 16]`、`00000000-0000-0000-0000-000000000000`）を表す空の GUID（.NET `Guid.Empty` 相当） |

---

## トレイト実装

| トレイト | 振る舞い |
| :--- | :--- |
| `Copy`, `Clone` | 16 バイト値コピーとして軽量に複製 |
| `Default` | `Guid::EMPTY`（全ゼロ）を返す |
| `PartialEq`, `Eq` | 16 バイト配列の完全一致で比較 |
| `PartialOrd`, `Ord` | 16 バイト配列の先頭からの辞書順比較（UUID v7 の時刻順ソートに対応） |
| `Hash` | 内部 16 バイト配列をハッシュ化 |
| `core::fmt::Display` | .NET `"D"` 書式（ハイフン区切り 36 文字の小文字 16 進文字列）を出力 |
| `core::fmt::Debug` | `Guid(xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx)` 形式で出力 |
| `core::str::FromStr` | `Guid::try_parse` と同じ書式をパースし、失敗時は `Err(())` を返す |

---

## メソッド一覧

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `create()` | `Guid.NewGuid()` | [`IoResult`](../System.IO/types/IoError.md)`<Guid>` | OS 暗号論的乱数から UUID v4 を生成 | [例](../../examples/System/Guid.md#create) |
| `create_v7()` | `Guid.CreateVersion7()` | [`IoResult`](../System.IO/types/IoError.md)`<Guid>` | 単調増加カウンタ付き UUID v7 を生成 | [例](../../examples/System/Guid.md#create_v7) |
| `create_v7_with_timestamp(utc)` | `Guid.CreateVersion7(DateTimeOffset)` | [`IoResult`](../System.IO/types/IoError.md)`<Guid>` | 指定 UTC 時刻の UUID v7 を生成 | [例](../../examples/System/Guid.md#create_v7_with_timestamp) |
| `version(&self)` | `Guid.Version` | `u8` | UUID バージョン番号を取得 | [例](../../examples/System/Guid.md#version) |
| `timestamp_millis_v7(&self)` | 独自拡張 | `Option<u64>` | UUID v7 の先頭 48 bit 時刻を取得 | [例](../../examples/System/Guid.md#timestamp_millis_v7) |
| `to_string_n(&self)` | `Guid.ToString("N")` | `String` | ハイフンなし 32 文字小文字 16 進文字列 | [例](../../examples/System/Guid.md#to_string_n) |
| `to_string_b(&self)` | `Guid.ToString("B")` | `String` | 波括弧付き 38 文字小文字 16 進文字列 | [例](../../examples/System/Guid.md#to_string_b) |
| `from_bytes(bytes)` | `new Guid(ReadOnlySpan<byte>, true)` | `Guid` | 16 バイト配列から構築 | [例](../../examples/System/Guid.md#from_bytes) |
| `as_bytes(&self)` | 独自拡張 | `&[u8; 16]` | 内部 16 バイト配列への不変参照を取得 | [例](../../examples/System/Guid.md#as_bytes) |
| `to_bytes(&self)` | `Guid.ToByteArray(true)` | `[u8; 16]` | 内部 16 バイト配列のコピーを取得 | [例](../../examples/System/Guid.md#to_bytes) |
| `is_empty(&self)` | `guid == Guid.Empty` | `bool` | 全バイトがゼロか判定 | [例](../../examples/System/Guid.md#is_empty) |
| `try_parse(text)` | `Guid.TryParse` | `Option<Guid>` | D / N / B / P 書式の GUID 文字列をパース | [例](../../examples/System/Guid.md#try_parse) |

---

## メソッド詳細

### create

[コード例を見る](../../examples/System/Guid.md#create)

```rust
pub fn create() -> crate::io::IoResult<Self>
```

OS の暗号論的乱数生成器（CSPRNG）から 16 バイトを取得し、RFC 9562 準拠の UUID v4（バージョンビット `4`・RFC 4122 バリアントビット `10xx`）を設定した新しい `Guid` を生成します。

* **引数：** なし
* **戻り値：** 生成された UUID v4 を含む [`IoResult`](../System.IO/types/IoError.md)`<Guid>`
* **エラー条件：** OS 乱数生成に失敗した場合に `IoErrorKind::Other` を返します。

### create_v7

[コード例を見る](../../examples/System/Guid.md#create_v7)

```rust
pub fn create_v7() -> crate::io::IoResult<Self>
```

RFC 9562 準拠の UUID v7（先頭 48 bit Unix ミリ秒タイムスタンプ + 12 bit 単調増加シーケンスカウンタ + 62 bit 暗号論的乱数）を生成します。プロセス内ミューテックスで直前の `(タイムスタンプ, シーケンス番号)` を保持しているため、同一ミリ秒内で連続呼び出しを行っても時刻順序（`a < b` および `a.to_string() < b.to_string()`）が維持されます。

* **引数：** なし
* **戻り値：** 生成された UUID v7 を含む [`IoResult`](../System.IO/types/IoError.md)`<Guid>`
* **エラー条件 / 境界挙動：** OS 乱数生成に失敗した場合は `IoErrorKind::Other` を返します。同一ミリ秒内で 12 bit シーケンスカウンタが上限 `0x0FFF` に達した場合は、内部タイムスタンプを 1 ミリ秒繰り上げてカウンタを `0` にリセットします。

### create_v7_with_timestamp

[コード例を見る](../../examples/System/Guid.md#create_v7_with_timestamp)

```rust
pub fn create_v7_with_timestamp(utc: crate::time::UtcDateTime) -> crate::io::IoResult<Self>
```

指定された [`UtcDateTime`](./UtcDateTime.md) の Unix ミリ秒を先頭 48 bit に埋め込んだ UUID v7 を生成します（テストや指定時刻データ生成向け）。プロセス共有の単調増加状態には影響せず、12 bit シーケンス領域と 62 bit 下位領域には OS 暗号論的乱数を設定します。

* **引数：**
  * `utc: UtcDateTime` — 埋め込む UTC 日時
* **戻り値：** 生成された UUID v7 を含む [`IoResult`](../System.IO/types/IoError.md)`<Guid>`
* **エラー条件 / 境界挙動：** OS 乱数生成に失敗した場合は `IoErrorKind::Other` を返します。`utc.unix_millis()` が負の場合は `0` に、48 bit 上限（`0x0000_FFFF_FFFF_FFFF`）を超える場合は上限値にクランプされます。

### version

[コード例を見る](../../examples/System/Guid.md#version)

```rust
pub const fn version(&self) -> u8
```

`Guid` 内のバージョンニブル（インデックス 6 バイト目の上位 4 bit）を返します。`create()` で生成した値は `4`、`create_v7()` で生成した値は `7`、`Guid::EMPTY` は `0` になります。

* **引数：** `&self`
* **戻り値：** `u8`（`0`〜`15` のバージョン番号）
* **境界挙動：** パニックせず `const` 文脈でも評価可能です。

### timestamp_millis_v7

[コード例を見る](../../examples/System/Guid.md#timestamp_millis_v7)

```rust
pub const fn timestamp_millis_v7(&self) -> Option<u64>
```

対象が UUID v7（`self.version() == 7`）である場合のみ、先頭 6 バイト（48 bit ビッグエンディアン符号なし整数）に格納された Unix エポックからのミリ秒数を返します。

* **引数：** `&self`
* **戻り値：** UUID v7 なら `Some(u64)`、それ以外のバージョンなら `None`
* **境界挙動：** バージョンが `7` 以外（UUID v4 や `Guid::EMPTY` など）では必ず `None` を返します。

### to_string_n

[コード例を見る](../../examples/System/Guid.md#to_string_n)

```rust
pub fn to_string_n(&self) -> String
```

ハイフン区切りを含まない 32 文字の小文字 16 進文字列（.NET `"N"` 書式、例：`00112233445566778899aabbccddeeff`）を返します。標準のハイフン区切り 36 文字（.NET `"D"` 書式）が必要な場合は `Display` トレイト（`.to_string()` や `format!("{guid}")`）を使用してください。

* **引数：** `&self`
* **戻り値：** 32 文字の `String`
* **境界挙動：** 常に有効な ASCII 16 進文字のみで構成された 32 バイトの `String` を返します。

### to_string_b

[コード例を見る](../../examples/System/Guid.md#to_string_b)

```rust
pub fn to_string_b(&self) -> String
```

波括弧 `{...}` で囲んだハイフン区切り 38 文字の小文字 16 進文字列（.NET `"B"` 書式、例：`{00112233-4455-6677-8899-aabbccddeeff}`）を返します。

* **引数：** `&self`
* **戻り値：** 38 文字の `String`
* **境界挙動：** 常に `{` と `}` で囲まれた 38 バイトの `String` を返します。

### from_bytes

[コード例を見る](../../examples/System/Guid.md#from_bytes)

```rust
pub const fn from_bytes(bytes: [u8; 16]) -> Self
```

任意の 16 バイト配列をビッグエンディアン表現のまま格納して `Guid` を構築します。バージョンやバリアントビットの上書き・検証は行いません。

* **引数：**
  * `bytes: [u8; 16]` — 16 バイト配列
* **戻り値：** 構築された `Guid`
* **境界挙動：** `const` 文脈でそのまま利用できます。

### as_bytes

[コード例を見る](../../examples/System/Guid.md#as_bytes)

```rust
pub const fn as_bytes(&self) -> &[u8; 16]
```

内部に保持している 16 バイト配列への不変参照を返します。メモリコピーを発生させずにバイト列を参照したい場合に使用します。

* **引数：** `&self`
* **戻り値：** `&[u8; 16]`
* **境界挙動：** `const` 文脈でも呼び出せます。

### to_bytes

[コード例を見る](../../examples/System/Guid.md#to_bytes)

```rust
pub const fn to_bytes(&self) -> [u8; 16]
```

内部の 16 バイト配列を値コピーして返します。

* **引数：** `&self`
* **戻り値：** `[u8; 16]`
* **境界挙動：** `const` 文脈でも呼び出せます。

### is_empty

[コード例を見る](../../examples/System/Guid.md#is_empty)

```rust
pub fn is_empty(&self) -> bool
```

すべてのバイトが `0`（`Guid::EMPTY` と等値）である場合に `true` を返します。

* **引数：** `&self`
* **戻り値：** 空の GUID なら `true`、それ以外は `false`
* **境界挙動：** 例外やパニックを発生させません。

### try_parse

[コード例を見る](../../examples/System/Guid.md#try_parse)

```rust
pub fn try_parse(text: &str) -> Option<Self>
```

前後の空白（`str::trim()`）を取り除いたうえで、以下の 4 書式（大文字・小文字 16 進文字混在可）をパースします。

* **`D` 書式（36 文字）：** `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`
* **`N` 書式（32 文字）：** `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`
* **`B` 書式（38 文字）：** `{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}`
* **`P` 書式（38 文字）：** `(xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx)`

* **引数：**
  * `text: &str` — 解析対象の文字列
* **戻り値：** 解析成功時は `Some(Guid)`、書式不正時は `None`
* **境界挙動：** 左右の括弧が一致しない入力（`{...)` 等）、ハイフンの位置ずれ、16 進以外の文字、不正な長さに対してはパニックせず `None` を返します。
