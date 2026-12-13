# `dotrs` 標準ライブラリ 開発・利用ガイド (`dotrs_doc.md`)

`dotrs` は、外部クレート依存ゼロ・`#![no_std]` + `alloc`（Rust Edition 2024、`panic = "abort"`）で構築されたクロスプラットフォーム独自標準ライブラリです。

---

## 1. クレート階層と責務

| クレート | `#![no_std]` | `unsafe` 扱い | 主な責務 |
| :--- | :--- | :--- | :--- |
| `dotrs-pal` | はい | 隔離層（許可） | OS ヒープ・時刻・ローカル時差・暗号乱数・スレッド・同期プリミティブ（`Mutex` / `Condvar::wait_timeout` / `RwLock` / `OnceLock`）・端末制御（Raw モード・キー入力・TTY）・シグナル・標準入出力・環境・拡張 FS / 監視（`ReadDirectoryChangesW` / `inotify`）・ソケット・プロセス（リソース/生存確認含む）・TLS の低水準抽象化 |
| `dotrs-async` | はい | `#![forbid(unsafe_code)]` | `block_on`, `Task` (`run` / `try_run` / `delay` / `delay_with_token` / `with_timeout` / `when_all` / `when_all_vec` / `when_any` / `when_any_vec` / `yield_now`), 単一常駐タイマーディスパッチャ, 軽量ワーカープール, `CancellationTokenSource` (`create_linked`), `AsyncSemaphore`, `AsyncMutex`, `PeriodicTimer`, `Channels` (`Channel`) |
| `dotrs-core` | はい | `#![forbid(unsafe_code)]` | `Buffers::ByteSet`, `Console` (`ConsoleColor` / `RawModeGuard` / `KeyEvent` / `read_password`), `Convert` / `ConvertError`, `Decimal` / `DecimalParseError`, `Environment`, `Guid` (`create` / `create_v7`), `Math` / `MathF` / `MidpointRounding`, `Random`, `TimeSpan`, `UtcDateTime`, `JstDateTime`, `OffsetDateTime`, `DateOnly`, `TimeOnly`, `DayOfWeek`, `local_utc_offset`, `Version` / `SemVer`, `Collections` (`Dictionary::try_get`/`get_or`/`entry`, `HashSet`, `AsciiIgnoreCase`, `PriorityQueue`, `OrderedDictionary`, `SortedSet`), `Diagnostics` (`Stopwatch::get_timestamp`, `ShutdownSignal`, `Process`, `ProcessResourceUsage`, `ProcessEncoding`), `Logging`, `Threading` (`RwLock`, `OnceLock`, `LazyLock`, `sleep`), `IO` (`SliceCursor`, `BufReader`/`BufWriter`/`BufRead`, `Take`, `copy`, `Path` 正規化・相対解決, `FileMetadata`, `TempFile`/`TempDirectory`, `FileLockGuard`, `DiskSpaceInfo`, `WalkOptions`, `PollingWatcher`, `FileSystemWatcher`, `Hashing::{Crc32, XxHash64}`), `Text` (`KeyValueDocument` / `KeyValueText`, `Csv`, `Json`, `Encoding` / `EncodingReader` / `EncodingWriter`, `RegularExpressions`, `glob_match` / `path_glob_match`, 文字表示幅・`WidthTargets` 半角/全角変換・かな変換) |
| `dotrs-crypto` | はい | `#![forbid(unsafe_code)]` | `dotrs-pal`（`default-features = false`、OS CSPRNG のみ）へ独立依存し `dotrs-core` と並列ビルド。`System::Security::Cryptography`: `CryptoError*`, `RandomNumberGenerator`, `fixed_time_eq`, `Zeroize`/`Zeroizing`, `Sha256`/`384`/`512`, `Sha1`（互換限定）, `Ripemd160`, `HmacSha256`/`384`/`512`/`1`, `HkdfSha256`/`384`/`512`, `Pbkdf2`, `ChaCha20Poly1305`, 定数時間ビットスライス `Aes128Gcm`/`Aes256Gcm`, `Secp256k1`, `P256`, `Ed25519`/`X25519`, 最小 PEM/ASN.1 DER（PKCS#8/SEC1/SPKI）鍵入出力 |
| `dotrs-net` | はい | `#![forbid(unsafe_code)]` | `Uri`, `Dns`, `TcpStream`, `TcpListener`, `TlsStream`, `HttpClient` |
| `dotrs` | はい | `#![forbid(unsafe_code)]` | `dotrs::System`（`System::Security::Cryptography` 含む）統合名前空間、`dotrs::prelude`、`dotrs::runtime`、`dotrs::entry!` / `dotrs::async_entry!` |

---

## 2. Windows / Linux 単一ソースでの `#![no_std]` バイナリ作成

`dotrs::entry!` および `dotrs::async_entry!` マクロを使用すると、`#[panic_handler]` と OS ごとのエントリシンボル（Windows の `mainCRTStartup` / Linux CRT 連携の `main`）が `dotrs-pal` 経由で自動生成されます。利用者側のコードには `#[cfg(target_os = ...)]` や `unsafe` を一切書く必要がありません。

```rust
#![no_std]
#![no_main]
#![forbid(unsafe_code)]
#![windows_subsystem = "console"]

use dotrs::prelude::*;

fn app_main() -> u32 {
    Console::write_line("Hello from dotrs on Windows & Linux!");
    0
}

dotrs::entry!(app_main);
```

非同期エントリポイントを使う場合は `dotrs::async_entry!(async_app_main);` を使用します。戻り値には `()`、`u32`、`i32`、および `Result<T, E>`（エラー時は標準エラー出力へ `Error: ...` を出力し終了コード `1` を返却）を指定できます。

### `System::Threading` 同期プリミティブと非同期タイマー・タスク

* **`Mutex<T>` / `Condvar` (`const fn` 初期化と `wait_timeout`):**
  * `Mutex::new` および `Condvar::new` は Windows / Linux 双方で `const fn` であり、`static` 変数へ直接配置できます（ヒープ確保不要）。
  * `Condvar::wait_timeout(&self, guard, timeout: core::time::Duration) -> (MutexGuard<'_, T>, WaitTimeoutResult)` を提供し、`WaitTimeoutResult::timed_out()` でタイムアウト有無を判定できます。
* **単一常駐タイマーディスパッチャ (`Task::delay` / `CancellationTokenSource::cancel_after_ms`):**
  * 待機タイマーは呼び出しごとに OS スレッドを増殖させず、最小ヒープ（`BinaryHeap`）＋ `Weak` 参照を用いる **単一常駐タイマーディスパッチャ** へ集約されています。
  * 途中で `DelayTask` や `CancellationTokenSource` が破棄（`Drop`）された場合も本体状態は即座に解放され、ヒープ内の失効エントリは自動圧縮されます。待機中のタイマーが無い間は `Condvar::wait` で完全休止（CPU 0%）します。
* **Panic-Free なタスク起動・軽量ワーカープール・合成コンビネータ (`Task`):**
  * `Task::try_run` はスレッド起動・プール投入不能時にパニックせず `None` を返します。`Task::run` は通常どおり共有ワーカースレッドプールで実行し、投入不能時は呼び出し側スレッドで安全にフォールバック実行します。
  * `Task::yield_now`、`Task::with_timeout` / `Task::with_timeout_ms`（`TimeoutError`）、`Task::when_all_vec`、`Task::when_any`（`Either2`）/ `Task::when_any_vec`、および連動キャンセル **`CancellationTokenSource::create_linked` / `create_linked2`** を提供します。
* **同期・非同期プリミティブとチャネル (`RwLock` / `OnceLock` / `LazyLock` / `AsyncSemaphore` / `AsyncMutex` / `PeriodicTimer` / `Channels`):**
  * 同期系として `RwLock<T>`・`OnceLock<T>`・`LazyLock<T, F>`・`Mutex::try_lock`・`current_thread_id`・`sleep(TimeSpan)` を提供します。
  * 非同期系として `AsyncSemaphore`（借用/所有パーミット・キャンセルトークン対応）・`AsyncMutex<T>`・ドリフト抑制付き `PeriodicTimer`、および `System::Threading::Channels::Channel`（`create_unbounded` / `create_bounded` / `create_bounded_with_options`：4 種の `BoundedChannelFullMode` 対応 MPMC チャネル）を備えます。

### `System` コア型・コレクションの Panic-Free API 規約（`Guid` / `Dictionary` / `Random`）

`dotrs` は `panic = "abort"` を採用しているため、ライブラリ内部でパニックを起こさず安全にエラー伝播・フォールバックできる以下の API 規約を採用しています。

* **UUID v4 生成 (`Guid::create`):**
  * 旧 `Guid::new_guid()` は廃止され、OS の暗号論的乱数生成が失敗した場合に `IoError` を返す **`Guid::create() -> IoResult<Guid>`** へ統一されました。
* **連想配列検索 (`Dictionary::try_get` / `Dictionary::get_or`):**
  * キー不在時にパニックする `dict["key"]`（`Index` 実装）は廃止されました（静的な `&JsonValue::Null` を返しパニックしない `JsonValue` / `JsonObject` の `Index` のみ例外として維持しています）。
  * 値参照の取得には、`Option<&V>` を返す `get` のほか、`?` 演算子でエラー伝播できる **`try_get(&self, key) -> IoResult<&V>`**（不在時は `IoErrorKind::NotFound`）および既定値参照を返す **`get_or<'a>(&'a self, key, default: &'a V) -> &'a V`** を使用してください。
* **疑似乱数 (`Random::new` / `next_i32`・`next_i64` / `try_next_i32`・`try_next_i64`):**
  * `Random::new()` は通常どおり OS の暗号論的乱数で初期化し、万一取得に失敗した場合でもパニックせず時刻・アドレス混合シードへ安全にフォールバックします（暗号用途には `Random::fill_secure_bytes` または `Guid::create` を使用してください）。
  * `next_i32(min, max_exclusive)` / `next_i64(min, max_exclusive)` は `min >= max_exclusive` でもパニックせず `min` を返します。範囲の妥当性を `Option` で明示検査したい場合は **`try_next_i32`** / **`try_next_i64`** を使用してください。

