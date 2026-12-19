+++
title = 'GitHub Trending 1週間レポート (All) - 2026/12/19'
date = 2026-12-19T00:06:52.962Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'any']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月19日 0:06:52
- Language: Any
- Date range: 1週間
- 対象リポジトリ数: 16
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending?since=weekly)

## 今回のTrendingの傾向

> AIエージェント関連ツールがランキングを席巻し、ローカル推論基盤やRust製システムツールも強い注目を集めている

- AIエージェントの開発・運用を支援するツールが多数ランクインしており、最も顕著なトレンドとなっている
- ローカル環境でのLLM推論を実現するエンジンが複数登場し、プライバシー重視とオフライン実行への関心が高い
- Rust言語製のシステムユーティリティやUIフレームワークが高いスター数を獲得している
- セキュリティ分野では自律型ペネトレーションテストエージェントが大きな注目を集めている
- TypeScriptとPythonが主要言語として並び、Rustも複数プロジェクトで採用されている

### 主なテーマ

- **AIエージェント開発基盤**: コーディングエージェントのコンテキスト最適化、プラグインエコシステム、ベストプラクティス集など、AIエージェントを効果的に活用するための基盤ツールが複数ランクイン。stablyai/orcaは19242スターでトップクラスの注目度（`stablyai/orca`、`mksglu/context-mode`、`openai/plugins`、`shanraisshan/claude-code-best-practice`、`Leonxlnx/cinetic`）
- **ローカルLLM推論エンジン**: GPU・RAM・SSDを活用したローカル推論エンジンが2件ランクイン。プライバシー保護とオフライン実行への需要を反映し、RustとC++で実装されている（`magnitudedev/magnitude`、`jesdga95/basalt`）
- **Rust製システムツール**: WindowsタスクマネージャーとGPUアクセラレーテッドUIフレームワークがRustで開発され、それぞれ11510スターと2593スターを獲得。システムプログラミング言語としてのRustの実用性が示されている（`Ray-lea/Argus`、`zed-industries/gpui`）
- **自律型セキュリティエージェント**: レッドチーム向けの自律型ペネトレーションテストエージェントが8898スターを獲得。AIによる攻撃シミュレーションの自動化への関心の高さを示している（`BitterSecurity/Decepticon`）
- **マルチプラットフォームAIチャットボット**: 複数のチャットプラットフォームと連携するAIエージェント基盤が2件登場。Slack、Discord、Telegramなど主要メッセージングツールでのAI活用ニーズが高い（`langbot-app/LangBot`、`NousResearch/hermes-agent`）

### 補足的な観察

- 言語分布はTypeScript（5件）、Python（4件）、Rust（3件）が上位で、JavaScript、C++、Lua、HTMLが各1件
- スター数トップはstablyai/orcaの19242で、次いでtwobirdsfly/Hentai-Parkの12361、Ray-lea/Argusの11510
- AIエージェント関連が全体の約半数を占め、開発ワークフローへのAI統合が主要トレンドとなっている
- オープンソースライセンスが明示されているプロジェクトが多く、MIT、Apache 2.0、AGPL-3.0などが採用されている

### 言語分布

| Language | Repositories |
|---|---:|
| Python | 4 |
| TypeScript | 4 |
| Rust | 3 |
| JavaScript | 2 |
| C++ | 1 |
| HTML | 1 |
| Lua | 1 |

## Repository一覧

### 1. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

> Autonomous Hacking Agent for Red Team

- Language: Python
- Stars: 19,975
- Forks: 3,355
- Stars in 1週間: 8,898
- Category: セキュリティ・ペネトレーションテスト
- Keywords: `自律型エージェント` `レッドチーム` `ペネトレーションテスト` `Docker Compose` `LangGraph` `CLI`
- Summary source: README

#### README要約

- Decepticonは、偵察・エクスプロイト・権限昇格・横展開・C2といった実際の攻撃チェーンを自律的に実行するプロフェッショナル向けレッドチームエージェントです。
- Docker ComposeでLiteLLM、PostgreSQL、Neo4j、LangGraph、サンドボックスなどのコアサービスを起動し、tmuxセッション内で対話型ツールを自動制御します。
- レッドチームのオペレーターやセキュリティ研究者が、承認済みターゲットとRoEに基づく実践的な攻撃シミュレーションや調査に使用します。
- DockerとDocker Compose v2が必要で、macOS、Linux、Windows（PowerShell/WSL2）に対応し、pipでSDKとしても利用可能です。

