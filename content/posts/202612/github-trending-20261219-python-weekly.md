+++
title = 'GitHub Trending 1週間レポート (python) - 2026/12/19'
date = 2026-12-19T23:46:24.223Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'python']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月19日 23:46:24
- Language: python
- Date range: 1週間
- 対象リポジトリ数: 17
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/python?since=weekly)

## 今回のTrendingの傾向

> AIエージェントの「スキル化・記憶・自律実行」がトレンドの中心で、セキュリティ攻撃自動化と開発支援スキルが特に強い注目を集めている。

- AIエージェント関連が大半を占め、特に「スキル」「プラグイン」「メモリ」「自己改善」に関するリポジトリが目立つ。
- セキュリティ分野では、BitterSecurity/Decepticonと0x4m4/hexstrike-aiが、AIによる攻撃チェーンやペンテスト自動化を押し上げている。
- Google、OpenAI、Salesforceなど大手発のスキル/ツール連携リポジトリが並び、エージェント機能の標準化・配布形式の整備が進んでいる。
- 金融時系列予測のKronosや動画生成のWan2.2など、基盤モデル系も一定の支持を得ているが、件数としてはエージェント系が優勢。

### 主なテーマ

- **AIエージェントのスキル/プラグイン化**: google-gemini/gemini-skills、forcedotcom/sf-skills、openai/skills、wshobson/agents、RinDig/icm-architect、KKKKhazix/khazix-skillsが並び、エージェントに再利用可能な能力を配布する流れが強い。（`google-gemini/gemini-skills`、`forcedotcom/sf-skills`、`openai/skills`、`wshobson/agents`、`RinDig/icm-architect`、`KKKKhazix/khazix-skills`）
- **攻撃自動化・セキュリティエージェント**: BitterSecurity/Decepticonが8898スターで突出し、0x4m4/hexstrike-aiも979スターを獲得。AIに攻撃ツールや攻撃チェーンを自律実行させる用途への関心が高い。（`BitterSecurity/Decepticon`、`0x4m4/hexstrike-ai`）
- **長期記憶・自己改善型エージェント**: hindsightai/hindsightが5110スター、NousResearch/hermes-agentが3924スター、NousResearch/hermes-agent-self-evolutionも125スターで、記憶・学習・最適化を内蔵するエージェント基盤が注目されている。（`hindsightai/hindsight`、`NousResearch/hermes-agent`、`NousResearch/hermes-agent-self-evolution`）
- **チャット/業務統合型AIボット**: langbot-app/LangBotが3197スターで、Slack、Discord、Telegram、WeChatなど複数チャット基盤にAIエージェントを組み込む需要が見える。（`langbot-app/LangBot`）
- **ドメイン特化の基盤モデル・実行基盤**: 金融時系列予測のshiyu-coder/Kronos、動画生成のWan-Video/Wan2.2、運転支援のcommaai/openpilot、LLM評価基盤のfuture-agi/future-agiなど、特定領域に特化した実用寄りの基盤が支持されている。（`shiyu-coder/Kronos`、`Wan-Video/Wan2.2`、`commaai/openpilot`、`future-agi/future-agi`）

### 補足的な観察

- 言語分布はすべてPythonで、今回の一覧ではPython以外の言語が確認できない。
- スター数の上位はBitterSecurity/Decepticon、hindsightai/hindsight、NousResearch/hermes-agent、langbot-app/LangBotで、自律実行・記憶・会話統合への関心が強い。
- openai/skillsは非推奨である点が特徴的で、スキル配布の標準が移行しつつある可能性を示している。
- MCP関連として0x4m4/hexstrike-aiとgooglecolab/colab-mcpが入っており、AIエージェントと外部ツール/環境を接続する需要が裏付けられている。

### 言語分布

| Language | Repositories |
|---|---:|
| Python | 17 |

## Repository一覧

### 1. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

> Autonomous Hacking Agent for Red Team

- Language: Python
- Stars: 20,560
- Forks: 3,445
- Stars in 1週間: 8,898
- Category: セキュリティ・攻撃自動化
- Keywords: `レッドチーム` `自律エージェント` `ペネトレーションテスト` `LangGraph` `Docker Compose` `C2`
- Summary source: README

#### README要約

