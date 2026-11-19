# Base API

The widget base, state, focus, motion and lifecycle. Generated from the brassui 2.17.1 sources: every public class, constructor, property and function, with its doc comment. Guides that explain how to use these are linked from [[API-Reference]].

Packages: `net.swzo.brass.ui.kit.base`

Contents: [BrassAccent](#brassaccent) · [BrassAmbientFade](#brassambientfade) · [BrassChrome](#brasschrome) · [BrassClock](#brassclock) · [BrassContainer](#brasscontainer) · [BrassDebug](#brassdebug) · [BrassDismissable](#brassdismissable) · [BrassDrawScope](#brassdrawscope) · [BrassEased](#brasseased) · [BrassEntrance](#brassentrance) · [BrassFocus](#brassfocus) · [BrassFocusable](#brassfocusable) · [BrassFrame](#brassframe) · [BrassFrameAnim](#brassframeanim) · [BrassInert](#brassinert) · [BrassKeyLayer](#brasskeylayer) · [BrassLifecycle](#brasslifecycle) · [Top-level functions in BrassLifecycle.kt](#top-level-functions-in-brasslifecyclekt) · [BrassMetrics](#brassmetrics) · [BrassMotion](#brassmotion) · [BrassProxy](#brassproxy) · [Top-level functions in BrassProxy.kt](#top-level-functions-in-brassproxykt) · [BrassState](#brassstate) · [BrassStats](#brassstats) · [BrassTree](#brasstree) · [BrassUiSession](#brassuisession) · [BrassValue](#brassvalue) · [BrassValueHolder](#brassvalueholder) · [BrassWidget](#brasswidget)

## BrassAccent

```kotlin
class BrassAccent private constructor(val name: String, accentOf: () -> Color, accentHoverOf: () -> Color, darkOf: () -> Color, darkHoverOf: () -> Color, outerOf: () -> Color, bottomOf: () -> Color, bottomHoverOf: () -> Color, val isDefault: Boolean = false)
```

A widget accent. A **colored** accent tints a
control's fill (`darkColor`), border/text (`accentColor`), and raised bottom edge (`bottomColor`); the
`DEFAULT` accent instead falls back to the neutral element colours in `Colors` (dark fill, grey
border, light text). Each field has a `…Hover` sibling for the animated hover state.
The set is default/nice/danger/calm, filled from the BrassWorks palette - `NICE`/`BRASS` are our
green, `DANGER` red, `CALM` the patina teal.
**Themeing**
The built-in accents resolve their colours from `Colors` **on every read**, not once when the class
is first touched, so they follow a theme swap like everything else. This matters more than it looks:
a widget holds its `BrassAccent` for life and re-reads these fields every frame to pick its animation
targets, so an accent that snapshotted its colours would leave every accented control - the primary
buttons, the danger buttons, the selected tab - stranded on the old palette while the neutral chrome
around it retinted.
An accent built through the public constructor keeps whatever `Color` values it is handed. Pass
suppliers via `derived` to build a custom accent that tracks the theme too.

- `val accent: Color get()`
- `val accentHover: Color get()`
- `val dark: Color get()`
- `val darkHover: Color get()`
- `val outer: Color get()`
- `val bottom: Color get()`
- `val bottomHover: Color get()`

Called on `BrassAccent` itself:

- `fun derived(name: String, accent: () -> Color, accentHover: () -> Color, dark: () -> Color, darkHover: () -> Color, bottom: () -> Color, bottomHover: () -> Color, outer: () -> Color = { Colors.UI_OUTER_BORDER }, isDefault: Boolean = false)`
- `val DEFAULT = derived(`
- `val BRASS = derived(`
- `val NICE = BRASS.copy()`
- `val DANGER = derived(`
- `val CALM = derived(`

## BrassAmbientFade

```kotlin
object BrassAmbientFade
```

The alpha every widget multiplies into its own while an **ancestor frame** is animating.
Elementa has no notion of an inherited opacity: each component picks its own colours, so there is no
way to fade a subtree by fading its parent. This is the missing channel - a single value, set around
a frame's draw by `BrassFrameAnim.push` and restored by `BrassFrameAnim.pop`, that `BrassWidget`
folds into its entrance alpha. Nesting works because push saves and restores the previous value
rather than assuming it was 1.
It is a plain mutable global rather than anything threaded through the draw call because Elementa's
`draw` signature is fixed and the UI draws on one thread.

- `var current: Float`
- `val active: Boolean get()`

## BrassChrome

```kotlin
enum class BrassChrome
```

What a widget's own background looks like.
**Why this exists**
`BrassWidget` carried five independent booleans describing one thing - `flat`, `transparent`,
`chromeless`, `rounded`, plus `roundness` - with undocumented interactions between them. The
documentation for `chromeless` existed only to explain that `transparent` was not enough, and four
widgets (`BrassSlider`,
`BrassToggle`,
`BrassProgressBar`,
`BrassLoading`) each opened with the identical incantation
```kotlin
chromeless = true
flat = true
```
under a near-identical three-line comment explaining why. Two labels used a third combination.
That is an enum wearing a boolean costume: five flags describe 32 states, of which four are
meaningful.

Values: `KEYCAP`, `FLAT`, `ROUNDED`, `NONE`

- `val paintsBackground: Boolean get()`

## BrassClock

```kotlin
object BrassClock
```

The frame clock - **one** reading of the wall clock per frame, shared by everything that animates.
**Why this exists**
Twelve components had each written the same six lines: hold a `lastNanos`, read `System.nanoTime()`,
subtract, divide, clamp to a 0.1 s ceiling, store. `BrassEased` was introduced specifically to stop
that (its docs record the bug the pattern shipped twice) and twelve call sites carried on rolling it
anyway.
Beyond the duplication, twelve private clocks are *wrong* in a way one shared clock is not. They
drift apart: a widget that was culled for a few frames comes back with a large `dt` of its own while
its neighbours have a small one, so a row of controls animating "together" visibly does not. And a
component whose `draw` runs twice in a frame advances its animation twice.
`beginFrame` is called once by `BrassScreen` before anything paints. Everything
downstream reads `dt` and gets the same number.
**Standalone use**
A toolkit embedded somewhere that never calls `beginFrame` would otherwise freeze every animation at
`dt = 0`. `driven` guards against that: until the first `beginFrame`, `BrassEased` falls back to
timing itself, so a widget used outside a `BrassScreen` still animates.

- `var dt: Float`
- `var frame: Long`
- `var driven: Boolean`
- `fun beginFrame()`
- `fun reset()`
- `fun advanceManually(step: Float)`<br>Advance by an exact step instead of reading the wall clock. Every animation in the toolkit is driven by elapsed real time, which is right in a game and makes the behaviour untestable: a test loop runs in microseconds, so `dt` is near zero and an eased value never converges however many times it is stepped. Feeding the step in directly is what makes "does this settle, and does it take roughly the right number of frames" a question that can be asked at all. Intended for tests and for a caller rendering to a fixed timebase (recording a GIF, say).

## BrassContainer

```kotlin
abstract class BrassContainer : UIContainer()
```

A `UIContainer` that paints something of its own.
**Why this exists**
Elementa's `UIContainer.draw` already calls `beforeDraw`, and calling it again throws
*"called `beforeDraw` more than once without a call to `draw`"* - **every frame**. It is the single
most-repeated trap in the toolkit: the identical explanatory comment appears in `BrassFlow`,
`BrassResize`, `BrassScrollbar` and twice in `BrassDropdown`, because a subclass overriding `draw`
has no way to know which base classes call it and which do not.
Overriding `paint` instead removes the choice. The container calls `super.draw` at the right moment
and hands the subclass a hook that is unambiguously safe.

## BrassDebug

```kotlin
object BrassDebug
```

Turns silent misuse into a message that says what went wrong.
**Why this exists**
Several of the toolkit's rules were documented and unenforced, so breaking one produced a crash
with no obvious cause, or nothing at all:
- Sizing a child `100.percent()` inside a container measured by
  `spanningChildrenHeight` recurses until the **stack
  overflows** - documented in that file's KDoc, with nothing to catch it.
- Forgetting to reserve scrollbar width silently paints the bar over the content.
- Measuring a component before parenting it answers from the wrong font provider and caches the
  result forever.
`BrassPopup`'s "you built this with `scrollingBody = false`" message is the model: it names the
mistake and the fix. These do the same for the rules that had no check at all.
`strict` is on by default in a development environment and costs a boolean test per call when off.

- `var strict: Boolean`
- `fun violation(message: () -> String)`
- `fun require(condition: Boolean, message: () -> String)`
- `fun checkNotCircular(parent: UIComponent, child: UIComponent, axis: String)`

## BrassDismissable

```kotlin
interface BrassDismissable
```

A transient layer floating above a screen - a popup sub-window, a context menu - that Escape should
close *before* the screen itself.
`BrassScreen` walks its floating children for these and dismisses the topmost one
per Escape press, so the key peels layers off one at a time and only closes the UI once none are
left, instead of tearing the whole screen down from under an open dialog.

- `fun dismiss()`
- `val dismissing: Boolean get()`<br>Whether this layer is already playing its close animation. Escape must skip these. A layer that animates out stays in the tree for the duration, so without this a second Escape press lands on the same half-closed layer instead of peeling off the one beneath it - the key would appear to stop working for a few frames.
- `val escapeDismissable: Boolean get()`<br>Whether Escape may close this layer. A dialog that must be answered - a confirmation, a destructive action - turns this off, and Escape then falls through to whatever is beneath it rather than being swallowed by a layer that refuses to close. Note this governs *Escape only*: a close button or code calling `dismiss` still works.

## BrassDrawScope

```kotlin
object BrassDrawScope
```

The per-frame drawing state, entered and left as one.
**Why this exists**
Three independent global mutables describe "what is happening in this part of the frame":
`BrassAmbientFade.current` (the inherited opacity), `BrassEntrance.phase` (whether contents may
animate in) and `BrassStats.paused` (whether this subtree counts). All three have to be saved
before a subtree draws and restored after, in matching pairs, by hand.
That is exactly the shape of bug a `finally` exists to prevent, and the toolkit had it both ways:
`BrassDevLayer` used `try/finally`, while `BrassFrameAnim.push`/`pop` did not - so a throw anywhere
beneath a window left the ambient fade stranded below 1 and *every subsequent frame of the session*
rendered the whole UI semi-transparent, from an unrelated bug in one widget.
Entering a scope through here makes the pairing structural rather than remembered.
```kotlin
BrassDrawScope.paused(true) { super.draw(matrixStack) }
```

- `fun save(): Saved`
- `fun restore(s: Saved)`
- `inline fun <T> with(fade: Float? = null, phase: BrassEntrance.Phase? = null, paused: Boolean? = null, body: () -> T): T`
- `inline fun <T> paused(paused: Boolean = true, body: () -> T): T`<br>Run `body` with instrumentation off - for the dev overlay, which must not measure itself.

### BrassDrawScope.Saved

```kotlin
data class Saved(val fade: Float, val phase: BrassEntrance.Phase, val paused: Boolean)
```

## BrassEased

```kotlin
class BrassEased(initial: Float = 0f, var speed: Float = 15f)
```

A float that eases toward a target, frame by frame.
**Why this exists**
Every animated control in the toolkit had grown its own copy of the same six lines: a `lastNanos`
field, read the clock, subtract, clamp, lerp, snap. Twice that copy shipped the *same bug* - an early
return when the value was already settled, taken **before** the clock was read. `lastNanos` then held
the moment the previous animation ended, so the next time the target changed, `dt` was however many
seconds the control had sat idle. Clamped to the 0.1 s ceiling, that single frame covered the whole
animation: the control appeared to work once and then snap forever after.
`advance` reads the clock **first, unconditionally**, which is what makes that bug unwriteable here.
Anything animating a value should use this rather than rolling the loop again.
**The supported way to animate**
This and `BrassClock` are the toolkit's animation API, for widgets outside it as much as within.
A custom widget should hold a `BrassEased` per animated value, set `target` when something changes,
and call `advance` once at the top of its draw:
```kotlin
private val glow = BrassEased(0f, speed = 12f)
override fun drawContent(m: UMatrixStack, x: Int, y: Int, w: Int, h: Int) {
    glow.target = if (hovered) 1f else 0f
    val lit = glow.advance()
    // ...draw using `lit`
}
```
Rolling the delta-time loop by hand instead is exactly how the toolkit ended up with twelve copies
of it, two of which had the bug described above.

- `var target: Float`
- `var value: Float`
- `val settled: Boolean get()`
- `fun snapTo(to: Float)`<br>Jump straight to `to` with no animation - for a state change that must not be seen to move.
- `fun advance(): Float`

## BrassEntrance

```kotlin
object BrassEntrance
```

When a widget appearing for the first time is allowed to play its entrance.
Without this, "first time drawn" was the trigger - and a widget scrolled into view is being drawn for
the first time, so a list popped its rows in one by one as you scrolled past them, which reads as the
UI stuttering rather than as anything arriving. The entrance belongs to a frame *opening*, not to a
component's first paint.
A frame publishes its phase around its own subtree's draw (see `BrassFrameAnim.push`), so a widget
reads it at exactly the moment it first paints and never has to know which frame it is in.

- `var phase: Phase`

### BrassEntrance.Phase

```kotlin
enum class Phase
```

Values: `IDLE`, `OPENING`, `SETTLING`

## BrassFocus

```kotlin
object BrassFocus
```

Keyboard focus: who has it, how it moves, and what activates.
**Why this exists**
The toolkit had no focus model at all. `BrassTextInput.focused` was the only notion of it, and
`BrassScreen` found the focused field by walking the **entire component tree on every keypress**.
Beyond that there was no Tab traversal, no focus ring, no Enter or Space activation, no arrow-key
navigation, and no way to focus a control from code - which made every form in the toolkit
mouse-only.
The activation hook already existed: `BrassWidget.proxyActivate` is what a click *means*, which is
exactly what Enter and Space should do. It simply had no keyboard route.

- `var showRing: Boolean`
- `val focused: UIComponent? get()`
- `fun isFocused(c: UIComponent): Boolean`
- `fun focus(c: UIComponent?, fromKeyboard: Boolean = false)`
- `fun clear()`
- `fun moveNext(root: UIComponent, backwards: Boolean = false): Boolean`
- `fun activate(): Boolean`
- `fun handleKey(keyCode: Int): Boolean`
- `fun tabStops(root: UIComponent): List<UIComponent>`

## BrassFocusable

```kotlin
interface BrassFocusable
```

A component that can take keyboard focus.
Implement it to join the Tab order. The default implementations make a plain widget behave
sensibly - it takes focus, draws a ring, and Enter/Space activate it - so most controls need only
declare the interface.

- `val focusable: Boolean get()`
- `fun onFocusGained()`
- `fun onFocusLost()`
- `fun onActivate(): Boolean`
- `fun onKeyPressed(keyCode: Int): Boolean`

## BrassFrame

```kotlin
interface BrassFrame
```

A window-like frame that responds to the standard window shortcuts. Implemented by `BrassWindow` and
`BrassPopup`; `BrassScreen` finds the topmost one in the tree and routes keys to it, so a screen gets
the shortcuts for free without knowing which kind of frame it is holding.
| Key | Action |
|---|---|
| `F11` | `toggleMaximize` |
| `Ctrl/Cmd+M` | `toggleCollapse` |
| `Ctrl/Cmd+W` | `requestClose` |

- `fun toggleMaximize()`
- `fun toggleCollapse()`
- `fun requestClose()`

## BrassFrameAnim

```kotlin
class BrassFrameAnim
```

The open / close animation shared by `BrassWindow` and `BrassPopup` - a frame **pops** open from
slightly under size and fades in, and reverses on the way out.
**Why the matrix rather than the constraints**
Scaling through the constraint system would mean recomputing every descendant's layout each frame of
the animation, and the frame's *contents* would reflow as it grew - text rewrapping mid-pop, which
looks like a bug rather than a transition. Applying a scale to the matrix stack around both the card
and `super.draw` scales the finished frame as one image instead, and costs nothing but a push/pop.
The trade is that hit-testing uses the unscaled bounds while the animation runs, so a click during
those few frames lands a pixel or two off. At `SPEED` that window is under a fifth of a second and
the frame is not yet something the user is aiming at.
**Closing**
A frame that animates out has to outlive the call that closed it. `beginClose` only starts the
animation; the owner polls `finished` each frame and does the actual removal when it comes back true.

- `val isClosing: Boolean get()`
- `val finished: Boolean get()`
- `fun beginClose()`
- `fun advance(): Float`
- `fun push(m: UMatrixStack, eased: Float, x1: Float, y1: Float, x2: Float, y2: Float): Boolean`<br>Wrap a frame's drawing in the pop transform, scaling about the centre of the given bounds. Returns true when a matrix was pushed, and the caller must `pop` afterwards - an animation at rest pushes nothing at all, so a settled UI pays no cost here.
- `fun pop(m: UMatrixStack, pushed: Boolean)`

## BrassInert

```kotlin
interface BrassInert
```

- `val inert: Boolean`

## BrassKeyLayer

```kotlin
interface BrassKeyLayer
```

A floating layer that gets **first refusal** on key presses - ahead of keyboard navigation, ahead
of Escape, and ahead of the focused text field.
**Why the focused field is not enough**
`BrassScreen` skips its whole keyboard-navigation block while a text field has
focus, and rightly so: Tab and Enter belong to the field, and Space is a character. But a layer
like `BrassCommandPalette` is *built* around a focused field whose
up, down and Enter belong to the **list beside it** rather than to the caret. Without this hook the
palette is keyboard-first in design and mouse-only in practice - the arrows do nothing and Enter
inserts a newline.
Escape reaches `BrassDismissable` eventually, but only after it has first blurred the field, so a
palette took two presses to close. A layer implementing this can take it on the first.
Only the **topmost** implementor is asked, and only until one returns true. A layer that does not
recognise a key must return false so the key falls through to the field it was typed into.

- `fun onLayerKey(keyCode: Int, modifiers: UKeyboard.Modifiers?): Boolean`

## BrassLifecycle

```kotlin
object BrassLifecycle
```

Teardown for components, which Elementa does not provide.
**Why this exists**
Nothing in the toolkit could learn that it had been removed from the tree, and the cost of that
showed up as workarounds in five different files:
- `BrassState.bind` handed back an unsubscribe handle that both of its callers discarded, so a
  state outliving a screen kept every widget bound to it - and through them the whole screen -
  alive for the process lifetime. Its own docs told the caller to hold the handle and call it
  "when the screen closes", with no way to know when that was.
- `BrassThemeCard` registered a theme listener that unsubscribed itself *the next time it
  happened to fire*, so a card on a closed screen stayed registered until some unrelated retheme.
- `BrassContextMenu` kept the open menu in a static field cleared only by `dismiss()`, so closing
  a screen with a menu up retained that screen forever.
- `BrassTooltip`, `BrassDevMode` and the toast stack all reached for `WeakHashMap` or static
  references as a substitute for being told when to let go.
One hook removes the need for all five.
**How detachment is detected**
By polling, because there is nothing to hook. Registered components are swept every
`SWEEP_INTERVAL` frames and anything no longer genuinely connected to a root (see
`BrassTree.isAttached` - a removed component keeps its stale `parent` pointer, so the cheap walk
is not enough) has its disposers run and is dropped.
Polling is affordable precisely because the set is small: only components that actually registered
something appear in it, not the whole tree. A screen with a dozen bindings sweeps a dozen ancestor
walks twice a second.

- `const val SWEEP_INTERVAL = 30L`
- `fun onDetach(c: UIComponent, action: () -> Unit): () -> Unit`
- `fun disposeNow(c: UIComponent)`
- `fun disposeTree(root: UIComponent)`
- `fun sweep()`
- `val registrationCount: Int get()`

## Top-level functions in BrassLifecycle.kt

Package `net.swzo.brass.ui.kit.base`.

- `fun UIComponent.disposeWith(action: () -> Unit): () -> Unit`

## BrassMetrics

```kotlin
object BrassMetrics
```

The handful of numbers that describe how the toolkit's chrome sits in space.
**Why this exists**
`EDGE` was declared six times - in `BrassBounds`, `BrassResize`, `BrassWindow`, `BrassPopup`,
`BrassContextMenu` and `BrassTooltip` - for the same concept, at **two different values** (2 and
4). `KEEP_VISIBLE` and `DOUBLE_CLICK_MS` were each declared three times. Nothing enforced that a
window and the popup floating over it agreed about how close to the screen edge either may sit, so
they didn't.
These are `const`, so referencing them costs exactly what the literal did.

- `const val FRAME_EDGE = 2f`
- `const val FLOATING_EDGE = 4f`
- `const val KEEP_VISIBLE = 80f`<br>How much of a dragged frame must stay on screen. A frame dragged fully past an edge can never be dragged back, so every drag clamp keeps at least this much of the title bar reachable.
- `const val DOUBLE_CLICK_MS = 300L`
- `const val CARD_GAP = 4f`
- `const val CURSOR_GAP = 10f`

## BrassMotion

```kotlin
object BrassMotion
```

The one motion for moving between views: switching pages (`BrassPages`, tabs
and nav rails) and going into or out of a level (`BrassNavStack`) all glide
the same way. The arriving view comes in from its side on a spring (quick to start, a long gentle settle, no
bounce) and fades in early; the leaving one drifts a little the other way and fades out early, so the two are
never half-seen over each other. Offsets snap to whole pixels, so pixel art stays crisp.

- `const val DURATION = 0.55f`<br>How long a move takes, in seconds: unhurried, most of it the settle.
- `const val TRAVEL = 0.35f`<br>How far the arriving view starts out (of the width or height): a glide, not a full sweep.
- `const val DRIFT = 0.12f`<br>How far the leaving view drifts the other way.
- `const val OUT = 0.4f`<br>By what share of the move the old view has faded out, and the new one in.
- `const val IN = 0.5f`
- `fun smooth(t: Float): Float`<br>Ease in-out (quintic smootherstep).
- `fun spring(t: Float): Float`<br>A critically damped spring from 0 to 1 over the move, scaled to land exactly on 1.
- `fun arrive(progress: Float, direction: Int, size: Float): Float`<br>Where the arriving view sits at `progress` (0..1), coming from `direction` (+1 / -1) across `size`.
- `fun drift(progress: Float, direction: Int, size: Float): Float`<br>Where the leaving view sits at `progress`, drifting away from `direction` across `size`.
- `fun fadeIn(progress: Float): Float`<br>The arriving view's opacity at `progress`.
- `fun fadeOut(progress: Float): Float`<br>The leaving view's opacity at `progress` (0 once it's gone).

