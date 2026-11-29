+++
title = 'GitHub Trending 1週間レポート (python) - 2026/11/29'
date = 2026-11-29T01:55:41.480Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'python']
+++

# GitHub Trending レポート

- 取得日時: 2026年11月29日 1:55:41
- Language: python
- Date range: 1週間
- 対象リポジトリ数: 15
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/python?since=weekly)

## 今回のTrendingの傾向

> Claude Code向けAgent Skillsのエコシステムが急拡大し、リサーチ・動画編集・投資・セキュリティなど実務特化型スキルがトレンドを席巻している

- 一覧15件中8件以上がClaude CodeやAgent Skillsに関連するプロジェクトで、Anthropic公式のanthropics/skills（3,625スター）を中心にスキルエコシステムが形成されている
- 最もスターを集めたのはelementalsouls/Claude-BugHunter（11,632スター）で、バグハンティング特化のスキルバンドルという実務特化型が突出した人気を示した
- AI動画クリップ生成ツールが3件（supoclip、autoclip、ffmpeg-skill）ランクインし、OpusClip代替のオープンソース化とローカル処理への需要が顕在化している
- 全リポジトリの言語がPythonで統一されており、AIエージェント関連ツールの実装言語としてPythonが支配的な状況にある
- mvanhorn/last30days-skill（5,043スター）やzhouxiaoka/autoclip（5,360スター）など、特定用途に特化したツールが汎用フレームワークを上回るスター獲得を見せた

### 主なテーマ

- **Claude Agent Skillsエコシステムの拡大**: Anthropic公式のanthropics/skills（3,625スター）を筆頭に、ComposioHQ/awesome-claude-skills（567スター）のキュレーションリスト、davila7/claude-code-templates（212スター）のコンポーネントカタログと、スキルの作成・発見・導入を支える基盤レイヤーが同時にランクイン。SKILL.md形式の標準化とnpxでの導入容易性がエコシステム拡大を後押ししている（`anthropics/skills`、`ComposioHQ/awesome-claude-skills`、`davila7/claude-code-templates`）
- **実務特化型AIスキルの台頭**: mvanhorn/last30days-skill（5,043スター）がマルチプラットフォーム横断リサーチ、tradermonty/claude-trading-skills（1,279スター）が投資ワークフロー、elementalsouls/Claude-BugHunter（11,632スター）がバグハンティングと、特定の職務領域に深く特化したスキルが高いスターを獲得。汎用ツールよりも即戦力となる垂直特化型が求められている（`mvanhorn/last30days-skill`、`tradermonty/claude-trading-skills`、`elementalsouls/Claude-BugHunter`）
- **AI動画クリップ生成のオープンソース化**: zhouxiaoka/autoclip（5,360スター）、FujiwaraChoki/supoclip（343スター）、kajisho5/ffmpeg-skill（3,065スター）の3件がランクインし、いずれもOpusClip代替やローカル処理を標榜。サブスクリプション不要・APIキー不要のローカルファースト設計が共通しており、クラウド課金型サービスへの対抗軸としてオープンソースが選択されている（`zhouxiaoka/autoclip`、`FujiwaraChoki/supoclip`、`kajisho5/ffmpeg-skill`）
- **AIセキュリティとレッドチーミング**: microsoft/PyRIT（162スター）がMicrosoft製のAIレッドチーミングツールキットとして生成AIの脆弱性テストを自動化し、elementalsouls/Claude-BugHunter（11,632スター）が681件の公開レポートパターンを収録したバグハンティング支援を提供。soxoj/maigret（293スター）のOSINT調査も含め、AI時代のセキュリティテスト需要が顕在化している（`microsoft/PyRIT`、`elementalsouls/Claude-BugHunter`、`soxoj/maigret`）
- **LLM学習・分析の民主化**: jingyaogong/minimind（4,565スター）が64MパラメータのLLMを2時間でゼロから学習できるフレームワークとして個人GPUでの再現を可能にし、ZhuLinsen/daily_stock_analysis（1,608スター）がLLMによる多市場株式分析をGitHub Actionsで無料運用可能にした。大規模インフラ不要でLLMを活用したい個人開発者・投資家のニーズに応えている（`jingyaogong/minimind`、`ZhuLinsen/daily_stock_analysis`）

### 補足的な観察

