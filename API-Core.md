# Core API

Screens, themes and colours. Generated from the brassui 2.17.1 sources: every public class, constructor, property and function, with its doc comment. Guides that explain how to use these are linked from [[API-Reference]].

Packages: `net.swzo.brass.ui`, `net.swzo.brass.ui.component`, `net.swzo.brass.ui.dsl`

Contents: [BrassAppScreen](#brassappscreen) · [BrassBlock](#brassblock) · [BrassForwardingTheme](#brassforwardingtheme) · [BrassScreen](#brassscreen) · [BrassTheme](#brasstheme) · [BrassRampTheme](#brassramptheme) · [BrassThemes](#brassthemes) · [Colors](#colors) · [BrassText](#brasstext) · [Row](#row) · [Field](#field) · [BrassColumnScope](#brasscolumnscope) · [BrassRowScope](#brassrowscope) · [Top-level functions in BrassDsl.kt](#top-level-functions-in-brassdslkt)

## BrassAppScreen

```kotlin
open class BrassAppScreen(title: String, subtitle: String? = null, val fit: Fit = Fit.FLOATING, maxWidth: Float = 520f, maxHeight: Float = 340f, backdrop: Color? = null) : BrassScreen(backdrop)
```

- `val frame: BrassWindow`
- `val body: UIContainer`
- `fun resizeWindow(w: Float, h: Float)`

### BrassAppScreen.Fit

```kotlin
enum class Fit
```

Values: `FLOATING`, `FILL`

Called on `BrassAppScreen` itself:

- `const val MARGIN = 16f`

## BrassBlock

```kotlin
open class BrassBlock(var fill: Color = Colors.UI_ELEMENT_BG, var border: Color? = Colors.UI_ELEMENT_BORDER, var cornerRadius: Float = Colors.RADIUS, var outerBorder: Color? = null, var shadow: Boolean = false) : UIComponent()
```

The core brassui primitive: a **rounded flat rect** with a thin **concentric border**. The border
silhouette is drawn as a rounded rect, then the fill inset 1 px inside it, which is what gives the
control its crisp seated edge. An optional `outerBorder`
adds a second, outer 1-px ring (the near-black `globalOuterBorder`) for panels and the window chrome,
and an optional `shadow` drops a soft rounded shadow down-right so a floating surface reads as lifted.
Everything is drawn inside the component's own bounds (both borders inset inward, the shadow reserving
the bottom-right pixel) - nothing overruns the layout box, matching how the old flat primitive behaved.
Rounded fills are rendered with Elementa's `UIRoundedRectangle` shader; sub-pixel radii fall back to a
plain `UIBlock` so hairlines stay crisp.

Called on `BrassBlock` itself:

- `val SHADOW: Color get()`
- `fun drawBox(m: UMatrixStack, x1: Float, y1: Float, x2: Float, y2: Float, radius: Float, fill: Color, border: Color?, outer: Color?)`
- `fun roundedRect(m: UMatrixStack, c: Color, x1: Float, y1: Float, x2: Float, y2: Float, radius: Float)`
- `fun lighten(c: Color, t: Float): Color`
- `fun darken(c: Color, t: Float): Color`

## BrassForwardingTheme

```kotlin
open class BrassForwardingTheme(base: BrassTheme, name: String = base.name) : BrassTheme(name)
```

