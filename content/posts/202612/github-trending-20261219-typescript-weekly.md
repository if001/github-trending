+++
title = 'GitHub Trending 1週間レポート (typescript) - 2026/12/19'
date = 2026-12-19T23:45:26.644Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'typescript']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月19日 23:45:26
- Language: typescript
- Date range: 1週間
- 対象リポジトリ数: 20
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/typescript?since=weekly)

## 今回のTrendingの傾向

> AIエージェント関連ツールが圧倒的多数を占め、特にコーディングエージェントの管理・拡張・信頼性向上に関するプロジェクトが集中している

- 20件中16件以上がAIエージェント関連であり、Claude CodeやCodexなどのコーディングエージェントを対象としたツールが大半を占める
- AIエージェントのオーケストレーション・管理基盤（Orca、Paperclip、Cloudroom）や、エージェント向けスキル・ツール拡張（blender-skills、cinetic、monid）など、エージェントのエコシステムを支える周辺ツールが豊富
- AI生成物の品質保証・検証に関するツール（gstack、Shannon）が登場し、エージェントが書いたコードやシステムの信頼性確保への関心がうかがえる
- セルフホスト可能なツール（BookOrbit、wacrm、worldmonitor）も複数あり、データ所有権やプライバシーへの配慮を重視する傾向が見られる
- 言語は全20件がTypeScriptで統一されており、TypeScriptエコシステムでのAIツール開発が活発であることを示している

### 主なテーマ

- **AIコーディングエージェントの実行・管理基盤**: Claude CodeやCodexなどのコーディングエージェントを複数管理・実行するための基盤ツールが複数ランクイン。Orcaは19,242スターで最高位、Paperclipは組織的なエージェント管理、Cloudroomはクラウドサンドボックスでの実行を提供し、エージェントの大規模運用への需要が高い（`stablyai/orca`、`paperclipai/paperclip`、`davidondrej/cloudroom`、`MiniMax-AI/minimax-code`、`CodebuffAI/freebuff`）
- **AIエージェント向けスキル・ツール拡張**: コーディングエージェントの能力を拡張するスキルパックやツール集約基盤が登場。blender-skillsは94種のBlenderスキル、cineticは動画生成スキル、monidは2,000以上のツールへの統一アクセスを提供し、エージェントの適用範囲を広げている（`arjun988/blender-skills`、`Leonxlnx/cinetic`、`monid-ai/monid`）
- **AI生成コードの品質保証・セキュリティ**: AIエージェントが生成したコードの信頼性を確保するツールが注目されている。gstackはレビュー・QA・破壊的コマンドガードを提供し、ShannonはAIペンテスターとして実際にエクスプロイトを実行して脆弱性を証明する（`garrytan/gstack`、`KeygraphHQ/shannon`）
- **AI活用のコンテンツ制作・自動化**: AIを活用したコンテンツ制作やマーケティング自動化ツールが複数登場。hyperframesはHTMLからMP4を生成する動画エディタ、AiToEarnはSNS投稿・収益化の自動化、LobsterAIはOffice編集やブラウザ操作を実行するデスクトップエージェント（`heygen-com/hyperframes`、`yikart/AiToEarn`、`netease-youdao/LobsterAI`）
- **セルフホスト型の個人・業務ツール**: データ所有権を重視したセルフホスト可能なツールが散見される。BookOrbitは電子書籍ライブラリ、wacrmはWhatsApp CRM、worldmonitorは地政学情報ダッシュボード、cherry-studioはAIワークステーションを提供（`bookorbit/bookorbit`、`ArnasDon/wacrm`、`koala73/worldmonitor`、`CherryHQ/cherry-studio`）

### 補足的な観察

