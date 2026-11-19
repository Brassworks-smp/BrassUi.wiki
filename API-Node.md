# Node API

The node editor, graph model, fields, execution and IO. Generated from the brassui 2.17.1 sources: every public class, constructor, property and function, with its doc comment. Guides that explain how to use these are linked from [[API-Reference]].

Packages: `net.swzo.brass.ui.kit.node`

Contents: [EditorView](#editorview) · [BrassNodeEditor](#brassnodeeditor) · [DefaultNodes](#defaultnodes) · [NodeAutoLayout](#nodeautolayout) · [NodeCollaborativeEdit](#nodecollaborativeedit) · [NodeCollaborationTransport](#nodecollaborationtransport) · [NodeCollaborativeDocument](#nodecollaborativedocument) · [NodeCollaborationSession](#nodecollaborationsession) · [InMemoryNodeCollaborationHub](#inmemorynodecollaborationhub) · [GraphCommand](#graphcommand) · [SnapshotCommand](#snapshotcommand) · [MoveNodesCommand](#movenodescommand) · [MoveCommentsCommand](#movecommentscommand) · [CommandStack](#commandstack) · [PortRef](#portref) · [NodeInputs](#nodeinputs) · [NodeResult](#noderesult) · [NodeExecutionContext](#nodeexecutioncontext) · [NodeExecutor](#nodeexecutor) · [ExecutionState](#executionstate) · [NodeRunState](#noderunstate) · [NodeTrace](#nodetrace) · [ExecutionReport](#executionreport) · [ExecutionUpdate](#executionupdate) · [GraphScheduler](#graphscheduler) · [NodeDrawCtx](#nodedrawctx) · [NodeField](#nodefield) · [ToggleField](#togglefield) · [SliderField](#sliderfield) · [EnumField](#enumfield) · [StepperField](#stepperfield) · [ColorField](#colorfield) · [Vec2Field](#vec2field) · [ButtonField](#buttonfield) · [Top-level functions in NodeField.kt](#top-level-functions-in-nodefieldkt) · [NodeGlyph](#nodeglyph) · [NodeIO](#nodeio) · [NodeLayout](#nodelayout) · [WireStyle](#wirestyle) · [PortShape](#portshape) · [PortType](#porttype) · [Port](#port) · [NodeType](#nodetype) · [NodeRegistry](#noderegistry) · [GraphNode](#graphnode) · [Link](#link) · [ReroutePoint](#reroutepoint) · [LinkRejection](#linkrejection) · [LinkValidation](#linkvalidation) · [NodeGraph](#nodegraph) · [FrameTone](#frametone) · [GraphFrame](#graphframe) · [GraphComment](#graphcomment) · [GraphBookmark](#graphbookmark) · [BrassNodeMiniMap](#brassnodeminimap) · [BrassNodeInspector](#brassnodeinspector) · [NodeRenderer](#noderenderer) · [ConnectionRule](#connectionrule) · [NodeEditorAction](#nodeeditoraction) · [NodeEditorPlugin](#nodeeditorplugin) · [NodePluginApi](#nodepluginapi) · [NodeHitTester](#nodehittester) · [NodeSelectionController](#nodeselectioncontroller) · [NodeDiagnosticSeverity](#nodediagnosticseverity) · [NodeDiagnostic](#nodediagnostic) · [NodeGraphDiagnostics](#nodegraphdiagnostics) · [NodeNavigatorItem](#nodenavigatoritem) · [NodeNavigatorSnapshot](#nodenavigatorsnapshot) · [NodeGraphNavigator](#nodegraphnavigator) · [NodeInspectorSnapshot](#nodeinspectorsnapshot) · [NodeGraphInspector](#nodegraphinspector) · [NodeView](#nodeview) · [NodeWire](#nodewire) · [NodeTemplate](#nodetemplate) · [NodeWorkflowService](#nodeworkflowservice) · [GraphChange](#graphchange) · [NodeAccessibilityEntry](#nodeaccessibilityentry) · [NodeImportResult](#nodeimportresult) · [NodeGraphExport](#nodegraphexport)

## EditorView

```kotlin
data class EditorView(val panX: Float, val panY: Float, val zoom: Float)
```

A snapshot of the editor camera: the world → widget-pixel pan and the zoom (1f = 100%). Hosts use
`BrassNodeEditor.view` to capture the camera when a screen closes and `BrassNodeEditor.setView` to
restore it when the same graph reopens, so the user's pan and zoom survive UI round-trips.

Called on `EditorView` itself:

- `val DEFAULT = EditorView(0f, 0f, 1f)`

## BrassNodeEditor

```kotlin
class BrassNodeEditor(val registry: NodeRegistry = defaultRegistry()) : BrassWidget(BrassAccent.DEFAULT), NodeCollaborativeDocument
```

A pannable, zoomable canvas of nodes wired by typed ports; each node is a miniature modal carrying
its own fields. The graph (`NodeGraph`) is plain data, so save/load, copy/paste and undo are
trivial. Drag from ports to wire, right-click for the context menus, Shift+A to add a node.

- `val graph = NodeGraph(registry)`
- `val scheduler = GraphScheduler(graph)`
- `val selection = NodeSelectionController(graph)`
- `val workflow = NodeWorkflowService(registry, graph, selection)`
- `val hitTester = NodeHitTester(graph)`
- `fun simulateFieldPress(field: NodeField, ticks: Int = 10)`
- `var onManualPress: ((nodeId: Int) -> Unit)?`<br>Called when a `NodeField.manualPress` button field is clicked, with the clicked node's id. Hosts use this to deliver the press to wherever the graph actually executes - the executor runs on a different (server-side) copy of the graph, so client-side field state would never be seen there. The mod sends a tiny brassui action; the demo hosts ignore it.
- `var onNodeUiValue: ((nodeId: Int, name: String, value: Any?) -> Unit)?`<br>Host hook for a node's dynamic `ui.*` controls (the Lua Script node's sliders/checkboxes/text fields): fired with (nodeId, control name, value) when the player changes one in the IDE. The screen sends it to the server so the machine's script sees the new value next tick.
- `val favoriteTypeIds: MutableSet<String> get()`
- `val templates: MutableMap<String, NodeTemplate> get()`
- `val previewedOutputs = LinkedHashSet<PortRef>()`
- `val fromPanX: Float, val fromPanY: Float, val fromZoom: Float, val toPanX: Float, val toPanY: Float, val toZoom: Float, val start: Float, val duration: Float)`
- `var snapToGrid: Boolean`
- `var reframeOnResize: Boolean`<br>Re-fit content when the host viewport changes. Useful for responsive previews; off by default so an application editor never loses a user's deliberate pan and zoom when its window is resized.
- `var readOnly: Boolean`
- `var hoverLocked: Boolean`<br>Lock the editor against the real cursor: every hover query (node/field/port/wire under the pointer, and the tooltip/cursor that follows) is answered with a point far off the canvas, so nothing highlights or lifts under the actual mouse. A host that renders the editor as a static demo (a ponder scene, a screenshot) sets this so the real cursor can never disturb the frame.
- `var wireStrength: (Link) -> Float`
- `var nodeValue: (GraphNode) -> Any?`
- `var nodeTooltip: ((GraphNode) -> String?)?`<br>A per-node tooltip override: return a body string to replace the default "title / description" tooltip for that node (a host surfaces live runtime state - an erroring script, a readout).
- `var wireStrengthTooltip: ((Link) -> String?)?`
- `var showWireSymbols: Boolean`
- `var canvasMenuAddNodes: Boolean`
- `var canvasMenuRun: Boolean`
- `var nodeMenuDebug: Boolean`
- `fun spawn(typeId: String, wx: Float, wy: Float): GraphNode?`
- `fun link(from: GraphNode, fromPort: Int, to: GraphNode, toPort: Int): Link?`
- `fun save(): String`
- `fun load(json: String): Boolean`
- `fun saveBson(): ByteArray`<br>Serialize the whole graph to its native BSON format - the fast save path for the wire.
- `fun loadBson(bytes: ByteArray): Boolean`<br>Replace the graph from `bytes` (BSON) and frame it; the undo history starts fresh.
- `fun edit(label: String, mutation: (NodeGraph) -> Unit)`
- `fun autoLayout(animate: Boolean = true): Boolean`
- `fun groupSelection(title: String = "Group"): GraphFrame?`
- `fun addComment(text: String, wx: Float, wy: Float): GraphComment?`
- `fun saveBookmark(name: String)`
- `fun goToBookmark(name: String): Boolean`
- `fun toggleBreakpoint(node: GraphNode): Boolean`
- `fun watch(node: GraphNode, outputPort: Int, enabled: Boolean = true)`
- `fun preview(node: GraphNode, outputPort: Int, enabled: Boolean = true)`
- `fun runGraph()`
- `fun stepGraph()`
- `fun cancelRun()`
- `fun setFavorite(typeId: String, favorite: Boolean = true): Boolean`
- `fun recentTypes(): List<NodeType>`
- `fun createTemplate(name: String): NodeTemplate?`
- `fun instantiateTemplate(name: String, wx: Float, wy: Float): List<GraphNode>`
- `fun nestFrame(child: GraphFrame, parent: GraphFrame?): Boolean`
- `fun editComment(comment: GraphComment, text: String)`
- `fun acceptDroppedFiles(paths: List<Path>): NodeImportResult`
- `fun exportSvg(path: Path): Path`
- `fun exportPng(name: String = "node-graph"): String?`
- `fun accessibilityEntries(): List<NodeAccessibilityEntry>`
- `fun accessibilitySummary(): String`
- `fun diagnostics(): List<NodeDiagnostic>`
- `fun navigatorSnapshot(): NodeNavigatorSnapshot`
- `fun inspect(node: GraphNode): NodeInspectorSnapshot`
- `fun inspectSelection(): NodeInspectorSnapshot?`
- `fun focusNode(nodeId: Int): Boolean`
- `fun centerAt(wx: Float, wy: Float)`
- `val view: EditorView get()`
- `fun setView(view: EditorView)`
- `val zoomLevel: Float get()`
- `fun zoomAt(factor: Float, localX: Float = getWidth() / 2f, localY: Float = getHeight() / 2f)`
- `fun frameAll()`
- `fun frameSelection()`
- `fun smoothFrame(list: List<GraphNode>, maxZoom: Float = 1f): Boolean`<br>Smoothly glide the camera so every node in `list` is centred and fully visible (zoom clamped to the canvas limits and `maxZoom`). The first open of a graph and the auto-layout both route through this, so the camera never jumps.
- `fun viewportWorldBounds(): FloatArray`
- `fun showCommandPalette(wx: Float? = null, wy: Float? = null)`
- `fun alignSelection(alignment: Alignment)`
- `fun centerSelection()`

