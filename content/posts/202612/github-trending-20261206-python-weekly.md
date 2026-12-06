+++
title = 'GitHub Trending 1週間レポート (python) - 2026/12/06'
date = 2026-12-06T02:07:59.678Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'python']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月6日 2:07:59
- Language: python
- Date range: 1週間
- 対象リポジトリ数: 16
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/python?since=weekly)

## 今回のTrendingの傾向

> AIエージェントのスキル・プラグイン化と、LLMを自在に改造・運用するツールがPython製を中心に急拡大している

- Claude Code等のコーディングエージェント向け「スキル」やプラグインが多数ランクインし、エージェントの機能拡張エコシステムが活発化している
- LLMの検閲除去・挙動改変（heretic）や、小型LLMを2時間で学習できるminimindなど、モデル自体を扱うツールへの関心が高い
- 無料トークンプロキシ（free-claude-code）やボット検知回避ブラウザ（CloakBrowser）など、AI利用のコスト削減・制約回避を図るツールが目立つ
- 全16件中15件がPython製で、言語分布がPythonに極端に偏っている
- 動画クリップ生成（autoclip）やダウンローダー（Ghost-Downloader-3、downtify）など実用的なメディア処理ツールも高いスターを獲得している

### 主なテーマ

- **AIエージェント用スキル・プラグイン**: Claude CodeやCodex等のエージェントに機能を追加するスキルが集中。last30days-skill（4425スター）は15以上のソースを横断検索、threejs-game-skillsはThree.jsゲーム開発、i-have-adhdは出力最適化、gemini-skillsはGemini API開発支援、CLI-Anything（3951スター）はあらゆるソフトウェアのAgent-Native化を実現し、Anthropic公式のプラグインディレクトリclaude-plugins-officialも登場している（`mvanhorn/last30days-skill`、`majidmanzarpour/threejs-game-skills`、`ayghri/i-have-adhd`、`google-gemini/gemini-skills`、`HKUDS/CLI-Anything`、`anthropics/claude-plugins-official`）
- **LLMの改変・学習・低コスト利用**: heretic（2158スター）はトレーニング不要でLLMの検閲除去や挙動改変を行い、minimind（3262スター）は64Mの小型LLMを2時間でゼロから学習可能。free-claude-code（3397スター）は61プロバイダーの無料トークンを集約するプロキシで、LLMを自在に改造し安く使いたい需要がうかがえる（`p-e-w/heretic`、`jingyaogong/minimind`、`Alishahryar1/free-claude-code`）
- **メディア取得・加工ツール**: autoclip（4478スター、期間内最多）は長尺動画からショートクリップを自動生成するOpusClip代替、Ghost-Downloader-3（4566スター、全体最多）はマルチプロトコル対応のダウンロードマネージャー、downtifyはSpotify等からの音楽ダウンロード、manimは数学アニメーション生成と、コンテンツの取得・加工系ツールが高い支持を集めている（`zhouxiaoka/autoclip`、`XiaoYouChR/Ghost-Downloader-3`、`henriquesebastiao/downtify`、`ManimCommunity/manim`）
- **自動化・制約回避のインフラ**: CloakBrowser（2409スター）はソースレベルでフィンガープリントを改変しボット検知を回避するステルスChromium、opensre（1976スター）はCI/CD障害を調査・修正するLLMエージェント、httpxは次世代HTTPクライアントと、自動化の足回りや検知回避といったインフラ層のツールも存在感を示している（`CloakHQ/CloakBrowser`、`Tracer-Cloud/opensre`、`encode/httpx`）

### 補足的な観察

- 期間内スター数の上位はGhost-Downloader-3（4566）、autoclip（4478）、last30days-skill（4425）で、実用ツールとエージェントスキルが混在している
- 16件中15件がPython製で、AIエージェント関連プロジェクトの実装言語としてPythonが事実上の標準になっている
- Claude Codeを対象または言及するリポジトリがlast30days-skill、i-have-adhd、claude-plugins-official、free-claude-code、CLI-Anythingなど複数あり、Claude Codeエコシステムへの注目度が特に高い
- 中国語併記のリポジトリ（autoclip、Ghost-Downloader-3、minimind）が複数上位に入り、中国語圏発のプロジェクトの存在感が大きい

### 言語分布

