---
root: true
targets: ["*"]
description: "NITYC Beamer slide style overview"
globs: ["**/*"]
---

# nityc-slide-tex

弓削商船高等専門学校 情報工学科向けの Beamer スライド用 LaTeX スタイル。

`CLAUDE.md`、`AGENTS.md`、各ツール用の rules は `.rulesync/` から `npx --yes rulesync@55.0.0 generate` で作る。直すときは `.rulesync/` を編集してから生成する。生成物は直接編集しない。

ファイル構成と使い方は [README.md](README.md) を見る。
