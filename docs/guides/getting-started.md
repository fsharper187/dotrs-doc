[仕様トップ](../index.md) > ガイド > はじめに

# はじめに（導入・Cargo Features・Prelude・マクロ）

`dotrs` は外部クレート依存ゼロ・`#![no_std]` + `alloc`（Rust Edition 2024、`panic = "abort"`）で動作するクロスプラットフォーム独自標準ライブラリです。本ガイドでは、`Cargo.toml` の記述方法、Cargo `features` の構成、`dotrs::prelude::*` の収録項目、および基本マクロの使い方を解説します。

---

## 1. `#![no_std]` プロジェクトでの `Cargo.toml` 構成

### 推奨プロファイル設定

`dotrs` は `panic = "abort"` を前提に設計されています。バイナリプロジェクトのルート `Cargo.toml` でも以下を設定してください。

```toml
[profile.dev]
panic = "abort"
debug = false

[profile.release]
panic = "abort"
opt-level = "z"
lto = true
codegen-units = 1
strip = "symbols"
```

### 代表的な 4 つの依存設定パターン

| 利用パターン | `Cargo.toml` の依存指定 | 主な用途・特徴 |
| :--- | :--- | :--- |
| **1. 標準実行ファイル（`.exe` / ELF / `.efi` / ベアメタル）** | `dotrs = { path = "..." }`（`1.4.0`） | 既定の全 18 個別 Feature が有効。`entry!` / `async_entry!`（Windows / Linux / UEFI `efi_main` / 純ベアメタル `_start`）、`#[global_allocator]`、数学・数値計算・TOML/YAML/XML/圧縮・拡張暗号・RSA・PQC・通信・TLS・WebSocket を含む全標準機能を利用可能 |
| **2. 非通信フル機能構成（`offline`）** | `dotrs = { path = "...", default-features = false, features = ["offline"] }` | `net`・`tls`・`ws` を一切含めず、数学・暗号（`crypto` + `rsa` + `pqc`・Pure Safe Rust）・TOML・YAML・XML・圧縮・アーカイブを含むローカル全機能を一括有効化。`ws2_32.dll` / `secur32.dll` / `crypt32.dll` / `ncrypt.dll` / `libssl` / `libcrypto` のリンク 0 件を全 3 環境で保証 |
| **3. 通信不要の軽量 `cdylib`（`.dll` / `.so`）** | `dotrs = { path = "...", default-features = false, features = ["fs", "json"] }` | `standalone-runtime`・`net`・`tls`・`ws`・`crypto`・`rsa`・`pqc`・`numerics`・`toml`・`yaml`・`xml`・`compression`・`encoding`・`regex` を切り離し、ホスト側とのアロケータ・C ABI シンボル衝突および通信/TLS ライブラリリンクを完全に排除 |
| **4. 軽量スタンドアロン CLI** | `dotrs = { path = "...", default-features = false, features = ["standalone-runtime", "fs", "process", "json"] }` | `entry!`、`#[global_allocator]`、`File`、`Process`、`Json` に絞り、通信系・暗号・`Encoding` テーブル・`Regex`・追加 4 クレートを除外した最小 CLI バイナリを生成 |

> [!NOTE]
> **`cdylib` で動的メモリ確保（`alloc`）を行う場合**
> `standalone-runtime` を無効化した `cdylib` では `dotrs` 側の `#[global_allocator]` は登録されません。ホスト側プロセスがアロケータを提供せず `cdylib` 単独でヒープ確保を行う場合のみ、`dotrs::runtime::SystemAllocator` を明示登録してください。
>
> ```rust
> #[global_allocator]
> static ALLOCATOR: dotrs::runtime::SystemAllocator = dotrs::runtime::SystemAllocator;
> ```

---

## 2. 全 Cargo `features` 一覧と切り離し効果

`dotrs` v1.4（`1.4.0`）クレートには、メタ Feature の `offline` と個別 18 Feature（合計 **19 定義**；`default` は個別 18 種すべて）が定義されています。`default-features = false` を指定したうえで必要な機能のみを有効化できます。なお、`System::{Math, MathF, MathError, MathErrorKind, MidpointRounding}` および `dotrs::runtime` のベアメタル／UEFI 拡張 12 シンボルは Feature なしで常時有効です（`libm` 非リンク）。

