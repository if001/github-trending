+++
title = 'GitHub Trending 1週間レポート (go) - 2026/12/12'
date = 2026-12-12T10:54:24.272Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'go']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月12日 10:54:24
- Language: go
- Date range: 1週間
- 対象リポジトリ数: 21
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/go?since=weekly)

## 今回のTrendingの傾向

> Go言語製のインフラ・Kubernetes関連ツールが多数を占め、AIエージェント連携やローカルLLM実行などの新興テーマも台頭している。

- 一覧の全21件がGo言語で記述されており、Goエコシステムへの注目が一極集中している。
- Kubernetes関連（flux2、rancher、helm、k3s、k9s、istio、harbor、loki）が最多の8件を占め、コンテナ運用基盤への関心の高さがうかがえる。
- AI関連ではollama（979スター）、agent-beacon（485スター）、mcp-toolbox、Pentest-Swarm-AIが登場し、MCP経由のエージェント連携が複数見られる。
- スター獲得数の上位はavelino/awesome-go（1600）、ollama（979）、GopeedLab/gopeed（959）で、キュレーションリストや一般ユーザー向けツールが伸びている。
- セキュリティ関連としてage、Cybersecurity-Projects、Pentest-Swarm-AI、harborが並び、暗号化からペンテスト自動化まで幅広い。

### 主なテーマ

- **Kubernetes・コンテナ運用基盤**: GitOps（fluxcd/flux2）、コンテナ管理（rancher/rancher）、パッケージ管理（helm/helm）、軽量ディストリビューション（k3s-io/k3s）、ターミナルUI（derailed/k9s）、サービスメッシュ（istio/istio）、レジストリ（goharbor/harbor）、ログ集約（grafana/loki）と、Kubernetes周辺の運用ツールが8件と最多を占め、CNCF卒業プロジェクトも複数含まれる。（`fluxcd/flux2`、`rancher/rancher`、`helm/helm`、`k3s-io/k3s`、`derailed/k9s`、`istio/istio`、`goharbor/harbor`、`grafana/loki`）
- **AIエージェント・LLM連携**: ローカルLLM実行のollama/ollamaが979スターを獲得し、AIエージェント向けメモリレイヤーのAsymptote-Labs/agent-beacon（485スター）、データベース接続用MCPサーバーのgoogleapis/mcp-toolbox、AIペンテスターのArmur-Ai/Pentest-Swarm-AIが登場。MCP対応が複数リポジトリに共通する点が特徴的。（`ollama/ollama`、`Asymptote-Labs/agent-beacon`、`googleapis/mcp-toolbox`、`Armur-Ai/Pentest-Swarm-AI`）
- **セキュリティ・暗号化**: ポスト量子暗号対応の暗号化ツールFiloSottile/age、70の学習プロジェクトを収録するCarterPerez-dev/Cybersecurity-Projects、脆弱性スキャン機能を持つgoharbor/harbor、AIによる自律ペンテストのArmur-Ai/Pentest-Swarm-AIなど、防御・学習・攻撃検証の各レイヤーにまたがるセキュリティ系リポジトリが並んだ。（`FiloSottile/age`、`CarterPerez-dev/Cybersecurity-Projects`、`goharbor/harbor`、`Armur-Ai/Pentest-Swarm-AI`）
- **開発者向けユーティリティ・生産性ツール**: マルチプロトコル対応ダウンロードマネージャーのGopeedLab/gopeed（959スター）、P2Pファイル同期のsyncthing/syncthing（432スター）、テキストから図を生成するd2lang/d2、ターミナル録画のcharmbracelet/vhsなど、日常業務を支援する実用ツールが複数ランクインしている。（`GopeedLab/gopeed`、`syncthing/syncthing`、`d2lang/d2`、`charmbracelet/vhs`）
- **IaC・言語基盤とキュレーション**: インフラのコード化を実現するhashicorp/terraform、JavaScriptのスーパーセットであるmicrosoft/TypeScript、Goライブラリのキュレーションリストavelino/awesome-go（1600スターで期間内最多）が含まれ、開発基盤そのものへの関心も維持されている。（`hashicorp/terraform`、`microsoft/TypeScript`、`avelino/awesome-go`）

