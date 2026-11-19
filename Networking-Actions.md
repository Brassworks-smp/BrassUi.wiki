# Networking: actions

An action is a named request from a client to the server: an id, the permission it needs, the type of its input, and the handler that runs on the server. This page covers declaring, sending and answering them. Start at [[Networking]] for the overview.

## Declaring an action set

```kotlin
@BrassActionSet
object ShopActions : BrassActions {
    data class Buy(val itemId: String, val count: Int)

    val buy = brassAction<Buy>(
        id = "myshop.buy",
        permission = "myshop.use",
    ) { ctx, input ->
        // runs on the server
        ok()
    }
}
```

The object is found and loaded on both sides at startup:

- In game, NeoForge's scan data is searched for classes annotated `@BrassActionSet`, on the client and on a dedicated server. Loading the object runs its initialisers, and each `brassAction(...)` call registers itself in `BrassNet.registry`.
- On the desktop app, the classpath is scanned for the same annotation.

Requirements:

| Requirement | Why |
|---|---|
| `@BrassActionSet` on the object | discovery looks for the annotation |
| `: BrassActions` on the object | `BrassActionSets.load` ignores classes that don't implement it |
| an `object`, or a class with a no-argument constructor | discovery needs an instance to trigger the initialisers |
| in your mod's jar | NeoForge's scan data only covers mod jars |
| plain code in handlers | the server runs its own copy, so a handler must not reference client classes or screens |

Registration is idempotent and the first registration of an id wins. Two different actions with the same id is a mistake: the second is silently ignored. Prefix ids with your mod id.

You can also register by hand with `BrassActionSets.load("com.example.ShopActions")`, which is what discovery calls.

## brassAction and brassAsyncAction

```kotlin
inline fun <reified T : Any> brassAction(
    id: String,
    permission: String,
    minOpLevel: Int = 0,
    rateLimit: BrassRateLimit? = null,
    noinline validate: (T) -> String? = { null },
    noinline handler: (BrassActionContext, T) -> BrassActionResult,
): BrassAction<T>

inline fun <reified T : Any> brassAsyncAction(
    id: String,
    permission: String,
    minOpLevel: Int = 0,
    rateLimit: BrassRateLimit? = null,
    noinline validate: (T) -> String? = { null },
    noinline handler: (BrassActionContext, T) -> CompletableFuture<BrassActionResult>,
): BrassAction<T>
```

| Parameter | Meaning |
|---|---|
| `id` | unique id sent over the wire, for example `myshop.buy` |
| `permission` | the permission string; on NeoForge it becomes the PermissionAPI node `brassui.<permission>` (see [[Networking-Permissions]]) |
| `minOpLevel` | the op level needed when no permission mod decides; 0 means everyone |
| `rateLimit` | `BrassRateLimit(max, perSeconds)`: at most `max` calls per player in any `perSeconds` window |
| `validate` | returns an error code to reject the input, or null to accept it; runs before the handler |
| `handler` | the server-side code; gets a `BrassActionContext` and the decoded input |

`T` is the input type. Use `Unit` for an action that takes no input; nothing is sent for it.

### The handler context

```kotlin
class BrassActionContext(val playerId: String?, val opLevel: Int) {
    fun publish(stateId: String, value: Any?)
    fun publishTo(playerId: String?, stateId: String, value: Any?)
}
```

`playerId` is the sender's UUID as a string on NeoForge, and the `-Dbrassui.net.user` name on the desktop. Use it to look up the `ServerPlayer` in your own code:

```kotlin
val player = ServerLifecycleHooks.getCurrentServer()?.playerList?.getPlayer(UUID.fromString(ctx.playerId))
```

`publish` sends a value to everyone subscribed to a state id; `publishTo` sends it to one player. See [[Networking-State]].

### Synchronous handlers

A `brassAction` handler runs on the server thread and returns its result directly. It can touch the world, players and your mod's data the same way any server code does. Exceptions are caught and turned into an `action.failed` reply; they never crash the server.

### Asynchronous handlers

For slow work (files, databases, web requests), use `brassAsyncAction` and return a `CompletableFuture`. The server thread isn't blocked, and the reply goes out when the future completes. Hop back to the server thread before touching the world.