### BrassNodeEditor.Alignment

```kotlin
enum class Alignment
```

Values: `LEFT`, `CENTER_X`, `RIGHT`, `TOP`, `CENTER_Y`, `BOTTOM`

Called on `BrassNodeEditor` itself:

- `fun defaultRegistry(): NodeRegistry`
- `fun sample(): BrassNodeEditor`

## DefaultNodes

```kotlin
object DefaultNodes
```

A ready-made palette of node types - the ones the demo shows and a sensible starting set for an app.
Kept as its own GL-free object (no editor, no window, no input classes) so the node model can be built
and its save/load exercised with nothing but the toolkit's data classes - which is what lets the
serialization be unit-tested off-game.
An app builds its own `NodeRegistry` the same way: `NodeRegistry().register(NodeType(...))`, with its
own `NodeField`s (including custom subclasses).

- `fun registry(): NodeRegistry`

## NodeAutoLayout

```kotlin
object NodeAutoLayout
```

Pure, deterministic auto-layout for a node graph.
Connected components are arranged as column flows reading left to right - the way a hand-made
graph reads: each layer is a column, the nodes inside it stack vertically, and columns advance
sideways at a fixed pitch. Longest-path layering collapses strongly-connected cycles into a
single column (so a feedback loop stacks in place instead of spiralling), and iterative
barycenter sweeps order the rows inside each column to cut wire crossings. Isolated nodes are
parked in a tidy grid below everything connected. Components are arranged in a **balanced grid** -
rows wrap at roughly sqrt(component-count) columns, so a handful of subnetworks land in a
squarish footprint instead of one endless vertical strip or one endless horizontal row - and
nothing ever overlaps.
The algorithm takes geometry and edges only and returns coordinates - no UI, no animation - which
is what makes it testable off-game and lets `BrassNodeEditor.autoLayout` animate the move.

- `fun layout(nodes: List<LayoutNode>, edges: List<LayoutEdge>): Layout`

### NodeAutoLayout.LayoutNode

