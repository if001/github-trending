+++
title = 'GitHub Trending 1週間レポート (go) - 2026/12/26'
date = 2026-12-26T00:55:16.724Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'go']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月26日 0:55:16
- Language: go
- Date range: 1週間
- 対象リポジトリ数: 23
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/go?since=weekly)

## 今回のTrendingの傾向

> Go言語製のインフラ・セキュリティ・ローカルAIツールが中心で、プライバシー重視のローカル実行基盤への関心が高まっている

- 全23リポジトリがGo言語で書かれており、言語分布が完全にGoに集中している
- ローカルAI実行環境（Ollama、LocalAI）とプライバシー重視のファームウェア（techo5）が高いスター数を獲得している
- コンテナ・Kubernetes関連のインフラツール（Kubernetes、containerd、Podman、etcd、Istio、Traefik）が多数ランクインしている
- セキュリティスキャナ（Trivy、betterleaks）やAIペンテスト（Pentest-Swarm-AI）などセキュリティ関連ツールが複数登場している
- 分散SQLデータベース（CockroachDB、TiDB）や可観測性（Grafana）など、クラウドネイティブなデータ基盤も存在感を示している

### 主なテーマ

- **ローカルAI・プライバシー重視の実行基盤**: Ollama（910スター）とLocalAI（230スター）はいずれもクラウドを介さずローカルでLLMやマルチモーダルモデルを実行するツールで、プライバシーを前面に打ち出している。techo5（996スター）もAmazonクラウドを排除しHome Assistantでローカル音声アシスタントを実現するファームウェアであり、データを外部に送らない構成への関心の高さがうかがえる。（`ollama/ollama`、`mudler/LocalAI`、`HuskerMinion/techo5`）
- **コンテナ・Kubernetesエコシステム**: Kubernetes本体に加え、コンテナランタイムのcontainerd、デーモンレスなコンテナ管理のPodman、分散KVストアのetcd、サービスメッシュのIstio、リバースプロキシのTraefikと、クラウドネイティブ基盤を構成するレイヤーごとのツールが幅広くランクインしている。（`kubernetes/kubernetes`、`containerd/containerd`、`podman-container-tools/podman`、`etcd-io/etcd`、`istio/istio`、`traefik/traefik`）
- **セキュリティスキャン・攻撃防御ツール**: Trivy（405スター）は脆弱性・SBOM・シークレット・IaC設定ミスを横断的にスキャンし、betterleaksはシークレット漏洩検出と失効処理に特化している。Pentest-Swarm-AIはAIエージェントのスウォームによる自律ペンテストという新しいアプローチで、防御・攻撃両面のセキュリティ自動化がテーマとして並立している。（`aquasecurity/trivy`、`betterleaks/betterleaks`、`Armur-Ai/Pentest-Swarm-AI`）
- **分散データベース・データ基盤**: CockroachDBとTiDBはいずれも水平スケーリングとACIDトランザクションを備えた分散SQLデータベースで、TiDBはHTAPとベクトル検索も謳う。Grafanaは複数データソースの可観測性プラットフォームとして、これらのデータ基盤の監視・可視化を補完する位置づけにある。（`cockroachdb/cockroach`、`pingcap/tidb`、`grafana/grafana`）
- **開発者向け基盤・ユーティリティ**: Go言語本体や静的サイトジェネレーターのHugo、セルフホストGitサービスのGitea、IaCのTerraform、クラウドストレージ同期のrclone、WebフレームワークのFiberなど、開発者が日常的に使う基盤ツールが安定してスターを集めている。（`golang/go`、`gohugoio/hugo`、`go-gitea/gitea`、`hashicorp/terraform`、`rclone/rclone`、`gofiber/fiber`）

### 補足的な観察

- スター数の上位はtecho5（996）、Ollama（910）、golang/go（412）、Trivy（405）で、ローカルAI・プライバシー系とセキュリティ系が目立つ
- 全23リポジトリの言語がGoであり、インフラ・CLI系ツールにおけるGoの支配的な地位が反映されている
- Kubernetes関連だけでkubernetes、containerd、etcd、Istio、Traefik、Podmanの6件が含まれ、単一エコシステムとして最大の塊を形成している
- Pentest-Swarm-AIやgo-whatsapp-web-multideviceのMCP対応など、AIエージェント連携を意識したツールが新規プロジェクトに見られる

