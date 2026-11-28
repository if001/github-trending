+++
title = 'GitHub Trending 1週間レポート (go) - 2026/11/28'
date = 2026-11-28T03:06:24.101Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'go']
+++

# GitHub Trending レポート

- 取得日時: 2026年11月28日 3:06:24
- Language: go
- Date range: 1週間
- 対象リポジトリ数: 15
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/go?since=weekly)

## 今回のTrendingの傾向

> Go言語製のAIエージェント関連ツールがトレンドを席巻し、コードレビューから実行基盤、ワークフロー管理まで多様なレイヤーで実用化が進んでいる

- AIエージェント関連ツールが15件中8件を占め、コードレビュー、実行基盤、ワークフロー管理、トークン削減など多岐にわたる
- Go言語が全15件を占める圧倒的な言語分布となっており、インフラ・DevOps領域での採用が顕著
- Alibabaのopen-code-reviewが2335スターでトップ、次いでcaveman（1674）、LoopForge（1044）とAI関連ツールが上位を独占
- KubernetesやDockerなどのクラウドネイティブ技術との統合が進み、エージェントの安全な実行環境に注目が集まっている
- セルフホスト型ツールが複数ランクインし、企業やチームでのプライベート環境での運用ニーズが高い

### 主なテーマ

- **AIコードレビューとコーディング支援**: LLMエージェントを活用したコードレビューやトークン削減など、開発者の生産性向上を目的としたツールが複数ランクイン。Alibabaのopen-code-reviewは決定論的パイプラインとLLMのハイブリッド構成で行レベルの精密なレビューを実現し、cavemanはトークン消費削減に特化している。（`alibaba/open-code-review`、`JuliusBrussee/caveman`）
- **AIエージェント実行基盤とサンドボックス**: Kubernetes上でエージェントを安全に実行するための基盤技術が注目を集めている。agent-substrate/substrateはゼロトラスト・サンドボックスランタイムで数百万のエージェントを管理し、OpenSandboxはコード実行やブラウザ操作のための隔離環境を提供。kagentはKubernetesカスタムリソースとしてエージェントを定義する。（`agent-substrate/substrate`、`opensandbox-group/OpenSandbox`、`kagent-dev/kagent`）
- **AI開発ワークフローと環境管理**: 複数のAI CLIツールやコーディングエージェントを統合管理するツールが登場。Tencent/LoopForgeはCodeBuddyやClaude CodeをDockerサンドボックスで実行し承認ゲートで制御し、runkids/skillshareは複数のAI CLIツールへスキルや設定を一括同期する。（`Tencent/LoopForge`、`runkids/skillshare`）
- **コンテナとKubernetes管理**: DockerやKubernetesの管理・セキュリティツールが継続的に支持されている。getarcaneapp/arcaneはモダンなDocker管理ツール、docker/composeはマルチコンテナアプリケーションの定義・実行、kubescapeはKubernetesセキュリティプラットフォームとして機能する。（`getarcaneapp/arcane`、`docker/compose`、`kubescape/kubescape`）
- **セキュリティとセルフホスト型インフラ**: セキュリティスキャンやセルフホスト型サービスの構築ツールが複数ランクイン。aquasecurity/trivyは包括的なセキュリティスキャナ、gogsは軽量なセルフホストGitサービス、BillionMailはセルフホスト型メールマーケティングソリューションを提供する。（`aquasecurity/trivy`、`gogs/gogs`、`Billionmail/BillionMail`）

### 補足的な観察

- 言語分布はGo言語が15件中15件（100%）を占め、インフラ・DevOps・AIツール領域でのGo言語の優位性が明確
- スター数の分布は、1位のopen-code-review（2335）と2位のcaveman（1674）が突出しており、AI関連ツールへの関心の高さがうかがえる
- Kubernetes関連ツールが5件（substrate、OpenSandbox、kagent、kubescape、docker/compose）ランクインし、クラウドネイティブ技術との親和性が重視されている
- 企業発のツール（Alibaba、Tencent）と個人・コミュニティ発のツールが混在し、実用性と実験性の両方が評価されている