## BrassProxy

```kotlin
object BrassProxy
```

Lets one component stand in for a widget's click target - the label-activates-the-checkbox
behaviour every desktop UI has, where the caption beside a toggle is part of the toggle.
```kotlin
val toggle = BrassToggle(false)
val label = BrassText.body("Show FPS")
toggle.proxiedBy(label)      // clicking or hovering the label now drives the toggle
```
Binding forwards two things:
- **Clicks** call the target's `BrassWidget.proxyActivate`, which is what the widget does on a
  click of its own (toggling, ticking, pressing).
- **Hover**, via `BrassWidget.proxyHovered`, so the widget lights up while the cursor is over the
  proxy. Without this the label would be clickable but dead-looking, which reads as a bug rather
  than a feature - the affordance is the point.
A widget can have any number of proxies, and a proxy can be any component: a text label, an icon,
a whole row container. Binding a row is the usual case, since it makes the entire line clickable.

- `fun bind(proxy: UIComponent, target: BrassWidget): UIComponent`

## Top-level functions in BrassProxy.kt

Package `net.swzo.brass.ui.kit.base`.

- `fun <T : BrassWidget> T.proxiedBy(proxy: UIComponent): T`

## BrassState

```kotlin
class BrassState<T>(initial: T)
```

A value widgets can **watch**. Assign to `value` and everything bound to it updates.
The alternative it replaces is driving the UI from a tick callback - `addUpdateFunc { bar.progress =
job.progress }` - which works but puts the wiring in the wrong place: the screen ends up polling
state it does not own, once a frame, whether or not anything changed, and every new widget that
cares about the same value adds another line to the same loop. With a state object the value is
pushed once, when it actually changes, to however many widgets are listening.
```
val progress = BrassState(0f)
BrassProgressBar("Downloading").bind(progress) childOf card
// ...from wherever the work happens:
progress.value = downloaded.toFloat() / total
```
**Lifetime**
A binding is a strong reference from the state to the widget, so a state that outlives a screen
keeps that screen's widgets alive with it. For the usual case - a state created by the screen that
uses it - both die together and there is nothing to do. For a **long-lived** state (an object that
outlives any one screen), keep the handle `onChange` returns and call it when the screen closes.
Not thread-safe by design: bindings touch components, and Elementa components must only be touched
from the render thread. Set `value` from there. Work happening off-thread should hop back first -
the same rule that already applies to touching any widget.

