+++
title = 'GitHub Trending 1週間レポート (go) - 2026/12/05'
date = 2026-12-05T02:46:35.573Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'go']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月5日 2:46:35
- Language: go
- Date range: 1週間
- 対象リポジトリ数: 18
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/go?since=weekly)

## 今回のTrendingの傾向

> Go言語のリポジトリが独占する中、AIエージェント向け基盤・ツールとネットワーク/セキュリティ系ユーティリティが強い注目を集めている。

- 一覧の全18件がGo言語のリポジトリであり、言語分布はGoに完全に偏っている。
- AI関連では、エージェント間ネットワーク基盤（google/agentmesh）、コードインテリジェンス（zzet/gortex）、Gemini API向けCLI（google-gemini/gemini-api-cli）の3件がランクインし、いずれもMCPやコーディングエージェントとの連携を意識した設計になっている。
- 期間中スター数の上位はtailscale/tailcat（1761）、avelino/awesome-go（1361）、NdoleStudio/httpsms（759）、google-gemini/gemini-api-cli（736）、zzet/gortex（706）で、ネットワーク・キュレーション・SMS・AI系が混在している。
- Grafana、Netdata、Jaegerといったオブザーバビリティ系や、Terraform、Mesheryといったインフラ管理系の定番プロジェクトも安定的にスターを獲得している。

### 主なテーマ

- **AIエージェント向け基盤・連携ツール**: google/agentmeshはエージェント向けプライベートネットワークとMCP経由のサービス公開を提供し、zzet/gortexはMCPサーバー経由でコードインテリジェンスをエージェントに供給してトークン削減を謳う。google-gemini/gemini-api-cliはCodexやClaude CodeなどのコーディングエージェントからGemini APIを呼び出すCLIで、3件ともAIエージェントとの連携を前提とした設計が共通している。（`google/agentmesh`、`zzet/gortex`、`google-gemini/gemini-api-cli`）
- **ネットワーク・セキュリティユーティリティ**: tailscale/tailcatはコントロールプレーンなしでTailscaleのデータプレーン上にP2P接続を作るnetcatライクなツールで1761スターと今期最大の伸びを記録。FiloSottile/ageはポスト量子暗号対応のシンプルなファイル暗号化ツール、NdoleStudio/httpsmsはエンドツーエンド暗号化対応のSMSゲートウェイで759スターを獲得しており、暗号化・安全な通信への関心の高さがうかがえる。（`tailscale/tailcat`、`FiloSottile/age`、`NdoleStudio/httpsms`）
- **オブザーバビリティ・インフラ管理**: grafana/grafana（338スター）、netdata/netdata（138スター）、jaegertracing/jaeger（49スター）の監視・トレーシング系と、hashicorp/terraform（171スター）、meshery/meshery（84スター）のインフラ管理系が並んでランクイン。いずれも実績のある成熟プロジェクトで、クラウドネイティブ運用の定番基盤として安定的に支持されている。（`grafana/grafana`、`netdata/netdata`、`jaegertracing/jaeger`、`hashicorp/terraform`、`meshery/meshery`）
- **Goエコシステムの基礎ツール・言語拡張**: avelino/awesome-go（1361スター）を筆頭に、HTTPルーターのgo-chi/chi、設定管理のspf13/viper、TUIフレームワークのcharmbracelet/bubbletea、組み込み/WASM向けコンパイラのtinygo-org/tinygo、図生成言語のd2lang/d2など、Go開発を支えるライブラリ・ツール群が幅広くランクインしている。（`avelino/awesome-go`、`go-chi/chi`、`spf13/viper`、`charmbracelet/bubbletea`、`tinygo-org/tinygo`、`d2lang/d2`）

### 補足的な観察