```kotlin
data class LayoutNode(val id: Int, val width: Float, val height: Float)
```

### NodeAutoLayout.LayoutEdge

```kotlin
data class LayoutEdge(val from: Int, val to: Int)
```

### NodeAutoLayout.Layout

```kotlin
class Layout(val positions: Map<Int, Pair<Float, Float>>, val bounds: FloatArray)
```

## NodeCollaborativeEdit

```kotlin
data class NodeCollaborativeEdit(val actorId: String, val clock: Long, val label: String, val graphBson: ByteArray)
```

## NodeCollaborationTransport

```kotlin
interface NodeCollaborationTransport
```

Transport boundary for collaboration. WebSocket, IPC and game-network adapters only need publish
and subscribe; ordering, echo suppression and deterministic conflict resolution live in
`NodeCollaborationSession`.

- `fun publish(edit: NodeCollaborativeEdit)`
- `fun subscribe(listener: (NodeCollaborativeEdit) -> Unit): () -> Unit`

## NodeCollaborativeDocument

```kotlin
interface NodeCollaborativeDocument
```

- `fun onGraphChange(listener: (GraphChange) -> Unit): () -> Unit`
- `fun applyRemoteSnapshot(bytes: ByteArray, label: String = "Remote edit")`

## NodeCollaborationSession

```kotlin
class NodeCollaborationSession(editor: NodeCollaborativeDocument, val actorId: String, transport: NodeCollaborationTransport, dispatch: (() -> Unit) -> Unit = { it() }) : AutoCloseable
```

A Lamport-clock last-writer-wins session. Concurrent edits use actor ID as a stable tie-breaker, so
every peer converges on the same snapshot even when two transports deliver messages in a different
order. `dispatch` lets desktop/game hosts marshal remote graph application onto their UI thread.

- `fun onConflict(listener: (NodeCollaborativeEdit) -> Unit): () -> Unit`
- `fun receive(edit: NodeCollaborativeEdit)`

## InMemoryNodeCollaborationHub

```kotlin
class InMemoryNodeCollaborationHub
```

In-process transport useful for tests, split-screen editors and local preview tools.

- `fun transport(): NodeCollaborationTransport`

## GraphCommand

```kotlin
interface GraphCommand
```

One **undoable edit** to a `NodeGraph`. A command is created *already applied* (the editor performs the
edit live and hands the finished command to the `CommandStack`); the stack only ever `revert`s it and
`apply`s it again as the user walks undo/redo.
**The thin-command + snapshot approach**
Fine-grained commands (`MoveNodesCommand`) exist where they buy something concrete - dragging a node
should not clone the whole graph on every mouse-up, and moving via a command keeps the selection and
the running animations rather than reloading the graph out from under them. Everything structural
(add, delete, wire, paste) rides `SnapshotCommand`: a before/after pair of the native BSON. That is
far less code than a bespoke command per mutation and cannot drift from the real save format, and the
cost - reloading the graph on undo - only lands on edits rare enough not to care.
A library user can add their own command for a custom bulk edit; the editor never switches on the
concrete type.

- `val label: String`
- `fun apply(graph: NodeGraph)`
- `fun revert(graph: NodeGraph)`

## SnapshotCommand

```kotlin
class SnapshotCommand(before: ByteArray, after: ByteArray, override val label: String = "Edit") : GraphCommand
```

The coarse fallback: the whole graph serialized `before` and `after` an edit. Reloading is O(graph),
so this is for structural edits (add / delete / wire / paste) that are infrequent next to a drag.

## MoveNodesCommand

```kotlin
class MoveNodesCommand(moves: List<Move>, override val label: String = "Move") : GraphCommand
```

Move a set of nodes, by stable id, from an old to a new position. The fine-grained case: it touches
only the moved nodes' coordinates, so undoing a drag leaves the selection and every easing untouched
rather than reloading the graph.

- `val moved: Boolean get()`

### MoveNodesCommand.Move

```kotlin
class Move(val id: Int, val fromX: Float, val fromY: Float, val toX: Float, val toY: Float)
```

## MoveCommentsCommand

```kotlin
class MoveCommentsCommand(moves: List<Move>, override val label: String = "Move notes") : GraphCommand
```

Move a set of notes (comments) by stable id - the note twin of `MoveNodesCommand`, so a group
drag that includes notes stays a fine-grained undoable step.

- `val moved: Boolean get()`

### MoveCommentsCommand.Move

```kotlin
class Move(val id: Int, val fromX: Float, val fromY: Float, val toX: Float, val toY: Float)
```

## CommandStack

```kotlin
class CommandStack(graph: NodeGraph, limit: Int = 120, onChange: (String) -> Unit = {})
```

The undo/redo history for a `graph`. Commands are pushed already-applied; `undo` reverts the newest and
parks it for `redo`, and any fresh `push` clears the redo branch - the usual linear history.

- `val canUndo: Boolean get()`
- `val canRedo: Boolean get()`
- `fun push(command: GraphCommand)`
- `fun undo()`
- `fun redo()`
- `fun clear()`
- `fun record(label: String, block: () -> Unit)`

## PortRef

```kotlin
data class PortRef(val nodeId: Int, val port: Int)
```

## NodeInputs

```kotlin
class NodeInputs(values: Map<Int, List<Any?>>)
```

Values presented to one node invocation. Multiple values are retained for multi-connect inputs;
`first` is the convenient single-input path.

- `fun all(port: Int): List<Any?>`
- `fun first(port: Int): Any?`
- `fun contains(port: Int): Boolean`

## NodeResult

```kotlin
data class NodeResult(val outputs: Map<Int, Any?> = emptyMap(), val eventOutputs: Set<Int> = emptySet())
```

## NodeExecutionContext

```kotlin
class NodeExecutionContext(val node: GraphNode, val inputs: NodeInputs, cancelled: () -> Boolean)
```

- `fun field(key: String): Any?`
- `fun isCancelled(): Boolean`

## NodeExecutor

```kotlin
fun interface NodeExecutor
```

- `fun execute(context: NodeExecutionContext): CompletionStage<NodeResult>`

## ExecutionState

```kotlin
enum class ExecutionState
```

Values: `IDLE`, `RUNNING`, `PAUSED`, `COMPLETED`, `FAILED`, `CANCELLED`

## NodeRunState

```kotlin
enum class NodeRunState
```

Values: `WAITING`, `RUNNING`, `COMPLETED`, `SKIPPED`, `FAILED`

