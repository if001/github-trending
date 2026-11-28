+++
title = 'GitHub Trending 1週間レポート (All) - 2026/11/28'
date = 2026-11-28T03:05:50.775Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'any']
+++

# GitHub Trending レポート

- 取得日時: 2026年11月28日 3:05:50
- Language: Any
- Date range: 1週間
- 対象リポジトリ数: 15
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending?since=weekly)

## 今回のTrendingの傾向

> AIコーディングエージェント向けのスキル・MCPツールがトレンドを席巻し、大手テック企業の参入も目立つ

- 一覧の大半がAIコーディングエージェント（Claude Code、Cursor、Codex等）向けのスキル、MCPサーバー、連携ツールで占められている
- Google（stitch-skills、modern-web-guidance-src、chrome-devtools-mcp）、Meta（astryx）、Alibaba（open-code-review）など大手企業の公式リポジトリが複数ランクインしている
- Agent SkillsやMCPといったオープン標準への準拠を謳うプロジェクトが多く、エージェント連携の標準化が進んでいる
- 最もスターを集めたのはlast30days-skill（5072）で、リサーチ系エージェントスキルへの関心の高さがうかがえる
- 言語分布はTypeScriptが中心だが、Python、Go、Ruby、Shell、Objective-Cなど用途に応じた多様さも見られる

### 主なテーマ

- **コーディングエージェント向けスキル・知識パック**: Agent Skillsオープン標準に準拠し、Claude CodeやCursorなどのエージェントに特定領域の能力を追加するスキル集が多数ランクイン。Googleのstitch-skills（2616スター）やmodern-web-guidance-src（2008スター）、Obsidian公式のobsidian-skillsなど、公式・コミュニティ双方から提供されている（`google-labs-code/stitch-skills`、`GoogleChrome/modern-web-guidance-src`、`obsidianmd/obsidian-skills`、`mvanhorn/last30days-skill`、`tradermonty/claude-trading-skills`）
- **MCPサーバー・エージェント連携基盤**: ChromeDevToolsのchrome-devtools-mcpはエージェントからブラウザを制御可能にし、kajisho5/ffmpeg-skillはMCPサーバー経由でローカル動画編集を提供。ag-ui-protocol/ag-uiはエージェントとフロントエンド間の通信プロトコルを標準化しており、エージェントと外部環境をつなぐ基盤整備が進んでいる（`ChromeDevTools/chrome-devtools-mcp`、`kajisho5/ffmpeg-skill`、`ag-ui-protocol/ag-ui`）
- **AIによるコードレビュー・開発ワークフロー支援**: Alibabaのopen-code-review（2335スター）は決定論的パイプラインとLLMエージェントのハイブリッドで行レベルのレビューを実現し、backnotprop/plannotator（1596スター）はエージェントの計画・コードへの注釈とフィードバック送信を効率化する。エージェントの出力を人間が監督する仕組みへの需要が反映されている（`alibaba/open-code-review`、`backnotprop/plannotator`）
- **自律動作するパーソナルエージェント**: n8n-io/nodは請求書追跡やトライアルキャンセルなどを実際のWebサイト上で実行するパーソナルエージェントで、実行前にユーザー承認を求める設計。ローカル実行とモデル選択の自由を謳い、個人タスク自動化への関心を集めている（`n8n-io/nod`）
- **エージェント対応を意識したアプリ・デザイン基盤**: Metaのastryx（2306スター）は人間とAIエージェントの両方が開発できるデザインシステムを謳い、dream-num/univerはAIエージェントへの組み込みを想定したOffice SDKを提供。we-promise/sureもLLMエージェントからのアクセスに対応しており、アプリケーション側のエージェント対応が進んでいる（`meta/astryx`、`dream-num/univer`、`we-promise/sure`）

### 補足的な観察

- スター獲得数の上位はlast30days-skill（5072）、ffmpeg-skill（3169）、stitch-skills（2616）で、いずれもエージェントの能力拡張系プロジェクト
- 言語分布はTypeScriptが15件中8件と過半数を占め、エージェント関連ツールの主要言語として定着している
- pookjw/HermesEnabler（296スター、Objective-C）はAIと無関係のApple Watch改造ツールで、AI一色のランキングにおける例外
- Google関連が3件（stitch-skills、modern-web-guidance-src、chrome-devtools-mcp）と最多で、大手企業がエージェントエコシステムへの公式供給を活発化させている