- 全18件がGo言語で構成されており、今期のトレンドはGoエコシステム内の動向を色濃く反映したものになっている。
- スター数上位のtailscale/tailcat（1761）とavelino/awesome-go（1361）はいずれもAI直接関連ではなく、ネットワークツールとキュレーションリストが実用性・参照性で支持を集めた形。
- AI関連3件（agentmesh: 327、gortex: 706、gemini-api-cli: 736）のうち2件がGoogle関連組織のリポジトリで、MCPという共通キーワードを持つ点が特徴的。
- GopeedLab/gopeed（697スター）のようなGo+Flutterのクロスプラットフォームアプリも入っており、GoがCLI/インフラだけでなくエンドユーザー向けアプリにも使われている例が見られる。

### 言語分布

| Language | Repositories |
|---|---:|
| Go | 18 |

## Repository一覧

### 1. [google/agentmesh](https://github.com/google/agentmesh)

> Agent Mesh

- Language: Go
- Stars: 1,878
- Forks: 256
- Stars in 1週間: 327
- Category: AIエージェントネットワーク基盤
- Keywords: `AIエージェント` `プライベートネットワーク` `MCP` `OpenID Connect` `サービスメッシュ` `Go`
- Summary source: README

#### README要約

- Agent MeshはAIエージェント向けのプライベートネットワークで、ノードがエージェントの隣で動作しツールやモデルの公開・発見・呼び出しと検証可能なアイデンティティを提供する。
- ノードは直接接続またはリレー経由で通信し、デフォルトでは到達不可、OpenID Connectまたはブートストラップトークンによる認証で短期間有効なクレデンシャルを発行する。
- AIエージェント開発者やサービス運用者が対象で、ローカルMCPサーバーやOpenAI互換APIを通じてメッシュ内のサービスを利用できる。
- curlでインストール後にjoinとrunコマンドで起動可能、pre-1.0で一部機能はプレビュー、Apache-2.0ライセンスでGoogle公式サポート外。

---

### 2. [zzet/gortex](https://github.com/zzet/gortex)

> High-performance code-intelligence engine for AI agents and IDE, supports 257 languages, multi repositories, based on graph, with access via CLI, MCP Server, and API. AI coding agents teammate - expose only needed information, cutting token usage up to 50x. 100% local. Discord: https://discord.gg/39MFHu3J5d

- Language: Go
- Stars: 2,806
- Forks: 286
- Stars in 1週間: 706
- Category: AI開発支援ツール
- Keywords: `コードインテリジェンス` `MCPサーバー` `ナレッジグラフ` `トークン削減` `tree-sitter` `マルチリポジトリ`
- Summary source: README

#### README要約

- AIエージェントやIDE向けの高性能コードインテリジェンスエンジンで、コードをグラフ化してCLI・MCPサーバー・Web UI経由で提供する。
- tree-sitterによる258言語の解析、複数リポジトリ横断のコールチェーンやAPIコントラクト検出、最大50倍のトークン削減を特徴とする。
- Claude CodeやCursorなど19以上のAIコーディングエージェントに対応し、必要な情報だけをエージェントに渡してコンテキスト消費を抑えたい開発者向け。
- macOS/Linux/Windows向けの単一静的バイナリとしてインストール可能で、外部依存ゼロ・100%ローカル動作、テレメトリはデフォルトでオフ。

---

### 3. [tailscale/tailcat](https://github.com/tailscale/tailcat)

> like netcat, but over Tailscale's data plane, without Tailscale's control plane

- Language: Go
- Stars: 12,007
- Forks: 570
- Stars in 1週間: 1,761
- Category: ネットワークツール
- Keywords: `Tailscale` `netcat` `WireGuard` `P2P` `NAT越え` `Go`
- Summary source: README

#### README要約

- Tailscaleのデータプレーン上で動作するnetcatライクなツールで、コントロールプレーンを使わずにピアツーピア接続を実現します。
- WireGuardによるエンドツーエンド暗号化とDERPリレーによるNAT越えを備え、CLIとGoライブラリの両方として利用可能です。
- Tailscaleアカウントやroot権限なしで、2台のマシン間で安全にデータ転送やポートフォワーディングを行いたいユーザー向けです。
- 静的バイナリ、パッケージマネージャ、ソースビルドなど多様なインストール方法があり、無料のDERPリレーまたは独自リレーが使えます。

