# Navigation and motion

This page covers how a brassui screen moves between views: pages with tabs or a nav rail, the sidebar, drill-down levels, list and detail, and screens opened over other screens. All of it shares one motion, described at the end.

![server hub example](images/example-hub.gif)

*The [[Examples]] server hub: sidebar rows sliding pages, a hidden row revealed, a tab strip sliding sideways, master/detail folding into a push on a narrow window.*

## Pages: BrassPages

`BrassPages` holds a set of pages that all fill the host. One is live at a time. The others stay attached but go inert: they don't draw, don't take clicks or hover, and Tab skips them. Because they stay attached, their bindings, scroll positions, typed text and selections are still there when you come back. Pages are built lazily the first time they are shown.

```kotlin
val pages = BrassPages(slide = BrassPages.Slide.HORIZONTAL)
pages.page("Members") { root -> buildMembers(root) }
pages.page("Roles") { root -> buildRoles(root) }
pages.page("Log") { root -> buildLog(root) }

pages.tabs(equalWidths = true).constrain { width = 100.percent(); height = 18.pixels() } childOf header
pages.constrain { y = 26.pixels(); width = 100.percent(); height = 100.percent() - 26.pixels() } childOf body
```

Never hide a page by detaching it. `BrassLifecycle` disposes a detached subtree's bindings within about half a second.

### Slide

`slide` decides how a switch moves:

| `Slide` | Use with | Motion |
|---|---|---|
| `NONE` (default) | state switches (results / empty) | none |
| `HORIZONTAL` | `tabs()` | the next tab comes in from the right, an earlier one from the left |
| `VERTICAL` | `navRail()` or `BrassSidebar` | a lower row comes up from below, a higher one down from above |

![pages-slide](images/pages-slide.gif)

Only the player's own switch slides. A click on the tab strip or the rail slides; `pages.select(...)`, a write to `pages.selection`, or a screen rebuilt with fresh data lands at once. Motion answers something the player did and never plays while state changes under them. If you build your own strip (one that hides some pages, say), call `pages.pick(i)` from it to get the player's slide.

### Tabs and the nav rail

`pages.tabs()` returns a `BrassTabSwitch` bound to the selection, with `shrinkToFit` on so the labels ellipsise instead of overlapping a header button. Give it `width = min(contentWidth, room)`.

![nav-rail](images/nav-rail.gif)

`pages.navRail(pinnedBottom, pinnedTop)` returns a vertical `BrassNavRail` bound to the selection. A page made with an icon (`pages.page("Audio", BrassIcons.SOUND) { }`) shows that icon on its rail row.

- `pinnedTop` rows are headline keycaps (Overview, Home) set apart from the rest by a separator. Added in 2.11.
- `pinnedBottom` rows sit at the bottom of the rail (Settings, About, Log out). Added in 2.10.
- Rows run to the rail's right edge. In the rare rail that scrolls, the scrollbar draws over the rows rather than taking a column.

![mod settings example](images/example-mod-settings.gif)

*The [[Examples]] mod settings screen: a rail with one pinned top row and one pinned bottom row, vertical slides, and a keybinds page that drills down with `BrassNavStack`.*

```kotlin
val pages = BrassPages(slide = BrassPages.Slide.VERTICAL)
pages.page("Overview", BrassIcons.HOME) { overview(it) }
pages.page("Performance", BrassIcons.BOLT) { performance(it) }
pages.page("Keybinds", BrassIcons.KEYBOARD) { keybinds(it) }
pages.page("About", BrassIcons.INFO) { about(it) }

val rail = pages.navRail(pinnedBottom = 1, pinnedTop = 1)
```

### Pages as a state switch

`BrassPages` with no tabs is how a region swaps between results and an empty state. Draw the empty state on its own page; never lay it over the list.

```kotlin
val state = BrassPages()
state.page("results") { table childOf it }
state.page("empty") { BrassEmptyState(BrassIcons.SEARCH, "No results").withAction("Clear search") { search.setQuery("") } childOf it }
lateinit var search: BrassSearchField
search = BrassSearchField("Search items…") { q ->
    val rows = search.filter(items) { it.name }
    table.setRows(rows)
    state.select(if (rows.isEmpty()) "empty" else "results")
}
```

## The sidebar: BrassSidebar

For a screen with more than four or so sections, sections of different kinds, or sections that unlock later, use a sidebar instead of a row of tabs. It is the single level of navigation for the screen.

![sidebar](images/sidebar.gif)

Each row has an icon, a name, a live count on the right and an optional progress hairline under the name. The count reads as "needs you" in the accent colour (`accent = true`: unread mail, quests ready to claim) or as plain status in the dark text colour (`accent = false`: "3/6"). Return null from `meta` when there is nothing worth counting; an empty count is better than a meaningless one. Group captions come from `header(...)`.

```kotlin
val pages = BrassPages(slide = BrassPages.Slide.VERTICAL)
val side = BrassSidebar(pages)
    .item("home", "Home", BrassIcons.HOME, pages.page("Home") { home(it) })
    .header("Community")
    .item("players", "Players", BrassIcons.USERS, pages.page("Players") { players(it) }, meta = { "$online/20" }, accent = false)
    .item("mail", "Mail", BrassIcons.MAIL, pages.page("Mail") { mail(it) }, meta = { unread.takeIf { it > 0 }?.toString() })
    .header("World")
    .item("claims", "Claims", BrassIcons.FLAG, pages.page("Claims") { claims(it) }, meta = { "3/5" }, accent = false, progress = { 0.6f })
    .item("events", "Events", BrassIcons.STAR, pages.page("Events") { events(it) }, hidden = true)
side.footer(BrassButton("Start event", BrassAccent.BRASS) { startEvent() }, 18f)
```

