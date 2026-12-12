+++
title = 'GitHub Trending 1週間レポート (All) - 2026/12/12'
date = 2026-12-12T10:53:42.767Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'any']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月12日 10:53:42
- Language: Any
- Date range: 1週間
- 対象リポジトリ数: 18
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending?since=weekly)

## 今回のTrendingの傾向

> ローカルLLM推論エンジンとAIエージェント基盤がGitHub Trendingを席巻し、開発者の手元でAIを動かす流れが加速している

- ローカルLLM推論エンジンが4件（magnitude、basalt、Strata、omlx）ランクインし、GPU/RAM/SSD分散やApple Silicon最適化など多様なアプローチで競合している
- AIエージェント関連プロジェクトが多数を占め、コーディング支援（Orca、OpenWorker）、セキュリティ（Decepticon）、営業自動化（sellbird）など用途が多岐にわたる
- Claude CodeやCodexなどの既存AIサブスクリプションを活用するツール（Orca、sellbird、OpenCLI）が登場し、追加課金なしでAIを拡張する動きが見られる
- Generative UI（openui）やDESIGN.mdによるデザインシステム連携（awesome-design-md）など、AIがUIを生成するための基盤整備も進んでいる
- 最もスターを集めたのはstablyai/orca（19,578スター）で、AIボットのフリート管理という新しい開発パラダイムへの関心の高さを示している

### 主なテーマ

- **ローカルLLM推論エンジンの多様化**: magnitudedev/magnitude（7,587スター、Rust）、Niko1221/Strata（9,831スター、C++）、jesdga95/basalt（3,232スター、C++）、jundot/omlx（1,236スター、Python）の4件がランクイン。GPU/RAM/SSDの階層分散、NVIDIA Blackwell最適化、Apple Silicon特化など、異なるハードウェア戦略でローカル推論の実用性を競っている。いずれもOpenAI/Anthropic互換APIやエージェント連携を備え、単なる推論にとどまらないエコシステム化を目指している。（`magnitudedev/magnitude`、`Niko1221/Strata`、`jesdga95/basalt`、`jundot/omlx`）
- **AIエージェントによる業務自動化**: stablyai/orca（19,578スター）がClaude CodeやCodexのサブスクリプションでボットフリートを管理するIDEとして最大の注目を集めた。andrewyng/openworker（2,919スター）はデスクトップアプリとSDKで日常業務を支援し、ethanplusai/sellbird（2,247スター）は営業アウトリーチを自動化、BitterSecurity/Decepticon（3,748スター）はレッドチームの自律攻撃エージェントとして特化した領域を開拓している。（`stablyai/orca`、`andrewyng/openworker`、`ethanplusai/sellbird`、`BitterSecurity/Decepticon`）
- **AIによるUI・デザイン生成基盤**: thesysdev/openui（5,928スター）はフレームワーク非依存のGenerative UI標準を提唱し、React/Vue/Svelte/Angular/SwiftUI等へのプログレッシブレンダリングを実現。VoltAgent/awesome-design-md（6,685スター）は有名ブランドのデザインシステムをDESIGN.md形式で整理し、AIコーディングエージェントにブランド一貫性のあるUIを生成させる仕組みを提供している。figma/mcp-server-guide（336スター）もFigmaからAIエージェントへのコード生成ワークフローを支援しており、デザイン→コード変換の標準化が進んでいる。（`thesysdev/openui`、`VoltAgent/awesome-design-md`、`figma/mcp-server-guide`）
- **セキュリティとシークレット管理**: Infisical/infisical（2,684スター）はシークレット・証明書・特権アクセス・AIエージェントのアクセスを一元管理するオープンソース基盤として注目を集めた。BitterSecurity/Decepticon（3,748スター）は攻撃側の自律エージェントとして、偵察からC2までの攻撃チェーンを自動実行する。AIエージェントの普及に伴い、そのアクセス制御と攻撃的検証の両面でセキュリティツールへの需要が高まっている。（`Infisical/infisical`、`BitterSecurity/Decepticon`）
- **ブラウザ・チャット連携によるAI拡張**: jackwener/OpenCLI（1,558スター）は170以上のサイトアダプタで任意のWebサイトをCLI化し、ログイン済みChromeをAIエージェントが操作できるようにする。langbot-app/LangBot（3,346スター）はSlack/Discord/Telegram/WeChat等のチャットアプリにAIアシスタントを統合し、ArnasDon/wacrm（1,497スター）はWhatsApp上でCRMをセルフホスト可能にする。既存プラットフォームとAIを橋渡しするツールが複数登場している。（`jackwener/OpenCLI`、`langbot-app/LangBot`、`ArnasDon/wacrm`）

