+++
title = 'GitHub Trending 1週間レポート (typescript) - 2026/11/29'
date = 2026-11-29T01:54:41.367Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'typescript']
+++

# GitHub Trending レポート

- 取得日時: 2026年11月29日 1:54:41
- Language: typescript
- Date range: 1週間
- 対象リポジトリ数: 19
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/typescript?since=weekly)

## 今回のTrendingの傾向

> AIコーディングエージェントを実務で使いこなすための周辺基盤（スキル・プロトコル・レビュー・UI生成）がTypeScript中心に台頭している

- 一覧の全19件がTypeScriptで、AIエージェント関連のツールや基盤が大半を占めている
- MCPやAgent Skills、AG-UIなどエージェント連携の標準・プロトコル系リポジトリが複数ランクインしている
- Google（stitch-skills、modern-web-guidance-src、design.md）、Meta（astryx）、OpenAI（codex-security）、ChromeDevToolsなど大手発のエージェント向けツールが目立つ
- エージェント本体よりも、レビュー・デザイン・検索・UI生成などエージェントを支える周辺ツールが多い
- ローカル実行・セルフホストを謳うツール（nod、OpenMausBot、mailflare、qmdなど）が複数見られる

### 主なテーマ

- **エージェント連携の標準・プロトコル**: ag-ui-protocol/ag-uiはエージェントとフロントエンドを接続するイベントベースのプロトコル、google-labs-code/stitch-skillsはAgent Skillsオープン標準準拠のスキル集、ChromeDevTools/chrome-devtools-mcpはMCP経由でエージェントにブラウザ制御を提供しており、エージェントとツール・アプリ間の接続標準を整える動きが複数見られる。（`ag-ui-protocol/ag-ui`、`google-labs-code/stitch-skills`、`ChromeDevTools/chrome-devtools-mcp`）
- **コーディングエージェントの出力品質・レビュー基盤**: GoogleChrome/modern-web-guidance-srcは最新のWebベストプラクティスをエージェントのコンテキストに供給し、backnotprop/plannotatorは複数エージェントの計画やコード差分への注釈・フィードバック送信を可能にするなど、エージェントの生成物を改善・検証するためのツールが登場している。（`GoogleChrome/modern-web-guidance-src`、`backnotprop/plannotator`、`openai/codex-security`）
- **エージェント向けデザインシステム・生成UI**: meta/astryxは人間とAIエージェントの両方を想定したデザインシステム、google-labs-code/design.mdはエージェントに視覚的アイデンティティを伝えるDESIGN.md仕様、a2ui-project/a2uiはエージェントがUIをデータとして記述しネイティブコンポーネントで描画する生成UIフレームワークであり、デザイン領域のエージェント対応が進んでいる。（`meta/astryx`、`google-labs-code/design.md`、`a2ui-project/a2ui`）
- **ローカル・セルフホスト型のパーソナル/チームエージェント**: n8n-io/nodはユーザーのマシン上で動くパーソナルエージェント、milind-soni/OpenMausBotはローカルファーストのGrok Bot代替、CopilotKit/OpenBotとlobehub/lobehubはセルフホスト可能なチーム向けエージェント基盤であり、データを手元に置く運用を重視するプロダクトが複数ある。（`n8n-io/nod`、`milind-soni/OpenMausBot`、`CopilotKit/OpenBot`、`lobehub/lobehub`）
- **ローカル検索・ドキュメント基盤とエージェント統合**: tobi/qmdはBM25・ベクトル検索・LLM再ランキングをローカルで実行しMCP経由でエージェントと統合できる検索エンジン、dream-num/univerはAIエージェントへの組み込みを想定したOffice SDKであり、エージェントが参照・操作するデータ基盤側の整備も見られる。（`tobi/qmd`、`dream-num/univer`）

### 補足的な観察

- 期間内スター数の上位はgoogle-labs-code/stitch-skills（2587）、milind-soni/OpenMausBot（2406）、meta/astryx（2042）、GoogleChrome/modern-web-guidance-src（1866）で、いずれもエージェント関連かつ大手・話題性のあるプロジェクトが占めている
- 言語分布は全19件中すべてがTypeScriptで、PythonやRustなど他言語のプロジェクトは一覧に存在しない
- エージェント本体はQwenLM/qwen-code（188）程度で、それより周辺ツールの方がスター数・件数ともに多い傾向がある
- MCPへの言及がstitch-skills、chrome-devtools-mcp、qmd、mailflare、lobehubなど複数リポジトリに散見され、事実上の連携手段として定着しつつある様子がうかがえる

