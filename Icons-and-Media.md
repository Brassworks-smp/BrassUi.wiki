# Icons and media

Icons, images from the web or disk, player heads, and content drawn by the game. Members are on [[API-Media]].

## Icons

![icon sheet](images/icons.png)

`BrassIcons` has 220 icons, each an 8 by 8 white mask tinted when drawn, so one icon works in every theme and colour. Run `./gradlew :desktop:run -Dui.demo=icons` to see the sheet live and hover an icon for its name.

Most widgets take an icon directly (`BrassListRow(icon = ...)`, `BrassSquareButton(icon)`, `pages.page(title, icon)`, `BrassSidebar.item(..., icon)`). To draw one yourself:

```kotlin
BrassIcons.draw(m, BrassIcons.GEAR, x, y, 8f, Colors.UI_TEXT)
```

Draw at 8 pixels or a whole multiple (16, 24) to keep the pixels square.

Pick icons by meaning and use them the same way everywhere: edit is `PENCIL`, delete is `TRASH`, remove from a list or dismiss is `CLOSE`, settings is `GEAR`, reload is `REFRESH`, more actions is `MORE`.

### Every icon

- Window / basic: `NONE CLOSE MINIMIZE MAXIMIZE RESTORE CHECK PLUS MINUS SEARCH GEAR FOLDER HEART PLAY INFO WARN DOTS CHEVRON_LEFT CHEVRON_RIGHT CHEVRON_UP CHEVRON_DOWN`
- Editing / actions: `PENCIL TRASH COPY PASTE CUT SAVE UNDO REDO REFRESH DOWNLOAD UPLOAD IMPORT EXPORT LINK UNLINK SHARE SEND FILTER SORT SORT_ASC SORT_DESC DRAG MENU MORE MORE_VERTICAL EXPAND SHRINK EXTERNAL PIN LOCK UNLOCK KEY EYE EYE_OFF STOP PAUSE POWER`
- Arrows / navigation: `ARROW_LEFT ARROW_RIGHT ARROW_UP ARROW_DOWN HOME BACK FIRST LAST`
- Status: `STAR STAR_OUTLINE BELL BELL_OFF CLOCK CALENDAR QUESTION ERROR SUCCESS FLAG BOLT LOADING DOT`
- People / messages: `USER USERS CHAT MAIL CROWN`
- Files / data: `FILE FILE_TEXT IMAGE LIST GRID TABLE CHART CODE TERMINAL DATABASE LAYERS BOOKMARK TAG`
- World / game: `GLOBE MARKER COMPASS SERVER WIFI CUBE CHEST SWORD PICKAXE SHIELD POTION COIN GEM TROPHY GIFT CART FIRE LEAF DROP SUN MOON CLOUD SKULL`
- Media / tools: `MUSIC SOUND MUTE CAMERA WRENCH HAMMER BRUSH PALETTE PUZZLE PLUG ROBOT`
- UI controls: `PLUS_CIRCLE MINUS_CIRCLE CLOSE_CIRCLE CHECKBOX RADIO TOGGLE SLIDERS ZOOM_IN ZOOM_OUT FULLSCREEN WINDOW SIDEBAR CROP ROTATE FLIP ALIGN_LEFT ALIGN_CENTER ALIGN_RIGHT TEXT HASH AT PERCENT PAPERCLIP INBOX ARCHIVE FOLDER_OPEN FOLDER_PLUS FILE_PLUS HISTORY HOURGLASS HAND POINTER THUMBS_UP THUMBS_DOWN SMILE FROWN LIGHTBULB SPARKLE INFINITY`
- Devices: `PHONE MONITOR KEYBOARD MOUSE GAMEPAD HEADPHONES MIC VIDEO BATTERY CHIP BUG SIGNAL`
- Nature / places: `TREE MOUNTAIN WAVE SNOWFLAKE RAIN THERMOMETER FLOWER MUSHROOM PORTAL ANCHOR ROCKET TARGET DICE BOOK SCROLL`
- Minecraft items: `AXE SHOVEL BOW ARROW APPLE BREAD MEAT FISH EGG BONE FEATHER INGOT TORCH LANTERN BED DOOR TNT CREEPER XP ENCHANT HEART_HALF HUNGER ARMOR COMPASS_ROSE BEACON`

