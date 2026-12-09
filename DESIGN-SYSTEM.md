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

## Type: 5 sizes only
| Level | Token | Size | Used for |
|---|---|---|---|
| 1 Display | `--fs-1` | 36 → 54 | Page title, big numbers |
| 2 Heading | `--fs-2` | 28 | Sheet titles, key figures |
| 3 Subheading | `--fs-3` | 20 | Sub-sections, cover intro, subtitle |
| 4 Body | `--fs-4` | 17 | Running text, tables, lists, buttons |
| 5 Small | `--fs-5` | 13 | Mono labels, captions, notes, title block |

Hierarchy inside a level comes from weight, case and colour (mono vs sans, white vs soft blue), never from a sixth size. Interface chrome (status bar, ribbon, command line) and drawings (phone wireframe, loop diagram) are outside this scale.

## Fixed positions
- Cover mark: top-right corner of the cover's padding box.
- Cover button (`.cover-cta`: Try it live, language switch): bottom-right corner of the cover's padding box, bottom aligned with the tags row. On phones it follows the tags.
- Back link (`.crumb`): 48px above the cover.

Use `.stack` for a text column outside a sheet and `.actions` for a row of buttons, instead of inline styles.
