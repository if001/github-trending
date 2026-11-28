+++
title = 'GitHub Trending 1週間レポート (rust) - 2026/11/28'
date = 2026-11-28T03:06:44.915Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'rust']
+++

# GitHub Trending レポート

- 取得日時: 2026年11月28日 3:06:44
- Language: rust
- Date range: 1週間
- 対象リポジトリ数: 7
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/rust?since=weekly)

## 今回のTrendingの傾向

> Rust製の実用的なツールがトレンドを席巻し、AIエージェント向けインフラと軽量ネイティブクライアントの2極で注目が集まっている

- 全7リポジトリがRustで開発されており、システムプログラミング言語としてのRustの実用性が多様な領域で証明されている
- AIエージェント関連のインフラストラクチャ（ブラウザ自動化、コラボレーション、グラフDB）が上位を占め、エージェントエコシステムの基盤整備が進んでいる
- WhatsAppやDiscordの非公式ネイティブクライアントが複数ランクインし、Webベースアプリに対する軽量・高速な代替手段への需要が顕在化している
- セキュリティ監査やオブジェクトストレージなど、実務で即戦力となるツールが高い評価を得ている

### 主なテーマ

- **AIエージェント基盤**: AIエージェントが実用的なタスクを実行するためのインフラストラクチャが注目されている。vercel-labs/agent-browserはブラウザ操作をCLI化し、block/buzzは人間とエージェントの協働プラットフォームを提供、ModernRelay/omnigraphはエージェント間で共有する知識グラフの永続化を実現する。いずれもエージェントの自律性と協調性を高める基盤技術である。（`vercel-labs/agent-browser`、`block/buzz`、`ModernRelay/omnigraph`）
- **軽量ネイティブクライアント**: Webベースの公式クライアントに代わる、Rust製の軽量・高速なネイティブアプリケーションが求められている。crmne/zapfastはWhatsApp、ViceVerse-cz/SereinはDiscordの非公式クライアントで、いずれもeguiを採用し、ブラウザエンジンを使わず低リソースで動作する点が共通している。（`crmne/zapfast`、`ViceVerse-cz/Serein`）
- **セキュリティとストレージ**: 実務で即戦力となるインフラツールが評価されている。martin-olivier/airgorahはWiFiセキュリティ監査をGUIで行えるツールで、rustfs/rustfsはS3互換の高性能オブジェクトストレージを提供する。いずれも特定の専門領域で実用性が高く、本番環境での利用を想定した設計になっている。（`martin-olivier/airgorah`、`rustfs/rustfs`）

### 補足的な観察

- 言語分布はRustが100%を占め、システムレベルのパフォーマンスと安全性が求められる領域での採用が定着している
- スター獲得数はvercel-labs/agent-browserが1300で突出しており、AIエージェント関連への関心の高さが数値に表れている
- 非公式クライアント（zapfast、Serein）は利用規約違反のリスクを明示しつつも、軽量性への需要から支持を集めている
- オブジェクトストレージ関連が2件（omnigraph、rustfs）ランクインし、AIワークロード増加に伴うデータ基盤への投資が活発化している

### 言語分布

| Language | Repositories |
|---|---:|
| Rust | 7 |

## Repository一覧

### 1. [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)

> Browser automation CLI for AI agents

- Language: Rust
- Stars: 54,351
- Forks: 3,792
- Stars in 1週間: 1,300
- Category: ブラウザ自動化CLI
- Keywords: `AIエージェント` `ブラウザ自動化` `Rust` `CLI` `アクセシビリティツリー` `Chrome DevTools Protocol`
- Summary source: README

#### README要約

- AIエージェントがブラウザをコマンド単位で操作できるRust製CLIツール
- snapshotでページをアクセシビリティツリー形式のテキストとして取得し、各要素に@e1のような参照を付与してクリックや入力などの操作を実行
- AIエージェントやLLMベースの自動化ワークフローでのブラウザ操作を想定しており、MCPサーバーとしても動作可能
- npm、Homebrew、npxでインストール可能で、初回はagent-browser installでChrome for Testingをダウンロードする必要がある

---

### 2. [block/buzz](https://github.com/block/buzz)

> A hive mind communication platform

- Language: Rust
- Stars: 37,810
- Forks: 4,969
- Stars in 1週間: 190
- Category: コラボレーションプラットフォーム
- Keywords: `Nostr` `AIエージェント` `セルフホスト` `Rust` `ワークスペース` `イベントログ`
- Summary source: README

#### README要約

- Buzzは人間とAIエージェントが同じルームで協働する、セルフホスト可能なワークスペースです。
- Nostrリレー上に構築され、メッセージ・ワークフロー・レビュー・gitイベントを署名付きイベントとして一元管理します。
- エージェントがリポジトリ操作・パッチ送信・コードレビュー・ワークフロー実行などを人間と同等の権限で行えます。
- DockerとHermit（またはRust 1.88+等）が必要で、ローカル開発用と本番用のCompose設定が用意されています。

---

### 3. [ModernRelay/omnigraph](https://github.com/ModernRelay/omnigraph)

> Object-storage native graph database with branching and typed ontology

