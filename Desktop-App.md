# The desktop app

`:desktop` runs brassui in a plain GLFW window on UniversalCraft, with no Minecraft. It's the fastest way to build and check a screen: start-up takes seconds, and the gallery, examples, reference screens and networking all work. Every image on this wiki was captured with it.

```sh
./gradlew :desktop:run
```

On macOS the run task already passes `-XstartOnFirstThread`, which GLFW needs there.

## What to open

| Command | Opens |
|---|---|
| `./gradlew :desktop:run` | the widget gallery |
| `-Dui.section=Navigation` | the gallery at a section (Buttons, Inputs, More inputs, Toggles, Feedback, Chat, Layout, Navigation, Sections, Data, Appearance, Markdown, Table, Quests, Demos, Networking) |
| `-Dui.demo=sidebar` | the demo browser on one widget |
| `-Dui.screen=hub` | one example or reference screen, to use by hand |

Example and reference screen ids: `hub`, `mod-settings`, `market` (examples) and `dashboard`, `settings`, `registry`, `guild`, `quests` (references).

## Window and scale

| Property | Default | Meaning |
|---|---|---|
| `ui.width`, `ui.height` | 1280, 800 | the window size in screen points |
| `ui.scaleFactor` | 2 | GUI scale on top of the display's own scale; 1 gives a larger working area |

On a Retina display the default makes one GUI pixel four framebuffer pixels; `-Dui.scaleFactor=1` makes it two.

## Networking on the desktop

Action sets on the classpath are found and run in process, with a pretend player:

```sh
./gradlew :desktop:run -Dbrassui.net.user=Steve -Dbrassui.net.op=4
```

`brassui.net.user` is the player id handlers see, `brassui.net.op` the op level. Change the op level to see buttons disable themselves with their reasons. See [[Networking-Transports]].

## Captures and checks

| Command | Does |
|---|---|
| `-Dui.shot=button` | write one widget's PNG and quit |
| `-Dui.wiki=all` or `-Dui.wiki=toggle,modal` | every widget's PNG plus scripted GIFs |
| `-Dui.reference=all`, `examples`, or an id | drive the screens through their steps, screenshot and audit each step; exit code 1 on an audit error |
| `-Dui.record=true` | with `ui.reference`, film the walkthrough as a GIF |
| `-Dui.recordFull=true` | record the whole window (so toasts in the corner are included) instead of cropping to the screen's window |
| `-Dui.section=Chat -Dui.audit=/tmp/chat.png` | screenshot and audit one gallery section |
| `-Dui.referenceDir=...` | where step PNGs and `audit.txt` go |
| `-Dbrassui.shots.dir=...` | where PNGs and GIFs go |

[[Dev-Tools]] explains each one.

`:desktop:run` only forwards `-Dui.*` and `-Dbrassui.*` properties to the app.

## Other properties

| Property | Meaning |
|---|---|
| `brassui.imageCache` | the folder remote images are cached in |
| `brassui.shots.dir` | the capture output folder |

## Shipping it

`./gradlew :desktop:shadowJar` builds one runnable jar. `desktop/launcher/` wraps it in a native executable built on `launcher/` (`jvm-bootstrap`, a small Rust crate): on launch it looks for a Java runtime that can run the jar, downloads one from Adoptium into a per-user cache only if none fits, then runs the jar and exits with its exit code.

## What doesn't work off-game

Items, mobs, blocks, effects and `BrassCanvas` draw placeholders, because they need the game's renderer. Player heads still work through the web skin services. Everything else is the same code as in game.
