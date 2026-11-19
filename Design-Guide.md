# Design guide

The house style for brassui screens. Follow these and a new screen looks like it belongs next to the others. The brassui-design skill in the repository checks the same rules.

## The look

Near-black ink surfaces, raised pixel keycaps, one accent colour (green in the default theme), Minecraft's own font, square corners and 1-pixel rules.

The font has one size. Hierarchy comes from colour, capitals and position: titles in `UI_TEXT_HOVER`, body text in `UI_TEXT`, captions and meta in `UI_TEXT_DARK`, section captions in capitals. `BrassStat`'s large value is the only scaled text.

Every edge sits on a whole pixel. Use whole-number sizes and offsets, and avoid percentage splits that land a 1-pixel rule between pixels.

## Hard rules

1. Every full screen is a `BrassAppScreen`, built into its padded `body`.
2. Only brass widgets: `BrassLabel` and `BrassWrappedLabel` for text, never `UIText`; `BrassPanel` for cards, never a `UIBlock` with an outline; `BrassScrollArea`, `BrassForm` or a virtual list for scrolling.
3. One vertical scroll per region. A scroll inside a scroll traps the mouse wheel. If a fixed-height viewer genuinely needs one, excuse it in code with `BrassLayoutAudit.allow(c, "nested-scroll", "reason")`.
4. Nothing paints outside its box. Keycaps draw 1 pixel past their bounds on the sides and top and 4 pixels below. The containers that clip (`BrassVBox`, `BrassFlow`, `BrassScrollArea`, `BrassForm`, `BrassPanel`) leave that room; a bare container doesn't.
5. Spacing comes from `BrassSpacing`: `PAD` (8) inside cards and windows, `GAP` (8) between cards, `TIGHT` (4) between a caption and its control, `SECTION_GAP` (10) between sections, 1 between list rows. Nothing sits closer than 4 pixels to a window edge.
6. Tabs and pages are `BrassPages`. Don't stack hidden containers by hand and don't detach a page to hide it.
7. Footers are pinned first, and the region above uses `BrassLayout.fillAbove(footer)`.
8. Lists over about 200 rows are virtual (`BrassTable` or a `BrassVirtualList`).
9. Every list has an empty state, switched in with a `BrassPages` state switch rather than drawn over the list.
10. Destructive actions use `BrassAccent.DANGER` and ask first, with a `BrassModal` or a `BrassConfirmSlider` for things that can't be undone.
11. Popups and menus open through `BrassModal.show`, `BrassPopup.show` and `BrassContextMenu.show`, which attach on the next frame. Adding to the window from inside a click handler throws.
12. Run the layout audit on every state you changed. A screen with audit errors isn't done.

## Structure

- A screen is a window with a title (what it is) and a subtitle (which one: "client", "Ironforge").
- Under the title: tabs or a nav rail, then section headers, then rows. Don't add more levels.
- Group with section headers and space. Use a `BrassPanel` for something that is a separate object, such as a details pane, not for every heading.
- Self-framed widgets (`BrassTable`, `BrassChart`, `BrassBarChart`, `BrassCodeView`, `BrassTextArea`, `BrassEmptyState`) go under a header. Inside a panel they double the border; use `panel.flush()` or `chrome = BrassChrome.NONE` there.
- More than about four sections, sections of different kinds, or sections that unlock later: use a `BrassSidebar`, not a tab row. See [[Navigation-and-Motion]].
- A list with details: `BrassMasterDetail`, which turns into a push when there isn't room. Never squeeze the list into a sliver.
- Text is short. Captions are one to three words, row titles are names, subtitles are one fact, an empty state has one sentence. Put explanations in a tooltip.

## States

All of these are built into the widgets; don't repaint them by hand.

| State | Keycaps | Rows |
|---|---|---|
| hover | fill and border lighten | `ROW_HOVER` fill |
| pressed | the key sinks 1 pixel | |
| selected | `selected = true` gives the accent fill | `BrassPaint.selection`: selected fill, accent wash fading right, a 2-pixel bar and a notch |
| keyboard focus | a 2-pixel accent ring | a ring around the row |
| disabled | `disable("why")` dims it and the reason becomes the tooltip | `active = false` darkens the title |
| loading | `BrassLoading`, `BrassProgressBar`, `BrassSkeleton` | |
| result | `BrassToast`, tags, `GOOD`/`WARN`/`DANGER` text | |

Every selected row in the kit uses `BrassPaint.selection`. If you paint your own row, call it and keep the label at least 4 pixels clear of the bar.

## Density

- Compact, for lists, logs and inventories: 18-pixel rows, 1-pixel gaps, meta on the right, action keys revealed on hover (`revealActions`).
- Standard, for forms and managers: `BrassForm`'s rhythm.
- Spacious, for dashboards and empty states: `BrassStat` tiles with `SECTION_GAP` between groups.

Standard heights: title bar 20, buttons and inputs 18 to 20, tab strip 18, toggle 40 by 18, checkbox 13, list row 18 (26 with a subtitle), section header 11 (18 with a control), stat 56, tag 9.

## Screen types

| Screen | What it looks like | Example |
|---|---|---|
| Dashboard | numbers first, one chart, a short feed with View all | `-Dui.screen=dashboard` |
| Settings | nav rail and forms, pinned Save and Cancel | `-Dui.screen=settings`, `-Dui.screen=mod-settings` |
| Manager | tabs and rows with actions, confirmations for danger | `-Dui.screen=guild` |
| Catalogue | search and filters, a virtual table, a detail pane, a real empty state | `-Dui.screen=registry` |
| App menu | sidebar with live counts, rows that unlock later | `-Dui.screen=hub` |
| Dialog | `BrassModal`: the question as its title, two lines at most, buttons bottom right | |

All of them are recorded on [[Examples]].

## Motion

Motion is built in and shared: hover and press colours ease, a screen's widgets arrive on a short cascade, windows pop open, toasts slide, and page and level switches use one glide (`BrassMotion`). Don't add your own. [[Navigation-and-Motion]] has the details.

## Before you call a screen done

- `BrassAppScreen` shell, content in `body`, a noun for the title.
- Only brass widgets, `Colors` roles and `BrassSpacing` values.
- At most one vertical scroll per region.
- Long text, zero items, one item, five thousand items and a 300 by 240 window all look right.
- Tabs keep their scroll and selection when you leave and come back.
- Footer pinned, primary action on the right, danger confirmed.
- Layout audit clean on every state, and you looked at the screenshots.
