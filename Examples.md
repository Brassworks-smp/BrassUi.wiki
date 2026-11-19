# Examples

Three complete screens, built the way the [[Design-Guide]] describes and recorded while a script clicks through them, plus the five reference screens the design guide is built on. The complete source of each example is on this page; it is the same code as in `demo/src/main/kotlin/net/swzo/brass/ui/demo/examples/` and it compiles against brassui as it is.

Run them on the desktop:

```sh
./gradlew :desktop:run -Dui.screen=hub
./gradlew :desktop:run -Dui.screen=mod-settings
./gradlew :desktop:run -Dui.screen=market
```

Each is also a regression fixture: `-Dui.reference=examples` drives every step, writes a screenshot per step and runs the layout audit on each one. All three pass with no findings. Add `-Dui.record=true -Dui.recordFull=true` to film the run the way these recordings were made ([[Dev-Tools]]).

| Example | Shows |
|---|---|
| [Server hub](#server-hub) | sidebar navigation, sliding pages, a hidden row revealed, master/detail, a confirm dialog, tabs that slide sideways, an empty state, a form, a quest card, the narrow layout |
| [Mod settings](#mod-settings) | a nav rail with pinned rows and icons, a pinned footer, drill-down with `BrassNavStack`, the theme card, markdown |
| [Market](#market) | networking end to end: actions, validation, rate limits, shared and per-player state, error codes, an op-only async action, plus a custom widget |

To use one as a starting point, copy the file into your mod, change the package, and replace `BrassReferenceScreen` with `BrassAppScreen` (drop the `id` and `scenario()` members, which only the test harness uses).

## Server hub

![server hub](images/example-hub.gif)

A server's main menu, as a mod would ship it.

- `BrassSidebar` with two groups, a status count (`6/20`), a needs-you count (`3` unread), a progress hairline on Claims, and a pinned Start event key.
- `BrassPages(slide = VERTICAL)` behind the sidebar, so each row's page slides up or down.
- A hidden Events row. Start event calls `reveal("events", open = false)`: the row grows in with a glow and a NEW dot while the player stays on their page.
- Home: `BrassStat` tiles in a `BrassFlow`, a `BrassChart`, and a feed of `BrassListRow`s with player heads, under section headers.
- Players: a `BrassMasterDetail`. Wide, the list and the detail panel sit side by side. At 320 pixels the sidebar folds to icons and picking a player pushes the detail over the list with a back key.
- Kick asks first, in a `BrassModal` with the danger key last.
- Mail: a second `BrassPages(slide = HORIZONTAL)` under `tabs()`. Rows reveal their keys on hover; Archive is a `BrassEmptyState`.
- Claims: a `BrassForm`. Events: a `BrassQuestCard`.

<details>
<summary><code>ServerHubScreen.kt</code> (complete file)</summary>

```kotlin
package net.swzo.brass.ui.demo.examples

import gg.essential.elementa.UIComponent
import gg.essential.elementa.components.UIContainer
import gg.essential.elementa.dsl.basicHeightConstraint
import gg.essential.elementa.dsl.basicWidthConstraint
import gg.essential.elementa.dsl.basicXConstraint
import gg.essential.elementa.dsl.childOf
import gg.essential.elementa.dsl.constrain
import gg.essential.elementa.dsl.minus
import gg.essential.elementa.dsl.percent
import gg.essential.elementa.dsl.pixels
import net.swzo.brass.ui.Colors
import net.swzo.brass.ui.demo.reference.BrassReferenceScreen
import net.swzo.brass.ui.demo.reference.ReferenceStep
import net.swzo.brass.ui.kit.base.BrassAccent
import net.swzo.brass.ui.kit.base.BrassTree
import net.swzo.brass.ui.kit.input.BrassButton
import net.swzo.brass.ui.kit.layout.BrassFlow
import net.swzo.brass.ui.kit.layout.BrassForm
import net.swzo.brass.ui.kit.layout.BrassGrid
import net.swzo.brass.ui.kit.layout.BrassMasterDetail
import net.swzo.brass.ui.kit.layout.BrassPages
import net.swzo.brass.ui.kit.layout.BrassScrollArea
import net.swzo.brass.ui.kit.layout.BrassSectionHeader
import net.swzo.brass.ui.kit.layout.BrassSidebar
import net.swzo.brass.ui.kit.layout.BrassSpacing
import net.swzo.brass.ui.kit.layout.BrassVBox
import net.swzo.brass.ui.kit.media.BrassIcons
import net.swzo.brass.ui.kit.media.BrassPlayerHead
import net.swzo.brass.ui.kit.quest.BrassQuest
import net.swzo.brass.ui.kit.quest.BrassQuestCard
import net.swzo.brass.ui.kit.surface.BrassChart
import net.swzo.brass.ui.kit.surface.BrassEmptyState
import net.swzo.brass.ui.kit.surface.BrassListRow
import net.swzo.brass.ui.kit.surface.BrassModal
import net.swzo.brass.ui.kit.surface.BrassPanel
import net.swzo.brass.ui.kit.surface.BrassStat
import net.swzo.brass.ui.kit.surface.BrassToast
import net.swzo.brass.ui.kit.text.BrassLabel
import net.swzo.brass.ui.kit.text.BrassTagStyle
import net.swzo.brass.ui.kit.text.BrassWrappedLabel

class ServerHubScreen(fit: Fit) : BrassReferenceScreen("Server hub", "Brassworks SMP", fit, maxWidth = 500f, maxHeight = 320f) {

    override val id = "hub"

    private val pages = BrassPages(slide = BrassPages.Slide.VERTICAL)
    private val side = BrassSidebar(pages)
    private val players = BrassMasterDetail(detailWidth = { 150f }, minMaster = 130f)
    private val playerRows = ArrayList<BrassListRow>()
    private val mailTabs = BrassPages(slide = BrassPages.Slide.HORIZONTAL)
    private var mailStrip: UIComponent? = null

    private val detailName = BrassLabel("", Colors.UI_TEXT_HOVER)
    private val detailRole = BrassLabel("", Colors.UI_TEXT_DARK)
    private val detailHead = UIContainer()
    private var picked = PLAYERS.first()
    private var unread = 3
    private var eventStarted = false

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

    private fun <T : UIComponent> fill(c: T): T = c.constrain { x = 0.pixels(); y = 0.pixels(); width = 100.percent(); height = 100.percent() }

    private fun buildHome(root: UIContainer) {
        val scroll = fill(BrassScrollArea()) childOf root
        val stats = BrassFlow(gapX = BrassSpacing.GAP, gapY = BrassSpacing.GAP, itemHeight = BrassStat.HEIGHT, stretch = true)
        stats.add(BrassStat("Online", "8", note = "of 20"), 96f)
        stats.add(BrassStat("TPS", "19.8").tag("OK", BrassTagStyle.SUCCESS), 96f)
        stats.add(BrassStat("Claims", "142", note = "+6 today"), 96f)
        stats.constrain { height = basicHeightConstraint { stats.contentHeight() } }

        val chart = BrassChart(window = 48, min = 0f)
        val online = chart.series("Players", Colors.UI_ACCENT, filled = true)
        repeat(48) { i -> chart.push(online, (6 + 5 * kotlin.math.sin(i / 6.0) + (i % 5) * 0.6).toFloat()) }
        chart.constrain { height = 70.pixels() }

        val feed = BrassVBox(gap = 1f, bleed = false)
        ACTIVITY.forEach { (who, what, ago) ->
            feed.add(BrassListRow(who, what).leading(BrassPlayerHead(who, size = 16f), 16f).also { it.meta = ago; it.constrain { width = 100.percent() } })
        }
        scroll.add(
            BrassSectionHeader("Today"), stats,
            BrassSectionHeader("Players online"), chart,
            BrassSectionHeader("Recent").trailing(BrassButton("View all") { side.select("players") }, 52f), feed,
        )
    }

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
        playerRows.first().selected = true

        val who = UIContainer().constrain { width = 100.percent(); height = 26.pixels() }
        detailHead.constrain { x = 0.pixels(); y = 0.pixels(); width = 24.pixels(); height = 24.pixels() } childOf who
        detailName.constrain { x = 30.pixels(); y = 3.pixels() } childOf who
        detailRole.constrain { x = 30.pixels(); y = 14.pixels() } childOf who
        val facts = BrassGrid(listOf(1f, 1f), rowHeight = 11f).constrain { width = 100.percent() }
        facts.add(
            BrassLabel("Playtime", Colors.UI_TEXT_DARK), BrassLabel("41h"),
            BrassLabel("Claims", Colors.UI_TEXT_DARK), BrassLabel("3"),
            BrassLabel("Joined", Colors.UI_TEXT_DARK), BrassLabel("March"),
        )
        fill(BrassPanel()).also { it childOf players.detail }.add(
            who,
            facts,
            BrassButton("Message") { BrassToast.show(background, "Chat opened with ${picked.name}", BrassToast.Type.INFO) }.constrain { height = 18.pixels() },
            BrassButton("Kick", BrassAccent.DANGER) { confirmKick(picked.name) }.constrain { height = 18.pixels() },
        )
        show(PLAYERS.first())
    }

    private fun show(p: Player) {
        picked = p
        detailName.text = p.name
        detailRole.text = p.role
        detailHead.clearChildren()
        BrassPlayerHead(p.name, size = 24f).constrain { width = 24.pixels(); height = 24.pixels() } childOf detailHead
    }

    private var modal: BrassModal? = null

    private fun confirmKick(name: String) {
        lateinit var m: BrassModal
        m = BrassModal("Kick $name?", 210f, 96f)
            .body { b -> BrassWrappedLabel("They can join again straight away.").constrain { width = 100.percent() } childOf b }
            .footer(
                BrassButton("Cancel") { m.dismiss() },
                BrassButton("Kick", BrassAccent.DANGER) { m.dismiss(); BrassToast.show(background, "$name was kicked", BrassToast.Type.ERROR) },
            )
        modal = m
        m.show(background)
    }

    private fun buildMail(root: UIContainer) {
        mailTabs.page("Inbox") { page ->
            val list = fill(BrassScrollArea.list()) childOf page
            MAIL.forEach { (from, subject) ->
                val row = BrassListRow(subject, from, BrassIcons.MAIL) {}
                    .action(BrassIcons.ARCHIVE, "Archive") { unread = (unread - 1).coerceAtLeast(0) }
                    .action(BrassIcons.TRASH, "Delete", BrassAccent.DANGER) {}
                row.revealActions = true
                list.add(row)
            }
        }
        mailTabs.page("Sent") { page ->
            val list = fill(BrassScrollArea.list()) childOf page
            list.add(BrassListRow("Re: shop prices", "to Alex", BrassIcons.SEND), BrassListRow("Event next week", "to everyone", BrassIcons.SEND))
        }
        mailTabs.page("Archive") { page ->
            fill(BrassEmptyState(BrassIcons.ARCHIVE, "Nothing archived", "Archived mail lands here")) childOf page
        }
        val tabs = mailTabs.tabs(equalWidths = true)
        mailStrip = tabs
        tabs.constrain { x = 0.pixels(); y = 1.pixels(); width = 100.percent(); height = 18.pixels() } childOf root
        mailTabs.constrain { x = 0.pixels(); y = 26.pixels(); width = 100.percent(); height = 100.percent() - 26.pixels() } childOf root
    }

    private fun buildClaims(root: UIContainer) {
        fill(BrassForm()).also { it childOf root }
            .addSlider("Claim radius", 8f, 64f, 24f, step = 8f, format = { "${it.toInt()} blocks" })
            .addToggleRow("Allow visitors", true)
            .addToggleRow("Mob griefing", false)
            .addToggleRow("Fire spread", false)
            .addDropdown("Who can build", listOf("me" to "Only me", "team" to "My team", "all" to "Everyone"), "team")
    }

    private fun buildEvents(root: UIContainer) {
        val scroll = fill(BrassScrollArea(gap = 0f)) childOf root
        val quest = BrassQuest("harvest", "Harvest festival", "Bring crops to the spawn barn before Sunday.", BrassIcons.LEAF)
            .objective("Wheat", target = 64, progress = 40)
            .objective("Pumpkins", target = 16, progress = 9)
            .objective("Golden carrot", optional = true)
            .reward(BrassQuest.Reward.xp(500))
            .reward(BrassQuest.Reward.coins(120))
        scroll.add(BrassQuestCard(quest).also { it.constrain { width = 100.percent() } })
    }

    private fun startEvent() {
        if (eventStarted) return
        eventStarted = true
        side.reveal("events", open = false)
        BrassToast.show(background, "Harvest festival started", BrassToast.Type.SUCCESS)
    }

    private fun row(id: String): UIComponent {
        val rows = BrassTree.descendantsOfType(side, UIComponent::class.java).filter { it.javaClass.simpleName == "Row" }
        return rows[listOf("home", "players", "mail", "claims", "events").indexOf(id)]
    }

    private fun keyNamed(label: String) = BrassTree.descendantsOfType(players.detail, BrassButton::class.java).first { it.label == label }

    override fun scenario() = listOf(
        ReferenceStep("home") { },
        ReferenceStep("players", frames = 40) { d -> d.click(row("players"), 0.4f) },
        ReferenceStep("pick", frames = 30) { d -> d.click(playerRows[2]) },
        ReferenceStep("kick", frames = 40) { d -> d.click(keyNamed("Kick")) },
        ReferenceStep("mail", frames = 40) { d -> modal?.dismiss(); d.click(row("mail"), 0.4f) },
        ReferenceStep("sent", frames = 40) { d -> mailStrip?.let { d.click(it, 0.5f, 0.5f) } },
        ReferenceStep("archive", frames = 40) { d -> mailStrip?.let { d.click(it, 0.83f, 0.5f) } },
        ReferenceStep("event", frames = 70) { d -> d.clickAt(side.getLeft() + 40f, side.getBottom() - 10f) },
        ReferenceStep("events", frames = 50) { d -> d.click(row("events"), 0.4f) },
        ReferenceStep("narrow", frames = 40) { side.select("players"); squeeze(320f, 240f) },
        ReferenceStep("narrow-pick", frames = 40) { d -> d.click(playerRows[1]) },
        ReferenceStep("narrow-back", frames = 40) { players.close() },
    )

    private class Player(val name: String, val role: String, val online: Boolean)

    private companion object {
        val PLAYERS = listOf(
            Player("Steve", "Admin", true), Player("Alex", "Builder", true), Player("jeb_", "Builder", true),
            Player("Notch", "Member", false), Player("Dinnerbone", "Member", true), Player("Grumm", "Member", false),
            Player("Kingbdogz", "Moderator", true), Player("Marc_IRL", "Member", true), Player("LadyAgnes", "Member", false),
        )
        val ACTIVITY = listOf(
            Triple("Alex", "claimed a chunk near spawn", "4m"),
            Triple("jeb_", "sold 64 wool at the market", "12m"),
            Triple("Steve", "restarted the nether hub", "1h"),
        )
        val MAIL = listOf(
            "Alex" to "Shop prices", "Kingbdogz" to "Report: griefing at -120, 64",
            "jeb_" to "Sheep farm is done", "Server" to "Backup finished",
        )
    }
}
```

</details>

## Mod settings

![mod settings](images/example-mod-settings.gif)

A settings screen for a mod.

- `pages.navRail(pinnedBottom = 1, pinnedTop = 1)`: Overview is a headline key above a separator, About sits at the bottom, and every row shows the icon its page was created with.
- `BrassPages(slide = VERTICAL)`, so rail clicks slide.
- The footer is pinned first (Reset, a spring, Cancel, Save), and the rail and pages fill the space above it with `BrassLayout.fillAbove(footer)`.
- Keybinds is a `BrassNavStack`: picking a category pushes a level of `BrassKeybind` fields, Back pops it, and the list is where it was.
- Appearance is `BrassThemeCard`; About is `BrassMarkdown`.

<details>
<summary><code>ModSettingsScreen.kt</code> (complete file)</summary>

```kotlin
package net.swzo.brass.ui.demo.examples

import gg.essential.elementa.UIComponent
import gg.essential.elementa.components.UIContainer
import gg.essential.elementa.dsl.basicWidthConstraint
import gg.essential.elementa.dsl.basicXConstraint
import gg.essential.elementa.dsl.childOf
import gg.essential.elementa.dsl.constrain
import gg.essential.elementa.dsl.minus
import gg.essential.elementa.dsl.percent
import gg.essential.elementa.dsl.pixels
import net.swzo.brass.ui.Colors
import net.swzo.brass.ui.demo.reference.BrassReferenceScreen
import net.swzo.brass.ui.demo.reference.ReferenceStep
import net.swzo.brass.ui.kit.base.BrassAccent
import net.swzo.brass.ui.kit.base.BrassWidget
import net.swzo.brass.ui.kit.input.BrassButton
import net.swzo.brass.ui.kit.input.BrassKeyChord
import net.swzo.brass.ui.kit.input.BrassKeybind
import net.swzo.brass.ui.kit.input.BrassNavRail
import net.swzo.brass.ui.kit.input.BrassTabSwitch
import net.swzo.brass.ui.kit.layout.BrassBreakpoint
import net.swzo.brass.ui.kit.layout.BrassDivider
import net.swzo.brass.ui.kit.layout.BrassForm
import net.swzo.brass.ui.kit.layout.BrassHBox
import net.swzo.brass.ui.kit.layout.BrassLayout
import net.swzo.brass.ui.kit.layout.BrassNavStack
import net.swzo.brass.ui.kit.layout.BrassPages
import net.swzo.brass.ui.kit.layout.BrassScrollArea
import net.swzo.brass.ui.kit.layout.BrassSpacing
import net.swzo.brass.ui.kit.media.BrassIcons
import net.swzo.brass.ui.kit.settings.BrassThemeCard
import net.swzo.brass.ui.kit.surface.BrassListRow
import net.swzo.brass.ui.kit.surface.BrassToast
import net.swzo.brass.ui.kit.text.BrassLabel
import net.swzo.brass.ui.kit.text.BrassMarkdown
import org.lwjgl.glfw.GLFW

class ModSettingsScreen(fit: Fit) : BrassReferenceScreen("Create Linkworks", "settings", fit, maxWidth = 460f, maxHeight = 300f) {

    override val id = "mod-settings"

    private val pages = BrassPages(slide = BrassPages.Slide.VERTICAL)
    private val keys = BrassNavStack()
    private val categoryRows = ArrayList<BrassListRow>()
    private lateinit var rail: BrassNavRail

    init {
        val footer = UIContainer().constrain {
            x = 0.pixels(); y = 0.pixels(alignOpposite = true)
            width = 100.percent(); height = FOOTER_H.pixels()
        } childOf body
        fun sized(b: BrassButton) = b.also { it.constrain { width = 60.pixels(); height = 18.pixels() } }
        BrassHBox(gap = BrassSpacing.GAP).add(
            sized(BrassButton("Reset") { BrassToast.show(background, "Defaults restored", BrassToast.Type.INFO) }),
        ).spring().add(
            sized(BrassButton("Cancel") { onCloseRequested() }),
            sized(BrassButton("Save", BrassAccent.BRASS) { BrassToast.show(background, "Saved", BrassToast.Type.SUCCESS) }),
        ).constrain { x = 0.pixels(); y = 0.pixels() } childOf footer

        pages.page("Overview", BrassIcons.HOME) { root ->
            form(root)
                .addToggleRow("Show link previews", true)
                .addToggleRow("Wire particles", true)
                .addRow("Network view", 18, BrassTabSwitch(listOf("Flat", "Grouped", "Tree"), equalWidths = true))
        }
        pages.page("Performance", BrassIcons.BOLT) { root ->
            form(root)
                .addSlider("Update rate", 1f, 20f, 10f, step = 1f, format = { "${it.toInt()} / s" })
                .addSlider("Render distance", 16f, 256f, 96f, step = 16f, format = { "${it.toInt()} blocks" })
                .addToggleRow("Batch wire drawing", true)
                .addToggleRow("Cull hidden nodes", true)
        }
        pages.page("Keybinds", BrassIcons.KEYBOARD) { root -> buildKeys(root) }
        pages.page("Appearance", BrassIcons.PALETTE) { root ->
            val scroll = BrassScrollArea().constrain { x = 0.pixels(); y = 0.pixels(); width = 100.percent(); height = 100.percent() } childOf root
            scroll.add(BrassThemeCard { background }.also { it.constrain { width = 100.percent() } })
        }
        pages.page("About", BrassIcons.INFO) { root ->
            BrassMarkdown(ABOUT).constrain { x = 0.pixels(); y = 0.pixels(); width = 100.percent(); height = 100.percent() } childOf root
        }

        rail = pages.navRail(pinnedBottom = 1, pinnedTop = 1).constrain {
            x = 0.pixels(); y = 0.pixels()
            width = BrassBreakpoint.proportional(fraction = 0.26f, min = 92f, max = 124f)
            height = BrassLayout.fillAbove(footer, gap = BrassSpacing.GAP)
        } childOf body
        pages.constrain {
            x = basicXConstraint { rail.getRight() + RAIL_GAP }; y = 0.pixels()
            width = basicWidthConstraint { c -> (c.parent.getRight() - rail.getRight() - RAIL_GAP).coerceAtLeast(0f) }
            height = BrassLayout.fillAbove(footer, gap = BrassSpacing.GAP)
        } childOf body
        BrassDivider.between(body, rail, pages, span = rail, inset = 0f)
    }

    private fun form(root: UIContainer): BrassForm =
        BrassForm().constrain { x = 0.pixels(); y = 0.pixels(); width = 100.percent(); height = 100.percent() } childOf root

    private fun buildKeys(root: UIContainer) {
        keys.constrain { x = 0.pixels(); y = 0.pixels(); width = 100.percent(); height = 100.percent() } childOf root
        val list = BrassScrollArea.list()
        KEYS.forEach { (category, binds) ->
            val row = BrassListRow(category, "${binds.size} keys", BrassIcons.KEYBOARD) { keys.push(level(category, binds)) }
            categoryRows += row
            list.add(row)
        }
        keys.push(list, animate = false)
    }

    private fun level(title: String, binds: List<Pair<String, Int>>): UIComponent {
        val c = UIContainer()
        BrassButton("Back") { keys.pop() }.constrain { x = 0.pixels(); y = 1.pixels(); width = 44.pixels(); height = 18.pixels() } childOf c
        BrassLabel(title, Colors.UI_TEXT_HOVER).constrain { x = 52.pixels(); y = 6.pixels() } childOf c
        val f = BrassForm().constrain { x = 0.pixels(); y = 28.pixels(); width = 100.percent(); height = 100.percent() - 28.pixels() } childOf c
        binds.forEach { (label, key) -> f.addField(label, BrassKeybind(BrassKeyChord(key)).also { it.constrain { height = 18.pixels() } }) }
        return c
    }

    private fun railRow(i: Int, count: Int): Pair<Float, Float> {
        val step = 20f
        val y = if (i == count - 1) rail.getBottom() - 12f else rail.getTop() + 10f + i * step + if (i > 0) 6f else 0f
        return rail.getLeft() + 30f to y
    }

    override fun scenario() = listOf(
        ReferenceStep("overview") { },
        ReferenceStep("performance", frames = 40) { d -> railRow(1, 5).let { (x, y) -> d.clickAt(x, y) } },
        ReferenceStep("keybinds", frames = 40) { d -> railRow(2, 5).let { (x, y) -> d.clickAt(x, y) } },
        ReferenceStep("drill-in", frames = 45) { d -> d.click(categoryRows[1]) },
        ReferenceStep("drill-back", frames = 45) { keys.pop() },
        ReferenceStep("appearance", frames = 40) { d -> railRow(3, 5).let { (x, y) -> d.clickAt(x, y) } },
        ReferenceStep("about", frames = 40) { d -> railRow(4, 5).let { (x, y) -> d.clickAt(x, y) } },
        ReferenceStep("keybinds-again", frames = 40) { d -> railRow(2, 5).let { (x, y) -> d.clickAt(x, y) } },
        ReferenceStep("narrow", frames = 40) { squeeze(300f, 240f) },
    )

    private companion object {
        val FOOTER_H = 18f + BrassWidget.BLEED_BOTTOM
        const val RAIL_GAP = 12f

        val KEYS = listOf(
            "Wiring" to listOf("Start wire" to GLFW.GLFW_KEY_W, "Cancel wire" to GLFW.GLFW_KEY_X, "Snap to grid" to GLFW.GLFW_KEY_G),
            "Network" to listOf("Open network" to GLFW.GLFW_KEY_N, "Ping node" to GLFW.GLFW_KEY_P, "Toggle overlay" to GLFW.GLFW_KEY_O, "Focus selection" to GLFW.GLFW_KEY_F),
            "Camera" to listOf("Frame all" to GLFW.GLFW_KEY_HOME, "Zoom in" to GLFW.GLFW_KEY_EQUAL, "Zoom out" to GLFW.GLFW_KEY_MINUS),
        )

        const val ABOUT = """# Create Linkworks

Logic networks for Create machines, edited in a node graph.

- Version 1.4.0
- Built on brassui

## Links

Source and issues live on GitHub."""
    }
}
```

</details>

## Market

![market](images/example-market.gif)

A shop that runs on the server. In the recording the player buys two iron ingots (coins drop from 120 to 102, stock from 24 to 22), tries to buy an Elytra they can't afford and gets the error, then hovers the admin key, which is disabled because the desktop's pretend player isn't op. Run it with `-Dbrassui.net.op=2` and Restock all works.

- `MarketActions` is the action set: `open` (publishes the player's wallet), `buy` and `sell` (validated, rate-limited, with their own error codes and messages), and `restock` (async, op level 2).
- Stock is a shared `brassValue`; each player's wallet is kept on the server and sent to that player with `publishTo`.
- The screen binds both with `BrassNet.state(...).onChange` and removes the listeners with `disposeWith`.
- Buy and Sell are `actionButton`s, so they disable while a request is in flight and show failures as toasts.
- `StockMeter` is a custom widget (see [[Custom-Widgets]]).

The networking pages explain each piece: [[Networking]], [[Networking-Actions]], [[Networking-State]], [[Networking-Errors]].

<details>
<summary><code>MarketActions.kt</code> (complete file)</summary>

```kotlin
package net.swzo.brass.ui.demo.examples

import net.swzo.brass.ui.kit.net.BrassActionSet
import net.swzo.brass.ui.kit.net.BrassActions
import net.swzo.brass.ui.kit.net.BrassMessages
import net.swzo.brass.ui.kit.net.BrassRateLimit
import net.swzo.brass.ui.kit.net.brassAction
import net.swzo.brass.ui.kit.net.brassAsyncAction
import net.swzo.brass.ui.kit.net.brassValue
import net.swzo.brass.ui.kit.net.err
import net.swzo.brass.ui.kit.net.ok
import java.util.concurrent.CompletableFuture
import java.util.concurrent.ConcurrentHashMap
import java.util.concurrent.TimeUnit

@BrassActionSet
object MarketActions : BrassActions {

    data class Trade(val itemId: String, val count: Int)
    data class Stock(val counts: Map<String, Int>)
    data class Wallet(val coins: Int, val owned: Map<String, Int>)

    class Item(val id: String, val name: String, val price: Int)

    val ITEMS = listOf(
        Item("bread", "Bread", 2),
        Item("torch", "Torch", 1),
        Item("iron", "Iron ingot", 9),
        Item("map", "Explorer map", 40),
        Item("elytra", "Elytra", 900),
    )

    const val BALANCE = "examples.market.wallet"
    private const val START_COINS = 120

    val stock = brassValue("examples.market.stock", Stock(mapOf("bread" to 64, "torch" to 128, "iron" to 24, "map" to 3, "elytra" to 1)))

    private val wallets = ConcurrentHashMap<String, Wallet>()

    init {
        BrassMessages.register("market.unknown", "There is no {0} for sale")
        BrassMessages.register("market.count", "Pick between 1 and 64")
        BrassMessages.register("market.stock", "Only {0} left")
        BrassMessages.register("market.coins", "You need {0} coins, you have {1}")
        BrassMessages.register("market.owned", "You only have {0}")
    }

    private fun walletOf(player: String?) = wallets.getOrPut(player ?: "local") { Wallet(START_COINS, emptyMap()) }

    private fun item(id: String) = ITEMS.firstOrNull { it.id == id }

    private fun validTrade(t: Trade): String? = when {
        item(t.itemId) == null -> "market.unknown"
        t.count !in 1..64 -> "market.count"
        else -> null
    }

    val open = brassAction<Unit>(
        id = "examples.market.open",
        permission = "examples.market.use",
    ) { ctx, _ ->
        ctx.publishTo(ctx.playerId, BALANCE, walletOf(ctx.playerId))
        ok()
    }

    val buy = brassAction<Trade>(
        id = "examples.market.buy",
        permission = "examples.market.use",
        rateLimit = BrassRateLimit(max = 6, perSeconds = 5),
        validate = ::validTrade,
    ) { ctx, t ->
        val item = item(t.itemId)!!
        val left = stock.value.counts[t.itemId] ?: 0
        val wallet = walletOf(ctx.playerId)
        val cost = item.price * t.count
        when {
            left < t.count -> err("market.stock", left)
            wallet.coins < cost -> err("market.coins", cost, wallet.coins)
            else -> {
                stock.value = Stock(stock.value.counts + (t.itemId to left - t.count))
                val next = Wallet(wallet.coins - cost, wallet.owned + (t.itemId to (wallet.owned[t.itemId] ?: 0) + t.count))
                wallets[ctx.playerId ?: "local"] = next
                ctx.publishTo(ctx.playerId, BALANCE, next)
                ok(next.coins)
            }
        }
    }

    val sell = brassAction<Trade>(
        id = "examples.market.sell",
        permission = "examples.market.use",
        rateLimit = BrassRateLimit(max = 6, perSeconds = 5),
        validate = ::validTrade,
    ) { ctx, t ->
        val item = item(t.itemId)!!
        val wallet = walletOf(ctx.playerId)
        val have = wallet.owned[t.itemId] ?: 0
        if (have < t.count) return@brassAction err("market.owned", have)
        stock.value = Stock(stock.value.counts + (t.itemId to (stock.value.counts[t.itemId] ?: 0) + t.count))
        val next = Wallet(wallet.coins + item.price * t.count / 2, wallet.owned + (t.itemId to have - t.count))
        wallets[ctx.playerId ?: "local"] = next
        ctx.publishTo(ctx.playerId, BALANCE, next)
        ok(next.coins)
    }

    val restock = brassAsyncAction<Unit>(
        id = "examples.market.restock",
        permission = "examples.market.admin",
        minOpLevel = 2,
    ) { _, _ ->
        CompletableFuture.supplyAsync(
            {
                stock.value = Stock(ITEMS.associate { it.id to 64 })
                ok()
            },
            CompletableFuture.delayedExecutor(800, TimeUnit.MILLISECONDS),
        )
    }
}
```

</details>

<details>
<summary><code>MarketScreen.kt</code> (complete file)</summary>

```kotlin
package net.swzo.brass.ui.demo.examples

import gg.essential.elementa.dsl.basicWidthConstraint
import gg.essential.elementa.dsl.basicXConstraint
import gg.essential.elementa.dsl.childOf
import gg.essential.elementa.dsl.constrain
import gg.essential.elementa.dsl.percent
import gg.essential.elementa.dsl.pixels
import net.swzo.brass.ui.Colors
import net.swzo.brass.ui.demo.reference.BrassReferenceScreen
import net.swzo.brass.ui.demo.reference.ReferenceStep
import net.swzo.brass.ui.kit.base.BrassAccent
import net.swzo.brass.ui.kit.base.disposeWith
import net.swzo.brass.ui.kit.input.BrassButton
import net.swzo.brass.ui.kit.input.BrassNumberInput
import net.swzo.brass.ui.kit.input.BrassRange
import net.swzo.brass.ui.kit.layout.BrassFlow
import net.swzo.brass.ui.kit.layout.BrassScrollArea
import net.swzo.brass.ui.kit.layout.BrassSectionHeader
import net.swzo.brass.ui.kit.layout.BrassSpacing
import net.swzo.brass.ui.kit.media.BrassIcons
import net.swzo.brass.ui.kit.net.BrassNet
import net.swzo.brass.ui.kit.net.actionButton
import net.swzo.brass.ui.kit.surface.BrassListRow
import net.swzo.brass.ui.kit.surface.BrassPanel
import net.swzo.brass.ui.kit.surface.BrassStat
import net.swzo.brass.ui.kit.surface.BrassToast
import net.swzo.brass.ui.kit.text.BrassLabel
import net.swzo.brass.ui.kit.text.BrassTagStyle
import gg.essential.elementa.dsl.basicHeightConstraint

class MarketScreen(fit: Fit) : BrassReferenceScreen("Market", BrassNet.identity ?: "offline", fit, maxWidth = 480f, maxHeight = 300f) {

    override val id = "market"

    private val stock = BrassNet.state<MarketActions.Stock>("examples.market.stock")
    private val wallet = BrassNet.state<MarketActions.Wallet>(MarketActions.BALANCE)

    private val rows = ArrayList<BrassListRow>()
    private var picked = MarketActions.ITEMS.first()

    private val title = BrassLabel("", Colors.UI_TEXT_HOVER)
    private val detail = BrassLabel("", Colors.UI_TEXT_DARK)
    private val count = BrassNumberInput(BrassRange(1f, 64f, step = 1f), initial = 1f)
    private val coins = BrassStat("Coins", "…")
    private val owned = BrassStat("Owned", "…")
    private lateinit var buyKey: BrassButton
    private lateinit var restockKey: BrassButton

    init {
        val list = BrassScrollArea.list().constrain {
            x = 0.pixels(); y = 0.pixels()
            width = basicWidthConstraint { (body.getWidth() * 0.45f).coerceIn(140f, 200f) }
            height = 100.percent()
        } childOf body

        MarketActions.ITEMS.forEach { item ->
            val row = BrassListRow(item.name, "${item.price} coins", BrassIcons.CART) { r ->
                BrassListRow.selectOnly(rows, r)
                pick(item)
            }
            rows += row
            list.add(row)
        }
        rows.first().selected = true

        val side = BrassScrollArea(gap = BrassSpacing.GAP).constrain {
            x = basicXConstraint { list.getRight() + BrassSpacing.GAP }; y = 0.pixels()
            width = basicWidthConstraint { (body.getRight() - list.getRight() - BrassSpacing.GAP).coerceAtLeast(0f) }
            height = 100.percent()
        } childOf body

        val meter = StockMeter { (stock.current?.counts?.get(picked.id) ?: 0) / 64f }
        val panel = BrassPanel("ITEM", hug = true).add(title, detail, meter, count.constrain { height = 18.pixels() })
        panel.constrain { width = 100.percent() }
        buyKey = actionButton("Buy", MarketActions.buy, BrassAccent.BRASS) {
            MarketActions.Trade(picked.id, count.value.toInt())
        }
        val sell = actionButton("Sell", MarketActions.sell) { MarketActions.Trade(picked.id, count.value.toInt()) }
        panel.row(18f, sell, buyKey)
        side.add(panel)

        val stats = BrassFlow(gapX = BrassSpacing.GAP, gapY = BrassSpacing.GAP, itemHeight = BrassStat.HEIGHT, stretch = true)
        stats.add(coins, 80f)
        stats.add(owned, 80f)
        stats.constrain { width = 100.percent(); height = basicHeightConstraint { stats.contentHeight() } }
        side.add(stats)

        restockKey = actionButton("Restock all", MarketActions.restock, BrassAccent.DANGER,
            onResult = { if (it.ok) BrassToast.show(background, "Shelves refilled", BrassToast.Type.SUCCESS) }) { }
        side.add(BrassSectionHeader("Admin").trailing(restockKey, 80f).also { it.constrain { width = 100.percent() } })

        val offStock = stock.onChange { refresh() }
        val offWallet = wallet.onChange { refresh() }
        body.disposeWith { offStock(); offWallet() }

        BrassNet.send(MarketActions.open, Unit)
        pick(picked)
    }

    private fun pick(item: MarketActions.Item) {
        picked = item
        title.text = item.name
        refresh()
    }

    private fun refresh() {
        val left = stock.current?.counts?.get(picked.id)
        detail.text = "${picked.price} coins each · ${left ?: "?"} in stock"
        coins.value = wallet.current?.coins?.toString() ?: "…"
        owned.value = wallet.current?.owned?.get(picked.id)?.toString() ?: "0"
        rows.forEachIndexed { i, r ->
            val n = stock.current?.counts?.get(MarketActions.ITEMS[i].id) ?: 0
            r.tag(if (n == 0) "SOLD OUT" else null, BrassTagStyle.ERROR)
        }
    }

    override fun scenario() = listOf(
        ReferenceStep("opened") { },
        ReferenceStep("pick-iron", frames = 30) { d -> d.click(rows[2]) },
        ReferenceStep("more", frames = 30) { d -> d.click(count, 0.95f, 0.5f) },
        ReferenceStep("buy", frames = 40) { d -> d.click(buyKey) },
        ReferenceStep("pick-elytra", frames = 30) { d -> d.click(rows[4]) },
        ReferenceStep("too-poor", frames = 50) { d -> d.click(buyKey) },
        ReferenceStep("admin-locked", frames = 260) { d -> d.hover(restockKey) },
        ReferenceStep("narrow", frames = 40) { squeeze(320f, 260f) },
    )
}
```

</details>

<details>
<summary><code>StockMeter.kt</code> (complete file)</summary>

```kotlin
package net.swzo.brass.ui.demo.examples

import gg.essential.elementa.dsl.constrain
import gg.essential.elementa.dsl.pixels
import gg.essential.universal.UMatrixStack
import net.swzo.brass.ui.Colors
import net.swzo.brass.ui.kit.base.BrassChrome
import net.swzo.brass.ui.kit.base.BrassEased
import net.swzo.brass.ui.kit.base.BrassWidget
import net.swzo.brass.ui.kit.demo.BrassDemo
import net.swzo.brass.ui.kit.demo.BrassDemoSource
import net.swzo.brass.ui.kit.paint.BrassPaint

class StockMeter(var fraction: () -> Float) : BrassWidget() {

    private val shown = BrassEased(fraction().coerceIn(0f, 1f), speed = 10f)

    init {
        chrome = BrassChrome.NONE
        constrain { height = 9.pixels() }
    }

    override fun drawContent(m: UMatrixStack, x: Int, y: Int, w: Int, h: Int) {
        shown.target = fraction().coerceIn(0f, 1f)
        val f = shown.advance()
        val bars = BARS
        val gap = 1
        val bw = ((w - gap * (bars - 1)) / bars).coerceAtLeast(1)
        val lit = Math.round(f * bars)
        val color = when {
            f < 0.15f -> Colors.DANGER
            f < 0.4f -> Colors.WARN
            else -> Colors.UI_ACCENT
        }
        for (i in 0 until bars) {
            val bx = x + i * (bw + gap)
            val c = if (i < lit) color else Colors.UI_INNER_BORDER
            BrassPaint.rect(m, bx, y, bx + bw, y + h, c)
        }
    }

    companion object : BrassDemoSource {
        private const val BARS = 12

        override fun demo() = BrassDemo("stock-meter", "Stock meter", 120f, 9f) { StockMeter { 0.6f } }
    }
}
```

</details>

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
