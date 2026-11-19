# Networking: the wire format

What actually crosses the connection, for when you need to know what can be sent, how big it can be, or why a value didn't arrive.

## Values are BSON

Action inputs, state values and replies are encoded with `BrassBson`, a reflective BSON codec. BSON is a typed binary format: numbers stay numbers and byte arrays travel as raw bytes, with no text escaping. The node editor's save format uses the same codec.

### What can be encoded

| Kotlin value | Encoded as | Decoded back as |
|---|---|---|
| `null` | BSON null | `null` (null fields are skipped when encoding an object) |
| `Boolean` | boolean | `Boolean` |
| `Byte`, `Short`, `Int` | int32 | the declared numeric type |
| `Long` | int64 | `Long` |
| `Float`, `Double` | double | the declared numeric type |
| `BigInteger`, `BigDecimal` | int64 or double | the declared type |
| `Char`, `String` | string | `Char`, `String` |
| enum | its `name` | the enum constant |
| `ByteArray` | binary | `ByteArray` |
| `List`, `Set`, `Collection`, arrays | array | the declared collection, element types from generics |
| `Map` | document, keys turned into strings | the declared map, key and value types from generics |
| any other object | document of its declared fields | an instance of the declared class |

Objects are encoded field by field (every declared field, including private and inherited ones; `static`, `@Transient` and synthetic fields are skipped), and decoded by allocating the class without calling a constructor (the same trick Gson uses). Kotlin data classes don't need a no-argument constructor or default values.

Rules that follow from that:

- Use the same class on both sides. Field names are the keys.
- Generic field types are honoured: a `Map<String, Int>` or a `List<Trade>` field decodes into the right element types.
- A field typed `Any` or `Number` decodes into the natural type: `Int`, `Long`, `Double`, `String`, `Boolean`, `List`, `Map` or `ByteArray`.
- A field that is missing from the bytes keeps the JVM default: null for objects (even if the Kotlin type is non-null), 0 for numbers, false for booleans. Default values in the constructor are not applied. Give new fields nullable types or check them, so an old client doesn't trip a new server.
- Don't send classes from the game (`ItemStack`, `BlockPos`). Send ids and numbers, and look things up on the other side.

```kotlin
data class Order(
    val items: List<Line>,
    val note: String? = null,
    val priority: Priority = Priority.NORMAL,
    val attachment: ByteArray? = null,
)
data class Line(val itemId: String, val count: Int)
enum class Priority { LOW, NORMAL, HIGH }
```

`BrassBson.toBytes(value)` and `BrassBson.fromBytes(bytes, Type::class.java)` are public if you want the codec for your own files. A top-level value is wrapped as `{ "v": value }` so scalars and nulls are valid documents.

A success payload from `ok(value)` is the one exception: it travels as a JSON string (Gson), and `payloadAs` decodes it with Gson.

## The payloads

On NeoForge, brassui registers six custom payloads in the `brassui` namespace on both sides:

| Payload | Direction | Carries |
|---|---|---|
| `brassui:action` | client → server | request id, protocol version, action id, input bytes, chunk index and count |
| `brassui:reply` | server → client | request id, result bytes |
| `brassui:subscribe` | client → server | a state id to subscribe to |
| `brassui:state` | server → client | state id, value bytes, chunk index and count, transfer id |
| `brassui:perms_request` | client → server | nothing; asks for permission decisions |
| `brassui:perms` | server → client | every action id mapped to "grant" or "deny:<reason>" |

Your mod registers none of these. The payload handlers move work onto the server or client thread before anything else happens.

## Protocol version

`BrassNet.PROTOCOL_VERSION` is 3. Every action payload carries it, and the server answers a different version with `version.mismatch` instead of trying to read the bytes. Version 3 is the switch from JSON text to BSON bytes; version 2 added chunking.

## Compression

Every body has a one-byte flag in front: 0 for raw, 1 for gzip. Bodies of 256 bytes or more (`BrassJson.COMPRESS_THRESHOLD`) are gzipped. Small values travel raw because compression would make them bigger.

## Chunking

NeoForge custom payloads top out around 1 MB. Values larger than 128 KB (`BrassChunking.CHUNK_BYTES`) are split before compression and sent as numbered chunks sharing a transfer identity, then joined on the other side before anything decodes them.

| Setting | Value |
|---|---|
| chunk size | 128 KB of raw BSON (a few KB once compressed) |
| largest joined value | 64 MB (`BrassChunking.MAX_TOTAL_BYTES`); larger transfers are dropped |
| chunks per batch | 3, with 50 ms between batches, so a big transfer never floods one tick |
| expiry | a half-received transfer is dropped after 15 s without a new chunk |

Uploads (large action inputs) and downloads (large state values) are both chunked. You don't do anything to enable it.

### Progress for large transfers

The NeoForge host reports progress so a screen can show it:

```kotlin
NeoForgeBrassNet.onActionChunkProgress = { requestId, sent, total ->
    if (requestId == saveRequest) saveBar.progress = sent / total.toFloat()
}
NeoForgeBrassNet.onStateChunkProgress = { stateId, received, total ->
    if (stateId == "mymachine.graph") loadBar.progress = received / total.toFloat()
}

saveRequest = BrassNet.send(MachineActions.save, SaveGraph(machineId, editor.saveBson()))
```

Upload progress is called on the client thread as each batch goes out; download progress on the client thread as each chunk lands. Both are only called for chunked transfers.

## Size advice

- Most actions and states are tiny; don't worry about them.
- For big data that changes a little at a time, send the change, not the whole thing.
- Prefer byte arrays for blobs (a saved graph, an image) over lists of numbers.