- 全15リポジトリの言語がPythonで統一されており、AIエージェント・スキル開発におけるPythonの支配的な地位が確認できる
- スター獲得数の上位3件はelementalsouls/Claude-BugHunter（11,632）、zhouxiaoka/autoclip（5,360）、mvanhorn/last30days-skill（5,043）で、いずれも特定用途に特化した実務ツールである
- andrewyng/openworker（148スター）やmicrosoft/PyRIT（162スター）など著名人・大企業発のプロジェクトが必ずしも高スターを獲得していない点は、実用性重視のトレンドを示唆している
- MCP（Model Context Protocol）対応がkajisho5/ffmpeg-skill、zhouxiaoka/autoclip、PostHog/posthog、davila7/claude-code-templatesなど複数プロジェクトで言及されており、エージェント連携の標準プロトコルとして浸透しつつある

### 言語分布

| Language | Repositories |
|---|---:|
| Python | 15 |

## Repository一覧

### 1. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

> AI agent skill that researches any topic across Reddit, X, YouTube, HN, Polymarket, and the web - then synthesizes a grounded summary

- Language: Python
- Stars: 76,886
- Forks: 6,877
- Stars in 1週間: 5,043
- Category: AIリサーチツール
- Keywords: `AIエージェント` `マルチプラットフォーム検索` `Reddit` `X` `ソーシャルリサーチ` `トレンド分析`
- Summary source: README

#### README要約

- Reddit、X、YouTube、HN、Polymarketなど複数のプラットフォームを横断検索し、直近30日間の話題をAIエージェントが要約するスキル。
- 各ソースを並列検索し、アップボート・いいね・市場オッズなど実際のエンゲージメントでスコアリングして1つのブリーフに統合する。
- 会議前の人物調査、営業前の企業リサーチ、最新トレンド把握など、編集者ではなく実際の人々の反応を知りたいユーザー向け。
- Claude Codeではプラグイン、その他50以上のAgent Skillsホストではnpxで導入可能。Reddit・HN等は設定不要だが、X・YouTube等は初回セットアップやAPIキーが必要。

---

### 2. [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)

> Claude Code skills for equity investors and traders — market analysis, technical charting, economic calendars, screeners, and trading strategy development.

- Language: Python
- Stars: 8,850
- Forks: 1,578
- Stars in 1週間: 1,279
- Category: トレーディングワークフローツールキット
- Keywords: `Claude Skills` `個人投資家` `リスク管理` `スイングトレード` `ワークフロー` `オープンソース`
- Summary source: README

#### README要約

- 時間の限られた個人投資家向けの、Claude Skillsベースのトレーディングワークフローツールキット。
- 市場レビュー、リスク管理、トレード計画、ジャーナリング、継続的改善を構造化するスキル群を提供。
- 長期投資・ETF・配当株を中核とし、規律あるスイングトレードを衛星戦略とする投資家が対象。
- APIキー不要のスターターパスあり。FMP・FINVIZ・Alpacaは特定ワークフロー向けのオプション連携。

---

### 3. [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)

> Local video editor for coding agents: 42 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.

- Language: Python
- Stars: 12,311
- Forks: 1,019
- Stars in 1週間: 3,065
- Category: 動画編集ツール
- Keywords: `FFmpeg` `MCP` `Claude Code` `動画編集` `ローカル処理` `Agent Skill`
- Summary source: README

#### README要約

- Claude Code、Cursor、CodexなどのコーディングエージェントにローカルFFmpegによる動画編集機能を提供するAgent Skill。
- カット、結合、無音除去、キャプション、アスペクト比変換、ラウドネス調整など41のツールを搭載し、MCPサーバー経由でも呼び出し可能。
- クラウド不要・APIキー不要で、機密性の高い映像素材をローカル環境で処理したい開発者やクリエイター向け。
- npx ffmpeg-skillで導入でき、ffmpegとpython3がPATHにあれば動作。ソースファイル保護機能と編集結果の自動検証機能を備える。

---

### 4. [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)

> LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。 LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashboard, automated notifications, and cost-free scheduled runs.

- Language: Python
- Stars: 75,180
- Forks: 58,956
- Stars in 1週間: 1,608
- Category: 株式分析自動化ツール
- Keywords: `LLM` `株式分析` `自動推送` `GitHub Actions` `多市場対応` `投資判断支援`
- Summary source: README

#### README要約

