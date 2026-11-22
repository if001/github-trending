+++
title = 'GitHub Trending 1週間レポート (typescript) - 2026/11/22'
date = 2026-11-22T00:59:57.701Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'typescript']
+++

# GitHub Trending レポート

- 取得日時: 2026年11月22日 0:59:57
- Language: typescript
- Date range: 1週間
- 対象リポジトリ数: 17
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/typescript?since=weekly)

## 今回のTrendingの傾向

> AIコーディングエージェントを実務に組み込むための周辺基盤（レビュー・プロトコル・スキル・UI生成）がTypeScript製ツールとして集中して台頭している

- 一覧の全17件がTypeScript製で、言語分布は完全にTypeScript一色となっている
- Claude Code、Codex、Cursor、Gemini CLIなど複数のコーディングエージェントを対象とした連携ツールが多数を占める
- MCP（Model Context Protocol）やAG-UI、Agent Skillsなど、エージェント連携の標準プロトコル・仕様への対応を謳うリポジトリが目立つ
- Google（Chromeチーム、Google Labs）やMeta、OpenAI、QwenLMなど大手企業・組織発のプロジェクトが複数ランクインしている
- エージェント本体よりも、レビュー、デザイン変換、セキュリティスキャン、UIレンダリングといった周辺ワークフローを支えるツールが多い

### 主なテーマ

- **エージェント連携の標準プロトコルと仕様**: ag-ui-protocol/ag-uiは31種類のイベントタイプを持つエージェント・ユーザー間通信プロトコル、google-labs-code/stitch-skillsはAgent Skillsオープン標準準拠のスキル集、google-labs-code/design.mdはエージェントにデザインシステムを伝えるフォーマット仕様であり、エージェントとのやり取りを標準化するレイヤーが複数登場している（`ag-ui-protocol/ag-ui`、`google-labs-code/stitch-skills`、`google-labs-code/design.md`）
- **コーディングエージェント向け開発支援ツール**: GoogleChrome/modern-web-guidance-srcは最新Web標準のガイドラインをエージェントのコンテキストに注入し、ChromeDevTools/chrome-devtools-mcpはブラウザ制御・パフォーマンス解析をMCP経由で提供、openai/codex-securityは脆弱性スキャンと修正をCLI/SDKで提供するなど、エージェントの生成品質や検証を高めるツールが揃っている（`GoogleChrome/modern-web-guidance-src`、`ChromeDevTools/chrome-devtools-mcp`、`openai/codex-security`）
- **エージェント駆動のUI・デザイン生成**: meta/astryxは人間とAIの両方を想定したデザインシステム、a2ui-project/a2uiはエージェントがUIをデータとして記述し複数フレームワークのネイティブコンポーネントで描画する生成UIフレームワーク、dream-num/univerはAIエージェント向けにOffice機能を組み込むSDKであり、エージェントがUIやドキュメントを生成・操作する方向性が見える（`meta/astryx`、`a2ui-project/a2ui`、`dream-num/univer`）
- **エージェントの運用・管理プラットフォーム**: backnotprop/plannotatorはエージェントの計画や成果物への注釈・レビューを一元化し、milind-soni/OpenMausBotは複数ボットをチャット感覚で管理し、lobehub/lobehubはチームチャットに自律エージェントを追加し、CopilotKit/OpenBotはセルフホスト可能なAIワークスペースを提供するなど、エージェントを日常的に運用するための管理層が複数登場している（`backnotprop/plannotator`、`milind-soni/OpenMausBot`、`lobehub/lobehub`、`CopilotKit/OpenBot`）

### 補足的な観察

- 期間中スター数の上位はdream-num/univer（7240）、GoogleChrome/modern-web-guidance-src（4400）、meta/astryx（3967）、milind-soni/OpenMausBot（3909）で、用途の異なるプロジェクトが混在している
- a2ui-project/a2ui（383）やgoogle-labs-code/design.md（150）、Viren070/AIOStreams（135）などスター数は少ないが、プロトコルや仕様系の新規プロジェクトがランクインしている
- QwenLM/qwen-codeのようにターミナルで動くエージェント本体もあるが、多くはエージェントを補助する側のツールであり、本体より周辺エコシステムの充実が目立つ
- AI関連以外ではViren070/AIOStreams（Stremio連携のストリーミング統合）やhieunc229/mailflare（セルフホスト型メール・グループウェア）が少数派として存在する

### 言語分布

| Language | Repositories |
|---|---:|
| TypeScript | 17 |

## Repository一覧

### 1. [backnotprop/plannotator](https://github.com/backnotprop/plannotator)

