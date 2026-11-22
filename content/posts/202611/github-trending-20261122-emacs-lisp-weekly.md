+++
title = 'GitHub Trending 1週間レポート (emacs-lisp) - 2026/11/22'
date = 2026-11-22T01:00:28.128Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'emacs-lisp']
+++

# GitHub Trending レポート

- 取得日時: 2026年11月22日 1:00:28
- Language: emacs-lisp
- Date range: 1週間
- 対象リポジトリ数: 9
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/emacs-lisp?since=weekly)

## 今回のTrendingの傾向

> Emacs Lispカテゴリのトレンドは、AIエージェント統合やターミナル強化などEmacsのモダン化を進めるプロジェクトと、Google発のスタイルガイド・NPUといった言語表記上の特異なリポジトリが混在する構造になっている。

- 一覧の全9件がEmacs Lisp表記だが、google/styleguideやgoogle-coral/coralnpuのように実態はEmacs以外のプロジェクトも含まれる
- xenodium/agent-shellが40スター、google/styleguideが42スターと、AI連携とコーディング規約の2件が注目度の上位を占める
- dakra/ghostelやdoomemacs/coreなど、Emacsの操作性・拡張性を高める基盤系プロジェクトが複数ランクインしている
- melpa/melpaやmagit/transientのような老舗インフラ・ライブラリはスター数こそ少ないものの、エコシステムの中核として存在感を示している

### 主なテーマ

- **EmacsへのAIエージェント統合**: xenodium/agent-shellがACP（Agent Client Protocol）経由でClaude Agent、Codex、Gemini CLI、GitHub Copilotなど24種類のエージェントと連携し、40スターを獲得。ターミナルエミュレーションなしでEmacsバッファからAIコーディング支援を受けられる点が評価されており、EmacsにおけるAI統合への関心の高さを示している。（`xenodium/agent-shell`）
- **Emacsのターミナル・UI機能の強化**: dakra/ghostelはlibghosttyを基盤にKittyグラフィックスプロトコルやシェル統合を備えた高機能ターミナルエミュレータで17スター、magit/transientはMagit発のキーボード駆動メニューライブラリとして継続的に利用されている。Emacs内部での端末体験と対話的UIの改善が並行して進んでいる。（`dakra/ghostel`、`magit/transient`）
- **Emacs設定フレームワークとパッケージ基盤**: doomemacs/core（18スター）とdoomemacs/modulesがDoom Emacsのコアとモジュール群としてランクインし、melpa/melpaは最大規模のパッケージアーカイブのビルド基盤として挙がっている。emacs-mirror/emacs（8スター）も含め、Emacs本体から配布基盤、設定フレームワークまでエコシステムの各層が網羅されている。（`doomemacs/core`、`doomemacs/modules`、`melpa/melpa`、`emacs-mirror/emacs`）
- **言語分類上Emacs Lisp扱いのGoogle関連プロジェクト**: google/styleguideは多言語向けコーディング規約集で42スターと今期最多、google-coral/coralnpuはRISC-VベースのエッジAI向けNPUアクセラレータで23スター。いずれもEmacs設定ファイル等の含有によりEmacs Lispカテゴリに現れたと考えられ、実態はEmacs以外の領域のプロジェクトである。（`google/styleguide`、`google-coral/coralnpu`）

### 補足的な観察

- スター数の分布はgoogle/styleguideの42、xenodium/agent-shellの40が上位で、melpa/melpaとmagit/transientは各1、doomemacs/modulesは0と、知名度の高い基盤系ほど今期の伸びは小さい
- 9件中少なくとも2件（google/styleguide、google-coral/coralnpu）は主要言語がEmacs Lispではないと推測され、GitHubの言語判定に起因する分類の歪みが見られる
- doomemacs/coreとdoomemacs/modules、melpa/melpaとdakra/ghostelのように、一覧内で相互に依存・参照関係にあるリポジトリが複数含まれており、Emacsエコシステムの結合度の高さがうかがえる

### 言語分布

| Language | Repositories |
|---|---:|
| Emacs Lisp | 9 |

## Repository一覧

### 1. [dakra/ghostel](https://github.com/dakra/ghostel)

> Terminal emulator powered by libghostty

- Language: Emacs Lisp
- Stars: 1,172
- Forks: 79
- Stars in 1週間: 17
- Category: ターミナルエミュレータ
- Keywords: `Emacs` `libghostty` `ターミナル` `シェル統合` `Kittyプロトコル` `MELPA`
- Summary source: README

#### README要約

