+++
title = 'GitHub Trending 1週間レポート (All) - 2026/12/05'
date = 2026-12-05T02:46:01.543Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'any']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月5日 2:46:01
- Language: Any
- Date range: 1週間
- 対象リポジトリ数: 14
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending?since=weekly)

## 今回のTrendingの傾向

> AIエージェント向けのスキル・プラグイン・ハーネスがランキングを席巻し、Claude CodeやCursorなどのコーディングエージェントを拡張・運用するエコシステムが急成長している。

- 14件中9件以上がAIエージェント関連プロジェクトで、特にClaude CodeやCursor、Codexなどのコーディングエージェント向けスキル・プラグインが多数を占める
- スター獲得数の上位はstablyai/orca（14,211）、elementalsouls/Claude-BugHunter（9,864）、obra/superpowers（6,175）で、いずれもエージェントの運用・拡張に関わるツール
- Agent SkillsやMCPといったオープン標準への準拠をうたうプロジェクトが複数登場し、エージェント拡張の標準化・流通基盤の形成が進んでいる
- 言語分布はPythonとTypeScriptが中心で、ツール本体はPython、エージェント基盤やIDE連携はTypeScriptという棲み分けが見られる
- AIエージェント以外では、Leanによる形式化数学（anthropics/formal-math）やNotion/Miro代替のAFFiNEなど、独立した技術領域のプロジェクトも散見される

### 主なテーマ

- **コーディングエージェント向けスキル・プラグイン**: Claude Code、Cursor、Codex、GitHub Copilotなどのコーディングエージェントに機能を追加するスキルやプラグインが大量にランクイン。elementalsouls/Claude-BugHunter（9,864スター）は85スキルと16スラッシュコマンドを提供し、cathrynlavery/diagram-design（4,880スター）は54種のダイアグラム生成、google-labs-code/stitch-skills（2,963スター）はAgent Skillsオープン標準準拠のスキル集、cursor/plugins（1,667スター）は公式プラグインマーケットプレイスを提供するなど、エージェント拡張のエコシステムが多様化している。（`elementalsouls/Claude-BugHunter`、`cathrynlavery/diagram-design`、`google-labs-code/stitch-skills`、`cursor/plugins`、`mvanhorn/last30days-skill`、`VoltAgent/awesome-design-md`）
- **エージェントの運用・オーケストレーション基盤**: 複数のAIエージェントを管理・並列実行するための基盤ツールが高い注目を集めている。stablyai/orca（14,211スター、期間内最多）はClaude CodeやCodexのサブスクリプションでボット群を実行できるエージェントIDEで、yc-software/qm（440スター）はチーム向けのマルチプレイヤーエージェントハーネス、obra/superpowers（6,175スター）はTDDやサブエージェント駆動開発を組み込んだ開発方法論フレームワークを提供する。（`stablyai/orca`、`yc-software/qm`、`obra/superpowers`）
- **ソフトウェアのエージェント対応化（Agent-Native化）**: 既存のソフトウェアやワークフローをAIエージェントから操作可能にする動きが見られる。HKUDS/CLI-Anything（4,236スター）はあらゆるソフトウェアにCLIハーネスとSKILL.mdを生成してAgent-Native化を目指し、zhouxiaoka/autoclip（4,676スター）はMCPサーバー経由でAIエージェントと連携する動画クリップ生成ツールを提供している。（`HKUDS/CLI-Anything`、`zhouxiaoka/autoclip`）
- **LLMの挙動調整・改造**: 言語モデル自体の振る舞いを変更するツールも登場している。p-e-w/heretic（2,050スター）はトレーニング不要で検閲除去や迎合性低減を行うPythonツールで、Optunaによる最適化とAbliteration手法を組み合わせて動作する。なおリポジトリはアーカイブ済みである。（`p-e-w/heretic`）
- **形式検証・数学の形式化**: AI企業による数学の機械検証プロジェクトが登場している。anthropics/formal-math（761スター）はAnthropicが公開するLean 4による形式化数学コレクションで、リーマンゼータ関数や計算量理論の定理を機械検証済み証明として提供し、CIでsorryの不在をチェックするなど品質管理も組み込まれている。（`anthropics/formal-math`）