| Language | Repositories |
|---|---:|
| Python | 16 |

## Repository一覧

### 1. [p-e-w/heretic](https://github.com/p-e-w/heretic)

> Training-free language model modification: Remove censorship, suppress slop, reduce sycophancy, and more

- Language: Python
- Stars: 45,725
- Forks: 8,755
- Stars in 1週間: 2,158
- Category: 言語モデル改変ツール
- Keywords: `LLM改変` `検閲除去` `トレーニング不要` `スコアラープラグイン` `Python` `PyTorch`
- Summary source: README

#### README要約

- Hereticは、トレーニング不要で言語モデルを改変するPythonツールで、検閲除去、スロップ抑制、迎合性低減などを実現します。
- 数学的手法とスコアラープラグインを用いてモデルの挙動を制御し、デフォルトで検閲除去を実行、設定ファイルで挙動をカスタマイズ可能です。
- LLMを実行できるハードウェアを持つユーザー向けで、ゲーミングPCでも動作し、処理後はモデルの保存、Hugging Faceへのアップロード、テストが可能です。
- Python 3.10+とPyTorch 2.6+が必要で、pipでインストール可能。設定ファイルのバージョン互換性に注意が必要です。

---

### 2. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

> The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.

- Language: Python
- Stars: 81,081
- Forks: 7,531
- Stars in 1週間: 4,425
- Category: AIエージェントスキル
- Keywords: `ソーシャル検索` `マルチソース` `エンゲージメントスコアリング` `Claude Code` `リサーチ自動化` `30日間トレンド`
- Summary source: README

#### README要約

- Reddit、X、YouTube、TikTok、HN、Polymarketなど15以上のソースを横断検索し、直近30日間の話題を調査するAIエージェントスキル。
- 各プラットフォームの投稿を並列で取得し、いいね数や閲覧数などのエンゲージメント指標でスコアリングした上で、AIエージェントが1つのブリーフに統合する。
- 営業前の企業調査、会議前の人物リサーチ、旅行計画、開発前の課題調査など、最新の生の声を素早く把握したいユーザー向け。
- Claude Codeではプラグインとして、その他50以上のAgent Skillsホストではnpxでインストール可能。Reddit・HN等は無設定で動作し、X・YouTube等は初回セットアップで有効化される。

---

### 3. [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)

> AutoClip｜The open-source OpusClip alternative — local-first AI clipping & MCP server, zero subscriptions. 一个链接，一键出片。开源 AI 视频剪辑桌面工具，将播客、访谈、课程等长视频自动剪成短视频，生成字幕、封面和发布文案，适配抖音、小红书、TikTok、Reels 与 YouTube Shorts。

- Language: Python
- Stars: 22,365
- Forks: 3,109
- Stars in 1週間: 4,478
- Category: AI動画クリップ生成ツール
- Keywords: `AI動画編集` `ショートクリップ` `ローカルファースト` `OpusClip代替` `MCPサーバー` `自動字幕`
- Summary source: README

#### README要約

- 動画・リンク・ライブ配信アーカイブから投稿可能なショートクリップを自動生成する、オープンソースのOpusClip代替ツール。
- AIが見どころを抽出し、話者追跡・字幕焼き込み・カバー生成を行い、TikTokやShorts、抖音など各プラットフォーム向けに書き出す。
- ポッドキャスト・インタビュー・ゲーム配信などの長尺動画を短尺化したいクリエイター向けで、MCP経由でAIエージェントからも利用可能。
- ローカルファースト設計でサブスク不要。APIキー持ち込みかOllama/Whisper等で完全オフライン動作も可能。MITライセンス。

---

### 4. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)

> "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/

- Language: Python
- Stars: 71,290
- Forks: 6,725
- Stars in 1週間: 3,951
- Category: AIエージェントツール
- Keywords: `AIエージェント` `CLI生成` `Agent-Native` `CLI-Hub` `自動化` `Python`
- Summary source: README

#### README要約

- あらゆるソフトウェアをAIエージェントから操作可能にする「Agent-Native化」のためのCLIハーネス生成ツール・方法論です。
- コードベースを持つソフトウェアに対してCLIとSKILL.mdを生成し、Claude CodeやCursorなどのエージェントから利用可能にします。
- CLI-Hubでコミュニティ製CLIをpip経由で閲覧・インストール・管理でき、CAD、3D、GIS、動画編集など18種のデモを提供します。
- pip install cli-anything-hubで導入可能ですが、1回の生成では網羅できず/refineによる反復改善が必要な場合があります。

