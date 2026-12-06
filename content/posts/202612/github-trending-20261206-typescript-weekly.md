+++
title = 'GitHub Trending 1週間レポート (typescript) - 2026/12/06'
date = 2026-12-06T02:07:09.977Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'typescript']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月6日 2:07:09
- Language: typescript
- Date range: 1週間
- 対象リポジトリ数: 18
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/typescript?since=weekly)

## 今回のTrendingの傾向

> AIエージェントの運用基盤と開発者ツールがTypeScript製を中心に台頭し、セルフホスト・プライバシー重視のプロダクトが並行して伸びている

- AIエージェント関連が全体の半数以上を占め、特に複数エージェントのオーケストレーションやチームでの共同利用を支える基盤が目立つ
- TypeScriptが全18件中17件を占める圧倒的な言語分布となっており、フロントエンドからバックエンドまで一貫した開発体験が重視されている
- セルフホスト可能なオープンソースプロダクトが複数ランクインし、データプライバシーやベンダーロックイン回避への関心が高い
- 既存の大手サービス（Notion、Google Workspace、Discordなど）の代替を目指すプロダクトが散見される
- MCP（Model Context Protocol）やAgent Skillsなど、AIエージェント間の標準化・相互運用性を意識した設計が複数のリポジトリで採用されている

### 主なテーマ

- **AIエージェントのオーケストレーションとチーム基盤**: 単一のAIエージェントではなく、複数エージェントの管理・並列実行・チームでの共有を目的とした基盤が複数登場している。stablyai/orcaは14,537スターを獲得し、SlackやGitHubからの指示出し、ワークツリー管理、モバイル連携まで対応する。yc-software/qmはチーム向けマルチプレイヤーエージェントハーネスとして、個別メモリや権限管理を備える。（`stablyai/orca`、`yc-software/qm`）
- **AIエージェント向けスキル・プラグインの標準化**: AIエージェントの機能拡張を標準化する動きが見られる。google-labs-code/stitch-skillsはAgent Skillsオープン標準に準拠した16個のスキルを提供し、Claude CodeやCursorなど複数のコーディングエージェントで利用可能。cursor/pluginsも同様に、Cursorエディタ上で動作するプラグインのマーケットプレイスを公式に整備している。（`google-labs-code/stitch-skills`、`cursor/plugins`）
- **セルフホスト型のワークスペースとコミュニケーション代替**: 大手SaaSの代替としてセルフホスト可能なプロダクトが複数ランクインしている。toeverything/AFFiNEはNotion・Miro代替のオールインワンワークスペース、hieunc229/mailflareはGoogle Workspace代替のメール・カレンダー基盤、fluxerapp/fluxerはDiscordに相当するメッセージング・VoIPアプリであり、いずれもプライバシー重視を打ち出している。（`toeverything/AFFiNE`、`hieunc229/mailflare`、`fluxerapp/fluxer`）
- **AIを活用した個人の生産性・創作ツール**: 個人ユーザーの日常生活や創作活動をAIで支援するツールが台頭している。n8n-io/nodは請求書追跡やメール返信を代行するパーソナルエージェント、danielmiessler/LifeOSは永続メモリを持つAIハーネス、WhiteTowerAI/ohmygameはAIによるゲーム開発スタジオ、alexgreensh/anidoodleはコードでアニメーションを生成するツールであり、いずれも個人の自律的な活動を拡張する方向性を持つ。（`n8n-io/nod`、`danielmiessler/LifeOS`、`WhiteTowerAI/ohmygame`、`alexgreensh/anidoodle`）
- **AIエージェントのためのデータ・セキュリティ基盤**: AIエージェントが安全かつ効果的に動作するための周辺基盤が整備されつつある。firecrawl/firecrawlはWebスクレイピングとMarkdown変換でエージェントにクリーンなデータを供給し、Infisical/infisicalはシークレット管理やAIエージェントのアクセス制御を一元化する。Marker-Inc-Korea/AutoRAGはローカルファイルのRAG検索でエージェントの知識基盤を強化する。（`firecrawl/firecrawl`、`Infisical/infisical`、`Marker-Inc-Korea/AutoRAG`）

### 補足的な観察