- Decepticonは、実際の攻撃者のように偵察・悪用・権限昇格・横展開・C2といった攻撃チェーンを自律実行するプロ向けレッドチームエージェントです。
- Docker ComposeでLiteLLM・PostgreSQL・Neo4j・LangGraph・サンドボックス等を起動し、tmux上で対話型ツールを自動操作します。
- レッドチーム担当者やセキュリティ研究者が、承認済みターゲットとRoEに基づく攻撃演習やSDK経由の独自統合に利用します。
- 導入にはDockerとCompose v2が必要で、Rustランタイムはプレビュー段階、デスクトップ・モバイルアプリは未リリースです。

---

### 2. [langbot-app/LangBot](https://github.com/langbot-app/LangBot)

> AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、Knowledge、Plugins / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / WhatsApp / Matrix e.g. Integrated with ChatGPT(GPT Astra), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, Multica

- Language: Python
- Stars: 26,084
- Forks: 2,432
- Stars in 1週間: 3,197
- Category: AIチャットボットプラットフォーム
- Keywords: `AIエージェント` `チャットボット` `マルチプラットフォーム` `ワークフロー自動化` `オープンソース` `ナレッジベース`
- Summary source: README

#### README要約

- Slack、Discord、Telegram、WeChat、QQ、LarkなどのチャットアプリにAIアシスタントを組み込み、コミュニティ管理、定型業務の自動化、顧客からの質問への回答を行うオープンソースのプラットフォームです。
- OpenAI、Claude、Gemini、DeepSeekなどの主要なクラウドモデルやOllama経由のローカルモデルに対応し、Dify、Coze、n8n、Langflowなどの既存アプリやMCP経由の外部ツールとも連携できます。
- コミュニティ運営者、社内ドキュメント検索や議論要約を行いたいチーム、WeComやWeChat公式アカウントで顧客対応を自動化したい企業などを対象としています。
- LangBot Cloud、デスクトップアプリ（macOS/Windows）、ワンラインセルフホスティング、Docker Composeなど複数の導入方法があり、Apache 2.0ライセンスで商用利用も可能です。

---

### 3. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

> The agent that grows with you

- Language: Python
- Stars: 274,581
- Forks: 62,730
- Stars in 1週間: 3,924
- Category: AIエージェント
- Keywords: `自己改善` `マルチプラットフォーム` `スキル学習` `オープンソース` `MITライセンス` `Python`
- Summary source: README

#### README要約

- Nous Researchが開発した自己改善型AIエージェントで、経験からスキルを作成し、セッションをまたいでユーザー理解を深める学習ループを内蔵している。
- TelegramやDiscordなど複数のメッセージングプラットフォームとCLIからアクセス可能で、スキルの自動改善、FTS5による過去会話検索、サブエージェントの並列実行、cronスケジューラーなどを備える。
- ローカルマシンからVPS、GPUクラスタ、サーバーレス環境まで幅広いインフラで動作し、研究用途から日常的な自動化まで対応する開発者・パワーユーザー向けツール。
- curlやPowerShellのワンライナーでインストール可能だが、Windowsではuv.exeが誤検知される場合があるため、フォルダ単位でのホワイトリスト登録が推奨される。

---

### 4. [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos)

> Kronos: A Foundation Model for the Language of Financial Markets

- Language: Python
- Stars: 50,297
- Forks: 8,259
- Stars in 1週間: 1,406
- Category: 金融時系列予測モデル
- Keywords: `基盤モデル` `K線予測` `金融時系列` `Transformer` `ファインチューニング` `オープンソース`
- Summary source: README

#### README要約

- Kronosは金融市場のK線（ローソク足）データに特化した、世界45以上の取引所のデータで学習された初のオープンソース基盤モデルです。
- 専用トークナイザーがOHLCVデータを階層的な離散トークンに量子化し、自己回帰Transformerがそれを学習する2段階フレームワークを採用しています。
- KronosPredictorクラスを通じて価格予測やバッチ処理が可能で、ファインチューニング用スクリプトも提供されており、量的分析や独自データへの適応を目指すユーザー向けです。
- Python 3.10以上でpipにより依存関係をインストールして利用します。モデルはHugging Face Hubで公開されており、MITライセンスですが、Kronos-largeのみ非公開です。

---

### 5. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)

> Skills for the Gemini API, SDK and model/agent interactions

- Language: Python
- Stars: 7,075
- Forks: 715
- Stars in 1週間: 1,173
- Category: AI開発支援ツール
- Keywords: `Gemini API` `スキル` `LLM` `エージェント` `SDK` `開発支援`
- Summary source: README

#### README要約

