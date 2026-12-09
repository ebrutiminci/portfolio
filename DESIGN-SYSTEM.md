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
| Inside a block | see Grouping below | | |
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

## Grouping (Gestalt proximity)
Space says what belongs together. Read a block as groups, then set the gap by how strongly two things belong together: the closer, the more they are one unit. Never use one gap for everything.

| Relation | Gap | Example |
|---|---|---|
| One unit | 8 | Button + the note under it, eyebrow label + its title, figure + caption, two notes in a row |
| One thought | 16 | Title + its text, paragraph + paragraph |
| Explained by | 24 | Paragraph + the table / figure / list it introduces; evidence + evidence (table + chart) |
| Metadata | 24 | Process tags (Plan · Research …) above a title: related to it, but not part of it |
| Next group | 40 | A new group of content starts (e.g. a paragraph after a table) |
| Action | 48 | The action group (buttons + their note) stands apart from the content |

Example, a home sheet: tags ·24· **title** ·16· paragraph ·24· table ··48·· button ·8· note.

## Fixed positions
- Cover mark: top-right corner of the cover's padding box.
- Cover button (`.cover-cta`: Try it live, language switch): bottom-right corner of the cover's padding box, bottom aligned with the tags row. On phones it follows the tags.
- Back link (`.crumb`): 64px above the cover.

Use `.stack` for a text column outside a sheet and `.actions` for a row of buttons, instead of inline styles.
