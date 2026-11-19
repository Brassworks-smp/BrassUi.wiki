# Quests

brassui 2.17 added a quest kit: a plain data model, a card that draws a quest in three sizes, a living quest tree, and a whole quest book that combines them. Everything is in `net.swzo.brass.ui.kit.quest`.

![quest journal](images/reference-quests.gif)

*The quest journal reference screen (`./gradlew :desktop:run -Dui.screen=quests`): overview, mission board, quest lines with milestones, a hidden line revealed by an event, and the narrow layout.*

## The model: BrassQuest

A quest is plain data that the widgets read every frame. Change it and the UI follows; there is nothing to refresh.

```kotlin
val quest = BrassQuest("iron-age", "The Iron Age", "Smelt the ore before the caravan leaves.", BrassIcons.INGOT)
    .objective("Mine iron ore", target = 32, progress = 24)
    .objective("Smelt iron ingots", target = 16)
    .objective("Find a diamond", optional = true)
    .reward(BrassQuest.Reward.item("minecraft:iron_pickaxe"))
    .reward(BrassQuest.Reward.xp(250))
    .reward(BrassQuest.Reward.coins(40))
quest.giver = "Smith Hilda"
quest.difficulty = 2
quest.expiresAt = System.currentTimeMillis() + 2 * 60 * 60 * 1000
```

`Status` is one of `LOCKED`, `AVAILABLE`, `ACTIVE`, `READY`, `CLAIMED` or `FAILED`. `effectiveStatus(now)` applies two rules on top of the stored status: an active quest with every required objective done reads as READY, and one past `expiresAt` reads as FAILED. Optional objectives never move the progress bar.

Objectives with `target = 1` are single steps with no counter. Larger targets get a counter and a thin bar, and `format` lets you print your own units ("12m / 40m"). `hidden = true` shows "???" until you reveal it.

Rewards are drawn as chips with an icon and a label ("8x Bread"). Give one an `onGrant { quest -> }` and it runs when the quest is claimed. In game, `Reward.item` draws the real item; on desktop it falls back to a cube icon.

### Hooks

```kotlin
quest.onObjectiveDone { q, o -> toast("${o.label} done") }
quest.onComplete { q -> playSound() }
quest.onClaim { q -> grantAdvancement(q.advancement) }
quest.onStatus { q, old, new -> save(q) }
```

The hooks fire through `progress(i, value)`, `advance(i, by)` and setting `status`. Writing `objective.progress` directly skips them. Setting `status = CLAIMED` runs every reward's `onGrant` before `onClaim`.

Brassworks-style fields: `milestone` (a gold quest that ends a line), `source` (who gave a mission: NPC, player, server), `season` (a badge and the seasonal filter), and `advancement` / `advancementTitle` (shown as an ADVANCEMENT row, locked until the quest is claimed). Gate advancements on the server: refuse the advancement until its quest is claimed and grant it from `onClaim`.

## The card: BrassQuestCard

![quest card](images/quest.png)

`BrassQuestCard(quest, style)` draws a quest in one of three styles. Set its width; it sizes its own height.

| Style | Looks like | Use for |
|---|---|---|
| `FULL` | header with status tag, pin, stars and timer; summary; objectives with rings, checks and crosses; reward chips; footer progress and actions | a detail pane |
| `COMPACT` | a 26-pixel selectable row | quest logs, in `BrassScrollArea.list()` |
| `TRACKER` | a dense objective list, up to four plus "+N more" | a HUD or side tracker |

The footer keys follow the status: Accept on an available quest, Abandon and Track on an active one, Claim when ready, Retry when failed, and a disabled Locked key with the reason as its tooltip. Abandon asks for confirmation with a built-in `BrassModal`. For a networked mod set `applyLocally = false` and send `onAction(kind, quest)` to the server; the card then waits for the server to change the status.

```kotlin
val card = BrassQuestCard(quest).also {
    it.applyLocally = false
    it.onAction = { kind, q -> QuestActions.send(kind, q.id) }
    it.constrain { width = 210.pixels() }
}
```

Useful switches: `showSummary`, `showRewards`, `showActions` and the other `show*` flags; `maxObjectives` with a "+N more" link; `fillHeight` to fill a pane with the footer pinned at the bottom; `animateSwaps`, which glides a new quest in when you set `card.quest`. Milestones get a gold frame in the selection style, a trophy and gold reward chips, and claiming one showers sparkles. `shimmer` (a sweep across the title) is off by default.

## The tree: BrassQuestTree

![quest tree](images/quest-tree.gif)

A quest or skill tree that feels like the [[Node-Editor]]. It uses the editor's own wires, with motes flowing toward open quests. Finishing a quest flashes its wires and unlocks the children when the flash arrives. Nodes pop in column by column, lift on hover, and the selection ring breathes. Drag to pan (with inertia), scroll to zoom toward the cursor.

```kotlin
val tree = BrassQuestTree()
    .node(gettingWood)
    .node(stoneAge, requires = listOf("getting-wood"))
    .node(ironAge, requires = listOf("stone-age"))
    .node(firstHarvest, requires = listOf("getting-wood"))
tree.bind(card)
tree.constrain { width = 60.percent(); height = 100.percent() }
```

Columns come from the longest prerequisite chain, so you rarely place nodes yourself; pass `col` and `row` to pin one. `autoLock` shows an available quest with unfinished prerequisites as locked. `tree.bind(card)` makes the card show the clicked quest and agree with the tree about those locks; without it the card would offer Accept on a node the tree draws locked.

Camera: `select(id)`, `centerOn(id)`, `zoomTo(z)`, `frameAll()`, and `replayEntrance()` to play the pop-in again. `direction` can be `RIGHT` or `DOWN`. `animated = false` makes the whole tree static. Give it a fixed height and keep it out of a `BrassPanel`, since it draws its own frame.

## The quest book: BrassQuestJournal

For a mod's quest screen, use the journal as the screen body instead of assembling the parts. It is laid out as sidebar, page and card:

- The sidebar is the only navigation. Overview first, then a MISSIONS group, then a QUEST LINES group. Rows show open counts, done/total and a progress hairline, and the sidebar folds to icons below 440 pixels.
- Pages slide up and down. The Overview shows quests ready to claim, tracked quests and a progress tile per line. Mission boards are grouped into Ready, In progress, Available and Completed, with a source dropdown when there is more than one source.
- One shared card on the right stays put, glides between quests, remembers what was picked on each page, and follows the tree's locks.
- When page and card no longer fit side by side, they become a `BrassMasterDetail`: picking a quest pushes its card over the page with a back key.

```kotlin
val journal = BrassQuestJournal()
    .missions("board", "Missions") { server.missions() }
    .questLine("start", "Getting Started", BrassIcons.HOME) { tree ->
        tree.node(gettingWood).node(stoneAge, requires = listOf("getting-wood"))
    }
    .questLine("farming", "Farming", BrassIcons.LEAF) { tree -> farmingLine(tree) }
    .questLine("lore", "World Story", BrassIcons.BOOK, hidden = true) { tree -> loreLine(tree) }
journal.onReveal = { id -> playSound("unlock") }
journal.constrain { width = 100.percent(); height = 100.percent() } childOf body

// later, when the player finds the first artifact:
journal.reveal("lore")
```

A hidden line grows into the sidebar with a gold glow and a NEW dot when you call `reveal(id)`. Other calls: `open(id)`, `showQuest(q)`, `tree(id)`, `refresh()`, `sidebarFooter(component, height)`, and the callbacks `onSelect`, `onReveal`, `onPage`.
