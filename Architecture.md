# Architecture

brassui sits on [Elementa](https://github.com/EssentialGG/Elementa), the constraint-based UI library from Essential. Elementa gives you a component tree and a placement language. brassui gives that tree a look, a theme, and widgets that know not to clip themselves.

## The widget tree

Everything is an Elementa component. `BrassWidget` extends `UIComponent`, and every control is a subclass. A subclass implements one drawing method, `drawContent`, handed the pixel bounds and the live animated colours. The base owns the keycap render, hover/press transitions, entrance animation, and hit testing.

```kotlin
class Badge(var text: String) : BrassWidget() {
    override fun drawContent(m: UMatrixStack, x: Int, y: Int, w: Int, h: Int) {
        BrassFont.draw(m, this, text, x + 4f, y + 4f, textColor, true)
    }
}
```

## The keycap render

A resting control is a flat fill, a one-pixel inner border, a one-pixel outer ring, and a two-to-three-pixel bottom edge (a soft shadow plus a coloured lip). That bottom edge reads as a physical key sitting above the page. `flat` drops the ring and lip; `rounded` swaps to a rounded rect. Every colour on the cap eases toward its target each frame, so hover, selection, and accent changes glide.

## Scissor and the bleed

Anything that scrolls uses `ScissorEffect`, which clips in real framebuffer pixels. The keycap's ring and lip draw *outside* the nominal bounds, so a capped control flush against a scroll edge would get its lip sliced off. The layout primitives reserve a bleed: one pixel on sides and top, four at the bottom where the lip lives. This is why you reach for `BrassScrollArea` and `BrassPanel` instead of a bare container.

## Colour is a role, not a value

No widget stores a hex. `Colors` exposes roles like "the fill of an interactive control", and each role forwards to the live theme. Assign `Colors.theme` and the whole kit follows, animating.

```kotlin
Colors.theme = BrassTheme.DARK   // widgets ease over to it
```

Never capture a role into a value at construction time. Hold it as a lambda and resolve it inside your draw, or it will not retint on a theme change.

## The platform seam

Core is pure Kotlin and Elementa. It cannot see the game, which is what lets the desktop gallery run the same widgets with no Minecraft under them. Anything that needs the game (items, entities, heads, framebuffer reads) is an interface a host binds at startup. Off game, a widget falls back to a placeholder instead of crashing. `BrassPlatform` is the seam for rendering, `BrassDemoCapture` for screenshots.

## The capture pipeline

Each widget can declare a `BrassDemo` beside itself. The demo browser stages it live, you interact, and the shutter reads back the widget's exact rectangle from the framebuffer. Capturing the real screen matters because scissor clips are computed in screen pixels. A still run collapses to a PNG; a moving one becomes a GIF.
