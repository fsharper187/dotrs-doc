[仕様トップ](../../index.md) > [System.Formats.Tar](../index.md) > TarEntry ｜ [この型のコード例一覧へ](../../../examples/System.Formats.Tar/types/TarEntry.md)

# TarEntry / TarEntryType

TAR アーカイブ内の 1 エントリ（メタデータ・PAX 拡張属性・ペイロードデータ）を表す `TarEntry` と、TAR ヘッダの `typeflag` 種別を表す `TarEntryType` の 2 型を収録しています。

* **名前空間：** `dotrs::System::Formats::Tar::{TarEntry, TarEntryType}`（`dotrs::prelude` には含まれないため明示的にインポートします）
* **対応する .NET 11 型：**
  * `TarEntry`：`System.Formats.Tar.TarEntry`（`UstarTarEntry` / `PaxTarEntry` 等の継承階層を単一値型へ統合）
  * `TarEntryType`：`System.Formats.Tar.TarEntryType`
* **必要な Cargo Feature：** `compression`（`dotrs-compression` 単体利用時は `tar`）

> [!NOTE]
> **`.NET 11` からの仕様変更・相違点・境界設計**
> * **継承階層廃止による単一構造体化：** `.NET` では形式ごとに `UstarTarEntry` / `PaxTarEntry` / `GnuTarEntry` 等へ分かれていますが、`dotrs` では単一の `TarEntry` 構造体（全フィールド非公開）へ統合し、出力形式は [`TarWriter`](../TarWriter.md) 側の `TarFormat`（`Pax` / `Ustar`）で制御します。
> * **安全検証付きの文字列設定：** `new`, `set_link_name`, `set_user_name`, `set_group_name` は NUL 文字（`'\0'`）の混入を拒否し、`new` は空のエントリ名も拒否して [`CompressionErrorKind::InvalidParameter`](../../System.IO.Compression/types/CompressionError.md) を返します。
> * **NFD 結合濁点・半濁点の無破壊参照と合成取得：** `name()` はアーカイブ上の文字列をそのまま無変換で返し、`composed_name()` は macOS 等由来の結合濁点（`U+3099`）・結合半濁点（`U+309A`）のみを NFC 合成文字へ変換した新しい `String` を返します（単独濁点 `゛` `U+309B`・単独半濁点 `゜` `U+309C`・半角 `ﾞ` `U+FF9E`・`ﾟ` `U+FF9F` は変更しません）。
> * **`set_length` と `set_data` の使い分け：** [`TarWriter::write_entry`](../TarWriter.md) は `data().len()` を出力サイズとして使用し、`TarWriter::write_entry_from_reader` は `length()` を宣言サイズとして使用します。`set_data` は `data` と `length` を同時に更新しますが、`set_length` は `data` を変更せず `length` のみ更新します。
> * **読み取り時のタイムスタンプとデータ保持：** [`TarReader`](../TarReader.md) が返した `TarEntry` は、PAX `mtime` がない場合は USTAR / base-256 ヘッダの秒精度から `Some(UtcDateTime::from_unix_secs(...))` を格納し、ペイロード全体を `data` に読み込んで `length = data.len() as u64` を設定します。
> * **非公開の低レベルヘッダ要素：** `TarHeaderRaw`・`TarHeaderEncodeParams`・`TAR_BLOCK_SIZE`・`USTAR_MAX_SIZE_OCTAL`・`USTAR_MAX_7OCTAL`・ヘッダ解析/生成関数群は `dotrs::System::Formats::Tar` には再公開されておらず、本リファレンスの公開対象外です。

## 定義

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum TarEntryType {
    RegularFile,
    Directory,
    SymbolicLink,
    HardLink,
    Fifo,
    CharacterDevice,
    BlockDevice,
    Other(u8),
}