### 言語分布

| Language | Repositories |
|---|---:|
| Go | 23 |

## Repository一覧

### 1. [HuskerMinion/techo5](https://github.com/HuskerMinion/techo5)

> Open firmware for Amazon Echo Shows, the Echo Spot and other smart displays: Alpine Linux instead of Fire OS, no Alexa. A local Home Assistant voice satellite with its own touch screen, on-device wake word and signed A/B updates.

- Language: Go
- Stars: 2,240
- Forks: 250
- Stars in 1週間: 996
- Category: スマートホームファームウェア
- Keywords: `Home Assistant` `Alpine Linux` `Echo Show` `音声アシスタント` `オープンファームウェア` `プライバシー`
- Summary source: README

#### README要約

- Amazon Echo ShowやEcho Spotなどのスマートディスプレイを、Fire OS/Alexaの代わりにAlpine Linuxで動作させるオープンファームウェアです。
- 音声はAmazonクラウドではなく自前のHome Assistantに送られ、オンデバイスのウェイクワード検出、署名付きA/Bアップデート、タッチスクリーンUIを備えています。
- Home Assistantユーザーがローカル音声アシスタント、音楽再生、アラーム、ダッシュボード表示などをEchoデバイス上でプライベートに利用するのに適しています。
- 対応デバイスはEcho Show 5/8、Echo Spot、Echo Dot各世代などで、一部機種はBluetooth未対応などの制限があり、MITライセンスで提供されます。

---

### 2. [gohugoio/hugo](https://github.com/gohugoio/hugo)

> The world’s fastest framework for building websites.

- Language: Go
- Stars: 91,052
- Forks: 8,494
- Stars in 1週間: 316
- Category: 静的サイトジェネレーター
- Keywords: `Go` `静的サイト` `高速` `テンプレート` `アセットパイプライン` `多言語対応`
- Summary source: README

#### README要約

- HugoはGo言語で書かれた高速かつ柔軟な静的サイトジェネレーターです。
- 高度なテンプレートシステムと高速なアセットパイプラインにより、サイト全体を数秒でレンダリングします。
- 企業サイト、ドキュメントサイト、ポートフォリオ、ブログなど多様な用途に利用できます。
- プリビルドバイナリやパッケージマネージャーからインストール可能で、ソースからビルドする場合はGo 1.27.0以降が必要です。

---

### 3. [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes)

> Production-Grade Container Scheduling and Management

- Language: Go
- Stars: 127,853
- Forks: 44,611
- Stars in 1週間: 259
- Category: コンテナオーケストレーション
- Keywords: `Kubernetes` `コンテナ` `オーケストレーション` `Go` `CNCF` `マイクロサービス`
- Summary source: README

#### README要約

- Kubernetesは、複数のホストにまたがるコンテナ化されたアプリケーションを管理するためのオープンソースシステムです。
- アプリケーションのデプロイ、メンテナンス、スケーリングのための基本的なメカニズムを提供します。
- コンテナ技術やマイクロサービスを運用する開発者や企業が対象で、CNCFによってホストされています。
- 利用開始には公式ドキュメントを参照し、ライブラリとしての使用は公開コンポーネントのみがサポートされています。

---

### 4. [go-gitea/gitea](https://github.com/go-gitea/gitea)

> Git with a cup of tea! Painless self-hosted all-in-one software development service, including Git hosting, code review, team collaboration, package registry and CI/CD

- Language: Go
- Stars: 59,844
- Forks: 7,578
- Stars in 1週間: 175
- Category: 開発ツール
- Keywords: `Gitホスティング` `コードレビュー` `CI/CD` `セルフホスト` `Go言語` `チームコラボレーション`
- Summary source: README

#### README要約

- Giteaは、Gitホスティング、コードレビュー、チームコラボレーション、パッケージレジストリ、CI/CDを含む、セルフホスト型のオールインワンソフトウェア開発サービスです。
- Go言語で書かれており、Linux、macOS、Windowsなど、Goがサポートするすべてのプラットフォームとアーキテクチャで動作します。
- GitHub Actionsを再利用できるCI/CD機能や、プロジェクトカンバン、Wiki、問題追跡など、開発チームに必要な機能を統合的に提供します。
- Dockerなどのコンテナを使って手軽にデプロイでき、公式ドキュメントも充実しているため、容易にセットアップが可能です。

