# AstroNymic for LaTeX (`astronymic.sty`)

A polar-coordinate drawing engine built on top of Ti*k*Z to typeset **Astronymic**, a constructed geometric writing system modeled after star constellations.

Every glyph consists of a primary linear or polygonal link connecting two main four-pointed stars, enriched with diacritic sub-stars, double bonds, or slash marks. The package includes automatic left-to-right orientation normalization so diacritics remain legible regardless of the stroke angle.

## Features

- **Complete Alphabet:** Full support for `A–Z`, `Ñ` (`\astroNN`), and word-separation bridges (`\astrospace`).
- **Polar Coordinate Syntax:** Chain glyphs naturally in any direction (`0°` to `360°`) using automatic coordinate anchors (`astroend` and `astroprev`) or custom saved waypoints (`\astrosave`).
- **Automatic Orientation Normalization:** Sub-stars, polygonal apexes, and slashes stay consistently oriented above or below the baseline even when drawing from right to left.
- **Proportional Vector Scaling:** Scale entire constellations uniformly via `\begin{astronymic}[<scale>]` without distorting star sizes or stroke gaps.
- **Typographic Name Macro:** Includes `\Astronymic` to render the stylized script name directly inside regular text or headings.

## Installation

1. Download `astronymic.sty` from this repository.
2. Place it either in the same folder as your main `.tex` file or inside your local TeX tree (e.g., `texmf/tex/latex/astronymic/`).
3. Load the package in your preamble:

```latex
\usepackage{astronymic}
```

### Dependencies

`astronymic.sty` automatically loads the following standard LaTeX packages:
- `tikz` (with `shapes.geometric` and `calc` libraries)
- `graphicx`
- `environ`
- `xspace`

## Quick Start

```latex
\documentclass{article}
\usepackage{astronymic}

\begin{document}
	\begin{astronymic}
		% Origin marker and first letter
		\astrostart {0,0}
		\astroC{0,0}{166}{2.2}
		\astroI{astroend}{-120}{2.2}
		
		% Forking into two branches (read in clockwise order)
		\astroN{astroend}{5}{2.2}
		\astroD{astroprev}{-80}{2.2}
		\astroY{astroend}{-25}{2.2}
	\end{astronymic}
\end{document}
```

## Documentation

For the full glyph table, reading rules, multi-word examples, and internal geometry parameters, check out the compiled manual in this repository:
- **[`AstroNymic/astronymic-documentation.pdf`](AstroNymic/astronymic-documentation.pdf)** (Full documentation & visual reference)
- **[`AstroNymic/astronymic-documentation.tex`](AstroNymic/astronymic-documentation.tex)** (Documentation source file)

## Credits & Attribution

- **Original Script Design:** The *Astronymic* writing system, its visual grammar, and glyph structure were created by **The Alchemy Book** ([@thealchemybook on TikTok](https://www.tiktok.com/@thealchemybook) | [@the_alchemy_book on Instagram](https://www.instagram.com/the_alchemy_book/)).
- **LaTeX Package & Documentation:** Developed by **Ashira**.

## License

This package is released under the [LaTeX Project Public License (LPPL) v1.3c](https://www.latex-project.org/lppl/).