## NodeTrace

```kotlin
data class NodeTrace(val nodeId: Int, val state: NodeRunState, val elapsedNanos: Long = 0L, val error: Throwable? = null)
```

## ExecutionReport

```kotlin
data class ExecutionReport(val state: ExecutionState, val order: List<Int>, val results: Map<Int, NodeResult>, val traces: List<NodeTrace>, val watched: Map<PortRef, Any?>, val error: Throwable? = null)
```

## ExecutionUpdate

```kotlin
data class ExecutionUpdate(val state: ExecutionState, val nodeId: Int? = null, val nodeState: NodeRunState? = null, val watched: Map<PortRef, Any?> = emptyMap(), val error: Throwable? = null)
```

## GraphScheduler

```kotlin
class GraphScheduler(graph: NodeGraph, worker: Executor = ForkJoinPool.commonPool())
```

Deterministic graph scheduler with data flow, event-flow gating, asynchronous node support and a
small debugger. Nodes are topologically ordered by every live link; executor stages may complete on
any thread, while graph order and debugger notifications remain serialized on the scheduler worker.
Breakpoints pause before a node. `step` executes exactly one node and pauses before the next;
`continueExecution` resumes freely. A FLOW input only runs after an upstream executor emits its port
index in `NodeResult.eventOutputs`.

- `val breakpoints = LinkedHashSet<Int>()`
- `val watches = LinkedHashSet<PortRef>()`
- `val nodeStates: Map<Int, NodeRunState> get()`
- `val watchedValues: Map<PortRef, Any?> get()`
- `var state: ExecutionState`
- `var pausedAt: Int?`
- `var lastExecutedNodeId: Int?`
- `var lastReport: ExecutionReport?`
- `fun onUpdate(listener: (ExecutionUpdate) -> Unit): () -> Unit`
- `fun run(initial: Map<PortRef, Any?> = emptyMap(), paused: Boolean = false): CompletableFuture<ExecutionReport>`
- `fun runStep(initial: Map<PortRef, Any?> = emptyMap()): CompletableFuture<ExecutionReport>`
- `fun continueExecution()`
- `fun step()`
- `fun cancel()`

## NodeDrawCtx

```kotlin
class NodeDrawCtx(val m: UMatrixStack, val host: UIComponent, val zoom: Float, val time: Float, val mouseWx: Float, val mouseWy: Float, val originX: Float = 0f, val originY: Float = 0f, val panX: Float = 0f, val panY: Float = 0f, val visMinX: Float = Float.NEGATIVE_INFINITY, val visMinY: Float = Float.NEGATIVE_INFINITY, val visMaxX: Float = Float.POSITIVE_INFINITY, val visMaxY: Float = Float.POSITIVE_INFINITY, val detail: Float = 1f)
```

The context a node control is drawn into: the zoomed canvas matrix, the host, and the mouse.

- `var lodRects: BrassPaint.QuadBatch?`
- `var coveredBy: ((GraphNode, Float, Float, Float, Float) -> Boolean)?`
- `var coverersOf: ((GraphNode) -> List<FloatArray>?)?`<br>The world-space rects of nodes drawn ABOVE `GraphNode` that overlap it (may partially overlap).
- `fun screenX(wx: Float): Float`
- `fun screenY(wy: Float): Float`
- `fun visible(x1: Float, y1: Float, x2: Float, y2: Float): Boolean`

Called on `NodeDrawCtx` itself:

- `fun smoothstep(a: Float, b: Float, x: Float): Float`

## NodeField

```kotlin
abstract class NodeField(val key: String, val label: String)
```

A node's inline setting: draws its own control with the toolkit's shared painters, handles its own
press/scrub, and encodes to a primitive for `NodeGraph`'s save/load. Open for custom fields - the
editor never switches on the concrete type.

- `var visibleWhen: () -> Boolean`
- `var description: String?`
- `val hover = BrassEased(0f, speed = 14f)`
- `val press = BrassEased(0f, speed = 26f)`
- `val reveal = BrassEased(1f, speed = 16f)`
- `fun onlyWhen(predicate: () -> Boolean): NodeField`
- `abstract fun drawControl(ctx: NodeDrawCtx, x1: Float, y1: Float, x2: Float, y2: Float, h: Float, p: Float)`
- `open fun onPress(wx: Float, x1: Float, x2: Float): ((Float) -> Unit)?`
- `open fun onRelease()`
- `open val opensEditor: Boolean get()`
- `open fun showEditor(root: UIComponent, host: UIComponent, sx: Float, sy: Float)`
- `open fun onRightPress(root: UIComponent, host: UIComponent, sx: Float, sy: Float): Boolean`
- `open val manualPress: Boolean get()`<br>True for buttons whose presses the HOST must act on: executors run on a different copy of the graph, so a client-side latch could never fire a node.
- `var onQuickEdit: (() -> Unit)?`<br>Called by the hosting editor after a quick-entry commit, to record the edit and broadcast it. Every quick-entry commit must invoke this, or the machine never saves until some other edit.
- `open fun tip(): String`
- `open fun tooltipSize(host: UIComponent): FloatArray?`
- `open fun drawTooltip(m: UMatrixStack, host: UIComponent, x: Float, y: Float, alpha: Float)`
- `abstract fun encode(): Any`
- `abstract fun decode(v: Any?)`

## ToggleField

```kotlin
class ToggleField(key: String, label: String, var on: Boolean = false) : NodeField(key, label)
```

An on/off switch, drawn as a miniature toggle track + grip.

## SliderField

```kotlin
class SliderField(key: String, label: String, var value: Float = 0.5f, readout: (Float) -> String = { "" }) : NodeField(key, label)
```

A 0..1 scrubber, drawn as a filled track + grip with a value readout.

## EnumField

```kotlin
class EnumField(key: String, label: String, val options: List<String>, var index: Int = 0, displayOf: (String) -> String = { it }) : NodeField(key, label)
```

A cycler over `options`, drawn as a mini keycap with prev/next arrows.
`options` are the **stored** values (saved to JSON, read by executors), so they stay stable. `displayOf`
maps a stored value to the text actually shown - the hook a host uses to localise the labels without
changing what is persisted or compared.

- `val current: String get()`
- `fun next()`
- `fun prev()`

## StepperField

```kotlin
class StepperField(key: String, label: String, var value: Int = 0, val min: Int = 0, val max: Int = 9, val step: Int = 1) : NodeField(key, label)
```