- AI大モデルを活用したA株・香港株・米国株・日本株・韓国株・台湾株の自動分析システムで、毎日の意思決定ダッシュボードを生成する。
- 複数の無料・有料データソースから行情・ニュース・公告を集約し、LLMがスコア・売買ポイント・リスク警報を生成して企業微信・Telegram・メールなどに自動推送する。
- 個人投資家やトレーダーが自選株の日次分析、Web作業台での手動分析、Agent戦略問股、バックテストに利用できる。
- GitHub Actionsで無料運用可能だが、無料データソースは上流制限の影響を受けるため、安定運用にはTushare等のトークン型データソース設定が推奨される。

---

### 5. [andrewyng/openworker](https://github.com/andrewyng/openworker)

- Language: Python
- Stars: 19,655
- Forks: 2,818
- Stars in 1週間: 148
- Category: AIエージェント
- Keywords: `AIエージェント` `デスクトップアプリ` `Harness SDK` `ローカルファースト` `マルチモデル` `自動化`
- Summary source: README

#### README要約

- OpenWorkerは日常業務向けのAIデスクトップアプリと、独自のエージェントアプリを構築するためのHarness SDKを提供するプロジェクトです。
- 調査、文書作成、コードレビューなどを実行し、GitHubやSlackなどの外部ツールと連携、クラウドまたはローカルモデルを選択できます。
- 日常業務を自動化したい一般ユーザーや、TypeScript/Rust SDKを使って独自のエージェント機能を組み込みたい開発者が対象です。
- macOSとWindows向けに配布され、オープンベータ版で自動更新に対応、MITライセンスで提供されています。

---

### 6. [anthropics/skills](https://github.com/anthropics/skills)

> Public repository for Agent Skills

- Language: Python
- Stars: 201,970
- Forks: 23,634
- Stars in 1週間: 3,625
- Category: AIエージェント拡張
- Keywords: `Claude` `Agent Skills` `SKILL.md` `ドキュメント生成` `プラグイン` `Apache 2.0`
- Summary source: README

#### README要約

- Anthropicが公開するClaude向けAgent Skillsの公式リポジトリで、指示・スクリプト・リソースをまとめたフォルダ形式のスキルを収録している。
- 各スキルはSKILL.mdにYAMLフロントマターと指示を記述する自己完結型で、Claude Code・Claude.ai・APIから動的に読み込んで利用できる。
- 開発者や企業ユーザーがドキュメント作成、データ分析、Webアプリテストなどの専門タスクをClaudeに繰り返し実行させたい場合に参照・導入する。
- 多くはApache 2.0で公開されているが、あくまでデモ・教育目的のため、重要なタスクで使う前に自環境での十分なテストが必要。

---

### 7. [jingyaogong/minimind](https://github.com/jingyaogong/minimind)

> 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.

- Language: Python
- Stars: 72,590
- Forks: 9,534
- Stars in 1週間: 4,565
- Category: LLM学習フレームワーク
- Keywords: `LLM` `ゼロから学習` `PyTorch` `MoE` `RLHF` `軽量モデル`
- Summary source: README

#### README要約

- 約64Mパラメータの超小型言語モデルMiniMindをゼロから学習するためのオープンソースプロジェクト。
- MoE、データクリーニング、事前学習、SFT、LoRA、RLHF（DPO）、RLAIF（PPO/GRPO/CISPO）、Tool Use、Agentic RL、蒸留までの全訓練工程をPyTorchネイティブで実装している。
- LLMの内部構造を理解したい初学者や実践者向けのチュートリアルとして、個人GPUでの再現を目指す用途に適している。
- Apache 2.0ライセンスで公開されており、SFT段階は単一のNVIDIA 3090で約2時間、GPUレンタル費用は約3元とされている。

---

### 8. [FujiwaraChoki/supoclip](https://github.com/FujiwaraChoki/supoclip)

> An open-source OpusClip alternative

- Language: Python
- Stars: 4,305
- Forks: 1,016
- Stars in 1週間: 343
- Category: AI動画クリップ生成ツール
- Keywords: `OpusClip代替` `AI動画編集` `縦型動画` `セルフホスト` `Python` `オープンソース`
- Summary source: README

#### README要約

- 長尺動画からバイラル向きの瞬間をAIが抽出し、縦型9:16クリップを自動生成するオープンソースのOpusClip代替ツール。
- LLMによるクリップ選定、顔検出によるスマートクロップ、単語同期字幕、フックタイトル、B-roll挿入などの機能を搭載。
- ポッドキャストや配信VODを短尺動画化したい個人クリエイターや、セルフホストで運用したい開発者向け。
- Docker Composeで導入可能。非商用利用と個人クリエイターの収益化利用は無料だが、企業・チーム利用にはShiori LLCの書面による許可が必要。