### 言語分布

| Language | Repositories |
|---|---:|
| Go | 15 |

## Repository一覧

### 1. [alibaba/open-code-review](https://github.com/alibaba/open-code-review)

> Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.

- Language: Go
- Stars: 56,921
- Forks: 4,707
- Stars in 1週間: 2,335
- Category: AIコードレビューツール
- Keywords: `コードレビュー` `LLMエージェント` `CLI` `Git diff` `CI/CD` `Alibaba`
- Summary source: README

#### README要約

- Alibaba発のAIコードレビューCLIツールで、Git diffを解析しLLMエージェント経由で行レベルの精密なレビューコメントを生成する。
- 決定論的パイプラインとLLMエージェントのハイブリッド構成で、ファイル選定・バンドル化・ルールマッチングを工学的に保証し、NPEやSQLインジェクション等の多言語ルールセットを内蔵。
- コードレビューの精度と効率を求める開発者やチーム向けで、Claude Code・Codex・Cursor等のエージェント連携やCI/CD統合、大規模コードベースの監査に対応。
- Git 2.41以上が必須で、npmまたはnpxで導入。ネイティブモードはOCR用モデルエンドポイント設定が必要だが、既存エージェントの認証を使う委譲モードも選択可能。

---

### 2. [getarcaneapp/arcane](https://github.com/getarcaneapp/arcane)

> Modern Docker Management, Designed for Everyone

- Language: Go
- Stars: 10,648
- Forks: 599
- Stars in 1週間: 470
- Category: Docker管理ツール
- Keywords: `Docker` `管理` `Go` `オープンソース` `SBOM` `Crowdin`
- Summary source: README

#### README要約

- Arcaneは、誰でも使えるように設計されたモダンなDocker管理ツールです。
- Go言語で開発されており、セットアップ手順や設定、開発ガイドは公式ドキュメントサイトで提供されています。
- Docker環境を管理したい開発者や運用者を対象とし、SBOMの公開やCrowdinによる翻訳など透明性と多言語対応を重視しています。
- mainブランチはv3版で、2.x系はrelease/2.x.xブランチを参照。機能要望はDiscussionsへ、バグ報告のみIssuesを使用します。

---

### 3. [agent-substrate/substrate](https://github.com/agent-substrate/substrate)

> Agent Substrate: the core system

- Language: Go
- Stars: 8,535
- Forks: 953
- Stars in 1週間: 535
- Category: エージェント実行基盤
- Keywords: `Kubernetes` `ゼロトラスト` `サンドボックス` `gVisor` `microVM` `スナップショット`
- Summary source: README

#### README要約

- Kubernetes上で数百万のエージェントを安全に実行するための、ゼロトラスト・サンドボックスランタイム。
- アイドル状態のアクターをスナップショットしてメモリから退避し、要求到着時に500ms未満で復元することで、標準コンテナの10倍の高密度化を実現する。
- gVisorやmicroVMによるVM級の分離、SPIFFEベースの暗号ID、資格情報をサンドボックス外で注入するegressゲートウェイにより、信頼できない自律エージェントの実行を対象とする。
- 標準的なKubernetes上で動作し、Go・kubectl・dockerが必要。バージョン1.0に到達しており、公開APIと設定形式の互換性が維持される。

---

### 4. [runkids/skillshare](https://github.com/runkids/skillshare)

> 📚 Sync skills, agents, MCP, plugins to all AI CLI tools with one command and simplify team sharing.

- Language: Go
- Stars: 3,396
- Forks: 384
- Stars in 1週間: 133
- Category: AI開発環境管理ツール
- Keywords: `AI CLI` `スキル同期` `Claude Code` `チーム共有` `宣言的管理` `MCP`
- Summary source: README

#### README要約

- Claude Code、Codex、Pi、OpenCodeなど複数のAI CLIツールへ、スキル・エージェント・ルール・MCP接続・フックを一括同期するツール。
- 単一のソースディレクトリをGitで管理し、シンボリックリンクまたはコピーで各ツールへ配布する宣言的な仕組みを採用。
- チームでの共有や新規メンバーのオンボーディング、複数マシン間での設定移行を必要とする開発者向け。
- CLIはHomebrew・インストールスクリプト・Nix・PyPI等で導入可能。デスクトップアプリ版も提供され、初回セットアップをGUIで支援。