### 補足的な観察

- 全21件の言語欄がGoとなっており、TypeScriptのコンパイラ本体リポジトリまでGoとして分類されている点は注目に値する。
- スター獲得数の最高はavelino/awesome-goの1600で、最低はistio/istioの39と約40倍の差があり、成熟プロジェクトと一般向けツールで伸び方が異なる。
- CNCF関連プロジェクト（flux2、harbor、helm、istioなど）が複数含まれ、クラウドネイティブ系の卒業・成熟プロジェクトへの継続的な支持が見られる。
- MCP（Model Context Protocol）に言及するリポジトリがgopeed、agent-beacon、mcp-toolboxの3件に登場し、AIツール連携の規格として浸透しつつある様子がうかがえる。

### 言語分布

| Language | Repositories |
|---|---:|
| Go | 21 |

## Repository一覧

### 1. [fluxcd/flux2](https://github.com/fluxcd/flux2)

> Open and extensible continuous delivery solution for Kubernetes. Powered by GitOps Toolkit.

- Language: Go
- Stars: 8,793
- Forks: 868
- Stars in 1週間: 243
- Category: GitOps継続的デリバリーツール
- Keywords: `GitOps` `Kubernetes` `継続的デリバリー` `CNCF` `GitOps Toolkit` `マルチテナンシー`
- Summary source: README

#### README要約

- Flux v2は、KubernetesクラスタをGitリポジトリやOCIアーティファクトなどの設定ソースと同期させ、新しいコードのデプロイ時に設定更新を自動化するツールです。
- KubernetesのAPI拡張システムを基盤とし、GitOps ToolkitのコンポーザブルなAPIとコントローラ群（Source、Kustomize、Helm、Notification、Image Automation）で構築されています。
- マルチテナンシーや任意数のGitリポジトリ同期をサポートし、本番環境で利用する組織やクラウドプロバイダ、独自の継続的デリバリーシステムを構築したい開発者が対象です。
- CNCFの卒業プロジェクトであり、導入はKubernetesへのブートストラップガイドから開始でき、Helmリリース管理やSOPSによるシークレット管理などのドキュメントが用意されています。

---

### 2. [rancher/rancher](https://github.com/rancher/rancher)

> Complete container management platform

- Language: Go
- Stars: 26,438
- Forks: 3,278
- Stars in 1週間: 353
- Category: コンテナ管理プラットフォーム
- Keywords: `Kubernetes` `コンテナ管理` `DevOps` `オープンソース` `Docker` `本番運用`
- Summary source: README

#### README要約

- Rancherは、本番環境でコンテナをデプロイする組織向けに構築されたオープンソースのコンテナ管理プラットフォームです。
- Kubernetesをあらゆる環境で容易に実行できるようにし、IT要件への対応とDevOpsチームの支援を実現します。
- コンテナを本番運用する組織やDevOpsチームを対象とし、Dockerコンテナとして手軽に起動して利用を開始できます。
- Dockerコマンド1つでクイックスタートが可能ですが、OSやハードウェアの最小要件は公式ドキュメントのサポートマトリックスで確認が必要です。

---

### 3. [GopeedLab/gopeed](https://github.com/GopeedLab/gopeed)

> A fast, modern download manager for HTTP, BitTorrent, Magnet, HlS(m3u8), FTP and ed2k. Cross-platform, built with Golang and Flutter.

- Language: Go
- Stars: 29,708
- Forks: 1,958
- Stars in 1週間: 959
- Category: ダウンロードマネージャー
- Keywords: `ダウンロード管理` `BitTorrent` `クロスプラットフォーム` `Golang` `Flutter` `オープンソース`
- Summary source: README

