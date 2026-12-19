+++
title = 'GitHub Trending 1週間レポート (emacs-lisp) - 2026/12/19'
date = 2026-12-19T23:45:50.764Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'emacs-lisp']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月19日 23:45:50
- Language: emacs-lisp
- Date range: 1週間
- 対象リポジトリ数: 11
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/emacs-lisp?since=weekly)

## 今回のTrendingの傾向

> Emacs Lisp製リポジトリが一覧を独占し、AIエージェント連携やターミナル、ウィンドウ管理などEmacsを生活基盤化する動きが目立つ

- 一覧の11件すべてがEmacs Lisp表記で、Emacs関連プロジェクトが中心となっている
- xenodium/agent-shellが28スターで最多であり、ACP経由で26種類のAIエージェントに対応する点が注目されている
- dakra/ghostelやthkoch2001/rauなど、Emacs内でターミナルやウィンドウ管理まで完結させる試みが複数ある
- doomemacs/core、magit/magit、emacs-lsp/lsp-modeなど定番基盤も継続してスターを集めている
- google/styleguideやgoogle-coral/coralnpuのように言語分類上はEmacs Lispだが、実態は別領域のプロジェクトも混在している

### 主なテーマ

- **EmacsへのAIエージェント統合**: xenodium/agent-shellがACPを介してClaude Agent、Codex、Gemini CLI、GitHub Copilotなど26種類のエージェントと連携し、28スターで一覧最多。EmacsをAIコーディングの操作面にする需要がうかがえる。（`xenodium/agent-shell`）
- **Emacs内での作業環境の完結**: dakra/ghostelはlibghosttyベースの高機能ターミナルをEmacsに持ち込み、thkoch2001/rauはEmacs LispとRiverでWaylandウィンドウ管理を行う。端末やウィンドウ操作までEmacsに寄せる傾向が見られる。（`dakra/ghostel`、`thkoch2001/rau`）
- **成熟したEmacs基盤の継続的な支持**: doomemacs/coreが16スター、magit/magitが6スター、emacs-lsp/lsp-modeが1スター、melpa/melpaが5スターと、設定フレームワーク、Git、LSP、パッケージ供給網という基盤層が安定的に支持されている。（`doomemacs/core`、`magit/magit`、`emacs-lsp/lsp-mode`、`melpa/melpa`）
- **Emacsディストリビューションと本体エコシステム**: syl20bnr/spacemacsとemacs-mirror/emacsが並び、コミュニティ主導の配布形態とGNU Emacs本体の双方に関心が向いている。spacemacsはEmacsとVimの操作統合を掲げ、本体ミラーはバージョン32系のソースを提供する。（`syl20bnr/spacemacs`、`emacs-mirror/emacs`）
- **言語分類上のEmacs Lispに混在する非Emacsプロジェクト**: google/styleguideはコーディング規約集、google-coral/coralnpuはRISC-VベースのエッジAIアクセラレータIPであり、説明内容はEmacs向けではない。ただし一覧上はいずれもEmacs Lispとして分類され、16〜25スターを集めている。（`google/styleguide`、`google-coral/coralnpu`）

### 補足的な観察

- スター数はxenodium/agent-shellの28が最大で、次いでgoogle/styleguideの25、dakra/ghostelの18、doomemacs/coreとgoogle-coral/coralnpuの16となっている
- 言語分布は全件Emacs Lispだが、実際の用途はAI連携、端末、ウィンドウ管理、Git、LSP、スタイルガイド、NPUまで幅広い
- Emacs関連では、新規性の高いagent-shellやghostelと、magitやlsp-modeのような既存定番が同時に並んでいる
- thkoch2001/rauの6スターやemacs-lsp/lsp-modeの1スターのように、話題性と成熟基盤で伸び方に差がある

### 言語分布

| Language | Repositories |
|---|---:|
| Emacs Lisp | 11 |

## Repository一覧

### 1. [xenodium/agent-shell](https://github.com/xenodium/agent-shell)

> Brings your favorite AI agents to Emacs, keeping you at home: familiar buffers and bindings, no terminal emulation. Powered by ACP.

- Language: Emacs Lisp
- Stars: 2,175
- Forks: 284
- Stars in 1週間: 28
- Category: Emacs拡張・AIエージェントクライアント
- Keywords: `Emacs` `AIエージェント` `ACP` `Agent Client Protocol` `Emacs Lisp` `MELPA`
- Summary source: README

#### README要約

- Emacs上でお気に入りのAIエージェントを利用できるようにするパッケージで、ターミナルエミュレーションなしで使い慣れたバッファとキーバインドで操作できる。
- ACP（Agent Client Protocol）を介してエージェントと通信し、Claude Agent、Codex、Gemini CLI、GitHub Copilotなど26種類のエージェントに対応している。
- EmacsユーザーがAIコーディングエージェントをEmacs内で快適に利用したい場合に適しており、サイドバーや通知、セッション管理などの拡張パッケージも豊富に存在する。
- MELPAからインストール可能で、バグ報告や機能要望はGitHubのIssuesへ。ACPトラフィックの保存機能を使ったデバッグ情報の提供が推奨されている。