### 言語分布

| Language | Repositories |
|---|---:|
| TypeScript | 19 |

## Repository一覧

### 1. [backnotprop/plannotator](https://github.com/backnotprop/plannotator)

> The workspace to stay in the loop and on top of agents - shape, decide, plan, annotate, review code, share with team, and send all feedback to agents with one click.

- Language: TypeScript
- Stars: 15,570
- Forks: 1,484
- Stars in 1週間: 1,487
- Category: AIエージェント連携レビューツール
- Keywords: `AIコーディングエージェント` `コードレビュー` `注釈` `フィードバック` `ブラウザベース` `ローカル実行`
- Summary source: README

#### README要約

- Plannotatorは、Claude CodeやCodexなど複数のAIコーディングエージェントと連携する、ローカル・ブラウザベースのレビューツールです。
- プラグインやフックを通じてエージェントに接続し、計画や仕様書、HTML、コード差分に注釈を付けてフィードバックをエージェントへ直接送信できます。
- 複数のエージェントを使う開発者やチームが、エージェントの作業内容を確認・承認・修正指示する用途に適しています。
- インストーラーでバイナリと各エージェント用設定を自動構成しますが、GitHubやnpmへのネットワークアクセスが発生する場合があります。

---

### 2. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

> A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor.

- Language: TypeScript
- Stars: 13,925
- Forks: 1,705
- Stars in 1週間: 2,587
- Category: AIエージェントスキル集
- Keywords: `Agent Skills` `Google Stitch` `MCP` `デザインシステム` `コード生成` `プラグイン`
- Summary source: README

#### README要約

- Google Stitch向けのAgent Skillsとプラグインのコレクションで、Agent Skillsオープン標準に準拠している。
- デザイン作成・管理、コード生成、ユーティリティの3つのプラグイン群を提供し、Stitch MCPサーバーと連携して動作する。
- Codex、Claude Code、Cursor、Gemini CLIなどのコーディングエージェントで利用でき、デザインからReact/React Nativeコードへの変換などを支援する。
- 利用にはStitch MCPサーバーの設定が必須で、npx plugins/skillsコマンドまたはマーケットプレイス経由でインストールする。

---

### 3. [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src)

> Keep your coding agent up to date with the latest web best practices

- Language: TypeScript
- Stars: 11,628
- Forks: 853
- Stars in 1週間: 1,866
- Category: 開発者ツール
- Keywords: `コーディングエージェント` `Webプラットフォーム` `ベストプラクティス` `CLI` `ブラウザ互換性` `レガシーコード改善`
- Summary source: README

#### README要約

- コーディングエージェントに最新のWebプラットフォームのベストプラクティスとブラウザ互換性データを組み込むスキルセット「Modern Web Guidance」のソースリポジトリ。
- CLI経由でガイドの検索・取得やレガシーパターンのスキャンができ、269のモダンWeb機能をトークン効率よくエージェントのコンテキストに提供する。
- LLMが古いパターンや肥大化したJavaScriptを生成する問題を解決したい開発者や、コーディングエージェントの出力品質を向上させたいチームが対象。
- Node.js 22以降が必要で、npx modern-web-guidance@latest installでインストール可能。匿名の使用データが収集されるがDISABLE_TELEMETRY=1でオプトアウトできる。

---

### 4. [n8n-io/nod](https://github.com/n8n-io/nod)

> Open source personal agent with its own computer. It chases invoices, preps your calls and cancels trials on real websites, and asks before it acts. Runs on your machine with the model you choose. By n8n.

- Language: TypeScript
- Stars: 4,883
- Forks: 727
- Stars in 1週間: 1,695
- Category: AIパーソナルアシスタント
- Keywords: `オープンソース` `AIエージェント` `自動化` `n8n` `プライバシー重視` `タスク管理`
- Summary source: README

#### README要約