- `var value: T`
- `fun onChange(listener: (T) -> Unit): () -> Unit`<br>Call `listener` whenever the value changes, and once immediately with the current value so a freshly bound widget shows the right thing without waiting for the first change. Returns a handle that removes the listener. Ignore it for a state scoped to one screen; keep it for a state that outlives one (see the lifetime note above).
- `fun update(transform: (T) -> T)`
- `fun <R> map(transform: (T) -> R): BrassState<R>`
- `fun <U, R> combine(other: BrassState<U>, combine: (T, U) -> R): BrassState<R>`
- `fun filter(predicate: (T) -> Boolean): BrassState<T>`
- `fun unbindAll()`

## BrassStats

```kotlin
object BrassStats
```

Frame instrumentation for the dev overlay: frame rate, frame time, how many widgets were painted
versus culled, and how much drawing each frame actually asked for.
Counters are reset at the top of every frame by `beginFrame` and read by `BrassDevMode` after the
frame is drawn. Collection is a handful of integer increments and stays on permanently - the cost
is far below the noise floor, and numbers that only exist while you are looking at them are no use
for finding a regression.
**On "draw calls"**
`quads` counts quads submitted through the toolkit's own painting helpers. It is a **lower bound**
on real GPU work, not a GPU counter: Elementa's own components (`UIText`, `UIImage`,
`ScrollComponent` chrome) draw through paths this cannot see, and the renderer batches. Treat it
as a relative measure - useful for "this screen got twice as expensive", not for absolute cost.