| Feature | 有効化される下位 Feature / 依存 | 有効化される主な公開機能 | 無効化時・OS リンク境界 |
| :--- | :--- | :--- | :--- |
| `offline`（メタ Feature） | `standalone-runtime`, `fs`, `fs-watch`, `process`, `json`, `encoding`, `regex`, `crypto`, `pqc`, `rsa`, `numerics`, `toml`, `yaml`, `xml`, `compression` | 非通信ローカル全機能を一括有効化 | `net`・`tls`・`ws` を完全に除外し、`ws2_32.dll` / `secur32.dll` / `crypt32.dll` / `ncrypt.dll` / `libssl` / `libcrypto` のリンク 0 件を維持（`crypto` は OS CSPRNG `bcrypt.dll` / `getrandom` のみ使用） |
| `standalone-runtime` | なし | `dotrs::entry!`、`dotrs::async_entry!`（Windows `mainCRTStartup` / Linux `main` / UEFI `efi_main` / 純ベアメタル `_start`）、`#[global_allocator]`、Windows CRT 非リンク用 C ABI スタブ（`memcpy` 等） | スタンドアロンバイナリ用エントリシンボルとグローバルアロケータ（`cdylib` や自前ブートコードとの衝突回避。`dotrs::runtime` の v1.4 ベアメタル拡張 12 シンボルは本 Feature の有無にかかわらず常時公開） |
| `fs` | なし | `System::IO::{File, Directory, FileMetadata, FileType, DirEntry, WalkOptions, WalkEntry, DiskSpaceInfo, FileLockGuard, TempFile, TempDirectory, TempDir, PollingWatcher, PollingWatcherOptions, WatchEvent, WatchEventKind}`、`Path::exists` / `temp_dir` / `canonicalize` 等 | カーネルファイル操作・走査・`PollingWatcher` 一式（※`Cursor`, `SliceCursor`, `BufReader`/`BufWriter`, `Hashing` 等は常時利用可能） |
| `fs-watch` | `fs` | `System::IO::{FileSystemWatcher, FileSystemWatcherOptions}` | OS カーネルフォルダ監視（Windows `ReadDirectoryChangesW` / Linux `inotify`） |
| `process` | `fs` | `System::Diagnostics::{Process, ProcessStartInfo, ProcessOutput, ProcessEncoding, ProcessResourceUsage, ExitStatus, Stdio, ChildStdin, ChildStdout, ChildStderr}` | 子プロセス起動・パイプ・プロセスリソース診断（`K32GetProcessMemoryInfo` / `iconv`） |
| `json` | なし | `System::Text::Json::*`、`dotrs::json!`、`dotrs::impl_json_struct!`、`dotrs::impl_json_enum!`、`HttpClient` / `HttpRequestMessage` / `HttpResponseMessage` の JSON 連携メソッド（`net` 併用時） | JSON パーサー・シリアライザ・JSON Lines・マクロ群 |
| `encoding` | なし | `System::Text::{Encoding, EncodingOptions, EncodingError*, EncodingReader, EncodingWriter, DetectedEncoding, GlyphStyle, PadDirection, FieldPad, DecodeMap, EncodeMap, EncodeSink, UnmappedChar, UnmappedBytes, normalize_japanese_symbols}` | Pure Safe Rust 13 種エンコーディングエンジンおよび日本語 / EBCDIC 2 段定数ページテーブル |
| `regex` | なし | `System::Text::RegularExpressions::*`（`Regex`, `RegexOptions`, `RegexMatch`, `Group`, `ValueMatch`, `RegexError` 等） | Thompson NFA + PikeVM 正規表現エンジン |
| `crypto` | `dep:dotrs-crypto` | `System::Security::Cryptography::*`（基本・SHA-3 / Keccak256 / SHAKE / HMAC-SHA3 / BLAKE2b / Argon2id / AES-CBC） | 定数時間 AEAD / AES-CBC、ハッシュ、HMAC/HKDF/PBKDF2/Argon2id、楕円曲線、PEM/DER 鍵処理（OS CSPRNG `bcrypt.dll` / `getrandom` のみリンクし、TLS 系ライブラリは非リンク） |
| `pqc` | `crypto`, `dep:dotrs-pqc` | `System::Security::Cryptography::{MLKem, MLKemAlgorithm, MLDsa, MLDsaAlgorithm, SlhDsa, SlhDsaAlgorithm, PqcPreHashAlgorithm}` | `dotrs-pqc` を完全除外。OS 暗号・TLS ライブラリ（`ncrypt.dll` / `crypt32.dll` / `libcrypto` 等）非リンク 0 件を維持 |
| `rsa` | `crypto`, `dep:dotrs-rsa` | `System::Security::Cryptography::{Rsa, RsaParameters, RsaHashAlgorithm, RsaEncryptionPadding, RsaSignaturePadding}` | `dotrs-rsa` を完全除外。OS 暗号・TLS ライブラリ（`ncrypt.dll` / `crypt32.dll` / `libcrypto` 等）非リンク 0 件を維持 |
| `numerics` | `dotrs-math/numerics` | `System::Numerics::*`（`BitOperations`, `Vector2/3/4`, `Matrix3x2`, `Matrix4x4`, `Quaternion`, `Plane`, `Complex`, `BigInteger`） | `System::Numerics` 全 10 型を除外（`Math` / `MathF` / `MathError*` / `MidpointRounding` は常時有効） |
| `toml` | `dep:dotrs-toml`, `fs`, `dotrs-toml/fs` | `System::Text::Toml::*`（TOML v1.0 / v1.1 解析・シリアライズ・無損失 `TomlDocument`・ファイル I/O） | `dotrs-toml` を完全除外（通信/TLS リンクなし） |
| `yaml` | `dep:dotrs-yaml`, `fs`, `dotrs-yaml/fs` | `System::Text::Yaml::*`（YAML 1.2.2 4 スキーマ・無損失 `YamlDocument` / `YamlDocumentStream`・ファイル I/O） | `dotrs-yaml` を完全除外（通信/TLS リンクなし） |
| `xml` | `dep:dotrs-xml`, `encoding`, `fs`, `dotrs-xml/encoding`, `dotrs-xml/fs` | `System::Xml::*`（`XmlReader`/`XmlWriter`/`XmlConvert`、`XDocument`/`XElement`、XPath、無損失往復、日本語符号化自動判別） | `dotrs-xml` を完全除外（通信/TLS リンクなし） |
| `compression` | `dep:dotrs-compression`, `encoding`, `fs`, `dotrs-compression/{deflate,gzip,zip,tar,zstd,encoding}` | `System::IO::Compression::*`（Deflate / ZLib / GZip / Zstandard・辞書学習 / ZIP）、`System::Formats::Tar::*`（USTAR / PAX / GNU TAR） | `dotrs-compression` を完全除外。通信/TLS リンクなし。**さらに `net` も同時有効な場合のみ、`crates/dotrs` ファサード層で `HttpClient` 用自動解凍ブリッジ（`GZipContentDecoder`, `DeflateContentDecoder`, `ZLibContentDecoder`, `ZstandardContentDecoder`, `HttpClientBuilderCompressionExt`, `register_all_decoders`）が `System::IO::Compression` へ合流公開されます** |
| `net` | `dep:dotrs-net` | `System::{Uri, UriBuilder, QueryParams, UriError}`、`System::Net::{Dns, IPNetwork, IpNetworkError, ToSocketAddrs, AddrTarget, core::net::*, Sockets, Http, ServerSentEvents}` | ネットワーク基盤一式および Windows `ws2_32` リンク（`compression` 併用時は HTTP 解凍ブリッジも有効化） |
| `tls` | `net`, `dotrs-net/tls` | `System::Net::Security::{TlsStream, TlsCertificate, TlsClientConfig, TlsServerConfig, SslProtocols, ClientAuthPolicy}` および `https://` / `wss://` 通信 | OS TLS 層（Windows `secur32` / `crypt32`、Linux `libssl` / `libcrypto` リンク） |
| `ws` | `net`, `dotrs-net/ws` | `System::Net::WebSockets::{ClientWebSocket, ClientWebSocketOptions, WebSocketCodec, WebSocketMessage, WebSocketCloseStatus, ...}` | RFC 6455 WebSocket 実装（`tls` には非強制依存のため `ws://` 単体利用も可能） |

