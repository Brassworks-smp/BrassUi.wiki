# Networking

The networking module is the server half of the toolkit. An action is a single declaration written inline next to the screen that uses it. The same single jar discovers it on the client and on a dedicated server, serializes it as BSON, authorizes it before the handler runs, and pushes state changes back to every subscribed screen. The desktop app runs the exact same handlers in process, so the whole pipeline demos without launching a game.

## What you get

- **Authorization baked in.** Every action declares its permission; the server checks it before any handler runs, and the button greys itself out (reason as a tooltip) via the synced permission mirror.
- **Rate limits and validation.** A per-player budget per action, plus a `validate` hook that short-circuits with a translated failure code before the handler is touched.
- **Async handlers.** Handlers return a `CompletableFuture` for slow work, so the server main thread is never blocked; replies send when the future completes.
- **Server-pushed state.** `brassValue` broadcasts every change and snapshots the current value to late subscribers. Coalesce high-frequency values to a few pushes per second.
- **Targeted and optimistic.** Publish to one player instead of the whole server, and apply changes optimistically with reconciliation: the next authoritative value replaces them, or a failed action reverts.
- **Built for the real world.** Protocol versioning, payload compression past 1 KB, connection-lifecycle cleanup, an audit hook, PermissionAPI support, and a `/brassui action` test command.

## One declaration, both sides

The action object lives next to the screen, in the same file. The client keeps it so widgets can send it and mirror its permission; the server runs its own copy of the handler. Only the id and the BSON input cross the wire.

```kotlin
@BrassActionSet
object TeamActions {
    val rename = brassAction<RenameTeam>(
        id = "brassui.team.rename",
        permission = "brassui.team.rename",
        minOpLevel = 3,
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

Error messages translate through Minecraft's language system in game (resource packs can override them) with a built-in English catalog and host-side overrides everywhere else.

## Packaging

One jar serves clients and dedicated servers. No `Dist` splits, no separate server artifact, no host-side registration code. The only thing you write is the action set object and the `actionButton` line.
