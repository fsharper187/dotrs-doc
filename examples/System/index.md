[サンプル集トップ](../index.md) > System ｜ [仕様リファレンスへ戻る](../../docs/System/index.md)

# System コード例一覧

`dotrs::System` 名前空間の主役型に対応する Panic-Free な実践コード例一覧です。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| Console | [Console](./Console.md) | [仕様](../../docs/System/Console.md) | 標準入出力、ANSI カラー・カーソル制御、Raw モード、キー入力、パスワード入力 |
| Environment | [Environment](./Environment.md) | [仕様](../../docs/System/Environment.md) | 環境変数、コマンドライン引数、OS/CPU 情報、稼働時間、標準ディレクトリ、変数展開 |
| Guid | [Guid](./Guid.md) | [仕様](../../docs/System/Guid.md) | UUID v4 / 単調増加 UUID v7 生成、D/N/B/P 書式出力、パース |
| Random | [Random](./Random.md) | [仕様](../../docs/System/Random.md) | Xoshiro256** 疑似乱数、シャッフル、要素選択、ランダム文字列、CSPRNG |
| Convert | [Convert](./Convert.md) | [仕様](../../docs/System/Convert.md) | Base64、URL 安全 Base64Url、Hex のエンコード・デコード |
| Decimal | [Decimal](./Decimal.md) | [仕様](../../docs/System/Decimal.md) | 厳密 10 進演算、`checked_*` / `saturating_*`、5 種の丸めモード、文字列パース |
| Math | [Math](./Math.md) | [仕様](../../docs/System/Math.md) | `f64` 定数、丸め・平方根・FMA・IEEE 754 操作・整数補助・三角/指数/対数/双曲線関数 |
| MathF | [MathF](./MathF.md) | [仕様](../../docs/System/MathF.md) | `f32` 定数、丸め・平方根・FMA・IEEE 754 操作・三角/指数/対数/双曲線関数 |
| Version | [Version](./Version.md) | [仕様](../../docs/System/Version.md) | 2〜4 要素数値バージョンの生成、順序比較、文字列パース |
| SemVer | [SemVer](./SemVer.md) | [仕様](../../docs/System/SemVer.md) | SemVer 2.0.0 パース、プレリリース優先順位、ビルドメタデータ、互換判定 |
| Uri | [Uri](./Uri.md) | [仕様](../../docs/System/Uri.md) | 絶対 URI 解析、相対参照解決、パーセント変換、`file://` パス相互変換 |
| UriBuilder | [UriBuilder](./UriBuilder.md) | [仕様](../../docs/System/UriBuilder.md) | URI 部分変更、パスセグメント追加、クエリパラメータ組み立て |
| TimeSpan | [TimeSpan](./TimeSpan.md) | [仕様](../../docs/System/TimeSpan.md) | ナノ秒精度の時間間隔演算、要素分解、コロン/単位記法パース |
| UtcDateTime | [UtcDateTime](./UtcDateTime.md) | [仕様](../../docs/System/UtcDateTime.md) | UTC 現在時刻、ISO 8601 / HTTP-date 変換、暦計算と時間加減算 |
| JstDateTime | [JstDateTime](./JstDateTime.md) | [仕様](../../docs/System/JstDateTime.md) | 日本標準時（`+09:00`）の構築、UTC 変換、ローカル時刻文字列パース |
| OffsetDateTime | [OffsetDateTime](./OffsetDateTime.md) | [仕様](../../docs/System/OffsetDateTime.md) | 任意オフセット日時、異オフセット比較、`local_utc_offset*` 関数群 |
| DateOnly | [DateOnly](./DateOnly.md) | [仕様](../../docs/System/DateOnly.md) | 暦日の構築・分解、月末クランプ加算、曜日・年内通算日、日時結合 |
| TimeOnly | [TimeOnly](./TimeOnly.md) | [仕様](../../docs/System/TimeOnly.md) | ナノ秒時刻の構築・分解、24 時間折り返し加算、経過時間算出、パース |