### 補足的な観察

- 言語分布はPythonが5件、TypeScriptが5件で並び、Shell・Lean・HTMLが各1件、言語不明（null）が1件。Pythonはツール系、TypeScriptはエージェント基盤・IDE系に集中している
- スター獲得数の最大はstablyai/orcaの14,211で、最小はyc-software/qmの440と約32倍の差があり、同じエージェント運用テーマ内でも注目度に大きな開きがある
- Claude Codeへの言及がelementalsouls/Claude-BugHunter、mvanhorn/last30days-skill、cathrynlavery/diagram-design、obra/superpowers、stablyai/orca、google-labs-code/stitch-skillsなど多数のリポジトリに見られ、現時点でエージェント拡張の主要ターゲットになっている
- MCP（Model Context Protocol）への対応がzhouxiaoka/autoclip、google-labs-code/stitch-skills、cursor/pluginsなど複数プロジェクトで言及されており、エージェント連携の共通プロトコルとして定着しつつある

### 言語分布

| Language | Repositories |
|---|---:|
| Python | 5 |
| TypeScript | 5 |
| HTML | 1 |
| Lean | 1 |
| Shell | 1 |
| 不明 | 1 |

## Repository一覧

### 1. [anthropics/formal-math](https://github.com/anthropics/formal-math)

- Language: Lean
- Stars: 1,928
- Forks: 251
- Stars in 1週間: 761
- Category: 形式検証・数学ライブラリ
- Keywords: `Lean 4` `形式化数学` `機械検証` `Anthropic` `Palomar` `定理証明`
- Summary source: README

#### README要約

- Anthropicが公開するLean 4による機械検証済み数学形式化のコレクション。
- 各サブディレクトリは独立したLakeプロジェクトで、Palomar提出テンプレートに従い、リーマンゼータ関数や計算量理論などの定理を形式化している。
- 数学者や形式検証研究者が、検証済み証明の確認や再利用、新規プロジェクトの追加を行うことを想定している。
- ビルドは各プロジェクトディレクトリ内で行い、CIではsorryの不在とPalomarレジストリの受入チェックが検証される。

---

### 2. [p-e-w/heretic](https://github.com/p-e-w/heretic)

> Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more

- Language: Python
- Stars: 45,517
- Forks: 8,611
- Stars in 1週間: 2,050
- Category: LLM改造ツール
- Keywords: `言語モデル` `検閲除去` `Abliteration` `トレーニング不要` `Optuna` `Python`
- Summary source: README

#### README要約

- Hereticは、トレーニング不要で言語モデルの振る舞いを変更するPython製ツールで、検閲除去・スロップ抑制・迎合性低減などをゲーミングPC上で実行できる。
- 対照的なプロンプト例とスコアラーに基づく数学的手法で挙動を調整し、OptunaによるTPE最適化とARA/Abliterationの2種のモディファイアを組み合わせて動作する。
- LLMの内部知識がなくても利用可能で、独自スコアラープラグインで制御を拡張でき、処理後はモデルの保存・Hugging Faceへのアップロード・ベンチマーク実行が選択できる。
- Python 3.10+とPyTorch 2.6+が必要で、pipでheretic-llmをインストールして使用するが、v1.xの設定ファイルはv2.xと互換性がなく、リポジトリはアーカイブ済みである。

---

### 3. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)

> A Claude Code skill bundle for bug hunting and external red-team work - 85 skills, 16 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices.

- Language: Python
- Stars: 35,338
- Forks: 3,494
- Stars in 1週間: 9,864
- Category: セキュリティツール
- Keywords: `バグハンティング` `レッドチーム` `Claude Code` `脆弱性診断` `ペネトレーションテスト` `OSINT`
- Summary source: README

#### README要約

