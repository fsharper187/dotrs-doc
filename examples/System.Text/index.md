[サンプル集トップ](../index.md) > System.Text ｜ [仕様リファレンスへ戻る](../../docs/System.Text/index.md)

# System.Text コード例一覧

`dotrs::System::Text` 名前空間の主役 7 機能に対応するコンパイル可能な Panic-Free コード例ページ一覧です。

| 主役型 / 機能 | コード例 | 仕様リファレンス | 主な収録内容 |
| :--- | :--- | :--- | :--- |
| `KeyValueDocument` / `KeyValueText` | [KeyValueDocument](./KeyValueDocument.md) | [仕様](../../docs/System.Text/KeyValueDocument.md) | INI / `.env` / `.properties` 解析、非破壊更新・削除、`Dictionary` 変換 |
| `glob_match*` / `path_glob_match*` | [GlobMatch](./GlobMatch.md) | [仕様](../../docs/System.Text/GlobMatch.md) | `*`・`?`・文字クラス・大文字小文字無視・`/**/` 多階層パス照合 |
| `char_width*` / `display_width*` / `truncate_by_width` | [DisplayWidth](./DisplayWidth.md) | [仕様](../../docs/System.Text/DisplayWidth.md) | `AmbiguousWidth` 切替・表示カラム計測・文字境界安全切り詰め |
| `to_halfwidth*` / `to_fullwidth*` / かな変換 | [WidthAndKanaConvert](./WidthAndKanaConvert.md) | [仕様](../../docs/System.Text/WidthAndKanaConvert.md) | `WidthTargets` 指定変換・濁点結合/分離・ひらがな⇔カタカナ変換 |
| `Encoding` / `normalize_japanese_symbols` | [Encoding](./Encoding.md) | [仕様](../../docs/System.Text/Encoding.md) | 全 13 種変換、自動判定 `detect`、7 組記号正規化、フック/マップ、固定長レコード |
| `EncodingReader<R>` | [EncodingReader](./EncodingReader.md) | [仕様](../../docs/System.Text/EncodingReader.md) | 分割チャンクからの逐次デコード、BOM 自動除去、Strict / Lossy モード |
| `EncodingWriter<W>` | [EncodingWriter](./EncodingWriter.md) | [仕様](../../docs/System.Text/EncodingWriter.md) | 分割 UTF-8 書き込み、`write_str`、シフト終了処理 `flush_shift_state` / `finish` |

## 文字コード変換補助型のコード例（`encoding` Feature）

* [`EncodingOptions`](./types/EncodingOptions.md) — BOM 除去・互換異体字受理・記号スタイル方針の設定
* [`GlyphStyle`](./types/GlyphStyle.md) — Windows-31J / JIS 標準の記号スタイル切替
* [`EncodingError` / `EncodingErrorKind`](./types/EncodingError.md) — オフセット・長さ・種別検査と `IoError` 変換
* [`DetectedEncoding`](./types/DetectedEncoding.md) — 自動推定エンコーディング・信頼度・BOM 有無の参照
* [`PadDirection`](./types/PadDirection.md) — 固定長フィールドの左右パディング方向指定
* [`FieldPad`](./types/FieldPad.md) — 半角空白・全角空白・ゼロ・カスタム 1 バイトパディング指定
* [`DecodeMap`](./types/DecodeMap.md) — ソート済み/任意順スライスからの外字・独自デコード置換マップ構築
* [`EncodeMap`](./types/EncodeMap.md) — ソート済み/任意順スライスからの外字・独自エンコード置換マップ構築
* [`EncodeSink` / `UnmappedChar` / `UnmappedBytes`](./types/EncodeSink.md) — 動的フォールバックフックでの代替文字列・生バイト出力
