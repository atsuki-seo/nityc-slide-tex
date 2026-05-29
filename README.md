<p align="center">
  <img src="nityc-yuge.jpeg" alt="NITYC Yuge logo" width="96">
</p>

# nityc-slide-tex

弓削商船高等専門学校 情報工学科向けの Beamer スライド用 LaTeX スタイルです。

## Files

- `yuge-slide.sty`: Beamer 用スタイルファイル
- `sample.tex`: サンプルスライド
- `sample.pdf`: サンプル出力
- `sample-mermaid.mmd`, `sample-mermaid.png`: Mermaid 図のサンプル
- `sample-uml.puml`, `sample-uml.png`: PlantUML 図のサンプル
- `mermaid-puppeteer.json`: Mermaid 出力用設定

## Usage

LuaLaTeX で `sample.tex` をコンパイルします。

```bash
lualatex sample.tex
```

スライド本文では次のようにスタイルを読み込みます。

```tex
\documentclass[14pt]{beamer}
\usepackage{yuge-slide}
```

## Requirements

- LuaLaTeX
- Beamer
- LuaTeX-ja
- Noto Sans / Noto Sans CJK JP, or fallback fonts available to TeX
