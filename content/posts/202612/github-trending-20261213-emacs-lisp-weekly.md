+++
title = 'GitHub Trending 1週間レポート (emacs-lisp) - 2026/12/13'
date = 2026-12-13T09:00:32.740Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'emacs-lisp']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月13日 9:00:32
- Language: emacs-lisp
- Date range: 1週間
- 対象リポジトリ数: 7
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/emacs-lisp?since=weekly)

## 今回のTrendingの傾向

> Emacs Lisp関連リポジトリが独占し、AIエージェント統合やエッジAI向けハードウェアなど新興テーマと定番ツールが混在するランキング

- 一覧の全7件がEmacs Lispを言語としており、Emacsエコシステム関連のプロジェクトで構成されている
- AI関連の新規プロジェクトが2件登場：エッジAI向けNPU（google-coral/coralnpu）とEmacs内AIエージェント統合（xenodium/agent-shell）
- Google発のリポジトリが2件含まれ、コーディング規約（google/styleguide）とオープンソースハードウェア（google-coral/coralnpu）という異なる領域をカバー
- Magitやlsp-mode、Doom Emacsなど定番のEmacsツールが継続的にスターを獲得している
- 期間中スター数はgoogle/styleguideの49が最多で、melpa/melpaの3が最少と差が大きい

### 主なテーマ

- **AIと開発環境の融合**: xenodium/agent-shellはACP経由で26種類以上のAIエージェントをEmacsバッファから直接利用可能にし、google-coral/coralnpuはRISC-VベースのオープンソースML推論アクセラレータIPとしてエッジAIを支える。いずれもAIを開発ワークフローやハードウェアに組み込む動きを示す。（`xenodium/agent-shell`、`google-coral/coralnpu`）
- **Emacsパッケージエコシステムの基盤**: melpa/melpaは最大級のEmacsパッケージアーカイブとして自動ビルドと定期更新を提供し、magit/magitはEmacs内で完結するGit porcelainとして定番の地位を維持している。どちらもEmacsユーザーにとって不可欠なインフラ的ツール。（`melpa/melpa`、`magit/magit`）
- **モダンなEmacs開発体験の構築**: doomemacs/coreはstraight.elベースの宣言的パッケージ管理とevil-mode、LSP統合を備えた設定フレームワークで、emacs-lsp/lsp-modeはLSP v3.14の全機能をサポートするクライアントとしてIDE的体験を提供する。両者は高速で再現性のある現代的Emacs環境を実現する。（`doomemacs/core`、`emacs-lsp/lsp-mode`）
- **大規模プロジェクトの標準化と規約**: google/styleguideはC++、Java、Python、Goなど多数の言語のコーディングスタイルガイドとエディタ設定を提供し、Google発オープンソースプロジェクトの一貫性を支える。外部貢献は受け付けず、参照用の規約集として機能している。（`google/styleguide`）

### 補足的な観察

- 言語分布はEmacs Lispが100%を占め、他言語のリポジトリは一件も含まれていない
- 期間中スター数の上位はgoogle/styleguide（49）、doomemacs/core（17）、google-coral/coralnpu（15）の順で、Google関連が2件ランクイン
- magit/magitはメンテナーが2027年初頭まで長期休暇中と案内されており、継続的なスター獲得とメンテナンス体制の乖離が見られる
- google-coral/coralnpuは言語がEmacs Lispと分類されているが、実際はハードウェアアクセラレータIPであり、分類と内容にずれがある

### 言語分布

| Language | Repositories |
|---|---:|
| Emacs Lisp | 7 |

## Repository一覧

### 1. [google/styleguide](https://github.com/google/styleguide)

> Style guides for Google-originated open-source projects

- Language: Emacs Lisp
- Stars: 39,940
- Forks: 12,909
- Stars in 1週間: 49
- Category: コーディング規約
- Keywords: `スタイルガイド` `Google` `コーディング規約` `多言語対応` `エディタ設定` `ライセンス`
- Summary source: README

#### README要約

- Google発のオープンソースプロジェクト向けに、各言語のコーディングスタイルガイドをまとめたリポジトリです。
- C++、Java、Python、Go、JavaScriptなど多数の言語のガイドへのリンクと、EmacsやVimなどのエディタ設定ファイルを提供します。
- Google発のプロジェクトを修正する開発者や、一貫したコーディング規約を参照したい開発者が対象です。
- 外部からの貢献は受け付けておらず、ガイドはCC-By 3.0、コードサンプルはApache 2.0ライセンスです。

---

### 2. [melpa/melpa](https://github.com/melpa/melpa)

> Recipes and build machinery for the biggest Emacs package repo

- Language: Emacs Lisp
- Stars: 2,991
- Forks: 2,856
- Stars in 1週間: 3
- Category: パッケージリポジトリ
- Keywords: `Emacs` `package.el` `パッケージ管理` `レシピ` `自動ビルド` `MELPA Stable`
- Summary source: README

#### README要約

- MELPAはpackage.el互換のEmacs Lispパッケージを集めた大規模なパッケージアーカイブである。
- シンプルなレシピに基づき、サーバー上で上流のソースコードからパッケージを自動ビルドし、一日を通して定期的に更新される。
- Emacs 24.1以降のユーザーがpackage-archivesにMELPAを追加してパッケージを閲覧・インストールする用途を想定している。
- 利用にはinit.elへの設定追加とpackage-refresh-contentsの実行が必要で、安定版は別アーカイブのMELPA Stableとして提供される。