#### README要約

- Gopeedは、デスクトップ、モバイル、Web向けのモダンで高速なオープンソースダウンロードマネージャーです。
- HTTP、FTP、HLS、BitTorrent、magnetリンク、ed2kなど複数のプロトコルをサポートし、並行タスクやマルチ接続転送で帯域を最大限に活用します。
- ブラウザ拡張機能やJavaScript拡張、AI統合（MCPエンドポイント）を備え、一般ユーザーから開発者まで幅広い用途に対応します。
- Windows、macOS、Linux、Android、iOS、Webで利用可能で、DockerやQNAPでのデプロイもサポートされています。

---

### 4. [avelino/awesome-go](https://github.com/avelino/awesome-go)

> A curated list of awesome Go frameworks, libraries and software

- Language: Go
- Stars: 199,117
- Forks: 13,915
- Stars in 1週間: 1,600
- Category: キュレーションリスト
- Keywords: `Go` `Golang` `awesome` `ライブラリ` `フレームワーク` `キュレーション`
- Summary source: README

#### README要約

- Go言語のフレームワーク、ライブラリ、ソフトウェアを厳選してまとめたキュレーションリスト。
- AI、データベース、Webフレームワーク、テストなど多数のカテゴリ別に整理され、各項目にリンクと簡潔な説明が付く。
- Go開発者が目的に応じたライブラリやツールを探す際の参照用リソースとして利用できる。
- 貢献時はCONTRIBUTING.mdのガイドラインを確認し、メンテナンスされていないパッケージはプルリクエストで報告する。ライセンスはMIT。

---

### 5. [istio/istio](https://github.com/istio/istio)

> Connect, secure, control, and observe services.

- Language: Go
- Stars: 38,586
- Forks: 8,481
- Stars in 1週間: 39
- Category: サービスメッシュ
- Keywords: `Istio` `サービスメッシュ` `Envoy` `Kubernetes` `マイクロサービス` `Ambient mesh`
- Summary source: README

#### README要約

- Istioは既存の分散アプリケーションに透過的に重ねられるオープンソースのサービスメッシュです。
- EnvoyサイドカープロキシやRust製の軽量ztunnel、制御プレーンIstiodで構成され、トラフィック管理、ポリシー適用、認証、テレメトリ収集を提供します。
- Kubernetesなどのクラスタ基盤上でマイクロサービス間通信の保護、接続、監視を行いたい開発者や運用者向けです。
- サービスコードの変更をほぼ不要とし、詳細な利用方法はistio.io、安定したライブラリ利用はistio/apiとistio/client-goに限定されます。

---

### 6. [Asymptote-Labs/agent-beacon](https://github.com/Asymptote-Labs/agent-beacon)

> The cross-harness, self-improving memory layer for AI agents. Join our community: https://discord.com/invite/zdNChS2fBu

- Language: Go
- Stars: 4,449
- Forks: 405
- Stars in 1週間: 485
- Category: AIエージェントメモリ
- Keywords: `AIエージェント` `メモリレイヤー` `クロスハーネス` `セッション履歴` `MCP` `ローカルファースト`
- Summary source: README

#### README要約

- BeaconはClaude Code、Cursor、Codex、OpenCodeなど20以上のハーネスに対応した、AIコーディングエージェント向けのオープンソース自己改善メモリレイヤーです。
- エージェントのセッション履歴を横断的に収集し、有用なワークフロー、修正、デバッグパターンを抽出して、将来のエージェントが再利用できる知識として蓄積します。
- 複数のAIツールを使う開発者やチームが、セッション終了後も知識を消失させず、ツール間で知見を複利効果的に蓄積・共有するために利用します。
- ローカルファースト設計でJSONL形式によるポータビリティを確保し、HomebrewやLinuxパッケージでインストール可能です。対話型セットアップではBeacon Cloudがデフォルトで選択されますが、明示的にローカル運用を選択できます。