### 補足的な観察

- 言語分布ではPythonが6件で最多、TypeScriptが4件、C++が3件、Rustが2件、JavaScriptが1件。AIエージェント系はPython、UI・プラットフォーム系はTypeScript、推論エンジン系はC++/Rustという傾向が見られる
- stablyai/orcaが19,578スターで突出しており、2位のNiko1221/Strata（9,831スター）の約2倍。AIボットのフリート管理という新カテゴリーへの期待がうかがえる
- bitcoin/bitcoin（1,547スター）がAI一色のランキングに混じっており、暗号通貨関連プロジェクトも一定の注目を維持している
- unslothai/unsloth（2,539スター）はローカルでのLLM実行に加えてファインチューニングや拡散モデル学習も対応し、推論だけでなく学習までローカル化する流れを示している

### 言語分布

| Language | Repositories |
|---|---:|
| Python | 7 |
| TypeScript | 4 |
| C++ | 3 |
| Rust | 2 |
| JavaScript | 1 |
| 不明 | 1 |

## Repository一覧

### 1. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

> Open source inference engine that spreads models across your GPU, RAM, and SSD so they run on everyday Macs and PCs. Works on Apple Silicon, NVIDIA, AMD, Intel, or just a CPU.

- Language: Rust
- Stars: 17,918
- Forks: 1,543
- Stars in 1週間: 7,587
- Category: ローカルLLM推論エンジン
- Keywords: `ローカル推論` `MoE` `GPU/RAM/SSD分散` `Rust` `Apache 2.0` `エージェント連携`
- Summary source: README

#### README要約

- Magnitudeは、GPU・RAM・SSDにモデルを分散配置し、日常のMacやPCで強力なオープンモデルを動かすオープンソース推論エンジンです。
- スパースMoEモデルのエキスパートをVRAM・RAM・NVMe SSDに階層配置し、必要なエキスパートを予測・プリフェッチしてGPUに供給します。
- Apple Silicon、NVIDIA、AMD、Intel GPU、またはCPUのみの環境で動作し、PiやOpenCode、Codexなどのエージェントとワンクリックで連携できます。
- macOS・Windows・Linux向けインストーラーやCLI、Dockerで導入可能で、Apache 2.0の無料ソフトウェアとしてローカルで完結して動作します。

---

### 2. [jesdga95/basalt](https://github.com/jesdga95/basalt)

> Local inference engine optimized for NVIDIA Blackwell

- Language: C++
- Stars: 6,257
- Forks: 1,145
- Stars in 1週間: 3,232
- Category: ローカルLLM推論エンジン
- Keywords: `NVIDIA Blackwell` `ローカル推論` `MoE` `OpenAI互換API` `C++` `量子化`
- Summary source: README

#### README要約

- NVIDIA Blackwell GPU向けのローカルLLM推論エンジンで、Qwen、DeepSeek、Gemmaなど複数の大規模言語モデルに対応している。
- VRAMに収まらないMoEモデルのエキスパートをシステムRAMに配置し、OpenAIおよびAnthropic互換APIでサーバーとして動作する。
- Linux/Windows x64やDGX Spark等のArm64環境で、画像・動画・文書読み込みや投機的デコーディングを活用したい開発者向け。
- CUDA 13とCMake 3.24+が必要で、ビルド時に-DBASALT_MODELS指定が必須。Ubuntu 22.04ではプリビルド版が動作しない点に注意。

---

### 3. [thesysdev/openui](https://github.com/thesysdev/openui)

> The Open Standard for Generative UI

- Language: TypeScript
- Stars: 22,922
- Forks: 1,774
- Stars in 1週間: 5,928
- Category: Generative UIフレームワーク
- Keywords: `Generative UI` `ストリーミング` `フレームワーク非依存` `OpenUI Lang` `マルチプラットフォーム` `LLM`
- Summary source: README

