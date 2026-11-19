# Theming

No widget stores a colour. Widgets read colour roles from `Colors`, and each role forwards to the live theme, so changing the theme retints the whole UI at once and every widget eases over to the new colours.

## Built-in themes

Nine themes ship with brassui, ported from the Brassworks launcher so a player's launcher and in-game UI can match: `dark` (the default), `grey`, `ocean`, `mocha`, `nord`, `rose`, `amethyst`, `crimson` and `forest`.

```kotlin
BrassThemes.apply("ocean")             // the theme's own accent
BrassThemes.apply("forest", "#F59E0B") // a custom accent on top
```

`BrassThemes.current`, `currentId`, `accent` and `accentHex` read the state back. An unknown id falls back to the default instead of throwing, so it is safe to load a stale config value. To save the player's choice, listen for changes:

```kotlin
BrassThemes.onChange { config.theme = BrassThemes.currentId; config.accent = BrassThemes.accentHex }
```

Your own theme is a `BrassTheme` (or a `BrassRampTheme` built from an ink ramp) registered with `BrassThemes.register(theme)`. `BrassForwardingTheme` wraps an existing theme when you only want to override a few roles.

## The appearance card

`BrassThemeCard` is a ready-made settings card: a theme dropdown and a row of accent swatches, wired to `BrassThemes`.

```kotlin
scroll.add(BrassThemeCard { background })
```

The lambda gives it a root for the dropdown menu.

## Colour roles

Use the role that describes what you are painting:

| Role | Use |
|---|---|
| `UI_BACKGROUND` | the screen backdrop |
| `UI_INNER_BG` | card fill |
| `UI_INNER_BG_SELECTED`, `ROW_HOVER` | selected and hovered row fills |
| `UI_INNER_BORDER` | hairlines, card inner borders, section rules |
| `UI_TEXT` | body text and control labels |
| `UI_TEXT_DARK` | captions, subtitles, meta text, disabled text |
| `UI_TEXT_HOVER` | titles and emphasised values |
| `UI_ACCENT`, `UI_ACCENT_BRIGHT` | the accent: selection bars, counts, selected text |
| `DANGER`, `WARN`, `GOOD`, `PATINA_400` | error, warning, success, information |
| `BRASS_300` … `BRASS_700`, `INK_950` … `INK_600` | the raw ramps, for custom painting |

There are more specific roles for keycaps, scrollbars, syntax highlighting and so on; `Colors` lists them all.

A role read once into a field won't follow a theme change. Read it where you paint, every frame:

```kotlin
override fun drawContent(m: UMatrixStack, x: Int, y: Int, w: Int, h: Int) {
    BrassFont.draw(m, this, label, x + 4f, y + 4f, Colors.UI_TEXT, true)
}
```

`Colors.withAlpha(c, a)` and `Colors.mix(a, b, t)` derive colours from roles.

## Accents on controls

A control's accent is a `BrassAccent`, which tints its keycap. `BrassThemes.accentFor(color)` makes one from any colour.

| Accent | Use |
|---|---|
| `DEFAULT` | neutral controls |
| `BRASS` | the primary action, or a selected key |
| `NICE` | success; the same colours as `BRASS` |
| `CALM` | informational |
| `DANGER` | destructive actions |

Use one `BRASS` key per view, at the right end of its row.