---

### 5. [aquasecurity/trivy](https://github.com/aquasecurity/trivy)

> Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more

- Language: Go
- Stars: 41,381
- Forks: 1,132
- Stars in 1週間: 405
- Category: セキュリティスキャナ
- Keywords: `脆弱性スキャン` `SBOM` `コンテナセキュリティ` `Kubernetes` `IaC` `シークレット検出`
- Summary source: README

#### README要約

- Trivyはコンテナイメージ、ファイルシステム、Gitリポジトリ、VMイメージ、Kubernetesをスキャンできる包括的なセキュリティスキャナです。
- OSパッケージや依存関係のSBOM、既知の脆弱性（CVE）、IaCの問題や設定ミス、機密情報やシークレット、ソフトウェアライセンスを検出します。
- DevOpsエンジニアやセキュリティ担当者がCI/CDパイプラインや開発環境でセキュリティチェックを行う用途に適しています。
- brewやDocker、バイナリダウンロードで導入可能で、GitHub ActionsやKubernetes operator、VS Code拡張など豊富な統合が用意されています。

---

### 6. [skydive-project/skydive](https://github.com/skydive-project/skydive)

> An open source real-time network topology and protocols analyzer

- Language: Go
- Stars: 3,322
- Forks: 499
- Stars in 1週間: 237
- Category: ネットワーク解析
- Keywords: `ネットワークトポロジー` `フロー解析` `リアルタイム` `Elasticsearch` `Gremlin` `SDN`
- Summary source: README

#### README要約

- Skydiveはネットワークインフラで何が起きているかを包括的に把握するための、オープンソースのリアルタイムネットワークトポロジーおよびプロトコルアナライザーです。
- エージェントがトポロジー情報とフローを収集して中央エージェントに転送し、Elasticsearchに保存します。SDN非依存ですが、トポロジーとフロー情報を強化するSDNドライバーを提供します。
- VMやコンテナ基盤を対象とし、分散環境でのトポロジーとフローの履歴管理、パス追跡、Gremlinによる統合クエリ、Web/CLI/REST APIを備え、OpenStack、Docker、OpenContrail、Kubernetesへのコネクターを提供します。
- 単一バイナリのall-in-oneモード、Helm、Docker、Docker Composeで導入でき、ブラウザーでlocalhost:8082のWeb UIにアクセスします。ライセンスはApache License 2.0です。

---

### 7. [ollama/ollama](https://github.com/ollama/ollama)

> Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models.

- Language: Go
- Stars: 191,405
- Forks: 19,892
- Stars in 1週間: 910
- Category: ローカルLLM実行環境
- Keywords: `Ollama` `ローカルLLM` `REST API` `llama.cpp` `Go` `プライバシー`
- Summary source: README

#### README要約

- Ollamaはオープンモデルをローカルまたはクラウドでプライバシーを保ちながら実行するためのツールです。
- CLI、REST API、Python/JavaScriptライブラリを提供し、llama.cppをバックエンドとして利用します。
- Claude CodeやOpenClawなどのコーディングエージェントやAIアシスタントとの連携を求める開発者が対象です。
- macOS、Windows、Linux、Docker向けのインストール方法が用意されており、公式ライブラリも利用可能です。

---

### 8. [betterleaks/betterleaks](https://github.com/betterleaks/betterleaks)

> Find leaked secrets everywhere.

- Language: Go
- Stars: 3,706
- Forks: 287
- Stars in 1週間: 212
- Category: セキュリティスキャナー
- Keywords: `シークレット検出` `Go` `CLI` `Expr設定` `トークン失効` `CI/CD`
- Summary source: README

#### README要約

- Betterleaksはファイルシステム、Gitリポジトリ、コンテナイメージなどから漏洩したシークレットを検出するGo製スキャナーです。
- Exprベースの設定でフィルタリング、検証、分析、失効ロジックを定義でき、検出した認証情報の有効性確認や権限分析、プロバイダーへの失効要求まで実行できます。
- CLIツールとしてCIパイプラインでの利用や、Go SDK・Python・C/Rustバインディングによるアプリケーションへの組み込みに対応しています。
- Homebrew、pip、Docker、go installなどで導入可能で、本番利用ではアップグレード時の安定性のため独自設定の維持が推奨されています。