A `BrassTheme` that takes its **primitive** roles from another theme, so a subclass only has to
state what it actually changes.
**Why this exists**
`BrassThemes`' accent tinting used to be a hand-written list of 62 `override val x get() = base.x`
lines against a base class declaring 100 roles. The other 38 did not forward at all, and nothing
distinguished the ones that were *deliberately* not forwarded from the ones that had simply been
missed. Every role added to `BrassTheme` from then on would be broken under accent tinting by
default, silently.
**What is NOT forwarded, and why**
`BrassTheme` builds these out of the brass ramp:
- `accent`
- `accentBorder`
- `accentBright`
- `good`
- `outlineAccent`
- `primaryFill`
- `primaryFillHover`
- `selection`
- `selectionFaint`
- `syntaxKeyword`
Forwarding them is **wrong**, and getting that wrong is what broke accent switching: they were
taken from the base theme's untinted ramp, so a window header's brass seam, a tooltip's left rule,
a dropdown's seam and every heading kept the old colour while the ramp underneath them changed.
Leaving them out means `BrassTheme`'s own derivation runs, against whatever `brass300`…`brass700`
the subclass ends up with - the forwarded ones for a plain wrapper, the tinted ones for
`AccentTinted`. Both cases come out right without either having to restate the derivation.
```kotlin
class Tinted(base: BrassTheme, tint: Color) : BrassForwardingTheme(base) {
    override val brass500 get() = tint      // and the rest of the ramp; nothing else
}
```
**Generated shape, hand-maintained:** adding a role to `BrassTheme` means adding a matching line**
here - unless it is derived from the ramp, in which case it belongs in the list above instead.

## BrassScreen

```kotlin
open class BrassScreen(backdropColor: Color? = null, // The Elementa render version is chosen by the bound platform (V8 on 1.21.x / desktop, V11 on the MC // 26.x retained-mode renderer where translucency needs the newer BlendState.ALPHA compositing). The // platform is bound at client setup, before any screen opens; unbound (a raw construction) keeps V8. ) : WindowScreen(BrassPlatform.current?.renderVersion ?: ElementaVersion.V8, drawDefaultBackground = false)
```

Base Elementa screen with a full-bleed `backdropColor` already laid into the window; subclasses
add their content to `background`. A translucent backdrop lets the running game show through
(`SEE_THROUGH`); `over` opens the screen above another one (a map, say), drawn beneath it.

Escape (once nothing is layered over the screen) closes it straight back to the game, or to the
screen it opened over: see `escapeClosesToGame` and `goBack`.

