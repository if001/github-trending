+++
title = 'GitHub Trending 1週間レポート (rust) - 2026/12/05'
date = 2026-12-05T02:46:59.040Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'rust']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月5日 2:46:59
- Language: rust
- Date range: 1週間
- 対象リポジトリ数: 12
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/rust?since=weekly)

## 今回のTrendingの傾向

> Rust製の実用ツールがランキングを席巻し、特にローカルAI実行基盤と開発者向けユーティリティへの関心が集中している。

- 12件すべてがRust製であり、システムプログラミング言語としてのRustの実用性が幅広い領域で評価されている
- ローカルLLM推論エンジン（magnitude）やAIコード実行サンドボックス（monty）、computer-use基盤（cua）など、AIをローカル環境で安全に動かすための基盤ソフトウェアが複数ランクインしている
- 動画編集（Concat）、リモートデスクトップ（rustdesk）、メールサーバー（stalwart）、ブラウザ（ladybird）など、従来はC/C++や他言語で書かれることが多かった大規模アプリケーションがRustで実装されている
- starship、bat、biome、hyperなど、開発者が日常的に使用するCLIツールやライブラリが安定した支持を集めている

### 主なテーマ

- **ローカルAI実行環境の構築**: magnitudeはGPU・RAM・SSDにモデルを分散配置して日常のPCで大規模モデルを動かし、montyはAI生成コードを安全に実行するサンドボックスを提供、cuaはAIエージェントにGUIデスクトップ環境を提供するなど、AIをローカルで安全かつ効率的に動かすための基盤が注目されている。（`magnitudedev/magnitude`、`pydantic/monty`、`trycua/cua`）
- **開発者向け高機能CLI・ツールチェーン**: starship（シェルプロンプト）、bat（cat代替）、biome（フォーマッター・リンター）、hyper（HTTPライブラリ）など、開発者の日常作業を高速化・効率化するRust製ツールが複数ランクインしており、Rustのエコシステムが開発者体験の向上に貢献している。（`starship/starship`、`sharkdp/bat`、`biomejs/biome`、`hyperium/hyper`）
- **大規模デスクトップ・サーバーアプリケーションのRust実装**: Concat（動画編集）、rustdesk（リモートデスクトップ）、stalwart（メールサーバー）、ladybird（ブラウザ）など、従来はC/C++やJavaなどで実装されることが多かった複雑なアプリケーションがRustで書かれ、実用段階に達している。（`jub0t/Concat`、`rustdesk/rustdesk`、`stalwartlabs/stalwart`、`LadybirdBrowser/ladybird`）
- **AIアカウント管理・プロキシ**: Antigravity-Managerは複数のAIアカウントを一元管理し、Webセッションを標準APIに変換するプロキシ機能を提供しており、AIサービスの利用効率化とアカウント切替の自動化ニーズに対応している。（`lbjlaq/Antigravity-Manager`）

### 補足的な観察

- 言語分布は12件すべてがRustであり、他言語のプロジェクトは1件もランクインしていない
- starsDuringPeriodの上位はConcat（2389）、rustdesk（1483）、cua（1152）、ladybird（846）で、エンドユーザー向けアプリケーションが高い関心を集めている
- magnitude（677）とAntigravity-Manager（637）が続き、AI関連のローカル実行基盤とアカウント管理ツールへの需要がうかがえる
- biome（136）やhyper（66）などの開発者向けライブラリ・ツールは比較的控えめなスター数だが、安定した支持を維持している

### 言語分布

| Language | Repositories |
|---|---:|
| Rust | 12 |

## Repository一覧

### 1. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

> Open source inference engine that spreads models across your GPU, RAM, and SSD so they run on everyday Macs and PCs. Works on Apple Silicon, NVIDIA, AMD, Intel, or just a CPU.

- Language: Rust
- Stars: 9,733
- Forks: 727
- Stars in 1週間: 677
- Category: ローカルLLM推論エンジン
- Keywords: `ローカル推論` `MoE` `SSDストリーミング` `GGUF` `Rust` `Apache 2.0`
- Summary source: README

#### README要約

