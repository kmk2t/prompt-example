# prompt-example

コードを書くエージェント向けの、うまくいったプロンプト（埋めて使う型、そのまま貼るプロンプト、実例）の置き場です。

[English](README.md)

## ファイルの配置

```
templates/<名前>/       欄を埋めて使う型。PROMPT.md（本体・英語）、PROMPT.ja.md（日本語）、README.md（日本語の解説）
prompts/<名前>/         そのまま貼って使うプロンプト。ファイルは同じ
examples/<名前>/        実例。PROMPT.md（実際に使ったプロンプト）、RESULT.md（結果）
```

置くのはテキストだけ。

## 型

| 名前 | 用途 |
|---|---|
| [game-build](templates/game-build/) | 新しいゲームを、遊べるまで作る |
| [game-fix](templates/game-fix/) | ゲームを遊んで出た困りごとを直す |

## そのまま貼るプロンプト

| 名前 | 用途 |
|---|---|
| [3d-game-visual-polish](prompts/3d-game-visual-polish/) | 動いている 3D ゲームの、見た目と動きの絵を磨く |

## 実例

| 名前 | ひと言 |
|---|---|
| [まっくら森のマーモット / Marmots of the Dark Wood](examples/marmots-of-the-dark-wood/) | 全員マーモットの、夜の森の見下ろしアクション |