> The workspace to stay in the loop and on top of agents - shape, decide, plan, annotate, review code, share with team, and send all feedback to agents with one click.

- Language: TypeScript
- Stars: 14,166
- Forks: 1,411
- Stars in 1週間: 3,396
- Category: AIエージェント連携レビューツール
- Keywords: `コードレビュー` `注釈` `AIエージェント` `プランレビュー` `Inbox` `フィードバック共有`
- Summary source: README

#### README要約

- AIコーディングエージェント向けのローカル・ブラウザベースのレビュー画面で、計画や成果物に注釈を付けてフィードバックをエージェントに返せるツール。
- プラグインやフック経由でClaude Code、Codex、Copilot CLI等と連携し、計画・Markdown・HTMLの注釈、Git/GitHub/GitLab等の差分やPRのコードレビュー、ガイド付きレビューを提供する。
- 複数エージェントや個人アシスタントを使う開発者が、Inbox画面で質問・決定・プロトタイプを一元確認し、チームとリンク共有してフィードバックを集める用途に向く。
- インストーラーがバイナリを導入し各エージェントを自動検出して設定する。共有リンクは大きいものが暗号化され7日で期限切れになり、環境変数で無効化できる。

---

### 2. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

> A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor.

- Language: TypeScript
- Stars: 11,439
- Forks: 1,439
- Stars in 1週間: 2,431
- Category: 開発ツール
- Keywords: `Agent Skills` `Google Stitch` `MCP` `デザインシステム` `コード生成` `プラグイン`
- Summary source: README

#### README要約

- Google Stitch向けのエージェントスキルとプラグインのコレクションで、Agent Skillsオープン標準に準拠している。
- デザイン生成・コード変換・ユーティリティの3つのプラグイン群を提供し、React/React Nativeコンポーネント生成やDESIGN.md管理などを支援する。
- Codex、Claude Code、Cursor、Gemini CLIなどのコーディングエージェントユーザーが、Stitchデザインを実装に変換する際に使用する。
- Stitch MCPサーバーの事前設定が必須で、スキル間に依存関係があるため選択的インストール時は必要な依存関係をすべて含める必要がある。

---

### 3. [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src)

> Keep your coding agent up to date with the latest web best practices

- Language: TypeScript
- Stars: 9,899
- Forks: 794
- Stars in 1週間: 4,400
- Category: 開発者ツール
- Keywords: `コーディングエージェント` `Web標準` `ベストプラクティス` `CLI` `ブラウザ互換性` `モダンWeb`
- Summary source: README

#### README要約

- コーディングエージェントに最新のWebプラットフォームのベストプラクティスとブラウザ互換性データを組み込むためのスキルセット「Modern Web Guidance」のソースリポジトリです。
- CLIを通じてエージェントのコンテキストに専門家監修のガイドラインを提供し、レガシーなパターンを避けてモダンなブラウザAPI、パフォーマンス、アクセシビリティに配慮したコード生成を促します。
- 古い実装パターンを生成しがちなコーディングエージェントや、最新のWeb標準に沿った本番向けコードを効率的に書きたい開発者を対象としています。
- Node.js 22以降が必要で、npx modern-web-guidance@latest install でインストールできます。匿名の利用情報が収集されますが、DISABLE_TELEMETRY=1 でオプトアウト可能です。

---

### 4. [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

> Chrome DevTools for coding agents

- Language: TypeScript
- Stars: 58,695
- Forks: 4,905
- Stars in 1週間: 2,795
- Category: 開発者ツール
- Keywords: `Chrome DevTools` `MCP` `ブラウザ自動化` `デバッグ` `パフォーマンス解析` `Puppeteer`
- Summary source: README

#### README要約

- コーディングエージェントがChromeブラウザを制御・検査できるようにするMCPサーバーおよびCLIツール。
- パフォーマンストレースの記録、ネットワーク解析、スクリーンショット撮影、Puppeteerによる自動化を提供。
- Claude、Cursor、CopilotなどのAIコーディングアシスタントを利用する開発者向け。
- Node.js LTSとChrome安定版が必要で、npxで導入可能。ブラウザ内容がMCPクライアントに公開される点に注意。

---

### 5. [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)

> AG-UI: the Agent-User Interaction Protocol. Bring Agents into Frontend Applications.

- Language: TypeScript
- Stars: 21,016
- Forks: 2,142
- Stars in 1週間: 3,792
- Category: AIエージェント通信プロトコル
- Keywords: `AIエージェント` `イベントストリーム` `プロトコル` `フロントエンド統合` `TypeScript` `双方向通信`
- Summary source: README