- Gemini API、SDK、モデル/エージェント連携のためのスキルライブラリです。
- LLMの知識ギャップを補うため、API開発、CLI操作、RAG、リアルタイム音声/映像、動画生成などのスキルを提供します。
- Gemini APIでアプリを構築する開発者や、AIコーディングアシスタントを利用するユーザーが対象です。
- Vercel skills CLI、Context7、Antigravity、Claude Code、Cursor、OpenAI Codexなどでインストール可能です。

---

### 6. [commaai/openpilot](https://github.com/commaai/openpilot)

> openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.

- Language: Python
- Stars: 66,193
- Forks: 11,638
- Stars in 1週間: 1,372
- Category: 自動運転・運転支援システム
- Keywords: `openpilot` `運転支援` `comma four` `ISO26262` `オープンソース` `MITライセンス`
- Summary source: README

#### README要約

- openpilotはロボティクス向けオペレーティングシステムで、現在は325以上の対応車種の運転支援システムをアップグレードする。
- 専用デバイスcomma fourとカーハーネスを車に接続して動作し、ISO26262ガイドラインに基づく安全モデルとソフトウェア/ハードウェア両面の継続的テストを備える。
- 対応車種を持つドライバーや、GitHubでのプルリクエスト・Issue・Discordコミュニティを通じて開発に参加する貢献者を対象とする。
- 利用には対応デバイス・対応車種・カーハーネスが必要で、研究目的のアルファ品質ソフトウェアであり、デフォルトで走行データがアップロードされる点に注意が必要。

---

### 7. [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills)

> Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.

- Language: Python
- Stars: 1,780
- Forks: 482
- Stars in 1週間: 322
- Category: AI開発ツール
- Keywords: `Salesforce` `Agentforce` `エージェントスキル` `プラグイン` `Lightning` `AI開発支援`
- Summary source: README

#### README要約

- Salesforce公式のエージェントスキル・プラグイン・サンプルアプリ集で、Salesforceアプリ開発を支援するライブラリです。
- Agentforce、Lightning、Flow、Apex、SOQL、LWCなどのスキルを提供し、プラグインはスキルにエージェント、フック、コマンド、MCPサーバーを統合します。
- Agentforce Vibesに最適化されていますが、Claude Code、Codex、Cursorなどスキル対応のあらゆるAIツールで利用可能です。
- npx skills add forcedotcom/sf-skillsで導入できますが、頻繁な変更が予告されており、GA APIのような安定性保証はありません。

---

### 8. [future-agi/future-agi](https://github.com/future-agi/future-agi)

> Open-source, end-to-end platform for evaluating, observing, and improving LLM and AI agent applications. Tracing · Evals · Simulations · Datasets · Gateway · Guardrails. Self-hostable. Apache 2.0.

- Language: Python
- Stars: 3,391
- Forks: 767
- Stars in 1週間: 677
- Category: LLM評価・オブザーバビリティ基盤
- Keywords: `LLM評価` `AIエージェント` `トレーシング` `シミュレーション` `ガードレール` `セルフホスト`
- Summary source: README

#### README要約

- LLMおよびAIエージェントアプリケーションを評価・観察・改善するためのオープンソースのエンドツーエンドプラットフォーム。
- トレース、評価、シミュレーション、改善、保護のループを通じてエージェントを継続的に改善する仕組みを提供する。
- AIエージェントやLLMアプリを開発・運用する開発者やチームが、品質管理やテスト、本番保護に利用できる。
- Dockerでセルフホスト可能（Apache 2.0）。無料のクラウド版もあり、Python/TypeScriptなどのSDKで導入できる。

---

### 9. [openai/skills](https://github.com/openai/skills)

> Skills Catalog for Codex

- Language: Python
- Stars: 30,508
- Forks: 2,192
- Stars in 1週間: 1,046
- Category: AIエージェントスキルカタログ
- Keywords: `Codex` `Agent Skills` `非推奨` `OpenAI Plugins` `スキルインストーラー` `AIエージェント`
- Summary source: README

#### README要約

- このリポジトリは非推奨となり、現在はOpenAI Pluginsリポジトリの利用が推奨されている。
- AIエージェントが特定のタスクを実行するための指示、スクリプト、リソースをまとめたAgent Skillsをカタログ化している。
- Codexユーザーが繰り返し可能な方法で特定のタスクを完了するためのスキルを利用・配布することを目的としている。
- システムスキルは自動インストールされ、キュレーション済みや実験的スキルは$skill-installerでインストール後、Codexの再起動が必要。