- スター数のトップはOrca（19,242）とHentai-Park（12,361）、hyperframes（11,533）で、AIエージェント管理ツールとニッチなコンテンツアグリゲーターが並存している
- 全20件がTypeScriptで記述されており、AIツール開発におけるTypeScriptの支配的な位置づけが顕著
- Claude Code、Codex、Cursorなどの具体的なAIエージェント製品名が多数のリポジトリで言及されており、これらのエコシステムを前提としたツール開発が進んでいる
- MCP（Model Context Protocol）への対応を明示するリポジトリが複数あり（LobsterAI、blender-skills、cherry-studio、AiToEarn）、エージェント連携の標準プロトコルとして浸透しつつある

### 言語分布

| Language | Repositories |
|---|---:|
| TypeScript | 20 |

## Repository一覧

### 1. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)

> 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更、离线下载与隐私保护 | Cross-platform adult content client for images, videos, asmr, novels and game resources; unified search, rankings, reading, playback, subscriptions, offline downloads and privacy controls

- Language: TypeScript
- Stars: 20,421
- Forks: 2,069
- Stars in 1週間: 12,361
- Category: 成人向けコンテンツアグリゲーター
- Keywords: `アダルトコンテンツ` `クロスプラットフォーム` `コンテンツ集約` `オフライン閲覧` `プライバシー保護` `Android`
- Summary source: README

#### README要約

- Hentai-Parkは、成人向けコンテンツ（漫画、動画、音声、小説、ゲーム）を横断的に集約・管理するためのクライアントアプリケーションです。
- 複数サイトの横断検索、ランキング表示、閲覧・再生、購読追跡、オフライン保存、プライバシー保護機能を備えています。
- 成人向けコンテンツを一元管理したい成年ユーザー向けで、特にAndroidスマートフォンでの利用が推奨されています。
- 18歳以上向けで、コンテンツは第三者サイト由来です。Android以外のプラットフォームは開発段階であり、利用は自己責任となります。

---

### 2. [stablyai/orca](https://github.com/stablyai/orca)

> Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

- Language: TypeScript
- Stars: 196,643
- Forks: 12,728
- Stars in 1週間: 19,242
- Category: AIエージェントIDE
- Keywords: `AIエージェント` `Claude Code` `Codex` `ボット` `ワークツリー` `モバイル連携`
- Summary source: README

#### README要約

- Orcaは、自分のClaude CodeやCodexなどのサブスクリプションでAIエージェントのボット群を動かせるオープンソースのエージェントIDEです。
- Slack・Linear・GitHubからボットに依頼してPRを作成させたり、チャットUIとCLI間で会話を移したり、複数エージェントのオーケストレーションや並列ワークツリー、リモート実行、モバイルアプリ連携などが可能です。
- AIエージェントを使った開発作業をデスクトップ・モバイル・リモート環境で管理したい開発者やチーム向けで、差分レビューやGit統合、GitHub・Linear連携も備えています。
- macOS・Windows・Linux向けにダウンロードまたはHomebrew・AURで導入でき、iOS・Androidアプリもあり、MITライセンスで公開されています。

---

### 3. [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

> Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.

- Language: TypeScript
- Stars: 95,739
- Forks: 14,649
- Stars in 1週間: 2,963
- Category: グローバル情報監視ダッシュボード
- Keywords: `リアルタイム監視` `地政学` `OSINT` `MCPサーバー` `セルフホスト` `AGPL-3.0`
- Summary source: README

#### README要約

- リアルタイムのグローバルインテリジェンスダッシュボードで、地政学、紛争、海上輸送、市場、サイバー、気候などの情報を一元監視できる。
- AIによるニュース集約やOSINTフィードを統合し、Web・デスクトップ・ターミナル・CLI・SDK・MCPサーバーなど複数の利用形態を提供する。
- 無料のホスト版に加え、Proプランやセルフホスト（Docker）を選択でき、個人・研究用途からチーム利用まで幅広く対応する。
- AGPL-3.0ライセンスで提供され、商用利用やSaaS利用も可能だが、コピーレフト条件の遵守が必要。

