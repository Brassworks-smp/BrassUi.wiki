# Networking

The networking module lets a brassui screen run code on the server without writing packets. You declare an action in your mod: an id, a permission, an input type and a handler. brassui finds it at startup on both the client and the dedicated server. When the player presses a button, the client sends the action's id and its input as BSON. The server checks the protocol version, the permission, the rate limit and your validation, runs the handler, and sends back a result. Handlers change shared values, and every screen bound to those values updates.

The same handlers run in process on the desktop app, so a networked screen can be built and tested without starting the game.

![market example](images/example-market.gif)

*The [[Examples]] market: buying and selling through actions, shared stock, a per-player wallet, a refused purchase, and an op-only action shown disabled with its reason.*

## Pages

| Page | What it covers |
|---|---|
| [[Networking-Actions]] | declaring actions, input types, results, async handlers, sending, `actionButton`, timeouts, discovery |
| [[Networking-State]] | `brassValue`, coalescing, `BrassNet.state`, snapshots, per-player state, optimistic updates |
| [[Networking-Permissions]] | permissions, op levels, PermissionAPI nodes, the client mirror, rate limits, validation, kill switches |
| [[Networking-Errors]] | every built-in error code, your own codes, translations and resource packs |
| [[Networking-Wire-Format]] | how values are encoded, the payloads, protocol version, compression, chunking, progress |
| [[Networking-Transports]] | the transport seam, the NeoForge and desktop transports, threading, the audit hook, the test command |
| [[Networking-Recipes]] | complete code for common jobs |
| [[API-Net]] | every class and function in `net.swzo.brass.ui.kit.net` |

## A complete example

Everything below is in one file of your mod. Nothing needs registering.

```kotlin
package com.example.teams

import net.swzo.brass.ui.kit.net.*

@BrassActionSet
object TeamActions : BrassActions {

    data class Rename(val teamId: String, val name: String)

    val teamName = brassValue("example.team.name", "Brassworks")

    init {
        BrassMessages.register("example.name.blank", "The team name can't be empty")
        BrassMessages.register("example.name.long", "Names are at most {0} characters")
    }

    val rename = brassAction<Rename>(
        id = "example.team.rename",
        permission = "example.team.rename",
        minOpLevel = 2,
        rateLimit = BrassRateLimit(max = 5, perSeconds = 10),
        validate = {
            when {
                it.name.isBlank() -> "example.name.blank"
                it.name.length > 24 -> "example.name.long"
                else -> null
            }
        },
    ) { ctx, input ->
        teamName.value = input.name.trim()
        ok()
    }
}
```

And the screen:

```kotlin
class TeamScreen : BrassAppScreen("Team", subtitle = "Brassworks SMP", maxWidth = 300f, maxHeight = 140f) {
    init {
        val name = BrassLabel("…", Colors.UI_TEXT_HOVER)
        val field = BrassTextInput("", "New name")
        val rename = actionButton("Rename", TeamActions.rename, BrassAccent.BRASS) {
            TeamActions.Rename("main", field.text)
        }

        BrassPanel("TEAM").add(
            name,
            field.constrain { height = 18.pixels() },
            rename.constrain { height = 18.pixels() },
        ).constrain { width = 100.percent(); height = 100.percent() } childOf body

        val off = BrassNet.state<String>("example.team.name").onChange { name.text = it ?: "…" }
        body.disposeWith(off)
    }
}
```

What happens when the player presses Rename:

1. `actionButton` disables itself ("Sending…") and calls `BrassNet.send(TeamActions.rename, Rename(...))`.
2. The client encodes the input as BSON and sends a `brassui:action` payload with the protocol version.
3. The server checks the version, finds the action, asks the authorizer (op level 2, or a permission mod), takes one from the player's rate-limit budget, decodes the input and runs `validate`. Any failure here sends an error back without running the handler.
4. The handler runs on the server thread. Setting `teamName.value` publishes the new name to every subscribed client.
5. The reply goes back. The button enables itself again; on a failure it shows the translated message in an error toast.
6. Every screen bound to `example.team.name` gets the new value through `onChange`.

If the player isn't op level 2, the button is disabled before they ever press it, with "requires op level 2" as its tooltip. That comes from the permission mirror the client receives when it joins.

## Rules to remember

- The action-set object needs both the `@BrassActionSet` annotation and the `BrassActions` interface. Without the interface, discovery loads the class and then ignores it.
- The object must be in your mod's own jar. Discovery reads NeoForge's scan data, which only covers mod jars.
- Handlers run on the server. They must not touch client classes or capture UI state; the server runs its own copy of the object.
- Input types are plain data: data classes, strings, numbers, booleans, enums, lists, sets, maps and byte arrays. See [[Networking-Wire-Format]].
- Callbacks you give to `send`, `actionButton` and `onChange` run on the render thread, so they can touch widgets.
- The server decides. The client mirror only greys out buttons; a hacked client still goes through every check on the server.
