# Dialogs and overlays

Things that float over a screen: dialogs, sub-windows, menus, the command palette, tooltips and toasts. They all attach to the screen on the next frame, so it's safe to open them from a click handler. Members are on [[API-Surface]].

| Need | Use |
|---|---|
| ask one question, confirm something | `BrassModal` |
| a small form or tool window | `BrassPopup` |
| actions for a thing under the cursor | `BrassContextMenu` |
| search every command | `BrassCommandPalette` |
| explain a control | `BrassTooltip` |
| report what just happened | `BrassToast` |

## BrassModal

![modal](images/modal.gif)

```kotlin
class BrassModal(
    title: String,
    width: Float,
    height: Float,
    showClose: Boolean = true,
    dismissOnEscape: Boolean = true,
    onClose: () -> Unit = {},
)
```

| Member | Meaning |
|---|---|
| `body { container -> }` | build the body; it fills the space above the footer |
| `scrollBody()` | a `BrassScrollArea` filling the body, for long content |
| `footer(vararg buttons)` | the buttons, pinned to the bottom right, wrapping if needed |
| `show(root)` / `dismiss()` | open and close |
| `popup` | the `BrassPopup` underneath |

```kotlin
fun confirmDelete(world: World) {
    lateinit var modal: BrassModal
    modal = BrassModal("Delete \"${world.name}\"?", 220f, 100f)
        .body { b ->
            BrassWrappedLabel("The world and its backups are removed. This can't be undone.")
                .constrain { width = 100.percent() } childOf b
        }
        .footer(
            BrassButton("Cancel") { modal.dismiss() },
            BrassButton("Delete", BrassAccent.DANGER) { modal.dismiss(); delete(world) },
        )
    modal.show(background)
}
```

Conventions: the title is the question; the body is at most two lines; the neutral key comes first and the answer last; a destructive answer uses `DANGER`. For an action that can't be undone, put a `BrassConfirmSlider` in the body instead of a plain button. A modal dims everything behind it and takes all input until it closes. `dismissOnEscape = false` makes Escape do nothing, for a question that must be answered.

## BrassPopup

```kotlin
class BrassPopup(
    title: String,
    onClose: () -> Unit = {},
    val modal: Boolean = false,
    showHeader: Boolean = !modal,
    showCloseButton: Boolean = !modal,
    resizable: Boolean = !modal,
    collapsible: Boolean = !modal,
    val dismissOnEscape: Boolean = true,
    scrollingBody: Boolean = true,
)
```

A sub-window whose body is a `BrassForm`, so it takes the same builders (`addTextField`, `addToggleRow`, `addSlider`, `addDropdown`, `addRow`, `addTags`, `addField`, `addButtons`) and reads values back the same way (`text`, `flag`, `number`, `choice`, `values`, `setValues`). See [[Forms]].

```kotlin
BrassPopup("Filter")
    .addDropdown("Dimension", listOf("all" to "All", "overworld" to "Overworld", "nether" to "Nether"), "all")
    .addToggleRow("Only mine", false)
    .show(background, x = 40f, y = 40f, w = 200f, h = 140f)
```

`show(root, x, y, w, h)` places a non-modal window that the player can drag, resize and collapse. `showModal(root, w, h)` centres a modal one. The height is limited to about 80% of the screen and the body scrolls beyond that.

## BrassContextMenu

![context-menu](images/context-menu.gif)

```kotlin
BrassContextMenu(
    listOf(
        BrassContextMenu.Item("Rename") { rename(w) },
        BrassContextMenu.Item("Duplicate") { duplicate(w) },
        BrassContextMenu.Item.separator(),
        BrassContextMenu.Item("Delete") { confirmDelete(w) },
    ),
    rowWidth = 130,
).show(window, mouseX, mouseY)
```

Pass the screen's `window` as the root. Behaviour:

- The first row is highlighted when it opens. Arrows move, Enter picks, Escape closes, and clicking anywhere else closes it.
- Typing jumps to the first row that matches; with more than eight rows a search field appears at the top.
- Past eight rows the menu scrolls with a real scrollbar.
- `footerItems = listOf(...)` pins actions below a divider so they stay visible while the rows scroll.
- Separators split sections and are skipped by the arrows.

`BrassContextMenu.custom(content, width, height)` shows any component in a menu-style popover (autocomplete uses it). `BrassContextMenu.isAnyOpen()` tells your own key handlers to stand back while a menu is open, and `closeOpen()` closes it.

On a list row, hook the right-click:

```kotlin
row.onContextMenu = { x, y -> BrassContextMenu(itemsFor(world)).show(window, x, y) }
```

## BrassCommandPalette

![command-palette](images/command-palette.gif)

```kotlin
val palette = BrassCommandPalette(
    listOf(
        BrassCommandPalette.Command("Open settings", "General", "Ctrl+,") { openSettings() },
        BrassCommandPalette.Command("Theme: Ocean", "Appearance") { BrassThemes.apply("ocean") },
        BrassCommandPalette.Command("Reload resources", "General") { reload() },
    ),
    prompt = "Type a command…",
)
palette.show(window)
```

The palette ranks commands by fuzzy match on the name and shows each one's category and shortcut text. Up and Down move, Enter runs the selection and closes, Escape closes. `setCommands(list)` replaces the list; `onClose` runs when it closes.

## BrassTooltip

![tooltip](images/tooltip.gif)

```kotlin
BrassTooltip.attach(button, "Backups", "Kept for seven days, newest first.")
BrassTooltip.attachLazy(slot, { itemName(slot) }, { itemLore(slot) })
BrassTooltip.attachRich(row, { listOf("Steve" to Colors.UI_TEXT_HOVER, "Officer" to Colors.UI_TEXT_DARK) })
BrassTooltip.detach(button)
```

| Function | Use |
|---|---|
| `attach(c, title, body, accent, follow, delayMs)` | fixed text |
| `attachLazy(c, { title }, { body })` | text read every time the tooltip shows (live values, names that load later) |
| `attachRich(c, { lines })` | several coloured lines, like an item tooltip |
| `attachCustom(c, Custom(size, draw))` | draw anything |
| `detach(c)` | remove it |

Every `attach` returns a handle that removes it too. `follow = false` pins the tooltip near the control instead of following the cursor. Tooltips appear after `BrassTooltip.delayMs` (90 ms); once one has shown, moving to a neighbour shows the next one at once for `warmMs` (700 ms). The card is placed clear of the control it describes, flipping above or to the side near screen edges. Disabled widgets show their `disable("reason")` text as a tooltip automatically.

## BrassToast

![toast](images/toast.gif)

```kotlin
BrassToast.show(background, "Settings saved", BrassToast.Type.SUCCESS)
BrassToast.show(background, "Server unreachable", BrassToast.Type.ERROR)
val upload = BrassToast.show(background, "Uploading…", BrassToast.Type.INFO, sticky = true)
upload.progress = 0.4f
upload.close()
```

Types: `SUCCESS`, `INFO`, `WARN`, `ERROR`, each with its accent and icon. Toasts stack in the bottom-right corner of the root, slide in, and close after 2.6 seconds unless `sticky`. A toast with `progress` set draws a bar. When the column is full the oldest closes. `BrassToast.clear(root)` removes all of them.

## Layers

Overlays are ranked: content, then popups, then modals, then transient things (menus, dropdowns, the palette), then toasts. A menu opened from a modal sits above it; a toast is above everything. See [[Screens-and-Windows]].

## The rule behind all of this

Never add a child to the window from inside a mouse handler with `childOf`; Elementa throws "Cannot modify children while iterating over them". The `show` functions above defer the attach to the next frame for you. For your own floating component, do the same:

```kotlin
Window.enqueueRenderOperation { myOverlay childOf window }
```
