# Settings API

The appearance card. Generated from the brassui 2.17.1 sources: every public class, constructor, property and function, with its doc comment. Guides that explain how to use these are linked from [[API-Reference]].

Packages: `net.swzo.brass.ui.kit.settings`

Contents: [BrassThemeCard](#brassthemecard)

## BrassThemeCard

```kotlin
class BrassThemeCard(popoverRoot: (() -> UIComponent?)? = null) : UIContainer()
```

The **appearance card**: a theme picker and an accent picker, wired straight to `BrassThemes`.
A port of the BrassWorks launcher's Appearance settings card - a labelled dropdown listing the
registered themes, then a row of accent swatches with a check on the active one, ending in a custom
chip that opens a colour picker in a floating panel rather than inline. The picker is a popover for
the same reason it is in the launcher: a full HSV square is far taller than the row it belongs to,
and inlining it pushes every setting below it down the card.
**Wiring**
The card holds no state of its own. It reads `BrassThemes` to draw itself and writes to it on every
interaction, so it stays correct if something else changes the theme - a config load at startup, or
a second copy of this card on another screen. Persistence is not its business either: hook
`BrassThemes.onChange` from the mod's config code to write the change to disk.
```
BrassThemeCard() childOf settingsColumn
```