- n8nが開発したオープンソースのパーソナルエージェントで、自分専用のコンピュータとブラウザを持ち、実際のウェブサイト上で請求書の追跡、通話の準備、トライアルのキャンセルなどのタスクを実行します。
- Gmail、Calendar、Slack、Notionなどと連携し、ユーザーのマシン上で選択したAIモデルを使用して動作し、実行前には必ず確認を求めます。
- 個人の生産性向上を目指すユーザー向けで、メールの下書き作成、スケジュール管理、ウェブモニタリングなどの日常業務を自動化します。
- macOS 14+、Windows 11、Linuxで利用可能で、ChatGPT Plus/ProまたはAI APIキーが必要です。Apache 2.0ライセンスで、DockerとNode.js 24が必要です。

---

### 5. [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

> Chrome DevTools for coding agents

- Language: TypeScript
- Stars: 59,732
- Forks: 4,844
- Stars in 1週間: 1,105
- Category: 開発者ツール
- Keywords: `MCP` `Chrome DevTools` `ブラウザ自動化` `デバッグ` `パフォーマンス分析` `AIエージェント`
- Summary source: README

#### README要約

- コーディングエージェント（Antigravity、Claude、Cursor、Copilotなど）が実際のChromeブラウザを制御・検査できるようにするMCPサーバーおよびCLIツール。
- Chrome DevToolsを活用したパフォーマンストレースの記録と分析、ネットワークリクエストやコンソールメッセージのデバッグ、Puppeteerによる自動化操作を提供する。
- AIコーディングアシスタントを利用する開発者や、ブラウザ操作を自動化したいエンジニア向けで、Webアプリのデバッグやパフォーマンス改善に活用できる。
- Node.js LTS版とChrome安定版が必要で、npmでインストール可能。ブラウザの内容がMCPクライアントに公開されるため、機密情報の取り扱いに注意が必要。

---

### 6. [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)

> AG-UI: the Agent-User Interaction Protocol. Bring Agents into Frontend Applications.

- Language: TypeScript
- Stars: 22,080
- Forks: 2,198
- Stars in 1週間: 1,105
- Category: AIエージェント通信プロトコル
- Keywords: `AIエージェント` `イベント駆動` `プロトコル` `フロントエンド連携` `TypeScript` `オープンソース`
- Summary source: README

#### README要約

- AG-UIは、AIエージェントとユーザー向けアプリケーションを接続するためのオープンで軽量なイベントベースのプロトコルです。
- エージェントが発行する型付きイベントを双方向ストリームでやり取りし、フレームワークに依存せずにクライアント側でレンダリングできます。
- Webアプリ、モバイル、ターミナル、Slackなどのフロントエンド開発者が、LangChainやCrewAIなどのエージェントを組み込む際に利用します。
- TypeScript、Python、.NETのSDKが提供されており、MITライセンスのオープンソースとして導入可能です。

---

### 7. [meta/astryx](https://github.com/meta/astryx)

> An open source design system that's fully customizable and agent ready

- Language: TypeScript
- Stars: 33,709
- Forks: 2,631
- Stars in 1週間: 2,042
- Category: デザインシステム
- Keywords: `デザインシステム` `React` `TypeScript` `StyleX` `AIエージェント対応` `UIコンポーネント`
- Summary source: README

#### README要約

- Metaが8年間社内で育てたオープンソースのデザインシステムで、人間とAIエージェントの両方が同じツールで構築できるよう設計されている。
- 150以上のアクセシブルなコンポーネント、ブランドレベルのテーマ、ダークモード、テンプレート、CLIを一体で提供し、ビルドプラグイン不要で利用できる。
- React 19以降を使う開発者やデザイナー、AIアシスタントと協働するチームを対象とし、TailwindやCSS Modulesなど既存のスタイル手法と併用可能。
- 現在ベータ版で、npm等で@astryxdesign/coreとテーマをインストールし、CLIのinitでセットアップする。ライセンスはMIT。

---

### 8. [dream-num/univer](https://github.com/dream-num/univer)

> Build your own AI office with Univer Office SDK. Bring editing, calculation, collaboration, and file processing into your product for people and AI agents. Built on an extensible open-source core.

- Language: TypeScript
- Stars: 32,086
- Forks: 2,869
- Stars in 1週間: 1,163
- Category: オフィススイートSDK
- Keywords: `Office SDK` `スプレッドシート` `TypeScript` `プラグイン` `共同編集` `AIエージェント`
- Summary source: README