---

### 7. [helm/helm](https://github.com/helm/helm)

> The Kubernetes Package Manager

- Language: Go
- Stars: 30,823
- Forks: 7,999
- Stars in 1週間: 276
- Category: Kubernetesパッケージマネージャー
- Keywords: `Kubernetes` `パッケージ管理` `Chart` `Go` `デプロイメント` `コンテナオーケストレーション`
- Summary source: README

#### README要約

- Helmは、事前設定されたKubernetesリソースのパッケージであるChartを管理するためのツールです。
- テンプレートをレンダリングしてKubernetes APIと通信し、アプリケーションのインストールやリリース管理を効率化します。
- Kubernetes上でアプリケーションをデプロイ・管理する開発者や運用者が、ローカル環境やCI/CDパイプラインで利用します。
- Releasesページからバイナリをダウンロードするか、Homebrewなどのパッケージマネージャーを使用してインストールします。

---

### 8. [ollama/ollama](https://github.com/ollama/ollama)

> Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.

- Language: Go
- Stars: 189,929
- Forks: 19,557
- Stars in 1週間: 979
- Category: ローカルLLM実行ツール
- Keywords: `LLM` `ローカル実行` `CLI` `REST API` `プライバシー` `Go`
- Summary source: README

#### README要約

- Ollamaは、オープンソースの大規模言語モデルをローカル環境やクラウドで手軽に実行・管理するためのツールです。
- CLI、REST API、Python/JavaScriptライブラリを通じてモデルの実行やチャットができ、llama.cppをバックエンドとして利用します。
- ローカルでプライバシーを保ちながらLLMを試したい開発者や、コーディング支援・AIアシスタント等のアプリに組み込みたいユーザー向けです。
- macOS・Windows・Linux・Docker向けのインストーラやスクリプトが用意され、公式・コミュニティ製の多彩な統合ツールと連携できます。

---

### 9. [grafana/loki](https://github.com/grafana/loki)

> Like Prometheus, but for logs.

- Language: Go
- Stars: 29,633
- Forks: 4,270
- Stars in 1週間: 324
- Category: ログ集約システム
- Keywords: `ログ集約` `Prometheus` `Grafana` `Kubernetes` `マルチテナント` `ラベルベース`
- Summary source: README

#### README要約

- LokiはPrometheusに着想を得た、水平スケーリング可能で高可用性を備えたマルチテナント型ログ集約システムです。
- ログ本文の全文インデックスを行わず、各ログストリームのラベルのみをインデックス化することで、運用を簡素化しコストを削減します。
- KubernetesのPodログ収集に特に適しており、Alloyでログを収集し、Grafanaでクエリと可視化を行います。
- Promtailは機能完成とみなされ、今後のログ収集開発はGrafana Alloyに移行します。Helmチャートは2026年3月16日にgrafana-community/helm-chartsへ移管されます。

---

### 10. [goharbor/harbor](https://github.com/goharbor/harbor)

> Harbor is a CNCF graduated open-source container registry to manage container images and other OCI artifacts securely with policies, role-based access control, vulnerability scans and signing.

- Language: Go
- Stars: 30,165
- Forks: 5,513
- Stars in 1週間: 333
- Category: コンテナレジストリ
- Keywords: `コンテナレジストリ` `OCI` `脆弱性スキャン` `RBAC` `CNCF` `Kubernetes`
- Summary source: README

#### README要約

- HarborはコンテナイメージやHelmチャートなどのOCIアーティファクトを安全に保存・署名・スキャンする、CNCF卒業のオープンソースクラウドネイティブレジストリです。
- ロールベースのアクセス制御、ポリシーベースのレプリケーション、脆弱性スキャン、LDAP/AD・OIDC連携、ガベージコレクション、監査ログ、RESTful APIなどの機能を備えています。
- コンテナランタイムやオーケストレーションプラットフォームを利用する組織や開発者が、セキュアなプライベートレジストリとして導入する用途に適しています。
- Docker ComposeやHelm Chart、Harbor Operatorでデプロイ可能ですが、mainブランチは不安定な場合があるため安定版リリースの利用が推奨されています。

