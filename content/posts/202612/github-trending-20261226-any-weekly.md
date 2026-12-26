+++
title = 'GitHub Trending 1週間レポート (All) - 2026/12/26'
date = 2026-12-26T00:54:37.387Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'any']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月26日 0:54:37
- Language: Any
- Date range: 1週間
- 対象リポジトリ数: 14
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending?since=weekly)

## 今回のTrendingの傾向

> コーディングエージェント向けのスキル・連携ツールが台頭し、Rust製ネイティブアプリやセキュリティ自動化も強い注目を集めている

- Claude Code、Codex、Cursorなどのコーディングエージェントと連携するツールやスキル集が多数ランクインしており、エージェント中心の開発ワークフローへの関心の高さがうかがえる
- Rust製のネイティブアプリケーション（タスクマネージャー、AIノート、UIフレームワーク、エージェントハーネス）が4件入り、言語分布ではPythonと並ぶ存在感を示している
- 期間スター数ではRay-lea/Argusが11,506でトップ、次いでLeonxlnx/cineticの9,306、kalil0321/reverse-api-engineerの4,978と続く
- LLM脆弱性スキャナやペネトレーションテスト自動化など、AI関連のセキュリティツールも複数登場している
- ローカルファースト・セルフホスト型のプライバシー重視ツール（anarlog、immich）も一定の支持を得ている

### 主なテーマ

- **コーディングエージェント向けスキル・拡張ツール**: Claude Code、Codex、Cursorなどのエージェントに機能を追加するスキルやプラグインが複数ランクイン。Cineticはエージェント向けモーションデザインスキルとして9,306スターを獲得し、gemini-skillsはGemini APIの知識をエージェントに提供、claude-code-best-practiceはClaude Codeの機能別ベストプラクティス集、transitions.devはエージェントスキル経由で導入できるCSSトランジション集として注目されている。（`Leonxlnx/cinetic`、`google-gemini/gemini-skills`、`shanraisshan/claude-code-best-practice`、`Jakubantalik/transitions.dev`）
- **Rust製ネイティブアプリケーション**: Rustで構築されたネイティブアプリが4件ランクイン。ArgusはGPUI Kit製のWindowsタスクマネージャーで期間最多の11,506スター、anarlogはRust/GPUI製のローカルファーストAIノート、runeはネイティブGPUレンダリングのUIフレームワーク、jcodeは低メモリでマルチエージェントを並列実行するエージェントハーネスであり、いずれもパフォーマンスとモダンなUIを売りにしている。（`Ray-lea/Argus`、`fastrepl/anarlog`、`anomalyco/rune`、`1jehuang/jcode`）
- **AIセキュリティ・脆弱性検査**: AI時代のセキュリティツールが2件登場。NVIDIAのgarakは190以上のプローブでLLMのハルシネーションやプロンプトインジェクションを検査するレッドチーミングツール、hexstrike-aiはAIエージェントが150以上のサイバーセキュリティツールを自律実行できるMCPサーバーであり、攻撃・防御両面の自動化への関心が示されている。（`NVIDIA/garak`、`0x4m4/hexstrike-ai`）
- **エージェント駆動の自動化・生成ツール**: AIエージェントやAIモデルを活用して既存作業を自動化するツール群。reverse-api-engineerはWebサイトの通信を解析して型付きAPIクライアントを自動生成し4,978スター、Vibe-Tradingはバックテストやペーパートレーディングを備えたパーソナルトレーディングエージェントで、いずれもMCPやエージェント連携を前提とした設計になっている。（`kalil0321/reverse-api-engineer`、`HKUDS/Vibe-Trading`）
- **ローカルファースト・セルフホスト基盤**: データを自分の環境で管理するプライバシー重視のツールが支持を集めている。anarlogはボット不要・ローカルSQLite保存のAI会議ノート、immichはセルフホスト型の写真・動画管理ソリューション、deepseek-ai/3FSはAI学習・推論ワークロード向けの高性能分散ファイルシステムで、インフラ層でも自前運用のニーズがうかがえる。（`fastrepl/anarlog`、`immich-app/immich`、`deepseek-ai/3FS`）

