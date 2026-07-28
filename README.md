# UOS『AI Lead-Off』セミナー — 第2回：コーディング編

Claude Code を使った実開発ワークフローを体験するセミナー用リポジトリです。  
題材は架空プロダクト「**Mandalart App**」のランディングページ（LP）で、設計書からLP生成 → コミット → PR作成 → セルフレビューまでを一気通貫で体験します。

---

## 概要

| 項目 | 内容 |
|---|---|
| セミナー名 | UOS『AI Lead-Off』第2回：コーディング編 |
| 想定時間 | 60分 |
| 形式 | 講義 + ハンズオン |
| 題材 | Mandalart App ランディングページ |

詳細なアジェンダは [`docs/agenda_second_summrary.md`](docs/agenda_second_summrary.md) を参照してください。

---

## リポジトリ構成

```
uos_seminer2/
├── CLAUDE.md                        # AIへの動作指示（コミット禁止等）
├── README.md                        # 本ファイル
├── design/
│   ├── DESIGN.md                    # Mandalart App デザインシステム
│   ├── アプリ設計.md                 # アプリ設計書 初版（LP制作の入力）
│   └── アプリ設計2_顧客指摘.md       # アプリ設計書 改訂2（顧客指摘による仕様変更）
├── docs/
│   ├── agenda_first_summrary.md     # 第1回セミナー アジェンダ
│   ├── agenda_second_summrary.md    # 第2回セミナー アジェンダ
│   └── slides/
│       ├── first-seminar/
│       │   └── index.html           # 第1回セミナー スライド
│       └── second-seminar/
│           └── index.html           # Mandalart App LP（第2回セミナー成果物）
└── .claude/
    └── skills/                      # Claude Code カスタムスキル群
        ├── rewrite-ai-tone/         # AI臭を消すリライト
        ├── create-design-md/        # デザインシステム生成
        ├── create-slides-html/      # スライドHTML生成
        ├── update-readme/           # README更新
        ├── commit-changes/          # コミット
        ├── create-pr/               # PR作成
        └── review-and-fix/          # セルフレビュー
```

---

## Mandalart App LP

### 概要

`docs/slides/second-seminar/index.html` が本セミナーの主要成果物です。  
架空の組織成長プラットフォーム「Mandalart App」のランディングページを、設計書とデザインシステムに基づいて生成しました。

### 設計の流れ

```
アプリ設計.md（初版）
  ↓
アプリ設計2_顧客指摘.md（改訂2：顧客指摘による仕様変更）
  ↓
DESIGN.md（デザインシステム）
  ↓
docs/slides/second-seminar/index.html（LP）
```

### 改訂2の主な変更点

| 変更 | 初版 | 改訂2 |
|---|---|---|
| 機能モジュール数 | 6つ | **4つ**（タスク管理・経歴管理を廃止） |
| フレームワーク名 | マンダラート | **ハイパーマンダラート** |
| セル数 | 9×9 ＝ 81セル | **10×10 ＝ 100セル** |
| 外部連携 | Outlookのみ | **Outlook ＋ Slack** |

### LPのセクション構成

| セクション | 内容 |
|---|---|
| ヘッダー | fixed ナビ・ハンバーガーメニュー対応 |
| Hero | グラデーション背景・統計3点（4機能 / 100セル / AI搭載） |
| お悩み | 目標の形骸化 / 1on1の属人化 / ツールの分散 |
| 機能一覧 | 4つのコア機能カード（2×2グリッド） |
| ハイライト① | ハイパーマンダラート（100セル詳細） |
| ハイライト② | 1on1管理（Outlook＋Slack連携バッジ） |
| 利用シーン | 人事・経営 / マネージャー / メンバー |
| 画面イメージ | サムネイル切り替え付きスクリーンショット |
| 料金 | スモール / スタンダード（おすすめ） / エンタープライズ |
| FAQ | アコーディオン（6項目） |
| CTAバナー | 濃紫→青→明青グラデーション |
| お問い合わせ | 従業員規模セレクト付きフォーム |
| フッター | 4カラムグリッド |

---

## カスタムスキル一覧

Claude Code のスラッシュコマンドとして呼び出せるスキルです。

| スキル | コマンド | 用途 |
|---|---|---|
| rewrite-ai-tone | `/rewrite-ai-tone` | AI臭を消すリライト。文章を自然な日本語に書き直す |
| create-design-md | `/create-design-md` | デザインシステムドキュメントを生成する |
| create-slides-html | `/create-slides-html` | スライドHTMLを生成する |
| update-readme | `/update-readme` | 実装内容に基づいてREADMEを更新する |
| commit-changes | `/commit-changes` | 変更内容を確認してコミットメッセージを生成する |
| create-pr | `/create-pr` | GitHub PRを作成する |
| review-and-fix | `/review-and-fix` | コードをセルフレビューして修正する |

---

## セミナーの進め方（ハンズオン手順）

### 事前準備

- `claude` コマンドが使えること
- `gh` コマンドが使えること（GitHub CLI）
- 本リポジトリを fork してローカルにクローン済みであること

### ステップ1：スキルを試す

```bash
# AI臭リライトを試す
/rewrite-ai-tone [リライトしたい文章]
```

### ステップ2：LPを生成する

`design/アプリ設計.md` と `design/DESIGN.md` を参照してLPを生成し、`docs/slides/second-seminar/index.html` に配置します。

### ステップ3：README更新 → コミット → main へプッシュ

```bash
/update-readme
/commit-changes
```

### ステップ4：作業ブランチで改訂2を反映

```bash
git checkout -b work
# アプリ設計2_顧客指摘.md の §4 に従って index.html を修正
/update-readme
/commit-changes
/create-pr
```

### ステップ5：セルフレビュー

```bash
/review-and-fix
```

---

## 関連ドキュメント

- [第2回セミナー アジェンダ](docs/agenda_second_summrary.md)
- [第1回セミナー アジェンダ](docs/agenda_first_summrary.md)
- [デザインシステム](design/DESIGN.md)
- [アプリ設計書 初版](design/アプリ設計.md)
- [アプリ設計書 改訂2](design/アプリ設計2_顧客指摘.md)
