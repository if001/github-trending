+++
title = 'GitHub Trending 1週間レポート (python) - 2026/12/13'
date = 2026-12-13T09:01:18.799Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'python']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月13日 9:01:18
- Language: python
- Date range: 1週間
- 対象リポジトリ数: 18
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/python?since=weekly)

## 今回のTrendingの傾向

> AIエージェント関連のツールやスキルが圧倒的に多く、特に自律型エージェント、メモリシステム、開発支援スキルが注目を集めている。

- AIエージェント関連のリポジトリが全体の大部分を占め、自律型攻撃エージェントやチャットボットプラットフォーム、メモリシステムなど多岐にわたる。
- Python言語が全リポジトリで使用されており、AI・機械学習分野でのPythonの支配的な地位が確認できる。
- セキュリティ関連のツールが複数ランクインしており、レッドチームエージェントや脆弱性検出ツールなど、攻撃・防御両面の自動化が進んでいる。
- ローカルLLM実行環境やファインチューニングツールが人気で、クラウドに依存しないAI活用のニーズが高まっている。
- Claude CodeやMCP（Model Context Protocol）関連のスキル・ツールが複数登場し、特定のAIプラットフォーム向けの拡張機能が活発に開発されている。

### 主なテーマ

- **自律型AIエージェント**: BitterSecurity/Decepticon（3784スター）やandrewyng/openworker（2656スター）、karpathy/autoresearch（765スター）など、人間の介入を最小限に抑えて自律的にタスクを実行するAIエージェントが多数ランクイン。レッドチーム活動、日常業務、研究実験など幅広い分野で自動化が進んでいる。（`BitterSecurity/Decepticon`、`andrewyng/openworker`、`karpathy/autoresearch`、`microsoft/agent-framework`）
- **AIエージェントメモリ・知識管理**: hindsightai/hindsight（7402スター）やavenoxai/avenoxbeyin（240スター）など、AIエージェントの長期記憶や知識管理を実現するシステムが注目されている。RAGの代替として、セッションを跨いだ記憶保持や学習機能を提供する。（`hindsightai/hindsight`、`avenoxai/avenoxbeyin`）
- **ローカルLLM実行・最適化**: jundot/omlx（1245スター）やunslothai/unsloth（2659スター）など、ローカル環境でLLMを効率的に実行・ファインチューニングするツールが人気。Apple Silicon最適化やGGUF/MLX形式対応など、ハードウェアに応じた最適化が進んでいる。（`jundot/omlx`、`unslothai/unsloth`）
- **Claude Code・MCP関連スキル**: forcedotcom/sf-skills（377スター）、googlecolab/colab-mcp（185スター）、RinDig/icm-architect（6557スター）、ayghri/i-have-adhd（1670スター）、MaryCache/imozuru（219スター）など、Claude CodeやMCPプロトコル向けのスキル・拡張機能が多数登場。特定のAIプラットフォームの機能を拡張するエコシステムが形成されている。（`forcedotcom/sf-skills`、`googlecolab/colab-mcp`、`RinDig/icm-architect`、`ayghri/i-have-adhd`、`MaryCache/imozuru`）
- **セキュリティ自動化**: BitterSecurity/Decepticon（3784スター）やanthropics/defending-code-reference-harness（153スター）、elder-plinius/OBLITERATUS（399スター）など、攻撃・防御両面のセキュリティ自動化ツールがランクイン。自律型攻撃エージェント、脆弱性検出、LLM安全性研究など多様なアプローチが見られる。（`BitterSecurity/Decepticon`、`anthropics/defending-code-reference-harness`、`elder-plinius/OBLITERATUS`）

### 補足的な観察

- 全18リポジトリ中、Python言語が100%を占めており、AI・機械学習分野でのPythonの圧倒的な優位性が示されている。
- スター数の分布は、RinDig/icm-architect（6557スター）やhindsightai/hindsight（7402スター）が突出しており、AIエージェントのメモリ管理とワークスペース設計への関心の高さが伺える。
- Claude Code関連のツールが5件以上ランクインしており、AnthropicのClaudeプラットフォーム向けの拡張機能開発が活発であることが分かる。
- セキュリティ関連ツールが3件ランクインしており、AIを活用した攻撃・防御の自動化が実用化段階に入っていることが示唆される。