### 基本数学関数 (`Math` / `MathF` / `MidpointRounding`) とバージョン型 (`Version` / `SemVer`)

* **基本数学関数 (`System::Math` / `System::MathF` / `System::MidpointRounding`):**
  * `#![no_std]` 環境で OS 依存の `libm` を参照せず、IEEE 754 ビット演算（Pure Safe Rust・すべて `const fn`）で `abs`・`copysign`・`signum`・`trunc`・`floor`・`ceil`・`round`（`ToEven`）・`round_away_from_zero`（`AwayFromZero`）・`round_with_mode`・`fract`・`sqrt`（0.5 ULP 精度）を提供します。
  * 定数 `PI`・`E`・`TAU`・`SQRT_2`・`LN_2`・`LN_10` を備え、`MidpointRounding`（`ToEven`, `AwayFromZero`, `ToZero`, `ToNegativeInfinity`, `ToPositiveInfinity`）は `prelude` からも直接利用できます。
  * **分離方針:** 超越関数（`sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`, `exp`, `ln`, `log2`, `log10`, `powf`, `cbrt`, `hypot`）およびベクトル・行列型（`System.Numerics` 互換）は、`dotrs` 本体の高速ビルドと極小バイナリを維持するため別リポジトリ `dotrs-math` へ分離しています。
* **バージョン型 (`System::Version` / `System::SemVer` / `System::VersionParseError`):**
  * `Version` は .NET `System.Version` 互換の 2〜4 要素数値バージョン（`major.minor[.build[.revision]]`）を表し、`try_parse` / `parse`（`FromStr`）および順序比較を提供します。
  * `SemVer` は Semantic Versioning 2.0.0 準拠（先行ゼロ禁止、プレリリース優先順位比較、比較・`Hash` からのビルドメタデータ除外、`exact_eq`、および `is_compatible_with` 互換判定）を提供し、`Version` とともに `dotrs::prelude` から利用できます。

```rust
use dotrs::prelude::*;
use dotrs::System::Math;

let r = Math::round_with_mode(2.5, MidpointRounding::AwayFromZero); // 3.0
let s = Math::sqrt(2.0); // const fn 評価も可能
let v = Version::try_parse("1.2.0");
let sv = SemVer::try_parse("1.2.0-rc.1+build.42");
```

### 10 進固定小数点型 (`System::Decimal`)

2 進浮動小数点誤差を完全に排除した業務金額・会計計算や TDS バイナリ連携向けに、128 bit 10 進固定小数点型 **`System::Decimal`**（`dotrs::prelude::Decimal`）および **`System::DecimalParseError`** を提供します。

* **16 バイト `.NET` 互換メモリ表現と TDS 生パーツ API:**
  * `lo`, `mid`, `hi`（96 bit 整数仮数）と `flags`（符号ビット・10 進スケール `0..=28`）の 4 × `u32`（16 バイト）レイアウトを採用しています。
  * `from_parts` / `to_parts`、`from_u32_parts` / `to_u32_parts`、`from_bits` / `to_bits`（.NET `GetBits` 互換）、`from_i128_with_scale` / `from_u128_with_scale`、`new(mantissa, scale)` をすべて Panic-Free な `const fn` として提供します（`scale > 28` や予約ビット非ゼロは `None` を返します）。
* **正規化比較・`Hash` 一致:**
  * `PartialEq` / `Eq` / `Hash` は内部で `normalize()` した値で判定するため、`1.50 == 1.5` および `-0.00 == 0` が成立し、`Dictionary<Decimal, V>` や `HashSet<Decimal>` のキーとして一貫して利用できます。
* **192 bit 中間精度による四則演算・剰余（`checked_*` と演算子の安全フォールバック）:**
  * `checked_add` / `checked_sub` / `checked_mul` / `checked_neg` / **`checked_div`**（既定 `ToEven`）/ **`checked_div_with_rounding`**（`MidpointRounding` 指定）/ **`checked_rem`** は 192 bit 中間演算を行い、ゼロ除算や 96 bit 整数部の表現範囲超過時は `None` を返します。
  * `panic = "abort"` 下での安全性を保証するため、`+`, `-`, `*`, `/`, `%`, `-x` および `+=`, `-=`, `*=`, `/=`, `%=` 演算子はパニックせず飽和（`Decimal::MIN` / `Decimal::MAX`）またはゼロ除算時 `Decimal::ZERO` へ安全にフォールバックします。ゼロ除算やオーバーフローを厳密に検出する必要がある業務計算では `checked_*` 系メソッドを使用してください。
* **`MidpointRounding` 丸め・端数処理・数値変換:**
  * `round(decimals)`（`ToEven`）および `round_with_mode(decimals, mode)` により `MidpointRounding` 全 5 モード（`ToEven`, `AwayFromZero`, `ToZero`, `ToNegativeInfinity`, `ToPositiveInfinity`）に対応し、`trunc` / `floor` / `ceil` / `fract` を備えます。
  * `to_i64` / `to_u64` / `to_i128`（整数部抽出・範囲外は `None`）、`try_from_f64`（最短 10 進変換、`NaN` / `Infinity` / 範囲外は `None`）、`to_f64` を提供します。
* **文字列パース・固定小数点フォーマット:**
  * `Decimal::try_parse`、`Decimal::parse`（`FromStr`、エラー型 `DecimalParseError::{Empty, InvalidFormat, Overflow}`）は前後空白トリム・符号・小数・指数表記（`e`/`E`）を受理し、末尾スケールゼロ（例: `"12.50"` → `scale = 2`）を保持します。
  * `Display` / `ToString` は指数表記を使わず常に固定小数点表記（例: `"0.005"`、`-0.00` は `"0.00"`）で出力します。
* **`System::Text::Json` 相互運用（`feature = "json"`）:**
  * `JsonSerialize` / `From<Decimal> for JsonValue` は 29 桁精度と末尾スケールゼロを保護するため **JSON 文字列** として出力します。
  * `JsonDeserialize` は **JSON 文字列と JSON 数値（`JsonValue::Number`）の双方** を受理するため、`dotrs` 出力 JSON との完全往復および外部 REST API が返す JSON 数値の取り込みの両方に対応します。

```rust
use dotrs::prelude::*;

if let (Some(price), Some(tax)) = (Decimal::try_parse("19.99"), Decimal::try_parse("1.10")) {
    let gross = price.checked_mul(tax); // Some(21.989)
    let billed = gross.map(|v| v.round_with_mode(2, MidpointRounding::AwayFromZero)); // Some(21.99)
    let json_text = JsonSerializer::serialize(&billed); // Ok("\"21.99\"")
    let _ = json_text;
}
```

### 日時・暦日・時刻・タイムゾーンオフセット型 (`DateOnly` / `TimeOnly` / `UtcDateTime` / `JstDateTime` / `OffsetDateTime` / `TimeSpan`)

タイムゾーン混在バグを型レベルで防ぐため、用途に応じた専用の日時型・暦日型・時刻型を提供します（`DateOnly`, `TimeOnly`, `DayOfWeek`, `UtcDateTime`, `JstDateTime`, `OffsetDateTime`, `TimeSpan` はすべて `dotrs::prelude` から直接利用できます）。

* **時間間隔 (`System::TimeSpan`):**
  * 符号付きナノ秒精度で時間差を表し、各種単位生成（`from_days`〜`from_nanos`）・要素ゲッター（`days`, `hours`, `minutes`, `seconds`, `milliseconds`, `microseconds`, `nanoseconds`）・合計値（`total_secs`, `total_minutes_f64`, `total_hours_f64`, `total_days_f64`）を備えます。
  * **`TimeSpan::try_parse`** / `FromStr` により、コロン記法（`"-1.02:03:04.500"`, `"01:30:00"`）および単位記法（`"10s"`, `"250ms"`, `"2h"`, `"100µs"`）を安全にパースできます。
* **暦日・時刻・曜日 (`System::DateOnly` / `System::TimeOnly` / `System::DayOfWeek`):**
  * `DateOnly` はタイムゾーンを持たない `0001-01-01`〜`9999-12-31` の純粋な日付型です。`add_months` / `add_years` は月末日を超える場合に安全に最終日へクランプします（例: `2024-01-31 + 1ヶ月` → `2024-02-29`、`2025-01-31 + 1ヶ月` → `2025-02-28`）。`and_time_utc` / `and_time_jst` で時刻と結合できます。
  * `TimeOnly` は `00:00:00`〜`23:59:59.999999999` の時刻型です。`add_wrapping` で日またぎ回数付き加算、`elapsed_since` で 24 時間折り返し経過時間を算出でき、`"HH:MM"` / `"HH:MM:SS.fffffffff"` のパースに対応します。
* **UTC・JST・任意オフセット日時 (`UtcDateTime` / `JstDateTime` / `OffsetDateTime` / `local_utc_offset`):**
  * `UtcDateTime` は `day_of_week`, `day_of_year`, `date`, `time`, `to_jst`, `to_offset`, `to_local` に加え、RFC 9110 / RFC 1123 準拠の **`to_http_date` / `parse_http_date`**（曜日整合検証付き）を提供します。
  * **`JstDateTime`** は日本標準時（UTC+09:00 固定）専用の日時型で、ISO 8601（`parse_iso8601`）とオフセット無しの日本ローカル文字列（`parse_local_jst`: `"2026-12-01 19:40:30"`）の双方をパースでき、`+09:00` 付き ISO 8601 で出力します。
  * **`OffsetDateTime`** は `-14:00`〜`+14:00`（`-840..=840` 分）の固定オフセットを保持する日時型です。`==` / `Ord` / `Hash` は **UTC 絶対瞬間** を基準に比較し、オフセット値まで含めた厳密一致には **`exact_eq`** を使用します。
  * **`local_utc_offset_minutes() -> i16`** および **`local_utc_offset() -> TimeSpan`** は、OS（Windows `GetTimeZoneInformation` / Linux `localtime_r`）から現在のローカル時差を取得します。

