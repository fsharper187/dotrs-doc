[サンプル集トップ](../index.md) > [System](./index.md) > Uri ｜ [仕様リファレンスへ戻る](../../docs/System/Uri.md)

# Uri コード例

`dotrs::System::Uri` の解析・正規化、各コンポーネント参照、相対 URI 解決、パーセントエンコード変換、および `file://` URI とローカルパスの相互変換サンプル集です。

## parse
[仕様を見る](../../docs/System/Uri.md#parse)

```rust
use dotrs::prelude::*;

fn parse_uris() -> Result<(), UriError> {
    let uri = Uri::parse("HTTPS://Example.COM:8443/api/v1/items?page=2#top")?;
    Console::write_line(&format!("正規化後: {uri}"));

    // RFC 3986 §3.2.3 に基づき空ポートはポート省略と同等に正規化
    let empty_port = Uri::parse("http://example.com:/")?;
    Console::write_line(&format!("空ポート正規化: {empty_port} (port={:?})", empty_port.port()));

    // 制御文字や未エンコード空白は InvalidCharacter で拒否
    if let Err(err) = Uri::parse("http://example.com/test\r\nEvil: 1") {
        Console::write_line(&format!("拒否されました: {err}"));
    }
    Ok(())
}
```

## from_file_path
[仕様を見る](../../docs/System/Uri.md#from_file_path)

```rust
use dotrs::prelude::*;

fn convert_path_to_uri() -> Result<(), UriError> {
    let base = Environment::temp_dir();
    let sample_path = base.join("dotrs サンプル 100%.txt");
    let file_uri = Uri::from_file_path(&sample_path)?;
    Console::write_line(&format!("file URI = {file_uri}"));

    // 相対パスは InvalidFilePath で拒否
    if let Err(err) = Uri::from_file_path("relative/sample.txt") {
        Console::write_line(&format!("相対パスはエラー: {err}"));
    }
    Ok(())
}
```

## to_file_path
[仕様を見る](../../docs/System/Uri.md#to_file_path)

```rust
use dotrs::prelude::*;

fn roundtrip_file_path() -> Result<(), UriError> {
    let original = Environment::temp_dir().join("sample report.txt");
    let uri = Uri::from_file_path(&original)?;
    let restored = uri.to_file_path()?;
    Console::write_line(&format!("復元パス: {}", restored.as_str()));
    Ok(())
}
```

## resolve
[仕様を見る](../../docs/System/Uri.md#resolve)

```rust
use dotrs::prelude::*;

fn resolve_relative_uris() -> Result<(), UriError> {
    let base = Uri::parse("https://example.com:8443/api/v1/items?page=2#top")?;
    let users = base.resolve("../users?active=true")?;
    let login = base.resolve("/login?redirect=https://other.example/home")?;
    let proto_rel = base.resolve("//cdn.example.com/app.js")?;

    Console::write_line(&format!("users = {users}"));
    Console::write_line(&format!("login = {login}"));
    Console::write_line(&format!("proto_rel = {proto_rel}"));
    Ok(())
}
```

## as_str
[仕様を見る](../../docs/System/Uri.md#as_str)

```rust
use dotrs::prelude::*;

fn read_as_str() -> Result<(), UriError> {
    let uri = Uri::parse("HTTP://Example.COM")?;
    let raw: &str = uri.as_str(); // "http://example.com/"
    Console::write_line(raw);
    Ok(())
}
```

## scheme
[仕様を見る](../../docs/System/Uri.md#scheme)

```rust
use dotrs::prelude::*;

fn read_scheme() -> Result<(), UriError> {
    let uri = Uri::parse("HTTPS://example.com/index.html")?;
    Console::write_line(&format!("scheme = {}", uri.scheme())); // "https"
    Ok(())
}
```

## is_http
[仕様を見る](../../docs/System/Uri.md#is_http)

```rust
use dotrs::prelude::*;

fn check_http() -> Result<(), UriError> {
    let uri = Uri::parse("http://localhost:8080/health")?;
    Console::write_line(&format!("is_http = {}", uri.is_http()));
    Ok(())
}
```

## is_https
[仕様を見る](../../docs/System/Uri.md#is_https)

```rust
use dotrs::prelude::*;

fn check_https() -> Result<(), UriError> {
    let uri = Uri::parse("https://example.com/api")?;
    Console::write_line(&format!("is_https = {}", uri.is_https()));
    Ok(())
}
```

## is_file
[仕様を見る](../../docs/System/Uri.md#is_file)

```rust
use dotrs::prelude::*;

fn check_file() -> Result<(), UriError> {
    let uri = Uri::parse("file:///tmp/sample.txt")?;
    Console::write_line(&format!("is_file = {}", uri.is_file()));
    Ok(())
}
```

## is_ws
[仕様を見る](../../docs/System/Uri.md#is_ws)

```rust
use dotrs::prelude::*;

fn check_ws() -> Result<(), UriError> {
    let uri = Uri::parse("ws://localhost:9000/stream")?;
    Console::write_line(&format!("is_ws = {}", uri.is_ws()));
    Ok(())
}
```

## is_wss
[仕様を見る](../../docs/System/Uri.md#is_wss)

```rust
use dotrs::prelude::*;

fn check_wss() -> Result<(), UriError> {
    let uri = Uri::parse("wss://example.com/socket")?;
    Console::write_line(&format!("is_wss = {}", uri.is_wss()));
    Ok(())
}
```

## user_info
[仕様を見る](../../docs/System/Uri.md#user_info)

```rust
use dotrs::prelude::*;

fn read_user_info() -> Result<(), UriError> {
    let uri = Uri::parse("https://alice:secret@example.com/repo")?;
    if let Some(ui) = uri.user_info() {
        Console::write_line(&format!("user_info = {ui}")); // "alice:secret"
    }
    Ok(())
}
```

## authority
[仕様を見る](../../docs/System/Uri.md#authority)

```rust
use dotrs::prelude::*;

fn read_authority() -> Result<(), UriError> {
    let uri = Uri::parse("https://user@example.com:8443/v1")?;
    Console::write_line(&format!("authority = {}", uri.authority())); // "user@example.com:8443"
    Ok(())
}
```

## host
[仕様を見る](../../docs/System/Uri.md#host)

```rust
use dotrs::prelude::*;

fn read_host() -> Result<(), UriError> {
    let ipv6 = Uri::parse("http://[::1]:8080/health")?;
    // ブラケットなしの "::1" が得られるため、そのまま接続先や SNI に渡せます
    Console::write_line(&format!("host = {}", ipv6.host()));
    Ok(())
}
```

## port
[仕様を見る](../../docs/System/Uri.md#port)

```rust
use dotrs::prelude::*;

fn read_explicit_port() -> Result<(), UriError> {
    let implicit = Uri::parse("https://example.com/api")?;
    let explicit = Uri::parse("https://example.com:443/api")?;
    Console::write_line(&format!(
        "implicit={:?}, explicit={:?}",
        implicit.port(),
        explicit.port()
    ));
    Ok(())
}
```

## port_or_default
[仕様を見る](../../docs/System/Uri.md#port_or_default)

```rust
use dotrs::prelude::*;

fn read_effective_port() -> Result<(), UriError> {
    let wss = Uri::parse("wss://example.com/ws")?;
    if let Some(p) = wss.port_or_default() {
        Console::write_line(&format!("接続ポート = {p}")); // 443
    }
    Ok(())
}
```

## host_header
[仕様を見る](../../docs/System/Uri.md#host_header)

```rust
use dotrs::prelude::*;

fn format_host_header() -> Result<(), UriError> {
    let def_https = Uri::parse("https://example.com:443/api")?;
    let custom_v6 = Uri::parse("http://[::1]:8080/health")?;
    Console::write_line(&format!(
        "def={}, v6={}",
        def_https.host_header(), // "example.com"
        custom_v6.host_header()  // "[::1]:8080"
    ));
    Ok(())
}
```

## path
[仕様を見る](../../docs/System/Uri.md#path)

```rust
use dotrs::prelude::*;

fn read_path() -> Result<(), UriError> {
    let root = Uri::parse("https://example.com")?;
    let api = Uri::parse("https://example.com/v1/users")?;
    Console::write_line(&format!("root={}, api={}", root.path(), api.path()));
    Ok(())
}
```

## query
[仕様を見る](../../docs/System/Uri.md#query)

```rust
use dotrs::prelude::*;

fn read_raw_query() -> Result<(), UriError> {
    let uri = Uri::parse("https://example.com/search?q=rust&page=2")?;
    if let Some(q) = uri.query() {
        Console::write_line(&format!("raw query = {q}")); // "q=rust&page=2"
    }
    Ok(())
}
```

## query_params
[仕様を見る](../../docs/System/Uri.md#query_params)

```rust
use dotrs::prelude::*;

fn read_decoded_query_params() -> Result<(), UriError> {
    let uri = Uri::parse("https://example.com/search?q=Rust%20%E6%A8%99%E6%BA%96&tag=a&tag=b")?;
    let params = uri.query_params()?;
    if let Some(q) = params.get("q") {
        Console::write_line(&format!("q = {q}"));
    }
    Console::write_line(&format!("tags = {:?}", params.get_all("tag")));
    Ok(())
}
```

## path_and_query
[仕様を見る](../../docs/System/Uri.md#path_and_query)

```rust
use dotrs::prelude::*;

fn read_path_and_query() -> Result<(), UriError> {
    let uri = Uri::parse("https://example.com/api/v1/items?page=2#top")?;
    Console::write_line(&format!("request target = {}", uri.path_and_query()));
    Ok(())
}
```

## fragment
[仕様を見る](../../docs/System/Uri.md#fragment)

```rust
use dotrs::prelude::*;

fn read_fragment() -> Result<(), UriError> {
    let uri = Uri::parse("https://example.com/docs/index.html#section-2")?;
    if let Some(frag) = uri.fragment() {
        Console::write_line(&format!("fragment = {frag}")); // "section-2"
    }
    Ok(())
}
```

## encode_component
[仕様を見る](../../docs/System/Uri.md#encode_component)

```rust
use dotrs::prelude::*;

fn encode_query_value() {
    let raw = "日本語 & Rust=100%";
    let encoded = Uri::encode_component(raw);
    Console::write_line(&format!("encoded = {encoded}"));
}
```

## decode_component
[仕様を見る](../../docs/System/Uri.md#decode_component)

```rust
use dotrs::prelude::*;

fn decode_query_value() -> Result<(), UriError> {
    let encoded = "%E6%97%A5%E6%9C%AC%E8%AA%9E%20%26%20Rust%3D100%25";
    let decoded = Uri::decode_component(encoded)?;
    Console::write_line(&format!("decoded = {decoded}"));
    Ok(())
}
```
