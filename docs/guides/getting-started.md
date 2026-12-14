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

### 代表的な 3 つの依存設定パターン

| 利用パターン | `Cargo.toml` の依存指定 | 主な用途・特徴 |
| :--- | :--- | :--- |
| **1. 標準実行ファイル（`.exe` / ELF）** | `dotrs = { path = "..." }` | 既定の全 11 Feature が有効。`entry!` / `async_entry!`、`#[global_allocator]`、暗号・通信・TLS・WebSocket を含む全標準機能を利用可能 |
| **2. 通信不要の軽量 `cdylib`（`.dll` / `.so`）** | `dotrs = { path = "...", default-features = false, features = ["fs", "json"] }` | `standalone-runtime`・`net`・`tls`・`ws`・`crypto`・`encoding`・`regex` を切り離し、ホスト側とのアロケータ・C ABI シンボル衝突および `ws2_32` / `secur32` / `crypt32` / `libssl` / `libcrypto` のリンクを完全に排除 |
| **3. 非通信スタンドアロン CLI** | `dotrs = { path = "...", default-features = false, features = ["standalone-runtime", "fs", "process", "json"] }` | `entry!`、`#[global_allocator]`、`File`、`Process`、`Json` に絞り、通信系・暗号・`Encoding` テーブル・`Regex` エンジンを除外した最小 CLI バイナリを生成 |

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

`dotrs` クレートには以下 11 個の Feature が定義されており、既定（`default`）ですべて有効です。`default-features = false` を指定したうえで必要な機能のみを有効化できます。

| Feature | 依存する Feature | 有効化される主な公開機能 | 無効化時に切り離される要素 |
| :--- | :--- | :--- | :--- |
| `standalone-runtime` | なし | `dotrs::entry!`、`dotrs::async_entry!`、`#[global_allocator]`、C ABI スタブ（`memcpy` 等） | スタンドアロンバイナリ用エントリシンボルとグローバルアロケータ（`cdylib` 衝突回避） |
| `fs` | なし | `System::IO::{File, Directory, FileMetadata, FileType, DirEntry, WalkOptions, WalkEntry, DiskSpaceInfo, FileLockGuard, TempFile, TempDirectory, TempDir, PollingWatcher, PollingWatcherOptions, WatchEvent, WatchEventKind}`、`Path::exists` / `temp_dir` / `canonicalize` 等 | カーネルファイル操作・走査・`PollingWatcher` 一式（※`Cursor`, `SliceCursor`, `BufReader`/`BufWriter`, `Hashing` 等は常時利用可能） |
| `fs-watch` | `fs` | `System::IO::{FileSystemWatcher, FileSystemWatcherOptions}` | OS カーネルフォルダ監視（Windows `ReadDirectoryChangesW` / Linux `inotify`） |
| `process` | `fs` | `System::Diagnostics::{Process, ProcessStartInfo, ProcessOutput, ProcessEncoding, ProcessResourceUsage, ExitStatus, Stdio, ChildStdin, ChildStdout, ChildStderr}` | 子プロセス起動・パイプ・プロセスリソース診断（`K32GetProcessMemoryInfo` / `iconv`） |
| `json` | なし | `System::Text::Json::*`、`dotrs::json!`、`dotrs::impl_json_struct!`、`dotrs::impl_json_enum!`、`HttpClient` / `HttpRequestMessage` / `HttpResponseMessage` の JSON 連携メソッド（`net` 併用時） | JSON パーサー・シリアライザ・JSON Lines・マクロ群 |
| `encoding` | なし | `System::Text::{Encoding, EncodingOptions, EncodingError*, EncodingReader, EncodingWriter, DetectedEncoding, GlyphStyle, PadDirection, FieldPad, DecodeMap, EncodeMap, EncodeSink, UnmappedChar, UnmappedBytes, normalize_japanese_symbols}` | Pure Safe Rust 13 種エンコーディングエンジンおよび日本語 / EBCDIC 2 段定数ページテーブル |
| `regex` | なし | `System::Text::RegularExpressions::*`（`Regex`, `RegexOptions`, `RegexMatch`, `Group`, `ValueMatch`, `RegexError` 等） | Thompson NFA + PikeVM 正規表現エンジン |
| `crypto` | なし | `dotrs-crypto` 全体（`System::Security::Cryptography::*`） | 定数時間 AEAD、ハッシュ、HMAC/HKDF/PBKDF2、楕円曲線、PEM/DER 鍵処理（※`ws` 有効時は `dotrs-net` が内部的に `Sha1` 等のため `dotrs-crypto` を参照） |
| `net` | なし | `System::{Uri, UriBuilder, QueryParams, UriError}`、`System::Net::{Dns, IPNetwork, IpNetworkError, ToSocketAddrs, AddrTarget, core::net::*, Sockets, Http, ServerSentEvents}` | ネットワーク基盤一式および Windows `ws2_32` リンク |
| `tls` | `net` | `System::Net::Security::{TlsStream, TlsCertificate, TlsClientConfig, TlsServerConfig, SslProtocols, ClientAuthPolicy}` および `https://` / `wss://` 通信 | OS TLS 層（Windows `secur32` / `crypt32`、Linux `libssl` / `libcrypto` リンク） |
| `ws` | `net` | `System::Net::WebSockets::{ClientWebSocket, ClientWebSocketOptions, WebSocketCodec, WebSocketMessage, WebSocketCloseStatus, ...}` | RFC 6455 WebSocket 実装（`tls` には非強制依存のため `ws://` 単体利用も可能） |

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

---

## 4. マクロの基本的な使い方

### `entry!` と `async_entry!`（`feature = "standalone-runtime"`）

`#![no_std]` + `#![no_main]` バイナリにおいて、`#[panic_handler]`（発生時は終了コード `101` で即時終了）と OS 固有のエントリポイント（Windows `mainCRTStartup` / Linux `main`）を自動生成します。エントリ関数の戻り値には `dotrs::runtime::IntoExitCode` を実装した `()`, `u32`, `i32`, `Result<T, E>`（`E: Display`）を指定でき、`Err(err)` の場合は標準エラー出力へ `Error: {err}` を出力して終了コード `1` を返します。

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