---

### 4. [netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)

> Open-source, local-first desktop AI agent powered by DeepSeek Harness (DSH) — native Office editing, browser & computer use, multi-agent, MCP, plugins & scheduled tasks, controllable via WeChat, WeCom, Feishu, DingTalk, QQ, Telegram & Discord.

- Language: TypeScript
- Stars: 6,798
- Forks: 1,072
- Stars in 1週間: 254
- Category: AIエージェント
- Keywords: `AIエージェント` `ローカルファースト` `オープンソース` `デスクトップ` `マルチプラットフォーム` `生産性`
- Summary source: README

#### README要約

- LobsterAIは、NetEase Youdaoが開発したオープンソースのローカルファーストAIエージェントで、ユーザーのコンピュータ上で実際の作業を実行します。
- DeepSeek Harness (DSH) を搭載し、Office文書のネイティブ編集、ブラウザ操作、マルチエージェント連携、MCP、プラグイン、スケジュールタスクなどの機能を提供します。
- デスクトップ（macOS/Windows）に加え、iOS、Android、HarmonyOSのネイティブアプリや、WeChat、WeCom、Feishu、DingTalk、QQ、Telegram、DiscordなどのIMを通じてリモートで制御可能です。
- MITライセンスで公開されており、ローカルストレージを使用し、テレメトリはデフォルトで無効化されています。権限プリセットによるアクセス制御も可能です。

---

### 5. [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)

> MiniMax Code: Delivering Intelligence Under Cost and Attention Constraints

- Language: TypeScript
- Stars: 3,925
- Forks: 451
- Stars in 1週間: 641
- Category: AIコーディングエージェント
- Keywords: `コーディングエージェント` `ターミナルTUI` `QuickJS` `マルチエージェント` `BYOK` `MITライセンス`
- Summary source: README

#### README要約

- MiniMax Codeは、対話型ターミナルコーディングエージェントとインプロセスのエージェンティックランタイムを組み合わせたオープンソースのコーディングハーネスです。
- QuickJS WebAssemblyによるツールオーケストレーション、コンテキストエンジニアリング、マルチエージェント実行、Bunnyコーディネーター（プレビュー）などの機能を提供します。
- MiniMaxアカウントまたはOpenAI、Anthropic、Google GeminiプロトコルのBYOKをサポートし、ターミナル、CIパイプライン、Node.js/Pythonアプリケーション、ACPエディタから利用できます。
- MITライセンスで提供され、TypeScriptとPythonのSDK、ヘッドレスCLI、対話型TUIなど複数のインターフェースを備えています。

---

### 6. [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon)

> Shannon is an AI pentester for web applications and APIs. It analyzes your source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production.

- Language: TypeScript
- Stars: 54,919
- Forks: 6,464
- Stars in 1週間: 1,904
- Category: AIセキュリティテストツール
- Keywords: `AIペンテスト` `脆弱性診断` `エクスプロイト` `Webアプリケーション` `API` `SARIF`
- Summary source: README

#### README要約

- ShannonはWebアプリケーションとAPI向けの自律型AIペンテスターで、ソースコードを解析して攻撃経路を特定し、実際にエクスプロイトを実行して脆弱性を証明する。
- ソースコード解析とブラウザ自動化・CLIツールによる実 exploit を組み合わせ、動作するPoCが得られた脆弱性のみをレポートに含め、SARIF 2.1.0形式でも出力できる。
- 開発サイクルに組み込んでステージング環境やリリースごとに自動ペンテストを実行したいチームや、多数のアプリ・APIを継続的にテストしたいセキュリティ担当者向け。
- npx @keygraph/shannon@latestで起動でき、Docker・Node.js 22+・AIプロバイダーのAPIキーが必要。実際にエクスプロイトを実行するため、所有または明示的に許可された環境のみで実行し、本番環境では実行しないこと。

---

