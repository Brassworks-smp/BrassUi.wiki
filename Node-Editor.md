# Node editor

A zoomable canvas of typed-port nodes, built as an Elementa `UIComponent`. It has a runtime (execution, breakpoints, watches), a persistence format (versioned BSON plus JSON), extension APIs (plugins, custom renderers, custom fields), and a collaboration layer.

Import the public API from `net.swzo.brass.ui.kit.node`.

![node editor](images/node-editor.png)

## Quick start

```kotlin
val registry = DefaultNodes.registry()
val editor = BrassNodeEditor(registry).constrain {
    x = 8.pixels(); y = 8.pixels()
    width = 100.percent() - 16.pixels()
    height = 100.percent() - 16.pixels()
} childOf content

val time = editor.spawn("time", 24f, 48f)!!
val noise = editor.spawn("noise", 230f, 48f)!!
editor.link(time, fromPort = 0, noise, toPort = 0)
```

Coordinates passed to `spawn` are world coordinates. The editor owns the world-to-screen transform, so graph data stays independent of the widget's size, pan, and zoom.

`DefaultNodes.registry()` ships Time, Noise, Gradient, Transform, Output, and Sequence examples. Production apps build one `NodeRegistry`, register their domain types, and pass it to every editor that must open those graph files. Type IDs are the persistence contract.

## Architecture

The editor splits into layers that can be tested or hosted independently:

- `BrassNodeEditor` - drawing, input modes, viewport, context menus, undo boundaries.
- Services - selection, hit testing, workflow, diagnostics, navigation.
- `NodeGraph` - nodes, links, reroutes, groups, notes, bookmarks, validation.
- `GraphScheduler` - async execution, FLOW gating, breakpoints, stepping, watches.
- `NodeIO` - versioned BSON save plus JSON export, SVG and PNG capture.
- Plugin / Collaboration - extension registration, transport-independent shared editing.

`NodeGraph` is the source of truth. It owns structure and validates every connection, with no dependency on mouse state or the viewport. `BrassNodeEditor` translates screen input into world-space operations, records undoable snapshots, and exposes host-level commands. Use `editor.edit(label)` for external mutations that should be undoable.

A node type may omit its executor and still stay editable and serializable. Good for visual planning tools or hosts that compile the graph elsewhere.

## Interaction

- Pan: drag empty canvas, or middle-drag anywhere. Scroll zooms toward the cursor. Home frames the graph, period frames the selection.
- Select: click a node; Ctrl-click toggles it. Right-drag on empty canvas draws a selection box, and nodes join the selection live as the box sweeps over them (hold Shift to add to the current selection). Shift-drag or Ctrl-drag with the left button also draws a box. A right-click without dragging still opens the context menu.
- Move: drag any selected node, or drag anywhere inside the selection's bounding box, and the whole selection moves. Enter, or clicking outside the selection, clears it.
- Bulk actions: right-click empty canvas while nodes are selected for Duplicate, Group, Disconnect and Delete.
- Wire: drag from an output to a compatible input. Pull an occupied input to reconnect. Drop a wire on empty canvas to open an add menu filtered to compatible nodes, which connects the new node for you.
- Reroute: add a reroute from a wire's context menu, then drag its pin. Reroutes belong to the link and are saved, copied and exported with it.
- Edit inline: toggle, enum, stepper, slider, vector, button and colour controls live inside the nodes. Sliders and steppers scrub when you click and hold, and Shift makes the drag ten times finer. Right-click or Ctrl-click a field for quick entry: enums open a dropdown and number fields a text box. Clicking away commits what you typed; invalid text is ignored.
- Organize: notes are edited in place and size themselves to their text; group headers drag their contents.

The cursor follows what you are doing: a crosshair while box-selecting, a move cursor over and while dragging nodes, a hand while panning.

Set `editor.readOnly = true` for presentations or spectators. Pan, zoom, selection and inspection still work; edits are blocked.

## Camera and layout

```kotlin
editor.frameAll()
editor.frameSelection()
editor.zoomAt(1.25f)                 // eases toward the new zoom around the centre
editor.smoothFrame(listOf(nodeA, nodeB))
val saved = editor.view              // EditorView(panX, panY, zoom)
editor.setView(saved)
editor.zoomLevel
```

The editor frames the graph on its first draw and after every `load()`. `setView` counts as framed, so a camera you restore wins, but restore it after the first `load` if the graph arrives later.

`editor.autoLayout()` rearranges the graph in one undoable step and animates the nodes to their new places, then glides the camera to frame them. Connected parts are laid out as columns in flow order with crossings reduced, feedback cycles share a column, unconnected nodes park in a grid below, and separate parts are arranged in a roughly square grid without overlapping. The result is anchored to the graph's top-left corner, so running it twice doesn't drift. `NodeAutoLayout` does the maths on its own if you only want coordinates.

## Large graphs

