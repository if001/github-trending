+++
title = 'GitHub Trending 1週間レポート (typescript) - 2026/12/13'
date = 2026-12-13T09:00:11.302Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'typescript']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月13日 9:00:11
- Language: typescript
- Date range: 1週間
- 対象リポジトリ数: 19
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/typescript?since=weekly)

## 今回のTrendingの傾向

> TypeScript製のAIエージェント統合・運用基盤がトレンドを席巻し、コーディングエージェントの管理からUI生成、セキュリティまで多様な実用ツールが台頭している

- AIエージェントの統合管理・オーケストレーションを目的としたツールが多数ランクインし、Claude CodeやCodexなどの既存エージェントを束ねる基盤への需要が顕著
- TypeScriptが全リポジトリで採用されており、AI関連ツールの開発言語として圧倒的な優位を示している
- セルフホスト可能なオープンソース代替（CRM、プロジェクト管理、オフィススイート）がSaaSロックイン回避の選択肢として注目を集めている
- ローカル実行とプライバシー保護を重視したデスクトップアプリが増加し、クラウド依存からの脱却を図る動きが見られる

### 主なテーマ

- **AIエージェント統合・オーケストレーション**: Claude CodeやCodexなどの複数AIエージェントを統合管理し、並列実行やワークフロー自動化を実現する基盤が集中。stablyai/orcaが19,818スターで最高を記録し、ruvnet/rufloやBytePioneer-AI/codex-hostも同様の機能を提供している（`stablyai/orca`、`ruvnet/ruflo`、`BytePioneer-AI/codex-host`、`MiniMax-AI/minimax-code`）
- **Generative UIとAI駆動インターフェース**: LLMの出力をリアルタイムでUIコンポーネントに変換する技術が登場。thesysdev/openuiは5,302スターを獲得し、React/Vue/Svelteなど複数フレームワークへのプログレッシブレンダリングに対応している（`thesysdev/openui`）
- **セルフホスト型SaaS代替**: WhatsApp CRM、Linear代替のプロジェクト管理、オフィススイートなど、ベンダーロックインを回避できるセルフホスト可能なオープンソース版が複数ランクイン。データ所有権とコスト管理を重視する傾向がうかがえる（`ArnasDon/wacrm`、`croffasia/itsaplan`、`genspark-ai/genoffice`）
- **ローカルAI実行環境**: クラウド不要でローカル完結するAIアプリケーションが台頭。PurpleDoubleD/locally-uncensoredは画像・動画生成を統合し、koala73/worldmonitorもOllamaによるローカルAI実行をサポートしている（`PurpleDoubleD/locally-uncensored`、`koala73/worldmonitor`）
- **AIコード品質保証**: AIが生成したコードのレビュー、QA、破壊的コマンド防止など、エージェント出力の信頼性向上に特化したツールが登場。garrytan/gstackは証跡付きPR作成まで自動化する（`garrytan/gstack`、`ahmedkhaleel2004/gitdiagram`）

### 補足的な観察

- 全19リポジトリがTypeScriptで開発されており、言語分布が完全に単一化している
- stablyai/orcaが19,818スターで圧倒的首位、次いでtwobirdsfly/Hentai-Parkの7,049スター、thesysdev/openuiの5,302スターと続く
- honojs/hono（229スター）やBytePioneer-AI/codex-host（309スター）など低スター数のプロジェクトも含まれ、新規性の高いツールが混在している
- ライセンスはMIT、AGPL-3.0、Apache-2.0が中心で、オープンソースでの公開が前提となっている

### 言語分布

| Language | Repositories |
|---|---:|
| TypeScript | 19 |

## Repository一覧

### 1. [thesysdev/openui](https://github.com/thesysdev/openui)

> The Open Standard for Generative UI

- Language: TypeScript
- Stars: 23,238
- Forks: 1,636
- Stars in 1週間: 5,302
- Category: Generative UIフレームワーク
- Keywords: `Generative UI` `OpenUI Lang` `ストリーミング` `フレームワーク非依存` `LLM` `TypeScript`
- Summary source: README