#[derive(Clone, Debug, PartialEq, Eq)]
pub struct TarEntry {
    // すべてのフィールドは非公開です。
}
```

## バリアント一覧

### tarentrytype_usage

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentrytype_usage)

`TarEntryType` の全 8 バリアントと `typeflag` 対応表です。

| バリアント | 受信 `typeflag`（`from_typeflag`） | 送信 `typeflag`（`to_typeflag`） | 説明 |
| :--- | :--- | :--- | :--- |
| `RegularFile` | `b'0'` または `0` (`'\0'`) | `b'0'` | 通常ファイル |
| `Directory` | `b'5'` | `b'5'` | ディレクトリ |
| `SymbolicLink` | `b'2'` | `b'2'` | シンボリックリンク |
| `HardLink` | `b'1'` | `b'1'` | ハードリンク |
| `Fifo` | `b'6'` | `b'6'` | 名前付きパイプ（FIFO） |
| `CharacterDevice` | `b'3'` | `b'3'` | キャラクタデバイス |
| `BlockDevice` | `b'4'` | `b'4'` | ブロックデバイス |
| `Other(u8)` | 上記以外の任意のバイト値 | 保持した `u8` 値 | その他の生タイプフラグ値 |

## トレイト実装一覧

### `TarEntry`

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Debug` | メタデータ・PAX 属性・データ本体を含む深い複製とデバッグ出力を行います |
| `PartialEq`, `Eq` | 全非公開フィールド（エントリ種別・名前・長さ・属性・日時・リンク/所有者・PAX 属性・データ）の等価比較を行います |

### `TarEntryType`

| トレイト | 振る舞い・仕様 |
| :--- | :--- |
| `Clone`, `Copy`, `Debug` | コピー・複製・デバッグ出力します |
| `PartialEq`, `Eq` | バリアントおよび `Other(u8)` の生バイト値による等価比較を行います |

> 2 型とも `Default`, `PartialOrd`, `Ord`, `Hash`, `Display` は実装していません。`TarEntry` は `Copy` も実装していません。

## メソッド一覧（全 26 件）

### `TarEntry`（全 24 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `new` | `new *TarEntry(type, name)` | `CompressionResult<Self>` | 種別と名前を検証して新規エントリを生成する | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_new) |
| `name` | `TarEntry.Name` | `&str` | エントリ名を無変換で返す | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_name) |
| `composed_name` | なし（独自拡張） | `String` | NFD 結合濁点・半濁点を NFC 合成した名前を返す | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_composed_name) |
| `entry_type` | `TarEntry.EntryType` | `TarEntryType` | エントリ種別を返す（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_entry_type) |
| `length` | `TarEntry.Length` | `u64` | ペイロード長（バイト数）を返す（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_length) |
| `mode` | `TarEntry.Mode` | `u32` | Unix パーミッションモードを返す（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_mode) |
| `uid` | `TarEntry.Uid` | `u64` | 所有者ユーザー ID (UID) を返す（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_uid) |
| `gid` | `TarEntry.Gid` | `u64` | 所有者グループ ID (GID) を返す（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_gid) |
| `modified_time` | `TarEntry.ModificationTime` | `Option<UtcDateTime>` | 最終更新日時（UTC）を返す（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_modified_time) |
| `link_name` | `TarEntry.LinkName` | `Option<&str>` | リンク先パス名を返す | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_link_name) |
| `user_name` | `PosixTarEntry.UserName` | `Option<&str>` | 所有者ユーザー名を返す | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_user_name) |
| `group_name` | `PosixTarEntry.GroupName` | `Option<&str>` | 所有者グループ名を返す | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_group_name) |
| `pax_attributes` | `PaxTarEntry.ExtendedAttributes` | `&[(String, String)]` | PAX 拡張属性の一覧を返す | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_pax_attributes) |
| `data` | `TarEntry.DataStream` 相当 | `&[u8]` | メモリ上のデータバイト列参照を返す | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_data) |
| `into_data` | `TarEntry.DataStream` 相当 | `Vec<u8>` | エントリを消費してデータバイト列を取り出す | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_into_data) |
| `set_mode` | `TarEntry.Mode` (set) | `()` | Unix パーミッションモードを設定する | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_set_mode) |
| `set_uid_gid` | `TarEntry.Uid` / `Gid` (set) | `()` | 所有者 UID および GID を一括設定する | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_set_uid_gid) |
| `set_modified_time` | `TarEntry.ModificationTime` (set) | `()` | 最終更新日時（UTC）を設定する | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_set_modified_time) |
| `set_link_name` | `TarEntry.LinkName` (set) | `CompressionResult<()>` | リンク先パス名を検証付きで設定する | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_set_link_name) |
| `set_user_name` | `PosixTarEntry.UserName` (set) | `CompressionResult<()>` | 所有者ユーザー名を検証付きで設定する | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_set_user_name) |
| `set_group_name` | `PosixTarEntry.GroupName` (set) | `CompressionResult<()>` | 所有者グループ名を検証付きで設定する | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_set_group_name) |
| `set_length` | なし（ストリーミング書込用） | `()` | ストリーミング書込時の宣言データ長を設定する | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_set_length) |
| `set_data` | `TarEntry.DataStream` (set) 相当 | `()` | ペイロードデータを設定し `length` を同期更新する | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_set_data) |
| `insert_pax_attribute` | `PaxTarEntry.ExtendedAttributes` 更新 | `()` | PAX 拡張属性を追加または上書きする | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_insert_pax_attribute) |