---

### 5. [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3)

> The only downloader you need. 下载器的集大成者。

- Language: Python
- Stars: 24,846
- Forks: 1,797
- Stars in 1週間: 4,566
- Category: ダウンロードマネージャー
- Keywords: `マルチプロトコル` `動画ダウンロード` `ブラウザ拡張` `クロスプラットフォーム` `aria2互換API` `Python`
- Summary source: README

#### README要約

- HTTP、Magnet/BT、FTP、M3U8、MPEG-DASH、eD2kなど多様なプロトコルに対応したオールインワンのダウンロードマネージャー。
- スマートチャンク分割や帯域自動検出、ブラウザTLSフィンガープリントによるボット対策回避、ブラウザ拡張連携やaria2互換RPC APIを備える。
- YouTubeやBilibiliの動画・字幕・プレイリスト取得、GitHub/HuggingFaceのミラー加速を求める一般ユーザーからクリエイターまで幅広く利用できる。
- Windows 10以降、macOS 13以降、Linux（glibc 2.35以降）、Android 9以降に対応し、Qt 6.6以降はAVX非対応CPUでは動作しない点に注意。

---

### 6. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)

> Skills for the Gemini API, SDK and model/agent interactions

- Language: Python
- Stars: 5,098
- Forks: 557
- Stars in 1週間: 294
- Category: AI開発支援ツール
- Keywords: `Gemini API` `スキル` `エージェント` `SDK` `コード生成` `開発支援`
- Summary source: README

#### README要約

- Gemini API、SDK、モデル/エージェント連携のためのスキルライブラリです。
- エージェントに関連コンテキストを追加する軽量な手法であるスキルを提供し、Gemini API開発、CLI、Live API、動画生成などのスキルを含みます。
- Gemini APIでアプリを構築する開発者やAIコーディングアシスタント利用者が対象で、APIコード生成のベストプラクティス向上に役立ちます。
- Vercel skills CLI、Context7、Antigravity、Claude Code、Cursor、OpenAI Codexなどからインストール可能ですが、Google公式サポート製品ではありません。

---

### 7. [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)

> A skill to stop your coding agent from burying the answer. ADHD-friendly output.

- Language: Python
- Stars: 64,681
- Forks: 3,804
- Stars in 1週間: 1,788
- Category: AIエージェント用スキル
- Keywords: `ADHDフレンドリー` `コーディングエージェント` `Claudeプラグイン` `出力最適化` `SKILL.md` `MITライセンス`
- Summary source: README

#### README要約

- コーディングエージェントの出力をADHDフレンドリーにするスキル/プラグインで、回答を埋もれさせず結論を先に出させます。
- 10個のルール（次のアクションを先頭に、複数手順は番号付け、具体的な次の一手で終了、脱線抑制、状態の再提示など）をSKILL.mdで定義します。
- Claude等のコーディングアシスタント利用者向けで、冗長な前置きや締めの挨拶を排除し簡潔な指示を得たい場合に使用します。
- CLIプロンプトにインストールコマンドを貼るかINSTALL.mdを参照し、カスタマイズ時はフォークしてSKILL.mdを編集後に再インストールします。

---

### 8. [CloakHQ/CloakBrowser](https://github.com/CloakHQ/CloakBrowser)

> Stealth Chromium that passes every bot detection test. Drop-in Playwright replacement with source-level fingerprint patches. 50+ tests passed.

- Language: Python
- Stars: 35,482
- Forks: 3,038
- Stars in 1週間: 2,409
- Category: ステルスブラウザ自動化
- Keywords: `Chromium` `ボット検知回避` `Playwright` `フィンガープリント` `スクレイピング` `ステルス`
- Summary source: README

#### README要約

- C++ソースレベルでフィンガープリントを改変したステルスChromiumバイナリで、ボット検知を回避するブラウザ自動化ツール。
- 108のソースレベルパッチ、humanizeフラグによる人間らしい操作、Playwright/Puppeteerのドロップイン置換として同じAPIで利用可能。
- Python/JavaScript/.NET対応で、スクレイピングやAIエージェント、ブラウザ自動化フレームワーク利用者向け。
- pip/npmでインストール後バイナリが自動ダウンロードされるが、起動にはライセンスキーが必要で無料キーはメール登録で取得できる。