### 補足的な観察

- 言語分布はPythonが6件で最多、Rustが4件、TypeScriptが2件、HTMLが2件、C++が1件で、PythonはAI・セキュリティ系、Rustはネイティブアプリ系に分かれる傾向がある
- 期間スター数の上位3件（Argus 11,506、cinetic 9,306、reverse-api-engineer 4,978）はいずれもエージェント連携またはモダンなネイティブツールであり、特定テーマへの注目の集中が見られる
- MCP（Model Context Protocol）への言及がhexstrike-ai、Vibe-Trading、Argus、claude-code-best-practiceなど複数リポジトリに見られ、エージェント連携の標準として定着しつつある様子がうかがえる
- HTML言語分類の2件（claude-code-best-practice、transitions.dev）はいずれもドキュメント・ライブラリ型のコンテンツであり、コード以外のナレッジ共有リポジトリもトレンド入りしている

### 言語分布

| Language | Repositories |
|---|---:|
| Python | 5 |
| Rust | 4 |
| HTML | 2 |
| TypeScript | 2 |
| C++ | 1 |

## Repository一覧

### 1. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

> Cinematic launch films and motion design from code, directed by your coding agent.

- Language: TypeScript
- Stars: 12,931
- Forks: 802
- Stars in 1週間: 9,306
- Category: モーションデザインツール
- Keywords: `モーションデザイン` `コーディングエージェント` `映像制作` `TypeScript` `アニメーション` `自動生成`
- Summary source: README

#### README要約

- Cineticはコーディングエージェント向けのモーションデザインスキルで、ローンチ映像や機能デモ、プロダクト解説などの映像をコードから制作できる。
- エージェントにブリーフを渡すと、Cinetic Studioが脚本作成、アートワークのアニメーション化、音楽に合わせたカット編集、エクスポート検証を支援し、映像と編集可能なコードの両方を生成する。
- ローンチ映像、機能デモ、プロダクトアップデート、説明映像を作りたい開発者やチームが対象で、Codex CLIやClaude Codeのプラグインとしても利用可能。
- npx skills addコマンドまたはスキルフォルダのコピーで導入でき、ローカルレンダリングにはPython 3.10以上とFFmpeg（libx264、ffprobe）が必要。ライセンスはMIT。

---

### 2. [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)

> A high-performance distributed file system designed to address the challenges of AI training and inference workloads.

- Language: C++
- Stars: 12,808
- Forks: 1,343
- Stars in 1週間: 2,137
- Category: 分散ファイルシステム
- Keywords: `分散ファイルシステム` `AIワークロード` `高性能I/O` `KVCache` `RDMA` `C++`
- Summary source: README

#### README要約

- AIトレーニングと推論ワークロード向けに設計された高性能分散ファイルシステムです。
- 最新のSSDとRDMAネットワークを活用し、強い一貫性を持つCRAQやFUSE/USRBIOなどの高性能I/Oインターフェースを提供します。
- 大規模なAI学習のデータ準備、データローダー、チェックポイント作成、および推論時のKVCache利用を主な用途としています。
- ビルドには特定のCPU命令セット（SSE4.2/AVX2など）が必要で、Docker環境でのビルドが推奨されています。

---

### 3. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)

> Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and OpenCode.

- Language: Python
- Stars: 11,538
- Forks: 1,070
- Stars in 1週間: 4,978
- Category: API開発ツール
- Keywords: `リバースエンジニアリング` `API生成` `HAR` `ブラウザ自動化` `型付きクライアント` `AIエージェント`
- Summary source: README

#### README要約

- Webサイトをブラウズしてネットワーク通信を解析し、実際に使われているエンドポイントから型付きAPIクライアントを自動生成するツール。
- ブラウザ操作で通信をHARファイルに記録し、AIモデルがPython、TypeScript、Goなど複数言語のクライアントコードを生成する。
- Claude Code、Codex、Cursor、OpenCodeなどのコーディングエージェントと連携し、手動またはAIエージェント駆動でキャプチャを実行できる。
- Python 3.11以上が必要で、pipまたはuvでインストール。生成コードはローカル実行のため使用前にレビューが必要。

