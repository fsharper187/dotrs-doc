# `dotrs` 仕様リファレンス

[リポジトリトップへ戻る](../README.md) ｜ [コード例辞典トップへ](../examples/index.md)

`dotrs` v1.4（`1.4.0`・全 13 クレート・全 27 名前空間・671 公開シンボル・全 5 ターゲット対応・外部クレート依存ゼロ・`#![no_std]` + `alloc`・Panic-Free）の公開 API 仕様リファレンスです。各名前空間ページには利用者が機能を探す主役型を掲載し、引数オプション・戻り値・エラー等の補助型は各主役ページのリンク先（`types/`）に整理しています。

## 導入・設計ガイド

| ガイド | 内容 |
| :--- | :--- |
| [はじめに](./guides/getting-started.md) | `#![no_std]` での `Cargo.toml` 設定、全 19 種 Cargo `features`（`offline` メタ Feature 含む）、`dotrs::prelude::*` 一覧、マクロの使い方 |
| [設計思想と .NET 11 からの相違点](./guides/design-and-differences.md) | 例外廃止・Panic-Free・0 ULP 決定論的数学・2 層無損失ドキュメント・非 LINQ 単一 `System::Xml`・日本語符号化/復元・ゼロトラスト防御 |
| [WSL マルチ Linux 検証環境セットアップ](./guides/setup-wsl.md) | `cargo setup-wsl` の使い方、Windows / Debian (`glibc`) / Alpine (`musl`) 3 環境検証手順 |

## 名前空間一覧

