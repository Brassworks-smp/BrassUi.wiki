# Using Elementa

brassui is a look and a widget set on top of [Elementa](https://github.com/EssentialGG/Elementa). You will spend most of your time writing constraints, so it is worth knowing the five moving parts. Everything below is plain Elementa; brassui widgets just slot into the same tree.

## Everything is a component

`UIComponent` is the base of the tree. `UIContainer` is an invisible grouping box, `UIBlock` a solid rectangle, `ScrollComponent` scrolls. Assemble a UI by constructing components and attaching each to a parent with `childOf`. Draw order is insertion order.

```kotlin
BrassButton("Go", BrassAccent.BRASS) { start() }.constrain {
    x = 0.pixels(true)   // pin to the right edge
} childOf row
```

## Constraints, not coordinates

Inside `constrain { }` you assign `x`, `y`, `width`, `height` to *constraints*: `12.pixels()`, `100.percent()`, `CenterConstraint()`, `SiblingConstraint(6f)`. They compose with arithmetic. When nothing canned covers it, `basicWidthConstraint { c -> ... }` hands you the component and you return any float.

```kotlin
panel.constrain {
    width = 100.percent() - 24.pixels()
    height = basicHeightConstraint { c -> c.children.sumOf { it.getHeight().toDouble() }.toFloat() }
}
```

A constraint is re-solved every frame, so a resize just re-flows.

## Drawing

Override `draw()`, call `beforeDraw` first and `super.draw` last (it draws your children), and paint in between using `getLeft()`/`getTop()`. brassui widgets rarely touch `draw` directly: `BrassWidget` handles the keycap, hover, press, and entrance, and hands subclasses a single `drawContent` with the pixel box and animated colours.

Clipping is `ScissorEffect`, computed in framebuffer pixels. That is why brassui widgets reserve a bleed and why you scroll with `BrassScrollArea` rather than a bare container.

## Events and the update loop

Attach input with `onMouseClick`, `onMouseEnter`, `onMouseScroll`, and friends. The topmost component under the cursor gets the event first. For anything that animates or polls, register `addUpdateFunc`; it fires once per frame.

```kotlin
bar.addUpdateFunc { _, _ -> bar.progress = (bar.progress + 0.004f) % 1f }
```

Keyboard is routed by `BrassScreen`: Tab moves focus, Enter/Space activate, Escape peels layers, and it owns the toolkit shortcuts ([[Dev-Tools]]).

## A screen ties it together

`BrassScreen` is an Elementa `WindowScreen` with the backdrop, theme, cursor, and entrance cascade wired. Parent content to `background` and open it like any Minecraft screen.

```kotlin
Minecraft.getInstance().setScreen(TeamScreen())
```

## Where it runs

In game, a self-contained NeoForge mod (Elementa and UniversalCraft jar-in-jar), gallery at `/brassui`. Off game, the same widgets run on standalone UniversalCraft: a real GLFW window with no game under it. The two only differ where the game is genuinely needed, and each of those is a seam a host binds (`BrassPlatform`, `BrassDemoCapture`). Off game the widget falls back to a placeholder rather than crashing.

To ship the desktop build as a double-clickable app, `jvm-bootstrap` (a small Rust launcher in `launcher/`) bakes the jar into a native executable. On launch it finds a JRE that can actually run the bytecode, downloads one from Adoptium into a per-user cache only if it must, then runs the jar and matches its exit code.