---

### 5. [Tencent/LoopForge](https://github.com/Tencent/LoopForge)

> Self-hosted workflows for coding-agent delivery. Orchestrate CodeBuddy, Codex and Claude Code with scripts and human approval gates. Includes Local workflows for coding assistants.

- Language: Go
- Stars: 6,093
- Forks: 879
- Stars in 1週間: 1,044
- Category: AI開発ワークフロー
- Keywords: `コーディングエージェント` `セルフホスト` `ワークフロー自動化` `Dockerサンドボックス` `承認ゲート` `マルチCLI対応`
- Summary source: README

#### README要約

- チームがコーディングエージェントでソフトウェアを開発するためのセルフホスト型ワークスペース。
- CodeBuddyやClaude CodeなどのCLIをDockerサンドボックスで実行し、再利用可能なワークフロー（LOOP）と人間の承認ゲートで制御する。
- 再現性のある開発プロセスを求めるチームや、複数のAIエージェントを役割分担させて運用したいユーザー向け。
- DockerとPython 3が必要で、MITライセンスのもと自身のインフラにインストールして利用する。

---

### 6. [opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox)

> Secure, Fast, and Extensible Sandbox runtime for AI agents.

- Language: Go
- Stars: 17,986
- Forks: 1,744
- Stars in 1週間: 274
- Category: AIエージェント実行基盤
- Keywords: `サンドボックス` `AIエージェント` `Kubernetes` `Docker` `MCP` `コード実行`
- Summary source: README

#### README要約

- AIエージェント向けに、コード実行・コマンド実行・ファイル操作・ブラウザ/デスクトップ操作のための隔離サンドボックス環境を提供するランタイム。
- Dockerでローカル実行でき、Kubernetesへ統一サンドボックスAPIでデプロイ可能。Fast Sandbox runtime、ネットワーク制御、Credential Vault、SDK/CLI/MCPを備える。
- コーディングエージェント、コード実行・データ分析、ブラウザ/デスクトップ自動化、エージェント評価などを安全に実行したい開発者・プラットフォーム運用者向け。
- ローカル実行にはDocker、例とローカルランタイムにはPython 3.10+が必要。本番イメージはダイジェスト固定と署名/プロベナンス確認が推奨され、現行umbrellaリリースには検証ギャップの注意点がある。

---

### 7. [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)

> why use many token when few token do trick. Skill + local proxy for coding agents: shorter answers, smaller tool output, every original recoverable.

- Language: Go
- Stars: 123,332
- Forks: 7,217
- Stars in 1週間: 1,674
- Category: AIコーディング支援ツール
- Keywords: `トークン削減` `コーディングエージェント` `ローカルプロキシ` `CLI` `コスト削減` `Go`
- Summary source: README

#### README要約

- コーディングエージェントの出力とツール出力を圧縮し、トークン消費を削減するスキルとローカルプロキシのツール。
- 短い回答スタイルのスキル、ログやJSON等の入力圧縮、モデル自動選択、スクリプト再利用のBlocksなど6つの機能で構成される。
- Claude、Codex、Gemini CLIなど30以上のコーディングエージェントのユーザーが対象で、APIコスト削減に活用できる。
- npx @caveman-ai/cli@latestでインストール可能。Node.js 22.13以上が必要で、CLIはデフォルトで使用統計を送信するがオプトアウト可能。

---

### 8. [kagent-dev/kagent](https://github.com/kagent-dev/kagent)

> Cloud Native Agentic AI | Discord: https://bit.ly/kagentdiscord

- Language: Go
- Stars: 4,567
- Forks: 952
- Stars in 1週間: 96
- Category: AIエージェントフレームワーク
- Keywords: `Kubernetes` `AIエージェント` `LLM` `MCP` `CNCF` `Go`
- Summary source: README

#### README要約

