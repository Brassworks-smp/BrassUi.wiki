# Troubleshooting

Problems people run into with brassui, what causes them and how to fix them. Run the layout audit (Ctrl+Shift+L) first for anything layout-related; it names most of these.

## Layout

### StackOverflowError deep inside getHeight or getWidth

A constraint cycle. Common causes:

- A child sized `100.percent()` inside a parent whose size comes from its children.
- A box sized from its content and placed with `alignOpposite = true` (its position depends on its size, which depends on its position). Give it a fixed size, or use `BrassHBox`, which sums its children's widths.
- `getWidth()` called inside `constrain { }` without a receiver, which reads the component's own width. Write `c.parent.getWidth()` or `this@MyWidget.getWidth()`.

### A widget doesn't appear

- It has no height. Many containers measure from their children; a `BrassFlow` needs `height = basicHeightConstraint { flow.contentHeight() }`, a `BrassPanel` either a height or `hug = true`, an accordion its `contentHeight()`.
- It has no width (a `BrassPanel` inside a stack). Give it `width = 100.percent()`.
- Children of a `BrassFlow` were added with `childOf`. Use `flow.add(component, minWidth)`.
- It's inside a `BrassPanel(layout = FREE)` below the space the panel measured; use the default column layout and `add(...)`.

### The bottom edge of buttons is cut off

The keycap lip draws 4 pixels below the widget, and something clips it. Put keycaps in the brass containers (`BrassVBox`, `BrassFlow`, `BrassScrollArea`, `BrassForm`, `BrassPanel`), which leave room, or keep 4 pixels free under them yourself.

### Double borders

A self-framed widget (`BrassTable`, `BrassChart`, `BrassBarChart`, `BrassCodeView`, `BrassTextArea`, `BrassEmptyState`, `BrassQuestCard`, `BrassQuestTree`) inside a `BrassPanel`. Put it under a `BrassSectionHeader` instead, or in `panel.flush()`, or set the empty state's `chrome = BrassChrome.NONE`.

### List rows look like separated buttons

Rows in a `BrassScrollArea()` get the 6-pixel keycap gap. Use `BrassScrollArea.list()`.

### Tabs overlap the button next to them

Give the tab strip `width = min(tabs.contentWidth(), room)`. `pages.tabs()` already has `shrinkToFit` on, so it ellipsises instead of overflowing.

## Clicks and input

### Part of the screen stopped responding to clicks

An invisible container covers it. Elementa gives a click to the topmost component under the cursor, even an empty full-size wrapper added after the others. Size wrappers to the region they're for. The audit's `unclickable` rule finds this.

### "Cannot modify children while iterating over them"

Something was added to or removed from the window inside a mouse handler. Open floating things with their `show` functions (`BrassModal.show`, `BrassPopup.show`, `BrassContextMenu.show`), or wrap your own in `Window.enqueueRenderOperation { }`.

### My button's onMouseClick runs twice, or not at all

A `BrassButton`'s action is its constructor's `onClick`. `onMouseClick` adds a second, separate listener.

### Keys typed in a text field also trigger my shortcuts

Check `BrassFocus.focused is BrassTextField` and `BrassContextMenu.isAnyOpen()` before handling a key.

### Escape opened the pause menu

Fixed in 2.9: screens close on the frame after Escape. Update brassui.

## State

### A list in a hidden tab stopped updating, or lost its data

It was detached to hide it, and `BrassLifecycle` disposed its bindings. Use `BrassPages`, which keeps hidden pages attached.

### A hover card from another tab stays on screen

Hover-driven widgets in an inactive page never get a mouse-leave. Check `BrassCull.visible(this)` before drawing hover state.

### My brassValue doesn't send updates

You changed something inside the current value and assigned the same object back. `value` only publishes when the new value isn't equal to the old one; assign a new object (a copy of the data class, a new map).

### A per-player value is empty when the screen opens

Values sent with `publishTo` aren't kept for late subscribers. Send an "open" action from the screen that publishes the player's current value. See [[Networking-State]].

## Networking

| Symptom | Cause |
|---|---|
| `action.unknown` | the action set isn't loaded on that side: missing `: BrassActions`, missing `@BrassActionSet`, or the class isn't in a mod jar |
| button permanently disabled with a reason | the server's permission decision; a permission mod can grant `brassui.<permission>` |
| `version.mismatch` | client and server run brassui versions with different networking protocols; update both |
| `action.malformed` | the input couldn't be decoded: different classes on each side, or a missing field |
| `timeout` | a handler took longer than 20 s, or never completed its future; use `brassAsyncAction` for slow work and always complete the future |
| `rate.limited` | the player exceeded the action's `BrassRateLimit` |
| `net.unavailable` | no transport bound; networking only works in game or in the desktop app |
| crash on world load: "Tried to register duplicate PermissionNode" | an old brassui; since 2.2 nodes are registered once per permission string |

More on [[Networking-Errors]].

## Packaging

### ResolutionException at startup mentioning org.mongodb.bson

Two mods bundle the same BSON library as a module. brassui 2.4 and later relocate their copy, so update brassui.

### Elementa classes not found when compiling

Depend with `implementation(jarJar("net.swzo.brass:brassui:<version>") {})`. The empty `{}` keeps transitive dependencies; `isTransitive = false` removes Elementa and UniversalCraft from the compile classpath.

### Unknown task ':mod:runClient'

The mod has a task set per Minecraft version: `./gradlew :mod:1.21.1-neoforge:runClient`.

## Desktop app

### The window is blank or frozen on macOS

The JVM needs `-XstartOnFirstThread`; `:desktop:run` adds it. A custom run configuration has to add it too.

### Items and mobs show grey boxes

They need the game's renderer. They draw placeholders off-game by design.

### A scripted test hover does nothing

`glfwSetCursorPos` doesn't reach UniversalCraft. Call the registered cursor-position callback, as the reference harness does.