- `var fps: Float`
- `var frameMs: Float`
- `var paintedWidgets = 0; private set`
- `var culledWidgets = 0; private set`
- `var quads = 0; private set`
- `var glyphRuns = 0; private set`
- `var lastPainted = 0; private set`
- `var lastCulled = 0; private set`
- `var lastQuads = 0; private set`
- `var lastGlyphRuns = 0; private set`
- `var componentCount = 0`
- `var widgetCount = 0`<br>Widgets present in the tree, recomputed alongside `componentCount`. The cull rate is derived from this against the number actually painted, rather than from a counter incremented at a cull site. Culling happens inside Elementa - a skipped widget's draw never runs, so there is nowhere in our code to count it. Comparing "in the tree" against "painted this frame" measures the real thing from the outside.
- `var paused = false`
- `fun painted()`
- `fun culled()`
- `fun quad(n: Int = 1)`
- `fun glyphRun()`
- `fun beginFrame(root: UIComponent?)`
- `fun cullRate(): Float`

## BrassTree

```kotlin
object BrassTree
```

Walking the component tree, once.
**Why this exists**
Eight places in the toolkit had each written the same ancestor loop - "climb `parent` until you
find X, guarding against the root, which is its own parent" - and they had settled on **three
different termination conditions**: `!hasParent`, `p === node`, and `!p.children.contains(node)`.
Only the last is actually correct for "is this still in the tree": Elementa leaves a removed
component's `parent` pointing at its old parent, so a subtree detached by a closing popup still
climbs all the way to the root and reports itself attached. Two call sites got that right and six
did not, which is the kind of divergence that only shows up as a stale tooltip hanging over a
window that closed.