```rust
use dotrs::prelude::*;
use dotrs::System::{local_utc_offset, local_utc_offset_minutes};

if let (Some(d), Some(t)) = (DateOnly::try_parse("2024-01-31"), TimeOnly::try_parse("23:30:00")) {
    let feb = d.add_months(1); // Some(2024-02-29)
    let (wrapped, days) = t.add_wrapping(TimeSpan::from_hours(1)); // (00:30:00, 1)
    let jst = d.and_time_jst(t);
    let odt = OffsetDateTime::parse_iso8601("2026-12-01T09:00:00+09:00");
    let _ = (feb, wrapped, days, jst.to_utc(), odt, local_utc_offset_minutes(), local_utc_offset());
}
```

### UUID v7 (`Guid`)・`Random` 拡充・`Convert`・`Environment` 拡充

* **単調増加 UUID v7 と書式・括弧パース (`System::Guid`):**
  * **`Guid::create_v7() -> IoResult<Guid>`** は RFC 9562 準拠（48 bit Unix ミリ秒＋12 bit 単調増加カウンタ＋62 bit 暗号乱数）の UUID v7 を生成し、同一ミリ秒内の連続呼び出しでも厳密なバイト順・文字列順単調増加を保証します。テスト・再現用の **`Guid::create_v7_with_timestamp(UtcDateTime)`** も備えます。
  * **`version()`**（v4 なら `4`、v7 なら `7`）および **`timestamp_millis_v7()`**（v7 のみ先頭 48 bit ミリ秒）を提供します。
  * **`to_string_n()`**（ハイフンなし 32 文字 `.NET "N"` 書式）および **`to_string_b()`**（波括弧付き 38 文字 `.NET "B"` 書式）を備え、`try_parse` / `FromStr` は `D` / `N` / `B` (`{...}`) / `P` (`(...)`) 各形式を受理します（括弧の不一致は拒否）。
* **乱数ユーティリティ拡充 (`System::Random`):**
  * **`shuffle`**（Fisher-Yates 法によるインプレースシャッフル）、**`choose`** / **`choose_mut`**（空スライス時は `None`）、**`get_hex_string(char_len, lowercase)`**、OS 暗号論的乱数を使う **`create_secure_hex_string(char_len, lowercase)`**、および指定文字集合から生成する **`get_string(choices, length)`** を提供します。
* **バイナリ・テキスト相互変換 (`System::Convert` / `System::ConvertError`):**
  * `Convert`（`dotrs::prelude::Convert`）により、標準 Base64（`to_base64_string` / `from_base64`：ASCII 空白無視・厳格パディング検証）、RFC 4648 §5 Base64Url（`to_base64_url_string` / `from_base64_url`：パディングなし出力・デコード時はパディング有無双方を受理し剰余 1 文字は `InvalidLength`）、および 16 進文字列（`to_hex_string` / `to_hex_string_lower` / `from_hex`）の相互変換を提供します。
* **OS・環境情報・標準ディレクトリ・変数展開 (`System::Environment`):**
  * OS 判定・システム情報として **`os_name`**（`"windows"` / `"linux"`）、**`arch_name`**、**`is_windows`**、**`is_linux`**、**`is_privileged_process`**（Windows 昇格トークン / Linux `euid == 0`）、**`tick_count64`**（OS 稼働ミリ秒）、**`uptime`**（`TimeSpan`）を提供します。
  * クロスプラットフォームの標準ベースディレクトリとして **`home_dir`**、**`config_dir`**、**`data_dir`**、**`cache_dir`** を提供します（Windows: `%USERPROFILE%` / `%APPDATA%` / `%LOCALAPPDATA%`、Linux: `$HOME` / XDG ベースディレクトリ）。
  * **`expand_vars(template)`** は `%VAR%`、`$VAR`、`${VAR}`、`${VAR:-default}` の環境変数展開に対応します（`$100` のように識別子先頭文字が英字または `_` でないものは展開せず、未定義変数は `:-default` 指定が無い限り元の表記を保持します）。

```rust
use dotrs::prelude::*;

if let Ok(g7) = Guid::create_v7() {
    let compact = g7.to_string_n();
    let braced = g7.to_string_b();
    let _ = (g7.version(), g7.timestamp_millis_v7(), compact, braced);
}

let b64_url = Convert::to_base64_url_string(&[0xFB, 0xFF]); // "-_8"
let hex = Convert::to_hex_string_lower(&[0x0A, 0xFE]); // "0afe"
let os = Environment::os_name();
let expanded = Environment::expand_vars("${DOTRS_MODE:-release}/$100");
let _ = (b64_url, hex, os, expanded);
```

### 高速バイト集合検索 (`Buffers::ByteSet`)・ゼロコピー読取 (`IO::SliceCursor`)・コレクション拡充

* **高速バイト集合検索テーブル (`System::Buffers::ByteSet` / `dotrs::prelude::ByteSet`):**
  * 256 bit（`[u64; 4]`）の固定長ビットマップにより、O(1) バイト判定・スライス検索をすべて `const fn` かつ Panic-Free で提供します。
  * 定数（`EMPTY`, `ASCII_WHITESPACE`, `ASCII_DIGITS`, `ASCII_HEX_DIGITS`, `ASCII_ALPHANUMERIC`）、集合構築・演算（`from_bytes`, `from_ascii_str`, `from_range`, `insert`, `remove`, `union`, `intersection`, `complement`）、および検索（`index_of_any`, `index_of_any_except`, `last_index_of_any`, `contains_any`, `index_of_any_str`, `contains_any_str`）を備えます。
* **ゼロコピーバイナリ読取カーソル (`System::IO::SliceCursor<'a>` / `dotrs::prelude::SliceCursor`):**
  * メモリ上のバイトスライス `&'a [u8]` から境界安全かつゼロコピーで切り出しを行う読み取りカーソルです（`Read` / `AsyncRead` 実装済み）。
  * `peek_u8`, `peek_slice`, `skip`, `read_exact_slice`, `read_until`, `set_position` に加え、リトル／ビッグエンディアン双方の整数・浮動小数点読み取り（`read_u8`/`read_i8`〜`read_u128_le`/`read_i128_be`、`read_f32_le`/`be`、`read_f64_le`/`be`）を提供し、残量不足時は現在位置を変更せず `IoErrorKind::UnexpectedEof` を返します。
* **`Dictionary` / `HashSet` 拡充と `AsciiIgnoreCase` (`System::Collections`):**
  * **`Dictionary` Entry API ＆ 容量制御:** `reserve` / `shrink_to_fit` に加え、`entry(key) -> Entry<K, V>`（`OccupiedEntry` / `VacantEntry`：`or_insert`, `or_insert_with`, `or_insert_with_key`, `or_default`, `and_modify`, `remove_entry` 等）を提供します。
  * **`HashSet` 集合演算拡張:** `reserve` / `shrink_to_fit`、集合関係判定（`is_disjoint`, `is_proper_subset`, `is_proper_superset`）、および重複入力を安全に吸収する対称差 **`symmetric_difference_with`** を追加しています。
  * **大文字・小文字無視キーラッパー (`AsciiIgnoreCase<S>` / `dotrs::prelude::AsciiIgnoreCase`):** `.NET StringComparer.OrdinalIgnoreCase` 相当の比較・ハッシュ化ラッパーです。`Dictionary<AsciiIgnoreCase<String>, V>` 向けの **`insert_str` / `try_add_str` / `get_str` / `try_get_str` / `get_or_str` / `get_mut_str` / `contains_key_str` / `remove_str`**（および `HashSet<AsciiIgnoreCase<String>>` 向けの `insert_str` / `contains_str` / `remove_str`）により、`#![forbid(unsafe_code)]` のまま `&str` でのゼロアロケーション検索・操作を実現しています。

```rust
use dotrs::prelude::*;

if ByteSet::ASCII_DIGITS.contains_any_str("id=42") {
    let mut cur = SliceCursor::new(b"\x00\x2aHDR:ok");
    if let (Ok(val), Some(tag)) = (cur.read_u16_be(), cur.read_until(b':')) {
        let mut headers: Dictionary<AsciiIgnoreCase<String>, u16> = Dictionary::new();
        headers.insert_str("X-Code", val);
        let _ = (headers.get_str("x-code"), tag);
    }
}
```

### 優先度キュー (`PriorityQueue`) と挿入順序保持辞書 (`OrderedDictionary`)

* **Min-Heap 優先度キュー (`System::Collections::PriorityQueue<TElement, TPriority>` / `dotrs::prelude::PriorityQueue`):**
  * 要素と優先度を分離した最小ヒープ実装です。要素型 `TElement` に `Ord` や `Eq` を実装する必要がなく、構造体やハンドルをそのまま格納できます（`PriorityQueue::new()` は `const fn`）。
  * `enqueue` / `dequeue` / `dequeue_with_priority` / `peek` に加え、挿入と最小要素の取り出しを 1 回のヒープ操作で完結させる **`enqueue_dequeue`**、$O(N)$ Floyd ボトムアップ構築を行う **`FromIterator`**、全要素を昇順で取り出す **`into_sorted_vec`** を提供します。
* **挿入順序保持辞書 (`System::Collections::OrderedDictionary<K, V>` / `dotrs::prelude::OrderedDictionary`):**
  * 挿入順序の維持、O(1) キー検索、および `get_at` / `get_at_mut` による O(1) インデックス参照を両立します（`core::ops::Index` は廃止し、不在時に `IoErrorKind::NotFound` を返す **`try_get`**、既定値参照を返す **`get_or`**、`get` / `get_full` / `index_of` を使用します）。
  * 既存キーへの `insert` は挿入位置を維持したまま値のみを更新します。任意位置への挿入には **`try_insert_at`**（別位置に既存キーがある場合は `IoErrorKind::AlreadyExists`、範囲外は `IoErrorKind::InvalidInput`）を使用してください。
  * **削除メソッドの使い分け:** **`remove` / `remove_at`** は後続要素を左詰めして挿入順序を維持します（O(N)）。順序維持が不要で高速に削除したい場合は末尾要素と入れ替える **`swap_remove`**（O(1)）を選択できます。