#### README要約

- Univerは、自社製品内にOfficeアプリケーションを組み込むためのOffice SDKです。
- Web SDKを基盤とし、プラグインで編集・計算・レンダリング機能を構成でき、Server SDKで共同編集やファイル入出力を追加できます。
- スプレッドシートやドキュメントの編集機能を自社アプリやAIエージェントに統合したい開発者向けです。
- このリポジトリはApache-2.0のWeb SDKコアを提供し、商用プラグインやServer SDK、AI SDK拡張は別途ライセンスです。

---

### 9. [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui)

> Open-source generative UI framework: agents stream layout data, and apps render it with native components in React, Angular, Lit, Flutter, SwiftUI and Jetpack Compose.

- Language: TypeScript
- Stars: 18,994
- Forks: 1,511
- Stars in 1週間: 1,265
- Category: 生成UIフレームワーク
- Keywords: `A2UI` `エージェント` `生成UI` `ストリーミング` `ネイティブレンダリング` `TypeScript`
- Summary source: README

#### README要約

- A2UIは、エージェントがUIをデータとして記述し、ネイティブコンポーネントでレンダリングするオープンソースの生成UIフレームワークです。
- ストリーミングに最適化されたプロトコルとスキーマ検証により、エージェントの能力を制限し、安全にUIを生成します。
- React、Angular、Lit、Flutter、SwiftUI、Jetpack Composeなどのレンダラーを提供し、複数プラットフォームで一貫した体験を実現します。
- PythonとTypeScriptのSDK、CLI、評価ツールが含まれ、Apache 2.0ライセンスで公開されています。

---

### 10. [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

> An open-source AI coding agent that lives in your terminal.

- Language: TypeScript
- Stars: 31,019
- Forks: 3,595
- Stars in 1週間: 188
- Category: AIコーディングエージェント
- Keywords: `AIエージェント` `CLI` `マルチプロトコル` `オープンソース` `Qwen` `ターミナル`
- Summary source: README

#### README要約

- Qwen Codeはターミナル、エディタ、デスクトップ、ブラウザ、チャットで動作するオープンソースのAIコーディングエージェントです。
- Auto-Memory、Skills、SubAgents、MCPなどのエージェント機能を標準搭載し、OpenAI、Anthropic、Gemini、Qwenなど複数のAPIプロトコルやローカルモデル（Ollama/vLLM）をサポートします。
- 開発者がプロジェクトのコード理解、編集、テスト実行などをAI支援で行うためのツールで、VS Code、Zed、JetBrainsなどのIDE連携やデスクトップアプリも提供されます。
- Linux/macOS/Windows向けのインストールスクリプト、NPM（Node.js 22+必須）、Homebrewで導入可能で、Qwenアカウント（Plus/Proサブスクリプション）またはAPIキーによる認証が必要です。

---

### 11. [ardia-browser/ardia](https://github.com/ardia-browser/ardia)

> A free Chromium browser for the Mac: Arc's sidebar, Dia's polish. Chat on Discord: discord.gg/TdhuXrbcA6

- Language: TypeScript
- Stars: 3,317
- Forks: 432
- Stars in 1週間: 577
- Category: ブラウザ
- Keywords: `Chromium` `macOS` `サイドバー` `広告ブロック` `プライバシー` `オープンソース`
- Summary source: README

#### README要約

- Mac向けの無料オープンソースChromiumブラウザで、ArcのサイドバーとDiaの洗練されたUIを実現する。
- アドレスバーをサイドバーに移動し、最大3ペインの分割表示、動画のピクチャーインピクチャー、uBlock Origin内蔵による広告・トラッカーブロックを搭載。
- Chrome拡張機能や他ブラウザからのデータ移行に対応し、iCloud経由のエンドツーエンド暗号化同期で複数Mac間で利用できる。
- macOS 14 Sonoma以降のApple Silicon専用で、DMGまたはHomebrewでインストール可能。Intel Macは非対応。

---

### 12. [openai/codex-security](https://github.com/openai/codex-security)

> OpenAI's Codex Security CLI and TypeScript SDK for finding, validating, and fixing security vulnerabilities. npm: https://www.npmjs.com/package/@openai/codex-security