### 言語分布

| Language | Repositories |
|---|---:|
| TypeScript | 8 |
| Python | 3 |
| Go | 1 |
| Objective-C | 1 |
| Ruby | 1 |
| Shell | 1 |

## Repository一覧

### 1. [backnotprop/plannotator](https://github.com/backnotprop/plannotator)

> The workspace to stay in the loop and on top of agents - shape, decide, plan, annotate, review code, share with team, and send all feedback to agents with one click.

- Language: TypeScript
- Stars: 15,441
- Forks: 1,479
- Stars in 1週間: 1,596
- Category: AI開発支援ツール
- Keywords: `AIエージェント` `コードレビュー` `フィードバック` `注釈` `開発ワークフロー` `ローカルツール`
- Summary source: README

#### README要約

- Plannotatorは、Claude CodeやCodexなどのAIコーディングエージェントと連携し、計画やコードのレビュー・フィードバックを行うローカル・ブラウザベースのツールです。
- プラグインやフックを通じてエージェントに接続し、計画書やHTML、コード差分に注釈を付けてフィードバックを送信できます。
- AIコーディングエージェントを使用する開発者やチームが、エージェントの作業内容を効率的にレビューし、指示を出すために使用します。
- インストーラーでバイナリを導入し、各エージェント用の設定を行います。共有機能は暗号化され7日間で期限切れになります。

---

### 2. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

> A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor.

- Language: TypeScript
- Stars: 13,616
- Forks: 1,631
- Stars in 1週間: 2,616
- Category: AIエージェントスキル集
- Keywords: `Google Stitch` `Agent Skills` `MCPサーバー` `デザイン生成` `コード変換` `TypeScript`
- Summary source: README

#### README要約

- Google Stitch向けのエージェントスキルとプラグインのコレクションで、Agent Skillsオープン標準に準拠している。
- デザイン生成・コード変換・デザインシステム管理などのスキルを、stitch-design、stitch-build、stitch-utilitiesの3プラグインに分類して提供する。
- Codex、Antigravity、Gemini CLI、Claude Code、Cursor、OpenCodeなどのコーディングエージェントで利用できる。
- 利用にはStitch MCPサーバーの設定と環境変数・認証情報のセットアップが前提となる。

---

### 3. [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src)

> Keep your coding agent up to date with the latest web best practices

- Language: TypeScript
- Stars: 11,476
- Forks: 848
- Stars in 1週間: 2,008
- Category: 開発者ツール
- Keywords: `コーディングエージェント` `Webベストプラクティス` `モダンWeb API` `CLI` `レガシーパターン検出` `アクセシビリティ`
- Summary source: README

#### README要約

- コーディングエージェントに最新のWebプラットフォームの専門知識・ベストプラクティス・ブラウザ互換性データを組み込むスキルセットのソースリポジトリ。
- CLI経由でガイドの検索・取得やコードベースのレガシーパターンスキャンを行い、エージェントのコンテキストに専門家監修のガイドラインを提供する。
- レガシーなコード生成を避けてモダンなブラウザAPI・パフォーマンス・アクセシビリティを活用したい開発者やコーディングエージェント利用者向け。
- npx modern-web-guidance@latest install でインストールでき、Node.js 22以降が必要。匿名の利用統計が収集されるが DISABLE_TELEMETRY=1 でオプトアウト可能。

---

### 4. [n8n-io/nod](https://github.com/n8n-io/nod)

> Open source personal agent with its own computer. It chases invoices, preps your calls and cancels trials on real websites, and asks before it acts. Runs on your machine with the model you choose. By n8n.

- Language: TypeScript
- Stars: 4,384
- Forks: 661
- Stars in 1週間: 1,424
- Category: AIエージェント
- Keywords: `パーソナルエージェント` `オープンソース` `タスク自動化` `n8n` `TypeScript` `ローカル実行`
- Summary source: README

