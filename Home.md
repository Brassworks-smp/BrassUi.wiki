# brassui

A Minecraft UI toolkit for NeoForge, currently at 2.17.1 for Minecraft 1.21.1 and 26.1.

![server hub example](images/example-hub.gif)

It has two parts. The widget kit is a set of Elementa widgets in the Brassworks launcher style: raised keycaps on near-black ink, one accent colour, cards that never clip their own border, and colours that come from a theme. The networking module lets a button run an action on the server without writing packets: you declare the action next to the screen, and brassui discovers it, checks permissions and rate limits, validates the input and pushes state back to the client.

The same code runs in game as a NeoForge mod and on the desktop as a plain JVM app on UniversalCraft, with a real GLFW window and no Minecraft. Every recording on this wiki was made on the desktop host.

## Pages

Start here:

- [[Getting-Started]]: add the dependency and put a screen up
- [[Examples]]: two complete screens, recorded, with their code
- [[Widgets]]: every widget, with a render or a recording

Building screens:

- [[Navigation-and-Motion]]: pages, tabs, the nav rail, the sidebar, drill-down, list and detail, and the shared motion
- [[Layout-Guide]]: arranging a screen
- [[Design-Guide]]: the house style and the rules that keep screens consistent
- [[Theming]]: themes, colour roles and the appearance card
- [[Quests]]: quest cards, the quest tree and the quest book
- [[Node-Editor]]: the canvas node editor

Under the hood:

- [[Architecture]]: the widget base, the keycap render, the platform seams
- [[Elementa]]: the constraint library brassui sits on
- [[Networking]]: server-side actions and pushed state
- [[Dev-Tools]]: the inspector, the layout audit, the capture tools and the reference harness
- [[Changelog]]: what changed in each version since 2.3

## Source

[Brassworks-smp/BrassUi](https://github.com/Brassworks-smp/BrassUi)

| Folder | What's in it |
|---|---|
| `core/` | the toolkit and the networking module; no Minecraft imports |
| `bson/` | MongoDB's BSON library, relocated to `net.swzo.brass.vendor.bson` so it can't clash with another mod's copy |
| `demo/` | the widget gallery, the reference screens and the examples, shared by both hosts |
| `mod/` | the NeoForge mod, built for 1.21.1 and 26.1 with Stonecutter; publishes as `brassui` |
| `desktop/` | the standalone desktop app |
| `launcher/` | a small Rust launcher that finds or downloads a JRE and runs an embedded jar |
