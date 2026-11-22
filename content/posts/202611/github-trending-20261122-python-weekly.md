+++
title = 'GitHub Trending 1週間レポート (python) - 2026/11/22'
date = 2026-11-22T01:01:15.107Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'python']
+++

# GitHub Trending レポート

- 取得日時: 2026年11月22日 1:01:15
- Language: python
- Date range: 1週間
- 対象リポジトリ数: 15
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/python?since=weekly)

## 今回のTrendingの傾向

> Claude Code向けAgent Skillsのエコシステムが急拡大し、リサーチ・投資・動画編集・セキュリティなど実務特化のスキルがトレンドを席巻している

- 一覧の15件中8件以上がClaude CodeやAgent Skillsに関連するプロジェクトで、Anthropic公式のanthropics/skills（4,064スター）を筆頭にスキルエコシステムが急成長している
- 最もスターを集めたのはelementalsouls/Claude-BugHunter（9,758スター）で、バグハンティング向けの82スキル・681件の公開レポートパターンを収録するセキュリティ特化スキルバンドル
- 動画編集分野ではkajisho5/ffmpeg-skill（3,598スター）、zhouxiaoka/autoclip（2,236スター）、FujiwaraChoki/supoclip（897スター）の3件がランクインし、長尺動画の短尺クリップ化やローカル処理への需要が顕著
- 投資・金融分野ではtradermonty/claude-trading-skills（3,113スター）とZhuLinsen/daily_stock_analysis（1,532スター）が入り、個人投資家向けの分析自動化ニーズがうかがえる
- 全15件がPythonで記述されており、言語分布は完全にPython一色となっている

### 主なテーマ

- **Claude Code向けAgent Skillsエコシステム**: Anthropic公式のanthropics/skills（4,064スター）を中心に、スキルのカタログ・CLIを提供するdavila7/claude-code-templates（1,980以上のコンポーネント）や、1,000以上のスキルを集めたComposioHQ/awesome-claude-skillsなど、スキルの作成・配布・発見を支える基盤プロジェクトが複数ランクイン。SKILL.mdとYAML frontmatterによる標準化された形式が共通基盤として機能している（`anthropics/skills`、`davila7/claude-code-templates`、`ComposioHQ/awesome-claude-skills`）
- **実務特化型のドメインスキル**: mvanhorn/last30days-skill（4,198スター）はReddit・X・YouTube・HN・Polymarketを横断検索してトレンドを要約し、tradermonty/claude-trading-skills（3,113スター）は市場分析・リスク管理・トレード計画を構造化するなど、特定業務に深く特化したスキルが高いスター数を獲得している（`mvanhorn/last30days-skill`、`tradermonty/claude-trading-skills`、`kajisho5/ffmpeg-skill`）
- **AIによる動画の短尺クリップ化・自動編集**: zhouxiaoka/autoclip（2,236スター）とFujiwaraChoki/supoclip（897スター）はいずれも長尺動画からTikTok/Reels/Shorts向けの縦型短尺クリップをAIで自動生成するツールで、OpusClip代替をうたう点も共通。kajisho5/ffmpeg-skillはエージェント経由のローカル動画編集を提供し、動画加工の自動化が複数のアプローチで支持されている（`zhouxiaoka/autoclip`、`FujiwaraChoki/supoclip`、`kajisho5/ffmpeg-skill`）
- **AIセキュリティ・攻撃的テストの自動化**: 期間最大の9,758スターを獲得したelementalsouls/Claude-BugHunterはバグバウンティ・レッドチーム向けスキルバンドルで、MicrosoftのPyRITは生成AIシステムへの自動スキャンやマルチターン攻撃を行うレッドチーミングツールキット。soxoj/maigretはユーザー名から6,000以上のサイトを調査するOSINTツールで、攻撃面の検証・調査自動化への関心の高さがうかがえる（`elementalsouls/Claude-BugHunter`、`microsoft/PyRIT`、`soxoj/maigret`）
- **LLMの学習・運用基盤**: jingyaogong/minimind（2,879スター）は64Mパラメータの小型LLMを約2時間でゼロから学習できる教育・実践基盤で、事前学習からSFT、DPO、PPO/GRPOまでの全工程を提供。andrewyng/openworkerはローカルLLM（Ollama等）も選択可能なAIデスクトップアプリとHarness SDKで、PostHog/posthogはAIオブザーバビリティを含むプロダクト基盤を提供している（`jingyaogong/minimind`、`andrewyng/openworker`、`PostHog/posthog`）

### 補足的な観察

