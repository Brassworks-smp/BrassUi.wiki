# brassui

A Minecraft UI toolkit for NeoForge. Two halves:

- **The widget kit.** Elementa widgets with the Brassworks launcher look: raised keycaps on near-black ink, one brass accent, cards that never clip their own border, theming by role.
- **The networking module.** UI actions that run server side with zero boilerplate. Declare an action beside its screen, it gets discovered, authorized, rate limited, validated, and pushes state back.

One codebase runs in two hosts unchanged: in game as a self-contained NeoForge mod, and on desktop as a standalone JVM app built on UniversalCraft (real GLFW window, no Minecraft).

## Pages

- [[Getting-Started]] - add the dependency, put a screen up
- [[Architecture]] - the widget tree, the keycap render, the theme seam
- [[Elementa]] - the constraint-based UI library you actually drive
- [[Design-Guide]] - the house style
- [[Layout-Guide]] - arranging a screen
- [[Dev-Tools]] - the inspector and capture tools
- [[Networking]] - server-side actions with no packets
- [[Node-Editor]] - the canvas node editor

## Repo

Source: [Brassworks-smp/BrassUi](https://github.com/Brassworks-smp/BrassUi)

## Also in the repo

- `core/` - the toolkit and networking, game-free in spirit
- `demo/` - the widget gallery, hosted by both the mod and the desktop app
- `mod/` - the NeoForge mod, publishes as `brassui`
- `desktop/` - the standalone JVM app
- `launcher/` - a Rust JRE bootstrap launcher
