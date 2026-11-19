# Examples

Two complete screens built the way the [[Design-Guide]] describes, each recorded while a script clicks through it. They live in `demo/src/main/kotlin/net/swzo/brass/ui/demo/examples/` and run on the desktop host:

```sh
./gradlew :desktop:run -Dui.screen=hub
./gradlew :desktop:run -Dui.screen=mod-settings
```

Both are also regression fixtures. `-Dui.reference=examples` drives every step, writes a screenshot per step and runs the layout audit on each one (both pass clean). Add `-Dui.record=true` to film the run the way these recordings were made. See [[Dev-Tools]].

The five screens the brassui-design skill uses as references (dashboard, settings, large list, multi-tab manager, quest journal) are recorded at the bottom of this page.

## Server hub

![server hub](images/example-hub.gif)

A server's main menu. What it uses:

- `BrassSidebar` with two groups, a status count (`6/20`), a needs-you count (`3` unread), a progress hairline on Claims and a pinned footer key.
- `BrassPages(slide = VERTICAL)` behind the sidebar, so each row's page slides up or down.
- A hidden Events row. "Start event" calls `reveal("events", open = false)`: the row grows in with a glow and a NEW dot, and the player stays on their page.
- Home: `BrassStat` tiles in a `BrassFlow`, a `BrassChart`, and a short feed of `BrassListRow`s with player heads under section headers.
- Players: a `BrassMasterDetail`. Wide, the list and a detail panel sit side by side. Squeezed to 320 pixels, the sidebar folds to icons and picking a player pushes the detail over the list with a back key.
- Kick asks first, in a `BrassModal` with the danger key last.
- Mail: a second `BrassPages` with `slide = HORIZONTAL` under `tabs()`. Rows reveal their archive and delete keys on hover. Archive is a `BrassEmptyState`.
- Claims: a `BrassForm` with a slider, toggles and a dropdown.
- Events: a `BrassQuestCard`.

The sidebar wiring:

```kotlin
private val pages = BrassPages(slide = BrassPages.Slide.VERTICAL)
private val side = BrassSidebar(pages)

init {
    val home = pages.page("Home") { buildHome(it) }
    val playersPage = pages.page("Players") { buildPlayers(it) }
    val mail = pages.page("Mail") { buildMail(it) }
    val claims = pages.page("Claims") { buildClaims(it) }
    val events = pages.page("Events") { buildEvents(it) }

    side.item("home", "Home", BrassIcons.HOME, home)
        .header("Community")
        .item("players", "Players", BrassIcons.USERS, playersPage, meta = { "${PLAYERS.count { it.online }}/20" }, accent = false)
        .item("mail", "Mail", BrassIcons.MAIL, mail, meta = { unread.takeIf { it > 0 }?.toString() })
        .header("World")
        .item("claims", "Claims", BrassIcons.FLAG, claims, meta = { "3/5" }, accent = false, progress = { 0.6f })
        .item("events", "Events", BrassIcons.STAR, events, meta = { "1" }, hidden = true)
    side.footer(BrassButton("Start event", BrassAccent.BRASS) { startEvent() }, 18f)

    side.constrain {
        x = 0.pixels(); y = 0.pixels()
        width = basicWidthConstraint { sideW() }
        height = 100.percent()
    } childOf body
    pages.constrain {
        x = basicXConstraint { side.getRight() + sideGap() }; y = 0.pixels()
        width = basicWidthConstraint { (body.getWidth() - sideW() - sideGap()).coerceAtLeast(0f) }
        height = 100.percent()
    } childOf body
    side.select("home")
    pages.selection.onChange { players.reset() }
}

private fun narrow() = body.getWidth() < 400f
private fun sideW() = if (narrow()) 24f else (body.getWidth() * 0.24f).coerceIn(104f, 132f)
private fun sideGap() = if (narrow()) BrassSpacing.TIGHT else BrassSpacing.GAP
```

The players page:

```kotlin
private val players = BrassMasterDetail(detailWidth = { 150f }, minMaster = 130f)

private fun buildPlayers(root: UIContainer) {
    fill(players) childOf root
    players.backLabel = { "Players" }
    val list = fill(BrassScrollArea.list()) childOf players.master
    PLAYERS.forEach { p ->
        val row = BrassListRow(p.name, p.role) { r ->
            BrassListRow.selectOnly(playerRows, r)
            show(p)
            players.open()
        }
            .leading(BrassPlayerHead(p.name, size = 16f), 16f)
            .tag(if (p.online) "ONLINE" else null, BrassTagStyle.SUCCESS)
        playerRows += row
        list.add(row)
    }
    // detail panel: head, name, a BrassGrid of facts, Message and Kick keys
}
```

## Mod settings

![mod settings](images/example-mod-settings.gif)

A settings screen for a mod. What it uses:

- `pages.navRail(pinnedBottom = 1, pinnedTop = 1)`: Overview is a headline keycap above a separator, About sits at the bottom, and every row has the icon its page was created with.
- `BrassPages(slide = VERTICAL)`, so rail clicks slide.
- A footer pinned first (Reset, a spring, Cancel, Save), with the rail and pages filling the space above it through `BrassLayout.fillAbove(footer)`.
- Keybinds is a `BrassNavStack`. Picking a category pushes a level of `BrassKeybind` fields; Back pops it, and the category list is exactly where it was.
- Appearance is the `BrassThemeCard`, About is `BrassMarkdown`.

```kotlin
private val pages = BrassPages(slide = BrassPages.Slide.VERTICAL)
private val keys = BrassNavStack()

init {
    val footer = UIContainer().constrain {
        x = 0.pixels(); y = 0.pixels(alignOpposite = true)
        width = 100.percent(); height = FOOTER_H.pixels()
    } childOf body
    fun sized(b: BrassButton) = b.also { it.constrain { width = 60.pixels(); height = 18.pixels() } }
    BrassHBox(gap = BrassSpacing.GAP).add(
        sized(BrassButton("Reset") { resetAll() }),
    ).spring().add(
        sized(BrassButton("Cancel") { onCloseRequested() }),
        sized(BrassButton("Save", BrassAccent.BRASS) { save() }),
    ).constrain { x = 0.pixels(); y = 0.pixels() } childOf footer

    pages.page("Overview", BrassIcons.HOME) { root -> form(root).addToggleRow("Show link previews", true) }
    pages.page("Performance", BrassIcons.BOLT) { root -> form(root).addSlider("Update rate", 1f, 20f, 10f, step = 1f, format = { "${it.toInt()} / s" }) }
    pages.page("Keybinds", BrassIcons.KEYBOARD) { root -> buildKeys(root) }
    pages.page("Appearance", BrassIcons.PALETTE) { root -> themeCard(root) }
    pages.page("About", BrassIcons.INFO) { root -> about(root) }

    val rail = pages.navRail(pinnedBottom = 1, pinnedTop = 1).constrain {
        x = 0.pixels(); y = 0.pixels()
        width = BrassBreakpoint.proportional(fraction = 0.26f, min = 92f, max = 124f)
        height = BrassLayout.fillAbove(footer, gap = BrassSpacing.GAP)
    } childOf body
    pages.constrain {
        x = basicXConstraint { rail.getRight() + 12f }; y = 0.pixels()
        width = basicWidthConstraint { c -> (c.parent.getRight() - rail.getRight() - 12f).coerceAtLeast(0f) }
        height = BrassLayout.fillAbove(footer, gap = BrassSpacing.GAP)
    } childOf body
    BrassDivider.between(body, rail, pages, span = rail, inset = 0f)
}
```

The drill-down:

```kotlin
private fun buildKeys(root: UIContainer) {
    keys.constrain { width = 100.percent(); height = 100.percent() } childOf root
    val list = BrassScrollArea.list()
    KEYS.forEach { (category, binds) ->
        list.add(BrassListRow(category, "${binds.size} keys", BrassIcons.KEYBOARD) { keys.push(level(category, binds)) })
    }
    keys.push(list, animate = false)
}

private fun level(title: String, binds: List<Pair<String, Int>>): UIComponent {
    val c = UIContainer()
    BrassButton("Back") { keys.pop() }.constrain { width = 44.pixels(); height = 18.pixels() } childOf c
    BrassLabel(title, Colors.UI_TEXT_HOVER).constrain { x = 52.pixels(); y = 6.pixels() } childOf c
    val f = BrassForm().constrain { y = 28.pixels(); width = 100.percent(); height = 100.percent() - 28.pixels() } childOf c
    binds.forEach { (label, key) -> f.addField(label, BrassKeybind(BrassKeyChord(key)).also { it.constrain { height = 18.pixels() } }) }
    return c
}
```

## Reference screens

These are the fixtures behind the brassui-design skill, each walked through by its scenario. Open any of them with `-Dui.screen=<id>`.

### Dashboard (`dashboard`)

![dashboard](images/reference-dashboard.gif)

Stat tiles that reflow from four across to two by two, charts side by side in a flow, and short feeds with a View all key.

### Settings (`settings`)

![settings](images/reference-settings.gif)

Nav rail, one `BrassForm` per page, pinned footer.

### Large list (`registry`)

![registry](images/reference-registry.gif)

5,000 rows in a `BrassTable`, a search field and category filter, an empty state with a Clear search action, and a detail pane that drops below the table on a narrow window.

### Multi-tab manager (`guild`)

![guild](images/reference-guild.gif)

Tabs that shrink instead of overlapping the Invite key, member rows with actions revealed on hover, a kick confirmation, a treasury dashboard, a log table and an empty requests tab.

### Quest journal (`quests`)

![quests](images/reference-quests.gif)

`BrassQuestJournal` with Brassworks content. See [[Quests]].