### 7. [monid-ai/monid](https://github.com/monid-ai/monid)

> Monid - OpenRouter for agent tools. Join our community at https://discord.gg/rQzztcgJV8

- Language: TypeScript
- Stars: 6,022
- Forks: 823
- Stars in 1週間: 544
- Category: AIエージェント用API集約基盤
- Keywords: `AIエージェント` `API集約` `コネクタ` `従量課金` `TypeScript` `Deno`
- Summary source: README

#### README要約

- MonidはAIエージェント向けツールの「OpenRouter」で、1つのベースURLとキーから72以上のプロバイダー横断で2,000以上のツールにアクセスできる。
- このリポジトリはコネクタ層を提供し、宣言的な定義で各エンドポイントの呼び出し方・入出力・課金モデルを記述する。
- discoverがカタログ全体を価格・稼働状況・レイテンシ付きでランク付けし、呼び出しごとに最適なAPIを選択できる。
- コネクタ追加はPRベースで、Deno 2.xが必要。テストはフィクスチャ再生型でネットワーク不要、コーディングエージェントによる自動生成も想定されている。

---

### 8. [bookorbit/bookorbit](https://github.com/bookorbit/bookorbit)

> BookOrbit: Your Reading Space

- Language: TypeScript
- Stars: 8,509
- Forks: 639
- Stars in 1週間: 864
- Category: セルフホスト電子書籍ライブラリ
- Keywords: `電子書籍` `オーディオブック` `セルフホスト` `Docker` `KOReader` `進捗同期`
- Summary source: README

#### README要約

- 電子書籍、PDF、オーディオブック、コミックを一元管理するオープンソースのセルフホスト型ライブラリ・読書プラットフォーム。
- Webリーダー、iOS/Android/Apple Watchアプリ、KOReaderプラグインを備え、Koboを含む4方向で読書進捗とハイライトを同期する。
- リードアロング、AI読書コンパニオン、メタデータプロバイダー、OPDS配信、複数ユーザー対応などを求める自宅サーバーユーザー向け。
- Docker Composeで導入し、.envで必須のシークレットと書籍パスを設定。アプリデータはローカルストレージに置き、SMB/NFSは読み取り専用マウントが必要。

---

### 9. [yikart/AiToEarn](https://github.com/yikart/AiToEarn)

> Let's use AI to Earn!

- Language: TypeScript
- Stars: 30,503
- Forks: 5,192
- Stars in 1週間: 1,336
- Category: コンテンツマーケティング自動化
- Keywords: `AI Agent` `コンテンツ収益化` `マルチプラットフォーム投稿` `SNS自動化` `MCP統合` `オープンソース`
- Summary source: README

#### README要約

- AI Agentによる自動化で、コンテンツの作成・配信・収益化を一元管理するオープンソースのコンテンツマーケティングプラットフォーム。
- Monetize（CPS/CPE/CPM収益化）、Publish（14以上のプラットフォームへの一括投稿）、Engage（自動いいね・AI返信）、Create（動画・画像生成）の4つのAgent機能を提供。
- 個人クリエイターや一人企業、ブランド、企業を対象とし、抖音・小紅書・TikTok・YouTubeなど国内外の主要SNSでのコンテンツ運用を支援。
- Web版（aitoearn.cn/aitoearn.ai）、MCP統合（Claude/Cursor等）、Dockerによるセルフホストの3つの利用方法があり、MITライセンスで公開されている。

---

### 10. [ArnasDon/wacrm](https://github.com/ArnasDon/wacrm)

> Self-hostable CRM template for WhatsApp — shared inbox, contacts, sales pipelines, broadcasts, and no-code automations. Fork it, brand it, host it.

- Language: TypeScript
- Stars: 5,021
- Forks: 8,132
- Stars in 1週間: 612
- Category: セルフホスト型CRM
- Keywords: `WhatsApp CRM` `セルフホスト` `Next.js` `Supabase` `MITライセンス` `オープンソース`
- Summary source: README