---

### 10. [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)

> HexStrike AI MCP Agents is an advanced MCP server that lets AI agents (Claude, GPT, Copilot, etc.) autonomously run 150+ cybersecurity tools for automated pentesting, vulnerability discovery, bug bounty automation, and security research. Seamlessly bridge LLMs with real-world offensive security capabilities.

- Language: Python
- Stars: 15,719
- Forks: 3,262
- Stars in 1週間: 979
- Category: セキュリティ自動化MCPサーバー
- Keywords: `MCP` `ペネトレーションテスト` `AIエージェント` `脆弱性スキャン` `バグバウンティ` `Python`
- Summary source: README

#### README要約

- ClaudeやGPTなどのAIエージェントが150以上のサイバーセキュリティツールを自律実行できるMCPサーバー。
- FastMCPプロトコルでAIクライアントと接続し、意思決定エンジンがツール選定・パラメータ最適化・攻撃チェーン発見を行う。
- ペネトレーションテスト、脆弱性発見、バグバウンティ自動化、CTF、セキュリティ研究を行うユーザー向け。
- Python仮想環境で依存関係をインストールし、nmapやsqlmap等のツールを別途導入してhexstrike_server.pyを起動する。

---

### 11. [hindsightai/hindsight](https://github.com/hindsightai/hindsight)

> Hindsight: Agent Memory That Learns

- Language: Python
- Stars: 75,111
- Forks: 9,280
- Stars in 1週間: 5,110
- Category: AIエージェントメモリ
- Keywords: `エージェントメモリ` `長期記憶` `RAG` `LLM` `Python` `オープンソース`
- Summary source: README

#### README要約

- Hindsightは、時間とともに学習するスマートなエージェントを構築するためのオープンソースのエージェントメモリシステムです。
- RAGやナレッジグラフの欠点を解消し、LongMemEvalベンチマークで最高水準の性能を達成したと報告されています。
- LLM Wrapperによる2行のコード追加や、Python/Node.js/Go向けクライアントを通じて、既存のAIエージェントに記憶機能を統合できます。
- Docker、pip、Kubernetesでのセルフホスト、またはマネージドのHindsight Cloudを利用して導入可能です。

---

### 12. [Wan-Video/Wan2.2](https://github.com/Wan-Video/Wan2.2)

> Wan: Open and Advanced Large-Scale Video Generative Models

- Language: Python
- Stars: 20,333
- Forks: 2,878
- Stars in 1週間: 687
- Category: 動画生成AIモデル
- Keywords: `動画生成` `MoE` `拡散モデル` `テキスト-to-動画` `画像-to-動画` `オープンソース`
- Summary source: README

#### README要約

- Wan2.2は、オープンソースの大規模動画生成モデル群であり、テキストや画像から高品質な動画を生成するための基盤モデルです。
- Mixture-of-Experts (MoE) アーキテクチャを動画拡散モデルに導入し、計算コストを維持しながらモデル容量を拡大しています。
- 映画レベルの美学データセットで学習しており、照明、構図、コントラスト、色調などを詳細に制御した映像スタイル生成が可能です。
- 5Bモデルは720P解像度・24fpsのテキスト-to-動画および画像-to-動画生成に対応し、4090などのコンシューマー向けGPUでも動作します。

---

### 13. [googlecolab/colab-mcp](https://github.com/googlecolab/colab-mcp)

> An MCP server for interacting with Google Colab

- Language: Python
- Stars: 1,987
- Forks: 326
- Stars in 1週間: 214
- Category: MCPサーバー
- Keywords: `MCP` `Google Colab` `Python` `AIエージェント` `uv` `ローカルクライアント`
- Summary source: README

#### README要約

- ローカルのAIエージェントとブラウザ上のGoogle Colabセッションを橋渡しするMCPサーバーです。
- MCPプロトコルを通じてローカルクライアントからColabセッションを操作できる仕組みを提供します。
- Gemini CLI、Claude Code、WindsurfなどのローカルMCPクライアントを使う開発者が対象です。
- uvのインストールが必要で、クライアントがnotifications/tools/list_changedをサポートしている必要があります。

---

### 14. [wshobson/agents](https://github.com/wshobson/agents)

> Plugins, agents, skills, and commands for Claude Code, Codex CLI, Cursor, OpenCode, Antigravity CLI, GitHub Copilot, and Pi, written once in Markdown and adapted to each tool by generators with validation and evals.