---

### 9. [hashicorp/terraform](https://github.com/hashicorp/terraform)

> Terraform enables you to safely and predictably create, change, and improve infrastructure. It is a source-available tool that codifies APIs into declarative configuration files that can be shared amongst team members, treated as code, edited, reviewed, and versioned.

- Language: Go
- Stars: 50,620
- Forks: 10,603
- Stars in 1週間: 144
- Category: インフラ管理ツール
- Keywords: `Infrastructure as Code` `実行計画` `リソースグラフ` `変更自動化` `プラグイン` `Go`
- Summary source: README

#### README要約

- Terraformはインフラを安全かつ効率的に構築・変更・バージョン管理するためのツールです。
- Infrastructure as Code、実行計画、リソースグラフ、変更自動化の機能を提供します。
- 既存の主要サービスプロバイダーや社内カスタムソリューションを管理する運用者や開発者向けです。
- このリポジトリはTerraformコアのみを含み、プロバイダーはプラグインとして実装され、ライセンスはBusiness Source License 1.1です。

---

### 10. [golang/go](https://github.com/golang/go)

> The Go programming language

- Language: Go
- Stars: 138,554
- Forks: 19,600
- Stars in 1週間: 412
- Category: プログラミング言語
- Keywords: `Go` `オープンソース` `プログラミング言語` `BSDライセンス` `Golang`
- Summary source: README

#### README要約

- Goは、シンプルで信頼性が高く効率的なソフトウェアを簡単に構築できるオープンソースのプログラミング言語です。
- 公式のGitリポジトリはgo.googlesource.comにあり、GitHubのgolang/goはそのミラーとして提供されています。
- バイナリ配布はgo.dev/dlから入手でき、対応するOSやアーキテクチャがない場合はソースからインストールできます。
- 貢献する場合はgo.dev/doc/contributeのガイドラインを読み、バグ報告や提案はissue trackerで行い、質問はWikiの案内に従ってください。

---

### 11. [podman-container-tools/podman](https://github.com/podman-container-tools/podman)

> Podman: A tool for managing OCI containers and pods.

- Language: Go
- Stars: 33,608
- Forks: 3,541
- Stars in 1週間: 85
- Category: コンテナ管理ツール
- Keywords: `OCIコンテナ` `ポッド管理` `Docker互換` `rootless` `デーモンレス` `Go`
- Summary source: README

#### README要約

- PodmanはOCIコンテナとポッドを管理するためのツールです。
- コンテナ、イメージ、ボリューム、ポッドのライフサイクルを管理し、Docker互換のCLIとREST APIを提供します。
- Linux上で動作し、MacやWindowsでは仮想マシン経由で利用でき、root権限なしでも実行可能です。
- デーモンを必要とせず、セキュリティとリソース効率を向上させた設計になっています。

---

### 12. [Armur-Ai/Pentest-Swarm-AI](https://github.com/Armur-Ai/Pentest-Swarm-AI)

> Open-source autonomous AI pentester (the open-source XBOW alternative). A swarm of recon, exploit and report agents tests web apps and REST/GraphQL APIs, checks findings with non-LLM verification oracles, and runs on Claude, Gemini, OpenAI-compatible or local Ollama models. Go, AGPL-3.0, alpha.

- Language: Go
- Stars: 3,831
- Forks: 761
- Stars in 1週間: 189
- Category: セキュリティテストツール
- Keywords: `AIペンテスト` `スウォームエージェント` `脆弱性検証` `XBOW代替` `オープンソース` `Go言語`
- Summary source: README

#### README要約

- オープンソースの自律型AIペネトレーションテストツールで、XBOWの代替として開発されました。
- 複数のAIエージェントがスウォームとして連携し、WebアプリやREST/GraphQL APIの脆弱性を検出・実証します。非LLM検証オラクルで発見を確認し、Claude、Gemini、OpenAI互換、ローカルOllamaモデルで動作します。
- バグバウンティハンター、セキュリティ研究者、ペンテスター、CTFプレイヤー、企業チームを対象としています。
- Go言語で書かれ、AGPL-3.0ライセンスの下で提供されるアルファ版です。npm、Homebrew、Go、Dockerなどでインストール可能です。

