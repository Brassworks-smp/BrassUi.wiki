# Changelog

Changes since the 2.3.0 release, newest first. Every version from 2.4.1 on is published for both Minecraft 1.21.1 and 26.1 (`<version>-mc1.21.1`, `<version>-mc26.1`).

## 2.17.1

- One selected-row look everywhere: `BrassPaint.selection` (a selected fill, a stepped accent wash fading right, a 2-pixel bar lit on its inner edge, and a pixel notch). List rows, the sidebar, nav rail rows, virtual lists (tables, tree views, the command palette), compact quest rows, the inspector tree and the gallery all use it.
- Milestone quest cards use the same selection language in gold. The looping title shine is gone.
- Quest tree status badges are drawn in the tag style.
- Rows on the journal's Overview are marked as soon as they are clicked.

## 2.17.0

- Quests: `BrassQuest`, `BrassQuestCard` (full, compact and tracker styles), `BrassQuestTree` and `BrassQuestJournal`. See [[Quests]].
- `BrassSidebar`: grouped rows with live counts, progress hairlines, hidden rows that `reveal()`, folding to icons, and a pinned footer.
- `BrassMasterDetail`: list and detail side by side, or a phone-style push when narrow.
- `BrassWire` moved out of the node editor so anything that links things uses the same wire.
- Layout audit: new `unclickable` rule, which clicks each widget at its visible centre and reports it when something else takes the click.

## 2.16.0

- `BrassMotion`: one glide for page switches and nav-stack levels.
- A selection set from code lands without easing.
- Icons on buttons and nav rail rows (`pages.page(title, icon) { }`).

## 2.15.0

- Pages slide only when the player switches them, never on a state change. The glide is a slower spring and moves on whole pixels.

## 2.14.0

- `BrassPages(slide = ...)`: sideways for tabs, up and down for a nav rail.

## 2.13.0

- `BrassListRow.badge(component)`: a badge before the title, such as a rank tag before a name.

## 2.12.0

- `BrassImage`: remote images are kept on disk between launches and revalidated with ETag/Last-Modified. One texture is shared per image. The cache folder is `-Dbrassui.imageCache`, the game folder's `cache/brassui/images` in game.

## 2.11.0

- `navRail(pinnedTop = n)`: headline rows drawn as keycaps above a separator.

## 2.10.0

- `navRail(pinnedBottom = n)`: rows pinned to the bottom of the rail.
- `BrassScrollArea(reserveBar = false)`: the scrollbar draws over the content instead of reserving a column.

## 2.9.1

- Closing a screen that was opened over another goes back to it (`goBack`, `BrassPlatform.showScreen`).

## 2.9.0

- Escape closes a screen straight back to the game, without opening the pause menu (`escapeClosesToGame`).
- `over(screen)` draws the screen below through a see-through backdrop.
- `BrassTabSwitch.tooltip(i, title, body)` and a `detail` line on `BrassListRow.action` tooltips.

## 2.8.1

- Nav stack slides are eased and time-based.

## 2.8.0

- `BrassNavStack`: drill-down levels that slide and are kept for going back.
- `BrassScrollMemory`: save and restore scroll offsets across a rebuild.
- Gallery Navigation section.

## 2.7.0

- `BrassAutocomplete` with icons and detail lines, and `BrassTextInput.onInputKey`.
- List rows show a hover background whether or not they are clickable.

## 2.6.0

- `BrassPlayerHead` fetches skins from PlayerDB, Ely.by and Mojang when the game can't draw them, so heads work on desktop.

## 2.5.0

- `BrassPages`, `BrassListRow`, `BrassStat` and `BrassSectionHeader`.
- The layout audit (`Ctrl+Shift+L`) and the reference screens with their harness.
- 201 new icons, 220 in total.

## 2.4.1

- The mod is built for several Minecraft versions with Stonecutter: 1.21.1 and 26.1.
- Fixed bson in dev runs.

## 2.4.0

- The bundled BSON library is relocated to `net.swzo.brass.vendor.bson`. Two mods that both bundled `org.mongodb:bson` (brassui and Cobblemon) crashed NeoForge's module layer at startup. The wire and node-graph formats are unchanged.
- The React docs site is gone; the docs live on this wiki.
