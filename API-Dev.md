# Dev API

The inspector and the layout audit. Generated from the brassui 2.17.1 sources: every public class, constructor, property and function, with its doc comment. Guides that explain how to use these are linked from [[API-Reference]].

Packages: `net.swzo.brass.ui.kit.dev`

Contents: [BrassDevLayer](#brassdevlayer) · [BrassDevMode](#brassdevmode) · [BrassDevOverlay](#brassdevoverlay) · [BrassDevPanel](#brassdevpanel) · [BrassLayoutAudit](#brasslayoutaudit) · [BrassLayoutRules](#brasslayoutrules) · [DevTree](#devtree) · [Top-level functions in TreeRow.kt](#top-level-functions-in-treerowkt)

## BrassDevLayer

```kotlin
class BrassDevLayer : UIContainer(), BrassDevOverlay
```

The root the dev overlay hangs from. Its job is to **pause `BrassStats` around its own subtree's
draw**, so the panel, cards and tree rows the inspector is built from cost nothing in the numbers the
inspector reports. Docked to the right edge only while dev mode is on.

## BrassDevMode

```kotlin
object BrassDevMode
```

The toolkit's UI inspector - toggle with **Ctrl+Shift+D** on any `BrassScreen`.
When on, it **docks a panel to the right edge** and shrinks the main content to fit beside it, exactly
like a browser's dev tools. The panel (`BrassDevPanel`) carries a compact perf readout, the full UI
tree (colour-tagged, expand/collapse, click to select) and a details pane for the selected element.
On top of the finished frame it draws a **Chrome-dev-tools box model** for the element under the
cursor or the hovered tree row - content in blue, padding in green, keycap bleed as margin in orange -
plus a metadata tooltip.
Everything is a real widget under a `BrassDevLayer`, which pauses `BrassStats` around its draw, and
the stats walk skips `BrassDevOverlay` subtrees - so opening the inspector never moves the numbers it
reports.

- `var enabled: Boolean`
- `var showOutlines: Boolean`
- `var picking: Boolean`
- `fun toggleOutlines(): Boolean`
- `fun togglePicking(): Boolean`
- `var selectedComponent: UIComponent?`
- `fun setTreeHighlight(c: UIComponent)`
- `fun clearTreeHighlight(c: UIComponent)`
- `fun select(c: UIComponent)`
- `fun reveal(c: UIComponent)`
- `fun isCollapsed(c: UIComponent): Boolean`
- `fun toggleCollapse(c: UIComponent)`
- `fun forgetScreen()`
- `fun toggle(): Boolean`
- `fun sync(window: UIComponent, main: UIComponent)`
- `fun inspect(m: UMatrixStack, component: UIComponent, mouseX: Float, mouseY: Float, bleedX: Float = 0f, bleedTop: Float = 0f, bleedBottom: Float = 0f)`
- `fun drawOverlay(m: UMatrixStack, root: UIComponent, screenW: Float, screenH: Float, mouseX: Float, mouseY: Float)`
- `fun statsLines(): List<Pair<String, Color>>`

## BrassDevOverlay

```kotlin
interface BrassDevOverlay
```

Marker for everything that belongs to the **dev overlay** rather than the UI being inspected. Two
things key off it: `BrassStats.count` skips these subtrees so the overlay never inflates the widget
count it reports, and the inspector never highlights or lists itself.

## BrassDevPanel

```kotlin
class BrassDevPanel(root: UIComponent) : UIContainer(), BrassDevOverlay
```

The docked inspector panel - a fixed strip down the right edge (the main UI is shrunk to make room,
Chrome-dev-tools style). Header with a close button, a couple of compact perf lines, the scrolling
`DevTree`, and a `DevDetails` pane describing the selected element.

- `fun bind(root: UIComponent)`
- `fun markTreeDirty()`
- `fun markTreeDirtyAnimated()`
- `fun beginTreeCollapse(node: UIComponent)`

Called on `BrassDevPanel` itself:

- `const val WIDTH = 244f`
- `const val HEADER = 20f`
- `const val STATS = 42f`
- `const val MARGIN = 0f`

## BrassLayoutAudit

```kotlin
object BrassLayoutAudit
```

- `fun allow(component: UIComponent, rule: String, reason: String)`
- `fun run(root: UIComponent): List<Finding>`
- `fun snapshot(c: UIComponent): Node?`
- `fun report(findings: List<Finding>): String`

## BrassLayoutRules

```kotlin
object BrassLayoutRules
```

- `const val MIN_INSET = 4f`
- `val clip: Rect, val clipKind: Clip, val inScroll: Boolean, val card: Rect?, val frame: Rect?, val layer: Node, val path: List<String>)`
- `fun check(root: Node): List<Finding>`

### BrassLayoutRules.Severity

```kotlin
enum class Severity
```

Values: `ERROR`, `WARN`

### BrassLayoutRules.Finding

```kotlin
data class Finding(val rule: String, val severity: Severity, val where: String, val detail: String)
```

### BrassLayoutRules.Rect

```kotlin
data class Rect(val x1: Float, val y1: Float, val x2: Float, val y2: Float)
```

- `val empty: Boolean get()`
- `fun intersect(o: Rect)`
- `fun inset(d: Float)`

### BrassLayoutRules.Clip

```kotlin
enum class Clip
```

Values: `NONE`, `SCROLL`, `SCISSOR`

### BrassLayoutRules.Node

```kotlin
class Node(val name: String, val box: Rect, val widget: Boolean = false, val bleeds: Boolean = false, val clip: Clip = Clip.NONE, val selfScroll: Boolean = false, val editor: Boolean = false, val card: Boolean = false, val insetRef: Rect? = null, val layer: Boolean = false, val allowed: Map<String, String> = emptyMap(), val blockedBy: String? = null, val children: List<Node> = emptyList())
```

- `val paint: Rect`

## DevTree

```kotlin
class DevTree : UIContainer(), BrassDevOverlay
```

The scrolling UI tree. Rebuilt about once a second (so a newly opened popup shows up) and immediately
whenever a node is expanded or collapsed. Rows honour the per-node collapse state held by
`BrassDevMode`.

- `fun bind(newRoot: UIComponent)`
- `fun markDirty()`
- `fun markDirtyAnimated()`
- `fun beginCollapse(node: UIComponent)`

Called on `DevTree` itself:

- `val ROW = BrassFont.LINE + 6f`
- `const val MAX_ROWS = 800`

## Top-level functions in TreeRow.kt

Package `net.swzo.brass.ui.kit.dev`.

- `val target: UIComponent, val depth: Int, val hasChildren: Boolean) : BrassWidget(BrassAccent.DEFAULT), BrassDevOverlay {`
