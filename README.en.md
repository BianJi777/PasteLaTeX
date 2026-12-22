# PasteLaTeX

Paste math from AI chats into Typora. Converts KaTeX MathML (which usually has no TeX annotation) back into LaTeX on paste, keeping lists, formatting and undo intact.

[![release](https://img.shields.io/github/v/release/BianJi777/PasteLaTeX?color=22c55e)](https://github.com/BianJi777/PasteLaTeX/releases)
[![test](https://github.com/BianJi777/PasteLaTeX/actions/workflows/test.yml/badge.svg)](https://github.com/BianJi777/PasteLaTeX/actions/workflows/test.yml)
[![license](https://img.shields.io/badge/license-MITNC--1.0-red.svg)](LICENSE)

![before and after](docs/comparison-deepseek-chatgpt.png)

## Why

When you copy a rendered answer from DeepSeek or ChatGPT, the formula markup looks like this:

```html
<span class="katex">
  <span class="katex-mathml"><math><semantics><mrow>…</mrow></semantics></math></span>
  <span class="katex-html">…visual layout…</span>
</span>
```

There is **no `<annotation encoding="application/x-tex">`**, so the original TeX source is gone.
Pasting it into Typora yields duplicated, flattened text such as `C2n=n(n−1)2Cn2=2n(n−1)`.

PasteLaTeX intercepts the paste, rebuilds TeX from the MathML, and hands the result to Typora's own
`editor.UserOp.pasteHandler`, so lists, bold text and the undo stack keep working.

## Tested with

Copying from the web UI of these products into Typora has been verified:

| Product | Status | Notes |
|---|---|---|
| DeepSeek | ✅ | inline math, tables |
| ChatGPT | ✅ | math inside tables, \(...\) delimiters |
| Gemini | ✅ | inline and display math |
| Doubao | ✅ | inline math |


## Install

### Option 1: plugin marketplace (recommended)

Install [typora-community-plugin](https://github.com/typora-community-plugin/typora-community-plugin) first, then:

**Typora → Preferences → Plugins → Marketplace → search `PasteLaTeX` → Install → restart**

Listed in the community plugin list ([PR #23](https://github.com/typora-community-plugin/typora-plugin-releases/pull/23) merged).

### Option 2: from source

```powershell
git clone https://github.com/BianJi777/PasteLaTeX.git
cd PasteLaTeX
node pastelatex/build-plugin.mjs
powershell -NoProfile -ExecutionPolicy Bypass -File pastelatex/install.ps1
```

### Option 3: manual download

Grab `plugin.zip` from [Releases](https://github.com/BianJi777/PasteLaTeX/releases) and unpack it to
`%APPDATA%\Typora\plugins\plugins\bianji777.pastelatex\`, then add `"bianji777.pastelatex": true` to
`%APPDATA%\Typora\plugins\settings\plugins.json`.

Restart Typora, copy an answer containing formulas and paste it.

## Supported

| Category | Status |
|---|---|
| Superscripts, subscripts, fractions, roots | ✅ |
| Greek letters, operators | ✅ |
| Sums, products, integrals, limits | ✅ |
| Control-word boundary (`\sum TD`) | ✅ |
| Matrices, cases, aligned | ✅ |
| Accents, vectors, under/overbrace | ✅ |
| Sets, logic, binomials | ✅ |
| Text, angles, geometry symbols | ✅ |
| Nested formulas | ✅ |
| Math inside AI chat tables | ✅ |
| `\\(...\\)` / `\\[...\\]` delimiters | ✅ |
| Bare `\\frac{}{}`, `\\sqrt{}` | ✅ |
| `\ce{}` (chemistry) | ⚠️ degrades to plain text |
| `\color`, `\cancel` | ⚠️ styling lost at the source |

## Settings

On first run the plugin writes `settings.json` next to it:

    %APPDATA%\Typora\plugins\plugins\bianji777.pastelatex\settings.json

```json
{ "convertKatex": true, "convertDelims": true, "wrapBare": true, "debug": false }
```

Restart Typora after editing.

## Repo layout

    pastelatex/        Typora plugin (v0.5.0)
    m2t/               pure MathML -> TeX converter + fixtures + tests
    docs/              images

## Development

```bash
npm test     # converter fixtures
npm run build
```

## License

MIT + NO CLAUDE License (MITNC-1.0) — source-available, not OSI open source.
Restrictions apply only to Anthropic / Claude; everyone else keeps MIT-style terms. See [LICENSE](LICENSE).
