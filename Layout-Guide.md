# Layout guide

How to arrange a brassui screen. Each recipe here has a working screen in the repository that passes the layout audit; [[Examples]] has recordings of all of them.

## The shell

Every screen starts the same way:

```kotlin
class GuildScreen : BrassAppScreen("Guild", subtitle = "Ironforge", fit = Fit.FLOATING, maxWidth = 480f) {
    init {
        // build into body, which is already PAD inside the window
    }
}
```

Dialogs and tools are 300 to 420 wide, managers and catalogues 460 to 520. Design for 300 by 240 as the smallest size: things should reflow, shrink or fold there, never overlap.

A page inside the window has up to three bands:

```
body
├── header row (optional, 18 tall): tabs on the left, the page's primary action on the right
├── content: from the header + GAP down to the footer, with exactly one vertical scroll
└── footer (optional, 18 + BLEED_BOTTOM tall): pinned with y = 0.pixels(alignOpposite = true)
```

Pin the footer first, then give the content `height = BrassLayout.fillAbove(footer, gap = BrassSpacing.GAP)` so nothing runs under the buttons when the window shrinks.

## Building blocks

| Need | Use |
|---|---|
| a stack of things | `BrassVBox(gap)` |
| a row, maybe with things pushed right | `BrassHBox(gap)` with `spring()` |
| tiles or buttons that wrap | `BrassFlow(gapX, gapY, itemHeight, stretch = true)`, height from `contentHeight()` |
| weighted columns | `BrassGrid(weights, rowHeight)` |
| a titled card | `BrassPanel(title)`, or `flush()` for rows and tables |
| a heading inside a page | `BrassSectionHeader(title, count)` |
| a form | `BrassForm()` with `addField`, `addToggleRow`, `addSlider`, `addDropdown`, `addTextField`, `addRow`, `addButtons` |
| something that scrolls | `BrassScrollArea()`, or `BrassScrollArea.list()` for rows |
| tabs, a rail or a state switch | `BrassPages` with `tabs()` or `navRail()` |
| many sections | `BrassSidebar` with `BrassPages(slide = VERTICAL)` |
| list and detail | `BrassMasterDetail` |
| drill-down | `BrassNavStack` |
| a question | `BrassModal` |

[[Widgets]] shows each one; [[Navigation-and-Motion]] covers the navigation ones in depth.

## Lists

| Size | Recipe |
|---|---|
| up to about ten, fixed | a `BrassVBox(gap = 1f, bleed = false)` of `BrassListRow`s under a header, no scroll |
| tens to hundreds | `BrassListRow`s in `BrassScrollArea.list()`; `revealActions = true` when every row has keys |
| thousands | `BrassTable`, which scrolls itself |
| a hierarchy | `BrassTreeView` |

A row's title is a name, its subtitle one fact, `meta` a time or a count, a `tag` its status, and `action(...)` its commands with the dangerous one last. Selection is `BrassListRow.selectOnly(rows, picked)`.

## Recipes

### Dashboard

![dashboard](images/reference-dashboard.png)

One `BrassScrollArea` fills the body and everything goes into it. A section header over a `BrassFlow(stretch = true, itemHeight = BrassStat.HEIGHT)` of stat tiles (minimum width about 104, so four fit at 500 pixels and they wrap two by two at 300). A second flow holds columns of charts and short feeds; feeds show the latest five rows with a View all key in the header instead of scrolling inside the page.

### Settings

![settings](images/reference-settings.png)

Footer first: `BrassHBox` with Reset, a spring, Cancel and Save. One `BrassPages` page per category, each holding one `BrassForm`. `pages.navRail()` on the left at `BrassBreakpoint.proportional(0.24f, 84f, 120f)`, the pages to its right, and `BrassDivider.between(body, rail, pages, span = rail, inset = 0f)` between them. Both use `fillAbove(footer)`. Toggles go through `addToggleRow`, sliders show units in `format`, and short discrete choices are a `BrassTabSwitch(equalWidths = true)` in `addRow`.