---

### 13. [traefik/traefik](https://github.com/traefik/traefik)

> The Cloud Native Application Proxy

- Language: Go
- Stars: 66,180
- Forks: 6,428
- Stars in 1週間: 186
- Category: リバースプロキシ
- Keywords: `リバースプロキシ` `ロードバランサー` `マイクロサービス` `Docker` `Kubernetes` `自動設定`
- Summary source: README

#### README要約

- Traefikは、マイクロサービスのデプロイを容易にするモダンなHTTPリバースプロキシ兼ロードバランサーです。
- DockerやKubernetesなどのオーケストレーターと連携し、設定を自動的かつ動的に行い、再起動なしで設定を更新します。
- Let's EncryptによるHTTPS化、複数の負荷分散アルゴリズム、サーキットブレーカー、メトリクス収集などの機能を提供します。
- 単一のバイナリファイルまたは公式Dockerイメージとして提供され、Web UIやREST APIを通じて管理できます。

---

### 14. [istio/istio](https://github.com/istio/istio)

> Connect, secure, control, and observe services.

- Language: Go
- Stars: 38,637
- Forks: 8,523
- Stars in 1週間: 48
- Category: サービスメッシュ
- Keywords: `Istio` `Envoy` `Kubernetes` `マイクロサービス` `トラフィック管理` `セキュリティ`
- Summary source: README

#### README要約

- Istioは既存の分散アプリケーションに透過的に重ねられるオープンソースのサービスメッシュです。
- EnvoyサイドカープロキシやRust製の軽量データプレーンZtunnel、コントロールプレーンのIstiodで構成されます。
- マイクロサービス間のトラフィック管理、ポリシー適用、テレメトリ集約を行う開発者や運用者向けです。
- Kubernetesなどのクラスタ管理基盤上で動作し、サービスコードの変更をほぼ不要にします。

---

### 15. [containerd/containerd](https://github.com/containerd/containerd)

> An open and reliable container runtime

- Language: Go
- Stars: 21,659
- Forks: 4,309
- Stars in 1週間: 63
- Category: コンテナランタイム
- Keywords: `containerd` `コンテナランタイム` `CNCF` `Kubernetes` `CRI` `OCI`
- Summary source: README

#### README要約

- containerdはシンプルさ、堅牢性、移植性を重視した業界標準のコンテナランタイムです。
- LinuxおよびWindowsのデーモンとして動作し、イメージ転送・ストレージ、コンテナ実行・監視、低レベルのストレージとネットワーク接続など、コンテナライフサイクル全体を管理します。
- 開発者やエンドユーザーが直接使用するのではなく、より大きなシステムに組み込まれることを想定して設計されており、KubernetesのCRIプラグインとしても利用できます。
- CNCFのgraduatedプロジェクトで、Linuxでは最小4.xカーネルが推奨され、runcが必要です。ナイトリービルドは本番環境での使用が推奨されていません。

---

### 16. [etcd-io/etcd](https://github.com/etcd-io/etcd)

> Distributed reliable key-value store for the most critical data of a distributed system

- Language: Go
- Stars: 52,858
- Forks: 10,710
- Stars in 1週間: 116
- Category: 分散キーバリューストア
- Keywords: `Go` `Raft` `分散システム` `gRPC` `TLS` `Kubernetes`
- Summary source: README

#### README要約

- 分散システムの最重要データ向けに設計された、分散型の高信頼キーバリューストアです。
- Raftコンセンサスアルゴリズムで高可用な複製ログを管理し、gRPC API、自動TLS、クライアント証明書認証を提供します。
- Kubernetesなどと組み合わせて本番環境で利用され、設定情報やメタデータの共有が必要なシステム運用者に適しています。
- OSX/Linux/Windows/Docker向けのビルド済みバイナリで導入可能ですが、mainブランチは不安定なため安定版はリリースページを参照してください。

---

### 17. [mudler/LocalAI](https://github.com/mudler/LocalAI)

