[サンプル集トップ](../index.md) > System.Net.ServerSentEvents ｜ [仕様リファレンスへ戻る](../../docs/System.Net.ServerSentEvents/index.md)

# System.Net.ServerSentEvents コード例一覧

`dotrs::System::Net::ServerSentEvents` 名前空間の主役型に対応するコンパイル可能な Panic-Free コード例ページ一覧です（`feature = "net"` が必要です）。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `SseReader` | [SseReader](./SseReader.md) | [仕様](../../docs/System.Net.ServerSentEvents/SseReader.md) | 同期／非同期ストリームからのイベント逐次読み出し、`HttpResponseStream` と `CancellationToken` によるキャンセル中断、`SseOptions` 上限指定 |
| `SseParser` | [SseParser](./SseParser.md) | [仕様](../../docs/System.Net.ServerSentEvents/SseParser.md) | チャンク分割されたバイト列の増分解析、`finish` による EOF 処理、`pop_event`、再接続状態（`last_event_id` / `reconnection_time`）の参照 |
