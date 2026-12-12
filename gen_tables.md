# `dotrs-gen-tables` 取扱説明書

`dotrs` 標準ライブラリ自身（外部クレート依存ゼロ・`#![no_std]`・`#![no_main]`・`#![forbid(unsafe_code)]`・Panic-Free）で構築された、`System::Text::Encoding` 等の定数ページテーブル機械生成・検証 CLI ツールです。

外部の Python 等のスクリプト実行環境に依存せず、`dotrs` 自身の `HttpClient`（TLS 含む）・`System::IO`・`ProcessEncoding` を用いて公開標準仕様データから定数配列を生成・全件往復検証・OS ネイティブ変換突合を行います。

---

## 1. 参照する公開標準データとライセンス

| サブコマンド | 取得元データ | 提供元 / ライセンス |
| :--- | :--- | :--- |
| `jis` | `CP932.TXT` (`www.unicode.org`) | Unicode, Inc. / Unicode License v3（MIT 互換） |
| `jis` | `index-jis0208.txt` (`encoding.spec.whatwg.org`) | WHATWG Encoding Standard / CC0 |
| `jis` | `index-jis0212.txt` (`encoding.spec.whatwg.org`) | WHATWG Encoding Standard / CC0 |
| `ebcdic` | `ibm-930_P120-1999.ucm` (`unicode-org/icu`) | Unicode, Inc. / Unicode License v3（MIT 互換） |
| `ebcdic` | `ibm-939_P120-1999.ucm` (`unicode-org/icu`) | Unicode, Inc. / Unicode License v3（MIT 互換） |
| `width` | `EastAsianWidth.txt` / `UnicodeData.txt` (`www.unicode.org`) | Unicode, Inc. / Unicode License v3（MIT 互換） |

---

## 2. 基本コマンド一覧

リポジトリルート（`C:\dev\dotrs`）から `.cargo/config.toml` のエイリアス `cargo gen-tables` で実行します。

### ① 日本語 2 段定数ページテーブルを再生成・検証する

公開標準データをキャッシュ（初回のみ HTTPS 取得して保存）から読み込み、全件突合・全 65,536 候補往復検証・OS ネイティブ変換突合を行ったうえで `crates/dotrs-core/src/text/encoding/tables/{jis_dec,jis_enc_lo,jis_enc_hi}.rs` を出力します。

```cmd
cargo gen-tables jis
```

### ② 既存ファイルの無変更・整合性検査を行う（CI / 確認用）

ファイルを一切書き換えずに生成・検証を実行し、既存ソースファイルと 1 バイトの差異もないことを確認します。

```cmd
cargo gen-tables jis --check
```

### ③ キャッシュを更新して再生成する（HTTPS 再取得）

```cmd
cargo gen-tables jis --refresh
```

### ④ オフライン（ローカル指定ディレクトリ読込）で実行する

```cmd
cargo gen-tables jis --input-dir path\to\standards --check
cargo gen-tables ebcdic --input-dir path\to\standards --check
```

### ⑤ 東アジア文字表示幅定数表 (`width`) を再生成・検証する

Unicode Character Database 公式データ（`EastAsianWidth.txt` / `UnicodeData.txt`）からゼロ幅文字・全角幅（`W`/`F`）・曖昧幅（`A`）の範囲スライスを抽出・自己検証し、`crates/dotrs-core/src/text/width/tables.rs` を出力します。

```cmd
cargo gen-tables width
cargo gen-tables width --check
```

### ⑥ 日本語・EBCDIC・文字幅の全テーブルを一括生成・検証する

サブコマンドに `all` を指定するか、サブコマンドを省略すると `jis`・`ebcdic`・`width` のすべてを一括で実行します。

```cmd
cargo gen-tables ebcdic
cargo gen-tables all --check
cargo gen-tables --check
```

WSL2（`dotrs-debian` / `dotrs-alpine`）上でキャッシュ共有して検査する例：

```sh
CARGO_TARGET_DIR=/home/dotrs/.cache/dotrs-target cargo gen-tables jis --input-dir /mnt/c/dev/dotrs/target/gen-tables-cache --check
CARGO_TARGET_DIR=/home/dotrs/.cache/dotrs-target cargo gen-tables ebcdic --input-dir /mnt/c/dev/dotrs/target/gen-tables-cache --check
CARGO_TARGET_DIR=/home/dotrs/.cache/dotrs-target cargo gen-tables width --input-dir /mnt/c/dev/dotrs/target/gen-tables-cache --check
```

---

## 3. コマンドラインオプション仕様

| オプション | 説明 |
| :--- | :--- |
| `--check` / `--check-only` | ファイルを書き換えずに既存テーブルファイルとの 1 バイト単位の一致を検証します。 |
| `--refresh` / `--refresh-cache` / `--purge-cache` | ローカルキャッシュを無視して公開標準データを HTTPS で再取得します。 |
| `--input-dir <DIR>` | HTTPS 通信を行わず、指定ディレクトリ内の標準データファイルを読み込みます。 |
| `--output-dir <DIR>` | 生成先の出力ディレクトリを上書き指定します（既定: `jis`/`ebcdic` は `crates/dotrs-core/src/text/encoding/tables`、`width` は `crates/dotrs-core/src/text/width`）。 |
| `--no-os-check` | OS ネイティブ変換（`ProcessEncoding::SHIFT_JIS`、Windows NLS `50930`/`50939`、Linux `iconv` `IBM930`/`IBM939`）との突合検証をスキップします。 |
| `-h` / `--help` | コマンドの使い方とオプション一覧を表示します。 |

---

## 4. キャッシュ保存先とビルド分離方針

* **キャッシュディレクトリ:** 環境変数 `CARGO_TARGET_DIR` が設定されている場合は `$CARGO_TARGET_DIR/gen-tables-cache`、未設定の場合は `<workspace_root>/target/gen-tables-cache` に保存します（リポジトリの Git 管理対象外）。
* **ビルド計測からの分離:** `tools/gen-tables` はルート `Cargo.toml` の `members` のみに含まれ、`default-members` には含まれていません。また依存 feature から `encoding` を除外しているため、`tables/*.rs` との循環依存がなく、`cargo test-all` の Phase 1（5.0 秒ゲート）やライブラリサイズに影響しません。