- Claude Code用のバグハンティング・外部レッドチーム作業向けスキルバンドルで、85個のスキルと16個のスラッシュコマンドを提供する。
- 681件の公開レポートパターンに基づく24の脆弱性クラス別検出手法、ペイロード、バイパステーブル、チェーンテンプレートを含む。
- バグバウンティハンター、Webアプリケーションペンテスター、外部レッドチーム担当者を対象とし、M365/Entra、Okta、vCenter、SSL-VPNなどのエンタープライズ攻撃マトリックスも網羅。
- Claude Codeプラグインとしてインストール可能で、HackerOne APIトークンはオプション。内部AD攻撃、C2フレームワーク、ポストエクスプロイトは意図的に対象外。

---

### 4. [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)

> AutoClip｜The open-source OpusClip alternative — local-first AI clipping & MCP server, zero subscriptions. 一个链接，一键出片。开源 AI 视频剪辑桌面工具，将播客、访谈、课程等长视频自动剪成短视频，生成字幕、封面和发布文案，适配抖音、小红书、TikTok、Reels 与 YouTube Shorts。

- Language: Python
- Stars: 22,109
- Forks: 3,072
- Stars in 1週間: 4,676
- Category: AI動画クリップ生成ツール
- Keywords: `AI動画編集` `ショートクリップ` `ローカルファースト` `OpusClip代替` `MCP` `字幕生成`
- Summary source: README

#### README要約

- 動画・リンク・ライブ配信アーカイブから投稿可能なショートクリップを自動生成する、オープンソースのOpusClip代替デスクトップツール。
- AIが見どころを検出し、話者追跡・リフレーム・字幕焼き込み・カバー/タイトル生成を行い、TikTok、Shorts、Reels、抖音、小紅書など向けに書き出す。
- ポッドキャスト・インタビュー・ゲーム配信の切り抜きを作りたいクリエイター向けで、OBS/Twitch等のリプレイ取り込みやMCP経由のAIエージェント連携にも対応。
- ローカルファースト設計で無料・MITライセンス。APIキー持ち込みかOllama/LM Studio+Whisper等で完全オフライン動作も可能。FastAPI/React/Tauri/FFmpeg製。

---

### 5. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

> The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.

- Language: Python
- Stars: 80,719
- Forks: 7,496
- Stars in 1週間: 4,550
- Category: AIエージェントスキル
- Keywords: `ソーシャル検索` `AIエージェント` `マルチソース` `リサーチ` `Claude Code` `トレンド調査`
- Summary source: README

#### README要約

- Reddit、X、YouTube、TikTok、HN、Polymarketなど15以上のソースを横断検索し、直近30日間の話題を調査するAIエージェントスキル。
- 各ソースを並列検索し、いいね数や閲覧数などの実際のエンゲージメントでスコアリングした上で、AIエージェントが1つのブリーフに統合する。
- 会議前の人物調査、営業前の企業リサーチ、旅行計画、開発前の問題調査など、最新の動向を素早く把握したいユーザー向け。
- Claude Codeではプラグインとして、その他50以上のAgent Skillsホストではnpxでインストール可能。RedditやHN等は設定不要で即利用でき、初回セットアップでXやYouTube等も有効化される。

---

### 6. [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)

> A collection of DESIGN.md files analysis by popular brand design systems. Drop one into your project and let coding agents generate a matching UI.

- Language: 不明
- Stars: 133,527
- Forks: 14,653
- Stars in 1週間: 3,289
- Category: デザインシステム
- Keywords: `DESIGN.md` `デザインシステム` `AIエージェント` `UI生成` `Markdown` `デザイントークン`
- Summary source: README

#### README要約

- 有名ブランドのデザインシステムを分析したDESIGN.mdファイルのコレクションで、AIコーディングエージェントに一貫したUIを生成させるためのリポジトリ。
- DESIGN.mdは配色・タイポグラフィ・コンポーネント・レイアウトなど9つのセクションで構成されたMarkdown形式のデザイン仕様書で、プレビューHTMLも付属する。
- AIエージェントやGoogle Stitchを使ってUIを生成する開発者・デザイナー向けで、プロジェクトルートにファイルを置くだけで利用できる。
- FigmaやJSONスキーマなどの特別なツールは不要で、MITライセンス。抽出されたデザイントークンは公開CSS値に基づくが、各サイトの視覚的アイデンティティの所有権は主張しない。

---

### 7. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

> Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

