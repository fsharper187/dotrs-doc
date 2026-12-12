# `dotrs-setup-wsl` 取扱説明書

`dotrs` 標準ライブラリ自身（`#![no_std]` / 外部クレート依存ゼロ）で構築された、Windows / Linux 並行イテレーション開発用の WSL 環境診断・自動構築ツールです。

Windows ホスト上の既存の WSL 環境（`docker-desktop` 等）を一切壊さず、以下の **超軽量な 2 種類の Linux 検証環境** を非対話で自動セットアップします。

| 環境名 | ベース OS / C ライブラリ | 主な検証対象・役割 |
| :--- | :--- | :--- |
| **`dotrs-debian`** | Debian slim (`glibc`) | Ubuntu / Debian / RHEL 等の標準 Linux 互換性検証、および **WSLg (Wayland) を用いた GPU GUI 動作検証** |
| **`dotrs-alpine`** | Alpine minirootfs (`musl`) | Alpine Linux / OpenWrt (x86_64) 等の軽量・組み込み Linux 互換性検証、および **GUI なし環境での CLI 必須動作ゲート** |

---

## 1. 前提条件

* **OS:** Windows 11（x86_64）および仮想化機能（WSL 2 アーキテクチャ）が利用可能であること
* **ツール:** Windows 側に Rust ツールチェーン（`cargo`, `rustc`）および Windows 標準の `wsl.exe`, `curl.exe` が存在すること
* **実行場所:** `C:\dev\dotrs`（`dotrs` リポジトリのルートディレクトリ）

---

## 2. 基本コマンド一覧

コマンドプロンプト（`cmd.exe`）または PowerShell で `C:\dev\dotrs` に移動して実行します（`.cargo/config.toml` のエイリアスにより `cargo setup-wsl` で呼び出せます）。

### ① 現在の環境を診断する（変更なし・安全確認）

PC や WSL 環境に一切変更を加えず、現在の導入状態とスモークテスト結果のみを確認します。

```cmd
cargo setup-wsl --check
```

### ② 環境を自動構築・更新する（標準セットアップ）

WSL 3.0 系への更新確認、`dotrs-debian` と `dotrs-alpine` のインポート、必須パッケージと Linux 版 Rust（Stable）の導入、専用キャッシュ領域の作成、`#![no_std]` 実機スモークテスト、`target\wsl-env.json` の出力を一括実行します（何度実行しても安全なべき等設計です）。

```cmd
cargo setup-wsl
```

### ③ `/mnt/c` のファイルアクセス高速化（`virtiofs`）も有効化する

WSL 3.0 以降の高速ファイル共有（`virtiofs=true`）を `%USERPROFILE%\.wslconfig` に自動設定したうえで構築します。

```cmd
cargo setup-wsl --enable-virtiofs
```

> **注意:** `.wslconfig` は PC 内の全 WSL 環境に適用されます。Docker Desktop のバインドマウントと併用して権限周りの問題が出る場合は、`%USERPROFILE%\.wslconfig` から `virtiofs=true` の行を削除して `wsl --shutdown` を実行してください。

### ④ 環境を真っさらに消去してゼロから再構築する

登録済みの `dotrs-debian` / `dotrs-alpine` の仮想ディスクを `wsl --unregister` で完全消去し、クリーンな状態から再構築します。

```cmd
cargo setup-wsl --reset
```

ダウンロード済みのアーカイブキャッシュ（`target\wsl-cache`）も含めて完全にゼロから取り直したい場合は `--purge-cache` を併用します。

```cmd
cargo setup-wsl --reset --purge-cache
```

### ⑤ 片方のディストリビューションだけを対象にする

```cmd
cargo setup-wsl --target debian
cargo setup-wsl --target alpine
cargo setup-wsl --check --target alpine
```

---

## 3. コマンドラインオプション仕様

| オプション | 説明 |
| :--- | :--- |
| *(引数なし)* / `--apply` | 不足項目の自動構築・更新と実機スモークテストを実行し、`target\wsl-env.json` を出力します。 |
| `--check` | 変更を一切加えず、現在の WSL・パッケージ・Rust・実機動作の診断のみを行います。 |
| `--reset` | 対象の WSL 環境（`dotrs-debian` / `dotrs-alpine`）を一度 `unregister` で完全消去してから再構築します。 |
| `--purge-cache` | `target\wsl-cache` 内の rootfs アーカイブを削除し、公式サイトから再ダウンロードします。 |
| `--target < all \| debian \| alpine >` | 操作対象の環境を絞り込みます（既定値: `all`）。 |
| `--enable-virtiofs` | `%USERPROFILE%\.wslconfig` の `[wsl2]` セクションに `virtiofs=true` を設定し、WSL を再起動します。 |
| `--update-wsl` | すでに WSL 3.0 系であっても強制的に `wsl.exe --update` を実行します。 |
| `--no-update-wsl` | WSL が 3.0 未満であっても `wsl.exe --update` をスキップして現行バージョンのまま構築します。 |
| `--help` / `-h` / `/?` | ヘルプメッセージを表示します。 |

