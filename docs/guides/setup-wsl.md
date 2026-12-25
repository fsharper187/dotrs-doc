[仕様トップ](../index.md) > ガイド > WSL マルチ Linux 検証環境セットアップ

# WSL マルチ Linux 検証環境セットアップ (`cargo setup-wsl`)

`dotrs-setup-wsl` は、`dotrs` 標準ライブラリ自身（`#![no_std]` / `#![no_main]` / `#![forbid(unsafe_code)]` / 外部クレート依存ゼロ）で構築された、Windows / Linux 並行イテレーション開発用の WSL 環境診断・自動構築ツールです。

Windows ホスト上の既存の WSL 環境（`docker-desktop` 等）を一切壊さず、以下の **超軽量な 2 種類の Linux 検証環境** を非対話で自動セットアップします。

| 環境名 | ベース OS / C ライブラリ | 主な検証対象・役割 |
| :--- | :--- | :--- |
| **`dotrs-debian`** | Debian slim (`glibc`) | 標準 Linux (`x86_64-unknown-linux-gnu`) 互換性検証、OpenSSL 3.x 連携、WSLg (Wayland) 検出 |
| **`dotrs-alpine`** | Alpine minirootfs (`musl`) | 軽量・組み込み Linux (`x86_64-unknown-linux-musl`) 互換性検証（`-C target-feature=-crt-static`） |

---

## 1. 前提条件

* **OS:** Windows 11（x86_64）および仮想化機能（WSL 2 アーキテクチャ）が利用可能であること
* **ツール:** Windows 側に Rust ツールチェーン（`cargo`, `rustc`）および Windows 標準の `wsl.exe`, `curl.exe` が存在すること
* **実行場所:** `dotrs` リポジトリのルートディレクトリ（`<dotrs-root>`）

---

## 2. 基本コマンド一覧

`<dotrs-root>` に移動し、`.cargo/config.toml` に定義されたエイリアス `cargo setup-wsl` で実行します。

### 現在の環境を診断する（変更なし・安全確認）

PC や WSL 環境に一切変更を加えず、現在の導入状態とスモークテスト結果のみを確認します。

```cmd
cargo setup-wsl --check
```

### 環境を自動構築・更新する（標準セットアップ）

WSL 3.0 系への更新確認、`dotrs-debian` と `dotrs-alpine` のインポート、必須パッケージと Linux 版 Rust（Stable）の導入、専用キャッシュ領域の作成、`#![no_std]` 実機スモークテスト、`target\wsl-env.json` の出力を一括実行します（何度実行しても安全なべき等設計です）。

```cmd
cargo setup-wsl
```

### `/mnt/c` のファイルアクセス高速化（`virtiofs`）も有効化する

WSL 3.0 以降の高速ファイル共有（`virtiofs=true`）を `%USERPROFILE%\.wslconfig` に自動設定したうえで構築します。

```cmd
cargo setup-wsl --enable-virtiofs
```

> [!WARNING]
> `.wslconfig` は PC 内の全 WSL 環境に適用されます。Docker Desktop 等のバインドマウントと併用して権限周りの問題が出る場合は、`%USERPROFILE%\.wslconfig` から `virtiofs=true` の行を削除して `wsl --shutdown` を実行してください。

### 環境を消去してゼロから再構築する

登録済みの `dotrs-debian` / `dotrs-alpine` の仮想ディスクを `wsl --unregister` で完全消去し、クリーンな状態から再構築します。ダウンロード済みアーカイブキャッシュ（`target\wsl-cache`）も同時に消去する場合は `--purge-cache` を併用します。

```cmd
cargo setup-wsl --reset
cargo setup-wsl --reset --purge-cache
```

### 片方のディストリビューションだけを対象にする

```cmd
cargo setup-wsl --target debian
cargo setup-wsl --target alpine
cargo setup-wsl --check --target=alpine
```

---

## 3. コマンドラインオプション仕様

| オプション | 説明 |
| :--- | :--- |
| *(引数なし)* / `--apply` | 不足項目の自動構築・更新と実機スモークテストを実行し、`target\wsl-env.json` を出力します。 |
| `--check` | 変更を一切加えず、現在の WSL・パッケージ・Rust・実機動作の診断のみを行います（変更系オプションと併用不可）。 |
| `--reset` | 対象の WSL 環境（`dotrs-debian` / `dotrs-alpine`）を一度 `unregister` で完全消去してから再構築します。 |
| `--purge-cache` | `target\wsl-cache` 内の rootfs アーカイブを削除し、公式サイトから再ダウンロードします。 |
| `--target <all\|debian\|alpine>` / `--target=...` | 操作対象の環境を絞り込みます（既定値: `all`、`dotrs-debian` / `dotrs-alpine` 指定も可）。 |
| `--enable-virtiofs` | `%USERPROFILE%\.wslconfig` の `[wsl2]` セクションに `virtiofs=true` を設定し、WSL を再起動します。 |
| `--update-wsl` | すでに WSL 3.0 系であっても強制的に `wsl.exe --update` を実行します。 |
| `--no-update-wsl` | WSL が 3.0 未満であっても `wsl.exe --update` をスキップして現行バージョンのまま構築します。 |
| `--help` / `-h` / `/?` | ヘルプメッセージを表示します。 |

