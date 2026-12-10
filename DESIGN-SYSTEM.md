# Design system

The blueprint portfolio's system: one source of truth for spacing, grid, type, grouping and the parts that repeat on every page.
Tokens live at the top of `blueprint.css`. The "DESIGN SYSTEM LAYER", "TYPE" and "GROUPING" blocks at the end apply them.

**Maturity:** level 3 of 5 ("managed"). Every content value comes from a token, and the recurring parts are specified below. Next step (level 4): collapse the old override layers in `blueprint.css` so that the token layer is the only definition, not the last one.

**Identity is fixed:** blueprint blue ground, white linework, one amber accent, Barlow / IBM Plex. The system arranges the identity, it never restyles it.

---

## 1. Tokens

Three tiers. Components use semantic tokens, never raw values.

### Global (raw values)
| Group | Tokens |
|---|---|
| Space, 4px base | `--s-1` 4 · `--s-2` 8 · `--s-3` 12 · `--s-4` 16 · `--s-5` 20 · `--s-6` 24 · `--s-7` 32 · `--s-7b` 40 · `--s-8` 48 · `--s-9` 64 · `--s-9b` 80 · `--s-10` 96 · `--s-11` 128 |
| Type sizes | `--fs-1` 40 (phone 32) · `--fs-2` 24 · `--fs-3` 20 · `--fs-4` 16 · `--fs-5` 12 |
| Line heights | 48 (phone 40) · 32 · 28 · 24 · 20 · labels 16 |
| Content colour | `--ground` `--ground-deep` `--line` `--line-soft` `--line-faint` `--text` `--text-soft` `--mark` `--mark-ink` |
| Chrome colour | `--ui-*` (status bar, ribbon, menus: the CAD grey palette, never used in content) |

### Semantic (what a value is for)
| Token | Value | Meaning |
|---|---|---|
| `--page-max` | 928 (up to 1439px wide), 1040 above | Width of the drawing frame |
| `--tb-w` | 216 | Title block column |
| `--pad` | 64 / phone 24 | Inner padding of every framed box |
| `--section` | 128 / phone 80 | Between top-level blocks |
| `--gutter` | 32 / phone 16 | Between equal items |
| `--gutter-wide` | 64 / phone 32 | Text beside a figure |
| `--cell` | 20 / phone 16 | Inside table and list cells |
| `--g-unit` `--g-thought` `--g-explain` `--g-meta` `--g-next` `--g-action` | 8 · 16 · 24 · 24 · 40 · 48 | Grouping gaps (section 4) |
| `--fs-display` `--fs-h2` `--fs-h3` `--fs-body` `--fs-label`… | map to `--fs-1…5` | Type roles |

**Rule:** every size, gap and line height is a multiple of 4. The only exception is the 0.5px a 2px frame gives back (cover, featured sheet: padding 63.5) so its content lines up with 1.5px frames to the pixel.

---

## 2. Scale
Every value above is a **design px**. On desktop windows from 1200px up, 1 design px = `100vw / 1600` (never more than 1px), so the page always has the proportions of a 1600-wide screen: at 1280 the 1040 frame draws 832px wide with 224px of air on each side. Below 1200px and on phones, 1 design px = 1px. Interface chrome (status bar, ribbon) is never scaled.

## 2b. Grid
- **Frame:** `--page-max` wide, centred, always with wide margins around it.
- **Sheet:** text column + title block (`--tb-w`).
- **One left edge:** every framed box uses `--pad`, so content starts on one vertical line on every page.
- **One right edge:** paragraphs, lists, tables, timelines and figures in a sheet all end on the same line. The cover's title, intro and motto end on that same line; the space to the right belongs to the mark (top) and the cover button (bottom).

## 3. Type: 5 sizes
| Level | Size / line | Used for |
|---|---|---|
| 1 Display | 40/48 (phone 32/40) | Page title, big numbers |
| 2 Heading | 24/32 | Sheet titles, key figures |
| 3 Subheading | 20/28 | Sub-sections, cover subtitle |
| 4 Body | 16/24 | Running text, cover intro, tables, lists, buttons |
| 5 Small | 12/20 (labels 12/16) | Mono labels, captions, notes, title block, tags |

