+++
title = 'GitHub Trending 1週間レポート (go) - 2026/12/19'
date = 2026-12-19T00:07:38.657Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'go']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月19日 0:07:38
- Language: go
- Date range: 1週間
- 対象リポジトリ数: 22
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/go?since=weekly)

## 今回のTrendingの傾向

> Go言語製のインフラ・セキュリティ・AIツールがトレンドを席巻し、特に自律型AIペネトレーションテスト「ARTEX」が圧倒的な注目を集めている

- 全22リポジトリ中20件がGo言語製で、Goエコシステムの圧倒的な優位が顕著
- BaaRai/ARTEXが8,242スターで他を大きく引き離し、AI駆動のセキュリティテスト自動化への関心の高さを示している
- AIエージェント関連ツール（ルーター、オーケストレーション、メモリ、コーディング支援）が多数ランクインし、エージェント基盤の整備が進んでいる
- セルフホスト可能なオープンソースツール（カスタマーサポート、認証、VPN、ワークフロー）が複数登場し、セルフホスト志向が強い
- ネットワーク・セキュリティ分野（VPN、スキャナ、OSINT、認証）が計6件と厚みのある分布を見せている

### 主なテーマ

- **AIエージェント基盤・オーケストレーション**: AIエージェントの実行・管理・連携を支える基盤ツールが複数ランクイン。GoogleCloudPlatform/scionはマルチエージェントオーケストレーション、superplanehq/superplaneはコーディングエージェント向けワークフロー自動化、vshulcz/deja-vuはエージェント間のローカルメモリ検索を提供し、エージェント運用の各レイヤーがカバーされている。（`GoogleCloudPlatform/scion`、`superplanehq/superplane`、`vshulcz/deja-vu`、`charmbracelet/crush`）
- **AIモデルルーティング・コスト最適化**: LLMの利用コスト削減とモデル選択の最適化を目的としたルーティング層のツールが3件登場。weave-os/routerはHMM分類で50ms未満のルーティングを実現し、vllm-project/semantic-routerはポリシーベースのモデル選択、Wei-Shaw/sub2apiはサブスクリプション共有によるコスト分散を提供しており、AIインフラのコスト効率化が強く求められている。（`weave-os/router`、`vllm-project/semantic-router`、`Wei-Shaw/sub2api`、`mostlygeek/llama-swap`）
- **セキュリティ・認証・ネットワーク**: セキュリティ関連ツールが6件と最多カテゴリを形成。BaaRai/ARTEXのAIペネトレーションテストが8,242スターで圧倒的1位を獲得し、aquasecurity/trivyの脆弱性スキャン、pocket-id/pocket-idのパスキー認証、tailscale/tailscaleとnetbirdio/netbirdのWireGuardベースVPN、sundowndev/phoneinfogaのOSINTと、攻撃・防御・認証・通信の各領域が網羅されている。（`BaaRai/ARTEX`、`aquasecurity/trivy`、`pocket-id/pocket-id`、`tailscale/tailscale`、`netbirdio/netbird`、`sundowndev/phoneinfoga`）
- **セルフホスト型SaaS代替**: 既存の商用SaaSのオープンソース代替としてセルフホスト可能なツールが複数登場。abhinavxd/libredeskはIntercom/Zendeskの代替として1,930スターを獲得し、HelixDB/helix-foundryはナレッジグラフ構築、aldinokemal/go-whatsapp-web-multideviceはWhatsApp APIを提供しており、データ主権とコスト削減を求めるニーズが反映されている。（`abhinavxd/libredesk`、`HelixDB/helix-foundry`、`aldinokemal/go-whatsapp-web-multidevice`）
- **Kubernetes・クラウドネイティブ基盤**: Kubernetes環境の運用を支えるインフラツールが着実にランクイン。siderolabs/talosはKubernetes専用のimmutable OS、kgateway-dev/kgatewayはEnvoyベースのAPIゲートウェイ、grafana/alloyはOpenTelemetry Collectorディストリビューション、gofiber/fiberは高性能Webフレームワークとして、クラウドネイティブスタックの各層をカバーしている。（`siderolabs/talos`、`kgateway-dev/kgateway`、`grafana/alloy`、`gofiber/fiber`）

