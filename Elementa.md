# Using Elementa

brassui is a look and a widget set on top of [Elementa](https://github.com/EssentialGG/Elementa). Most of your time goes into writing constraints, so it helps to know how Elementa works. Everything below is plain Elementa; brassui widgets slot into the same tree.

## Components

`UIComponent` is the base of the tree. `UIContainer` is an invisible grouping box, `UIBlock` a solid rectangle, `ScrollComponent` a scroll view. You build a UI by constructing components and attaching each to its parent with `childOf`. Children draw in the order they were added.

```kotlin
BrassButton("Go", BrassAccent.BRASS) { start() }.constrain {
    x = 0.pixels(alignOpposite = true)
    width = 40.pixels(); height = 18.pixels()
} childOf row
```

In brassui code, use the brass equivalents (`BrassLabel`, `BrassPanel`, `BrassScrollArea`) rather than `UIText`, `UIBlock` and a bare `ScrollComponent`, so theming, the bleed and the inspector work.

## Constraints

Inside `constrain { }` you set `x`, `y`, `width` and `height` to constraints: `12.pixels()`, `100.percent()`, `CenterConstraint()`, `SiblingConstraint(6f)`. They combine with `+` and `-`. When nothing ready-made fits, `basicWidthConstraint { c -> ... }` hands you the component and you return a number.

```kotlin
panel.constrain {
    width = 100.percent() - 24.pixels()
    height = basicHeightConstraint { c -> (c.parent.getHeight() - footer.getHeight() - 8f).coerceAtLeast(0f) }
}
```

Constraints are solved again every frame, so a resize just reflows. brassui adds a few ready-made ones in `BrassLayout`: `fillAbove(footer, gap)`, `contentHeight()`, `below(sibling, gap)` and `fillWidthMinus(reserve)`.

### Cycles

Most layout bugs in Elementa are constraint cycles, and they show up as a `StackOverflowError` deep in `getHeight`:

- A child at `100.percent()` of a parent whose size is measured from its children.
- A content-sized box placed with `alignOpposite`: its x depends on its width, and its width depends on where its children are.
- An unqualified `getWidth()` inside `constrain { }`, which resolves to the component's own width. Write `this@MyWidget.getWidth()` or `c.parent.getWidth()`.

## Drawing

Override `draw()` and paint between `beforeDraw` and `super.draw`, using `getLeft()` and `getTop()`. Only call `beforeDraw()` yourself when you extend `UIComponent` directly. `UIContainer.draw` already calls it, and calling it twice makes Elementa throw on the next frame.

brassui widgets rarely override `draw`. `BrassWidget` handles the keycap, hover, press and entrance and gives subclasses a single `drawContent` with the pixel box. See [[Architecture]].

Clipping uses `ScissorEffect`, which works in framebuffer pixels. That is why brassui widgets reserve a bleed and why you scroll with `BrassScrollArea`.

## Events

Attach input with `onMouseClick`, `onMouseEnter`, `onMouseScroll` and similar. The topmost component under the cursor gets a click and the event stops there, even if that component is an empty container. A full-size wrapper added after its siblings makes everything under it unclickable; size wrappers to the region they actually cover.

Elementa locks the window's children while it dispatches a mouse event. Adding or removing a window child from a click handler throws "Cannot modify children while iterating over them". brassui's `BrassModal.show`, `BrassPopup.show` and `BrassContextMenu.show` defer the attach to the next frame for you; for your own floating chrome use `Window.enqueueRenderOperation { }`.

`onMouseClick` on a `BrassButton` adds a second listener; the button's own action is its constructor's `onClick`.

For anything that animates or polls, `addUpdateFunc` runs once per frame.

```kotlin
bar.addUpdateFunc { _, _ -> bar.progress = (bar.progress + 0.004f) % 1f }
```

Elementa has no key-up event. `BrassScreen` routes keys: Tab moves focus, Enter and Space activate, Escape closes the topmost layer and then the screen, and the toolkit shortcuts are listed on [[Dev-Tools]].

## Hiding things

Elementa's `hide()` and `unhide()` move children around and throw if that happens mid-draw, and removing a subtree makes `BrassLifecycle` dispose its bindings. To switch something off, use `BrassPages` (inactive pages are inert but attached). For a floating overlay that comes and goes, keep it attached at zero size and draw nothing while it's closed.

## A screen ties it together

`BrassScreen` is an Elementa `WindowScreen` with the backdrop, theme, cursor, key routing and entrance cascade wired up. `BrassAppScreen` adds the window. Open them like any Minecraft screen:

```kotlin
Minecraft.getInstance().setScreen(TeamScreen())
```

## Where it runs

In game, brassui is a NeoForge mod with Elementa and UniversalCraft inside its jar; `/brassui` opens the gallery. Off game, the same widgets run on standalone UniversalCraft in a real GLFW window with no game under it. The two differ only where the game is needed, and each of those places is a seam the host binds.

To ship the desktop build as a double-clickable app, `jvm-bootstrap` (a small Rust launcher in `launcher/`) embeds the jar in a native executable. On launch it looks for a JRE that can run it, downloads one from Adoptium into a per-user cache only if needed, runs the jar and exits with its exit code.
