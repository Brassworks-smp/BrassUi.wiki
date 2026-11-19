# Widgets

Every widget in brassui 2.17.1, grouped by what you would reach for it to do. Each one is shown as it renders on the desktop host. Widgets you can interact with have a recording of someone using them; the rest are stills. Every capture comes from the widget's own demo, so you can open any of them yourself:

```sh
./gradlew :desktop:run -Dui.demo=<id>
```

The id is the image name (`toggle`, `tab-switch`, `quest-tree`...). Packages are all under `net.swzo.brass.ui`.

This page is the visual catalogue. Each area has a guide with the details: [[Navigation-and-Motion]] (pages, sidebar, nav rail, nav stack, master/detail), [[Forms]], [[Lists-and-Tables]], [[Dialogs-and-Overlays]], [[Text-and-Code]], [[Icons-and-Media]], [[Inventory]], [[Quests]] and [[Node-Editor]]. Every constructor and member is on the [[API-Reference]] pages.

- [Buttons](#buttons)
- [Choices](#choices)
- [Values](#values)
- [Text entry](#text-entry)
- [Text and labels](#text-and-labels)
- [Layout](#layout)
- [Surfaces and dialogs](#surfaces-and-dialogs)
- [Lists and data](#lists-and-data)
- [Feedback](#feedback)
- [Game content and media](#game-content-and-media)

## Buttons

### BrassButton

![button](images/button.gif)

The keycap. It sinks one pixel when pressed and eases its colours on hover. `onClick` is a constructor parameter; Elementa's own `onMouseClick` appends listeners and is the wrong place for it.

```kotlin
BrassButton("Primary action", BrassAccent.BRASS) { save() }
    .constrain { width = 120.pixels(); height = 20.pixels() }
```

`disable("Needs op level 2")` dims it and turns the reason into its tooltip. `selectable = true` with `selected = true` gives the accent fill for a toggled state.

### BrassIconButton

![icon-button](images/icon-button.gif)

An icon and a label on one key.

```kotlin
BrassIconButton("Settings", BrassIcons.GEAR) { openSettings() }
```

### BrassSquareButton

![square-button](images/square-button.gif)

Icon only. It has no text, so always give it a tooltip.

```kotlin
val trash = BrassSquareButton(BrassIcons.TRASH, BrassAccent.DANGER) { delete() }
BrassTooltip.attach(trash, "Delete")
```

## Choices

### BrassToggle

![toggle](images/toggle.gif)

An on/off switch, 40 by 18. In forms use `BrassForm.addToggleRow`, which lays the caption and the switch out for you.

```kotlin
BrassToggle(initial = true) { on -> config.particles = on }
```

### BrassCheckbox

![checkbox](images/checkbox.gif)

13 by 13. To let the label next to it toggle it too, call `box.proxiedBy(label)`.

```kotlin
BrassCheckbox(initial = false) { checked -> agree = checked }
```

### BrassRadioGroup

![radio-group](images/radio-group.gif)

Not a component. It ties a set of checkboxes together so only one stays checked.

```kotlin
val group = BrassRadioGroup<String>(initial = "normal") { mode = it }
group.register("easy", easyBox)
group.register("normal", normalBox)
```

### BrassTabSwitch

![tab-switch](images/tab-switch.gif)

A segmented control and the tab strip. `equalWidths` splits the width evenly with the gaps taken out; `shrinkToFit` ellipsises the labels when the strip runs out of room. Since 2.9 each tab can carry a tooltip.

```kotlin
BrassTabSwitch(listOf("Overview", "Details", "History"), equalWidths = true) { i -> show(i) }
    .tooltip(2, "History", "Every change in the last 30 days")
```

For real tabs, use `BrassPages.tabs()` instead of building the strip by hand (see [[Navigation-and-Motion]]).

### BrassDropdown

![dropdown](images/dropdown.gif)

Options are id to label pairs. The callback gets the id.

```kotlin
BrassDropdown(listOf("low" to "Low detail", "med" to "Medium detail", "high" to "High detail"), "low") { id -> quality = id }
```

### BrassScrollSelector

![scroll-selector](images/scroll-selector.gif)

A ‹ value › cycler. Clicking the right half steps forward and the left half steps back.

```kotlin
BrassScrollSelector(listOf("Low", "Medium", "High", "Ultra")) { i -> preset = i }
```

### BrassChips

![chips](images/chips.gif)

Removable chips in the tag style.

```kotlin
val chips = BrassChips()
chips.set(listOf(BrassChips.Chip("survival", BrassTagStyle.SUCCESS), BrassChips.Chip("modded", BrassTagStyle.INFO)))
chips.onRemove = { label -> tags.remove(label) }
```

### BrassColorPicker

![color-picker](images/color-picker.gif)

Saturation/value square, hue strip and a hex field.

```kotlin
BrassColorPicker(Colors.BRASS_500) { color -> accent = color }
```

### BrassKeybind

![keybind](images/keybind.gif)

Click it, then press the key or mouse button to bind. Values are `BrassKeyChord(code, ctrl, shift, alt)`.

```kotlin
BrassKeybind(BrassKeyChord(GLFW.GLFW_KEY_G)) { chord -> bindings["grid"] = chord }
```

## Values

### BrassSlider

![slider](images/slider.gif)

Drag to scrub; hold Shift for fine steps. While you hover or drag, the min and max are painted at the track ends.

```kotlin
BrassSlider(0f, 100f, 24f, format = { "${it.toInt()}%" }) { v -> volume = v }
```

### BrassRangeSlider

![range-slider](images/range-slider.gif)

Two handles over a `BrassRange`.

```kotlin
BrassRangeSlider(BrassRange(0f, 100f), low = 15f, high = 85f, suffix = "%") { lo, hi -> filter(lo, hi) }
```

### BrassNumberInput

![number-input](images/number-input.gif)

Stepper keys on each side, and you can drag across the value to scrub it.

```kotlin
BrassNumberInput(BrassRange(0f, 100f, step = 1f), initial = 42f, suffix = "%") { v -> limit = v }
```

### BrassConfirmSlider

![confirm-slider](images/confirm-slider.gif)

Hold to confirm. Use it for actions that can't be undone, in place of a plain red button.

```kotlin
BrassConfirmSlider("Hold to delete world") { deleteWorld() }
```

## Text entry

### BrassTextInput

![text-input](images/text-input.gif)

One line. The first parameter is `initial`, not `text`. `onSubmit` fires on Enter, `setTextSilently` changes the text without firing listeners, and `onInputKey` lets a host see keys first (autocomplete uses it).

```kotlin
BrassTextInput("", "Server name") { text -> name = text }
```

### BrassSearchField

![search-field](images/search-field.gif)

Debounced, with a fuzzy filter helper.

```kotlin
val search = BrassSearchField("Search items…") { q -> table.setRows(search.filter(items) { it.name }) }
```

### BrassAutocomplete

Attaches a suggestion menu to any `BrassTextInput`. Arrow keys move through it, Enter or Tab picks. Suggestions can carry a detail line and an icon.

```kotlin
BrassAutocomplete(input, layer = { window }) { text ->
    players.filter { it.startsWith(text, true) }.map { BrassAutocomplete.Suggestion(it, detail = "online") }
}
```

### BrassTextArea

![text-area](images/text-area.png)

Multi-line, scrolls itself, so give it a fixed height. With `language = "json"` it highlights; with `lineNumbers`, `indentOnTab` and `wrap = false` it becomes a small code editor with undo/redo. Those options default to plain-text behaviour, so Tab still moves focus unless you turn indenting on.

```kotlin
BrassTextArea("", "Description")
BrassTextArea(json, language = "json", lineNumbers = true, indentOnTab = true, wrap = false)
```

## Text and labels

### BrassLabel

![label](images/label.png)

One line, sized to its text, ellipsised when constrained narrower. `fitWidth()` keeps it inside a fixed column, `copyable()` lets Ctrl+C copy it, `bind(state)` follows a `BrassState<String>`.

```kotlin
BrassLabel("Label text", Colors.UI_TEXT).fitWidth()
```

### BrassWrappedLabel

![wrapped-label](images/wrapped-label.png)

Set its width and the height follows the text.

```kotlin
BrassWrappedLabel(longText).constrain { width = 100.percent() }
```

`BrassText.label`, `body`, `heading`, `wrapped` and `plain` are short factories over these two.

### BrassTag

![tag](images/tag.png)

A 9-pixel small-caps chip. Styles: `SUCCESS`, `WARNING`, `ERROR`, `INFO`, `NEUTRAL`, `STRONG`, `SUBTLE`, `NEW`, `BETA`, `DEPRECATED`.

```kotlin
BrassTag("ONLINE", BrassTagStyle.SUCCESS)
```

### BrassTimeAgo

![time-ago](images/time-ago.png)

"4m ago", and it keeps ticking.

```kotlin
BrassTimeAgo(lastSeenMillis)
```

### BrassCodeView and BrassMarkdown

![code-view](images/code-view.png) ![markdown](images/markdown.png)

Highlighted code with a gutter, and markdown (headings, lists, inline code, links). Both are virtualized and scroll themselves.

```kotlin
BrassCodeView(source, language = "kotlin")
BrassMarkdown(readme) { link -> openLink(link) }
```

## Layout

The full guide is [[Layout-Guide]]. These are the building blocks.

### BrassVBox and BrassHBox

Stacks with a gap. A `BrassVBox` is as wide as its parent and as tall as its children. A `BrassHBox` is as wide as its children added up; put a `spring()` in it and it spans its parent, pushing what follows to the right.

```kotlin
BrassHBox(gap = 8f).add(reset).spring().add(cancel, save)
```

### BrassFlow

![flow](images/flow.png)

Wrapping rows. Add children with `add(component, minWidth)`; `childOf` leaves the flow's item list empty and nothing flows. Set its height from `contentHeight()`.

```kotlin
val flow = BrassFlow(gapX = 8f, gapY = 8f, itemHeight = 18f, stretch = true)
modes.forEach { flow.add(BrassButton(it) {}, 70f) }
flow.constrain { height = basicHeightConstraint { flow.contentHeight() } }
```

### BrassGrid

![grid](images/grid.png)

Weighted columns. Set the width; the height follows.

```kotlin
BrassGrid(listOf(1f, 1f, 1f), rowHeight = 18f).add(one, two, three, four, five, six)
```

### BrassForm

![form](images/form.png)

A scrolling stack of labelled rows built by chaining, and readable back afterwards.

```kotlin
BrassForm()
    .addTextField("Server", "survival.example.net")
    .addDropdown("Difficulty", listOf("easy" to "Easy", "normal" to "Normal"), "normal")
    .addToggleRow("Hardcore", false)
    .addSlider("View distance", 2f, 32f, 12f, step = 1f, format = { "${it.toInt()} chunks" })
```

`form.values()`, `text(label)`, `flag(label)` and `number(label)` read it back.

### BrassSectionHeader

![section-header](images/section-header.png)

An uppercase caption, an optional count and a hairline, with room for one control on the right.

```kotlin
BrassSectionHeader("Recent activity", "12").trailing(BrassButton("View all") {}, 52f)
```

### BrassDivider

![divider](images/divider.png)

A recessed 2-pixel rule. `BrassDivider.between(parent, left, right)` draws one in the gap between two regions.

### BrassSplitPane

![split-pane](images/split-pane.gif)

Two panes with a draggable divider.

```kotlin
BrassSplitPane(first = worldList, second = details, split = 0.38f)
```

### BrassScrollArea

The scroll view. It reserves the scrollbar gutter and insets content by the keycap bleed. `BrassScrollArea.list()` is the variant for rows (1-pixel gap, no bleed). `reserveBar = false` lets the bar draw over the content instead of taking a column.

```kotlin
val list = BrassScrollArea.list() childOf host
rows.forEach { list.add(it) }
```

### BrassPagination

![pagination](images/pagination.gif)

```kotlin
BrassPagination(total = 12, current = 1) { page -> load(page) }
```

## Surfaces and dialogs

### BrassPanel

![panel](images/panel.png)

A titled card that never clips its own border. `add()` stacks rows, `row()` lays a wrapping button row, `flush()` gives you the unpadded area under the title for rows and tables. `Layout.FREE` lets you place children yourself.

```kotlin
BrassPanel("SERVER").add(
    BrassLabel("survival.example.net"),
    BrassLabel("1.21.1 · NeoForge", Colors.UI_TEXT_DARK),
).also { it.row(18f, connect, edit) }
```

### BrassAppScreen and BrassWindow

The standard screen: a `BrassScreen` holding one `BrassWindow`. Build into `body`, which is already padded. `Fit.FLOATING` gives a draggable, resizable window; `Fit.FILL` fills the display. The window has a draggable title bar, double-click to maximise, collapse and resize edges.

```kotlin
class GuildScreen : BrassAppScreen("Guild", subtitle = "Ironforge", maxWidth = 480f) {
    init { /* build into body */ }
}
```

### BrassModal

![modal](images/modal.gif)

One question with its answers pinned at the bottom.

```kotlin
lateinit var modal: BrassModal
modal = BrassModal("Delete \"Survival\"?", 220f, 96f)
    .body { b -> BrassWrappedLabel("The world and its backups are removed.").constrain { width = 100.percent() } childOf b }
    .footer(BrassButton("Cancel") { modal.dismiss() }, BrassButton("Delete", BrassAccent.DANGER) { delete() })
modal.show(background)
```

### BrassPopup

A floating sub-window whose body is a `BrassForm`, so it takes the same builder calls.

```kotlin
BrassPopup("Rename", modal = true)
    .addTextField("Name", world.name)
    .addButtons(BrassButton("Save", BrassAccent.BRASS) { save() })
    .showModal(background, 220f, 120f)
```

### BrassContextMenu

![context-menu](images/context-menu.gif)

Row menus have type-ahead: start typing and the first match lights up, Enter picks it. Past eight rows the menu scrolls, and a search band appears. `footerItems` pins actions under a divider so they never scroll away.

```kotlin
BrassContextMenu(
    listOf(Item("Rename") { rename() }, Item("Duplicate") { copy() }, Item.separator(), Item("Delete") { delete() }),
).show(window, mouseX, mouseY)
```

Menus attach on the next frame, so it is safe to open one from a click handler.

### BrassCommandPalette

![command-palette](images/command-palette.gif)

A fuzzy search overlay over a list of commands.

```kotlin
BrassCommandPalette(listOf(Command("Open settings", "General") { openSettings() })).show(window)
```

### BrassTooltip

![tooltip](images/tooltip.gif)

A title and an optional body. It is placed clear of the control it describes.

```kotlin
BrassTooltip.attach(button, "Backups", "Kept for seven days, newest first.")
BrassTooltip.attachLazy(slot, { item.name }, { item.lore })
```

## Lists and data

### BrassListRow

![list-row](images/list-row.gif)

A list row: leading icon or visual, title, subtitle, meta text on the right, a status tag, a badge before the title (2.13) and trailing action keys. `revealActions` hides the keys until the row is hovered or selected. Everything ellipsises to fit, and the meta drops first when it is tight.

```kotlin
BrassListRow("Steve", "Officer · online") { row -> BrassListRow.selectOnly(rows, row) }
    .leading(BrassPlayerHead("Steve", size = 16f), 16f)
    .tag("ONLINE", BrassTagStyle.SUCCESS)
    .action(BrassIcons.CLOSE, "Kick", BrassAccent.DANGER, detail = "Removes them from the guild") { confirmKick() }
    .also { it.revealActions = true }
```

### BrassTable

![table](images/table.gif)

Virtualized, sortable, selectable, with its own frame. It scrolls itself and handles thousands of rows.

```kotlin
BrassTable(
    listOf(
        BrassTable.Column<Item>("Name", 2f, sortBy = { it.name }) { it.name },
        BrassTable.Column<Item>("Count", 1f, sortBy = { it.count }) { it.count.toString() },
    ),
    items,
) { item, _ -> show(item) }
```

### BrassTreeView

![tree-view](images/tree-view.png)

```kotlin
BrassTreeView(roots, childrenOf = { it.children }, label = { it.name }) { node, _ -> open(node) }
```

### BrassAccordion

![accordion](images/accordion.gif)

Sections that fold. With `exclusive = true` opening one closes the rest. Size it with `contentHeight()`.

```kotlin
val accordion = BrassAccordion(exclusive = true)
accordion.section("Display", displayBody, open = true)
accordion.section("Advanced", advancedBody)
accordion.constrain { height = basicHeightConstraint { accordion.contentHeight() } }
```

### BrassStat

![stat](images/stat.png)

A dashboard figure: caption, a 2x value, and a tag or a note.

```kotlin
BrassStat("Players", "42", note = "of 100").tag("LIVE", BrassTagStyle.SUCCESS)
```

### BrassChart and BrassBarChart

![chart](images/chart.gif) ![bar-chart](images/bar-chart.gif)

A rolling time series with hover readout, and a bar chart. Both draw their own frame, so put them under a section header, not inside a panel.

```kotlin
val chart = BrassChart(window = 120)
val tps = chart.series("TPS", Colors.UI_ACCENT, filled = true)
chart.push(tps, 19.8f)

BrassBarChart().apply {
    setBars(listOf(BrassBarChart.Bar("Mon", 128f), BrassBarChart.Bar("Tue", 96f)))
    values = BrassBarChart.Values.ABOVE
}
```

### BrassChat

![chat](images/chat.png)

A message log with a composer. Messages can be edited, deleted and replied to.

```kotlin
BrassChat("Message the server") { text -> send(text) }
```

## Feedback

### BrassToast

![toast](images/toast.gif)

Stacks in the bottom right of the root you give it.

```kotlin
BrassToast.show(background, "Settings saved", BrassToast.Type.SUCCESS)
```

### BrassProgressBar, BrassLoading and BrassSkeleton

![progress-bar](images/progress-bar.gif) ![loading](images/loading.gif) ![skeleton](images/skeleton.gif)

Determinate progress, an indeterminate bar, and a shimmering placeholder for content that is still loading.

```kotlin
BrassProgressBar("Downloading", showPercent = true).also { it.progress = 0.18f }
```

### BrassEmptyState

![empty-state](images/empty-state.png)

What a list shows when it has nothing, with the one action that fixes it. Inside a panel, set `chrome = BrassChrome.NONE` so the border isn't doubled.

```kotlin
BrassEmptyState(BrassIcons.SEARCH, "No results", "Try a different search term").withAction("Clear search") { search.setQuery("") }
```

## Game content and media

These draw through the platform seam. In game they show the real item, mob, block or effect. On desktop they draw a placeholder, so they have no render here.

```kotlin
BrassItem("minecraft:diamond_sword")
BrassEntity("minecraft:creeper")
BrassBlockPreview("minecraft:crafting_table")
BrassEffectIcon("minecraft:speed", amplifier = 1)
BrassInventoryGrid(columns = 9, rows = 3).also { it.linkTo(hotbar) }
```

`BrassInventoryGrid` supports drag and drop between linked grids, item tooltips, slot highlights and a per-grid `onDrop` hook. `BrassVirtualSlotList` is a one-column list of real slots for catalogues with thousands of entries.

### BrassPlayerHead

![player-head](images/player-head.png)

A skin face. In game it uses the skin cache. When the game can't draw it (desktop, or a player the client hasn't seen) it fetches the skin from PlayerDB, then Ely.by, then Mojang.

```kotlin
BrassPlayerHead("Notch", size = 16f)
```

### BrassImage

Remote (`https://`), local (`file://`) or classpath (`:path/in/jar.png`) images. Remote images are kept on disk between launches and revalidated with ETag/Last-Modified (2.12), and one texture is shared per image.

```kotlin
BrassImage("https://example.net/banner.png", shimmer = true)
```

### BrassIcons

220 8-pixel icons, tinted at draw time. Run `-Dui.demo=icons` to see the whole sheet with names. Pick by meaning and stay consistent: edit is `PENCIL`, delete is `TRASH`, dismiss is `CLOSE`, settings is `GEAR`.

```kotlin
BrassIcons.draw(m, BrassIcons.GEAR, x, y, 8f, Colors.UI_TEXT)
```

### BrassCanvas

`BrassCanvas` hands you the game's renderer inside a widget box. See [[Icons-and-Media]].