---

### 4. [grafana/grafana](https://github.com/grafana/grafana)

> The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.

- Language: Go
- Stars: 78,457
- Forks: 15,079
- Stars in 1週間: 338
- Category: オブザーバビリティ・可視化プラットフォーム
- Keywords: `Grafana` `監視` `ダッシュボード` `メトリクス` `ログ` `アラート`
- Summary source: README

#### README要約

- Grafanaは、メトリクス、ログ、トレースを複数のデータソースから可視化するオープンソースの監視・オブザーバビリティプラットフォームです。
- 柔軟なグラフ描画、テンプレート変数による動的ダッシュボード、アラート通知、複数データソースの混在表示などの機能を備えています。
- Prometheus、Loki、Elasticsearch、InfluxDB、Postgresなど多様なデータソースを扱い、チームでダッシュボードを共有してデータ駆動な運用を行いたいユーザーに適しています。
- 公式サイトやインストールガイドから導入でき、play.grafana.orgで動作を確認可能です。ライセンスはAGPL-3.0-onlyで、一部例外があります。

---

### 5. [netdata/netdata](https://github.com/netdata/netdata)

> Full-stack observability · Metrics · Logs · Traces · Flows · Topology · Infrastructure · APM · NPM · DBM · RUM · Synthetics · Cloud · AI SRE · OpenTelemetry · SNMP · NetFlow/IPFIX/sFlow · IPMI · Redfish · 2000+ integrations

- Language: Go
- Stars: 81,780
- Forks: 6,753
- Stars in 1週間: 138
- Category: オブザーバビリティ・監視プラットフォーム
- Keywords: `フルスタック監視` `リアルタイムメトリクス` `異常検知` `分散アーキテクチャ` `OpenTelemetry` `AIトラブルシューティング`
- Summary source: README

#### README要約

- Netdataはインフラ、APM、ネットワーク、データベース、ログ、クラウドをカバーするフルスタックのオブザーバビリティプラットフォームです。
- 分散型エージェントがデータを発生場所で毎秒収集・保存・分析し、全メトリクスに機械学習による異常検知を適用します。
- SREや運用チームが根本原因分析や影響範囲の特定を行う用途を想定し、10万ノード以上へのスケールに対応します。
- エージェントはGPLv3+のオープンソースで、UIとCloudはクローズドソース（無料/有料ティアあり）である点に注意が必要です。

---

### 6. [FiloSottile/age](https://github.com/FiloSottile/age)

> A simple, modern and secure encryption tool (and Go library) with small explicit keys, no config options, and UNIX-style composability.

- Language: Go
- Stars: 24,725
- Forks: 706
- Stars in 1週間: 219
- Category: 暗号化ツール
- Keywords: `ファイル暗号化` `ポスト量子暗号` `Goライブラリ` `CLIツール` `セキュリティ` `UNIX哲学`
- Summary source: README

#### README要約

- ageはシンプルでモダン、安全なファイル暗号化ツール・フォーマット・Goライブラリです。
- 明示的な鍵、ポスト量子暗号、設定不要、UNIXスタイルの組み合わせ性を特徴としています。
- ファイルの暗号化・復号化を必要とする開発者やセキュリティ意識の高いユーザー向けです。
- Homebrewや各種パッケージマネージャー、Goからのインストールが可能で、YubiKeyなどのハードウェアトークンもプラグインでサポートされます。

---

### 7. [avelino/awesome-go](https://github.com/avelino/awesome-go)

> A curated list of awesome Go frameworks, libraries and software

- Language: Go
- Stars: 197,594
- Forks: 13,819
- Stars in 1週間: 1,361
- Category: キュレーションリスト
- Keywords: `Go` `awesome` `ライブラリ` `フレームワーク` `キュレーション` `オープンソース`
- Summary source: README

#### README要約

- Go言語のフレームワーク、ライブラリ、ソフトウェアを厳選してまとめたキュレーションリスト。
- AI、データベース、Webフレームワーク、テストなど多数のカテゴリ別に整理され、学習リソースも含む。
- Go開発者が目的に応じたライブラリやツールを探すためのリファレンスとして利用できる。
- コントリビューションガイドラインに従ってプルリクエストで貢献でき、MITライセンスで公開されている。