#### README要約

- n8nが開発したオープンソースのパーソナルエージェントで、請求書の追跡、通話の準備、トライアルのキャンセルなどを実際のウェブサイト上で実行します。
- Gmail、Calendar、Slack、Notionなどと連携し、独自のコンピュータとブラウザを持ち、実行前にユーザーの承認を求める仕組みです。
- 自分のマシンやサーバーで動作し、OpenAI、Anthropic、Geminiなど20以上のモデルから選択でき、個人のタスク自動化に適しています。
- macOS 14以降、Windows 11プレビュー、Linux x64プレビューに対応し、ChatGPT Plus/ProまたはAI APIキーが必要で、Apache 2.0ライセンスです。

---

### 5. [alibaba/open-code-review](https://github.com/alibaba/open-code-review)

> Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.

- Language: Go
- Stars: 56,921
- Forks: 4,707
- Stars in 1週間: 2,335
- Category: AIコードレビューツール
- Keywords: `コードレビュー` `LLMエージェント` `CLI` `Git diff` `CI/CD連携` `Alibaba`
- Summary source: README

#### README要約

- Alibaba発のAIコードレビューCLIツールで、Git diffを解析しLLMエージェント経由で行レベルの精密なレビューコメントを生成する。
- 決定論的パイプラインとLLMエージェントのハイブリッド構成で、ファイル選定・バンドル化・ルールマッチングを工学的に保証し、NPE・スレッドセーフティ・XSS・SQLインジェクション等の多言語ルールセットを内蔵する。
- コードレビューの精度と効率を求める開発者・チーム向けで、Claude Code、Codex、Cursor等のエージェントやCI/CDパイプラインと連携して利用できる。
- Git 2.41以上が必須で、npmでCLIをインストールし、OpenAI/Anthropic互換のモデルエンドポイント設定が必要（委任モードでは既存エージェントの認証も利用可能）。

---

### 6. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

> AI agent skill that researches any topic across Reddit, X, YouTube, HN, Polymarket, and the web - then synthesizes a grounded summary

- Language: Python
- Stars: 76,409
- Forks: 6,797
- Stars in 1週間: 5,072
- Category: AIエージェントスキル
- Keywords: `AIエージェント` `ソーシャル検索` `Reddit` `X` `リサーチ` `Claude Code`
- Summary source: README

#### README要約

- Reddit、X、YouTube、HN、Polymarketなど複数のプラットフォームを横断検索し、直近30日間の話題をAIエージェントが要約するスキル。
- 各ソースを並列検索し、アップボートやいいね、市場オッズなど実際のエンゲージメントでスコアリングしてAIが1つのブリーフに統合する。
- 会議前の人物調査、営業前の企業リサーチ、旅行計画、開発前の課題把握など、最新の生の声を集めたいユーザー向け。
- Claude Codeやnpxでインストール可能。RedditやHN等は設定不要だが、XやYouTube等は初回セットアップやAPIキーが必要。MITライセンス。

---

### 7. [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

> Chrome DevTools for coding agents

- Language: TypeScript
- Stars: 59,641
- Forks: 4,857
- Stars in 1週間: 1,150
- Category: 開発者ツール
- Keywords: `Chrome DevTools` `MCP` `ブラウザ自動化` `デバッグ` `パフォーマンス分析` `Puppeteer`
- Summary source: README

#### README要約

- コーディングエージェントがChromeブラウザを制御・検査できるようにするMCPサーバーおよびCLIツール。
- パフォーマンストレースの記録、ネットワーク解析、スクリーンショット取得、Puppeteerによる自動化などを提供する。
- Antigravity、Claude、Cursor、CopilotなどのAIコーディングアシスタントを利用する開発者が対象。
- Node.js LTSと安定版Chromeが必要で、npxで導入可能。ブラウザ内容がMCPクライアントに公開される点に注意。

---

### 8. [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)

> Claude Code skills for equity investors and traders — market analysis, technical charting, economic calendars, screeners, and trading strategy development.