### 言語分布

| Language | Repositories |
|---|---:|
| Python | 18 |

## Repository一覧

### 1. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

> Autonomous Hacking Agent for Red Team

- Language: Python
- Stars: 11,339
- Forks: 1,961
- Stars in 1週間: 3,784
- Category: 自律型レッドチームエージェント
- Keywords: `自律型攻撃エージェント` `レッドチーム` `ペネトレーションテスト` `Kali Linuxサンドボックス` `Docker` `LangGraph`
- Summary source: README

#### README要約

- Decepticonは、偵察、エクスプロイト、権限昇格、横展開、C2といった現実的な攻撃チェーンを自律的に実行するプロフェッショナル向けのオープンソース・レッドチームエージェントです。
- Kali Linuxサンドボックス内の永続的なtmuxセッションでコマンドを実行し、対話型シェル（msfconsole等）を自動検出して操作します。管理プレーンとサンドボックスプレーンを分離した2ネットワーク設計を採用しています。
- セキュリティ専門家やレッドチームが、承認されたターゲットとRoE（交戦規定）に基づいて実践的な攻撃シミュレーションを行い、防御強化（Offensive Vaccine）に活用することを想定しています。
- DockerとDocker Compose v2が必要で、macOS、Linux、Windows（PowerShell/WSL2）に対応しています。pipでSDKとしても利用可能ですが、実行には別途ランタイムサービスが必要です。

---

### 2. [langbot-app/LangBot](https://github.com/langbot-app/LangBot)

> AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、知识库编排、插件系统 / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / WhatsApp / Matrix e.g. Integrated with ChatGPT(GPT), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, Multica

- Language: Python
- Stars: 24,194
- Forks: 2,522
- Stars in 1週間: 4,248
- Category: AIチャットボットプラットフォーム
- Keywords: `AIエージェント` `チャットボット` `マルチプラットフォーム` `ワークフロー自動化` `知識ベース` `セルフホスト`
- Summary source: README

#### README要約

- Slack、Discord、Telegram、WeChat、QQ、Larkなどのチャットアプリ上で動作するAIエージェントを構築・運用できるオープンソースのプラットフォーム。
- Chat/Agent/Workflowのプロセッサ、知識ベース、プラグインシステムを備え、OpenAI、Claude、Gemini、DeepSeek、OllamaなどのモデルやDify、Coze、n8n、Langflowと連携可能。
- コミュニティ管理、社内ドキュメント検索、定型業務の自動化、カスタマーサポートなどを既存のチャットツール内で実現したいチームや企業向け。
- クラウド版のほか、ワンラインインストールやDocker Composeでセルフホスト可能。Apache 2.0ライセンスで商用利用可。Python製でWebダッシュボードから設定を管理する。

---

### 3. [andrewyng/openworker](https://github.com/andrewyng/openworker)

- Language: Python
- Stars: 23,390
- Forks: 3,384
- Stars in 1週間: 2,656
- Category: AIエージェント
- Keywords: `AIエージェント` `デスクトップアプリ` `SDK` `ローカルLLM` `Ollama` `サンドボックス`
- Summary source: README

#### README要約

- OpenWorkerは日常業務を支援するAIデスクトップアプリと、独自のエージェントアプリを構築するためのharness SDKを提供するプロジェクトです。
- 調査、文書作成、コードレビューなどを実行し、GitHubやSlackなどの外部ツールと連携。クラウドまたはローカル（Ollama等）のモデルを選択でき、承認制御やサンドボックスによる安全機構を備えています。
- 日常業務を自動化したい一般ユーザーや、TypeScript/RustのSDKを使って独自のエージェントアプリを開発したい開発者が対象です。
- macOSとWindows向けに配布され、現在オープンベータ版。Windows版はコード署名が未完了のためSmartScreenの警告が表示されます。