- `fun isDescendantOf(c: UIComponent, ancestor: UIComponent): Boolean`
- `fun isAttachedTo(c: UIComponent, root: UIComponent): Boolean`<br>Whether `c` is still genuinely connected to `root` - every ancestor must actually still list the one below it. The stricter counterpart to `isDescendantOf`, and the right question for *lifetime*: a component removed from the tree keeps its stale `parent` pointer, so the cheap walk says yes long after it has stopped being drawn.
- `fun isAttached(c: UIComponent): Boolean`
- `fun rootOf(c: UIComponent): UIComponent`
- `fun ancestors(c: UIComponent): Sequence<UIComponent>`
- `fun <T : Any> descendantsOfType(root: UIComponent, type: Class<T>): List<T>`

## BrassUiSession

```kotlin
object BrassUiSession
```

Put the toolkit's global state back to how it starts.
**Why this exists**
A handful of the toolkit's pieces are `object`s holding mutable state: the frame clock, the frame
counters, the entrance phase, the ambient fade, the cursor request, the tooltip's hover, the open
context menu. That is a defensible trade for a single-screen game GUI - the alternative is
threading a context through every `draw` signature Elementa has already fixed - but it has two
costs, and this addresses both.
**Testing.** Nothing could be exercised in isolation, because the previous test would have left**
state behind. A `reset()` between cases is all that was missing.
**Screen transitions.** A screen that closes mid-animation leaves the ambient fade below 1 and the**
entrance phase mid-cascade; the next screen then opens with its first frame already faded.
Deliberately *not* an attempt to remove the globals. They are the right shape for the problem; they
simply need a way back to a known state.

