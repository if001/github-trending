+++
title = 'GitHub Trending 1週間レポート (emacs-lisp) - 2026/11/29'
date = 2026-11-29T01:55:05.090Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'emacs-lisp']
+++

# GitHub Trending レポート

- 取得日時: 2026年11月29日 1:55:05
- Language: emacs-lisp
- Date range: 1週間
- 対象リポジトリ数: 9
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/emacs-lisp?since=weekly)

## 今回のTrendingの傾向

> Emacs Lisp関連リポジトリが中心で、エディタ基盤・パッケージ管理・AI連携・ハードウェアIPまで幅広い用途が並んでいる

- 一覧の全9件がEmacs Lisp扱いで、Emacs本体、MELPA、Doom Emacs、Magit関連ライブラリなどエコシステムの中核が目立つ
- dakra/ghostel と xenodium/agent-shell は、どちらもEmacs内の作業環境を強化する方向性だが、前者はターミナル統合、後者はAIエージェント統合を狙っている
- doomemacs/core と doomemacs/modules が同時に入っており、設定フレームワークと公式モジュール群の両方に関心が集まっている
- google/styleguide と google-coral/coralnpu のように、言語分類上はEmacs Lispだが実務用途はコーディング規約やAIアクセラレータという異色の存在も含まれる
- starsDuringPeriodは google/styleguide の42が最大で、次いで doomemacs/core の22、xenodium/agent-shell の20、google-coral/coralnpu の16、dakra/ghostel の12と続く

### 主なテーマ

- **Emacs基盤とパッケージエコシステム**: GNU Emacs本体のミラー、最大級のパッケージリポジトリであるMELPA、Magitのメニュー基盤であるtransientが並び、Emacsの中核インフラへの関心がうかがえる。（`emacs-mirror/emacs`、`melpa/melpa`、`magit/transient`）
- **Emacs内作業環境の強化**: ghostelはlibghosttyベースの高機能ターミナルをEmacsに持ち込み、agent-shellはACP経由で複数のAIエージェントをEmacsバッファから操作できるようにするなど、Emacs内で完結する作業環境を広げる動きがある。（`dakra/ghostel`、`xenodium/agent-shell`）
- **Doom Emacsによる設定のフレームワーク化**: doomemacs/coreが高速起動、宣言的パッケージ管理、evil-mode、LSP統合を提供し、doomemacs/modulesが公式モジュール群を補完しており、個人設定をフレームワークとして組み立てる需要が見える。（`doomemacs/core`、`doomemacs/modules`）
- **Google発の規約・ハードウェア関連プロジェクト**: google/styleguideは多言語のコーディング規約を集約し、google-coral/coralnpuはRISC-VベースのエッジAI向けNPU IPを提供しており、Emacs関連中心の一覧の中でもGoogle発プロジェクトが目立つ。（`google/styleguide`、`google-coral/coralnpu`）

### 補足的な観察

- 言語分布は入力上すべてEmacs Lispで、特定言語のエコシステムに強く偏った一覧になっている
- starsDuringPeriodの上位は google/styleguide(42)、doomemacs/core(22)、xenodium/agent-shell(20) で、実用ツールだけでなく規約文書やAI連携にも関心が分散している
- magit/transient は0、melpa/melpa と doomemacs/modules は1と低めで、知名度の高い基盤系でも今期の伸びは限定的なものがある
- emacs-mirror/emacs が6にとどまる一方で、周辺ツールやフレームワークの方が伸びているため、本体より周辺エコシステムへの注目が相対的に強い

### 言語分布

| Language | Repositories |
|---|---:|
| Emacs Lisp | 9 |

## Repository一覧

### 1. [dakra/ghostel](https://github.com/dakra/ghostel)

> Terminal emulator powered by libghostty

- Language: Emacs Lisp
- Stars: 1,181
- Forks: 80
- Stars in 1週間: 12
- Category: Emacsターミナルエミュレータ
- Keywords: `Emacs` `ターミナル` `libghostty` `VTエミュレータ` `シェル統合` `MELPA`
- Summary source: README

#### README要約

- Ghostelは、Ghostty端末のVTエンジンであるlibghostty-vtを基盤とするEmacs用ターミナルエミュレータです。
- 同期出力、トゥルーカラー、Kittyキーボード・グラフィックスプロトコル、ハイパーリンク、デスクトップ通知などをサポートし、bash/zsh/fish/nushellのシェル統合も標準で動作します。
- Emacs上で高機能なターミナルを使いたいユーザー向けで、eshell連携、compile実行、consultやevilとの統合などの拡張機能も同梱されています。
- Emacs 28.1以降と動的モジュール対応が必要で、MELPAからインストール可能。初回利用時にビルド済みネイティブモジュールのダウンロードを提案され、ツールチェーンは不要です。