- stablyai/orcaが14,537スターで突出しており、AIエージェントのオーケストレーションへの関心の高さが数値に表れている
- 言語分布はTypeScriptが18件中17件を占め、残り1件もTypeScript関連のプロジェクトであり、JavaScript/TypeScriptエコシステムの支配的な地位が確認できる
- firecrawl/firecrawlが5,254スターで2位に入り、AIエージェントへのデータ供給基盤としての需要が高いことを示している
- ランキング上位には新規プロジェクトだけでなく、trpc/trpcやprisma/ormといった既存の成熟したライブラリも含まれており、AI時代に向けた設計更新が評価されている

### 言語分布

| Language | Repositories |
|---|---:|
| TypeScript | 18 |

## Repository一覧

### 1. [stablyai/orca](https://github.com/stablyai/orca)

> Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

- Language: TypeScript
- Stars: 158,359
- Forks: 10,206
- Stars in 1週間: 14,537
- Category: AIエージェントIDE
- Keywords: `AIエージェント` `Claude Code` `Codex` `オーケストレーション` `ワークツリー` `モバイル連携`
- Summary source: README

#### README要約

- Orcaは、自分のClaude CodeやCodexなどのサブスクリプションを使ってAIエージェントのボット群を運用できるオープンソースのエージェントIDEです。
- Slack・Linear・GitHubからボットに依頼してPRを作成させたり、チャットUIとCLI間で会話を移したり、複数エージェントのオーケストレーションや並列ワークツリー管理が可能です。
- デスクトップ・モバイル・リモートランタイムに対応し、SSHホストやクラウドVM上でエージェントを動かし続けたい開発者や、AIの出力をレビュー・修正指示したいチームに適しています。
- macOS・Windows・Linux向けにdmg・exe・AppImageやHomebrew・AURでインストールでき、iOS/Androidアプリとペアリング可能。MITライセンスで、匿名利用データの収集とオプトアウトについてはドキュメントを参照してください。

---

### 2. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

> A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor.

- Language: TypeScript
- Stars: 16,731
- Forks: 1,921
- Stars in 1週間: 2,930
- Category: AIエージェントスキル
- Keywords: `Agent Skills` `Google Stitch` `MCP` `デザイン生成` `コーディングエージェント` `プラグイン`
- Summary source: README

#### README要約

- Google Stitch向けのエージェントスキルとプラグインのコレクションで、Agent Skillsオープン標準に準拠している。
- 16個のスキルを3つのプラグイン（stitch-design、stitch-build、stitch-utilities）にまとめ、デザイン生成・コード生成・ユーティリティ機能を提供する。
- Antigravity、Claude Code、Codex、Cursor、GitHub Copilot、OpenCodeなどのコーディングエージェントで利用できる。
- 利用にはStitch MCPサーバーとAPIキーの設定が必要で、npx skillsまたはnpx pluginsコマンドでインストールする。

---

### 3. [yc-software/qm](https://github.com/yc-software/qm)

> Multiplayer agent harness for teams

- Language: TypeScript
- Stars: 16,364
- Forks: 2,026
- Stars in 1週間: 530
- Category: AIエージェント基盤
- Keywords: `マルチプレイヤーエージェント` `Slack連携` `セルフホスト` `TypeScript` `チーム向け` `サンドボックス`
- Summary source: README

#### README要約

- チーム向けのマルチプレイヤーエージェントハーネスで、SlackとWeb上で動作し、自社クラウド・自社モデル・自社キーで運用できる。
- 各人・各ルームごとに独立したメモリ、ファイル、権限、cron、サンドボックスを持ち、常時稼働エージェントがスケジュールやWebhookで裏方作業を継続する。
- チームでの共同利用を想定し、社内情報検索、内部アプリ構築、メール下書き作成、リポジトリ作業、プロジェクト追跡などに使える。
- 導入にはPostgresが必須で、DigitalOceanやRender等でのセルフホストか、npmパッケージ経由のデプロイリポジトリ作成で始められる。MITライセンス。

---

### 4. [cursor/plugins](https://github.com/cursor/plugins)

> Cursor plugin specification and official plugins

- Language: TypeScript
- Stars: 21,910
- Forks: 2,760
- Stars in 1週間: 1,728
- Category: 開発者ツール
- Keywords: `Cursor` `プラグイン` `マーケットプレイス` `エージェント` `MCP` `TypeScript`
- Summary source: README

