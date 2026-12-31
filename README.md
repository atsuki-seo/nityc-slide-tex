<p align="center">
  <img src="assets/logos/nityc-yuge.jpeg" alt="NITYC Yuge logo" width="96">
</p>

# nityc-slide-tex

弓削商船高等専門学校 情報工学科向けの Beamer スライド用 LaTeX スタイルです。

## Files

- `yuge-slide.sty`: Beamer 用スタイルファイル
- `assets/logos/nityc-yuge.jpeg`: ヘッダーロゴ
- `examples/sample.tex`: サンプルスライド
- `examples/sample.pdf`: サンプル出力
- `examples/sample-mermaid.mmd`, `examples/sample-mermaid.png`: Mermaid 図のサンプル
- `examples/sample-uml.puml`, `examples/sample-uml.png`: PlantUML 図のサンプル
- `examples/mermaid-puppeteer.json`: Mermaid 出力用設定
- `examples/git-intro.html`: Git 入門 (ローカル中心) の 1 ページ HTML 教材 (Mermaid 図入り)

## Usage

LuaLaTeX で `examples/sample.tex` をコンパイルします。

```bash
lualatex -output-directory=examples examples/sample.tex
```

スライド本文では次のようにスタイルを読み込みます。

```tex
\documentclass[14pt]{beamer}
\usepackage{yuge-slide}
```

### HTML 教材を読む

`examples/git-intro.html` をブラウザで直接開きます (`file://` でも動作します)。
Mermaid 図を CDN から読み込むため、初回表示時はネットワーク接続が必要です。

## Requirements

- LuaLaTeX
- Beamer
- LuaTeX-ja
- Noto Sans / Noto Sans CJK JP, or fallback fonts available to TeX