### 補足的な観察

- スター数の分布はBaaRai/ARTEX（8,242）が突出しており、2位のabhinavxd/libredesk（1,930）との差は4倍以上で、AI×セキュリティへの注目度の高さが際立っている
- 22リポジトリ中20件がGo言語製であり、Goがインフラ・DevOps・AIツール開発のデファクト言語としての地位を強化している
- MCP（Model Context Protocol）対応を明示するリポジトリが4件（d2lang/d2、vshulcz/deja-vu、charmbracelet/crush、aldinokemal/go-whatsapp-web-multidevice）あり、AIエージェント連携プロトコルの普及が進んでいる
- kgateway-dev/kgateway（8スター）やgrafana/alloy（26スター）など低スターながらランクインしたリポジトリがあり、CNCF関連やGrafana公式プロジェクトとしての継続的な注目が伺える

### 言語分布

| Language | Repositories |
|---|---:|
| Go | 22 |

## Repository一覧

### 1. [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)

> ARTEX: AI autonomous penetration testing system. Self-hosted, model-agnostic, evidence-backed findings. Community continuation of Autumn-27/ARTEX, AGPL-3.0.

- Language: Go
- Stars: 46,166
- Forks: 16,613
- Stars in 1週間: 8,242
- Category: セキュリティテスト自動化
- Keywords: `ペネトレーションテスト` `自律型AI` `セキュリティ` `自己ホスト` `LLM駆動` `Docker`
- Summary source: README

#### README要約

- ARTEXは、自己ホスト型でLLM駆動の自律的ペネトレーションテストプラットフォームです。
- プランナーが目標を分解し、ワーカーが実際のツールを実行して、資産グラフと探索グラフの2つのリンクされたグラフに結果を書き戻します。
- セキュリティテストの自動化を必要とする組織や専門家を対象としており、証拠に基づいた発見と監査証跡を提供します。
- Docker Composeで導入可能で、サンドボックス環境での実行がデフォルトとなっており、法的責任はユーザーにあります。

---

### 2. [HelixDB/helix-foundry](https://github.com/HelixDB/helix-foundry)

> Connect your company's data, let an agent draft an ontology over it, and load it into HelixDB as one graph you can explore and ask questions of. Hosted at foundry.helix-db.com, or run it on your own machine.

- Language: Go
- Stars: 2,718
- Forks: 370
- Stars in 1週間: 238
- Category: ナレッジグラフ構築ツール
- Keywords: `オントロジー` `ナレッジグラフ` `AIエージェント` `データ統合` `HelixDB` `RBAC`
- Summary source: README

#### README要約

- 企業のデータベースやSaaSツール、ドキュメントを接続し、AIエージェントがオントロジーを作成してHelixDBに統合グラフとして読み込むオープンソースのAIナレッジグラフビルダー。
- PostgreSQL、MySQL、MongoDB、Snowflake、Slack、Notionなど多数のコネクタを持ち、変更差分のみを同期し、全ての値を元データにトレース可能。
- AIエージェントやチームが同じグラフを探索・質問でき、RBACとディレクトリ同期によるアクセス制御で、ソースへのアクセス権に基づいて情報を制限。
- Docker Composeでローカル実行可能（ポート3000と8333が必要）、またはHelix Cloudでホスト版を利用。AIプロバイダーはClaude、OpenAI、Ollamaなどから選択可能。

---

### 3. [weave-os/router](https://github.com/weave-os/router)

> Model router for agentic systems. Routes every prompt to the right model in <50ms. Cut costs 40-70% with just an endpoint change.

- Language: Go
- Stars: 6,515
- Forks: 336
- Stars in 1週間: 622
- Category: AIモデルルーター
- Keywords: `モデルルーティング` `プロキシ` `HMM分類` `コスト削減` `マルチプロバイダー` `エージェント`
- Summary source: README

#### README要約

- APIリクエストごとに最適なモデルを選択するプロキシで、Anthropic、OpenAI、Gemini APIと互換性があります。
- HMM分類ポリシーでモデルを選択し、ストリーミング、ツール呼び出し、ビジョンをサポートします。
- コーディングツールや独自アプリケーションのユーザー向けで、ホスト版またはセルフホスト版を利用できます。
- Node 18以降が必要で、npx @weave-os/routerでインストールし、セルフホストにはDockerとGo 1.26以降が必要です。