| 名前空間 / モジュール | Rust パス | 必要な Feature | 収録機能概要 |
| :--- | :--- | :--- | :--- |
| [runtime](./runtime/index.md) | `dotrs::runtime` / ルートマクロ | `standalone-runtime`（一部常時） | `entry!` / `async_entry!`、`SystemAllocator`、`exit_process`、`now_micros`、`uefi_context`、ベアメタル初期化／遷移・`BareMetalFsDriver` / `BareMetalNetDriver` 登録（全 18 公開シンボル） |
| [System](./System/index.md) | `dotrs::System` | なし（`Uri*` のみ `net`） | `Console`, `Environment`, `Guid`, `Random`, `Convert`, `Decimal`, `Math`/`MathF`（初等・超越関数・IEEE 754 操作）, `Version`/`SemVer`, `Uri`/`UriBuilder`, `TimeSpan`, `UtcDateTime`, `JstDateTime`, `OffsetDateTime`, `DateOnly`, `TimeOnly` |
| [System.Buffers](./System.Buffers/index.md) | `dotrs::System::Buffers` | なし（常時有効） | `ByteSet`（256-bit 高速 ASCII バイト集合検索テーブル） |
| [System.Collections](./System.Collections/index.md) | `dotrs::System::Collections` | なし（常時有効） | `Dictionary`, `OrderedDictionary`, `HashSet`, `PriorityQueue`, `AsciiIgnoreCase`, `List`, `Queue`, `SortedDictionary`, `SortedSet` |
| [System.Diagnostics](./System.Diagnostics/index.md) | `dotrs::System::Diagnostics` | なし（プロセス系は `process`） | `Stopwatch`, `ShutdownSignal`, `Process`, `ProcessStartInfo`, `ProcessEncoding`, `ProcessResourceUsage`, 子プロセスストリーム |
| [System.Formats.Tar](./System.Formats.Tar/index.md) | `dotrs::System::Formats::Tar` | `compression` | `TarReader`, `TarWriter`, `TarFile`, `TarEntry`（USTAR / PAX / GNU TAR・`.tar.gz` / `.tar.zst`） |
| [System.IO](./System.IO/index.md) | `dotrs::System::IO` | なし（FS 系は `fs` / 監視は `fs-watch`） | `Cursor`, `SliceCursor`, `BufReader`/`BufWriter`, `copy`/`copy_async`, `Path`/`PathBuf`, `File`, `Directory`, `TempFile`/`TempDirectory`, `PollingWatcher`, `FileSystemWatcher` |
| [System.IO.Compression](./System.IO.Compression/index.md) | `dotrs::System::IO::Compression` | `compression`（HTTP 連携は `net` 併用） | `DeflateStream`, `ZLibStream`, `GZipStream`, `ZstandardStream`, `ZstdDictionary`, `ZipArchive`, `ZipFile`, HTTP `ContentDecoder` 連携群 |
| [System.IO.Hashing](./System.IO.Hashing/index.md) | `dotrs::System::IO::Hashing` | なし（常時有効） | `Crc32`, `XxHash64`（Pure Safe Rust 非暗号チェックサム） |
| [System.Logging](./System.Logging/index.md) | `dotrs::System::Logging` | なし（常時有効） | `Logger`, `ConsoleLogger`, `NullLogger`, `LogLevel`, `LogRecord`, グローバルロガー制御関数群 |
| [System.Net](./System.Net/index.md) | `dotrs::System::Net` | `net` | `Dns`, `IPNetwork`（CIDR）, `ToSocketAddrs`, `IpAddr`/`SocketAddr` 群 |
| [System.Net.Http](./System.Net.Http/index.md) | `dotrs::System::Net::Http` | `net`（JSON 連携は `json`、標準圧縮連携は `compression`） | `HttpClient`, `HttpClientBuilder`, `HttpRequestMessage`, `HttpResponseMessage`, `HttpResponseStream`, `HttpHeaders`, `HttpContent`, `MultipartFormDataContent`, `HttpProxy`, `HttpRetryPolicy`, `ContentDecoder`, HTTP/1.1 ワイヤ I/O |
| [System.Net.Security](./System.Net.Security/index.md) | `dotrs::System::Net::Security` | `tls`（`net` 含む） | `TlsStream`, `TlsCertificate`, `TlsClientConfig`, `TlsServerConfig`, `SslProtocols`, `ClientAuthPolicy`（mTLS / ALPN / PEM・PFX） |
| [System.Net.ServerSentEvents](./System.Net.ServerSentEvents/index.md) | `dotrs::System::Net::ServerSentEvents` | `net` | `SseReader`, `SseParser`, `SseEvent`, `SseOptions` |
| [System.Net.Sockets](./System.Net.Sockets/index.md) | `dotrs::System::Net::Sockets` | `net` | `TcpStream`, `TcpListener`, `UdpSocket`, `local_ip_for`, `primary_local_ip*` |
| [System.Net.WebSockets](./System.Net.WebSockets/index.md) | `dotrs::System::Net::WebSockets` | `ws`（`net` 含む） | `ClientWebSocket`, `WebSocketCodec`, `ClientWebSocketOptions`, `WebSocketMessage`, RFC 6455 鍵/マスク補助 |
| [System.Numerics](./System.Numerics/index.md) | `dotrs::System::Numerics` | `numerics` | `BitOperations`, `Vector2`, `Vector3`, `Vector4`, `Matrix3x2`, `Matrix4x4`, `Quaternion`, `Plane`, `Complex`, `BigInteger` |
| [System.Security.Cryptography](./System.Security.Cryptography/index.md) | `dotrs::System::Security::Cryptography` | `crypto` / `rsa` / `pqc` | `RandomNumberGenerator`, `Zeroizing`/`fixed_time_eq`, SHA-2/SHA-3/Keccak256/SHAKE/BLAKE2b/RIPEMD-160, HMAC/HMAC-SHA3/HKDF/PBKDF2/Argon2id, AES-GCM/AES-CBC/ChaCha20-Poly1305, ECC, PEM/DER, `Rsa` (`rsa`), `MLKem`/`MLDsa`/`SlhDsa` (`pqc`) |
| [System.Text](./System.Text/index.md) | `dotrs::System::Text` | なし（`Encoding*` は `encoding`） | `KeyValueDocument`/`KeyValueText`, `glob_match*`/`path_glob_match*`, 文字表示幅・半角⇔全角・仮名変換, `Encoding`, `EncodingReader`, `EncodingWriter` |
| [System.Text.Csv](./System.Text.Csv/index.md) | `dotrs::System::Text::Csv` | なし（常時有効） | `CsvReader`, `CsvWriter`, `CsvRecord`, `CsvOptions`, `CsvError` |
| [System.Text.Json](./System.Text.Json/index.md) | `dotrs::System::Text::Json` | `json` | `JsonSerializer`, `JsonValue`, `JsonObject`, `JsonWriter`, `JsonLinesReader`, `json!`, `impl_json_struct!`, `impl_json_enum!` |
| [System.Text.RegularExpressions](./System.Text.RegularExpressions/index.md) | `dotrs::System::Text::RegularExpressions` | `regex` | `Regex`, `RegexOptions`, `RegexMatch`, `Group`, `ValueMatch`, `RegexError`（線形時間 PikeVM） |
| [System.Text.Toml](./System.Text.Toml/index.md) | `dotrs::System::Text::Toml` | `toml`（`fs` 自動有効） | TOML v1.0 / v1.1 解析・正規シリアライズ・型変換・無損失 `TomlDocument`・`TomlTable`・`TomlValue`・`TomlDateTime` |
| [System.Text.Yaml](./System.Text.Yaml/index.md) | `dotrs::System::Text::Yaml` | `yaml`（`fs` 自動有効） | YAML 1.2.2 4 スキーマ解析・安全クォート出力・`YamlValue`・`YamlMapping`・無損失 `YamlDocument` / `YamlDocumentStream` |
| [System.Threading](./System.Threading/index.md) | `dotrs::System::Threading` | なし（常時有効） | `block_on`, `Task`, `CancellationTokenSource`, `PeriodicTimer`, `AsyncMutex`, `AsyncSemaphore`, `Mutex`, `Condvar`, `RwLock`, `OnceLock`, `LazyLock`, スレッド関数群 |
| [System.Threading.Channels](./System.Threading.Channels/index.md) | `dotrs::System::Threading::Channels` | なし（常時有効） | `Channel`, `ChannelSender`, `ChannelReceiver`, `BoundedChannelOptions`, `BoundedChannelFullMode` |
| [System.Xml](./System.Xml/index.md) | `dotrs::System::Xml` | `xml`（`encoding` + `fs` 自動有効） | 非 LINQ 単一統合 XML（`XmlReader`, `XmlWriter`, `XmlConvert`, `XDocument`, `XElement`, `XName`, XPath サブセット, 無損失往復, 日本語符号化自動判別） |

> [!NOTE]
> `dotrs::System::Diagnostics::Logging` は [`dotrs::System::Logging`](./System.Logging/index.md) の完全再公開エイリアスです。どちらのパスからでも同一の型・関数を利用できます。
