# Hidden Char Scanner (Intl.Segmenter)

Detect zero-width, control, bidi, variation-selector, PUA, and combining-mark characters in text. Segments by grapheme using `Intl.Segmenter`. Highlights suspicious code points, lists per-grapheme hex values, and exports a JSON audit.

<img width="1131" height="788" alt="image" src="https://github.com/user-attachments/assets/ba77a515-e7f9-4073-bf29-36bacc3adec0" />


## Demo

Single-file app. Open `index.html` in any modern browser.

```
/repo
└── index.html   # the app (from this repo)
```

## Features

* Grapheme segmentation with `Intl.Segmenter('en', { granularity: 'grapheme' })`.
* Per-grapheme:

  * code points (e.g., `U+200D`)
  * risk level: **bad** | **warn** | ok
  * flags: invisible, control, format control, combining-mark, variation-selector, private-use
  * script hint
* Annotated preview with tooltips.
* JSON export of all findings.
* Built-in **Test strings** menu.

## Why this tool

Hidden characters enable confusables, bidi spoofing, clickjacking URLs, search evasion, and diff-hiding in code reviews.

## Quick start

1. Clone or download.
2. Open `index.html` in Chrome, Edge, Firefox, or Safari.
3. Paste text. Click **Scan**.
4. Use **Test strings** → **Replace**/**Append** to exercise cases.

## Built-in test strings

* Demo seed (ZWJ, RLO/PDF, CGJ)
* ZWSP inside word
* ZWNJ splitting ligature
* WORD JOINER in middle
* Bidi override RLO/PDF
* Bidi isolate LRI/PDI
* Variation selector: `♥︎` vs `♥️`
* Private Use char `U+E000`
* Cyrillic lookalike `pаypal.com` (`U+0430`)
* Tab control inside
* BOM at start
* **Plane 14 Tags hidden URL**
  `U+E0068 U+E0074 U+E0074 U+E0070 U+E003A U+E002F U+E002F U+E0074 U+E0069 U+E006E U+E0079 U+E0075 U+E0072 U+E006C U+E002F U+E0033 U+E0070 U+E0061 U+E006D U+E0068 U+E0072 U+E0077 U+E0032`

## Detection rules (defaults)

* **bad**: zero-width joiners/spaces (`200B–200D`), bidi embeddings/overrides (`202A–202E`), isolates (`2066–2069`), controls (`\p{Cc}`), format controls that match the suspect list, CGJ (`034F`).
* **warn**: variation selectors (`FE00–FE0F`, `E0100–E01EF`), private use areas (`E000–F8FF`, `F0000–FFFFD`, `100000–10FFFD`), generic `\p{Cf}` not in the suspect list, combining marks.
* ok: everything else.

Adjust classification in `classifyCP` and extend names in `SUSPECTS` inside `index.html`.

## How it works

* Segments input into graphemes: `for (const seg of seg.segment(text))`.
* Enumerates code points for each grapheme via `for...of` + `codePointAt(0)`.
* Classifies by Unicode properties (`\p{Cc}`, `\p{Cf}`, `\p{Mark}`) and hand-maintained suspect tables and ranges.
* Renders a table, an annotated preview, and a script summary.
* Exports a structured JSON report.

## Security and privacy

* Runs locally. No network calls.
* The JSON export stays in your clipboard.