- `fun reset()`

## BrassValue

```kotlin
interface BrassValue<T>
```

One contract for every control that holds a value.
**Why this exists**
The twelve stateful widgets had twelve different answers to "read it, write it, listen to it":
| | read | write | notifies? |
|---|---|---|---|
| `BrassToggle` | `toggled` | `set(v)` | yes |
| `BrassCheckbox` | `checked` | `set(v)` | yes |
| `BrassTabSwitch` | `selectedIndex` | `select(i)` | yes |
| `BrassDropdown` | `selected` | - | - |
| `BrassSlider` | `value` | - | - |
| `BrassScrollSelector` | `selectedIndex` | - | - |
| `BrassTextInput` | `text` | `setTextSilently(v)` | **no** |
| `BrassColorPicker` | `picked` | `set(c)` | **no** |
Three separate problems in one table. Four controls were **write-only from the caller's side** - a
slider could not be moved, a dropdown could not be selected, so "restore the saved settings into
this form" was simply not expressible. `set` fired the callback on two widgets and deliberately did
not on two others, so the same method name meant opposite things. And the constructor callback was
the only listener slot there was: no second listener, no removal, no registering one after
construction.
Here `value` always notifies, `setSilently` never does, and `onChange` returns a handle. The old
names survive as aliases so nothing at a call site has to change at once.

