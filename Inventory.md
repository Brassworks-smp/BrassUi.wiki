# Inventory grids

Slot grids with drag and drop, for containers, shops and catalogues. Items are drawn through the platform, so these only show real items in game; the desktop draws placeholders. Members are on [[API-Input]].

## BrassInventoryGrid

```kotlin
open class BrassInventoryGrid(
    var columns: Int = 9,
    var rows: Int = 3,
    var slotSize: Float = 18f,
    var gap: Float = 1f,
) : BrassWidget()

data class Slot(val itemId: String, val count: Int = 1)
```

```kotlin
val chest = BrassInventoryGrid(columns = 9, rows = 3)
val player = BrassInventoryGrid(columns = 9, rows = 4)
player.linkTo(chest)

chest.setContents(mapOf(0 to Slot("minecraft:diamond", 3), 4 to Slot("minecraft:bread", 16)))
chest.onChange = { saveChest(chest) }
```

The grid sizes itself from columns, rows, slot size and gap (`contentWidth()`, `contentHeight()`).

### Contents

| Member | Meaning |
|---|---|
| `setSlot(i, slot)`, `slot(i)` | one slot |
| `setContents(map)`, `clear()` | all slots |
| `slotCount` | columns times rows |
| `onChange` | called after any change made by the player |

### Dragging

Grids linked together share one cursor, so a stack can be carried from one to another. Link every grid to the same one:

```kotlin
hotbar.linkTo(inventory)
chest.linkTo(inventory)
```

`linkTo` moves a grid onto the other grid's link; it doesn't merge links. `a.linkTo(b)` followed by `a.linkTo(c)` leaves `a` linked to `c` only.

The player can:

- click to pick up and place a stack, right-click to take half or place one;
- hold a stack and drag across slots to spread it evenly (left button) or one item per slot (right button);
- double-click while holding a stack to gather loose stacks of the same item into it, up to a full stack;
- shift-click to move a stack to the linked grid (`onQuickMove`), shift-double-click to move every stack of that item, and shift-drag to sweep whole rows across;
- release over empty space to drop what they're carrying.

| Hook | Use |
|---|---|
| `canPlace = { index, slot -> }` | refuse an item in a slot (armour slots, a fuel slot) |
| `onDrop = { index, held -> }` | take over a drop onto this grid; return true to handle it yourself |
| `onQuickMove = { from, index -> }` | change what shift-click does |
| `onClick = { index, slot, button -> }` | react to clicks in a grid that isn't interactive |
| `interactive = false` | a display-only grid |

### Looks

| Option | Effect |
|---|---|
| `showCounts` | stack counts |
| `singleStack` | one item per slot |
| `slotTints = mapOf(i to color)` | tint individual slots |
| `highlight = { slot, index -> }` | a soft accent on slots that match, for search results |
| `keycapSlots` | slots drawn as keycaps |
| `showItemTooltips` / `itemTooltip` | the game's item tooltip, or your own lines |
| `card`, `align`, `fillWidth` | the frame and how the grid sits in its box |

## BrassVirtualSlotList

```kotlin
val catalogue = BrassVirtualSlotList(slotSize = 18f, showNames = true)
catalogue.setItems(allItemIds)
catalogue.linkTo(inventory)
```

A one-column list of real slots for catalogues with thousands of items. Only the visible rows are drawn, but every row is a real slot: it can be dragged, it shows tooltips and highlights, and it joins a link like any grid. Use it instead of a painted list whenever the player should drag items out.

## A creative-style picker

```kotlin
val inventory = BrassInventoryGrid(9, 4)
val catalogue = BrassVirtualSlotList()
catalogue.setItems(ITEMS)
catalogue.linkTo(inventory)

val search = BrassSearchField("Search items…") { q ->
    catalogue.highlight = if (q.isBlank()) null else { slot, _ -> slot.itemId.contains(q, ignoreCase = true) }
}
```

## Testing

Run the game (`./gradlew :mod:1.21.1-neoforge:runClient`) and open `/brassui`; the gallery's Items section has linked grids and a catalogue to try.