- スター数のトップ3はelementalsouls/Claude-BugHunter（9,758）、mvanhorn/last30days-skill（4,198）、anthropics/skills（4,064）で、いずれもClaude関連のスキル系プロジェクト
- 全15件の言語がPythonで統一されており、AIエージェント周辺ツールの実装言語としてPythonが事実上の標準となっている
- ZhuLinsen/daily_stock_analysisやjingyaogong/minimind、zhouxiaoka/autoclipなど中国語圏発のプロジェクトが複数ランクインしており、英語圏以外のコミュニティの存在感が目立つ
- microsoft/PyRIT（182スター）やPostHog/posthog（250スター）など大企業・既存プロダクトのリポジトリはスター数が控えめで、個人開発者発のスキル系プロジェクトが勢いで上回る構図となっている

### 言語分布

| Language | Repositories |
|---|---:|
| Python | 15 |

## Repository一覧

### 1. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

> AI agent skill that researches any topic across Reddit, X, YouTube, HN, Polymarket, and the web - then synthesizes a grounded summary

- Language: Python
- Stars: 72,005
- Forks: 6,374
- Stars in 1週間: 4,198
- Category: AIリサーチツール
- Keywords: `マルチプラットフォーム検索` `AIエージェント` `ソーシャルスコアリング` `直近30日間` `トレンドリサーチ` `Claude Code`
- Summary source: README

#### README要約

- Reddit、X、YouTube、HN、Polymarketなど複数のプラットフォームを横断検索し、直近30日間の話題をAIエージェントが要約するスキル。
- 各ソースを並列検索し、いいね数やアップボート、取引額など実際のエンゲージメントでスコアリングしてAIが1つのブリーフに統合する。
- 会議前の人物調査、企業リサーチ、最新トレンド把握など、編集者ではなく実際のユーザーの反応に基づいた情報収集を必要とするユーザー向け。
- Claude Codeではプラグインとして、その他50以上のエージェントスキルホストではnpxでインストール可能。Reddit、HN、Polymarket、GitHubは設定不要で即時利用でき、XやYouTubeなどは初回セットアップで有効化される。

---

### 2. [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)

> Claude Code skills for equity investors and traders — market analysis, technical charting, economic calendars, screeners, and trading strategy development.

- Language: Python
- Stars: 7,626
- Forks: 1,480
- Stars in 1週間: 3,113
- Category: トレーディング支援ツール
- Keywords: `Claude Skills` `トレーディング` `個人投資家` `リスク管理` `ワークフロー` `オープンソース`
- Summary source: README

#### README要約

- 時間の限られた個人投資家向けのClaude Skillsベースのトレーディングワークフローツールキット。
- 市場レビュー、リスク管理、トレード計画、ジャーナリング、継続的改善を構造化するスキルとワークフローを提供する。
- 長期投資・ETF・配当株を中核とし、規律あるスイングトレードを衛星戦略とする投資家が対象。
- APIキー不要のスターターパスもあるが、一部スキルはFMP・FINVIZ・AlpacaのAPIキーが必要。MITライセンスで教育・研究目的のみ。

---

### 3. [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)

> Local video editor for coding agents: 42 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.

- Language: Python
- Stars: 9,287
- Forks: 838
- Stars in 1週間: 3,598
- Category: 動画編集ツール
- Keywords: `FFmpeg` `MCP` `Agent Skill` `Claude Code` `動画編集` `ローカル処理`
- Summary source: README

#### README要約

- Claude Code、Cursor、Codexなどのコーディングエージェントにローカル動画編集機能を提供するAgent Skill。
- 42個のFFmpegツールを搭載し、カット、結合、無音除去、アスペクト比変更、キャプション、ラウドネス調整などを実行する。
- MCPサーバーとしても動作し、機械可読な契約により各ツールが定義され、エージェントが編集結果を自動検証できる。
- npx ffmpeg-skillで導入可能。クラウド不要・APIキー不要で、ffmpegとpython3がPATHにあれば動作する。MITライセンス。

---

### 4. [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)

> LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。 LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashboard, automated notifications, and cost-free scheduled runs.

- Language: Python
- Stars: 73,638
- Forks: 58,022
- Stars in 1週間: 1,532
- Category: 株式分析自動化ツール
- Keywords: `LLM` `株式分析` `自動通知` `GitHub Actions` `多市場対応` `投資判断支援`
- Summary source: README

#### README要約

