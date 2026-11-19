# Networking: state

Actions change things; state is how clients see the result. A server-side value pushes every change to the clients watching it, and gives a client that starts watching late the current value straight away.

## Server side: brassValue

```kotlin
inline fun <reified T : Any> brassValue(id: String, initial: T, coalesceMillis: Long = 0): BrassNetValue<T>
```

Declare values in your action set, or anywhere that runs on the server, and set `.value` from handlers:

```kotlin
@BrassActionSet
object ShopActions : BrassActions {
    data class Stock(val counts: Map<String, Int>)

    val stock = brassValue("myshop.stock", Stock(mapOf("bread" to 64)))
    val open = brassValue("myshop.open", true)

    val buy = brassAction<Buy>(id = "myshop.buy", permission = "myshop.use") { ctx, input ->
        val left = stock.value.counts[input.itemId] ?: 0
        stock.value = Stock(stock.value.counts + (input.itemId to left - input.count))
        ok()
    }
}
```

Setting `value` publishes it, but only when it changed (`==`). That has two consequences:

- Assign a new object. Mutating a list or map inside the current value and assigning the same instance back is not a change, and nothing is sent.
- Data classes compare by content, so assigning an equal value is free.

A registered value also answers snapshot requests: a client that subscribes after the last change receives the current value.

### Coalescing

For values that change many times a second (a timer, a progress counter, a live position), pass `coalesceMillis`:

```kotlin
val progress = brassValue("myshop.restock.progress", 0, coalesceMillis = 250)
```

Every assignment still updates `value` on the server, but at most one update is sent per 250 ms, and it is always the latest value. A loop that updates 20 times a second sends four packets a second.

### Publishing without a brassValue

`ctx.publish(stateId, value)` and `BrassNet.publish(stateId, value, toPlayer = null)` send a value once. These aren't remembered, so a client that subscribes later doesn't get a snapshot. Use them for one-off events and for per-player values.

## Client side: BrassNet.state

```kotlin
val stock = BrassNet.state<ShopActions.Stock>("myshop.stock")
// or BrassNet.state("myshop.stock", ShopActions.Stock::class.java) from Java-style code
```

`BrassNetState<T>` is shared: every caller asking for the same id gets the same object.

| Member | Meaning |
|---|---|
| `current: T?` | the latest value, or null before the first one arrives |
| `onChange(listener): () -> Unit` | calls `listener` now with `current`, then with every update; returns a handle that stops listening |
| `optimistic(value)` | show a value at once, before the server confirms it |
| `revert()` | undo an optimistic value, back to the last value from the server |

The first `onChange` subscribes through the transport; removing the last listener unsubscribes. Listeners run on the render thread, so they can update widgets directly.

Always remove the listener when the screen goes away. `disposeWith` runs a callback when a component is removed:

```kotlin
val off = stock.onChange { s -> table.setRows(rowsFrom(s)) }
body.disposeWith(off)
```

The value type on the client must have the same shape as on the server. Sharing the data class from your action set is the easy way.

## Per-player state

`brassValue` is one value for everyone. For something each player has their own copy of (a wallet, an inbox), keep a map on the server and publish to the player:

```kotlin
private val wallets = ConcurrentHashMap<String, Wallet>()
const val WALLET = "myshop.wallet"

val buy = brassAction<Buy>(id = "myshop.buy", permission = "myshop.use") { ctx, input ->
    val next = charge(ctx.playerId, input)
    wallets[ctx.playerId ?: "local"] = next
    ctx.publishTo(ctx.playerId, WALLET, next)
    ok()
}
```

A value sent with `publishTo` isn't kept for snapshots, so a screen that opens later has nothing to show. Give it an "open" action that publishes the player's current value, and send it when the screen opens:

```kotlin
val open = brassAction<Unit>(id = "myshop.open", permission = "myshop.use") { ctx, _ ->
    ctx.publishTo(ctx.playerId, WALLET, wallets[ctx.playerId ?: "local"] ?: Wallet.START)
    ok()
}

// in the screen:
val wallet = BrassNet.state<Wallet>(ShopActions.WALLET)
body.disposeWith(wallet.onChange { coins.value = it?.coins?.toString() ?: "…" })
BrassNet.send(ShopActions.open, Unit)
```

The market example on [[Examples]] works this way.

## Optimistic updates

For a toggle that should feel instant, change the client's value before the server answers, and undo it if the action fails:

```kotlin
val online = BrassNet.state<Boolean>("myteam.online")

val toggle = actionButton(
    "Toggle online",
    TeamActions.toggleOnline,
    optimistic = { online.current?.let { online.optimistic(!it) } },
    onResult = { if (!it.ok) online.revert() },
) { }
```

When the server's next value arrives it replaces the optimistic one, so a success needs no extra code.

## Choosing ids

State ids are strings shared between server and client. Prefix them with your mod id, and include an instance id when there are several of something: `myteam.42.name`, `mymachine.<pos>.progress`. A state id with nobody subscribed costs nothing.

## What can be sent

Values go through the same BSON codec as action inputs: data classes, strings, numbers, booleans, enums, lists, sets, maps and byte arrays, nested as deep as you like. See [[Networking-Wire-Format]]. Large values are compressed and split automatically.
