# Text API

Fonts, labels, tags, text editing, markdown and code. Generated from the brassui 2.17.1 sources: every public class, constructor, property and function, with its doc comment. Guides that explain how to use these are linked from [[API-Reference]].

Packages: `net.swzo.brass.ui.kit.text`

Contents: [BrassCodeView](#brasscodeview) · [BrassCopyChip](#brasscopychip) · [BrassFont](#brassfont) · [BrassFuzzy](#brassfuzzy) · [BrassLabel](#brasslabel) · [BrassMarkdown](#brassmarkdown) · [BrassRelativeTime](#brassrelativetime) · [BrassSmallCaps](#brasssmallcaps) · [BrassSyntax](#brasssyntax) · [BrassTag](#brasstag) · [BrassTagStyle](#brasstagstyle) · [BrassTextArea](#brasstextarea) · [BrassTextField](#brasstextfield) · [BrassTextEdit](#brasstextedit) · [BrassTextInput](#brasstextinput) · [BrassTimeAgo](#brasstimeago) · [BrassWrappedLabel](#brasswrappedlabel) · [Markdown](#markdown)

## BrassCodeView

```kotlin
class BrassCodeView(code: String = "", language: String? = null, var gutter: Boolean = true) : BrassVirtualList<BrassCodeView.Line>(BrassFont.LINE + 2f)
```

Read-only syntax-highlighted code with a line-number gutter - a log, a config file, a stack trace,
a snippet in a docs panel.
```kotlin
BrassCodeView(source, language = "kotlin").constrain { width = 100.percent(); height = 200.pixels() }
```

- `var markers: Set<Int>`
- `fun setCode(code: String, language: String? = this.language)`
- `fun text(): String`
- `fun revealLine(number: Int)`

### BrassCodeView.Line

```kotlin
class Line(val number: Int, val spans: List<BrassSyntax.Span>)
```

## BrassCopyChip

```kotlin
object BrassCopyChip
```

The small copy-to-clipboard chip that sits in the corner of a code surface - the code view, and
each fenced block in a markdown document.
One drawing in one place, because the two hosts paint their own chrome (neither is a component
tree the chip could be added to as a child) and a copy affordance that looks different in the two
places it appears reads as two features. The glyph is the traditional pair of offset pages, drawn
as two 1-px outlines with the front page's fill occluding the back - no icon sheet entry needed.
After a copy it shows a check for `FLASH_MS`, which is the entire feedback: a toast for a copy
would outweigh the action.

- `const val SIZE = 11f`
- `const val FLASH_MS = 1200L`
- `fun flashing(copiedAt: Long): Boolean`
- `fun copy(text: String): Boolean`
- `fun draw(m: UMatrixStack, x1: Float, y1: Float, hovered: Boolean, copied: Boolean)`

## BrassFont

```kotlin
object BrassFont
```

Immediate-mode text drawing for the Re* widgets — a thin shim over Elementa's `UIComponent` font
provider so a widget can paint (and animate the colour of) its own label inside `BrassWidget.drawContent`
and have it lift with the keycap, instead of using a separate retained `UIText` child. Uses the vanilla
font at point size 10 / scale 1 (MC's normal ~9-px line).

- `const val PT = 10f`
- `const val LINE = 9`
- `fun width(c: UIComponent, s: String): Float`
- `fun width(c: UIComponent, s: String, scale: Float): Float`
- `fun draw(m: UMatrixStack, c: UIComponent, s: String, x: Float, y: Float, color: Color, shadow: Boolean = true, scale: Float = 1f)`
- `fun fit(c: UIComponent, s: String, avail: Float): String`<br>Shorten `s` with a trailing "..." until it fits within `avail` pixels, so a label can never paint outside the widget that owns it. Returns `s` unchanged when it already fits. Uses three ASCII dots rather than the "…" character: the ellipsis glyph is not in Minecraft's default font sheet, so it renders as a missing-character box. When even `"..."` will not fit, the text is hard-clipped to whatever whole characters do — better a couple of readable letters than an ellipsis alone, or nothing at all.
- `fun wrap(c: UIComponent, s: String, maxWidth: Float): List<String>`<br>Wrap `s` into lines no wider than `maxWidth` pixels, breaking at word boundaries; existing newlines are preserved, and a single word longer than the limit is hard-broken so a card can never exceed the width. Returns `s` as one line when it already fits.
- `fun invalidateMetrics()`
- `const val SMALL_CAPS = "ᴀʙᴄᴅᴇꜰɢʜɪᴊᴋʟᴍɴᴏᴘǫʀѕᴛᴜᴠᴡxʏᴢ"`

## BrassFuzzy

```kotlin
object BrassFuzzy
```

Subsequence matching with a score - "does this candidate contain the query's letters in order, and
how well".
Used by `BrassCommandPalette` to rank commands and by
`BrassSearchField` to filter a list. Both want the same thing a command
palette anywhere wants: `opw` should find "Open Preview Window", and should rank it above a
candidate where those letters happen to fall mid-word.
Deliberately pure - no components, no state. That makes it the part of the palette that can be
tested directly, which matters because ranking is easy to get subtly wrong and impossible to notice.

- `fun match(query: String, candidate: String): Match?`
- `fun matches(query: String, candidate: String): Boolean`
- `fun <T> rank(query: String, items: List<T>, text: (T) -> String): List<T>`

### BrassFuzzy.Match

```kotlin
data class Match(val score: Int, val positions: IntArray)
```

## BrassLabel

```kotlin
class BrassLabel(text: String, tint: Color = Colors.UI_TEXT, var shadow: Boolean = true, var scale: Float = 1f) : BrassWidget(BrassAccent.DEFAULT)
```

A line of text that animates in like every other widget.
Elementa's `UIText` is a fine text component but it is not a `BrassWidget`, so it appeared instantly
while the controls around it faded and rose into place - the entrance cascade stopped dead wherever
a caption sat. This is text built on the widget base instead, so it inherits the fade, the rise and
the staggered delay for free, and it is one less thing that animates differently from its neighbours.
It paints no keycap (`transparent` + `flat`); it is only text. Size is **intrinsic** by default -
the component measures itself from the string, exactly as `UIText` does - so it drops into existing
layouts that give it a position and let it size itself. Override `width`/`height` as usual when a
layout needs something else.

- `var text: String`
- `var tint: Color`
- `fun tintedBy(role: () -> Color): BrassLabel`<br>Follow a colour role rather than a fixed colour, so the label retints when the theme changes. A `Color` passed to the constructor is a value, captured once - which is right for a label that is deliberately, say, pure red, but wrong for one that meant "the accent colour". `Colors.UI_ACCENT` reads the live theme at the moment it is evaluated, so passing it in leaves the label holding whatever the accent happened to be at construction. Pass the role itself instead: ``` BrassLabel("Connected").tintedBy { Colors.UI_ACCENT } ```
- `fun fitWidth(): BrassLabel`
- `fun copyable(): BrassLabel`
- `fun copy(): Boolean`
- `fun bind(state: BrassState<String>): BrassLabel`

## BrassMarkdown

```kotlin
class BrassMarkdown(initial: String = "", onLink: (String) -> Unit = {}) : BrassVirtualList<Markdown.Row>(BrassFont.LINE + 2f)
```

A read-only **markdown** text view, built on `BrassVirtualList` so long documents scroll like any
other list. Parsing lives in the pure, testable `Markdown` object; this widget adds the wrapping
(re-laid out on resize), the paint, link hit-testing (a ``label`(url)` fires `onLink`) and the
ability to syntax-highlight fenced code blocks. Long lines **wrap** to the widget width, and
`heightFor` reports the natural height so a host (a popup) can size itself to the content.

- `fun setText(text: String)`<br>Set the markdown text (re-parsed and re-wrapped).
- `fun setCode(text: String, language: String?)`
- `fun heightFor(width: Float): Float`<br>The natural height this document needs at `width`, so a host can size a popup to it.
- `fun contentHeight(): Float`<br>The total content height at the current wrap width (the scrollable document).

## BrassRelativeTime

```kotlin
object BrassRelativeTime
```

"How long ago", in words - the arithmetic behind `BrassTimeAgo`.
**Why it is not on the widget**
Same reason `BrassPageWindow` is not on `BrassPagination`: this is the
only part with any logic, and it is the only part that can be tested. Elementa is `compileOnly` in
this module, so a widget's companion object cannot even be *loaded* in a unit test - the class
extends `BrassWidget` and the JVM resolves that supertype before it will hand over a static.
Putting the rules in a plain object is what makes them checkable at all.

- `const val SECOND = 1000L`
- `const val MINUTE = 60 * SECOND`
- `const val HOUR = 60 * MINUTE`
- `const val DAY = 24 * HOUR`
- `const val WEEK = 7 * DAY`
- `const val YEAR = 365 * DAY`
- `const val JUST_NOW = 45 * SECOND`
- `fun format(elapsed: Long, suffix: Boolean = true): String`<br>How long ago `elapsed` millis is, in words. Deliberately coarse: one unit, never "1h 12m". A relative time is a glance, and the moment it needs two units the absolute timestamp is the better answer - which is what `BrassTimeAgo`'s tooltip is for. A negative elapsed - a timestamp in the future, which clock skew between a client and its server produces routinely - reads as "just now" rather than as a nonsensical negative age.
- `fun bucketOf(elapsed: Long): Long`<br>The bucket `elapsed` falls in, so a caller can rebuild the string only when the displayed value would actually change - once a minute for the first hour, once an hour after that, and so on. The offsets keep buckets from different units apart, so "59 minutes" and "1 hour" never collide on the same number and leave the text stale across a unit boundary.

## BrassSmallCaps

```kotlin
object BrassSmallCaps
```

The **small glyph sheets** `BrassTag` draws its text from - one cell per character, with a JSON
atlas beside each sheet giving the cell size and every glyph's advance width:
| sheet | cells | covers |
|---|---|---|
| `small-caps.png` | 26 x 6x9 | `A`–`Z`, case-insensitive |
| `small-numbers.png` | 10 x 4x9 | `0`–`9` |
Both rasterise to **5 px of ink** on a 9-px line box, which is the whole reason they exist together:
a tag's pill is sized to that ink height (see the geometry table on `BrassTag`), so a digit drawn
from the ordinary font - taller, and sitting on a different baseline - visibly broke the line of a
label like `1.21` or `v2`. Anything in neither sheet still falls through to `BrassFont`.
**Why bitmaps and not the font**
The small capitals live in Minecraft's Unicode font pages - so they exist in game and nowhere else.
The standalone UniversalCraft font the desktop build uses covers little beyond ASCII and rendered
every one of them as a missing glyph, so tags came out as rows of blank boxes off-game.
The caps sheet is those exact glyphs, rasterised once out of the running game and committed; in game
the result is pixel-identical to what the font produced, because the pixels came from the font. The
dev command that produced it has been removed - it existed to generate that file, the file is
generated, and a one-shot tool that ships forever is a liability rather than a convenience. The
digits are drawn by hand to match. The trade is that tags no longer follow a resource pack's font -
acceptable, and arguably the point, since their geometry is fixed anyway.

- `val cellHeight: Int get()`
- `fun available(): Boolean`
- `fun width(c: UIComponent, s: String, scale: Float = 1f): Float`<br>Advance width of `s` as `drawString` will lay it out: sheet advances for the characters a sheet carries, the font's own for everything else. Measured through the same rules as drawing, so a caller sizing a box around the text can never be off by a pixel from what lands in it.
- `fun drawString(m: UMatrixStack, c: UIComponent, s: String, x: Float, y: Float, color: Color, scale: Float = 1f): Float`

## BrassSyntax

```kotlin
object BrassSyntax
```

Syntax highlighting for fenced code blocks, driven by `assets/brassui/syntax_rules.json` - 214
languages under 396 aliases, each a single regex with five named groups (`comment`, `string`,
`keyword`, `number`, `macro`).
**Loading and cost**
The JSON is read with Gson, once. What is *not* done up front is compiling the patterns: they run
up to 14 KB each, and compiling all 214 takes ~164 ms against ~20 ms to read the file - building
213 automata a given screen will never use. Each pattern is compiled on the first request for that
language and cached, which costs ~14 ms once and nothing thereafter.
Call `init` during mod startup to take the file read off the first render's critical path;
everything still works without it, just with the parse happening on first use.

- `var lastError: String?`
- `val languageCount: Int get()`
- `fun init()`
- `fun supports(language: String?): Boolean`
- `fun highlight(language: String?, code: String): List<List<Span>>`

### BrassSyntax.Span

```kotlin
class Span(val text: String, val color: Color)
```

## BrassTag

```kotlin
class BrassTag(text: String, tint: Color = BRASS) : BrassWidget(BrassAccent.DEFAULT)
```

A **tag / chip**: a short run of text in a flat outlined rectangle - the top edge of a `BrassCard`
and nothing else. No rounded corners, no drop shadow, no raised bottom lip; a tag is a *label with a
box round it*, not a control, so it must not read as something you can press.
**Geometry**
The pill is exactly as tall as a `BrassLabel` (`BrassFont.LINE`), which is what lets a tag sit inline
with running text without pushing the line apart. That budget is spent precisely:
```
 1 px  outline
 1 px  padding
 5 px  small-capital ink   <- `INK_H`
 1 px  padding
 1 px  outline
 9 px  = BrassFont.LINE
```
The text is drawn in **small capitals** (see `BrassSmallCaps`) precisely because their ink is short
enough to leave that budget room. A font line box is 9 px tall but small-cap ink only occupies the
middle 5 of them, so the glyph run is drawn at the pill's own top and the blank rows above and below
the ink *become* the padding and the outline. Drawing the text lower to "make room" would push the
ink out of the box.
Those glyphs come from a committed bitmap sheet rather than the font, because they exist only in
Minecraft's Unicode font pages and the desktop build has no such font - see `BrassSmallCaps`.
**Digits have a sheet of their own** for the same reason in reverse: they are perfectly available in**
every font, but at full height, so a label like `1.21` drew its numbers two pixels taller than its
letters and sitting on a different baseline - the one place a tag visibly stopped being a single run
of text. Anything else still comes from the font, as it always did.
**Colour**
One `tint` drives the whole chip - outline, a low-alpha wash of the same hue for the fill, and a
brightened shade for the text - so a set of tags reads as one palette. Pick tints from the
companion: the theme set (`BRASS`, `PATINA`, `AMBER`, …) or the semantic aliases (`SUCCESS`,
`WARNING`, `ERROR`, `INFO`, …), which are the theme colours under names that say what they mean.

- `var style: BrassTagStyle?`
- `var tint: Color`
- `var text: String`

Called on `BrassTag` itself:

- `const val BORDER = 1f`
- `const val PAD = 1f`
- `const val INSET = BORDER + PAD`
- `const val INK_H = 5f`
- `const val INK_TOP = 2f`
- `val HEIGHT: Float get()`
- `const val TRAILING = 1f`
- `fun pillWidth(textWidth: Float): Float`
- `fun measure(comp: UIComponent, label: String): Float`<br>Pill width for `label` as it will actually be drawn. Anything laying tags out itself must measure through this rather than measuring a glyph run of its own - the two must agree, and only this one knows whether the text came from the sheet or the font.
- `val BRASS: Color get()`
- `val BRASS_DEEP: Color get()`
- `val PATINA: Color get()`
- `val PATINA_DEEP: Color get()`
- `val AMBER: Color get()`
- `val RUST: Color get()`
- `val NEUTRAL: Color get()`
- `val STEEL: Color get()`
- `val INK: Color get()`
- `val SUCCESS: Color get()`
- `val WARNING: Color get()`
- `val ERROR: Color get()`
- `val INFO: Color get()`
- `val MUTED: Color get()`
- `val NEW: Color get()`
- `val BETA: Color get()`
- `val DEPRECATED: Color get()`
- `val TEXT: Color get()`
- `val CONTAINER: Color get()`
- `val WIDGET: Color get()`
- `val BORDER_TAG: Color get()`
- `val ROOT: Color get()`
- `fun centeredOn(other: UIComponent): YConstraint`
- `fun drawPill(m: UMatrixStack, comp: UIComponent, x: Float, y: Float, label: String, tint: Color, alpha: Float = 1f): Float`

## BrassTagStyle

```kotlin
enum class BrassTagStyle(of: () -> Color)
```

What a `BrassTag` *means*, rather than what colour it is.
**Why this exists**
The tag palette was 22 `Color` constants on `BrassTag`'s companion - `BRASS`, `PATINA`, `AMBER`,
`RUST`, `SUCCESS`, `WARNING`, `NEW`, `BETA`, `DEPRECATED`, plus five tints belonging to the dev
inspector, one of which had to be called `BORDER_TAG` to avoid a name collision. Because a tag took
a raw `Color`, keeping it theme-aware needed `roleFor`: a reverse lookup matching the value back to
the palette entry **by identity**, which works but is a trick, and silently fails the moment a
caller constructs an equal colour rather than passing the constant.
An enum says the intent directly and resolves the colour on read, so a styled tag tracks the theme
by construction with no reverse lookup at all.

Values: `SUCCESS`, `WARNING`, `ERROR`, `INFO`, `NEUTRAL`, `STRONG`, `SUBTLE`, `NEW`, `BETA`, `DEPRECATED`

- `val color: Color get()`

## BrassTextArea

```kotlin
class BrassTextArea(initial: String = "", placeholder: String = "",  val language: String? = null,  var lineNumbers: Boolean = false,  var indentOnTab: Boolean = false,  var wrap: Boolean = true, onChange: (String) -> Unit = {}) : BrassWidget(BrassAccent.DEFAULT), BrassValue<String>, BrassFocusable, BrassTextField
```

A **multi-line** text field: word-wrapped, scrollable, selectable, with a caret you can move by
clicking, dragging or with the arrow keys.
**Why this exists**
`BrassTextInput` is explicitly single-line — vertical motion and Home/End all mean "the ends" — so
anything needing a description, a MOTD, a command block or a note had nowhere to go.
**Same editor, different layout**
Selection, word motion, the clipboard and every edit come from `BrassTextEdit`, shared with
`BrassTextInput`. This class owns only the part that genuinely differs: turning a string into
wrapped lines, mapping a click to an index, and scrolling vertically instead of horizontally.
That split is new. This widget used to reimplement the editing half and, in doing so, shipped
without selection, without a clipboard and without word-wise motion — so the same keystrokes did
different things in the two fields. They are now the same field with different geometry, which is
what anyone using them already assumed.

- `var markers: Set<Int>`<br>Source line numbers (1-based) to tint red - a diagnostics marker, like BrassCodeView's.
- `val text: String get()`
- `val caret: Int get()`<br>The caret's character index (for hosts: autocomplete, diagnostics, goto-definition).
- `fun selectAll()`
- `fun selectRange(start: Int, end: Int)`
- `fun selectLineAt(index: Int)`<br>Select the whole source line containing `index` (a triple-click).
- `fun deleteToLineStart()`<br>Delete everything before the caret on the current line (Ctrl+Backspace).
- `fun deleteLine()`<br>Delete the whole source line the caret is on.
- `fun deleteWord(forward: Boolean)`<br>Delete a whole word: `forward` eats the word ahead, otherwise the word behind the caret.
- `fun replaceRange(start: Int, end: Int, replacement: String, newCaret: Int? = null)`<br>Replace the character range `start`..`end` with `replacement` (undoable) and move the caret.
- `var contentScale: Float`
- `var onSubmit: ((String) -> Unit)?`
- `var onEditorKey: ((typedChar: Char, keyCode: Int) -> Boolean)?`<br>A hook a host (a code IDE) installs to intercept keys before the editor's own bindings run. Returning true consumes the key entirely (an autocomplete popup owns Up/Down/Enter while it is open); returning false (or null) lets the normal editing keys handle it.
- `var onCaretMoved: (() -> Unit)?`<br>Fired after the caret moves or the text changes (the edit model's onTouch).
- `var onHoverOffset: ((Int) -> Unit)?`<br>Fired with the character offset under the mouse on every mouse move (for Ctrl+hover underlines).
- `var hoverUnderline: IntRange?`<br>A character range to draw an underline under (Ctrl+hover: a symbol that has a definition). Only drawn while Ctrl is held, so it vanishes the moment the modifier is released.
- `val hasSelection: Boolean get()`
- `val selectedText: String get()`
- `val selStart: Int get()`
- `val selEnd: Int get()`
- `fun copySelection()`
- `fun cutSelection()`
- `fun pasteClipboard()`
- `var highlightOverride: ((String) -> List<List<BrassSyntax.Span>>?)?`<br>Replaces `BrassSyntax.highlight` for this field - a host (a code IDE) with a real parser injects semantic spans (locals vs functions vs constants), returning one list of spans per source line. Returning null falls back to the built-in language highlighter.
- `val lineCount: Int get()`
- `fun revealLine(number: Int)`
- `fun setCaretAndReveal(index: Int)`<br>Move the caret to `index` and scroll it into view (used by goto-definition and error jumps).
- `fun caretLocalPosition(): Pair<Float, Float>`<br>The caret's position in widget-local coordinates (top-left = 0,0), for overlays like autocomplete.

Called on `BrassTextArea` itself:

- `fun heightForLines(lines: Int): Float`

## BrassTextField

```kotlin
interface BrassTextField
```

Anything that is a text field for the purposes of "is the user typing right now".
**Why this exists**
`BrassScreen` has to know whether a keystroke belongs to a focused field before it
treats it as navigation — Tab moves focus, Enter and Space activate the focused control, and all
three are characters or editing keys inside a field. That check used to name `BrassTextInput`
*concretely*, so when `BrassTextArea` arrived it was invisible to it: a focused text area had every
Enter swallowed as "activate the focused control" and every Space with it, which is exactly the bug
that made a multi-line field unable to produce a second line.
A marker interface is the fix, and it is the right shape for the same reason it was the bug: the
screen's question is about a *category* of widget, not about one class, and any future field — a
search box, a code editor — joins by implementing this rather than by someone remembering to add a
branch two files away.

- `val focused: Boolean`

## BrassTextEdit

```kotlin
class BrassTextEdit(multiline: Boolean, read: () -> String, write: (String) -> Unit, onTouch: () -> Unit = {})
```

The caret, the selection, and every edit that acts on them — shared by the single-line
`BrassTextInput` and the multi-line `BrassTextArea`.
**Why it is factored out**
These two widgets differ in exactly two things: how a string maps to pixels (one line scrolled
horizontally, versus wrapped lines scrolled vertically), and what the vertical keys mean. Everything
else — what shift+arrow does to the anchor, where a word boundary is, whether Backspace eats a
selection or a character, which modifier is word-wise on a Mac — is identical, and was written twice.
It had already drifted. The text area had no selection at all, no clipboard, and no word-wise motion,
which its own class comment cheerfully documented as a known gap; so "select some text and copy it"
worked in one field and silently did nothing in the other. Sharing the model is what makes the two
fields the same field with different layout, which is what a user assumes they already are.
**What it does not own**
Layout. This works entirely in **character indices** and never measures anything, so it has no
opinion about where index 12 is on screen. Hit-testing, scrolling and painting stay with the widget,
which is the half that genuinely differs.

- `var caret: Int`
- `var anchor: Int`
- `val selStart: Int get()`
- `val selEnd: Int get()`
- `val hasSelection: Boolean get()`
- `val selectedText: String get()`
- `fun canUndo(): Boolean`
- `fun canRedo(): Boolean`
- `fun undo()`
- `fun redo()`
- `fun moveTo(index: Int, extend: Boolean)`
- `fun selectAll()`
- `fun selectWordAt(index: Int)`
- `fun selectLineAt(index: Int)`<br>Select the whole source line containing `index` (triple-click).
- `fun selectRange(start: Int, end: Int)`<br>Select the exact character range `start`..`end` (used to reveal a whole function body).
- `fun setCaret(index: Int, alsoAnchor: Boolean = true)`
- `fun clamp()`
- `fun insert(s: String)`
- `fun replaceRange(start: Int, end: Int, replacement: String, newCaret: Int = start + replacement.length)`<br>Replace `start`..`end` with `replacement` and move the caret to `newCaret`. Undoable.
- `fun deleteSelection(): Boolean`
- `fun erase(forward: Boolean)`
- `fun deleteLine()`<br>Delete the whole source line the caret is on (the line plus its trailing newline; for the last line, the newline that precedes it). A middle line "a\nb\nc" with the caret on b leaves "a\nc".
- `fun deleteWord(forward: Boolean)`<br>Delete a whole word: forward eats the word after the caret, backward eats the word before it.
- `fun deleteToLineStart()`<br>Delete EVERYTHING before the caret on the current source line (Ctrl+Backspace), not a word.
- `fun copy()`
- `fun cut()`
- `fun paste()`
- `fun wordWise(): Boolean`
- `fun lineWise(): Boolean`
- `fun arrow(forward: Boolean, shift: Boolean, lineHome: () -> Int, lineEnd: () -> Int)`
- `fun nextWordBoundary(forward: Boolean): Int`
- `fun wordStart(index: Int): Int`
- `fun wordEnd(index: Int): Int`

## BrassTextInput

```kotlin
class BrassTextInput(initial: String = "", placeholder: String = "", onChange: (String) -> Unit = {}) : BrassWidget(BrassAccent.DEFAULT), BrassValue<String>, BrassFocusable, BrassTextField
```

A text field with the editing behaviour people expect from a real one: click or drag to select,
double-click to select a word, shift+arrows to extend a selection, word- and line-wise motion with
the platform's modifiers, and cut/copy/paste/select-all.
**Selection model**
Owned by `BrassTextEdit`, shared with the multi-line `BrassTextArea`: caret and anchor, word
boundaries, the clipboard, and every edit. What stays here is the single-line half — a horizontal
scroll offset, an advance table for hit-testing, and the rule that vertical keys mean "the ends".
**Platform keys**
MC maps Cmd to "ctrl" on macOS, so `UKeyboard.isCtrlKeyDown` is the platform's primary modifier
either way and Cmd+C/V/X/A work unchanged. The arrow keys differ though, and the mapping follows
each platform's convention:
| | macOS | elsewhere |
|---|---|---|
| word-wise | Alt+arrow | Ctrl+arrow |
| line-wise | Cmd+arrow | Home / End |
Home/End and Up/Down always go to the start/end, since this is a single-line field.

- `var text: String`
- `fun setTextSilently(value: String)`<br>Replace the contents programmatically without firing `onChange` - for syncing this field from another control (e.g. the colour picker writing back the hex as you scrub). Leaves the caret where it sensibly can, and never re-enters the change callback that a two-way binding would loop through.
- `var onSubmit: ((String) -> Unit)?`
- `var onInputKey: ((typedChar: Char, keyCode: Int) -> Boolean)?`
- `val selectedText: String get()`
- `fun selectAll()`

## BrassTimeAgo

```kotlin
class BrassTimeAgo(var timestamp: Long = System.currentTimeMillis(), var suffix: Boolean = true, var tint: Color = Colors.UI_TEXT_DARK, var absolute: ((Long) -> String)? = null) : BrassWidget(BrassAccent.DEFAULT)
```

A timestamp that reads as "how long ago" and keeps itself current - `just now`, `4m ago`,
`3d ago`.
```kotlin
BrassTimeAgo(lastSeen)                     // "12m ago"
BrassTimeAgo(listedAt, suffix = false)     // "12m"
```
**Why a widget and not a helper**
The formatting alone would be a function. The *updating* is the reason this is a component: a
friends list rendered once says "1m ago" for the rest of the session, and every screen that has
ever formatted its own relative times has ended up with some of them stale and some not, depending
on which happened to be rebuilt. Here the text is computed during the draw, so it can only ever be
right.
It costs nothing to do that per frame - it is a subtraction and a comparison - but the *string* is
rebuilt only when `BrassRelativeTime.bucketOf` changes, so a list of two hundred of these is not
allocating two hundred strings sixty times a second.
The formatting itself lives in `BrassRelativeTime`, where it can be tested.
The full timestamp is available on hover, because a relative time is the right default and the
wrong thing to have to guess at when it matters.

- `fun text(): String`
- `fun contentWidth(): Float`

## BrassWrappedLabel

```kotlin
class BrassWrappedLabel(text: String, var tint: Color = Colors.UI_TEXT, var shadow: Boolean = true) : BrassWidget(BrassAccent.DEFAULT)
```

The wrapping counterpart to `BrassLabel` - body text that **word-wraps** to the width it is given
and grows taller as it wraps, drawn entirely through `BrassFont` so it is a real `BrassWidget` (it
shows up in the dev-mode inspector, animates in with its neighbours, and can grow richer later -
e.g. Minecraft `Component` support - without callers changing).
Replaces Elementa's `UIWrappedText`, which is not a widget: it appeared instantly while the controls
around it faded in, and it drew through a path the toolkit's instrumentation cannot see.
Give it a width (usually `100.percent()`); it self-sizes its height from the wrap, so a container
with a `ChildBasedSizeConstraint` height (or a sibling anchored to its `getBottom()`) reflows
correctly when the width changes.

- `var text: String`
- `fun contentHeight(): Float`
- `fun lastLineWidth(): Float`

## Markdown

```kotlin
object Markdown
```

The pure, Minecraft/Elementa-free markdown parser behind `BrassMarkdown` - a small visual subset:
`#`/`##`/`###` headings, `- ` bullets, `1. ` numbered items, `> ` quotes, `---` rules, fenced
code blocks (optionally with a declared language), inline `` `code` ``, `**bold**`, `*italic*`
and ``text`(url)` links. Keeping it dependency-free means it has real unit tests (see
`BrassMarkdownTest`) instead of only being exercised by eyeballing the widget.

- `fun parse(md: String): List<Block>`<br>Parse `md` into blocks. Blank lines are kept (the widget collapses them).
- `fun inline(text: String): List<Run>`<br>Parse inline `bold`, `*italic*`, `` `code` `` and ``text`(url)` out of prose.
- `fun wrap(blocks: List<Block>, width: Float, measure: (String) -> Float, codeHighlight: (String?, String) -> List<Run> = { _, line -> listOf(Run(line, Style.CODE)) }): List<Row>`<br>Word-wrap `blocks` into flat visual `Row`s at `width`. `measure` returns the pixel width of a string; `codeHighlight` turns one fenced-code line into styled runs (a host injects real syntax highlighting; the default is plain CODE-coloured text).

### Markdown.Style

```kotlin
enum class Style
```

Values: `NORMAL`, `BOLD`, `ITALIC`, `CODE`, `HEAD`, `QUOTE`, `LINK`

### Markdown.Run

```kotlin
data class Run(val text: String, val style: Style, val url: String? = null, val color: java.awt.Color? = null)
```

One styled span; `url` is set only for LINK runs and `color` overrides the style colour.

### Markdown.Row

```kotlin
data class Row(val runs: List<Run> = emptyList(), val rule: Boolean = false)
```

One visual row of the rendered document.

### Markdown.Block

```kotlin
sealed class Block
```

#### Markdown.Block.Heading

```kotlin
class Heading(val level: Int, val runs: List<Run>) : Block()
```

#### Markdown.Block.Paragraph

```kotlin
class Paragraph(val runs: List<Run>) : Block()
```

#### Markdown.Block.Bullet

```kotlin
class Bullet(val runs: List<Run>) : Block()
```

#### Markdown.Block.Num

```kotlin
class Num(val index: Int, val runs: List<Run>) : Block()
```

#### Markdown.Block.Quote

```kotlin
class Quote(val runs: List<Run>) : Block()
```

#### Markdown.Block.Code

```kotlin
class Code(val language: String?, val lines: List<String>) : Block()
```

#### Markdown.Block.Rule

```kotlin
object Rule : Block()
```

#### Markdown.Block.Blank

```kotlin
object Blank : Block()
```