```rust
use dotrs::prelude::*;

let mut jobs: PriorityQueue<&str, u32> = PriorityQueue::new();
jobs.enqueue("low", 20);
jobs.enqueue("high", 5);
let first = jobs.dequeue(); // Some("high")

let mut ordered: OrderedDictionary<String, i32> = OrderedDictionary::new();
ordered.insert(String::from("one"), 1);
ordered.insert(String::from("two"), 2);
let val = ordered.try_get("one"); // Ok(&1)
let removed = ordered.swap_remove("one"); // 末尾要素と入れ替えて O(1) 削除
let _ = (first, val, removed);
```

### 設定テキスト (`KeyValueDocument` / `KeyValueText`) と CSV / TSV (`System::Text::Csv`)

`System::Text` 配下の設定テキストおよび CSV / TSV モジュールは `json` Feature に依存せず、`dotrs` の `default-features = false` 構成（最小 `cdylib` 等）でも常時利用できます。

* **非破壊キー・値ドキュメント (`System::Text::KeyValueDocument` / `KeyValueText` / `KeyValueFormat`):**
  * **INI**（セクション・`;`/`#` コメント・空行保持）・**`.env`**（`export ` プレフィックス・`'...'` 生文字・`"..."` エスケープ・インライン `#` コメント）・**Java `.properties`**（`=`/`:`/空白区切り・行末 `\` 継続行・`\uXXXX` およびサロゲートペア展開・`#`/`!` コメント）の 3 形式を統一 API で扱えます（先頭 UTF-8 BOM 自動除去）。
  * `set` / `set_in_section` による更新・追加は元のコメント・空行・セクション位置・キー順序を破壊せず、`to_text()` で元の書式を維持したまま書き戻せます。検索には `get` / `get_in_section` のほか `?` 演算子でエラー伝播できる **`try_get` / `try_get_in_section`**（不在時は `IoErrorKind::NotFound`）を、変換には `to_dictionary` / `to_ordered_dictionary` / `KeyValueText::parse_to_dictionary` を提供します。
* **RFC 4180 ストリーミング CSV / TSV (`System::Text::Csv::{CsvReader, CsvWriter, CsvRecord, CsvOptions}`):**
  * `CsvReader` は内部 4 KiB バッファによるストリーミング解析を行い、UTF-8 BOM 自動除去・クォート内改行（`\r\n` / `\n` 保持）・`""` エスケープをチャンク境界を跨いでも正確に復元します。
  * **`read_record_into(&mut record)`** によるバッファ再利用読み取り、**`CsvRecord::try_get`** / `get_by_header`、**`CsvOptions::tsv()`**（タブ区切り）、`trim_whitespace` / `flexible_column_count`（既定 `false` で列数不一致時に `CsvErrorKind::ColumnCountMismatch`）、および `CsvWriter::write_to_string`（BOM・CRLF/LF 切替対応）を備えます。

```rust
use dotrs::System::Text::{KeyValueDocument, KeyValueFormat};
use dotrs::System::Text::Csv::{CsvOptions, CsvReader, CsvRecord, CsvWriter};

if let Ok(mut ini) = KeyValueDocument::parse("# comment\n[app]\nport = 8080\n") {
    ini.set_in_section("app", "port", "9090");
    let ordered = ini.to_ordered_dictionary(Some("app"));
    let _ = (ini.to_text(), ordered);
}

if let Ok(env_doc) = KeyValueDocument::parse_with_format("export MODE=\"prod\"\n", KeyValueFormat::DotEnv) {
    let _ = env_doc.try_get("MODE");
}

if let Ok(tsv) = CsvWriter::write_to_string(
    CsvOptions::tsv(),
    Some(&["id", "name"]),
    &[&["1", "dotrs"]],
) {
    let mut reader = CsvReader::from_str_slice(&tsv, CsvOptions::tsv());
    let mut rec = CsvRecord::new();
    let _ = (reader.headers(), reader.read_record_into(&mut rec));
}
```

### JSON シリアライザ・Pointer / Merge Patch・JSON Lines (`System::Text::Json`)

`feature = "json"`（既定有効）では、RFC 8259 / JSONC パーサーおよび `JsonSerializer` に加え、以下の実務 API を提供します。

* **`JsonOptions` 拡張と `JsonWriter::with_options`:**
  * **`property_name_case_insensitive`**（`with_property_name_case_insensitive(true)`）：構造体フィールド名・列挙型バリアント名のデシリアライズ時に ASCII 大文字小文字を区別せずに照合します（`Vec<T>` や `Option<T>` 等のネストしたコンテナ経由でも伝播します）。
  * **`ignore_null_fields`**（`with_ignore_null_fields(true)`）：構造体・`JsonObject`・`Dictionary`・`OrderedDictionary` のシリアライズ時に `null` 値および `Option::None` フィールドの出力を省略します。
* **宣言的マッピングマクロ (`impl_json_struct!` / `impl_json_enum!`):**
  * **`impl_json_struct!` 既定値指定:** `host: String = String::from("127.0.0.1")` や `port => "listenPort": u16 = 8080` のように `= default_expr` で JSON 側のキー省略時フォールバック値を指定できます。
  * **`impl_json_enum!`（ルート・`System::Text::Json`・`prelude` 公開）:** `Variant => "wire"` 形式で文字列表現とユニット列挙型を相互変換し、`=> "wire"` を省略した場合はバリアント名をそのまま使用します（`From<Enum> for JsonValue` も自動実装）。
* **標準型・コレクション・タプル対応:**
  * `Decimal`, `Version`, `SemVer`, `TimeSpan`, `DateOnly`, `TimeOnly`, `UtcDateTime`, `JstDateTime`, `OffsetDateTime`, `PathBuf`, `OrderedDictionary<String, V>`（挿入順保持）, および 2〜4 要素タプル `(A, B)` 〜 `(A, B, C, D)`（固定長 JSON 配列）がすべて `JsonSerialize` / `JsonDeserialize` / `From<T> for JsonValue` に対応します。
* **RFC 6901 JSON Pointer ＆ RFC 7396 JSON Merge Patch (`JsonValue`):**
  * **`pointer` / `pointer_mut`:** `"/users/0/name"` や `""`（ルート）、`~0`/`~1` エスケープ復号（`"/~01"` → `"~1"`）に対応し、先頭 `'/'` 欠落や不正エスケープ・先行ゼロ配列添字 `"01"` 等では安全に `None` を返します。
  * **`merge_patch(&mut self, patch)`:** `null` によるプロパティ削除、ネストオブジェクトの再帰マージ、配列置換をインプレース適用します（最大深さ制限付き）。
* **非同期ストリーム I/O ＆ JSON Lines (`JsonLinesReader<R>` / `JsonSerializer::write_line`):**
  * `JsonSerializer` は同期 `with_options` 系（`serialize_to_writer_with_options`, `deserialize_from_reader_with_options`）に加え、**`serialize_to_writer_async` / `serialize_to_writer_with_options_async` / `deserialize_from_reader_async` / `deserialize_from_reader_with_options_async`**（`AsyncRead` / `AsyncWrite` 対応）および 1 行 1 JSON を強制出力する **`write_line` / `write_line_async`** を備えます。
  * **`JsonLinesReader<R>`** は先頭 UTF-8 BOM の自動除去・空行および空白行スキップ・エラー時の物理行番号付与（`JsonError::line()`）を行い、同期（`next_value` / `next_item`）と非同期（`next_value_async` / `next_item_async`）の双方で NDJSON を逐次読み取りできます。

```rust
use dotrs::prelude::*;

#[derive(Clone, Copy, PartialEq, Eq)]
enum JobStatus {
    Pending,
    Running,
}
impl_json_enum!(JobStatus { Pending => "pending", Running => "running" });

#[derive(PartialEq, Eq)]
struct Job {
    id: u32,
    status: JobStatus,
    note: Option<String>,
}
impl_json_struct!(Job {
    id: u32,
    status: JobStatus = JobStatus::Pending,
    note: Option<String>,
});

let mut doc = json!({ "service": { "port": 8080 }, "obsolete": true });
doc.merge_patch(&json!({ "service": { "port": 9090 }, "obsolete": null }));
let port = doc.pointer("/service/port").and_then(JsonValue::as_u64); // Some(9090)

let opts = JsonOptions::new()
    .with_property_name_case_insensitive(true)
    .with_ignore_null_fields(true);
if let Ok(job) = JsonSerializer::deserialize_with_options::<Job>(r#"{"ID":1}"#, &opts) {
    let _ = (JsonSerializer::serialize_with_options(&job, &opts), port);
}
```

### Pure Safe Rust 文字コード変換・ストリーミング・プロセス連携 (`System::Text::Encoding` / `ProcessEncoding`)

`feature = "encoding"`（既定有効）では、OS API（Win32 `MultiByteToWideChar` / Linux `iconv`）に依存しない **Pure Safe Rust 実装の文字コード変換エンジン（全 13 種）** を提供します。Windows MSVC / Debian (`glibc`) / Alpine (`musl`) の全 3 環境で 100% 同一の変換結果が得られます。