### `TarEntryType`（全 2 件）

| メソッド | 対応する .NET 11 API | 戻り値 | 概要 | コード例 |
| :--- | :--- | :--- | :--- | :--- |
| `from_typeflag` | なし（独自拡張） | `Self` | TAR ヘッダの `typeflag` バイト値を列挙値へ変換する（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentrytype_from_typeflag) |
| `to_typeflag` | なし（独自拡張） | `u8` | 列挙値を TAR ヘッダの `typeflag` バイト値へ変換する（`const fn`） | [例](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentrytype_to_typeflag) |

## メソッド詳細

### tarentry_new

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_new)

```rust
// impl TarEntry
pub fn new(entry_type: TarEntryType, name: impl Into<String>) -> CompressionResult<Self>
```

指定したエントリ種別と名前で新しい `TarEntry` を生成します。

* **引数：**
  * `entry_type: TarEntryType` — エントリ種別
  * `name: impl Into<String>` — エントリ名（ディレクトリは末尾 `/` 推奨）
* **戻り値：** 検証成功時は `Ok(TarEntry)`。既定の `mode` は `Directory` が `0o755`、`SymbolicLink` が `0o777`、その他の種別が `0o644` です。`length` / `uid` / `gid` は `0`、`modified_time` / `link_name` / `user_name` / `group_name` は `None`、`pax_attributes` / `data` は空です。
* **エラー条件 / 境界挙動：** `name` が空文字列、または NUL 文字（`'\0'`）を含む場合は [`CompressionErrorKind::InvalidParameter`](../../System.IO.Compression/types/CompressionError.md) を返します。

---

### tarentry_name

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_name)

```rust
// impl TarEntry
pub fn name(&self) -> &str
```

保持しているエントリ名をそのまま（無変換で）返します。

* **引数：** なし（`&self`）。
* **戻り値：** エントリ名の文字列スライス。
* **エラー条件 / 境界挙動：** 失敗しません。NFD 結合濁点・半濁点が含まれている場合も元のバイト表現のまま返します。

---

### tarentry_composed_name

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_composed_name)

```rust
// impl TarEntry
pub fn composed_name(&self) -> String
```