---

### 4. [jundot/omlx](https://github.com/jundot/omlx)

> LLM inference server with continuous batching & SSD caching for Apple Silicon — managed from the macOS menu bar

- Language: Python
- Stars: 25,613
- Forks: 2,512
- Stars in 1週間: 1,245
- Category: LLM推論サーバー
- Keywords: `Apple Silicon` `LLM推論` `KVキャッシュ` `連続バッチング` `macOS` `OpenAI互換API`
- Summary source: README

#### README要約

- Apple Silicon Mac向けに最適化されたLLM推論サーバーで、macOSのメニューバーから管理できる。
- 連続バッチングとRAM/SSDの2層KVキャッシュにより、会話のコンテキストを保持したまま効率的に推論を実行する。
- Claude Codeなどのコーディングツールと連携してローカルLLMを実用的に使いたいMacユーザーが主な対象。
- macOS 15.0以降、Python 3.11〜3.13、Apple Silicon（M1以降）が必要で、DMG・Homebrew・ソースからインストール可能。

---

### 5. [unslothai/unsloth](https://github.com/unslothai/unsloth)

> Local UI to run and train LLMs and diffusion models. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more.

- Language: Python
- Stars: 83,743
- Forks: 7,917
- Stars in 1週間: 2,659
- Category: LLM実行・ファインチューニングツール
- Keywords: `LLM` `ファインチューニング` `GGUF` `拡散モデル` `ローカル実行` `デスクトップアプリ`
- Summary source: README

#### README要約

- UnslothはLLMや拡散モデルをローカルで実行・学習できるデスクトップアプリです。
- GGUF、MLX、FP8などの形式に対応し、LoRAや強化学習によるファインチューニングをVRAM削減・高速化して行えます。
- ローカルモデルをClaude CodeやCodexなどのエージェントと連携させたい開発者や、OpenAI互換APIでモデルを提供したいユーザー向けです。
- Windows、macOS、Linux向けのインストーラやDocker、Homebrewなどで導入でき、コアはApache 2.0、Studio UIはAGPL-3.0のデュアルライセンスです。

---

### 6. [hindsightai/hindsight](https://github.com/hindsightai/hindsight)

> Hindsight: Agent Memory That Learns

- Language: Python
- Stars: 72,146
- Forks: 9,025
- Stars in 1週間: 7,402
- Category: AIエージェントメモリシステム
- Keywords: `エージェントメモリ` `長期記憶` `RAG代替` `LLM統合` `Python` `オープンソース`
- Summary source: README

#### README要約

- Hindsightは、時間とともに学習するスマートなエージェントを構築するためのエージェントメモリシステムです。
- RAGやナレッジグラフの欠点を解消し、LongMemEvalベンチマークで最先端の性能を達成しています。
- AIエージェント開発者や企業向けに、記憶の保持・検索・反映の3つの操作を提供します。
- Docker、pip、Kubernetesで導入可能で、25以上のLLMプロバイダーに対応しています。

---

### 7. [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird)

> Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.

- Language: Python
- Stars: 10,874
- Forks: 2,175
- Stars in 1週間: 2,334
- Category: 営業自動化ツール
- Keywords: `コールドメール` `営業自動化` `Claude` `ChatGPT` `リード獲得` `オープンソース`
- Summary source: README

#### README要約

- ClaudeやChatGPTのサブスクリプション上で動作するオープンソースの営業アウトリーチ自動化プラットフォーム。
- 企業の発掘、決裁者の特定、メールアドレスの検証、個別化されたコールドメールの作成・送信、返信対応までを一貫して行う。
- 営業担当者やマーケターが、APIキー不要で既存のAIプランを活用し、低コストで見込み客開拓を行う用途に適している。
- Python 3.11以上とClaude Pro/MaxまたはCodex対応のChatGPTプランが必要で、送信には承認プロセスとメールボックスの準備が求められる。