---

## 4. 自動で行われる処理フロー（内部動作）

`cargo setup-wsl` を実行すると、内部で以下の 4 ステップが順番に実行されます。

1. **`[1/4]` Windows ホスト環境と WSL 基盤の確認**
   * ワークスペースパス、論理スレッド数、Windows 側 `rustc` バージョンの取得
   * WSL メジャーバージョンが 3 未満の場合、`wsl.exe --update` と `wsl.exe --shutdown` を実行して最新の WSL 3.0 系カーネルへ更新
   * 既存の既定 WSL 環境（`* docker-desktop` 等）を記録し、構築完了後に既定設定が勝手に変わらないよう保護
2. **`[2/4]` `dotrs-debian`（Debian slim / `glibc`）の構築と検証**
   * 公式 Debian slim rootfs（約 28MB）を `target\wsl-cache` に取得し、`%LOCALAPPDATA%\dotrs\wsl\dotrs-debian` へ WSL 2 インスタンスとしてインポート
   * 開発用ユーザー `dotrs`（UID 1000）と `/etc/wsl.conf` の構成
   * 最小ビルドパッケージ（`binutils`, `ca-certificates`, `curl`, `gcc`, `libc6-dev`, `libssl-dev`）の非対話導入
   * Linux 版 `rustup`（`minimal` プロファイル / `stable` ツールチェーン）の導入と `/usr/local/bin` シンボリックリンク作成
   * WSLg の Wayland ソケット（`/mnt/wslg/runtime-dir/wayland-0`）有無の検出
   * Linux ネイティブ領域のビルドキャッシュフォルダ（`/home/dotrs/.cache/dotrs-target`）作成と、完全 `#![no_std]` 静的 ELF バイナリの生成・システムコール実行スモークテスト
3. **`[3/4]` `dotrs-alpine`（Alpine Linux / `musl`）の構築と検証**
   * 公式 Alpine `minirootfs` 最新安定版（約 4MB）を取得し、`%LOCALAPPDATA%\dotrs\wsl\dotrs-alpine` へインポート
   * 最小ビルドパッケージ（`binutils`, `ca-certificates`, `curl`, `gcc`, `musl-dev`, `openssl-dev`）と `rustup`（`x86_64-unknown-linux-musl`）の導入
   * 専用キャッシュ領域の作成と、`musl` 環境での完全 `#![no_std]` 静的 ELF バイナリの生成・システムコール実行スモークテスト
4. **`[4/4]` 構成情報の保存**
   * テストランナー（`tests/runner`）が Linux ビルド計測・自動テストで参照するための環境定義ファイル `target\wsl-env.json` を出力

---

## 5. ファイル保存場所とアンインストール（手動削除）手順

本ツールは Microsoft Store や Windows のスタートメニューを一切汚さず、以下の場所のみを使用します。

| 種別 | パス |
| :--- | :--- |
| WSL 仮想ディスク (`ext4.vhdx`) | `%LOCALAPPDATA%\dotrs\wsl\dotrs-debian\`<br>`%LOCALAPPDATA%\dotrs\wsl\dotrs-alpine\` |
| rootfs ダウンロードキャッシュ | `C:\dev\dotrs\target\wsl-cache\` |
| テストランナー連携用構成 JSON | `C:\dev\dotrs\target\wsl-env.json` |
| Linux 内 Cargo ビルドキャッシュ | 各 WSL 環境内の `/home/dotrs/.cache/dotrs-target`（Windows 側の `target\` とは完全分離） |

### 環境のみを削除したい場合（WSL 本体は残す）

コマンドプロンプトで以下を実行すると、作成した 2 つの Linux 環境とキャッシュが完全に消去されます。

```cmd
wsl --unregister dotrs-debian
wsl --unregister dotrs-alpine
rmdir /s /q "%LOCALAPPDATA%\dotrs"
rmdir /s /q C:\dev\dotrs\target\wsl-cache
del C:\dev\dotrs\target\wsl-env.json
```

---

## 6. 正常完了の判定ポイントとトラブルシューティング

* **正常完了の目安:**
  * `[2/4]` と `[3/4]` の末尾にそれぞれ `no_std 実機検証: PASS` が表示されること
  * `[4/4]` に `構成情報出力先 : target\wsl-env.json` と完了メッセージが表示され、赤字の `error` が出ないこと
* **`wsl --update` で権限エラーになる場合:**
  * UAC（ユーザーアカウント制御）の確認ダイアログで「いいえ」を押したか、ポリシーで昇格がブロックされています。管理者として開いたコマンドプロンプトで `wsl --update` を 1 回実行してから再度 `cargo setup-wsl` を実行してください。
* **ネットワーク一時障害でダウンロードに失敗した場合:**
  * 不完全なファイル（`.part`）は自動破棄されます。通信回復後にそのまま `cargo setup-wsl` を再実行してください。