- GPU・RAM・SSDにモデルを分散配置し、日常のMacやPCで大規模なオープンモデルを動かすオープンソース推論エンジン。
- MoEモデルのエキスパートをVRAM・RAM・NVMe SSDに階層配置し、必要な部分を予測・プリフェッチしてGPUに供給する。
- Apple Silicon、NVIDIA、AMD、Intel GPU、またはCPUのみの環境で、PiやCodexなどのエージェントとワンクリックで連携して使える。
- macOS・Windows・Linux向けインストーラーかCLI・Dockerで導入でき、Apache 2.0で無料、データはローカルに保持される。

---

### 2. [lbjlaq/Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager)

> Professional Antigravity Account Manager & Switcher. One-click seamless account switching for Antigravity Tools. Built with Tauri v2 + React (Rust).专业的 Antigravity 账号管理与切换工具。为 Antigravity 提供一键无缝账号切换功能。

- Language: Rust
- Stars: 34,936
- Forks: 3,657
- Stars in 1週間: 637
- Category: AIアカウント管理・プロキシツール
- Keywords: `Antigravity` `アカウント切替` `プロトコル変換` `APIプロキシ` `Tauri` `Rust`
- Summary source: README

#### README要約

- 開発者やAI愛好家向けのオールインワンデスクトップアプリで、複数アカウント管理・プロトコル変換・リクエストスケジューリングを統合したローカルAIリレーステーションです。
- Google/AnthropicのWebセッションをOpenAI・Anthropic・Gemini形式の標準APIに変換し、429/401エラー時の自動リトライやサイレントローテーション、モデルルーティング機能を備えます。
- 複数のAIアカウントを一元管理し、クォータ監視や最適アカウントのワンクリック切替を行いたい開発者やAIツール利用者に適しています。
- Tauri v2 + React（Rust）製で、Homebrewまたはリリースページからインストール可能。ライセンスはCC BY-NC-SA 4.0で非商用利用に限定され、アカウントデータはローカルのSQLiteに暗号化保存されます。

---

### 3. [starship/starship](https://github.com/starship/starship)

> ☄🌌️ The minimal, blazing-fast, and infinitely customizable prompt for any shell!

- Language: Rust
- Stars: 61,174
- Forks: 2,899
- Stars in 1週間: 286
- Category: シェルプロンプト
- Keywords: `プロンプト` `シェル` `Rust` `カスタマイズ可能` `高速` `クロスプラットフォーム`
- Summary source: README

#### README要約

- Starshipは、あらゆるシェルで動作する、ミニマルで高速、かつ無限にカスタマイズ可能なプロンプトです。
- プロンプトのあらゆる側面を設定でき、関連情報を一目で表示し、お気に入りのツールをすべてサポートします。
- あらゆるシェルとOSのユーザーが対象で、迅速なインストールにより数分で使用を開始できます。
- 前提条件としてNerd Fontのインストールと有効化が必要で、各種パッケージマネージャー経由で導入可能です。

---

### 4. [sharkdp/bat](https://github.com/sharkdp/bat)

> A cat(1) clone with wings.

- Language: Rust
- Stars: 61,778
- Forks: 2,342
- Stars in 1週間: 339
- Category: CLIツール
- Keywords: `cat代替` `シンタックスハイライト` `Git連携` `Rust` `ページャー` `ターミナル`
- Summary source: README

#### README要約

- batはシンタックスハイライトとGit連携を備えたcat(1)クローンのCLIツールです。
- 多数の言語のハイライト、Git差分表示、自動ページング、非表示文字の可視化などをサポートします。
- 開発者がターミナルでコードやログを見やすく表示する用途に適し、fzfやripgrep等とも連携できます。
- 各OSのパッケージマネージャやcargoで導入可能ですが、Ubuntu/Debianではbatcatという名前になる場合があります。

---

### 5. [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk)

> An open-source remote desktop application designed for self-hosting, as an alternative to TeamViewer.

- Language: Rust
- Stars: 133,241
- Forks: 21,722
- Stars in 1週間: 1,483
- Category: リモートデスクトップ
- Keywords: `Rust` `リモートデスクトップ` `セルフホスト` `TeamViewer代替` `オープンソース` `P2P`
- Summary source: README