You can zoom out to 2% to survey very large graphs, and editing (select, box-select, copy, paste, undo, move) keeps working at any zoom. The level of detail changes smoothly with zoom rather than in steps: every node keeps its real card shape, drawn in one batch; the title, ports and fields fade in once they are readable; wires stay curved but drop to a cheaper polyline when zoomed out; the grid fades away. Nodes completely hidden under another node are skipped, and a partly covered node is clipped to the visible part so its text never draws over the node on top.

## Dynamic ports

A node's ports can depend on its own field values. `NodeType.extraInputs` and `NodeType.extraOutputs` take a function from the node to extra ports, which are appended after the type's base ports, so a toggle can reveal "configure from nodes" inputs or a scripting node can grow outputs from its code.

```kotlin
val type = NodeType(
    id = "logic.script",
    title = "Script",
    inputs = listOf(Port("in", PortType.FLOW)),
    outputs = emptyList(),
    extraOutputs = { node -> parsePins(node.field("code")?.encode() as? String) },
)
```

Base ports keep their indices, so saved wires stay valid. Anything that reads a node's ports should go through `node.effectiveInputs()` and `node.effectiveOutputs()`.

## Host hooks

- `nodeValue = { node -> ... }` shows a live value badge in each node's header.
- `onManualPress = { nodeId -> ... }` receives button-field clicks. Send these to the server as a small action: executors run on the server's copy of the graph, so a button that only changes client state never fires.
- `simulateFieldPress(field, ticks)` presses a field from code for a scripted demo, so the key goes down and up exactly as a click would.
- `hoverLocked = true` makes the editor ignore the real cursor, for a static showcase.
- `NodeInputs` and `NodeExecutionContext` have public constructors, so a host can evaluate graphs on its own thread.

## Nodes and fields

A `NodeType` is an immutable reusable definition. A `GraphNode` is one live instance with its own field values.

```kotlin
val scaleType = NodeType(
    id = "math.scale",
    title = "Scale",
    accent = BrassAccent.BRASS,
    inputs = listOf(Port("value", PortType.NUMBER)),
    outputs = listOf(Port("result", PortType.NUMBER)),
    makeFields = {
        listOf(
            SliderField("amount", "Amount", value = 0.5f),
            ToggleField("clamp", "Clamp", on = true),
        )
    },
    executor = NodeExecutor { ctx ->
        val value = (ctx.inputs.first(0) as? Number)?.toFloat() ?: 0f
        val amount = (ctx.field("amount") as Number).toFloat()
        CompletableFuture.completedFuture(
            NodeResult(outputs = mapOf(0 to value * amount))
        )
    },
)
```

Treat node type IDs, field keys, and port list indices as schema. A title can change safely; an identifier change changes how existing JSON resolves.

Built-in fields: `ToggleField`, `SliderField`, `EnumField`, `StepperField`, `ColorField`, `Vec2Field`, `ButtonField`.

Conditional layouts: `field.onlyWhen { ... }` changes both row visibility and node height, eased so downstream content reflows without jumping.

Custom fields: subclass `NodeField`, draw in world units through `NodeDrawCtx`, return a drag callback from `onPress`, and keep the encoded value to a Boolean, Number, or String.

## Ports and wires

`PortType` defines semantic compatibility and wire styling; `Port` defines one socket's layout and capacity policy.

```kotlin
val signal = PortType(
    id = "signal",
    wireStyle = WireStyle.DASHED,
    arrow = true,
    symbol = "S",
    accepts = { incoming -> incoming.id == "signal" || incoming == PortType.FLOW },
) { Colors.PATINA_400 }

val trigger = Port(
    name = "trigger",
    type = signal,
    shape = PortShape.DIAMOND,
    size = 1.25f,
    maxConnections = 4,
    optional = true,
    endLabel = "event",
)
```

Built-in types: `FLOW`, `NUMBER`, `COLOR`, `VECTOR`, registered automatically, colours resolved from the live theme. Port shapes are `ROUND`, `SQUARE`, `DIAMOND`, `DOT`, `CROSS`; wire styles `SOLID`, `DASHED`, `FLOW`.

Validate before mutating:

```kotlin
val validation = editor.graph.validateLink(producer, 0, consumer, 1)
if (validation.allowed) {
    editor.link(producer, 0, consumer, 1)
} else {
    showReason(validation.rejection, validation.detail)
}
```

Validation covers missing ports, same-node links, type mismatch, duplicates, capacity, and plugin rules. A single-capacity input replaces its previous wire when a new valid connection drops on it.

## Execution and debugging

`GraphScheduler` runs live nodes in stable topological order and serializes debugger state even when node stages complete asynchronously.

```kotlin
editor.toggleBreakpoint(transform)
editor.watch(transform, outputPort = 0)

val future = editor.runGraph()
future?.thenAccept { report ->
    println(report.state)
    println(report.order)
    println(report.watched)
}
```