#### README要約

- OpenUIは、コンパクトでストリーミング優先の言語を中心に構築された、フルスタックでフレームワーク非依存のGenerative UIフレームワークです。
- コンポーネントライブラリからプロンプトを生成し、モデルの出力をReact、Vue、Svelte、Angular、SwiftUI、Jetpack Compose向けにプログレッシブにレンダリングします。
- AIアシスタント、コパイロット、チャットボット開発者が、SlackやTeamsなどのプラットフォームでネイティブなインタラクティブメッセージを作成するのに適しています。
- npx @openuidev/cli@latest createコマンドで開始でき、MITライセンスで提供されますが、公式の暗号通貨やトークンは存在しない点に注意が必要です。

---

### 4. [Niko1221/Strata](https://github.com/Niko1221/Strata)

> Big AI models on any consumer hardware: one-click install for Windows / Linux / Mac. Strata inference engine supports all Intel, AMD, Nvidia and Apple hardware.

- Language: C++
- Stars: 61,031
- Forks: 7,042
- Stars in 1週間: 9,831
- Category: ローカルAI推論エンジン
- Keywords: `ローカルAI` `推論エンジン` `GGUF` `量子化モデル` `マルチプラットフォーム` `オープンソース`
- Summary source: README

#### README要約

- Strataは、自分のコンピュータ上で強力なAIモデルをローカル実行できる無料・オープンソースの推論エンジンです。
- チャット、コーディング、画像処理をローカルで行い、Qwen、Tencent Hy4-Flash、Inklingなど複数のモデルパックをVRAM容量別に提供します。
- NVIDIA、AMD、Intel、Apple Siliconなど幅広いハードウェアに対応し、Claude CodeやCodex CLIなどのコーディングツールとOpenAI/Anthropic互換APIで連携できます。
- Windows/Linux/Mac向けデスクトップアプリまたはターミナルからワンコマンドでインストールでき、アカウント登録不要でMITライセンスのもと利用可能です。

---

### 5. [andrewyng/openworker](https://github.com/andrewyng/openworker)

- Language: Python
- Stars: 23,256
- Forks: 3,442
- Stars in 1週間: 2,919
- Category: AIエージェント
- Keywords: `AIエージェント` `デスクトップアプリ` `SDK` `サンドボックス` `ローカルLLM` `MCP`
- Summary source: README

#### README要約

- OpenWorkerは、日常業務を支援するAIデスクトップアプリと、独自のエージェントアプリを構築するためのharness SDKを提供するプロジェクトです。
- クラウドまたはローカル（Ollama等）のモデルを選択でき、承認ゲート、監査ログ、OpenShellサンドボックスによる多層の安全制御を備えています。
- 調査・文書作成、コードレビュー、GitHub/Slack/メール等のツール連携、定期タスクの自動化を行いたいユーザーが対象です。
- macOSとWindows向けにオープンベータとして配布され、SDKはnpmのTypeScriptパッケージまたはRustエンジンとして利用できます。

---

### 6. [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)

> A collection of DESIGN.md files analysis by popular brand design systems. Drop one into your project and let coding agents generate a matching UI.

- Language: 不明
- Stars: 139,383
- Forks: 15,176
- Stars in 1週間: 6,685
- Category: デザインシステム
- Keywords: `DESIGN.md` `デザインシステム` `AIエージェント` `UI生成` `Markdown` `デザイントークン`
- Summary source: README

#### README要約

- 有名ブランドのデザインシステムを分析したDESIGN.mdファイルのコレクションで、AIコーディングエージェントに一貫したUIを生成させるためのリポジトリ。
- DESIGN.mdは配色・タイポグラフィ・コンポーネント・レイアウトなど9つのセクションで構成されたMarkdown形式のデザイン仕様書。
- 開発者やデザイナーがプロジェクトルートにDESIGN.mdを配置し、AIエージェントに指示してブランド風のUIを生成する用途を想定。
- MITライセンスで提供され、公開サイトから抽出したデザイントークンを「現状のまま」提供。各サイトの視覚的アイデンティティの所有権は主張しない。

---

### 7. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