```kotlin
val export = brassAsyncAction<Unit>(
    id = "myshop.export",
    permission = "myshop.admin",
    minOpLevel = 3,
) { ctx, _ ->
    CompletableFuture.supplyAsync {
        val csv = Ledger.toCsv()
        Files.writeString(Path.of("config/myshop/ledger.csv"), csv)
        ok(csv.lines().size)
    }
}
```

A future that completes exceptionally becomes `action.failed` with the exception's class name and message.

## Results

```kotlin
ok()                       // success, no payload
ok(value)                  // success with a payload, sent as JSON
err("myshop.stock")        // failure with a code
err("myshop.coins", 40, 12) // failure with arguments, used as {0}, {1} in the message
```

`BrassActionResult` is a sealed interface with two cases:

| Case | Fields |
|---|---|
| `Success(payload: String?)` | `ok == true`, `message == "ok"`, `payload` is the JSON of the value you passed to `ok(value)` |
| `Failure(code: String, args: List<String>)` | `ok == false`, `message` is the translated text for the code |

Read a success payload back with `payloadAs`:

```kotlin
BrassNet.send(ShopActions.buy, Buy("bread", 3)) { result ->
    val coinsLeft = result.payloadAs(Int::class.javaObjectType)
}
```

Error codes, their messages and translations are on [[Networking-Errors]].

## Sending from a button: actionButton

```kotlin
fun <T : Any> actionButton(
    label: String,
    action: BrassAction<T>,
    accent: BrassAccent = BrassAccent.DEFAULT,
    optimistic: (() -> Unit)? = null,
    onResult: (BrassActionResult) -> Unit = {},
    input: () -> T,
): BrassButton
```

It returns an ordinary `BrassButton` that:

- disables itself with the server's reason when the player isn't allowed (the permission mirror), and re-enables when permissions change;
- builds the input with `input()` when pressed, so it always sends current field values;
- disables itself ("Sending…") until the reply arrives, so a double click sends once;
- runs `optimistic` before sending, for instant feedback (see [[Networking-State]]);
- shows an error toast with the translated message when the action fails;
- calls `onResult` with the result either way.

```kotlin
val buy = actionButton("Buy", ShopActions.buy, BrassAccent.BRASS,
    onResult = { if (it.ok) BrassToast.show(background, "Bought", BrassToast.Type.SUCCESS) },
) { ShopActions.Buy(selected.id, count.value.toInt()) }
```

The permission listener removes itself once the button leaves the screen, so buttons don't leak.

## Sending from code: BrassNet.send

```kotlin
fun <T : Any> send(
    action: BrassAction<T>,
    input: T,
    timeoutMillis: Long = BrassNet.DEFAULT_TIMEOUT_MILLIS, // 20 000
    onResult: (BrassActionResult) -> Unit = {},
): Long
```

`onResult` always runs exactly once, on the render thread:

| Situation | Result |
|---|---|
| the server replied | the handler's result, or the check that refused it |
| no transport is bound (no networking in this host) | `net.unavailable`, at once |
| the server already rejected this client's protocol version | `version.mismatch`, at once |
| no reply within `timeoutMillis` | `timeout`; a reply arriving later is ignored |
| the client disconnected | `no.connection` |
| sending threw | `send.failed` with the exception's class name |

The return value is the request id (or -1 when nothing was sent), which matches the ids in the chunk progress hook for large uploads ([[Networking-Wire-Format]]). Pass `timeoutMillis = 0` for no timeout.

## Turning actions off

`BrassNet.disable("myshop.buy")` makes the server refuse that action with `action.disabled` until `BrassNet.enable(...)`. Use it as a kill switch from an admin command or another action. `BrassNet.isDisabled(id)` reads it.

## Testing an action from chat

In game, `/brassui action <id> <json>` sends any registered action with a JSON input and prints the result:

```
/brassui action myshop.buy {"itemId":"bread","count":3}
/brassui action myshop.export {}
```

## Checklist

- Ids and permission strings start with your mod id.
- Input types are data classes of plain values.
- Validation rejects bad input with a code; the handler can assume valid input.
- Slow work goes in `brassAsyncAction`.
- Handlers publish what changed instead of returning large payloads.