- AI大規模言語モデルを活用した、A株・香港株・米国株・日本株・韓国株・台湾株の自選株を毎日自動分析し、意思決定ダッシュボードを生成するシステムです。
- 複数の無料・有料データソースから行情・ニュース・公告を集約し、AIが評価・売買ポイント・リスク警報を生成して企業微信・Telegram・メールなどへ自動推送します。
- 個人投資家やトレーダーが日次の株価分析を自動化し、WebダッシュボードやAgent問股機能で戦略的な投資判断を支援する用途に適しています。
- GitHub Actionsで5分でデプロイ可能でサーバー不要ですが、無料データソースは上流制限の影響を受けるため、安定運用にはTushare等のトークン設定が推奨されます。

---

### 5. [andrewyng/openworker](https://github.com/andrewyng/openworker)

- Language: Python
- Stars: 19,529
- Forks: 2,800
- Stars in 1週間: 351
- Category: AIエージェント
- Keywords: `AIエージェント` `デスクトップアプリ` `Harness SDK` `ローカルLLM` `サンドボックス` `業務自動化`
- Summary source: README

#### README要約

- OpenWorkerは日常業務を支援するAIデスクトップアプリと、独自のエージェントアプリを構築するためのHarness SDKで構成されるプロジェクトです。
- 調査、文書作成、コードレビューなどを実行し、GitHubやSlackなどの外部ツールと連携。クラウドまたはローカル（Ollama等）のモデルを選択でき、承認制御やサンドボックスによる安全機構を備えています。
- 日常業務を自動化したい一般ユーザーや、TypeScript/RustのSDKを使って独自のエージェント機能を組み込みたい開発者が対象です。
- macOSとWindows向けに配布され、現在オープンベータ版です。Windows版はコード署名が未完了のためSmartScreenの警告が表示されます。

---

### 6. [anthropics/skills](https://github.com/anthropics/skills)

> Public repository for Agent Skills

- Language: Python
- Stars: 198,489
- Forks: 23,231
- Stars in 1週間: 4,064
- Category: AIエージェント用スキル集
- Keywords: `Claude` `Agent Skills` `SKILL.md` `ドキュメント生成` `Claude Code` `Apache 2.0`
- Summary source: README

#### README要約

- Anthropicが公開するClaude向けAgent Skillsの実装リポジトリで、指示・スクリプト・リソースをまとめたフォルダをClaudeが動的に読み込み、専門タスクの実行を改善する。
- 各スキルはSKILL.mdにYAML frontmatterのnameとdescription、および手順・例・ガイドラインを記述して自己完結し、docx・pdf・pptx・xlsxなどのドキュメント系や開発・企業向け例を含む。
- Claude Code、Claude.ai、Claude APIのユーザーが、ブランド付き文書作成、データ分析、Webアプリテスト、MCPサーバー生成などの繰り返し可能な作業に利用する。
- Claude Codeでは/plugin marketplace add anthropics/skillsで導入でき、多くはApache 2.0だが、デモ・教育目的のため重要作業前に自環境で十分な検証が必要。

---

### 7. [jingyaogong/minimind](https://github.com/jingyaogong/minimind)

> 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.

- Language: Python
- Stars: 68,151
- Forks: 8,908
- Stars in 1週間: 2,879
- Category: LLM学習フレームワーク
- Keywords: `MiniMind` `LLM` `事前学習` `SFT` `RLHF` `PyTorch`
- Summary source: README

#### README要約

- 約64Mパラメータの超小型言語モデルMiniMindをゼロから約2時間・低コストで学習できるオープンソースプロジェクト。
- MoE、データ洗浄、事前学習、SFT、LoRA、DPO、PPO/GRPO/CISPO、Tool Use、蒸留までの全工程をPyTorch原生実装で提供。
- LLMの内部仕組みを学びたい初学者や、個人GPUで学習・再現実験を行いたい開発者・研究者向けの教材・実践基盤。
- Apache 2.0ライセンスで公開。2時間はRTX 3090単卡でのSFT 1エポックの実測値で、transformersやvllm、ollama等とも互換。

---

### 8. [FujiwaraChoki/supoclip](https://github.com/FujiwaraChoki/supoclip)

> An open-source OpusClip alternative

- Language: Python
- Stars: 3,991
- Forks: 944
- Stars in 1週間: 897
- Category: AI動画編集ツール
- Keywords: `動画クリップ生成` `AI字幕` `セルフホスト` `縦型動画` `OpusClip代替` `Python`
- Summary source: README

#### README要約

