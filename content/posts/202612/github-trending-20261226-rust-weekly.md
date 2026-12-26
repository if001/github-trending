+++
title = 'GitHub Trending 1週間レポート (rust) - 2026/12/26'
date = 2026-12-26T00:55:44.634Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'rust']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月26日 0:55:44
- Language: rust
- Date range: 1週間
- 対象リポジトリ数: 15
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/rust?since=weekly)

## 今回のTrendingの傾向

> Rust製のデスクトップアプリとAIエージェント基盤がトレンドを席巻し、ローカルファーストとプライバシー重視の設計が共通テーマとなっている

- 15件すべてがRust製で、言語の集中度が極めて高い
- GPUI/GPUレンダリングによるネイティブデスクトップアプリが複数ランクインしている
- AIコーディングエージェントやエージェント連携を前提としたツールが目立つ
- ローカルファースト・プライバシー重視を明示するプロダクトが複数ある
- 最もスターを集めたのはWindows向けタスクマネージャーRay-lea/Argusの11506スター

### 主なテーマ

- **Rust+GPUIによるネイティブデスクトップアプリ**: fastrepl/anarlog、Ray-lea/Argus、ardia-browser/ardiaがいずれもRustとGPUIで構築されており、anomalyco/runeもネイティブGPUレンダリングUIフレームワークとして登場。高速なネイティブUIへの関心の高まりがうかがえる。（`fastrepl/anarlog`、`Ray-lea/Argus`、`ardia-browser/ardia`、`anomalyco/rune`）
- **AIコーディングエージェントとエージェント連携基盤**: anomalyco/opencodeや1jehuang/jcodeはマルチエージェント開発を支えるハーネス/エージェントで、pydantic/montyはAI生成コードの安全な実行サンドボックス、ZSeven-W/op-studioはMCPサーバー内蔵のAIネイティブエディタと、エージェント中心の開発基盤が複数並ぶ。（`anomalyco/opencode`、`1jehuang/jcode`、`pydantic/monty`、`ZSeven-W/op-studio`）
- **ローカルファースト・プライバシー重視のプロダクト**: fastrepl/anarlogはボット不要・ローカルSQLite保存の会議メモ、ruvnet/RuViewはカメラなしでWiFi信号からセンシングしローカル学習、opengeos/RustGISはデータをローカルに保持する設計を明示しており、プライバシー配慮が共通する。（`fastrepl/anarlog`、`ruvnet/RuView`、`opengeos/RustGIS`）
- **Windows向けシステム・デスクトップユーティリティ**: Ray-lea/Argusは高機能タスクマネージャー、DayuanJiang/PecoFenceはStardock Fences代替のデスクトップ整理ツールで、ともにWindows 10/11を対象とし、既存製品のオープンソース代替として支持を集めている。（`Ray-lea/Argus`、`DayuanJiang/PecoFence`）
- **JavaScript/データ基盤ツールのRust製エコシステム**: oven-sh/bunはRust製の高速JavaScriptランタイム、pnpm/pnpmはディスク効率の高いパッケージマネージャー、cube-js/cubeはAI・BI向けセマンティックレイヤーで、周辺ツールチェーンにもRust採用が広がっている。（`oven-sh/bun`、`pnpm/pnpm`、`cube-js/cube`）

### 補足的な観察

- スター獲得数の上位はRay-lea/Argus（11506）、fastrepl/anarlog（4169）、anomalyco/rune（2885）、ruvnet/RuView（2869）で、デスクトップユーティリティと新規UIフレームワークが牽引している
- rust-lang/rust本体（679）もランクインしており、言語自体への関心の高さとエコシステムの活況が表れている
- pnpm/pnpm（97）やopengeos/RustGIS（320）など既存・定番プロジェクトと新規プロジェクトが混在し、新規勢はAI・プライバシー・ネイティブUIに偏っている
- anomalycoはruneとopencodeの2件をランクインさせており、エージェント連携を軸にした開発者の存在感が目立つ

### 言語分布

| Language | Repositories |
|---|---:|
| Rust | 15 |

## Repository一覧

