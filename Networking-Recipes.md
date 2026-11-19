# Networking recipes

Complete code for common jobs. Each one is an action set (server side) plus the screen code that uses it.

## A toggle everyone sees

```kotlin
@BrassActionSet
object GateActions : BrassActions {
    val open = brassValue("mytown.gate.open", false)

    val toggle = brassAction<Unit>(id = "mytown.gate.toggle", permission = "mytown.gate", minOpLevel = 1) { _, _ ->
        open.value = !open.value
        ok()
    }
}
```

```kotlin
val state = BrassNet.state<Boolean>("mytown.gate.open")
val label = BrassLabel("…")
val key = actionButton(
    "Toggle gate", GateActions.toggle,
    optimistic = { state.current?.let { state.optimistic(!it) } },
    onResult = { if (!it.ok) state.revert() },
) { }
body.disposeWith(state.onChange { label.text = if (it == true) "Open" else "Closed" })
```

## A form that saves to the server

```kotlin
@BrassActionSet
object ProfileActions : BrassActions {
    data class Profile(val nickname: String, val bio: String, val public: Boolean)

    private val profiles = ConcurrentHashMap<String, Profile>()
    const val MINE = "myprofile.mine"

    init { BrassMessages.register("myprofile.nick", "Nicknames are 3 to 16 letters") }

    val load = brassAction<Unit>(id = "myprofile.load", permission = "myprofile.use") { ctx, _ ->
        ctx.publishTo(ctx.playerId, MINE, profiles[ctx.playerId] ?: Profile("", "", true))
        ok()
    }

    val save = brassAction<Profile>(
        id = "myprofile.save",
        permission = "myprofile.use",
        rateLimit = BrassRateLimit(max = 3, perSeconds = 10),
        validate = { if (it.nickname.length !in 3..16) "myprofile.nick" else null },
    ) { ctx, p ->
        profiles[ctx.playerId ?: "local"] = p
        ctx.publishTo(ctx.playerId, MINE, p)
        ok()
    }
}
```

```kotlin
class ProfileScreen : BrassAppScreen("Profile", maxWidth = 300f, maxHeight = 220f) {
    init {
        val form = BrassForm()
            .addTextField("Nickname", "")
            .addTextField("Bio", "")
            .addToggleRow("Public profile", true)
        val footer = UIContainer().constrain {
            y = 0.pixels(alignOpposite = true); width = 100.percent(); height = 22.pixels()
        } childOf body
        val save = actionButton("Save", ProfileActions.save, BrassAccent.BRASS,
            onResult = { if (it.ok) BrassToast.show(background, "Saved", BrassToast.Type.SUCCESS) },
        ) {
            ProfileActions.Profile(form.text("Nickname") ?: "", form.text("Bio") ?: "", form.flag("Public profile") ?: true)
        }
        save.constrain { x = 0.pixels(alignOpposite = true); width = 70.pixels(); height = 18.pixels() } childOf footer
        form.constrain { width = 100.percent(); height = BrassLayout.fillAbove(footer) } childOf body

        val mine = BrassNet.state<ProfileActions.Profile>(ProfileActions.MINE)
        body.disposeWith(mine.onChange { p ->
            if (p != null) form.setValues(mapOf("Nickname" to p.nickname, "Bio" to p.bio, "Public profile" to p.public))
        })
        BrassNet.send(ProfileActions.load, Unit)
    }
}
```

## A slow job with progress

```kotlin
@BrassActionSet
object BackupActions : BrassActions {
    val progress = brassValue("mybackup.progress", 0f, coalesceMillis = 200)
    val running = brassValue("mybackup.running", false)

    val start = brassAsyncAction<Unit>(id = "mybackup.start", permission = "mybackup.run", minOpLevel = 3) { _, _ ->
        if (running.value) return@brassAsyncAction CompletableFuture.completedFuture(err("mybackup.busy"))
        running.value = true
        CompletableFuture.supplyAsync {
            val files = Backup.list()
            files.forEachIndexed { i, f ->
                Backup.copy(f)
                progress.value = (i + 1) / files.size.toFloat()
            }
            running.value = false
            ok(files.size)
        }
    }
}
```

```kotlin
val bar = BrassProgressBar("Backup")
body.disposeWith(BrassNet.state<Float>("mybackup.progress").onChange { bar.progress = it ?: 0f })
val run = actionButton("Back up now", BackupActions.start, BrassAccent.BRASS) { }
body.disposeWith(BrassNet.state<Boolean>("mybackup.running").onChange { if (it == true) run.disable("Running…") else run.enable() })
```

## A private message to one player

```kotlin
data class Ping(val to: String, val text: String)

val ping = brassAction<Ping>(
    id = "mychat.ping",
    permission = "mychat.ping",
    rateLimit = BrassRateLimit(5, 10),
    validate = { if (it.text.isBlank() || it.text.length > 120) "mychat.text" else null },
) { ctx, p ->
    val target = ServerLifecycleHooks.getCurrentServer()?.playerList?.getPlayerByName(p.to)
        ?: return@brassAction err("mychat.offline", p.to)
    ctx.publishTo(target.uuid.toString(), "mychat.inbox", Inbox(from = ctx.playerId ?: "?", text = p.text))
    ok()
}
```

The receiving client listens on `mychat.inbox` and shows a toast for each message.

## Admin-only tools

```kotlin
val wipe = brassAction<Unit>(id = "myshop.admin.wipe", permission = "myshop.admin", minOpLevel = 4) { _, _ -> ok() }

val adminTools = BrassPanel("ADMIN")
when (BrassNet.can(ShopActions.wipe)) {
    AuthDecision.Grant -> adminTools.add(actionButton("Wipe shop", ShopActions.wipe, BrassAccent.DANGER) { })
    is AuthDecision.Deny -> adminTools.hide()
}
```

Hiding a tool the player can't use is a choice; leaving the button in place shows the reason in its tooltip. Either way, the server refuses the action for players without the permission.

## Saving a large blob

```kotlin
data class SaveGraph(val machineId: String, val graph: ByteArray)

val saveGraph = brassAction<SaveGraph>(id = "mymachine.save", permission = "mymachine.edit") { ctx, s ->
    Machines.get(s.machineId)?.load(s.graph) ?: return@brassAction err("mymachine.gone")
    ok()
}

var request = -1L
NeoForgeBrassNet.onActionChunkProgress = { id, sent, total -> if (id == request) saving.progress = sent / total.toFloat() }
request = BrassNet.send(MachineActions.saveGraph, SaveGraph(machineId, editor.saveBson())) { r ->
    if (r.ok) BrassToast.show(background, "Saved", BrassToast.Type.SUCCESS)
}
```

Anything over 128 KB is chunked on its way to the server; the progress hook shows how far it got.

## The full market example

[[Examples]] has the complete, recorded market screen: buy and sell actions with validation and rate limits, shared stock as a `brassValue`, a per-player wallet loaded on open, an async op-only restock, error codes with their own messages, and a custom widget showing stock.