A stepped integer in `min`..`max`, drawn as a mini keycap with -/+ ends.

- `fun inc()`
- `fun dec()`

## ColorField

```kotlin
class ColorField(key: String, label: String, var color: Color) : NodeField(key, label)
```

A **colour-display** field: the colour shown as the same raised keycap swatch the appearance card's
accent chips wear (see `BrassSwatch`), with its hex overlaid, and a press opens the real
`BrassColorPicker` in a floating menu. Translucent colours show a checkerboard behind them.

## Vec2Field

```kotlin
class Vec2Field(key: String, label: String, var x: Float = 0f, var y: Float = 0f, speed: Float = 0.03f) : NodeField(key, label)
```

A 2-component **vector** value (x, y), drawn as two mini keycaps you scrub left/right - the standard
inline control for a position or an offset. Each half scrubs its own component relative to the drag,
so a small movement is a fine adjustment rather than a jump to the cursor.

## ButtonField

```kotlin
class ButtonField(key: String, label: String, text: String, onClick: () -> Unit) : NodeField(key, label)
```

A momentary **action button** inside a node - runs `onClick` on press. Stateless, so it serializes to
nothing meaningful; it exists for a per-node command (randomise a seed, reset, bake) rather than a
stored value.

## Top-level functions in NodeField.kt

Package `net.swzo.brass.ui.kit.node`.

- `fun openQuickTextEntry(root: UIComponent, sx: Float, sy: Float, initial: String, commit: (String) -> Boolean)`<br>A floating focused text input that commits on Enter. Any dismissal that was not a successful Enter commits too, so a typed value is never silently rolled back.

## NodeGlyph

```kotlin
object NodeGlyph
```

Tiny pixel glyphs the node editor stamps in world units - a triangular arrow and a collapse chevron.
Drawn as stepped 1-px rows so they stay pixel-crisp and scale with the canvas' zoom like everything
else (they are painted under the same scaled matrix).

- `fun arrow(m: UMatrixStack, cx: Float, cy: Float, left: Boolean, color: Color = Colors.UI_TEXT_DARK, size: Float = 2.5f)`
- `fun chevron(m: UMatrixStack, cx: Float, cy: Float, open: Boolean, color: Color, size: Float = 2.5f)`

## NodeIO

```kotlin
object NodeIO
```

The native save/load formats for a `NodeGraph`: a versioned **BSON document** for the wire and the
editor's fast save path (numbers stay numbers, byte arrays stay binary, and there is no text to
escape or parse), plus the equivalent versioned JSON document for portable export, import and
hand-editing:
```json
{
  "version": 5,
  "nodes": [ { "id": 1, "type": "time", "x": 0.0, "y": 40.0, "collapsed": false,
              "fields": { "wave": "Sine", "speed": 0.4 } } ],
  "links": [ { "from": 1, "fromPort": 0, "to": 2, "toPort": 0 } ]
}
```
**Why this is trivial**
Because the graph is pure data (see `NodeGraph`). A node writes its type id, position and each field's
primitive value; loading rebuilds the node from its registered `NodeType` (so predicates and control
layout come back correct) and hands each field its saved value through `NodeField.decode`. Custom node
types and custom fields ride the same path with no special case - a field the reader does not
recognise is simply skipped, so an older build opens a newer file without crashing.
`compatibility` lets a host warn before that tolerant future-version read, while versions
`OLDEST_SUPPORTED_VERSION` through `CURRENT_VERSION` are the explicit compatibility contract.
BSON comes from MongoDB's pure-JVM `org.mongodb:bson`, RELOCATED into `bson` by
the `:bson` project so its jar-in-jar'd copy cannot collide with another mod's bundled bson in
NeoForge's module layer (the Cobblemon crash). JSON uses Gson, already on the classpath (see
`BrassIcons`).

- `const val CURRENT_VERSION = 5`
- `const val OLDEST_SUPPORTED_VERSION = 1`
- `fun compatibility(json: String): Compatibility`
- `fun compatibility(bytes: ByteArray): Compatibility`<br>The same `Compatibility` check for a BSON document.
- `fun toBson(graph: NodeGraph): ByteArray`<br>Serialize `graph` to the native BSON format. Structurally identical to `toJson` - the same version, nodes/links/frames/comments/bookmarks and per-field values - so a graph round-trips through either format and a host can switch between them freely.
- `fun toJson(graph: NodeGraph): String`
- `fun into(graph: NodeGraph, json: String)`
- `fun intoBson(graph: NodeGraph, bytes: ByteArray)`<br>Read `bytes` into `graph` (which should be empty), skipping anything unknown - the BSON twin of `into`.

### NodeIO.Compatibility

```kotlin
enum class Compatibility
```

Values: `CURRENT`, `LEGACY`, `FUTURE`, `INVALID`

## NodeLayout

```kotlin
object NodeLayout
```

Where every piece of a node sits, in **world** units, shared by the drawing and the hit-testing so a
click always lands exactly on the pixel that was drawn. Ports keep their positions when a node rolls
up (only the fields below fold away), so wires stay put through a collapse.

- `const val HEADER = 18f`
- `const val PORT_ROW = 15f`
- `const val FIELD_ROW = 22f`
- `const val FIELD_CONTROL_H = 16f`
- `const val PAD = 8f`
- `const val CTRL_W = 66f`
- `const val GRID = 24f`
- `const val PORT_R = 4f`
- `const val PORT_HIT = 7f`
- `fun portRows(node: GraphNode): Int`
- `fun baseHeight(node: GraphNode): Float`<br>Height of the header + ports band (never folds).
- `fun fieldsHeight(node: GraphNode): Float`
- `fun height(node: GraphNode): Float`
- `fun inputY(node: GraphNode, i: Int): Float`
- `fun outputY(node: GraphNode, i: Int): Float`
- `fun inputX(node: GraphNode): Float`
- `fun outputX(node: GraphNode): Float`
- `fun fieldsTop(node: GraphNode): Float`
- `fun fieldRow(node: GraphNode, field: NodeField): FloatArray`
- `fun controlLeft(node: GraphNode): Float`
- `fun chevronX(node: GraphNode): Float`
- `fun chevronY(node: GraphNode): Float`

## WireStyle

```kotlin
enum class WireStyle
```