> LocalAI is the open-source AI engine. Run any model - LLMs, vision, voice, image, video - on any hardware. No GPU required.

- Language: Go
- Stars: 51,147
- Forks: 4,742
- Stars in 1週間: 230
- Category: ローカルAI推論エンジン
- Keywords: `OpenAI互換API` `ローカルLLM` `マルチモーダル` `GPU不要` `Docker` `MITライセンス`
- Summary source: README

#### README要約

- LocalAIは、チャット・画像・音声・動画などのオープンモデルを自分のマシン上で実行できるオープンソースのAIエンジンです。
- OpenAIおよびAnthropic形式のAPIを提供し、80以上のバックエンドでテキスト、視覚、音声認識、音声合成、画像・動画生成、埋め込み、リランキングなどを扱えます。
- GPUなしのCPUのみの環境からNVIDIA、AMD、Intel、Apple Silicon、Vulkan、Jetsonまで幅広いハードウェアに対応し、チーム向けのチャット、エージェント、プロジェクト管理機能も備えます。
- インストールスクリプト、Docker Compose、デスクトップアプリ（macOS/Linux、Windowsは実験的）で導入でき、MITライセンスですが名称・ロゴ・マスコットは別途権利が留保されています。

---

### 18. [cockroachdb/cockroach](https://github.com/cockroachdb/cockroach)

> CockroachDB — the cloud native, distributed SQL database designed for high availability, effortless scale, and control over data placement.

- Language: Go
- Stars: 32,746
- Forks: 4,207
- Stars in 1週間: 81
- Category: 分散SQLデータベース
- Keywords: `分散SQL` `水平スケーリング` `ACIDトランザクション` `高可用性` `PostgreSQL互換` `クラウドネイティブ`
- Summary source: README

#### README要約

- CockroachDBは、トランザクション対応で強整合性のあるキーバリューストア上に構築されたクラウドネイティブな分散SQLデータベースです。
- 水平スケーリング、ディスク・マシン・ラック・データセンター障害からの自動復旧、強整合性ACIDトランザクション、SQL APIを提供します。
- データ集約型のモダンアプリケーションを構築・スケール・管理したい開発者や組織を対象としています。
- PostgreSQLワイヤープロトコル対応のドライバで接続可能で、CockroachCloud、手動、クラウド、オーケストレーションによるデプロイが選べます。

---

### 19. [pingcap/tidb](https://github.com/pingcap/tidb)

> TiDB is built for agentic workloads that grow unpredictably, with ACID guarantees and native support for transactions, analytics, and vector search. No data silos. No noisy neighbors. No infrastructure ceiling.

- Language: Go
- Stars: 40,888
- Forks: 6,372
- Stars in 1週間: 63
- Category: 分散SQLデータベース
- Keywords: `TiDB` `分散SQL` `HTAP` `MySQL互換` `Kubernetes` `ACID`
- Summary source: README

#### README要約

- TiDBは、高可用性・水平/垂直スケーラビリティ・強整合性・高性能を目的としたオープンソースのクラウドネイティブ分散SQLデータベースです。
- 2フェーズコミットによる分散トランザクションでACIDを保証し、Raftによる自動フェイルオーバー、TiKVとTiFlashによるHTAP、MySQL 8.0互換を提供します。
- パブリッククラウド、オンプレミス、Kubernetes上で運用したいユーザーや、MySQL互換のままアプリを移行したい開発者、分析とトランザクションを併用したい用途に向いています。
- 導入はローカルテストクラスタ、TiDB OperatorによるKubernetesデプロイ、または無料プランのあるTiDB Cloudから始められ、ライセンスはApache 2.0です。

---

### 20. [aldinokemal/go-whatsapp-web-multidevice](https://github.com/aldinokemal/go-whatsapp-web-multidevice)

> GOWA - WhatsApp REST API with support for UI, Voice & Video Call, Webhooks, Multi Account, MCP, and Chatwoot. Built with Golang for efficient memory use.

- Language: Go
- Stars: 5,354
- Forks: 1,309
- Stars in 1週間: 125
- Category: WhatsApp API
- Keywords: `WhatsApp` `REST API` `Go` `MCP` `Webhook` `マルチアカウント`
- Summary source: README

#### README要約

