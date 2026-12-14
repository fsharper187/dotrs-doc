[サンプル集トップ](../index.md) > [System.Net.Http](./index.md) > HttpClient ｜ [仕様リファレンスへ戻る](../../docs/System.Net.Http/HttpClient.md)

# HttpClient コード例

`dotrs::System::Net::Http::HttpClient` の全公開メソッド（全 52 メソッド）に対応するコンパイル可能な Panic-Free コード例です。

## new
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#new)

```rust
use dotrs::prelude::*;

fn create_default_client() -> HttpClient {
    HttpClient::new()
}
```

## builder
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#builder)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn create_configured_client() -> HttpResult<HttpClient> {
    Ok(HttpClient::builder()
        .base_address("https://api.example.com")?
        .timeout(Duration::from_secs(15))
        .user_agent("dotrs-client/1.0")?
        .build())
}
```

## base_address
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#base_address)

```rust
use dotrs::prelude::*;

fn show_base_address(client: &HttpClient) {
    if let Some(base) = client.base_address() {
        Console::write_line(base.as_str());
    }
}
```

## default_request_headers
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#default_request_headers)

```rust
use dotrs::prelude::*;

fn inspect_default_user_agent(client: &HttpClient) -> Option<&str> {
    client.default_request_headers().get("User-Agent")
}
```

## timeout
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#timeout)

```rust
use core::time::Duration;
use dotrs::prelude::*;

fn inspect_timeout(client: &HttpClient) -> Option<Duration> {
    client.timeout()
}
```

## idle_connection_count
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#idle_connection_count)

```rust
use dotrs::prelude::*;

fn check_pool_usage(client: &HttpClient) {
    Console::write_line(&format!("idle={}", client.idle_connection_count()));
}
```

## clear_idle_connections
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#clear_idle_connections)

```rust
use dotrs::prelude::*;

fn flush_connection_pool(client: &HttpClient) {
    client.clear_idle_connections();
}
```

## resolve_uri
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#resolve_uri)

```rust
use dotrs::prelude::*;

fn resolve_endpoint(client: &HttpClient, relative: &str) -> HttpResult<Uri> {
    client.resolve_uri(relative)
}
```

## new_request
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#new_request)

```rust
use dotrs::prelude::*;

fn build_authorized_request(client: &HttpClient) -> HttpResult<HttpRequestMessage> {
    client
        .new_request(HttpMethod::Get, "/v1/profile")?
        .with_bearer_auth("access-token")
}
```

## send
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#send)

```rust
use dotrs::prelude::*;

fn send_custom_request(client: &HttpClient) -> HttpResult<HttpResponseMessage> {
    let req = client
        .new_request(HttpMethod::Post, "/v1/items")?
        .with_header("X-Idempotency-Key", "key-001")?
        .with_content(HttpContent::text("payload"));
    client.send(req)
}
```

## get
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#get)

```rust
use dotrs::prelude::*;

fn fetch_status(client: &HttpClient) -> HttpResult<HttpStatusCode> {
    let res = client.get("/health")?;
    Ok(res.status_code())
}
```

## get_bytes
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#get_bytes)

```rust
use dotrs::prelude::*;

fn download_bytes(client: &HttpClient) -> HttpResult<Vec<u8>> {
    client.get_bytes("/assets/logo.bin")
}
```

## get_string
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#get_string)

```rust
use dotrs::prelude::*;

fn download_text(client: &HttpClient) -> HttpResult<String> {
    client.get_string("/v1/message")
}
```

## post
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#post)

```rust
use dotrs::prelude::*;

fn post_form(client: &HttpClient) -> HttpResult<HttpResponseMessage> {
    let form = HttpContent::form_url_encoded(&[("name", "dotrs"), ("mode", "sync")]);
    client.post("/v1/submit", form)
}
```

## put
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#put)

```rust
use dotrs::prelude::*;

fn put_text(client: &HttpClient) -> HttpResult<HttpResponseMessage> {
    client.put("/v1/config", HttpContent::text("enabled=true"))
}
```

## patch
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#patch)

```rust
use dotrs::prelude::*;