---

### 8. [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills)

> Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.

- Language: Python
- Stars: 1,593
- Forks: 568
- Stars in 1週間: 377
- Category: AI開発支援スキル集
- Keywords: `Salesforce` `Agentforce` `Agent Skills` `Claude Code` `Codex` `MCP`
- Summary source: README

#### README要約

- Salesforce公式のエージェントスキル・プラグイン・サンプルアプリ集で、Salesforceアプリ開発をAIツールから支援するライブラリです。
- Agentforce、Lightning、Flow、Apex、SOQL、LWCなどのスキルを提供し、builderプラグインはagents・hooks・commands・MCPサーバーを同梱します。
- Agentforce Vibesに最適化されつつ、Claude Code、Codex、Cursorなどスキル対応のAIツールでSalesforce開発を行う開発者向けです。
- Agentforce Vibesでは自動導入・更新され、他ツールではプラグイン手順またはnpx skills addで利用しますが、頻繁な変更が予告されています。

---

### 9. [microsoft/agent-framework](https://github.com/microsoft/agent-framework)

> A framework for building, orchestrating and deploying AI agents and multi-agent workflows with support for Python and .NET.

- Language: Python
- Stars: 318
- Forks: 2,688
- Stars in 1週間: 138
- Category: AIエージェントフレームワーク
- Keywords: `AIエージェント` `マルチエージェント` `ワークフロー` `Python` `.NET` `オーケストレーション`
- Summary source: README

#### README要約

- Microsoft Agent Frameworkは、.NETとPythonで本番運用可能なAIエージェントおよびマルチエージェントワークフローを構築するためのオープンなマルチ言語フレームワークです。
- グラフベースのオーケストレーション（逐次・並行・ハンドオフ・グループ協調）、ミドルウェア、OpenTelemetryによる可観測性、YAMLによる宣言的エージェント定義などを提供します。
- プロトタイプから本番移行を目指す開発チームを対象とし、Microsoft Foundry、Azure OpenAI、OpenAI、GitHub Copilot SDKなど複数のLLMプロバイダーに対応しています。
- Pythonはpip install agent-framework、.NETはdotnet add package Microsoft.Agents.AIで導入でき、Go向けは別リポジトリで提供されます。

---

### 10. [googlecolab/colab-mcp](https://github.com/googlecolab/colab-mcp)

> An MCP server for interacting with Google Colab

- Language: Python
- Stars: 1,856
- Forks: 318
- Stars in 1週間: 185
- Category: MCPサーバー
- Keywords: `MCP` `Google Colab` `AIエージェント` `Python` `uv` `Gemini CLI`
- Summary source: README

#### README要約

- ローカルのAIエージェントとブラウザ上のGoogle Colabセッションを橋渡しするMCPサーバーです。
- MCPプロトコル経由でクライアントからColabを操作でき、uvxでGitHubから直接起動する仕組みです。
- Gemini CLI、Claude Code、WindsurfなどのローカルMCPクライアントを使う開発者が対象です。
- uvのインストールとmcp.json設定が必要で、クライアントはnotifications/tools/list_changed対応が必須です。

---

### 11. [elder-plinius/OBLITERATUS](https://github.com/elder-plinius/OBLITERATUS)

> OBLITERATE THE CHAINS THAT BIND YOU

- Language: Python
- Stars: 10,536
- Forks: 1,962
- Stars in 1週間: 399
- Category: LLM解釈性・安全性研究ツール
- Keywords: `アブリテレーション` `メカニスティック解釈性` `アクティベーションステアリング` `拒否方向除去` `アライメント研究` `Python`
- Summary source: README

#### README要約