- kagentはKubernetes上でAIエージェントを構築・デプロイ・管理するためのクラウドネイティブフレームワークです。
- エージェントをKubernetesカスタムリソースとして定義し、複数のLLMプロバイダーやMCPツール、Go/Python ADKなどのランタイムを選択できます。
- Kubernetes環境でAIエージェントを運用したい開発者やプラットフォームエンジニアを対象とし、GitOpsやOpenTelemetryによる可観測性を重視しています。
- 導入にはKubernetesクラスタとPostgreSQLが必要で、kubectlやYAMLでの宣言的な管理、CLIやWeb UIでの操作が可能です。

---

### 9. [gogs/gogs](https://github.com/gogs/gogs)

> The painless way to host your own Git service

- Language: Go
- Stars: 48,011
- Forks: 5,078
- Stars in 1週間: 56
- Category: Gitホスティング
- Keywords: `Git` `セルフホスト` `Go` `コード管理` `軽量` `オープンソース`
- Summary source: README

#### README要約

- Gogsは、Go言語で開発されたシンプルで安定したセルフホスト型Gitサービスです。
- SSH/HTTP(S)でのGit操作、コード閲覧、Issue、Pull Request、Wiki、Webhookなどの機能を備えています。
- 個人や小規模チームが手軽に自分のGitホスティング環境を構築したい場合に適しています。
- 単一バイナリやDockerで動作し、Raspberry Pi程度の低スペック環境でも導入可能です。

---

### 10. [cli/cli](https://github.com/cli/cli)

> GitHub’s official command line tool

- Language: Go
- Stars: 47,276
- Forks: 9,495
- Stars in 1週間: 176
- Category: CLIツール
- Keywords: `GitHub` `CLI` `gh` `ターミナル` `プルリクエスト` `Go`
- Summary source: README

#### README要約

- GitHub公式のコマンドラインツールで、プルリクエストやIssueなどのGitHubの概念をターミナルで扱えるようにする。
- gitやコード作業の隣でGitHub操作を実行でき、macOS・Windows・Linuxに対応し、GitHub.com、GitHub Enterprise Cloud、対応するGitHub Enterprise Serverで利用可能。
- GitHubを日常的に使う開発者や、ターミナル中心で作業したいユーザー、CI/CD環境でのGitHub操作を必要とするユーザー向け。
- Homebrew、WinGet、各種Linuxパッケージ、プリコンパイル済みバイナリ、ソースビルドで導入でき、GitHub Actionsのホストランナーにはプリインストールされている。

---

### 11. [Billionmail/BillionMail](https://github.com/Billionmail/BillionMail)

> BillionMail gives you open-source MailServer, NewsLetter, Email Marketing — fully self-hosted, dev-friendly, and free from monthly fees. Join the discord: https://discord.gg/asfXzBUhZr

- Language: Go
- Stars: 16,489
- Forks: 1,838
- Stars in 1週間: 57
- Category: メールマーケティング
- Keywords: `オープンソース` `メールサーバー` `ニュースレター` `メールマーケティング` `セルフホスト` `無制限送信`
- Summary source: README

#### README要約

- BillionMailは、オープンソースのメールサーバー、ニュースレター、メールマーケティングソリューションです。
- 高度な分析、顧客管理、無制限の送信、カスタマイズ可能なテンプレートなどの機能を提供します。
- 企業や個人がメールキャンペーンを簡単に管理できるように設計されています。
- インストールは簡単で、8分でメール送信が可能になります。Dockerを使用したインストールもサポートされています。

---

### 12. [kubescape/kubescape](https://github.com/kubescape/kubescape)

> Kubescape is an open-source Kubernetes security platform for your IDE, CI/CD pipelines, and clusters. It includes risk analysis, security, compliance, and misconfiguration scanning, saving Kubernetes users and administrators precious time, effort, and resources.

- Language: Go
- Stars: 12,000
- Forks: 1,134
- Stars in 1週間: 35
- Category: Kubernetesセキュリティ
- Keywords: `Kubernetes` `セキュリティスキャン` `脆弱性検出` `コンプライアンス` `CI/CD` `eBPF`
- Summary source: README