---

### 8. [meshery/meshery](https://github.com/meshery/meshery)

> Meshery, the cloud native manager

- Language: Go
- Stars: 12,421
- Forks: 4,387
- Stars in 1週間: 84
- Category: クラウドネイティブ管理プラットフォーム
- Keywords: `Kubernetes` `マルチクラウド` `GitOps` `プラットフォームエンジニアリング` `CNCF` `Go`
- Summary source: README

#### README要約

- Mesheryは、Kubernetesベースのインフラとアプリケーションをマルチクラウドで設計・管理できるオープンソースのクラウドネイティブマネージャーです。
- 380以上のインテグレーションを備え、複数Kubernetesクラスターの一元管理、GitOpsによる視覚的・協働的な設計、デプロイのdry-run検証、OPAベースのポリシー適用などを提供します。
- プラットフォームエンジニアリングや社内開発者プラットフォームの基盤を求めるチーム、マルチクラスター・マルチテナント環境を運用するインフラ担当者に適しています。
- ブラウザ上のCloud Native Playgroundで試用可能で、Apache 2.0ライセンスです。リポジトリは非常に大きいため、スパースクローンが推奨されています。

---

### 9. [go-chi/chi](https://github.com/go-chi/chi)

> lightweight, idiomatic and composable router for building Go HTTP services

- Language: Go
- Stars: 23,276
- Forks: 1,672
- Stars in 1週間: 101
- Category: HTTPルーター
- Keywords: `Go` `HTTPルーター` `REST API` `ミドルウェア` `軽量` `net/http互換`
- Summary source: README

#### README要約

- Go言語でHTTPサービスを構築するための、軽量で慣用的かつ合成可能なルーター。
- net/httpと100%互換で、ミドルウェア、ルートグループ、サブルーターのマウントなどモジュール化されたAPI設計をサポートする。
- 大規模なREST APIサービスを構築し、プロジェクトの成長や変化に伴う保守性を維持したい開発者に適している。
- go get -u github.com/go-chi/chi/v5 で導入でき、外部依存関係はなく、標準ライブラリとnet/httpのみで動作する。

---

### 10. [tinygo-org/tinygo](https://github.com/tinygo-org/tinygo)

> Go compiler for small places. Microcontrollers, WebAssembly (WASM/WASI), and command-line tools. Based on LLVM.

- Language: Go
- Stars: 18,181
- Forks: 1,141
- Stars in 1週間: 242
- Category: コンパイラ
- Keywords: `Go` `LLVM` `マイクロコントローラ` `WebAssembly` `WASI` `組み込み`
- Summary source: README

#### README要約

- TinyGoはマイクロコントローラ、WebAssembly（WASM/WASI）、コマンドラインツールなどの小規模環境向けのGoコンパイラです。
- Go言語ツールのライブラリとLLVMを再利用し、150以上のマイクロコントローラボードやWASM/WASIターゲット、Linux/macOS/Windows向けにコンパイルできます。
- 組み込み開発者やWebAssemblyアプリケーション開発者が対象で、小さなバイナリサイズとCGoサポートを重視した設計です。
- 公式サイトのインストール手順に従って導入し、Dockerコンテナでも実行可能です。BSD 3条項ライセンスで提供されています。

---

### 11. [google-gemini/gemini-api-cli](https://github.com/google-gemini/gemini-api-cli)

> An (experimental) CLI for the Gemini API

- Language: Go
- Stars: 4,897
- Forks: 343
- Stars in 1週間: 736
- Category: AIエージェント向けCLIツール
- Keywords: `Gemini API` `CLI` `コーディングエージェント` `Go` `マルチモーダル生成` `マネージドエージェント`
- Summary source: README

#### README要約