---

### 2. [emacs-mirror/emacs](https://github.com/emacs-mirror/emacs)

> Mirror of GNU Emacs

- Language: Emacs Lisp
- Stars: 5,261
- Forks: 1,430
- Stars in 1週間: 6
- Category: テキストエディタ
- Keywords: `GNU Emacs` `Emacs Lisp` `テキストエディタ` `拡張可能` `GPL` `ビルドシステム`
- Summary source: README

#### README要約

- GNU Emacsのバージョン32.0.50を収録したソースツリーであり、拡張可能でカスタマイズ可能な自己文書化リアルタイム表示エディタです。
- C言語によるコア（src）とEmacs Lispによる大部分の機能（lisp）で構成され、入力メソッド、ユーティリティ、ドキュメント、テストなどのサブディレクトリを含みます。
- Emacsをビルド・インストールする開発者やユーザーを対象とし、INSTALL、etc/NEWS、etc/PROBLEMS、CONTRIBUTEなどの文書が案内役を務めます。
- ビルドにはconfigureスクリプトとmakeを使用し、非Posixプラットフォームでは追加ツールが必要です。バグ報告はM-x report-emacs-bugまたはbug-gnu-emacs@gnu.orgへ。

---

### 3. [melpa/melpa](https://github.com/melpa/melpa)

> Recipes and build machinery for the biggest Emacs package repo

- Language: Emacs Lisp
- Stars: 2,989
- Forks: 2,847
- Stars in 1週間: 1
- Category: パッケージリポジトリ
- Keywords: `Emacs` `package.el` `レシピ` `自動ビルド` `MELPA Stable` `Emacs Lisp`
- Summary source: README

#### README要約

- MELPAはpackage.el互換のEmacs Lispパッケージを集めた大規模なパッケージリポジトリである。
- レシピに基づき上流のソースコードからサーバー上で自動ビルドし、1日に複数回パッケージを更新する。
- Emacsユーザーがパッケージをインストールする用途と、開発者がレシピをプルリクエストで提出してパッケージを追加する用途に対応する。
- 利用にはEmacs 24.1以降が必要で、init.elにpackage-archivesへの追加設定を行い、M-x package-list-packagesで利用を開始する。

---

### 4. [google/styleguide](https://github.com/google/styleguide)

> Style guides for Google-originated open-source projects

- Language: Emacs Lisp
- Stars: 39,887
- Forks: 12,920
- Stars in 1週間: 42
- Category: コーディング規約
- Keywords: `スタイルガイド` `Google` `コーディング規約` `多言語対応` `エディタ設定` `ライセンス`
- Summary source: README

#### README要約

- Google発のオープンソースプロジェクト向けに、コードの一貫性を保つためのスタイルガイドをまとめたリポジトリです。
- C++、Java、Python、Go、JavaScriptなど多数の言語のガイドへのリンクと、EmacsやVimなどのエディタ設定ファイルを提供します。
- Google発のプロジェクトを修正する開発者や、コーディング規約の参考にしたい開発者が対象です。
- 外部からの貢献は受け付けておらず、ガイドはCC-By 3.0、コードサンプルはApache 2.0ライセンスです。

---

### 5. [magit/transient](https://github.com/magit/transient)

> Transient commands

- Language: Emacs Lisp
- Stars: 892
- Forks: 76
- Stars in 1週間: 0
- Category: Emacs拡張ライブラリ
- Keywords: `Emacs Lisp` `Magit` `コマンドメニュー` `キーボード駆動UI` `引数管理` `MELPA`
- Summary source: README

#### README要約

- Magitのキーボード駆動メニューを実装するために使われているEmacs Lispライブラリで、他パッケージでも同様のメニューを作れるよう独立配布されている。
- 引数の状態表示、モーダルなキーバインド管理、コンテキストに応じたUI、ウィザード形式の対話的フォーム構成、履歴と永続化、CLIプログラム制御用の引数レンダリングを提供する。
- 多数のオプションや依存関係を持つ複雑なコマンドを扱うEmacsユーザーおよび、同様のメニューを自パッケージに実装したい開発者が対象。
- GNU ELPAやMELPAから入手可能だが、作者が2027年初頭まで長期休養中のためIssue trackerはロックされており、小さな問題は翌年まで待つよう求められている。

