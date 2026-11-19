# Screens and windows

Every brassui UI is a screen. This page covers the screen classes, the window inside them, what the keyboard does at screen level, and how screens open over each other. Full member lists are on [[API-Core]] and [[API-Surface]].

## BrassAppScreen: the standard screen

```kotlin
open class BrassAppScreen(
    title: String,
    subtitle: String? = null,
    val fit: Fit = Fit.FLOATING,
    maxWidth: Float = 520f,
    maxHeight: Float = 340f,
    backdrop: Color? = null,
) : BrassScreen(backdrop)
```

It is a `BrassScreen` holding one `BrassWindow`. Build your UI into `body`:

```kotlin
class WaypointsScreen : BrassAppScreen("Waypoints", subtitle = "Overworld", maxWidth = 420f, maxHeight = 280f) {
    init {
        val list = BrassScrollArea.list().constrain { width = 100.percent(); height = 100.percent() } childOf body
        waypoints.forEach { w -> list.add(BrassListRow(w.name, "${w.x}, ${w.y}, ${w.z}", BrassIcons.MARKER)) }
    }

    override fun onCloseRequested() {
        saveWaypoints()
        super.onCloseRequested()
    }
}
```

| Member | Meaning |
|---|---|
| `frame: BrassWindow` | the window |
| `body: UIContainer` | the window's content area, already inset by `BrassSpacing.PAD` (8) on every side |
| `frame.content` | the same area without the padding, for full-bleed layouts |
| `resizeWindow(w, h)` | resize the window from code (the reference screens use it to test narrow sizes) |
| `onCloseRequested()` | called by the close key and Escape; the default closes the screen |
| `MARGIN` | 16: the window never comes closer than this to the screen edge |

`Fit` decides how the window sits on the screen:

| Fit | Behaviour |
|---|---|
| `FLOATING` | a centred window, at most `maxWidth` by `maxHeight`, that the player can drag, resize, maximise and collapse; kept on screen when the game window shrinks |
| `FILL` | fills the screen edge to edge, no window controls; for hosts where the OS window is already the frame |

Sizes: dialogs and tools are usually 300 to 420 wide, managers 460 to 520. Make sure the layout still works at 300 by 240.

## BrassScreen: the base

```kotlin
open class BrassScreen(backdropColor: Color? = null) : WindowScreen(...)
```

Use `BrassScreen` directly only for a screen without a window, such as a full-screen map or a HUD-style overlay. Put content into `background`.

| Member | Meaning |
|---|---|
| `background` | the container your content goes in |
| `backdropColor` | the colour behind everything; null is the theme's solid background; `BrassScreen.SEE_THROUGH` lets the world show through |
| `escapeClosesToGame` | true by default: Escape closes straight back to the game (see below) |
| `over(screen, dim)` | open this screen above another screen, which keeps drawing beneath |
| `goBack()` | close: back to the screen it was opened over, or to the game |
| `under` | the screen this one was opened over |
| `frameHook` | a static callback after every frame, used by the desktop test harness |

The screen also handles the theme, the custom cursor, tooltips, toasts, the entrance cascade, keyboard focus and the developer shortcuts.

## Opening and closing

```kotlin
Minecraft.getInstance().setScreen(WaypointsScreen())
```

Escape closes one thing at a time:

1. a focused text field loses focus;
2. keyboard focus (the focus ring) is cleared;
3. the topmost popup, menu or dialog closes, unless it opted out of Escape;
4. the screen closes.

Since 2.9 the screen closes to the game without opening the pause menu. The close waits one frame, so the Escape key isn't seen again by the game. Set `escapeClosesToGame = false` to get UniversalCraft's plain `onClose()` behaviour instead.

### Screens over screens

Opening a screen from another screen (settings from a map, a detail view from a list) should come back to where the player was:

```kotlin
val previous = Minecraft.getInstance().screen
Minecraft.getInstance().setScreen(WaypointEditor(waypoint).over(previous))
```

The screen beneath keeps drawing behind a see-through backdrop (`over(screen, dim = SEE_THROUGH)`), and Escape or the close key returns to it through the platform. Without `over`, closing goes back to the game.

For moving between views inside one screen, use pages or a nav stack instead; see [[Navigation-and-Motion]].

## BrassWindow

```kotlin
class BrassWindow(
    title: String,
    subtitle: String? = null,
    onClose: () -> Unit = {},
    titleBarH: Int = 20,
    controls: Boolean = true,
    minW: Float = 260f,
    minH: Float = 160f,
) : BrassFrameBase(...)
```

`BrassAppScreen` makes one for you. The window has:

- a title bar with the title and a dimmer subtitle, which drags the window;
- minimise (collapse), maximise and close keys when `controls` is true;
- double-click on the title bar to maximise or restore;
- resize edges and corners, with the matching cursor;
- an open and close animation;
- a minimum size of `minW` by `minH`.

When a window is focused, these keys work:

| Key | Action |
|---|---|
| F11 | maximise or restore |
| Ctrl+M | collapse or expand |
| Ctrl+W | close |

Window positions are stored as fractions of the screen (`BrassBounds`), so a window dragged to one size stays proportionally placed when the game window is resized.

## Developer shortcuts

On every `BrassScreen`:

| Key | Tool |
|---|---|
| Ctrl+Shift+D | the layout inspector |
| Ctrl+Shift+L | the layout audit |
| Ctrl+Shift+S | a transparent screenshot of the UI |

See [[Dev-Tools]].

## Layers

Floating things sit in ranked layers, so a dialog is always above the content and a menu is above the dialog it came from:

| Rank | What lives there |
|---|---|
| `CONTENT` | the window and everything in it |
| `POPUP` | `BrassPopup` sub-windows |
| `MODAL` | `BrassModal` dialogs |
| `TRANSIENT` | context menus, dropdown menus, the command palette |
| `OVERLAY` | toasts |

Within a rank, the most recently opened is on top. `BrassLayers.raise(root, layer)` and `BrassLayers.topmost(root)` work with them directly; normally `show(...)` takes care of it. See [[Dialogs-and-Overlays]].
