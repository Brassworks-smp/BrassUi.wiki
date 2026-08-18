# Dev tools

Every `BrassScreen` ships with a layout inspector and two capture tools. They work the same in game and on desktop, no special build.

## Layout inspector

`Ctrl+Shift+D` docks a panel to the right edge. It shows a perf readout (fps, frame time, painted widgets/quads/components/glyphs), the full UI tree tagged by kind, and details for the selected element. On hover it draws a box model: content blue, padding green, margin orange.

Two header toggles: Outlines shows the box grid on every widget (on by default); Pick is the inspect arrow, next click selects and reveals in the tree.

## Widget capture, the demo browser

Each widget declares a `BrassDemo`; the browser stages it live so you can drive it (open the accordion, drag the slider), then capture. Reach it from the gallery's Demos section, or `/brassui demo <name>` in game.

- `Screenshot` (`Ctrl+S`) writes a PNG of the widget's exact rectangle.
- `Record` (`Ctrl+R`) captures until you stop. A moving run becomes a GIF, a still one a PNG.

It reads straight off the framebuffer, so clipped widgets come out right.

## Showcase capture, a whole screen

`Ctrl+Shift+S` on any screen (or right-click the gallery, Capture showcase) writes a transparent PNG of just the brassui pixels, background dropped. The GUI leaves no usable alpha, so it is not a colour key: the UI is repainted over black and over white in one frame, and the difference recovers true per-pixel alpha. Clean corners and shadow, no fringe.

Point either capture at a folder and the files land where you want:

```
-Dbrassui.shots.dir=/path/to/shots
```
