# Keyboard and focus

Every brassui screen can be used from the keyboard. This page explains how focus moves, what each key does, and how to make your own widgets take part. Members are listed on [[API-Base]].

## The keys

| Key | What it does |
|---|---|
| Tab / Shift+Tab | move focus to the next / previous focusable widget, in screen order |
| Enter, Space | activate the focused widget (press a button, toggle a toggle, open a dropdown) |
| Arrow keys | inside the focused widget: move in a tab strip, a list, a slider, a dropdown menu |
| Escape | unwind one step: text field focus, then the focus ring, then the top layer, then the screen |
| Ctrl+C | copy a focused label made `copyable()` |
| F11, Ctrl+M, Ctrl+W | maximise, collapse, close the window |
| Ctrl+Shift+D / L / S | inspector, layout audit, screenshot |

A focused widget draws a 2-pixel accent ring. The ring only shows once the player has used the keyboard (`BrassFocus.showRing`), so mouse users don't see it.

## BrassFocus

```kotlin
object BrassFocus {
    var showRing: Boolean
    val focused: UIComponent?
    fun isFocused(c: UIComponent): Boolean
    fun focus(c: UIComponent?, fromKeyboard: Boolean = false)
    fun clear()
    fun moveNext(root: UIComponent, backwards: Boolean = false): Boolean
    fun activate(): Boolean
    fun handleKey(keyCode: Int): Boolean
    fun tabStops(root: UIComponent): List<UIComponent>
}
```

Focus something when a screen opens, so the player can start typing:

```kotlin
val search = BrassSearchField("Search items…") { q -> filter(q) }
Window.enqueueRenderOperation { BrassFocus.focus(search) }
```

`tabStops(root)` is the Tab order: every focusable widget that is visible, attached and not inside an inert subtree (an inactive page, a nav-stack level underneath).

## Making a widget focusable

Implement `BrassFocusable`:

```kotlin
interface BrassFocusable {
    val focusable: Boolean get() = true
    fun onFocusGained() {}
    fun onFocusLost() {}
    fun onActivate(): Boolean = false
    fun onKeyPressed(keyCode: Int): Boolean = false
}
```

```kotlin
class Stepper : BrassWidget(), BrassFocusable {
    var value = 0

    override fun onActivate(): Boolean { value++; return true }

    override fun onKeyPressed(keyCode: Int): Boolean = when (keyCode) {
        GLFW.GLFW_KEY_RIGHT, GLFW.GLFW_KEY_UP -> { value++; true }
        GLFW.GLFW_KEY_LEFT, GLFW.GLFW_KEY_DOWN -> { value--; true }
        else -> false
    }

    override fun drawContent(m: UMatrixStack, x: Int, y: Int, w: Int, h: Int) {
        BrassFont.draw(m, this, value.toString(), x + 4f, y + 4f, textColor)
    }
}
```

Return true from `onKeyPressed` when you used the key, so nothing else handles it. A clickable `BrassWidget` without `BrassFocusable` can still be reached with Tab and activated with Enter: the base turns activation into a click.

## Text fields own the keyboard

While a `BrassTextInput`, `BrassTextArea` or search field has focus, letters go to it and the screen's shortcuts wait. Escape first takes focus away from the field, and only the next Escape closes anything. Hosts with their own shortcuts should check before acting:

```kotlin
if (BrassFocus.focused is BrassTextField) return false
```

`BrassTextInput.onInputKey` sees each key before the field does, which is how autocomplete handles arrows and Enter:

```kotlin
input.onInputKey = { _, key -> if (key == GLFW.GLFW_KEY_DOWN) { suggestions.next(); true } else false }
```

## Key layers

A floating panel that should get keys before anything else (the command palette, a context menu) implements `BrassKeyLayer`:

```kotlin
interface BrassKeyLayer {
    fun onLayerKey(keyCode: Int, modifiers: UKeyboard.Modifiers?): Boolean
}
```

The topmost key layer is asked first; returning true stops the key there.

## Escape and dismissable layers

Anything that should close on Escape implements `BrassDismissable`:

```kotlin
interface BrassDismissable {
    fun dismiss()
    val dismissing: Boolean get() = false
    val escapeDismissable: Boolean get() = true
}
```

Popups, modals, context menus, the command palette and the master/detail push already do. Set `escapeDismissable` to false for a dialog that must be answered with its buttons (`BrassModal(..., dismissOnEscape = false)`).

## Labels and proxies

A checkbox or toggle next to a label should toggle when the label is clicked:

```kotlin
val box = BrassCheckbox(false)
val label = BrassLabel("Show coordinates")
box.proxiedBy(label)
```

`proxiedBy` makes clicks and hovers on the label act on the box, and the box shows hover while the label is hovered.

## Keyboard checklist for a screen

- Tab reaches every control in reading order.
- Enter does the obvious thing on each focused control.
- Escape closes dialogs before the screen.
- A search field or the first input is focused when the screen opens.