---

### 4. [gofiber/fiber](https://github.com/gofiber/fiber)

> ⚡️ Express inspired web framework written in Go

- Language: Go
- Stars: 41,094
- Forks: 2,257
- Stars in 1週間: 733
- Category: Webフレームワーク
- Keywords: `Go` `Express風` `Fasthttp` `高性能` `ゼロアロケーション` `ミドルウェア`
- Summary source: README

#### README要約

- FiberはGoの高速HTTPエンジンFasthttp上に構築された、ExpressにインスパイアされたWebフレームワークです。
- ゼロメモリ割り当てと高パフォーマンスを重視した設計で、ルーティング、ミドルウェア、静的ファイル配信、WebSocket、テンプレートエンジンなどをサポートします。
- Node.jsのExpressからGoへ移行する開発者や、高速なWebアプリケーション・マイクロサービスを構築したいGo開発者を対象としています。
- Go 1.26以上が必要で、go getでインストール可能。コンテキスト値はリクエスト間で再利用されるため、ハンドラー内でのみ使用する必要があります。

---

### 5. [abhinavxd/libredesk](https://github.com/abhinavxd/libredesk)

> Open-source, self-hosted customer support desk in a single binary. A lightweight alternative to Intercom, Zendesk, Chatwoot.

- Language: Go
- Stars: 5,444
- Forks: 505
- Stars in 1週間: 1,930
- Category: カスタマーサポート
- Keywords: `セルフホスト` `カスタマーサポート` `ライブチャット` `WhatsApp` `AIアシスタント` `シングルバイナリ`
- Summary source: README

#### README要約

- メール、ライブチャット、WhatsAppを一元管理できるオープンソースのセルフホスト型カスタマーサポートソフトウェア。
- 共有受信トレイ、AIアシスタント、自動化ワークフロー、SLA管理、ヘルプセンターなどの機能を単一バイナリで提供する。
- IntercomやZendeskの軽量代替として、自社でサポート基盤を運用したいチームや企業向け。
- Docker、Railway、バイナリで導入可能で、PostgreSQLとRedisが必要。Go製バックエンドとVue.js 3フロントエンドで構成される。

---

### 6. [sundowndev/phoneinfoga](https://github.com/sundowndev/phoneinfoga)

> Information gathering framework for phone numbers

- Language: Go
- Stars: 19,010
- Forks: 6,598
- Stars in 1週間: 183
- Category: OSINTツール
- Keywords: `電話番号` `OSINT` `情報収集` `Go` `REST API` `スキャナー`
- Summary source: README

#### README要約

- 国際電話番号をスキャンして情報収集を行うOSINTフレームワーク。
- 国・地域・キャリア・回線種別などの基本情報を取得し、外部APIや電話帳、検索エンジンを使ってVoIPプロバイダや所有者の特定を試みる。
- 電話番号の調査を行うセキュリティ研究者やOSINT実行者向けで、GUI・REST API・Goモジュール経由で利用できる。
- スキャナーの設定が必要で、リアルタイム追跡や正確な位置特定、ハッキングは不可。安定版だが現在はメンテナンスされておらず、GPLv3ライセンス。

---

### 7. [aquasecurity/trivy](https://github.com/aquasecurity/trivy)

> Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more

- Language: Go
- Stars: 41,093
- Forks: 1,090
- Stars in 1週間: 841
- Category: セキュリティスキャナ
- Keywords: `脆弱性スキャン` `SBOM` `コンテナセキュリティ` `IaC` `シークレット検出` `Kubernetes`
- Summary source: README

#### README要約

- Trivyはコンテナイメージやファイルシステム、Gitリポジトリ、Kubernetesなどを対象とした包括的なセキュリティスキャナです。
- OSパッケージや依存関係のSBOM、既知の脆弱性（CVE）、IaCの設定ミス、機密情報やシークレット、ソフトウェアライセンスを検出できます。
- DevOpsエンジニアやセキュリティ担当者がCI/CDパイプラインや開発環境でのセキュリティチェックに活用するのに適しています。
- brewやDocker、バイナリダウンロードで簡単に導入でき、GitHub ActionsやKubernetes operator、VS Code拡張など豊富な統合が用意されています。

