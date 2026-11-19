# Surface API

Windows, panels, dialogs, menus, lists, tables, charts and feedback. Generated from the brassui 2.17.1 sources: every public class, constructor, property and function, with its doc comment. Guides that explain how to use these are linked from [[API-Reference]].

Packages: `net.swzo.brass.ui.kit.surface`

Contents: [BrassAccordion](#brassaccordion) · [BrassBarChart](#brassbarchart) · [BrassChart](#brasschart) · [BrassChat](#brasschat) · [BrassCommandPalette](#brasscommandpalette) · [BrassContextMenu](#brasscontextmenu) · [BrassEmptyState](#brassemptystate) · [BrassFrameBase](#brassframebase) · [BrassLayers](#brasslayers) · [BrassListRow](#brasslistrow) · [BrassLoading](#brassloading) · [BrassModal](#brassmodal) · [BrassPanel](#brasspanel) · [BrassPlotHover](#brassplothover) · [BrassPopup](#brasspopup) · [BrassProgressBar](#brassprogressbar) · [BrassStat](#brassstat) · [BrassTable](#brasstable) · [BrassToast](#brasstoast) · [BrassTooltip](#brasstooltip) · [BrassTreeView](#brasstreeview) · [BrassWindow](#brasswindow)

## BrassAccordion

```kotlin
class BrassAccordion(var exclusive: Boolean = false) : UIContainer()
```

Collapsible sections - a settings screen's groups, a details panel, anything that is too much at
once.
```kotlin
val panel = BrassAccordion()
panel.section("Display", displayControls, open = true)
panel.section("Advanced", advancedControls)
```
A section's body is any component. It is added as a real child rather than painted, because the
point of a section is to hold *controls*, which have to be clickable and focusable - so the
accordion is a layout, not a canvas.
**Collapsing without measuring twice**
A collapsed section's height animates to zero, and the body keeps its own natural height throughout:
the section's height is `bodyHeight * openness`, where openness is an eased 0..1. Nothing re-measures
the body while it moves, so a body whose height is content-derived does not thrash - which matters
because a `SiblingConstraint` stack re-evaluates until it converges within a frame, and a height
that changes as a function of that evaluation may never settle.
The body is clipped while moving, so its contents slide out from under the header rather than
scaling.

- `fun section(title: String, body: UIComponent, open: Boolean = false): Section`
- `fun open(section: Section)`
- `fun closeAll()`
- `fun contentHeight(): Float`

### BrassAccordion.Section

```kotlin
inner class Section(var title: String, body: UIComponent, open: Boolean) : UIContainer()
```

- `var open: Boolean`
- `var onToggle: ((Boolean) -> Unit)?`
- `val openness: Float get()`
- `fun measure(): Float`

## BrassBarChart

```kotlin
class BrassBarChart : BrassWidget(BrassAccent.DEFAULT)
```

Values by category - sales per item, kills per player, votes per map, uptime per shard.
```kotlin
val chart = BrassBarChart()
chart.setBars(listOf(
    BrassBarChart.Bar("Diamond", 128f),
    BrassBarChart.Bar("Iron", 96f, Colors.PATINA_400),
))
```
**Why not a mode on `BrassChart`**
They take different data. `BrassChart` plots a *series over time*: a fixed window fed one sample per
tick, where the x axis is duration and the newest value is the interesting one. This plots *labelled
categories* - the set is small, arbitrary in order, and every bar wants its name next to it. Folding
both into one widget would mean a `mode` flag that changes what half the properties mean, which is
how a widget ends up with two of everything.
Hovering works the same way in both, through `BrassPlotHover`, so a chart and a bar chart in the
same panel do not disagree about which bucket the cursor is in.
Bars ease toward their value rather than snapping, so a leaderboard that refreshes reads as
positions *moving* instead of flickering to a new arrangement.

- `var values: Values`
- `var fixedMax: Float?`
- `var labels: Boolean`
- `var format: (Float) -> String`
- `fun setBars(next: List<Bar>)`
- `val size: Int get()`

### BrassBarChart.Bar

```kotlin
class Bar(val label: String, val value: Float, val color: Color? = null)
```

### BrassBarChart.Values

```kotlin
enum class Values
```

Values: `NONE`, `ABOVE`, `INSIDE`

## BrassChart

```kotlin
class BrassChart(val window: Int = 120, var fixedMax: Float? = null, var min: Float = 0f) : BrassWidget(BrassAccent.DEFAULT)
```

One or more series plotted over time - TPS, ping, memory, frame time.
```kotlin
val chart = BrassChart(window = 120)
val tps = chart.series("TPS", Colors.BRASS_400)
// each tick:
chart.push(tps, currentTps)
```
**A ring buffer, not a list**
A live chart is fed a sample per tick forever, and the obvious `list.add` plus `removeFirst` is a
shift of the whole window on every sample. Each series is a fixed-size ring instead: `push` writes
one slot and moves a cursor, so the cost per sample is constant and no allocation happens after the
series is created. That matters because this is the widget most likely to be on screen while
something is already going wrong with performance.
**Autoscaling, with hysteresis**
The y axis fits the data by default, but a scale recomputed exactly per frame makes a flat line
jitter and a spike squash everything else permanently. The maximum therefore grows immediately and
decays slowly, so a transient spike is visible and then quietly stops dominating the view.
Set `fixedMax` when the axis has a meaningful ceiling - 20 for TPS - and the whole question
disappears.

- `var legend: Boolean`
- `var gridLines: Int`
- `var format: (Float) -> String`
- `var labelFor: (Int) -> String`
- `fun series(label: String, color: Color, filled: Boolean = false): Series`
- `fun push(target: Series, value: Float)`
- `fun reset()`
- `fun hovered(): Boolean`

### BrassChart.Series

```kotlin
inner class Series internal constructor(val label: String, val color: Color, val filled: Boolean)
```

- `val latest: Float? get()`

## BrassChat

```kotlin
class BrassChat(placeholder: String = "Message…", onSend: (String) -> Unit = {}) : BrassWidget(BrassAccent.DEFAULT)
```

A chat box: a scrolling message log with a multi-line composer, in the modern messenger idiom — an
avatar beside each author's messages, a name-and-time header, and consecutive lines from the same
person grouped together.
```kotlin
val chat = BrassChat(placeholder = "Message your team…") { text -> sendToServer(text, chat.replyingTo) }
chat.constrain { width = 240.pixels(); height = 180.pixels() }
// ...as messages arrive from anywhere:
chat.add("swzo", "prep phase ends in 3 days", avatar = playerUuid)
chat.add("`server`", "The war has begun.", Colors.DANGER)   // no avatar -> a system line
```
The widget only *shows* chat; it never decides what a message means. `onSend` is called with the
trimmed input when the user submits, and it is the caller's job to deliver that somewhere and to call
`add` when a message (theirs or anyone else's) should appear. That split is deliberate — a team chat,
a whisper, and a server log are the same widget with different plumbing.
**How the log is built**
The log is a **recessed well**, and each author's run of messages is a **card** floating in it. That
is the whole reason the grouping exists: the card is the visual unit that says "one person spoke
here", so the avatar and header are drawn once, at the top of the card, and every message in the run
shares them.
Within a card the messages stay individually addressable — each is its own row, separated by a
hairline, and each **brightens under the cursor on its own**. Grouping is a *typographic* economy
(don't repeat the head five times), not a claim that five messages are one thing; the hover and the
separator are what keep that distinction legible.
A message with no `Message.avatar` is a **system line**: it still gets a card, but no head, and its
text runs the full width — the shape a "the war has begun" broadcast wants, visibly not a person
talking.
**The composer**
Multi-line, and it **grows with what is typed** up to `MAX_COMPOSER_LINES` before it starts scrolling
— a message worth three lines should be visible as three lines while it is being written. Enter sends
and Shift+Enter breaks the line (see `BrassTextArea.onSubmit`).
Above it sits a **context bar**, shown only while replying or editing. It names what the next submit
will do and carries the button that cancels it — without one, a composer pre-filled for an edit is
indistinguishable from a composer someone left text in, and pressing Enter silently rewrites a
message the user had stopped thinking about.
**Replies and edits**
**Right-clicking any message** opens a context menu: copy, reply, and — when `canModify` says so —**
edit and delete.
A reply carries `Message.replyTo` and renders the quoted message above its own body, behind an accent
bar. Replies never group into the card above them, because a card means "one person, one run" and a
reply is answering something outside that run.
An edited message is marked `(edited)` at the end of its text — tucked onto the end of the last
wrapped line where there is room, and onto a line of its own where there is not.

- `var onEdit: ((Message, String) -> Unit)?`
- `var onDelete: ((Message) -> Unit)?`
- `var canModify: (Message) -> Boolean`
- `var replyingTo: Message?`
- `var menuRoot: UIComponent?`
- `fun add(message: Message)`<br>Append a message and scroll to it. Safe to call from any UI code; not thread-safe.
- `fun add(author: String, text: String, authorColor: Color = Colors.UI_ACCENT_BRIGHT, avatar: String? = null, replyTo: Long? = null): Message`
- `fun edit(id: Long, text: String)`
- `fun remove(id: Long)`
- `fun clear()`
- `val draft: String get()`
- `fun setDraft(text: String)`
- `fun clearComposerContext()`
- `val card: GroupCard, message: Message, indent: Float, separated: Boolean) : BrassWidget(BrassAccent.DEFAULT) {`

### BrassChat.Message

```kotlin
data class Message(val author: String, val text: String, val authorColor: Color = Colors.UI_ACCENT_BRIGHT, val avatar: String? = null, val avatarSource: BrassPlayerHead.Source = BrassPlayerHead.Source.BRASSWORKS, val timestamp: Long = System.currentTimeMillis(), val id: Long = nextId(), val replyTo: Long? = null, val edited: Boolean = false)
```

Called on `BrassChat` itself:

- `const val PAD = 5f`
- `const val WELL_PAD = 3f`
- `const val SEND_W = 40f`
- `const val GAP = 4f`
- `const val MAX_COMPOSER_LINES = 4`
- `const val BAR_H = 13f`
- `const val BAR_GAP = 3f`
- `const val QUOTE_BAR = 2f`
- `const val SNIPPET = 42`
- `const val EDITED = "(edited)"`
- `const val AVATAR = 20f`
- `const val INDENT = PAD + AVATAR + 6f`
- `const val HEADER_H = 11f`
- `const val LINE_PAD = 2f`
- `const val CARD_GAP = 5f`
- `const val GROUP_WINDOW_MS = 5 * 60 * 1000L`<br>How close together two lines from the same author must be to group, in millis.
- `fun nextId(): Long`

## BrassCommandPalette

```kotlin
class BrassCommandPalette(commands: List<Command> = emptyList(), prompt: String = "Type a command…") : BrassWidget(BrassAccent.DEFAULT), BrassDismissable, BrassLayers.Layer, BrassKeyLayer
```

A fuzzy-search overlay: type a few letters, get the command you meant, press Enter.
```kotlin
BrassCommandPalette(commands).show(screenRoot)
```
**Why the toolkit wants one**
Every control in a dev tool is behind a menu, a panel or a keybind, and a palette is the one piece
of UI that makes all of them reachable by name. The toolkit already had the parts -
`BrassTextInput` for the query, `BrassVirtualList` for the results, `BrassFuzzy` for the ranking,
`BrassFocus` for the keyboard - so this is assembly rather than invention, which is what makes it
worth having.
**Keyboard first**
The mouse works, but nothing here is designed for it: focus goes to the query the moment it opens,
up and down move the selection *without leaving the field*, Enter runs the highlighted command and
Escape dismisses. A palette you have to click is a menu with extra steps.

- `var onClose: (() -> Unit)?`
- `fun setCommands(next: List<Command>)`
- `fun show(root: UIComponent)`
- `fun runSelected()`
- `fun onKey(keyCode: Int): Boolean`

### BrassCommandPalette.Command

```kotlin
data class Command(val name: String, val category: String? = null, val shortcut: String? = null, val run: () -> Unit)
```

## BrassContextMenu

```kotlin
class BrassContextMenu private constructor(items: List<Item>, footerItems: List<Item>, content: UIComponent?, rowWidth: Int, contentHeight: Int) : UIContainer(), BrassDismissable
```

A floating panel of action rows shown at a point (typically on right-click). Row menus get a
search field (only when they have more than eight entries), an eight-row scrollable section with a
scrollbar, and an optional pinned footer (`footerItems`) that always stays visible below a
divider. Picking a row runs its action and closes the menu.

- `var onDismiss: (() -> Unit)?`
- `fun show(screenRoot: UIComponent, x: Float, y: Float, anchorTop: Float? = null)`
- `val isOpen: Boolean get()`

### BrassContextMenu.Item

```kotlin
class Item private constructor(val label: String?, val action: (() -> Unit)?, val isSeparator: Boolean)
```

Called on `Item` itself:

- `val SEPARATOR: Item`
- `fun separator(): Item`

Called on `BrassContextMenu` itself:

- `fun closeOpen()`
- `fun isAnyOpen(): Boolean`
- `fun custom(content: UIComponent, width: Int, height: Int): BrassContextMenu`
- `fun keepOnTop(root: UIComponent)`

## BrassEmptyState

```kotlin
class BrassEmptyState(var icon: BrassIcons.Icon = BrassIcons.NONE, var title: String = "Nothing here", var detail: String? = null) : BrassWidget(BrassAccent.DEFAULT)
```

What a list shows when it has nothing to show: an icon, a line of explanation, and optionally the
one action that would fix it.
```kotlin
BrassEmptyState(BrassIcons.SEARCH, "No results", "Try a shorter search term")
    .withAction("Clear filters") { filters.clear() }
```
**Why this is a widget at all**
It is four draw calls, and that is exactly why it should not be written four times. An empty table,
an empty tree, an empty search and an empty inventory each want the same shape, and hand-rolled
versions diverge on the things that matter: whether the icon is above or beside the text, how grey
the text is, whether there is an action and where it sits. The result is a UI that looks
inconsistent precisely in the moments when the user is already unsure whether something is broken.
Everything is centred in whatever box it is given, so it can be dropped over a list without needing
to know the list's size.

- `fun withAction(label: String, accent: BrassAccent = BrassAccent.BRASS, onClick: () -> Unit)`

## BrassFrameBase

```kotlin
abstract class BrassFrameBase(titleBarH: Int, minW: Float, minH: Float, resizable: Boolean = true, collapsible: Boolean = true, contentPad: Float = 0f) : UIComponent(), BrassFrame
```

Everything a window-like frame does, in one place: chrome, drag, collapse, maximize, resize and the
open/close animation.
**Why this exists**
`BrassWindow` and `BrassPopup` were two independent implementations of the same object, and they
had drifted in ways the user could see:
- the window animated a maximize by easing its bounds; the popup teleported;
- the window captured and restored its height **constraint** across a collapse, so a
  percentage-sized frame still tracked the screen afterwards, while the popup restored pixels and
  was stuck at that size from then on;
- the window cancelled an in-flight maximize when you started dragging; the popup let the
  animation keep reapplying its own bounds underneath the drag;
- `EDGE` was 2 in one and 4 in the other, for the same clearance.
Each of those was fixed once, in whichever file someone happened to be in. Three of the surviving
comments in the two files describe the same bug being found twice.
Subclasses supply their chrome (a title bar, control keys, a scrim) and their body; everything
above is inherited and therefore identical.

- `val content: UIContainer`

## BrassLayers

```kotlin
object BrassLayers
```

Who sits above whom among a screen's floating layers.
**Why this exists**
Z-order was decided in three files that each knew a piece of the rule: `BrassPopup` raised itself
on a click but had to stop below any modal scrim; `BrassContextMenu` had `keepOnTop`, called by
the popup after it raised, to stop a menu being buried by the very popup it was opened from;
`BrassToast` and the tooltip opted out of the tree entirely. The
ordering rule existed, but it was distributed across the objects it governed, so adding a fourth
kind of layer meant finding and amending all three.
Here the rule is stated once, as a rank.
**Every reorder goes through `raise`**
Elementa draws floating components in **tree child order**, so whoever reorders children decides
the stack - and any code that appends itself with a bare `childOf` jumps to the very top no matter
what its rank claims. That is exactly what the popup's own raise-on-click did, which is why a toast
or the command palette was on top only until the next click on any window: the rank system said
one thing and the popup's private reshuffle said another, and the reshuffle ran later. A layer
that wants to be on top asks `raise`; nothing appends itself past a layer that outranks it.

- `fun rankOf(c: UIComponent): Rank`
- `fun raise(root: UIComponent, layer: UIComponent)`
- `fun topmost(root: UIComponent, minRank: Rank = Rank.CONTENT): UIComponent?`

### BrassLayers.Rank

```kotlin
enum class Rank
```

How high a layer sits. Higher ranks draw over lower ones, and a layer never rises above one
that outranks it however recently it was clicked.

Values: `CONTENT`, `POPUP`, `MODAL`, `TRANSIENT`, `OVERLAY`

### BrassLayers.Layer

```kotlin
interface Layer
```

- `val rank: Rank`

## BrassListRow

```kotlin
class BrassListRow(var title: String, var subtitle: String? = null, var icon: BrassIcons.Icon? = null, onClick: ((BrassListRow) -> Unit)? = null) : BrassWidget(BrassAccent.DEFAULT), BrassFocusable
```

- `var meta: String?`
- `var titleColor: () -> Color`
- `var iconColor: () -> Color`
- `var onContextMenu: ((Float, Float) -> Unit)?`
- `var revealActions: Boolean`
- `fun tag(text: String?, style: BrassTagStyle = BrassTagStyle.NEUTRAL): BrassListRow`
- `fun badge(component: UIComponent?, width: Float = 0f): BrassListRow`<br>A small component just before the title, on its line (a rank tag before a player's name): the title starts after it. `width` is its slot; it is centred on the title's line.
- `fun leading(component: UIComponent, width: Float): BrassListRow`
- `fun action(icon: BrassIcons.Icon, tooltip: String, accent: BrassAccent = BrassAccent.DEFAULT, detail: String? = null, onPress: () -> Unit): BrassListRow`<br>A trailing key: `tooltip` names it, `detail` (optional) says what pressing it does.

Called on `BrassListRow` itself:

- `const val HEIGHT = 18f`
- `const val HEIGHT_TWO_LINE = 26f`
- `fun selectOnly(rows: Iterable<BrassListRow>, chosen: BrassListRow?)`

## BrassLoading

```kotlin
class BrassLoading(blockFraction: Float = 0.32f, period: Float = 1.6f) : BrassWidget(BrassAccent.DEFAULT)
```

An **indeterminate** loading bar: a brass block that sweeps back and forth inside a recessed track,
easing at each end.
Deliberately the same chrome as `BrassProgressBar` - same groove, same border, same brass - so the two
read as one family and can swap places the moment real progress becomes known. Use this while a
duration is unknown, and `BrassProgressBar` once it isn't.
(This replaced an earlier version that lit a row of discrete cells with an exponential comet trail.
It had more going on but read as noise at UI scale, and never matched the rest of the toolkit.)

## BrassModal

```kotlin
class BrassModal(title: String, width: Float, height: Float, showClose: Boolean = true, dismissOnEscape: Boolean = true, onClose: () -> Unit = {})
```

A **dialog**: a titled modal with a bleed-safe body and, optionally, a footer of buttons - the shape
every "ask the user one thing" popup is, without the boilerplate each one otherwise repeats.
**Why this exists**
Every modal in an app is the same five-line incantation - `BrassPopup(title, modal = true, showHeader
= true, showCloseButton = true, scrollingBody = false)` … `popup.showModal(root, w, h)` - followed by
hand-placed content, and every one of them makes the same two mistakes:
1. **Buttons and controls clip.** A dialog's content area carries a `ScissorEffect` clipped to its own
   bounds. A keycap paints a 1-px outer ring and a 3–4-px bottom lip *outside* its box (see
   `BrassWidget`), so a button pinned flush to the content edge - `y = 0.pixels(alignOpposite = true)`,
   the obvious way to put a Save button at the bottom - has its black border and lip fall outside the
   scissor and shaved off. Widgets near the right edge lose their ring the same way.
2. **The layout is bespoke every time**, so the buttons sit at slightly different insets in every
   dialog and none of them line up with the next.
`BrassModal` fixes both. `body` is inset by exactly the keycap bleed, so anything placed in it keeps
its full border; `footer` lays buttons out in a wrapping row that reserves the same bleed, so they
never clip and never collide when the dialog is narrow.
```kotlin
BrassModal("Nickname", width = 220f, height = 120f)
    .body { host ->
        BrassLabel("What everyone sees you as.").constrain { … } childOf host
        field.constrain { … } childOf host
    }
    .footer(
        BrassButton("Clear", BrassAccent.DANGER) { … },
        BrassButton("Set", BrassAccent.NICE) { … },
    )
    .show(root)
```
For a dialog whose body scrolls (a long list, a tall card), call `scrollBody` instead of `body` and
fill the `BrassScrollArea` it returns. For anything this does not cover, `popup` is the underlying
`BrassPopup`.

- `val popup: BrassPopup`
- `val body: UIContainer`
- `fun body(build: (UIContainer) -> Unit): BrassModal`
- `fun scrollBody(): BrassScrollArea`
- `fun footer(vararg buttons: BrassButton): BrassModal`<br>A footer of `buttons` pinned to the bottom of the dialog, laid out in a wrapping row that reserves the keycap bleed (so the buttons never clip against the frame) and wraps onto another line when the dialog is too narrow (so they never collide). The buttons share the width evenly - a Cancel / Save pair sits as two halves, three tools as three thirds.
- `fun footer(height: Float, vararg buttons: BrassButton): BrassModal`
- `fun show(root: UIComponent): BrassModal`
- `fun dismiss()`

## BrassPanel

```kotlin
class BrassPanel(title: String? = null, pad: Float = BrassSpacing.PAD, gap: Float = BrassSpacing.GAP, filled: Boolean = true, layout: Layout = Layout.COLUMN, hug: Boolean = false) : BrassContainer()
```

A titled **card** with a padded, self-contained content area - the shape a screen is built out of.
**What it does for you, that a bare card does not**
Two things go wrong every time a card is hand-built, and this fixes both by construction:
1. **It never clips its own frame.** The card is painted with `BrassCard.panel`, whose near-black
   ring is drawn *inside* the panel's bounds rather than bleeding a pixel past them. So a panel
   dropped flush inside a `ScrollComponent` (or any `ScissorEffect`) keeps its frame on all four
   sides - the "the black border gets shaved off the top and sides" bug simply cannot happen. A card
   hand-drawn with `BrassCard.draw` has to be inset by hand to avoid it; this one does not.
2. **Its content is padded, by the toolkit's own scale.** `content` sits `pad` in from every edge
   (`BrassSpacing.PAD` by default), so controls never touch the frame and every panel in an app is
   padded the *same*. No screen has to remember a magic number, and two panels built by two different
   people line up.
**Adding content**
The default body is a **vertical stack** - the shape a card wants almost every time:
```kotlin
BrassPanel("SERVER").add(
    BrassTextInput("", "address"),
    BrassButton("Connect", BrassAccent.BRASS),
) childOf parent
```
`add` appends full-width rows top to bottom, reserving the keycap bleed so a control's ring and lip
are never clipped. Side-by-side controls go in through `row`, and **wrapping is what they do by
default**: a row reflows onto another line when the panel is too narrow to hold it, rather than
letting its controls collide or run off the edge at small GUI scales. There is deliberately no
fixed-count side-by-side option - a row that cannot wrap is the bug this is here to prevent.
```kotlin
panel.row(18f, BrassButton("Edit"), BrassButton("Copy"), BrassButton("Delete"))
```
That row wraps instead of overlapping, so a panel laid out this way survives being squeezed without
any per-screen responsive code.
For a card that lays out its own body by hand (a master/detail split, absolute positioning), pass
`Layout.FREE` and add straight to `content` - it is still padded and still self-contained, it just
does not manage a stack for you.
**Sizing**
By default the panel fills whatever height it is given, and `content` fills the area below the title.
Pass `hug = true` (or use `BrassPanel.hug`) for a card that measures its own height from its content -
the tallest child, not the sum (see `BrassLayout.tallestChildHeight`) - which is what a card in a
scrolling list wants so the list scrolls to exactly its end.

- `val content: UIContainer`
- `fun add(vararg children: UIComponent): BrassPanel`
- `fun row(rowHeight: Float, vararg controls: UIComponent): BrassPanel`
- `fun flush(): UIContainer`
- `fun addSpacer(size: Float): BrassPanel`

### BrassPanel.Layout

```kotlin
enum class Layout
```

Values: `COLUMN`, `FREE`

Called on `BrassPanel` itself:

- `fun hug(title: String? = null, pad: Float = BrassSpacing.PAD, gap: Float = BrassSpacing.GAP, filled: Boolean = true, layout: Layout = Layout.COLUMN): BrassPanel`

## BrassPlotHover

```kotlin
object BrassPlotHover
```

Which slice of a plot the cursor is over.
Shared by `BrassChart` and `BrassBarChart` because the fiddly part is identical and easy to get
subtly wrong in two places: a plot of `n` values divides its width into `n` buckets, and the index
is `floor(fraction * n)` - **not** `round`, which makes the first and last buckets half-width and
leaves the last value unreachable at the right edge.
The cursor is also gated on `BrassCull.visible`, for the reason every hover test in this toolkit is:
Elementa dispatches from geometry alone, so a chart underneath an open popup still passes a plain
bounds check and lights up *through* whatever is covering it.

- `const val NONE = -1`
- `fun indexAt(component: UIComponent, mx: Float, my: Float, left: Float, width: Float, count: Int): Int`
- `fun sliceBounds(left: Float, width: Float, count: Int, index: Int): FloatArray`

## BrassPopup

```kotlin
class BrassPopup(title: String, onClose: () -> Unit = {}, val modal: Boolean = false, showHeader: Boolean = !modal, showCloseButton: Boolean = !modal, resizable: Boolean = !modal, collapsible: Boolean = !modal, val dismissOnEscape: Boolean = true, scrollingBody: Boolean = true) : BrassFrameBase(titleBarH = if (showHeader) 20 else 0, minW = MIN_W, minH = MIN_H, resizable = resizable, collapsible = collapsible, contentPad = PAD), BrassDismissable
```

A floating, **draggable** sub-window with a title bar and a scrolling form body. Shown above the
screen via `show`; `dismiss` closes it and fires `onClose`.
**What lives where**
The frame itself - drag, collapse, maximize, resize, the open/close animation - is
`BrassFrameBase`. The form is `BrassForm`, and the `add*` builders here simply forward to it, so a
form can equally be built outside a popup. What is left here is what is genuinely a *popup*: the
modal scrim, the z-order rules, and the show/dismiss lifecycle.
**Modal mode**
Pass `modal = true` (or use `showModal`) for a dialog: a dark scrim covers the whole screen, the
popup is centred on it, and clicks cannot reach anything behind. **A modal's chrome defaults off** -
no header, no close button, no resize, no collapse - because a dialog is answered by its own
buttons, not dismissed by furniture around the edge. Every one of those is an independent flag, so
a modal that does want a title bar and a close button just asks for them.
`dismissOnEscape` stays on by default in both modes; turn it off for a dialog that must be answered.

- `fun addField(label: String, control: UIComponent): BrassPopup`
- `fun addRow(label: String, controlHeight: Int, vararg controls: UIComponent): BrassPopup`
- `fun addTags(label: String, vararg tags: BrassTag): BrassPopup`
- `fun addTextField(label: String, initial: String, placeholder: String = "", onChange: (String) -> Unit = {}): BrassPopup`
- `fun addDropdown(label: String, options: List<Pair<String, String>>, initial: String, onSelect: (String) -> Unit = {}): BrassPopup`
- `fun addToggleRow(label: String, initial: Boolean, onChange: (Boolean) -> Unit = {}): BrassPopup`
- `fun addSlider(label: String, min: Float, max: Float, initial: Float, step: Float = 0f, format: (Float) -> String = { String.format("%.2f", it) }, onChange: (Float) -> Unit = {}): BrassPopup`
- `fun addButtons(vararg buttons: BrassButton): BrassPopup`
- `fun text(label: String): String?`
- `fun flag(label: String): Boolean?`
- `fun number(label: String): Float?`
- `fun choice(label: String): String?`
- `fun values(): Map<String, Any>`
- `fun setValues(values: Map<String, Any?>): BrassPopup`
- `fun show(screenRoot: UIComponent, x: Float, y: Float, w: Float, h: Float): BrassPopup`<br>Float the popup above `screenRoot` at (`x`,`y`) with size `w`x`h`, clamped to fit the screen: the size is capped to the available area first, then the position is pulled back inside, so a popup can never open partly (or wholly) off-screen at small GUI scales.
- `fun showModal(screenRoot: UIComponent, w: Float, h: Float): BrassPopup`

## BrassProgressBar

```kotlin
class BrassProgressBar(var label: String = "", showPercent: Boolean = true) : BrassWidget(BrassAccent.DEFAULT)
```

A **determinate** progress bar: a recessed track with a brass fill, an optional caption on the left
and a percentage on the right.
Distinct from `BrassLoading`, which is the *indeterminate* animation for "something is happening, no
idea how long". Use this one whenever real progress is known - a download, a world transfer, a
shard migration - since a bar that reflects actual progress is far more informative than a sweep.
`progress` is clamped to 0..1 and eased toward, so setting it in jumps still animates smoothly
rather than snapping.

- `var progress: Float`
- `var failed: Boolean`
- `fun bind(state: BrassState<Float>): BrassProgressBar`<br>Follow `state`: the bar's `progress` tracks it for as long as both live, so the work reporting progress never has to hold a reference to the widget showing it. Returns this bar, so it can be bound and parented in one expression.

## BrassStat

```kotlin
class BrassStat(var caption: String, var value: String, var note: String? = null) : BrassWidget(BrassAccent.DEFAULT)
```

- `var valueColor: () -> Color`
- `fun tag(text: String?, style: BrassTagStyle = BrassTagStyle.NEUTRAL): BrassStat`
- `fun bind(state: BrassState<String>): BrassStat`

Called on `BrassStat` itself:

- `const val HEIGHT = 56f`

## BrassTable

```kotlin
class BrassTable<T>(columns: List<Column<T>>, rows: List<T> = emptyList(), rowHeight: Float = 16f, onSelect: ((T, Int) -> Unit)? = null) : BrassVirtualList<T>(rowHeight, onSelect)
```

A scrollable, selectable table of `T` - player lists, log views, file browsers, anything row-shaped.
```kotlin
val table = BrassTable(listOf(
    BrassTable.Column("Player", 2f) { it.name },
    BrassTable.Column("Ping", 1f) { "${it.ping} ms" },
), players) { player, _ -> open(player) }
```
**What is left here**
Columns, the header, and sorting. Everything else - the viewport, the scroll offset, the scrollbar
and its drag, hover, selection, keyboard navigation - belongs to `BrassVirtualList` and is shared
with `BrassTreeView`. A table is a virtual list whose rows happen to be cells.
It creates **no component per row**: rows are painted directly and only the ones inside the
viewport are touched, so a hundred thousand rows cost what twenty do and `setRows` is O(1).

- `var sortColumn: Int`
- `var sortDescending: Boolean`
- `fun sortBy(index: Int)`
- `fun setRows(next: List<T>)`

### BrassTable.Column

```kotlin
class Column<T>(val title: String, val weight: Float = 1f, val sortBy: ((T) -> Comparable<*>)? = null, val cell: (T) -> String)
```

## BrassToast

```kotlin
class BrassToast private constructor(message: String, type: Type, sticky: Boolean) : BrassWidget(type.accent), BrassLayers.Layer
```

A notification toast - a keycap chip that **slides in** from the right edge, holds, then slides back
out. The accent and glyph come from the `Type`. Fire one with `show`.
**The stack**
Toasts are not positioned once and left. The live toasts for a screen are held in a list, and each
one eases toward the slot its **current index** implies, every frame. That single decision is what
fixes the two things a fire-and-forget toast gets wrong: a new toast can no longer be handed the slot
of one that is still visibly sliding away (it is only removed from the list when it is genuinely
gone), and when a toast at the bottom does leave, everything above it slides down to fill the gap
instead of leaving a hole in the column.
**Sticky toasts**
A toast normally expires after `LIFE`. Pass `sticky = true` for one that stays until something closes
it - the close button, or `close` from code. That is the case for progress: a download toast should
live exactly as long as the download, not for two and a half seconds.

- `var progress: Float?`
- `fun close()`
- `fun dismiss()`

### BrassToast.Type

```kotlin
enum class Type(val accent: BrassAccent, val icon: BrassIcons.Icon)
```

Values: `SUCCESS`, `INFO`, `WARN`, `ERROR`

Called on `BrassToast` itself:

- `const val LIFE = 2600L`
- `const val SLIDE_MS = 240L`
- `const val SETTLE_SPEED = 14f`
- `fun maxVisible(rootH: Float): Int`
- `fun show(screenRoot: UIComponent, message: String, type: Type = Type.INFO, sticky: Boolean = false): BrassToast`
- `fun clear(screenRoot: UIComponent)`

## BrassTooltip

```kotlin
object BrassTooltip
```

Hover tooltips, drawn as a card above everything else.
Attach one to any component:
```kotlin
BrassTooltip.attach(button, "Start the server")
BrassTooltip.attach(icon, "Danger", "This cannot be undone", accent = BrassAccent.DANGER)
```
**Behaviour**
- **Delayed**, so sweeping the cursor across a toolbar does not flash a tooltip per button.
- **Fades in**, and once one tooltip is up, moving to another shows it immediately - the usual
  "tooltip mode" every desktop UI has, so a row of controls can be read by sweeping across it.
- **Clamped to the screen**: it prefers to sit below-right of the cursor and flips above or left
  when there is not room, so it can never be pushed off the edge.
- **Follows the cursor** horizontally by default; pin it to the component with `follow = false`.
**Drawing**
A tooltip is not a component in the tree - it is painted by the screen after everything else, from
a single shared instance. Putting it in the tree would mean fighting z-order with popups and the
dev overlay, and a floating component that reparents itself is exactly what caused the earlier
"menu chases the cursor" bug.

- `val title: () -> String, val body: () -> String?, val accent: BrassAccent, val follow: Boolean, val delayMs: Long?, val lines: () -> List<Pair<String, Color>>`
- `var delayMs = 90L`
- `var warmMs = 700L`
- `var fadeSpeed = 30f`
- `var maxTextWidth = 260f`<br>Maximum card width in pixels (including padding) before a tooltip line wraps at the nearest word. Applied to the title/body and rich-line cards; also clamped to the screen so a tooltip never spills off the edge on a small window. Custom-painted tooltips size themselves and are unaffected.
- `fun attach(component: UIComponent, title: String, body: String? = null, accent: BrassAccent = BrassAccent.DEFAULT, follow: Boolean = true, delayMs: Long? = null): () -> Unit`
- `fun attachLazy(component: UIComponent, title: () -> String, body: () -> String? = { null }, accent: BrassAccent = BrassAccent.DEFAULT, follow: Boolean = true, delayMs: Long? = null): () -> Unit`<br>As `attach`, but the text is resolved each time the tooltip is shown. Use this whenever the label depends on state that is not known when the widget is built - an item's display name once the platform is bound, a live value, a changing selection. The alternative, re-attaching on hover, corrupts Elementa's listener list while it is iterating it.
- `fun attachRich(component: UIComponent, lines: () -> List<Pair<String, Color>>, accent: BrassAccent = BrassAccent.DEFAULT, follow: Boolean = true, delayMs: Long? = null): () -> Unit`
- `fun attachCustom(component: UIComponent, custom: Custom, accent: BrassAccent = BrassAccent.DEFAULT, follow: Boolean = true, delayMs: Long? = null): () -> Unit`
- `fun detach(component: UIComponent)`
- `var gate: ((UIComponent) -> Boolean)?`
- `var lastBounds: FloatArray?`
- `fun cursor(x: Float, y: Float)`
- `fun draw(m: UMatrixStack, root: UIComponent, screenW: Float, screenH: Float)`
- `fun placeCard(w: Float, h: Float, mouseX: Float, mouseY: Float, screenW: Float, screenH: Float, avoid: FloatArray? = null): FloatArray`

### BrassTooltip.Custom

```kotlin
class Custom(val size: () -> FloatArray, val draw: (UMatrixStack, Float, Float, Float) -> Unit)
```

## BrassTreeView

```kotlin
class BrassTreeView<T>(roots: List<T> = emptyList(), childrenOf: (T) -> List<T>, label: (T) -> String, tag: ((T) -> Pair<String, BrassTagStyle>?)? = null, icon: ((T) -> BrassIcons.Icon?)? = null, rowHeight: Float = BrassFont.LINE + 6f, onSelect: ((T, Int) -> Unit)? = null) : BrassVirtualList<BrassTreeView.Node<T>>(rowHeight, wrap(onSelect))
```

A tree of `T` - a file browser, a config hierarchy, a nested data structure.
```kotlin
val tree = BrassTreeView<File>(
    roots = listOf(project),
    childrenOf = { it.listFiles()?.toList() ?: emptyList() },
    label = { it.name },
)
```
**Flattened, not nested**
A tree drawn as nested components costs one component per node whether or not it is on screen, and
a large tree makes that immediately obvious. This flattens the expanded nodes into a list of
`(item, depth)` rows and hands them to `BrassVirtualList`, which paints only the visible ones - so
expanding a folder of ten thousand files is a `flatten` call, not ten thousand allocations.
The flatten is recomputed when the expansion state changes or `setRoots` is called, not per frame:
`childrenOf` may be expensive (a directory listing, a network call) and must not run sixty times a
second. Call `refresh` when the underlying data changes.
Indent guides and the expand glyph come from `BrassTreeGuides`, shared with the dev inspector's own
tree so the two look identical rather than nearly so.
**Unfolding**
Expanding and collapsing animate, the way the dev inspector's tree does: new rows fade and rise into
place staggered down the branch, and a collapsing branch fades out *before* the rows are removed.
The two need opposite handling for the same reason they do in the inspector. An expand can rebuild
immediately - the new rows animate themselves in from nothing. A collapse cannot, because rebuilding
is precisely what destroys the rows that need to be seen leaving; so `toggle` defers the rebuild
until the fade has landed.
Where the inspector gets both for free - its rows are components, so `BrassWidget`'s
own entrance cascade drives them - these rows are *painted*, so the same two effects are tracked here
per row against the clock and applied as an alpha and a vertical offset in `paintRow`.

- `var onToggle: ((T, Boolean) -> Unit)?`
- `fun setRoots(next: List<T>)`
- `fun refresh()`
- `fun isExpanded(item: T): Boolean`
- `fun toggle(item: T)`
- `fun expandTo(depth: Int)`

### BrassTreeView.Node

```kotlin
data class Node<T>(val item: T, val depth: Int, val hasChildren: Boolean)
```

## BrassWindow

```kotlin
class BrassWindow(title: String, subtitle: String? = null, onClose: () -> Unit = {}, titleBarH: Int = 20, controls: Boolean = true, minW: Float = 260f, minH: Float = 160f) : BrassFrameBase(titleBarH, minW, minH)
```

The window chrome: a flat panel (fill + inner border + near-black outer ring) with a **title bar** -
title, subtitle, and three **working** square control keys on the right (minimise rolls the window
up to its title bar, maximise toggles full size, close fires `onClose`). Fill `content` with the
body; the keys and chrome manage themselves.
Drag, collapse, maximise, resize and the open/close animation all come from `BrassFrameBase` - see
there for why they are no longer implemented here.