A wire's colour-coded socket kind. A wire is only allowed between an output and an input of the
**same** type; the colour is read from the theme on every draw so it follows a retheme.**
The four built-ins cover the usual shapes (execution flow, a number, a colour, a vector), and a
library user can make their own - a `PortType` is just an id plus a colour, and two ports connect iff
their ids match.

Values: `SOLID`, `DASHED`, `FLOW`

## PortShape

```kotlin
enum class PortShape
```

Values: `ROUND`, `SQUARE`, `DIAMOND`, `DOT`, `CROSS`

## PortType

```kotlin
class PortType(val id: String, val wireStyle: WireStyle = WireStyle.SOLID, val arrow: Boolean = false, val symbol: String? = null, val label: String? = null, accepts: (PortType) -> Boolean = { it.id == id }, colorOf: () -> Color)
```

Visual and behavioural metadata shared by every port of a connection type. Compatibility is
deliberately a predicate rather than an equality check: plugins can accept a family of related
types without teaching the editor about them.

- `fun color(): Color`
- `fun accepts(other: PortType): Boolean`

Called on `PortType` itself:

- `val FLOW`
- `val NUMBER`
- `val COLOR`
- `val VECTOR`
- `val BUILTIN = listOf(FLOW, NUMBER, COLOR, VECTOR)`

## Port

```kotlin
class Port(val name: String, val type: PortType, val shape: PortShape = PortShape.ROUND, val size: Float = 1f, val maxConnections: Int = 0, val optional: Boolean = false, val hidden: Boolean = false, val dynamic: Boolean = false, val endLabel: String? = null, val showLabel: Boolean = true, val description: String? = null)
```

One socket on a node's edge.
`maxConnections` is enforced independently on both ends. A single input keeps Blueprint's useful
replace-on-drop behaviour; a full output or multi-input rejects another connection. Hidden ports keep
their stable list index for save compatibility but are omitted from layout and hit-testing. Dynamic
ports are metadata for hosts that rebuild a `NodeType` from plugin state.

- `val multiConnect: Boolean get()`

## NodeType

```kotlin
class NodeType(val id: String, val title: String, val accent: BrassAccent, val inputs: List<Port> = emptyList(), val outputs: List<Port> = emptyList(), val makeFields: () -> List<NodeField> = { emptyList() },  val onFieldsChanged: ((GraphNode) -> Unit)? = null, val width: Float = 156f, val executor: NodeExecutor? = null, val renderer: NodeRenderer? = null, val description: String? = null,  val extraInputs: ((GraphNode) -> List<Port>)? = null,  val extraOutputs: ((GraphNode) -> List<Port>)? = null)
```

A node **type**: its title, accent, ports and a factory for a fresh set of `NodeField`s. Registered
in a `NodeRegistry`, it drives both the add-node menu and save/load, so a graph can be rebuilt from a
file knowing only type ids.

## NodeRegistry

```kotlin
class NodeRegistry
```

The set of node types an editor can build. Register the ones your app offers (including custom types
with custom `NodeField`s); the editor reads it for the add menu and `NodeGraph` reads it to
deserialize. Ordering is preserved for the menu.

- `fun register(type: NodeType): NodeRegistry`
- `operator fun get(id: String): NodeType?`
- `fun all(): List<NodeType>`
- `fun registerPortType(type: PortType): NodeRegistry`
- `fun portType(id: String): PortType?`
- `fun allPortTypes(): List<PortType>`
- `fun install(plugin: NodeEditorPlugin): NodeRegistry`

## GraphNode

```kotlin
class GraphNode internal constructor(val id: Int, val type: NodeType, var x: Float, var y: Float)
```

A live node in a graph: its type, canvas position, collapse state, and the field instances holding
its values. Everything animatable is a `BrassEased` so every state change (open, hover, lift, select,
collapse) is a smooth transition rather than a jump - the same animation primitive the rest of the
toolkit uses.

