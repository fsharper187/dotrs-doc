[仕様トップ](../index.md) > ガイド > 設計思想と .NET 11 からの相違点

# 設計思想と `.NET 11` からの相違点

`dotrs` は `.NET`（`.NET 11`）の直感的な名前空間構成・API 体系を参考にしつつ、`#![no_std]`・外部クレート依存ゼロ・`panic = "abort"`・Rust の所有権モデルに合わせて再設計した独自標準ライブラリです。本ドキュメントは `dotrs` 全体に共通する設計規約と、`.NET 11` からの意図的な仕様変更ルールをまとめたものです（`dotrs-conformance` における仕様基準も兼ねます）。

---

## 1. クレート構成・安全性隔離・プリミティブ型方針

| 項目 | `.NET 11` | `dotrs` の設計 |
| :--- | :--- | :--- |
| 依存基盤 | .NET ランタイム (CLR / GC) | `#![no_std]` + `alloc`（外部クレート依存ゼロ・Rust Edition 2024） |
| `unsafe` と OS 境界 | `DllImport` / `LibraryImport` 等が各所に存在 | OS API・FFI・`unsafe` は最下層 `dotrs-pal` に完全隔離し、上位 12 クレート（`dotrs-math`, `dotrs-async`, `dotrs-core`, `dotrs-crypto`, `dotrs-pqc`, `dotrs-rsa`, `dotrs-toml`, `dotrs-yaml`, `dotrs-xml`, `dotrs-compression`, `dotrs-net`, `dotrs`）は `#![forbid(unsafe_code)]` と OS 条件分岐ゼロを強制 |
| プリミティブ型 | `Int32`, `Int64`, `Double`, `Boolean` 等 | エイリアス型は設けず、Rust 標準プリミティブ（`i32`, `i64`, `f64`, `bool` 等）を使用。構造体・列挙型は `PascalCase`（`Decimal`, `Guid`, `JstDateTime` 等）に統一 |
| 対象ターゲット | .NET ランタイム対応 OS | 全 5 ターゲット：`x86_64-pc-windows-msvc` / `x86_64-unknown-linux-gnu` / `x86_64-unknown-linux-musl` / `x86_64-unknown-uefi` / `x86_64-unknown-none`（`+soft-float` 維持）。`dotrs::runtime` の VTable・ドライバ登録基盤によりベアメタル／独自 OS へ透過接続可能 |

---

## 2. 例外の完全廃止と `Result` / `Option` / Panic-Free 設計

`dotrs` は `[profile.dev]` および `[profile.release]` の双方で **`panic = "abort"`** を採用しています。ライブラリ内部で一度でもパニックが起きるとプロセス全体が即座に強制終了するため、`.NET` のような例外スローを完全に廃止し、以下の Panic-Free 原則を徹底しています。

* **失敗し得る処理は型で表現：** すべて `Result<T, E>` または `Option<T>` を返し、`crates/` 内部での `unwrap()` / `expect()` / `panic!()` / `assert!()` / 境界未検査の添字・スライス操作を禁止しています。
* **ドメインごとの専用エラー型：**