### 1. [fastrepl/anarlog](https://github.com/fastrepl/anarlog)

> Open-source, local-first AI notepad for private meetings. Bot-free, local SQLite, BYOK & native Rust/GPUI alternative to Granola.

- Language: Rust
- Stars: 14,460
- Forks: 1,065
- Stars in 1週間: 4,169
- Category: AI会議メモ
- Keywords: `ローカルファースト` `AIノート` `プライバシー` `Rust` `GPUI` `オープンソース`
- Summary source: README

#### README要約

- 会議の音声をデバイス上で直接キャプチャし、AIによるノート作成を行うオープンソースのローカルファーストAIメモ帳。
- ボットを会議に参加させず、デバイス上での文字起こし（Soniqo、Apple Speech、Whisper）やローカルSQLiteへのデータ保存が可能。
- プライバシーを重視するユーザーや、Granolaの代替を探しているユーザー、自身のAPIキーやローカルモデルサーバーを利用したいユーザー向け。
- macOS、Windows、Linux（ベータ）に対応し、HomebrewやWinGet、APTリポジトリなどからインストール可能。MITライセンス。

---

### 2. [Ray-lea/Argus](https://github.com/Ray-lea/Argus)

> 现代 Windows 任务管理器 · A modern task manager for Windows, built with Rust and GPUI Kit.

- Language: Rust
- Stars: 37,353
- Forks: 1,213
- Stars in 1週間: 11,506
- Category: システムユーティリティ
- Keywords: `タスクマネージャー` `Rust` `GPUI Kit` `Windows` `システム監視` `プロセス管理`
- Summary source: README

#### README要約

- RustとGPUI Kitで構築された、高速でモダンなWindows向けタスクマネージャー。
- プロセス管理、パフォーマンス監視（CPU温度・SMART含む）、30日間の履歴記録、ファイル占有やポート接続の調査機能を備える。
- システムの動作状況を詳細に把握したいWindowsユーザーや、標準タスクマネージャーより高機能なツールを求める開発者・パワーユーザー向け。
- Windows 10 22H2以降（x64/ARM64）とDirectX 11対応GPUが必要。GitHub Releasesまたは公式サイトから入手可能で、AGPL-3.0ライセンス。

---

### 3. [anomalyco/rune](https://github.com/anomalyco/rune)

> Rune: Native UI framework

- Language: Rust
- Stars: 14,680
- Forks: 678
- Stars in 1週間: 2,885
- Category: UIフレームワーク
- Keywords: `Rust` `ネイティブUI` `GPUレンダリング` `クロスプラットフォーム` `ヘッドレス` `エージェント連携`
- Summary source: README

#### README要約

- macOS、Windows、Linux、iOS、Android、Web向けのネイティブGPUレンダリングRust UIフレームワーク。
- 独自のレンダラー、テキスト、レイアウト、スプリングを備え、ヘッドレスモードでPNGレンダリングや要素ツリーのダンプが可能。
- コーディングエージェントとの連携を重視しており、エージェントがヘッドレスで動作確認しながらアプリを構築できる。
- プレリリース版のためgitのdevリビジョンをピン留めして使用し、WindowsのGNUツールチェーンでは追加でMinGW-w64のbinutilsが必要。

---

### 4. [1jehuang/jcode](https://github.com/1jehuang/jcode)

> High performance coding agent harness written in Rust, built for heavy multi-agent dev workflows

- Language: Rust
- Stars: 24,096
- Forks: 2,811
- Stars in 1週間: 1,435
- Category: コーディングエージェント
- Keywords: `Rust` `マルチエージェント` `並列実行` `Swarm` `セルフ開発` `高性能`
- Summary source: README

#### README要約

- Rust製の高性能コーディングエージェントハーネスで、1つの共有バックグラウンドプロセスで複数エージェントを並列実行する。
- Swarm機能により同一リポジトリ内の複数エージェントが連携し、ファイル変更通知やメッセージングで競合を自動解決する。
- 重いマルチエージェント開発ワークフローを行う開発者向けで、セルフ開発モードで自身のソースコードを編集・ビルド・テストできる。
- macOS/Linuxはcurlスクリプト、WindowsはPowerShellでインストール可能。動画入力にはOpenAI APIキーまたはChatGPT/Codexサインインが必要。