---

### 11. [d2lang/d2](https://github.com/d2lang/d2)

> D2 is a modern diagram scripting language that turns text to diagrams.

- Language: Go
- Stars: 26,113
- Forks: 807
- Stars in 1週間: 90
- Category: ダイアグラム生成ツール
- Keywords: `ダイアグラム` `テキスト変換` `CLI` `Go` `ドキュメント` `SVG`
- Summary source: README

#### README要約

- D2はテキストから図を生成するモダンなダイアグラムスクリプト言語です。
- シンプルな記法で図を記述し、CLIでSVGなどにレンダリングでき、GoやJavaScript/TypeScriptのライブラリとしても利用可能です。
- ドキュメントやブログ、設計資料などで図をコードとして管理したい開発者や技術ライターに適しています。
- macOS/Linuxはインストールスクリプト、WindowsはMSIで導入でき、ブラウザ不要でサーバーサイドでも動作します。

---

### 12. [CarterPerez-dev/Cybersecurity-Projects](https://github.com/CarterPerez-dev/Cybersecurity-Projects)

> Building 70 Projects ranging from beginner to advanced so anyone can — learn from, build upon, use as a reference, or even copy directly. Owned by my cybersecurity company 👇

- Language: Go
- Stars: 10,039
- Forks: 1,484
- Stars in 1週間: 281
- Category: サイバーセキュリティ学習プロジェクト集
- Keywords: `サイバーセキュリティ` `学習プロジェクト` `ハンズオン` `認定ロードマップ` `Go` `Python`
- Summary source: README

#### README要約

- 初心者から上級者までを対象とした70のサイバーセキュリティプロジェクトを収録した学習リポジトリ。
- Foundations、Beginner、Intermediate、Advancedの4段階の難易度別に、完全なソースコードとドキュメントを提供する。
- SOCアナリストやペンテスターなどを目指す学習者が、実践的なツール構築を通じてスキルを習得するのに適している。
- AGPL 3.0ライセンスで公開されており、プロジェクトはPython、Go、C++など複数の言語で実装されている。

---

### 13. [derailed/k9s](https://github.com/derailed/k9s)

> 🐶 Kubernetes CLI To Manage Your Clusters In Style!

- Language: Go
- Stars: 35,279
- Forks: 2,411
- Stars in 1週間: 129
- Category: Kubernetes管理CLI
- Keywords: `Kubernetes` `CLI` `ターミナルUI` `クラスタ管理` `Go` `OSS`
- Summary source: README

#### README要約

- Kubernetesクラスタと対話するためのターミナルUIを提供するCLIツール。
- クラスタの変更を継続的に監視し、リソースの閲覧・管理コマンドを提供する。
- Kubernetes環境でアプリケーションを監視・操作したい開発者や運用者向け。
- Linux/macOS/Windowsに対応し、パッケージマネージャやDockerで導入可能。256色端末とKubernetes 1.28以降が推奨。

---

### 14. [Armur-Ai/Pentest-Swarm-AI](https://github.com/Armur-Ai/Pentest-Swarm-AI)

> Open-source autonomous AI pentester (the open-source XBOW alternative). A swarm of recon, exploit and report agents tests web apps and REST/GraphQL APIs, checks findings with non-LLM verification oracles, and runs on Claude, Gemini, OpenAI-compatible or local Ollama models. Go, AGPL-3.0, alpha.

- Language: Go
- Stars: 3,520
- Forks: 681
- Stars in 1週間: 128
- Category: セキュリティテスト自動化
- Keywords: `ペネトレーションテスト` `AIエージェント` `脆弱性検証` `セルフホスト` `XBOW代替` `AGPL-3.0`
- Summary source: README

