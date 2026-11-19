# Networking: permissions, limits and validation

Every action passes the same checks on the server, in this order, before its handler runs:

1. Protocol version: a client built against a different networking protocol gets `version.mismatch`.
2. The action exists: `action.unknown` otherwise.
3. The action isn't switched off: `action.disabled` (see `BrassNet.disable`).
4. The authorizer allows this player: `denied` with the reason.
5. The player's rate-limit budget has room: `rate.limited`.
6. The input decodes into the action's input type: `action.malformed`.
7. `validate` returns null: otherwise its code is sent back.

Only then does the handler run. The client never makes these decisions; it only mirrors them to grey out buttons.

## Permissions and op levels

Each action has a `permission` string and a `minOpLevel`:

```kotlin
val restock = brassAction<Unit>(
    id = "myshop.restock",
    permission = "myshop.admin.restock",
    minOpLevel = 2,
) { _, _ -> ok() }
```

### On NeoForge

brassui creates one PermissionAPI node per distinct permission string, in the `brassui` namespace, so the node a permission mod sees is:

```
brassui.myshop.admin.restock
```

Its default resolver grants the node when the player's op level is at least `minOpLevel`. With a permission mod installed, the mod's answer wins, so you can give a rank the node without making them op. Several actions can share one permission string (a whole feature behind `myshop.use`); they share the node.

Nodes are gathered in NeoForge's `PermissionGatherEvent`, so a permission mod lists them like any other mod's nodes.

### The authorizer

The check itself is a `BrassAuthorizer`:

```kotlin
fun interface BrassAuthorizer {
    fun check(action: BrassAction<*>, ctx: AuthContext): AuthDecision
}

class AuthContext(val playerId: String?, val opLevel: Int, val roles: Set<String> = emptySet())

sealed interface AuthDecision {
    data object Grant : AuthDecision
    data class Deny(val reason: String) : AuthDecision
}
```

The NeoForge host binds `NeoForgeAuthorizer` (PermissionAPI with the op-level fallback). The desktop binds `BrassAuthorizers.byOpLevel`, which only compares op levels and denies with "requires op level N". A host that binds its own transport passes its own authorizer to `BrassNet.bind(transport, authorizer)`.

### The client mirror

When a client joins, it asks the server for its decision on every registered action and stores them (`BrassNet.applyPermissions`). `BrassNet.can(action)` reads that copy, and `actionButton` uses it to disable itself with the reason as the tooltip. If permissions change while the player is online (a rank change), call `BrassNet.refreshPermissions()` on the client to fetch them again; listeners registered with `BrassNet.onPermissionsChanged` run when new decisions arrive.

```kotlin
when (val d = BrassNet.can(ShopActions.restock)) {
    AuthDecision.Grant -> showAdminTools()
    is AuthDecision.Deny -> hideAdminTools(d.reason)
}
```

The mirror is only for display. A modified client can ignore it, and the server checks every request again.

## Rate limits

```kotlin
class BrassRateLimit(val max: Int, val perSeconds: Long)
```

At most `max` calls per player per action in each `perSeconds` window. The window starts with the first call and resets once `perSeconds` have passed since it started. A call over the budget is refused with `rate.limited` before the input is even decoded. Budgets are per player and per action, and are dropped when the player logs out.

```kotlin
val chat = brassAction<Message>(
    id = "myguild.chat",
    permission = "myguild.chat",
    rateLimit = BrassRateLimit(max = 5, perSeconds = 4),
) { ctx, m -> /* … */ ok() }
```

Pick limits a real player won't hit by clicking fast. A double click is already prevented by `actionButton`, which disables itself while a request is pending.

## Validation

`validate` gets the decoded input and returns an error code, or null to accept it. It runs after the permission and rate-limit checks, before the handler, so the handler can assume good input.

```kotlin
private fun checkTrade(t: Trade): String? = when {
    ITEMS.none { it.id == t.itemId } -> "myshop.unknown"
    t.count !in 1..64 -> "myshop.count"
    else -> null
}

val buy = brassAction<Trade>(id = "myshop.buy", permission = "myshop.use", validate = ::checkTrade) { ctx, t -> /* … */ ok() }
```

Validation can't take arguments for the message. For a message like "Only 3 left", return `err("myshop.stock", left)` from the handler instead.

Treat every input as hostile: check ranges, string lengths and ids against your own data. Never trust a price, a player name or a position sent by the client when the server can look it up.

## Switching actions off

```kotlin
BrassNet.disable("myshop.buy")   // refused with action.disabled
BrassNet.enable("myshop.buy")
BrassNet.isDisabled("myshop.buy")
```

This is server state, useful as a kill switch during maintenance or from an admin action.

## Auditing

`BrassNet.onActionExecuted` is called on the server after every action that reached its handler, with the action id, the player, the result and how long the handler took:

```kotlin
BrassNet.onActionExecuted = { id, player, result, ms ->
    LOGGER.info("{} ran {} -> {} in {} ms", player, id, if (result.ok) "ok" else result.message, ms)
}
```

It runs on whatever thread completed the handler; use `BrassNet.onUiThread` before touching widgets.