---

### 6. [xenodium/agent-shell](https://github.com/xenodium/agent-shell)

> Brings your favorite AI agents to Emacs, keeping you at home: familiar buffers and bindings, no terminal emulation. Powered by ACP.

- Language: Emacs Lisp
- Stars: 2,112
- Forks: 271
- Stars in 1週間: 20
- Category: Emacs拡張
- Keywords: `Emacs` `AIエージェント` `ACP` `Emacs Lisp` `MELPA` `LLM`
- Summary source: README

#### README要約

- お気に入りのAIエージェントをEmacs内で利用できるようにするEmacs Lisp製パッケージ。
- ACP（Agent Client Protocol）を介してacp.el経由でエージェントと通信し、ターミナルエミュレーションなしで使い慣れたバッファとキーバインドで操作できる。
- Claude Agent、Codex、Gemini CLI、GitHub Copilotなど25種類のACP対応エージェントをEmacsから使いたいユーザー向け。
- MELPAからインストール可能で、サイドバーや通知、セッション管理など多数の拡張パッケージがコミュニティにより提供されている。

---

### 7. [doomemacs/core](https://github.com/doomemacs/core)

> An Emacs framework for the stubborn martian hacker

- Language: Emacs Lisp
- Stars: 22,851
- Forks: 3,139
- Stars in 1週間: 22
- Category: Emacs設定フレームワーク
- Keywords: `Emacs` `設定フレームワーク` `evil-mode` `straight.el` `LSP` `モジュール式`
- Summary source: README

#### README要約

- Doom Emacsは、GNU Emacs向けの設定フレームワークで、起動・実行時の高速性と再現性のあるパッケージ管理を重視しています。
- straight.elベースの宣言的パッケージ管理、約150のオプションモジュール、evil-modeによるVimエミュレーション、LSP統合、多くの言語・ツール対応を備えます。
- Vim出身者や自分の設定の基盤を求めるEmacsユーザー、Emacs愛好家の学習用途を対象としています。
- 導入はgit clone後にbin/doom installを実行し、Emacs 27.1〜31.1、Git、ripgrepが必要で、doom doctorで不足依存を確認できます。

---

### 8. [google-coral/coralnpu](https://github.com/google-coral/coralnpu)

> A machine learning accelerator core designed for energy-efficient AI at the edge.

- Language: Emacs Lisp
- Stars: 2,730
- Forks: 385
- Stars in 1週間: 16
- Category: AIアクセラレータ
- Keywords: `NPU` `RISC-V` `機械学習推論` `エッジAI` `オープンソースIP` `ウェアラブル`
- Summary source: README

#### README要約

- Coral NPUはGoogle Researchが設計したオープンソースの機械学習推論用ハードウェアアクセラレータIPである。
- 32ビットRISC-V ISAを基盤とし、行列・ベクトル（SIMD）・スカラーの3つのプロセッサコンポーネントが連携して動作する。
- ヒアラブル、ARグラス、スマートウォッチなどのウェアラブルデバイス向け超低電力SoCへの統合を対象としている。
- ビルドにはBazel 8.6.0とPython 3.9〜3.13が必要で、CocotbやUVMによる検証環境が用意されている。

---

### 9. [doomemacs/modules](https://github.com/doomemacs/modules)

> Official module library for Doom Emacs

- Language: Emacs Lisp
- Stars: 70
- Forks: 52
- Stars in 1週間: 1
- Category: Emacs設定フレームワーク
- Keywords: `Doom Emacs` `Emacs Lisp` `モジュール` `スターターキット` `設定管理` `gitサブモジュール`
- Summary source: README

#### README要約

- Doom Emacsの公式モジュールライブラリで、Emacs設定の基盤となるスターターキットを提供する。
- 多様なプログラミング言語やツール、OS向けの事前設定、パッケージ間の相互運用性の問題修正、最適化、妥当なデフォルト設定を行う。
- Doom Emacsの作者とコアメンテナーによって厳選されており、Doom Emacsユーザーが自分の設定を構築する際の土台として利用する。
- Doom core v3リリースまではdoomemacs/coreのgitサブモジュールとして存在し、直接インストールは不要。各モジュールのドキュメントはM-x doom/help-modulesで参照可能。

---
