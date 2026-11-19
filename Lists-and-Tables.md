# Lists and tables

Which list to use, and how to build each one. Members are on [[API-Surface]] and [[API-Layout]].

| Size | Use |
|---|---|
| up to about ten fixed rows | a `BrassVBox(gap = 1f, bleed = false)` of `BrassListRow`s, no scroll |
| tens to a few hundred interactive rows | `BrassListRow`s in `BrassScrollArea.list()` |
| thousands of rows, columns, sorting | `BrassTable` |
| a hierarchy | `BrassTreeView` |
| thousands of custom rows | your own `BrassVirtualList` subclass |
| thousands of items to drag | `BrassVirtualSlotList` (see [[Inventory]]) |

## BrassListRow

![list-row](images/list-row.gif)

```kotlin
class BrassListRow(
    var title: String,
    var subtitle: String? = null,
    var icon: BrassIcons.Icon? = null,
    onClick: ((BrassListRow) -> Unit)? = null,
) : BrassWidget(), BrassFocusable
```

A row is 18 pixels tall, or 26 with a subtitle (`HEIGHT`, `HEIGHT_TWO_LINE`). From left to right:

| Part | Set with |
|---|---|
| leading icon | `icon` |
| leading visual instead of an icon (a head, an item) | `leading(component, width)` |
| badge before the title (a rank tag) | `badge(component, width)` |
| title and subtitle | constructor, or `title` / `subtitle` |
| title colour | `titleColor = { Colors.DANGER }` |
| meta text on the right (a time, a count) | `meta = "4m"` |
| status tag | `tag("ONLINE", BrassTagStyle.SUCCESS)`; `tag(null)` removes it |
| action keys at the far right | `action(icon, tooltip, accent, detail) { }` |
| keys only on hover or selection | `revealActions = true` |
| right-click | `onContextMenu = { x, y -> }` |

Everything is fitted to the row's width: the meta goes first when it gets tight, then the tag, then the title ellipsises. Action keys always stay.

```kotlin
val rows = ArrayList<BrassListRow>()
val list = BrassScrollArea.list().constrain { width = 100.percent(); height = 100.percent() } childOf body

members.forEach { m ->
    val row = BrassListRow(m.name, "${m.role} · ${if (m.online) "online" else "offline"}") { r ->
        BrassListRow.selectOnly(rows, r)
        showDetails(m)
    }
        .leading(BrassPlayerHead(m.name, size = 16f), 16f)
        .tag(if (m.online) "ONLINE" else null, BrassTagStyle.SUCCESS)
        .action(BrassIcons.CROWN, "Change role") { changeRole(m) }
        .action(BrassIcons.CLOSE, "Kick", BrassAccent.DANGER, detail = "They can rejoin with an invite") { confirmKick(m) }
    row.revealActions = true
    row.meta = m.lastSeen
    rows += row
    list.add(row)
}
```

`BrassListRow.selectOnly(rows, row)` selects one row and clears the others. Hover and selection are drawn inside the row, and a selected row uses the shared selection look (`BrassPaint.selection`). Rows are focusable: Tab reaches them and Enter clicks them.

Rows in `BrassScrollArea.list()` are 1 pixel apart. In a plain `BrassScrollArea()` they'd be 6 apart, which looks like a stack of buttons.

### Updating rows

Change a row's fields and it redraws. To rebuild a list from new data, `list.clear()` and add the new rows, and keep the scroll position with `BrassScrollMemory` (see [[Navigation-and-Motion]]).

## BrassTable

![table](images/table.gif)

```kotlin
class BrassTable<T>(
    columns: List<Column<T>>,
    rows: List<T> = emptyList(),
    rowHeight: Float = 16f,
    onSelect: ((T, Int) -> Unit)? = null,
)

class Column<T>(val title: String, val weight: Float = 1f, val sortBy: ((T) -> Comparable<*>)? = null, val cell: (T) -> String)
```

A virtualized table: it only draws the visible rows, so 5,000 rows cost the same as 20. It has a header, zebra stripes, its own frame and its own scrolling.

