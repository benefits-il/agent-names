# Agent Names

A tiny, single-file web tool for naming Benefits agents. Type a name in **Hebrew or
English**, style it with **real Unicode**, add an **emoji**, and copy the result with
one click.

**Live:** https://benefits-il.dev/agent-names/

## What it does

- **English** → restyles the letters using the Unicode *Mathematical Alphanumeric
  Symbols* block: Bold, Italic, Bold-Italic (default), Script, Monospace. These are
  real characters, so they survive copy-paste anywhere.
- **Hebrew** → Unicode has no bold/italic glyph variants for Hebrew, so the letters are
  left untouched and fully readable. Instead you pick a decorative **frame** preset
  (real characters around the name), or "no frame".
- The available options switch automatically based on the detected language and text
  direction (RTL for Hebrew, LTR for English).
- **Emoji** comes from the full, auto-updating Unicode set via
  [`emoji-picker-element`](https://github.com/nolanlawson/emoji-picker-element) — full
  search, categories, skin tones.
- Toggle the emoji **before** or **after** the name, then **copy** the exact preview.

## Tech

- Static, single `index.html` (inline CSS/JS). No backend, no build step.
- One CDN import: `emoji-picker-element@1.29.1`.
- Mobile-first, responsive. In-memory only (no storage).
- Branded with the Benefits design tokens (`15-design-system/tokens.css`), dark variant.

## Credit

first imagined and created by **Gal Elbaz** ([@tp-dev-gal](https://github.com/tp-dev-gal)) —
inspired by the [Bold Italic Text Generator](https://tp-dev-gal.github.io/bold-italic-text-generator/).
This repo and its hosting are under the Benefits account; the credit is attribution to Gal.
