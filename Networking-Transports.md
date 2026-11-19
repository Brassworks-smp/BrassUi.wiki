# Networking: transports and threading

A transport connects `BrassNet` to a runtime. brassui ships two: one for NeoForge and one that runs everything inside the desktop app. Both are bound at startup by their host, so mods never bind one themselves.

## The seam

```kotlin
interface BrassNetTransport {
    val name: String
    val identity: String
    val local: Boolean get() = false

    fun can(action: BrassAction<*>): AuthDecision
    fun sendAction(requestId: Long, actionId: String, data: ByteArray?, reply: (BrassActionResult) -> Unit)
    fun subscribe(stateId: String, onUpdate: (ByteArray?) -> Unit): () -> Unit
    fun publish(stateId: String, data: ByteArray?, toPlayer: String? = null)
    fun onUiThread(runnable: Runnable)
    fun requestPermissions() {}
}
```

The contract every transport keeps:

- `reply` and `onUpdate` run on the UI (render) thread. Widgets and `BrassState` may only be touched there, so the transport moves callbacks over from its network or worker thread.
- `subscribe` delivers a snapshot of the current value soon after subscribing, so a screen sees existing state without waiting for the next change.
- The returned function from `subscribe` unsubscribes.
- On the server side the transport calls `BrassNet.dispatch(actionId, data, AuthContext(...))` and sends back what the future completes with.

`BrassNet.bind(transport, authorizer)` installs one. `BrassNet.isBound()`, `transportName`, `identity` and `isLocal()` describe what's bound.

## NeoForge

| Piece | What it does |
|---|---|
| `BrassNetNeoForgeEvents` | registers the payloads on both sides and the PermissionAPI nodes; no `Dist`, so dedicated servers get it too |
| `NeoForgeNetDiscovery` | finds `@BrassActionSet` classes in every mod's scan data and loads them |
| `NeoForgeBrassNet` | the payload handlers, chunk assembly, progress hooks and the translator for error messages |
| `NeoForgeBrassNetTransport` | the client side of the seam: sends payloads, keeps subscriptions, runs callbacks with `Minecraft.execute` |
| `NeoForgeAuthorizer` | PermissionAPI with the op-level fallback |
| `NeoForgeNetClientEvents` | on login: forget an old version mismatch and fetch permissions; on logout: fail every pending request with `no.connection` |
| `NeoForgeNetServerEvents` | on a player's logout: drop their rate-limit windows |

Threads on NeoForge:

- Action payloads arrive on the network thread and are moved to the server thread. All checks and synchronous handlers run there.
- Async handlers complete wherever their future completes; the reply is sent from the server thread.
- `publish` from any thread is moved to the server thread before packets go out.
- Replies and state updates are handed to the client thread before your callbacks see them.

Integrated servers (single player, LAN) work the same way, with the server thread and client thread in one process.

## The desktop app

`LocalBrassNetTransport` runs the server half in the same process. Actions are dispatched on a small worker pool and replies are moved to the render thread, so the timing feels like a real server. The pretend player comes from system properties:

```sh
./gradlew :desktop:run -Dbrassui.net.user=Steve -Dbrassui.net.op=4
```

| Property | Default | Meaning |
|---|---|---|
| `brassui.net.user` | `local` | the player id handlers see in `ctx.playerId` |
| `brassui.net.op` | `0` | the op level permissions are checked against |

The desktop finds action sets by scanning the classpath for the annotation, so any action set in the demo or your own desktop code is picked up. This makes the desktop app a quick way to try a networked screen: run it, press buttons, change `brassui.net.op` to see the denied states.

## Writing your own transport

A different loader, a test harness, or a web bridge needs its own transport. The local transport is the simplest model to copy:

```kotlin
class InProcessTransport(private val user: String, private val op: Int) : BrassNetTransport {
    private val subs = ConcurrentHashMap<String, CopyOnWriteArrayList<(ByteArray?) -> Unit>>()

    override val name = "in-process"
    override val identity = "$user (op $op)"
    override val local = true

    override fun can(action: BrassAction<*>) =
        if (op >= action.minOpLevel) AuthDecision.Grant else AuthDecision.Deny("requires op level ${action.minOpLevel}")

    override fun sendAction(requestId: Long, actionId: String, data: ByteArray?, reply: (BrassActionResult) -> Unit) {
        BrassNet.dispatch(actionId, data, AuthContext(user, op)).thenAccept { result -> onUiThread { reply(result) } }
    }

    override fun subscribe(stateId: String, onUpdate: (ByteArray?) -> Unit): () -> Unit {
        subs.computeIfAbsent(stateId) { CopyOnWriteArrayList() }.add(onUpdate)
        onUiThread { onUpdate(BrassNet.snapshot(stateId)) }
        return { subs[stateId]?.remove(onUpdate) }
    }

    override fun publish(stateId: String, data: ByteArray?, toPlayer: String?) {
        if (toPlayer != null && toPlayer != user) return
        onUiThread { subs[stateId]?.forEach { it(data) } }
    }

    override fun onUiThread(runnable: Runnable) = MyUi.runOnRenderThread(runnable)
}

BrassNet.bind(InProcessTransport("tester", 4))
BrassActionSets.load("com.example.ShopActions")
```

`BrassNet.snapshot(stateId)` returns the current BSON of a registered `brassValue`, which is what a server-side transport sends on subscribe.

## Useful hooks

| Hook | Side | Use |
|---|---|---|
| `BrassNet.onActionExecuted` | server | audit every executed action with its duration |
| `BrassNet.onPermissionsChanged { }` | client | react when permission decisions arrive |
| `BrassNet.refreshPermissions()` | client | ask for decisions again after a rank change |
| `BrassNet.failPending(code)` | client | fail every waiting request (the NeoForge host does this on logout) |
| `BrassNet.protocolMismatch` | client | true after the server rejected this version |
| `NeoForgeBrassNet.onActionChunkProgress` / `onStateChunkProgress` | client | progress of large transfers |
| `/brassui action <id> <json>` | client, in game | send any action from chat |