---

### 2. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)

> 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更、离线下载与隐私保护 | Cross-platform adult content client for images, videos, asmr, novels and game resources; unified search, rankings, reading, playback, subscriptions, offline downloads and privacy controls

- Language: TypeScript
- Stars: 19,875
- Forks: 2,019
- Stars in 1週間: 12,361
- Category: 成人向けコンテンツクライアント
- Keywords: `成人向け` `コンテンツ集約` `クロスプラットフォーム` `オフライン保存` `プライバシー保護` `TypeScript`
- Summary source: README

#### README要約

- 成人向けコンテンツを横断的に集約するクライアントアプリで、漫画・動画・音声・小説・ゲームなどを一括で発見・閲覧・管理できる。
- 複数サイトの横断検索、ランキング、閲覧・再生、購読追更、オフライン保存、プライバシー保護などを備えている。
- 成人向け作品を複数サイトから探して読みたい・見たい・保存したいユーザー向け。
- 18歳以上向けで、コンテンツは第三者サイト由来。Android版が最も安定しており、他OSは試験的または未提供のものがある。

---

### 3. [mksglu/context-mode](https://github.com/mksglu/context-mode)

> Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.

- Language: JavaScript
- Stars: 42,508
- Forks: 2,798
- Stars in 1週間: 6,346
- Category: 開発者ツール
- Keywords: `コンテキスト最適化` `コーディングエージェント` `ローカル実行` `SQLite FTS5` `サンドボックス` `プライバシー重視`
- Summary source: README

#### README要約

- コーディングエージェントのツール出力をコンテキストウィンドウから除外し、ローカル環境で動作する無料プラグイン。
- ローカルサンドボックスで処理を実行し、SQLite FTS5インデックスに全文を保存して必要な部分のみをエージェントに返す。
- Claude Code、Codex、Gemini CLIなど11種類のコーディングエージェントに対応し、コンテキスト使用量を削減したい開発者向け。
- Node 24.15.0以降が必要で、WindowsではGit for Windowsが必須。テレメトリーはゼロで、データはすべてローカルの~/.context-modeに保存される。

---

### 4. [openai/plugins](https://github.com/openai/plugins)

> OpenAI Plugins

- Language: JavaScript
- Stars: 11,993
- Forks: 1,402
- Stars in 1週間: 3,250
- Category: 開発ツール
- Keywords: `Codex` `プラグイン` `OpenAI` `開発ワークフロー` `マーケットプレイス` `拡張機能`
- Summary source: README

#### README要約

- OpenAIのCodexプラグインのキュレーションされたサンプル集リポジトリです。
- 各プラグインは`plugins/<name>/`配下に配置され、必須の`.codex-plugin/plugin.json`マニフェストとオプションの`skills/`、`.app.json`、`.mcp.json`などの補助ファイルで構成されます。
- Figma、Notion、iOS/macOS/Webアプリ開発、Expo、Netlifyなど、様々な開発ワークフローを支援するプラグインが含まれており、開発者がCodexの機能を拡張する際の参考例として利用できます。
- デフォルトのマーケットプレイスは`.agents/plugins/marketplace.json`にあり、APIキーログインユーザー向けには別途`.agents/plugins/api_marketplace.json`が用意されています。

---

### 5. [langbot-app/LangBot](https://github.com/langbot-app/LangBot)

> AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、Knowledge、Plugins / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / WhatsApp / Matrix e.g. Integrated with ChatGPT(GPT Astra), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, Multica

- Language: Python
- Stars: 25,830
- Forks: 2,399
- Stars in 1週間: 3,197
- Category: AIチャットボットプラットフォーム
- Keywords: `AIエージェント` `チャットボット` `マルチプラットフォーム` `ワークフロー自動化` `オープンソース` `ナレッジベース`
- Summary source: README

#### README要約

