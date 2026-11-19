# Paint API

Cards, keycaps, the selection look, swatches and wires. Generated from the brassui 2.17.1 sources: every public class, constructor, property and function, with its doc comment. Guides that explain how to use these are linked from [[API-Reference]].

Packages: `net.swzo.brass.ui.kit.paint`

Contents: [BrassCard](#brasscard) · [BrassKeycap](#brasskeycap) · [BrassPaint](#brasspaint) · [BrassSwatch](#brassswatch) · [BrassWire](#brasswire)

## BrassCard

```kotlin
object BrassCard
```

The card chrome every surface in the toolkit is built from - windows, popups, tables, panels.
A card is a drop shadow, a near-black outer ring, a panel fill and a 1-px inner border. Having it
in one place is what keeps a table looking like it belongs to the same UI as the window containing
it; previously each surface open-coded its own stack of fills and they had drifted apart.
**Stacked headers**
`header` draws a second card **sharing the body card's top edge**, so the two read as one card
resting on another rather than as a strip painted inside a single panel. The shared top edge is
the whole trick: the header's ring runs along the same line as the body's, and only its bottom
edge and lip separate them.

- `fun draw(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, shadow: Boolean = true, alpha: Float = 1f)`
- `fun drawInto(batch: BrassPaint.QuadBatch, x1: Float, y1: Float, x2: Float, y2: Float, shadow: Boolean = true, alpha: Float = 1f, outline: Float = 1f)`
- `fun dropShadow(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, alpha: Float = 1f)`
- `fun panel(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, fill: Color = FILL, border: Color = Colors.UI_INNER_BORDER, alpha: Float = 1f)`<br>Same rings and fill as `draw`, but entirely inside the bounds so a scissor cannot shave the ring.
- `fun miniKeycap(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, hot: Boolean)`
- `fun header(m: UMatrixStack, x1: Float, y1: Float, x2: Float, height: Float, inset: Float = 0f, accentSeam: Boolean = true, alpha: Float = 1f)`
- `fun headerInto(batch: BrassPaint.QuadBatch, x1: Float, y1: Float, x2: Float, height: Float, inset: Float = 0f, accentSeam: Boolean = true, alpha: Float = 1f, outline: Float = 1f)`
- `fun border(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, c: Color)`
- `fun flat(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, fill: Color? = null, seam: Color? = null, contained: Boolean = false)`<br>Ring-only card with an optional brass `seam`; pass `contained` when a scissor would shave the ring.
- `fun trackShell(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, track: Color = Colors.UI_ELEMENT_BG)`
- `fun trackBlock(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, bx1: Float, bx2: Float, fill: Color = Colors.BRASS_600, lit: Color = Colors.BRASS_400)`
- `fun trackBorder(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float)`<br>The card's 1-px border, drawn last so the fill can never spill over it.
- `fun filledTrack(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, fraction: Float, fill: Color = Colors.BRASS_600, lit: Color = Colors.BRASS_400, track: Color = Colors.UI_ELEMENT_BG)`
- `fun grip(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, glow: Float = 0f)`

## BrassKeycap

```kotlin
object BrassKeycap
```

The toolkit's raised **keycap** chrome, in one place: a flat fill, a 1-px inner border on all four
sides, a 1-px outer ring just outside it, and a 2–4-px bottom edge (a soft shadow plus a coloured or
dark lip) so the control reads as a physical pixel button sitting above the surface.
**Why this is extracted**
This is the exact fill/border/ring/lip stack that used to live privately inside
`drawContent` and *define* the toolkit's look. Pulling it out
lets a composite that paints its own keycap-shaped regions - the node editor's node headers, its port
nubs and its inline controls - draw the **identical** keycap rather than re-deriving a lookalike that
would drift. `BrassWidget` now calls straight through here, so there is one
definition of a keycap and everything wears it.
All bounds are floats and every offset is in the same units as the bounds, so a caller drawing under a
scaled matrix (the node canvas at some zoom) gets a keycap whose ring and lip scale at the same rate as
its body - which is the whole point of drawing it through the matrix rather than at fixed pixel sizes.

- `fun draw(m: UMatrixStack, x: Float, y: Float, w: Float, h: Float, bg: Color, border: Color, outer: Color, bottom: Color, transparent: Boolean = false, flat: Boolean = false, defaultAccent: Boolean = true, lip: Float = 0f, shadow: Boolean = true)`

## BrassPaint

```kotlin
object BrassPaint
```

The toolkit's only route to a filled quad.
**Why this exists**
Eight components had each grown a private `fill(m, x1, y1, x2, y2, c)` doing the same three
things - reject a degenerate rect, count the quad, apply the ambient frame fade, submit - and they
disagreed about which of the three to remember. `BrassMarkdown` and
`BrassDropdown.Card` both skipped `BrassStats.quad`, so a screenful of markdown or an open dropdown
was simply absent from the quad counter the dev overlay reported: the number was wrong and there
was no way to notice from inside either file.
Routing every quad through here makes the three steps unforgettable rather than merely
conventional. Nothing in the toolkit should call `UIBlock.drawBlock` directly.

- `fun rect(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, c: Color)`
- `fun rect(m: UMatrixStack, x1: Int, y1: Int, x2: Int, y2: Int, c: Color)`
- `fun rectSnapped(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, c: Color)`
- `fun border(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, c: Color, thickness: Float = 1f)`
- `fun ringUnder(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, c: Color, thickness: Float = 1f)`
- `fun ringAround(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, c: Color, thickness: Float = 1f)`<br>A hollow ring of `thickness` drawn outside the given bounds, leaving the interior untouched. For a frame over content that must stay visible - a gradient, an image, an entity preview.
- `fun band(m: UMatrixStack, ox1: Float, oy1: Float, ox2: Float, oy2: Float, ix1: Float, iy1: Float, ix2: Float, iy2: Float, c: Color)`<br>Fill the four bands between an outer and an inner rectangle - a box-model band, and the shape an inset border makes when the interior must be left untouched.
- `fun selection(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, alpha: Float = 1f)`
- `fun fade(c: Color, a: Float): Color`

### BrassPaint.QuadBatch

```kotlin
class QuadBatch(m: UMatrixStack)
```

- `fun rect(x1: Float, y1: Float, x2: Float, y2: Float, c: Color)`
- `fun quad(x1: Float, y1: Float, x2: Float, y2: Float, x3: Float, y3: Float, x4: Float, y4: Float, c: Color)`
- `fun flush()`

## BrassSwatch

```kotlin
object BrassSwatch
```

A raised **colour chip**, the same keycap the accent swatches in the appearance card wear - a flat
fill of the colour, a lighter top-lit inner border, a near-black outer ring and a darker coloured lip
- so a colour shown inside a node reads as the identical control the theme picker uses rather than a
flat painted rectangle.
Being a painter (not a widget) is what lets a node's inline `ColorField`
draw one under the canvas' zoom, the same way the port nubs draw their keycaps. A translucent colour
gets a checkerboard behind it so its alpha reads honestly rather than muddying against the panel.

- `fun draw(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, color: Color, hot: Float = 0f, lip: Float = 0f)`

## BrassWire

```kotlin
object BrassWire
```

The toolkit's connection wire - the node editor's wires, usable anywhere (the quest tree draws
the same ones). Drawn in world units under the caller's (possibly scaled) matrix, as **even pixel-art
curves** in the spirit of the Create mod's train map: one continuous cubic Bézier laid down as a run of
identical square stamps spaced by **arc length**, not by curve parameter.
**Why arc length is the whole trick**
Sampling a Bézier at a uniform `t` places samples close together where the curve is straight and far
apart where it bends - so a naive stamp-per-sample wire is dense in the flat middle and sparse (even
gappy) through the bends. Instead we sample once into a fine polyline, measure its cumulative length,
then walk that length in fixed steps dropping one stamp per step, so the line has one uniform density
end to end.
**One pixel, once**
Each step floors to a whole **world** cell and the cells are de-duplicated, so a pixel the walk visits
twice is painted once. That is what lets the shadow and the selection halo use translucent colours
without the overlaps stacking into dark knots, and why the wire scales crisply with the zoom.
Passes, back to front: a one-cell depth shadow, an optional selection/hover halo one cell wider, the
coloured core, then slow travelling motes while the wire carries a signal (`draw`'s `strength`).

- `fun draw(f: Frame, x0: Float, y0: Float, x3: Float, y3: Float, color: Color, sel: Float = 0f, flash: Float = 0f, dashed: Boolean = false, strength: Float = 1f, moteFade: Float = 1f, reveal: Float = 1f, vertical: Boolean = false, colorEnd: Color? = null, glow: Float = 0f, trail: Int = 0)`
- `fun stampTier(zoom: Float): Float`<br>0..1 how much of the stamp-cell tier shows at `zoom` (the rest is the overview polyline).
- `fun point(x0: Float, y0: Float, x3: Float, y3: Float, t: Float, vertical: Boolean = false): Pair<Float, Float>`
- `fun distanceTo(wx: Float, wy: Float, x0: Float, y0: Float, x3: Float, y3: Float, vertical: Boolean = false): Float`
- `fun smoothstep(a: Float, b: Float, x: Float): Float`

### BrassWire.Frame

```kotlin
class Frame(val m: UMatrixStack, val zoom: Float, val time: Float, val visMinX: Float = Float.NEGATIVE_INFINITY, val visMinY: Float = Float.NEGATIVE_INFINITY, val visMaxX: Float = Float.POSITIVE_INFINITY, val visMaxY: Float = Float.POSITIVE_INFINITY)
```

Per-frame drawing state: the world matrix, its zoom, a clock for the motes, and the visible world rect.

- `fun visible(x1: Float, y1: Float, x2: Float, y2: Float): Boolean`