* **対応エンコーディング全 13 種 (`System::Text::Encoding`):**
  * **Unicode / シングルバイト系 (8 種):** `Utf8` (`65001`), `Utf8Bom`, `Utf16Le` (`1200`), `Utf16Be` (`1201`), `Utf32Le` (`12000`), `Utf32Be` (`12001`), `Ascii` (`20127`), `Latin1` (`28591`)。
  * **日本語メール・Web・業務系 (3 種):** `ShiftJis`（CP932 / Windows-31J・NEC/IBM 拡張・PUA 外字 `U+E000..=U+E757` 含む）、`EucJp`（CP51932・半角カナ `0x8E`・補助漢字 `0x8F` JIS X 0212 対応）、`Iso2022Jp`（CP50220・`ESC(B`/`ESC(J`/`ESC(I`/`ESC$B`/`ESC$@` 状態遷移）。
  * **EBCDIC 汎用機系 (2 種):** `Cp930`（CP290 カタカナ拡張＋CCSID 300 共有 DBCS）および `Cp939`（CP1027 英小文字拡張＋CCSID 300 共有 DBCS、`50930` / `50939` コードページ解決・`SO: 0x0E` / `SI: 0x0F` 最小シフト制御）。
  * ラベル解決 **`Encoding::from_name`**・コードページ変換 **`Encoding::from_code_page` / `code_page`**・BOM 取得 **`bom_bytes`** を備えます。
* **4 モード変換 API と詳細エラー情報 (`EncodingError`):**
  * **Strict:** `decode` / `decode_strict` / `decode_with_options`、および `encode` / `encode_strict` / `encode_with_options`（不正バイト位置 `offset()`・長さ `length()`・`EncodingErrorKind` を返却し、`?` で `IoError` へ変換可能）。
  * **Lossy / Replace:** `decode_lossy`（`U+FFFD` 置換）/ `decode_replace`、`encode_lossy`（`'?'` 置換）/ `encode_replace`。
  * **Map (`DecodeMap` / `EncodeMap`):** 静的ソート済みスライスまたは任意配列から $O(\log K)$ で外字・独自記号を置換する `decode_with_map` / `encode_with_map`。
  * **Hook (`EncodeSink`):** `decode_with_hook` / `encode_with_hook` により、未定義文字をエスケープ文字列や生 SBCS/DBCS バイト列（`write_replacement_str`, `write_raw_sbcs`, `write_raw_dbcs_pair`）へ動的変換できます。
* **日本語記号揺れ吸収 (`GlyphStyle` / `normalize_japanese_symbols`)・固定長レコード・自動推定:**
  * 波ダッシュ・全角チルダ・マイナス・ダッシュ等 7 組の揺れ（`〜`/`～` 等）を `EncodingOptions::with_accept_compat_variants_on_encode`（既定 `true`）で透過受理し、デコード時統一には `GlyphStyle`（`Standard`, `PreferWindows31J`, `PreferJisStandard`）および `normalize_japanese_symbols` を提供します。
  * **固定長レコード補助:** `valid_truncate_len`、`truncate_encoded_bytes`、および **`encode_fixed_field` / `encode_fixed_field_lossy`**（`PadDirection::{Right, Left}`, `FieldPad::{Space, FullwidthSpace, Zero, CustomSbcs}`）により、文字境界・サロゲート・`SO`/`SI`・`ESC ( B` を壊さずに固定バイト長へ切り詰め＆パディングできます。
  * **自動推定 (`Encoding::detect` / `Encoding::detect_detailed`):** 4 バイト BOM 優先判定、`ISO-2022-JP` エスケープ・`NUL` 周期性・UTF-8 妥当性・日本語頻度スコアリングにより、信頼度・BOM 有無付きで文字コードを推定します。
* **ストリーミング I/O (`EncodingReader<R>` / `EncodingWriter<W>`):**
  * `EncodingReader<R>`（`Read` 実装＋`read_to_string`）は、1〜3 バイト単位の細切れ読み込みでも UTF-8/32 端数・UTF-16 上位サロゲート単独・`ShiftJis`/`EucJp` 先行バイト・`Iso2022Jp` 未完エスケープ・`Cp930`/`Cp939` の `in_dbcs` 状態をチャンク境界を跨いで正確に復元します。
  * `EncodingWriter<W>`（`Write` 実装＋`write_str` / `flush_shift_state` / `finish`）は、途切れた UTF-8 入力バイトを保留結合し、連続書き込み間で `SO`/`SI` や `ESC` シフト状態を維持したまま部分書き込み可能なライターへ確実にフラッシュし、`finish()` で未完端数検証と初期状態復帰（`SI: 0x0F` / `ESC ( B`）を行います。
* **プロセス連携 (`System::Diagnostics::ProcessEncoding` 双方向統合):**
  * `ProcessEncoding` は `SHIFT_JIS`, `ASCII`, `LATIN1`, `ISO_2022_JP`, `EUC_JP`, `CP930`, `CP939` 定数と双方向 **`encode` / `encode_lossy`** を備えます。
  * `process` と `encoding` の双方が有効な場合、`from_encoding` / `to_encoding` / `From<Encoding>` / `TryFrom<ProcessEncoding>` が利用でき、`to_encoding()` で解決可能なすべての文字コードは OS の `MultiByteToWideChar` / `iconv` を経由せず `System::Text::Encoding` へ優先委譲されます。一方、`process` 単体（`encoding` 非依存）構成では変換テーブルを一切リンクせず軽量動作します。

```rust
use dotrs::prelude::*;
use dotrs::System::Diagnostics::ProcessEncoding;
use dotrs::System::IO::Cursor;
use dotrs::System::Text::{Encoding, EncodingReader, EncodingWriter, FieldPad, PadDirection};

if let Ok(rec) = Encoding::Cp939.encode_fixed_field("A漢字", 8, PadDirection::Right, FieldPad::Space) {
    let mut writer = EncodingWriter::new(Vec::new(), Encoding::ShiftJis);
    let _ = writer.write_str("日本語テスト");
    if let Ok(sjis_bytes) = writer.finish() {
        let mut reader = EncodingReader::new(Cursor::new(sjis_bytes), Encoding::ShiftJis);
        let mut restored = String::new();
        let _ = reader.read_to_string(&mut restored);
        let euc = ProcessEncoding::EUC_JP.encode(&restored);
        let _ = (rec, Encoding::detect(restored.as_bytes()), euc);
    }
}
```

### 東アジア文字表示幅（UAX #11）・半角⇔全角変換（`WidthTargets`）・ひらがな⇔カタカナ変換 (`System::Text`)

本機能群は `encoding` や `json` Feature に依存せず、`--no-default-features` 構成（最小 `cdylib` 等）でも常時利用できます（`AmbiguousWidth` と `WidthTargets` は `dotrs::prelude` にも常時再公開されています）。

* **東アジア文字表示幅と安全切り詰め (`AmbiguousWidth`):**
  * Unicode Character Database 公式データ（`EastAsianWidth.txt` / `UnicodeData.txt`）から機械生成したソート済み非重複テーブルに対する二分探索により、ASCII・半角カナ（幅 `1`）、制御文字・結合文字列・ZWSP/ZWJ・異体字セレクタ（幅 `0`）、漢字・かな・ハングル・全角英数記号・主要絵文字（幅 `2`）を判定します。
  * 曖昧幅文字（`○`, `☆`, `Ω`, 罫線, 丸数字等）の扱いは **`AmbiguousWidth::Narrow`**（既定 `1`: `char_width` / `display_width`）と **`AmbiguousWidth::Wide`**（CJK・固定長帳票向け `2`: `char_width_cjk` / `display_width_cjk`）または `*_with` で切り替えられます。
  * **`truncate_by_width(text, max_columns, ambiguous)`** は全角文字を途中で分断せず、直前に受け入れた基底文字に続くゼロ幅結合文字（NFD の `か\u{3099}` や異体字セレクタ）も切り離さずに含めます。
* **対象選択型の半角⇔全角変換 (`WidthTargets`):**
  * 一括変換 **`to_fullwidth` / `to_halfwidth`**（`WidthTargets::ALL`）および対象指定 **`to_fullwidth_with` / `to_halfwidth_with`** を提供します。
  * `WidthTargets` はビット演算子（`|`, `|=`, `&`, `&=`, `^`, `^=`, `-`, `-=`）および `contains` / `union` / `intersection` / `without` / `is_empty` を備え、以下 12 定数（＋ `NONE`）を組み合わせて業務正規化を行えます：
    * `UPPER_ALPHA`, `LOWER_ALPHA`, `ALPHA`, `DIGITS`, `ALPHANUMERIC`
    * `ASCII_SYMBOLS`（ASCII 記号 32 種）, `CURRENCY_SYMBOLS`（`$¢£¬¦¥₩` ⇔ `＄￠￡￢￤￥￦` ※マクロン `¯` / オーバーライン `‾` / 全角マクロン `￣` は変換せず保持）, `SYMBOLS`
    * `SPACE`（`' '` `U+0020` ⇔ `'　'` `U+3000`）, `ASCII`（`0x20..=0x7E` 全 95 文字）
    * `KATAKANA`（半角カナ・句読点・長音・中黒・濁点/半濁点 ⇔ 全角カタカナ、NFD 結合濁点 `U+3099`/`U+309A` の合成と分解に対応）
    * `ALL`
* **カタカナ専用・かな相互変換:**
  * **`halfwidth_katakana_to_fullwidth` / `fullwidth_katakana_to_halfwidth`**: カタカナのみを全角化（`ｶﾞ`・`ﾊﾟ`・`ｳﾞ`・`ﾜﾞ`・`ｦﾞ` 合成）または半角化（2 文字分解）し、ひらがな・漢字・英数記号はそのまま保持します。
  * **`hiragana_to_katakana` / `katakana_to_hiragana`**: ひらがな（`ぁ..=ゖ`, `ゔ`, `ゝ`, `ゞ`）と全角カタカナ（`ァ..=ヶ`, `ヴ`, `ヽ`, `ヾ`）を相互変換します（長音 `ー`・中黒 `・`・`ヷ..ヺ`・半角カナ・ASCII・漢字は無変更保持）。