- Language: HTML
- Stars: 79,212
- Forks: 5,546
- Stars in 1週間: 4,880
- Category: AIエージェントスキル
- Keywords: `ダイアグラム生成` `HTML+SVG` `エージェントスキル` `ブランド対応` `54種類` `マルチプラットフォーム`
- Summary source: README

#### README要約

- Claude Code、Codex、GitHub Copilot、CursorなどのAIエージェント向けに、自完結型のHTML+SVGファイルとしてダイアグラムを生成するスキルです。
- 54種類のダイアグラムタイプをサポートし、ブランドのカラーやフォントを自動取得して一貫したデザインを適用します。
- draw.io、Mermaid、Excalidraw、PlantUMLからのインポートやPNG/SVGへのエクスポート機能を備え、自然言語での指示でダイアグラムを作成できます。
- npx skills addコマンドや各種プラグインマーケットプレイスからインストール可能で、公式ビルドはこのリポジトリからのみ提供されます。

---

### 8. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)

> "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/

- Language: Python
- Stars: 71,013
- Forks: 6,691
- Stars in 1週間: 4,236
- Category: AIエージェントツール
- Keywords: `AIエージェント` `CLI生成` `Agent-Native` `CLI-Hub` `SKILL.md` `Python`
- Summary source: README

#### README要約

- あらゆるソフトウェアをAIエージェントから操作可能にする「Agent-Native」化を目指すPython製プロジェクト。
- ソフトウェア向けのCLIハーネスとSKILL.mdを生成し、CLI-Hubでコミュニティ製CLIを検索・インストール・管理できる。
- Pi、OpenClaw、nanobot、Cursor、Claude Codeなどのエージェント利用者や、既存ソフトをエージェント対応させたい開発者向け。
- pip install cli-anything-hub後にcli-hub install <name>で導入可能。1回の/cli-anything実行では網羅できず/refineの反復が必要な場合がある。ライセンスはApache 2.0。

---

### 9. [obra/superpowers](https://github.com/obra/superpowers)

> An agentic skills framework & software development methodology that works.

- Language: Shell
- Stars: 332,869
- Forks: 29,830
- Stars in 1週間: 6,175
- Category: AI開発フレームワーク
- Keywords: `コーディングエージェント` `スキルフレームワーク` `TDD` `サブエージェント` `開発方法論` `プラグイン`
- Summary source: README

#### README要約

- コーディングエージェント向けのソフトウェア開発方法論で、組み合わせ可能なスキル群と初期指示で構成される。
- 要件の聞き出し・設計承認・実装計画・サブエージェント駆動開発・TDDなどのスキルが自動的に発動する。
- Claude Code、Codex、Cursor、Gemini CLIなど多数のコーディングエージェントを使う開発者が対象。
- 各エージェントごとにプラグインとして個別インストールが必要で、ライセンスはMIT、オプションのテレメトリは環境変数で無効化可能。

---

### 10. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

> A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor.

- Language: TypeScript
- Stars: 16,496
- Forks: 1,902
- Stars in 1週間: 2,963
- Category: AIエージェントスキル
- Keywords: `Google Stitch` `Agent Skills` `MCP` `デザイン生成` `プラグイン` `TypeScript`
- Summary source: README

#### README要約

- Google Stitch向けのエージェントスキル集で、Agent Skillsオープン標準に準拠したTypeScript製ライブラリ。
- 16個のスキルを3つのプラグイン（stitch-design、stitch-build、stitch-utilities）に分類し、デザイン生成・コード変換・ビルド自動化を提供。
- Antigravity、Claude Code、Codex、Cursor、GitHub Copilot、OpenCodeなどのコーディングエージェントで利用可能。
- Stitch MCPサーバーとAPIキーが必須で、npx skillsまたはnpx pluginsコマンドでインストール、スキル間に依存関係があるため注意が必要。

---

### 11. [stablyai/orca](https://github.com/stablyai/orca)

> Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

- Language: TypeScript
- Stars: 156,616
- Forks: 10,061
- Stars in 1週間: 14,211
- Category: AIエージェントIDE
- Keywords: `AIエージェント` `Claude Code` `Codex` `ボットオーケストレーション` `ワークツリー` `モバイル連携`
- Summary source: README