#### README要約

- OpenUIは、コンパクトでストリーミング優先の言語を中心に構築された、フルスタックかつフレームワーク非依存のGenerative UIフレームワークです。
- コンポーネントライブラリからプロンプトを生成し、モデルの出力をReact、Vue、Svelte、Angular、SwiftUI、Jetpack Composeなどでプログレッシブにレンダリングします。
- AIアシスタント、コパイロット、インタラクティブな製品フローを構築する開発者や、Slack、Teams、Discordなどのチャットプラットフォームでネイティブなメッセージを生成する用途に適しています。
- npx @openuidev/cli@latest create コマンドで手軽に開始できます。なお、OpenUIは公式の暗号通貨やトークンを発行していない点に注意が必要です。

---

### 2. [Infisical/infisical](https://github.com/Infisical/infisical)

> Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.

- Language: TypeScript
- Stars: 33,941
- Forks: 2,819
- Stars in 1週間: 2,254
- Category: セキュリティ基盤
- Keywords: `シークレット管理` `証明書管理` `KMS` `PAM` `シークレットスキャン` `オープンソース`
- Summary source: README

#### README要約

- Infisicalは、シークレット、証明書、鍵、特権アクセス、AIエージェントのアクセスを一元管理するオープンソースのセキュリティ基盤プラットフォームです。
- シークレットのバージョン管理・ローテーション・動的生成、リポジトリやローカルのシークレットスキャン、X.509証明書の発行・更新、KMSによる暗号鍵管理、PAMによるセッション記録などの機能を備えます。
- 開発チームやセキュリティチームが、アプリケーションの機密情報管理、証明書ライフサイクル管理、データベースやサーバーへの特権アクセス制御などに利用します。
- MITライセンスで提供されますが、eeディレクトリのエンタープライズ機能は有償ライセンスが必要で、Infisical Cloudまたはセルフホストで導入できます。

---

### 3. [stablyai/orca](https://github.com/stablyai/orca)

> Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

- Language: TypeScript
- Stars: 178,436
- Forks: 11,508
- Stars in 1週間: 19,818
- Category: AIエージェントIDE
- Keywords: `AIエージェント` `Claude Code` `Codex` `ワークツリー` `リモート実行` `オープンソース`
- Summary source: README

#### README要約

- Orcaは、Claude CodeやCodexなどのAIエージェントを統合管理するオープンソースのエージェントIDEです。
- SlackやGitHubからボットにタスクを依頼し、複数エージェントの並列実行やワークツリー分離、リモート環境での実行をサポートします。
- デスクトップ・モバイル・リモートランタイムに対応し、開発者がAIエージェントの作業を監視・レビュー・介入する用途に適しています。
- MITライセンスで提供され、macOS・Windows・Linux・iOS・Android向けにダウンロード可能です。

---

### 4. [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored)

> The all-in-one local AI studio for your desktop: chat, image and video generation and a coding agent in one free, open source app. Windows and Linux. No Docker, no terminal, no cloud required.

- Language: TypeScript
- Stars: 8,276
- Forks: 1,143
- Stars in 1週間: 3,177
- Category: ローカルAI統合デスクトップアプリ
- Keywords: `ローカルAI` `画像生成` `動画生成` `コーディングエージェント` `Tauri` `オープンソース`
- Summary source: README

#### README要約

- チャット、画像・動画生成、コーディングエージェントを1つに統合した、無料・オープンソース（AGPL-3.0）のローカルAIデスクトップアプリ。
- Tauri v2/Rust/React製で、OllamaやLM Studioなどの既存エンジンと連携し、ComfyUIの自動インストールやモデル管理をGUIで行える。
- ターミナルやDocker、設定ファイルなしでローカルAIを使いたい初心者から日常利用者までを対象とし、Windows・Linux・macOS・Androidに対応。
- チャットは8GB RAM程度で動作するが、画像生成には6〜8GB VRAM、大規模動画モデルには12GB以上のVRAMが必要で、GPU不足時は有料のLU Cloudも利用可能。