エントリ名に含まれる NFD 結合濁点（`U+3099`）および結合半濁点（`U+309A`）を基底文字と NFC 合成した新しい `String` を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 合成済みエントリ名。
* **エラー条件 / 境界挙動：** 失敗しません。対象はひらがな（う・か行・さ行・た行・は行・ゝ）とカタカナ（ウ・カ行・サ行・タ行・ハ行・ワヰヱヲ・ヽ）の濁点ペア、およびひらがなは行・カタカナハ行の半濁点ペアです。単独濁点 `゛` (`U+309B`)・単独半濁点 `゜` (`U+309C`)・半角 `ﾞ` (`U+FF9E`)・`ﾟ` (`U+FF9F`) は変更しません。

---

### tarentry_entry_type

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_entry_type)

```rust
// impl TarEntry
pub const fn entry_type(&self) -> TarEntryType
```

エントリ種別を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `TarEntryType`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。

---

### tarentry_length

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_length)

```rust
// impl TarEntry
pub const fn length(&self) -> u64
```

エントリのペイロード長（バイト数）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `u64` のバイト長。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。`set_length` で宣言長のみ設定された状態では `data().len()` と一致しない場合があります。

---

### tarentry_mode

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_mode)

```rust
// impl TarEntry
pub const fn mode(&self) -> u32
```

Unix パーミッションモード（例：`0o644`, `0o755`）を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `u32` のモード値。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。

---

### tarentry_uid

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_uid)

```rust
// impl TarEntry
pub const fn uid(&self) -> u64
```

所有者ユーザー ID (UID) を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `u64` の UID（PAX 拡張や base-256 により 8 進 7 桁超の値も保持可能）。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。

---

### tarentry_gid

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_gid)

```rust
// impl TarEntry
pub const fn gid(&self) -> u64
```

所有者グループ ID (GID) を返します。

* **引数：** なし（`&self`）。
* **戻り値：** `u64` の GID（PAX 拡張や base-256 により 8 進 7 桁超の値も保持可能）。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。

---

### tarentry_modified_time

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_modified_time)

```rust
// impl TarEntry
pub const fn modified_time(&self) -> Option<UtcDateTime>
```

最終更新日時（UTC）を [`UtcDateTime`](../../System/UtcDateTime.md) として返します。

* **引数：** なし（`&self`）。
* **戻り値：** 設定されている場合は `Some(UtcDateTime)`、未設定時は `None`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。PAX `mtime` 由来の負のエポック時刻・ナノ秒精度も保持されます。

---

### tarentry_link_name

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_link_name)

```rust
// impl TarEntry
pub fn link_name(&self) -> Option<&str>
```

シンボリックリンクまたはハードリンクのリンク先パス名を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 設定されている場合は `Some(&str)`、未設定時は `None`。
* **エラー条件 / 境界挙動：** 失敗しません。

---

### tarentry_user_name

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_user_name)

```rust
// impl TarEntry
pub fn user_name(&self) -> Option<&str>
```

所有者ユーザー名を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 設定されている場合は `Some(&str)`、未設定時は `None`。
* **エラー条件 / 境界挙動：** 失敗しません。

---

### tarentry_group_name

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_group_name)

```rust
// impl TarEntry
pub fn group_name(&self) -> Option<&str>
```

所有者グループ名を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 設定されている場合は `Some(&str)`、未設定時は `None`。
* **エラー条件 / 境界挙動：** 失敗しません。

---

### tarentry_pax_attributes

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_pax_attributes)

```rust
// impl TarEntry
pub fn pax_attributes(&self) -> &[(String, String)]
```

エントリに付与されている PAX 拡張属性の `(key, value)` ペア一覧を返します。

* **引数：** なし（`&self`）。
* **戻り値：** 属性ペアのスライス。
* **エラー条件 / 境界挙動：** 失敗しません。[`TarReader`](../TarReader.md) で読み取ったエントリにはグローバル PAX（`'g'`）をローカル PAX（`'x'` / `'X'`）で上書きマージした結果が格納されます。

---

