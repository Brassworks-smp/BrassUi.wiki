# Platform seams

`core` never imports Minecraft. Everything that needs the game goes through an interface that each host implements and binds at startup. This is what lets the same widgets run in game and on the desktop, and it's what you implement to run brassui on another loader. Members are on [[API-Platform]], [[API-Net]] and [[API-Demo]].

| Seam | Covers | NeoForge | Desktop |
|---|---|---|---|
| `BrassPlatform` | cursors, items, entities, player faces, blocks, effects, native drawing, screens beneath | `NeoForgePlatform` | `DesktopPlatform` (cursors only) |
| `BrassNetTransport` + `BrassAuthorizer` | networking | `NeoForgeBrassNetTransport`, `NeoForgeAuthorizer` | `LocalBrassNetTransport`, `BrassAuthorizers.byOpLevel` |
| `BrassDemoCapture` | screenshots and GIFs | `NeoForgeDemoCapture` | `DesktopDemoCapture` |
| `BrassMessages.Translator` | error message translation | Minecraft language files | built-in English |
| `BrassDemoHost` | what the gallery screen needs | `NeoForgeDemoHost` | `DesktopDemoHost` |

An unbound seam degrades: game content draws a placeholder, networking answers `net.unavailable`, capture tools say they're unavailable. Nothing crashes.

## BrassPlatform

```kotlin
interface BrassPlatform {
    val renderVersion: ElementaVersion get() = ElementaVersion.V8
    fun setCursor(kind: BrassCursor.Kind)
    fun drawItem(matrixStack: UMatrixStack, itemId: String, x: Float, y: Float, size: Float, count: Int = 1, alpha: Float = 1f): Boolean
    fun itemName(itemId: String): String?
    fun itemTooltip(itemId: String): List<Pair<String, Color>>? = null
    fun maxStackSize(itemId: String): Int = 64
    fun drawEntity(matrixStack: UMatrixStack, entityId: String, x: Float, y: Float, width: Float, height: Float, yaw: Float, pitch: Float, alpha: Float = 1f): Boolean
    fun entityName(entityId: String): String?
    fun drawPlayerFace(matrixStack: UMatrixStack, player: String, x: Float, y: Float, size: Float, alpha: Float = 1f): Boolean
    fun drawBlockModel(matrixStack: UMatrixStack, blockId: String, x: Float, y: Float, size: Float, yaw: Float, pitch: Float, alpha: Float = 1f): Boolean
    fun blockName(blockId: String): String? = null
    fun drawEffectIcon(matrixStack: UMatrixStack, effectId: String, x: Float, y: Float, size: Float, alpha: Float = 1f): Boolean
    fun effectName(effectId: String): String? = null
    fun drawNative(matrixStack: UMatrixStack, x: Float, y: Float, width: Float, height: Float, alpha: Float = 1f, clip: Boolean = true, depth: Boolean = true, draw: BrassNativeDraw): Boolean
    fun flushText() {}
    fun drawScreenUnder(screen: Any, matrixStack: UMatrixStack, partialTicks: Float): Boolean = false
    fun showScreen(screen: Any): Boolean = false

    companion object {
        var current: BrassPlatform?
        fun bind(platform: BrassPlatform)
        val available: Boolean
    }
}
```

Each draw function returns false when it couldn't draw, and the widget falls back to a placeholder. Content is named by string ids (`"minecraft:diamond"`), so `core` never needs game classes.

| Function | Used by |
|---|---|
| `setCursor` | `BrassCursor`: widgets request a cursor each frame, the screen applies it |
| `drawItem`, `itemName`, `itemTooltip`, `maxStackSize` | `BrassItem`, inventory grids, quest rewards |
| `drawEntity`, `entityName` | `BrassEntity` |
| `drawPlayerFace` | `BrassPlayerHead` with `Source.GAME` |
| `drawBlockModel`, `blockName` | `BrassBlockPreview` |
| `drawEffectIcon`, `effectName` | `BrassEffectIcon` |
| `drawNative` | `BrassCanvas`, and anything drawn with the game's renderer inside a box |
| `flushText` | flushing batched game text before brassui draws over it |
| `drawScreenUnder`, `showScreen` | `BrassScreen.over(...)` and `goBack()` |
| `renderVersion` | the Elementa render version (V8 on 1.21, V11 on 26.x) |

