# `dotrs` コード例辞典

[リポジトリトップへ戻る](../README.md) ｜ [仕様リファレンストップへ](../docs/index.md)

`dotrs` v1.4（`1.4.0`・全 27 名前空間・671 公開シンボル・全 5 ターゲット対応）の全公開型・全公開メソッドに対応する実践サンプル集です。すべてのコード例は `.unwrap()` や境界未検査添字を使わない **Panic-Free 設計**（`?` 演算子、`if let`、`match`、`get`、`try_get` 等）で記述しています。

## 関連ガイド（仕様リファレンス内）

* [はじめに（導入・Cargo Features・Prelude・マクロ）](../docs/guides/getting-started.md)
* [設計思想と .NET 11 からの相違点](../docs/guides/design-and-differences.md)
* [WSL マルチ Linux 検証環境セットアップ](../docs/guides/setup-wsl.md)

## 名前空間別コード例一覧

| 名前空間 / モジュール | 仕様リファレンス | コード例ページ | 主な収録内容 |
| :--- | :---: | :--- | :--- |
| `runtime` | [仕様](../docs/runtime/index.md) | [runtime](./runtime/index.md) | `entry!` / `async_entry!`、`SystemAllocator`、UEFI／ベアメタル VTable・FS／Net ドライバ |
| `System` | [仕様](../docs/System/index.md) | [System](./System/index.md) | `Console`, `Environment`, `Guid`, `Random`, `Convert`, `Decimal`, `Math`/`MathF`, `Version`/`SemVer`, `Uri*`, 日時型群 |
| `System.Buffers` | [仕様](../docs/System.Buffers/index.md) | [System.Buffers](./System.Buffers/index.md) | `ByteSet` による高速バイト検索 |
| `System.Collections` | [仕様](../docs/System.Collections/index.md) | [System.Collections](./System.Collections/index.md) | `Dictionary`, `OrderedDictionary`, `HashSet`, `PriorityQueue`, `AsciiIgnoreCase` |
| `System.Diagnostics` | [仕様](../docs/System.Diagnostics/index.md) | [System.Diagnostics](./System.Diagnostics/index.md) | `Stopwatch`, `ShutdownSignal`, `Process` 起動・パイプ・リソース診断 |
| `System.Formats.Tar` | [仕様](../docs/System.Formats.Tar/index.md) | [System.Formats.Tar](./System.Formats.Tar/index.md) | `TarReader`, `TarWriter`, `TarFile`（PAX/USTAR・`.tar.gz`/`.tar.zst`） |
| `System.IO` | [仕様](../docs/System.IO/index.md) | [System.IO](./System.IO/index.md) | ストリーム、`Path`, `File`, `Directory`, `TempFile`/`TempDirectory`, フォルダ監視 |
| `System.IO.Compression` | [仕様](../docs/System.IO.Compression/index.md) | [System.IO.Compression](./System.IO.Compression/index.md) | Deflate / ZLib / GZip / Zstandard・辞書学習 / ZIP / HTTP 自動展開連携 |
| `System.IO.Hashing` | [仕様](../docs/System.IO.Hashing/index.md) | [System.IO.Hashing](./System.IO.Hashing/index.md) | `Crc32`, `XxHash64` チェックサム計算 |
| `System.Logging` | [仕様](../docs/System.Logging/index.md) | [System.Logging](./System.Logging/index.md) | `Logger`, `ConsoleLogger`, グローバルロガー設定・ログ出力 |
| `System.Net` | [仕様](../docs/System.Net/index.md) | [System.Net](./System.Net/index.md) | `Dns`, `IPNetwork`（CIDR 解析・包含判定） |
| `System.Net.Http` | [仕様](../docs/System.Net.Http/index.md) | [System.Net.Http](./System.Net.Http/index.md) | `HttpClient`、ストリーミング送受信、Multipart、プロキシ、リトライ、HTTP/1.1 ワイヤ I/O |
| `System.Net.Security` | [仕様](../docs/System.Net.Security/index.md) | [System.Net.Security](./System.Net.Security/index.md) | `TlsStream`, `TlsCertificate`, mTLS, カスタムルート CA, ALPN |
| `System.Net.ServerSentEvents` | [仕様](../docs/System.Net.ServerSentEvents/index.md) | [System.Net.ServerSentEvents](./System.Net.ServerSentEvents/index.md) | `SseReader`, `SseParser` による SSE ストリーム受信 |
| `System.Net.Sockets` | [仕様](../docs/System.Net.Sockets/index.md) | [System.Net.Sockets](./System.Net.Sockets/index.md) | `TcpStream`, `TcpListener`, `UdpSocket`, ローカル IP 探索 |
| `System.Net.WebSockets` | [仕様](../docs/System.Net.WebSockets/index.md) | [System.Net.WebSockets](./System.Net.WebSockets/index.md) | `ClientWebSocket`, `WebSocketCodec` |
| `System.Numerics` | [仕様](../docs/System.Numerics/index.md) | [System.Numerics](./System.Numerics/index.md) | `BitOperations`, `Vector2/3/4`, `Matrix3x2/4x4`, `Quaternion`, `Plane`, `Complex`, `BigInteger` |
| `System.Security.Cryptography` | [仕様](../docs/System.Security.Cryptography/index.md) | [System.Security.Cryptography](./System.Security.Cryptography/index.md) | CSPRNG, `Zeroizing`, SHA-2/SHA-3/Keccak/SHAKE/BLAKE2b, HMAC/HKDF/PBKDF2/Argon2id, AEAD/AES-CBC, ECC, RSA (`rsa`), PQC (`pqc`) |
| `System.Text` | [仕様](../docs/System.Text/index.md) | [System.Text](./System.Text/index.md) | `KeyValueDocument`, `glob_match`, 文字表示幅・全角半角/かな変換, `Encoding` 13 種 |
| `System.Text.Csv` | [仕様](../docs/System.Text.Csv/index.md) | [System.Text.Csv](./System.Text.Csv/index.md) | `CsvReader`, `CsvWriter` による CSV/TSV 読み書き |
| `System.Text.Json` | [仕様](../docs/System.Text.Json/index.md) | [System.Text.Json](./System.Text.Json/index.md) | `JsonSerializer`, `JsonValue`, JSON Pointer/Merge Patch, `JsonLinesReader`, マクロ |
| `System.Text.RegularExpressions` | [仕様](../docs/System.Text.RegularExpressions/index.md) | [System.Text.RegularExpressions](./System.Text.RegularExpressions/index.md) | 線形時間 `Regex` 検索・キャプチャ・置換・分割 |
| `System.Text.Toml` | [仕様](../docs/System.Text.Toml/index.md) | [System.Text.Toml](./System.Text.Toml/index.md) | TOML v1.0 / v1.1 解析・正規出力・無損失 `TomlDocument` 編集・日時連携 |
| `System.Text.Yaml` | [仕様](../docs/System.Text.Yaml/index.md) | [System.Text.Yaml](./System.Text.Yaml/index.md) | YAML 1.2.2 4 スキーマ解析・安全クォート出力・無損失 `YamlDocument` 編集 |
| `System.Threading` | [仕様](../docs/System.Threading/index.md) | [System.Threading](./System.Threading/index.md) | `Task`, `block_on`, キャンセル, `PeriodicTimer`, 同期/非同期ロック |
| `System.Threading.Channels` | [仕様](../docs/System.Threading.Channels/index.md) | [System.Threading.Channels](./System.Threading.Channels/index.md) | 有界・無界 MPMC `Channel` 送受信 |
| `System.Xml` | [仕様](../docs/System.Xml/index.md) | [System.Xml](./System.Xml/index.md) | `XmlReader`/`XmlWriter`/`XmlConvert`、`XDocument`/`XElement`、XPath、無損失往復 |

> [!NOTE]
> `dotrs::System::Diagnostics::Logging` のコード例は [`System.Logging`](./System.Logging/index.md) と共通です。