> Autonomous Hacking Agent for Red Team

- Language: Python
- Stars: 11,141
- Forks: 2,036
- Stars in 1週間: 3,748
- Category: セキュリティ・自律攻撃エージェント
- Keywords: `レッドチーム` `自律型エージェント` `ペネトレーションテスト` `Kali Linuxサンドボックス` `LangGraph` `Docker`
- Summary source: README

#### README要約

- Decepticonは、偵察からエクスプロイト、権限昇格、横展開、C2までの現実的な攻撃チェーンを実行する自律型レッドチームエージェントです。
- tmuxによる対話型シェル操作やKali Linuxサンドボックス内でのコマンド実行、LangGraphによるオーケストレーションを備え、BloodHound CEやSliver C2などの専門ワークロードを必要時に動的起動します。
- オペレーターが承認したターゲットとRoEのもとでレッドチーム演習を行うセキュリティ専門家向けで、CLI・MCP連携・pipのSDKとして利用できます。
- DockerとDocker Compose v2が前提で、macOS・Linux・Windowsに対応し、インストールスクリプトとオンボーディングウィザードでセットアップします。

---

### 8. [jundot/omlx](https://github.com/jundot/omlx)

> LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar

- Language: Python
- Stars: 25,532
- Forks: 2,641
- Stars in 1週間: 1,236
- Category: LLM推論サーバー
- Keywords: `Apple Silicon` `LLM推論` `連続バッチング` `KVキャッシュ` `macOS` `MLX`
- Summary source: README

#### README要約

- Apple Silicon Mac向けに最適化されたLLM推論サーバーで、macOSメニューバーから管理できる。
- 連続バッチングとRAM/SSDの2層KVキャッシュにより、会話のコンテキストを再利用し高速な推論を実現する。
- Claude Codeなどのコーディングツールと連携してローカルLLMを実用的に使いたいMacユーザーが対象。
- macOS 15.0以降、Python 3.11–3.13、Apple Siliconが必要で、DMG・Homebrew・ソースからインストール可能。

---

### 9. [Infisical/infisical](https://github.com/Infisical/infisical)

> Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.

- Language: TypeScript
- Stars: 33,816
- Forks: 2,936
- Stars in 1週間: 2,684
- Category: セキュリティ基盤
- Keywords: `シークレット管理` `証明書管理` `KMS` `PAM` `シークレットスキャン` `オープンソース`
- Summary source: README

#### README要約

- Infisicalは、シークレット、証明書、鍵、特権アクセス、AIエージェントのアクセスを一元管理するオープンソースのセキュリティ基盤プラットフォームです。
- シークレットのバージョン管理・ローテーション・動的生成、リポジトリやコミットのスキャン、X.509証明書の発行・更新、KMSによる暗号化、PAMによるアクセス制御などの機能を備えています。
- 開発チームやセキュリティチームが、アプリケーションの機密情報管理、証明書ライフサイクル管理、インフラへの特権アクセス保護などに利用できます。
- MITライセンスで提供されますが、eeディレクトリのエンタープライズ機能には別途ライセンスが必要で、セルフホストまたはInfisical Cloudで利用できます。

---

### 10. [langbot-app/LangBot](https://github.com/langbot-app/LangBot)

> AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、知识库编排、插件系统 / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / WhatsApp / Matrix e.g. Integrated with ChatGPT(GPT), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, Multica

- Language: Python
- Stars: 23,467
- Forks: 2,278
- Stars in 1週間: 3,346
- Category: AIチャットボットプラットフォーム
- Keywords: `AIエージェント` `チャットボット` `ワークフロー自動化` `マルチプラットフォーム` `オープンソース` `知識ベース`
- Summary source: README

#### README要約

- LangBotは、Slack、Discord、Telegram、WeChat、QQ、LarkなどのチャットアプリにAIアシスタントを統合するオープンソースプラットフォームです。
- コミュニティ管理、チーム支援、定型業務の自動化、顧客対応を実現し、ワークフロー、エージェント、知識ベース、プラグインシステムを備えています。
- コミュニティ運営者、チームリーダー、カスタマーサポート担当者を対象とし、既存のチャットツール内でAIを活用したいユーザーに適しています。
- クラウド版またはセルフホスティング（ワンラインインストール、Docker Compose）で導入可能で、Apache 2.0ライセンスで商用利用もできます。