| 領域 | エラー型 / エイリアス | 代表的な用途 |
| :--- | :--- | :--- |
| 入出力・OS・FS・ソケット・TLS・プロセス | [`IoError` / `IoErrorKind` / `IoResult<T>`](../System.IO/types/IoError.md) | ファイル、ストリーム、プロセス、`Guid::create`、`Dictionary::try_get` |
| ベアメタル／UEFI ランタイム | [`RuntimeError` / `RuntimeErrorKind`](../runtime/types/RuntimeError.md) | ベアメタル初期化・モード遷移・FS／Net ドライバ登録・ホスト縮退（`UnsupportedPlatform`） |
| HTTP クライアント・ワイヤ I/O | [`HttpError` / `HttpResult<T>`](../System.Net.Http/types/HttpError.md) | URI・ヘッダ・ステータス・タイムアウト・リダイレクト・プロキシ |
| JSON 解析・直列化 | [`JsonError` / `JsonErrorKind` / `JsonResult<T>`](../System.Text.Json/types/JsonError.md) | 構文エラー・型不一致・必須キー欠落・行番号報告 |
| 文字コード変換 | [`EncodingError` / `EncodingErrorKind`](../System.Text/types/EncodingError.md) | 不正バイト列・表現不能文字・バイト位置報告（`IoError` への `?` 変換可） |
| 正規表現 | [`RegexError` / `RegexErrorKind`](../System.Text.RegularExpressions/types/RegexError.md) | 構文エラー・ネスト上限超過・非対応機能検出 |
| 暗号プリミティブ | [`CryptoError` / `CryptoErrorKind` / `CryptoResult<T>`](../System.Security.Cryptography/types/CryptoError.md) | 秘密鍵データを漏らさない固定静的メッセージ・AEAD 認証失敗 |
| 非同期キャンセル / タイムアウト | [`OperationCanceledError`](../System.Threading/types/OperationCanceledError.md) / [`TimeoutError`](../System.Threading/types/TaskCombinatorTypes.md) | `CancellationToken` 中断、`Task::with_timeout` |
| 数学・線形代数・多倍長整数 | [`MathError` / `MathErrorKind`](../System/types/MathError.md) | `try_clamp`、特異行列分解、多倍長整数パース・ゼロ除算 |
| TOML 解析・編集・直列化 | [`TomlError` / `TomlErrorKind` / `TomlResult<T>`](../System.Text.Toml/types/TomlError.md) | 構文・日時・重複キー・パス・クォータ超過・位置/キーパス付き報告 |
| YAML 解析・編集・直列化 | [`YamlError` / `YamlErrorKind` / `YamlResult<T>`](../System.Text.Yaml/types/YamlError.md) | 構文・循環エイリアス・タグ・マージ・クォータ超過・位置/キーパス付き報告 |
| XML 解析・編集・XPath | [`XmlError` / `XmlErrorKind` / `XmlResult<T>`](../System.Xml/types/XmlError.md) | 整形式・DTD/XXE 遮断・符号化不一致・クォータ超過・位置/パス付き報告 |
| 圧縮・展開・アーカイブ | [`CompressionError` / `CompressionErrorKind` / `CompressionResult<T>`](../System.IO.Compression/types/CompressionError.md) | データ破損・チェックサム不一致・辞書不一致・Zip Bomb/危険パス遮断 |
| 各種パーサー・変換 | [`DecimalParseError`](../System/types/DecimalParseError.md), [`VersionParseError`](../System/types/VersionParseError.md), [`ConvertError`](../System/types/ConvertError.md), [`UriError`](../System/types/UriError.md), [`IpNetworkError`](../System.Net/types/IpNetworkError.md), [`CsvError`](../System.Text.Csv/types/CsvError.md), [`KeyValueError`](../System.Text/types/KeyValueError.md) | フォーマット解析エラー |

* **演算子・汎用乱数の安全なフォールバックと厳密検査版（`checked_*` / `try_*`）：**
  * **`Decimal` の四則演算：** `+`, `-`, `*`, `/`, `%` 演算子は `panic = "abort"` 下でも絶対にパニックせず、範囲超過時は `Decimal::MIN` / `Decimal::MAX` へ飽和、ゼロ除算時は `Decimal::ZERO` へ安全フォールバックします。業務計算でオーバーフローやゼロ除算を厳密に検出する場合は `checked_add` / `checked_sub` / `checked_mul` / `checked_div` / `checked_div_with_rounding` / `checked_rem`（戻り値 `Option<Decimal>`）を使用します。
  * **`Random` の生成と範囲指定：** `Random::new()` は OS CSPRNG 失敗時も時刻・アドレス混合シードへフォールバックします（暗号用途には `Random::fill_secure_bytes` または `System::Security::Cryptography::RandomNumberGenerator` を使用）。`next_i32(min, max)` / `next_i64(min, max)` は `min >= max` でもパニックせず `min` を返し、検証が必要な場合は `Option` を返す `try_next_i32` / `try_next_i64` を提供します。

