# Quest API

Quests, quest cards, the quest tree and the quest book. Generated from the brassui 2.17.1 sources: every public class, constructor, property and function, with its doc comment. Guides that explain how to use these are linked from [[API-Reference]].

Packages: `net.swzo.brass.ui.kit.quest`

Contents: [BrassQuest](#brassquest) · [BrassQuestFormat](#brassquestformat) · [BrassQuestCard](#brassquestcard) · [BrassQuestJournal](#brassquestjournal) · [BrassQuestTree](#brassquesttree) · [BrassQuestTreeLayout](#brassquesttreelayout)

## BrassQuest

```kotlin
class BrassQuest(val id: String, var title: String, var summary: String? = null, var icon: BrassIcons.Icon? = null, status: Status = Status.ACTIVE)
```

A quest or mission as plain data: objectives with progress, rewards, a status, an optional deadline.
`BrassQuestCard` draws it live every frame, so mutating a quest (progress, status, tracked) is all a
host does - there is nothing to refresh. Game-free: rewards name items by string id.

```
val q = BrassQuest("iron", "Iron Age", "Equip the forge.", BrassIcons.PICKAXE)
    .objective("Mine iron ore", target = 32)
    .objective("Smelt ingots", target = 32)
    .objective("Find a diamond", optional = true)
    .reward(BrassQuest.Reward.item("minecraft:iron_pickaxe"))
    .reward(BrassQuest.Reward.xp(250))
q.progress(0, 24)
```

**Reacting to progress**
Hook game logic to the quest itself - `onObjectiveDone`, `onComplete` (every required objective
done), `onClaim`, `onStatus` - and give rewards a `Reward.onGrant` that runs when the quest is
claimed. Hooks fire for changes made through `progress`, `advance` and `status`; writing an
objective's `progress` field directly bypasses them.
```
q.onComplete { toast("${it.title} ready to hand in") }
 .reward(BrassQuest.Reward.xp(250).onGrant { player.giveXp(250) })
```

- `var status: Status`<br>The host's status. Setting it fires `onStatus` (and `onClaim` + reward grants on CLAIMED).
- `var milestone: Boolean`<br>A landmark quest: drawn richer everywhere (brass frame, ornaments, shimmer, a bigger tree node).
- `var iconItem: String?`<br>An item to show instead of `icon` (`"minecraft:iron_pickaxe"`): drawn by the game where it can be, `icon` everywhere else (off-game, unknown id, no platform).
- `var giver: String?`
- `var source: String?`<br>Who handed out a mission - "NPC", "Player", "Server"... (a journal's mission filters use it).
- `var season: String?`<br>A seasonal quest's season or event ("Winterfest"): a badge on the card, the Seasonal filter.
- `var advancement: String?`<br>The advancement this quest grants or gatekeeps (an id for the host - grant it from `onClaim`, refuse it server-side until the quest is claimed), and the name the card shows for it.
- `var advancementTitle: String?`
- `var category: String?`
- `var difficulty: Int`<br>0 hides the rating; otherwise filled stars out of `difficultyMax`.
- `var difficultyMax: Int`
- `var expiresAt: Long?`<br>Epoch millis. An active or available quest past it reads as failed.
- `var tracked: Boolean`
- `var lockedReason: String?`
- `var autoReady: Boolean`<br>ACTIVE quests whose required objectives are all done read as READY without the host saying so.
- `val objectives = ArrayList<Objective>()`
- `val rewards = ArrayList<Reward>()`
- `fun objective(label: String, target: Int = 1, progress: Int = 0, optional: Boolean = false, format: ((Int, Int) -> String)? = null): BrassQuest`
- `fun reward(reward: Reward): BrassQuest`
- `fun onObjectiveDone(listener: (BrassQuest, Objective) -> Unit): BrassQuest`<br>An objective just reached its target.
- `fun onComplete(listener: (BrassQuest) -> Unit): BrassQuest`<br>Every required objective is now done (the quest reads READY).
- `fun onClaim(listener: (BrassQuest) -> Unit): BrassQuest`<br>The quest was claimed (after its rewards' `Reward.onGrant` ran).
- `fun onStatus(listener: (BrassQuest, Status, Status) -> Unit): BrassQuest`<br>`status` changed from the first to the second.
- `fun progress(index: Int, value: Int): BrassQuest`<br>Set objective `index`'s progress (clamped to 0..target); fires the hooks it crosses.
- `fun advance(index: Int, by: Int = 1): BrassQuest`
- `val required: List<Objective> get()`
- `val requiredDone: Int get()`
- `val fraction: Float`<br>Average fraction over the required objectives (all objectives when every one is optional).
- `val isComplete: Boolean get()`
- `fun remainingMs(now: Long): Long?`
- `fun effectiveStatus(now: Long): Status`<br>The status to show: `status`, with deadlines and `autoReady` applied.
- `fun reset(): BrassQuest`<br>Back to the start: every objective at 0.

### BrassQuest.Status

```kotlin
enum class Status
```

Values: `LOCKED`, `AVAILABLE`, `ACTIVE`, `READY`, `CLAIMED`, `FAILED`

### BrassQuest.Objective

```kotlin
class Objective(var label: String, var target: Int = 1, var progress: Int = 0, var optional: Boolean = false)
```

- `var hidden: Boolean`<br>Shown as "???" until revealed.
- `var format: ((Int, Int) -> String)?`<br>Custom counter text, e.g. `{ p, t -> "${p}m / ${t}m" }`; default "24/32" (compacted past 1000).
- `val done: Boolean get()`
- `val fraction: Float get()`
- `fun counter(): String`

### BrassQuest.Reward

```kotlin
class Reward(var label: String, var icon: BrassIcons.Icon? = null, var itemId: String? = null, var amount: Int = 1, var detail: String? = null)
```

One reward, drawn as a chip: the game's item for an `itemId` (an icon off-game) or `icon`, then
`label` ("8x Bread" for an item stack of `amount` 8). `detail` is the hover text.

- `var grant: ((BrassQuest) -> Unit)?`<br>Runs when the quest is claimed - give the item, add the XP, unlock the recipe.
- `fun onGrant(action: (BrassQuest) -> Unit): Reward`

Called on `Reward` itself:

- `fun item(itemId: String, count: Int = 1, label: String? = null): Reward`
- `fun xp(amount: Int): Reward`
- `fun coins(amount: Int, label: String = "coins"): Reward`
- `fun unlock(label: String, icon: BrassIcons.Icon = BrassIcons.KEY, detail: String? = null): Reward`

## BrassQuestFormat

```kotlin
object BrassQuestFormat
```

Text helpers for quests; pure, so tested off-game.

- `fun remaining(ms: Long): String`
- `fun compact(n: Int): String`
- `fun counter(progress: Int, target: Int): String`

## BrassQuestCard

```kotlin
class BrassQuestCard(var quest: BrassQuest, var style: Style = Style.FULL, onClick: ((BrassQuestCard) -> Unit)? = null) : BrassWidget(BrassAccent.DEFAULT), BrassFocusable
```

A quest or mission drawn from a live `BrassQuest`, in one of three `Style`s:
- `Style.FULL` - the quest card: icon, title, giver, status, deadline, summary, objective checklist
  with progress, reward slots (hover for names) and the status's actions (Accept / Track, Abandon /
  Claim / Retry). The header collapses it to a single progress line.
- `Style.COMPACT` - a 26-px quest-log row (like `BrassListRow`): selectable, with a mini progress bar.
  Put several in `BrassScrollArea.list()`.
- `Style.TRACKER` - a dense objective list for a HUD corner or a side pane.

Everything is optional (`show*` flags) and recolourable (`statusColor`, `statusLabel`); the actions
come from `actionsFor` (replace it for custom buttons). By default an action updates the quest
itself (`applyLocally`) and then tells `onAction` - a networked host turns `applyLocally` off and
sends the action to its server instead. Abandon asks for confirmation (`confirmAbandon`).

- `var showSummary = true`
- `var maxSummaryLines = 3`
- `var showMeta = true`
- `var showTimer = true`
- `var showDifficulty = true`
- `var showObjectives = true`
- `var showObjectiveBars = true`
- `var showRewards = true`
- `var showAdvancement = true`
- `var showProgress = true`
- `var showActions = true`
- `var maxObjectives = Int.MAX_VALUE`<br>Objectives shown before "+N more" (TRACKER defaults to 4 via `maxObjectivesFor`). FULL: click it to expand.
- `var objectivesExpanded = false`
- `var fillHeight: (() -> Float)?`<br>FULL only: the height to fill when the content is shorter (a detail pane) - the footer then sits at the bottom. `{ pane.getHeight() }`, say.
- `var shimmer = false`<br>Milestones only: a slow band of light sweeping across the header every few seconds (off by default).
- `var animateSwaps = true`<br>FULL only: swapping `quest` glides the new one in (content rises and fades in, the frame stays put); a milestone gets a grander reveal - a gold flash, ornaments drawing in, a sweep of light.
- `var collapsible = true`<br>FULL only: clicking the header folds the card to its title and progress.
- `var collapsed = false`
- `var applyLocally = true`
- `var confirmAbandon = true`
- `var onAction: ((Kind, BrassQuest) -> Unit)?`
- `var statusColor: (BrassQuest.Status) -> Color`
- `var statusLabel: (BrassQuest.Status) -> String?`
- `var actionsFor: (BrassQuest, BrassQuest.Status) -> List<Action>`
- `var lockOf: ((BrassQuest) -> String?)?`<br>Prerequisites from outside the quest: a non-null answer shows an AVAILABLE quest as LOCKED with that reason. `BrassQuestTree.bind` sets it, so a card beside a tree agrees with it.
- `var clock: () -> Long`<br>The time deadlines are measured against; replace for a game clock or a fixed screenshot.
- `fun perform(kind: Kind)`<br>Run `kind` as if its key were pressed (scripted demos, keyboard shortcuts).
- `val height: Float`

### BrassQuestCard.Style

```kotlin
enum class Style
```

Values: `FULL`, `COMPACT`, `TRACKER`

### BrassQuestCard.Kind

```kotlin
enum class Kind
```

Values: `ACCEPT`, `TRACK`, `ABANDON`, `CLAIM`, `RETRY`, `CUSTOM`

### BrassQuestCard.Action

```kotlin
class Action(val label: String, val accent: BrassAccent = BrassAccent.DEFAULT, val icon: BrassIcons.Icon? = null, val kind: Kind = Kind.CUSTOM, val tooltip: String? = null, val disabledReason: String? = null, val selected: Boolean = false, val onPress: (() -> Unit)? = null)
```

One footer key. A non-null `disabledReason` greys it out and becomes its tooltip.

Called on `BrassQuestCard` itself:

- `const val COMPACT_H = 26f`
- `var milestoneColor: () -> Color`
- `fun defaultStatusColor(s: BrassQuest.Status): Color`
- `fun defaultStatusLabel(s: BrassQuest.Status): String?`
- `fun defaultActions(q: BrassQuest, s: BrassQuest.Status, lockedReason: String? = q.lockedReason): List<Action>`
- `fun sample(): BrassQuest`

## BrassQuestJournal

```kotlin
class BrassQuestJournal(var cardWidth: Float = 210f, overview: Boolean = true, missionsLabel: String = "Missions", linesLabel: String = "Quest lines") : UIContainer()
```

A whole quest book in one widget, laid out as **sidebar | page | detail card**:

- The **sidebar** is the only navigation: *Overview* on top, then a MISSIONS group (boards of tasks from
  NPCs, players, the server) and a QUEST LINES group (each a `BrassQuestTree`: Getting Started,
  Production, Farming...). Rows show what matters at a glance - open missions, done/total and a
  progress hairline per line. Narrow journals fold it to icons (names in tooltips).
- The **page** slides up or down as you move through the sidebar: the Overview (ready to claim, tracked
  quests, a progress tile per line), a mission board grouped Ready / In progress / Available / Completed
  (one source dropdown, no filter rows), or a quest line's tree.
- The **card** on the right shows the selected quest; it stays put and glides from quest to quest, and
  follows a tree's prerequisite locks. Every page remembers what was picked on it.
- A line can start **hidden** and arrive later with `reveal`: its row grows into the sidebar with a gold
  glow, keeps a NEW dot until visited, and `onReveal` fires (play the sound, tell the website).

Give it the whole body of a screen:
```
val book = BrassQuestJournal()
    .missions("missions", "Missions") { server.missions() }
    .questLine("start", "Getting Started", BrassIcons.HOME) { tree -> tree.node(chop).node(craft, listOf("chop")) }
    .questLine("story", "World Story", BrassIcons.BOOK, hidden = true) { tree -> ... }
book.onReveal = { id -> playSound("ui.reveal") }
book.reveal("story")     // when the first artifact is found
```

- `val card`<br>The shared detail card - restyle it freely (`onAction`, `actionsFor`, `show*` flags...).
- `var onSelect: ((BrassQuest) -> Unit)?`<br>A quest was selected (anywhere).
- `var onReveal: ((String) -> Unit)?`<br>A hidden line just appeared (`reveal`) - play a sound, notify the website...
- `var onPage: ((String) -> Unit)?`<br>The open page changed (its id; "overview" for the Overview).
- `val detailShown: Boolean get()`<br>Whether a quest's card is pushed over the page (only ever in the one-column layout).
- `fun closeDetail()`<br>One column: slide the pushed card back out to the page (the back key and Escape do this).
- `fun questLine(id: String, title: String, icon: BrassIcons.Icon = BrassIcons.BOOK, hidden: Boolean = false, build: (BrassQuestTree) -> Unit): BrassQuestJournal`
- `fun missions(id: String, title: String, icon: BrassIcons.Icon = BrassIcons.SCROLL, hidden: Boolean = false, quests: () -> List<BrassQuest>): BrassQuestJournal`
- `fun sidebarFooter(component: UIComponent, height: Float): BrassQuestJournal`<br>Something pinned under the sidebar (a "track all" key, a debug trigger...), `height` tall.
- `fun reveal(id: String, open: Boolean = true)`
- `fun isRevealed(id: String): Boolean`
- `fun open(id: String)`<br>Open page `id` ("overview", a board or a line), sliding like a sidebar click.
- `fun tree(id: String): BrassQuestTree?`<br>The tree of quest line `id`.
- `fun refresh()`<br>Rebuild boards and the overview (after adding or removing quests; status changes rebuild on their own).
- `fun showQuest(quest: BrassQuest)`<br>Open the page that holds `quest` and show it (a tree also selects its node).

## BrassQuestTree

```kotlin
class BrassQuestTree(var onSelect: ((BrassQuest) -> Unit)? = null) : BrassWidget(BrassAccent.DEFAULT)
```

A living quest tree in the node editor's idiom: quests are tiles on a grid joined by curved pixel-art
wires, in a framed, zoomable viewport.

- **Wires** are the node editor's own (`BrassWire`) and follow prerequisites. A wire into a quest that is open (its prerequisite finished, the
  quest not) carries flowing motes; finished paths drift slowly; locked ones sit dim. Finishing a
  quest sends a burst down its wires, and each child pops unlocked when the burst arrives.
- **Camera**: wheel zooms toward the cursor, drag pans with an inertia glide, `select` / `centerOn`
  glide to a quest. A dotted grid drifts behind everything.
- **Nodes** pop in column by column (wires draw in behind them; replayed whenever the tree comes back
  into view), lift on hover, breathe when selected, pulse when READY, and show progress when ACTIVE.

`animated` = false turns all motion off (static screenshots, reduced-motion settings). Columns come
from `BrassQuestTreeLayout` unless a node pins `col`/`row`. Self-framed like `BrassTable`: give it a
fixed height and put it under a header, not inside a `BrassPanel`. Pair it with a card through `bind`.

```
val tree = BrassQuestTree()
    .node(iron)
    .node(forge, requires = listOf("iron"))
    .bind(card)
```

- `var direction = Direction.RIGHT`
- `var showLabels = true`
- `var nodeSize = 24f`
- `var cellW = 72f`
- `var cellH = 50f`
- `var autoLock = true`<br>An AVAILABLE quest whose prerequisites are not all finished shows (and acts) as LOCKED.
- `var animated = true`<br>Master switch for every animation (entrance, motes, glides, pulses).
- `var minZoom = 0.5f`
- `var maxZoom = 2f`
- `var showGrid = true`
- `var statusColor: (BrassQuest.Status) -> Color`
- `var clock: () -> Long`
- `var selectedId: String?`<br>The selected quest's id.
- `val zoom: Float get()`<br>The current (animated) zoom.
- `fun node(quest: BrassQuest, requires: List<String> = emptyList(), col: Int? = null, row: Int? = null): BrassQuestTree`
- `fun remove(id: String): BrassQuestTree`
- `fun clear(): BrassQuestTree`
- `fun quest(id: String): BrassQuest?`
- `fun quests(): List<BrassQuest>`<br>Every quest on the tree, in the order added.
- `fun select(id: String?)`<br>Select `id` (no callback) and glide it into view.
- `fun centerOn(id: String)`<br>Glide so `id` sits in the middle of the viewport.
- `fun zoomTo(z: Float)`<br>Ease the zoom to `z` around the viewport's centre.
- `fun frameAll()`<br>Fit the whole tree (zooming out as far as `minZoom` allows) and centre it.
- `fun replayEntrance()`<br>Play the pop-in again.
- `fun bind(card: BrassQuestCard): BrassQuestTree`<br>Drive `card` from this tree: a click shows the clicked quest on it, and the card locks quests exactly as the tree does (`lockReasonOf`). Keeps any `onSelect` already set.
- `fun lockReasonOf(quest: BrassQuest): String?`<br>Why `quest` is locked by unfinished prerequisites under `autoLock`, or null when it is not.
- `fun displayStatus(n: Node): BrassQuest.Status`<br>The status a node shows: the quest's own, locked behind unfinished prerequisites under `autoLock`.

### BrassQuestTree.Direction

```kotlin
enum class Direction
```

Values: `RIGHT`, `DOWN`

### BrassQuestTree.Node

```kotlin
class Node(val quest: BrassQuest, val requires: List<String>, val col: Int?, val row: Int?)
```

Called on `BrassQuestTree` itself:

- `fun sampleTree(onSelect: ((BrassQuest) -> Unit)? = null): BrassQuestTree`

## BrassQuestTreeLayout

```kotlin
object BrassQuestTreeLayout
```

Grid placement for a quest tree; pure, so tested off-game. A node's column is the length of its
longest prerequisite chain (roots in column 0); inside a column nodes sit as close as they can to the
average row of their prerequisites, in that order, never sharing a cell. Explicit `col`/`row` win.
Prerequisite cycles and unknown ids are ignored rather than looping.

- `fun solve(specs: List<Spec>): Map<String, Cell>`

### BrassQuestTreeLayout.Spec

```kotlin
class Spec(val id: String, val requires: List<String>, val col: Int? = null, val row: Int? = null)
```

### BrassQuestTreeLayout.Cell

```kotlin
data class Cell(val col: Int, val row: Int)
```