#### README要約

- Cursor公式のプラグイン集で、開発ツール・フレームワーク・SaaS製品向けの多数のプラグインを収録したマーケットプレイスリポジトリ。
- 各プラグインは独立したディレクトリに配置され、.cursor-plugin/plugin.jsonマニフェスト、スキル、ルール、MCPサーバー定義などで構成される。
- Cursorエディタ上でGitHub、Google系サービス、Salesforce、Slackなどの外部ツール連携やエージェントワークフローを使いたい開発者向け。
- ルートのmarketplace.jsonが全プラグインを管理しており、利用にはCursor環境が前提となる。ライセンスはMIT。

---

### 5. [thesysdev/openui](https://github.com/thesysdev/openui)

> The Open Standard for Generative UI

- Language: TypeScript
- Stars: 18,261
- Forks: 1,341
- Stars in 1週間: 2,111
- Category: 生成UIフレームワーク
- Keywords: `Generative UI` `OpenUI Lang` `ストリーミング` `TypeScript` `LLM` `マルチフレームワーク`
- Summary source: README

#### README要約

- OpenUIは、コンパクトでストリーミングファーストな言語「OpenUI Lang」を中核とした、フレームワーク非依存のフルスタック生成UIフレームワークです。
- コンポーネントライブラリからプロンプトを生成し、LLMの出力をReact/Vue/Svelte/Angular向けランタイムで逐次レンダリングします。
- AIアシスタントやコパイロット、チャット画面など、モデル生成UIを組み込むプロダクト開発者向けの基盤を提供します。
- CLIで雛形アプリを作成でき、MITライセンスです。OpenUI名の暗号資産は公式と無関係と明記されています。

---

### 6. [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE)

> There can be more than Notion and Miro. AFFiNE(pronounced [ə‘fain]) is a next-gen knowledge base that brings planning, sorting and creating all together. Privacy first, open-source, customizable and ready to use.

- Language: TypeScript
- Stars: 82,482
- Forks: 6,235
- Stars in 1週間: 2,797
- Category: ナレッジベース・ワークスペース
- Keywords: `Notion代替` `Miro代替` `ローカルファースト` `オープンソース` `AIアシスタント` `セルフホスト`
- Summary source: README

#### README要約

- AFFiNEはNotionやMiroの代替となる、プライバシー重視・ローカルファーストのオープンソースのオールインワンワークスペースです。
- ドキュメントとホワイトボードが融合したキャンバス上で、リッチテキスト、付箋、データベース、スライドなどあらゆるブロックを自由に配置できます。
- レポート作成やマインドマップ生成を支援するAI機能、リアルタイム共同編集、セルフホスト機能を備え、個人の知識管理からチームの共同作業まで幅広く対応します。
- MITライセンスのコミュニティ版は無料でセルフホスト可能ですが、エンタープライズ版は未公開で、プラグインシステムも今後提供予定です。

---

### 7. [n8n-io/nod](https://github.com/n8n-io/nod)

> Open source personal agent with its own computer. It chases invoices, preps your calls and cancels trials on real websites, and asks before it acts. Runs on your machine with the model you choose. By n8n.

- Language: TypeScript
- Stars: 6,919
- Forks: 998
- Stars in 1週間: 2,161
- Category: AIエージェント
- Keywords: `パーソナルエージェント` `自動化` `n8n` `ローカル実行` `ブラウザ操作` `プライバシー`
- Summary source: README

#### README要約

- n8nが開発したオープンソースのパーソナルエージェントで、自分専用のコンピュータとブラウザを持ち、実際のウェブサイト上で請求書の追跡、通話の準備、トライアルのキャンセルなどの雑務を代行します。
- Gmail、Calendar、Slack、Notionなどのアプリと連携して作業を実行し、ユーザーの記憶を保持して好みを学習します。実行前には必ず確認を求め、Vaultでパスワードやカード情報をモデルから隔離して安全に管理します。
- 請求書処理やメール返信、スケジュール管理などの日常的な事務作業を自動化したい個人ユーザーや、プライバシーを重視してローカル環境でAIエージェントを運用したいユーザーに適しています。
- macOS 14以降（Apple silicon/Intel）、Windows 11プレビュー、Linux x64プレビューで動作し、ChatGPT Plus/ProまたはOpenAI、Anthropicなど20以上のモデルプロバイダーのAPIキーが必要です。Apache 2.0ライセンスで無料ですが、モデル利用料は別途発生します。

