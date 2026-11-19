# Networking: errors and messages

A failed action comes back as `BrassActionResult.Failure(code, args)`. The code is a stable string; the text the player sees comes from looking the code up, so the server never decides the client's language.

## Built-in codes

| Code | When | English text |
|---|---|---|
| `action.unknown` | the server has no action with that id (mods differ between client and server) | Unknown action: {0} |
| `denied` | the authorizer refused; `{0}` is its reason | You don't have permission to do that ({0}) |
| `rate.limited` | the player used up the action's rate limit | Too many requests - try again shortly |
| `action.malformed` | the input couldn't be decoded into the action's type | That request could not be understood |
| `action.failed` | the handler threw or its future failed; `{0}` is the exception class | Something went wrong running that action ({0}) |
| `action.disabled` | `BrassNet.disable` switched it off | That action is currently disabled |
| `net.unavailable` | no transport is bound in this host | Networking isn't set up here |
| `send.failed` | sending threw on the client; `{0}` is the exception class | The action could not be sent ({0}) |
| `wire.bad` | the reply couldn't be decoded | The server sent an unreadable reply |
| `timeout` | no reply within the timeout; `{0}` is the seconds | The server took too long to reply after {0}s |
| `no.connection` | the client disconnected while waiting | Not connected to a server |
| `version.mismatch` | client and server run different protocol versions; `{0}` client, `{1}` server | Networking version mismatch: client {0}, server {1} |

After one `version.mismatch`, the client stops sending and answers every `send` with the same error until it reconnects.

## Your own codes

Return any code from `validate` or `err(...)`, and register its text once:

```kotlin
init {
    BrassMessages.register("myshop.stock", "Only {0} left")
    BrassMessages.register("myshop.coins", "You need {0} coins, you have {1}")
}

// in a handler
return@brassAction err("myshop.coins", cost, wallet.coins)
```

`{0}`, `{1}` and so on are replaced by the arguments in order. Arguments are turned into strings with `toString()`.

Prefix your codes with your mod id so they can't collide with built-in ones or other mods'.

## How text is looked up

`BrassMessages.format(code, args)` tries, in order:

1. the translator a platform installed;
2. templates registered with `BrassMessages.register`;
3. the built-in English templates above;
4. the raw code.

`result.message` calls this for you, and it's what `actionButton` shows in its error toast.

### Translating in game

The NeoForge client installs a translator that looks up `brassui.net.error.<code>` in Minecraft's language files, with the arguments as `%s`. brassui ships English keys for every built-in code in `assets/brassui/lang/en_us.json`:

```json
{
  "brassui.net.error.denied": "You don't have permission to do that (%s)",
  "brassui.net.error.rate.limited": "Too many requests - try again shortly"
}
```

So a resource pack or another language file can change any built-in message. Your own codes can be translated the same way: add `brassui.net.error.myshop.stock` to your mod's language files and the translator finds it before the registered English template.

```json
{
  "brassui.net.error.myshop.stock": "Nur noch %s übrig",
  "brassui.net.error.myshop.coins": "Du brauchst %s Münzen, du hast %s"
}
```

### A custom translator

Outside the game, or to use your own localisation system, install a translator. Return null to fall through to the next step:

```kotlin
BrassMessages.translator = BrassMessages.Translator { code, args -> MyI18n.lookup("errors.$code", args) }
```

## Showing errors yourself

`actionButton` toasts failures already. With `BrassNet.send` you decide:

```kotlin
BrassNet.send(ShopActions.buy, trade) { result ->
    if (result.ok) {
        BrassToast.show(background, "Bought ${trade.count}", BrassToast.Type.SUCCESS)
    } else when ((result as BrassActionResult.Failure).code) {
        "myshop.coins" -> coinsStat.tag("LOW", BrassTagStyle.ERROR)
        else -> BrassToast.show(background, result.message, BrassToast.Type.ERROR)
    }
}
```