---

### 11. [ArnasDon/wacrm](https://github.com/ArnasDon/wacrm)

> Self-hostable CRM template for WhatsApp — shared inbox, contacts, sales pipelines, broadcasts, and no-code automations. Fork it, brand it, host it.

- Language: TypeScript
- Stars: 4,439
- Forks: 7,921
- Stars in 1週間: 1,497
- Category: セルフホスト型CRM
- Keywords: `WhatsApp CRM` `セルフホスト` `Next.js` `Supabase` `MITライセンス` `ノーコード自動化`
- Summary source: README

#### README要約

- WhatsApp Business API上で動作する、MITライセンスのセルフホスト型オープンソースCRMテンプレートです。
- 共有受信トレイ、連絡先管理、営業パイプライン、一斉配信、ノーコード自動化、AI返信アシスタントなどの機能を備えています。
- SaaSのロックインやシート課金を避け、自社のSupabaseプロジェクトとドメインでCRMを所有・カスタマイズしたいチームや開発者向けです。
- GitHubでフォークし、SupabaseとMetaの認証情報を環境変数に設定してNext.jsアプリとしてデプロイします。Hostingerでのワンクリックデプロイが推奨されています。

---

### 12. [stablyai/orca](https://github.com/stablyai/orca)

> Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

- Language: TypeScript
- Stars: 176,730
- Forks: 11,377
- Stars in 1週間: 19,578
- Category: AIエージェントIDE
- Keywords: `AIエージェント` `Claude Code` `Codex` `ボット連携` `ワークツリー` `オープンソース`
- Summary source: README

#### README要約

- Orcaは、自分のClaude CodeやCodexなどのサブスクリプションでAIボットのフリートを実行できるオープンソースのエージェントIDEです。
- SlackやLinear、GitHubからボットにタスクを依頼してテスト済みPRを受け取れるほか、エージェントのオーケストレーション、並列ワークツリー、リモート実行、モバイルアプリ連携などの機能を備えています。
- AIエージェントを活用して開発作業を自動化・並列化したい開発者やチームが、デスクトップ・モバイル・リモート環境で利用することを想定しています。
- macOS、Windows、Linux向けにダウンロード提供され、HomebrewやAURでもインストール可能です。MITライセンスで、匿名利用データの収集はオプトアウトできます。

---

### 13. [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin)

> Bitcoin Core integration/staging tree

- Language: C++
- Stars: 92,369
- Forks: 39,867
- Stars in 1週間: 1,547
- Category: 暗号通貨ノードソフトウェア
- Keywords: `Bitcoin` `P2Pネットワーク` `ブロックチェーン` `ウォレット` `C++` `MITライセンス`
- Summary source: README

#### README要約

- Bitcoin CoreはBitcoinのP2Pネットワークに接続し、ブロックとトランザクションを完全に検証するソフトウェアです。
- ウォレット機能とオプションでビルド可能なGUIを含み、MITライセンスで公開されています。
- 開発者やテスターが対象で、セキュリティ上重要なプロジェクトのため厳格なテストとコードレビューが求められます。
- masterブランチは定期的にビルド・テストされますが完全な安定性は保証されず、安定版はタグ付けされたリリースを使用してください。

---

### 14. [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI)

> Make Any Website your CLI & automate your logged-in Chrome for AI agents (Claude Code, Cursor, MCP). 170+ built-in site adapters + general browser primitives.

- Language: JavaScript
- Stars: 33,216
- Forks: 3,331
- Stars in 1週間: 1,558
- Category: ブラウザ自動化CLI
- Keywords: `ブラウザ自動化` `AIエージェント` `CLI` `Chrome拡張` `サイトアダプタ` `Apache-2.0`
- Summary source: README

#### README要約

- 任意のWebサイトをCLI化し、ログイン済みChromeをAIエージェントや人間が操作できるブラウザ自動化ツール。
- 170以上の組み込みサイトアダプタと汎用ブラウザプリミティブを備え、Browser Bridge拡張とローカルデーモン経由でChromeを操作する。
- Claude CodeやCursorなどのAIエージェントにスキルを導入してサイト操作を任せたり、開発者が独自アダプタやプラグインを作成・配布できる。
- npmグローバルインストールにはNode.js 20.18.1以上が必要で、Chrome Web Storeの拡張機能とセットアップ診断コマンドopencli doctorが用意されている。