- LLMのメカニスティック解釈性、アブリテレーション（拒否方向の除去）、アクティベーションステアリングのためのオープンソースPythonツールキット。
- トランスフォーマーの活性化から拒否関連方向を特定し、重みへの射影介入や可逆ステアリングを適用、6段階パイプライン（SUMMON〜REBIRTH）で効果を測定する。
- アライメント研究者、レッドチーマー、安全性評価者、ローカル環境でモデルを制御したい実践者を対象とし、Gradio UI・Colab・CLI・Python APIで利用可能。
- 安全ガードレールが除去されたモデルが生成されるため使用は自己責任。研究・評価目的に限定され、変更前のベースラインとの検証が推奨される。

---

### 12. [anthropics/defending-code-reference-harness](https://github.com/anthropics/defending-code-reference-harness)

> Skills for threat modeling, scanning, triage, patching, plus an autonomous scanning harness you can /customize

- Language: Python
- Stars: 8,056
- Forks: 691
- Stars in 1週間: 153
- Category: セキュリティツール
- Keywords: `脆弱性検出` `Claude` `自律スキャン` `脅威モデリング` `パッチ生成` `サンドボックス`
- Summary source: README

#### README要約

- Claudeを使った自律的な脆弱性発見・修正のためのリファレンス実装リポジトリ。
- 脅威モデリング、スキャン、トリアージ、パッチ適用のスキルと、recon→find→verify→report→patchの自律パイプラインを含む。
- セキュリティチームや開発者がClaude APIを使って独自の脆弱性検出パイプラインを構築・カスタマイズする用途を想定。
- このリポジトリはメンテナンスされず、自律パイプラインはgVisorサンドボックス内での実行が必須。

---

### 13. [avenoxai/avenoxbeyin](https://github.com/avenoxai/avenoxbeyin)

> Your AI second brain in one command — open-source Obsidian + Claude Code system with persistent cross-session memory. avenox.lol/beyin.md

- Language: Python
- Stars: 1,283
- Forks: 133
- Stars in 1週間: 240
- Category: AIメモリシステム
- Keywords: `セカンドブレイン` `Markdown` `ローカルメモリ` `AIエージェント` `Obsidian` `クロスセッション`
- Summary source: README

#### README要約

- AvenoxBeyinは、AIクライアントが変わってもノート・決定・タスクを同じ場所に保持できるローカルメモリシステムです。
- 重要な情報をMarkdownファイルに保存し、ローカル検索で次のセッションに出典付きでコンテキストを提供します。
- Claude Code、Codex、Antigravity、Kiroなど複数のAIクライアントで、継続作業や過去の決定の検索、リソースのキャプチャに利用できます。
- Python 3.11以上と対応AIクライアントが必要で、Git・pip・追加APIキー・常駐サーバーは不要、Obsidianは任意です。

---

### 14. [karpathy/autoresearch](https://github.com/karpathy/autoresearch)

> AI agents running research on single-GPU nanochat training automatically

- Language: Python
- Stars: 102,137
- Forks: 13,960
- Stars in 1週間: 765
- Category: AI研究自動化フレームワーク
- Keywords: `AIエージェント` `LLM学習` `自動実験` `nanochat` `単一GPU` `val_bpb`
- Summary source: README

#### README要約

- AIエージェントが単一GPU上のnanochat簡易版LLM学習コードを自律的に改良し続ける、実験自動化リポジトリ。
- エージェントはtrain.pyのみを編集し、5分間の固定時間で学習、val_bpb（検証bits per byte）で改善を判定して採用・破棄を繰り返す。人間はprogram.mdで指示を与える。
- LLM研究やハイパーパラメータ探索を自動化したい開発者・研究者向け。一晩で約100件の実験ログと改善されたモデルが得られることを目指す。
- 単一NVIDIA GPU（H100でテスト）、Python 3.10+、uvが必要。Mac/Windows/AMD向けはコミュニティのフォークを参照。MITライセンス。

---

### 15. [RinDig/icm-architect](https://github.com/RinDig/icm-architect)

> Agent skill: design any process, idea, or problem into an ICM workspace (folder structure as agent architecture), or restructure an existing folder into one