---

### 8. [pocket-id/pocket-id](https://github.com/pocket-id/pocket-id)

> The most user-friendly OpenID Connect Certified™ and OAuth 2.0 provider that lets users sign in to your applications with passkeys.

- Language: Go
- Stars: 11,072
- Forks: 388
- Stars in 1週間: 279
- Category: 認証プロバイダー
- Keywords: `OpenID Connect` `OAuth 2.0` `パスキー` `セルフホスト` `Docker` `Go`
- Summary source: README

#### README要約

- Pocket IDは、パスキー認証のみをサポートするシンプルで使いやすいOpenID Connect Certified™およびOAuth 2.0プロバイダーです。
- パスワード不要のパスキー認証に特化しており、Yubikeyなどの物理キーを使ってセルフホストサービスに安全にサインインできます。
- KeycloakやORY Hydraなどの複雑なプロバイダーに対し、シンプルなユースケース向けに設計されており、セルフホスト環境で手軽に導入したいユーザーに適しています。
- Dockerを使ったセットアップが推奨されており、詳細な手順は公式ドキュメントで確認できます。

---

### 9. [d2lang/d2](https://github.com/d2lang/d2)

> D2 is a modern diagram scripting language that turns text to diagrams.

- Language: Go
- Stars: 26,250
- Forks: 818
- Stars in 1週間: 159
- Category: ダイアグラム生成言語
- Keywords: `テキストから図生成` `Go製CLI` `SVGレンダリング` `MCPサーバー` `ライブラリ連携` `MPL 2.0`
- Summary source: README

#### README要約

- D2はテキストからダイアグラムを生成するモダンなダイアグラムスクリプト言語です。
- シンプルな記法で図を記述し、CLIでSVGなどにレンダリングでき、GoやJavaScript/TypeScriptのライブラリとしても利用可能です。
- ドキュメントやブログ、設計資料の図作成を行う開発者や組織を対象とし、VS CodeやObsidianなど多くのツールと統合されています。
- macOS/Linuxはインストールスクリプト、WindowsはMSIで導入でき、MPL 2.0ライセンスで、AIエージェント向けMCPサーバーも提供されます。

---

### 10. [vshulcz/deja-vu](https://github.com/vshulcz/deja-vu)

> Zero-cloud local memory for Claude Code, Codex, Cursor, OpenCode, Gemini CLI (+50 more). Indexes session logs on disk, local MCP server, sub-ms search.

- Language: Go
- Stars: 1,947
- Forks: 283
- Stars in 1週間: 163
- Category: 開発者ツール
- Keywords: `ローカルメモリ` `セッションログ` `全文検索` `MCP` `クロスエージェント` `Go`
- Summary source: README

#### README要約

- Claude Code、Codex、Cursor、OpenCode、Gemini CLIなど55種類のコーディングエージェントのセッションログをローカルで検索可能にするツールです。
- ディスク上の既存トランスクリプトをSQLite FTS5でインデックス化し、LLM呼び出しなし・APIコスト0で高速な検索を実現します。
- 複数のAIエージェント間でのコンテキスト引き継ぎや、過去のセッション履歴からの情報検索を必要とする開発者向けです。
- brew、npx、install.shなどでインストール可能で、初回セットアップは約10秒で完了します。

---

### 11. [superplanehq/superplane](https://github.com/superplanehq/superplane)

> Open Source workflow engine for building your own software factory.

- Language: Go
- Stars: 10,597
- Forks: 759
- Stars in 1週間: 221
- Category: ワークフロー自動化エンジン
- Keywords: `コーディングエージェント` `ワークフロー自動化` `CI/CD` `YAML定義` `セルフホスト` `Go`
- Summary source: README

#### README要約

- コーディングエージェント向けの組み込みランナーを備えたオープンソースの自動化エンジンで、独自のソフトウェアファクトリーを構築できる。
- エージェント、ソース管理、CI、レビューツールを繋ぐワークフローをYAMLで定義し、検証ループや承認ポイントを組み込める。
- チームが作業とチェックを定義し、エージェントの実行結果を人間がレビューして最終判断を下す開発プロセスを対象とする。
- SuperPlane CloudかDocker Composeでのセルフホストが可能で、Kubernetes版はEnterpriseライセンスが必要。コアはApache 2.0。