---

### 5. [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

> Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.

- Language: TypeScript
- Stars: 93,720
- Forks: 14,821
- Stars in 1週間: 1,817
- Category: 情報ダッシュボード
- Keywords: `リアルタイム監視` `地政学` `データ可視化` `AIニュース集約` `オープンソース` `TypeScript`
- Summary source: README

#### README要約

- AIを活用したニュース集約、地政学的監視、インフラ追跡を統合したリアルタイムのグローバル情報ダッシュボードです。
- 3D地球儀とWebGLマップによる可視化、国別不安定指数(CII)、金融レーダー、OllamaによるローカルAI実行などの機能を備えています。
- Web、デスクトップ(Tauri)、ターミナル、CLI、各種SDK、MCPサーバーなど多様な形態で提供され、世界情勢を監視するユーザーや開発者向けです。
- DockerによるワンラインインストールやNode.js 24での開発が可能で、ライセンスはAGPL-3.0-onlyです。

---

### 6. [ArnasDon/wacrm](https://github.com/ArnasDon/wacrm)

> Self-hostable CRM template for WhatsApp — shared inbox, contacts, sales pipelines, broadcasts, and no-code automations. Fork it, brand it, host it.

- Language: TypeScript
- Stars: 4,632
- Forks: 7,901
- Stars in 1週間: 1,389
- Category: セルフホスト型CRM
- Keywords: `WhatsApp CRM` `セルフホスト` `Next.js` `Supabase` `MITライセンス` `ノーコード自動化`
- Summary source: README

#### README要約

- 公式WhatsApp Business API上で動作する、MITライセンスのセルフホスト型オープンソースCRMテンプレート。
- 共有受信トレイ、連絡先管理、Kanban形式の営業パイプライン、一斉配信、ノーコード自動化、AI返信アシスタント、公開REST API、MCPサーバーを搭載。
- SaaSの囲い込みやシート課金を避け、自社のSupabaseプロジェクトでデータを所有したいチームや開発者向け。
- Next.js 16とSupabaseで構築され、フォーク後に環境変数を設定してデプロイする。Hostingerでのワンクリックデプロイが推奨されるが必須ではない。

---

### 7. [cursor/plugins](https://github.com/cursor/plugins)

> Cursor plugin specification and official plugins

- Language: TypeScript
- Stars: 23,803
- Forks: 2,783
- Stars in 1週間: 1,783
- Category: 開発ツール拡張
- Keywords: `Cursor` `プラグイン` `開発ツール` `SaaS連携` `TypeScript` `拡張機能`
- Summary source: README

#### README要約

- Cursorの公式プラグイン集で、開発ツール、フレームワーク、SaaS製品向けのプラグインを提供するリポジトリ。
- 各プラグインは独立したディレクトリに配置され、`.cursor-plugin/plugin.json`マニフェストファイルを持つ構成になっている。
- 開発者やチームがCursorエディタの機能を拡張し、様々な外部サービスやツールと連携するために使用する。
- 新しいプラグインの追加は厳格な条件があり、自動マージは限定的で、ほとんどの場合は人間のレビューが必要。

---

### 8. [ruvnet/ruflo](https://github.com/ruvnet/ruflo)

> 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and build conversational AI systems. Features adaptive memory, self-learning intelligence, federation, vector RAG integration, and native Claude Code / Codex / Hermes and many more Integrated

- Language: TypeScript
- Stars: 84,202
- Forks: 9,901
- Stars in 1週間: 1,345
- Category: AIエージェントオーケストレーション
- Keywords: `マルチエージェント` `Claude Code` `MCP` `スウォーム` `ワークフロー自動化` `TypeScript`
- Summary source: README

#### README要約