- CodexやClaude CodeなどのコーディングエージェントからGemini APIを利用できるようにする実験的なCLIツール。
- テキスト生成、画像・音声・動画生成、ファイル分析、文字起こし、マネージドエージェントの起動などをシェルコマンド経由で実行できる。
- シェルアクセスを持つAIエージェントや、スクリプト・CIジョブからGeminiの機能を呼び出したい開発者が対象。
- APIキーの設定が必要で、ベータ版のため破壊的変更の可能性があり、CIではバージョン固定が推奨される。プルリクエストは受け付けていない。

---

### 12. [hashicorp/terraform](https://github.com/hashicorp/terraform)

> Terraform enables you to safely and predictably create, change, and improve infrastructure. It is a source-available tool that codifies APIs into declarative configuration files that can be shared amongst team members, treated as code, edited, reviewed, and versioned.

- Language: Go
- Stars: 50,498
- Forks: 10,610
- Stars in 1週間: 171
- Category: インフラ管理
- Keywords: `Terraform` `Infrastructure as Code` `実行計画` `リソースグラフ` `変更自動化` `Go`
- Summary source: README

#### README要約

- Terraformはインフラを安全かつ効率的に構築・変更・バージョン管理するためのツールです。
- Infrastructure as Code、実行計画、リソースグラフ、変更自動化などの主要機能を備えています。
- 既存の主要サービスプロバイダーや社内カスタムソリューションを管理したい開発者・運用者向けです。
- 本リポジトリはTerraformコアのみを含み、プロバイダーはプラグインとして実装され、ライセンスはBusiness Source License 1.1です。

---

### 13. [spf13/viper](https://github.com/spf13/viper)

> Go configuration with fangs

- Language: Go
- Stars: 30,607
- Forks: 2,354
- Stars in 1週間: 60
- Category: 設定管理ライブラリ
- Keywords: `Go` `設定管理` `環境変数` `設定ファイル` `12-Factor` `Cobra`
- Summary source: README

#### README要約

- Goアプリケーション向けの完全な設定管理ソリューションで、12-Factorアプリを含むあらゆる設定ニーズに対応するライブラリ。
- 設定ファイル（JSON/TOML/YAML/INI等）、環境変数、コマンドラインフラグ、リモートKVS（Etcd/Consul等）など複数ソースから読み込み、優先順位に従ってマージする。
- デフォルト値設定、設定ファイルの動的検索、ライブ監視・再読み込み、キーのエイリアス機能を提供し、HugoやDocker Notaryなど多数のプロジェクトで採用されている。
- go get github.com/spf13/viperで導入可能。設定キーは大文字小文字を区別せず、並行読み書きには同期処理が必要。グローバルインスタンスの使用は非推奨。

---

### 14. [jaegertracing/jaeger](https://github.com/jaegertracing/jaeger)

> CNCF Jaeger, a Distributed Tracing Platform

- Language: Go
- Stars: 23,482
- Forks: 3,308
- Stars in 1週間: 49
- Category: 分散トレーシング
- Keywords: `分散トレーシング` `OpenTelemetry` `CNCF` `マイクロサービス` `可観測性` `Go`
- Summary source: README

#### README要約

- Uberが開発しCNCFに寄贈された分散トレーシングプラットフォームで、2019年10月にCNCFの7番目のトップレベルプロジェクトとして卒業しました。
- OpenTelemetry SDKからHTTPまたはgRPCでトレースを収集し、Jaeger Collectorがストレージに保存、Query ServiceとUIで可視化するアーキテクチャを採用しています。
- マイクロサービス環境での分散トレーシングを必要とする開発者やSREが対象で、Dockerによるオールインワン構成で数秒で起動可能です。
- Elasticsearch、OpenSearch、Cassandra、ClickHouseなどのストレージバックエンドをサポートし、設定の非推奨化には最低3ヶ月または2マイナーバージョンの猶予期間が設けられています。

---

### 15. [d2lang/d2](https://github.com/d2lang/d2)

> D2 is a modern diagram scripting language that turns text to diagrams.

