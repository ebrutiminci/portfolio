# Design system

All tokens live at the top of `blueprint.css`; the "DESIGN SYSTEM LAYER" at the end applies them. Colours, fonts and linework are the blueprint identity and are not part of this system.

## Grid
- Page frame: `--page-max` 928px on laptop windows (up to 1439 wide), 1040px from 1440 up, so the frame always has wide margins around it. Side margin `--page-side`.
- Sheet = text column + title block (`--tb-w` 216px).
- Framed boxes (cover, sheet, glance) all use `--pad` (64px, 24px on phones), so their content starts on one vertical line.
- **One right edge:** in a sheet, paragraphs, lists, tables, timelines and figures all end on the same line. On the cover, the title and text end on that same line; the space to the right belongs to the mark (top) and the cover button (bottom).

## Spacing (4px base)
4 · 8 · 12 · 16 · 20 · 24 · 32 · 40 · 48 · 64 · 80 · 96 · 128

| Use | Token | Desktop | Phone |
|---|---|---|---|
| Between page blocks | `--section` | 128 | 80 |
| Inner padding of framed boxes | `--pad` | 64 | 24 |
| Label → heading | `--flow-tight` | 8 | 8 |
| Heading → text, text → text | `--flow-text` | 16 | 16 |
| Anything → table, figure, list, button | `--flow-block` | 40 | 32 |
| Equal items (plates, quotes) | `--gutter` | 32 | 16 |
| Text beside a figure | `--gutter-wide` | 64 | 32 |
| Table / list cell padding | `--cell` | 20 | 16 |

## Type: 5 sizes, all multiples of 4
| Level | Token | Size / line height | Used for |
|---|---|---|---|
| 1 Display | `--fs-1` | 40/48 (phone 32/40) | Page title, big numbers |
| 2 Heading | `--fs-2` | 24/32 | Sheet titles, key figures |
| 3 Subheading | `--fs-3` | 20/28 | Sub-sections, cover subtitle |
| 4 Body | `--fs-4` | 16/24 | Running text, cover intro, tables, lists, buttons |
| 5 Small | `--fs-5` | 12/20 (labels 12/16) | Mono labels, captions, notes, title block |

Hierarchy inside a level comes from weight, case and colour, never from a sixth size. Interface chrome (status bar, ribbon, command line) and drawings (phone wireframe, loop diagram) are outside this scale.

## Fixed positions
- Cover mark: top-right corner of the cover's padding box.
- Cover button (`.cover-cta`: Try it live, language switch): bottom-right corner of the cover's padding box, bottom aligned with the tags row. On phones it follows the tags.
- Back link (`.crumb`): 64px above the cover.

Use `.stack` for a text column outside a sheet and `.actions` for a row of buttons, instead of inline styles.