---

### 2. [thkoch2001/rau](https://github.com/thkoch2001/rau)

> Emacs/Wayland based Window Manager in pure elisp with the help of River

- Language: Emacs Lisp
- Stars: 40
- Forks: 4
- Stars in 1週間: 6
- Category: ウィンドウマネージャ
- Keywords: `Emacs` `Wayland` `Elisp` `River` `ウィンドウ管理`
- Summary source: README

#### README要約

- Râuは、Emacs Lispのみで記述されたWaylandベースのウィンドウマネージャです。
- 外部のWaylandウィンドウをEmacsバッファのように扱い、Emacsのキーバインドや仕組みでウィンドウを管理できます。
- Emacsユーザーが、使い慣れた操作感でデスクトップ環境を制御したい場合に適しています。
- Riverを基盤としており、各モニターにフルスクリーンのEmacsフレームを割り当てて動作します。

---

### 3. [melpa/melpa](https://github.com/melpa/melpa)

> Recipes and build machinery for the biggest Emacs package repo

- Language: Emacs Lisp
- Stars: 2,995
- Forks: 2,856
- Stars in 1週間: 5
- Category: パッケージリポジトリ
- Keywords: `Emacs` `Emacs Lisp` `package.el` `パッケージ管理` `レシピ` `自動ビルド`
- Summary source: README

#### README要約

- MELPAはpackage.el互換のEmacs Lispパッケージを集めた大規模なパッケージリポジトリである。
- シンプルなレシピをもとに上流のソースコードからサーバー上で自動ビルドし、1日に数回パッケージを更新する。
- Emacs 24.1以降のユーザーがpackage-archivesにMELPAを追加してパッケージを閲覧・インストールする用途に向く。
- 利用にはinit.elへの設定追加とpackage-refresh-contentsの実行が必要で、タグ版を提供するMELPA Stableもあるがメンテナは通常版を推奨している。

---

### 4. [doomemacs/core](https://github.com/doomemacs/core)

> An Emacs framework for the stubborn martian hacker

- Language: Emacs Lisp
- Stars: 22,870
- Forks: 3,134
- Stars in 1週間: 16
- Category: Emacs設定フレームワーク
- Keywords: `Emacs` `設定フレームワーク` `evil-mode` `straight.el` `LSP` `モジュール式`
- Summary source: README

#### README要約

- Doom Emacsは、高速な起動と再現性のあるパッケージ管理を重視したGNU Emacs向けの設定フレームワークです。
- straight.elベースの宣言的パッケージ管理、約150のオプションモジュール、evil-modeによるVimエミュレーション、LSP統合などを提供します。
- Vim経験者やEmacs愛好家が、自分の設定の基盤として、または学習用リソースとして利用することを想定しています。
- 導入にはGNU Emacs 27.1〜31.1、Git 2.23以上、ripgrep 11.0以上が必要で、git clone後にdoom installを実行します。

---

### 5. [emacs-lsp/lsp-mode](https://github.com/emacs-lsp/lsp-mode)

> Emacs client/library for the Language Server Protocol

- Language: Emacs Lisp
- Stars: 5,141
- Forks: 992
- Stars in 1週間: 1
- Category: Emacs LSPクライアント
- Keywords: `Emacs` `LSP` `Language Server Protocol` `IDE` `コード補完` `Emacs Lisp`
- Summary source: README

#### README要約

- Emacs向けのLanguage Server Protocol（LSP）クライアント/ライブラリで、IDEのような開発体験を提供する。
- LSP v3.14の全機能をサポートし、非同期呼び出し、リアルタイム診断、コード補完、ナビゲーション、フォーマットなどを提供。
- company、flycheck、projectileなどの人気Emacsパッケージと統合し、多くの言語サーバーに対応している。
- 追加パッケージがあれば自動的にアップグレードし、フル機能のIDEから最小限の distraction-free 環境まで柔軟に設定可能。

---

### 6. [google/styleguide](https://github.com/google/styleguide)

> Style guides for Google-originated open-source projects

- Language: Emacs Lisp
- Stars: 39,959
- Forks: 12,900
- Stars in 1週間: 25
- Category: スタイルガイド
- Keywords: `コーディング規約` `Google` `多言語対応` `エディタ設定` `ドキュメント`
- Summary source: README

#### README要約

- Google発のオープンソースプロジェクト向けに、コードの一貫した書き方を定めたスタイルガイド集です。
- C++、Java、Python、Goなど多数の言語別ガイドへのリンクと、エディタ設定ファイルやコミットメッセージの指針を提供します。
- Google起源のプロジェクトを修正する開発者が、適用されるスタイル規約を確認するために利用します。
- 外部からのPull Requestは受け付けられず、変更はGoogle内部のガイドで先行して行われます。

---

### 7. [emacs-mirror/emacs](https://github.com/emacs-mirror/emacs)

> Mirror of GNU Emacs

- Language: Emacs Lisp
- Stars: 5,271
- Forks: 1,432
- Stars in 1週間: 8
- Category: テキストエディタ
- Keywords: `GNU Emacs` `Emacs Lisp` `テキストエディタ` `拡張可能` `カスタマイズ可能` `GPLv3`
- Summary source: README