---

## 3. 添字パニック（`Index`）の廃止と安全な要素参照

`.NET` の `dict["missing"]` や Rust 標準 `Index` トレイトは、キー不在や範囲外アクセス時に例外／パニックを発生させます。`dotrs` では以下の設計に変更しています。

* **`Dictionary` / `OrderedDictionary` の `Index` 実装廃止：** `dict["key"]` 構文は廃止し、目的に応じて 3 つの安全な参照 API を使い分けます。
  * `get(&key) -> Option<&V>`：存在しない可能性を `Option` で扱う場合
  * `try_get(&key) -> IoResult<&V>`：不在時に `IoErrorKind::NotFound` を返し、`?` 演算子でエラー伝播したい場合
  * `get_or<'a>(&'a self, &key, default: &'a V) -> &'a V`：不在時の既定値参照を直接受け取る場合
* **例外的に維持される `JsonValue` / `JsonObject` の `Index`：** `JsonValue` と `JsonObject` の `val["key"]` および `val[index]` は、キー不在・型不一致・範囲外であっても絶対にパニックせず静的参照 **`&JsonValue::Null`** を返すため、安全性が保たれた例外として維持しています。

---

## 4. 生成コンストラクタ命名規約（`new` vs `create`）

初期化が失敗し得るかどうかを関数名だけで判別できるよう、以下の規約で統一しています。

* **失敗しない生成（`new` / `from_*` / `with_*`）：** 引数検証やシステム資源確保に失敗しない場合は `Self` を直接返します（例：`Dictionary::new()`, `Sha256::new()`, `Aes256Gcm::new(&key)`, `HttpHeaders::new()`, `Cursor::new(buf)`）。
* **失敗し得る生成（`create` / `create_*` / `parse` / `try_parse`）：** OS 乱数取得・ファイル/プロセス資源確保・構文解析等で失敗し得る場合は `Result<Self, E>` または `Option<Self>` を返します。
  * 例：`Guid::create() -> IoResult<Guid>`（旧 `new_guid` を廃止）、`Guid::create_v7() -> IoResult<Guid>`、`Regex::create(pattern) -> Result<Regex, RegexError>`、`TempFile::create() -> IoResult<TempFile>`、`P256SigningKey::create_random() -> CryptoResult<Self>`。

---

## 5. 命名規約と非同期・キャンセルトークン規約

* **識別子の大文字・小文字規則：**
  * 名前空間モジュールおよび型・トレイトは `.NET` 親和の `PascalCase`（クレートルートで `#![allow(non_snake_case)]` を有効化）。
  * 関数・メソッド・変数は Rust 標準の `snake_case`、定数・`static` は `SCREAMING_SNAKE_CASE`。
* **非同期メソッドとキャンセルトークン規約：**
  * 同期メソッド `foo` に対応する非同期版には必ず **`_async`** 接尾辞を付けます（例：`read_all_text` → `read_all_text_async`、`send` → `send_async`）。
  * `CancellationToken` を受け取るキャンセル対応版には **`_with_token_async`**（または強制終了付き `wait_with_token_or_kill_async`、`delay_with_token`）を付けます。

---

## 6. UTF-8 基準文字列モデルと Pure Safe Rust 文字コード変換