```rust
use dotrs::prelude::*;
use dotrs::System::Text::{
    display_width, display_width_cjk, halfwidth_katakana_to_fullwidth, hiragana_to_katakana,
    to_fullwidth_with, to_halfwidth_with, truncate_by_width,
};

let w_std = display_width("○ｱｲｳ");      // 4 (○=1, ｱｲｳ=3)
let w_cjk = display_width_cjk("○ｱｲｳ");  // 5 (○=2, ｱｲｳ=3)
let cut = truncate_by_width("か\u{3099}き", 2, AmbiguousWidth::Narrow); // "か\u{3099}"

// 業務正規化: 英数記号・空白を半角へ統一し、カタカナのみ全角へ揃える
let step1 = to_halfwidth_with("ＡＢＣ　１２３　ｶﾞｷﾞｸﾞ！", WidthTargets::ASCII);
let normalized = to_fullwidth_with(&step1, WidthTargets::KATAKANA); // "ABC 123 ガギグ!"
let hira = hiragana_to_katakana("ふりがなー"); // "フリガナー"
let kata = halfwidth_katakana_to_fullwidth("ﾃｽﾄ"); // "テスト"
let _ = (w_std, w_cjk, cut, normalized, hira, kata);
```

### 線形時間正規表現エンジン (`System::Text::RegularExpressions`)

`feature = "regex"`（既定有効）では、外部クレート依存ゼロ・Pure Safe Rust の **Thompson NFA + PikeVM** による正規表現エンジン（`Regex`, `RegexOptions`, `RegexMatch`, `RegexMatches`, `Group`, `ValueMatch`, `ValueMatches`, `RegexError`, `RegexErrorKind`）を提供します。

* **最悪計算量 $O(N \times M)$ と ReDoS 耐性:**
  * バックトラッキング方式を一切使わず、各 UTF-8 `char` 境界ステップごとに非再帰 ε 閉包と訪問世代管理（同一 NFA 状態への重複合流抑止）を行うため、`(a+)+b` や `(a|aa)*b` のような指数爆発パターンでも入力長に対して常に線形時間で完了し、ReDoS 脆弱性が構造的に発生しません。
  * 先頭アンカー（`AnchoredStart`）・固定 UTF-8 リテラル（`Literal`）・先頭バイト集合（`ByteSet`）の 3 段プリフィルタで不一致領域を高速スキップします。
* **スレッド安全スクラッチプールと低アロケーション反復:**
  * `Regex` 内部に `Mutex<Vec<PikeVmScratch>>`（上限 8）を保持し、検索・反復時に RAII ガードで自動返却するため、`&Regex`（`Arc<Regex>`）のまま複数スレッドから安全に並列実行でき、`enumerate_matches` や `matches` の反復中もバッファを再利用します。
* **検索・キャプチャ・置換・分割 API:**
  * **コンパイルと検査:** `Regex::create` / `Regex::create_with_options`（`RegexOptions::{NONE, IGNORE_CASE, MULTILINE, SINGLELINE, IGNORE_PATTERN_WHITESPACE, EXPLICIT_CAPTURE}` および `(?imsxn-imsxn)` インラインフラグ）、`pattern` / `options` / `group_names` / `group_index`。
  * **検索・反復:** `is_match`、`count`、`enumerate_matches`（`ValueMatch` 軽量反復）、`match_first`、`matches`（`Group` / `named_group` 対応）。`MULTILINE` 時の `^` / `$` は `\n` と `\r\n` の双方の行頭・行末に一致します。
  * **置換・分割・エスケープ:** `replace` / `replace_count`（`$$`, `$&`, `$0`, `$1`..`$99`, `${1}`.., `${name}`, `` $` ``, `$'`, `$_` の .NET 準拠テンプレート展開および `$` なし高速パス）、`replace_with`、`split` / `split_count`（`0` は全分割、`1` は無分割、`2` 以上は最大要素数）、`Regex::escape` / `Regex::unescape`。
* **ASCII 既定ポリシー・安全上限・非対応構文:**
  * `\d`, `\w`, `\s`, `\b` および `IGNORE_CASE`（`A..=Z` ⇔ `a..=z`）は高速・ゼロテーブルの **ASCII 既定** とし、一方で `[あ-ん]`・`[ア-ンー]`・`[一-龠]` 等の Unicode スカラー範囲および否定クラス（`[^0-9]`, `\D`, `\W`, `\S`）は UTF-8 `char` 単位で正確に一致します。
  * DoS 防御のため、括弧ネスト深さ上限 `128`（`NestingTooDeep`）、単一量指定子上限 `1,000`・NFA 状態数上限 `16,384`（`PatternTooLarge`）を設けています。
  * 線形時間保証を維持するため、**後方参照（`\1`〜`\9`, `\k<...>`）・先読み/後読み（`(?=...)`, `(?!...)`, `(?<=...)`, `(?<!...)`）・アトミックグループ（`(?>...)`）・Unicode プロパティ（`\p{...}`）は意図的に非対応** とし、検出時は `RegexErrorKind::UnsupportedFeature` を返します。

```rust
use dotrs::System::Text::RegularExpressions::{Regex, RegexOptions};

if let Ok(re) = Regex::create_with_options(r"^(?<key>[a-z]+)=(?<val>[あ-ん0-9]+)$", RegexOptions::MULTILINE) {
    let text = "id=123\r\nname=あいう";
    let swapped = re.replace(text, "${key}:${val}"); // "id:123\r\nname:あいう"
    let first = re.match_first(text).and_then(|m| m.named_group("val").map(|g| g.value()));
    let _ = (re.count(text), swapped, first);
}
```

### 非再帰ワイルドカード・パスグロブ照合 (`glob_match` / `path_glob_match`)

`System::Text` 直下の `glob_match` / `path_glob_match` 群は `encoding` や `regex` Feature に依存せず、`--no-default-features` 構成（最小 `cdylib` 等）でも常時利用できます。再帰呼び出しや `Vec` / `String` の動的ヒープ確保を一切行わない 2 ポインタ反復バックトラック実装により、悪意ある連続 `*` パターン（`"a*a*a*a*b"` 等）でも高速かつ安全に完了します。

* **文字列ワイルドカード照合 (`glob_match` / `glob_match_ignore_ascii_case`):**
  * `*`（0 文字以上、連続 `***` 畳み込み）、`?`（任意の UTF-8 1 `char`）、`[...]`（`[a-z]` / `[あ-ん]` 等の範囲、先頭 `!` / `^` 否定、先頭 `]`・末尾 `-` のリテラル扱い、未閉じ `[` の安全なリテラルフォールバック）、および `\` による 1 文字エスケープ（末尾単独 `\` はリテラル扱い）に対応します。
* **パス区切り意識型グロブ照合 (`path_glob_match` / `path_glob_match_ignore_ascii_case`):**
  * `/` と `\` の双方を統一パス区切りとして扱い、単一の `*` / `?` / `[...]` はパス区切りを跨がず、独立セグメント `**` のみが 0 個以上のディレクトリ階層に一致します。
  * Windows パスの `\` をエスケープ文字と誤認しないようパス区切りとして厳密に扱い、`./` の冗長正規化や先頭・連続スラッシュの吸収もヒープ確保ゼロのバイト範囲走査で処理します。

```rust
use dotrs::System::Text::{
    glob_match, glob_match_ignore_ascii_case, path_glob_match, path_glob_match_ignore_ascii_case,
};

