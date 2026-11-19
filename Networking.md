# Networking

The networking module is the server half of the toolkit. An action is one declaration written next to the screen that uses it. The same jar discovers it on the client and on a dedicated server, sends its input as BSON, checks permissions before the handler runs, and pushes state changes back to every screen that subscribed. The desktop app runs the same handlers in process, so the whole pipeline works without a game.

## What you get

- Permissions. Every action names a permission (and optionally a minimum op level). The server checks it before the handler runs, and the client keeps a synced copy so an `actionButton` greys itself out with the reason as its tooltip. Permissions go through NeoForge's PermissionAPI, so permission mods work.
- Rate limits and validation. Each action can have a per-player budget (`BrassRateLimit(max, perSeconds)`) and a `validate` hook that rejects bad input with a translated error code before the handler sees it.
- Async handlers. `brassAsyncAction` handlers return a `CompletableFuture`, so slow work never blocks the server thread. The reply goes out when the future completes.
- Pushed state. A `brassValue` sends every change to its subscribers and gives late subscribers the current value. Values that change many times a second can be coalesced to a few pushes.
- Targeted and optimistic updates. Publish to one player instead of everyone, or apply a change on the client straight away; the next real value replaces it, and a failed action rolls it back.
- Large payloads. Payloads are gzipped past 256 bytes and split into 128 KB chunks when they are bigger than that. `BrassNet.send` returns a request id, and the NeoForge transport reports chunk progress (`onActionChunkProgress`, `onStateChunkProgress`) so a screen can show a progress bar for big uploads and downloads.
- Housekeeping. The protocol is versioned (currently 3) and a mismatch fails cleanly, pending requests are cleaned up when a player disconnects, `onActionExecuted` is an audit hook, and `/brassui action <id> <json>` fires any action from chat.

## One declaration, both sides

The action object lives next to the screen, in the same file. The client keeps it so widgets can send it and mirror its permission; the server runs its own copy of the handler. Only the id and the BSON input cross the wire.

```kotlin
@BrassActionSet
object TeamActions {
    val rename = brassAction<RenameTeam>(
        id = "brassui.team.rename",
        permission = "brassui.team.rename",
        minOpLevel = 3,
        rateLimit = BrassRateLimit(max = 5, perSeconds = 10),
        validate = { if (it.name.isBlank()) "demo.name.blank" else null },
    ) { ctx, input ->
        teamName.value = input.name
        ctx.publish("brassui.team.name", input.name)
        ok()
    }
}
```

```kotlin
actionButton("Rename", TeamActions.rename) {
    RenameTeam(teamId, field.text)
}
```

## State, the way screens want it

Server-side values push themselves; clients bind widgets straight to them. A value that changes 20 times a second can coalesce to four pushes; a whisper can target one player.

```kotlin
val teamName = brassValue("brassui.team.name", "Brassworks")
val live = brassValue("brassui.live", 0, coalesceMillis = 250)

// client:
val name = BrassNet.state("brassui.team.name", String::class.java)
name.onChange { label.text = it ?: "" }

// targeted, optimistic:
stateOnline.optimistic(!online)   // instant UI
```

## See it live

The gallery's Networking section runs the whole pipeline on both hosts: rename, op-gated reset, rate-limited spam, a spam kill-switch, an async slow task, a coalesced live ticker, a targeted whisper, an audit log, and the permission mirror. In game, `/brassui action <id> <json>` fires any action from chat.

Error messages go through Minecraft's language files in game, so resource packs can override them. Elsewhere a built-in English catalogue is used, and hosts can override entries.

## Sending without a button

```kotlin
val id = BrassNet.send(TeamActions.rename, RenameTeam(teamId, name)) { result ->
    when (result) {
        is BrassActionResult.Success -> BrassToast.show(background, "Renamed", BrassToast.Type.SUCCESS)
        is BrassActionResult.Failure -> BrassToast.show(background, BrassMessages.format(result.code, result.args), BrassToast.Type.ERROR)
    }
}
```

`BrassNet.can(action)` tells you whether the player may run an action, and `BrassNet.disable(id)` switches one off server-wide.

## Player skins

`BrassSkins` resolves a player name or UUID to a skin through PlayerDB, then Ely.by, then Mojang, caches the result, and gives back the 8 by 8 face with the hat layer on top. `BrassPlayerHead` uses it whenever the game can't draw the head itself.

## Packaging

One jar serves clients and dedicated servers, with no separate server artifact and no registration code. You write the action set object and the `actionButton` line. Action sets are found by scanning mod jars for `@BrassActionSet`, so the object has to live in your mod's own jar.