---

### 4. [fastrepl/anarlog](https://github.com/fastrepl/anarlog)

> Open-source, local-first AI notepad for private meetings. Bot-free, local SQLite, BYOK & native Rust/GPUI alternative to Granola.

- Language: Rust
- Stars: 14,460
- Forks: 1,065
- Stars in 1週間: 4,169
- Category: AI会議ノート
- Keywords: `ローカルファースト` `AIノート` `会議` `文字起こし` `SQLite` `Rust`
- Summary source: README

#### README要約

- anarlogは、会議の音声をデバイス上で直接キャプチャしてAIノートを作成する、オープンソースのローカルファーストなAIノートパッドです。
- ボットを会議に参加させず、デバイス上での文字起こし（Soniqo、Apple Speech、Whisper）やローカルSQLiteへのデータ保存、BYOK（Bring Your Own Key）によるAIプロバイダー選択が可能です。
- プライバシーを重視するユーザーや、Granolaのオープンソース代替を探しているユーザー、ローカルで会議記録を管理したいチームやエンタープライズ向けに設計されています。
- macOS 15以降、Windows 10/11（x64、ベータ）、Debian/Ubuntu、Arch Linuxなどでインストール可能で、MITライセンスのコミュニティ版と商用ライセンスのエンタープライズコンポーネントがあります。

---

### 5. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

> from vibe coding to agentic engineering - practice makes claude perfect

- Language: HTML
- Stars: 75,903
- Forks: 7,335
- Stars in 1週間: 2,788
- Category: AI開発ツール
- Keywords: `Claude Code` `ベストプラクティス` `AIエージェント` `開発ワークフロー` `Subagents` `Commands`
- Summary source: README

#### README要約

- Claude Codeのベストプラクティスを集約したリポジトリで、vibe codingからagentic engineeringへの移行を支援するガイド集。
- Subagents、Commands、Skills、Workflows、Hooks、MCP Servers、Plugins、Settings、Memoryなどの機能別にベストプラクティスと実装例を提供。
- Claude Codeを効果的に活用したい開発者や、AIエージェントのワークフローを最適化したいエンジニア向けのリファレンス。
- 各機能の公式ドキュメントへのリンクと実践的な設定例が含まれており、実際のプロジェクトに適用可能な形で整理されている。

---

### 6. [NVIDIA/garak](https://github.com/NVIDIA/garak)

> the LLM vulnerability scanner

- Language: Python
- Stars: 13,241
- Forks: 1,943
- Stars in 1週間: 2,675
- Category: LLMセキュリティスキャナ
- Keywords: `LLM脆弱性` `レッドチーミング` `プロンプトインジェクション` `ジェイルブレイク` `Python CLI` `プラグイン`
- Summary source: README

#### README要約

- LLMを用いたアプリケーションの脆弱性をスキャンするオープンソースのレッドチーミングツール。
- 190以上のプローブでハルシネーション、データ漏洩、プロンプトインジェクション、脱獄などを検査し、プラグイン（generator/probe/detector/buff/harness/evaluator）で構成される。
- ローカルモデル、各種API、フレームワーク、REST/WebSocketアプリを対象に、セキュリティ担当者や開発者がCLIから脆弱性評価を行う用途に向く。
- pipで導入可能でLinux/macOS/Windowsに対応。APIキーが必要な生成器があり、結果はJSONLレポートとログに記録される。

---

### 7. [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)

> "Vibe-Trading: Your Personal Trading Agent"

- Language: Python
- Stars: 43,731
- Forks: 6,865
- Stars in 1週間: 3,482
- Category: トレーディングエージェント
- Keywords: `アルゴリズムトレーディング` `バックテスト` `定量金融` `ペーパートレーディング` `Python` `MCP`
- Summary source: README