- `var backdropColor: Color?`<br>The colour behind the content: null is the theme's solid background; see `SEE_THROUGH`.
- `var escapeClosesToGame: Boolean`<br>Escape closes the screen back to the game (the default). Closing inside the key press let the same Escape fall through to the game, which opened the pause menu; the close now waits for the next frame, so the key is spent on this screen. False: Escape calls `onClose` at once (UScreen's own handling, for a screen that returns somewhere else).
- `fun goBack()`<br>Closes this screen: back to the one it opened over (`over`: a map stays open), else to the game. Escape and a window's close button both end up here.
- `var under: Any?`<br>The screen drawn beneath this one (a platform screen object), see `over`.
- `fun over(screen: Any?, dim: Color = SEE_THROUGH): BrassScreen`
- `val background: UIContainer`

Called on `BrassScreen` itself:

- `val SEE_THROUGH = Color(8, 8, 10, 120)`
- `var frameHook: ((BrassScreen, UMatrixStack) -> Unit)?`

## BrassTheme

```kotlin
open class BrassTheme(val name: String = "dark")
```

A complete palette for the toolkit. Assign one to `Colors.theme` and every widget follows it.
**Writing a theme**
Everything is an `open` property, and the roles are **derived from the ramps** rather than repeated,
so the smallest useful theme overrides a handful of swatches and lets the rest fall out:
```
object Copper : BrassTheme("copper") {
    override val brass300 = Color(0xF0, 0xB4, 0x7A)
    override val brass400 = Color(0xD9, 0x8E, 0x5A)
    override val brass500 = Color(0xB8, 0x6E, 0x3C)
    override val brass600 = Color(0x94, 0x57, 0x2E)
    override val brass700 = Color(0x70, 0x41, 0x22)
}
Colors.theme = Copper
```
That repaints every accent, wash, selection highlight, primary button and keyword in a code block,
because each of those reads through `accent` / `accentBright` and so on. Override a role directly
when the derivation is not what you want - `override val selection = ...` - and only that role
changes.
**Why properties and not a data class**
These are read inside draw loops, so they must not allocate. Every default returns a **shared,
pre-built** `Color` instance rather than constructing one per call, and an override should do the
same by storing its value (`override val brass500 = Color(...)`, not `get() = Color(...)`).
They are `get()` accessors rather than stored `val`s for a subtler reason: a stored property whose
initialiser reads another open property would capture the *base class's* value, because the
subclass's override is not initialised yet when the superclass constructor runs. Accessors resolve
at call time, which is what makes overriding one ramp entry actually reach the roles built on it.
**Switching at runtime**
Widgets recompute their colour targets every frame and ease toward them, so assigning `Colors.theme`
mid-session animates the whole UI over to the new palette rather than needing a restart.

- `open val ink950: Color get()`
- `open val ink900: Color get()`
- `open val ink850: Color get()`
- `open val ink800: Color get()`
- `open val ink700: Color get()`
- `open val ink600: Color get()`
- `open val brass300: Color get()`
- `open val brass400: Color get()`
- `open val brass500: Color get()`
- `open val brass600: Color get()`
- `open val brass700: Color get()`
- `open val patina400: Color get()`
- `open val patina500: Color get()`
- `open val text: Color get()`
- `open val textStrong: Color get()`
- `open val textMuted: Color get()`
- `open val textOnAccent: Color get()`
- `open val textShadow: Color get()`
- `open val edge: Color get()`
- `open val edgeStrong: Color get()`
- `open val danger: Color get()`
- `open val warn: Color get()`
- `open val good: Color get()`
- `open val none: Color get()`
- `open val background: Color get()`
- `open val panel: Color get()`
- `open val innerBg: Color get()`
- `open val innerBgSelected: Color get()`
- `open val innerBorder: Color get()`
- `open val elementBg: Color get()`
- `open val elementBgHover: Color get()`
- `open val elementBgActive: Color get()`
- `open val elementBorder: Color get()`
- `open val elementBorderHover: Color get()`
- `open val outerBorder: Color get()`
- `open val componentBg: Color get()`
- `open val componentBgHover: Color get()`
- `open val componentBgActive: Color get()`
- `open val buttonFill: Color get()`
- `open val buttonFillHover: Color get()`
- `open val outline: Color get()`
- `open val outlineHover: Color get()`
- `open val outlineAccent: Color get()`
- `open val dangerFill: Color get()`
- `open val dangerFillHover: Color get()`
- `open val primaryFill: Color get()`
- `open val primaryFillHover: Color get()`
- `open val knobFill: Color get()`
- `open val knobFillHover: Color get()`
- `open val accent: Color get()`
- `open val accentBright: Color get()`
- `open val accentBorder: Color get()`
- `open val selection: Color by lazy`
- `open val selectionFaint: Color by lazy`
- `open val hoverFill: Color get()`
- `open val shadow: Color get()`
- `open val softShadow: Color get()`
- `open val cardShadowNear: Color get()`
- `open val cardShadowFar: Color get()`
- `open val scrim: Color get()`
- `open val rowStripe: Color get()`
- `open val rowHover: Color get()`
- `open val scrollTrack: Color get()`
- `open val grip: Color get()`
- `open val gripEdge: Color get()`
- `open val dividerShade: Color get()`
- `open val dividerHighlight: Color get()`
- `open val treeGuide: Color get()`
- `open val codeBg: Color get()`
- `open val sliderChip: Color get()`
- `open val itemEmpty: Color get()`
- `open val progressFail: Color get()`
- `open val progressFailLit: Color get()`
- `open val keycapBottom: Color get()`
- `open val accentKeycapBg: Color get()`
- `open val accentKeycapBgHover: Color get()`
- `open val dangerAccent: Color get()`
- `open val dangerAccentHover: Color get()`
- `open val dangerKeycapBg: Color get()`
- `open val dangerKeycapBgHover: Color get()`
- `open val dangerKeycapBottom: Color get()`
- `open val dangerKeycapBottomHover: Color get()`
- `open val calmAccentHover: Color get()`
- `open val calmKeycapBg: Color get()`
- `open val calmKeycapBgHover: Color get()`
- `open val calmKeycapBottom: Color get()`
- `open val calmKeycapBottomHover: Color get()`
- `open val shimmerEdge: Color get()`
- `open val shimmerMid: Color get()`
- `open val shimmerCore: Color get()`
- `open val imageFailed: Color get()`
- `open val syntaxComment: Color get()`
- `open val syntaxString: Color get()`
- `open val syntaxKeyword: Color get()`
- `open val syntaxNumber: Color get()`
- `open val syntaxMacro: Color get()`
- `open val syntaxDefault: Color get()`
- `open val defaultAccent: Color? get()`
- `open val radius: Float get()`
- `open val radiusLarge: Float get()`

Called on `BrassTheme` itself:

- `val DARK: BrassTheme`

## BrassRampTheme

```kotlin
open class BrassRampTheme(name: String, fg: Color, i950: Color, i900: Color, i850: Color, i800: Color, i700: Color, i600: Color, accentRamp: List<Color>? = null, val light: Boolean = false, themeAccent: Color? = null) : BrassTheme(name)
```

A theme built from an **ink ramp**: give it six greys, a foreground and an edge, and every surface,
border and muted-text role is derived from them.
This is how the ported launcher themes are defined, and the easiest way to write a new one - the
launcher's own themes are exactly this, a ramp swap in CSS. The derivations mirror the relationships
the default palette already had: a panel is the ramp's 800, a control's hover fill is its 700, and a
border is the surface nudged toward the foreground, which is what keeps a border readable on a light
ramp as well as a dark one (mixing toward black would vanish on light).
The accent ramp is optional: leave it null and the theme keeps brass, which is what most of the
launcher's themes do.

## BrassThemes

```kotlin
object BrassThemes
```

The global theme registry: the list of themes an app can offer, which one is live, and the accent
tint layered on top of it.
**The static it syncs**
`Colors.theme` is the single static every widget reads. This object owns it - setting `current` or
`accent` recomposes and writes it, so the UI and the registry can never disagree. Read the toolkit's
live palette through `Colors` as usual; use this to *change* it.
**Persistence is the caller's job**
Nothing here touches disk. A mod (or the desktop app) decides where settings live, and this exposes
only the two primitives that need saving - the theme's `id``BrassTheme.name` and the accent hex:
```
// on save, from your own config code:
config.theme  = BrassThemes.currentId
config.accent = BrassThemes.accentHex
// on load:
BrassThemes.apply(config.theme, config.accent)
// or persist automatically whenever the user changes it:
BrassThemes.onChange { config.theme = BrassThemes.currentId; config.save() }
```
`apply` takes exactly what `currentId`/`accentHex` give back, so a round trip through a config file
needs no translation and an unknown id degrades to the default rather than throwing.

- `val DEFAULT: BrassTheme`
- `val GREY: BrassTheme`
- `val OCEAN: BrassTheme`
- `val MOCHA: BrassTheme`
- `val NORD: BrassTheme`
- `val ROSE: BrassTheme`
- `val AMETHYST: BrassTheme`
- `val CRIMSON: BrassTheme`
- `val FOREST: BrassTheme`
- `val ACCENT_SWATCHES: List<Color>`
- `fun accentFor(c: Color): BrassAccent`
- `fun register(theme: BrassTheme)`
- `fun all(): List<BrassTheme>`
- `fun byId(id: String?): BrassTheme?`
- `var current: BrassTheme`
- `val currentId: String get()`
- `var accent: Color?`
- `val accentHex: String? get()`
- `fun apply(themeId: String?, accentHex: String? = null)`
- `fun onChange(listener: () -> Unit): () -> Unit`<br>Run `listener` whenever the theme or accent changes - the hook a mod uses to write its config. Returns a handle that removes it.
- `fun toHex(c: Color): String`
- `fun parseHex(hex: String): Color?`

## Colors

```kotlin
object Colors
```

How every brassui component reads colour. Each name is a **role** - "the fill of an interactive
control", not "dark grey #1B1B1B" - and each one forwards to the current `theme`.
Nothing here holds a swatch of its own any more: swap `theme` and the whole toolkit follows,
including code blocks, washes and drop shadows. See `BrassTheme` for how to write one.
```
Colors.theme = MyTheme      // anywhere; widgets ease over to it
```
Widgets should keep referencing these role names rather than reaching into `theme` directly, so a
later change to how a role is derived stays in one place.

- `var theme: BrassTheme`<br>The palette in force. Assign to retheme the toolkit. Safe to change at runtime: widgets recompute their colour targets every frame and ease toward them, so a swap animates in. Set it from the render thread, like anything else that touches UI.
- `fun withAlpha(base: Color, alpha: Int): Color`
- `fun mix(a: Color, b: Color, t: Float): Color`
- `fun lighten(base: Color, amount: Float): Color`
- `val INK_950: Color get()`
- `val INK_900: Color get()`
- `val INK_850: Color get()`
- `val INK_800: Color get()`
- `val INK_700: Color get()`
- `val INK_600: Color get()`
- `val BRASS_300: Color get()`
- `val BRASS_400: Color get()`
- `val BRASS_500: Color get()`
- `val BRASS_600: Color get()`
- `val BRASS_700: Color get()`
- `val PATINA_400: Color get()`
- `val PATINA_500: Color get()`
- `val TEXT: Color get()`
- `val TEXT_STRONG: Color get()`
- `val TEXT_ON_ACCENT: Color get()`
- `val TEXT_SHADOW: Color get()`
- `val EDGE: Color get()`
- `val EDGE_STRONG: Color get()`
- `val DANGER: Color get()`
- `val WARN: Color get()`
- `val GOOD: Color get()`
- `val NONE: Color get()`
- `val COMPONENT_BG: Color get()`
- `val COMPONENT_BG_HOVER: Color get()`
- `val COMPONENT_BG_ACTIVE: Color get()`
- `val BUTTON_FILL: Color get()`
- `val BUTTON_FILL_HOVER: Color get()`
- `val OUTLINE: Color get()`
- `val OUTLINE_HOVER: Color get()`
- `val OUTLINE_BRASS: Color get()`
- `val DANGER_FILL: Color get()`
- `val DANGER_FILL_HOVER: Color get()`
- `val PRIMARY_FILL: Color get()`
- `val PRIMARY_FILL_HOVER: Color get()`
- `val KNOB_FILL: Color get()`
- `val KNOB_FILL_HOVER: Color get()`
- `val PANEL: Color get()`
- `val BACKGROUND: Color get()`
- `val ACCENT_WASH: Color get()`
- `val ACCENT_WASH_FAINT: Color get()`
- `val HOVER_FILL: Color get()`
- `val RADIUS: Float get()`
- `val RADIUS_LG: Float get()`
- `val UI_BACKGROUND: Color get()`
- `val UI_INNER_BG: Color get()`
- `val UI_INNER_BG_SELECTED: Color get()`
- `val UI_INNER_BORDER: Color get()`
- `val UI_ELEMENT_BG: Color get()`
- `val UI_ELEMENT_BG_HOVER: Color get()`
- `val UI_ELEMENT_BG_ACTIVE: Color get()`
- `val UI_ELEMENT_BORDER: Color get()`
- `val UI_ELEMENT_BORDER_HOVER: Color get()`
- `val UI_OUTER_BORDER: Color get()`
- `val UI_TEXT: Color get()`
- `val UI_TEXT_DARK: Color get()`
- `val UI_TEXT_HOVER: Color get()`
- `val UI_ACCENT: Color get()`
- `val UI_ACCENT_BRIGHT: Color get()`
- `val UI_ACCENT_BORDER: Color get()`
- `val UI_SELECTION: Color get()`
- `val UI_SELECTION_FAINT: Color get()`
- `val SHADOW: Color get()`
- `val SOFT_SHADOW: Color get()`
- `val CARD_SHADOW_NEAR: Color get()`
- `val CARD_SHADOW_FAR: Color get()`
- `val SCRIM: Color get()`
- `val ROW_STRIPE: Color get()`
- `val ROW_HOVER: Color get()`
- `val SCROLL_TRACK: Color get()`
- `val GRIP: Color get()`
- `val GRIP_EDGE: Color get()`
- `val DIVIDER_SHADE: Color get()`
- `val DIVIDER_HIGHLIGHT: Color get()`
- `val TREE_GUIDE: Color get()`
- `val CODE_BG: Color get()`
- `val SLIDER_CHIP: Color get()`
- `val ITEM_EMPTY: Color get()`
- `val PROGRESS_FAIL: Color get()`
- `val PROGRESS_FAIL_LIT: Color get()`
- `val KEYCAP_BOTTOM: Color get()`
- `val ACCENT_KEYCAP_BG: Color get()`
- `val ACCENT_KEYCAP_BG_HOVER: Color get()`
- `val DANGER_ACCENT: Color get()`
- `val DANGER_ACCENT_HOVER: Color get()`
- `val DANGER_KEYCAP_BG: Color get()`
- `val DANGER_KEYCAP_BG_HOVER: Color get()`
- `val DANGER_KEYCAP_BOTTOM: Color get()`
- `val DANGER_KEYCAP_BOTTOM_HOVER: Color get()`
- `val CALM_ACCENT_HOVER: Color get()`
- `val CALM_KEYCAP_BG: Color get()`
- `val CALM_KEYCAP_BG_HOVER: Color get()`
- `val CALM_KEYCAP_BOTTOM: Color get()`
- `val CALM_KEYCAP_BOTTOM_HOVER: Color get()`
- `val SHIMMER_EDGE: Color get()`
- `val SHIMMER_MID: Color get()`
- `val SHIMMER_CORE: Color get()`
- `val IMAGE_FAILED: Color get()`
- `val SYNTAX_COMMENT: Color get()`
- `val SYNTAX_STRING: Color get()`
- `val SYNTAX_KEYWORD: Color get()`
- `val SYNTAX_NUMBER: Color get()`
- `val SYNTAX_MACRO: Color get()`
- `val SYNTAX_DEFAULT: Color get()`

## BrassText

```kotlin
object BrassText
```

Text primitives for the toolkit. **Every one returns a `BrassLabel` / `BrassWrappedLabel`** - real
`BrassWidget`s drawn through `BrassFont`, not Elementa's
`UIText`. That is deliberate: the brass labels show up in the dev-mode inspector, animate in with the
controls around them, and are the single seam where richer text (e.g. Minecraft `Component` support)
can be added later without callers changing. Use `flat` for dark-on-brass runs that want no shadow.

- `fun shadowed(text: String, color: Color): BrassLabel`
- `fun plain(text: String, color: Color = Colors.UI_TEXT, shadow: Boolean = true): BrassLabel`
- `fun label(text: String, color: Color = Colors.UI_TEXT_DARK): BrassLabel`
- `fun body(text: String, color: Color = Colors.UI_TEXT): BrassLabel`
- `fun heading(text: String, color: Color = Colors.UI_ACCENT_BRIGHT): BrassLabel`
- `fun flat(text: String, color: Color): BrassLabel`
- `fun wrapped(text: String, color: Color = Colors.UI_TEXT): BrassWrappedLabel`

## Row

```kotlin
class Row(label: String, value: String, valueColor: Color = Colors.TEXT) : UIContainer()
```

A labelled value line: a muted `label` on the left and a `value` on the right. The container is split
50/50 with a strict grid (no `alignOpposite` - that failed when the parent's width wasn't authoritative
yet). Give it a width (usually `100.percent()`).

## Field

```kotlin
class Field(caption: String, control: UIComponent) : UIContainer()
```

A form field: a small muted caption stacked above its `control` - the launcher's `Field`. The control
is any component; it's re-parented under the field and stretched full width.

## BrassColumnScope

```kotlin
class BrassColumnScope(box: BrassVBox)
```

A small builder over the layout boxes, so a column of controls reads as a column.
**Why this exists**
Placing a caption and a rail took six lines and two constraint helpers:
```kotlin
val nav = UIContainer().constrain {
    x = 12.pixels(); y = 12.pixels()
    width = basicWidthConstraint { c -> (c.parent.getWidth() * 0.26f).coerceIn(110f, 170f) }
    height = 100.percent() - 24.pixels()
} childOf frame.content
BrassText.label("SECTIONS").constrain { x = 4.pixels(); y = 2.pixels() } childOf nav
```
`BrassVBox` and `BrassHBox` already removed the anchor chains; this removes the ceremony around
them, and is deliberately thin - it composes the existing types rather than introducing a parallel
layout system.
```kotlin
column(gap = 8f) {
    label("SECTIONS")
    button("Save", BrassAccent.BRASS) { save() }
    row { button("Cancel") { close() }; spring(); button("Apply") { apply() } }
} childOf frame.content
```

- `fun add(component: UIComponent)`
- `fun label(text: String, color: Color = Colors.UI_TEXT_DARK)`
- `fun body(text: String, color: Color = Colors.UI_TEXT)`
- `fun paragraph(text: String, color: Color = Colors.UI_TEXT)`
- `fun heading(text: String)`
- `fun tag(text: String, style: BrassTagStyle = BrassTagStyle.NEUTRAL)`
- `fun button(text: String, accent: BrassAccent = BrassAccent.DEFAULT, onClick: () -> Unit = {})`
- `fun toggle(initial: Boolean = false, onChange: (Boolean) -> Unit = {})`
- `fun checkbox(initial: Boolean = false, onChange: (Boolean) -> Unit = {})`
- `fun field(initial: String = "", placeholder: String = "", onChange: (String) -> Unit = {})`
- `fun slider(min: Float, max: Float, initial: Float, onChange: (Float) -> Unit = {})`
- `fun dropdown(options: List<Pair<String, String>>, initial: String, onSelect: (String) -> Unit = {})`
- `fun spacer(size: Float)`
- `fun row(gap: Float = 6f, build: BrassRowScope.() -> Unit): BrassHBox`

## BrassRowScope

```kotlin
class BrassRowScope(box: BrassHBox)
```

The horizontal counterpart to `BrassColumnScope`.

- `fun add(component: UIComponent)`
- `fun label(text: String, color: Color = Colors.UI_TEXT_DARK)`
- `fun body(text: String, color: Color = Colors.UI_TEXT)`
- `fun tag(text: String, style: BrassTagStyle = BrassTagStyle.NEUTRAL)`
- `fun button(text: String, accent: BrassAccent = BrassAccent.DEFAULT, onClick: () -> Unit = {})`
- `fun toggle(initial: Boolean = false, onChange: (Boolean) -> Unit = {})`
- `fun spacer(size: Float)`
- `fun spring()`

## Top-level functions in BrassDsl.kt

Package `net.swzo.brass.ui.dsl`.

- `typealias Pixels`
- `fun column(gap: Float = 6f, bleed: Boolean = true, build: BrassColumnScope.() -> Unit): BrassVBox`
- `fun row(gap: Float = 6f, bleed: Boolean = true, build: BrassRowScope.() -> Unit): BrassHBox`
- `fun grid(weights: List<Float>, rowHeight: Float = 20f, build: BrassGrid.() -> Unit): BrassGrid`
- `fun box(build: UIContainer.() -> Unit = {}): UIContainer`