---

### 12. [GoogleCloudPlatform/scion](https://github.com/GoogleCloudPlatform/scion)

- Language: Go
- Stars: 2,230
- Forks: 325
- Stars in 1週間: 50
- Category: AIエージェントオーケストレーション
- Keywords: `AIエージェント` `マルチエージェント` `オーケストレーション` `Go` `コンテナ` `コラボレーション`
- Summary source: README

#### README要約

- Scionは、AIエージェントのチームと人間が協働するためのオープンソースのオーケストレーションプラットフォームです。
- Gemini CLIやClaude Codeなど10種のハーネスを独立プロセスとして実行し、タスクの委任、メッセージング、共有ワークスペースやGit worktreeによる並行作業を可能にします。
- ソフトウェア開発、調査、テストなどで複数エージェントを連携させたい開発者やチームが、ローカル環境やKubernetes、Cloud Run上で利用できます。
- Homebrewまたはソースからインストールし、DockerやPodmanなどのコンテナランタイムが必要です。pre-1.0のためAPIや設定は変更される可能性があります。

---

### 13. [mostlygeek/llama-swap](https://github.com/mostlygeek/llama-swap)

> Reliable model swapping for any local AI server. Chosen by thousands of users. Batteries included. If we don't have it, you probably don't need it.

- Language: Go
- Stars: 6,534
- Forks: 603
- Stars in 1週間: 87
- Category: AIモデル管理ツール
- Keywords: `モデルスワッピング` `OpenAI互換API` `ローカルAI` `推論サーバー` `Go` `ホットスワップ`
- Summary source: README

#### README要約

- 複数の生成AIモデルを1台のマシンで実行し、必要に応じてホットスワップできるGo製のローカルAIサーバー管理ツール。
- OpenAI/Anthropic互換APIを提供し、llama.cpp、vllm、stable-diffusion.cpp、ComfyUIなど多様な推論サーバーに対応。
- ローカルAIワークフローを運用する開発者や、複数モデルを効率的に切り替えて使いたいユーザー向け。
- 単一バイナリと設定ファイルのみで動作し、Docker/Homebrew/WinGetなど複数のインストール方法を提供。

---

### 14. [aldinokemal/go-whatsapp-web-multidevice](https://github.com/aldinokemal/go-whatsapp-web-multidevice)

> GOWA - WhatsApp REST API with support for UI, Voice Call, Webhooks, Multi Account, MCP, and Chatwoot. Built with Golang for efficient memory use.

- Language: Go
- Stars: 5,239
- Forks: 1,293
- Stars in 1週間: 49
- Category: WhatsApp API
- Keywords: `WhatsApp` `REST API` `Go` `マルチデバイス` `Webhook` `MCP`
- Summary source: README

#### README要約

- GOWAはGo言語で構築されたWhatsApp REST APIで、効率的なメモリ使用を特徴とする非公式のマルチデバイス対応ツールです。
- UIダッシュボード、音声・ビデオ通話、Webhook、マルチアカウント、MCP、Chatwoot連携をサポートし、CSV Blastによる一括送信も可能です。
- WhatsApp統合を必要とする開発者や企業向けで、n8nノードやDocker経由で導入でき、REST APIやWebSocketでカスタムクライアントを構築できます。
- v10では破壊的変更があるため移行ガイドの確認が必須で、非公式プロジェクトのため本番環境では公式WhatsApp Business Platformの利用が推奨されます。

---

### 15. [siderolabs/talos](https://github.com/siderolabs/talos)

> Talos Linux is a modern Linux distribution built for Kubernetes.

- Language: Go
- Stars: 11,726
- Forks: 993
- Stars in 1週間: 57
- Category: Kubernetes向けOS
- Keywords: `Kubernetes` `immutable` `セキュリティ` `API管理` `mTLS` `Go`
- Summary source: README

#### README要約