## Binding at startup

The NeoForge mod binds everything during client setup and payload registration, so mods depending on brassui do nothing. A new host does it once, before any screen opens:

```kotlin
BrassPlatform.bind(MyPlatform())
BrassDemoCapture.bind(MyCapture())
BrassNet.bind(MyTransport(), MyAuthorizer())
BrassMessages.translator = BrassMessages.Translator { code, args -> MyI18n.error(code, args) }
myActionSetClassNames.forEach { BrassActionSets.load(it) }
```

## A minimal platform

Only cursors are required to run every widget; return false from the rest and they draw placeholders:

```kotlin
class MinimalPlatform(private val window: Long) : BrassPlatform {
    private val cursors = BrassCursor.Kind.values().associateWith { kind ->
        GLFW.glfwCreateStandardCursor(when (kind) {
            BrassCursor.Kind.TEXT -> GLFW.GLFW_IBEAM_CURSOR
            BrassCursor.Kind.HAND -> GLFW.GLFW_HAND_CURSOR
            BrassCursor.Kind.CROSSHAIR -> GLFW.GLFW_CROSSHAIR_CURSOR
            BrassCursor.Kind.RESIZE_H -> GLFW.GLFW_HRESIZE_CURSOR
            BrassCursor.Kind.RESIZE_V -> GLFW.GLFW_VRESIZE_CURSOR
            else -> GLFW.GLFW_ARROW_CURSOR
        })
    }

    override fun setCursor(kind: BrassCursor.Kind) = GLFW.glfwSetCursor(window, cursors.getValue(kind))
    override fun drawItem(matrixStack: UMatrixStack, itemId: String, x: Float, y: Float, size: Float, count: Int, alpha: Float) = false
    override fun itemName(itemId: String): String? = null
    override fun drawEntity(matrixStack: UMatrixStack, entityId: String, x: Float, y: Float, width: Float, height: Float, yaw: Float, pitch: Float, alpha: Float) = false
    override fun entityName(entityId: String): String? = null
    override fun drawPlayerFace(matrixStack: UMatrixStack, player: String, x: Float, y: Float, size: Float, alpha: Float) = false
    override fun drawBlockModel(matrixStack: UMatrixStack, blockId: String, x: Float, y: Float, size: Float, yaw: Float, pitch: Float, alpha: Float) = false
    override fun drawEffectIcon(matrixStack: UMatrixStack, effectId: String, x: Float, y: Float, size: Float, alpha: Float) = false
    override fun drawNative(matrixStack: UMatrixStack, x: Float, y: Float, width: Float, height: Float, alpha: Float, clip: Boolean, depth: Boolean, draw: BrassNativeDraw) = false
}
```

This is close to what the desktop app binds.

## Capture

```kotlin
interface BrassDemoCapture {
    fun grab(x: Float, y: Float, width: Float, height: Float): BufferedImage?
    fun writePng(name: String, image: BufferedImage): String?
    fun writeGif(name: String, frames: List<BufferedImage>, fps: Int): String?
    fun release() {}
}
```

`grab` reads a rectangle of the frame that was just drawn, in GUI units, from the real framebuffer; it must be called after drawing. The demo browser, the showcase capture and the desktop harness all go through it.

## Porting to another loader

1. Make a module like `mod/` that depends on `core` and `demo` and bundles Elementa and UniversalCraft for that loader.
2. Implement `BrassPlatform` with that loader's item, entity and screen APIs.
3. Implement `BrassNetTransport` over the loader's custom payloads (six payloads; see [[Networking-Wire-Format]] and [[Networking-Transports]]) and an authorizer for its permission system.
4. Find `@BrassActionSet` classes the loader's way and call `BrassActionSets.load` for each, on both sides.
5. Optionally implement `BrassDemoCapture` and a translator.
6. Bind them all during client setup, before any screen opens.

The NeoForge sources under `mod/src/main/kotlin/net/swzo/brass/ui/neoforge/` are the reference implementation ([[API-NeoForge]]).