### tarentry_data

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_data)

```rust
// impl TarEntry
pub fn data(&self) -> &[u8]
```

メモリ上に保持されているエントリのデータバイト列参照を返します。

* **引数：** なし（`&self`）。
* **戻り値：** ペイロードのバイトスライス（ディレクトリ・リンク・未設定時は空スライス）。
* **エラー条件 / 境界挙動：** 失敗しません。

---

### tarentry_into_data

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_into_data)

```rust
// impl TarEntry
pub fn into_data(self) -> Vec<u8>
```

`TarEntry` を消費してデータバイト列 `Vec<u8>` をコピーなしで取り出します。

* **引数：** なし（`self`）。
* **戻り値：** ペイロードの `Vec<u8>`。
* **エラー条件 / 境界挙動：** 失敗しません。

---

### tarentry_set_mode

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_set_mode)

```rust
// impl TarEntry
pub fn set_mode(&mut self, mode: u32)
```

Unix パーミッションモードを設定します。

* **引数：** `mode: u32` — モード値（例：`0o640`, `0o755`）。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** 失敗しません。USTAR ヘッダ書き出し時には下位 21 ビット（`mode & 0o7_777_777`）が使用されます。

---

### tarentry_set_uid_gid

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_set_uid_gid)

```rust
// impl TarEntry
pub fn set_uid_gid(&mut self, uid: u64, gid: u64)
```

所有者ユーザー ID (UID) およびグループ ID (GID) を一括設定します。

* **引数：**
  * `uid: u64` — 所有者 UID
  * `gid: u64` — 所有者 GID
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** 失敗しません。`0o7_777_777` を超える値を設定した場合、`TarFormat::Pax` では自動で PAX `uid` / `gid` 拡張レコードとして書き出され、`TarFormat::Ustar` では書き出し時に `InvalidParameter` となります。

---

### tarentry_set_modified_time

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_set_modified_time)

```rust
// impl TarEntry
pub fn set_modified_time(&mut self, mtime: Option<UtcDateTime>)
```

最終更新日時（UTC）を設定します。

* **引数：** `mtime: Option<UtcDateTime>` — 設定する [`UtcDateTime`](../../System/UtcDateTime.md)、または未設定とする `None`。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** 失敗しません。負の Unix 秒・`0o77_777_777_777` 秒超・非ゼロのサブ秒ナノ秒を含む場合、`TarFormat::Pax` では自動で PAX `mtime` 拡張レコードとしてナノ秒精度で書き出され、`TarFormat::Ustar` では書き出し時に `InvalidParameter` となります。

---

### tarentry_set_link_name

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_set_link_name)

```rust
// impl TarEntry
pub fn set_link_name(&mut self, link: Option<String>) -> CompressionResult<()>
```

シンボリックリンク・ハードリンクのリンク先パス名を検証付きで設定します。

* **引数：** `link: Option<String>` — リンク先パス名、またはクリアする `None`。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件 / 境界挙動：** `Some(text)` に NUL 文字（`'\0'`）が含まれる場合は既存の `link_name` を変更せず [`CompressionErrorKind::InvalidParameter`](../../System.IO.Compression/types/CompressionError.md) を返します。

---

### tarentry_set_user_name

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_set_user_name)

```rust
// impl TarEntry
pub fn set_user_name(&mut self, user: Option<String>) -> CompressionResult<()>
```

所有者ユーザー名を検証付きで設定します。

* **引数：** `user: Option<String>` — ユーザー名、またはクリアする `None`。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件 / 境界挙動：** `Some(text)` に NUL 文字（`'\0'`）が含まれる場合は既存の `user_name` を変更せず [`CompressionErrorKind::InvalidParameter`](../../System.IO.Compression/types/CompressionError.md) を返します。

---

### tarentry_set_group_name

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_set_group_name)

```rust
// impl TarEntry
pub fn set_group_name(&mut self, group: Option<String>) -> CompressionResult<()>
```