- Language: TypeScript
- Stars: 14,462
- Forks: 1,154
- Stars in 1週間: 226
- Category: セキュリティスキャンツール
- Keywords: `脆弱性スキャン` `CLI` `TypeScript SDK` `CI/CD` `GitHub Actions` `SARIF`
- Summary source: README

#### README要約

- OpenAIのCodex Securityは、コード内の脆弱性を発見・調査・修正するためのCLIおよびTypeScript SDKです。
- リポジトリやGit差分のスキャン、検証、パッチ生成、SECURITY.md作成、脅威モデル保存、SARIF/JSON/CSVエクスポートなどを提供します。
- 開発者やCI/CDパイプライン、GitHub Actionsやコンテナ環境での自動化スキャンを対象としています。
- Node.js 22.13.0+（22.x系）または24.x/26.xとPython 3.10+が必要で、npmでグローバルインストール後にcs loginでサインインします。

---

### 13. [hieunc229/mailflare](https://github.com/hieunc229/mailflare)

> Email for professionals and teams

- Language: TypeScript
- Stars: 7,902
- Forks: 1,428
- Stars in 1週間: 462
- Category: セルフホスト型メール・グループウェア
- Keywords: `セルフホスト` `カスタムドメイン` `メール` `カレンダー` `Cloudflare` `AIエージェント`
- Summary source: README

#### README要約

- Google Workspaceのセルフホスト代替で、カスタムドメインのメール、カレンダー、Drive、予約、AIエージェントを提供する。
- メールはCloudflare Email、Resend、Amazon SESで送受信し、ルーティングルール、繰り返し予定、公開予約リンク、ファイル共有、MCP連携のAI機能を備える。
- 独自ドメインでメールや予約、ファイル共有を運用したい個人やチーム向けで、Google TakeoutやIMAPからの移行にも対応する。
- Cloudflare Workers、Docker、Vercelにデプロイでき、受信は無料、送信はResendやSESの無料枠を利用可能だが、Cloudflare APIトークンの設定が必要。

---

### 14. [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)

> Open-source Grok Bot alternative with a virtual machine that bots can use

- Language: TypeScript
- Stars: 28,837
- Forks: 4,099
- Stars in 1週間: 2,406
- Category: AIエージェントプラットフォーム
- Keywords: `Grok Bot` `オープンソース` `ローカルファースト` `AIボット` `チャットアプリ` `Claude/Codex`
- Summary source: README

#### README要約

- Grok Botのオープンソース代替として、独自のAIボットチームをチャットアプリ内で運用できるツール。
- ClaudeやCodexなどのCLIをローカルで実行し、各ボットが独自のモデル・クラウドコンピュータ・接続アプリを持つ。
- ローカルファーストを重視するユーザー向けで、既存のAIサブスクリプションを活用し、データを`~/.openmausbot`に保存する。
- macOS/Windows/Linux向けに署名済みインストーラーを提供。ホスト制御はmacOSとUbuntu Xorgで明示的なオプトインが必要。

---

### 15. [Viren070/AIOStreams](https://github.com/Viren070/AIOStreams)

> AIOStreams brings your Stremio addons, debrid services and Usenet together into one list, filtered, sorted and formatted your way, and plays it in Stremio or in its own apps for every screen.

- Language: TypeScript
- Stars: 3,364
- Forks: 979
- Stars in 1週間: 70
- Category: メディアストリーミング統合ツール
- Keywords: `Stremio` `debrid` `Usenet` `ストリーミング` `アドオン統合` `メディアサーバー`
- Summary source: README

#### README要約

- Stremioアドオン、debridサービス、Usenetを一つのリストに統合し、フィルタリング・ソート・フォーマットしてStremioや独自アプリで再生するツール。
- 重複除去、解像度・音質・言語などでのフィルタリング、複数条件でのソート、カスタムフォーマッター、カタログ管理、グループとバリアント機能を提供。
- 複数のストリーミングソースを一元管理したいユーザー向けで、ブラウザ、デスクトップ、Android、TVなど多様なデバイスで視聴可能。
- パブリックインスタンスまたはセルフホストで利用でき、Docker対応。コンテンツはホストせず、利用者が各サービスの規約と法律に従う責任がある。

---

### 16. [lobehub/lobehub](https://github.com/lobehub/lobehub)

