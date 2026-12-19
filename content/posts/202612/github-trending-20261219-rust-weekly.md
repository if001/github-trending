+++
title = 'GitHub Trending 1週間レポート (rust) - 2026/12/19'
date = 2026-12-19T00:08:08.704Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'rust']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月19日 0:08:08
- Language: rust
- Date range: 1週間
- 対象リポジトリ数: 12
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/rust?since=weekly)

## 今回のTrendingの傾向

> Rust製のデスクトップアプリ・UIフレームワーク・ローカルLLMツールがトレンドを席巻し、全12件がRustプロジェクトという異例の言語集中度となっている。

- 一覧の12件すべてがRust製であり、言語分布が完全にRustに偏っている
- GPUIエコシステム（zed-industries/gpui、longbridge/gpui-kit、Ray-lea/Argus）が複数ランクインし、Rust製デスクトップUIへの関心の高さがうかがえる
- ローカルLLM関連（magnitudedev/magnitude、AlexsJones/llmfit、openai/codex）が3件入り、日常のハードウェアで大規模モデルを動かす需要が反映されている
- 最もスターを集めたのはRay-lea/Argus（11,510スター）で、Windows向けタスクマネージャーという実用的なシステムユーティリティが注目を集めた
- Windows向けシステムツール（Argus、LetRecovery）やVPNクライアント（usque-app）など、実用志向のネイティブアプリが目立つ

### 主なテーマ

- **GPUIエコシステムとRust製デスクトップUI**: zed-industries/gpui（2,593スター）を基盤に、longbridge/gpui-kit（1,175スター）が75以上のUIコンポーネントを提供し、Ray-lea/Argus（11,510スター）がGPUI Kit製のタスクマネージャーとして最大のスターを獲得。フレームワーク・コンポーネント・実アプリの3層が同時にランクインしており、GPUIを中心としたエコシステムの広がりが見られる。（`zed-industries/gpui`、`longbridge/gpui-kit`、`Ray-lea/Argus`）
- **ローカルLLMの実行環境とツール**: magnitudedev/magnitude（4,978スター）はGPU・RAM・SSDにモデルを分散配置して日常のMacやPCで大規模モデルを動かす推論エンジン、AlexsJones/llmfit（1,813スター）はハードウェアで動くモデルを判定するツール、openai/codex（1,253スター）はターミナルで動くコーディングエージェントであり、ローカル環境でのLLM活用を支えるレイヤーが複数登場した。（`magnitudedev/magnitude`、`AlexsJones/llmfit`、`openai/codex`）
- **RustによるクロスプラットフォームUIフレームワーク**: longbridge/nsh（667スター）はiOS・Android・macOS・Windows・Linux・Webを単一ビルドでカバーするネイティブUIフレームワークで、GPUI系と合わせてRustでマルチプラットフォームのネイティブアプリを作る動きが複数存在する。（`longbridge/nsh`、`zed-industries/gpui`）
- **Windows向けシステムユーティリティ**: Ray-lea/Argus（11,510スター）はプロセス管理や性能監視を備えたモダンなタスクマネージャー、NORMAL-EX/LetRecovery（904スター）はWIM/ESD/ISO展開やバックアップに対応したシステム再インストールツールであり、Windowsの保守・診断を担う実用ツールが2件ランクインした。（`Ray-lea/Argus`、`NORMAL-EX/LetRecovery`）
- **軽量・高速を売りにするネイティブアプリ**: flectar/mail（1,112スター）はアイドル時約20MBのメモリ使用量を謳うメールクライアント、GeorgeXie2333/usque-app（915スター）はRust製MASQUEエンジンを持つCloudflare WARPクライアント、horizon-rust/horizon（3,257スター）はMinecraftをRustで書き直したクライアント/サーバーであり、既存ソフトウェアをRustで高性能化・軽量化する傾向が見られる。（`flectar/mail`、`GeorgeXie2333/usque-app`、`horizon-rust/horizon`）

### 補足的な観察

- スター数のトップはRay-lea/Argusの11,510で、2位のmagnitudedev/magnitude（4,978）に2倍以上の差をつけている
- longbridgeはgpui-kitとnshの2件をランクインさせており、Rust製UIフレームワークを複数展開する組織として目立つ
- cube-js/cube（87スター）は他と比べてスター数が1〜2桁少なく、セマンティックレイヤーという異色のカテゴリでランクインしている
- 中国語の説明文を持つリポジトリ（Ray-lea/Argus、NORMAL-EX/LetRecovery）が含まれ、中国語圏発のプロジェクトの存在感がうかがえる