- Language: Python
- Stars: 8,740
- Forks: 1,573
- Stars in 1週間: 1,332
- Category: トレーディングワークフローツールキット
- Keywords: `Claude Skills` `トレーディング` `リスク管理` `スイングトレード` `ポートフォリオレビュー` `ジャーナリング`
- Summary source: README

#### README要約

- 時間の限られた個人投資家向けの、Claude Skillsベースのトレーディングワークフローツールキット。
- 市場レビュー、リスク管理、トレード計画、ジャーナリング、継続的改善を構造化するスキル群とワークフローマニフェストを提供する。
- 長期投資・ETF・配当株を中核とし、条件が整ったときに規律あるスイングトレードを衛星戦略として使う投資家を対象とする。
- APIキー不要の5スキル入門パスがあり、FMP・FINVIZ Elite・Alpacaは特定ワークフロー向けのオプション連携。教育目的でMITライセンス、投資助言やシグナルサービスではない。

---

### 9. [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)

> AG-UI: the Agent-User Interaction Protocol. Bring Agents into Frontend Applications.

- Language: TypeScript
- Stars: 21,960
- Forks: 2,194
- Stars in 1週間: 1,185
- Category: AIエージェント通信プロトコル
- Keywords: `AIエージェント` `イベント駆動` `フロントエンド連携` `オープンプロトコル` `ストリーミング` `TypeScript`
- Summary source: README

#### README要約

- AG-UIは、AIエージェントとユーザー向けアプリケーションを接続する方法を標準化する、オープンで軽量なイベントベースのプロトコルです。
- エージェントが型付きイベントを発行し、クライアントがそれをレンダリングする双方向イベントストリームを通じて、トークンストリーミング、ツール呼び出し、共有状態、人間の介入などを扱います。
- Webアプリ、モバイルアプリ、ターミナル、SlackなどのフロントエンドにAIエージェントを組み込みたい開発者を対象としており、LangChain、CrewAI、Google ADKなど多数のエージェントフレームワークと連携できます。
- npx create-ag-ui-app@latest で新規アプリを scaffold でき、TypeScript、Python、.NET向けのSDKが提供されています。AG-UI 1.0は安定版仕様が公開されており、0.xとの後方互換性があります。

---

### 10. [meta/astryx](https://github.com/meta/astryx)

> An open source design system that's fully customizable and agent ready

- Language: TypeScript
- Stars: 33,548
- Forks: 2,614
- Stars in 1週間: 2,306
- Category: デザインシステム
- Keywords: `React` `TypeScript` `StyleX` `デザインシステム` `UIコンポーネント` `AIエージェント対応`
- Summary source: README

#### README要約

- Metaが8年間社内で育てたオープンソースのデザインシステムで、React 19+とStyleXを基盤とし、人間とAIエージェントの両方が同じツールで開発できるよう設計されている。
- 150以上のアクセシブルなコンポーネント、ブランドレベルのテーマ設定、ダークモード、テンプレート、CLIを統合システムとして提供し、ビルドプラグイン不要で事前構築済みCSSと型付きReactコンポーネントを利用できる。
- コンポーネントの内部構造を公開し、swizzleによるソースコードのエジェクトやCSSカスタムプロパティによるテーマカスタマイズが可能で、TailwindやCSS Modulesなど既存のスタイリング手法との併用もできる。
- 現在ベータ版で、React 19以降が必須。npm/pnpm/yarnで@astryxdesign/coreとテーマパッケージをインストールし、CLIのinitコマンドで初期設定を行う。

---

### 11. [pookjw/HermesEnabler](https://github.com/pookjw/HermesEnabler)

> Enable Hermès Watch Faces on any Apple Watch devices

- Language: Objective-C
- Stars: 2,585
- Forks: 206
- Stars in 1週間: 296
- Category: Apple Watch改造ツール
- Keywords: `Apple Watch` `Hermès` `watchOS` `脱獄不要` `MobileGestalt` `サイドロード`
- Summary source: README

#### README要約

- 任意のApple WatchでHermèsの文字盤を有効化するツール。
- iPhone経由でWatchアプリをインストールし、MobileGestaltを書き換える仕組み。
- watchOS 27.0〜27.3 beta 1を搭載したApple Watchユーザー向け。
- SideloadlyまたはXcodeで導入。watchOS 26は非対応。削除前にバックアップ復元が必要。

