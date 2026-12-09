# Design system

All tokens live at the top of `blueprint.css`; the "DESIGN SYSTEM LAYER" at the end applies them. Colours, fonts and linework are the blueprint identity and are not part of this system.

## Grid
- Page frame: `--page-max` 1040px, the same at 1280 and 1536 wide. Side margin `--page-side`.
- Sheet = text column + title block (`--tb-w` 216px).
- Framed boxes (cover, sheet, glance) all use `--pad` (48px, 20px on phones), so their content starts on one vertical line.
- **One right edge:** in a sheet, paragraphs, lists, tables, timelines and figures all end on the same line. On the cover, the title and text end on that same line; the space to the right belongs to the mark (top) and the cover button (bottom).

## Spacing (4px base)
4 · 8 · 12 · 16 · 20 · 24 · 32 · 48 · 64 · 96 (`--s-1` … `--s-10`)

| Use | Token | Value |
|---|---|---|
| Between page blocks | `--section` | 96 |
| Label → heading | `--flow-tight` | 8 |
| Heading → text, text → text | `--flow-text` | 16 |
| Anything → table, figure, list, button | `--flow-block` | 32 |
| Equal items (plates, quotes) | `--gutter` | 24 (16 phone) |
| Text beside a figure | `--gutter-wide` | 48 (24 phone) |
| Table / list cell padding | `--cell` | 16 (12 phone) |

## Type ladder
| Level | Token | Size |
|---|---|---|
| Display (h1) | `--fs-display` | 36 → 54 |
| Sheet title (h2) | `--fs-h2` | 28 (home: up to 36, condensed face) |
| Sub-section (h3) | `--fs-h3` | 22 |
| Lede | `--fs-lede` | 18 |
| Body | `--fs-body` | 17 |
| Small (tables, list text) | `--fs-small` | 15 |
| Caption / note | `--fs-caption` | 13 |
| Mono label | `--fs-label` | 12 |

## Fixed positions
- Cover mark: top-right corner of the cover's padding box.
- Cover button (`.cover-cta`: Try it live, language switch): bottom-right corner of the cover's padding box, bottom aligned with the tags row. On phones it follows the tags.
- Back link (`.crumb`): 48px above the cover.

Use `.stack` for a text column outside a sheet and `.actions` for a row of buttons, instead of inline styles.