let m1 = glob_match("[あ-ん]*", "あいう.txt"); // true
let m2 = glob_match_ignore_ascii_case("*.JSON", "settings.json"); // true
let p1 = path_glob_match("src/**/*.rs", r"src\text\glob.rs"); // true
let p2 = path_glob_match("src/*.rs", "src/text/mod.rs"); // false
let p3 = path_glob_match_ignore_ascii_case(r"App\Config\**\*.INI", "app/config/prod/db.ini"); // true
let _ = (m1, m2, p1, p2, p3);
```

### 対話型 `Console`・`ShutdownSignal`・`Logging`・`Process` リソース診断

* **対話型端末制御 (`System::Console` / `ConsoleColor` / `RawModeGuard` / `KeyEvent`):**
  * TTY 判定（`is_stdin_terminal` / `is_stdout_terminal` / `is_stderr_terminal` / `is_terminal`）、端末サイズ取得（`terminal_size`）、Windows VT 有効化（`enable_virtual_terminal`）、RAII Raw モード（`enable_raw_mode` → `RawModeGuard`）、ノンブロッキング／タイムアウト付きキー入力（`poll_key` / `read_key` → `KeyEvent` / `KeyCode` / `KeyModifiers`）、ANSI 前景・背景色＆カーソル制御（`set_foreground_color` / `set_cursor_position` / 代替画面切替等）、エコー抑止パスワード入力（`read_password`）を提供します。
* **終了シグナルと高精度タイムスタンプ (`System::Diagnostics`):**
  * **`ShutdownSignal`:** Windows `SetConsoleCtrlHandler` / Linux `SIGINT`・`SIGTERM` を非同期シグナル安全に捕捉し、`wait_async` / `wait_timeout` / `cancellation_token` / `trigger` でグレースフルシャットダウンを実装できます。
  * **`Stopwatch`:** `FREQUENCY`・`get_timestamp()`・`get_elapsed_time`・`get_elapsed_time_between` を追加しています。
* **構造化ロギング (`System::Logging` / `System::Diagnostics::Logging`):**
  * `LogLevel`（`Trace`〜`Critical` / `None`）、`LogRecord`、`Logger` トレイト、`ConsoleLogger`（`ColorChoice` 対応）、`NullLogger` / `NULL_LOGGER`、グローバルロガー設定および出力関数群を提供します。
* **`Process` リソース使用量・生存確認 (`feature = "process"`):**
  * `Process::current_resource_usage() -> IoResult<ProcessResourceUsage>` で自プロセスの `working_set_bytes` / `peak_working_set_bytes` / `user_cpu_time` / `system_cpu_time` / `total_cpu_time()` を取得できます（追加 DLL リンクなし）。
  * `Process::is_running(pid)` で指定 PID の生存状況を確認できます（Linux ゾンビ `'Z'`・Windows 終了コードも考慮）。

### バッファ I/O・`Path` 正規化・拡張 FS・監視・`System::IO::Hashing`

* **バッファ I/O・ストリーム転送・`Path` 高度操作（常時有効）:**
  * **`BufReader<R>` / `BufWriter<W>` / `BufRead` / `Lines` / `Take` / `copy` / `copy_async`:** 行分割（`read_line` / `lines`）と 16 KiB バッファ転送を提供します。
  * **`Path` 正規化・境界比較・相対解決:** `components`（`PathComponent`）、セグメント境界安全な `starts_with` / `ends_with` / `strip_prefix`、`normalize`、および `relative_to` を提供します。
* **`System::IO::Hashing`（`Crc32` / `XxHash64` — `fs` 非依存で常時有効）:**
  * Pure Safe Rust・直接添字ゼロで IEEE 802.3 多項式 `Crc32`（`with_initial` チェイン・LE/BE・`hash_to_u32`）および公式仕様準拠 `XxHash64`（任意シード・ストリーミング `update`・`hash_to_u64`）を提供します。
* **拡張ファイルシステム・一時資源・ロック・監視 (`feature = "fs"` / `"fs-watch"`):**
  * **`FileMetadata`・リンク・一括走査:** `File::metadata` / `symlink_metadata` / `set_modified` / `set_readonly` / `create_hard_link` / `create_symlink` / `read_link` / `Path::canonicalize`、`Directory::read_dir` / `walk_dir`（`WalkOptions` / `WalkEntry`）/ `copy_all` / `delete_all` / `space_info`（`DiskSpaceInfo`）を提供します。
  * **一時資源・アトミック書込・ロック:** RAII `TempFile` / `TempDirectory`（`TempDir`）、`File::write_atomic`、共有/排他ファイルロック（`lock_shared` / `try_lock_shared` / `lock_exclusive` / `try_lock_exclusive` → `FileLockGuard`）を備えます。
  * **フォルダ監視:** `fs` 有効時はポータブルなデバウンス（`settle_time`）付き `PollingWatcher` を利用でき、`feature = "fs-watch"` 有効時は OS カーネル監視 **`FileSystemWatcher`**（Windows `ReadDirectoryChangesW` / Linux `inotify`）を利用できます。

### Pure Safe Rust 暗号プリミティブ・AEAD・楕円曲線・最小 PEM (`System::Security::Cryptography`)

`feature = "crypto"`（既定有効）では、外部クレートや OpenSSL / CNG 等の OS 暗号ライブラリに依存しない **Pure Safe Rust 実装の暗号基盤（`dotrs-crypto` / `dotrs::System::Security::Cryptography`）** を提供します。`dotrs-crypto` は `dotrs-pal`（`default-features = false`、OS CSPRNG のみ）にのみ依存するため、`dotrs-core` / `dotrs-async` と並列コンパイルされます。

* **定数時間・ゼロ化基盤と OS CSPRNG:**
  * `fixed_time_eq`（定数時間比較）、`Zeroize` / `Zeroizing<T>` / `zeroize_bytes`（`black_box` + `compiler_fence` による Dead Store Elimination 抑止・`Debug` 出力 `[REDACTED]` 秘匿）、および `CryptoError` / `CryptoErrorKind` / `CryptoResult<T>`（秘密断片を漏らさない固定静的メッセージ）を提供します。
  * `RandomNumberGenerator`（`fill_bytes`, `get_bytes`, `get_array<N>`, `get_u32_below`）は OS CSPRNG 失敗時に時刻等へフォールバックせず必ずバッファをゼロ消去して `CryptoErrorKind::RandomGenerationFailed` を返します。
* **ハッシュ関数 (`Sha256` / `Sha384` / `Sha512` / `Ripemd160` / `Sha1`)・MAC / KDF:**
  * `Sha256` / `Sha384` / `Sha512`（FIPS 180-4）、`Ripemd160`（ISO/IEC 10118-3）、および互換用途向けの `Sha1` を提供します。
  * **互換限定注意:** `Sha1`・`HmacSha1`・`Pbkdf2::pbkdf2_hmac_sha1` は WebSocket ハンドシェイク（RFC 6455）や既存レガシープロトコル（TDS 等）の互換専用です。新規の署名検証・衝突耐性が必要な用途には必ず `Sha256` / `Sha384` / `Sha512` 系を使用してください。
  * MAC / KDF として `HmacSha256` / `HmacSha384` / `HmacSha512` / `HmacSha1`（定数時間 `verify` / `verify_tag` 付き）、`HkdfSha256` / `HkdfSha384` / `HkdfSha512`（RFC 5869）、および `Pbkdf2`（RFC 8018: `pbkdf2_hmac_sha256/384/512/1`）を備えます。
* **定数時間ビットスライス AEAD (`Aes128Gcm` / `Aes256Gcm` / `ChaCha20Poly1305`):**
  * `Aes128Gcm` / `Aes256Gcm`（NIST SP 800-38D）は S-Box テーブル参照を一切持たない Boyar–Peralta ビットスライス回路とテーブルレス GHASH で実装され、キャッシュタイミング攻撃を構造的に排除しています。
  * `ChaCha20Poly1305`（RFC 8439）を含め、復号時の認証タグ検証に失敗した場合は呼び出し元バッファ全体を即座に `0x00` へゼロ消去します。
* **楕円曲線暗号 (`Secp256k1` / `P256` / `Ed25519` / `X25519`) ＆ 最小 PEM / ASN.1 DER (`D-44`):**
  * **ECDSA + ECDH:** `Secp256k1SigningKey` / `VerifyingKey` / `Signature` / `secp256k1_ecdh`、および `P256SigningKey` / `VerifyingKey` / `Signature` / `p256_ecdh`（RFC 6979 決定論的 `k`・Low-S 正規化・Strict DER・Invalid-Curve 検証付き）。
  * **Ed25519 / X25519:** `Ed25519SigningKey` / `VerifyingKey` / `Signature`（RFC 8032 カノニカル検証）および `X25519SecretKey` / `PublicKey` / `x25519_diffie_hellman`（RFC 7748、低位数点ゼロ出力拒否）。
  * **最小 PEM / DER 鍵入出力:** `KeyAlgorithm`, `PrivateKey`, `PublicKey`, `encode_pem`, `decode_pem`, `encode_pem_secret`, `decode_pem_secret` により、PKCS#8（v1/v2）・SEC1（`ECPrivateKey`）・SPKI（`SubjectPublicKeyInfo`）のインポート／エクスポートが行えます。
* **`dotrs-crypto-ext` との境界方針 (`D-44`):**
  * 汎用・高速な暗号プリミティブ（ハッシュ・HMAC/HKDF/PBKDF2・AEAD・主要 4 楕円曲線・最小 PEM/DER）を `dotrs` 本体（`dotrs-crypto`）へ収録する一方、巨大多倍長整数や大規模テーブルを伴う `RSA`（RS256/PS256）・`SHA-3`/`Keccak256`・`Argon2id`・JWT 検証・ポスト量子暗号（`ML-KEM` / `ML-DSA`）は、本体 5.0 秒ビルドゲートと極小バイナリを維持するため別リポジトリ **`dotrs-crypto-ext` / `dotrs-jwt`** へ分離しています。

```rust
use dotrs::prelude::*;