---

### 12. [we-promise/sure](https://github.com/we-promise/sure)

> The personal finance app for everyone (by everyone)

- Language: Ruby
- Stars: 18,229
- Forks: 1,588
- Stars in 1週間: 1,375
- Category: 個人向け資産管理アプリ
- Keywords: `個人資産管理` `セルフホスト` `Ruby on Rails` `Docker` `オープンソース` `AGPLv3`
- Summary source: README

#### README要約

- Maybe Financeのコミュニティフォークとして開発されている、セルフホスト可能な個人向け資産管理・家計簿アプリケーション。
- Dockerによるセルフホストが可能で、ブラウザ、macOSデスクトップアプリ、モバイルアプリ、APIクライアント、LLMエージェントからアクセスできる。
- 個人の財務管理をセルフホストで行いたいユーザーや、オープンソースの資産管理ツールに貢献したい開発者が対象。
- Ruby on Rails製でPostgreSQLとRedisが必要。AGPLv3ライセンスで提供され、フォーク時はMaybe Financeの商標使用に注意が必要。

---

### 13. [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)

> Teach your agent to use Obsidian and open formats including Markdown, Bases, JSON Canvas.

- Language: Shell
- Stars: 54,364
- Forks: 3,867
- Stars in 1週間: 950
- Category: AIエージェントスキル
- Keywords: `Obsidian` `Agent Skills` `Markdown` `JSON Canvas` `Claude Code` `プラグイン`
- Summary source: README

#### README要約

- ObsidianおよびMarkdown、Bases、JSON CanvasなどのオープンフォーマットをAIエージェントに教えるためのAgent Skills集。
- Agent Skills仕様に準拠し、Claude Code、ChatGPT、Cursor、GitHub Copilotなど多くのエージェントで動作する。
- Obsidianユーザーがエージェント経由でノート作成、Bases編集、Canvas操作、CLI連携、WebページのMarkdown抽出などを行う用途に適する。
- 各エージェントのプラグインディレクトリやnpx skillsコマンドでインストールでき、手動でskillsフォルダにコピーする方法もある。

---

### 14. [dream-num/univer](https://github.com/dream-num/univer)

> Build your own AI office with Univer Office SDK. Bring editing, calculation, collaboration, and file processing into your product for people and AI agents. Built on an extensible open-source core.

- Language: TypeScript
- Stars: 32,068
- Forks: 2,881
- Stars in 1週間: 1,280
- Category: Office SDK
- Keywords: `Office SDK` `スプレッドシート` `TypeScript` `プラグイン` `AIエージェント` `Apache-2.0`
- Summary source: README

#### README要約

- Univerは、自社製品内にOfficeアプリケーションを構築するためのOffice SDKです。
- Web SDKを基盤とし、プラグイン構成の編集・レンダリング・数式計算エンジンとFacade APIを提供します。
- スプレッドシートやドキュメント機能をアプリやAIエージェントに組み込みたい開発者向けです。
- 本リポジトリはApache-2.0のオープンソース部分で、商用プラグインやServer SDK等は別ライセンスです。

---

### 15. [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)

> Local video editor for coding agents: 42 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.

- Language: Python
- Stars: 11,936
- Forks: 987
- Stars in 1週間: 3,169
- Category: 動画編集ツール
- Keywords: `FFmpeg` `MCP` `Claude Code` `動画編集` `ローカル処理` `Agent Skill`
- Summary source: README

#### README要約

- Claude CodeやCursor、CodexなどのコーディングエージェントにローカルFFmpegによる動画編集機能を提供するAgent Skill。
- カット、結合、無音除去、アスペクト比変換、キャプション、ラウドネス調整など41のツールを搭載し、MCPサーバー経由でも呼び出し可能。
- クラウド不要・APIキー不要で、プライバシーを重視するユーザーやローカル環境での動画編集を自動化したい開発者向け。
- npx ffmpeg-skillで導入でき、ffmpegとpython3がPATHにあれば動作。ソースファイル保護機能や編集結果の検証機能を備える。

---