- Claude CodeやCodexなどのAIコーディングツールを拡張するエージェントメタハーネスで、複数のAIエージェントを協調させて開発タスクを自動化する。
- 98種類のエージェント、60以上のコマンド、30のスキル、MCPサーバー、フック、デーモンを含む完全なループシステムを提供し、スウォームによる並行作業やメモリ機能を実装。
- AIエージェントを活用したい開発者やチームが対象で、コードレビュー、テスト生成、リポジトリ分析などの開発ワークフローを自動化する用途に適している。
- npx ruflo@latest initでプロジェクトに導入でき、Claude Codeプラグインとしても利用可能。Windowsではnpx経由のセットアップが推奨され、Claude Code 2.1.287以降が必要。

---

### 9. [ahmedkhaleel2004/gitdiagram](https://github.com/ahmedkhaleel2004/gitdiagram)

> Visualize any GitHub codebase: free interactive architecture diagrams and one-minute explainer videos. Replace 'hub' with 'diagram' in any GitHub URL.

- Language: TypeScript
- Stars: 19,932
- Forks: 1,504
- Stars in 1週間: 669
- Category: コード可視化ツール
- Keywords: `GitHub` `アーキテクチャ図` `Mermaid` `MCPサーバー` `Next.js` `TypeScript`
- Summary source: README

#### README要約

- GitHubリポジトリをインタラクティブなアーキテクチャ図や約1分の解説動画に変換するツール。
- AI生成の図とストリーミング解説を提供し、コンポーネントをクリックしてコードへジャンプできる。
- 開発者やAIエージェントがコードベースの構造を素早く理解するのに適している。
- ローカル実行にはBun、Cloudflare R2、Redis互換エンドポイント、OpenAIまたはOpenRouterのAPIキーが必要。

---

### 10. [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)

> Free, open-source AI Office suite: Docs, Sheets, Slides, PDF, Markdown and HTML editors with a built-in AI agent, plus a `genoffice` CLI and agent skill so Claude Code, Codex and Cursor can create and edit real .docx/.xlsx/.pptx files locally. Bring your own key. macOS, Windows & Linux.

- Language: TypeScript
- Stars: 14,674
- Forks: 1,966
- Stars in 1週間: 1,250
- Category: AIオフィススイート
- Keywords: `オープンソース` `AIエージェント` `Office互換` `BYOK` `CLI` `ローカル処理`
- Summary source: README

#### README要約

- macOS・Windows・Linux向けの無料オープンソースAIオフィススイートで、.docx/.xlsx/.pptxをネイティブ形式のまま開いて保存できる。
- Docs/Sheets/Slides/PDF/Markdown/HTMLエディタにAIエージェントを内蔵し、編集は変更履歴や差分として確認・ロールバック可能。
- ローカル動作が基本でPDF→Office変換などもオンデバイス実行され、AI呼び出しのみ選択したプロバイダへ送信される。
- genoffice CLIとエージェントスキルによりClaude CodeやCursor等からOfficeファイルを操作でき、APIキーはBYOKまたはGensparkサインインを選択できる。

---

### 11. [BytePioneer-AI/codex-host](https://github.com/BytePioneer-AI/codex-host)

> Codex-grade GUI for multi-agent coding — seamless cross-harness delegation, multi-agent group chats, and cross-machine agent collaboration. Codex 级简洁体验：跨 Harness 委派 · 多 Agent 群聊 · 跨机器协作。

- Language: TypeScript
- Stars: 4,067
- Forks: 422
- Stars in 1週間: 309
- Category: マルチエージェントコーディングGUI
- Keywords: `マルチエージェント` `クロスハーネス委任` `グループチャット` `クロスマシン連携` `Codex` `TypeScript`
- Summary source: README

#### README要約

- Codex、Claude Code、Antigravity、Grokなど20以上のコーディングエージェントを1つのクリーンなGUIに統合するツール。
- `#`で並列サブタスクを委任し自動報告を受領、マルチエージェントグループチャット、クロスマシンタスクディスパッチを実現。
- 複数のAIエージェントを使い分けて開発作業を効率化したい開発者やチーム向け。
- デスクトップアプリ（macOS/Windows/Linux）、npm CLI、Web UIで導入可能。ローカルファーストでプライバシー重視。

---

### 12. [laravel/rust](https://github.com/laravel/rust)