#### README要約

- Orcaは、自分のClaude CodeやCodexなどのサブスクリプションでAIエージェントのボット群を実行できるオープンソースのエージェントIDEです。
- Slack・Linear・GitHubからボットに依頼してテスト済みPRを作成させたり、チャットUIとCLI間で会話を移動したり、複数エージェントのオーケストレーションや並列ワークツリー管理が可能です。
- デスクトップ・モバイル・リモートランタイムに対応し、SSHホストやクラウドVM上でエージェントを動かし続けたい開発者やチーム向けです。
- macOS・Windows・Linux向けにダウンロードまたはHomebrew等でインストールでき、MITライセンスで提供されます。Homebrewでは必ずフルネーム stablyai/orca/orca を指定してください。

---

### 12. [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE)

> There can be more than Notion and Miro. AFFiNE(pronounced [ə‘fain]) is a next-gen knowledge base that brings planning, sorting and creating all together. Privacy first, open-source, customizable and ready to use.

- Language: TypeScript
- Stars: 82,403
- Forks: 6,225
- Stars in 1週間: 3,257
- Category: ナレッジベース・ワークスペース
- Keywords: `オープンソース` `ローカルファースト` `Notion代替` `Miro代替` `セルフホスト` `TypeScript`
- Summary source: README

#### README要約

- AFFiNEは、NotionやMiroの代替となるプライバシー重視・ローカルファーストのオープンソースのオールインワンワークスペースです。
- ドキュメント、ホワイトボード、データベースを統合したキャンバス上で、リッチテキストや付箋、Webページ、図形などを自由に配置できます。
- 知識管理、Wiki、プレゼンテーション、デジタル資産管理など、創造的な作業を行うユーザーに適しています。
- セルフホストが可能で、MITライセンスのCommunity Editionが無料で利用できます。Enterprise Editionは今後公開予定です。

---

### 13. [yc-software/qm](https://github.com/yc-software/qm)

> Multiplayer agent harness for teams

- Language: TypeScript
- Stars: 16,276
- Forks: 2,020
- Stars in 1週間: 440
- Category: チーム向けAIエージェント基盤
- Keywords: `マルチプレイヤーエージェント` `Slack連携` `セルフホスト` `サンドボックス` `セキュリティポスチャ` `TypeScript`
- Summary source: README

#### README要約

- チーム向けのマルチプレイヤーエージェントハーネスで、SlackとWeb上で動作し、自社クラウド・自社モデル・自社キーで運用できる。
- 各人・各ルームごとに独立したメモリ、ファイル、権限、cron、サンドボックスを持ち、常時稼働のエージェントがスケジュールやWebhookでバックグラウンド作業を継続する。
- チームでの共同利用を想定し、社内情報検索、内部アプリ構築、メール下書き作成、リポジトリ作業、プロジェクト追跡などの用途に対応する。
- 導入にはPostgresが必須で、DigitalOceanやRender等でのセルフホストかパッケージデプロイを選べ、セキュリティポスチャ（Strict/Auto/Dangerous）を組織単位で設定する。

---

### 14. [cursor/plugins](https://github.com/cursor/plugins)

> Cursor plugin specification and official plugins

- Language: TypeScript
- Stars: 21,676
- Forks: 2,635
- Stars in 1週間: 1,667
- Category: 開発ツール拡張
- Keywords: `Cursor` `プラグイン` `マーケットプレイス` `MCP` `エージェント` `TypeScript`
- Summary source: README

#### README要約

- Cursor公式のプラグイン集で、開発ツール・フレームワーク・SaaS製品向けの多数のプラグインを収録したマーケットプレイスリポジトリ。
- 各プラグインは独立したディレクトリに配置され、.cursor-plugin/plugin.jsonマニフェスト、スキル、ルール、MCPサーバー定義などで構成される。
- Cursorエディタの機能を拡張したい開発者や、GitHub・Google系サービス・Slack・Salesforceなど外部サービスと連携させたいユーザー向け。
- ルートのmarketplace.jsonが全プラグインを管理しており、ライセンスはMIT。各プラグインは個別にインストールして利用する。

---