- Talos LinuxはKubernetesを実行するために設計された、セキュアで不変（immutable）かつ最小構成のモダンなOSです。
- シェルや対話型コンソールを持たず、すべてのシステム管理はmTLS認証で保護されたAPI経由で行い、アトミックなアップデートを提供します。
- 構成ドリフトを排除したいKubernetes運用者や、本番環境で予測可能なインフラを求めるチームを対象としています。
- 完全なオープンソースで本番利用可能であり、デプロイと管理の手順は公式ドキュメントを参照する必要があります。

---

### 16. [netbirdio/netbird](https://github.com/netbirdio/netbird)

> NetBird securely connects people, machines and AI agents across any network with one identity-based Zero Trust platform. Powered by peer-to-peer WireGuard®

- Language: Go
- Stars: 31,909
- Forks: 1,955
- Stars in 1週間: 208
- Category: Zero Trustネットワーク・VPN
- Keywords: `WireGuard` `Zero Trust` `P2P VPN` `セキュアリモートアクセス` `セルフホスト` `IDベースアクセス制御`
- Summary source: README

#### README要約

- NetBirdは、人、マシン、AIエージェントをあらゆるネットワーク上で安全に接続する、IDベースのZero Trustプラットフォームです。
- WireGuardベースのP2Pオーバーレイネットワークと集中型アクセス制御を組み合わせ、ポート開放や複雑なファイアウォール設定なしに暗号化トンネルを構築します。
- 組織やホームユーザー向けに、SSO/MFA、きめ細かいアクセスポリシー、複数プラットフォーム（Linux、macOS、Windows、モバイル等）でのセキュアなリモートアクセスを提供します。
- NetBird Cloudまたはセルフホスト（Docker Compose、公開ドメインとVMが必要）で導入可能ですが、mainブランチは開発中で不安定な場合があるため、安定版はリリースを参照してください。

---

### 17. [charmbracelet/crush](https://github.com/charmbracelet/crush)

> Glamourous agentic coding for all 💘

- Language: Go
- Stars: 29,766
- Forks: 2,434
- Stars in 1週間: 412
- Category: AIコーディングエージェント
- Keywords: `LLM` `ターミナル` `MCP` `LSP` `Go` `マルチモデル`
- Summary source: README

#### README要約

- Crushはターミナル上で動作するエージェント型コーディングツールで、ユーザーのツール・コード・ワークフローを任意のLLMに接続する。
- 複数LLMの切替やセッション管理、LSPによるコンテキスト強化、MCP（http/stdio/sse）による機能拡張、Claude Channels経由のリアルタイムイベント通知に対応する。
- macOS、Linux、Windows、Android、各種BSDなど幅広い環境で、AI支援によるコーディングを行いたい開発者を対象としている。
- Homebrew、npm、winget、Go installなどで導入でき、利用にはHyperなどのプロバイダー認証またはAPIキー設定が必要で、ライセンスはFSL-1.1-MIT。

---

### 18. [grafana/alloy](https://github.com/grafana/alloy)

> OpenTelemetry Collector distribution with programmable pipelines

- Language: Go
- Stars: 3,779
- Forks: 817
- Stars in 1週間: 26
- Category: オブザーバビリティ・テレメトリ収集
- Keywords: `OpenTelemetry Collector` `Prometheus` `プログラマブルパイプライン` `Kubernetes` `Grafana` `オブザーバビリティ`
- Summary source: README

#### README要約

- Grafana Alloyは、Prometheusパイプラインを内蔵し、メトリクス・ログ・トレース・プロファイルをサポートするオープンソースのOpenTelemetry Collectorディストリビューションです。
- 式ベースの構文によるプログラマブルなパイプライン設定、Kubernetesネイティブなリソース操作、モジュールによるパイプライン共有、クラスタリングによる自動ワークロード分散、集中設定管理、デバッグ用UIなどの機能を備えています。
- OpenTelemetry、Prometheus、Grafana Loki、Grafana Pyroscopeなど複数のテレメトリエコシステムと連携したいオブザーバビリティ基盤の構築・運用者に適しています。
- インストール手順やコンポーネント一覧は公式ドキュメントを参照し、マイナーリリースは3週間ごと、パッチリリースは1〜2週間ごとが計画されていますがベストエフォートです。

---

### 19. [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)

