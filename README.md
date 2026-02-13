# Humanizer Academic JA

日本語の学術論文・医学論文からAI生成の痕跡を除去し、人間が執筆したような自然で専門的な文章に書き換えるClaude Code / Claude Skillです。

## インストール

### Claude Code（推奨：スキルディレクトリに直接クローン）

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/YOUR_USERNAME/humanizer_academic_ja.git ~/.claude/skills/humanizer_academic_ja
```

### Claude Skills（claude.ai）

`humanizer_academic_ja` フォルダごとスキルとしてアップロードしてください。

## 使い方

Claude Code の場合：

```
/humanizer_academic_ja

[論文テキストを貼り付け]
```

または直接依頼：

```
この論文のAIっぽさを消してください: [テキスト]
```

## 概要

[Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) ガイドを日本語の学術・医学文献向けに適応し、さらに日本語特有のAI文体パターンを追加しています。

英語版 [humanizer_academic](https://github.com/matsuikentaro1/humanizer_academic) の18パターンを日本語学術文脈に翻訳・拡張し、日本語固有の2パターン（接続詞の過剰、リズムの均一化）を追加した計20パターンを検出・修正します。

## 検出パターン（20項目）

| # | カテゴリ | パターン |
|---|---------|---------|
| 1 | 内容 | 意義の過剰強調 |
| 2 | 内容 | 注目度・権威の過剰アピール |
| 3 | 内容 | 表層的な解釈の付加 |
| 4 | 内容 | 宣伝的・広告的な言語 |
| 5 | 内容 | 曖昧な帰属・ぼかし表現 |
| 6 | 内容 | 定型的な「課題と展望」 |
| 7 | 言語 | AI頻出語彙 |
| 8 | 言語 | コピュラ回避 |
| 9 | 言語 | 否定の並列構文 |
| 10 | 言語 | 三点セットの法則 |
| 11 | 言語 | 同義語の循環使用 |
| 12 | 言語 | 偽の範囲表現 |
| 13 | 文体 | 記号の過剰使用 |
| 14 | 文体 | 見出しの過剰装飾 |
| 15 | 文体 | 接続詞の過剰 |
| 16 | 文体 | リズムの均一化 |
| 17 | 冗長 | 冗語・回りくどい表現 |
| 18 | 冗長 | 過剰なヘッジング |
| 19 | 冗長 | 抽象的な前置き宣言 |
| 20 | 冗長 | 定型的な締めくくり |

## ディレクトリ構造

```
humanizer_academic_ja/
├── SKILL.md
├── README.md
└── references/
    └── patterns_ja.md
```

## 参考

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup)
- [humanizer_academic（英語版）](https://github.com/matsuikentaro1/humanizer_academic)
- もとやまさんのAIっぽさ除去プロンプト

## ライセンス

MIT