---

### 8. [hieunc229/mailflare](https://github.com/hieunc229/mailflare)

> Email and Workspace, open-source for Professionals and Teams

- Language: TypeScript
- Stars: 8,734
- Forks: 1,590
- Stars in 1週間: 894
- Category: セルフホスト型メール・ワークスペース
- Keywords: `メールサーバー` `Google Workspace代替` `セルフホスト` `Cloudflare` `カレンダー` `AIエージェント`
- Summary source: README

#### README要約

- Google Workspaceのセルフホスト型代替で、独自ドメインのメール、カレンダー、Drive、予約、AIエージェント機能を提供する。
- Cloudflare Email、Resend、Amazon SESでの送受信、ルーティングルール、IMAPやGoogle Takeoutからのインポート、複数データベース（D1、PostgreSQL、MySQL等）に対応。
- Cloudflare、Docker、Vercel上で独自メール環境を構築したい個人やチームを対象とし、34言語をサポートする。
- CloudflareアカウントとAPIトークンが必要で、Dockerでは単一コンテナで動作し、Vercel Hobbyプランは非商用利用に限定される。

---

### 9. [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS)

> ⛰️ LifeOS — The AI-powered Life Operating System that helps you hill climb to wherever you're going.

- Language: TypeScript
- Stars: 20,786
- Forks: 2,597
- Stars in 1週間: 408
- Category: AIパーソナルアシスタント基盤
- Keywords: `AIハーネス` `パーソナルAI` `永続メモリ` `Claude Code` `スキルシステム` `TypeScript`
- Summary source: README

#### README要約

- LifeOSは、ユーザーの現状と理想像を把握し、AIがその人を理解した上で目標達成を支援する汎用AIハーネスです。
- 永続メモリ、カスタムスキル、コンテキスト管理、インテリジェントルーティング、自己改善機能を備え、Claude CodeなどのAIコーディングハーネス上で動作します。
- アプリ開発、起業、創作活動など、あらゆる分野でAIを活用したい個人ユーザーを対象としています。
- インストールはAIにプロンプトを渡すだけで完了しますが、セキュリティはユーザー自身の責任であり、システムは常に変化している点に注意が必要です。

---

### 10. [WhiteTowerAI/ohmygame](https://github.com/WhiteTowerAI/ohmygame)

> The open-source studio for making games with AI. Your own one-person game studio. Everything you need to make games with AI, in one app. Game canvas. Bring your own key.

- Language: TypeScript
- Stars: 5,504
- Forks: 632
- Stars in 1週間: 1,590
- Category: AIゲーム開発スタジオ
- Keywords: `AIゲーム開発` `オープンソース` `ゲームキャンバス` `マルチプレイヤー` `プラグイン` `BYOK`
- Summary source: README

#### README要約

- AIでゲームを作るためのオープンソーススタジオアプリで、ゲームの説明を書くとエージェントが設計・コード生成・動作確認・公開まで行う。
- 設計書、画像、動画、3D、音声をコードの隣の1つのキャンバスで管理し、ブラウザで遊べるリンクとして公開できる。
- 個人開発者や小規模チームが、WebゲームやマルチプレイヤーゲームをAI支援で効率的に制作・公開する用途に向いている。
- macOS（Apple silicon）とWindows（x64）向けに提供され、初回起動時にAIプロバイダーかコーディングエージェントの接続が必要。ベータ版のため粗い部分がある可能性がある。

---

### 11. [opengeos/GeoLibre](https://github.com/opengeos/GeoLibre)

> A lightweight, cloud-native GIS platform for visualizing, exploring, and analyzing geospatial data. It runs in the web browser, on the desktop, on mobile, and inside Jupyter notebooks.

- Language: TypeScript
- Stars: 9,226
- Forks: 1,055
- Stars in 1週間: 313
- Category: 地理空間情報システム（GIS）プラットフォーム
- Keywords: `クラウドネイティブGIS` `WebAssembly` `ジオプロセシング` `マルチプラットフォーム` `オープンソース` `データプライバシー`
- Summary source: README

#### README要約