- Language: Go
- Stars: 26,027
- Forks: 797
- Stars in 1週間: 76
- Category: 図生成言語
- Keywords: `ダイアグラム` `テキストから図` `Go` `CLI` `SVG` `ドキュメント`
- Summary source: README

#### README要約

- D2はテキストから図を生成するモダンなダイアグラムスクリプト言語です。
- シンプルな記法で図を定義し、CLIでSVGなどにレンダリングでき、GoやJavaScript/TypeScriptのライブラリとしても利用可能です。
- ドキュメントやブログ、設計資料などで図をコードとして管理したい開発者や技術ライターに適しています。
- macOS/Linuxはインストールスクリプト、WindowsはMSIで導入でき、MPL 2.0ライセンスで公開されています。

---

### 16. [charmbracelet/bubbletea](https://github.com/charmbracelet/bubbletea)

> A powerful little TUI framework 🏗

- Language: Go
- Stars: 46,040
- Forks: 1,831
- Stars in 1週間: 158
- Category: TUIフレームワーク
- Keywords: `Go` `TUI` `Elm Architecture` `ターミナル` `フレームワーク` `宣言的UI`
- Summary source: README

#### README要約

- Bubble Teaは、The Elm Architectureに基づいたGo言語製のターミナルアプリケーションフレームワークです。
- 高性能なセルベースレンダラー、宣言的ビュー、キーボード・マウス処理、クリップボード対応などの機能を備えています。
- シンプルなものから複雑なものまで、インライン・フルウィンドウ両対応のTUIアプリを構築するGo開発者に適しています。
- go get charm.land/bubbletea/v2@latestで導入でき、v1からのアップグレードガイドも用意されています。

---

### 17. [NdoleStudio/httpsms](https://github.com/NdoleStudio/httpsms)

> Send and receive SMS messages using your Android phone programmatically via a simple HTTP API with end to end encryption supported.

- Language: Go
- Stars: 7,138
- Forks: 1,253
- Stars in 1週間: 759
- Category: SMSゲートウェイ
- Keywords: `SMSゲートウェイ` `Android` `HTTP API` `エンドツーエンド暗号化` `Webhook` `セルフホスト`
- Summary source: README

#### README要約

- AndroidスマートフォンをSMSゲートウェイとして利用し、HTTP API経由でSMSの送受信を行うサービス。
- Go製APIとKotlin製Androidアプリで構成され、AES-256によるエンドツーエンド暗号化、Webhook転送、レート制限、メッセージ有効期限設定などの機能を備える。
- 仮想電話番号が取得できない国や地域で、プログラムからSMSを送受信したい開発者や、既存システムとSMSを連携させたいユーザー向け。
- セルフホストにはDockerのほかFirebase、SMTP、Cloudflare Turnstileの設定が必要で、ライセンスはAGPLv3。GoとJavaScript/TypeScriptのAPIクライアントが提供されている。

---

### 18. [GopeedLab/gopeed](https://github.com/GopeedLab/gopeed)

> A fast, modern download manager for HTTP, BitTorrent, Magnet, HlS(m3u8), FTP and ed2k. Cross-platform, built with Golang and Flutter.

- Language: Go
- Stars: 28,765
- Forks: 1,881
- Stars in 1週間: 697
- Category: ダウンロードマネージャー
- Keywords: `ダウンロード` `BitTorrent` `クロスプラットフォーム` `Golang` `Flutter` `オープンソース`
- Summary source: README

#### README要約

- Gopeedは、デスクトップ、モバイル、Web向けのモダンで高速なオープンソースダウンロードマネージャーです。
- HTTP、FTP、HLS、BitTorrent、マグネットリンク、ed2kなどの複数プロトコルをサポートし、タスク管理やブラウザ連携、JavaScript拡張機能を備えています。
- Windows、macOS、Linux、Android、iOS、Webで利用可能で、軽量なネイティブ体験を求めるユーザーや、AI統合や自動化を活用したい開発者に適しています。
- 公式サイトやGitHub Releasesからダウンロードでき、CLIはgo installでインストール可能です。ビルドにはGo 1.27.4とFlutter 3.41.6が必要です。

---
