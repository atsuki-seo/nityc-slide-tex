---
root: true
targets: ["*"]
description: "NITYC Beamer slide style overview"
globs: ["**/*"]
---

# nityc-slide-tex

弓削商船高等専門学校 情報工学科向けの Beamer スライド用 LaTeX スタイル。

`AGENTS.md` と各ツール用の rules は `.rulesync/` から `npx --yes rulesync@55.0.0 generate` で作る。`CLAUDE.md` は生成しない。Claude も Grok も `AGENTS.md` を毎回読む。直すときは `.rulesync/` を編集してから生成する。生成物は直接編集しない。

ファイル構成と使い方は [README.md](README.md) を見る。