Hierarchy inside a level comes from weight, case and colour (sans vs mono, white vs soft blue), never from a sixth size. Chrome and drawings (phone wireframe, loop diagram) are outside the scale.

## 4. Grouping (Gestalt proximity)
Space says what belongs together. The closer two things are, the more they read as one unit. Never use one gap for everything.

| Relation | Gap | Example |
|---|---|---|
| One unit | 8 | Button + its note, eyebrow + title, figure + caption, two notes in a row |
| One thought | 16 | Title + its text, paragraph + paragraph |
| Explained by | 24 | Paragraph + the table / figure it introduces; evidence + evidence |
| Metadata | 24 | Process tags above a title: related, but not part of it |
| Next group | 40 | A new group of content starts |
| Action | 48 | The action group stands apart from the content |

Home sheet: tags ·24· **title** ·16· paragraph ·24· table ··48·· button ·8· note.

---

## 5. Components

Named by structure, not content. Purpose and behaviour decide identity, not looks.

### Cover (`.cover.hero`) · organism
- **Purpose:** opens a page and says what it is in 5 seconds.
- **Anatomy:** top label (`.ann`) · mark (top right, home page only: the monogram signs the set once, detail pages don't repeat it) · title (`h1` + `small` subtitle) · intro (`.lede`) · motto · process tags · cover button (optional).
- **Fixed positions:** mark on the top-right padding corner; cover button on the bottom-right padding corner, its bottom on the tags row. On phones the button follows the tags.
- **Why bottom-right:** it is the terminal area of the cover (Gutenberg diagram): the eye ends there after title, intro and tags, so the action comes right when the reader has the context. Same corner on every page (H4 consistency), so after one page people know where to look.
- **One rule for the cover's action:** any page-level action in a cover (Try it live, Read the full thesis, EN / TR) is the cover button: a direct child of `.cover` with `.cover-cta`, never a `.cta` inside `.cover-main`. Check: `grep 'class="cta"' ` inside a cover must return nothing.
- **Text edge:** title, intro and motto stop at `100% - --tb-w`.
- **Tokens:** `--pad`, `--fs-1`, `--fs-3`, `--fs-4`, grouping gaps.

### Sheet (`.sheet`, `.sheet.featured`) · organism
- **Purpose:** one project or one step of a case study.
- **Anatomy:** body (eyebrow or tags · title · content groups · action group) + title block.
- **Variants:** default (white frame), featured (amber frame; the one sheet that matters most on a page).
- **Responsive:** under 780px the title block moves on top as a 2-column grid.

### Title block (`.titleblock`) · molecule
- **Purpose:** the sheet's metadata, like the corner of a drawing.
- **Anatomy:** number bubble + sheet label, then 2–4 rows of label (`.ann`) + value (`b`). Values ≤ 40 characters.
- **Tokens:** `--tb-w`, `--cell`, `--fs-5`.
- **Head row:** the first row (bubble + label) is `--tb-row` tall. On a sheet whose body opens with phase tags (`.legend`), the tags sit in that same band, centred on the bubble, so the row's divider runs across the whole sheet (781px and up; stacked on phones). The same holds for an eyebrow label (`.ann`) that opens a sheet on detail pages.

### Cell grid (`.timeline`, `.moments`, `.pipeline`, `.findings`) · molecule
One pattern, four variants (same purpose: a set of short parallel facts; same behaviour: cells side by side, stacked on phones).
| Variant | Columns | Cell anatomy |
|---|---|---|
| timeline | 3 | key (`.k`) · title (`b`) · text |
| moments | 5, laid out 3 + 2 on desktop (6-col grid, spans 2 and 3) | key · title · short text (≤ 4 words) |
| pipeline | 4 | key · title · text, with → between cells |
| findings | 3 | big number (`strong`, `--fs-2`) · text |
- **Tokens:** `--cell`, `--fs-4`, `--fs-5`; dashed `--line-faint` dividers.

### Table (`.sched`) · molecule
- **Purpose:** comparisons with 2–4 columns.
- **Responsive:** under 760px every row becomes a card; column names move into `data-label`.

### Button (`.cta`) · atom
| Variant | Use |
|---|---|
| primary (amber) | The one next step of a block. Max one per block. |
| ghost (outline) | Secondary step next to a primary, or a jump link. |
| cover button (`.cover-cta`) | Page-level action in the cover: Try it live, or the language switch. Same place on every page. |
| language switch (`.lang.cover-cta`) | Bilingual pages: EN / TR segments in the cover button slot. Current language filled amber (`aria-current`), the other outlined. Same height as a button. |
- **States:** default, hover (lighter amber / filled), focus (dashed amber outline).
- **Label:** a verb + an arrow (→ leaves the block, ↓ jumps within the page).

### Tag (`.tag`) · atom
Two patterns that look alike but have different purposes:
- **Process tag (in a sheet or cover):** status. Filled = done in this project, outline = not done.
- **Legend tag (home page, `.legend` row):** the key that explains them, and a filter (click to isolate a layer). The row ends with a swatch key (`.key`: filled square = done on that project, outlined = not part of it), right-aligned on desktop.

### Back link (`.crumb`) · molecule
- **Purpose:** the way home from every detail page. 64px above the cover. Not sticky: it stays at the top so it never crosses the sheet frames. Anywhere else, the status bar's Model tab goes home.

### Status bar (`.statusbar`) · organism
- **Way home:** on detail pages the bar starts with an amber `← Drawing set` (`.sb-back`; just `←` on phones, pinned while the tabs scroll), so home is one tap away at any scroll position.
- **Desktop:** tabs on the left, MODEL/PAPER + grid toggle, then the command line docked at the right end (`--cmd-w`: 400 on ≥1200, 200 below, 120 on 760–959). It never floats over the reading area; its suggestion list opens upward only while typing.
- **Phones:** tabs are ≥44px targets at `--fs-4` with dividers; the strip scrolls sideways under the sticky ⌘ and # buttons and opens with the current tab in view.

### Figure (`figure` + `.vp`) · molecule
- **Anatomy:** viewport frame (white 1.5px edge) + caption (`figcaption`: **Viewport N.** + one sentence). Caption 8px under the image.
- **Side by side (`.plates`):** figures in a row share one height, so tops and bottoms align and captions start on one line. Each figure carries `style="--ar:W/H"` of its image and takes width in that ratio (no crop, no letterbox); the white edge is an inset outline so it adds no width. Phones stack them.

---

## 6. Rules for changing the system
1. **System first.** A new spacing, size or colour goes into the tokens first, then into the page. Never a raw value in a component.
2. **Change structure, not content.** Layout fixes touch tokens and spacing, not the copy or images nobody asked about.
3. **Check every page** at 1280, 1536 and 390 before merging: no horizontal overflow, no script errors, text edges still on one line.
4. **Add a line to the changelog below** with every change to this file.

## Changelog
- **2026-12-09** · v1: tokens, page grid, one right edge (PR 54) · 5 type sizes (PR 55) · 4px type and more negative space (PR 56) · narrower frame on laptops (PR 58) · Gestalt grouping (PR 60) · cover intro on the text edge (PR 61) · colour tokens for the chrome palette, last off-grid spacing moved onto the 4px scale, component specs (PR 62) · whole content drawn at 1920 proportions on desktop, 1 design px = 100vw/1920 (PR 63) · drawing grid and floating command line follow the scale (PR 64) · scale 1600 instead of 1920; home legend attached 16 under the cover (PR 65) · sheet head row: the first phase-tag row shares the title block's first row band (--tb-row = 2×s-4 + bubble), tags centred on the bubble, from 781px up (PR 67) · plates side by side: equal height via aspect-ratio widths, images align top and bottom (PR 68) · critique 4–8: legend swatch key, moments 3 + 2, command line docked in the status bar, phone tab bar ≥44px and scrollable, back link not sticky; phone cover–legend gap fixed to 16 (PR 69) · monogram only on the home cover (PR 70) · EN / TR language switch instead of "Türkçe oku" (PR 71) · thesis "Read the full thesis" moved into the cover button slot (PR 72) · new Bus widget detail page (bus.html, Sheet 04) with "Install on Android" in the cover button slot; status bar tab and BUS command open it (PR 73) · eyebrow label on the title block's head row on every detail sheet; list markers start on the text edge with a 24 hanging indent; `← Drawing set` in the status bar (this change).