| 項目 | `.NET 11` | `dotrs` の設計 |
| :--- | :--- | :--- |
| 内部文字列表現 | UTF-16 (`char` = 16-bit コード単位) | UTF-8（Rust `str` / `String`） |
| インデックス・長さの基準 | UTF-16 コード単位位置 | `RegexMatch::index` / `length` や `EncodingError::offset()` / `length()` 等はすべて **UTF-8 バイト位置・バイト長** 基準 |
| 文字コード変換 (`Encoding`) | OS / ICU 依存、BOM やフォールバック設定が複雑 | `feature = "encoding"` により Win32 / `iconv` 非依存の **Pure Safe Rust 13 種**（UTF 6 種 / ASCII / Latin1 / Shift-JIS [CP932] / EUC-JP / ISO-2022-JP / EBCDIC CP930・CP939）を搭載し、Windows / Linux 間で 100% 同一結果を保証 |
| 未定義文字・境界処理 | 例外またはプラットフォーム依存置換 | **4 モード変換 API**（Strict / Lossy・Replace / `DecodeMap`・`EncodeMap` / `EncodeSink` フック）、波ダッシュ等 7 組記号揺れ吸収、および文字境界・`SO`/`SI`・`ESC(B` 保護付きの固定バイト長切り詰め＆パディングを搭載 |

---

## 7. ロケール非依存の数値・日時書式と型分離された日時設計

* **ロケール（`CultureInfo`）非依存：** 数値（`Decimal`, `f64` 等）・日時・`AsciiIgnoreCase` 比較はシステムロケールに一切依存せず、常に決定論的な Invariant 表現（`'.'` 小数点、ISO 8601、ASCII 規則）で動作します。
* **曖昧な `DateTime` (`DateTimeKind`) の廃止と用途別型分離：**

| `dotrs` の型 | 役割と `.NET 11` からの改善点 |
| :--- | :--- |
| [`UtcDateTime`](../System/UtcDateTime.md) | 常に UTC 絶対時刻。`DateTimeKind` の取り違えを型レベルで排除。RFC 9110 / 1123 の `to_http_date` / `parse_http_date` を内蔵 |
| [`JstDateTime`](../System/JstDateTime.md) | 日本標準時（UTC+09:00 固定）専用。`+09:00` 付き ISO 8601 およびオフセット無し日本ローカル表記の双方を受理 |
| [`OffsetDateTime`](../System/OffsetDateTime.md) | `-14:00`〜`+14:00`（分単位）の固定オフセットを保持。`==` / `Ord` / `Hash` は UTC 絶対瞬間で比較し、オフセット値まで含めた厳密一致は `exact_eq` で明示判定 |
| [`DateOnly`](../System/DateOnly.md) | 時刻・タイムゾーンを持たない純粋暦日（`0001-01-01`〜`9999-12-31`）。`add_months` / `add_years` は月末超過時に安全な最終日クランプを実施 |
| [`TimeOnly`](../System/TimeOnly.md) | 日付を持たない時刻（`00:00:00`〜`23:59:59.999999999`）。日またぎ回数付き `add_wrapping` や `elapsed_since` を提供 |
| [`TimeSpan`](../System/TimeSpan.md) | 符号付きナノ秒精度の時間間隔。コロン記法と単位記法（`"10s"`, `"250ms"` 等）をパース可能 |

---

## 8. ReDoS ゼロの線形時間正規表現エンジン (`System::Text::RegularExpressions`)

`.NET` の標準バックトラッキング `Regex` と異なり、`dotrs` の `Regex` は **Thompson NFA + PikeVM** で実装されており、入力長 $N$・NFA 状態数 $M$ に対して最悪計算量 **$O(N \times M)$** で完了します（ReDoS 脆弱性が構造的に発生しません）。

* **ASCII 既定クラスと Unicode スカラー範囲の両立：** `\d`, `\w`, `\s`, `\b` および `RegexOptions::IGNORE_CASE` はゼロテーブルの ASCII 規則としつつ、`[あ-ん]` や否定クラス `[^0-9]`・`\D`・`\W`・`\S` は UTF-8 `char` 単位で正確に一致します。
* **線形時間保証のための意図的な非対応機能：** 後方参照（`\1`〜`\9`, `\k<...>`）、先読み/後読み（`(?=...)`, `(?!...)`, `(?<=...)`, `(?<!...)`）、アトミックグループ（`(?>...)`）、Unicode プロパティ（`\p{...}`）は意図的に非対応とし、コンパイル時に `RegexErrorKind::UnsupportedFeature` を返します。
* **DoS 防御上限：** 括弧ネスト深さ上限 `128`（`NestingTooDeep`）、単一量指定子展開上限 `1,000`・NFA 状態数上限 `16,384`（`PatternTooLarge`）を設けています。