#### README要約

- WebアプリやREST/GraphQL APIを対象に、AIエージェント群が自律的にペネトレーションテストを行うオープンソースのセルフホスト型プラットフォーム。
- 数十のエージェントが共有ブラックボードで協調し、非LLM検証オラクル（OOB/差分/タイミング）で発見を実証して証拠付きレポートを生成する。
- バグバウンティハンター、ペンテスター、セキュリティチーム、CI/CDでリリースをゲートしたいエンジニアリングチームなどを対象とする。
- Go製・AGPL-3.0・アルファ版で、Claude/Gemini/OpenAI互換/Ollama等のモデル上で動作。無料版は機能が意図的に制限され、所有・許可された資産のみテスト可能。

---

### 15. [syncthing/syncthing](https://github.com/syncthing/syncthing)

> Open Source Continuous File Synchronization

- Language: Go
- Stars: 91,591
- Forks: 5,667
- Stars in 1週間: 432
- Category: ファイル同期ツール
- Keywords: `ファイル同期` `オープンソース` `Go` `セキュリティ` `P2P` `MPLv2`
- Summary source: README

#### README要約

- Syncthingは2台以上のコンピュータ間でファイルを継続的に同期するオープンソースのプログラムです。
- データ損失からの保護と攻撃者に対するセキュリティを最優先し、使いやすさ・自動化・幅広い環境での動作を目標としています。
- 個人ユーザーが安全かつ簡単にファイル同期を行うことを主な用途とし、Windows・Mac・Linux向けのGUI実装も利用できます。
- Go製でソースからのビルドは「go run build.go」で行え、Dockerでの実行も可能、リリースバイナリはGPG署名されMPLv2ライセンスで提供されます。

---

### 16. [charmbracelet/vhs](https://github.com/charmbracelet/vhs)

> Your CLI home video recorder 📼

- Language: Go
- Stars: 21,642
- Forks: 513
- Stars in 1週間: 131
- Category: CLIデモ・録画ツール
- Keywords: `ターミナル録画` `GIF生成` `tapeファイル` `統合テスト` `ffmpeg` `Go`
- Summary source: README

#### README要約

- VHSはターミナル操作をコードとして記述し、GIFや動画として出力するCLIツールです。
- `.tape`ファイルにコマンドを記述して仮想端末を操作し、GIF・MP4・WebM・PNG連番などで出力できます。
- CLIツールのデモ作成や統合テスト、CIでのゴールデンファイル生成を行いたい開発者向けです。
- ffmpegのインストールが必須で、brew・pacman・scoop・Docker・go installなどで導入できます。

---

### 17. [k3s-io/k3s](https://github.com/k3s-io/k3s)

> Lightweight Kubernetes

- Language: Go
- Stars: 34,740
- Forks: 2,807
- Stars in 1週間: 131
- Category: コンテナオーケストレーション
- Keywords: `Kubernetes` `軽量` `エッジコンピューティング` `IoT` `単一バイナリ` `コンテナ`
- Summary source: README

#### README要約

- K3sは、本番環境対応の軽量なKubernetesディストリビューションで、100MB未満の単一バイナリとして提供されます。
- SQLite3をデフォルトのストレージバックエンドとし、ContainerdやFlannelなどのコンポーネントを単一のシンプルなランチャーにバンドルしています。
- エッジコンピューティング、IoT、CI、開発環境、ARMアーキテクチャ、組み込みKubernetesなどの用途に適しています。
- curlコマンドによるインストールスクリプトで簡単に導入でき、x86_64、armhf、arm64、s390xアーキテクチャをサポートしています。

---

### 18. [googleapis/mcp-toolbox](https://github.com/googleapis/mcp-toolbox)

> MCP Toolbox for Databases is an open source MCP server for databases.