---

### 15. [unslothai/unsloth](https://github.com/unslothai/unsloth)

> Local UI to run and train LLMs and diffusion models. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more.

- Language: Python
- Stars: 83,538
- Forks: 8,039
- Stars in 1週間: 2,539
- Category: AI開発ツール
- Keywords: `LLM` `ファインチューニング` `ローカル実行` `GGUF` `デスクトップアプリ` `拡散モデル`
- Summary source: README

#### README要約

- UnslothはLLMや拡散モデルをローカルで実行・学習できるデスクトップアプリです。
- GGUF、MLX、FP8などの形式に対応し、LoRAや強化学習によるファインチューニング、OpenAI互換APIでの提供が可能です。
- Windows、macOS、Linuxで動作し、NVIDIA、AMD、IntelのGPUやCPUを使いたい開発者やAI愛好家に適しています。
- デスクトップ版、Web UI版、コード版の3形態で提供され、DockerやHomebrewなどでもインストールできます。

---

### 16. [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird)

> Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.

- Language: Python
- Stars: 10,717
- Forks: 2,133
- Stars in 1週間: 2,247
- Category: 営業自動化ツール
- Keywords: `コールドメール` `営業自動化` `Claude` `ChatGPT` `オープンソース` `メール検証`
- Summary source: README

#### README要約

- ClaudeやChatGPTの既存プラン上で動くオープンソースの営業アウトリーチ自動化プラットフォーム（旧称Harvey）。
- 企業の発掘、決裁者の特定、メールアドレス検証、個別化されたコールドメールの作成・送信、返信対応までをパイプラインとして実行する。
- 自社製品の営業開拓を自動化したい個人や小規模チーム向けで、API課金なしに自分のマシン上で動作する。
- Python 3.11以上とClaude Pro/MaxまたはCodex対応ChatGPTプランが必要で、送信はデフォルトでユーザーの承認が必須。ライセンスはAGPL-3.0。

---

### 17. [dmtrKovalenko/fframes](https://github.com/dmtrKovalenko/fframes)

> programmatic video rendering framework that is actually fast

- Language: Rust
- Stars: 6,862
- Forks: 230
- Stars in 1週間: 1,748
- Category: 動画レンダリングフレームワーク
- Keywords: `Rust` `動画生成` `SVG` `GPUレンダリング` `AIエージェント` `FFmpeg`
- Summary source: README

#### README要約

- Rust製のプログラマブル動画レンダリングフレームワークで、コードから動画を生成する。
- 各フレームをRust関数が返すSVGツリーとして記述し、svgr!マクロやタイムラインアニメーション、GPUシェーダー、音声可視化などを利用できる。
- AIエージェントによる高速な反復開発とリアルタイムプレビューを重視しており、Remotionより30倍以上高速なレンダリングを謳う。
- cargo install cargo-fframesで導入可能だが、FFmpegやLLVMなどのシステム依存関係の構築が必要な場合がある。

---

### 18. [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide)

> A guide on how to use the Figma MCP server

- Language: Python
- Stars: 2,621
- Forks: 299
- Stars in 1週間: 336
- Category: 開発ツール
- Keywords: `Figma` `MCP` `AIエージェント` `コード生成` `デザインシステム` `Code Connect`
- Summary source: README

#### README要約

- Figma MCPサーバーの利用ガイドで、FigmaデザインファイルからAIエージェントがコードを生成するための設計情報とコンテキストを提供する。
- 選択したフレームからのコード生成、デザインコンテキストの抽出、Code Connectによるコンポーネント連携、キャンバスへの書き込み、プレースホルダー画像生成などの機能を備える。
- VS Code、Cursor、Claude Code、Gemini CLIなどのMCPクライアントを使用する開発者やプロダクトチームが対象で、デザインからコードへの変換ワークフローに活用する。
- 各種エディタでの接続設定方法が記載されており、レート制限やプランによる機能制限があり、ベータ機能として提供されている。

---