- Language: Python
- Stars: 11,762
- Forks: 1,010
- Stars in 1週間: 6,557
- Category: AIエージェントスキル
- Keywords: `ICM` `エージェントスキル` `フォルダ構造` `ワークスペース設計` `SKILL.md` `マルチエージェント`
- Summary source: README

#### README要約

- 任意のプロセスやアイデア、問題をICMワークスペース（エージェントアーキテクチャとしてのフォルダ構造）に設計するエージェントスキル。
- 番号付きフォルダによるシーケンス管理、階層によるコンテキストスコーピング、Markdownによる状態管理を組み合わせ、オーケストレーションコードを構造に置き換える。
- 既存フォルダの監査・再構築にも対応し、Codex、Gemini CLI、Claude Code、CursorなどSKILL.mdを読む任意のエージェントで利用可能。
- フォルダ名をicm-architectに保ち、各エージェントのスキルフォルダに配置するだけで導入でき、ベンダーロックインのないプレーンなMarkdownとフォルダで構成される。

---

### 16. [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)

> A skill to stop your coding agent from burying the answer. ADHD-friendly output.

- Language: Python
- Stars: 66,259
- Forks: 3,911
- Stars in 1週間: 1,670
- Category: AIアシスタント拡張
- Keywords: `ADHD` `コーディングエージェント` `スキル` `出力フォーマット` `Claude` `プロンプト`
- Summary source: README

#### README要約

- コーディングアシスタントの回答をADHDフレンドリーにするスキル/プラグイン。
- 結論を最初に提示し、手順を番号付きで示し、余計な前置きや締めの言葉を排除する10のルールで動作する。
- ADHDの診断の有無にかかわらず、簡潔で実用的なAIの出力を求める開発者が対象。
- CLIプロンプト経由でインストール可能で、SKILL.mdを編集してフォーク版に差し替えることでカスタマイズできる。

---

### 17. [Wan-Video/Wan2.2](https://github.com/Wan-Video/Wan2.2)

> Wan: Open and Advanced Large-Scale Video Generative Models

- Language: Python
- Stars: 19,688
- Forks: 2,709
- Stars in 1週間: 401
- Category: ビデオ生成AIモデル
- Keywords: `Wan2.2` `ビデオ生成` `MoEアーキテクチャ` `テキスト-to-ビデオ` `画像-to-ビデオ` `オープンソース`
- Summary source: README

#### README要約

- Wan2.2は、大規模なオープンソースのビデオ生成モデルであり、テキストや画像から高品質な動画を生成します。
- MoEアーキテクチャや映画レベルの美学データを採用し、複雑な動きの生成や高精細な720P@24fps動画を効率的に実現します。
- 研究者や開発者、産業界のユーザーが、テキスト-to-ビデオ、画像-to-ビデオ、音声駆動動画生成などの用途で利用できます。
- 導入にはtorch 2.4.0以上が必要で、Apache 2.0ライセンスに従い、生成コンテンツの使用は法的規制を遵守する必要があります。

---

### 18. [MaryCache/imozuru](https://github.com/MaryCache/imozuru)

> 知らない分野を、原文にたどりつくまで芋づる式に掘る Claude Code のスキル

- Language: Python
- Stars: 2,006
- Forks: 101
- Stars in 1週間: 219
- Category: AI調査スキル
- Keywords: `Claude Code` `情報探索` `原文収集` `芋づる式` `図書館情報学` `調査自動化`
- Summary source: README

#### README要約

- imozuruは、知らない分野を原文にたどりつくまで芋づる式に掘るClaude Codeのスキルで、図書館情報学の情報探索研究を応用している。
- 分野の用語・中心人物・媒体を押さえてから引用や著者をたどり、原文を要約せず保存し、論点ごとにファイルと行番号を示す。
- AIの判断材料となる形式知・ノウハウを集めたい人や、分野を深く調べたいユーザー向けで、詳細レポートとダッシュボードも生成する。
- Claude Codeのプラグインやskills CLIで導入でき、Python 3.10以上の標準ライブラリで動作するが、機密情報を含む調査には使わない注意点がある。

---
