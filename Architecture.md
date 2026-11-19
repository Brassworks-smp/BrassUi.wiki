# Architecture

brassui sits on [Elementa](https://github.com/EssentialGG/Elementa), Essential's constraint-based UI library. Elementa provides the component tree and the placement language ([[Elementa]] covers it). brassui adds the look, the theme, and widgets that leave room for their own borders.

## The widget base

Every control extends `BrassWidget`, which extends Elementa's `UIComponent`. A subclass implements one method, `drawContent`, and gets the pixel bounds; the base handles the keycap, the eased hover and press colours, the entrance animation, disabling with a reason, keyboard focus and opacity.

```kotlin
class Badge(var text: String) : BrassWidget() {
    override fun drawContent(m: UMatrixStack, x: Int, y: Int, w: Int, h: Int) {
        BrassFont.draw(m, this, text, x + 4f, y + 4f, textColor, true)
    }
}
```

`textColor` and the other animated colours ease toward their targets every frame, so hover, selection and theme changes glide.

What a widget's own background looks like is its `chrome`: `KEYCAP` (the default), `FLAT`, `ROUNDED` or `NONE`. Its tint is a `BrassAccent`.

## The keycap and the bleed

A resting keycap is a flat fill, a 1-pixel inner border, a near-black outer ring and a bottom lip made of a soft shadow and a coloured edge. The lip makes it read as a key standing above the page.

The ring and lip draw outside the widget's nominal bounds: 1 pixel on the sides and top (`BLEED_X`, `BLEED_TOP`) and 4 pixels below (`BLEED_BOTTOM`). Anything that clips with a `ScissorEffect` clips in real framebuffer pixels, so a key flush against a scroll edge would lose its lip. The layout containers reserve the bleed, which is why you use `BrassScrollArea`, `BrassVBox` and `BrassPanel` instead of bare containers.

All filled shapes go through `BrassPaint`, and the card and keycap chrome live in `BrassCard` and `BrassKeycap`. `BrassPaint.selection` is the one selected-row look.

## Colour is a role

No widget stores a colour value. `Colors` exposes roles such as `UI_TEXT` or `UI_ACCENT`, and each forwards to the live theme. `BrassThemes.apply("ocean")` changes the theme and every widget eases over to it. See [[Theming]].

## Inert subtrees, lifecycle and culling

Elementa has no teardown and no notion of "attached but switched off", so brassui adds both:

- `BrassInert` marks a subtree that stays attached but is switched off: an inactive page, a nav-stack level under the top, a row's hidden action keys. Inert subtrees don't draw, don't take input, and are skipped by focus, culling and the layout audit.
- `BrassLifecycle` disposes bindings when a component is removed. A detached subtree loses its bindings within about half a second, which is why pages are made inert instead of detached.
- `BrassCull` skips widgets that are off screen or under an inert ancestor.

`BrassState<T>` is the small observable widgets bind to (`bind(state)`, `onChange`, `map`, `combine`). It is used only on the render thread.

## The platform seams

`core` never imports Minecraft. Anything that needs the game is an interface in `core` that each host implements and binds at startup:

| Seam | What it covers | In game | On desktop |
|---|---|---|---|
| `BrassPlatform` | cursors, items, entities, heads, blocks, effects, native drawing, GUI scale, screens beneath | `NeoForgePlatform` | `DesktopPlatform` (cursors only) |
| `BrassNetTransport` | networking | `NeoForgeBrassNetTransport` | `LocalBrassNetTransport`, in process |
| `BrassDemoCapture` | screenshots and GIFs | `NeoForgeDemoCapture` | `DesktopDemoCapture` |
| `BrassModelRenderer` | posed 3D models | optional | none |
| `BrassDemoHost` | what the gallery needs from its host | `NeoForgeDemoHost` | `DesktopDemoHost` |

An unbound seam degrades instead of crashing: game content draws a placeholder and networking reports `net.unavailable`. That is what lets the gallery, the examples and the reference screens run on the desktop with no game. Supporting another loader means implementing each seam once.

## Packaging

The mod jar contains the `core` and `demo` classes directly and carries Elementa, UniversalCraft and the relocated BSON library as jar-in-jar libraries. NeoForge puts each jar-in-jar library in its own Java module, and two modules exporting the same package crash the game at startup. That happened with Cobblemon, which also bundles `org.mongodb:bson`, so brassui ships its copy as `net.swzo.brass.vendor.bson`.

The mod is built for Minecraft 1.21.1 and 26.1 with Stonecutter. Only the `mod` module differs per version; `core` and `demo` are built once and run unchanged on both, because Elementa's API is binary compatible across the two renderers.

## The capture pipeline

Each widget declares a `BrassDemo` in its companion object. The demo browser stages it, you interact with it, and the shutter reads the widget's exact rectangle back from the framebuffer. Reading the real screen matters because scissor clips are computed in screen pixels and an offscreen copy would cut them wrong. [[Dev-Tools]] covers the capture tools and the scripted capture that produced this wiki's images.