Clicking a row slides its page in. `side.select(id)` does the same from code, as if the player had clicked. `onSelect` fires on every change.

### Hidden rows and reveal

A row created with `hidden = true` is zero pixels tall. `side.reveal(id)` grows it in on a spring over half a second, pulses a warm border in `revealColor` for about two seconds, and leaves a NEW dot until the row is next visited. `reveal(id, open = false)` reveals it without taking the player off their current page, which is what you want when something unlocks while they are busy elsewhere. The sidebar makes no sound, so play one from your own code.

Use this for content the player shouldn't know about yet. A greyed-out row for a locked chapter gives the surprise away, and a menu that rebuilds itself to add a tab loses scroll, selection and half-typed text.

### Folding

Narrower than `compactBelow` (60 pixels by default) the sidebar shows icons only and moves names and counts into tooltips. A good rule: give it `(width * 0.24).coerceIn(104, 140)` normally and 24 pixels once the screen body drops below about 440, with a 4-pixel gap to the page instead of 8.

```kotlin
fun narrow() = body.getWidth() < 400f
side.constrain { width = basicWidthConstraint { if (narrow()) 24f else (body.getWidth() * 0.24f).coerceIn(104f, 132f) }; height = 100.percent() }
```

## Drill-down: BrassNavStack

A stack of levels, phone style. `push` slides the new level in from the right while the one under it drifts left and dims; `pop` reverses it. The levels underneath are kept as they were, so their tab, scroll position, typed text and focus are exactly as the player left them.

![nav-stack](images/nav-stack.gif)

```kotlin
val nav = BrassNavStack().constrain { width = 100.percent(); height = 100.percent() } childOf host
nav.push(worldList, animate = false)
worlds.forEach { w -> worldList.add(BrassListRow(w.name, w.seed) { nav.push(worldDetail(w)) }) }
BrassButton("Back") { nav.pop() }
```

| Call | Does |
|---|---|
| `push(level, animate)` | adds a level on top |
| `pop(animate)` | back one level; false if already at the root |
| `popTo(level)` | back to a level further down |
| `popInto(level)` | goes back to a parent that was never on the stack |
| `replaceTop(level)` | swaps the top level in place, no motion |
| `clear()` | drops every level |
| `depth`, `current`, `stack`, `animating` | read the state |

While a level slides in, its widgets play their entrance cascade one after another. A level coming back on `pop` doesn't cascade, since it was already on screen. Levels under the top are inert, so the layout audit and culling skip them.

## List and detail: BrassMasterDetail

A list beside its details while there is room, and a single column when there isn't. When the master would get narrower than `minMaster`, the detail is pushed over the list like a phone screen: it slides in from the right over a dimmed list, with a back key on top. Back, Escape and `close()` slide it out.

![master-detail](images/master-detail.gif)

```kotlin
val md = BrassMasterDetail(detailWidth = { 150f }, minMaster = 130f)
md.backLabel = { "Players" }
val list = BrassScrollArea.list() childOf md.master
BrassPanel("DETAILS") childOf md.detail

players.forEach { p -> list.add(BrassListRow(p.name, p.role) { show(p); md.open() }) }
pages.selection.onChange { md.reset() }
```

Call `open()` only on the player's own pick. Call `reset()` (no slide) when the master switches to a different list, so a new page doesn't open on the last item's detail. `stacked` and `detailShown` tell you which layout is active.

## Keeping scroll positions: BrassScrollMemory

When you rebuild a view from new data, its scroll views start at the top again. `BrassScrollMemory` saves and restores them by their order in the tree.

```kotlin
val offsets = BrassScrollMemory.capture(page)
rebuild(page)
BrassScrollMemory.restore(page, offsets)
```

A rebuilt view has no height until it has been laid out, so `restore` keeps retrying for a few frames until the offsets stick.

## Screens over screens

Since 2.9, Escape closes a `BrassScreen` straight back to the game (`escapeClosesToGame`, on by default). The close waits one frame; closing inside the key press let the same Escape reach the game and open the pause menu.

`screen.over(previous)` opens a brassui screen above another one, a map for example. The screen below keeps drawing through a see-through backdrop (`BrassScreen.SEE_THROUGH`), and closing goes back to it through `goBack()` and the platform's `showScreen`.

```kotlin
val parent = Minecraft.getInstance().screen
Minecraft.getInstance().setScreen(WaypointScreen().over(parent))
```

## The shared motion: BrassMotion

Page switches, sidebar slides, nav-stack levels and the master/detail push all move the same way:

| Constant | Value | Meaning |
|---|---|---|
| `DURATION` | 0.55 s | length of a move, most of it the settle |
| `TRAVEL` | 0.35 | how far (of the width or height) the arriving view starts out |
| `DRIFT` | 0.12 | how far the leaving view drifts the other way |
| `OUT` | 0.4 | share of the move by which the old view has faded out |
| `IN` | 0.5 | share of the move by which the new view has faded in |

The arriving view follows a critically damped spring, so it starts quickly and settles without overshoot. The leaving view fades out early, so the two are never half-visible on top of each other. Offsets are rounded to whole pixels to keep pixel art crisp, and the moving views are drawn through the matrix rather than relaid out, so hit-testing uses the resting bounds while a move runs.

If you build your own transition, use the same functions:

```kotlin
val x = BrassMotion.arrive(progress, direction, width)
val alpha = BrassMotion.fadeIn(progress)
```

Other motion in the kit is built into the widgets: keycaps ease their colours on hover and sink on press, windows pop open and closed, toasts slide, and a screen's widgets arrive on a short diagonal cascade. Set `entranceEnabled = false` on widgets that are rebuilt many times a second. `BrassQuestTree` is the one deliberately lively widget (flowing wires, pop-in, camera glides); `animated = false` turns all of that off.