- `var value: T`
- `fun setSilently(value: T)`
- `fun onChange(listener: (T) -> Unit): () -> Unit`<br>Call `listener` whenever the value changes. Returns a handle that removes it. Unlike the constructor callback this can be called any number of times, at any point in the widget's life.
- `fun bind(state: BrassState<T>): () -> Unit`

## BrassValueHolder

```kotlin
class BrassValueHolder<T>(initial: T, onApply: (T) -> Unit = {})
```

The state and plumbing behind `BrassValue`, for a widget to compose.
Kotlin interfaces cannot hold state, and the alternative - repeating the listener list, the
equality guard and the re-entrancy guard in twelve widgets - is exactly the duplication this whole
contract exists to remove.
@param initial the starting value
@param onApply called when the value changes, to update whatever the widget draws from

- `var value: T`<br>The three writes are deliberately separate rather than one setter with flags: - `value` - the widget must show it *and* announce it (a user interaction, or code setting it) - `setSilently` - show it, do not announce it (syncing one control from another) - `notifyNow` - announce it, do not re-apply it
- `fun setSilently(newValue: T)`
- `fun onChange(listener: (T) -> Unit): () -> Unit`
- `fun notifyNow(v: T)`
- `fun bind(owner: UIComponent, state: BrassState<T>): () -> Unit`