> [!TIP]
> **`process` と `encoding` の非強制依存**
> `process` Feature は `encoding` を自動有効化しません。`tools/setup-wsl` のような非通信軽量 CLI では `encoding` を無効のまま `process` を利用でき、巨大な文字変換テーブルをバイナリにリンクせずに動作します。`process` と `encoding` の双方を有効にした場合のみ、`ProcessEncoding` が `System::Text::Encoding` と双方向統合され、Pure Safe Rust 変換が優先使用されます。

---

## 3. `dotrs::prelude::*` に含まれる項目一覧

`use dotrs::prelude::*;` を記述すると、以下のアロケータ基本型・共通型・Feature 有効時の主要型を一括インポートできます。

### 常時有効（`alloc` 再公開）

* `Box`, `String`, `ToString`, `Arc`, `Vec`, `format!`, `vec!`

### 常時有効（`dotrs::System` コア）

| 名前空間 | `prelude` に含まれる型・関数 |
| :--- | :--- |
| `System` | `Console`, `ConsoleColor`, `Convert`, `DateOnly`, `DayOfWeek`, `Decimal`, `Environment`, `Guid`, `JstDateTime`, `MidpointRounding`, `OffsetDateTime`, `Random`, `SemVer`, `TimeOnly`, `TimeSpan`, `UtcDateTime`, `Version` |
| `System::Buffers` | `ByteSet` |
| `System::Collections` | `AsciiIgnoreCase`, `Dictionary`, `HashSet`, `List`, `OrderedDictionary`, `PriorityQueue`, `Queue`, `SortedDictionary` |
| `System::Diagnostics` | `ShutdownSignal`, `Stopwatch` |
| `System::IO` | `AsPath`, `AsyncRead`, `AsyncWrite`, `BufRead`, `BufReader`, `BufWriter`, `Cursor`, `IoError`, `IoErrorKind`, `IoResult`, `Path`, `PathBuf`, `Read`, `Seek`, `SeekFrom`, `SliceCursor`, `Write` |
| `System::Logging` | `LogLevel`, `Logger` |
| `System::Text` | `AmbiguousWidth`, `WidthTargets` |
| `System::Threading` | `AsyncMutex`, `AsyncSemaphore`, `CancellationToken`, `CancellationTokenSource`, `LazyLock`, `Mutex`, `OnceLock`, `PeriodicTimer`, `RwLock`, `Task`, `block_on` |
| `System::Threading::Channels` | `Channel` |

