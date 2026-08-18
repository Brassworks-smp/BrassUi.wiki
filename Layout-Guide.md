# Layout guide

Most UIs are a `BrassPanel` or two inside a `BrassScrollArea`, with a `BrassFlow` for the rows that wrap. Get those three right and the rest falls into place.

## BrassPanel, the card

A titled, self-contained card with padded content. It never clips its own border, so it is safe flush inside a scroll. `.add()` stacks rows, `.row()` lays a wrapping button row, `BrassPanel.hug()` sizes the card to its tallest child.

```kotlin
BrassPanel("TEAM").add(
    roster,
    BrassLabel("Restrictions"),
).also {
    it.row(18f, editButton, copyButton, deleteButton) // wraps when narrow
}
```

## BrassScrollArea, scroll the body

A scroll view with the scrollbar gutter reserved and the content inset by the keycap bleed, so a card placed flush inside keeps its frame. Reach for it whenever content can be taller than its box, instead of guessing a fixed height.

```kotlin
val list = BrassScrollArea().constrain { /* fill */ } childOf host
list.add(rowA, rowB, rowC)
```

## BrassModal, one dialog

Modal by default, a bleed-safe body so buttons do not clip against the frame, and a `footer(...)` that wraps its buttons. Never hand-roll a popup.

```kotlin
val modal = BrassModal("Rename", width = 220f, height = 120f)
modal.body { host -> field childOf host }
modal.footer(cancelButton, saveButton)
modal.show(root)
```

## Wrap and stacks

`BrassFlow` is flexbox wrap: items flow left to right and drop onto new lines, optionally stretching to fill. `BrassVBox` and `BrassHBox` are the plain stacks for a short, known run. All three reserve the keycap bleed so nothing clips. Prefer the flow for open-ended content, a box for a fixed pair.

## Responsive, BrassBreakpoint

At Minecraft's GUI scales a layout must survive a very wide range of sizes. `BrassBreakpoint` gives size bands and `columns(width, minItem)`, how many cells actually fit, so a grid drops columns instead of clipping when squeezed.

## Forms and lists

`BrassForm` builds a scrolling stack of labelled rows with a chaining API and reads values back. `BrassVirtualList` and `BrassTable` handle long, uniform data without paying to lay out rows off screen.

## The shape of a screen

```
BrassScreen
└─ header row  (title + actions, over a BrassDivider)
└─ BrassScrollArea
   └─ BrassPanel "General"
      ├─ fields (BrassVBox)
      └─ BrassFlow → chips (wrap when narrow)
```

## Pick in one line

- `BrassPanel` for a group of controls that belong together.
- `BrassScrollArea` the moment content can exceed its box.
- `BrassFlow` for any row that might not fit on one line.
- `BrassModal` for anything that interrupts to ask a question.
- `BrassTable` or `BrassVirtualList` for long, uniform data.