---

### 3. [google-coral/coralnpu](https://github.com/google-coral/coralnpu)

> A machine learning accelerator core designed for energy-efficient AI at the edge.

- Language: Emacs Lisp
- Stars: 2,756
- Forks: 392
- Stars in 1週間: 15
- Category: AIアクセラレータ
- Keywords: `NPU` `RISC-V` `機械学習` `エッジAI` `オープンソース` `SoC`
- Summary source: README

#### README要約

- Coral NPUは、Google Researchが設計したオープンソースのML推論用ハードウェアアクセラレータIPです。
- 32ビットRISC-Vアーキテクチャを基盤とし、行列・ベクトル（SIMD）・スカラーの3つのプロセッサコンポーネントが連携して動作します。
- ヒアラブル、ARグラス、スマートウォッチなどのウェアラブルデバイス向け超低電力SoCへの統合を対象としています。
- ビルドにはBazel 9.1.0とPython 3.9-3.13が必要で、CocotbやUVMによる検証環境が用意されています。

---

### 4. [xenodium/agent-shell](https://github.com/xenodium/agent-shell)

> Brings your favorite AI agents to Emacs, keeping you at home: familiar buffers and bindings, no terminal emulation. Powered by ACP.

- Language: Emacs Lisp
- Stars: 2,149
- Forks: 278
- Stars in 1週間: 14
- Category: 開発ツール
- Keywords: `Emacs` `AIエージェント` `ACP` `コーディング支援` `MELPA` `統合開発環境`
- Summary source: README

#### README要約

- Emacs上でお気に入りのAIエージェントを動作させるためのシェル環境を提供するパッケージ。
- ACP（Agent Client Protocol）を介して26種類以上のAIエージェントと通信し、ターミナルエミュレーションなしでEmacsのバッファとキーバインドをそのまま利用可能。
- EmacsユーザーがClaude、Gemini、CodexなどのAIコーディングエージェントを統合して開発作業を行う際に使用。
- MELPAからインストール可能で、別途acp.elパッケージが必要。バグ報告はGitHub Issuesへ。

---

### 5. [magit/magit](https://github.com/magit/magit)

> It's Magit! A Git Porcelain inside Emacs.

- Language: Emacs Lisp
- Stars: 7,269
- Forks: 882
- Stars in 1週間: 6
- Category: Gitクライアント
- Keywords: `Emacs` `Git` `porcelain` `バージョン管理` `Emacs Lisp` `インターフェース`
- Summary source: README

#### README要約

- MagitはEmacsパッケージとして実装されたGitバージョン管理システムのインターフェースです。
- 完全なGit porcelainを目指しており、経験豊富なGitユーザーでも日常のバージョン管理タスクのほぼ全てをEmacs内から直接実行できます。
- EmacsユーザーがGitクライアントとして利用するもので、視覚的なウォークスルーや動画などの入門資料が用意されています。
- MELPAやNonGNU ELPAからインストール可能ですが、メンテナーが2027年初頭まで長期休暇中のため、小さな問題は来年まで待つよう案内されています。

---

### 6. [doomemacs/core](https://github.com/doomemacs/core)

> An Emacs framework for the stubborn martian hacker

- Language: Emacs Lisp
- Stars: 22,862
- Forks: 3,136
- Stars in 1週間: 17
- Category: Emacs設定フレームワーク
- Keywords: `Emacs` `設定フレームワーク` `evil-mode` `straight.el` `LSP` `モジュール式`
- Summary source: README

#### README要約

- Doom Emacsは、GNU Emacs向けの設定フレームワークで、起動・実行時の高速性と再現性のあるパッケージ管理を重視している。
- straight.elベースの宣言的パッケージ管理、モジュール式の設定構造、evil-modeによるVimエミュレーション、LSP統合、多数の言語・ツール対応を備える。
- Vim出身者やEmacs愛好家など、自分好みにカスタマイズ可能な高性能なEmacs環境を求めるユーザーに適している。
- GNU Emacs 27.1〜31.1、Git 2.23以上、ripgrep 11.0以上が必要で、git clone後にbin/doom installで導入し、doom doctorで依存関係を確認できる。

---

### 7. [emacs-lsp/lsp-mode](https://github.com/emacs-lsp/lsp-mode)

> Emacs client/library for the Language Server Protocol

- Language: Emacs Lisp
- Stars: 5,143
- Forks: 988
- Stars in 1週間: 7
- Category: Emacs LSPクライアント
- Keywords: `Emacs` `LSP` `Language Server Protocol` `IDE` `コード補完` `開発環境`
- Summary source: README

#### README要約

- Emacs向けのLanguage Server Protocol（LSP）クライアント/ライブラリで、IDEのような開発体験を提供する。
- LSP v3.14の全機能をサポートし、非同期処理、リアルタイム診断、補完、コードナビゲーションなどを実現する。
- company、flycheck、projectileなどの人気Emacsパッケージと連携し、多様な言語サーバーに対応する。
- 追加パッケージがあれば自動的にアップグレードされ、すぐに使える設定で導入が容易。

---