- Language: Go
- Stars: 17,205
- Forks: 1,852
- Stars in 1週間: 151
- Category: データベースMCPサーバー
- Keywords: `MCP` `データベース` `AIエージェント` `Go` `NL2SQL` `OpenTelemetry`
- Summary source: README

#### README要約

- AIエージェントやIDEをエンタープライズデータベースに直接接続するオープンソースのMCPサーバー。
- 汎用ツールによる即時接続と、tools.yamlで定義するカスタムツール構築フレームワークの2つの機能を提供する。
- Gemini CLIやClaude CodeなどのMCPクライアントを使用する開発者や、本番環境で安全なAIツールを構築するエンジニア向け。
- npx、バイナリ、Dockerで実行可能。PostgreSQL、MySQL、BigQueryなど多様なデータベースをサポートする。

---

### 19. [FiloSottile/age](https://github.com/FiloSottile/age)

> A simple, modern and secure encryption tool (and Go library) with small explicit keys, no config options, and UNIX-style composability.

- Language: Go
- Stars: 24,919
- Forks: 712
- Stars in 1週間: 230
- Category: 暗号化ツール
- Keywords: `ファイル暗号化` `ポスト量子暗号` `CLIツール` `Goライブラリ` `age-keygen` `SSH鍵対応`
- Summary source: README

#### README要約

- ageはシンプルでモダン、かつ安全なファイル暗号化ツール・フォーマット・Goライブラリです。
- 明示的な鍵、ポスト量子暗号、設定不要の設計、UNIXスタイルのパイプ連携を特徴とし、age-keygenで鍵を生成して暗号化・復号を行います。
- CLIユーザー、Go開発者、セキュアなファイル暗号化を必要とするユーザー向けで、SSH鍵やYubiKeyなどのハードウェアトークンもサポートします。
- Homebrew、apt、wingetなど各種パッケージマネージャーやGo installで導入可能で、v1.4.0以降はレガシー非PQ鍵の使用に警告が出るため新規ポスト量子鍵への移行が推奨されます。

---

### 20. [microsoft/TypeScript](https://github.com/microsoft/TypeScript)

> TypeScript is a superset of JavaScript that compiles to clean JavaScript output.

- Language: Go
- Stars: 112,033
- Forks: 14,369
- Stars in 1週間: 124
- Category: プログラミング言語
- Keywords: `TypeScript` `JavaScript` `型システム` `コンパイラ` `Microsoft` `オープンソース`
- Summary source: README

#### README要約

- TypeScriptはアプリケーション規模のJavaScript開発のための言語です。
- JavaScriptにオプションの型を追加し、読みやすく標準準拠のJavaScriptにコンパイルします。
- 大規模なJavaScriptアプリケーションを開発する開発者を対象とし、あらゆるブラウザ、ホスト、OSで動作します。
- npm install -D typescriptでインストールでき、ナイトリービルドはtypescript@nextで利用可能です。

---

### 21. [hashicorp/terraform](https://github.com/hashicorp/terraform)

> Terraform enables you to safely and predictably create, change, and improve infrastructure. It is a source-available tool that codifies APIs into declarative configuration files that can be shared amongst team members, treated as code, edited, reviewed, and versioned.

- Language: Go
- Stars: 50,473
- Forks: 10,574
- Stars in 1週間: 104
- Category: インフラストラクチャ管理
- Keywords: `Infrastructure as Code` `IaC` `クラウドインフラ` `自動化` `Go` `HashiCorp`
- Summary source: README

#### README要約

- Terraformはインフラストラクチャを安全かつ効率的に構築、変更、バージョン管理するためのツールです。
- Infrastructure as Codeを実現し、実行計画の生成、リソースグラフによる依存関係の可視化、変更の自動化などの機能を提供します。
- 既存のクラウドプロバイダーやカスタムの社内ソリューションを管理したい開発者やインフラエンジニアを対象としています。
- このリポジトリはTerraformコアのみを含み、プロバイダーはプラグインとして実装され、Terraform Registryから自動ダウンロードされます。

---