- Data flow: values travel by output/input index. `NodeInputs.first(port)` for the common single-input path; `all(port)` retains every value for multi-connect inputs.
- Event flow: a node with a FLOW input executes only after an upstream result fires that output index through `NodeResult.eventOutputs`. Nodes without incoming FLOW links start activated.
- Async: `NodeExecutor` returns a `CompletionStage<NodeResult>`. Long work should check `context.isCancelled()`; stop with `editor.cancelRun()`.
- Debug: breakpoints pause before execution; step runs exactly one node. Reports include order, traces, results, watched values, and the terminal error.

Cycles fail the run before execution. Executor exceptions produce a failed trace and report.

## Notes, groups, and workflow

Notes, groups, and bookmarks are part of the graph, not overlay state, so they survive save, load, templates, and export.

```kotlin
editor.groupSelection("Data preparation")

val note = editor.addComment("Normalize values before export", wx = 80f, wy = 24f)
note?.tone = FrameTone.PATINA

editor.saveBookmark("overview")
editor.goToBookmark("overview")
```

Favorites, recent types, and templates live on `NodeWorkflowService`. Seed or persist `editor.favoriteTypeIds` and `editor.templates` in your own settings layer.

## Persistence and export

Native format is compact, versioned BSON; JSON is the human-readable twin. Both record graph content and organization, leaving viewport and transient runtime state out. Current schema version is 5, oldest supported is 1. Unknown node types and field keys are skipped. `NodeGraph.load` rejects invalid input without destroying the graph already open.

```kotlin
val bytes = editor.saveBson()   // native binary
val json = editor.save()        // portable JSON

when (NodeIO.compatibility(json)) {
    NodeIO.Compatibility.CURRENT -> editor.load(json)
    NodeIO.Compatibility.LEGACY -> editor.load(json)
    NodeIO.Compatibility.FUTURE -> showReadOnlyWarning()
    NodeIO.Compatibility.INVALID -> rejectFile()
}
```

Saved: node IDs, type IDs, positions, collapse state, field values, links and reroutes, groups, notes, bookmarks. Transient: selection, animation state, undo history, clipboard, viewport, scheduler state, breakpoints, watches, previews, diagnostics cache.

`compatibility` classifies future documents so the host can warn or offer a read-only preview. Silently saving over a future file could discard data the current build does not understand.

## Plugin API

Plugins register through a narrow capability object, no access to input modes or private rendering state.

```kotlin
object MyNodePlugin : NodeEditorPlugin {
    override val id = "com.example.signal-nodes"

    override fun install(api: NodePluginApi) {
        api.register(signalPortType)
        api.connectionRule { graph, from, fromPort, to, toPort ->
            if (crossesLockedGroup(graph, from, to)) "Connections cannot leave a locked group"
            else null
        }
        api.nodeAction(NodeEditorAction("Reset amount") { editor, node ->
            editor.edit("Reset amount") { node?.field("amount")?.decode(0.5) }
        })
    }
}

val registry = DefaultNodes.registry().install(MyNodePlugin)
```

Capabilities: `register(NodeType)`, `register(PortType)`, `connectionRule(...)`, `nodeAction(...)`, `canvasAction(...)`, `NodeType.renderer` (replace the full visual for one node type). Installation is idempotent per `NodeEditorPlugin.id`. Install plugins before loading graphs that reference their types.

## Collaboration

The collaboration layer exchanges graph snapshots over a two-method transport and resolves concurrent edits deterministically.

```kotlin
val session = NodeCollaborationSession(
    editor = editor,
    actorId = currentUser.id,
    transport = WebSocketNodeTransport(socket),
    dispatch = uiThread::execute,
)
```

Local changes publish a label and complete JSON snapshot. The session suppresses echoes and applies remote snapshots outside local undo history. A Lamport clock orders edits; actor ID is the tie-breaker for concurrent snapshots. Pass a `dispatch` function when transport callbacks can arrive off the UI thread. `InMemoryNodeCollaborationHub` exists for tests and same-process editors.

## Shortcuts

Editing: Delete or Backspace removes, Ctrl D duplicates, Ctrl C and Ctrl V copy and paste, Ctrl Z undoes, Ctrl Shift Z or Ctrl Y redoes, Ctrl A selects all, Ctrl Shift I inverts the selection, Enter clears it, Shift A opens the add-node menu, Ctrl G groups, G toggles grid snapping, Ctrl P opens the command palette.

Navigation: Home frames everything, period frames the selection, + and - zoom, Tab cycles the selection, arrows nudge (Shift for a grid step), Ctrl 1-9 recalls a bookmark and Ctrl Shift 1-9 saves one.

Execution: F5 runs or continues, F6 steps, Shift F5 stops, F9 toggles breakpoints on the selection.

Mouse: drag the canvas to pan, middle-drag pans anywhere, scroll zooms toward the cursor, right-drag (or Shift/Ctrl-drag) box-selects, right-click opens the context menu, drag a port to connect.