### Sidebar screen

![server hub](images/example-hub.gif)

For more than about four sections: sidebar, page and optionally a detail pane, with one level of navigation.

- Sidebar at x 0, full height, `(width * 0.24).coerceIn(104, 140)` wide. Below about 440 pixels of body, 24 pixels (icons only) with a `TIGHT` gap instead of `GAP`.
- A home row first, then `header("Group")` and rows per kind. Each row carries the one number the player cares about, or none.
- Things that unlock later start `hidden = true` and arrive with `reveal(id)`.
- One pinned action under the rows with `footer(button, 18f)`.
- When page and detail don't fit side by side, put them in a `BrassMasterDetail` right of the sidebar.
- Inside a page, group with section headers instead of adding a second row of filter tabs.

### Large list

![registry](images/reference-registry.png)

An 18-pixel toolbar: a `BrassSearchField` that fills, and a category `BrassTabSwitch` on the right. The results region is a `BrassPages` state switch between the `BrassTable` and a `BrassEmptyState` with a Clear search action. The detail pane is a `BrassPanel("DETAILS", layout = FREE)` with its own state switch; update label text on selection rather than rebuilding children. Wide, the detail is a 128-pixel column; narrow, it drops below the table.

### Multi-tab manager

![guild](images/reference-guild.png)

A header row with `pages.tabs()` on the left (`width = min(contentWidth, body - actionWidth - GAP)` so the tabs shrink instead of overlapping) and the page's primary action on the right. Each page has at most one scroll; list-and-form pages use two sibling scrolls, never nested ones. A per-row destructive action opens a `BrassModal` with Cancel and the danger key. An empty tab is a `BrassEmptyState` with the action that fills it.

### Quest book

![quests](images/reference-quests.png)

Use `BrassQuestJournal` as the body. See [[Quests]].

## Dialogs

- A question: `BrassModal`, with the question as the title, at most two lines of body in a `BrassWrappedLabel`, and footer keys with the neutral one first and the answer last.
- A small form: `BrassPopup(title, modal = true).addTextField(...).addButtons(...).showModal(root, w, h)`.
- Something that can't be undone: a `BrassConfirmSlider` instead of a plain button.

## Responsive layouts

GUI scales make the same screen anywhere from very wide to cramped. `BrassFlow` reflows tiles, `pages.tabs()` shrinks and ellipsises, rails keep a proportional width, the sidebar folds, master/detail turns into a push, footers stay pinned and long text ellipsises. For structural switches, `BrassBreakpoint.bandOf(c)` gives compact (under 400), medium (under 900) and wide bands, and `BrassBreakpoint.columns(width, minItem)` says how many cells fit.

Decide layout in constraints from the parent's size, so a resize re-solves on the next frame:

```kotlin
detail.constrain {
    width = basicWidthConstraint { if (body.getWidth() >= 380f) 128f else body.getWidth() }
}
```

## Common mistakes

| Instead of | Use | Why |
|---|---|---|
| `ScrollComponent()` with a column inside | `BrassScrollArea()` | the gutter, scrollbar and bleed inset get forgotten |
| rows in `BrassScrollArea()` | `BrassScrollArea.list()` | the default gap spaces rows like keycaps |
| an empty state drawn over a table | a `BrassPages` state switch | the table still takes input under it |
| a table or chart inside a `BrassPanel` | under a section header, or in `panel.flush()` | the border doubles |
| `BrassFlow` without a height | `height = basicHeightConstraint { flow.contentHeight() }` | the flow is 0 tall and what follows overlaps it |
| a content-sized box placed with `alignOpposite` | `BrassHBox` or an explicit size | its x depends on its width, which depends on its x |
| `basicYConstraint { prev.getBottom() + 12f }` chains | `BrassVBox(gap)` | inserting a row breaks the chain |
| an invisible full-size wrapper added after other children | a wrapper sized to its own region | Elementa gives the click to the topmost component under the cursor, even an empty one |
| magic padding numbers | `BrassSpacing` | two panels padded differently look like two apps |