`BrassIcons.spriteNames()` lists them at runtime.

### Adding an icon

Paint an 8 by 8 white mask (1-pixel margin, 2-pixel strokes) into a free cell of `assets/brassui/textures/gui/icons.png`, add its rectangle to `icons.json` and a constant to `BrassIcons`. `BrassIconsAtlasTest` checks that every constant has a sprite and that sprites don't overlap. Draw new icons yourself; don't copy other icon sets.

## Images: BrassImage

```kotlin
BrassImage("https://example.net/banner.png", shimmer = true)
BrassImage("file:///home/me/screenshot.png")
BrassImage(":assets/mymod/textures/gui/logo.png")
```

| Source | Example |
|---|---|
| web | `https://...` (plain `http` is refused) |
| local file | `file://...` or a plain path |
| classpath resource | `:` followed by the resource path |

While loading it shows a shimmering placeholder (`shimmer`), and a failure card if the image can't be loaded. `card = true` draws a card behind it. Change `url` to load another image; `ready` tells you when it has arrived.

`BrassImageLoader` does the work for every image:

- each source is fetched once and shared, so the same icon in 50 rows costs one download;
- decoded images and their textures are cached in memory (up to `MAX_ENTRIES` 256);
- images over `MAX_BYTES` (4 MB) are refused;
- web images are saved on disk between launches (2.12) and revalidated in the background with ETag/Last-Modified, so a second launch shows them at once; the folder is `cache/brassui/images` in the game folder, set with `-Dbrassui.imageCache` or `BrassImageLoader.diskDir` (null turns it off), trimmed to 64 MB;
- a failed load is retried after a while instead of failing forever;
- `BrassImageLoader.clear()` empties the memory cache.

## Player heads

```kotlin
BrassPlayerHead("Notch", size = 16f)
BrassPlayerHead(uuid.toString(), size = 24f, source = BrassPlayerHead.Source.REMOTE)
```

| `Source` | Where the face comes from |
|---|---|
| `GAME` (default) | the game's skin cache; falls back to the web chain when the game can't draw it (desktop, a player the client hasn't seen) |
| `REMOTE` | always the web chain |
| `BRASSWORKS` | the Brassworks avatar service |

The web chain is `BrassSkins`: PlayerDB first, then Ely.by, then Mojang. It accepts a name or a UUID, caches each answer (a failure for 60 seconds), and composites the hat layer over the face like the game does. `BrassSkins.providers` changes the order, `BrassSkins.userAgent` sets the User-Agent sent to those services, and `BrassSkins.load(player)` / `face(player)` give you the skin URL or the 8 by 8 face for your own use.

## Game content

These draw through the platform seam, so they show the real thing in game and a placeholder on the desktop:

| Widget | Shows |
|---|---|
| `BrassItem(itemId, count, tooltip, onClick)` | an item in a slot, with its count and tooltip |
| `BrassEntity(entityId, followCursor, spin)` | a mob, optionally looking at the cursor or spinning |
| `BrassBlockPreview(blockId, followCursor, spin)` | a 3D block |
| `BrassEffectIcon(effectId, amplifier)` | a status effect icon |

```kotlin
BrassItem("minecraft:diamond_sword")
BrassEntity("minecraft:creeper", followCursor = true)
BrassBlockPreview("minecraft:crafting_table", spin = 20f)
```

Ids are strings, so this code is the same on both hosts.

## Drawing with the game: BrassCanvas

```kotlin
BrassCanvas(chrome = BrassChrome.KEYCAP, inset = 2f).draws { handle, width, height ->
    val graphics = handle as GuiGraphics
    graphics.drawString(Minecraft.getInstance().font, "Hello", 4, 4, -1)
}
```

`BrassCanvas` gives you the game's own renderer inside a widget box, clipped to the box (`clip`) and with depth cleared (`depth`). The `handle` is whatever the platform passes (a `GuiGraphics` on NeoForge). Off-game the canvas shows a placeholder.