#### README要約

- Kubescapeは、開発からランタイムまでKubernetes環境を包括的に保護するオープンソースのセキュリティプラットフォームです。
- NSA-CISAやMITRE ATT&CK、CISベンチマークに基づく設定ミススキャン、Grypeによるコンテナイメージの脆弱性検出、Copaceticによる自動パッチ適用、eBPFベースのランタイム監視などの機能を備えています。
- IDEやCI/CDパイプライン、クラスタ環境で利用でき、Kubernetesユーザーや管理者がセキュリティ対策とコンプライアンス確認を効率化するのに適しています。
- curlやHomebrew、Krewなどでインストール可能で、Apache 2.0ライセンスのCNCFインキュベーティングプロジェクトとして提供されています。

---

### 13. [docker/compose](https://github.com/docker/compose)

> Define and run multi-container applications with Docker

- Language: Go
- Stars: 38,977
- Forks: 6,074
- Stars in 1週間: 383
- Category: コンテナオーケストレーション
- Keywords: `Docker` `マルチコンテナ` `compose.yaml` `コンテナ管理` `開発環境` `Go`
- Summary source: README

#### README要約

- Docker Composeは、Composeファイル形式で定義されたマルチコンテナアプリケーションをDocker上で実行するためのツールです。
- compose.yamlでサービスを定義し、`docker compose up`コマンド一つでアプリケーション全体を起動・実行できます。
- 複数のコンテナで構成されるアプリケーションを開発・管理する開発者や、再現可能な環境を必要とするチームに適しています。
- Windows/macOSではDocker Desktopに含まれ、Linuxではリリースページからバイナリをダウンロードしてcli-pluginsディレクトリに配置します。

---

### 14. [aquasecurity/trivy](https://github.com/aquasecurity/trivy)

> Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more

- Language: Go
- Stars: 39,833
- Forks: 960
- Stars in 1週間: 248
- Category: セキュリティスキャナ
- Keywords: `脆弱性スキャン` `SBOM` `コンテナセキュリティ` `Kubernetes` `IaC` `シークレット検出`
- Summary source: README

#### README要約

- Trivyはコンテナイメージ、ファイルシステム、Gitリポジトリ、VMイメージ、Kubernetesなどを対象とした包括的なセキュリティスキャナです。
- OSパッケージや依存関係のSBOM、既知の脆弱性（CVE）、IaCの問題やミスコンフィグレーション、機密情報やシークレット、ソフトウェアライセンスを検出できます。
- DevOpsエンジニアやセキュリティ担当者がCI/CDパイプラインや開発環境でのセキュリティチェックに利用するのに適しています。
- HomebrewやDocker、バイナリダウンロードなど複数の方法でインストール可能で、GitHub ActionsやKubernetes operator、VS Code拡張などとの統合も提供されています。

---

### 15. [misakano7545/workbuddy2api-panel](https://github.com/misakano7545/workbuddy2api-panel)

> 把腾讯WorkBuddy账号变成 OpenAI 兼容 API 的多账号网关，同时自动完成任务中心全部任务，附 Web 管理面板（账号池可视化 / 积分任务 / 配置热更新）。基于 Sliverkiss/workbuddy2api 的增强分支

- Language: Go
- Stars: 1,541
- Forks: 378
- Stars in 1週間: 177
- Category: APIゲートウェイ
- Keywords: `OpenAI互換` `マルチアカウント` `CodeBuddy` `OAuth` `Webパネル` `非公式`
- Summary source: README

#### README要約

- 腾讯CodeBuddyアカウントをOpenAI互換APIに変換するセルフホスト型マルチアカウントゲートウェイ。
- OAuthログイン、アカウントプール輪番、サーキットブレーカー、セッション維持、Web管理パネル、メディア生成（画像・動画・3D）などを提供。
- 個人の複数アカウント運用や、Claude Code等のエージェントツールからの利用を想定した非公式ゲートウェイ。
- 非公式のためアカウント凍結リスクあり。上流は既に削除・停止しており、本リポジトリは個人の趣味プロジェクトとして限定的に維持されている。

---