---

### 9. [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)

> Open-source registry and CLI for Claude Code components: agents, commands, skills, hooks, MCPs, settings and mods

- Language: Python
- Stars: 34,260
- Forks: 4,148
- Stars in 1週間: 212
- Category: 開発者ツール
- Keywords: `Claude Code` `CLI` `コンポーネントカタログ` `スキル` `エージェント` `MCP`
- Summary source: README

#### README要約

- Claude Code用のコンポーネント（スキル、エージェント、コマンド、フック、MCP、設定、モッドなど）を集めたオープンカタログとCLIツール。
- 1,980以上のコンポーネントをaitmpl.comで検索・プレビューでき、npxコマンド一つで必要なファイルを適切な場所に配置し、既存設定を上書きせずマージする。
- Claude Codeをカスタマイズしたい開発者やチームが、テスト生成、コードレビュー、外部サービス連携などの機能を手軽に追加する用途に適している。
- npxで実行できグローバルインストールは不要。--yesフラグで確認をスキップ可能。ローカルダッシュボードは127.0.0.1のみで動作し、会話履歴を扱うためSSHポートフォワードが必要な場合がある。

---

### 10. [microsoft/PyRIT](https://github.com/microsoft/PyRIT)

> Open-source AI red teaming toolkit from Microsoft. Test generative AI systems with automated scans, adaptive multi-turn attacks, and a web UI.

- Language: Python
- Stars: 5,172
- Forks: 1,147
- Stars in 1週間: 162
- Category: AIセキュリティテスト
- Keywords: `AIレッドチーミング` `生成AI` `セキュリティテスト` `Microsoft` `Python` `オープンソース`
- Summary source: README

#### README要約

- Microsoft製のオープンソースAIレッドチーミングツールキットで、生成AIシステムのセキュリティと安全性の弱点を発見する。
- 自動スキャン、適応型マルチターン攻撃、人間主導のテストをCLIスキャナー、GUI、拡張可能なPythonフレームワークで提供する。
- OpenAI、Anthropic、Azure OpenAI、Google Geminiなど主要なAIモデルやHTTP、WebSockets経由のカスタムアプリケーションをテスト対象とする。
- Microsoft従業員や経験豊富なレッドチーマーでなくても利用可能で、Discordコミュニティや貢献ガイドを通じて参加できる。

---

### 11. [soxoj/maigret](https://github.com/soxoj/maigret)

> 🕵️‍♂️ Collect a dossier on a person by username from 6K websites

- Language: Python
- Stars: 41,404
- Forks: 3,369
- Stars in 1週間: 293
- Category: OSINT調査ツール
- Keywords: `OSINT` `ユーザー名検索` `アカウント調査` `Python` `CLI` `プロファイリング`
- Summary source: README

#### README要約

- ユーザー名だけから多数のサイト上のアカウントを調査し、人物の情報を収集するOSINTツール。
- 1万以上のサイトに対応し、プロフィール情報の抽出、再帰検索、タグ絞り込み、レポート出力などが可能。
- OSINT調査者や開発者が対象で、CLI・Pythonライブラリ・Web UI・Dockerなど多様な方法で利用できる。
- pipやDockerなどで導入可能。教育・合法目的に限定され、利用者はGDPR等の法規制遵守に責任を持つ。

---

### 12. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)

> A Claude Code skill bundle for bug hunting and external red-team work - 85 skills, 16 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.

- Language: Python
- Stars: 27,381
- Forks: 2,847
- Stars in 1週間: 11,632
- Category: セキュリティ/バグハンティング支援
- Keywords: `Claude Code` `バグバウンティ` `レッドチーム` `脆弱性診断` `ペネトレーションテスト` `OSINT`
- Summary source: README

#### README要約

- Claude Code用のバグハンティング・外部レッドチーム向けスキルバンドルで、85スキル・16スラッシュコマンド・681件の公開レポートパターンを収録。
- トピックに応じてスキルが自動ロードされ、偵察・Web脆弱性クラス別検出・エンタープライズ基盤攻撃チェーン・トリアージ/レポート作成までを4層で支援する。
- バグバウンティハンターや外部ペンテスト/レッドチーム担当者が対象で、HackerOne等の公開レポート由来の検出パターンやペイロード、VRT対応の重要度判定を活用できる。
- Claude Codeプラグインとしてインストールするか、クローンしてスクリプトでコピー導入する。内部AD攻撃・C2・永続化・回避技術などは意図的に対象外。