- LangBotは、Slack、Discord、Telegram、WeChat、QQ、LarkなどのチャットアプリにAIアシスタントを導入し、コミュニティ管理、定型業務の自動化、顧客からの質問への回答を行うオープンソースのAIエージェントプラットフォームです。
- 主要なクラウドAIモデル（OpenAI、Claude、Gemini、DeepSeekなど）やローカルモデル（Ollama、LM Studio）に対応し、Dify、Coze、n8n、Langflowなどの既存アプリと連携可能です。ワークフロー、ナレッジベース、プラグイン、MCPサーバーによる拡張機能を備えています。
- コミュニティ運営者、社内チーム、カスタマーサポート部門など、既存のチャットツール内でAIによる自動応答や業務効率化を求めるユーザー・組織を対象としています。
- LangBot Cloud（無料枠あり）、デスクトップアプリ（macOS/Windows、ベータ版）、ワンラインセルフホスティング、Docker Composeなど複数の導入方法が用意されています。Apache 2.0ライセンスで商用利用可能です。

---

### 6. [Ray-lea/Argus](https://github.com/Ray-lea/Argus)

> 现代 Windows 任务管理器 · A modern task manager for Windows, built with Rust and GPUI Kit.

- Language: Rust
- Stars: 26,088
- Forks: 887
- Stars in 1週間: 11,510
- Category: システムユーティリティ
- Keywords: `タスクマネージャー` `Rust` `GPUI Kit` `Windows` `システム監視` `プロセス管理`
- Summary source: README

#### README要約

- RustとGPUI Kitで構築された、高速でモダンなWindows向けタスクマネージャー。
- プロセス管理、性能監視、履歴閲覧、ファイル占有確認、ポート管理などの機能を備え、システム標準のタスクマネージャーより高速に動作する。
- Windowsユーザー向けで、システムの詳細な監視やトラブルシューティング、リソース管理を行いたい場合に適している。
- Windows 10 22H2以降とDirectX 11対応GPUが必要で、GitHub Releasesまたは公式サイトからダウンロード可能。AGPL-3.0-or-laterライセンス。

---

### 7. [zed-industries/gpui](https://github.com/zed-industries/gpui)

> A GPU-accelerated, open-source UI framework for Rust that combines immediate and retained modes. 🚀

- Language: Rust
- Stars: 7,761
- Forks: 351
- Stars in 1週間: 2,593
- Category: UIフレームワーク
- Keywords: `Rust` `GPU加速` `クロスプラットフォーム` `宣言的UI` `Flexbox` `WebAssembly`
- Summary source: README

#### README要約

- ZedとDeltaの開発者によるRust向けGPUアクセラレーテッドUIフレームワークで、macOS、Windows、Linux、FreeBSD、ブラウザ（WebAssembly）で動作します。
- Metal、DirectX 11、wgpuなどのプラットフォーム固有のグラフィックスAPIで直接描画し、FlexboxレイアウトとTailwind風のスタイリングを提供します。
- React風の宣言的ビューと明示的な状態管理を採用し、Virtual DOMやhooksなしでプレーンなRust構造体を更新してcx.notify()で再描画します。
- pre-1.0のため破壊的API変更の可能性があり、MSRV保証なしで最新安定版Rustを追跡し、Webのマルチスレッドビルドにはnightly Rustが必要です。

---

### 8. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

> from vibe coding to agentic engineering - practice makes claude perfect

- Language: HTML
- Stars: 73,553
- Forks: 7,144
- Stars in 1週間: 3,360
- Category: ドキュメント
- Keywords: `Claude Code` `ベストプラクティス` `AI開発` `エージェント` `ワークフロー` `設定ガイド`
- Summary source: README

#### README要約

- Claude Codeのベストプラクティス集で、vibe codingからagentic engineeringへの移行を支援するリポジトリです。
- Subagents、Commands、Skills、Workflows、Hooks、MCP Serversなどの機能別にベストプラクティスと実装例を提供しています。
- Claude Codeを使用する開発者やエンジニアが、効果的な使い方や設定方法を学ぶためのリファレンスとして活用できます。
- 各機能のベストプラクティスドキュメントと実装例がリンクされており、公式ドキュメントやコミュニティリソースへの参照も含まれています。

---

### 9. [PathOfBuildingCommunity/PathOfBuilding-PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2)

- Language: Lua
- Stars: 2,335
- Forks: 650
- Stars in 1週間: 293
- Category: ゲームビルドプランナー
- Keywords: `Path of Exile 2` `ビルドプランナー` `オフライン` `Lua` `DPS計算` `MITライセンス`
- Summary source: README