> Laravel Rust is a full-stack web framework for ambitious applications.

- Language: TypeScript
- Stars: 3,338
- Forks: 177
- Stars in 1週間: 725
- Category: Webフレームワーク
- Keywords: `Laravel` `Rust` `フルスタック` `ORM` `Inertia` `MITライセンス`
- Summary source: README

#### README要約

- Laravel for Rustは、野心的なアプリケーション向けに設計されたフルスタックWebフレームワークです。
- 高速ルーティング、InertiaによるReact/Vueフロントエンド、ORM、マイグレーション、キュー、リアルタイムブロードキャストなどを標準搭載しています。
- 大規模で堅牢なアプリケーションを構築したい開発者を対象とし、生産性と開発体験を重視しています。
- MITライセンスのオープンソースで、公式ドキュメントとインストールガイドに従って導入できます。

---

### 13. [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC)

> Open Multi-Agent Interactive Classroom — Get an immersive, multi-agent learning experience in just one click

- Language: TypeScript
- Stars: 47,089
- Forks: 7,192
- Stars in 1週間: 1,268
- Category: AI教育プラットフォーム
- Keywords: `マルチエージェント` `インタラクティブ教室` `AI教師` `PBL` `TypeScript` `MITライセンス`
- Summary source: README

#### README要約

- OpenMAICは、任意のトピックや文書をインタラクティブな教室体験に変換するオープンソースのAIプラットフォームです。
- マルチエージェントオーケストレーションにより、スライド、クイズ、シミュレーション、PBL活動を生成し、AI教師とAIクラスメートがホワイトボードでの発話や描画を行います。
- 教育者や学習者向けに設計されており、AIを活用した没入型のオンライン教育環境を求めるユーザーに適しています。
- MITライセンスで提供され、Docker ComposeやローカルAI（Lemonade）など複数のデプロイメントオプションをサポートしています。

---

### 14. [garrytan/gstack](https://github.com/garrytan/gstack)

> Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.

- Language: TypeScript
- Stars: 143,818
- Forks: 21,358
- Stars in 1週間: 1,237
- Category: AIコーディング支援ツール
- Keywords: `コードレビュー` `QA` `破壊的コマンド防止` `PR作成` `Claude Code` `Codex CLI`
- Summary source: README

#### README要約

- Claude CodeやCodex CLIなどのコーディングエージェント向けに、エージェントが書いたコードを信頼して出荷できるようにするスキル集。
- スラッシュコマンドでアイデアへの反論、差分レビュー、実ブラウザでのQA、破壊的コマンドのガード、証跡付きPR作成までを実行する。
- エージェントにコードを書かせる開発者が、レビューやテストを経て安全にPRを出す用途に向く。
- GitとBunが必要で、Claude CodeやCodex CLIなどにインストールして使い、無料のMITライセンス。

---

### 15. [honojs/hono](https://github.com/honojs/hono)

> Web framework built on Web Standards

- Language: TypeScript
- Stars: 33,456
- Forks: 1,579
- Stars in 1週間: 229
- Category: Webフレームワーク
- Keywords: `Web標準` `マルチランタイム` `TypeScript` `軽量` `高速` `エッジ`
- Summary source: README

#### README要約

- HonoはWeb標準に基づいて構築された、小さくシンプルで超高速なWebフレームワークです。
- RegExpRouterによる高速ルーティング、12kB未満の軽量プリセット、ゼロ依存、マルチランタイム対応、組み込みミドルウェア、TypeScriptのファーストクラスサポートを特徴とします。
- Cloudflare Workers、Deno、Bun、Node.jsなどあらゆるJavaScriptランタイムで同じコードを動かしたい開発者に適しています。
- npm create hono@latestで開始でき、MITライセンスで配布されています。

---

### 16. [fluxerapp/fluxer](https://github.com/fluxerapp/fluxer)

> A free and open source instant messaging and VoIP chat app built for friends, groups, and communities.