- GOWAはGo言語で構築されたWhatsApp REST APIサーバーで、効率的なメモリ使用を特徴とする。
- UIダッシュボード、音声・ビデオ通話、Webhook、マルチアカウント、MCP（Model Context Protocol）、Chatwoot連携をサポートする。
- WhatsApp自動化やAIエージェント統合を必要とする開発者や企業向けで、メッセージ送信、スケジュール送信、CSV Blastなどの機能を提供する。
- Docker、ARM/AMD64バイナリで導入可能だが、非公式プロジェクトであり、本番環境では公式WhatsApp Business Platformの使用が推奨される。

---

### 21. [rclone/rclone](https://github.com/rclone/rclone)

> "rsync for cloud storage" - Google Drive, S3, Dropbox, Backblaze B2, One Drive, Swift, Hubic, Wasabi, Google Cloud Storage, Azure Blob, Azure Files, Yandex Files

- Language: Go
- Stars: 61,957
- Forks: 5,943
- Stars in 1週間: 195
- Category: クラウドストレージ同期ツール
- Keywords: `クラウドストレージ` `同期` `rsync` `コマンドライン` `暗号化` `Go`
- Summary source: README

#### README要約

- Rcloneは「クラウドストレージ版rsync」と呼ばれる、異なるクラウドストレージ間でファイルやディレクトリを同期するコマンドラインプログラムです。
- MD5/SHA-1ハッシュによる整合性確認、タイムスタンプ保持、一方向同期・双方向同期（bisync）、暗号化、圧縮、FUSEマウントなどの機能を備えています。
- Google Drive、S3、Dropbox、OneDriveなど多数のクラウドストレージやローカルファイルシステム間でデータを移行・バックアップしたいユーザー向けです。
- MITライセンスのフリーソフトウェアで、公式サイトからインストール方法やドキュメントを参照して導入します。

---

### 22. [grafana/grafana](https://github.com/grafana/grafana)

> The open and composable observability and data visualization platform. Visualize metrics, logs, and traces from multiple sources like Prometheus, Loki, Elasticsearch, InfluxDB, Postgres and many more.

- Language: Go
- Stars: 78,581
- Forks: 15,124
- Stars in 1週間: 177
- Category: オブザーバビリティ・可視化プラットフォーム
- Keywords: `Grafana` `監視` `ダッシュボード` `メトリクス可視化` `アラート` `マルチデータソース`
- Summary source: README

#### README要約

- Grafanaは、メトリクス、ログ、トレースを複数のデータソースから可視化するオープンソースの監視・オブザーバビリティプラットフォームです。
- 柔軟なグラフ描画、テンプレート変数による動的ダッシュボード、アドホッククエリによるデータ探索、アラート通知、複数データソースの混在表示などの機能を備えています。
- Prometheus、Loki、Elasticsearch、InfluxDB、Postgresなど多様なデータソースを利用するチームが、ダッシュボードを作成・共有しデータドリブンな文化を育む用途に適しています。
- 公式サイトやインストールガイドから導入でき、play.grafana.orgで動作を確認可能です。ライセンスはAGPL-3.0-onlyで、一部例外はLICENSING.mdを参照してください。

---

### 23. [gofiber/fiber](https://github.com/gofiber/fiber)

> ⚡️ Express inspired web framework written in Go

- Language: Go
- Stars: 41,199
- Forks: 2,209
- Stars in 1週間: 130
- Category: Webフレームワーク
- Keywords: `Go` `Express` `Fasthttp` `高性能` `ゼロアロケーション` `ミドルウェア`
- Summary source: README

#### README要約

- FiberはGo言語向けのExpress風Webフレームワークで、Fasthttpを基盤とした高速なHTTPエンジンを採用しています。
- ゼロメモリアロケーション設計で高パフォーマンスを実現し、ルーティング、ミドルウェア、WebSocket、テンプレートエンジンなどの機能を提供します。
- Node.jsからGoへ移行する開発者や、Expressの使いやすさとGoの性能を求めるWebアプリケーション・マイクロサービス開発者を対象としています。
- Go 1.26以上が必要で、コンテキスト値はハンドラー内でのみ使用し、ハンドラー終了後は参照を保持しないよう注意が必要です。

---