---

### 5. [ZSeven-W/op-studio](https://github.com/ZSeven-W/op-studio)

> OP Studio (formerly OpenPencil) is an open-source AI-native editor for vector design, prototypes and editable 3D scenes. Built with Rust and Jian, with a built-in MCP server and GLB export.

- Language: Rust
- Stars: 8,055
- Forks: 697
- Stars in 1週間: 406
- Category: デザインツール
- Keywords: `ベクターデザイン` `3D編集` `プロトタイピング` `Rust` `MCPサーバー` `GLBエクスポート`
- Summary source: README

#### README要約

- OP Studio（旧OpenPencil）は、ベクターデザイン、プロトタイプ、編集可能な3Dシーンを扱うオープンソースのAIネイティブエディタです。
- RustとJianで構築され、MCPサーバーを内蔵し、GLBエクスポートに対応しています。
- インターフェースデザイン、クリック可能なプロトタイプ、3Dアセット、寸法図面、モーションスタディ、プレゼンテーションなどの作成に適しています。
- macOS（Homebrew）、Windows（Scoop）、Linux（GitHub Releases）からインストール可能で、WindowsではVisual C++ランタイムが必要な場合があります。

---

### 6. [pydantic/monty](https://github.com/pydantic/monty)

> A secure Python sandbox, written in Rust, for code written by AI.

- Language: Rust
- Stars: 10,217
- Forks: 604
- Stars in 1週間: 756
- Category: AIコード実行サンドボックス
- Keywords: `Pythonサンドボックス` `Rust` `LLMコード実行` `セキュリティ` `Pydantic` `低遅延`
- Summary source: README

#### README要約

- MontyはAIが生成したコードを安全に実行するための、Rust製のセキュアなPythonサンドボックスです。
- コンテナ不要で1ms未満の起動を実現し、ファイルシステムやネットワークへのアクセスを遮断してホストの関数経由でのみ外部と連携します。
- LLM生成コードを安全に実行したい開発者や、Pydantic AIなどのAIエージェント基盤を利用するユーザーに適しています。
- Python・JavaScript・Rustのパッケージとして導入可能で、MITライセンスのOSS版とPydantic Logfire上のホスト版があります。

---

### 7. [oven-sh/bun](https://github.com/oven-sh/bun)

> Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one

- Language: Rust
- Stars: 97,543
- Forks: 5,291
- Stars in 1週間: 368
- Category: JavaScriptランタイム
- Keywords: `JavaScript` `TypeScript` `ランタイム` `パッケージマネージャー` `バンドラー` `Node.js互換`
- Summary source: README

#### README要約

- BunはJavaScript/TypeScriptアプリ向けのオールインワンツールキットで、単一の実行ファイルとして提供される。
- Rust製でJavaScriptCoreを採用した高速ランタイムを中核に、テストランナー、スクリプトランナー、Node.js互換パッケージマネージャーを内蔵する。
- Node.jsのドロップイン代替として設計され、既存のNode.jsプロジェクトにほぼ変更なく導入でき、起動時間とメモリ使用量を削減する。
- Linux、macOS、Windowsをサポートし、インストールスクリプト、npm、Homebrew、Dockerで導入可能。Linuxはカーネル5.6以上推奨。

---

### 8. [anomalyco/opencode](https://github.com/anomalyco/opencode)

> The open source coding agent.

- Language: Rust
- Stars: 236,346
- Forks: 32,693
- Stars in 1週間: 2,339
- Category: AIコーディングエージェント
- Keywords: `オープンソース` `AIエージェント` `CLI` `デスクトップアプリ` `コード探索` `Rust`
- Summary source: README

#### README要約