#### README要約

- Vibe-Tradingは、包括的なトレーディング機能をエージェントに提供するPython製のパーソナルトレーディングエージェントです。
- バックテスト、リサーチワークスペース、オプション分析、ペーパートレーディング、市場ニュース連携などの機能を備え、Web UIやCLI、API/MCP経由で利用できます。
- アルゴリズムトレーディングや定量金融に取り組むトレーダー、リサーチャー、開発者を対象とし、PyPIからpipでインストールして利用します。
- MITライセンスで提供されますが、ブローカー経由の実取引機能は実験的であり、投資助言ではなく自己責任での利用が求められます。

---

### 8. [Ray-lea/Argus](https://github.com/Ray-lea/Argus)

> 现代 Windows 任务管理器 · A modern task manager for Windows, built with Rust and GPUI Kit.

- Language: Rust
- Stars: 37,351
- Forks: 1,213
- Stars in 1週間: 11,506
- Category: システムユーティリティ
- Keywords: `タスクマネージャー` `Rust` `GPUI Kit` `Windows` `システム監視` `プロセス管理`
- Summary source: README

#### README要約

- RustとGPUI Kitで構築された、高速でモダンなWindows向けタスクマネージャー。
- プロセス管理、性能監視、履歴記録、ファイル占有確認、ポート管理などの機能を提供し、AIクライアントからのMCP経由での読み取り専用アクセスも可能。
- システムの動作状況を詳細に把握したいWindowsユーザーや、パフォーマンス問題の原因を特定したい開発者・パワーユーザー向け。
- Windows 10 22H2以降（x64/ARM64）とDirectX 11対応GPUが必要。GitHub Releasesまたは公式サイトからダウンロード可能で、AGPL-3.0-or-laterライセンスで提供される。

---

### 9. [immich-app/immich](https://github.com/immich-app/immich)

> High performance self-hosted photo and video management solution.

- Language: TypeScript
- Stars: 124,113
- Forks: 8,092
- Stars in 1週間: 2,295
- Category: 写真・動画管理
- Keywords: `セルフホスト` `写真管理` `動画管理` `バックアップ` `顔認識` `TypeScript`
- Summary source: README

#### README要約

- Immichは高性能なセルフホスト型の写真・動画管理ソリューションです。
- モバイルとWebでのアップロード、自動バックアップ、重複防止、メタデータ検索、顔認識などの機能を提供します。
- 自分のサーバーで写真や動画を管理したい個人やグループ向けで、複数ユーザー対応や共有アルバム機能もあります。
- AGPLv3ライセンスで提供され、インストールは公式ドキュメントに従い、3-2-1バックアップ戦略の実施が推奨されます。

---

### 10. [anomalyco/rune](https://github.com/anomalyco/rune)

> Rune: Native UI framework

- Language: Rust
- Stars: 14,680
- Forks: 678
- Stars in 1週間: 2,885
- Category: UIフレームワーク
- Keywords: `Rust` `ネイティブUI` `GPUレンダリング` `クロスプラットフォーム` `ヘッドレス` `エージェント連携`
- Summary source: README

#### README要約

- RuneはmacOS、Windows、Linux、iOS、Android、Web向けのネイティブGPUレンダリングRust UIフレームワークです。
- 独自のレンダラー、テキスト、レイアウト、スプリングを備え、ヘッドレスモードでPNGレンダリングや要素ツリーのダンプが可能です。
- コーディングエージェントとの連携を想定しており、スクリプト化された入力でUIを駆動し、動作を検証できます。
- プレリリース版のため、gitのdevブランチの特定リビジョンをピン留めして使用する必要があります。

---

### 11. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)

> Skills for the Gemini API, SDK and model/agent interactions

- Language: Python
- Stars: 8,210
- Forks: 809
- Stars in 1週間: 1,810
- Category: AI開発支援スキル集
- Keywords: `Gemini API` `エージェントスキル` `RAG` `Live API` `Python` `コーディングアシスタント`
- Summary source: README