- libghostty-vtを基盤としたEmacs用ターミナルエミュレータで、高機能・高速・堅牢・正確を目指している。
- 同期出力、トゥルーカラー、Kittyキーボード/グラフィックスプロトコル、ハイパーリンク、デスクトップ通知、進捗レポートなどをサポート。
- bash、zsh、fish、nushellのシェル統合（ディレクトリ追跡、プロンプトナビゲーション）がデフォルトで動作し、Emacsユーザー向けの多様な拡張機能を提供。
- Emacs 28.1+と動的モジュールサポートが必要で、MELPAからインストール可能。初回使用時にプリビルトネイティブモジュールのダウンロードを提案。

---

### 2. [emacs-mirror/emacs](https://github.com/emacs-mirror/emacs)

> Mirror of GNU Emacs

- Language: Emacs Lisp
- Stars: 5,259
- Forks: 1,428
- Stars in 1週間: 8
- Category: テキストエディタ
- Keywords: `GNU Emacs` `Emacs Lisp` `テキストエディタ` `GPL` `クロスプラットフォーム` `ビルドシステム`
- Summary source: README

#### README要約

- GNU Emacsバージョン32.0.50のソースツリーであり、拡張可能でカスタマイズ可能な自己文書化リアルタイムディスプレイエディタです。
- C言語によるコア（src）とEmacs Lispによる機能（lisp）で構成され、configureスクリプトとmakeによるビルドシステムを採用しています。
- Emacsユーザー、開発者、およびGNUプロジェクトへの貢献者を対象とし、テキスト編集、カスタマイズ、およびソフトウェア開発に使用されます。
- ビルドにはINSTALLファイルを参照し、MS-DOSやWindows、macOS、Androidなどの非Posixプラットフォームでは追加ツールが必要になる場合があります。

---

### 3. [melpa/melpa](https://github.com/melpa/melpa)

> Recipes and build machinery for the biggest Emacs package repo

- Language: Emacs Lisp
- Stars: 2,990
- Forks: 2,843
- Stars in 1週間: 1
- Category: パッケージリポジトリ
- Keywords: `Emacs` `パッケージ管理` `package.el` `レシピ` `自動ビルド` `Emacs Lisp`
- Summary source: README

#### README要約

- MELPAはpackage.el互換のEmacs Lispパッケージを集めた大規模なパッケージアーカイブである。
- シンプルなレシピに基づき、サーバー上で上流のソースコードからパッケージを自動ビルドし、一日を通して定期的に更新される。
- Emacsユーザーがパッケージをインストールするために利用し、パッケージ作者はレシピをプルリクエストとして提出することで新しいパッケージを追加できる。
- 利用にはEmacs 24.1以上が必要で、init.elにpackage-archivesの設定を追加する。最新版のほか、タグ付けされた安定版を提供するMELPA Stableもある。

---

### 4. [google/styleguide](https://github.com/google/styleguide)

> Style guides for Google-originated open-source projects

- Language: Emacs Lisp
- Stars: 39,857
- Forks: 12,919
- Stars in 1週間: 42
- Category: コーディング規約
- Keywords: `スタイルガイド` `Google` `コーディング規約` `多言語対応` `エディタ設定` `ライセンス`
- Summary source: README

#### README要約

- Google発のオープンソースプロジェクト向けに、コードの一貫した書き方を定めたスタイルガイド集を提供するリポジトリ。
- C++、Java、Python、Go、JavaScriptなど多数の言語別ガイドへのリンクに加え、コミットメッセージの指針やEmacs・Vim・Eclipse向け設定ファイルを収録。
- Google発プロジェクトを修正する開発者や、一貫したコーディング規約を参照したいエンジニアが利用する。
- 外部からのPull Requestは受け付けられず、ガイドはCC-By 3.0、コードサンプルはApache 2.0でライセンスされる。

---

### 5. [magit/transient](https://github.com/magit/transient)

> Transient commands

- Language: Emacs Lisp
- Stars: 892
- Forks: 76
- Stars in 1週間: 1
- Category: Emacs拡張ライブラリ
- Keywords: `Emacs Lisp` `Magit` `キーボード駆動メニュー` `対話的コマンド` `プレフィックス引数` `MELPA`
- Summary source: README

#### README要約

- Magitのキーボード駆動メニューを実装するために作られたEmacs Lispライブラリで、他パッケージでも利用可能です。
- 引数の状態表示、モーダルキーバインド管理、コンテキストに応じたUI、履歴・永続化、CLI引数の構築などを提供します。
- 多数のオプションや依存関係を持つ複雑な対話的コマンドを設計するEmacsパッケージ開発者や上級ユーザー向けです。
- GNU ELPAやMELPAから導入できますが、作者は2027年初頭まで長期休暇中のため、軽微な問題の対応は休止されています。