if let (Ok(alice), Ok(bob)) = (X25519SecretKey::create_random(), X25519SecretKey::create_random()) {
    if let Ok(shared) = alice.diffie_hellman(&bob.public_key()) {
        if let Ok(aead_key) = HkdfSha256::derive_array::<32>(None, shared.as_slice(), b"dotrs-session") {
            let cipher = Aes256Gcm::new(&aead_key);
            if let Ok(nonce) = Aes256Gcm::generate_nonce() {
                if let Ok(sealed) = cipher.encrypt(&nonce, b"aad", b"secret payload") {
                    let opened = cipher.decrypt(&nonce, b"aad", &sealed);
                    let _ = opened;
                }
            }
        }
    }
}
```

### `dotrs::prelude` 公開項目一覧

`use dotrs::prelude::*;` により、日常開発で頻出するアロケータコレクション・コア型・Feature 有効時の主要型を一括インポートできます。

| 有効条件 | 再公開される主要項目 |
| :--- | :--- |
| **常時公開** (`alloc` / `System`) | `Box`, `String`, `ToString`, `Arc`, `Vec`, `format!`, `vec!`, `ByteSet`, `AsciiIgnoreCase`, `Dictionary`, `HashSet`, `List`, `OrderedDictionary`, `PriorityQueue`, `Queue`, `SortedDictionary`, `ShutdownSignal`, `Stopwatch`, `AsPath`, `AsyncRead`, `AsyncWrite`, `BufRead`, `BufReader`, `BufWriter`, `Cursor`, `IoError`, `IoErrorKind`, `IoResult`, `Path`, `PathBuf`, `Read`, `Seek`, `SeekFrom`, `SliceCursor`, `Write`, `LogLevel`, `Logger`, `AmbiguousWidth`, `WidthTargets`, `Channel`, `AsyncMutex`, `AsyncSemaphore`, `CancellationToken`, `CancellationTokenSource`, `LazyLock`, `Mutex`, `OnceLock`, `PeriodicTimer`, `RwLock`, `Task`, `block_on`, `Console`, `ConsoleColor`, `Convert`, `DateOnly`, `DayOfWeek`, `Decimal`, `Environment`, `Guid`, `JstDateTime`, `MidpointRounding`, `OffsetDateTime`, `Random`, `SemVer`, `TimeOnly`, `TimeSpan`, `UtcDateTime`, `Version` |
| `feature = "fs"` | `Directory`, `File`, `FileMetadata`, `PollingWatcher`, `TempDir`, `TempDirectory`, `TempFile` |
| `feature = "fs-watch"` | `FileSystemWatcher` |
| `feature = "process"` | `Process`, `ProcessEncoding`, `ProcessResourceUsage`, `ProcessStartInfo`, `Stdio` |
| `feature = "json"` | `System::Text::Json::*`（`JsonValue`, `JsonObject`, `JsonOptions`, `JsonSerializer`, `JsonWriter`, `JsonLinesReader`, `JsonError`, `json!`, `impl_json_struct!`, `impl_json_enum!` 等） |
| `feature = "encoding"` | `Encoding`, `EncodingError`, `EncodingReader`, `EncodingWriter` |
| `feature = "regex"` | `Regex`, `RegexError`, `RegexMatch`, `RegexOptions` |
| `feature = "crypto"` | `Aes128Gcm`, `Aes256Gcm`, `ChaCha20Poly1305`, `CryptoError`, `CryptoResult`, `Ed25519SigningKey`, `Ed25519VerifyingKey`, `HkdfSha256`, `HmacSha256`, `HmacSha512`, `P256SigningKey`, `P256VerifyingKey`, `PrivateKey`, `PublicKey`, `RandomNumberGenerator`, `Sha256`, `Sha512`, `X25519PublicKey`, `X25519SecretKey`, `Zeroizing` |
| `feature = "net"` | `HttpClient`, `HttpClientBuilder`, `HttpContent`, `HttpError`, `HttpHeaders`, `HttpMethod`, `HttpRequestMessage`, `HttpResponseMessage`, `HttpResult`, `HttpStatusCode`, `HttpVersion`, `Uri`, `UriError` |

---

## 3. Cargo `features` 構成と `cdylib`（動的ライブラリ）最小リンク設定

`dotrs` クレートおよび内部クレート群はすべて `default-features = false` による機能分離に対応しています。用途に応じて必要な Feature のみを選択することで、不要な OS ネイティブライブラリ（`ws2_32.dll`, `secur32.dll`, `crypt32.dll`, `libssl`, `libcrypto`）やランタイムシンボル衝突を完全に排除できます。

### Feature 一覧（`dotrs` クレート）

| Feature | 既定 (`default`) | 有効化される機能 | 追加リンク対象・シンボル |
| :--- | :--- | :--- | :--- |
| `standalone-runtime` | 有効 | `entry!` / `async_entry!`、`#[global_allocator]`、C ABI スタブ（`memcpy` 等 / `rust_eh_personality` 等） | スタンドアロン `#![no_main]` バイナリ用ランタイムシンボル |
| `fs` | 有効 | `System::IO::{File, Directory, FileMetadata, TempFile, TempDirectory, FileLockGuard, DiskSpaceInfo, WalkOptions, PollingWatcher}`、`Path::exists` / `temp_dir` / `canonicalize` 等 | なし（カーネル基本 I/O のみ） |
| `fs-watch` | 有効（`fs` を含む） | `System::IO::{FileSystemWatcher, FileSystemWatcherOptions}` | なし（Windows `ReadDirectoryChangesW` [kernel32] / Linux `inotify` [libc]） |
| `process` | 有効（`fs` を含む） | `System::Diagnostics::{Process, ProcessResourceUsage, ProcessStartInfo, Stdio, ProcessEncoding, ...}` | なし（Windows `kernel32` [`K32GetProcessMemoryInfo` 含む、`psapi.dll` 不要] / Linux `libc` + `iconv`、または `encoding` 併用時は Pure Safe Rust 優先） |
| `json` | 有効 | `System::Text::Json`（`JsonLinesReader` 含む）、`dotrs::json!`、`impl_json_struct!`、`impl_json_enum!`、`HttpClient` の JSON 連携メソッド | なし |
| `encoding` | 有効 | `System::Text::{Encoding, EncodingReader, EncodingWriter, ...}` ＆ `ProcessEncoding` 双方向統合 | なし（Pure Safe Rust 定数テーブル） |
| `regex` | 有効 | `System::Text::RegularExpressions::{Regex, RegexOptions, RegexMatch, ...}` | なし（Pure Safe Rust NFA / PikeVM） |
| `crypto` | 有効 | `System::Security::Cryptography::{Sha256/384/512, Sha1, Ripemd160, Hmac*, Hkdf*, Pbkdf2, Aes128Gcm, Aes256Gcm, ChaCha20Poly1305, Secp256k1*, P256*, Ed25519*, X25519*, PrivateKey, PublicKey, RandomNumberGenerator, Zeroizing, ...}` | なし（Pure Safe Rust、`dotrs-pal` 乱数のみ） |
| `net` | 有効 | `System::Uri`、`System::Net::{Dns, Sockets, Http}` | Windows `ws2_32`（Linux は `libc` のみ） |
| `tls` | 有効（`net` を含む） | `System::Net::Security`（`TlsStream` 等）および `https://` 通信 | Windows `secur32` / `crypt32`、Linux `libssl` / `libcrypto` |

### 代表的な 3 つの依存設定パターン

1. **標準 `.exe` / ELF CLI・サービス（全機能有効）**
   ```toml
   [dependencies]
   dotrs = { path = "..." }
   ```
2. **通信不要・シンボル衝突ゼロの軽量 `cdylib`（`.dll` / `.so`）**
   `standalone-runtime`・`net`・`tls` を無効化するため、ホスト側ランタイムとの `#[global_allocator]` や C ABI スタブ（`memcpy` / `rust_eh_personality`）のシンボル衝突や通信系 DLL/SO リンクが発生しません。`#[global_allocator]` が必要な場合のみ `cdylib` 側で `dotrs::runtime::SystemAllocator` を明示登録してください。
   ```toml
   [dependencies]
   dotrs = { path = "...", default-features = false, features = ["fs", "json"] }
   ```
   ```rust
   // cdylib 側で alloc を使用し、ホスト側の #[global_allocator] が無い場合のみ明示登録
   #[global_allocator]
   static ALLOCATOR: dotrs::runtime::SystemAllocator = dotrs::runtime::SystemAllocator;
   ```
3. **非通信スタンドアロン CLI（例: `tools/setup-wsl`）**
   ```toml
   [dependencies]
   dotrs = { path = "...", default-features = false, features = ["standalone-runtime", "fs", "process", "json"] }
   ```

### 最小 Feature マトリクス検証コマンド

```cmd
cargo check -p dotrs --no-default-features
cargo check -p dotrs --no-default-features --features "fs,json"
cargo check -p dotrs --no-default-features --features "fs-watch"
cargo check -p dotrs --no-default-features --features "standalone-runtime,fs,process,json"
cargo check -p dotrs --no-default-features --features "encoding"
cargo check -p dotrs --no-default-features --features "regex"
cargo check -p dotrs --no-default-features --features "encoding,regex"
cargo check -p dotrs --no-default-features --features "process"
cargo check -p dotrs --no-default-features --features "process,encoding"
cargo check -p dotrs --no-default-features --features "crypto"
cargo check -p dotrs --no-default-features --features "crypto,net,tls"
cargo check -p dotrs --no-default-features --features "standalone-runtime,net"
cargo build -p dotrs-setup-wsl
cargo build -p dotrs-gen-tables
```

---

## 4. マルチ OS 検証環境・2段階ビルド計測・プロファイル設定

本ライブラリは高速な開発イテレーションと極小リリースバイナリを両立するため、以下の 3 環境すべてにおいて **警告ゼロ（`-D warnings`）かつライブラリ本体（Phase 1）のデバッグビルド 5.0 秒以内** を厳格基準としています。

1. **Windows (`x86_64-pc-windows-msvc`)**
   * `rust-lld.exe` リンカを使用し、Win32 / Winsock2 / SChannel 上で動作します。
2. **WSL2 Linux Debian (`x86_64-unknown-linux-gnu` / `dotrs-debian`)**
   * `glibc` と OpenSSL 3.x 上で動作し、`CARGO_TARGET_DIR=/home/dotrs/.cache/dotrs-target` に Linux 専用ビルドキャッシュを分離します。
3. **WSL2 Linux Alpine (`x86_64-unknown-linux-musl` / `dotrs-alpine`)**
   * `musl` と動的 OpenSSL 3.x（`-C target-feature=-crt-static`）上で動作し、Linux 側スレッド生成時は `2 MiB` スタックを確保します。

### 2 段階ビルド計測仕様 (`cargo test-all`)

`cargo test-all` はテストスイートの肥大化によるノイズを排除するため、ビルド計測を以下の 2 段階に分離しています。

* **Phase 1（ライブラリ本体 `.rlib` ビルド — 厳格上限 `<= 5.0 秒`）:**
  `cargo build --lib -p dotrs-pal -p dotrs-async -p dotrs-core -p dotrs-crypto -p dotrs-net -p dotrs` を実行し、ライブラリ本体のみのビルド時間を厳格判定します。
* **Phase 2（テストスイートバイナリビルド — 別枠計測・参考上限 `10.0 秒`）:**
  Phase 1 と同一の Cargo Feature 集合のまま `cargo build --bin dotrs-test-suite -p dotrs-test-suite` を実行し、依存 `.rlib` を再コンパイルさせずテストバイナリのコンパイル・リンク時間のみを別枠で計測します（参考上限超過時は `WARN:` を出力）。

### ビルドプロファイル設定（ルート `Cargo.toml`）

* **`[profile.dev]`:** `panic = "abort"`, `debug = false`（開発時の高速ビルド・高速リンクを優先）
* **`[profile.release]`:** `panic = "abort"`, `opt-level = "z"`, `lto = true`, `codegen-units = 1`, `strip = "symbols"`（リリースバイナリサイズ極小化）

### 検証コマンド

* **Windows からの全 3 環境一括計測＆実機テスト:**
  ```cmd
  cargo test-all
  ```
* **WSL Linux シェル内からの直接実行（Debian / Alpine 共通）:**
  ```sh
  CARGO_TARGET_DIR=/home/dotrs/.cache/dotrs-target cargo test-all
  ```

WSL 検証環境の構築・診断手順については [`setup_wsl.md`](setup_wsl.md) を参照してください。