## BrassWidget

```kotlin
abstract class BrassWidget(var accent: BrassAccent = BrassAccent.DEFAULT) : UIComponent()
```

The base every Brass* widget extends, and the source of the toolkit's look and feel:
- **Raised "keycap" render**: a flat fill, a 1-px inner border on all four sides, a 1-px outer ring
  just outside it, and a 2–3-px **bottom edge** (a soft shadow + a coloured or dark lip) so the control
  reads as a physical pixel button sitting above the surface. `flat` drops the ring/edge; `rounded`
  swaps to a rounded rect.
- **Per-widget animated colours**: fill / border / text / outer / bottom each *lerp* toward their
  target every frame (hover / selected / accent).
- **Entrance cascade**: on first appearance the widget fades in and drops into place, staggered by its
  distance from the top-left so a screenful sweeps in diagonally.
- **Accent**: `accent` tints the control (see `BrassAccent`); the default accent uses neutral element
  colours.
Subclasses implement `drawContent` to paint their interior; the base hands them the current pixel
bounds and exposes the live animated `bgColor`/`borderColor`/`textColor`.

- `var active: Boolean`
- `var disabledReason: String?`
- `fun disable(reason: String? = null)`
- `fun enable()`
- `var selected: Boolean`
- `var selectable: Boolean`
- `var chrome: BrassChrome`
- `var flat: Boolean`
- `var transparent: Boolean`
- `var chromeless: Boolean`
- `var rounded: Boolean`
- `var roundness: Float`
- `var entranceEnabled: Boolean`
- `var opacity: Float`
- `var proxyHovered: Boolean`
- `var clickable: Boolean`
- `fun settleColors()`<br>The next frame shows the colours for the current state at once, without the ease: for a state set in code (a selection restored after a rebuild, a value from the server) rather than by the player, so a refresh never replays a transition. A widget's first frame always lands this way, so one built and then selected doesn't fade into its selection.
- `open fun proxyActivate()`<br>What a click on this widget *means* - toggling, pressing, ticking. Subclasses that do something on click override this, which lets any other component stand in for them via `BrassProxy`. Deliberately separate from the widget's own click listener: the listener is about *where* the click landed, this is about what it does. Named `proxyActivate` rather than `activate` because Elementa's UIComponent is full of final members and a collision is a link-time crash, not a compile error.

Called on `BrassWidget` itself:

- `const val COLOR_SPEED = 14f`
- `const val MOVE_SPEED = 16f`
- `const val PRESS_SPEED = 28f`
- `const val PRESS_TRAVEL = 1f`
- `const val ENTRANCE_RISE = 4f`
- `const val ENTRANCE_SPEED = 8f`
- `const val ENTRANCE_DELAY_FACTOR = 0.0004f`
- `const val ENTRANCE_DELAY_MAX = 0.10f`
- `val SOFT_SHADOW: Color get()`
- `const val FOCUS_RING = 2f`
- `const val BLEED_X = 1f`
- `const val BLEED_TOP = 1f`
- `const val BLEED_BOTTOM = 4f`
- `const val CULL_BLEED = BLEED_BOTTOM + 1f`<br>Margin added when culling. The largest bleed on any side, plus a pixel of slack - a widget must not blink out while part of its ring or lip is still on screen.
