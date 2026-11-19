# Dev tools

Every `BrassScreen` comes with an inspector, a layout audit and a screenshot tool. They work the same in game and on desktop with no special build. The desktop app adds a scripted harness and capture modes.

## Keyboard shortcuts

| Keys | Tool |
|---|---|
| `Ctrl+Shift+D` | the inspector |
| `Ctrl+Shift+L` | run the layout audit and toast a summary |
| `Ctrl+Shift+S` | capture the screen as a transparent PNG |

## The inspector

`Ctrl+Shift+D` docks a panel on the right edge with a performance readout (fps, frame time, painted widgets, quads, components and glyph runs), the whole UI tree tagged by kind, and details for the selected element. Hovering draws a box model: content in blue, padding in green, margin in orange. Outlines draws the box grid on every widget; Pick selects the next element you click and reveals it in the tree.

## The layout audit

`Ctrl+Shift+L` on any screen, or `BrassLayoutAudit.run(screen.window)` in code, checks the live tree:

| Rule | Severity | Catches |
|---|---|---|
| `escapes-clip` | error | rows or keys sticking out of a scroll view sideways; content under a frame edge or off screen, bleed included |
| `escapes-card` | error | a widget leaving its `BrassPanel` |
| `overlap` | error | two visible widgets in one layer covering each other |
| `no-inset` | error | a widget less than 4 pixels from the window's side or bottom |
| `nested-scroll` | error | a scroll view inside a scroll view |
| `nested-editor` | warning | a text area or chat inside a scroll view |
| `unclickable` | error | a clickable widget whose real click, at its visible centre, lands on something else |

Inert pages and rolled-up windows are skipped. When a rule has a real exception, excuse it in code with a reason:

```kotlin
BrassLayoutAudit.allow(logPreview, "nested-scroll", "fixed-height log preview")
```

The audit can't judge colour, contrast or alignment. Look at the screenshots for that.

## The reference harness

```sh
./gradlew :desktop:run -Dui.reference=all
./gradlew :desktop:run -Dui.reference=examples
./gradlew :desktop:run -Dui.reference=guild -Dui.referenceDir=/tmp/shots
```

For each reference screen it shows the screen, runs its scripted steps (tab switches, hovers, real clicks, dialogs, an empty search, a narrow window), writes `<screen>-<n>-<step>.png` and an `audit.txt`, and exits with 1 if any step has an audit error.

`-Dui.record=true` films the run as well. The pointer glides to each click, each step holds long enough to watch, the stills are cropped to the window, and each screen is written as `<id>.gif`. Set `-Dbrassui.shots.dir` to choose where the GIFs go. The recordings on [[Examples]] were made this way:

```sh
./gradlew :desktop:run -Dui.scaleFactor=1 -Dui.width=560 -Dui.height=380 -Dui.recordFull=true \
    -Dui.reference=examples -Dui.record=true -Dui.referenceDir=out -Dbrassui.shots.dir=out
```

By default the recording is cropped to the screen's window. `-Dui.recordFull=true` records the whole window instead, so toasts in the corner are included; pair it with a small `ui.width` and `ui.height` so the screen fills most of the frame. Optimise the GIFs afterwards with `magick in.gif -layers Optimize out.gif`, which makes them about three times smaller.

To add a screen, extend `BrassReferenceScreen`, give it a `scenario()` and register it in `BrassReferences`. Steps use a driver that can `hover(component)`, `click(component, fx, fy)` and `clickAt(x, y)`:

```kotlin
override fun scenario() = listOf(
    ReferenceStep("players", frames = 40) { d -> d.click(playersRow) },
    ReferenceStep("kick", frames = 40) { d -> d.click(kickButton) },
    ReferenceStep("narrow") { squeeze(320f, 240f) },
)
```

`-Dui.screen=<id>` opens one reference or example screen to use by hand, with no script.

## Regenerating the API pages

```sh
scripts/wiki/regen-api.sh /path/to/BrassUi.wiki
```

Reads every Kotlin source in `core` and the NeoForge host and rewrites the `API-*.md` pages and the A to Z index. `scripts/wiki/examples_page.py` rebuilds the Examples page from the example sources.

## Widget captures

```sh
./gradlew :desktop:run -Dui.demo=slider                 # open the demo browser on a widget
./gradlew :desktop:run -Dui.shot=slider                 # one PNG, then quit
./gradlew :desktop:run -Dui.wiki=all -Dbrassui.shots.dir=images
./gradlew :desktop:run -Dui.wiki=toggle,modal,nav-stack -Dbrassui.shots.dir=images
```

`-Dui.wiki` is what made the [[Widgets]] page. It mounts each widget's demo on its own, writes a still PNG, and for widgets with a script it plays the interaction (clicks, drags, typing) and writes a GIF with a drawn pointer. It also covers the overlays that have no standalone demo: modal, context menu, toast, tooltip, command palette, nav stack and sliding pages.

In the demo browser itself (the gallery's Demos section, or `/brassui demo <name>` in game), `Ctrl+S` takes a screenshot of the widget's exact rectangle and `Ctrl+R` starts and stops a recording. A recording where nothing moved is saved as a PNG.

## Showcase capture

`Ctrl+Shift+S` on any screen writes a transparent PNG of just the brassui pixels. The game leaves no usable alpha channel, so brassui repaints the UI over black and over white in one frame and recovers the real alpha from the difference.

## Other desktop switches

```sh
./gradlew :desktop:run -Dui.section=Navigation                   # open a gallery section
./gradlew :desktop:run -Dui.section=Chat -Dui.audit=/tmp/chat.png  # screenshot and audit a section
./gradlew :desktop:run -Dui.scaleFactor=1                         # GUI scale multiplier
./gradlew :desktop:run -Dui.width=1600 -Dui.height=900           # window size
./gradlew :desktop:run -Dbrassui.net.user=Steve -Dbrassui.net.op=4  # pretend network identity
```

`:desktop:run` forwards only `-Dui.*` and `-Dbrassui.*` properties.