- 長尺動画からバイラル向きの瞬間をAIで抽出し、縦型9:16クリップを生成するオープンソースのOpusClip代替ツール。
- LLMによるクリップ選定、バイラルスコアリング、顔検出によるスマートクロップ、単語同期字幕、フックタイトル、B-roll挿入などを搭載。
- ポッドキャストや配信VODをTikTok/Reels/Shorts向けに加工したい個人クリエイターや、セルフホストで運用したい開発者向け。
- Docker Composeで導入可能。AssemblyAIとLLMプロバイダーのAPIキーが必要。非商用利用は無料だが、企業利用にはShiori LLCの書面による許可が必要。

---

### 9. [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)

> Open-source registry and CLI for Claude Code components: agents, commands, skills, hooks, MCPs, settings and mods

- Language: Python
- Stars: 34,067
- Forks: 4,082
- Stars in 1週間: 524
- Category: 開発者ツール
- Keywords: `Claude Code` `コンポーネントカタログ` `CLI` `スキル` `エージェント` `MCP`
- Summary source: README

#### README要約

- Claude Code用のコンポーネント（スキル、エージェント、コマンド、フック、MCP、設定、モッドなど）を集めたオープンカタログとCLIツール。
- aitmpl.comで1,980以上のコンポーネントを検索・プレビューでき、CLIが各ファイルを適切な場所に書き込み、既存設定を上書きせずマージする。
- Claude Codeの機能を拡張したい開発者やチームが、ワンコマンドで必要なコンポーネントを組み合わせて導入する用途に向く。
- npxで実行できグローバルインストール不要。--yesで確認をスキップ可能。全PRはClaude CodeのプラグインバリデーターとNVIDIA SkillSpectorで検査される。

---

### 10. [microsoft/PyRIT](https://github.com/microsoft/PyRIT)

> Open-source AI red teaming toolkit from Microsoft. Test generative AI systems with automated scans, adaptive multi-turn attacks, and a web UI.

- Language: Python
- Stars: 5,014
- Forks: 1,104
- Stars in 1週間: 182
- Category: AIセキュリティテストツール
- Keywords: `AIレッドチーミング` `生成AIセキュリティ` `脆弱性スキャン` `マルチターン攻撃` `Microsoft` `Pythonフレームワーク`
- Summary source: README

#### README要約

- PyRITはMicrosoftのAI Red Teamとコミュニティが開発した、生成AIシステムのセキュリティと安全性の弱点を発見するためのオープンソースツールキットです。
- 自動スキャン、適応型マルチターン攻撃、人間主導のテストを通じて脆弱性を特定し、CLIスキャナー、GUI、拡張可能なPythonフレームワークを提供します。
- OpenAI、Anthropic、Azure OpenAI、Google Geminiなど主要なAIモデルや、HTTP、WebSockets、Playwright経由のカスタムアプリケーションをテスト対象とするレッドチーマーやセキュリティ研究者向けです。
- Microsoftの公式ウェブサイトからインストール可能で、Discordコミュニティでのサポートや貢献が可能です。LiteLLMアダプターで追加プロバイダーにも対応します。

---

### 11. [soxoj/maigret](https://github.com/soxoj/maigret)

> 🕵️‍♂️ Collect a dossier on a person by username from 6K websites

- Language: Python
- Stars: 41,134
- Forks: 3,329
- Stars in 1週間: 483
- Category: OSINTツール
- Keywords: `OSINT` `ユーザー名検索` `アカウント調査` `Python` `再帰検索` `MITライセンス`
- Summary source: README

#### README要約

- ユーザー名だけで1万以上のサイトからアカウントを検索し、人物の情報を収集するOSINTツール。
- プロフィールページやサイトAPIから情報を抽出し、発見したユーザー名で再帰検索、タグによる絞り込み、Tor/I2P対応、Web UIやAI分析モードも備える。
- OSINT調査やソーシャルメディア分析を行うユーザー向けで、商用利用も可能なMITライセンス。
- Python 3.10以上でpipインストール可能。Windows用実行ファイルやDocker、Snapでも提供。教育・合法目的のみの使用が求められる。

---

### 12. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)

> A Claude Code skill bundle for bug hunting and external red-team work - 82 skills, 15 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.

- Language: Python
- Stars: 16,074
- Forks: 1,830
- Stars in 1週間: 9,758
- Category: セキュリティテスト支援ツール
- Keywords: `バグバウンティ` `レッドチーム` `Claude Code` `脆弱性診断` `ペネトレーションテスト` `OSINT`
- Summary source: README

#### README要約