fn patch_text(client: &HttpClient) -> HttpResult<HttpResponseMessage> {
    client.patch("/v1/config", HttpContent::json(r#"{"enabled":false}"#))
}
```

## delete
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#delete)

```rust
use dotrs::prelude::*;

fn delete_item(client: &HttpClient) -> HttpResult<bool> {
    let res = client.delete("/v1/items/42")?;
    Ok(res.is_success_status_code())
}
```

## head
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#head)

```rust
use dotrs::prelude::*;

fn check_head_length(client: &HttpClient) -> HttpResult<Option<u64>> {
    let res = client.head("/assets/archive.tar")?;
    res.headers().content_length()
}
```

## get_json
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#get_json)

```rust
use dotrs::prelude::*;

struct ServerInfo {
    version: String,
}

impl_json_struct!(ServerInfo {
    version: "version",
});

fn fetch_server_info(client: &HttpClient) -> HttpResult<ServerInfo> {
    client.get_json("/v1/info")
}
```

## post_as_json
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#post_as_json)

```rust
use dotrs::prelude::*;

struct CreateOrder {
    sku: String,
}

impl_json_struct!(CreateOrder {
    sku: "sku",
});

fn send_order(client: &HttpClient, order: &CreateOrder) -> HttpResult<HttpStatusCode> {
    let res = client.post_as_json("/v1/orders", order)?;
    Ok(res.status_code())
}
```

## post_json
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#post_json)

```rust
use dotrs::prelude::*;

struct LoginReq {
    user: String,
}

struct LoginRes {
    token: String,
}

impl_json_struct!(LoginReq {
    user: "user",
});

impl_json_struct!(LoginRes {
    token: "token",
});

fn login(client: &HttpClient, req: &LoginReq) -> HttpResult<LoginRes> {
    client.post_json("/v1/login", req)
}
```

## put_as_json
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#put_as_json)

```rust
use dotrs::prelude::*;

struct SettingDto {
    limit: i64,
}

impl_json_struct!(SettingDto {
    limit: "limit",
});

fn update_setting(client: &HttpClient, dto: &SettingDto) -> HttpResult<HttpResponseMessage> {
    client.put_as_json("/v1/setting", dto)
}
```

## put_json
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#put_json)

```rust
use dotrs::prelude::*;

struct PutReq {
    name: String,
}

struct PutRes {
    updated: bool,
}

impl_json_struct!(PutReq {
    name: "name",
});

impl_json_struct!(PutRes {
    updated: "updated",
});

fn replace_resource(client: &HttpClient, req: &PutReq) -> HttpResult<PutRes> {
    client.put_json("/v1/resource", req)
}
```

## patch_as_json
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#patch_as_json)

```rust
use dotrs::prelude::*;

struct PatchReq {
    active: bool,
}

impl_json_struct!(PatchReq {
    active: "active",
});

fn toggle_active(client: &HttpClient, req: &PatchReq) -> HttpResult<HttpResponseMessage> {
    client.patch_as_json("/v1/resource", req)
}
```

## patch_json
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#patch_json)

```rust
use dotrs::prelude::*;

struct PatchStateReq {
    active: bool,
}

struct PatchStateRes {
    active: bool,
}

impl_json_struct!(PatchStateReq {
    active: "active",
});

impl_json_struct!(PatchStateRes {
    active: "active",
});

fn patch_state(client: &HttpClient, req: &PatchStateReq) -> HttpResult<PatchStateRes> {
    client.patch_json("/v1/state", req)
}
```

## send_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#send_async)

```rust
use dotrs::prelude::*;

async fn send_custom_async(client: &HttpClient) -> HttpResult<HttpResponseMessage> {
    let req = client
        .new_request(HttpMethod::Post, "/v1/events")?
        .with_content(HttpContent::text("started"));
    client.send_async(req).await
}
```

## send_with_token_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#send_with_token_async)

```rust
use dotrs::prelude::*;

async fn send_cancellable(
    client: &HttpClient,
    token: &CancellationToken,
) -> HttpResult<HttpResponseMessage> {
    let req = client.new_request(HttpMethod::Get, "/v1/long-poll")?;
    client.send_with_token_async(req, token).await
}
```

## get_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#get_async)

```rust
use dotrs::prelude::*;

async fn fetch_async(client: &HttpClient) -> HttpResult<HttpResponseMessage> {
    client.get_async("/v1/items").await
}
```

## get_with_token_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#get_with_token_async)

```rust
use dotrs::prelude::*;

async fn fetch_with_cancel(
    client: &HttpClient,
    token: &CancellationToken,
) -> HttpResult<HttpResponseMessage> {
    client.get_with_token_async("/v1/items", token).await
}
```

## get_bytes_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#get_bytes_async)

```rust
use dotrs::prelude::*;

async fn download_bytes_async(client: &HttpClient) -> HttpResult<Vec<u8>> {
    client.get_bytes_async("/assets/data.bin").await
}
```

## get_bytes_with_token_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#get_bytes_with_token_async)

```rust
use dotrs::prelude::*;

async fn download_bytes_cancellable(
    client: &HttpClient,
    token: &CancellationToken,
) -> HttpResult<Vec<u8>> {
    client.get_bytes_with_token_async("/assets/data.bin", token).await
}
```

## get_string_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#get_string_async)

```rust
use dotrs::prelude::*;

async fn download_text_async(client: &HttpClient) -> HttpResult<String> {
    client.get_string_async("/v1/greeting").await
}
```

## get_string_with_token_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#get_string_with_token_async)

```rust
use dotrs::prelude::*;

async fn download_text_cancellable(
    client: &HttpClient,
    token: &CancellationToken,
) -> HttpResult<String> {
    client.get_string_with_token_async("/v1/greeting", token).await
}
```

## post_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#post_async)

```rust
use dotrs::prelude::*;

async fn post_text_async(client: &HttpClient) -> HttpResult<HttpResponseMessage> {
    client.post_async("/v1/logs", HttpContent::text("log entry")).await
}
```

## post_with_token_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#post_with_token_async)

```rust
use dotrs::prelude::*;

async fn post_cancellable(
    client: &HttpClient,
    token: &CancellationToken,
) -> HttpResult<HttpResponseMessage> {
    client
        .post_with_token_async("/v1/logs", HttpContent::text("log entry"), token)
        .await
}
```

## put_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#put_async)

```rust
use dotrs::prelude::*;

async fn put_text_async(client: &HttpClient) -> HttpResult<HttpResponseMessage> {
    client.put_async("/v1/doc", HttpContent::text("body")).await
}
```

## patch_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#patch_async)

```rust
use dotrs::prelude::*;

async fn patch_text_async(client: &HttpClient) -> HttpResult<HttpResponseMessage> {
    client.patch_async("/v1/doc", HttpContent::text("delta")).await
}
```

## delete_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#delete_async)

```rust
use dotrs::prelude::*;

async fn delete_async_example(client: &HttpClient) -> HttpResult<HttpResponseMessage> {
    client.delete_async("/v1/doc/1").await
}
```

## head_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#head_async)

```rust
use dotrs::prelude::*;

async fn head_async_example(client: &HttpClient) -> HttpResult<HttpResponseMessage> {
    client.head_async("/v1/doc/1").await
}
```

## get_json_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#get_json_async)

```rust
use dotrs::prelude::*;

struct HealthDto {
    status: String,
}

impl_json_struct!(HealthDto {
    status: "status",
});

async fn fetch_health_async(client: &HttpClient) -> HttpResult<HealthDto> {
    client.get_json_async("/health").await
}
```

## post_as_json_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#post_as_json_async)

```rust
use dotrs::prelude::*;

struct EventDto {
    name: String,
}

impl_json_struct!(EventDto {
    name: "name",
});

async fn send_event_async(
    client: &HttpClient,
    ev: &EventDto,
) -> HttpResult<HttpResponseMessage> {
    client.post_as_json_async("/v1/events", ev).await
}
```

## post_json_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#post_json_async)

```rust
use dotrs::prelude::*;

struct CreateUserReq {
    name: String,
}

struct CreateUserRes {
    id: i64,
}

impl_json_struct!(CreateUserReq {
    name: "name",
});

impl_json_struct!(CreateUserRes {
    id: "id",
});

async fn create_user_async(
    client: &HttpClient,
    req: &CreateUserReq,
) -> HttpResult<CreateUserRes> {
    client.post_json_async("/v1/users", req).await
}
```

## put_as_json_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#put_as_json_async)

```rust
use dotrs::prelude::*;

struct ProfileDto {
    display_name: String,
}

impl_json_struct!(ProfileDto {
    display_name: "display_name",
});

async fn save_profile_async(
    client: &HttpClient,
    dto: &ProfileDto,
) -> HttpResult<HttpResponseMessage> {
    client.put_as_json_async("/v1/profile", dto).await
}
```

## put_json_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#put_json_async)

```rust
use dotrs::prelude::*;

struct ProfileUpdateReq {
    display_name: String,
}

struct ProfileUpdateRes {
    ok: bool,
}

impl_json_struct!(ProfileUpdateReq {
    display_name: "display_name",
});

impl_json_struct!(ProfileUpdateRes {
    ok: "ok",
});

async fn update_profile_async(
    client: &HttpClient,
    req: &ProfileUpdateReq,
) -> HttpResult<ProfileUpdateRes> {
    client.put_json_async("/v1/profile", req).await
}
```

## patch_as_json_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#patch_as_json_async)

```rust
use dotrs::prelude::*;

struct RenameReq {
    name: String,
}

impl_json_struct!(RenameReq {
    name: "name",
});

async fn rename_async(
    client: &HttpClient,
    req: &RenameReq,
) -> HttpResult<HttpResponseMessage> {
    client.patch_as_json_async("/v1/item", req).await
}
```

## patch_json_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#patch_json_async)

```rust
use dotrs::prelude::*;

struct PatchNameReq {
    name: String,
}

struct PatchNameRes {
    name: String,
}

impl_json_struct!(PatchNameReq {
    name: "name",
});

impl_json_struct!(PatchNameRes {
    name: "name",
});

async fn patch_name_async(
    client: &HttpClient,
    req: &PatchNameReq,
) -> HttpResult<PatchNameRes> {
    client.patch_json_async("/v1/item", req).await
}
```

## send_streaming
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#send_streaming)

```rust
use dotrs::prelude::*;

fn open_response_stream_sync(client: &HttpClient) -> HttpResult<Vec<u8>> {
    let req = client.new_request(HttpMethod::Get, "/v1/large-file")?;
    let mut stream = client.send_streaming(req)?;
    stream.ensure_success_status_code()?;
    let mut out = Vec::new();
    stream.read_to_end(&mut out)?;
    Ok(out)
}
```

## send_streaming_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#send_streaming_async)

```rust
use dotrs::prelude::*;

async fn open_response_stream_async(client: &HttpClient) -> HttpResult<Vec<u8>> {
    let req = client.new_request(HttpMethod::Get, "/v1/large-file")?;
    let mut stream = client.send_streaming_async(req).await?;
    stream.ensure_success_status_code()?;
    let mut out = Vec::new();
    stream.read_to_end_async(&mut out).await?;
    Ok(out)
}
```

## send_streaming_with_token_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#send_streaming_with_token_async)

```rust
use dotrs::prelude::*;

async fn open_stream_cancellable(
    client: &HttpClient,
    token: &CancellationToken,
) -> HttpResult<HttpResponseStream> {
    let req = client.new_request(HttpMethod::Get, "/v1/events")?;
    client.send_streaming_with_token_async(req, token).await
}
```

## get_stream
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#get_stream)

```rust
use dotrs::prelude::*;

fn stream_download_sync(client: &HttpClient) -> HttpResult<String> {
    let mut stream = client.get_stream("/v1/report.txt")?;
    let mut text = String::new();
    stream.read_to_string(&mut text)?;
    Ok(text)
}
```

## get_stream_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#get_stream_async)

```rust
use dotrs::prelude::*;

async fn stream_download_async(client: &HttpClient) -> HttpResult<String> {
    let mut stream = client.get_stream_async("/v1/report.txt").await?;
    let mut text = String::new();
    stream.read_to_string_async(&mut text).await?;
    Ok(text)
}
```

## get_stream_with_token_async
[仕様を見る](../../docs/System.Net.Http/HttpClient.md#get_stream_with_token_async)

```rust
use dotrs::prelude::*;

async fn stream_download_with_token(
    client: &HttpClient,
    token: &CancellationToken,
) -> HttpResult<Vec<u8>> {
    let mut stream = client
        .get_stream_with_token_async("/v1/archive.bin", token)
        .await?;
    let mut out = Vec::new();
    let mut buf = [0u8; 4096];
    loop {
        let n = stream.read_with_token_async(&mut buf, token).await?;
        if n == 0 {
            break;
        }
        if let Some(chunk) = buf.get(..n) {
            out.extend_from_slice(chunk);
        }
    }
    Ok(out)
}
```