- Language: Rust
- Stars: 3,326
- Forks: 344
- Stars in 1週間: 191
- Category: グラフデータベース
- Keywords: `グラフデータベース` `オブジェクトストレージ` `ブランチング` `型付きオントロジー` `マルチモーダル検索` `AIエージェント`
- Summary source: README

#### README要約

- オブジェクトストレージネイティブなグラフデータベースで、ブランチ機能と型付きオントロジーを備え、長時間稼働するAIエージェントが共有する型付きワールドモデルの永続化を目的とする。
- グラフ探索・ベクトルANN・全文検索をRRFで統合した検索、Git風のブランチ/三方マージ/タイムトラベル、cluster.yamlによるTerraform風の宣言的構成、Cedarポリシーによるサーバーサイド強制を提供する。
- 複数エージェントが共有する企業知識グラフ、エージェントメモリ、コンテキストグラフ、開発グラフ、R&D/MLデータ層などの構築を想定したユーザー向け。
- Rust製でMITライセンス。インストールスクリプトまたはHomebrewで導入でき、ローカルディスクやS3互換ストレージ上にオープンなLance形式でデータを保存する。

---

### 4. [martin-olivier/airgorah](https://github.com/martin-olivier/airgorah)

> A WiFi security auditing software

- Language: Rust
- Stars: 7,116
- Forks: 1,135
- Stars in 1週間: 396
- Category: セキュリティ監査ツール
- Keywords: `WiFi` `セキュリティ監査` `Rust` `GTK4` `パケットキャプチャ` `ペネトレーションテスト`
- Summary source: README

#### README要約

- AirgorahはWiFiセキュリティ監査ソフトウェアで、近隣のWiFiトラフィックをキャプチャし、アクセスポイントに接続されたクライアントを発見します。
- deauthentication攻撃の実行、ハンドシェイクとPMKIDのキャプチャ、アクセスポイントのパスワードクラックが可能です。
- Rustで書かれており、グラフィカル部分にはGTK4を使用しています。
- Linux専用で、モニターモードとパケットインジェクションをサポートする無線ネットワークカードが必要です。所有者のネットワークでのみ使用が許可されています。

---

### 5. [crmne/zapfast](https://github.com/crmne/zapfast)

> ZapFast: a fast, native WhatsApp client in Rust and egui

- Language: Rust
- Stars: 5,207
- Forks: 542
- Stars in 1週間: 396
- Category: デスクトップアプリ
- Keywords: `WhatsApp` `Rust` `egui` `ネイティブクライアント` `軽量` `マルチプラットフォーム`
- Summary source: README

#### README要約

- Rustとeguiで書かれた軽量なネイティブWhatsAppクライアントで、Linux・macOS・Windowsに対応する。
- whatsapp-rust経由でスマホと連携し、メッセージ送受信、メディア再生、複数アカウント管理、暗号化されたローカル履歴保存などの機能を提供する。
- ブラウザエンジンを使わず高速起動と低メモリ消費を実現しており、WhatsAppをデスクトップで快適に使いたいユーザー向け。
- HomebrewやAURなどからインストール可能だが、非公式クライアントのためWhatsAppの利用規約違反となりアカウント停止のリスクがある。

---

### 6. [rustfs/rustfs](https://github.com/rustfs/rustfs)

> RustFS is an open-source, S3-compatible high-performance object storage system supporting migration and coexistence with other S3-compatible platforms such as MinIO and Ceph.

- Language: Rust
- Stars: 36,594
- Forks: 1,695
- Stars in 1週間: 275
- Category: オブジェクトストレージ
- Keywords: `Rust` `S3互換` `分散ストレージ` `データレイク` `AIワークロード` `Apache 2.0`
- Summary source: README

#### README要約

- RustFSはRustで構築された高性能な分散オブジェクトストレージシステムです。
- S3 API互換性を備え、データレイク、AI、ビッグデータワークロードに最適化されています。
- MinIOやCephなどのS3互換プラットフォームからの移行や共存をサポートします。
- Apache 2.0ライセンスで提供され、商用利用やコミュニティ貢献が可能です。

---

### 7. [ViceVerse-cz/Serein](https://github.com/ViceVerse-cz/Serein)

> Tiny, Performant & 100% Native client for Discord made in Rust

- Language: Rust
- Stars: 1,872
- Forks: 203
- Stars in 1週間: 280
- Category: Discordクライアント
- Keywords: `Rust` `Discord` `egui` `wgpu` `ネイティブクライアント` `非公式`
- Summary source: README

#### README要約

- Rust製の軽量ネイティブDiscordデスクトップクライアントで、eguiとwgpuを採用している。
- macOS・Linux・Windows向けにFlatpak、パッケージリポジトリ、インストーラ、AppImageなど多様な配布形式を提供する。
- 既存アカウントでDiscordのゲートウェイとREST APIに接続し、テレメトリなし・OS認証情報ストア利用などプライバシー重視の設計。
- 非公式クライアントのためDiscordの利用規約違反・アカウント停止リスクがあり、使用前に互換性と認証ドキュメントの確認が必要。

---
