# Text and code

Labels, tags, text input, markdown and code. Members are on [[API-Text]].

## The font

brassui draws text with Minecraft's own font through `BrassFont`, at one size: `BrassFont.PT` is 10 and a line (`BrassFont.LINE`) is 9 GUI pixels. There are no weights or sizes, so hierarchy comes from colour, capitals and position. Widgets paint their own text every frame instead of keeping text components.

| Call | Does |
|---|---|
| `BrassFont.draw(m, component, text, x, y, color, shadow = true, scale = 1f)` | draw a string |
| `BrassFont.width(component, text)` | measured width, cached |
| `BrassFont.fit(component, text, maxWidth)` | the text shortened with "..." to fit |
| `BrassFont.wrap(component, text, maxWidth)` | the text broken into lines |

The font has no single "…" character, so ellipses are three dots; `fit` handles it.

## Labels

```kotlin
BrassLabel("Survival", Colors.UI_TEXT_HOVER)
BrassLabel(world.seed.toString(), Colors.UI_TEXT_DARK).fitWidth().copyable()
BrassWrappedLabel("A longer description that wraps to the width it is given.").constrain { width = 100.percent() }
```

`BrassLabel` is one line, as wide as its text, and ellipsised when its width is constrained narrower.

| Member | Meaning |
|---|---|
| `text`, `tint`, `shadow`, `scale` | what and how it draws |
| `tintedBy { role }` | take the colour from a theme role each frame |
| `fitWidth()` | shrink to the parent's width with an ellipsis |
| `copyable()` | let Ctrl+C copy it when focused |
| `bind(state)` | follow a `BrassState<String>` |

`BrassWrappedLabel` wraps to its width and sets its own height. `contentHeight()` gives that height before layout, and `lastLineWidth()` the width of the last line (for placing something after the text).

`BrassText` has short factories: `label` (a dark caption), `body`, `heading`, `plain`, `flat`, `shadowed`, `wrapped`.

Text roles: titles `UI_TEXT_HOVER`, body `UI_TEXT`, captions and meta `UI_TEXT_DARK`, accent `UI_ACCENT`. See [[Theming]].

## Tags

![tag](images/tag.png)

```kotlin
BrassTag("ONLINE", BrassTagStyle.SUCCESS)
BrassTag("beta", BrassTagStyle.BETA)
BrassTag("custom", Colors.PATINA_400)
```

A 9-pixel pill in small capitals drawn from a glyph sheet. Styles: `SUCCESS`, `WARNING`, `ERROR`, `INFO`, `NEUTRAL`, `STRONG`, `SUBTLE`, `NEW`, `BETA`, `DEPRECATED`. `BrassTag.centeredOn(other)` is a y-constraint that lines a tag up with a label. `BrassTag.drawPill(...)` draws one inside your own widget.

## Relative time

```kotlin
BrassTimeAgo(player.lastSeen)                         // "4m ago", keeps updating
BrassTimeAgo(event.at, suffix = false)                // "4m"
BrassTimeAgo(event.at, absolute = { formatDate(it) }) // tooltip with the full date
```

## Text input

```kotlin
val name = BrassTextInput("", "World name") { text -> preview.text = text }
name.onSubmit = { create(it) }
name.constrain { width = 160.pixels(); height = 18.pixels() }
```

| Member | Meaning |
|---|---|
| `text` | the current text; setting it fires `onChange` |
| `setTextSilently(s)` | set it without firing |
| `onSubmit` | Enter |
| `onInputKey = { char, key -> }` | see keys first; return true to swallow one |
| `selectAll()`, `selectedText` | selection |

The first constructor parameter is `initial`. Standard editing works: selection with Shift, word jumps with Ctrl, copy, cut, paste, undo and redo.

### Search field

```kotlin
val search = BrassSearchField("Search items…", debounce = 0.2f) { q -> table.setRows(search.filter(items) { it.name }) }
search.setQuery("diamond")
search.clear()
```

The callback waits until typing pauses for `debounce` seconds; `onSearchNow` fires on Enter. `filter(items) { text }` ranks items by fuzzy match (`BrassFuzzy`).

### Autocomplete

```kotlin
BrassAutocomplete(input, layer = { window }, max = 6, suggest = { text ->
    onlinePlayers.filter { it.startsWith(text, ignoreCase = true) }
        .map { BrassAutocomplete.Suggestion(it, detail = "online", visual = { BrassPlayerHead(it, size = 12f) }) }
})
```

Suggestions appear under the input as you type. Up and Down move, Enter or Tab picks, Escape closes. `onPick` decides what picking does (by default it sets the input's text to the suggestion's `value`).

## Text area and code editor

```kotlin
BrassTextArea("", "Notes")
BrassTextArea(json, language = "json", lineNumbers = true, indentOnTab = true, wrap = false) { text -> validate(text) }
```

A multi-line editor that scrolls itself; give it a fixed height (`BrassTextArea.heightForLines(n)` helps). By default it behaves like plain text: lines wrap and Tab moves focus. A code host opts in:

| Option | Effect |
|---|---|
| `language` | syntax highlighting |
| `lineNumbers` | a gutter; `markers` highlights line numbers (errors, breakpoints) |
| `indentOnTab` | Tab and Shift+Tab indent and outdent the selection |
| `wrap = false` | one row per line, with a horizontal scrollbar and Shift+scroll |

Editing has session-grouped undo and redo: typing in a burst is one undo step, and moving the caret starts a new one. Hosts building an editor on top of it get `replaceRange(start, end, text)`, `caret`, `selStart` / `selEnd`, `setCaretAndReveal(i)`, `caretLocalPosition()` (for placing a completion popup), `onEditorKey`, `onCaretMoved`, `onHoverOffset` and `highlightOverride` (supply your own spans from a real parser).

## Syntax highlighting

`BrassSyntax` highlights code in `BrassCodeView`, `BrassTextArea`, and fenced blocks in `BrassMarkdown`. The rules file (`assets/brassui/syntax_rules.json`) covers 214 languages under 396 aliases (`kotlin`, `kt`, `json`, `lua`, `java`, `py`, ...). Each language's pattern is compiled the first time it's used. `BrassSyntax.init()` at mod startup moves the file read off the first frame; `supports(language)` checks a name.

## BrassCodeView

![code-view](images/code-view.png)

```kotlin
val view = BrassCodeView(source, language = "kotlin")
view.markers = setOf(12)
view.revealLine(12)
```

Read-only highlighted code with a gutter. Virtualized, so long files are cheap. `setCode(text, language)` replaces it and `text()` reads it back.

## BrassMarkdown

![markdown](images/markdown.png)

```kotlin
BrassMarkdown(changelog) { url -> openLink(url) }
```

Supports `#` to `###` headings, `- ` bullets, `1. ` numbered items, `> ` quotes, `---` rules, fenced code blocks with a language, inline code, bold, italic and links. It scrolls itself. `setText(md)` replaces the text, and `contentHeight()` / `heightFor(width)` measure it for a popup that should fit its content.

## Copying

`BrassCopyChip.copy(text)` puts text on the clipboard; `BrassCopyChip.draw(...)` paints the small copy button with its "copied" flash, for widgets that offer copying a value.