- `var collapsed: Boolean`
- `var selected: Boolean`
- `val staticFields: List<NodeField>`<br>The type's base fields, built fresh per node.
- `val dynamicFields = ArrayList<NodeField>()`<br>Script-derived fields added AFTER construction (a Lua node's `ui.*` controls): mutable so the node type can rebuild them when the script changes. `fields` concatenates them under `staticFields`, so every consumer that iterates `node.fields` (drawing, layout, hit-testing, encode) sees them.
- `val fields: List<NodeField> get()`
- `fun syncDynamicFields(next: List<NodeField>)`<br>Replace the dynamic fields, preserving any existing instance by key (value + reveal state).
- `val pop = BrassEased(0f, speed = 13f)`
- `val hover = BrassEased(0f, speed = 14f)`
- `val lift = BrassEased(0f, speed = 18f)`
- `val sel = BrassEased(0f, speed = 14f)`
- `val roll = BrassEased(0f, speed = 14f)`
- `var glowIn = FloatArray(effectiveInputs().size)`
- `var glowOut = FloatArray(effectiveOutputs().size)`
- `var rejectIn = FloatArray(effectiveInputs().size)`
- `var rejectOut = FloatArray(effectiveOutputs().size)`
- `fun ensureGlow(ins: Int, outs: Int)`<br>Grow the glow/reject arrays to cover `ins` inputs and `outs` outputs. Called by the editor's animation pass (and anything else that writes glow state) so a node whose dynamic ports were revealed after construction - a scripting node whose pins come from typed code - still animates its newest ports instead of silently iterating a stale array.
- `var closing: Boolean`
- `val width: Float get()`
- `fun visibleFields(): List<NodeField>`
- `fun field(key: String): NodeField?`
- `fun effectiveInputs(): List<Port>`<br>The full input list for this node: the type's base inputs plus any per-node extra inputs (evaluated against the current field values). Everything that draws, hit-tests or validates a node's ports must read through this so a field-driven extra input (a toggle that reveals "configure from nodes" ports) shows and behaves correctly.
- `fun effectiveOutputs(): List<Port>`<br>The full output list for this node: the type's base outputs plus any per-node extra outputs (evaluated against the current field values). Everything that draws, hit-tests or validates a node's ports must read through this - the symmetric sibling of `effectiveInputs`.
- `fun copyValuesTo(other: GraphNode)`

## Link

```kotlin
class Link(val from: GraphNode, val fromPort: Int, val to: GraphNode, val toPort: Int)
```

A wire between an output and an input, with a connect flash and an eased selection outline.

- `var selected: Boolean`
- `val sel = BrassEased(0f, speed = 14f)`
- `var flash: Float`
- `var closing: Boolean`
- `val fade = BrassEased(1f, speed = 11f)`
- `val reroutes = ArrayList<ReroutePoint>()`
- `fun portType(): PortType?`<br>The wire's output port type, or null when the port no longer exists (a stale link whose node's dynamic ports changed - e.g. a Lua node's script lost an output). Drawing and the evaluator must treat null as "skip this link", never index an out-of-bounds port.

## ReroutePoint

```kotlin
data class ReroutePoint(var x: Float, var y: Float)
```

## LinkRejection

```kotlin
enum class LinkRejection
```

Values: `MISSING_PORT`, `SAME_NODE`, `INCOMPATIBLE_TYPE`, `DUPLICATE`, `OUTPUT_FULL`, `INPUT_FULL`, `CUSTOM`

## LinkValidation

```kotlin
data class LinkValidation(val allowed: Boolean, val rejection: LinkRejection? = null, val detail: String? = null)
```

## NodeGraph

```kotlin
class NodeGraph(val registry: NodeRegistry)
```

The **pure-data** graph: nodes and links, plus the mutation ops an editor drives. Holding the graph
as plain data (rather than as a tree of live components) is what makes save/load, copy/paste and undo
trivial - each is just serializing or cloning this.

- `val nodes = ArrayList<GraphNode>()`
- `val links = ArrayList<Link>()`
- `val frames = ArrayList<GraphFrame>()`
- `val comments = ArrayList<GraphComment>()`
- `val bookmarks = ArrayList<GraphBookmark>()`
- `fun spawn(typeId: String, x: Float, y: Float): GraphNode?`
- `fun remove(node: GraphNode)`
- `fun clear()`
- `fun validateLink(from: GraphNode, fromPort: Int, to: GraphNode, toPort: Int): LinkValidation`
- `fun link(from: GraphNode, fromPort: Int, to: GraphNode, toPort: Int): Link?`
- `fun reroute(link: Link, x: Float, y: Float): ReroutePoint`
- `fun frame(title: String, nodeIds: Collection<Int>, tone: FrameTone = FrameTone.BRASS, autoResize: Boolean = true): GraphFrame`
- `fun comment(text: String, x: Float, y: Float): GraphComment`
- `fun bookmark(name: String, x: Float, y: Float, zoom: Float): GraphBookmark`
- `fun byId(id: Int): GraphNode?`
- `fun toBson(): ByteArray`<br>Serialize to the native BSON format - the fast save path (wire, editor snapshots).
- `fun rebuildDynamicFields()`<br>Let every node rebuild its script-derived fields (a Lua node re-derives its `ui.*` controls from the current script). Called after an edit and after a graph load, so a control that appears/disappears with the script stays in sync.
- `fun loadBson(bytes: ByteArray): Boolean`<br>Replace this graph's contents from `bytes` (BSON). Unknown node types are skipped. Invalid documents return false without destroying the graph that is already open.
- `fun toJson(): String`
- `fun load(json: String): Boolean`

Called on `NodeGraph` itself:

- `fun fromBson(registry: NodeRegistry, bytes: ByteArray): NodeGraph`
- `fun fromJson(registry: NodeRegistry, json: String): NodeGraph`

## FrameTone

```kotlin
enum class FrameTone
```

Values: `BRASS`, `PATINA`, `NEUTRAL`, `DANGER`

- `fun color(): Color`

## GraphFrame

```kotlin
data class GraphFrame(val id: Int, var title: String, val nodeIds: MutableSet<Int>, var tone: FrameTone = FrameTone.BRASS, var autoResize: Boolean = true, var parentFrameId: Int? = null, var x: Float = 0f, var y: Float = 0f, var width: Float = 160f, var height: Float = 100f, var customColor: Int? = null)
```

- `fun color(): Color`
- `fun resizeToContents(graph: NodeGraph, padding: Float = 18f)`

## GraphComment

```kotlin
data class GraphComment(val id: Int, var text: String, var x: Float, var y: Float, var width: Float = 132f, var height: Float = 48f, var tone: FrameTone = FrameTone.PATINA, var customColor: Int? = null)
```

- `var selected: Boolean`<br>Transient editor state - whether the note is part of the current selection. Never serialized.
- `fun color(): Color`

## GraphBookmark

```kotlin
data class GraphBookmark(var name: String, var panX: Float, var panY: Float, var zoom: Float)
```

## BrassNodeMiniMap

```kotlin
class BrassNodeMiniMap(editor: BrassNodeEditor) : BrassWidget(BrassAccent.DEFAULT)
```

Optional host-owned minimap. The editor never installs it itself: applications that benefit from a
navigator can place it in their own panel, while compact editors keep the canvas completely clean.

## BrassNodeInspector

```kotlin
class BrassNodeInspector(editor: BrassNodeEditor) : BrassWidget(BrassAccent.DEFAULT)
```

Optional read-only inspector surface for the currently selected node. Mutation stays in the editor
command API so this panel cannot accidentally bypass undo, read-only mode or collaboration events.

## NodeRenderer

```kotlin
fun interface NodeRenderer
```

- `fun draw(context: NodeDrawCtx, graph: NodeGraph, node: GraphNode)`

## ConnectionRule

```kotlin
fun interface ConnectionRule
```

- `fun validate(graph: NodeGraph, from: GraphNode, fromPort: Int, to: GraphNode, toPort: Int): String?`

## NodeEditorAction

```kotlin
data class NodeEditorAction(val label: String, val perform: (BrassNodeEditor, GraphNode?) -> Unit)
```

## NodeEditorPlugin

```kotlin
interface NodeEditorPlugin
```

- `val id: String`
- `fun install(api: NodePluginApi)`

## NodePluginApi

```kotlin
class NodePluginApi internal constructor(registry: NodeRegistry)
```

The stable plugin surface. It deliberately exposes registrations rather than editor internals, so
plugins can add types, connection rules, custom rendering and contextual UI without depending on
the controller's private mode state.

- `fun register(type: NodeType)`
- `fun register(type: PortType)`
- `fun connectionRule(rule: ConnectionRule)`
- `fun nodeAction(action: NodeEditorAction)`
- `fun canvasAction(action: NodeEditorAction)`

## NodeHitTester

```kotlin
class NodeHitTester(graph: NodeGraph)
```

Shared world-space hit testing. The canvas controller delegates here, and plugin-owned overlays can
use the same geometry instead of approximating port or wire targets with a second set of constants.

- `fun nodeAt(wx: Float, wy: Float): GraphNode?`
- `fun portAt(wx: Float, wy: Float): Triple<GraphNode, Int, Boolean>?`
- `fun wireAt(wx: Float, wy: Float, threshold: Float = 6f): Link?`
- `fun rerouteAt(wx: Float, wy: Float, radius: Float = 7f): Pair<Link, Int>?`
- `fun commentAt(wx: Float, wy: Float): GraphComment?`
- `fun frameHeaderAt(wx: Float, wy: Float, height: Float): GraphFrame?`

## NodeSelectionController

```kotlin
class NodeSelectionController(graph: NodeGraph)
```

Selection is model state, not input state. Keeping these operations outside the editor means a host
inspector, command palette or collaboration adapter can produce the same selection semantics as the
canvas without reaching into its mouse controller.

- `fun clear()`
- `fun select(node: GraphNode, additive: Boolean = false, toggle: Boolean = false)`
- `fun selectComment(comment: GraphComment, additive: Boolean = false, toggle: Boolean = false)`
- `fun all()`
- `fun invert()`
- `fun inBox(x1: Float, y1: Float, x2: Float, y2: Float)`

## NodeDiagnosticSeverity

```kotlin
enum class NodeDiagnosticSeverity
```

Values: `INFO`, `WARNING`, `ERROR`

## NodeDiagnostic

```kotlin
data class NodeDiagnostic(val severity: NodeDiagnosticSeverity, val code: String, val message: String, val nodeId: Int? = null, val port: Int? = null)
```

## NodeGraphDiagnostics

```kotlin
object NodeGraphDiagnostics
```

Fast, side-effect-free validation intended for editor feedback and CI. Execution remains the final
authority, but these diagnostics catch structural problems before a run is started.

- `fun inspect(graph: NodeGraph): List<NodeDiagnostic>`

## NodeNavigatorItem

```kotlin
data class NodeNavigatorItem(val nodeId: Int, val title: String, val x: Float, val y: Float, val width: Float, val height: Float, val selected: Boolean)
```

## NodeNavigatorSnapshot

```kotlin
data class NodeNavigatorSnapshot(val minX: Float, val minY: Float, val maxX: Float, val maxY: Float, val nodes: List<NodeNavigatorItem>)
```

## NodeGraphNavigator

```kotlin
object NodeGraphNavigator
```

- `fun snapshot(graph: NodeGraph): NodeNavigatorSnapshot`

## NodeInspectorSnapshot

```kotlin
data class NodeInspectorSnapshot(val nodeId: Int, val title: String, val typeId: String, val fields: Map<String, Any?>, val incoming: Int, val outgoing: Int, val runState: NodeRunState?, val diagnostics: List<NodeDiagnostic>)
```

## NodeGraphInspector

```kotlin
object NodeGraphInspector
```

- `fun inspect(graph: NodeGraph, scheduler: GraphScheduler, node: GraphNode): NodeInspectorSnapshot`

## NodeView

```kotlin
object NodeView
```

Draws one node as a **miniature modal**: the toolkit's floating card body with a stacked window
header (a per-node accent seam), a collapse chevron, colour-coded keycap port nubs, and its inline
controls - every piece painted through the shared toolkit painters so it is the same chrome the real
windows and widgets wear, just smaller and drawn under the canvas' zoom.
Animation is read here, not advanced: the editor advances every `BrassEased`
once per frame (so nothing double-steps) and this paints the current values - the open/close pop, the
hover lift, the selection halo, the roll-up, and each control's hover/press.

- `fun draw(ctx: NodeDrawCtx, graph: NodeGraph, node: GraphNode, value: Any? = null)`
- `fun drawLod(ctx: NodeDrawCtx, node: GraphNode)`

## NodeWire

```kotlin
object NodeWire
```

The node editor's wires: `BrassWire` (the shared pixel-art curve, see there) plus the editor-only
extras - the direction arrow and the port type's symbol.

- `fun draw(ctx: NodeDrawCtx, x0: Float, y0: Float, x3: Float, y3: Float, color: Color, sel: Float, flash: Float, dashed: Boolean = false, arrow: Boolean = false, symbol: String? = null, strength: Float = 1f, showSymbol: Boolean = true,  moteFade: Float = 1f)`
- `fun distanceTo(wx: Float, wy: Float, x0: Float, y0: Float, x3: Float, y3: Float): Float`

## NodeTemplate

```kotlin
data class NodeTemplate(val name: String, val graphJson: String)
```

## NodeWorkflowService

```kotlin
class NodeWorkflowService(registry: NodeRegistry, graph: NodeGraph, selection: NodeSelectionController)
```

User workflow memory and reusable subgraphs. It is deliberately independent of rendering and input:
a host can seed favorites/templates before the editor is shown or persist them in its own settings.

- `val favoriteTypeIds = LinkedHashSet<String>()`
- `val templates = LinkedHashMap<String, NodeTemplate>()`
- `fun remember(typeId: String)`
- `fun recentTypes(): List<NodeType>`
- `fun recentIds(): List<String>`
- `fun setFavorite(typeId: String, favorite: Boolean = true): Boolean`
- `fun createTemplate(name: String): NodeTemplate?`
- `fun instantiate(name: String, wx: Float, wy: Float): List<GraphNode>`

## GraphChange

```kotlin
data class GraphChange(val revision: Long, val label: String, val graphBson: ByteArray)
```

## NodeAccessibilityEntry

```kotlin
data class NodeAccessibilityEntry(val nodeId: Int, val title: String, val description: String, val selected: Boolean)
```

## NodeImportResult

```kotlin
sealed interface NodeImportResult
```

### NodeImportResult.Imported

```kotlin
data class Imported(val path: Path, val nodes: Int, val links: Int, val compatibility: NodeIO.Compatibility = NodeIO.Compatibility.CURRENT) : NodeImportResult
```

### NodeImportResult.Rejected

```kotlin
data class Rejected(val path: Path?, val reason: String) : NodeImportResult
```

## NodeGraphExport

```kotlin
object NodeGraphExport
```

Portable vector export for docs, issue reports and collaboration previews. It intentionally exports
graph content rather than the editor chrome: nodes, labels, frames, notes and routed wires remain
sharp at any scale and need no GL context.

- `fun toSvg(graph: NodeGraph, padding: Float = 24f): String`
- `fun writeSvg(graph: NodeGraph, path: Path): Path`