#### README要約

- WhatsApp Business API上で動作する、MITライセンスのセルフホスト型オープンソースCRMテンプレートです。
- 共有受信箱、連絡先管理、営業パイプライン、一斉配信、ノーコード自動化、AI返信アシスタントなどの機能を備えています。
- SaaSのロックインやシート課金を避け、自社のSupabaseプロジェクトとドメインでCRMを所有・カスタマイズしたいチームや開発者向けです。
- Next.jsとSupabaseで構築されており、GitHubでフォーク後、環境変数を設定してHostingerやVercelなどのNode.js環境にデプロイします。

---

### 11. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

> Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.

- Language: TypeScript
- Stars: 110,587
- Forks: 10,326
- Stars in 1週間: 11,533
- Category: AI動画編集フレームワーク
- Keywords: `AI動画編集` `HTML to MP4` `Claude Code` `オープンソース` `HeyGen` `TypeScript`
- Summary source: README

#### README要約

- HeyGenが開発したオープンソースのAI動画エディタで、HTMLを記述してMP4動画をレンダリングする。
- HTML/CSS/JavaScriptやメディア、シーク可能なアニメーションを決定論的なMP4に変換するフレームワークで、CLIやAIコーディングエージェント（Claude Code、Codex、Cursorなど）から利用できる。
- ブラウザ版やデスクトップアプリのStudioでノーコードでも使え、自分の映像の編集、動画のリメイク、キャプション追加などをAIエージェントに指示して行える。
- Apache 2.0ライセンスでNode.js 22.19以上が必要。開発用にクローンする場合はGit LFSのインストールが必要（約240MBのテスト用MP4ファイル）。

---

### 12. [anomalyco/models.dev](https://github.com/anomalyco/models.dev)

> An open-source database of AI models.

- Language: TypeScript
- Stars: 7,999
- Forks: 2,419
- Stars in 1週間: 82
- Category: AIモデルデータベース
- Keywords: `AIモデル` `オープンソース` `API` `TOML` `TypeScript` `モデル仕様`
- Summary source: README

#### README要約

- AIモデルの仕様、価格、機能に関する包括的なオープンソースデータベースです。
- TOMLファイルでデータを管理し、REST API（v1および実験的なv2）を通じてモデル情報やプロバイダーロゴを提供します。
- AIモデルの比較検討を行う開発者や、opencodeなどのツール開発者向けのデータソースとして利用されます。
- データはコミュニティによって維持されており、貢献にはBun環境での検証と特定のスキーマ（v2形式）に従う必要があります。

---

### 13. [davidondrej/cloudroom](https://github.com/davidondrej/cloudroom)

> Cloud agents for any harness. Claude Code, Codex, Pi, and OpenCode run in isolated sandboxes, and live sessions move between your Mac and the cloud.

- Language: TypeScript
- Stars: 2,801
- Forks: 426
- Stars in 1週間: 337
- Category: AI開発環境
- Keywords: `Cloud Agents` `Sandbox` `Claude Code` `Rust` `Session Teleport` `Self-host`
- Summary source: README

#### README要約

- Cloudroomは、Claude Code、Codex、Pi、OpenCodeなどのコーディングエージェントをクラウド上の隔離されたサンドボックスで実行するツールです。
- Rust製のコアサービスがサンドボックス、プロセス、履歴を管理し、実行中のセッションをMacとクラウド間で移動（Teleport）させることが可能です。
- 複数のAIエージェントを単一の環境で管理したい開発者や、ローカルとクラウドをシームレスに行き来したいユーザーに適しています。
- デスクトップアプリ（macOS/Windows/Linux）をダウンロードするか、Ubuntu 24.04等にコアをセルフホストして利用します。

---

### 14. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

> Cinematic launch films and motion design from code, directed by your coding agent.

