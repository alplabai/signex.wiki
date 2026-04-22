# Quick Start

Five minutes from first launch to first edit. This guide assumes you've
already [installed](Installation) Signex.

## 1. Launch Signex

From the Start menu (Windows), Applications (macOS), or your app launcher
(Linux). First launch shows an empty workspace with the Altium Dark theme.

## 2. Open a KiCad project

Three ways:

- **File → Open Project** → pick a `.kicad_pro` file.
- **Drag and drop** a `.kicad_sch`, `.kicad_pcb`, or `.kicad_pro` onto the
  Signex window.
- **Double-click** a KiCad file in your file manager (if you installed via
  the Windows installer or macOS DMG, associations are set up for you).

Signex opens the root sheet on a tab and shows any hierarchical sheets as
clickable blocks. If you don't have a KiCad project handy, clone the
[KiCad official demo repo](https://gitlab.com/kicad/code/kicad-testing-files)
and open anything under `demos/`.

## 3. Pan and zoom

| Action | Gesture |
|---|---|
| Pan | Middle-mouse drag, or hold `Shift` + left-drag |
| Zoom | Scroll wheel (cursor-centred) |
| Zoom to fit | `Home` |
| Zoom to selection | `Z` then `S` |

The grid is infinite; pan as far as you want. Snap defaults to 50 mil
(1.27 mm) — change it in **View → Grid**.

## 4. Make your first edit

Try these in order:

**Select and move a component:**
1. Click any component (a resistor, capacitor, IC).
2. Drag it — wires auto-rubber-band along with it.
3. Press `Space` while dragging to rotate.

**Place a new wire:**
1. Press `W` (or click the Wire button in the Active Bar).
2. Click to start, click to turn, double-click or `Esc` to finish.

**Place a component:**
1. Press `P`. The Place Component dialog opens.
2. Search for `R` (resistor). Click one, click on the canvas to drop it.
3. Press `Space` to rotate before placing; `Esc` when done.

**Undo / redo** — `Ctrl+Z` / `Ctrl+Shift+Z`. Signex keeps 100 levels of
history per document.

## 5. Save

`Ctrl+S` writes back to the same KiCad file. Signex preserves the KiCad
S-expression format and round-trips losslessly — the saved file will diff
cleanly against the original when you haven't edited anything.

## 6. What to try next

- **[Schematic Editing](Schematic-Editing)** — selection modes, copy/paste,
  in-place text editing, the full drag-move story.
- **[Placement Tools](Placement-Tools)** — drawing lines / rectangles /
  circles / arcs / polygons, bus and label placement, hierarchical sheets.
- **[ERC and Validation](ERC-and-Validation)** — press `F8` to run the
  electrical rule checker and see what Signex catches.
- **[Multi-window Editing](Multi-window-Editing)** — drag a tab out of the
  tab bar to edit it in a separate OS window.
- **[Keyboard Shortcuts](Keyboard-Shortcuts)** — the complete reference.

## Common first-time gotchas

- **"I can't see anything"** — press `Home` to zoom-to-fit. New projects
  sometimes open far from the origin.
- **"My theme changed"** — **Preferences → Themes**, switch back to Altium
  Dark or pick any of the other five built-ins.
- **"Shortcuts don't work"** — click on the canvas first to give it
  keyboard focus. Shortcuts route to the focused document, not panels.
- **"Text editing is stuck"** — press `Esc` or click outside the text
  field.