### 言語分布

| Language | Repositories |
|---|---:|
| Rust | 12 |

## Repository一覧

### 1. [Ray-lea/Argus](https://github.com/Ray-lea/Argus)

> 现代 Windows 任务管理器 · A modern task manager for Windows, built with Rust and GPUI Kit.

- Language: Rust
- Stars: 26,089
- Forks: 887
- Stars in 1週間: 11,510
- Category: システムユーティリティ
- Keywords: `タスクマネージャー` `Windows` `Rust` `GPUI` `システム監視` `プロセス管理`
- Summary source: README

#### README要約

- RustとGPUI Kitで構築された、高速でモダンなWindows向けタスクマネージャー。
- プロセス管理、性能監視、履歴の振り返り、ファイル占有の特定、ポート接続の確認などの機能を備える。
- システムの状態を詳細に把握したいWindowsユーザーや、パフォーマンスの問題を診断したい開発者・パワーユーザー向け。
- Windows 10 22H2以降とDirectX 11対応グラフィックスが必要で、GitHub Releasesまたは公式サイトから入手できる。

---

### 2. [zed-industries/gpui](https://github.com/zed-industries/gpui)

> A GPU-accelerated, open-source UI framework for Rust that combines immediate and retained modes. 🚀

- Language: Rust
- Stars: 7,762
- Forks: 351
- Stars in 1週間: 2,593
- Category: UIフレームワーク
- Keywords: `Rust` `GPU加速` `UIフレームワーク` `クロスプラットフォーム` `Zed` `Apache-2.0`
- Summary source: README

#### README要約

- ZedとDeltaの開発者による、Rust向けのGPUアクセラレーテッドUIフレームワークです。
- 各プラットフォームのグラフィックスAPI（Metal、DirectX 11、wgpu、WebAssembly）で直接描画し、FlexboxレイアウトとTailwind風のスタイリングを提供します。
- macOS、Windows、Linux、FreeBSD、ブラウザ（WebAssembly）で動作し、Zedエディタなどの本番環境で実績があります。
- pre-1.0のため破壊的API変更の可能性があり、最新の安定版Rustが必要です。Webのマルチスレッドビルドにはnightly Rustが必要です。

---

### 3. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

> Open source inference engine that spreads models across your GPU, RAM, and SSD so they run on everyday Macs and PCs. Works on Apple Silicon, NVIDIA, AMD, Intel, or just a CPU.

- Language: Rust
- Stars: 22,335
- Forks: 1,850
- Stars in 1週間: 4,978
- Category: ローカルLLM推論エンジン
- Keywords: `ローカルLLM` `推論エンジン` `MoE` `SSDストリーミング` `Rust` `Apache 2.0`
- Summary source: README

#### README要約

- GPU・RAM・SSDにモデルを分散配置し、日常のMacやPCで大規模なオープンモデルを動かすオープンソース推論エンジン。
- MoEモデルのエキスパートをVRAM・RAM・NVMe SSDに階層化し、先読みプリフェッチとチップ別自動カーネル最適化で高速化する。
- Apple Silicon、NVIDIA、AMD、Intel、CPUのみの環境に対応し、PiやCodexなどのエージェントとワンクリック連携、OpenAI互換APIも提供。
- macOS・Windows・Linux向けインストーラーやCLI・Dockerで導入でき、Apache 2.0の無料ソフトウェアだが0.3.21/0.3.22からのアプリ内更新は失敗するため再インストールが必要。

---

### 4. [horizon-rust/horizon](https://github.com/horizon-rust/horizon)

> Minecraft 26.3 rewritten in Rust.

- Language: Rust
- Stars: 15,250
- Forks: 2,548
- Stars in 1週間: 3,257
- Category: ゲームエンジン
- Keywords: `Minecraft` `Rust` `ゲームクライアント` `マルチプレイヤー` `MOD` `オープンソース`
- Summary source: README

#### README要約

- Minecraft 26.3をRustでゼロから書き直したオープンソースのゲームクライアントおよびサーバーソフトウェアです。
- 既存のワールドやサーバーでそのままプレイでき、独自のMODシステムやシェーダーパック、高パフォーマンスな専用サーバー機能を備えています。
- Minecraft: Java Editionのプレイヤーや、Rust製の高性能なゲームサーバーを運用したいユーザー、MOD開発者を対象としています。
- 利用には正規のMinecraft: Java Edition（バージョン26.3）が必要で、Windows、macOS、Linux環境で動作します。

---

### 5. [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit)

> Hundreds of models & providers. One command to find what runs on your hardware.