#### README要約

- GNU Emacsバージョン32.0.50のソースツリーであり、拡張可能でカスタマイズ可能な自己文書化リアルタイムディスプレイエディタです。
- C言語によるコア（Lispインタプリタ、再描画コード）とEmacs Lispによる大部分の機能で構成され、configureスクリプトとmakeによるビルドシステムを採用しています。
- Emacsユーザー、開発者、貢献者を対象とし、テキスト編集、カスタマイズ、拡張機能開発、国際化文字入力などの用途に使用されます。
- ビルドにはINSTALLファイルを参照し、非Posixプラットフォームでは追加ツールが必要です。バグ報告はbug-gnu-emacs@gnu.orgまたはM-x report-emacs-bugで行います。

---

### 8. [syl20bnr/spacemacs](https://github.com/syl20bnr/spacemacs)

> A community-driven Emacs distribution - The best editor is neither Emacs nor Vim, it's Emacs *and* Vim!

- Language: Emacs Lisp
- Stars: 24,558
- Forks: 4,804
- Stars in 1週間: 2
- Category: エディタ設定
- Keywords: `Emacs` `Vim` `ディストリビューション` `キーバインド` `設定レイヤー` `Emacs Lisp`
- Summary source: README

#### README要約

- コミュニティ主導のEmacsディストリビューションで、人間工学・記憶しやすさ・一貫性に重点を置いた洗練された設定環境を提供する。
- スペースキーまたはAlt-mでアクセス可能なニーモニックキーバインド、設定レイヤーで整理された数百のパッケージ、美しいGUI、充実したドキュメントを備える。
- EmacsとVimの両方のユーザーが自然に使え、編集スタイルを混在・切替できるためペアプログラミングにも適している。
- Emacs 28.2以上、Git、GNU Tarが必須で、git cloneで~/.emacs.dにインストールする。現在ベータ版でXEmacsは非対応。

---

### 9. [google-coral/coralnpu](https://github.com/google-coral/coralnpu)

> A machine learning accelerator core designed for energy-efficient AI at the edge.

- Language: Emacs Lisp
- Stars: 2,766
- Forks: 394
- Stars in 1週間: 16
- Category: AIアクセラレータ
- Keywords: `NPU` `RISC-V` `機械学習推論` `エッジAI` `オープンソースIP` `ウェアラブル`
- Summary source: README

#### README要約

- Coral NPUは、Google Researchが設計したオープンソースの機械学習推論用ハードウェアアクセラレータIPです。
- 32ビットRISC-Vアーキテクチャを基盤とし、行列・ベクトル（SIMD）・スカラーの3つのプロセッサコンポーネントが連携して動作します。
- ヒアラブル、ARグラス、スマートウォッチなどのウェアラブルデバイス向け超低電力SoCへの統合を対象としています。
- ビルドにはBazel 9.1.0とPython 3.9-3.13が必要で、CocotbやUVMによる検証環境が用意されています。

---

### 10. [dakra/ghostel](https://github.com/dakra/ghostel)

> Terminal emulator powered by libghostty

- Language: Emacs Lisp
- Stars: 1,220
- Forks: 82
- Stars in 1週間: 18
- Category: Emacsターミナルエミュレータ
- Keywords: `Emacs` `ターミナルエミュレータ` `libghostty` `Kittyプロトコル` `シェル統合` `MELPA`
- Summary source: README

#### README要約

- Ghostelは、Ghostty端末のVTエンジンであるlibghostty-vtを基盤としたEmacs用ターミナルエミュレータです。
- 同期出力、トゥルーカラー、Kittyキーボード・グラフィックスプロトコル、ハイパーリンク、デスクトップ通知などを備え、bash/zsh/fish/nushellのシェル統合が標準で動作します。
- Emacs上で高機能なターミナルを使いたいユーザー向けで、eshell・compile・comint・Org・consult・evil連携などの拡張も同梱されています。
- Emacs 28.1以上とダイナミックモジュール対応が必要で、MELPAからインストールでき、初回利用時にビルド済みネイティブモジュールのダウンロードを提案します。

---

### 11. [magit/magit](https://github.com/magit/magit)

> It's Magit! A Git Porcelain inside Emacs.

- Language: Emacs Lisp
- Stars: 7,270
- Forks: 878
- Stars in 1週間: 6
- Category: Gitクライアント
- Keywords: `Emacs` `Git` `バージョン管理` `porcelain` `Emacs Lisp` `インターフェース`
- Summary source: README

#### README要約

- MagitはEmacsパッケージとして実装されたGitバージョン管理システムのインターフェースです。
- 完全なGit porcelainを目指しており、経験豊富なGitユーザーでも日常のバージョン管理作業のほぼ全てをEmacs内から直接実行できます。
- EmacsユーザーがGit操作を効率的に行うためのツールで、他のGitクライアントとは大きく異なるアプローチを採用しています。
- メンテナーが2027年初頭まで長期休暇中のため、issue trackerはロックされており、深刻なバグ以外は来年まで待つ必要があります。

---