---

### 9. [encode/httpx](https://github.com/encode/httpx)

> A next generation HTTP client for Python. 🦋

- Language: Python
- Stars: 15,994
- Forks: 2,019
- Stars in 1週間: 139
- Category: HTTPクライアントライブラリ
- Keywords: `HTTP` `Python` `非同期` `HTTP/2` `requests互換` `CLI`
- Summary source: README

#### README要約

- HTTPXはPython 3向けのフル機能HTTPクライアントライブラリです。
- HTTP/1.1とHTTP/2の両方をサポートし、同期・非同期APIの両方を提供します。
- requests互換のAPIを持ち、コマンドラインクライアントも統合されています。
- pipでインストール可能で、Python 3.9以上が必要です。

---

### 10. [majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills)

> Agent skills for building playable, polished Three.js browser games with gameplay, AAA-style graphics, UI, QA, and optional AI-generated 3D, image, and audio assets.

- Language: Python
- Stars: 3,437
- Forks: 350
- Stars in 1週間: 259
- Category: AIエージェントスキル
- Keywords: `Three.js` `ゲーム開発` `AIエージェント` `ブラウザゲーム` `VFX` `自動化`
- Summary source: README

#### README要約

- Codex、Claude Code、Antigravity向けのThree.jsブラウザゲーム開発スキル集で、プレイ可能で洗練されたゲームを構築するためのツールです。
- ゲームプレイ、グラフィックス、VFX、UI、オーディオ、デバッグ、リリース検証を統括するディレクタースキルが、専門スキルを自動的に振り分けます。
- AIエージェントを使ってThree.jsゲームを開発したい開発者や、既存のゲームを改善したいユーザーに適しています。
- npx skills addコマンドでインストールし、エージェントにthreejs-game-directorを指定して使用します。APIキーはオプションで、外部アセット生成時のみ必要です。

---

### 11. [ManimCommunity/manim](https://github.com/ManimCommunity/manim)

> A community-maintained Python framework for creating mathematical animations.

- Language: Python
- Stars: 43,553
- Forks: 3,516
- Stars in 1週間: 498
- Category: 数学アニメーション
- Keywords: `Python` `数学アニメーション` `ManimCE` `3Blue1Brown` `動画生成` `Jupyter`
- Summary source: README

#### README要約

- Manimは数学的な解説動画をプログラムで作成するためのPython製アニメーションエンジンです。
- Sceneクラスで図形の生成・変形・フェードなどのアニメーションを記述し、CLIやJupyterの%%manimマジックでレンダリングできます。
- 3Blue1Brown風の教育動画を作りたい開発者、教育者、研究者向けで、Dockerイメージやオンライン環境でも試せます。
- コミュニティ版(ManimCE)専用の手順に従い、依存関係をインストールしてOS別の公式ドキュメントを参照してください。

---

### 12. [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)

> Official, Anthropic-managed directory of high quality Claude Code Plugins.

- Language: Python
- Stars: 49,233
- Forks: 5,214
- Stars in 1週間: 704
- Category: プラグインマーケットプレイス
- Keywords: `Claude Code` `プラグイン` `マーケットプレイス` `Anthropic` `拡張機能`
- Summary source: README

#### README要約

- Anthropic公式のClaude Codeプラグインとマーケットプレイスを管理するリポジトリです。
- プラグインの提出はclaude.ai/directory/manageで行い、PRは監視されていません。
- Claude Codeユーザーがプラグインをインストールして機能を拡張するために使用します。
- プラグインの信頼性は各作者に依存するため、使用前に内容を確認する必要があります。

---

### 13. [henriquesebastiao/downtify](https://github.com/henriquesebastiao/downtify)

> Download and listen to your music, playlists, and podcasts, along with album art and metadata

- Language: Python
- Stars: 1,278
- Forks: 142
- Stars in 1週間: 318
- Category: 音楽ダウンローダー
- Keywords: `セルフホスト` `音楽ダウンロード` `Docker` `メタデータ付与` `ブラウザプレイヤー` `プレイリスト監視`
- Summary source: README