---

### 13. [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)

> A curated list of awesome Claude Skills, resources, and tools for customizing Claude AI workflows

- Language: Python
- Stars: 80,531
- Forks: 9,952
- Stars in 1週間: 567
- Category: キュレーションリスト
- Keywords: `Claude Skills` `キュレーションリスト` `AIエージェント` `SKILL.md` `Composio` `ワークフロー自動化`
- Summary source: README

#### README要約

- Claude AIワークフローをカスタマイズするためのClaude Skills、リソース、ツールの厳選キュレーションリスト。
- ドキュメント処理、開発ツール、データ分析などカテゴリ別に1000以上の本番対応スキルを収録し、SKILL.md形式の仕組みやMCP・ツールとの違いも解説する。
- Claude Code、Claude.ai、Claude API、Codex、Cursor、Gemini CLIなど複数のコーディングエージェントでスキルを活用したい開発者やチームが対象。
- connect-appsプラグインのインストール手順やComposio APIキーによるセットアップを案内。リポジトリはApache License 2.0だが個別スキルのライセンスは各フォルダで確認が必要。

---

### 14. [PostHog/posthog](https://github.com/PostHog/posthog)

> 🦔 PostHog is the leading platform for building self-driving products. Our developer tools – AI observability, analytics, session replay, flags, experiments, error tracking, logs, and more – capture all the context agents need to diagnose problems, uncover opportunities, and ship fixes. Steer it all from Slack, web, desktop, or the MCP.

- Language: Python
- Stars: 41,226
- Forks: 3,751
- Stars in 1週間: 242
- Category: プロダクト分析・オブザーバビリティプラットフォーム
- Keywords: `プロダクト分析` `セッションリプレイ` `エラートラッキング` `フィーチャーフラグ` `AIオブザーバビリティ` `MCP`
- Summary source: README

#### README要約

- PostHogは、プロダクトのコンテキストレイヤーとして、分析、エラー、リプレイ、ビジネスデータを取り込み、保存し、クエリやアクションを可能にするプラットフォームです。
- 製品分析、セッションリプレイ、エラートラッキング、ログ、トレーシング、フィーチャーフラグ、実験、調査、サポート、ワークフロー、データウェアハウス、データパイプライン、エンドポイント、AIオブザーバビリティ、MCP分析、PostHog AI、自己駆動型機能など、多岐にわたるツールを提供します。
- 開発者やプロダクトチームが、ユーザーの行動を理解し、問題を診断し、機会を発見し、修正をリリースするために使用します。Slack、Web、デスクトップ、MCPから操作可能です。
- PostHog Cloud（推奨）またはオープンソースのホビーデプロイ（上級者向け）で始めることができます。セットアップウィザード、JavaScriptスニペット、SDK、API、MCPを使用してアプリに組み込むことができます。

---

### 15. [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)

> AutoClip｜The open-source OpusClip alternative — local-first AI clipping & MCP server, zero subscriptions. 一个链接，一键出片。开源 AI 视频剪辑桌面工具，将播客、访谈、课程等长视频自动剪成短视频，生成字幕、封面和发布文案，适配抖音、小红书、TikTok、Reels 与 YouTube Shorts。

- Language: Python
- Stars: 18,159
- Forks: 2,587
- Stars in 1週間: 5,360
- Category: AI動画クリップ生成ツール
- Keywords: `AI動画編集` `自動クリップ生成` `ローカルファースト` `MCPサーバー` `字幕生成` `オープンソース`
- Summary source: README

#### README要約

- 動画・リンク・ライブ配信アーカイブから投稿可能な短尺クリップを自動生成する、オープンソースのOpusClip代替デスクトップツール。
- AIが見どころを抽出し、話者追跡・リフレーム・字幕焼き込み・カバー/タイトル生成を行い、TikTok、Shorts、Reels、抖音、小紅書など向けに書き出す。
- ポッドキャスト、インタビュー、ゲーム配信の切り抜きを作りたいクリエイターや、MCP経由でAIエージェントから利用したい開発者向け。
- ローカルファースト設計でサブスク不要。APIキー持ち込みかOllama/LM Studio+Whisper等で完全オフライン動作も可能。MITライセンス。

---
