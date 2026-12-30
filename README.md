# dotrs ドキュメント (`dotrs-doc`)

`dotrs`（外部クレート依存ゼロ・`#![no_std]` + `alloc`・Panic-Free・全 5 ターゲット［Windows MSVC / Linux glibc / Linux musl / `x86_64-unknown-uefi` / `x86_64-unknown-none`］対応 Rust 独自標準ライブラリ v1.4 / `1.4.0`）の公式日本語リファレンスおよびコード例集リポジトリです（全 27 名前空間・671 公開シンボル・全 764 Markdown ファイル）。

## ドキュメントの入口

* **[仕様リファレンス (`./docs/index.md`)](./docs/index.md)** — 全名前空間・公開型・定数・メソッド仕様（`.NET 11` からの仕様変更・相違点付き）
* **[コード例辞典 (`./examples/index.md`)](./examples/index.md)** — `docs/` と 1 対 1 で対応する Panic-Free な実践コード例集
* **導入・設計ガイド**
  * [はじめに（導入・Cargo Features・Prelude・マクロ）](./docs/guides/getting-started.md)
  * [設計思想と .NET 11 からの相違点](./docs/guides/design-and-differences.md)
  * [WSL マルチ Linux 検証環境セットアップ (`cargo setup-wsl`)](./docs/guides/setup-wsl.md)

## 関連リポジトリ

| リポジトリ | 役割 |
| :--- | :--- |
| **[`dotrs`](https://github.com/fsharper187/dotrs)** | 標準ライブラリ本体（全 13 クレート：`dotrs-math`, `dotrs-pal`, `dotrs-async`, `dotrs-core`, `dotrs-crypto`, `dotrs-pqc`, `dotrs-rsa`, `dotrs-toml`, `dotrs-yaml`, `dotrs-xml`, `dotrs-compression`, `dotrs-net`, `dotrs`）、テストランナーおよび 3 環境実機テストスイート（985 件 PASS・Phase 1 `<= 5.0s`） |
| **`dotrs-doc`**（本リポジトリ） | 日本語仕様リファレンス、ガイドおよび実践コード例集（全 27 名前空間・671 公開シンボル・全 764 `.md` ファイル） |
| **`dotrs-conformance`** | `.NET 11` 標準ライブラリとの動作適合性・境界値検証スイート（全 28 スイート・5,518 / 5,518 件 PASS） |
| **`dotrs-examples`** | `dotrs` を活用した実運用サンプル・アプリケーション検証群 |

## 開発体制（AI 駆動開発について）

本プロジェクトは、オーナー自身によるアーキテクチャ方針・機能取捨選択・厳格な設計規約および実機テストゲートの統制のもと、すべて以下の AI ツールを用いて構築しています。

* **要件整理・仕様策定・詳細チャンク設計：** Gemini チャット (Carbon High)
* **ソースコード生成・テスト実装・ドキュメント同期：** Antigravity (Orchestrator: Gemini 4 Carbon High) および Gemini チャット (Carbon High)

## ライセンスと派生プロジェクトの方針

* **本リポジトリ（`dotrs-doc`）および `dotrs` 本体：** ソースコードおよびドキュメントは [MIT License](./LICENSE) の下で公開しています。`dotrs` 本体における公開標準仕様や MIT 互換 OSS の参照帰属については `dotrs` リポジトリの `THIRD-PARTY-NOTICES.md` を参照してください。
* **派生プロジェクト群：** `dotrs` を基盤として別リポジトリで開発・展開する拡張ライブラリ、上位フレームワーク、アプリケーション群（サーバー・バッチ基盤、データベース接続、GUI・音声基盤、高速テキストエディタ等）については、用途に応じて独自ライセンスまたは商用デュアルライセンス（有償ライセンス契約を含む）で提供する場合があります。

## コントリビューション・権利帰属に関する方針

本プロジェクトは開発者自身の用途のために構築しているライブラリおよびドキュメントであり、サプライチェーン安全性の維持および著作権の単一性（オーナー単独での完全な権利保持、ならびに将来の商用ライセンス提供・リポジトリ権限を含む権利譲渡等の契約柔軟性）を確保するため、**外部からの Pull Request（コードおよび文書の提供）は受け付けておりません**。

包括的な商用契約や権利譲渡等に関する個別のご相談がある場合は、GitHub アカウント経由でご連絡ください。

## 免責事項・商標について

* 本プロジェクトは個人の独立した研究開発プロジェクトであり、Microsoft Corporation とは一切関係ありません（提携、承認、後援、支援等を受けたものではありません）。記載されている `.NET`、`C#`、`Windows` 等の名称は、米国 Microsoft Corporation の米国およびその他の国における登録商標または商標です。
* 本プロジェクトは Google LLC とも提携・承認等の関係にはありません。記載されている `Gemini` および関連ツール名称は Google LLC の商標です。