- Language: TypeScript
- Stars: 5,270
- Forks: 335
- Stars in 1週間: 1,599
- Category: AIエージェント用動画生成スキル
- Keywords: `モーションデザイン` `コーディングエージェント` `動画生成` `Claude Code` `Codex CLI` `TypeScript`
- Summary source: README

#### README要約

- コーディングエージェント向けのモーションデザインスキルで、ローンチ映像や機能デモ、プロダクト解説などのシネマティックな動画をコードから生成する。
- エージェントが脚本作成、アートワークのアニメーション化、音楽に合わせた編集、エクスポート確認を行い、映像と編集可能なソースコードの両方を提供する。
- Codex CLIやClaude Codeのプラグインとして導入でき、ローンチフィルム、機能紹介、製品アップデート、説明動画などの制作に利用できる。
- npxやプラグインコマンドでインストール可能。ローカルレンダリングにはPython 3.10+とFFmpegが必要で、デフォルトは1920×1080の60fps出力。

---

### 15. [spin311/epic-free-games-claim](https://github.com/spin311/epic-free-games-claim)

> Browser extension that automatically claims free games from the Epic Games Store, Steam, GOG, IndieGala and Prime Gaming. Chrome & Firefox. Free and open source (GPL-3.0).

- Language: TypeScript
- Stars: 2,175
- Forks: 111
- Stars in 1週間: 1,234
- Category: ブラウザ拡張機能
- Keywords: `無料ゲーム自動受取` `Epic Games Store` `Steam` `Prime Gaming` `Chrome/Firefox対応` `GPL-3.0`
- Summary source: README

#### README要約

- Epic Games Store、Steam、GOG、IndieGala、Prime Gamingの無料ゲームを自動で受け取るブラウザ拡張機能です。
- ブラウザ起動時や1・6・12時間ごと、指定時刻の定期チェックで、ログイン済みアカウントに無料ゲームを追加します。
- 複数ストアの無料ゲームを見逃したくないPCゲーマー向けで、一覧のみモードや17言語対応も備えます。
- Chrome Web StoreまたはFirefox Add-onsから導入し、同一ブラウザで各ストアにログイン後、ポップアップでストアとスケジュールを選択します。

---

### 16. [CodebuffAI/freebuff](https://github.com/CodebuffAI/freebuff)

> Free unlimited AI coding agent for desktop, terminal (CLI), browser, and full-stack app deployment — plus Buffy personal AI assistant. Used by 1M+ developers.

- Language: TypeScript
- Stars: 14,922
- Forks: 1,638
- Stars in 1週間: 255
- Category: AIコーディングエージェント
- Keywords: `AIエージェント` `無料` `CLI` `フルスタック開発` `マルチプラットフォーム` `TypeScript`
- Summary source: README

#### README要約

- 広告収入で運営される無料無制限のAIコーディングエージェントで、サブスクリプションやAPIキー不要で利用できる。
- デスクトップ、CLI、ブラウザ、モバイルで動作し、9つの専門サブエージェントによる並列処理とフルスタックアプリのデプロイ機能を備える。
- 個人開発者からチームまで、コーディング、アプリ構築、ドキュメント作成、GmailやSlackと連携する個人AIアシスタントBuffyなど多様な用途に対応。
- npm install -g freebuffで導入可能だが、一部モデルでは広告やAI学習のためのデータ収集があるためプライバシーポリシーの確認が必要。

---

### 17. [garrytan/gstack](https://github.com/garrytan/gstack)

> Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.

- Language: TypeScript
- Stars: 145,012
- Forks: 21,470
- Stars in 1週間: 1,358
- Category: AIコーディング支援ツール
- Keywords: `コードレビュー` `QA自動化` `破壊的コマンドガード` `Claude Code` `PR証跡` `評価駆動開発`
- Summary source: README

#### README要約