#### README要約

- Gemini API、SDK、モデル/エージェント連携のためのスキルライブラリです。
- テキスト生成、チャット、ストリーミング、関数呼び出し、画像/音声/動画生成、RAG、リアルタイム双方向通信などの開発知識をエージェントに提供します。
- Gemini APIでアプリを構築する開発者や、AIコーディングアシスタントに最新のAPI知識を与えたいユーザー向けです。
- Vercel skills CLI、Context7、Antigravity、Claude Code、Cursor、OpenAI Codexなどからインストールでき、公式サポート製品ではない点に注意が必要です。

---

### 12. [1jehuang/jcode](https://github.com/1jehuang/jcode)

> High performance coding agent harness written in Rust, built for heavy multi-agent dev workflows

- Language: Rust
- Stars: 24,096
- Forks: 2,811
- Stars in 1週間: 1,435
- Category: コーディングエージェント
- Keywords: `Rust` `マルチエージェント` `並列実行` `Swarm` `自己開発` `低メモリ`
- Summary source: README

#### README要約

- Rust製の高性能コーディングエージェントハーネスで、1つの共有バックグラウンドプロセスで複数エージェントを並列実行する。
- Swarm機能により同一リポジトリ内の複数エージェントが連携し、ファイル変更通知やメッセージングで競合を自動解決する。
- 複数AIプロバイダーやOAuth認証に対応し、動画入力や自己開発モードで自身のソースコードを編集・ビルド・テストできる。
- macOS・Linuxはcurlスクリプト、WindowsはPowerShellでインストール可能で、追加セッションあたり約0.67MiBの低メモリ消費を実現している。

---

### 13. [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)

> HexStrike AI MCP Agents is an advanced MCP server that lets AI agents (Claude, GPT, Copilot, etc.) autonomously run 150+ cybersecurity tools for automated pentesting, vulnerability discovery, bug bounty automation, and security research. Seamlessly bridge LLMs with real-world offensive security capabilities.

- Language: Python
- Stars: 16,865
- Forks: 3,414
- Stars in 1週間: 1,690
- Category: セキュリティ自動化
- Keywords: `MCP` `ペネトレーションテスト` `AIエージェント` `脆弱性スキャン` `セキュリティツール` `自動化`
- Summary source: README

#### README要約

- HexStrike AIは、AIエージェントが150以上のサイバーセキュリティツールを自律的に実行できるようにするMCPサーバーです。
- 12以上の自律型AIエージェントとインテリジェントな意思決定エンジンを備え、ネットワーク、Webアプリ、クラウド、バイナリなどの多様なセキュリティテストを自動化します。
- ペネトレーションテスト、脆弱性発見、バグバウンティ自動化、セキュリティ研究を行うセキュリティ専門家やAI開発者を対象としています。
- Python環境と各種セキュリティツールのインストールが必要で、Claude DesktopやVS Code CopilotなどのMCP互換クライアントと連携して使用します。

---

### 14. [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev)

> UI motion agent, a library of 66+ crafted transitions, skills that fits your workflow.

- Language: HTML
- Stars: 8,048
- Forks: 374
- Stars in 1週間: 1,047
- Category: UIモーションライブラリ
- Keywords: `CSSトランジション` `UIモーション` `エージェントスキル` `CLI` `コピー可能スニペット` `AIコーディングツール`
- Summary source: README

#### README要約

- 再利用可能なCSSトランジションを集めたインタラクティブなライブラリで、各カードがコピー可能なCSSスニペットを提供する。
- 66種類のトランジション（51無料・15 Pro）を収録し、CLIやエージェントスキル経由でプロジェクトに直接導入できる。
- AIコーディングツール（Cursor、Claude Code、Codexなど）のユーザーや、UIに洗練されたモーションを追加したい開発者が対象。
- npx transitions-dev add で無料トランジションを導入可能。Proはブラウザ認証が必要。ライセンスは個人・商用利用可だがライブラリ自体の再配布は禁止。

---