- Language: Rust
- Stars: 41,555
- Forks: 2,735
- Stars in 1週間: 1,813
- Category: LLMハードウェア適合判定ツール
- Keywords: `LLM` `ハードウェア検出` `量子化` `TUI` `Rust` `GPUクラスタ`
- Summary source: README

#### README要約

- ハードウェアで快適に動作するオープンソースLLMを判定するRust製ターミナルツール。
- CPU・RAM・GPU・VRAMを自動検出し、量子化形式別にメモリ使用量と速度を推定してモデルをスコアリングする。
- ローカルLLMを動かしたい開発者や、GPUクラスタでのモデル配置を計画する運用者向け。
- Homebrew・WinGet・uv・Dockerなどで導入可能で、TUI・CLI・Web UI・REST APIの各モードを備える。

---

### 6. [flectar/mail](https://github.com/flectar/mail)

> Built from the ground up for speed. Flectar Mail delivers native performance, instant startup, and about 20 MB of private memory at idle.

- Language: Rust
- Stars: 5,071
- Forks: 321
- Stars in 1週間: 1,112
- Category: メールクライアント
- Keywords: `Rust` `ネイティブアプリ` `軽量` `オフライン対応` `プライバシー` `AGPLv3`
- Summary source: README

#### README要約

- Flectar Mailは、メール・カレンダー・連絡先を統合したRust製の軽量ネイティブクライアントです。
- ローカルファースト設計で即座に起動し、アイドル時のメモリ使用量は約20MBと、一般的なWebベースのメールクライアントより大幅に少なく設計されています。
- GmailやOutlook、IMAP/POP3/SMTP/JMAP/CalDAV/CardDAVに対応し、プライバシー重視の設定やOpenPGP暗号化、オフライン利用を求めるユーザーに適しています。
- AGPLv3ライセンスで提供され、Windows/macOS/Linux/Android/iOS（サイドロード）に対応。HTMLレンダリングには実験的なRust製エンジンを使用しているため、複雑なメールの表示に互換性の問題が残る場合があります。

---

### 7. [openai/codex](https://github.com/openai/codex)

> Coding agent that runs in your terminal

- Language: Rust
- Stars: 139,071
- Forks: 22,001
- Stars in 1週間: 1,253
- Category: AIコーディングツール
- Keywords: `OpenAI` `Codex` `CLI` `コーディングエージェント` `Rust` `ターミナル`
- Summary source: README

#### README要約

- OpenAIが提供する、ローカル環境で動作するコーディングエージェント「Codex CLI」です。
- ターミナル上で動作し、コードの生成や編集を支援します。VS CodeなどのIDE拡張やデスクトップアプリ、クラウド版（Codex Web）も提供されています。
- ChatGPTの有料プラン（Plus, Pro, Business等）のユーザー、またはAPIキーを持つ開発者が対象です。
- curlやnpm、Homebrewなどでインストール可能です。利用にはChatGPTアカウントでのサインイン、またはAPIキーの設定が必要です。

---

### 8. [longbridge/gpui-kit](https://github.com/longbridge/gpui-kit)

> Rust GUI components for building fantastic cross-platform desktop application by using GPUI.

- Language: Rust
- Stars: 23,453
- Forks: 1,470
- Stars in 1週間: 1,175
- Category: GUIフレームワーク
- Keywords: `Rust` `GPUI` `デスクトップアプリ` `UIコンポーネント` `クロスプラットフォーム` `WebAssembly`
- Summary source: README

#### README要約

- RustとGPUIで高性能なクロスプラットフォームデスクトップアプリを構築するための包括的なUIフレームワーク。
- 75以上のコンポーネント、WebAssembly対応、AccessKitアクセシビリティ、UI統合テスト、データテーブルやコードエディタなどを備える。
- 商用アプリLongbridge Proで実運用されており、実務的なデスクトップアプリ開発や独自デザインシステム構築に適する。
- Cargoでgpui-kit = "1"を依存に追加して利用し、ライセンスはApache-2.0、ドキュメントはCC BY 4.0で提供される。

---

### 9. [cube-js/cube](https://github.com/cube-js/cube)

> 📊 Cube Core is open-source semantic layer for AI, BI and embedded analytics

- Language: Rust
- Stars: 21,502
- Forks: 2,243
- Stars in 1週間: 87
- Category: セマンティックレイヤー
- Keywords: `セマンティックレイヤー` `BI` `AIエージェント` `SQL` `キャッシュ` `ヘッドレス`
- Summary source: README

#### README要約