#### README要約

- Spotify、YouTube Music、Deezer、SoundCloudのリンクを貼るだけで音楽をダウンロードできるセルフホスト型の音楽ダウンローダー。
- ブラウザ内蔵プレイヤーで再生でき、カバーアート、アーティスト情報、歌詞などのメタデータが自動付与される。
- プレイリストやアーティストの監視機能で新曲を自動ダウンロードし、Jellyfin、Navidrome、Plexなどのメディアサーバーと連携可能。
- Dockerイメージ一つで導入でき、SpotifyアカウントやAPIキーは不要。AGPL-3.0ライセンスのオープンソースソフトウェア。

---

### 14. [jingyaogong/minimind](https://github.com/jingyaogong/minimind)

> 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.

- Language: Python
- Stars: 75,676
- Forks: 10,062
- Stars in 1週間: 3,262
- Category: LLM学習フレームワーク
- Keywords: `MiniMind` `小型LLM` `PyTorch` `MoE` `SFT` `RLHF`
- Summary source: README

#### README要約

- MiniMindは、約64Mパラメータの超小型言語モデルをゼロから約2時間・低コストで学習できるオープンソースプロジェクトです。
- DenseとMoE構造、Tokenizer学習、Pretrain、SFT、LoRA、DPO、PPO/GRPO/CISPO、Tool Use、Agentic RL、蒸留までの学習工程を含み、主要処理はPyTorchで実装されています。
- LLMの内部構造や学習手順を基礎から理解したい初学者、個人GPUで再現実験したい開発者、教育・研究用途に向いています。
- Python環境と依存パッケージの導入が必要で、CUDAが使えない場合はCPUやMPSでも動くものの速度と互換性に大きな差が出ると案内されています。

---

### 15. [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)

> The open-source agent for CI/CD reliability.

- Language: Python
- Stars: 18,250
- Forks: 2,478
- Stars in 1週間: 1,976
- Category: CI/CD自動化
- Keywords: `CI/CD` `SRE` `インシデント対応` `LLMエージェント` `セルフホスト` `障害調査`
- Summary source: README

#### README要約

- CI/CDの信頼性を高めるオープンソースのCLIエージェントで、失敗したCI実行を調査し、原因を特定して修正をプッシュする。
- ログやメトリクス、デプロイ履歴などを取得し、ツール呼び出しループで仮説を検証。CI起因とコード起因の障害を区別し、証拠に基づいた回答と修正を提供する。
- CI/CDパイプラインの障害調査を自動化したい開発チームや、本番環境のインシデント対応を効率化したいSRE・プラットフォームエンジニア向け。
- セルフホスト型で独自のLLMモデルを使用可能。macOS/Linux/Windowsに対応し、curlまたはPowerShellでインストール。現在パブリックアルファ版で、APIや統合は変更される可能性がある。

---

### 16. [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code)

> Use Claude Code, Codex, Antigravity, VSCode, Pi, and OpenCode (and 6 other harnesses) for free (1.3B+ free tokens) from your terminal, app, IDE, or phone, and now from the browser with native browser sessions (multi-harness + multi-model) like OpenClaw (voice supported + ToS friendly)

- Language: Python
- Stars: 77,331
- Forks: 12,099
- Stars in 1週間: 3,397
- Category: AIコーディングプロキシ
- Keywords: `Claude Code` `無料トークン` `マルチプロバイダー` `コーディングエージェント` `APIプロキシ` `フォールバック`
- Summary source: README

#### README要約

- Claude CodeやCodexなど12種類のコーディングハーネスを61プロバイダーのモデルに接続し、月1.3B以上の無料トークンを利用できるプロキシツール。
- Anthropic/OpenAI/Geminiの4つのAPI形式に対応し、自動リトライ、レート制限、モデル/APIキーのフォールバックなどの信頼性機能を備える。
- ターミナル、デスクトップアプリ、IDE拡張、スマホ(Discord/Telegram)、ブラウザから利用でき、音声入力やトークン使用量最大90%削減もサポート。
- curlやPowerShellのインストールスクリプトで導入し、Admin UIでプロバイダーのAPIキーを設定。AGPL-3.0ライセンスで、Anthropic非公式の独立プロジェクト。

---