```kotlin
data class Entry(val time: Long, val who: String, val what: String)

val table = BrassTable(
    listOf(
        BrassTable.Column<Entry>("Time", 0.7f, sortBy = { it.time }) { formatTime(it.time) },
        BrassTable.Column<Entry>("Player", 1.2f, sortBy = { it.who }) { it.who },
        BrassTable.Column<Entry>("Action", 2.5f) { it.what },
    ),
    log,
) { entry, _ -> showEntry(entry) }
table.constrain { width = 100.percent(); height = 100.percent() } childOf page
```

| Member | Meaning |
|---|---|
| `setRows(list)` | replace the data (keeps the sort) |
| `sortBy(i)` | sort by column `i`; clicking a header does this, a second click reverses it |
| `sortColumn`, `sortDescending` | the current sort |
| `select(i)`, `selected()`, `selectedIndex` | selection |
| `scrollTo(i)`, `scrollToEnd()` | scrolling |
| `moveSelection(delta)` | move the selection by `delta` rows |

Weights split the width between columns. Only columns with `sortBy` can be sorted. Put a table under a section header, not inside a panel, so its frame isn't doubled.

### With search and an empty state

```kotlin
val state = BrassPages()
state.page("results") { table childOf it }
state.page("empty") {
    BrassEmptyState(BrassIcons.SEARCH, "No matches", "Try a different search").withAction("Clear search") { search.setQuery("") } childOf it
}

lateinit var search: BrassSearchField
search = BrassSearchField("Search the log…") { q ->
    val found = if (q.isBlank()) log else search.filter(log) { "${it.who} ${it.what}" }
    table.setRows(found)
    state.select(if (found.isEmpty()) "empty" else "results")
}
```

`filter` ranks by fuzzy match, so typing "stv" finds "Steve".

## BrassTreeView

![tree-view](images/tree-view.png)

```kotlin
class BrassTreeView<T>(
    roots: List<T> = emptyList(),
    childrenOf: (T) -> List<T>,
    label: (T) -> String,
    tag: ((T) -> Pair<String, BrassTagStyle>?)? = null,
    icon: ((T) -> BrassIcons.Icon?)? = null,
    rowHeight: Float = BrassFont.LINE + 6f,
    onSelect: ((T, Int) -> Unit)? = null,
)
```

```kotlin
val tree = BrassTreeView(
    roots = listOf(project),
    childrenOf = { it.children },
    label = { it.name },
    icon = { if (it.children.isEmpty()) BrassIcons.FILE else BrassIcons.FOLDER },
    tag = { if (it.modified) "M" to BrassTagStyle.WARNING else null },
) { node, _ -> open(node) }
tree.expandTo(1)
```

| Member | Meaning |
|---|---|
| `setRoots(list)` | new data |
| `refresh()` | re-read children after the data changed |
| `toggle(item)`, `isExpanded(item)` | open and close |
| `expandTo(depth)` | open everything down to a depth |
| `onToggle = { item, open -> }` | lazy loading: fetch children when a node opens |

Right and Left arrows open and close the selected node. The tree is virtualized like the table.

## Your own virtual list

When rows are custom drawings and there are thousands of them, subclass `BrassVirtualList` instead of creating a component per row:

```kotlin
class LogList : BrassVirtualList<LogLine>(rowHeight = 12f) {
    override fun paintRow(m: UMatrixStack, item: LogLine, index: Int, x: Float, y: Float, w: Float) {
        BrassFont.draw(m, this, item.time, x + 4f, y + 2f, Colors.UI_TEXT_DARK)
        BrassFont.draw(m, this, BrassFont.fit(this, item.text, w - 60f), x + 56f, y + 2f, item.color)
    }
}

val log = LogList()
log.setItems(lines)
log.scrollToEnd()
```

You get scrolling, the scrollbar, selection (drawn with the shared selection look), keyboard navigation and culling. Override `headerHeight` and `paintHeader` for a header, and `onRowClick` for clicks. `BrassTable`, `BrassTreeView`, `BrassCodeView` and `BrassMarkdown` are all built this way.

## Charts and stats beside lists

Dashboards pair lists with `BrassStat` tiles and `BrassChart` / `BrassBarChart`. See [[Widgets]] and the dashboard recipe on [[Layout-Guide]].
