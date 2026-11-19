# Layout API

Pages, sidebar, nav stack, boxes, flows, forms and scroll views. Generated from the brassui 2.17.1 sources: every public class, constructor, property and function, with its doc comment. Guides that explain how to use these are linked from [[API-Reference]].

Packages: `net.swzo.brass.ui.kit.layout`

Contents: [BrassBounds](#brassbounds) · [BrassBreakpoint](#brassbreakpoint) · [BrassCull](#brasscull) · [BrassDivider](#brassdivider) · [BrassFlow](#brassflow) · [BrassForm](#brassform) · [BrassGrid](#brassgrid) · [BrassHBox](#brasshbox) · [BrassLayout](#brasslayout) · [BrassMasterDetail](#brassmasterdetail) · [BrassNavStack](#brassnavstack) · [BrassPageWindow](#brasspagewindow) · [BrassPages](#brasspages) · [BrassPagination](#brasspagination) · [BrassRect](#brassrect) · [BrassResize](#brassresize) · [BrassRowLayout](#brassrowlayout) · [BrassScrollArea](#brassscrollarea) · [BrassScrollMemory](#brassscrollmemory) · [BrassScrollbar](#brassscrollbar) · [BrassScrollbarModel](#brassscrollbarmodel) · [BrassSectionHeader](#brasssectionheader) · [BrassSidebar](#brasssidebar) · [BrassSpacing](#brassspacing) · [BrassSplitPane](#brasssplitpane) · [BrassTreeGuides](#brasstreeguides) · [BrassVBox](#brassvbox) · [BrassVirtualList](#brassvirtuallist)

## BrassBounds

```kotlin
object BrassBounds
```

Frame geometry that survives the game window being resized.
A window dragged to a size and then written back as pixel constraints keeps those pixels forever.
Shrink the Minecraft window afterwards and the frame is suddenly wider than the screen, with its
title bar - and therefore its controls - off the edge and unreachable.
`applyFractional` instead records the frame's position and size as **fractions of its parent** and
installs constraints that re-derive pixels every time they are evaluated. Resizing the game window
then rescales the frame proportionally, and because the clamps live *inside* the constraints they
are re-applied continuously rather than only at the moment of the drag:
- never smaller than `minW`/`minH`, so a frame cannot be squeezed into an unusable sliver;
- never wider or taller than the parent, less a margin;
- never positioned so far right or down that it leaves the parent.

- `const val EDGE = BrassMetrics.FRAME_EDGE`
- `fun applyFractional(target: UIComponent, left: Float, top: Float, right: Float, bottom: Float, minW: Float, minH: Float)`
- `fun apply(target: UIComponent, fx: Float, fy: Float, fw: Float, fh: Float, minW: Float, minH: Float)`

## BrassBreakpoint

```kotlin
object BrassBreakpoint
```

Size bands, for a layout that has to work at every GUI scale.
**Why this exists**
Both showcase screens clamp by hand - `(parent.getWidth() * 0.26f).coerceIn(110f, 170f)` - and both
arrived at different numbers for the same rail. A Minecraft GUI is resized by the *GUI scale*
setting as well as the window, so the range a layout must survive is wider than a desktop app's,
and "how wide is wide" was decided independently in every file.

- `const val COMPACT = 400f`
- `const val MEDIUM = 640f`
- `const val WIDE = 900f`
- `fun bandOf(width: Float): Band`
- `fun bandOf(c: UIComponent): Band`
- `fun <T> pick(c: UIComponent, compact: T, medium: T, wide: T): T`
- `fun proportional(fraction: Float, min: Float, max: Float): WidthConstraint`
- `fun columns(width: Float, minItem: Float, gap: Float = BrassSpacing.GAP): Int`
- `fun columnWidth(width: Float, count: Int, gap: Float = BrassSpacing.GAP): Float`<br>The width one column gets when `count` of them share `width` with `gap` between - the companion to `columns`, so a caller can size the cells it decided to lay out. Never negative.

### BrassBreakpoint.Band

```kotlin
enum class Band
```

Values: `COMPACT`, `MEDIUM`, `WIDE`

## BrassCull

```kotlin
object BrassCull
```

Visibility culling for content a component paints **itself**.
**What Elementa already does - and why the widget-level cull was removed**
`UIComponent.draw` tests every child with `Window.isAreaVisible(...)` and skips its `draw`
entirely unless it passes. That test covers both the screen bounds *and* the active
`ScissorEffect`, which is exactly what a `ScrollComponent` installs while drawing its contents.
Off-screen and scrolled-away **components** are therefore already culled by the framework, one
level higher than any check inside a widget could sit.
An earlier version of this file added a per-widget check in `BrassWidget.draw`. It was redundant:
a culled widget's `draw` is never called, so the check never ran for anything it was meant to
catch - which is precisely why the dev overlay reported a 0% cull rate. That reading was correct
and the code was wrong.
**What is still worth culling**
Elementa can only cull whole components. A component that paints *many pieces itself* - the lines
of a `BrassMarkdown` document, the rows of a `BrassTable` - is a single child as far as the
framework is concerned, so it gets drawn in full whenever any part of it is on screen. Those
loops are where this class earns its keep: fetch `clipOf` once per frame, then test each piece
with `rectVisible`.

- `var enabled: Boolean`
- `fun clipOf(c: UIComponent): BrassRect`
- `fun clipInto(c: UIComponent, out: BrassRect): BrassRect`
- `fun rectVisible(clip: BrassRect, left: Float, top: Float, right: Float, bottom: Float): Boolean`
- `fun visible(c: UIComponent, bleed: Float = 0f): Boolean`

## BrassDivider

```kotlin
class BrassDivider : UIComponent()
```

A separator rule in the toolkit's grammar: a 1-px recessed groove with a 1-px highlight beside it -
the same two-tone bevel the sliders and scrollbar use - running at full strength from end to end so
it reads as an etched seam in the panel.
Deliberately **unaccented**. An earlier version tinted its head with `Colors.UI_ACCENT` to echo the
window title's tell, which was a mistake twice over: the "brass" accent is `0x1FBF63`, i.e. green,
so it read as a stray green blob, and a divider is structural furniture - it should recede, not
carry a highlight competing with the widgets on either side of it.
**Placing one without hardcoding coordinates**
The point of `between` and `under` is that a divider is defined by *what it separates*, never by a
literal x. Both derive every constraint from the neighbouring components, so the rule follows them
when the window resizes, when a rail's clamped width changes, or when wrapped text above it grows a
line. Reuse in another screen is one call:
```kotlin
BrassDivider.between(window.content, nav, mainScroll)               // centred in the gap, rail-height
BrassDivider.between(window.content, nav, main, span = window.content, inset = 0f)  // full-height seam
BrassDivider.under(panel, heading)                                  // horizontal, across the panel
```
Constructing one directly is fine too - `Axis` is inferred from whichever dimension is thinner, so a
tall narrow box paints a vertical rule and a wide flat one paints a horizontal rule.

- `var axis: Axis?`

### BrassDivider.Axis

```kotlin
enum class Axis
```

Values: `VERTICAL`, `HORIZONTAL`

Called on `BrassDivider` itself:

- `const val THICKNESS = 2f`
- `fun between(parent: UIComponent, left: UIComponent, right: UIComponent, span: UIComponent = left, inset: Float = 4f): BrassDivider`
- `fun under(parent: UIComponent, above: UIComponent, gap: Float = 8f): BrassDivider`

## BrassFlow

```kotlin
class BrassFlow(gapX: Float = 6f, gapY: Float = 6f, itemHeight: Float = 20f, stretch: Boolean = false) : UIContainer()
```

A flexbox-style wrapping row (CSS `flex-wrap: wrap`). Children are laid out left to right at their
natural width and pushed onto a new line whenever the next one would not fit, so a row of controls
reflows instead of running off the edge of its card.
Positions are recomputed every frame from the container's *current* width, which is what makes this
work with percentage/derived widths and with the window being resized or maximised.
The layout reserves the keycap bleed (`BrassWidget.BLEED_X` / `BrassWidget.BLEED_TOP` /
`BrassWidget.BLEED_BOTTOM`) around every item, so a widget's outer ring, bottom lip and hover lift all
stay inside the container and never get clipped by a card's padding.
Add children with `add` (which records the width each one wants), then size the container with
`basicHeightConstraint { flow.contentHeight() }` so it grows to fit however many lines the reflow
needs.

- `var lines: Int`
- `fun add(component: UIComponent, width: Float): BrassFlow`
- `fun contentHeight(): Float`

## BrassForm

```kotlin
class BrassForm(rowGap: Float = BrassWidget.BLEED_BOTTOM + 6f) : UIContainer()
```

A scrolling stack of labelled rows, built with a small chaining API and readable back by caption.
**Why this is not part of `BrassPopup`**
It used to be. Along with the frame chrome, the drag, the collapse, the maximize, the resize, the
modal scrim and the z-order, which is how that one class reached 667 lines and fourteen
responsibilities - and why it imported the entire `input` and `text` packages from `surface`,
inverting the layering.
The practical cost was that a form could only exist *inside a popup*. A settings panel in a window,
a form in a tab, a wizard step - none of them could use any of this, which is exactly why the
showcase screens hand-build their panels row by row instead.
```kotlin
val form = BrassForm()
    .addTextField("Address", "localhost")
    .addSlider("Volume", 0f, 1f, 0.8f)
    .addToggleRow("Autostart", false)
// ...later
val settings = form.values()
form.setValues(saved)
```

- `val body: ScrollComponent get()`
- `fun add(component: UIComponent): BrassForm`
- `fun addField(label: String, control: UIComponent): BrassForm`
- `fun addRow(label: String, controlHeight: Int, vararg controls: UIComponent): BrassForm`
- `fun addTags(label: String, vararg tags: BrassTag): BrassForm`
- `fun addTextField(label: String, initial: String, placeholder: String = "", onChange: (String) -> Unit = {}): BrassForm`
- `fun addDropdown(label: String, options: List<Pair<String, String>>, initial: String, onSelect: (String) -> Unit = {}): BrassForm`
- `fun addToggleRow(label: String, initial: Boolean, onChange: (Boolean) -> Unit = {}): BrassForm`
- `fun addSlider(label: String, min: Float, max: Float, initial: Float, step: Float = 0f, format: (Float) -> String = { String.format("%.2f", it) }, onChange: (Float) -> Unit = {}): BrassForm`
- `fun addButtons(vararg buttons: BrassButton): BrassForm`
- `inline fun <reified T : UIComponent> control(label: String): T?`
- `fun text(label: String): String?`
- `fun flag(label: String): Boolean?`
- `fun number(label: String): Float?`
- `fun choice(label: String): String?`
- `fun values(): Map<String, Any>`
- `fun setValues(values: Map<String, Any?>)`

## BrassGrid

```kotlin
class BrassGrid(weights: List<Float> = listOf(1f, 1f), rowHeight: Float = 20f, gapX: Float = 6f, gapY: Float = 6f, bleed: Boolean = true) : UIContainer()
```

A **weighted grid**: children flow left to right into columns whose widths are shares of the
container, wrapping to a new row every `columns` cells.
**Why this exists**
`BrassVBox`, `BrassHBox` and `BrassFlow` cover stacks and wrapping rows. Anything genuinely
two-dimensional fell back to hand-written `basicXConstraint`/`basicYConstraint` chains - which is
precisely the brittleness `BrassVBox`'s own documentation argues against, since every cell names
its neighbours and inserting one silently breaks the rest. Both showcase screens are full of them,
and `component/Row` is a hardcoded 50/50 split with a comment explaining why `alignOpposite` did
not work.
The weight model is `Column`'s, so a grid and a table
describe their columns the same way.
```kotlin
BrassGrid(weights = listOf(2f, 1f, 1f), rowHeight = 20f)
    .add(nameField, portField, saveButton)
    .add(pathField, sizeField, browseButton)
```

- `val columns: Int get()`
- `val rows: Int get()`
- `fun add(vararg children: UIComponent): BrassGrid`
- `fun skip(count: Int = 1): BrassGrid`
- `fun contentHeight(): Float`

## BrassHBox

```kotlin
class BrassHBox(gap: Float = 6f, bleed: Boolean = true) : UIContainer()
```

A **horizontal row**: children are appended left to right with an even `gap`, and the box sizes
itself to what it holds. The counterpart to `BrassVBox`; see there for why the anchor chains this
replaces are worth replacing.
```
BrassHBox(gap = 6f).add(
    BrassButton("Cancel"),
    BrassButton("Save", BrassAccent.BRASS),
) childOf footer
```
**When to use `BrassFlow` instead**
A row lays its children out on **one line** and lets them run past the edge if there is not enough
space. `BrassFlow` wraps onto further lines and can stretch its items to fill the width. Reach for
this when the row is short and known - a pair of footer buttons, a label beside a field - and for
`BrassFlow` when the content is open-ended, like a tag list or a toolbar that has to survive being
resized.

- `fun add(vararg children: UIComponent): BrassHBox`
- `fun spring(): BrassHBox`
- `fun addSpacer(size: Float): BrassHBox`

## BrassLayout

```kotlin
object BrassLayout
```

Layout constraints for building reactive, web-like UIs on Elementa.
These exist because Elementa's `ChildBasedSizeConstraint` **sums** its children's sizes, which is
only correct for a stack of siblings flowing one after another. The moment children are placed at
explicit offsets (`basicYConstraint`, a wrapping `BrassFlow`, anything absolutely positioned) the sum
no longer describes the area they occupy, and a container measured that way comes out the wrong
size - most visibly as a scroll view that stops a few pixels short of its own content.
`contentHeight` / `contentWidth` measure the real extent instead: the far edge of the furthest
child, relative to the container's own origin. They also add the keycap **bleed**, because a
`BrassWidget` paints outside its box (outer ring, bottom lip, hover lift) and that ink is part of the
content as far as clipping and scrolling are concerned.
**Qualify `getWidth()` and `getHeight()` inside a `constrain` block**
This one is silent, and it is a stack overflow rather than a wrong number:
```kotlin
child.constrain {
    width = basicWidthConstraint { getWidth() - PAD }   // WRONG - recurses forever
    width = basicWidthConstraint { this@MyWidget.getWidth() - PAD }   // right
}
```
`constrain`'s receiver is `UIConstraints`, which has its own no-arg `getWidth()` and `getHeight()`.
Those are *nearer in scope* than the enclosing widget's, so an unqualified call resolves to **the
child's own constraint** - which is the very constraint being defined. Elementa evaluates it,
re-enters it, and the stack dies with `Cyclic constraint structure detected!`.
`getLeft()` and `getTop()` happen to be safe (`UIConstraints` has no such methods), which makes the
bug worse: a block of four constraints written the same way has two that work and two that do not.
Qualify all four.
**Do not size a child as a percentage of the same axis you are measuring.** `contentHeight` asks**
its children how tall they are; a child whose height is `100.percent()` asks its parent the same
question straight back, and Elementa will recurse until the stack overflows. Give such children a
pixel or content-derived size, or measure the other axis. The same applies to `contentWidth` and
percentage widths - which is why the popup and showcase measure height this way but set width
explicitly.

- `fun spanningChildrenHeight(extra: Float = BrassWidget.BLEED_BOTTOM): HeightConstraint`
- `fun spanningChildrenWidth(extra: Float = BrassWidget.BLEED_X): WidthConstraint`
- `fun contentHeight(extra: Float = BrassWidget.BLEED_BOTTOM): HeightConstraint`
- `fun contentWidth(extra: Float = BrassWidget.BLEED_X): WidthConstraint`
- `fun below(sibling: UIComponent, gap: Float = 6f): YConstraint`
- `fun tallestChildHeight(extra: Float = BrassWidget.BLEED_BOTTOM): HeightConstraint`
- `fun fillWidthMinus(reserve: Float): WidthConstraint`<br>A width that fills the parent minus `reserve` on the right - the gutter a scrollbar sits in, or room kept for a pinned control. Never negative. This is the `100.percent() - (BrassScrollbar.WIDTH + 3f).pixels()` every scrolling list wrote by hand; `BrassScrollArea` uses it so a list never has to name the number.
- `fun fillAbove(floor: UIComponent, gap: Float = 8f): HeightConstraint`<br>A height that fills from the component's own top down to `floor`'s top, less `gap` - so a region grows and shrinks with the space actually available above a pinned footer instead of running underneath it. Never returns a negative height. This is the reactive counterpart to bottom-pinning a footer: pin the footer, then give the region above it this height, and the two can never overlap at any window size.

## BrassMasterDetail

```kotlin
class BrassMasterDetail(var detailWidth: () -> Float = { 210f }, var minMaster: Float = 150f) : UIContainer()
```

A list beside its details that adapts like a phone app: **side by side** while there is room, and when
the `master` would get narrower than `minMaster`, **one column** - the master takes the whole width and
`open` pushes the `detail` in over it as a sub-panel (sliding from the right over the dimmed master, a
back key labelled `backLabel` on top). The back key, Escape and `close` slide it away again.

Put the list (or tree, or board) in `master` and the details in `detail`; both are filled edge to edge,
and `detail` sits below the back bar when pushed. Call `open` when the *player* picks something - a
selection restored in code should just update the detail, not push it.

```
val md = BrassMasterDetail().constrain { ... } childOf body
list.constrain { width = 100.percent(); height = 100.percent() } childOf md.master
card.constrain { width = 100.percent(); height = 100.percent() } childOf md.detail
row.onClick { card.show(it); md.open() }
md.backLabel = { "Members" }
```

- `var backLabel: () -> String`<br>What the back key says in one column ("Back", or the master's name).
- `var onClose: (() -> Unit)?`<br>The pushed detail was closed (back key, Escape or `close`).
- `val stacked: Boolean get()`<br>One column: the master alone, the detail pushed over it on `open`.

## BrassNavStack

```kotlin
class BrassNavStack : UIContainer()
```

Drill-down navigation: a stack of levels where going deeper slides the new level in from the right
while the one under it drifts left and dims, and going back reverses it. The levels under the top
are **kept, not rebuilt** - their tab, scroll position, typed text and focus are exactly as the
player left them when they come back.

The new level's widgets play their entrance cascade while it slides in (the stack publishes
`BrassEntrance.Phase.OPENING` around it, as a window does while it pops open), so its rows arrive
one after another rather than as one slab. A level coming back on `pop` does not cascade: it was
already on screen and nothing about it is new.

```kotlin
val nav = BrassNavStack().constrain { … } childOf host
nav.push(listLevel, animate = false)  // the root
nav.push(detailLevel)                 // slides in
nav.pop()                             // slides back to listLevel, untouched
```
Each level is any component; the stack sizes it to fill itself. It moves like a page switch
(`BrassMotion`: the same spring, travel, drift and fades), drawn through the matrix on whole pixels (no
relayout per frame), so hit-testing uses the resting bounds while a transition runs.

- `val depth: Int get()`<br>How many levels deep (1 = the root alone).
- `val current: UIComponent? get()`<br>The level on top, as given to `push`.
- `val stack: List<UIComponent> get()`<br>The levels, root first, as given to `push`.
- `val animating: Boolean get()`<br>Whether a transition is running (dev checks wait for it).
- `fun push(content: UIComponent, animate: Boolean = true)`
- `fun pop(animate: Boolean = true): Boolean`
- `fun popTo(content: UIComponent, animate: Boolean = true): Boolean`
- `fun popInto(content: UIComponent, animate: Boolean = true)`
- `fun replaceTop(content: UIComponent)`<br>Swaps the top level for `content` in place (no motion): the same place, rebuilt.
- `fun clear()`<br>Drops every level.

## BrassPageWindow

```kotlin
object BrassPageWindow
```

Which page numbers a pager shows: `1 … 7 8 [9] 10 11 … 40`.
**Why this is separate from the widget**
It is the only part of pagination with any logic in it, and it is entirely arithmetic - so it can
be tested directly, which the drawing cannot. It is also the part that is easy to get *nearly*
right: the window has to stay a constant width as the current page moves (otherwise the buttons
shuffle under the cursor), it must not show an ellipsis standing in for a single hidden page (an
ellipsis that hides one number is wider than the number), and it must clamp at both ends rather
than running off.

- `const val GAP = -1`
- `fun pages(current: Int, total: Int, around: Int = 1): List<Int>`<br>Page numbers to show for `current` of `total`, with `around` pages either side of the current one, plus the first and last. Pages are 1-based; `GAP` marks an elision. The result is a constant length whenever the total is large enough to need eliding, so the buttons keep their positions as the user pages through instead of sliding sideways - which is the difference between a pager you can click twice in a row and one you have to re-aim at. An ellipsis never stands in for a single page: hiding one number takes more room than showing it, so near an end the run of numbers lengthens instead.
- `fun pageCount(items: Int, perPage: Int): Int`<br>Total pages needed for `items` at `perPage`, never below one.
- `fun range(page: Int, perPage: Int, items: Int): IntRange`

## BrassPages

```kotlin
class BrassPages(lazy: Boolean = true, pad: Float = 0f, slide: Slide = Slide.NONE) : UIContainer()
```

Pages of which one is shown, switched by `tabs` or a `navRail`. With `slide`, a switch the player makes
there moves the new page in from the side it sits on (the next tab from the right, a tab before from the
left; or from below and above for a rail) while the old one drifts the other way and fades. A switch made
in code (`select`, `selection`, a screen rebuilt with fresh data) lands at once: motion is for what the
player did, never for state changing under them. Drawn through the matrix (whole pixels, so pixel art
stays crisp), so hit-testing uses the resting bounds while it runs.

- `val pages: List<Page> get()`
- `val selection: BrassState<Int>`
- `val current: Page? get()`
- `fun page(title: String, build: (Page) -> Unit): Page`
- `fun page(title: String, icon: BrassIcons.Icon?, build: (Page) -> Unit): Page`<br>A page with an `icon` beside its title on a `navRail`.
- `fun select(index: Int)`
- `fun select(title: String)`
- `fun pick(index: Int)`<br>Select `index` as the player's own switch, so it slides like a click on `tabs` would - for a tab strip built by hand (one that hides some pages, say).
- `fun tabs(equalWidths: Boolean = false): BrassTabSwitch`
- `fun navRail(pinnedBottom: Int = 0, pinnedTop: Int = 0): BrassNavRail`
- `val animating: Boolean get()`<br>Whether a switch is still sliding (dev checks wait for it).

### BrassPages.Slide

```kotlin
enum class Slide
```

How switching pages moves: not at all, sideways (tabs), or up and down (a nav rail).

Values: `NONE`, `HORIZONTAL`, `VERTICAL`

### BrassPages.Page

```kotlin
class Page internal constructor(val title: String, build: (Page) -> Unit, val icon: BrassIcons.Icon? = null) : UIContainer(), BrassInert
```

- `var active: Boolean`

## BrassPagination

```kotlin
class BrassPagination(total: Int = 1, current: Int = 1, var around: Int = 1, onPage: (Int) -> Unit = {}) : BrassWidget(BrassAccent.DEFAULT), BrassFocusable
```

Page numbers with prev and next - the companion to any list whose data lives on a server.
```kotlin
val pager = BrassPagination(total = 40) { page -> market.load(page) }
```
**Why a list widget is not enough**
`BrassVirtualList` makes a long list cheap to *draw*, but it still holds every row in memory. A
marketplace with forty thousand listings is not a scrolling problem, it is a fetching one - the
client should hold one page and ask for the next. This is the control that says which page, and
`BrassPageWindow.range` gives the slice for callers paging a local list instead.
**Painted, not built**
The buttons are drawn rather than being child components, for the reason `BrassChips` is: the set
changes every time the page does, so components would mean adding and removing children from the
tree in the middle of Elementa's own iteration over them. Painting also keeps the row a fixed
height whatever the page count.
**Animation**
The current-page marker **slides** to its new cell rather than jumping, trailing a short smear
behind it while it travels; each cell brightens under the cursor over a few frames rather than
switching, and flares once when clicked. All of it comes from the painting decision above: with no
child components there is no `BrassWidget` per cell to run the toolkit's
usual hover easing, so the row keeps its own `BrassEased` per cell plus a handful for the marker's
position and width, the press flare, and the window shift below.
The marker slides across a *changing* row, which is the case worth knowing about: the window of page
numbers shifts as you move through a long set, so the cell that was "5" a moment ago may now be "6".
The marker eases toward wherever the current page **currently** sits, so a shift reads as the
highlight travelling to its new home rather than as the row teleporting under a fixed marker.
That leaves the *numbers* themselves, which is the other half of the same problem. Paging forward
inside the middle run shifts the whole window by one, so every cell in it changes its digits at
once - with the marker sliding smoothly over a row that snapped, the effect was the marker moving
and the row flickering underneath. So a cell whose value changed **cross-slides**: the outgoing
number leaves toward the cell that now holds it and the incoming one arrives from the cell that
used to, both fading as they travel. Since `new`i` == old[i + 1]` for a forward shift, every cell
animates the same direction at the same time and the run reads as one strip of numbers sliding
under a stationary set of keycaps. Cells whose value did not change - page 1, the last page, the
arrows - do not move, which is what anchors the illusion.

- `var total: Int`
- `var page: Int`
- `var card: Boolean`

## BrassRect

```kotlin
data class BrassRect(var left: Float = 0f, var top: Float = 0f, var right: Float = 0f, var bottom: Float = 0f)
```

An axis-aligned rectangle.
Replaces the `FloatArray(4)` that `BrassCull`, `BrassTooltip` and
`BrassTable` passed around. Two problems with the array: it allocated
on every call - and `clipOf` is called per frame by anything that paints many pieces - and call
sites read `clip[0]` and `clip[2]`, which is unreadable and one transposition away from a bug that
only shows as "culling is slightly wrong near the edges".
A `data class` rather than a value class because it carries four fields; the allocation it saves is
the *repeated* one, via `mutate` on a reusable instance.

- `val width: Float get()`
- `val height: Float get()`
- `fun mutate(l: Float, t: Float, r: Float, b: Float): BrassRect`
- `fun overlaps(other: BrassRect): Boolean`
- `fun overlaps(l: Float, t: Float, r: Float, b: Float): Boolean`
- `fun contains(x: Float, y: Float): Boolean`
- `fun intersect(l: Float, t: Float, r: Float, b: Float): BrassRect`
- `fun expand(by: Float): BrassRect`

Called on `BrassRect` itself:

- `fun infinite()`

## BrassResize

```kotlin
class BrassResize private constructor(target: UIComponent, minW: Float, minH: Float, onResize: (() -> Unit)?)
```

Makes a frame resizable by dragging its edges and corners, as eight invisible grips laid over the
border band. Used by both `BrassWindow` and `BrassPopup` - the drag maths is fiddly enough that having two
copies of it would guarantee two different sets of bugs.
```kotlin
BrassResize.attach(this, minW = 220f, minH = 140f)
```
**Why absolute coordinates**
Elementa reports drag coordinates *relative to the component being dragged* - but a resize grip
moves as the frame resizes, so a naive `relativeX` delta feeds its own movement back in and the
frame accelerates away from the cursor. Every grip therefore converts straight back to absolute
(`grip.getLeft() + mx`) and works from the bounds captured at mouse-down, which is stable no matter
how far the grip has travelled since.
Drags are also gated on a press that landed on the grip itself, because Elementa broadcasts drag
events to the entire tree (the same gate `BrassSlider` and `BrassPopup` need).

- `val left: Boolean, val right: Boolean, val top: Boolean, val bottom: Boolean) : UIContainer() {`

Called on `BrassResize` itself:

- `const val BAND = 4f`
- `const val CORNER = 10f`
- `const val EDGE = BrassMetrics.FRAME_EDGE`
- `const val SNAP = 6f`
- `const val OUTREACH = 3f`
- `fun attach(target: UIComponent, minW: Float = 160f, minH: Float = 120f, onResize: (() -> Unit)? = null): BrassResize`

## BrassRowLayout

```kotlin
object BrassRowLayout
```

- `fun solve(width: Float, leadingW: Float, metaW: Float, tagW: Float, actionsW: Float, pad: Float = BrassSpacing.PAD, gap: Float = 6f, minTitle: Float = 24f): Solved`

### BrassRowLayout.Solved

```kotlin
data class Solved(val titleX: Float, val titleW: Float, val metaX: Float?, val tagX: Float?, val actionsX: Float)
```

## BrassScrollArea

```kotlin
open class BrassScrollArea(scrollbarGap: Float = 3f, alwaysShowBar: Boolean = false, gap: Float = 6f, bleed: Boolean = true,  reserveBar: Boolean = true) : UIContainer()
```

A scroll view with its scrollbar and content inset already wired up - the four-line dance every
scrolling list otherwise repeats by hand.
**Why this exists**
A scrolling list in the toolkit is always the same three moving parts, and always the same three
mistakes when they are assembled by hand:
```kotlin
val scroll = ScrollComponent(innerPadding = 0f).constrain {
    width = 100.percent() - (BrassScrollbar.WIDTH + 3f).pixels()   // reserve the bar's gutter
    height = 100.percent()
} childOf host
BrassScrollbar.attach(host, scroll)                                // or the bar sits on the content
val column = UIContainer().constrain {
    x = BrassWidget.BLEED_X.pixels()                               // or inner cards clip on the left
    width = 100.percent() - (BrassWidget.BLEED_X * 2).pixels()
    height = BrassLayout.contentHeight()                           // or the list stops short of its end
} childOf scroll
```
Forget the gutter and the bar overlays the last pixel of every row; forget the inset and a card
placed flush inside scrolls with its ring shaved off the left; measure the column with
`ChildBasedSizeConstraint` and the list refuses to scroll to its own bottom. This packages all of it:
add rows to `content` (or with `add`) and none of the three can be got wrong.
```kotlin
val list = BrassScrollArea().constrain { … } childOf host
list.add(rowA, rowB, rowC)          // vertical stack, or position in `content` by hand
```

- `val body: ScrollComponent`
- `val content: UIContainer`
- `fun add(vararg rows: UIComponent): BrassScrollArea`
- `fun clear()`

Called on `BrassScrollArea` itself:

- `fun list(): BrassScrollArea`

## BrassScrollMemory

```kotlin
object BrassScrollMemory
```

Where the scroll views under a component are scrolled to, so a subtree that has to be rebuilt (new
data with a different shape) comes back where the player was rather than at the top.

```kotlin
val at = BrassScrollMemory.capture(page)
page.clearChildren(); build(page)
BrassScrollMemory.restore(page, at)
```
Scroll views are matched by their order in the tree (the same build makes the same order). A
freshly built view has no content height until it is laid out, so `restore` keeps trying for a few
frames until the offset sticks.

- `fun capture(root: UIComponent): List<Float>`
- `fun restore(root: UIComponent, offsets: List<Float>)`

## BrassScrollbar

```kotlin
class BrassScrollbar : UIContainer()
```

A scrollbar in the toolkit's grammar: a thin recessed track with a flat grip that brightens toward
brass on hover or while dragged.
Elementa drives this - `ScrollComponent.setVerticalScrollBarComponent` positions and sizes the grip
to reflect the scroll offset, and hides it when everything already fits. All this type does is
paint; the geometry is Elementa's.
Build one with `attach`, which wires the track, the grip and the scroll view together.

- `var alwaysShow: Boolean`

Called on `BrassScrollbar` itself:

- `const val WIDTH = 3f`
- `fun attach(parent: UIComponent, scroll: ScrollComponent, width: Float = WIDTH, alwaysShow: Boolean = false): BrassScrollbar`<br>Attach a scrollbar to `scroll`, laid out inside `parent` along the scroll view's right edge, and return it. The bar hides itself whenever the content already fits, unless `alwaysShow`. Note the scroll view must leave room for it - reserve `WIDTH` plus a small gap in the scroll's own width, or the bar will sit on top of the content.

## BrassScrollbarModel

```kotlin
class BrassScrollbarModel(var viewport: Float = 0f, var content: Float = 0f, minGrip: Float = 12f)
```

The arithmetic behind a scrollbar: where the grip sits, how far it travels, and what an offset a
drag or a track click implies.
**Why this exists**
`BrassScrollbar` is a component driven by Elementa, which does the geometry. `BrassTable`
scrolls **itself** - that is what lets it skip off-screen rows - so it cannot use the component,
and it had grown its own `gripRect`, `scrollToGripTop`, drag tracking and page-on-track-click.
The table's comment acknowledged the duplication and concluded it "cannot reuse the component, but
it can and must reuse the drawing", and then reused only the grip's *paint*. But the paint was
never the fiddly part: the geometry is, and two copies of it is two sets of off-by-one bugs waiting
to diverge.
Deliberately pure - no components, no drawing, no state beyond what it is handed. That makes it the
one part of the scrolling machinery that is directly testable.

- `val overflow: Float get()`
- `val scrollable: Boolean get()`
- `fun clamp(offset: Float): Float`
- `fun gripHeight(): Float`<br>Height of the grip for the current ratio, never below `minGrip`.
- `fun gripTravel(): Float`
- `fun gripTop(offset: Float): Float`
- `fun offsetForGripTop(gripTop: Float): Float`
- `fun pageToward(offset: Float, trackY: Float): Float`
- `fun gripContains(offset: Float, trackY: Float): Boolean`
- `fun reveal(offset: Float, top: Float, height: Float): Float`

## BrassSectionHeader

```kotlin
class BrassSectionHeader(var title: String, var count: String? = null) : BrassWidget(BrassAccent.DEFAULT)
```

- `fun trailing(component: UIComponent, width: Float): BrassSectionHeader`

Called on `BrassSectionHeader` itself:

- `const val HEIGHT = 11f`
- `const val TRAILING_H = 18f`

## BrassSidebar

```kotlin
class BrassSidebar(pages: BrassPages? = null) : UIContainer()
```

A sidebar for a screen with many sections: **group captions** and **rows** that say what matters at a
glance - an icon, a name, a live count on the right (accent for "needs you", dark for "status"), an
optional progress hairline - with the selected row barred in the accent. The one level of navigation
for the screen: pair it with `BrassPages` (`slide = VERTICAL`) and clicking a row slides its page in.

- A row can start **hidden** and arrive with `reveal`: it grows into place with a glow in `revealColor`
  and keeps a NEW dot until it is visited (a chapter unlocked, a feature switched on).
- Narrower than `compactBelow`, it folds to icons; names and counts move to tooltips.
- `footer` pins one control under the rows (a primary action, a settings key).

```
val pages = BrassPages(slide = BrassPages.Slide.VERTICAL)
val bar = BrassSidebar(pages)
    .item("home", "Overview", BrassIcons.HOME, pages.page("Overview") { ... }, meta = { "${ready()}" })
    .header("Areas")
    .item("farm", "Farming", BrassIcons.LEAF, pages.page("Farming") { ... }, meta = { "3/6" }, accent = false, progress = { 0.5f })
```
Give it a width (104-140 reads well; 24 for icons only) and the region's full height.

- `var onSelect: ((Item) -> Unit)?`<br>Fired when a row is chosen (by click, `select` or a page change).
- `var revealColor: () -> Color`<br>The glow a revealed row arrives with.
- `var compactBelow = 60f`<br>Fold to icons below this width.
- `val items: List<Item> get()`
- `fun header(title: String): BrassSidebar`<br>A group caption (just a hairline when folded).
- `fun item(id: String, title: String, icon: BrassIcons.Icon, page: BrassPages.Page? = null, meta: (() -> String?)? = null, accent: Boolean = true, progress: (() -> Float?)? = null, hidden: Boolean = false, onClick: (() -> Unit)? = null): BrassSidebar`
- `fun item(id: String): Item?`
- `fun footer(component: UIComponent, height: Float): BrassSidebar`<br>Something pinned under the rows, `height` tall.
- `fun reveal(id: String, open: Boolean = true)`
- `fun select(id: String)`<br>Choose row `id` as the player would (its page slides in).
- `val selected: Item? get()`

### BrassSidebar.Item

```kotlin
inner class Item internal constructor(val id: String, val title: String, val icon: BrassIcons.Icon, internal val page: BrassPages.Page?, val meta: (() -> String?)?, val accent: Boolean, val progress: (() -> Float?)?, hidden: Boolean, internal val onClick: (() -> Unit)?)
```

One row. Everything after `icon` is read live every frame.

- `var revealed: Boolean`
- `var fresh: Boolean`<br>Shows a NEW dot until the row is next selected.
- `var detail: (() -> String?)?`<br>Tooltip body in the folded sidebar (defaults to the count).

Called on `BrassSidebar` itself:

- `const val ROW_H = 20f`
- `const val HEADER_H = 16f`

## BrassSpacing

```kotlin
object BrassSpacing
```

The toolkit's spacing scale - the handful of paddings and gaps every card and screen is built from.
**Why this exists**
There was no shared answer to "how much padding does a card have inside it", so every consumer
invented one. A downstream mod grew its own `PAD = 8`, `GAP = 8`, `TITLE_H = 15` on a `BoogerUi`
object; the popup carried a private `PAD = 12`; individual screens reached for `10`. The result is
exactly the drift the `Colors` role model exists to prevent, one axis over: two
cards side by side, padded by different numbers, read as belonging to different interfaces.
These are `const`, so referencing them costs what the literal did - and unlike a literal, a card
that uses `PAD` follows the toolkit if the scale ever changes.
**The one rule**
A card holds its content `PAD` in from its own edge; two cards sit `GAP` apart. `PAD` and `GAP`
being the *same* number is deliberate - it means a control is the same distance from a card's edge
as that edge is from the next card, so the rhythm is even whether you read across a card or between
two of them. `BrassPanel` and `BrassScrollArea` default to these, so most UIs never name a spacing
number at all.

- `const val PAD = 8f`
- `const val GAP = 8f`
- `const val TIGHT = 4f`
- `const val TITLE_H = 15f`
- `const val SECTION_GAP = 10f`

## BrassSplitPane

```kotlin
class BrassSplitPane(orientation: Orientation = Orientation.HORIZONTAL, first: UIComponent, second: UIComponent, split: Float = 0.5f, var card: Boolean = false, minPane: Float = 60f) : BrassWidget(BrassAccent.DEFAULT)
```

Two panes with a divider you can drag - a tree beside its details, a list beside a preview, an
editor beside its output.
```kotlin
// bare
BrassSplitPane(BrassSplitPane.Orientation.HORIZONTAL, tree, details, split = 0.3f)
// on a card, with the seam running the full inner height
BrassSplitPane(BrassSplitPane.Orientation.HORIZONTAL, tree, details, card = true)
    .constrain { width = 100.percent(); height = 160.pixels() }
```
**The rule is a `BrassDivider`**
Not a hand-painted line. The toolkit already has one separator - a 1-px recessed groove with a 1-px
highlight beside it, the same two-tone bevel the sliders and the scrollbar use - and a split pane
drawing its own would be a second, subtly different seam in the same UI. The divider is a real
child component, so it also appears in the inspector as the thing it actually is.
**`card`**
With `card = true` the pane paints the toolkit's card behind both halves and insets them by its
border, and **the divider runs from the card's inner top to its inner bottom** - meeting the frame
at both ends rather than floating short of it. That is the arrangement a split pane almost always
wants, and doing it by hand means getting the same inset right in four places.
**The split is a fraction**
`split` is 0..1, not pixels, for the same reason `BrassResize` stores frame bounds fractionally: a
divider parked 200 px from the left is in a sensible place until the window is resized, after which
it is in the wrong one - or off screen entirely. A fraction rescales, and the `minPane` clamp is
re-applied every frame by the constraints themselves.
**The drag**
The same three rules every drag in this toolkit obeys, and for the same reasons: gated on a press
that landed on the grip (Elementa broadcasts drags to the whole tree), worked out in **absolute**
coordinates (a grip's `relativeX` moves as the grip does, which feeds its own motion back in), and
cursor-hinted on hover so the handle announces itself before you press.

- `var split: Float`
- `var onSplit: ((Float) -> Unit)?`

### BrassSplitPane.Orientation

```kotlin
enum class Orientation
```

Values: `HORIZONTAL`, `VERTICAL`

## BrassTreeGuides

```kotlin
object BrassTreeGuides
```

The anatomy of a tree row: how far it indents, where its expand glyph sits, and the hairlines that
connect it to its ancestors.
**Why this exists**
The dev inspector's `TreeRow` worked this out once - indent per level, a `+`/`-` glyph, and one
vertical guide per ancestor drawn the full height of the row so consecutive rows tile them into
continuous lines. `BrassTreeView` needs the identical picture, and a
tree drawn to *nearly* the same metrics as another tree in the same UI is worse than either.
The guides are the part worth sharing, not the row: the inspector's rows are components (they carry
hover highlighting and a fade-out animation), while a `BrassTreeView` paints its rows directly. Only
the geometry and the ink are common.

- `const val INDENT = 10f`
- `const val GLYPH_MID = 4f`
- `const val LEFT_PAD = 3f`
- `const val GLYPH_W = 12f`
- `fun contentX(x: Float, depth: Int): Float`
- `fun labelX(x: Float, depth: Int, hasChildren: Boolean): Float`
- `fun drawGuides(m: UMatrixStack, x: Float, y: Float, height: Float, depth: Int, alpha: Float = 1f)`
- `fun drawGlyph(m: UMatrixStack, component: UIComponent, x: Float, y: Float, height: Float, depth: Int, expanded: Boolean, color: Color, alpha: Float = 1f)`

## BrassVBox

```kotlin
class BrassVBox(gap: Float = 6f, bleed: Boolean = true) : UIContainer()
```

A **vertical stack**: children are appended top to bottom with an even `gap`, and the box sizes
itself to whatever it ends up holding.
This exists to kill the anchor chains that composing a column by hand produces -
`y = basicYConstraint { blurb.getBottom() + 12f }` repeated down a screen, where every row names the
row above it. Those chains are brittle in a specific way: they break silently. Insert a row in the
middle, or delete one, and the neighbours still *compile* while pointing at the wrong sibling. Here
order of insertion is the layout, so there is nothing to keep in sync.
```
BrassVBox(gap = 8f).add(
    BrassLabel("Server"),
    BrassTextInput(),
    BrassButton("Connect"),
) childOf card
```
**Bleed**
A `BrassWidget` paints outside its own box - outer ring, bottom lip, hover lift - so the stack
reserves that bleed around its children rather than letting the first row's ring clip against the
card edge and the last row's lip vanish. Pass `bleed = false` for a column of plain components that
do not paint outside themselves, and get the exact `gap` you asked for.
**Sizing**
Height is `BrassLayout.contentHeight`, so the box grows with its content and scrolls correctly
inside a `ScrollComponent`. Width defaults to filling the parent. **Do not give a child a height of
`100.percent()`** - the box asks its children how tall they are, and such a child asks straight back
until the stack overflows. See `BrassLayout` for the full version of that warning.

- `fun add(vararg children: UIComponent): BrassVBox`
- `fun addSpacer(size: Float): BrassVBox`

## BrassVirtualList

```kotlin
abstract class BrassVirtualList<T>(rowHeight: Float = 16f, onSelect: ((T, Int) -> Unit)? = null) : BrassWidget(BrassAccent.DEFAULT), BrassFocusable
```

A scrolling list that creates no component per row - rows are painted directly and only the ones in
the viewport are touched. Subclasses supply `paintRow` and an optional `headerHeight`. The component
owns its viewport (instead of a ScrollComponent) precisely so off-screen rows never exist.

- `val items: List<T> get()`
- `var selectedIndex: Int`
- `open fun setItems(next: List<T>)`
- `fun rowCount(): Int`
- `fun selected(): T?`
- `fun select(index: Int)`
- `fun scrollTo(index: Int)`
- `fun scrollToEnd()`
- `var scrollOffset: Float`
- `fun moveSelection(delta: Int)`