#### README要約

- Rustで書かれたオープンソースのリモートデスクトップソフトウェアで、TeamViewerの代替としてセルフホスト可能です。
- 設定不要ですぐに動作し、公式のランデブー/リレーサーバーの利用、自前サーバーの構築、または独自サーバーの実装が選択できます。
- データを完全に自己管理したい個人や組織、セキュリティを重視してリモートアクセスを運用したいユーザーに適しています。
- ビルドにはRustとC++環境、vcpkgによる依存ライブラリ（libvpx、libyuv、opus、aom）が必要で、Dockerでのビルドも可能です。

---

### 6. [biomejs/biome](https://github.com/biomejs/biome)

> A toolchain for web projects, aimed to provide functionalities to maintain them. Biome offers formatter and linter, usable via CLI and LSP.

- Language: Rust
- Stars: 26,349
- Forks: 1,545
- Stars in 1週間: 136
- Category: 開発ツール
- Keywords: `フォーマッター` `リンター` `LSP` `CLI` `Web開発` `Rust`
- Summary source: README

#### README要約

- BiomeはWebプロジェクトの健全性を維持するための高性能ツールチェーンです。
- JavaScript、TypeScript、JSON、CSSなどのフォーマッターと750以上のルールを持つリンターをCLIとLSPで提供します。
- モダンなWeb開発者向けで、エディタ統合によりコード記述中にリアルタイムで整形と linting が可能です。
- npmでインストール可能で、Node.js不要、設定不要のデフォルトで動作し、Prettierと97%の互換性があります。

---

### 7. [hyperium/hyper](https://github.com/hyperium/hyper)

> An HTTP library for Rust

- Language: Rust
- Stars: 16,543
- Forks: 1,860
- Stars in 1週間: 66
- Category: HTTPライブラリ
- Keywords: `Rust` `HTTP` `非同期` `HTTP/1` `HTTP/2` `低レベル`
- Summary source: README

#### README要約

- hyperはRust向けの保護的で効率的なHTTPライブラリです。
- HTTP/1とHTTP/2をサポートし、非同期設計で高性能を実現しています。
- クライアントとサーバーの両方のAPIを提供し、ライブラリやアプリケーションの基盤として利用されます。
- 低レベルライブラリのため、高レベルなHTTPクライアントが必要な場合はreqwest、サーバーはaxumやwarpの利用が推奨されます。

---

### 8. [pydantic/monty](https://github.com/pydantic/monty)

> A secure Python sandbox, written in Rust, for code written by AI.

- Language: Rust
- Stars: 9,250
- Forks: 532
- Stars in 1週間: 233
- Category: セキュリティ・サンドボックス
- Keywords: `Pythonサンドボックス` `Rust` `AIコード実行` `セキュリティ` `LLM` `Pydantic`
- Summary source: README

#### README要約

- MontyはAIが生成したPythonコードを安全に実行するための、Rust製のセキュアなサンドボックスです。
- コンテナベースのサンドボックスと異なり、ファイルシステムやネットワークへのアクセスを遮断し、ホスト側が許可した関数やマウント経由でのみ外部と連携します。
- LLMが生成したコードを低遅延かつ安全に実行したい開発者や、AIエージェントの実行環境を構築するユーザーに適しています。
- Python、JavaScript/TypeScript、Rustの各パッケージマネージャーからインストール可能で、MITライセンスのOSS版とgRPCベースの商用サポート版があります。

---

### 9. [trycua/cua](https://github.com/trycua/cua)

> Scale computer-use 2.0 with open-source drivers, cross-OS sandboxes, and benchmarks for training, evaluation, and data generation.

- Language: Rust
- Stars: 34,239
- Forks: 2,581
- Stars in 1週間: 1,152
- Category: AIエージェント基盤
- Keywords: `computer-use` `デスクトップ自動化` `サンドボックス` `VM管理` `エージェント評価` `Rust`
- Summary source: README

#### README要約