### Feature 条件付きで `prelude` に含まれる項目

| 条件 Feature | `prelude` に追加される項目 |
| :--- | :--- |
| `fs` | `Directory`, `File`, `FileMetadata`, `PollingWatcher`, `TempDir`, `TempDirectory`, `TempFile` |
| `fs-watch` | `FileSystemWatcher` |
| `process` | `Process`, `ProcessEncoding`, `ProcessResourceUsage`, `ProcessStartInfo`, `Stdio` |
| `json` | `System::Text::Json::*` 一式（`JsonDeserialize`, `JsonError`, `JsonErrorKind`, `JsonLinesReader`, `JsonNumber`, `JsonObject`, `JsonOptions`, `JsonResult`, `JsonSerialize`, `JsonSerializer`, `JsonValue`, `JsonValueKind`, `JsonWriter`, `extract_object_field`, `extract_object_field_or_else`, `extract_object_field_with_options`）およびマクロ `json!`, `impl_json_struct!`, `impl_json_enum!` |
| `encoding` | `Encoding`, `EncodingError`, `EncodingReader`, `EncodingWriter` |
| `regex` | `Regex`, `RegexError`, `RegexMatch`, `RegexOptions` |
| `crypto` | `Aes128Gcm`, `Aes256Gcm`, `ChaCha20Poly1305`, `CryptoError`, `CryptoResult`, `Ed25519SigningKey`, `Ed25519VerifyingKey`, `HkdfSha256`, `HmacSha256`, `HmacSha512`, `P256SigningKey`, `P256VerifyingKey`, `PrivateKey`, `PublicKey`, `RandomNumberGenerator`, `Sha256`, `Sha512`, `X25519PublicKey`, `X25519SecretKey`, `Zeroizing` |
| `net` | `QueryParams`, `Uri`, `UriBuilder`, `UriError`, `IPNetwork`, `IpNetworkError`, `TcpListener`, `TcpStream`, `UdpSocket`, `ContentDecoder`, `HttpClient`, `HttpClientBuilder`, `HttpContent`, `HttpError`, `HttpHeaders`, `HttpMethod`, `HttpProxy`, `HttpRequestMessage`, `HttpResponseMessage`, `HttpResponseStream`, `HttpResult`, `HttpRetryPolicy`, `HttpStatusCode`, `HttpVersion`, `MultipartFormDataContent`, `StreamContent`, `SseEvent`, `SseParser`, `SseReader` |
| `net` + `tls` | `ClientAuthPolicy`, `SslProtocols`, `TlsCertificate`, `TlsClientConfig`, `TlsServerConfig`, `TlsStream` |
| `ws` | `ClientWebSocket`, `ClientWebSocketOptions`, `WebSocketCloseStatus`, `WebSocketMessage`, `WebSocketState` |

