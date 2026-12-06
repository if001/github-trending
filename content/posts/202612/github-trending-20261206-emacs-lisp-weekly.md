+++
title = 'GitHub Trending 1週間レポート (emacs-lisp) - 2026/12/06'
date = 2026-12-06T02:07:24.013Z
draft = false
categories = ['GitHub Trending']
tags = ['github', 'trending', 'weekly', 'emacs-lisp']
+++

# GitHub Trending レポート

- 取得日時: 2026年12月6日 2:07:24
- Language: emacs-lisp
- Date range: 1週間
- 対象リポジトリ数: 4
- 要約モデル: `kimi-k3`
- 取得元: [GitHub Trending](https://github.com/trending/emacs-lisp?since=weekly)

## 今回のTrendingの傾向

> Emacs関連リポジトリが中心で、AIエージェント統合とコーディング規約への関心が見られる

- 4件中3件がEmacs関連のリポジトリで、Emacsエコシステムへの注目が集まっている
- AIエージェントをEmacsに統合するagent-shellが23スターを獲得し、開発環境でのAI活用ニーズが反映されている
- Googleのスタイルガイドが31スターで最高を記録し、コーディング規約への継続的な関心が示されている
- 言語分布は全てEmacs Lispで、特定の技術コミュニティ内でのトレンドであることが特徴的

### 主なテーマ

- **EmacsにおけるAIエージェント統合**: xenodium/agent-shellはACP（Agent Client Protocol）を基盤にClaude Agent、Codex、Gemini CLI、GitHub Copilotなど25種類のAIエージェントをEmacs内で利用可能にし、23スターを獲得。ターミナルエミュレーションなしで使い慣れたバッファとキーバインドで操作できる点が評価されている。（`xenodium/agent-shell`）
- **Emacsエコシステムの基盤技術**: GNU Emacs本体のミラー（emacs-mirror/emacs）が9スター、モジュール式補完フレームワークのcompany-modeがランクイン。Emacsのコア機能と拡張機能の両方が注目されており、エディタの継続的な発展とカスタマイズ需要がうかがえる。（`emacs-mirror/emacs`、`company-mode/company-mode`）
- **コーディング規約とベストプラクティス**: google/styleguideが31スターで最高を記録。C++、Java、Python、Go、JavaScriptなど多数言語のスタイルガイドを提供し、一貫したコーディング規約を求める開発者の継続的なニーズに応えている。（`google/styleguide`）

### 補足的な観察

- 全4件のリポジトリの言語がEmacs Lispと分類されており、特定の技術領域に特化したトレンドとなっている
- スター獲得数はgoogle/styleguideの31が最高、次いでagent-shellの23、emacs-mirror/emacsの9、company-modeの0と幅がある
- company-modeは0スターながらランクインしており、既存の成熟したプロジェクトへの継続的な関心が示されている
- AI統合、エディタ基盤、コーディング規約という異なるカテゴリーが混在し、開発環境の多様な側面への関心が反映されている

### 言語分布

| Language | Repositories |
|---|---:|
| Emacs Lisp | 4 |

## Repository一覧

### 1. [xenodium/agent-shell](https://github.com/xenodium/agent-shell)

> Brings your favorite AI agents to Emacs, keeping you at home: familiar buffers and bindings, no terminal emulation. Powered by ACP.

- Language: Emacs Lisp
- Stars: 2,135
- Forks: 275
- Stars in 1週間: 23
- Category: Emacs AIエージェント統合
- Keywords: `Emacs` `AIエージェント` `ACP` `Agent Client Protocol` `Emacs Lisp` `MELPA`
- Summary source: README

#### README要約

- お気に入りのAIエージェントをEmacs内で利用できるようにするパッケージで、ターミナルエミュレーションなしに使い慣れたバッファとキーバインドで操作できる。
- ACP（Agent Client Protocol）を基盤とし、Claude Agent、Codex、Gemini CLI、GitHub Copilotなど25種類のエージェントおよびACP対応の任意のエージェントと連携する。
- Emacs上でAIコーディングエージェントを活用したい開発者が主な対象で、サイドバー、通知、コードレビュー、セッション管理など豊富な拡張パッケージ群と組み合わせて使える。
- MELPAからインストール可能で、通信にはacp.elライブラリを使用。問題報告時はACPトラフィックの保存機能（agent-shell-save-traffic）で診断情報を取得できる。

---

### 2. [company-mode/company-mode](https://github.com/company-mode/company-mode)

> Modular in-buffer completion framework for Emacs

- Language: Emacs Lisp
- Stars: 2,290
- Forks: 240
- Stars in 1週間: 0
- Category: Emacs拡張機能
- Keywords: `Emacs` `補完` `自動補完` `モジュラー` `Emacs Lisp` `エディタ拡張`
- Summary source: README

#### README要約

- Emacs用のモジュール式バッファ内補完フレームワークです。
- プラグイン可能なバックエンドとフロントエンドにより、様々な補完ソースと表示方法を組み合わせられます。
- Emacsでコード編集やテキスト入力時に自動補完機能を利用したいユーザー向けです。
- インストールと使用方法の詳細は公式ホームページを参照してください。

---

### 3. [emacs-mirror/emacs](https://github.com/emacs-mirror/emacs)

> Mirror of GNU Emacs

- Language: Emacs Lisp
- Stars: 5,267
- Forks: 1,430
- Stars in 1週間: 9
- Category: テキストエディタ
- Keywords: `GNU Emacs` `Emacs Lisp` `テキストエディタ` `拡張可能` `オープンソース` `GPL`
- Summary source: README

#### README要約

- GNU Emacsバージョン32.0.50のソースツリーで、拡張可能でカスタマイズ可能な自己文書化リアルタイムディスプレイエディタです。
- C言語によるコア（src）とEmacs Lispによる大部分の機能（lisp）で構成され、多言語入力メソッド（leim）や各種プラットフォーム向けビルドファイルを含みます。
- Emacsユーザー、開発者、貢献者を対象とし、INSTALLでビルド方法、etc/NEWSで新機能、CONTRIBUTEで開発参加方法を確認できます。
- ビルドにはconfigureスクリプトとmakeを使用し、非Posixプラットフォームでは追加ツールが必要です。バグ報告はbug-gnu-emacs@gnu.orgまたはM-x report-emacs-bugで行います。

---

### 4. [google/styleguide](https://github.com/google/styleguide)

> Style guides for Google-originated open-source projects

- Language: Emacs Lisp
- Stars: 39,907
- Forks: 12,920
- Stars in 1週間: 31
- Category: コーディング規約
- Keywords: `スタイルガイド` `コーディング規約` `Google` `開発標準` `ベストプラクティス`
- Summary source: README

#### README要約

- Google発のオープンソースプロジェクト向けに、コードの一貫したスタイルを定義したスタイルガイド集です。
- C++、Java、Python、Go、JavaScriptなど多数の言語のガイドラインへのリンクを提供し、エディタ設定ファイルやコミットメッセージの指針も含みます。
- Google発のプロジェクトを変更する開発者や、一貫したコーディング規約を求めるプログラマーが参照します。
- 外部からの貢献は受け付けておらず、プルリクエストは定期的にクローズされます。ライセンスはCC-By 3.0（コードサンプルはApache 2.0）です。

---