- Claude Code向けのバグハンティング・外部レッドチーム作業用スキルバンドルで、83スキル・15スラッシュコマンド・681件の公開レポートパターンを収録。
- トピックに応じてスキルが自動ロードされ、偵察・脆弱性クラス別検出・エンタープライズ攻撃チェーン・トリアージ検証・レポート作成までを4層構造で支援する。
- バグバウンティハンターや外部レッドチームのオペレーターが、Webアプリ・API・クラウド・エンタープライズ境界の外部攻撃面を対象に検証する用途を想定している。
- プラグインインストールまたはgit clone後のスクリプト実行で導入でき、内部AD攻撃・C2・ポストエクスプロイトは意図的に対象外と明記されている。

---

### 13. [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)

> A curated list of awesome Claude Skills, resources, and tools for customizing Claude AI workflows

- Language: Python
- Stars: 80,015
- Forks: 9,808
- Stars in 1週間: 565
- Category: AIツール・リソース集
- Keywords: `Claude Skills` `AIワークフロー` `キュレーションリスト` `プラグイン` `MCP` `Composio`
- Summary source: README

#### README要約

- Claude AIワークフローをカスタマイズするための1000以上の実用的なClaude Skillsとプラグインを集めたキュレーションリスト。
- 各スキルはSKILL.mdファイルとYAMLフロントマターで構成され、Claude Code、Claude.ai、Claude API、Codex、Cursor、Gemini CLIなど複数のプラットフォームで動作する。
- ドキュメント処理、開発ツール、データ分析、ビジネス、コミュニケーションなど幅広いカテゴリーのスキルを探している開発者やAIユーザー向け。
- Composioのconnect-appsプラグインを使えば1000以上のアプリと連携でき、Apache License 2.0で提供されるが個別スキルは異なるライセンスの場合がある。

---

### 14. [PostHog/posthog](https://github.com/PostHog/posthog)

> 🦔 PostHog is the leading platform for building self-driving products. Our developer tools – AI observability, analytics, session replay, flags, experiments, error tracking, logs, and more – capture all the context agents need to diagnose problems, uncover opportunities, and ship fixes. Steer it all from Slack, web, desktop, or the MCP.

- Language: Python
- Stars: 41,006
- Forks: 3,720
- Stars in 1週間: 250
- Category: プロダクト分析プラットフォーム
- Keywords: `プロダクトアナリティクス` `セッションリプレイ` `フィーチャーフラグ` `AIオブザーバビリティ` `エラートラッキング` `オープンソース`
- Summary source: README

#### README要約

- PostHogはプロダクトのコンテキストレイヤーとして、アナリティクス、エラー、リプレイ、ビジネスデータを取り込み・保存し、人間とAIエージェントがクエリしてアクションを起こせるプラットフォームです。
- プロダクト/ウェブ/グループアナリティクス、セッションリプレイ、エラートラッキング、ログ、トレーシング、フィーチャーフラグ、実験、サーベイ、データウェアハウス、AIオブザーバビリティなどの機能を提供します。
- プロダクト開発者やエンジニアが対象で、ユーザー行動の理解、問題診断、機能の安全なロールアウト、AIエージェントによる自動修正などの用途に利用できます。
- PostHog Cloud（無料枠あり）が推奨で、セルフホストはDockerワンライナーで可能ですが月10万イベント程度までが目安でサポートはありません。ライセンスはMIT（eeディレクトリ除く）です。

---

### 15. [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)

> AutoClip｜一个链接，一键出片。开源 AI 视频剪辑桌面工具，将播客、访谈、课程等长视频自动剪成短视频，生成字幕、封面和发布文案，适配抖音、小红书、TikTok、Reels 与 YouTube Shorts。Open-source AI video clipping & content repurposing.

- Language: Python
- Stars: 12,864
- Forks: 2,075
- Stars in 1週間: 2,236
- Category: AI動画編集ツール
- Keywords: `AI動画編集` `短尺動画生成` `自動字幕` `マルチプラットフォーム` `オープンソース` `デスクトップアプリ`
- Summary source: README

#### README要約

- AutoClipは、リンクを貼るだけで長尺動画を自動で短尺動画に変換するオープンソースのAI動画編集デスクトップツールです。
- 字幕生成、カバー画像作成、投稿文生成を行い、抖音、小紅書、TikTok、Reels、YouTube Shortsなど複数プラットフォームに対応しています。
- ポッドキャスト、インタビュー、講義などの長尺動画を短尺動画に再利用したいコンテンツクリエイターやマーケターに適しています。
- ソフトウェアは無料でMITライセンスですが、クラウドモデルは従量課金制です。ローカル処理も可能で、プライバシー設定で匿名統計を無効化できます。

---
