# Forms

`BrassForm` lays out labelled controls in a scrolling column, keeps them aligned, and lets you read the values back by label. Members are on [[API-Layout]].

![form](images/form.png)

```kotlin
class BrassForm(rowGap: Float = BrassWidget.BLEED_BOTTOM + 6f) : UIContainer()
```

A form is a scroll view. Give it the full size of its region and let it scroll; don't put it inside another scroll area.

## Building one

Every builder returns the form, so a whole form is one expression:

```kotlin
val form = BrassForm()
    .addTextField("Server", "survival.example.net", "host or IP")
    .addDropdown("Difficulty", listOf("peaceful" to "Peaceful", "easy" to "Easy", "normal" to "Normal", "hard" to "Hard"), "normal")
    .addToggleRow("Hardcore", false)
    .addSlider("View distance", 2f, 32f, 12f, step = 1f, format = { "${it.toInt()} chunks" })
    .addRow("GUI scale", 18, BrassTabSwitch(listOf("Auto", "1", "2", "3"), equalWidths = true))
    .addTags("Tags", BrassTag("modded", BrassTagStyle.INFO), BrassTag("pvp", BrassTagStyle.ERROR))
    .addButtons(BrassButton("Test connection") { ping() }, BrassButton("Save", BrassAccent.BRASS) { save() })
form.constrain { width = 100.percent(); height = 100.percent() } childOf body
```

| Builder | Lays out |
|---|---|
| `addTextField(label, initial, placeholder, onChange)` | caption above a `BrassTextInput` |
| `addDropdown(label, options, initial, onSelect)` | caption above a `BrassDropdown`; options are id to label pairs |
| `addToggleRow(label, initial, onChange)` | caption and a `BrassToggle` on one 18-pixel row, caption ellipsised so it never runs into the toggle |
| `addSlider(label, min, max, initial, step, format, onChange)` | caption above a `BrassSlider`; `format` turns the value into its label |
| `addField(label, control)` | caption above any control you give it; give the control a height |
| `addRow(label, controlHeight, vararg controls)` | caption above a wrapping row of controls of one height |
| `addTags(label, vararg tags)` | caption above a wrapping row of tags |
| `addButtons(vararg buttons)` | a wrapping row of 20-pixel buttons, no caption |
| `add(component)` | any component as its own row, no caption |

Rows are spaced `rowGap` apart (by default the keycap bleed plus 6), and the caption sits `TIGHT` (4) above its control.

## Reading values back

Controls added by the builders are kept by their caption:

| Call | Returns |
|---|---|
| `text(label)` | a text field's text |
| `flag(label)` | a toggle's state |
| `number(label)` | a slider's value |
| `choice(label)` | a dropdown's selected id |
| `values()` | every builder control as label to value |
| `setValues(map)` | set controls by label, without firing their `onChange` |
| `control<T>(label)` | the control itself, typed |

```kotlin
fun save() {
    config.server = form.text("Server") ?: ""
    config.hardcore = form.flag("Hardcore") ?: false
    config.viewDistance = form.number("View distance")?.toInt() ?: 12
    config.difficulty = form.choice("Difficulty") ?: "normal"
}

form.setValues(mapOf("Server" to config.server, "Hardcore" to config.hardcore))
```

Labels are the keys, so keep them unique within a form.

## Forms in popups

`BrassPopup` has the same builders, because its body is a form:

```kotlin
lateinit var popup: BrassPopup
popup = BrassPopup("New waypoint", modal = true)
    .addTextField("Name", "", "Home")
    .addToggleRow("Show beam", true)
    .addButtons(
        BrassButton("Cancel") { popup.dismiss() },
        BrassButton("Create", BrassAccent.BRASS) { create(popup.text("Name") ?: ""); popup.dismiss() },
    )
popup.showModal(background, 240f, 150f)
```

## Settings screens

A typical settings screen is a nav rail of categories with one form per page and a pinned footer. The full recipe is on [[Layout-Guide]], and the mod settings example on [[Examples]] is a complete one.

```kotlin
pages.page("Video") { root ->
    BrassForm().constrain { width = 100.percent(); height = 100.percent() }.also { it childOf root }
        .addSlider("Render distance", 2f, 32f, 12f, step = 1f, format = { "${it.toInt()} chunks" })
        .addToggleRow("VSync", true)
}
```

## Binding instead of reading

For settings that apply live, bind the controls to `BrassState` values instead of reading the form on save:

```kotlin
val vsync = BrassState(true)
form.addField("VSync", BrassToggle().also { it.bind(vsync) })
vsync.onChange { applyVsync(it) }
```

See [[State-and-Lifecycle]].

## Tips

- Captions are one to three words. Explanations go in a tooltip on the control.
- Put the primary action in a pinned footer outside the form, so it stays visible while the form scrolls.
- A custom control in `addField` needs a height; most controls look right at 18.
- Don't mix hand-placed children into a form. Use `add(component)` for anything that isn't a labelled row.