#### README要約

- AG-UIは、AIエージェントとユーザー向けアプリケーションを接続するオープンで軽量なイベントベースのプロトコルです。
- エージェントが型付きイベントを発行し、クライアントがそれをレンダリングする双方向イベントストリームを提供し、31種類のイベントタイプを定義しています。
- Webアプリ、モバイルアプリ、ターミナル、SlackなどのフロントエンドでAIエージェントを利用したい開発者が対象で、LangChain、CrewAI、Google ADKなど主要フレームワークと統合可能です。
- TypeScript、Python、.NETのSDKが提供され、npx create-ag-ui-appで新規アプリを作成でき、MITライセンスのオープンソースです。

---

### 6. [meta/astryx](https://github.com/meta/astryx)

> An open source design system that's fully customizable and agent ready

- Language: TypeScript
- Stars: 31,813
- Forks: 2,500
- Stars in 1週間: 3,967
- Category: デザインシステム
- Keywords: `React` `TypeScript` `StyleX` `デザインシステム` `UIコンポーネント` `AI対応`
- Summary source: README

#### README要約

- Metaが8年かけて社内で育てたオープンソースのデザインシステムで、React 19+とStyleX上に構築され、現在ベータ版である。
- 150以上のアクセシブルなコンポーネント、ブランドレベルのテーマ設定、ダークモード、テンプレート、CLIを一つの統合システムとして提供する。
- 人間とAIアシスタントの両方が同じツールとドキュメントで開発できるよう設計されており、TailwindやCSS Modulesなど既存のスタイリング手法と併用可能。
- npmやpnpmで@astryxdesign/coreとテーマパッケージをインストールし、CLIのinitコマンドでセットアップを完了する。ビルドプラグインは不要。

---

### 7. [dream-num/univer](https://github.com/dream-num/univer)

> Build your own AI office with Univer Office SDK. Bring editing, calculation, collaboration, and file processing into your product for people and AI agents. Built on an extensible open-source core.

- Language: TypeScript
- Stars: 31,101
- Forks: 2,834
- Stars in 1週間: 7,240
- Category: オフィスSDK
- Keywords: `Office SDK` `スプレッドシート` `ドキュメント` `TypeScript` `プラグイン` `AIエージェント`
- Summary source: README

#### README要約

- Univerは、自社製品内にOfficeアプリケーションを構築するためのOffice SDKです。
- Web SDKを基盤とし、プラグイン構成でスプレッドシートやドキュメントの編集・計算・レンダリング機能を提供します。
- 自社アプリやAIエージェントに編集・計算・コラボレーション・ファイル処理機能を組み込みたい開発者向けです。
- このリポジトリはApache-2.0のオープンソースコアを提供し、商用プラグインやServer SDKは別途ライセンスで配布されます。

---

### 8. [a2ui-project/a2ui](https://github.com/a2ui-project/a2ui)

> Open-source generative UI framework: agents stream layout data, and apps render it with native components in React, Angular, Lit, Flutter, SwiftUI and Jetpack Compose.

- Language: TypeScript
- Stars: 17,768
- Forks: 1,435
- Stars in 1週間: 383
- Category: 生成UIフレームワーク
- Keywords: `A2UI` `エージェント` `生成UI` `ストリーミング` `ネイティブレンダリング` `マルチプラットフォーム`
- Summary source: README

#### README要約

- A2UIは、エージェントがUIをデータとして記述し、ネイティブコンポーネントでレンダリングするオープンソースの生成UIフレームワークです。
- ストリーミングに最適化されたプロトコルと厳密なスキーマ検証により、エージェントの能力を制限し、安全で高性能なUIを実現します。
- React、Angular、Lit、Flutter、SwiftUI、Jetpack Composeなどの主要フレームワーク向けレンダラーと、Python/TypeScript/Dart/SwiftのエージェントSDKを提供します。
- リモートレンダリングや信頼境界を越えるエージェント連携に適しており、Apache 2.0ライセンスで公開されています。

---

### 9. [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

> An open-source AI coding agent that lives in your terminal.

- Language: TypeScript
- Stars: 30,850
- Forks: 3,574
- Stars in 1週間: 667
- Category: AIコーディングエージェント
- Keywords: `オープンソース` `マルチプロトコル` `ターミナル` `エージェント` `Qwen` `TypeScript`
- Summary source: README

#### README要約

