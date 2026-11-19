# Writing your own widget

When nothing in [[Widgets]] fits, extend `BrassWidget`. You draw one thing; the base handles the keycap, hover and press colours, the entrance animation, disabling with a reason, focus, opacity and theme changes. Members are on [[API-Base]] and [[API-Paint]].

## A complete example

This is `StockMeter` from the market example on [[Examples]]: a row of bars showing a fraction, easing when it changes and turning amber and red when it runs low.

```kotlin
class StockMeter(var fraction: () -> Float) : BrassWidget() {

    private val shown = BrassEased(fraction().coerceIn(0f, 1f), speed = 10f)

    init {
        chrome = BrassChrome.NONE
        constrain { height = 9.pixels() }
    }

    override fun drawContent(m: UMatrixStack, x: Int, y: Int, w: Int, h: Int) {
        shown.target = fraction().coerceIn(0f, 1f)
        val f = shown.advance()
        val bars = BARS
        val gap = 1
        val bw = ((w - gap * (bars - 1)) / bars).coerceAtLeast(1)
        val lit = Math.round(f * bars)
        val color = when {
            f < 0.15f -> Colors.DANGER
            f < 0.4f -> Colors.WARN
            else -> Colors.UI_ACCENT
        }
        for (i in 0 until bars) {
            val bx = x + i * (bw + gap)
            val c = if (i < lit) color else Colors.UI_INNER_BORDER
            BrassPaint.rect(m, bx, y, bx + bw, y + h, c)
        }
    }

    companion object : BrassDemoSource {
        private const val BARS = 12

        override fun demo() = BrassDemo("stock-meter", "Stock meter", 120f, 9f) { StockMeter { 0.6f } }
    }
}
```

What it shows:

- The value is a function (`fraction: () -> Float`), read every frame, so the widget always shows the current value without being told to refresh.
- Colours are read from `Colors` inside `drawContent`, so a theme change applies on the next frame.
- `BrassEased` makes changes glide instead of jump.
- `chrome = BrassChrome.NONE` turns off the keycap, because this widget paints its own background.
- Every quad goes through `BrassPaint` on whole pixels.

## drawContent

```kotlin
protected abstract fun drawContent(m: UMatrixStack, x: Int, y: Int, w: Int, h: Int)
```

`x`, `y`, `w`, `h` are the widget's box in whole GUI pixels, already rounded. The base has drawn the chrome (keycap or not) before calling you. These are available while drawing:

| Member | Meaning |
|---|---|
| `textColor` | the current text colour, eased between rest, hover, disabled and selected |
| `accent` | the widget's `BrassAccent`; its colours are on the accent object |
| `active` | false after `disable(reason)` |
| `selected`, `selectable` | the selected state; a selected keycap uses the accent colours |
| `isHovered()` | Elementa's hover test |
| `opacity` | multiply your alpha by this if you fade things yourself |

## Chrome

`chrome` decides what the base draws behind your content:

| `BrassChrome` | Looks like |
|---|---|
| `KEYCAP` (default) | the raised key: fill, border, ring and bottom lip |
| `FLAT` | fill and border, no lip |
| `ROUNDED` | a rounded rectangle |
| `NONE` | nothing; you draw everything |

A keycap draws outside its box: 1 pixel on the sides and top (`BLEED_X`, `BLEED_TOP`) and 4 below (`BLEED_BOTTOM`). Containers that clip leave room for that; if you place a keycap widget yourself near the edge of a clipped area, leave the room too.

## Painting

`BrassPaint` is the way to fill shapes:

| Call | Draws |
|---|---|
| `rect(m, x1, y1, x2, y2, color)` | a filled rectangle (Int or Float coordinates) |
| `rectSnapped(...)` | a rectangle snapped to whole pixels |
| `border(m, x1, y1, x2, y2, color, thickness)` | an outline inside the box |
| `ringAround(...)`, `ringUnder(...)` | an outline outside the box, or under it |
| `band(...)` | the area between two rectangles |
| `selection(m, x1, y1, x2, y2, alpha)` | the selected-row look |
| `fade(color, a)` | a colour with its alpha multiplied |
| `QuadBatch(m)` | many rectangles in one draw call, then `flush()` |

