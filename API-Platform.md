# Platform API

The platform seam, cursors, native drawing and model rendering. Generated from the brassui 2.17.1 sources: every public class, constructor, property and function, with its doc comment. Guides that explain how to use these are linked from [[API-Reference]].

Packages: `net.swzo.brass.ui.kit.platform`

Contents: [BrassCursor](#brasscursor) · [BrassNativeDraw](#brassnativedraw) · [BrassPlatform](#brassplatform)

## BrassCursor

```kotlin
object BrassCursor
```

The mouse cursor the UI wants this frame.
**Why requests rather than direct sets**
Widgets draw in tree order, and several can be under the cursor at once - a button inside a panel
inside a resizable window. If each set the cursor directly, the last one to draw would win, which
is the *bottom* of the stack rather than the thing the user is actually pointing at.
So a widget **requests** a cursor while it is hovered, the highest-priority request wins, and the
screen applies it once per frame in `apply`. Resize handles outrank buttons, buttons outrank text,
and everything outranks the arrow - which matches what the user is aiming at when regions overlap.
The actual cursor change is a platform call (GLFW, via the game window handle), so it goes through
`BrassPlatform`. With no platform bound this degrades to doing nothing.

- `fun request(kind: Kind)`
- `fun apply()`
- `fun forget()`

### BrassCursor.Kind

```kotlin
enum class Kind
```

Values: `ARROW`, `TEXT`, `HAND`, `MOVE`, `CROSSHAIR`, `RESIZE_H`, `RESIZE_V`, `RESIZE_NWSE`, `RESIZE_NESW`

## BrassNativeDraw

```kotlin
fun interface BrassNativeDraw
```

A callback that paints with the game's own renderer, for `BrassPlatform.drawNative`.
**Why handle is untyped**
The thing being handed over is Minecraft's `GuiGraphics`, and the whole design of `BrassPlatform` is
that the toolkit never names a Minecraft type - that is what lets `brassui` compile and run without
the game, and what lets a second loader be added by writing one class instead of touching every
widget. So the seam passes it as `Any` and the platform module casts it back.
Callers do **not** write that cast by hand. The platform module ships a typed builder that does it
once, so the modder-facing call reads:
```kotlin
brassCanvas { g, w, h -> g.blit(TEXTURE, 0, 0, 0f, 0f, w.toInt(), h.toInt(), 64, 64) }
```
The cast is safe by construction: only the platform that produces the handle can consume it, and
a bad one is caught by the `runCatching` around every native draw rather than taking the screen
down.

- `fun draw(handle: Any, width: Float, height: Float)`

## BrassPlatform

```kotlin
interface BrassPlatform
```

The seam between `brassui` and Minecraft.
The toolkit is deliberately free of Minecraft imports: it draws through Elementa and UniversalCraft
and knows nothing about items, sounds or the game window. A few things genuinely need the game
though - setting the mouse cursor, drawing an item stack - so those are declared here as an
interface and **implemented by the platform module** (`platform-neoforge` today, a Fabric module
later) which binds itself at startup:
```kotlin
BrassPlatform.bind(NeoForgePlatform)
```
That keeps the toolkit loader- and version-independent: adding a new loader means writing one
implementation of this interface, not touching a widget. Every call site treats an unbound platform
as "feature unavailable" rather than an error, so the UI still works standalone - cursors stay as
the arrow and item slots draw empty.

- `val renderVersion: ElementaVersion get()`<br>The Elementa rendering opt-in `BrassScreen``BrassScreen` draws under (see `WindowScreen`'s version arg). It is platform-specific because it depends on the game's renderer: MC 1.21.x's immediate-mode GUI is served correctly by V8, but MC 26.x's retained-mode renderer needs V9's `URenderPipeline` path and V10's `BlendState.ALPHA` compositing (without them, anything translucent composites wrong and shows the game straight through). Defaults to V8 so 1.21.x and the off-game desktop app are unchanged; the 26.x platform overrides it to the latest.
- `fun setCursor(kind: BrassCursor.Kind)`
- `fun drawItem(matrixStack: UMatrixStack, itemId: String, x: Float, y: Float, size: Float, count: Int = 1, alpha: Float = 1f): Boolean`
- `fun itemName(itemId: String): String?`
- `fun itemTooltip(itemId: String): List<Pair<String, Color>>?`
- `fun maxStackSize(itemId: String): Int`
- `fun drawEntity(matrixStack: UMatrixStack, entityId: String, x: Float, y: Float, width: Float, height: Float, yaw: Float, pitch: Float, alpha: Float = 1f): Boolean`
- `fun entityName(entityId: String): String?`
- `fun drawPlayerFace(matrixStack: UMatrixStack, player: String, x: Float, y: Float, size: Float, alpha: Float = 1f): Boolean`
- `fun drawBlockModel(matrixStack: UMatrixStack, blockId: String, x: Float, y: Float, size: Float, yaw: Float, pitch: Float, alpha: Float = 1f): Boolean`
- `fun blockName(blockId: String): String?`
- `fun drawEffectIcon(matrixStack: UMatrixStack, effectId: String, x: Float, y: Float, size: Float, alpha: Float = 1f): Boolean`
- `fun effectName(effectId: String): String?`
- `fun drawNative(matrixStack: UMatrixStack, x: Float, y: Float, width: Float, height: Float, alpha: Float = 1f, clip: Boolean = true, depth: Boolean = true, draw: BrassNativeDraw): Boolean`
- `fun flushText()`<br>Flush any text the game has queued but not yet drawn. Minecraft batches glyphs into a buffer source and renders them when the batch ends, not at the call site - so a label "drawn" early in a frame can land on the screen *after* quads drawn much later, and its drop shadow ends up over them. Anything that must sit above all prior text calls this first (see `BrassTooltip`). A platform with no such batching can leave it a no-op.
- `fun drawScreenUnder(screen: Any, matrixStack: UMatrixStack, partialTicks: Float): Boolean`<br>Draws another of the platform's screens (`screen`: the one a `BrassScreen` opened over) as it draws itself, beneath the current one. False when it can't.
- `fun showScreen(screen: Any): Boolean`<br>Shows one of the platform's screens again (the one a screen opened over). False when it can't.

Called on `BrassPlatform` itself:

- `var current: BrassPlatform?`
- `fun bind(platform: BrassPlatform)`
- `val available: Boolean get()`