- Qwen Codeは、ターミナル、エディタ、デスクトップ、ブラウザ、チャットで動作するオープンソースのAIコーディングエージェントです。
- Auto-Memory、Skills、SubAgents、MCPなどのエージェント機能を標準搭載し、OpenAI、Anthropic、Gemini、Qwenなど複数のAPIプロトコルやローカルモデル（Ollama/vLLM）をサポートします。
- 開発者がプロジェクトのコード理解、Issue作成、PR提出、コードレビュー、テスト実行などをAIに委譲する際に利用します。
- Linux/macOS/Windows向けのインストールスクリプト、NPM（Node.js 22+必須）、Homebrewで導入可能で、Qwenアカウント（Plus/Proサブスクリプション）またはAPIキーによる認証が必要です。

---

### 10. [openai/codex-security](https://github.com/openai/codex-security)

> OpenAI's Codex Security CLI and TypeScript SDK for finding, validating, and fixing security vulnerabilities. npm: https://www.npmjs.com/package/@openai/codex-security

- Language: TypeScript
- Stars: 14,254
- Forks: 1,126
- Stars in 1週間: 774
- Category: セキュリティスキャンツール
- Keywords: `脆弱性スキャン` `CLI` `TypeScript SDK` `CI/CD` `GitHub Actions` `SARIF`
- Summary source: README

#### README要約

- OpenAIのCodex Securityは、コード内の脆弱性を発見・調査・修正するためのCLIおよびTypeScript SDKです。
- リポジトリやGit差分のスキャン、検証、パッチ生成、SECURITY.md作成、脅威モデルの保存、SARIF/JSON/CSVエクスポートなどを提供します。
- 開発者やセキュリティ担当者がローカル、CI、GitHub Actions、コンテナ環境で自動化されたセキュリティスキャンを実行する用途に適しています。
- Node.js 22.13.0+（22.x系）または24.x/26.xとPython 3.10+が必要で、npmでグローバルインストール後にcs loginとcs scanで開始します。

---

### 11. [hieunc229/mailflare](https://github.com/hieunc229/mailflare)

> Email for professionals and teams

- Language: TypeScript
- Stars: 7,418
- Forks: 1,301
- Stars in 1週間: 1,236
- Category: セルフホスト型メール・グループウェア
- Keywords: `セルフホスト` `カスタムドメインメール` `Cloudflare Workers` `Docker` `AIエージェント` `Google Workspace代替`
- Summary source: README

#### README要約

- Google Workspaceのセルフホスト代替として、カスタムドメインのメール、カレンダー、ドライブ、予約、AIエージェントを提供するツール。
- Cloudflare Email、Resend、Amazon SESでの送受信、ルーティングルール、繰り返しイベント、公開予約リンク、ファイル共有、MCP経由のAI連携に対応。
- 独自ドメインでメールやスケジュール管理を自前運用したい個人やチーム向けで、34言語をサポート。
- Cloudflare WorkersまたはDockerでデプロイでき、受信は無料、送信はResendやSESの無料枠が利用可能だがCF_TOKENの設定が必須。

---

### 12. [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot)

> Open-source Grok Bot alternative with a virtual machine that bots can use

- Language: TypeScript
- Stars: 26,512
- Forks: 3,782
- Stars in 1週間: 3,909
- Category: AIエージェント管理ツール
- Keywords: `AIボット` `チャットアプリ` `ローカルファースト` `オープンソース` `Claude` `Codex`
- Summary source: README

#### README要約

- OpenMausBotは、Grok Botに着想を得たオープンソースのAIボット管理チャットアプリです。
- 各ボットは独自のモデル、クラウドコンピュータ、接続アプリを持ち、ClaudeやCodexなどのCLIをローカルで実行します。
- 開発者やAIエージェントを活用したいユーザーが、複数のボットをチャット感覚で管理・運用するのに適しています。
- macOS、Windows、Ubuntu、Fedora向けにパッケージが提供され、ローカルファーストでデータは`~/.openmausbot`に保存されます。

---

### 13. [Viren070/AIOStreams](https://github.com/Viren070/AIOStreams)

> AIOStreams brings your Stremio addons, debrid services and Usenet together into one list, filtered, sorted and formatted your way, and plays it in Stremio or in its own apps for every screen.

- Language: TypeScript
- Stars: 3,295
- Forks: 960
- Stars in 1週間: 135
- Category: メディアストリーミング統合ツール
- Keywords: `Stremio` `debrid` `Usenet` `アドオン統合` `ストリーミング` `メディアサーバー`
- Summary source: README

#### README要約