- 既存のコンピュータを1台のスーパーコンピュータのように統合し、チームとAIエージェントで共有するためのオープンソース基盤。
- Cua Spaces（デスクトップ共有）、Cua Driver（デスクトップ自動化）、Lume（ローカルVM）、CUA-S1（意思決定モデル）、Cua Bench（評価）の各コンポーネントで構成される。
- AIエージェントにGUIデスクトップ環境を提供したい開発者や、computer-useエージェントの訓練・評価・データ生成を行うチームが対象。
- macOS 26以降に対応し、curl経由のインストールスクリプトまたは署名付きdmgで導入可能。個人利用は無料、Proは月額18ドル、Teamsは1席月額30ドル。

---

### 10. [jub0t/Concat](https://github.com/jub0t/Concat)

> The open-source CapCut alternative.

- Language: Rust
- Stars: 24,675
- Forks: 3,048
- Stars in 1週間: 2,389
- Category: 動画編集ソフト
- Keywords: `動画編集` `オープンソース` `CapCut代替` `ローカルAI` `自動キャプション` `Rust`
- Summary source: README

#### README要約

- macOS、Windows、Linux、Android向けの無料オープンソース動画編集ソフトで、CapCutの代替として位置づけられている。
- 自動キャプション、音声分離、テキスト読み上げ、背景除去、キーフレーム、100以上のエフェクト、マルチトラック編集、4K 60fps書き出しに対応し、AI処理も含めてすべてローカルで動作する。
- TikTokやYouTubeなどの動画制作者、チュートリアルやポッドキャストクリップの編集者向けで、MCPサーバーとJSON-RPC APIによりAIエージェントやスクリプトからの操作も可能。
- 公式サイトまたはGitHub Releasesからダウンロードでき、ベータ版のため不具合の可能性がある。ライセンスはAGPL-3.0-or-laterで、ソースビルドにはRust 1.93以上とFFmpeg 7以上が必要。

---

### 11. [stalwartlabs/stalwart](https://github.com/stalwartlabs/stalwart)

> All-in-one Mail & Collaboration server. Secure, scalable and fluent in every protocol (IMAP, JMAP, SMTP, CalDAV, CardDAV, WebDAV).

- Language: Rust
- Stars: 16,755
- Forks: 1,125
- Stars in 1週間: 291
- Category: メール・コラボレーションサーバー
- Keywords: `Rust` `メールサーバー` `IMAP` `JMAP` `CalDAV` `暗号化`
- Summary source: README

#### README要約

- Rust製のオープンソースメール＆コラボレーションサーバーで、安全・高速・堅牢・スケーラブルな設計を目指している。
- JMAP/IMAP4/POP3/SMTP/CalDAV/CardDAV/WebDAVに加え、Microsoft Exchange互換機能、スパム・フィッシング対策、OpenPGP/S/MIME暗号化などを内蔵する。
- メール、カレンダー、連絡先、ファイル共有を統合運用したい組織や、Outlook/ActiveSyncクライアント向けの代替サーバーを求める管理者向け。
- ストレージや全文検索のバックエンドを複数選択でき、ライセンスはAGPL-3.0と商用向けSELv2のデュアルライセンス。

---

### 12. [LadybirdBrowser/ladybird](https://github.com/LadybirdBrowser/ladybird)

> Truly independent web browser

- Language: Rust
- Stars: 70,453
- Forks: 3,392
- Stars in 1週間: 846
- Category: Webブラウザ
- Keywords: `独立ブラウザ` `マルチプロセス` `サンドボックス` `SerenityOS` `アルファ版` `BSDライセンス`
- Summary source: README

#### README要約

- LadybirdはWeb標準に基づく独自エンジンを採用した、真に独立したWebブラウザです。
- マルチプロセスアーキテクチャを採用し、サイトごとにサンドボックス化されたレンダラープロセスで動作します。
- 最新のWebに対応する完全で使いやすいブラウザを目指しており、Linux、macOS、Windows（WSL2）などで動作します。
- 現在アルファ版のため一部のサイトが動作せずクラッシュすることもありますが、公式サイトからダウンロードするかソースからビルドして利用できます。

---