- Language: TypeScript
- Stars: 11,636
- Forks: 937
- Stars in 1週間: 344
- Category: チャット・VoIPアプリ
- Keywords: `インスタントメッセージング` `VoIP` `オープンソース` `セルフホスト` `AGPLv3` `マルチプラットフォーム`
- Summary source: README

#### README要約

- Fluxerは友人・グループ・コミュニティ向けの無料オープンソースのインスタントメッセージングおよびVoIPチャットアプリです。
- Windows/macOS/Linux/Android/iOS向けに多様なインストーラやパッケージを提供し、ブラウザからもインストール不要で利用できます。
- 自サーバーでのセルフホスト（コンテナ、systemd、Kubernetes）やソースからのビルドに対応し、運用者や開発者にも開かれています。
- ライセンスはAGPL-3.0-or-laterで、バグ報告はfeedback.fluxer.com、脆弱性報告はfluxer.com/security経由となりGitHub Issuesは閉鎖されています。

---

### 17. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)

> 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更、离线下载与隐私保护 | Cross-platform adult content client for images, videos, asmr, novels and game resources; unified search, rankings, reading, playback, subscriptions, offline downloads and privacy controls

- Language: TypeScript
- Stars: 10,352
- Forks: 1,287
- Stars in 1週間: 7,049
- Category: 成人向けコンテンツクライアント
- Keywords: `成人向け` `クロスプラットフォーム` `検索` `オフライン` `購読` `プライバシー`
- Summary source: README

#### README要約

- 成人向けコンテンツを横断検索・閲覧・管理できるクロスプラットフォームのクライアントアプリ。
- 漫画・動画・音声・小説・ゲームなどを集約し、検索、ランキング、購読、オフライン保存、プライバシー保護に対応。
- 成人ユーザーが複数サイトの作品を一元的に探し、読む・見る・保存する用途に向く。
- 18歳以上向けで、Android版が推奨。他OSは試験的対応で、サイト仕様や法的制限に注意が必要。

---

### 18. [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)

> MiniMax Code: Delivering Intelligence Under Cost and Attention Constraints

- Language: TypeScript
- Stars: 3,497
- Forks: 526
- Stars in 1週間: 1,094
- Category: AIコーディングエージェント
- Keywords: `エージェント` `コーディング` `ターミナル` `マルチモーダル` `オープンソース` `TypeScript`
- Summary source: README

#### README要約

- MiniMax Codeは、対話型ターミナルコーディングエージェントとインプロセスのエージェントランタイムを組み合わせたオープンソースのコーディングハーネスです。
- QuickJS WebAssemblyによるツールオーケストレーション、コンテキストエンジニアリング、マルチエージェント実行、Bunnyコーディネーターなどの機能を備えています。
- MiniMaxアカウントまたはOpenAI、Anthropic、GeminiのAPIキーを使用でき、TypeScript/Python SDKやACPエディタサーバーを通じて利用可能です。
- MITライセンスで提供され、CIパイプラインやエディタ統合など多様な環境で動作します。

---

### 19. [croffasia/itsaplan](https://github.com/croffasia/itsaplan)

> ⭐️⭐️⭐️ Open-source, self-hosted alternative to Linear and Plane. Project management and issue tracking where teams and AI agents work side by side to plan and ship products.

- Language: TypeScript
- Stars: 3,350
- Forks: 440
- Stars in 1週間: 454
- Category: プロジェクト管理
- Keywords: `オープンソース` `セルフホスト` `Linear代替` `AIエージェント` `課題追跡` `TypeScript`
- Summary source: README

#### README要約

- オープンソースでセルフホスト可能なLinear/Plane代替のプロジェクト管理・課題追跡ツール。
- カンバン、タイムライン、カレンダー表示、サイクル、カスタムフィールド、ドキュメント、ダッシュボードなどの機能を備える。
- AIエージェントをプロジェクトメンバーとして扱い、課題の割り当て、コメントでのメンション、スケジュール実行が可能。
- Docker、Coolify、Kubernetesでのセルフホストが可能で、AGPL-3.0ライセンス（runnerパッケージはApache-2.0）。

---
