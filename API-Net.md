# Net API

Actions, state, permissions, the wire codec and skins. Generated from the brassui 2.17.1 sources: every public class, constructor, property and function, with its doc comment. Guides that explain how to use these are linked from [[API-Reference]].

Packages: `net.swzo.brass.ui.kit.net`

Contents: [BrassAction](#brassaction) · [BrassActionContext](#brassactioncontext) · [Top-level functions in BrassAction.kt](#top-level-functions-in-brassactionkt) · [BrassActionRegistry](#brassactionregistry) · [BrassActionResult](#brassactionresult) · [Top-level functions in BrassActionResult.kt](#top-level-functions-in-brassactionresultkt) · [BrassActionSet](#brassactionset) · [BrassActions](#brassactions) · [BrassActionSets](#brassactionsets) · [Top-level functions in BrassActionWidgets.kt](#top-level-functions-in-brassactionwidgetskt) · [AuthContext](#authcontext) · [AuthDecision](#authdecision) · [BrassAuthorizer](#brassauthorizer) · [BrassAuthorizers](#brassauthorizers) · [Top-level functions in BrassAuth.kt](#top-level-functions-in-brassauthkt) · [BrassBson](#brassbson) · [BrassChunking](#brasschunking) · [BrassJson](#brassjson) · [BrassMessages](#brassmessages) · [BrassNet](#brassnet) · [BrassNetState](#brassnetstate) · [BrassNetTransport](#brassnettransport) · [BrassNetValue](#brassnetvalue) · [Top-level functions in BrassNetValue.kt](#top-level-functions-in-brassnetvaluekt) · [BrassRateLimit](#brassratelimit) · [BrassSkins](#brassskins) · [BrassworksProfile](#brassworksprofile)

## BrassAction

```kotlin
class BrassAction<T : Any>(val id: String, val permission: String, val minOpLevel: Int, val rateLimit: BrassRateLimit?, val inputType: Class<T>, val validate: (T) -> String?,  val handler: (BrassActionContext, T) -> CompletableFuture<BrassActionResult>)
```

A named UI action: a payload type, a permission, an optional rate limit, and the server-side
handler that runs when the action arrives.
**The two copies**
The same class exists on both sides - the client keeps the action so widgets can send it and mirror
its permission; the server keeps the action so the handler can run there. What crosses the wire is
only the `id` and the JSON input; the handler lambda never travels. That is what makes the handler
safe to write "inline" in a file next to a screen: it must not capture UI state, because the server
executes its own copy.
**Registration is automatic**
Constructing an action registers it (idempotently) into `BrassNet.registry`, so the only step left
is making sure the containing object is *loaded* on each side - which is what
`BrassActionSet` discovery does for you. A developer never calls `register`.

## BrassActionContext

```kotlin
class BrassActionContext(val playerId: String?, val opLevel: Int)
```

What a server-side handler knows about the request: who sent it, and how to push state back to
clients. Deliberately small - player identity, op level, and `publish`. Anything else (the world,
the server) is the host mod's own business, fetched from its own singletons.

- `fun publish(stateId: String, value: Any?)`<br>Push `value` to every client subscribed to `stateId` (the wire value is JSON-serialised here). Call this whenever an action changes shared state - the client side binds widgets to the same id with `BrassNet.state`.
- `fun publishTo(playerId: String?, stateId: String, value: Any?)`

## Top-level functions in BrassAction.kt

Package `net.swzo.brass.ui.kit.net`.

- `inline fun <reified T : Any> brassAction(id: String, permission: String, minOpLevel: Int = 0, rateLimit: BrassRateLimit? = null, noinline validate: (T) -> String? = { null }, noinline handler: (BrassActionContext, T) -> BrassActionResult): BrassAction<T>`<br>Declare a server-backed action; registration, authorization and rate limiting all derive from it.
- `inline fun <reified T : Any> brassAsyncAction(id: String, permission: String, minOpLevel: Int = 0, rateLimit: BrassRateLimit? = null, noinline validate: (T) -> String? = { null }, noinline handler: (BrassActionContext, T) -> CompletableFuture<BrassActionResult>): BrassAction<T>`<br>Declare an asynchronous server-backed action. The handler returns a future so slow work (file IO, waiting on another system) never blocks the server's main thread; the reply is sent when the future completes. Everything else - registration, serialization, auth, rate limiting, validation - is identical to `brassAction`.

## BrassActionRegistry

```kotlin
class BrassActionRegistry
```

The id -> action index, shared by both sides, plus the per-player rate limiting state.
Registration is idempotent: the same action object is constructed on the client and the server (and
possibly twice on one side if discovery runs again), and the first registration wins. Duplicate ids
with different handlers are a developer error - the registry keeps the first and the second is
silently ignored, which is the failure mode that is safe in a multiplayer context.

- `fun register(action: BrassAction<*>): Boolean`
- `fun <T : Any> get(id: String): BrassAction<T>?`
- `fun all(): List<BrassAction<*>>`
- `fun tryAcquire(action: BrassAction<*>, playerId: String?): Boolean`
- `fun clearPlayer(playerId: String)`

## BrassActionResult

```kotlin
sealed interface BrassActionResult
```

The outcome of an action, produced server-side and delivered back to the UI thread that sent it.
A `Success` may carry a JSON payload (whatever the handler chose to return); a `Failure` carries a
stable `code` plus string args so a UI can show a localised message without knowing the server's
language. The demo and widget helpers default to showing `message` in an error toast.

- `val ok: Boolean`
- `val message: String`

### BrassActionResult.Success

```kotlin
data class Success(val payload: String? = null) : BrassActionResult
```

### BrassActionResult.Failure

```kotlin
data class Failure(val code: String, val args: List<String> = emptyList()) : BrassActionResult
```

## Top-level functions in BrassActionResult.kt

Package `net.swzo.brass.ui.kit.net`.

- `fun ok(): BrassActionResult.Success`
- `fun ok(value: Any): BrassActionResult.Success`
- `fun err(code: String): BrassActionResult.Failure`
- `fun err(code: String, vararg args: Any?): BrassActionResult.Failure`
- `fun <T : Any> BrassActionResult.payloadAs(type: Class<T>): T?`

## BrassActionSet

```kotlin
annotation class BrassActionSet
```

## BrassActions

```kotlin
interface BrassActions
```

Marker interface for action-set objects - pair with the `BrassActionSet` annotation.

## BrassActionSets

```kotlin
object BrassActionSets
```

Loads discovered action-set classes and (as a side effect of their initialisation) registers their
actions. This is the only registration path a developer ever needs: discovery finds the class,
`load` touches it, the `brassAction` properties register themselves.

- `fun load(className: String): Boolean`
- `fun loadAll(classNames: Collection<String>): Int`

## Top-level functions in BrassActionWidgets.kt

Package `net.swzo.brass.ui.kit.net`.

- `fun <T : Any> actionButton(label: String, action: BrassAction<T>, accent: BrassAccent = BrassAccent.DEFAULT, optimistic: (() -> Unit)? = null, onResult: (BrassActionResult) -> Unit = {}, input: () -> T): BrassButton`<br>A `BrassButton` wired to `action`: auth-mirrored, disabled while pending, failed replies toast. Pass `optimistic` to apply the change locally before the server confirms it.

## AuthContext

```kotlin
class AuthContext(val playerId: String?, val opLevel: Int, val roles: Set<String> = emptySet())
```

Who is performing an action, in loader-independent terms.
The game server fills `playerId` from the sender's `GameProfile` UUID and `opLevel` from the ops
list; the desktop transport fills both from its configuration. The toolkit never sees a
`ServerPlayer` - that stays on the platform side of the seam.

## AuthDecision

```kotlin
sealed interface AuthDecision
```

The result of checking an action against a player.

### AuthDecision.Grant

```kotlin
data object Grant : AuthDecision
```

### AuthDecision.Deny

```kotlin
data class Deny(val reason: String) : AuthDecision
```

## BrassAuthorizer

```kotlin
fun interface BrassAuthorizer
```

Decides whether an action may run for the player described by the context.
The server is always the source of truth: `BrassNet.dispatch` runs this before any handler. The
client mirror (`BrassNetTransport.can`) is only an optimisation for greying buttons out - it can
never be trusted.

- `fun check(action: BrassAction<*>, ctx: AuthContext): AuthDecision`

## BrassAuthorizers

```kotlin
object BrassAuthorizers
```

The default authorizer: grant when the player's op level meets the action's declared minimum.

- `val byOpLevel: BrassAuthorizer`

## Top-level functions in BrassAuth.kt

Package `net.swzo.brass.ui.kit.net`.

- `fun AuthDecision.encode(): String`<br>Wire forms of a decision, for the permission-sync payload: "grant", or "deny:<reason>". The reason survives the round trip so the client can show the same tooltip text the server would produce.
- `fun decodeAuthDecision(encoded: String): AuthDecision`

## BrassBson

```kotlin
object BrassBson
```

The binary codec brassnet serialises through: every action input, server state value and action
result travels as one BSON document instead of a JSON string, and the node editor's native graph
format is BSON too (see `NodeIO`).
**Why BSON**
A large node graph is the worst possible JSON payload: the editor serialises the whole graph on
every edit, Gson then *escapes* that text a second time inside the action envelope, and the
receiving side parses it all back. BSON is a typed binary format - numbers stay numbers, strings
stay strings, and a `ByteArray` travels as raw binary - so the graph serialises once, in compact
bytes, and parses once on the other side. No escaping, no string building, no character parsing.
**How values are shaped**
Encoding mirrors Gson's default reflective behaviour for exactly the value universe brassnet
actually moves (declared fields, nulls skipped, enums by name, map keys stringified, byte arrays
as binary), and decoding mirrors Gson's reflective *types* - including generic field types like
`Map<Int, Any?>` or `List<String>` - so a data class round-trips through BSON with the same shapes
it used to round-trip through JSON. Object allocation uses `sun.misc.Unsafe`, the same trick Gson
uses on the NeoForge 21.1 classpath, so Kotlin data classes need no no-arg constructor.
The public surface takes and returns `ByteArray`; the relocated bson types
(`net.swzo.brass.vendor.bson.*`, see the `:bson` project) never leak into brassui's API, so consumers
only need the jar on their runtime classpath — and the relocation is exactly what keeps brassui's
jar-in-jar'd copy from colliding with another mod's bundled bson in NeoForge's module layer.

- `fun toBytes(value: Any?): ByteArray`<br>Serialize `value` (any plain data) to a BSON document's bytes.
- `fun <T : Any> fromBytes(bytes: ByteArray, type: Class<T>): T?`
- `fun <T : Any> fromBytes(bytes: ByteArray, type: Type): T?`
- `fun toWire(result: BrassActionResult): ByteArray`
- `fun fromWire(bytes: ByteArray): BrassActionResult`

## BrassChunking

```kotlin
object BrassChunking
```

Chunking for large BSON byte arrays that must cross the wire as one logical value.
NeoForge custom payloads cap out around 1 MB, and a very large graph BSON can exceed that even
compressed. Values longer than `CHUNK_BYTES` are split *before* compression, travel as several
payloads that share a transfer identity, and are reassembled on the receiving side before the
handler ever sees them - so huge graphs move as a stream of small, safe packets.

- `const val CHUNK_BYTES = 128 * 1024`<br>One wire chunk may carry up to this many raw BSON bytes (compressed it is only a few KB).
- `const val MAX_TOTAL_BYTES = 64 * 1024 * 1024`
- `fun split(data: ByteArray): List<ByteArray>`

## BrassJson

```kotlin
object BrassJson
```

The one Gson instance the networking module serialises through, and the wire compression helpers.
The action bus now rides **BSON bytes** (see `BrassBson`) rather than JSON strings, so this object
is left with the two JSON helpers brassnet still genuinely needs: the Gson instance that serialises
`ok(payload)` values and the NeoForge `/brassui action` command bridge, and the raw byte
compressor/decompressor the payload codecs use (BSON chunks past `COMPRESS_THRESHOLD` travel gzip'd
so a repetitive large graph stays small on the wire even though it is no longer text).

- `const val COMPRESS_THRESHOLD = 256`<br>Payloads below this many bytes travel raw; larger ones are gzip-compressed by `compress`.
- `val gson: Gson`
- `fun toJson(value: Any?): String`
- `fun <T : Any> fromJson(json: String?, type: Class<T>): T?`
- `fun compress(data: ByteArray): ByteArray`<br>Encode `data` for the wire: a leading flag byte (0 = raw, 1 = gzip) followed by the body. Compressing is the transport's choice - call this only when the payload is large enough to matter; small payloads pass through untouched so the common case adds one byte. The input is raw BSON bytes, not text, so this is a plain binary gzip rather than a string round-trip.
- `fun decompress(bytes: ByteArray): ByteArray`

## BrassMessages

```kotlin
object BrassMessages
```

The message catalog for action failure codes - the translation seam of the networking module.
Every built-in code has an English template in `defaults`; `{0}`, `{1}`, ... are replaced with the
failure's args. Two layers can refine that:
1. **Translator** - installed by a platform. The NeoForge transport installs one that resolves
   `brassui.net.error.<code>` through Minecraft's own language system, so resource packs translate
   the built-in messages like any other in-game text (the keys ship in
   `assets/brassui/lang/en_us.json`).
2. **Overrides** - a host mod can register its own templates (or its own locale's strings) for any
   code, built-in or its own, with `register`.
Resolution order: translator, then overrides, then the built-in defaults, then the raw code.

- `var translator: Translator?`
- `fun register(code: String, template: String)`
- `fun format(code: String, args: List<String>): String`

### BrassMessages.Translator

```kotlin
fun interface Translator
```

- `fun translate(code: String, args: List<String>): String?`

## BrassNet

```kotlin
object BrassNet
```

The unified entry point of the networking module - the only thing UI code talks to directly.
One side registers actions by writing `@BrassActionSet` objects (discovered automatically by the
bound transport); the client sends them with `send`, mirrors permissions with `can`, and binds
server-pushed state with `state`. The server executes handlers through `dispatch`, enforcing the
authorizer, rate limits, validation and the protocol version before any handler runs.

- `const val PROTOCOL_VERSION = 3`
- `const val DEFAULT_TIMEOUT_MILLIS: Long`
- `val registry = BrassActionRegistry()`
- `var onActionExecuted: ((actionId: String, playerId: String?, result: BrassActionResult, durationMs: Long) -> Unit)?`
- `var protocolMismatch: Boolean`
- `fun resetProtocolMismatch()`
- `fun bind(transport: BrassNetTransport, authorizer: BrassAuthorizer = BrassAuthorizers.byOpLevel)`
- `fun isBound(): Boolean`
- `val transportName: String? get()`
- `val identity: String? get()`
- `fun isLocal(): Boolean`
- `fun onUiThread(runnable: Runnable)`<br>Run `runnable` on the UI/render thread, or inline when no transport is bound.
- `fun can(action: BrassAction<*>): AuthDecision`
- `fun computePermissions(ctx: AuthContext): Map<String, AuthDecision>`
- `fun applyPermissions(entries: Map<String, AuthDecision>)`<br>Client-side: store the server's permission decisions and re-evaluate every mirrored control.
- `fun refreshPermissions()`<br>Ask the transport to refresh the synced permissions (the NeoForge client does this on login).
- `fun onPermissionsChanged(listener: () -> Unit): () -> Unit`<br>Run `listener` whenever the synced permissions change; the handle removes it.
- `fun <T : Any> send(action: BrassAction<T>, input: T, timeoutMillis: Long = DEFAULT_TIMEOUT_MILLIS, onResult: (BrassActionResult) -> Unit = {}): Long`<br>Send `input` for `action`. `onResult` runs on the UI thread when the server replies (or immediately with `net.unavailable` when no transport is bound, `version.mismatch` after the server has rejected the protocol, or `timeout` when `timeoutMillis` elapses first). While a request is in flight the `actionButton` helper keeps its button disabled. Returns the request id, which a host can use to track large chunked transfers (see the transport's progress hook).
- `fun onReply(requestId: Long, result: BrassActionResult)`<br>Transport-side hook: deliver a server reply to the pending callback (called on the UI thread).
- `fun failPending(code: String, vararg args: Any?)`<br>Fail every in-flight request with `code` - used on disconnect so callbacks never dangle.
- `fun <T : Any> state(id: String, type: Class<T>): BrassNetState<T>`
- `inline fun <reified T : Any> state(id: String): BrassNetState<T>`
- `fun publish(stateId: String, value: Any?, toPlayer: String? = null)`
- `fun registerValue(value: BrassNetValue<*>)`
- `fun snapshot(stateId: String): ByteArray?`<br>The current BSON for `stateId`, or null when no `BrassNetValue` with that id is registered.
- `fun disable(actionId: String)`
- `fun enable(actionId: String)`
- `fun isDisabled(actionId: String): Boolean`
- `fun dispatch(actionId: String, data: ByteArray?, ctx: AuthContext): CompletableFuture<BrassActionResult>`<br>Server-side dispatch: look up `actionId`, check the protocol version, authorize, rate-limit, parse, validate, then run the handler. The returned future completes (possibly on a worker thread, for async handlers) with the result; exceptions inside the handler - synchronous or exceptional completions - become `action.failed` rather than crashing the server. The synchronous checks run on the caller's thread; transports schedule the call onto the server main thread first.

## BrassNetState

```kotlin
class BrassNetState<T : Any>(id: String, type: Class<T>)
```

A client-side subscription to a server-pushed value, shared by every caller that asks for the same
state id. Updates (including the transport's initial snapshot) arrive on the UI thread and are
decoded once into `current`.
`optimistic` lets the UI apply a change immediately (for a snappy feel) before the server
confirms it; the next authoritative update replaces it, and `revert` undoes it if the action fails.

- `val current: T? get()`
- `fun onChange(listener: (T?) -> Unit): () -> Unit`<br>Call `listener` with the current value immediately and with every subsequent update (both on the UI thread). The first listener subscribes to the transport; the returned handle removes the listener and unsubscribes when the last one is gone.
- `fun optimistic(value: T)`
- `fun revert()`

## BrassNetTransport

```kotlin
interface BrassNetTransport
```

The seam between the unified action API and a specific runtime - the networking analogue of
`BrassPlatform`. A NeoForge implementation sends real payloads over
the game connection; the desktop implementation runs handlers in-process.
Contract: `sendAction` and `subscribe` callbacks are invoked **on the UI/render thread** - each
transport is responsible for marshaling from its network/worker thread, because widgets and
`BrassState` may only be touched there.

- `val name: String`
- `val identity: String`
- `val local: Boolean get()`
- `fun can(action: BrassAction<*>): AuthDecision`
- `fun sendAction(requestId: Long, actionId: String, data: ByteArray?, reply: (BrassActionResult) -> Unit)`<br>Send an action request. The reply is delivered to `reply` on the UI thread (possibly much later - the button helper keeps the control disabled until then).
- `fun subscribe(stateId: String, onUpdate: (ByteArray?) -> Unit): () -> Unit`<br>Subscribe to server-pushed state `stateId`. `onUpdate` receives the BSON value (or null for "no value") on the UI thread - transports must deliver a snapshot of the current value shortly after subscribe, so a client opening a screen sees existing state without waiting for the next change. The returned handle unsubscribes.
- `fun publish(stateId: String, data: ByteArray?, toPlayer: String? = null)`
- `fun onUiThread(runnable: Runnable)`<br>Run `runnable` on the UI/render thread.
- `fun requestPermissions()`<br>Ask the authoritative side for the current permission decisions for every registered action, so the client mirror (`BrassNet.can`) reflects what the server would actually decide rather than a local guess. No-op on transports where the local answer is already authoritative (the desktop).

## BrassNetValue

```kotlin
class BrassNetValue<T : Any>(val id: String, initial: T, val type: Class<T>, coalesceMillis: Long = 0)
```

Server-side shared state: a value that broadcasts every change to subscribed clients and answers
snapshot requests when a client subscribes late.
Declare one inside an action set (or anywhere server-side), then mutate `value` from action
handlers - the publish happens automatically:
```
val teamName = brassValue("brassui.team.$id.name", "Brassworks")
// in a handler:
teamName.value = input.name
```
Clients read the same id with `BrassNet.state` and get the current value immediately, whether or not
they were connected when it last changed.
Pass `coalesceMillis` > 0 to throttle high-frequency state (timers, live positions): rapid changes
within the window update `value` but only the **latest** value is broadcast when the window elapses,
so a 20 Hz loop pushes at most `1000 / coalesceMillis` packets per second.

- `var value: T`

## Top-level functions in BrassNetValue.kt

Package `net.swzo.brass.ui.kit.net`.

- `inline fun <reified T : Any> brassValue(id: String, initial: T, coalesceMillis: Long = 0): BrassNetValue<T>`

## BrassRateLimit

```kotlin
class BrassRateLimit(val max: Int, val perSeconds: Long)
```

A per-player, per-action request budget: at most `max` actions inside any rolling `perSeconds`
window. Enforced server-side in `BrassActionRegistry.tryAcquire` before the handler runs, so a UI
that spams a button (or a hostile client) is throttled regardless of what the client does.

## BrassSkins

```kotlin
object BrassSkins
```

- `var providers: List<Provider>`
- `var userAgent: String`
- `fun load(player: String): CompletableFuture<Skin?>`
- `fun face(player: String): CompletableFuture<BufferedImage?>`
- `fun clear()`
- `fun parsePlayerDb(json: String): Skin?`
- `fun parseElyTextures(json: String): String?`
- `fun parseIdName(json: String): Pair<String, String>?`
- `fun parseMojangSession(json: String): Skin?`
- `fun faceOf(skin: BufferedImage): BufferedImage?`
- `fun isUuid(key: String): Boolean`
- `fun https(url: String): String`

### BrassSkins.Provider

```kotlin
enum class Provider
```

Values: `PLAYERDB`, `ELY_BY`, `MOJANG`

### BrassSkins.Skin

```kotlin
data class Skin(val name: String?, val uuid: String?, val skinUrl: String, val provider: Provider)
```

## BrassworksProfile

```kotlin
object BrassworksProfile
```

Resolves a player's profile from the **BrassWorks player API** — one request per key for the life of
the process, on a small pool of daemon threads.
The API takes a UUID *or* a username at `/{key}` and answers with the player's canonical username,
UUID, a ready-made face avatar URL, and the raw skin texture:
```json
{ "code": "player.found",
  "data": { "player": {
    "username": "swzo",
    "id": "f538f9ff-601c-45cf-b6c7-52afc25cfe3e",
    "avatar": "https://crafthead.net/avatar/f538f9ff...",
    "skin_texture": "https://textures.minecraft.net/texture/c21595..." } } }
```
The point of going through this rather than the game's own skin cache is that it works for **any**
player by id, online or not, in game or on the desktop — which is exactly what a team roster needs.
`BrassPlayerHead` with `Source.BRASSWORKS` is built on it; the avatar URL then flows through
`BrassImageLoader` like any other remote image.
Modelled on that loader deliberately: same daemon pool, same per-key cache with a short failure TTL
so a missing player is not re-requested every frame, same "never block a render on the network".

- `var baseUrl: String`
- `fun load(key: String): CompletableFuture<Profile?>`

### BrassworksProfile.Profile

```kotlin
data class Profile(val username: String, val uuid: String, val avatarUrl: String, val skinUrl: String?)
```
