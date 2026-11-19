# NeoForge API

The NeoForge host: platform, networking payloads and capture. Generated from the brassui 2.17.1 sources: every public class, constructor, property and function, with its doc comment. Guides that explain how to use these are linked from [[API-Reference]].

Packages: `net.swzo.brass.ui.neoforge`, `net.swzo.brass.ui.neoforge.net`, `net.swzo.brass.ui.neoforge.shot`

Contents: [Top-level functions in BrassCanvasDsl.kt](#top-level-functions-in-brasscanvasdslkt) · [LauncherBrowserDemo](#launcherbrowserdemo) · [NeoForgeDemoHost](#neoforgedemohost) · [NeoForgePlatform](#neoforgeplatform) · [NeoForgePlatformSetup](#neoforgeplatformsetup) · [BrassNetNeoForgeEvents](#brassnetneoforgeevents) · [BrassActionPayload](#brassactionpayload) · [BrassReplyPayload](#brassreplypayload) · [BrassStatePayload](#brassstatepayload) · [BrassSubscribePayload](#brasssubscribepayload) · [BrassPermsRequestPayload](#brasspermsrequestpayload) · [BrassPermsPayload](#brasspermspayload) · [NeoForgeBrassNet](#neoforgebrassnet) · [NeoForgeBrassNetTransport](#neoforgebrassnettransport) · [NeoForgeAuthorizer](#neoforgeauthorizer) · [NeoForgeStateSubscriptions](#neoforgestatesubscriptions) · [NeoForgeNetCommands](#neoforgenetcommands) · [NeoForgeNetDiscovery](#neoforgenetdiscovery) · [NeoForgeNetClientEvents](#neoforgenetclientevents) · [NeoForgeNetServerEvents](#neoforgenetserverevents) · [BrassGif](#brassgif) · [NeoForgeDemoCapture](#neoforgedemocapture)

## Top-level functions in BrassCanvasDsl.kt

Package `net.swzo.brass.ui.neoforge`.

- `fun brassCanvas(chrome: BrassChrome = BrassChrome.KEYCAP, inset: Float = 2f, clip: Boolean = true, depth: Boolean = true, accent: BrassAccent = BrassAccent.DEFAULT, draw: (g: GuiGraphics, w: Float, h: Float) -> Unit): BrassCanvas`

## LauncherBrowserDemo

```kotlin
object LauncherBrowserDemo
```

A **static mock** of the BrassWorks launcher's "Add content" browser, rebuilt in `brassui`.
Its only job is to put the toolkit under a real screen's worth of load: a modal with a custom body,
two segmented tab rows, a search field, a scrolling list of composed rows, item rendering, tags,
tooltips and a footer — the shapes an actual application screen is made of, rather than one widget
per row in a demo popup.
**Nothing here is wired up.** No search, no install. The tabs swap which list is shown and that is**
the extent of it; the install keys do nothing.
The data *is* real, though: every entry below — title, author, description, download count, last
update — was read from Modrinth's public API, and the icons are the projects' actual artwork, pulled
over the network at runtime by `BrassImage` and cached per URL.
**Why these particular mods**
They are the well-known ones whose Modrinth icon happens to be a **PNG**. Modrinth serves most icons
as WebP, which the JDK's ImageIO has no reader for (see `BrassImage`), so a Sodium or a Create would sit on
the widget's failed placeholder and demo nothing. Both tabs are Modrinth data — CurseForge's API
needs a key, so the second tab is a second Modrinth list wearing that label.

- `val title: String, val author: String, val description: String, val downloads: Long, val updated: String, val categories: List<String>, val icon: String, val installed: Boolean`
- `fun open(screenRoot: UIComponent)`

## NeoForgeDemoHost

```kotlin
class NeoForgeDemoHost : BrassDemoHost
```

The gallery as the in-game `/brassui` screen.
This is the whole of what the gallery needs from Minecraft. Everything else in that screen — every
widget, every section, including the item slots, mobs, block models and inventory grids — compiles
in a module with no Minecraft on its classpath, because the toolkit names game content with string
ids and resolves them through `BrassPlatform`.
What is left is the part that genuinely cannot be abstracted: the raw-canvas cards, whose entire
purpose is to show a caller dropping out of the toolkit into `GuiGraphics`.

## NeoForgePlatform

```kotlin
object NeoForgePlatform : BrassPlatform
```

The NeoForge implementation of `BrassPlatform` — everything `brassui` needs from Minecraft, kept on
this side of the seam so the toolkit itself stays free of game imports and can be reused under
another loader by writing another one of these.
Bound once during client setup by `BrassUiClientCommands`.

## NeoForgePlatformSetup

```kotlin
object NeoForgePlatformSetup
```

- `fun onClientSetup(event: FMLClientSetupEvent)`

## BrassNetNeoForgeEvents

```kotlin
object BrassNetNeoForgeEvents
```

- `fun registerPayloads(event: RegisterPayloadHandlersEvent)`
- `fun gatherPermissions(event: PermissionGatherEvent.Nodes)`

## BrassActionPayload

```kotlin
data class BrassActionPayload(val requestId: Long, val version: Int, val actionId: String, val data: ByteArray, val chunk: Int = 0, val chunks: Int = 1) : CustomPacketPayload
```

Client -> server: "run the action with this BSON input". Carries the protocol `version`.

Called on `BrassActionPayload` itself:

- `val TYPE = CustomPacketPayload.Type<BrassActionPayload>(`
- `val CODEC: StreamCodec<ByteBuf, BrassActionPayload>`

## BrassReplyPayload

```kotlin
data class BrassReplyPayload(val requestId: Long, val data: ByteArray) : CustomPacketPayload
```

Server -> client: the result of one action request, addressed by `requestId`.

Called on `BrassReplyPayload` itself:

- `val TYPE = CustomPacketPayload.Type<BrassReplyPayload>(`
- `val CODEC: StreamCodec<ByteBuf, BrassReplyPayload>`

## BrassStatePayload

```kotlin
data class BrassStatePayload(val stateId: String, val data: ByteArray, val chunk: Int = 0, val chunks: Int = 1, val transferId: Long = 0L) : CustomPacketPayload
```

Server -> client: a state value changed; subscribers for `stateId` update.

Called on `BrassStatePayload` itself:

- `val TYPE = CustomPacketPayload.Type<BrassStatePayload>(`
- `val CODEC: StreamCodec<ByteBuf, BrassStatePayload>`

## BrassSubscribePayload

```kotlin
data class BrassSubscribePayload(val stateId: String) : CustomPacketPayload
```

Client -> server: "I am now watching `stateId` - send me its current value."

Called on `BrassSubscribePayload` itself:

- `val TYPE = CustomPacketPayload.Type<BrassSubscribePayload>(`
- `val CODEC: StreamCodec<ByteBuf, BrassSubscribePayload>`

## BrassPermsRequestPayload

```kotlin
object BrassPermsRequestPayload : CustomPacketPayload
```

Client -> server: "send me your permission decisions for every registered action."
An `object`, not a class: the codec is `StreamCodec.unit`, and NeoForge's unit codec rejects any
payload instance that is not the **same object** it was built with. A singleton guarantees the
instance sent by the transport is the instance the codec expects.

- `val TYPE`
- `val CODEC: StreamCodec<ByteBuf, BrassPermsRequestPayload>`

## BrassPermsPayload

```kotlin
data class BrassPermsPayload(val data: ByteArray) : CustomPacketPayload
```

Server -> client: `actionId -> encoded decision` as a BSON map (see AuthDecision.encode).

Called on `BrassPermsPayload` itself:

- `val TYPE = CustomPacketPayload.Type<BrassPermsPayload>(`
- `val CODEC: StreamCodec<ByteBuf, BrassPermsPayload>`

## NeoForgeBrassNet

```kotlin
object NeoForgeBrassNet
```

The NeoForge end of the networking seam: registers the payloads, discovers action sets from FML scan
data, adapts the game's threads to the unified API, and checks the protocol version so mixed
client/server brassui versions fail loudly instead of corrupting each other's state.
Payload handlers arrive on the network thread and are `IPayloadContext.enqueueWork`'d onto the game
thread. Dispatch itself may complete asynchronously (a handler's future), so the reply is sent from
the server main thread when that future completes - never from a handler's worker thread.

- `var onStateChunkProgress: ((String, Int, Int) -> Unit)?`
- `var onActionChunkProgress: ((Long, Int, Int) -> Unit)?`
- `fun init(registrar: PayloadRegistrar)`

## NeoForgeBrassNetTransport

```kotlin
object NeoForgeBrassNetTransport : BrassNetTransport
```

The NeoForge `BrassNetTransport`: the game connection as the wire, the game thread as the UI thread.

## NeoForgeAuthorizer

```kotlin
object NeoForgeAuthorizer : BrassAuthorizer
```

The server-side authorizer. When a custom permission handler is active (a permission mod, say), the
action's declared permission node is resolved through PermissionAPI and its answer wins. With the
default handler - or no handler at all - the fallback is the op-level check, exactly like
`byOpLevel`.

## NeoForgeStateSubscriptions

```kotlin
object NeoForgeStateSubscriptions
```

Client-side state subscriptions, keyed by state id. `NeoForgeBrassNet.onState` delivers into this
on the render thread, so widget updates never race the network thread.

- `fun subscribe(stateId: String, onUpdate: (ByteArray?) -> Unit): () -> Unit`
- `fun deliver(stateId: String, data: ByteArray?)`

## NeoForgeNetCommands

```kotlin
object NeoForgeNetCommands
```

The `/brassui action <id> <json>` test bridge: send any registered action from chat without a UI,
and print its translated outcome. Handy for exercising actions headlessly in singleplayer.

- `fun sendAction(id: String, json: String): String`

## NeoForgeNetDiscovery

```kotlin
object NeoForgeNetDiscovery
```

Finds every `@BrassActionSet` object in every loaded mod - including this one - using the same scan
data FML already builds for `@Mod` and `@EventBusSubscriber`. The scan runs on both sides at payload
registration time, so a host mod writing an action set next to its screen gets it registered on the
client (for the auth mirror and sending) and on the server (for execution) with no further steps.

- `fun discoverAndLoad(): Int`

## NeoForgeNetClientEvents

```kotlin
object NeoForgeNetClientEvents
```

- `fun onLogin(event: ClientPlayerNetworkEvent.LoggingIn)`
- `fun onLogout(event: ClientPlayerNetworkEvent.LoggingOut)`

## NeoForgeNetServerEvents

```kotlin
object NeoForgeNetServerEvents
```

- `fun onPlayerLoggedOut(event: PlayerEvent.PlayerLoggedOutEvent)`

## BrassGif

```kotlin
object BrassGif
```

Writing an animated, **transparent** GIF, using the encoder already in the JDK.
**Transparency**
GIF's transparency is one bit — a pixel is either fully clear or fully opaque, there are no partial
alphas. So the input's alpha channel is thresholded: anything below `ALPHA_CUTOFF` becomes the
transparent palette index, everything else is drawn opaque. The cost is a hard edge wherever the
toolkit anti-aliases (a widget's 1-px borders are crisp already; only curved glyph edges show it),
which is the accepted trade for a GIF that drops onto any wiki background instead of carrying a baked
theme-coloured rectangle around with it.
Nothing the toolkit draws *relies* on partial alpha surviving this. That is not luck — the demo card
deliberately renders without its drop shadow for exactly this reason (see
`BrassDemoCard`), because a shadow is the one thing a one-bit format
cannot carry, and a PNG that had one while the GIF beside it did not was worse than neither having
it.
**Palette**
GIF allows 256 colours per frame. The toolkit's palette is flat fills and a short accent ramp, so the
opaque colours across an animation nearly always fit exactly — `buildPalette` collects them and, only
if there are more than 255, quantises by dropping low colour bits until they do. Index 0 is reserved
for transparency throughout.
**Why this is more than three lines**
`ImageIO` has always been able to write animated GIFs, but exposes no API for the animation: frame
delay and looping live in extension blocks reachable only by hand-building the metadata tree, with
attribute names from the `javax_imageio_gif_image_1.0` DTD. That, plus the indexing above, is the
rest of this file — all to avoid jar-in-jar'ing a GIF library for something the runtime can do.

- `fun write(path: Path, frames: List<BufferedImage>, fps: Int): Boolean`

## NeoForgeDemoCapture

```kotlin
object NeoForgeDemoCapture : BrassDemoCapture
```

The game-side half of `BrassDemoCapture`: read a rectangle back off the frame, and encode PNGs/GIFs.
**Why it reads the screen rather than rendering offscreen**
The widget is already on screen — the browser is previewing it — drawn by the normal GUI pass with
every one of its clip rectangles resolved against the real framebuffer. An earlier version rendered
the component a second time into a small offscreen target, and everything that scissors its contents
(the tree, the table, the code view, the chart, the accordion, the dropdown) came back blank, because
`ScissorEffect` computes its clip in screen pixels and that surface was not the screen. Reading the
region the widget occupies sidesteps the whole problem: whatever rendered correctly is what gets
captured, and there is nothing to allocate or free between grabs.