---

## 4. 内部処理フローとファイル保存場所

`cargo setup-wsl` は内部で以下の 4 ステップを順に実行します。

1. **`[1/4]` Windows ホスト環境と WSL 基盤の確認:** ワークスペースパス、論理スレッド数、Windows 側 `rustc` バージョンの取得、必要に応じた WSL 3.0 更新、既存の既定 WSL 環境の保護。
2. **`[2/4]` `dotrs-debian`（Debian slim / `glibc`）の構築と検証:** 公式 Debian slim rootfs の取得・インポート、`dotrs` ユーザーと `/etc/wsl.conf` 構成、最小ビルドパッケージ（`binutils`, `ca-certificates`, `curl`, `gcc`, `libc6-dev`, `libssl-dev`）と `rustup` の導入、Linux ネイティブキャッシュ `/home/dotrs/.cache/dotrs-target` 作成、完全 `#![no_std]` スモークテスト。
3. **`[3/4]` `dotrs-alpine`（Alpine Linux / `musl`）の構築と検証:** 公式 Alpine minirootfs の取得・インポート、最小ビルドパッケージ（`binutils`, `ca-certificates`, `curl`, `gcc`, `musl-dev`, `openssl-dev`）と `rustup`（`x86_64-unknown-linux-musl`）の導入、完全 `#![no_std]` スモークテスト。
4. **`[4/4]` 構成情報の保存:** テストランナー（`tests/runner`）が参照する `target\wsl-env.json` を出力。

| 種別 | 保存先パス |
| :--- | :--- |
| WSL 仮想ディスク (`ext4.vhdx`) | `%LOCALAPPDATA%\dotrs\wsl\dotrs-debian\` および `%LOCALAPPDATA%\dotrs\wsl\dotrs-alpine\` |
| rootfs ダウンロードキャッシュ | `<dotrs-root>\target\wsl-cache\` |
| テストランナー連携用構成 JSON | `<dotrs-root>\target\wsl-env.json` |
| Linux 内 Cargo ビルドキャッシュ | 各 WSL 環境内の `/home/dotrs/.cache/dotrs-target` |

---

## 5. 3 環境一括ビルド計測・テスト実行 (`cargo test-all`)

WSL 環境の構築後は、`<dotrs-root>` で `cargo test-all` を実行することで **Windows MSVC / `dotrs-debian` (`glibc`) / `dotrs-alpine` (`musl`) の全 3 環境** に対し、以下の 2 段階ビルド計測と `#![no_std]` 実機テストスイートを一括実行できます。

```cmd
cargo test-all
```

* **Phase 1（ライブラリ本体 `.rlib` ビルド — 厳格ゲート `<= 5.0 秒`）：** 全 13 ライブラリクレート（`dotrs-math`, `dotrs-pal`, `dotrs-async`, `dotrs-core`, `dotrs-crypto`, `dotrs-pqc`, `dotrs-rsa`, `dotrs-toml`, `dotrs-yaml`, `dotrs-xml`, `dotrs-compression`, `dotrs-net`, `dotrs`）のビルド時間を厳格判定します（通常開発イテレーション基準）。
* **Phase 2（テストスイートバイナリビルド — 別枠計測・参考上限 `10.0 秒`）：** Phase 1 と同一の Feature 集合のまま `dotrs-test-suite` のビルド時間を別枠計測し、全テスト項目を実行します。
* **非リンク機械監査（Native Link Audit）：** `minimal` および `offline` の `cdylib` 成果物を全 3 環境で検査し、通信・TLS ライブラリ（`ws2_32.dll`, `secur32.dll`, `crypt32.dll`, `ncrypt.dll`, `libssl`, `libcrypto`）が 0 件であることを自動検証します。

WSL Linux シェル内から直接自環境のみをテストする場合は、Linux ネイティブキャッシュを指定して実行します。

```sh
CARGO_TARGET_DIR=/home/dotrs/.cache/dotrs-target cargo test-all
```

---

## 6. 手動削除（アンインストール）とトラブルシューティング

### 作成した WSL 環境とキャッシュの削除手順

```cmd
wsl --unregister dotrs-debian
wsl --unregister dotrs-alpine
rmdir /s /q "%LOCALAPPDATA%\dotrs"
rmdir /s /q target\wsl-cache
del target\wsl-env.json
```

### トラブルシューティング

* **`wsl --update` で権限エラーになる場合：** UAC（ユーザーアカウント制御）の確認ダイアログで拒否されたか、ポリシーで昇格がブロックされています。管理者として開いたコマンドプロンプトで `wsl --update` を 1 回実行してから再度 `cargo setup-wsl` を実行してください。
* **ネットワーク一時障害でダウンロードに失敗した場合：** 不完全な `.part` ファイルは自動破棄されます。通信回復後にそのまま `cargo setup-wsl` を再実行してください。