所有者グループ名を検証付きで設定します。

* **引数：** `group: Option<String>` — グループ名、またはクリアする `None`。
* **戻り値：** 成功時は `Ok(())`。
* **エラー条件 / 境界挙動：** `Some(text)` に NUL 文字（`'\0'`）が含まれる場合は既存の `group_name` を変更せず [`CompressionErrorKind::InvalidParameter`](../../System.IO.Compression/types/CompressionError.md) を返します。

---

### tarentry_set_length

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_set_length)

```rust
// impl TarEntry
pub fn set_length(&mut self, length: u64)
```

ストリーミング書込（[`TarWriter::write_entry_from_reader`](../TarWriter.md)）時に使用する宣言データ長を設定します。

* **引数：** `length: u64` — `data_reader` から書き出す正確なバイト数。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** 失敗しません。内部の `data` バッファは変更しません。`write_entry_from_reader` 実行時にソースデータが宣言サイズ未満で終了した場合は `UnexpectedEof` となります。

---

### tarentry_set_data

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_set_data)

```rust
// impl TarEntry
pub fn set_data(&mut self, data: Vec<u8>)
```

エントリのペイロードデータをメモリへ格納し、`length` を `data.len() as u64` へ同期更新します。

* **引数：** `data: Vec<u8>` — ペイロードバイト列。
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** 失敗しません。

---

### tarentry_insert_pax_attribute

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentry_insert_pax_attribute)

```rust
// impl TarEntry
pub fn insert_pax_attribute(&mut self, key: impl Into<String>, value: impl Into<String>)
```

PAX 拡張属性を追加または上書きします。

* **引数：**
  * `key: impl Into<String>` — 属性キー（例：`"SCHILY.xattr.user.note"`）
  * `value: impl Into<String>` — 属性値
* **戻り値：** なし（`()`）。
* **エラー条件 / 境界挙動：** 失敗しません。既に同一キーが存在する場合はその値をインプレースで上書きし、存在しない場合は末尾に追加します。`TarFormat::Ustar` で書き出そうとすると `InvalidParameter` で拒否されます。`TarFormat::Pax` で `path` / `linkpath` / `uname` / `gname` / `size` / `uid` / `gid` / `mtime` の自動昇格が同時に発生した場合は、自動生成された PAX レコードが優先されます。

---

### tarentrytype_from_typeflag

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentrytype_from_typeflag)

```rust
// impl TarEntryType
pub const fn from_typeflag(flag: u8) -> Self
```

TAR ヘッダの `typeflag` バイト値から `TarEntryType` へ変換します。

* **引数：** `flag: u8` — TAR ヘッダ 156 バイト目の生タイプフラグ値。
* **戻り値：** `b'0'` または `0` は `RegularFile`、`b'1'` は `HardLink`、`b'2'` は `SymbolicLink`、`b'3'` は `CharacterDevice`、`b'4'` は `BlockDevice`、`b'5'` は `Directory`、`b'6'` は `Fifo`、それ以外は `Other(flag)`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。

---

### tarentrytype_to_typeflag

[コード例を見る](../../../examples/System.Formats.Tar/types/TarEntry.md#tarentrytype_to_typeflag)

```rust
// impl TarEntryType
pub const fn to_typeflag(self) -> u8
```

`TarEntryType` を TAR ヘッダへ書き込む `typeflag` バイト値へ変換します。

* **引数：** なし（`self`、`Copy`）。
* **戻り値：** `RegularFile` は `b'0'`、`HardLink` は `b'1'`、`SymbolicLink` は `b'2'`、`CharacterDevice` は `b'3'`、`BlockDevice` は `b'4'`、`Directory` は `b'5'`、`Fifo` は `b'6'`、`Other(flag)` は保持している `flag`。
* **エラー条件 / 境界挙動：** 失敗しません（`const fn`）。