---

### 6. [xenodium/agent-shell](https://github.com/xenodium/agent-shell)

> Brings your favorite AI agents to Emacs, keeping you at home: familiar buffers and bindings, no terminal emulation. Powered by ACP.

- Language: Emacs Lisp
- Stars: 2,095
- Forks: 264
- Stars in 1週間: 40
- Category: Emacs向けAIエージェントクライアント
- Keywords: `Emacs` `ACP` `AIエージェント` `Emacs Lisp` `MELPA` `コーディング支援`
- Summary source: README

#### README要約

- お気に入りのAIエージェントをEmacs内で利用できるようにするEmacs Lisp製パッケージ。
- ACP（Agent Client Protocol）を介してacp.el経由でエージェントと通信し、端末エミュレーションなしで使い慣れたバッファとキーバインドで操作できる。
- Claude Agent、Codex、Gemini CLI、GitHub Copilotなど24種類のACP対応エージェントに対応し、EmacsユーザーがAIコーディング支援を受ける用途に向く。
- MELPAからインストール可能で、サイドバーや通知、セッション管理など多数の拡張パッケージがコミュニティにより提供されている。

---

### 7. [doomemacs/core](https://github.com/doomemacs/core)

> An Emacs framework for the stubborn martian hacker

- Language: Emacs Lisp
- Stars: 22,837
- Forks: 3,138
- Stars in 1週間: 18
- Category: Emacs設定フレームワーク
- Keywords: `Emacs` `設定フレームワーク` `evil-mode` `straight.el` `LSP` `モジュール式`
- Summary source: README

#### README要約

- Doom Emacsは、GNU Emacs向けの設定フレームワークで、起動・実行時の高速性と再現性のあるパッケージ管理を重視している。
- straight.elベースの宣言的パッケージ管理、約150のオプションモジュール、evil-modeによるVimエミュレーション、LSP統合、多くの言語・ツール対応を備える。
- Vim出身者や自分好みにカスタマイズしたいEmacsユーザーが、自分の設定の基盤や学習用リソースとして利用することを想定している。
- 導入はgit clone後にbin/doom installを実行し、Emacs 27.1〜31.1・Git・ripgrepが必須で、doom doctorで不足依存を確認できる。

---

### 8. [google-coral/coralnpu](https://github.com/google-coral/coralnpu)

> A machine learning accelerator core designed for energy-efficient AI at the edge.

- Language: Emacs Lisp
- Stars: 2,715
- Forks: 379
- Stars in 1週間: 23
- Category: ハードウェアアクセラレータ
- Keywords: `NPU` `RISC-V` `ML推論` `エッジAI` `オープンソースIP` `SoC`
- Summary source: README

#### README要約

- Coral NPUはGoogle Researchが設計したオープンソースのML推論用ハードウェアアクセラレータIPである。
- 32ビットRISC-V ISAを基盤に、行列・ベクトル（SIMD）・スカラーの3つのプロセッサコンポーネントが連携して動作する。
- ヒアラブル、ARグラス、スマートウォッチなどのウェアラブル向け超低消費電力SoCへの統合を対象としている。
- ビルドにはBazel 8.6.0とPython 3.9〜3.13が必要で、CocotbやUVMによる検証環境が用意されている。

---

### 9. [doomemacs/modules](https://github.com/doomemacs/modules)

> Official module library for Doom Emacs

- Language: Emacs Lisp
- Stars: 69
- Forks: 51
- Stars in 1週間: 0
- Category: Emacs設定フレームワーク
- Keywords: `Doom Emacs` `Emacs Lisp` `モジュール` `スターターキット` `設定管理` `パッケージ最適化`
- Summary source: README

#### README要約

- Doom Emacsの公式モジュールライブラリであり、Emacs設定の基盤となるスターターキットを提供する。
- 多様なプログラミング言語やツール、OS向けの事前設定、パッケージ間の相互運用性の問題修正、最適化、合理的なデフォルト設定を行う。
- Doom Emacsの作者とコアメンテナーによって厳選されており、自分で設定を探求する時間を節約したいEmacsユーザーが対象。
- Doom core v3リリースまではdoomemacs/coreのgitサブモジュールとして存在し、直接インストールは不要。各モジュールのドキュメントはM-x doom/help-modulesで参照可能。

---