- 地理空間データの可視化・探索・分析を行う、無料でオープンソースの軽量クラウドネイティブGISプラットフォーム。
- WebAssembly上で動作する1,000以上のジオプロセシングツールを搭載し、サーバー不要でデータをローカルに保持したままブラウザ上で地形・水文・LiDAR・リモートセンシング・ベクター解析を実行できる。
- ソフトウェア環境のセットアップなしで地理空間データを扱いたい研究者・学生・講師、およびPythonやRコードと連携したいデータサイエンティストを対象としている。
- Webブラウザ、デスクトップアプリ、モバイルアプリ、Jupyterノートブックなど多様な環境で動作し、MapLibre GL JS、Mapbox GL JS、CesiumJS、ArcGIS Maps SDKの4つのレンダリングエンジンを切り替え可能。

---

### 12. [fluxerapp/fluxer](https://github.com/fluxerapp/fluxer)

> A free and open source instant messaging and VoIP chat app built for friends, groups, and communities.

- Language: TypeScript
- Stars: 11,318
- Forks: 909
- Stars in 1週間: 265
- Category: メッセージングアプリ
- Keywords: `オープンソース` `VoIP` `セルフホスティング` `マルチプラットフォーム` `AGPLv3` `コミュニティ`
- Summary source: README

#### README要約

- 友人やグループ、コミュニティ向けの無料オープンソースのインスタントメッセージングおよびVoIPチャットアプリ。
- Windows、macOS、Linux、Android、iOS向けに提供され、ブラウザからも利用可能。セルフホスティングにも対応。
- 個人の友人間の会話から大規模なコミュニティ運営まで、プライバシーを重視するユーザーが対象。
- AGPLv3ライセンスで提供。セルフホストはコンテナ、systemd、Kubernetesで実行可能。バグ報告は専用サイトへ。

---

### 13. [trpc/trpc](https://github.com/trpc/trpc)

> 🧙‍♀️ Move Fast and Break Nothing. End-to-end typesafe APIs made easy.

- Language: TypeScript
- Stars: 41,039
- Forks: 1,770
- Stars in 1週間: 176
- Category: APIフレームワーク
- Keywords: `tRPC` `TypeScript` `型安全API` `コード生成不要` `Next.js` `TanStack Query`
- Summary source: README

#### README要約

- tRPCは、スキーマやコード生成なしで完全に型安全なAPIを構築・利用できるTypeScript向けライブラリです。
- クライアント側で入力・出力・エラーの静的型安全性と自動補完を提供し、サーバーのコードではなく型宣言のみを参照します。
- Next.js、Express、Fastify、AWS LambdaなどのアダプタやTanStack Query連携を備え、既存プロジェクトへの追加も容易です。
- ゼロ依存でクライアント側のフットプリントが小さく、SSE/WebSocketのサブスクリプションやリクエストバッチングにも対応します。

---

### 14. [prisma/orm](https://github.com/prisma/orm)

> The Prisma ORM: write your application in TypeScript with human-readable queries instead of SQL. Host your database on Prisma Postgres and your app on Prisma Compute.

- Language: TypeScript
- Stars: 47,823
- Forks: 2,662
- Stars in 1週間: 103
- Category: ORM
- Keywords: `TypeScript` `ORM` `PostgreSQL` `MongoDB` `AIエージェント` `拡張機能`
- Summary source: README

#### README要約

- Prisma 8は、TypeScriptで書き直されたPrisma ORMで、拡張性・合成可能性・AIエージェント親和性を重視した設計です。
- PostgreSQL、MongoDB、SQLite、MySQL、MariaDBをサポートし、拡張機能（pgvector、PostGIS、Supabase連携など）を通じて機能を追加できます。
- Next.js、Hono、Nuxtなどのフレームワークを使う開発者や、AIエージェント（Claude Code、Cursor、Copilotなど）を活用したい開発者が対象です。
- Node.js 24以上が必要で、`npm create prisma`で新規プロジェクトを作成するか、`npx prisma orm init`で既存プロジェクトに追加できます。

---

### 15. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

> Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.

- Language: TypeScript
- Stars: 217,258
- Forks: 11,646
- Stars in 1週間: 5,254
- Category: Webスクレイピング・AIエージェント基盤
- Keywords: `Webスクレイピング` `AIエージェント` `Markdown変換` `MCP` `セルフホスト` `TypeScript`
- Summary source: README