- Cube Coreは、メトリクスやディメンションをコードで一元定義し、SQL/REST/GraphQL API経由でBIツールやAIエージェントに提供するオープンソースのセマンティックレイヤーです。
- SnowflakeやBigQueryなどあらゆるSQLデータソースに対応し、組み込みのリレーショナルキャッシュエンジンによりサブ秒のレイテンシと高い同時実行性を実現します。
- 独自の分析体験を構築したい開発者や、AIエージェントにガバナンスの効いたデータ基盤を提供したいチームに適しています。
- Dockerで手軽に起動できますが、開発モードは認証をバイパスするため、本番環境やインターネットへの公開は厳禁です。

---

### 10. [GeorgeXie2333/usque-app](https://github.com/GeorgeXie2333/usque-app)

> Unofficial Cloudflare WARP MASQUE Client for Windows, macOS, Linux and Android: system VPN, SOCKS5 and HTTP proxy over MASQUE, with chain proxy and routing rules.

- Language: Rust
- Stars: 1,872
- Forks: 304
- Stars in 1週間: 915
- Category: VPNクライアント
- Keywords: `Cloudflare WARP` `MASQUE` `VPN` `SOCKS5` `チェーンプロキシ` `Rust`
- Summary source: README

#### README要約

- Windows、macOS、Linux、Android/Android TV向けの非公式Cloudflare WARP MASQUEクライアントで、Flutter製UIとRust製MASQUEエンジンを備える。
- システムVPN（TUN）、SOCKS5、HTTPプロキシを1つのWARP接続で共用でき、OpenVPNやWireGuard等へのチェーンプロキシ、ルーティングルール、広告ブロック、DoH/DoTによる暗号化DNSに対応する。
- WARPを多プラットフォームで柔軟に使いたいユーザー向けで、エンドポイントサブスクリプション、プロファイルによる設定切替、ネットワーク診断機能を提供する。
- GitHub Releasesから公式パッケージを入手しSHA-256で検証すること。プレ1.0のため自己署名証明書による警告が出るが、セキュリティ機能を無効化して回避してはならない。MITライセンス。

---

### 11. [longbridge/nsh](https://github.com/longbridge/nsh)

> Native Shell is a native UI framework for iOS, Android, macOS, Windows, Linux and the web, built in Rust.

- Language: Rust
- Stars: 5,096
- Forks: 439
- Stars in 1週間: 667
- Category: クロスプラットフォームUIフレームワーク
- Keywords: `Rust` `ネイティブUI` `クロスプラットフォーム` `TSX` `iOS/Android` `nshm`
- Summary source: README

#### README要約

- Rust製のネイティブUIフレームワークで、iOS、Android、macOS、Windows、Linux、Web向けに一度のビルドでネイティブアプリを構築できる。
- TSXまたはRustで記述し、各プラットフォームのネイティブビューでレンダリング。nshmクレートでRust拡張が可能で、署名付きパッケージによるランタイムモジュール配信とサンドボックス実行をサポート。
- ネイティブアプリ開発者、既存アプリへの組み込み、AI生成UIの実装、プラグインシステムの構築に適している。
- nsh CLIをインストールし、nsh initでプロジェクト作成。iOS 15+、Android 8+、macOS 14+、Windows 10 1809+、GTK 4.14+が必要。

---

### 12. [NORMAL-EX/LetRecovery](https://github.com/NORMAL-EX/LetRecovery)

> 一款免费开源的 Windows 系统重装工具

- Language: Rust
- Stars: 3,848
- Forks: 407
- Stars in 1週間: 904
- Category: システム再インストールツール
- Keywords: `Windows` `システム再インストール` `Rust` `WinPE` `バックアップ` `BitLocker`
- Summary source: README

#### README要約

- Windows 7〜11およびWinPE環境で動作する、非商用利用に限定したソース公開のWindowsシステム再インストールツール。
- WIM/ESD/SWM/GHO/ISO形式のイメージ展開、システムバックアップ、Aria2によるオンラインダウンロード、BitLocker暗号化ドライブの解除、ドライバ注入や無人インストール設定などの機能を備える。
- システムの再インストールやバックアップ、パーティション操作、パスワードリセットなどを行いたいWindowsユーザーおよび保守担当者向け。
- PolyForm Noncommercial 1.0.0ライセンスで商用利用は禁止。管理者権限が必要で、インストール時は対象パーティションがフォーマットされるため事前のデータバックアップが必須。また、同名の偽リポジトリがマルウェアを配布しているため、公式のNORMAL-EX/LetRecoveryからのみ入手すること。

---
