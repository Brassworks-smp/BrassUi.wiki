# State and lifecycle

How values flow into widgets, and how to clean up when a screen goes away. Members are listed on [[API-Base]]. Server-pushed state is on [[Networking-State]].

## BrassState

```kotlin
class BrassState<T>(initial: T) {
    var value: T
    fun onChange(listener: (T) -> Unit): () -> Unit
    fun update(transform: (T) -> T)
    fun <R> map(transform: (T) -> R): BrassState<R>
    fun <U, R> combine(other: BrassState<U>, combine: (T, U) -> R): BrassState<R>
    fun filter(predicate: (T) -> Boolean): BrassState<T>
    fun unbindAll()
}
```

A small observable value. `onChange` calls the listener straight away with the current value, then on every change, and returns a handle that removes it. Setting `value` to an equal value does nothing.

```kotlin
val volume = BrassState(0.8f)
val percent = volume.map { "${(it * 100).toInt()}%" }

BrassSlider(0f, 1f, volume.value).also { it.bind(volume) }
BrassLabel("").bind(percent)

volume.update { (it + 0.1f).coerceAtMost(1f) }
```

`BrassState` is for the render thread. From another thread, hop over first (`Window.enqueueRenderOperation { }` or `BrassNet.onUiThread { }`).

## Binding controls: BrassValue

Every control that holds a value implements `BrassValue<T>`:

```kotlin
interface BrassValue<T> {
    var value: T
    fun setSilently(value: T)
    fun onChange(listener: (T) -> Unit): () -> Unit
    fun bind(state: BrassState<T>): () -> Unit
}
```

`bind` keeps the control and the state in step both ways: the player changes the control, the state changes; code changes the state, the control moves. `setSilently` changes the control without firing listeners, for loading saved values.

| Control | Value type |
|---|---|
| `BrassToggle`, `BrassCheckbox` | `Boolean` |
| `BrassSlider`, `BrassNumberInput` | `Float` |
| `BrassTabSwitch`, `BrassNavRail`, `BrassScrollSelector` | `Int` (index) |
| `BrassTextInput` | `String` |
| `BrassKeybind` | `BrassKeyChord` |
| `BrassDropdown` | `String` (option id) |
| `BrassColorPicker` | `Color` |
| `BrassTextArea` | `String` |
| `BrassRadioGroup<T>` | `T?` |

```kotlin
class Settings {
    val particles = BrassState(true)
    val renderDistance = BrassState(12f)
}

BrassToggle().also { it.bind(settings.particles) }
BrassSlider(2f, 32f, 12f, step = 1f).also { it.bind(settings.renderDistance) }
settings.particles.onChange { save() }
```

## Lifecycle and cleanup

Elementa has no event for a component leaving the screen. brassui adds one:

```kotlin
fun UIComponent.disposeWith(action: () -> Unit): () -> Unit
```

The action runs once the component is no longer attached (checked every 30 frames), or when `BrassLifecycle.disposeNow(c)` / `disposeTree(root)` is called. Use it for every listener on something that outlives the screen:

```kotlin
body.disposeWith(BrassThemes.onChange { recolour() })
body.disposeWith(BrassNet.state<Int>("myshop.coins").onChange { coins.text = "$it" })
body.disposeWith { ticker.cancel() }
```

Bindings made with `bind(state)` are already disposed with the control.

Because a detached subtree loses its bindings, never remove a part of the UI to hide it. Switch it off instead (next section).

## Inert subtrees

`BrassInert` marks a subtree that stays attached but is switched off:

```kotlin
interface BrassInert { val inert: Boolean }
```

An inert subtree doesn't draw, doesn't take clicks or hover, doesn't run update functions, is skipped by Tab, culling and the layout audit, and keeps all its bindings. Inactive `BrassPages` pages, nav-stack levels under the top and a row's hidden action keys are inert. When you need to show and hide something yourself, a `BrassPages` with two pages is the simplest way.

An inert subtree never gets a mouse-leave event. Widgets that show hover cards check `BrassCull.visible(this)`, which is false under an inert ancestor.

## The frame clock

`BrassClock` gives every animation the same time step for a frame:

```kotlin
object BrassClock {
    var dt: Float      // seconds since the last frame
    var frame: Long    // frame counter
}
```

`BrassEased` is a float that eases toward a target, frame by frame:

```kotlin
private val glow = BrassEased(0f, speed = 12f)

override fun drawContent(m: UMatrixStack, x: Int, y: Int, w: Int, h: Int) {
    glow.target = if (isHovered()) 1f else 0f
    val g = glow.advance()
    BrassPaint.rect(m, x, y, x + w, y + h, Colors.withAlpha(Colors.UI_ACCENT, (g * 80).toInt()))
}
```

## Resetting between screens

`BrassUiSession.reset()` resets the per-frame globals (the ambient fade, the entrance phase, the frame clock and the requested cursor). Call it between screens built one after another in tests or harnesses.

## Finding components

`BrassTree` walks the component tree:

| Function | Returns |
|---|---|
| `isAttached(c)` | whether `c` is still connected to a window |
| `isDescendantOf(c, ancestor)` | whether `c` is inside `ancestor` |
| `rootOf(c)` | the window `c` is in |
| `ancestors(c)` | `c`'s parents, nearest first |
| `descendantsOfType(root, Type::class.java)` | every component of a type under `root` |

Use `isAttached` for lifetime checks. Elementa keeps a removed component's `parent` set, so `hasParent` alone can be wrong.