> [!NOTE]
> **`dotrs::prelude` に含まれない領域**
> シンボル名の衝突（`BomPolicy`, `LineEnding`, `parse`, `load_file` 等）およびフロントエンド解析コスト増大を防ぐため、`dotrs::runtime` の v1.4 追加 12 シンボル（`BareMetalConfig`, `BareMetalFileStat`, `BareMetalFsDriver`, `BareMetalNetDriver`, `RuntimeError`, `RuntimeErrorKind`, `UefiContext`, `try_enter_bare_metal_mode`, `try_init_bare_metal`, `try_register_fs_driver`, `try_register_net_driver`, `uefi_context`）、`System::{Math, MathF, MathError, MathErrorKind}`、`System::Numerics::*`（`numerics`）、v1.3 追加暗号型（`Sha3_*`, `Keccak256`, `Shake*`, `HmacSha3_*`, `Blake2b`, `Argon2*`, `AesCbc`）、`Rsa*`（`rsa`）、`MLKem*`/`MLDsa*`/`SlhDsa*`/`PqcPreHashAlgorithm`（`pqc`）、`System::Text::Toml::*`（`toml`）、`System::Text::Yaml::*`（`yaml`）、`System::Xml::*`（`xml`）、`System::IO::Compression::*` / `System::Formats::Tar::*`（`compression`）は意図的に `dotrs::prelude` へ再公開していません。必要な名前空間から明示的に `use` してください。

---

## 4. マクロの基本的な使い方

### `entry!` と `async_entry!`（`feature = "standalone-runtime"`）

`#![no_std]` + `#![no_main]` バイナリにおいて、`#[panic_handler]`（発生時は終了コード `101` で即時終了）とターゲット固有のエントリポイント（Windows `mainCRTStartup` / Linux `main` / UEFI `efi_main` / 純ベアメタル `_start`）を自動生成します。エントリ関数の戻り値には `dotrs::runtime::IntoExitCode` を実装した `()`, `u32`, `i32`, `Result<T, E>`（`E: Display`）を指定でき、`Err(err)` の場合は標準エラー出力へ `Error: {err}` を出力して終了コード `1` を返します。

```rust
#![no_std]
#![no_main]
#![forbid(unsafe_code)]
#![windows_subsystem = "console"]

use dotrs::prelude::*;

fn app_main() -> IoResult<()> {
    let cwd = Environment::current_dir()?;
    Console::write_line(&format!("カレントディレクトリ: {}", cwd.as_str()));
    Ok(())
}

dotrs::entry!(app_main);
```

非同期の `async fn` を直接起動する場合は `dotrs::async_entry!` を使用します（内部で `dotrs::System::Threading::block_on` を駆動します）。

```rust
#![no_std]
#![no_main]
#![forbid(unsafe_code)]
#![windows_subsystem = "console"]

use dotrs::prelude::*;

async fn async_main() -> IoResult<()> {
    Task::delay(50).await;
    Console::write_line("非同期処理が完了しました");
    Ok(())
}

dotrs::async_entry!(async_main);
```

### JSON マクロ群（`feature = "json"`）

`dotrs::json!`、`dotrs::impl_json_struct!`、`dotrs::impl_json_enum!` はクレートルート・`System::Text::Json`・`prelude` のいずれからでも利用できます。

```rust
use dotrs::prelude::*;

#[derive(Clone, Copy, PartialEq, Eq)]
enum Role {
    Admin,
    Member,
}

impl_json_enum!(Role {
    Admin => "admin",
    Member => "member",
});

struct UserConfig {
    name: String,
    retry_limit: u32,
    role: Role,
}

impl_json_struct!(UserConfig {
    name => "userName": String,
    retry_limit => "retryLimit": u32 = 3,
    role: Role = Role::Member,
});

fn build_and_parse_sample() -> JsonResult<String> {
    let sample = json!({
        "userName": "alice",
        "role": "admin"
    });
    let text = JsonSerializer::serialize(&sample)?;
    let cfg: UserConfig = JsonSerializer::deserialize(&text)?;
    JsonSerializer::serialize(&cfg)
}
```