- Stremioアドオン、debridサービス、Usenetを一つのリストに統合し、フィルタリング・ソート・フォーマットしてStremioや独自アプリで再生するツール。
- 重複除去、解像度・品質・言語などのフィルタ、任意の条件でのソート、カスタムフォーマッタ、カタログ管理などのルールを一元設定できる。
- 複数のアドオンやサービスを個別に管理する手間を省きたいStremioユーザーや、debrid・Usenet利用者向け。
- パブリックインスタンスで無料利用可能だが、セルフホストもでき、Usenetエンジンなどの追加機能が得られる。コンテンツはホストせず、利用は自己責任。

---

### 14. [lobehub/lobehub](https://github.com/lobehub/lobehub)

> 🤯 LobeHub - Super-Agents on Your Team. Add super-agents to the chats your team already uses.They take on work by themselves and get better every week.

- Language: TypeScript
- Stars: 85,952
- Forks: 16,339
- Stars in 1週間: 489
- Category: AIエージェントプラットフォーム
- Keywords: `スーパーエージェント` `チームチャット` `自律タスク実行` `マーケットプレイス` `MCPサーバー` `セルフホスト`
- Summary source: README

#### README要約

- LobeHubは、チームが既に使っているチャットに自律的に作業をこなす「スーパーエージェント」を追加するためのプラットフォームです。
- 任意のIMアプリやモデルへの柔軟な接続、複数タスクの並列実行、エージェントが自ら仕事を見つけて引き受ける仕組みを備えています。
- チームのチャットにAIエージェントを参加させ、機能リクエストへの対応やドキュメント作成などの業務を任せたい開発チームや組織を対象としています。
- LobeHub Cloudの利用またはDocker Composeによるセルフホストが可能で、現在も活発に開発中のためフィードバックが歓迎されています。

---

### 15. [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)

> The open, self-hostable alternative to closed AI bots. Production-ready, fully customizable, and plugs into every stack: any agent, any model, any tool.

- Language: TypeScript
- Stars: 13,139
- Forks: 1,643
- Stars in 1週間: 922
- Category: AIワークスペース
- Keywords: `AIコワーカー` `セルフホスト` `AG-UI` `エンタープライズ` `Kubernetes` `オープンソース`
- Summary source: README

#### README要約

- OpenBotは、AIコワーカーを企業で活用するためのモジュール式・セルフホスト可能なワークスペースです。
- モデルやエージェントを自由に選択でき、AG-UIやMCPを通じて既存のエージェントやツールと連携します。
- 個人の実験からチームでの本番運用まで対応し、Mac/WindowsアプリやKubernetesへのデプロイが可能です。
- MITライセンスのオープンソースですが、CopilotKit Intelligenceは別途ライセンスが必要で、ローカル実行時もライセンス取得が必要です。

---

### 16. [google-labs-code/design.md](https://github.com/google-labs-code/design.md)

> A format specification for describing a visual identity to coding agents. DESIGN.md gives agents a persistent, structured understanding of a design system.

- Language: TypeScript
- Stars: 29,017
- Forks: 2,334
- Stars in 1週間: 150
- Category: デザインシステム仕様
- Keywords: `DESIGN.md` `デザイントークン` `コーディングエージェント` `YAML` `CLI` `W3C Design Token`
- Summary source: README

#### README要約

- コーディングエージェントに視覚的アイデンティティを伝えるためのフォーマット仕様「DESIGN.md」を定義するプロジェクト。
- YAMLのデザイントークンとMarkdownの設計根拠を組み合わせ、lint・diff・exportコマンドを持つCLIを提供する。
- エージェントにデザインシステムを永続的かつ構造化して理解させたい開発者やデザイナーが対象。
- npmの@google/design.mdからnpxで実行可能。Windowsではdesignmdエイリアス推奨。仕様はalpha版で変更の可能性あり。

---

### 17. [tobi/qmd](https://github.com/tobi/qmd)

> mini cli search engine for your docs, knowledge bases, meeting notes, whatever. Tracking current sota approaches while being all local

- Language: TypeScript
- Stars: 31,322
- Forks: 1,977
- Stars in 1週間: 206
- Category: 検索エンジン
- Keywords: `全文検索` `セマンティック検索` `ローカルLLM` `MCP` `マークダウン` `エージェント`
- Summary source: README

#### README要約

- QMDはマークダウンのノート、会議記録、ドキュメント、ナレッジベースをインデックス化するオンデバイス検索エンジンです。
- BM25全文検索、ベクトルセマンティック検索、LLMリランキングを組み合わせ、node-llama-cppとGGUFモデルでローカル実行します。
- AIエージェント向けのJSON出力やMCPサーバー機能を備え、エージェントワークフローでの利用を想定しています。
- npmまたはBunでグローバルインストールするか、npx/bunxで直接実行でき、MITライセンスで提供されています。

---
