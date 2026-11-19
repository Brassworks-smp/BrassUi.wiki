# Demo API

Widget demos and the capture seam. Generated from the brassui 2.17.1 sources: every public class, constructor, property and function, with its doc comment. Guides that explain how to use these are linked from [[API-Reference]].

Packages: `net.swzo.brass.ui.kit.demo`

Contents: [BrassDemo](#brassdemo) · [BrassDemoBrowser](#brassdemobrowser) · [BrassDemoCapture](#brassdemocapture) · [BrassDemoCard](#brassdemocard) · [BrassDemoSource](#brassdemosource) · [BrassDemoTile](#brassdemotile) · [BrassDemoStrip](#brassdemostrip) · [BrassDemos](#brassdemos)

## BrassDemo

```kotlin
class BrassDemo(val name: String, val title: String, val width: Float, val height: Float, val card: Boolean = true, val fitCard: Boolean = false, val shrinkToFit: Boolean = false, val worldRequired: Boolean = false,  val build: () -> UIComponent)
```

A widget's own showcase: how to build the thing, at what size, on what surface.
**Why this lives next to the widget**
The capture pipeline used to hold a single central catalogue describing every widget — its size and
its sample content. That list was wrong the moment anything changed, in a way nobody noticed until an
asset came out looking broken, because the one file that knew a tree view needs expandable children
to be worth photographing was nowhere near the tree view.
A demo declared beside the widget fixes that. The tree knows it wants a two-level hierarchy; the
inventory grid knows one grid cannot show what it is for and declares a linked hotbar too; the table
knows its columns should be sortable or the demo is a grid of text. Each is written once, by whoever
knows the widget, and both consumers — the gallery strip and the demo browser you capture from — read
the same declaration.
**Just a widget, not a performance**
A demo builds something and stops. It does **not** script what the widget then does.
It used to. Each demo carried a timeline of scenes — open this section at 0.3s, release the drag at
1.7s — replayed by a player that drove synthetic mouse events. It produced usable clips and it was
the wrong tool: every animation worth recording had to be *predicted in advance and written in
numbers*, so getting a clip to look right meant editing a Kotlin file, rebuilding, launching the
game, watching, and adjusting a decimal. The person recording could see exactly what they wanted and
had no way to just do it.
So the widget in a demo is live and takes the real mouse. You open the accordion section yourself, at
the pace you want, and hit record. Timing stops being a compile-time constant and goes back to being
a thing a hand does — which is what it always was.
**Optional by construction**
A widget declares a demo by giving its companion a `BrassDemoSource`. Nothing forces it to: a widget
with no demo simply does not appear in the showcase, and adding one later is a local change to that
widget's file.

- `val outerWidth: Float get()`
- `val outerHeight: Float get()`

## BrassDemoBrowser

```kotlin
class BrassDemoBrowser(onExit: () -> Unit = {}, initial: String? = null, autoShot: Boolean = false) : BrassScreen()
```

The demo browser: pick a widget, drive it yourself, capture what you see.
**Why capturing is manual**
There used to be a batch mode: one command captured every demo in every theme and quit. It read as
the obviously right design and was wrong twice over. Nobody ever wanted *all* of it — a widget's demo
changes and regenerating four hundred files to pick up the two that moved makes the diff unreadable.
And a sweep gives you no chance to *look*: a demo whose sample data is cropped produces a perfectly
valid file that nobody sees until it is on a page.
The demos were also **scripted** — each carried a timeline saying to open a section at 0.3s and
release a drag at 1.7s — and that went for a related reason. Every animation worth recording had to
be predicted in advance and written as numbers, so tuning a clip meant editing Kotlin, rebuilding,
relaunching, watching, and adjusting a decimal. Here the widget is **live and takes the real mouse**:
you open the accordion at the pace you want and hold the record button around it.
The theme dimension went the same way. Whatever palette the game is in is the one you capture.
**How the same pixels end up in the file**
The demo is a **real child of this screen**, laid out inside the preview card — which is what makes
hover, clicks and drags land on it normally. Capturing then reads that same on-screen rectangle back
out of the framebuffer. There is no second copy and no separate state: the frame written to disk is
the component you are looking at, one draw later — every clip already resolved against the real screen.
**What works without a host**
Everything except writing files. With no `BrassDemoCapture` bound this is still a working browser —
which is what the desktop app gets — and the shutter and record button disable themselves with a
reason rather than vanishing.

## BrassDemoCapture

```kotlin
interface BrassDemoCapture
```

The seam between the demo browser and whatever can actually render to a file.
**Why this is an interface and not just code**
Reading a rectangle of pixels off the frame, and encoding a PNG or GIF, both need a GL context and
game classes the core toolkit deliberately has no access to — the same reason
`BrassPlatform` exists for item and entity drawing. So the browser
above (`BrassDemoBrowser`) is pure toolkit code that knows *what* to capture and when, and the host
binds something that knows *how*.
Unbound, the browser still runs: demos play, scenes step, everything previews. Only the shutter and
the record button go dark, with a line saying why. That matters because the desktop gallery has no
Minecraft under it at all and should not be a broken screen.
**Why frames come back as images rather than being written directly**
Because a recording is a *decision made after the fact*. The browser accumulates frames while the
button is held down and only knows it has a GIF when the user stops; and a run of frames that turn
out identical should collapse to a PNG rather than becoming an animation of nothing happening. Both
of those are the browser's call, so the host's job stops at handing back pixels.

- `fun grab(x: Float, y: Float, width: Float, height: Float): BufferedImage?`<br>Read the rectangle at (`x`, `y`) sized `width` x `height` — in GUI units, on screen — back out of the frame that has just been drawn. Why it reads the real screen rather than drawing offscreen Because the widget is *already on screen*, drawn by the normal pass, with every one of its clip rectangles resolved against the real framebuffer — which is the one thing an offscreen target could not reproduce. Anything that scissors its contents (the tree, the table, the code view, the chart, the accordion, the dropdown) came out blank when redrawn into a small surface, because `ScissorEffect` computes its clip in screen pixels and that surface was not the screen. Reading the region the widget occupies sidesteps the whole problem: whatever rendered correctly is what gets captured. Call this after the frame has drawn, so the pixels are the widget as just shown. The mouse cursor is not in the result — it is the window system's own cursor, composited over the frame and never part of it. Returns null if the region could not be read.
- `fun writePng(name: String, image: BufferedImage): String?`
- `fun writeGif(name: String, frames: List<BufferedImage>, fps: Int): String?`
- `fun release()`

Called on `BrassDemoCapture` itself:

- `var current: BrassDemoCapture?`
- `fun bind(capture: BrassDemoCapture)`
- `val available: Boolean get()`

## BrassDemoCard

```kotlin
class BrassDemoCard(content: UIComponent, fitContent: Boolean = false) : BrassWidget(BrassAccent.DEFAULT)
```

The surface a demo sits on: one card, with the widget inset on it.
**Why every demo gets a card**
A control captured flush to its own rectangle has nowhere to be. Against a wiki's page background a
bare slider is a grey bar floating in white space, and a bare tree view is indistinguishable from
the page's own text — the reader cannot see where the widget stops, which is precisely the thing a
screenshot is supposed to tell them. A card gives every demo an edge, and gives the whole set a
common surface so a page of them reads as one toolkit rather than a pile of unrelated crops.
It is also honest. This *is* how the toolkit's surfaces are built — `BrassCard` is what a window, a
popup and a table are all made of — so a demo on a card shows the widget in the context it actually
ships in, not on a neutral backdrop it will never see.
**Except where the widget already has one**
A handful of widgets paint their own card: the inventory grid hugs its slot block with one, a split
pane and a pagination strip have a `card` flag, an image has a frame. Those set
`BrassDemo.card` to false and turn their own on instead. Nesting this card immediately inside
another with only a couple of pixels between them does not read as depth — it reads as a mistake,
two borders where the eye expects one.
**No drop shadow**
`BrassCard` normally casts a two-slab shadow down and to the right, and this card deliberately does
not, because it is the one piece of the chrome that **cannot survive both output formats**. The
shadow is black at alpha 16–90; GIF alpha is one bit, so
BrassGif's threshold rounds every one of those pixels to fully
transparent. A PNG kept the shadow and the GIF beside it did not, which is worse than neither
having one — the same widget documented twice, looking like two different widgets.
The alternatives were compositing the shadow against an assumed page colour (a GIF that then wears
a wrong-coloured halo anywhere else) or leaving the two formats disagreeing. Dropping it makes the
two identical, and the ring and border were always what actually gave a demo its edge.
`MARGIN` of transparent padding is still left around every capture. Not for a shadow any more —
simply so nothing is flush against the image's edge.

Called on `BrassDemoCard` itself:

- `const val INSET = 8f`
- `const val MARGIN = 6f`

## BrassDemoSource

```kotlin
interface BrassDemoSource
```

Implemented by a widget's **companion object** to declare what the widget's showcase looks like.
```kotlin
class BrassToggle(...) : BrassWidget(...) {
    // …the widget…
    companion object : BrassDemoSource {
        override fun demo() = BrassDemo("toggle", "Toggle", 30f, 16f) {
            BrassToggle(initial = false)
        }
    }
}
```
**Why a companion rather than an instance method**
A demo has to *construct* the widget, including whatever sub-widgets it needs to be worth looking at
— a tree needs nodes, a split pane needs two panels, an inventory grid needs a linked hotbar to drag
a stack into. An instance method would mean building a widget in order to ask it how to build a
widget, and would tempt a demo into showing the instance it was called on, which is exactly the
shared-state bug that makes the second scene of a clip start halfway through the first. A companion
has no instance to be confused by.
Kotlin has no static interface members, so "every widget implements a demo method" is spelled as a
companion implementing this. That also makes it **optional**, which is the intent: a widget with no
demo is a widget whose companion does not implement this, and nothing breaks.
**What makes a good demo**
Build the widget with enough around it to be worth looking at, and stop. A demo does not script what
the widget then does — that is the recorder's job, by hand — so the question to answer here is only
"what does this need in order to be demonstrable at all". For a button, itself. For a tree, a
two-level hierarchy with siblings, or the indent guides have nothing to connect. For an inventory
grid, a *second linked grid*, because a stack cannot be carried across a boundary that does not
exist. Sample content is deliberately generic: a demo documents the widget, not whatever app it
happens to ship in.

- `fun demo(): BrassDemo`<br>How this widget shows itself off. Called fresh whenever a demo is needed.

## BrassDemoTile

```kotlin
class BrassDemoTile(demo: BrassDemo) : UIContainer()
```

One widget's demo, live, with its title under it.
**Why the gallery shows the same declarations the browser captures**
Because otherwise the two drift, and they drift silently. The gallery used to build its own showcase
of every widget by hand, and the capture path had a second hand-written catalogue of the same forty
widgets; between them they disagreed about sizes and sample data, and neither was a trustworthy
answer to "what does this widget look like". Sharing one declaration makes the gallery a *preview of
the documentation* rather than a second opinion about it.
The demos here are as interactive as they are anywhere else — they are the real widgets — so this
section doubles as a place to actually try each one.

- `fun contentHeight(): Float`

## BrassDemoStrip

```kotlin
class BrassDemoStrip(demos: List<BrassDemo> = BrassDemos.ALL) : UIContainer()
```

Every declared demo, stacked.
The gallery's "Demos" section, and the closest thing the toolkit has to a single answer to "show me
everything". Sized by `contentHeight` so it can go straight into a `ScrollComponent`.

- `fun contentHeight(): Float`

## BrassDemos

```kotlin
object BrassDemos
```

Every widget that declares a demo, in the order a wiki would introduce them.
**Why there is still a list**
Because ordering is editorial and discovery is not free. The alternative — scanning the classpath
for companions implementing `BrassDemoSource` — sounds tidier and is worse on both counts: it
produces an arbitrary order that no reader would choose, and classpath scanning inside a mod loader
is exactly the kind of thing that works on one launcher and mysteriously finds nothing on another.
What this list is *not* is the old catalogue. It carries no sizes, no sample data, no interaction
scripts — one line per widget, naming the companion that owns all of that. Adding a widget to the
showcase is one line here plus a demo beside the widget; changing how a widget demonstrates itself
does not touch this file at all.
**Not every widget is here**
A demo is optional by design (see `BrassDemoSource`), and some widgets genuinely have no sensible
standalone demo. The overlay surfaces — toast, popup, context menu, command palette, tooltip — are
the honest gap: each is *shown into a screen root* through a layer stack rather than existing as a
component in a box, so demonstrating one means demonstrating the screen around it. They are worth
adding once the demo model grows a notion of a host screen; faking it by hoisting a popup into a
bare container would document a widget the toolkit does not have.
The pure helpers — `BrassLayout`,
`BrassCull`, `BrassFuzzy` and the rest —
are not widgets and have nothing to show.

- `val ALL: List<BrassDemo> get()`
- `fun byName(name: String): BrassDemo?`
- `fun names(): List<String>`
