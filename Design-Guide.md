# Design guide

Follow these seven and a new screen looks like it belongs.

## 1. Keycaps on ink

Every control is a raised keycap: a flat fill, a one-pixel inner border, a near-black outer ring, and a bottom lip, on a near-black ink surface. The render, the hover lift, and the entrance cascade come from the `BrassWidget` base for free. You never draw them.

Colour comes from `BrassAccent`: `DEFAULT` for neutral, `BRASS` or `NICE` for a call to action, `DANGER` for destructive. Reach for an accent, never a raw colour.

## 2. Split every page

A screen is a fixed header over a scrolling body, never one long scroll. Title and page actions in a header band with a `BrassDivider` under it; content below in a `BrassScrollArea`.

## 3. Group into cards

Nothing sits directly on the background. Related controls live in a `BrassPanel`, so a screen reads as regions. One concern per panel; a second unrelated thing is a second panel.

```kotlin
BrassPanel("SERVER").add(
    BrassTextInput("", "address"),
    BrassButton("Connect", BrassAccent.BRASS) { connect() },
) childOf parent
```

## 4. Wrap by default

Any row of more than a couple of things is a `BrassFlow`, which reflows before it overflows. `BrassPanel.row(...)` lays a wrapping button row for you. A single non-wrapping line is the deliberate exception.

## 5. Colour by role, never by literal

Read colours from `Colors`: `UI_INNER_BG`, `UI_TEXT`, `UI_TEXT_DARK`, `UI_ACCENT`, `UI_INNER_BORDER`, never a `java.awt.Color` literal. That is what makes a theme swap retint the whole UI at once.

A colour captured once into a field will not follow a theme change. Hold the role and resolve it each frame.

## 6. Spacing from the scale

Pad and gap from `BrassSpacing`: `PAD` inside a card, `GAP` between cards, the same number so the rhythm is even. `BrassPanel` applies it already. Do not invent magic numbers.

## 7. Motion is short and shared

Do not invent animations. The base widget fades and rises a screenful in on a short diagonal cascade, keycaps lift on hover and sink on press, frames animate open and closed. One clock runs it all, so the UI moves as one.

## The five-second check

- Split page, header over a scroll area?
- Every control group in a `BrassPanel`?
- Multi-item rows `BrassFlow`?
- Colours are `Colors` roles, no literals?
- Accents via `BrassAccent`, spacing via `BrassSpacing`?