#### README要約

- FirecrawlはAIエージェントをWebやデータプロバイダのライブラリAlexandriaに接続するナレッジインフラです。
- 検索、スクレイプ、クロール、ページ操作、自律エージェントなどの機能を備え、クリーンなMarkdownや構造化データを返します。
- AIエージェント開発者向けで、ローカル実行のFirecrawl Local、クラウド版、セルフホストの3形態で利用でき、Python/Node.jsのSDKやCLI、MCPに対応します。
- npxでAPIキー不要のお試しが可能で、セルフホストはDocker Composeが必要です。ライセンスは主にAGPL-3.0で、SDK等はMITです。

---

### 16. [alexgreensh/anidoodle](https://github.com/alexgreensh/anidoodle)

> Art and animation, written as code. Illustrations, loops, interactive web art, launch-videos and scored films in dozens of styles, identical on every render.

- Language: TypeScript
- Stars: 2,767
- Forks: 247
- Stars in 1週間: 638
- Category: 生成アート・アニメーションツール
- Keywords: `コード生成アート` `アニメーション` `手描き風` `再現性` `AIエージェント` `TypeScript`
- Summary source: README

#### README要約

- コードで手描き風のアートやアニメーションを生成するツールキットで、イラスト、ループ動画、インタラクティブなWebアート、ローンチ動画、スコア付き映画などを制作できる。
- 32種類の画風（ボールペン、水彩、木版画、ピクセルアート等）を選択でき、すべての描画が関数として定義されるため、どのマシンでも同じソースから同一の画像が再現される。
- Claude CodeやCodexなどのAIエージェントと連携して動作し、音楽もコードで作曲されるため、映像と音声の両方を完全にプログラマブルに制作したいクリエイターや開発者に適している。
- Node.js 20以上とPlaywright（Chromium）が必要で、動画レンダリングにはffmpegも使用する。Apache 2.0ライセンスで提供される。

---

### 17. [Marker-Inc-Korea/AutoRAG](https://github.com/Marker-Inc-Korea/AutoRAG)

> Your Personal Librarian Agent. Ask anything on your computer, organize files, remember important info and files.

- Language: TypeScript
- Stars: 6,549
- Forks: 567
- Stars in 1週間: 476
- Category: ファイル検索・管理エージェント
- Keywords: `RAG` `ファイル検索` `ローカルエージェント` `ハイブリッド検索` `重複検出` `MCP`
- Summary source: README

#### README要約

- AutoRAG Agentは、コンピュータ上のファイルを検索・閲覧・引用できるパーソナル司書エージェントです。
- ハイブリッド検索（キーワード＋意味検索）とリランカーにより、ファイル内容から関連情報を見つけ、回答には引用元のパッセージがリンクされます。
- Slack、メール、GitHub、Obsidianなど複数のデータソースを横断検索でき、重複ファイルの検出やフォルダ監視による自動整理も可能です。
- デスクトップアプリ（Dazzi）、CLI、MCPサーバー、TypeScript APIなど複数のインターフェースで利用でき、macOS/Linux/Windowsに対応しています。

---

### 18. [Infisical/infisical](https://github.com/Infisical/infisical)

> Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.

- Language: TypeScript
- Stars: 31,995
- Forks: 2,726
- Stars in 1週間: 738
- Category: セキュリティ基盤
- Keywords: `シークレット管理` `証明書管理` `KMS` `PAM` `シークレットスキャン` `オープンソース`
- Summary source: README

#### README要約

- Infisicalはシークレット、証明書、鍵、特権アクセス、AIエージェントアクセスを一元管理するオープンソースのセキュリティ基盤プラットフォームです。
- シークレットのバージョン管理・ローテーション・動的生成、リポジトリやコミットのスキャン、X.509証明書の発行・更新、KMS、PAMなどの機能を備えています。
- 開発者やセキュリティチームがアプリケーションの機密情報管理、証明書ライフサイクル管理、インフラへの安全なアクセス制御に利用できます。
- MITライセンスで提供されますがeeディレクトリはエンタープライズライセンスが必要で、セルフホストまたはInfisical Cloudのマネージドサービスを選択できます。

---