---

## 9. v1.1 〜 v1.2 で確立した 5 大設計原則

1. **Pure Safe Rust による 3 環境 0 ULP 決定論的浮動小数点数学（`dotrs-math`）**
   * `libm` やプラットフォーム依存の C 数学ライブラリを一切リンクせず、厳密ソフトウェア FMA、倍精度拡張演算（HiLo）、および Cody-Waite / Payne-Hanek 多倍長区間縮小を `#![forbid(unsafe_code)]` で実装しています。
   * Windows MSVC・Linux `glibc`・Linux `musl` の全 3 環境間で浮動小数点演算結果がビット単位で一致する決定論性を担保し、[`System::Math`](../System/Math.md) / [`System::MathF`](../System/MathF.md) フルセットおよび [`System::Numerics`](../System.Numerics/index.md) 全 10 型を提供します。
2. **`System::Text` 直列化統一と 2 層無損失ドキュメントアーキテクチャ**
   * テキスト系フォーマットは `dotrs::System::Text::{Json, Csv, KeyValueText, Toml, Yaml}` へ統一配置し、バイナリコンテナは `dotrs::System::Formats::Tar` へ分離しています。
   * [`Toml`](../System.Text.Toml/index.md) / [`Yaml`](../System.Text.Yaml/index.md) / [`Xml`](../System.Xml/index.md) では、「第 1 層：高速な値モデル・ストリーミング変換」と「第 2 層：コメント・空白・インデント・改行・BOM 等の装飾を保持して 1 バイト一致の無損失往復と部分編集を行う Document モデル（`TomlDocument`, `YamlDocument`, `YamlDocumentStream`, `XDocument::parse_lossless`）」の 2 層設計を採用しています。
3. **非 LINQ 方針による単一 `dotrs::System::Xml` 統合**
   * Rust ではイテレータ標準基盤が充実しているため `.NET` の `System.Xml.Linq` 相当の別名前空間は設けず、第 1 層（`XmlReader` / `XmlWriter` / `XmlConvert`）と第 2 層（`XDocument` / `XElement` / `XName` / XPath サブセット / 無損失往復）を単一の [`dotrs::System::Xml`](../System.Xml/index.md) 名前空間へ統合しています。
4. **日本語レガシー文字コード自動判別・5 段階 ZIP 文字化け復元・NFD 3 モード制御**
   * [`System::Xml`](../System.Xml/index.md) は `xml` Feature に `encoding` を自動連携し、BOM・XML 宣言から `UTF-8` / `UTF-16` / `Shift_JIS` / `EUC-JP` / `ISO-2022-JP` 等を自動判別します。
   * [`System::IO::Compression`](../System.IO.Compression/index.md) および [`System::Formats::Tar`](../System.Formats.Tar/index.md) では、旧 Windows 互換の `ZipTextEncoding::LegacyJapaneseDual` 出力、5 段階のアーカイブ名文字化け自動復元、および単独の濁点・半濁点を誤合成せずに macOS 由来の結合濁点を吸収する [`UnicodeNameNormalization`](../System.IO.Compression/types/ExtractOptions.md) 3 モード（`Auto`, `ComposeVoicedMarks`, `Preserve`）を備えています。