#### README要約

- Path of Exile 2向けのオフライン型ビルドプランナーで、キャラクターの構築を事前に設計・検証できるツールです。
- スキルDPSやライフ・マナ・ESなどの攻防計算、パッシブツリー・スキル・アイテムの各プランナーを備え、装備品のコピペ取り込みやトレードサイト検索、クラフトシミュレーションも可能です。
- Path of Exile 2のプレイヤーがビルドを最適化したり、既存キャラクターからデータをインポートしたり、共有コードで他ユーザーとビルドを共有する用途に適しています。
- GitHubのReleasesページからインストーラーまたはポータブルzipをダウンロードして導入し、自動更新機能によりほとんどの更新は数秒で適用されます。

---

### 10. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

> Open source inference engine that spreads models across your GPU, RAM, and SSD so they run on everyday Macs and PCs. Works on Apple Silicon, NVIDIA, AMD, Intel, or just a CPU.

- Language: Rust
- Stars: 22,332
- Forks: 1,850
- Stars in 1週間: 4,978
- Category: ローカルLLM推論エンジン
- Keywords: `ローカル推論` `MoE` `SSDストリーミング` `Rust` `GGUF` `Apache 2.0`
- Summary source: README

#### README要約

- GPU・RAM・SSDにモデルを分散配置し、日常のMacやPCで強力なオープンモデルを動かすオープンソース推論エンジン。
- MoEモデルのエキスパートをVRAM・RAM・NVMe SSDに階層配置し、先読みプリフェッチとチップ別自動カーネル最適化で高速化する。
- Apple Silicon・NVIDIA・AMD・Intel・CPUのみの環境で、PiやCodex等のエージェントとワンクリック連携してローカル推論したい開発者向け。
- macOS・Windows・Linux向けインストーラーかCLI・Dockerで導入でき、Apache 2.0で無料、GGUFモデルをHugging Faceから取得可能。

---

### 11. [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

> Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.

- Language: TypeScript
- Stars: 95,591
- Forks: 14,634
- Stars in 1週間: 2,963
- Category: リアルタイム地政学インテリジェンスダッシュボード
- Keywords: `リアルタイム監視` `地政学リスク` `OSINT` `MCPサーバー` `状況認識` `セルフホスト`
- Summary source: README

#### README要約

- リアルタイムのグローバルインテリジェンスダッシュボードで、地政学、紛争、海上輸送、市場、サイバー、気候などの情報を1つのライブマップに統合表示する。
- AIによるニュース集約とOSINTフィードを備え、REST API、MCPサーバー、CLI、デスクトップアプリ（Tauri）、多言語SDK（Python/Node/Ruby/Go/Rust）を提供する。
- 無料のWebダッシュボード（登録不要）に加え、AIアナリストやアラート機能付きのProプラン、Dockerによるセルフホストの選択肢があり、研究者やアナリスト、開発者向け。
- AGPL-3.0ライセンスのオープンソースで、セルフホストは無料だが、商用SaaS利用はAGPL義務への準拠が必要で、非AGPL条件には別途商用ライセンスが必要。

---

### 12. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

> The agent that grows with you

- Language: Python
- Stars: 274,265
- Forks: 62,666
- Stars in 1週間: 3,924
- Category: AIエージェント
- Keywords: `自己改善型AI` `マルチプラットフォーム` `スキル学習` `サブエージェント` `オープンソース` `LLMプロバイダー`
- Summary source: README

#### README要約

- Nous Researchが開発した自己改善型AIエージェントで、経験からスキルを作成し、使用中に改善し、セッションをまたいでユーザー理解を深める学習ループを内蔵している。
- Telegram、Discord、Slack、WhatsAppなど複数のメッセージングプラットフォームとCLIからアクセス可能で、ローカル、Docker、SSH、サーバーレス環境など6つのバックエンドで動作する。
- 開発者や研究者向けで、並列サブエージェントの生成、スケジュール自動化、トレーニング用の軌跡生成など、複雑なタスクの自動化とAI研究に対応する。
- curlまたはPowerShellのワンライナーでインストール可能で、MITライセンスの下、Nous Portal、OpenRouter、OpenAIなど任意のLLMプロバイダーを選択できる。

---