- Language: Python
- Stars: 43,958
- Forks: 4,644
- Stars in 1週間: 490
- Category: AIコーディングツール拡張
- Keywords: `プラグイン` `エージェント` `スキル` `マルチハーネス` `Claude Code` `自動生成`
- Summary source: README

#### README要約

- Claude Code、Codex CLI、Cursor、OpenCode、Antigravity CLI、GitHub Copilot、Pi向けのプラグイン・エージェント・スキル・コマンド集です。
- Markdownで一度記述したソースをアダプターが各ツール形式に変換し、CIで検証と評価を自動実行します。
- 94プラグイン、199エージェント、186スキル、103コマンドを収録し、Python/JavaScript開発、コードレビュー、テスト、セキュリティなどをカバーします。
- 各ツールのマーケットプレイスやmake installコマンドで導入でき、MITライセンスで提供されます。

---

### 15. [RinDig/icm-architect](https://github.com/RinDig/icm-architect)

> Agent skill: design any process, idea, or problem into an ICM workspace (folder structure as agent architecture), or restructure an existing folder into one

- Language: Python
- Stars: 13,611
- Forks: 1,128
- Stars in 1週間: 2,218
- Category: エージェントスキル
- Keywords: `ICM` `エージェントスキル` `フォルダ構造` `ワークスペース設計` `マークダウン` `マルチエージェント`
- Summary source: README

#### README要約

- 任意のプロセスやアイデア、問題をICMワークスペース（エージェントアーキテクチャとしてのフォルダ構造）に設計するエージェントスキル。
- オーケストレーションコードを構造に置き換え、番号付きフォルダで順序を、階層でコンテキスト範囲を、プレーンマークダウンで状態を管理する。
- Codex、Gemini CLI、Claude Code、Cursorなど、SKILL.mdを読み込むあらゆるエージェントで動作し、既存フォルダの再構築も可能。
- フォルダ名をicm-architectに保ち、各エージェントのスキルフォルダに配置するだけで導入でき、ベンダー非依存の設計となっている。

---

### 16. [NousResearch/hermes-agent-self-evolution](https://github.com/NousResearch/hermes-agent-self-evolution)

> ⚒ Evolutionary self-improvement for Hermes Agent — optimize skills, prompts, and code using DSPy + GEPA

- Language: Python
- Stars: 6,020
- Forks: 741
- Stars in 1週間: 125
- Category: LLMエージェント最適化
- Keywords: `DSPy` `GEPA` `プロンプト進化` `Hermes Agent` `自己改善` `スキル最適化`
- Summary source: README

#### README要約

- Hermes Agentのスキル・プロンプト・ツール記述・コードをDSPy+GEPAで自動進化させ、測定可能な改善版を生成する自己改善ツール。
- 実行トレースを読んで失敗原因を理解し、GEPAが候補バリアントを提案。サイズ制限・成長率・内容保持・テスト・統計的有意性の制約ゲートを通過した最良版のみ採用。
- Hermes Agentのスキル品質を向上させたい開発者・研究者向け。GPU不要でAPI呼び出しのみ、1回の最適化実行あたり約2〜10ドル。
- pip install -e ".[dev]"で導入し、EVAL_MODELとOPTIMIZER_MODELを指定して実行。改善版はoutput/に出力され人間レビューが必要で、自動コミットはされない。

---

### 17. [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills)

> 数字生命卡兹克开源的 AI Skills 合集 | agent-cast（多模型协作）、leader、storage-analyzer、aihot、neat-freak、hv-analysis、khazix-writer — Claude Code, Codex & 40+ agents

- Language: Python
- Stars: 24,264
- Forks: 2,508
- Stars in 1週間: 860
- Category: AIエージェントスキル集
- Keywords: `AIスキル` `Claude Code` `Codex` `マルチエージェント` `自動化` `生産性ツール`
- Summary source: README

#### README要約

- 数字生命カズクが公開している、Claude CodeやCodexなど40以上のエージェントに対応したAIスキル集。
- 複数モデル協調、目標定義、ストレージ分析、AIニュース取得、プロジェクト整理、調査レポート生成、文体執筆の7つのスキルを含む。
- AIエージェントを使う開発者や、調査・執筆・環境整理を自動化したいユーザー向け。
- Agent Skills標準に対応したツールで利用でき、ファイル操作やネット接続権限が必要な機能がある。

---