5. **クォータ・XXE・Zip Slip 遮断によるゼロトラスト防御**
   * 非信頼入力からの DoS / 脆弱性を防ぐため、[`TomlQuota`](../System.Text.Toml/types/TomlQuota.md)、[`YamlQuota`](../System.Text.Yaml/types/YamlQuota.md)（エイリアス展開爆弾・深さ・ノード数制限）、[`XmlQuota`](../System.Xml/types/XmlQuota.md) および既定 `DtdPolicy::Prohibit`（XXE / Billion Laughs 完全遮断）、[`ArchiveQuota`](../System.IO.Compression/types/ArchiveQuota.md)（展開後サイズ・圧縮比制限・Zip Slip 防止・展開先親ディレクトリのシンボリックリンク検査）を標準装備しています。

---

## 10. 暗号・TLS 境界と別リポジトリへの機能分離方針

* **暗号実装 (`dotrs-crypto` / `dotrs-rsa` / `dotrs-pqc` — `System::Security::Cryptography`)：**
  * 外部暗号ライブラリや OpenSSL・`ncrypt.dll` に依存しない Pure Safe Rust 実装であり、秘密比較 `fixed_time_eq`、DSE 抑止付きゼロ消去 `Zeroizing<T>` / `zeroize_bytes`、S-Box テーブル参照ゼロのビットスライス AES-GCM / AES-CBC、定数時間パディング検証（`AesCbc` / `Rsa`）、復号認証タグ失敗時の呼び出し元バッファ即座ゼロクリア、4-bit 固定窓定数時間モンゴメリ乗算＋CRT＋RSA ブラインディング＋Bellcore 再検証、および `MLKem` 暗黙拒否デカプセル化を標準装備しています。
  * OS CSPRNG（`bcrypt.dll` / `getrandom`）失敗時は疑似乱数へフォールバックせず、バッファをゼロ消去して `CryptoErrorKind::RandomGenerationFailed` を返します（TLS・OS 暗号系ライブラリを一切リンクしないため、`crypto` / `rsa` / `pqc` はいずれも `offline` メタ Feature に含まれます）。
  * レガシー互換専用の `Sha1` / `HmacSha1` / `Pbkdf2::pbkdf2_hmac_sha1` は WebSocket ハンドシェイク等との互換限定で提供しています。
* **HTTP 自動解凍ブリッジの疎結合構成：**
  * `dotrs-net` 単体は圧縮クレート非依存のまま [`ContentDecoder`](../System.Net.Http/types/ContentDecoder.md) トレイトフックのみを持ち、`dotrs` ファサードで `compression` と `net` の両 Feature が有効な場合のみ、[`System::IO::Compression`](../System.IO.Compression/HttpCompression.md) へ標準 4 デコーダ（`gzip`, `deflate`, `zlib`, `zstd`）および `HttpClientBuilderCompressionExt` が合流公開されます。
* **高速ビルド（5.0 秒ゲート）維持のための別リポジトリ分離境界：**
  `dotrs-math`・`dotrs-toml`・`dotrs-yaml`・`dotrs-xml`・`dotrs-compression`（v1.1〜v1.2）、および拡張暗号（SHA-3 / Keccak256 / SHAKE / HMAC-SHA3 / BLAKE2b / Argon2id / AES-CBC）・`dotrs-rsa`・`dotrs-pqc`（v1.3）は本体ワークスペース（全 13 クレート；`dotrs-rsa` / `dotrs-pqc` は Stage 4 並列サブクレートとして配置し Phase 1 `<= 5.0s` と OS 暗号非リンク 0 件を両立）へ統合されました。以下の特定用途向け領域は引き続き `dotrs` 本体から分離し、必要に応じて別リポジトリから組み合わせて利用する設計です。
  * **JWT / 認証トークン拡張：** `dotrs-jwt`
  * **ローカル IPC（`NamedPipe` / `UnixDomainSocket`）・シリアル通信：** `dotrs-ipc` / `dotrs-serial`
  * **サーバー/バッチ/DB/GUI 等の応用フレームワーク：** `dotrs-kestrel` / `dotrs-webjob` / `dotrs-sqlclient` / `dotrs-gui` / `dotrs-audio` 等