### 13. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

> Cinematic launch films and motion design from code, directed by your coding agent.

- Language: TypeScript
- Stars: 3,994
- Forks: 274
- Stars in 1週間: 1,599
- Category: AIエージェント用モーションデザインツール
- Keywords: `モーションデザイン` `コーディングエージェント` `動画生成` `TypeScript` `Remotion` `FFmpeg`
- Summary source: README

#### README要約

- Cineticは、コーディングエージェント向けのモーションデザインスキルで、ローンチ映像や機能デモ、プロダクト解説などのシネマティックな動画をコードから生成する。
- エージェントが脚本作成、アートワークのアニメーション化、音楽に合わせた編集、エクスポート確認を行い、完成した映像と編集可能なソースコードの両方を提供する。
- Codex CLIやClaude Codeのプラグインとして、またはnpxコマンドでインストール可能で、ローカルレンダリングにはPython 3.10+とFFmpegが必要。
- デフォルトで1920×1080・60fpsの横向きフォーマットに対応し、ブリーフでサイズや再生時間を指定できる。MITライセンスで提供される。

---

### 14. [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos)

> Kronos: A Foundation Model for the Language of Financial Markets

- Language: Python
- Stars: 50,146
- Forks: 8,240
- Stars in 1週間: 1,406
- Category: 金融時系列予測モデル
- Keywords: `基盤モデル` `ローソク足` `K線予測` `Transformer` `ファインチューニング` `Hugging Face`
- Summary source: README

#### README要約

- Kronosは金融市場のローソク足（K線）データに特化した、世界45以上の取引所のデータで学習されたオープンソース基盤モデルです。
- OHLCVデータを階層的な離散トークンに量子化する専用トークナイザーと、自己回帰Transformerによる2段階フレームワークで予測を行います。
- 量的分析や金融時系列予測を行う研究者・開発者向けで、Hugging Faceから複数サイズのモデルを取得しファインチューニングも可能です。
- Python 3.10以上でpipにより依存関係をインストールして利用し、small/baseモデルはコンテキスト長512の上限に注意が必要です。

---

### 15. [jesdga95/basalt](https://github.com/jesdga95/basalt)

> Local inference engine optimized for NVIDIA Blackwell

- Language: C++
- Stars: 8,314
- Forks: 1,346
- Stars in 1週間: 2,300
- Category: ローカルLLM推論エンジン
- Keywords: `NVIDIA Blackwell` `LLM推論` `MoE` `OpenAI互換API` `C++` `ローカル実行`
- Summary source: README

#### README要約

- NVIDIA Blackwell GPU向けのローカルLLM推論エンジンで、Qwen、DeepSeek、Gemma、Mistralなど複数のモデルに対応する。
- VRAMに収まらないMoEモデルのエキスパートをシステムRAMに配置し、OpenAIおよびAnthropic互換APIのサーバーとして動作する。
- Linux/Windows x64やDGX Spark等のArm64環境で、ローカルで大規模モデルを運用したい開発者やユーザーが対象。
- R580以降のドライバとCUDA 13が必要で、事前ビルド版はglibc 2.38以上が必要なためUbuntu 22.04ではソースビルドが必要。

---

### 16. [stablyai/orca](https://github.com/stablyai/orca)

> Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

- Language: TypeScript
- Stars: 194,445
- Forks: 12,568
- Stars in 1週間: 19,242
- Category: AIエージェントIDE
- Keywords: `AIエージェント` `Claude Code` `Codex` `ボット連携` `リモート実行` `ワークツリー`
- Summary source: README

#### README要約

- Orcaは、自分のClaude CodeやCodexなどのサブスクリプションでAIエージェントのボット群を動かせるオープンソースのエージェントIDEです。
- Slack・Linear・GitHubからボットに依頼してテスト済みPRを受け取れるほか、チャット/ターミナル切替、エージェントのオーケストレーション、並列ワークツリー、差分レビュー、Git連携などを備えます。
- デスクトップ・モバイル・リモートランタイムに対応し、SSHホストやクラウドVM上でエージェントを動かし続けたい開発者やチーム向けです。
- macOS・Windows・Linux向けにdmg/exe/AppImageやHomebrew・AURで導入でき、iOS/Androidアプリとペアリング可能で、ライセンスはMITです。

---
