# dotrs ドキュメント (`dotrs-doc`)

`dotrs`（外部クレート依存ゼロ・`#![no_std]` + `alloc` で構築する高速ビルド Rust 独自標準ライブラリ）の設計資料・開発ガイド・ツール取扱説明書を管理するリポジトリです。

## 関連ディレクトリ構成（`C:\dev`）

| フォルダパス | 役割 |
| :--- | :--- |
| `C:\dev\dotrs` | 標準ライブラリ本体・テストランナー・開発ツールのソースコード |
| `C:\dev\dotrs-doc` | 人間向けの取扱説明書・アーキテクチャ解説・運用手順書（本リポジトリ） |
| `C:\dev\dotrs-spec` | AI エージェント（Antigravity）駆動開発用の絶対規約・チャンク別実装仕様書 |

## 対応プラットフォームと設計原則

`dotrs` は以下の **全 3 環境** において、単一ソース・警告ゼロ（`-D warnings`）・各ターゲットのライブラリ本体デバッグビルド 5.0 秒以内（Phase 1）および `[profile.release]` による極小リリースバイナリ生成・`#![no_std]` 実機動作を保証します。

| 環境 | ターゲットトリプル | 構成・特徴 |
| :--- | :--- | :--- |
| **Windows** | `x86_64-pc-windows-msvc` | Win32 API / Winsock2 / SChannel + `rust-lld.exe` |
| **Linux (`glibc`)** | `x86_64-unknown-linux-gnu` (WSL2 `dotrs-debian`) | Linux libc (`statx` / `futex` / `pidfd` / `inotify` / `getaddrinfo`) + OpenSSL 3.x |
| **Linux (`musl`)** | `x86_64-unknown-linux-musl` (WSL2 `dotrs-alpine`) | 軽量 `musl` 環境 + OpenSSL 3.x（`-C target-feature=-crt-static`） |

* **外部クレート依存ゼロ:** `core` と `alloc` のみで動作します（ホスト側テスト起動ハーネス `tests/runner` のみ `std` を使用）。
* **OS 依存処理と `unsafe` の完全隔離:** OS API・システムコール・FFI 呼び出しはすべて下位層 `dotrs-pal` に閉じ込め、上位 5 クレート（`dotrs-async`, `dotrs-core`, `dotrs-crypto`, `dotrs-net`, `dotrs`）および `tests/suite` では `#![forbid(unsafe_code)]` と OS 条件分岐ゼロを徹底しています。
* **Cargo `features` 分離と `cdylib` 不要リンク排除:** `default-features = false` を用いることで、`cdylib`（`.dll` / `.so`）や非通信 CLI バイナリから `#[global_allocator]`・C ABI スタブおよび通信系ネイティブライブラリ（`ws2_32` / `secur32` / `crypt32` / `libssl` / `libcrypto`）や暗号クレート（`dotrs-crypto`）の混入を完全に排除できます。

## 3 環境一括ビルド計測・実機テスト (`cargo test-all`)

初回のみ Windows 側から WSL2 検証環境（`dotrs-debian` および `dotrs-alpine`）を構築したうえで、`cargo test-all` を実行します。

```cmd
cargo setup-wsl
cargo test-all
```

* **Windows 側からの実行 (`cargo test-all`):**
  1. **Stage 1 (`Windows MSVC`):** Phase 1（全 6 ライブラリ `.rlib` 一括ビルド上限 5.0 秒）と Phase 2（`dotrs-test-suite` バイナリ別枠計測・参考上限 10.0 秒）を分離計測したうえで、実機バイナリの引数・環境変数・標準入出力パイプ・暗号・ネットワーク・TLS・HTTP・JSON・プロセス制御テストを実行します。
  2. **Stage 2 (`dotrs-debian` / `glibc`) および Stage 3 (`dotrs-alpine` / `musl`):** `target/wsl-env.json`（未生成時は既定値）を参照し、WSL ウォームアップ後に Linux ネイティブキャッシュ（`CARGO_TARGET_DIR=/home/dotrs/.cache/dotrs-target`）を用いて同じ 2 段階ビルド計測（Phase 1 ライブラリ各 5.0 秒以内 / Phase 2 スイート別枠）と実機検証を一括実行します。
* **WSL Linux シェル内からの直接実行:**
  `dotrs-debian` または `dotrs-alpine` のシェル内からも同様に自環境のビルド計測と実機テストを実行できます。

  ```sh
  CARGO_TARGET_DIR=/home/dotrs/.cache/dotrs-target cargo test-all
  ```

## ドキュメント目次

* [`dotrs_doc.md`](dotrs_doc.md) — `dotrs` 標準ライブラリ全体概要・クレート階層・クロスプラットフォーム利用ガイド
* [`setup_wsl.md`](setup_wsl.md) — `dotrs-setup-wsl`（WSL 軽量マルチ Linux 環境 `dotrs-debian` / `dotrs-alpine` 診断・自動構築ツール）取扱説明書
* [`gen_tables.md`](gen_tables.md) — `dotrs-gen-tables`（`dotrs` 製・定数ページテーブル機械生成・検証 CLI ツール）取扱説明書