> 🤯 LobeHub - Super-Agents on Your Team. Add super-agents to the chats your team already uses.They take on work by themselves and get better every week.

- Language: TypeScript
- Stars: 86,238
- Forks: 16,369
- Stars in 1週間: 342
- Category: AIエージェント基盤
- Keywords: `スーパーエージェント` `チームチャット連携` `マルチエージェント` `MCPサーバー` `セルフホスト` `TypeScript`
- Summary source: README

#### README要約

- LobeHubは、チームが既に使っているチャットに「スーパーエージェント」を追加し、自律的に作業を引き受けて週ごとに改善していくAIエージェント基盤です。
- 任意のIMアプリ・エージェント・モデルを一箇所に接続でき、複数タスクの並列実行や、指示なしに適したタスクを自律的に見つけて引き受ける仕組みを備えています。
- チームチャット（Discord等）で機能リクエストや設計・リリース・ドキュメント作業をエージェントに任せたい開発チームやAIGC開発者が対象で、マーケットプレイスからエージェント・MCPサーバー・スキルを追加できます。
- LobeHub Cloudの利用か、Docker Compose（推奨）またはワンクリックデプロイでのセルフホストが可能で、現在活発に開発中のためフィードバックが歓迎されています。

---

### 17. [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)

> The open, self-hostable alternative to closed AI bots. Production-ready, fully customizable, and plugs into every stack: any agent, any model, any tool.

- Language: TypeScript
- Stars: 13,921
- Forks: 1,744
- Stars in 1週間: 790
- Category: AIワークスペース
- Keywords: `AIコワーカー` `セルフホスト` `エージェント` `ワークスペース` `企業向け` `オープンソース`
- Summary source: README

#### README要約

- OpenBotは、企業向けのAIコワーカーを構築・運用するための、モジュール式でセルフホスト可能なオープンソースワークスペースです。
- 任意のAIモデルや既存のエージェントを接続でき、AG-UIやMCPを介してツール連携やカスタマイズが可能です。
- チームでの利用を想定しており、サインイン、権限管理、承認、監査といったガバナンス機能を備えています。
- ローカル環境での手軽な実行から、Kubernetesを用いた本番環境へのデプロイまで対応しています。

---

### 18. [google-labs-code/design.md](https://github.com/google-labs-code/design.md)

> A format specification for describing a visual identity to coding agents. DESIGN.md gives agents a persistent, structured understanding of a design system.

- Language: TypeScript
- Stars: 29,200
- Forks: 2,359
- Stars in 1週間: 207
- Category: デザインシステム仕様
- Keywords: `DESIGN.md` `デザイントークン` `コーディングエージェント` `CLI` `lint` `Tailwind`
- Summary source: README

#### README要約

- コーディングエージェントに視覚的アイデンティティを伝えるためのフォーマット仕様「DESIGN.md」を定義するプロジェクト。
- YAMLのデザイントークンとMarkdownの設計根拠を組み合わせ、lint・diff・exportコマンドを持つCLIで検証や形式変換ができる。
- デザインシステムをエージェントに永続的かつ構造化して理解させたい開発者やデザイナー向け。
- npmの@google/design.mdをnpxで実行して導入。仕様はalpha版で変更の可能性があり、Windowsではdesignmdエイリアス使用が推奨される。

---

### 19. [tobi/qmd](https://github.com/tobi/qmd)

> mini cli search engine for your docs, knowledge bases, meeting notes, whatever. Tracking current sota approaches while being all local

- Language: TypeScript
- Stars: 31,703
- Forks: 1,996
- Stars in 1週間: 380
- Category: 検索エンジン
- Keywords: `全文検索` `セマンティック検索` `ローカルLLM` `MCP` `CLI` `マークダウン`
- Summary source: README

#### README要約

- QMDはマークダウンノート、会議記録、ドキュメント、ナレッジベースをインデックス化するオンデバイス検索エンジンです。
- BM25全文検索、ベクトルセマンティック検索、LLM再ランキングを組み合わせ、node-llama-cppとGGUFモデルでローカル実行します。
- CLIツールとしてキーワード・自然言語検索が可能で、MCPサーバー経由でAIエージェントとの統合もサポートします。
- npm/bunでグローバルインストール後、collection addでコレクションを作成し、embedで埋め込みを生成して使用します。

---