- OpenCodeはオープンソースのAIコーディングエージェントで、CLIとデスクトップアプリ（ベータ）として提供される。
- Tabキーで切り替える2つの組み込みエージェント（開発向けのbuildと読み取り専門のplan）と、複雑な検索や多段階タスク用のgeneralサブエージェントを備える。
- コードベースの探索や変更計画、開発作業を行いたい開発者向けで、planエージェントは不慣れなコードベースの調査に適している。
- curlのインストールスクリプト、npm、Homebrew、pacman、mise、Nixなどで導入でき、0.1.xより古い版は事前に削除するよう案内されている。

---

### 9. [opengeos/RustGIS](https://github.com/opengeos/RustGIS)

> A fast, free and open-source GIS in pure Rust.

- Language: Rust
- Stars: 3,694
- Forks: 570
- Stars in 1週間: 320
- Category: 地理情報システム
- Keywords: `Rust` `GIS` `オープンソース` `地理空間データ` `WebAssembly` `AIアシスタント`
- Summary source: README

#### README要約

- RustGISは、地図作成、地理空間データの分析、共有を行うための高速で無料のオープンソースGISです。
- GPU描画によるネイティブアプリとしてWindows、macOS、Linux、Webブラウザ、Android、iOSで動作し、1,000以上のGeoLibre/WhiteboxツールやAIアシスタント、WebAssemblyプラグインによる拡張が可能です。
- デスクトップとブラウザの両方でGISを利用したいユーザーや、地形・水文・LiDAR・リモートセンシング分析、フィールドワークを行うユーザーが対象です。
- データはローカルに保持され、ネットワークはWebベースマップやプラグイン、選択したAIモデル利用時のみ使用されます。Apache License 2.0で提供され、主にAIモデルClaude Opus 5.5により構築されているため結果の確認が推奨されます。

---

### 10. [rust-lang/rust](https://github.com/rust-lang/rust)

> Empowering everyone to build reliable and efficient software.

- Language: Rust
- Stars: 122,105
- Forks: 16,228
- Stars in 1週間: 679
- Category: プログラミング言語
- Keywords: `Rust` `コンパイラ` `メモリ安全性` `所有権モデル` `Cargo` `システムプログラミング`
- Summary source: README

#### README要約

- Rustプログラミング言語の公式ソースコードリポジトリで、コンパイラ、標準ライブラリ、ドキュメントを含む。
- 所有権モデルと型システムによるメモリ安全性とスレッド安全性をコンパイル時に保証し、高速でメモリ効率の高いソフトウェア開発を実現する。
- クリティカルなサービスや組み込みデバイスの開発者、および他言語との統合を必要とするプロジェクトに適している。
- 公式サイトのインストールガイドに従うのが推奨され、ソースからのビルドは非推奨。MITとApache 2.0のデュアルライセンスで提供される。

---

### 11. [ruvnet/RuView](https://github.com/ruvnet/RuView)

> π RuView turns commodity WiFi signals into real-time spatial intelligence, vital sign monitoring, and presence detection — all without a single pixel of video.

- Language: Rust
- Stars: 110,459
- Forks: 14,214
- Stars in 1週間: 2,869
- Category: WiFiセンシング
- Keywords: `WiFi CSI` `ESP32` `バイタルサイン` `存在検知` `エッジAI` `スマートホーム`
- Summary source: README

#### README要約

- WiFi信号のCSIを用いて、カメラやウェアラブルなしで人の存在・呼吸・心拍・動作を検知する空間インテリジェンスプラットフォーム。
- 低コストESP32センサーメッシュでCSIを収集し、スパイキングニューラルネットワークでローカル学習。Home Assistant、Apple Home、Google Home、Alexaと連携可能。
- スマートホーム自動化、高齢者見守り、睡眠モニタリング、転倒検知などの用途を想定。プライバシー重視の環境センシングを求めるユーザー向け。
- ベータ版で開発中。ESP32-C3と初代ESP32は非対応。単一ノードでは空間解像度が限定的で、2台以上のノードまたはCognitum Seedの併用を推奨。

---

### 12. [ardia-browser/ardia](https://github.com/ardia-browser/ardia)

> Free, open-source Chromium browser with Arc's sidebar, Dia's polish, uBlock Origin, and a CLI for your own agents. Mac, Windows, Linux, iOS & Android.