`BrassCard` paints card chrome (`draw`, `panel`, `header`, `flat`, track shapes for sliders, `grip` for scrollbars). `BrassKeycap.draw` paints a key. `BrassFont.draw` paints text. `BrassIcons.draw` paints an icon. `BrassTag.drawPill` paints a tag. `BrassWire.draw` paints the node-editor wire for anything that connects two points.

If your widget has a selected row, use `BrassPaint.selection` so it looks like every other selected row, and start the row's text at least 4 pixels to the right of the bar.

## Input

Use Elementa's listeners for the mouse, and `clickable = true` to get the hand cursor and press animation:

```kotlin
init {
    clickable = true
    onMouseClick { e -> if (active && e.mouseButton == 0) toggle() }
    onMouseScroll { e -> step(if (e.delta > 0) 1 else -1) }
}
```

For keyboard support implement `BrassFocusable` (see [[Keyboard-and-Focus]]). For a different cursor, call `BrassCursor.request(BrassCursor.Kind.MOVE)` during draw while it applies.

## Holding a value

Controls that hold a value implement `BrassValue<T>` so they can `bind` to a `BrassState`. The kit's controls use a small holder internally; the simplest version:

```kotlin
class Rating(initial: Int) : BrassWidget(), BrassValue<Int> {
    private val listeners = ArrayList<(Int) -> Unit>()
    private var current = initial

    override var value: Int
        get() = current
        set(v) { if (current != v) { current = v; listeners.forEach { it(v) } } }

    override fun setSilently(value: Int) { current = value }
    override fun onChange(listener: (Int) -> Unit): () -> Unit { listeners += listener; listener(value); return { listeners -= listener } }
    override fun bind(state: BrassState<Int>): () -> Unit {
        val a = state.onChange { value = it }
        val b = onChange { state.value = it }
        return { a(); b() }.also { disposeWith(it) }
    }

    override fun drawContent(m: UMatrixStack, x: Int, y: Int, w: Int, h: Int) {
        for (i in 0 until 5) {
            BrassIcons.draw(m, if (i < value) BrassIcons.STAR else BrassIcons.STAR_OUTLINE, x + i * 10f, y.toFloat(), 8f, Colors.UI_ACCENT)
        }
    }
}
```

## Animation

- Use `BrassEased` for values that glide toward a target, and `BrassClock.dt` for anything time-based. Don't keep your own timers.
- Set `entranceEnabled = false` for widgets that are created many times a second (rebuilt rows, live values), so they don't replay the entrance.
- For moving between views, reuse `BrassMotion` ([[Navigation-and-Motion]]).

## Drawing only what is visible

Elementa already skips components that are off screen. If your widget paints many pieces itself (rows, cells, nodes), skip the ones outside the visible area with `BrassCull.clipOf(this)` and `BrassCull.rectVisible(clip, ...)`. `BrassVirtualList` does this for you if your widget is a list.

## Giving it a demo

A `companion object : BrassDemoSource` returning a `BrassDemo` makes the widget show up in the demo browser and the capture tools:

```kotlin
class BrassDemo(
    val name: String,       // the id: -Dui.demo=<name>
    val title: String,
    val width: Float,
    val height: Float,
    val card: Boolean = true,
    val fitCard: Boolean = false,
    val shrinkToFit: Boolean = false,
    val worldRequired: Boolean = false,
    val build: () -> UIComponent,
)
```

Widgets in `core` are listed in `BrassDemos.ALL`; add yours there to see it in the gallery's Demos section and on the [[Widgets]] page captures.

## Checklist

- Colours from `Colors` roles, read during draw.
- Whole-pixel geometry, painted with `BrassPaint`.
- Keycap bleed respected, or `chrome = BrassChrome.NONE`.
- Disabled state (`active`) looks disabled and ignores input.
- Keyboard reachable if it is interactive.
- A demo, and a pure-JVM test for any maths it does.
