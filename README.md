# lofi-kit

**One greyscale design system for docs, decks, websites, and charts. One rule: no colour — hierarchy comes from value, weight, size, and space.**

If a page needs colour to make its point, the structure is broken. This kit is how awaken.fyi builds everything in its lofi phase: black-and-white, one dark accent per page, no motion, and every output a single self-contained HTML file.

## What's inside

| File | What it is |
|---|---|
| `brand-guidelines-lofi-v0.1.html` | The design canon — open it, arrow through it. |
| `lofi-system.css` | The component library: tokens, type, cards, ledgers, placeholders. |
| `lofi-charts.css` | Greyscale charts: columns, bars, stacked, line, donut, big stats. Data as value, never colour. |
| `deck-template.html` | 16:9 presentation skeleton. TOC + arrow keys. Zero animation. |
| `lofi-style-guide.html` | Component reference with live examples. |
| `SKILL-xop-lofi.md` | The Claude skill: say "lofi deck about X" and it routes doc/deck/site/chart. |
| `DOP-01-value-does-the-talking.md` | The operating rule this whole kit answers to. |

## The rule that governs it

`DOP-01 — Value Does the Talking` is an [xOP](https://github.com/awakenfyi/xop): it **holds** greyscale during the lofi phase, **releases** when real production design begins, and its never-break line is the one that matters for charts — *greyscale must never distort the data.* An axis is never truncated to look better.

## Try it

1. Copy `SKILL-xop-lofi.md` to `~/.claude/skills/xop-lofi/SKILL.md`
2. Tell Claude: **"make a lofi deck about _your thing_"** — or a doc, a page, a chart.

MIT
