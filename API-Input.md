# Input API

Buttons, choices, values, keybinds and inventory grids. Generated from the brassui 2.17.1 sources: every public class, constructor, property and function, with its doc comment. Guides that explain how to use these are linked from [[API-Reference]].

Packages: `net.swzo.brass.ui.kit.input`

Contents: [BrassAutocomplete](#brassautocomplete) · [BrassButton](#brassbutton) · [BrassCheckbox](#brasscheckbox) · [BrassChips](#brasschips) · [BrassColorPicker](#brasscolorpicker) · [BrassConfirmSlider](#brassconfirmslider) · [BrassDropdown](#brassdropdown) · [BrassIconButton](#brassiconbutton) · [BrassInventoryGrid](#brassinventorygrid) · [BrassInventoryLink](#brassinventorylink) · [BrassKeyChord](#brasskeychord) · [BrassKeybind](#brasskeybind) · [BrassNavRail](#brassnavrail) · [BrassNumberInput](#brassnumberinput) · [BrassRadioGroup](#brassradiogroup) · [BrassRange](#brassrange) · [BrassRangeSlider](#brassrangeslider) · [BrassScrollSelector](#brassscrollselector) · [BrassSearchField](#brasssearchfield) · [BrassSlider](#brassslider) · [BrassSquareButton](#brasssquarebutton) · [BrassTabSwitch](#brasstabswitch) · [BrassToggle](#brasstoggle) · [BrassVirtualSlotList](#brassvirtualslotlist)

## BrassAutocomplete

```kotlin
class BrassAutocomplete(input: BrassTextInput, layer: () -> UIComponent, max: Int = 6, suggest: (String) -> List<Suggestion>, onPick: (Suggestion) -> Unit = { input.setTextSilently(it.value) })
```

- `val isOpen: Boolean get()`
- `fun close()`

### BrassAutocomplete.Suggestion

```kotlin
class Suggestion(val value: String, val label: String = value, val detail: String? = null, val visual: (() -> UIComponent)? = null)
```

## BrassButton

```kotlin
open class BrassButton(var label: String, accent: BrassAccent = BrassAccent.DEFAULT, onClick: () -> Unit = {}) : BrassWidget(accent), BrassFocusable
```

A keycap `BrassWidget` with a centred label that inherits all the base
animation (hover-lift, animated colours, entrance). Give it an `accent` for a coloured call-to-action.

- `var centered = true`
- `var icon: BrassIcons.Icon?`<br>A pixel icon before the label (a nav rail's sections, say); none by default.
- `fun labelWidth(): Float`

## BrassCheckbox

```kotlin
open class BrassCheckbox(initial: Boolean = false, fixedAccent: BrassAccent? = null, protected open val icon: BrassIcons.Icon = BrassIcons.CHECK, alwaysShowIcon: Boolean = false, onChange: (Boolean) -> Unit = {}) : BrassWidget(fixedAccent ?: if (initial) BrassAccent.BRASS else BrassAccent.DEFAULT), BrassValue<Boolean>, BrassFocusable
```

A checkbox - a small keycap that goes brass and shows a pixel check glyph when ticked.
The accent is swapped between `BrassAccent.DEFAULT` and `BrassAccent.BRASS` as it toggles, rather than
being fixed at BRASS: a non-default accent makes `BrassWidget` paint its accent colours unconditionally,
which left an *unchecked* box looking exactly as brass as a checked one.

- `val checked: Boolean get()`
- `fun toggle()`
- `open fun set(value: Boolean)`

## BrassChips

```kotlin
class BrassChips(var maxChipWidth: Float = 120f, var onRemove: ((String) -> Unit)? = null, var onClick: ((String) -> Unit)? = null) : BrassWidget(BrassAccent.DEFAULT)
```

A multi-select shown as removable chips - selected filters, applied tags, chosen recipients.
```kotlin
val chips = BrassChips(onRemove = { filters.remove(it) })
chips.set(listOf("survival", "hardcore", "1.21"))
```
**Why not a row of `BrassTag`s**
`BrassTag` is a *label*: it says something about the thing next to it and
has no notion of being removed. A chip is a control - it has a hit area, a hover state and an X that
has to be aimed at - and a set of them reflows as items are added and removed. Building that from
tag components would mean adding and removing components from the tree every time the selection
changes, in the middle of Elementa's own iteration over them.
So the chips are painted, and the widget owns its own flow: it wraps into as many rows as it needs
and reports `contentHeight` so a `basicHeightConstraint` can grow the container to match. The
colours come from `BrassTagStyle`, so a chip and a tag saying the same thing are the same green.

- `fun set(next: List<Chip>)`
- `fun setLabels(next: List<String>)`
- `val size: Int get()`
- `val labels: List<String> get()`
- `fun contentHeight(): Float`

### BrassChips.Chip

```kotlin
data class Chip(val label: String, val style: BrassTagStyle = BrassTagStyle.NEUTRAL)
```

## BrassColorPicker

```kotlin
class BrassColorPicker(initial: Color = Colors.BRASS_500, onPick: (Color) -> Unit = {}) : BrassWidget(BrassAccent.DEFAULT), BrassValue<Color>
```

A colour picker, laid out as a single **card**: a saturation/value square with a live preview swatch
beside it, a hue strip below, and an editable **hex field** along the bottom. Every gap - card edge to
square, square to swatch, square to hue strip, hue strip to hex field - is the same `PAD`, so it reads
as one tidy panel.
The hex field is a real `BrassTextInput`: type `#1FBF63` and the picker jumps to it; scrub the square
or the hue strip and the field rewrites itself. The two stay in sync without looping because the
write-back uses `BrassTextInput.setTextSilently`, which does not re-fire the field's change callback.
**Smooth, in 8 quads**
Gradients are drawn as **vertex-coloured quads**, not a grid of flat cells: the SV square is a
hue-to-white horizontal quad with a transparent-to-black quad over it, and the hue strip is six quads,
one per 60-degree sector. Eight quads a frame, no texture, no banding at any size.

- `val picked: Color get()`
- `fun set(c: Color)`

## BrassConfirmSlider

```kotlin
class BrassConfirmSlider(var label: String = "Hold to confirm", var confirmedLabel: String = "Confirmed", accent: BrassAccent = BrassAccent.DANGER, var holdSeconds: Float = DEFAULT_HOLD, onConfirm: () -> Unit = {}) : BrassWidget(accent), BrassFocusable
```

Hold it down to confirm - for the one action you cannot take back.
```kotlin
BrassConfirmSlider("Hold to sell 40,000") { market.sell(order) }
```
**Why not a dialog**
A confirmation dialog asks a question the user answers by clicking a button in the same place the
first button was, which is exactly the muscle memory that got them there. It is dismissed by
reflex. A hold is a *deliberate* gesture: it cannot be produced by a double-click, it cannot be
produced by the Enter key landing on a focused default, and it takes long enough that an accident
is caught part-way - let go and it drains back to nothing.
**Why not a slide**
This was a slide-the-handle-across control, and the handle was the problem. It had to be *found*
before the gesture could start (a press on the track did nothing, which reads as a dead control),
it needed a drag, which is the one gesture that is awkward on a trackpad and impossible on a
controller, and once slid it left a grip parked at the far end with nothing left to do - a
confirmed action still wearing an interactive-looking handle. A hold has none of that: the whole
control is the target, press is the whole gesture, and the confirmed state is just a filled button.
**Chrome**
A plain keycap - the same raised fill, ring and bottom lip as `BrassButton`, coloured by `accent`
exactly the way any other danger button is. It used to paint its own recessed track through
BrassCard, on the theory that a hold-to-confirm was closer kin to a progress bar than to a
button. It reads the other way around: this *is* a button, one with an unusually deliberate press,
and a groove in the middle of a row of ordinary buttons looked like a different control entirely
rather than a stricter version of the one beside it. The hold still needs to be *visible* while it
runs, so the progress is a fill swept left to right over the keycap's own interior - the base class
paints the button, `drawContent` only adds the sweep and the label.
**After it fires**
The button stays `confirmed` until `reset` is called, so a caller doing async work can leave the
control showing what happened rather than snapping back to an armed state that invites a second go.

- `var confirmed: Boolean`
- `fun reset()`

## BrassDropdown

```kotlin
class BrassDropdown(options: List<Pair<String, String>>, initial: String = options.firstOrNull()?.first ?: "", onSelect: (String) -> Unit = {}) : UIContainer(), BrassValue<String>
```

An in-place accordion dropdown: a keycap `field` showing the current label and a
chevron that flips when open, and a menu of keycap option rows that expands below (pushing following
content down) so hitboxes track scrolling. The selected row goes brass; picking one collapses the menu.

- `val selected: String get()`
- `var maxMenuHeight: Float`
- `var expanded: Boolean`

## BrassIconButton

```kotlin
class BrassIconButton(var label: String, var icon: BrassIcons.Icon, accent: BrassAccent = BrassAccent.DEFAULT, onClick: () -> Unit = {}) : BrassWidget(accent), BrassFocusable
```

A keycap with a leading pixel `icon` and a label beside it. The icon sits at
the left padding; the label follows, optionally centred in the remaining space.

- `var iconSize = 8`
- `var iconPadding = 5`
- `var centered = false`

## BrassInventoryGrid

```kotlin
open class BrassInventoryGrid(var columns: Int = 9, var rows: Int = 3, var slotSize: Float = 18f, var gap: Float = 1f) : BrassWidget(BrassAccent.DEFAULT)
```

A grid of item slots with drag-and-drop between them. Supports the vanilla gestures (click,
right-click half, shift-click, spread drags) and links several grids into one container via
`linkTo`. Slots are painted directly rather than one widget per slot, so the grid owns its drag
outright. Container-backed hosts approve changes through `canPlace`/`onQuickMove`/`onChange`.

- `var link: BrassInventoryLink`
- `fun linkTo(other: BrassInventoryGrid)`
- `var canPlace: (index: Int, slot: Slot) -> Boolean`
- `var onChange: (() -> Unit)?`
- `var onDrop: (index: Int, held: Slot) -> Boolean`<br>Optional full control over a drag that ends with the cursor over one of this grid's slots. When set and returning true, the drop is taken HERE instead of the generic spread/split landing - the carried stack is then cleared. The old behavior is untouched when this is left as the default, so hosts that want click-like single-item drops (a frequency selector, say) can have them without changing how every other grid distributes stacks.
- `var onQuickMove: (from: BrassInventoryGrid, index: Int) -> Boolean`
- `var onClick: ((index: Int, slot: Slot?, button: Int) -> Unit)?`
- `var interactive: Boolean`
- `var showCounts: Boolean`
- `var singleStack: Boolean`<br>Force every stored stack to a count of 1. For a selector that only cares about *which* item is in the slot: shift-clicking a stack of 64 still lands a single item, and merges never build up.
- `var slotTints: Map<Int, Color>`
- `var keycapSlots: Boolean`
- `var itemTooltip: ((Slot, Int) -> List<Pair<String, Color>>?)?`
- `var showItemTooltips: Boolean`
- `var highlight: ((Slot, Int) -> Boolean)?`
- `var fillWidth: Boolean`<br>Stretch the block of slots to the component's full width, deriving `slotSize` from it each frame instead of using the fixed value. For a grid that should fill the card it sits in - a picker's inventory that must span the whole modal - rather than sitting at a fixed size with slack around it. `slotSize` is then the maximum (fallback) used before the layout has given the grid a width.
- `fun carry(slot: Slot?)`
- `fun moveAllMatching(index: Int)`
- `fun gatherInto()`
- `fun transferTo(target: BrassInventoryGrid, index: Int): Boolean`
- `open val slotCount: Int get()`
- `var align: Align`<br>How the slots are placed inside the component's box. A grid is almost always laid out by something that hands it the full width - `BrassForm.addField` sets `width = 100.percent()` unconditionally - so the block of slots is narrower than the component and something has to decide where the slack goes. Everything below (the card, the hit-testing, the wells) is measured from `originX`, so the three can never disagree. Left by default, so a grid lines up with the other controls in a form instead of sitting adrift in the middle of a row whose width it never asked for.
- `var card: Boolean`
- `fun setSlot(index: Int, slot: Slot?)`
- `fun slot(index: Int): Slot?`
- `fun setContents(next: Map<Int, Slot>)`
- `fun clear()`
- `fun contentWidth(): Float`
- `fun contentHeight(): Float`

### BrassInventoryGrid.Slot

```kotlin
data class Slot(val itemId: String, val count: Int = 1)
```

### BrassInventoryGrid.Align

```kotlin
enum class Align
```

Values: `LEFT`, `CENTER`, `RIGHT`

## BrassInventoryLink

```kotlin
class BrassInventoryLink
```

What a group of `BrassInventoryGrid`s share: the stack on the cursor, and any drag in progress.
**Why this is not on the grid**
A player inventory screen is two grids - the container and the hotbar - and every interesting
interaction crosses between them. Shift-clicking moves an item from one to the other; picking a
stack up in one and dropping it in the other is the *normal* case, not an edge case; and a
left-drag distributing a stack can start in one grid and finish in another.
None of that works if each grid owns its own held stack, because there is only ever **one** cursor.
So the cursor's contents and the drag being performed with it live here, and grids join a link
rather than owning one:
```kotlin
val chest = BrassInventoryGrid(columns = 9, rows = 3)
val hotbar = BrassInventoryGrid(columns = 9, rows = 1)
hotbar.linkTo(chest)   // now shift-click and cross-grid drags work between them
```
A grid that is never linked still has a link of its own, so there is no null case and no branch
between "linked" and "standalone" behaviour.

- `var held: BrassInventoryGrid.Slot?`
- `var onChange: (() -> Unit)?`<br>Called whenever the held stack or any linked grid's contents change.

### BrassInventoryLink.Drag

```kotlin
enum class Drag
```

Values: `NONE`, `EVEN`, `SINGLE`, `SWEEP`

## BrassKeyChord

```kotlin
data class BrassKeyChord(val code: Int = GLFW.GLFW_KEY_UNKNOWN, val ctrl: Boolean = false, val shift: Boolean = false, val alt: Boolean = false)
```

A key or mouse binding: one main input plus whichever modifiers were held with it.
**Why this is a value type**
A binding stored as a bare `Int` cannot express `Ctrl+S` at all, and cannot distinguish "unbound"
from "key 0". It also has no name - every config screen that has ever stored keys as ints has grown
its own `keyName` function, and they disagree about `GLFW_KEY_GRAVE_ACCENT`. Making the chord the
value means `display` is defined once and comparison for conflict detection is `==`.
Mouse buttons live in the same space via `MOUSE_BASE`, so a binding can be "middle click" without
the surrounding code needing a second field to say which kind it is.

- `val bound: Boolean get()`
- `val isMouse: Boolean get()`
- `val display: String get()`
- `val baseName: String get()`
- `val isModifierOnly: Boolean get()`<br>Whether this chord is only a modifier - `Ctrl` with nothing else. A capture widget must reject these: pressing Ctrl on the way to Ctrl+S would otherwise bind Ctrl and stop listening before the S arrived.

Called on `BrassKeyChord` itself:

- `const val MOUSE_BASE = 1_000`
- `val NONE = BrassKeyChord()`
- `fun mouse(button: Int, ctrl: Boolean = false, shift: Boolean = false, alt: Boolean = false)`

## BrassKeybind

```kotlin
class BrassKeybind(initial: BrassKeyChord = BrassKeyChord.NONE, onChange: (BrassKeyChord) -> Unit = {}) : BrassWidget(BrassAccent.DEFAULT), BrassValue<BrassKeyChord>, BrassFocusable
```

Click to capture a key or mouse chord - the control every settings screen needs and the toolkit
had none of.
```kotlin
val bind = BrassKeybind(BrassKeyChord(GLFW.GLFW_KEY_G))
bind.conflictsWith = { chord -> otherBinds.any { it.value == chord } }
```
**Capturing**
Click it and it listens; the next non-modifier press becomes the binding, with whatever modifiers
were held. Escape, Delete and the right mouse button all **unbind** - the behaviours every game's
controls screen has, which users will try without being told.
Escape used to cancel and put the previous chord back, which is the dialog convention and the wrong
one here: a control that is already listening for "the next key you press" has no cancel affordance,
so Escape is the key a user reaches for to mean *clear this*. Restoring instead left them pressing
it repeatedly and watching the binding they wanted gone come straight back.
A press of Ctrl alone is deliberately ignored (`BrassKeyChord.isModifierOnly`): otherwise going for
Ctrl+S binds Ctrl and stops listening before the S is typed.
**Conflicts**
`conflictsWith` is asked whether a chord is already taken, and a conflicting binding is drawn in
the danger colour with a marker. The widget deliberately does **not** refuse the binding: which of
two clashing binds should win is the application's decision, and a control that silently rejects
input is worse than one that shows the clash.
Keys are routed here by the screen while `capturing` is true - see `BrassScreen`.

- `var capturing: Boolean`
- `var conflictsWith: (BrassKeyChord) -> Boolean`
- `fun beginCapture()`
- `fun endCapture()`
- `fun cancelCapture()`

## BrassNavRail

```kotlin
class BrassNavRail(items: List<String>, initialIndex: Int = 0, rowHeight: Float = ROW_H, onChange: (Int) -> Unit = {}, pinnedBottom: Int = 0, pinnedTop: Int = 0, icons: List<BrassIcons.Icon?> = emptyList()) : BrassScrollArea(reserveBar = false), BrassValue<Int>
```

A vertical list of sections, one selected. The last `pinnedBottom` items sit at the bottom of the rail
(Settings, Log out…), the rest from the top. The first `pinnedTop` items are the rail's headline
sections (Overview, Home…): keycaps instead of flat rows, set apart from the rest by a separator.
Rows run to the rail's right edge: the scrollbar draws over them in the rare rail that scrolls.

Called on `BrassNavRail` itself:

- `const val ROW_H = 18f`
- `const val GAP = 3f`
- `const val SEPARATOR_GAP = 4f`<br>Between the headline keycaps' lip and the separator, and the separator and the rows below.

## BrassNumberInput

```kotlin
class BrassNumberInput(val range: BrassRange = BrassRange(0f, 100f, step = 1f), initial: Float = 0f, var suffix: String = "", onChange: (Float) -> Unit = {}) : BrassWidget(BrassAccent.DEFAULT), BrassValue<Float>, BrassFocusable
```

An exact number: a value with a step button at each end, and a middle you can drag to scrub.
```kotlin
BrassNumberInput(BrassRange(0f, 64f, step = 1f), initial = 16f) { count = it.toInt() }
```
**Why not a slider**
`BrassSlider` maps a range onto a track, which is the right control when the *proportion* is what
matters - volume, opacity, a percentage. It is the wrong one when the exact number matters, because
hitting 17 out of 0..64 on a 120-pixel track is a game of skill. Here the steppers guarantee an
exact value, the drag covers the coarse movement, and holding Shift while dragging slows it down for
the last few units.
The bounds and quantisation come from `BrassRange`, shared with the slider, so `0.1 + 0.2` prints
as `0.3` in both rather than each control rounding its own way.
**Chrome**
The same recessed groove `BrassSlider` sits in, filled to `range.fraction(value)` exactly as the
slider fills to its own value - a supporting cue, not the primary read (the number is), which is
why it uses the slider's resting colours rather than brightening on hover the way a slider's own
fill does. The fill spans the **channel between the two steppers** rather than the whole interior,
since the steppers are opaque and a full-width fill simply disappeared under them.
The two steppers are `BrassCard.miniKeycap` - real buttons, not a flat card - because a control
that mixes a raised button into a recessed groove is exactly what a spinner has always looked like
everywhere else it appears. It used to be a raised `BrassChrome.FLAT` keycap with two small flat
cards nested inside it, which read as a button standing next to a slider rather than a member of
the same family - the whole point `BrassRange` exists is that these controls agree on more than
their arithmetic.

## BrassRadioGroup

```kotlin
class BrassRadioGroup<T>(initial: T? = null, onChange: (T?) -> Unit = {}) : BrassValue<T?>
```

Exactly one of a set of `BrassCheckbox`es ticked at a time.
**Why this exists**
Mutual exclusion was open-coded wherever it was needed -
`BrassThemeCard` resolves it in a `syncTo` that every swatch runs
against the live accent - and there was no reusable way to say "one of these". A radio group is
a *value*, not a container: the boxes can be laid out however the screen likes.
```kotlin
val mode = BrassRadioGroup<String>()
mode.register("fast", fastBox)
mode.register("safe", safeBox)
mode.value = "safe"
```

- `fun register(option: T, box: BrassCheckbox): BrassCheckbox`
- `fun boxFor(option: T): UIComponent?`

## BrassRange

```kotlin
data class BrassRange(val min: Float = 0f, val max: Float = 1f, val step: Float = 0f)
```

A bounded numeric range with an optional step - what `BrassSlider`, `BrassNumberInput` and
`BrassRangeSlider` all mean by "a value between min and max".
**Why this exists**
The slider carried `min`, `max`, `step`, a `snap` that rounded to the step, a `fraction` that mapped
value to 0..1, its inverse for a click position, and a `format` that picked a sensible number of
decimals from the step. Three more controls need exactly that arithmetic, and the decimal-picking in
particular is the sort of thing that quietly ends up subtly different in each copy - one showing
`0.30000001`, another `0`.
Pure and immutable, so it is directly testable and can be shared between two handles of the same
slider without either being able to disturb the other.

- `val span: Float get()`
- `fun snap(value: Float): Float`
- `fun fraction(value: Float): Float`
- `fun valueAt(fraction: Float): Float`
- `fun nudge(value: Float, steps: Int): Float`
- `val decimals: Int get()`
- `fun format(value: Float): String`

## BrassRangeSlider

```kotlin
class BrassRangeSlider(val range: BrassRange = BrassRange(0f, 1f), low: Float = 0f, high: Float = 1f, var suffix: String = "", onChange: (low: Float, high: Float) -> Unit = { _, _ -> }) : BrassWidget(BrassAccent.DEFAULT), BrassFocusable
```

A slider with two handles - a filter's "between 20 and 60", a price band, a level range.
```kotlin
BrassRangeSlider(BrassRange(0f, 100f, step = 1f), low = 20f, high = 60f) { lo, hi -> filter(lo, hi) }
```
**Which handle you get**
A press grabs whichever handle is **nearer**, which is the behaviour that needs no explanation. The
one exception is when both sit on the same value: then the side of the press decides, so a collapsed
range can still be opened in either direction rather than being stuck.
The two handles cannot cross. Pushing one past the other clamps it, rather than swapping them -
swapping means the handle under your cursor is suddenly the other one, and the drag you are halfway
through starts doing the opposite of what it was.
Bounds and quantisation come from `BrassRange`, shared with `BrassSlider` and `BrassNumberInput`.
**Chrome**
`BrassSlider` with a second handle, drawn the same way: the same grip riding a pixel proud of the
groove, the same hover glow eased in rather than snapped, the same 1-px inner border capping the
band, and the same centred readout. It used to be a near-miss of the slider rather than a real
match - a flush handle instead of a proud one, a static wash instead of a glow, and no inner border
at all, so its band ran to a bare edge where every other track in the toolkit had a rule. No one of
those looked *wrong* alone, but together they made a control that was clearly not quite the same
thing as the one beside it.

- `var low: Float`<br>Bottom of the selected band. Never above `high`.
- `var high: Float`<br>Top of the selected band. Never below `low`.

## BrassScrollSelector

```kotlin
class BrassScrollSelector(options: List<String>, initialIndex: Int = 0, onChange: (Int) -> Unit = {}) : BrassWidget(BrassAccent.DEFAULT), BrassValue<Int>, BrassFocusable
```

A horizontal option carousel. The selected option sits centred and
bright; neighbours fade at the edges. Click the right half to advance, the left half to go back; the
strip eases (and wraps) to the new index. Chevrons hint the two hit zones.

- `val selectedIndex: Int get()`

## BrassSearchField

```kotlin
class BrassSearchField(placeholder: String = "Search…", var debounce: Float = 0.2f, onSearch: (String) -> Unit = {}) : BrassWidget(BrassAccent.DEFAULT)
```

A text field for filtering: a search glyph, a clear button that appears once there is something to
clear, and a debounce so the filter runs when typing pauses rather than on every keystroke.
```kotlin
BrassSearchField("Filter players…") { query -> table.setRows(BrassFuzzy.rank(query, all) { it.name }) }
```
**Why the debounce is the point**
`BrassTextInput` already reports every change, and for a form field that is right. For a search it
is not: the callback usually re-filters a list, re-sorts it and rebuilds a view, and running that
five times while someone types "diamond" is five times the work for four results nobody saw. The
delay is small enough to feel instant and long enough to collapse a burst of keystrokes into one
pass.
`onSearchNow` fires immediately regardless - for Enter, where the user has said they are done.

- `val text: String get()`
- `var onSearchNow: ((String) -> Unit)?`
- `fun clear()`
- `fun setQuery(query: String)`
- `fun searchNow()`
- `fun <T> filter(items: List<T>, text: (T) -> String): List<T>`

## BrassSlider

```kotlin
class BrassSlider(min: Float, max: Float, initial: Float, step: Float = 0f, format: (Float) -> String = { String.format("%.2f", it) }, onChange: (Float) -> Unit = {}) : BrassWidget(BrassAccent.DEFAULT), BrassValue<Float>, BrassFocusable
```

A slider built from the toolkit's **filled-card** shape (see `BrassCard.filledTrack`) - the same
recessed card the progress bar uses, filled with brass up to the value. A slim grip handle
(`BrassCard.grip`, the scrollbar's handle) rides the fill edge, and the value is drawn centred over
the track, the same readout `BrassRangeSlider` and `BrassNumberInput` use. No Bedrock/OreUI
bevelling: it reads as a card, matching the toggle and the progress bar.
Drawn directly rather than through the keycap base - the control should read as sunk into the panel,
not raised off it - so it sets `chrome = BrassChrome.NONE`.

- `val range = BrassRange(min, max, step)`

## BrassSquareButton

```kotlin
class BrassSquareButton(var icon: BrassIcons.Icon, accent: BrassAccent = BrassAccent.DEFAULT, iconColor: Color? = null, onClick: () -> Unit = {}) : BrassWidget(accent), BrassFocusable
```

A small keycap that shows a single centred pixel `icon` (a
`BrassIcons.Icon`). Used for toolbar / window-control buttons (close, minimise, maximise). The icon
tints with the animated text colour unless `iconColor` pins it.

- `var iconScale = 0.5f`

## BrassTabSwitch

```kotlin
class BrassTabSwitch(options: List<String>, initialIndex: Int = 0, equalWidths: Boolean = false, widths: List<Float?> = emptyList(), var accent: BrassAccent = BrassAccent.BRASS, onChange: (Int) -> Unit = {}) : UIContainer(), BrassValue<Int>
```

A segmented row of keycap tabs, exactly one selected. The active tab animates to the brass accent,
the rest sit neutral; clicking a tab selects it and fires `onChange`.
**Width**
Tabs size themselves to their **own label** by default, so "Shaders" does not get the same slab of
space as "Resource Packs" and short labels stop swimming in empty keycap. Two escapes from that:
- `equalWidths` splits the component's width evenly, the old behaviour, for a control that has to
  line up with something else.
- `widths` pins individual tabs by index; a null entry keeps the measured width. Use it when one
  segment must be a fixed size regardless of its text.
With the default sizing the row is as wide as its content, so give the component
`width = basicWidthConstraint { tabs.contentWidth() }` rather than a guess - see `contentWidth`.

- `val selectedIndex: Int get()`
- `var shrinkToFit: Boolean`
- `fun tooltip(index: Int, title: String, body: String? = null): BrassTabSwitch`<br>A tooltip on one tab: its `title` (usually the tab's label) and what the tab holds.
- `fun contentWidth(): Float`
- `fun onArrow(forward: Boolean)`
- `fun select(index: Int)`

## BrassToggle

```kotlin
class BrassToggle(initial: Boolean = false, onChange: (Boolean) -> Unit = {}) : BrassWidget(BrassAccent.DEFAULT), BrassValue<Boolean>, BrassFocusable
```

A toggle built from the same **filled-card** shape as the slider and progress bar (see
`BrassCard.filledTrack`): a recessed card that fills with brass as it turns on, with a grey grip knob
(`BrassCard.grip`) sliding from the left to the right of the track. Off is an empty card with the knob
at the left; on is a brass-filled card with the knob at the right. No Bedrock/OreUI bevelling.
Rendered directly rather than through the keycap base: the switch should sit *into* the surface, not
raised off it. It still extends `BrassWidget` for the hover state and animation plumbing, but sets
`transparent` and `flat` so the base paints no keycap of its own.

- `val toggled: Boolean get()`
- `fun toggle()`
- `fun set(value: Boolean)`

## BrassVirtualSlotList

```kotlin
class BrassVirtualSlotList(slotSize: Float = 18f, gap: Float = 2f, var showNames: Boolean = true) : BrassInventoryGrid(columns = 1, rows = 1, slotSize = slotSize, gap = gap)
```

A virtualized, scrollable one-column list of item slots - a catalogue or search-result list where
the rows are **real** `BrassInventoryGrid` slots.
The whole drag vocabulary works exactly as it does in a grid: a row can be picked up, dragged into
any linked grid, shift-clicked, spread over by a drag, and hovered for its item tooltip or a
`highlight` - because the list *is* a grid (one
column, arbitrarily many rows) that happens to paint only the rows in its viewport. That is what
keeps a catalogue of ten thousand entries cheap: a row that is not on screen is never painted,
hit-tested or tooltipped, while the rows that are on screen behave like normal inventory slots.
**Why "portal" rows matter**
A painted-only list (see `BrassVirtualList`) cannot participate in
the shared cursor: an item dragged from it has nowhere to live, and the carried stack renders
*under* whatever card surrounds the list. Here the list joins the same
`BrassInventoryLink` the slots around it use, so the carried stack is painted above the card and
drops anywhere - a frequency slot, another grid, or dead space to discard.

- `fun setItems(ids: List<String>)`
- `var scrollOffset: Float`