- Claude CodeやCodex CLIなどのコーディングエージェント向けに、エージェントが書いたコードを信頼して出荷できるようにするスラッシュコマンド群を提供するツール。
- /reviewで差分のバグ検出、/qaで実ブラウザテスト、破壊的コマンドのガード、/gstack-shipでレビュー・テスト・証跡付きPR作成を行い、効果は公開評価で検証され敗れたスキルは削除される。
- AIエージェントにコードを書かせている開発者が、レビュー・QA・PR作成の品質を高めたい場合に使う。
- MITライセンスで無料。セカンドモデルレビューは既定で有効でコードが外部に送られるため、必要に応じて設定で無効化する。

---

### 18. [arjun988/blender-skills](https://github.com/arjun988/blender-skills)

> 94 specialist Blender skills for Cursor, Claude Code, Kiro & Codex -> MCP-powered production pipeline from blockout to engine export.

- Language: TypeScript
- Stars: 8,675
- Forks: 730
- Stars in 1週間: 1,727
- Category: AIエージェント用Blenderスキル集
- Keywords: `Blender` `MCP` `Claude Code` `Cursor` `3Dアセット制作` `スキルパック`
- Summary source: README

#### README要約

- Cursor、Claude Code、Kiro、Codex向けの95種類のBlender専門スキルパックで、AIエージェントをシニアテクニカルアートチームとして機能させる。
- blender-directorスキルがリクエストを分析して適切なスキルへ自動ルーティングし、Blender MCP経由でBlender内で直接実行する。
- モデリング、スカルプティング、UV、マテリアル、リギング、エクスポートまで、ゲーム開発やプロダクション向けの3Dアセット制作を対象とする。
- GitHubからクローンしてスキルフォルダを各ツールのスキルディレクトリにコピーし、BlenderMCPアドオンとuvのインストールが必要。MITライセンス。

---

### 19. [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio)

> Your AI workspace for models, agents, and productivity.

- Language: TypeScript
- Stars: 54,573
- Forks: 5,420
- Stars in 1週間: 243
- Category: AIデスクトップクライアント
- Keywords: `AIワークステーション` `マルチモデル` `エージェント` `ナレッジベース` `MCP` `ローカルLLM`
- Summary source: README

#### README要約

- Cherry StudioはWindows、macOS、Linux向けのAIワークステーションで、複数モデルとのチャット、エージェント、ナレッジベース、画像生成、日常タスクの自動化を一箇所で行える。
- OpenAI、Anthropic、GeminiなどのクラウドプロバイダーやOllama、LM Studio経由のローカルモデルに接続でき、MCPサーバーやSkillsで機能拡張が可能。
- ファイルやWebページからローカルナレッジベースを構築し、会話やエージェントで活用したい個人ユーザーや開発者向けのツール。
- 公式サイトからデスクトップ版をダウンロードして導入でき、一部機能にはAPI認証情報や追加依存関係が必要で、ライセンスはAGPL-3.0。

---

### 20. [paperclipai/paperclip](https://github.com/paperclipai/paperclip)

> The open-source app everyone uses to manage agents at work

- Language: TypeScript
- Stars: 123,109
- Forks: 20,573
- Stars in 1週間: 1,885
- Category: AIエージェント管理
- Keywords: `AIエージェント` `オーケストレーション` `タスク管理` `組織図` `コスト管理` `オープンソース`
- Summary source: README

#### README要約

- Paperclipは、AIエージェントのチームを組織化してビジネスを運営するためのオープンソースのオーケストレーションツールです。
- Node.jsサーバーとReact UIで構成され、目標設定、タスク管理、コスト追跡、ガバナンス、組織図などの機能を一元的に提供します。
- 複数のAIエージェント（Claude Code、Codex、Cursorなど）を統合し、自律的なAI組織を構築したいチームや開発者向けです。
- MITライセンスで提供され、テレメトリはデフォルトで有効ですが環境変数や設定で無効化可能です。

---