- Language: Rust
- Stars: 6,021
- Forks: 752
- Stars in 1週間: 1,293
- Category: ブラウザ
- Keywords: `Chromium` `オープンソース` `サイドバー` `uBlock Origin` `Rust` `マルチプラットフォーム`
- Summary source: README

#### README要約

- Ardiaは、折りたたみ可能なサイドバー、分割ビュー、uBlock Originを内蔵したオープンソースのChromiumベースブラウザです。
- タブの固定、プロファイル分離、最大3画面分割、動画のピクチャーインピクチャー、Chrome拡張機能のインストールに対応しています。
- Arcからの移行ユーザーや、自分のエージェント用CLIを求める開発者、プライバシー重視の一般ユーザーに適しています。
- macOS 14+、Windows、Linux、iOS、Androidで利用可能で、RustとGPUIで構築されており、GPLv3とApache 2.0のデュアルライセンスです。

---

### 13. [DayuanJiang/PecoFence](https://github.com/DayuanJiang/PecoFence)

> A free, open-source Stardock Fences alternative for Windows 11 and 10. Glass fences, live folders, tabs, Peek. Rust, a few MB of RAM at rest, 11 languages, portable.

- Language: Rust
- Stars: 2,066
- Forks: 135
- Stars in 1週間: 617
- Category: デスクトップ整理ツール
- Keywords: `Stardock Fences代替` `デスクトップ整理` `Rust` `AIエージェント連携` `ポータブル` `オープンソース`
- Summary source: README

#### README要約

- Windows 11/10向けの無料オープンソースStardock Fences代替ソフトで、デスクトップ上のファイルをガラスパネルで整理できる。
- タブ切り替え、ライブフォルダ、Peek検索、AIエージェント連携CLIによる設定変更、自動ソートルール、スマートフェンスなどの機能を搭載。
- デスクトップを整理したいWindowsユーザー、プロジェクトごとにファイルを管理したい人、AIエージェントでデスクトップ設定を自動化したい人に適している。
- Microsoft Store版、ポータブルZIP、インストーラー、wingetで導入可能。Rust製で待機時メモリ2〜5MB、11言語対応、Apache 2.0ライセンス。

---

### 14. [pnpm/pnpm](https://github.com/pnpm/pnpm)

> Fast, disk space efficient package manager

- Language: Rust
- Stars: 37,372
- Forks: 2,066
- Stars in 1週間: 97
- Category: パッケージマネージャー
- Keywords: `pnpm` `パッケージマネージャー` `高速` `ディスク効率` `モノレポ` `Node.js`
- Summary source: README

#### README要約

- pnpmは高速でディスク容量効率の高いパッケージマネージャーです。
- コンテンツアドレス可能なストレージを使用し、node_modules内のファイルをハードリンクまたはreflinkでリンクすることで、ディスク容量を節約し、インストールを高速化します。
- モノレポに適しており、厳格な依存関係管理と決定論的なロックファイル（pnpm-lock.yaml）を提供します。Node.js、Bun、Deno、Rustのツールチェーンも管理できます。
- Windows、Linux、macOSをサポートし、2016年から本番環境で使用されています。インストールは公式サイトの手順に従ってください。

---

### 15. [cube-js/cube](https://github.com/cube-js/cube)

> 📊 Cube Core is open-source semantic layer for AI, BI and embedded analytics

- Language: Rust
- Stars: 21,793
- Forks: 2,272
- Stars in 1週間: 345
- Category: セマンティックレイヤー
- Keywords: `セマンティックレイヤー` `オープンソース` `BI` `AI` `アナリティクス` `Rust`
- Summary source: README

#### README要約

- Cube Coreは、AI、BI、組み込みアナリティクス向けのオープンソースセマンティックレイヤーです。
- メトリクスやディメンションをコードで一元定義し、SQL、REST、GraphQL APIを通じて下流のツールに公開します。
- BIツール、カスタムアプリケーション、AIエージェントなど、あらゆる分析アプリケーションの基盤として利用できます。
- Dockerでローカルまたはセルフホストで実行可能ですが、開発モードは認証をバイパスするため本番環境では使用しないでください。

---
