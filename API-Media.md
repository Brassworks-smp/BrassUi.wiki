# Media API

Icons, images, player heads and game content. Generated from the brassui 2.17.1 sources: every public class, constructor, property and function, with its doc comment. Guides that explain how to use these are linked from [[API-Reference]].

Packages: `net.swzo.brass.ui.kit.media`

Contents: [BrassBlockPreview](#brassblockpreview) · [BrassCanvas](#brasscanvas) · [BrassEffectIcon](#brasseffecticon) · [BrassEntity](#brassentity) · [BrassIconSheet](#brassiconsheet) · [BrassIcons](#brassicons) · [BrassImage](#brassimage) · [BrassImageLoader](#brassimageloader) · [BrassItem](#brassitem) · [BrassPlatformVisual](#brassplatformvisual) · [BrassPlayerHead](#brassplayerhead) · [BrassSkeleton](#brassskeleton)

## BrassBlockPreview

```kotlin
class BrassBlockPreview(var blockId: String, var followCursor: Boolean = false, var spin: Float = 0f, tooltip: Boolean = true) : BrassPlatformVisual(BrassAccent.DEFAULT)
```

A block rendered as an actual 3D model, at the isometric three-quarter angle `BrassEntity` uses.
```kotlin
BrassBlockPreview("minecraft:blast_furnace", spin = 30f)
    .constrain { width = 48.pixels(); height = 48.pixels() }
```
**Why not just `BrassItem`**
`BrassItem("minecraft:oak_door")` draws the *item* sprite - a flat picture of a door, not a door.
Plenty of blocks have an item form that looks nothing like the block (doors, beds, cauldrons,
banners) and some have none at all. This renders the block state itself, which is what a block
picker or a world-editor palette actually needs to show.
The angle is fixed by default for the same reason `BrassEntity`'s is: a grid of previews that all
swing toward the cursor is distracting. `spin` gives a slow idle rotation instead, and
`followCursor` the interactive behaviour when there is only one of them.

- `var yaw: Float`
- `var pitch: Float`

## BrassCanvas

```kotlin
class BrassCanvas(chrome: BrassChrome = BrassChrome.KEYCAP, var inset: Float = 2f, var clip: Boolean = true, var depth: Boolean = true, accent: BrassAccent = BrassAccent.DEFAULT, var content: BrassNativeDraw? = null) : BrassPlatformVisual(accent)
```

An escape hatch onto the game's own renderer: a widget-shaped rectangle you can draw *anything*
into with `GuiGraphics`.
`BrassItem` and `BrassEntity` each wrap one specific vanilla draw call. This wraps the *plumbing*
they share and hands the brush to the caller, which is what an addon needs when it wants a recipe
grid, a block model, a map, a skin, a particle preview - anything the toolkit does not and should
not know about.
**What the plumbing is**
Drawing vanilla content inside an Elementa UI is not "call GuiGraphics and go". Four things have to
happen or the result lands in the wrong place, escapes its container, or eats the rest of the frame:
- Elementa's model matrix must be multiplied into the vanilla `PoseStack`, or the draw ignores the
  widget's position, the scroll offset and any window translation, and paints at the screen origin.
- The scissor has to be *intersected* with whatever clip is already in force - `GuiGraphics`' own
  scissor stack assumes it is the only thing touching `GL_SCISSOR_TEST` and will happily destroy
  the clip Elementa set for the surrounding scroll view.
- Fading has to darken rather than dissolve, because vanilla's solid/cutout render types configure
  blending themselves and throw our alpha away (see the platform's `applyFade`).
- Depth has to be cleared afterwards for 3D content, or later flat UI fails the depth test where it
  overlaps and simply vanishes.
All four are the platform's problem, and it already solves them for items and entities. This widget
just routes an arbitrary callback through the same path.
**Card, or no card**
The rectangle is a normal `BrassWidget`, so it obeys the usual constraints, hover, entrance and
accent machinery, and `chrome` decides whether it sits on one of the toolkit's raised keycap cards
or is invisible framing around free-floating content:
```kotlin
// on a card, clipped to the card's face
BrassCanvas { g, w, h -> renderMyThing(g, w, h) }
    .constrain { width = 64.pixels(); height = 64.pixels() }
// bare rectangle, no chrome at all
BrassCanvas(chrome = BrassChrome.NONE) { g, w, h -> renderMyThing(g, w, h) }
    .constrain { width = 100.percent(); height = 120.pixels() }
```
The callback's coordinate space is **local**: `(0, 0)` is the top-left of the drawing area and
(width, height) - the values handed to the callback - are its size, already reduced by `inset`
and by the card's own border when there is a card. Draw in that space and the same code works
whether it is framed or not, which is the point.
Content is clipped to that area by default (`clip`). Turning it off is for content that
deliberately overhangs, and means the caller is responsible for not painting over its neighbours.
With no platform bound - the standalone desktop build - the widget draws its placeholder instead of
silently leaving a hole, exactly like an item slot with an unknown id.

- `fun draws(content: BrassNativeDraw)`

## BrassEffectIcon

```kotlin
class BrassEffectIcon(var effectId: String, var amplifier: Int = 0, tooltip: Boolean = true) : BrassPlatformVisual(BrassAccent.DEFAULT)
```

A status effect: the game's own sprite, with a ring around it counting the remaining duration down.
```kotlin
BrassEffectIcon("minecraft:speed", amplifier = 1)
    .apply { setRemaining(seconds = 42f, of = 180f) }
```
The **sprite** comes from the platform; the **ring** does not. Vanilla has no such ring - it prints
a countdown in text - and this is toolkit chrome, so it is drawn here with the toolkit's colours
rather than pushed across the platform seam where it would have to be reimplemented per loader.
The ring is drawn as four straight runs around the border rather than an arc: at 18 pixels an arc
is aliased into something that reads as noise, while a border that empties anticlockwise is legible
at any size and costs four quads.

- `var remaining: Float`
- `var expiring: Boolean`
- `fun setRemaining(seconds: Float, of: Float)`

## BrassEntity

```kotlin
class BrassEntity(var entityId: String, var followCursor: Boolean = false, var spin: Float = 0f, tooltip: Boolean = true) : BrassPlatformVisual(BrassAccent.DEFAULT)
```

A framed entity preview - the inventory's player model, for any living entity.
```kotlin
BrassEntity("minecraft:allay", followCursor = true)
    .constrain { width = 60.pixels(); height = 80.pixels() }
```
Lighting comes from the platform, which delegates to the same vanilla path the inventory uses;
hand-lit entities come out flat and grey, so this is one case where reusing the game's own
renderer matters more than owning the code.
By default the model sits at a fixed **isometric three-quarter** angle - 45 degrees of yaw and
`atan(1/sqrt(2))` (~35.26 degrees) of pitch, the true isometric viewing angle. That reads as a
deliberate presentation, the way a model viewer or a shop listing shows an item.
Cursor tracking is opt-in (`followCursor`), because a preview that swings around whenever the
pointer passes nearby is distracting in a list of them. `spin` gives a slow idle rotation instead.

- `var yaw: Float`
- `var pitch: Float`

Called on `BrassEntity` itself:

- `const val INSET = 2`
- `const val ISO_YAW = 45f`
- `const val ISO_PITCH = 35.264f`

## BrassIconSheet

```kotlin
object BrassIconSheet : BrassDemoSource
```

## BrassIcons

```kotlin
object BrassIcons
```

The toolkit's icon set: a **sprite sheet** at `assets/brassui/textures/gui/icons.png` with an
accompanying `icons.json` naming each sprite's rectangle within it.
```json
{ "width": 96, "height": 36, "cell": 12,
  "sprites": { "close": { "x": 0, "y": 0, "w": 12, "h": 12 }, ... } }
```
Adding an icon means painting it into the sheet and adding one entry to the JSON - no code change,
and no per-icon file. Sprites are white masks on transparency, so every icon tints with its
widget's animated text colour.
**Loading**
The sheet is read through **this class's own** class loader, not Elementa's `UIImage.ofResource`:
Elementa resolves that path against `UIImage`'s class, and under NeoForge's module layers Elementa
is a GAMELIBRARY in a different module from the mod, so it cannot see `assets/brassui/...` and
silently falls back to a placeholder.
The sheet is decoded once, on first use. Each sprite is then cropped out lazily and cached, so an
icon that never appears costs nothing beyond its JSON entry. Sprites are sampled NEAREST and
snapped to whole pixels, keeping the pixel-art crisp at any GUI scale.

- `fun spriteNames(): Set<String>`
- `fun draw(m: UMatrixStack, icon: Icon, x: Float, y: Float, size: Float, color: Color)`<br>Draw `icon` in a `size`x`size` box at (`x`,`y`), tinted `color`. Coordinates snap to whole pixels so the sprite lands on the pixel grid instead of rendering half-blurred. A missing sprite draws nothing rather than a placeholder - a silent gap is easier to spot in the dev inspector than Elementa's fallback checkerboard, and never obscures neighbouring widgets.
- `val NONE = Icon("")`
- `val CLOSE = Icon("close")`
- `val MINIMIZE = Icon("minimize")`
- `val MAXIMIZE = Icon("maximize")`
- `val RESTORE = Icon("restore")`
- `val CHECK = Icon("check")`
- `val PLUS = Icon("plus")`
- `val MINUS = Icon("minus")`
- `val SEARCH = Icon("search")`
- `val GEAR = Icon("gear")`
- `val FOLDER = Icon("folder")`
- `val HEART = Icon("heart")`
- `val PLAY = Icon("play")`
- `val INFO = Icon("info")`
- `val WARN = Icon("warn")`
- `val DOTS = Icon("dots")`
- `val CHEVRON_LEFT = Icon("chevron_left")`
- `val CHEVRON_RIGHT = Icon("chevron_right")`
- `val CHEVRON_UP = Icon("chevron_up")`
- `val CHEVRON_DOWN = Icon("chevron_down")`
- `val PENCIL = Icon("pencil")`
- `val TRASH = Icon("trash")`
- `val COPY = Icon("copy")`
- `val PASTE = Icon("paste")`
- `val CUT = Icon("cut")`
- `val SAVE = Icon("save")`
- `val UNDO = Icon("undo")`
- `val REDO = Icon("redo")`
- `val REFRESH = Icon("refresh")`
- `val DOWNLOAD = Icon("download")`
- `val UPLOAD = Icon("upload")`
- `val IMPORT = Icon("import")`
- `val EXPORT = Icon("export")`
- `val LINK = Icon("link")`
- `val UNLINK = Icon("unlink")`
- `val SHARE = Icon("share")`
- `val SEND = Icon("send")`
- `val FILTER = Icon("filter")`
- `val SORT = Icon("sort")`
- `val SORT_ASC = Icon("sort_asc")`
- `val SORT_DESC = Icon("sort_desc")`
- `val DRAG = Icon("drag")`
- `val MENU = Icon("menu")`
- `val MORE = Icon("more")`
- `val MORE_VERTICAL = Icon("more_vertical")`
- `val EXPAND = Icon("expand")`
- `val SHRINK = Icon("shrink")`
- `val EXTERNAL = Icon("external")`
- `val PIN = Icon("pin")`
- `val LOCK = Icon("lock")`
- `val UNLOCK = Icon("unlock")`
- `val KEY = Icon("key")`
- `val EYE = Icon("eye")`
- `val EYE_OFF = Icon("eye_off")`
- `val STOP = Icon("stop")`
- `val PAUSE = Icon("pause")`
- `val POWER = Icon("power")`
- `val ARROW_LEFT = Icon("arrow_left")`
- `val ARROW_RIGHT = Icon("arrow_right")`
- `val ARROW_UP = Icon("arrow_up")`
- `val ARROW_DOWN = Icon("arrow_down")`
- `val HOME = Icon("home")`
- `val BACK = Icon("back")`
- `val FIRST = Icon("first")`
- `val LAST = Icon("last")`
- `val STAR = Icon("star")`
- `val STAR_OUTLINE = Icon("star_outline")`
- `val BELL = Icon("bell")`
- `val BELL_OFF = Icon("bell_off")`
- `val CLOCK = Icon("clock")`
- `val CALENDAR = Icon("calendar")`
- `val QUESTION = Icon("question")`
- `val ERROR = Icon("error")`
- `val SUCCESS = Icon("success")`
- `val FLAG = Icon("flag")`
- `val BOLT = Icon("bolt")`
- `val LOADING = Icon("loading")`
- `val DOT = Icon("dot")`
- `val USER = Icon("user")`
- `val USERS = Icon("users")`
- `val CHAT = Icon("chat")`
- `val MAIL = Icon("mail")`
- `val CROWN = Icon("crown")`
- `val FILE = Icon("file")`
- `val FILE_TEXT = Icon("file_text")`
- `val IMAGE = Icon("image")`
- `val LIST = Icon("list")`
- `val GRID = Icon("grid")`
- `val TABLE = Icon("table")`
- `val CHART = Icon("chart")`
- `val CODE = Icon("code")`
- `val TERMINAL = Icon("terminal")`
- `val DATABASE = Icon("database")`
- `val LAYERS = Icon("layers")`
- `val BOOKMARK = Icon("bookmark")`
- `val TAG = Icon("tag")`
- `val GLOBE = Icon("globe")`
- `val MARKER = Icon("marker")`
- `val COMPASS = Icon("compass")`
- `val SERVER = Icon("server")`
- `val WIFI = Icon("wifi")`
- `val CUBE = Icon("cube")`
- `val CHEST = Icon("chest")`
- `val SWORD = Icon("sword")`
- `val PICKAXE = Icon("pickaxe")`
- `val SHIELD = Icon("shield")`
- `val POTION = Icon("potion")`
- `val COIN = Icon("coin")`
- `val GEM = Icon("gem")`
- `val TROPHY = Icon("trophy")`
- `val GIFT = Icon("gift")`
- `val CART = Icon("cart")`
- `val FIRE = Icon("fire")`
- `val LEAF = Icon("leaf")`
- `val DROP = Icon("drop")`
- `val SUN = Icon("sun")`
- `val MOON = Icon("moon")`
- `val CLOUD = Icon("cloud")`
- `val SKULL = Icon("skull")`
- `val MUSIC = Icon("music")`
- `val SOUND = Icon("sound")`
- `val MUTE = Icon("mute")`
- `val CAMERA = Icon("camera")`
- `val WRENCH = Icon("wrench")`
- `val HAMMER = Icon("hammer")`
- `val BRUSH = Icon("brush")`
- `val PALETTE = Icon("palette")`
- `val PUZZLE = Icon("puzzle")`
- `val PLUG = Icon("plug")`
- `val ROBOT = Icon("robot")`
- `val PLUS_CIRCLE = Icon("plus_circle")`
- `val MINUS_CIRCLE = Icon("minus_circle")`
- `val CLOSE_CIRCLE = Icon("close_circle")`
- `val CHECKBOX = Icon("checkbox")`
- `val RADIO = Icon("radio")`
- `val TOGGLE = Icon("toggle")`
- `val SLIDERS = Icon("sliders")`
- `val ZOOM_IN = Icon("zoom_in")`
- `val ZOOM_OUT = Icon("zoom_out")`
- `val FULLSCREEN = Icon("fullscreen")`
- `val WINDOW = Icon("window")`
- `val SIDEBAR = Icon("sidebar")`
- `val CROP = Icon("crop")`
- `val ROTATE = Icon("rotate")`
- `val FLIP = Icon("flip")`
- `val ALIGN_LEFT = Icon("align_left")`
- `val ALIGN_CENTER = Icon("align_center")`
- `val ALIGN_RIGHT = Icon("align_right")`
- `val TEXT = Icon("text")`
- `val HASH = Icon("hash")`
- `val AT = Icon("at")`
- `val PERCENT = Icon("percent")`
- `val PAPERCLIP = Icon("paperclip")`
- `val INBOX = Icon("inbox")`
- `val ARCHIVE = Icon("archive")`
- `val FOLDER_OPEN = Icon("folder_open")`
- `val FOLDER_PLUS = Icon("folder_plus")`
- `val FILE_PLUS = Icon("file_plus")`
- `val HISTORY = Icon("history")`
- `val HOURGLASS = Icon("hourglass")`
- `val HAND = Icon("hand")`
- `val POINTER = Icon("pointer")`
- `val THUMBS_UP = Icon("thumbs_up")`
- `val THUMBS_DOWN = Icon("thumbs_down")`
- `val SMILE = Icon("smile")`
- `val FROWN = Icon("frown")`
- `val LIGHTBULB = Icon("lightbulb")`
- `val SPARKLE = Icon("sparkle")`
- `val INFINITY = Icon("infinity")`
- `val PHONE = Icon("phone")`
- `val MONITOR = Icon("monitor")`
- `val KEYBOARD = Icon("keyboard")`
- `val MOUSE = Icon("mouse")`
- `val GAMEPAD = Icon("gamepad")`
- `val HEADPHONES = Icon("headphones")`
- `val MIC = Icon("mic")`
- `val VIDEO = Icon("video")`
- `val BATTERY = Icon("battery")`
- `val CHIP = Icon("chip")`
- `val BUG = Icon("bug")`
- `val SIGNAL = Icon("signal")`
- `val TREE = Icon("tree")`
- `val MOUNTAIN = Icon("mountain")`
- `val WAVE = Icon("wave")`
- `val SNOWFLAKE = Icon("snowflake")`
- `val RAIN = Icon("rain")`
- `val THERMOMETER = Icon("thermometer")`
- `val FLOWER = Icon("flower")`
- `val MUSHROOM = Icon("mushroom")`
- `val PORTAL = Icon("portal")`
- `val ANCHOR = Icon("anchor")`
- `val ROCKET = Icon("rocket")`
- `val TARGET = Icon("target")`
- `val DICE = Icon("dice")`
- `val BOOK = Icon("book")`
- `val SCROLL = Icon("scroll")`
- `val AXE = Icon("axe")`
- `val SHOVEL = Icon("shovel")`
- `val BOW = Icon("bow")`
- `val ARROW = Icon("arrow")`
- `val APPLE = Icon("apple")`
- `val BREAD = Icon("bread")`
- `val MEAT = Icon("meat")`
- `val FISH = Icon("fish")`
- `val EGG = Icon("egg")`
- `val BONE = Icon("bone")`
- `val FEATHER = Icon("feather")`
- `val INGOT = Icon("ingot")`
- `val TORCH = Icon("torch")`
- `val LANTERN = Icon("lantern")`
- `val BED = Icon("bed")`
- `val DOOR = Icon("door")`
- `val TNT = Icon("tnt")`
- `val CREEPER = Icon("creeper")`
- `val XP = Icon("xp")`
- `val ENCHANT = Icon("enchant")`
- `val HEART_HALF = Icon("heart_half")`
- `val HUNGER = Icon("hunger")`
- `val ARMOR = Icon("armor")`
- `val COMPASS_ROSE = Icon("compass_rose")`
- `val BEACON = Icon("beacon")`

### BrassIcons.Icon

```kotlin
class Icon(name: String)
```

- `val image: UIImage? by lazy`
- `val present: Boolean get()`

## BrassImage

```kotlin
class BrassImage(url: String, shimmer: Boolean = true, card: Boolean = false) : BrassWidget(BrassAccent.DEFAULT)
```

An image loaded from a URL, a local file or a classpath resource, with a **skeleton placeholder**
while it is in flight.
```kotlin
BrassImage("https://example.com/icon.png")
    .constrain { width = 24.pixels(); height = 24.pixels() }
```
Three states, and the widget moves through them on its own:
- **Loading** - a shimmering skeleton block, the usual "content is coming" affordance.
- **Ready** - the decoded image, scaled to fit and centred, never stretched.
- **Failed** - a quiet placeholder mark. A dead URL must look deliberately empty, not broken.
**Sources**
- `https://...` - a remote image; constructing one **makes an HTTPS request**. Plain `http` is
  rejected outright, responses are capped at MAX_BYTES, and the request has a short timeout - a
  hung CDN must not be able to pin a loader thread for the session.
- `file:///…` or a plain filesystem path (`/absolute/path.png`, `relative/icon.png`) - a local
  image file, read off the worker thread with the same size cap.
- `:…` (a bare path that is not a file also falls back to it) - a Java classpath resource, so
  images can ship inside a jar (`:/assets/mod/icon.png`).
The loader resolves a bare path against the filesystem first and falls back to the classpath, so
either spelling works for resources bundled with the app.
**Formats**
Decoding goes through `ImageIO`, so **PNG, JPEG, GIF and BMP work and WebP does not** - the JDK
ships no WebP reader, and a `.webp` URL will land in the failed state. Anything that needs WebP has
to add a decoder plugin to the classpath first.
**Caching**
Results are cached per URL for the process lifetime, so the same icon in twenty rows is fetched once
and reopening a screen costs nothing. The cache holds decoded images (and one shared texture each),
not widgets, so it survives the components that asked for them. Remote images are also saved on
disk (`BrassImageLoader.diskDir`) and shown straight away on the next launch while the server is
asked, in the background, whether they changed.

- `var url: String`
- `val ready: Boolean get()`

## BrassImageLoader

```kotlin
object BrassImageLoader
```

Shared fetch-and-decode for `BrassImage`: one request per source for the life of the process, on
a small pool of daemon threads.
Kept separate from the widget because the cache has to outlive it - a list that rebuilds its rows
every time a tab is clicked would otherwise re-download every icon.

Remote (`https`) images are also kept on disk in `diskDir`, so the next launch shows them at once:
the saved copy is served first and checked against the server in the background (ETag /
Last-Modified); a changed image replaces it and bumps `generation`, which redraws live widgets.

- `const val MAX_BYTES = 4L * 1024 * 1024`
- `const val MAX_ENTRIES = 256`
- `fun load(url: String): CompletableFuture<BufferedImage?>`
- `fun clear()`
- `var diskDir: Path?`
- `const val MAX_DISK_BYTES = 64L * 1024 * 1024`<br>The disk cache is trimmed to this size (oldest first) once per launch.
- `var generation: Int`
- `fun texture(image: BufferedImage): UIImage`<br>The shared texture for `image` (render thread).

## BrassItem

```kotlin
class BrassItem(var itemId: String, var count: Int = 1, tooltip: Boolean = true, onClick: (() -> Unit)? = null) : BrassPlatformVisual(BrassAccent.DEFAULT)
```

An inventory-style slot showing a Minecraft item - the first widget backed by `BrassPlatform`.
```kotlin
BrassItem("minecraft:diamond_pickaxe", count = 1)
    .constrain { width = 18.pixels(); height = 18.pixels() }
```
It is a `BrassWidget` like everything else, so it obeys the same layout constraints, hover, press,
entrance and accent machinery - an item slot is a widget that happens to render an item, not a
special case that bypasses the toolkit.
The item itself is drawn by the platform, because item rendering is Minecraft's and `brassui` has
no Minecraft imports. With **no platform bound**, or an unknown id, the slot draws its recessed
well and a small cross rather than nothing - a missing item should look deliberately empty, not
like a rendering bug.

## BrassPlatformVisual

```kotlin
abstract class BrassPlatformVisual(accent: BrassAccent = BrassAccent.DEFAULT) : BrassWidget(accent)
```

The base for every widget whose picture comes from the game rather than from the toolkit -
`BrassItem`, `BrassEntity`, `BrassPlayerHead`, `BrassBlockPreview`, `BrassEffectIcon` and
`BrassCanvas`.
**Why this exists**
All six repeat the same six lines, and getting any of them subtly wrong is invisible until a window
closes:
```kotlin
val fade = BrassAmbientFade.earlyOut(entranceFade)
val hidden = fade <= 0f
val drawn = hidden || (BrassPlatform.current?.let { runCatching { … }.getOrDefault(false) } ?: false)
if (!drawn) { … placeholder … }
```
Three details are load-bearing and were re-explained in a comment on each copy:
- **`BrassAmbientFade.earlyOut`**, because vanilla fades by *darkening* rather than dissolving, so
  game content finishes fading halfway through a closing frame and is dropped from there.
- **`hidden` counting as drawn**, so a widget that is merely invisible does not flash its "nothing
  here" placeholder as it fades away - which reads as a bug precisely when the user is least able
  to tell what happened.
- **`runCatching`**, because a broken model or a bad id must not take the whole screen down.
Subclasses implement `paintNative` - draw, and say whether it worked - and optionally
`paintPlaceholder` for something other than centred grey text.

- `var placeholder: String`

## BrassPlayerHead

```kotlin
class BrassPlayerHead(player: String, var size: Float = DEFAULT_SIZE, val source: Source = Source.GAME, tooltip: Boolean = true, onClick: (() -> Unit)? = null) : BrassPlatformVisual(BrassAccent.DEFAULT)
```

A player's avatar - the face from their skin, as every player list in the game shows it.
```kotlin
BrassPlayerHead("Notch")                                    // 18 px card, face from the game skin cache
BrassPlayerHead("Notch", size = 48f)                        // the same card, bigger
BrassPlayerHead(uuid, source = BrassPlayerHead.Source.BRASSWORKS)   // face from the BrassWorks API
```
`player` is a name or a UUID; which one is the resolver's problem, not the widget's. Skins load
asynchronously, so a head that has not arrived yet shows the placeholder and starts drawing the
moment it does - no frame ever blocks on the network.
**Where the face comes from**
`source` chooses the resolver:
- `Source.GAME` (default) asks the running game's skin cache through the platform seam. Immediate for
  anyone the client has seen, but it only knows players in *this* session — an offline teammate, or
  any lookup on the desktop, comes up blank.
- `Source.BRASSWORKS` asks the `BrassworksProfile` API by id, which resolves **any** player online or
  not and hands back a canonical username (used for the tooltip) plus a face avatar. That is what a
  team roster wants: heads for everyone on the team, whether or not they happen to be logged in.
**Sizing**
The card is **square by construction**: `size` is one number and both constraints follow it, so a
caller scales an avatar by saying how big it is rather than by writing two constraints and hoping
they agree. That is not just convenience - a head in a non-square box has to be centred in it, and
the leftover on the long axis showed up as a band of card above and below the face that looked like
padding nobody asked for. One number means there is never any leftover.
A caller's own `constrain {}` still wins, since it is applied after construction; the face stays
square inside whatever box it ends up with, because a stretched face is unmistakably wrong in a way
a stretched icon is not.

- `var player: String`

### BrassPlayerHead.Source

```kotlin
enum class Source
```

Values: `GAME`, `REMOTE`, `BRASSWORKS`

Called on `BrassPlayerHead` itself:

- `const val DEFAULT_SIZE = 18f`

## BrassSkeleton

```kotlin
class BrassSkeleton(var shimmer: Boolean = true) : BrassWidget(BrassAccent.DEFAULT)
```

A loading placeholder: a recessed block with a soft highlight sweeping across it.
**Why this exists**
The sweep was written for `BrassImage` and locked inside it, so the one good "content is on its
way" affordance in the toolkit was available only to images. A list waiting on a server response,
a panel waiting on a config read, a table waiting on a query - all of them had nothing.
The sweep is what separates "loading" from "broken" at a glance: a static grey box reads as a
missing thing, and the whole reason to show a placeholder rather than nothing is to say that
something is coming.

Called on `BrassSkeleton` itself:

- `const val SHIMMER_MS = 1200L`
- `fun draw(m: UMatrixStack, x: Float, y: Float, w: Float, h: Float, shimmer: Boolean = true)`