> Sub2API 一站式开源中转服务，让 Claude、Openai 、Gemini、Grok订阅统一接入，支持拼车共享，更高效分摊成本，原生工具无缝使用。

- Language: Go
- Stars: 47,734
- Forks: 10,412
- Stars in 1週間: 498
- Category: AI APIゲートウェイ
- Keywords: `API中継` `サブスクリプション共有` `Claude` `OpenAI` `コスト分散` `マルチプロバイダー`
- Summary source: README

#### README要約

- Claude、OpenAI、Gemini、Grokなどのサブスクリプションを統合し、APIゲートウェイとして一元管理するオープンソースの中継サービスです。
- サブスクリプションのクォータを複数ユーザーで共有・分配する「拼车」機能を備え、コストを効率的に分担できます。
- AIツールを複数人で共同利用したい開発者やチーム、サブスクリプション費用を抑えたいユーザーに適しています。
- Go製バックエンドとVue 3フロントエンドで構成され、Docker Composeやワンクリックスクリプトで導入可能ですが、利用規約違反のリスクに注意が必要です。

---

### 20. [vllm-project/semantic-router](https://github.com/vllm-project/semantic-router)

> An open, programmable decision layer for models and compute.

- Language: Go
- Stars: 6,769
- Forks: 1,249
- Stars in 1週間: 88
- Category: LLMルーティング基盤
- Keywords: `セマンティックルーティング` `モデル選択` `vLLM` `エージェント` `推論ゲートウェイ` `Go`
- Summary source: README

#### README要約

- モデルとコンピュートのためのオープンでプログラマブルな意思決定レイヤーであり、エージェントハーネスに多数のモデルへの単一APIを提供する。
- ポリシーに基づき呼び出しごとにモデルを選択・組み合わせ、ローカル・プライベート・クラウドのバックエンド間で品質・遅延・コストの優先度を設定できる。
- コーディングエージェントや独自のエージェントループを運用する開発者・研究者向けで、スタンドアロンモードでは推論APIを直接提供しCPU上で内蔵の意思決定モデルを実行可能。
- curlスクリプトやpip/uvでインストールでき、v0.4からのアップグレード時はv0.5移行ガイドへの事前確認が必要。

---

### 21. [kgateway-dev/kgateway](https://github.com/kgateway-dev/kgateway)

> The Cloud-Native API Gateway and AI Gateway

- Language: Go
- Stars: 5,780
- Forks: 868
- Stars in 1週間: 8
- Category: APIゲートウェイ
- Keywords: `Kubernetes` `Envoy` `Gateway API` `マイクロサービス` `クラウドネイティブ` `CNCF`
- Summary source: README

#### README要約

- kgatewayはKubernetes環境で最も広く展開されているクラウドネイティブAPIゲートウェイです。
- Kubernetes Gateway APIを実装し、Envoyをデータプレーンとして使用する高性能なコントロールプレーンを提供します。
- マイクロサービス、サーバーレス、レガシーアプリケーションのハイブリッド環境でAPI接続を管理する開発者やプラットフォームエンジニア向けです。
- Kubernetesクラスターへのインストールが必要で、v2.3.0以降はAI機能がagentgatewayリポジトリに移行されました。

---

### 22. [tailscale/tailscale](https://github.com/tailscale/tailscale)

> The easiest, most secure way to use WireGuard and 2FA.

- Language: Go
- Stars: 41,107
- Forks: 3,690
- Stars in 1週間: 548
- Category: ネットワーク/VPN
- Keywords: `WireGuard` `VPN` `Go` `tailscaled` `CLI` `オープンソース`
- Summary source: README

#### README要約

- TailscaleはWireGuardを簡単に利用できるプライベートネットワークを構築するためのオープンソースソフトウェアです。
- このリポジトリにはtailscaledデーモンとtailscale CLIツールが含まれ、Linux、Windows、macOS、FreeBSD、OpenBSDで動作します。
- 個人や組織が安全なVPN環境を構築したい場合に利用され、iOSやAndroidアプリの基盤コードとしても使われています。
- ビルドには最新のGoが必要で、配布用にはbuild_dist.shを使い、コミットにはDCOのSigned-off-by行が求められます。

---
