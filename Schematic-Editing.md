# Schematic Editing

This is the bread-and-butter guide: selecting things, moving them, editing
their properties, and saving your work. If you've used Altium Designer,
most of this will already feel right.

Shortcuts below are the **Altium profile** defaults (the shipped default).
Bindings are user-configurable — see [Keyboard Shortcuts](Keyboard-Shortcuts).

## Selection

**Click to select.** Clicking a component, wire, label, or any other
object selects just that one thing. Clicking empty space clears the
selection.

**Box select.** Click and drag from an empty area — Signex draws a
selection rectangle. Everything inside (by default) gets selected when
you release.

**Lasso select.** Arm it from **Active Bar → Select Mode → Lasso Select**.
The first click anchors the start, the cursor path auto-samples vertices as
you trace, and a second click closes the polygon and commits. `Enter` also
commits; `Esc` or right-click cancels. The polygon needs at least three
vertices to select anything.

**Selection mode.** Box selection defaults to *Inside* — an object must fall
entirely within the rectangle. Other modes exist internally, but the command
that cycles them has no default key bound in either shipped profile. See
[Selection and Filter](Selection-and-Filter).

**Selection Filter.** The Active Bar's **Filter** dropdown disables whole
classes of objects — untick "Wires" and you can box-select inside a dense
net area without accidentally grabbing the wiring. See
[Selection and Filter](Selection-and-Filter).

**Selection memory.** `Ctrl+1` … `Ctrl+8` store the current selection in a
slot; `Alt+1` … `Alt+8` recall it.

## Moving and Transforming

**Drag** any selection with the mouse. Drop by releasing the mouse button.

**Rotate and mirror** (Altium profile):

| Key | Action |
|---|---|
| `Space` | Rotate 90° |
| `X` | Mirror horizontally |
| `Y` | Mirror vertically |

> **Rotate and mirror only act on a single selected symbol.** If the
> selection is empty, holds more than one item, or holds anything that isn't
> a symbol (a wire, a label, a drawing), these keys do nothing. Group
> rotation is not implemented.

`Shift+Space` is bound to "rotate clockwise" but currently performs the same
90° rotation as `Space`.

**Precision move.** For moving a selection by an exact amount, use
**Active Bar → Move Selection by X, Y…**. It opens a dialog taking a
numeric ΔX / ΔY — a *relative* offset applied to every selected item, not
an absolute coordinate. A selection is required; a zero offset does
nothing.

## Copy / Paste / Duplicate

- `Ctrl+C` → copy selection to clipboard.
- `Ctrl+V` → paste.
- `Ctrl+X` → cut (copy + delete).
- `Ctrl+D` → duplicate.
- `Ctrl+Shift+V` → Smart Paste.

## Undo / Redo

`Ctrl+Z` / `Ctrl+Y`. Signex keeps **100 levels per document** — the undo
stack trims its oldest entry past that depth. Recording a new action after
an undo discards the redo history.

> Redo is `Ctrl+Y`. `Ctrl+Shift+Z` is not bound.

## Editing Properties

**Double-click** a label or text note to edit it **in place** on the canvas —
the text becomes directly editable where it sits. Signex shows you the
visible form of the text (e.g. `/OE`), not its escaped storage form.

> The `F2` binding ("in-place edit selected text") is declared in the Altium
> profile but is **not wired** — double-click is the way in.

**Properties panel.** Shows the editable fields for the selected object.
See [Properties Panel](Properties-Panel) for the per-object reference.

## Delete

`Del` removes the selection. `Backspace` does the same in the Altium
profile.

## Saving

`Ctrl+S` writes the document back in Signex's **native format**. Schematics
are `.snxsch` — a TOML envelope with the bulk objects in TSV blocks, so the
file stays line-diffable in git. The project file is `.snxprj`, which uses
its own separate JSON format.

Signex reads and writes **only** its own `.snx*` formats. It does not open or
save KiCad files.

**Migrating from KiCad?** The optional
[signex-kicad-import](https://github.com/alplabai/signex-kicad-import)
companion (GPL-3.0-or-later, distributed independently of Signex) converts
`.kicad_sch` / `.kicad_pcb` / `.kicad_pro` into native `.snx*` files, **one
way**. Run it once against your project, then open the resulting `.snxprj`.
There is no round-trip back to KiCad.

Saves are crash-safe: documents are written through an atomic write with
`fsync`, so an interrupted save cannot leave a half-written file behind.

See [File Formats](File-Formats).

## Sheet Navigation

To enter a child sheet, **double-click** the hierarchical sheet block on
the canvas. The child opens as a tab — or, if it is already open, that tab
is focused rather than reopened.

See [Hierarchical Sheets](Hierarchical-Sheets) for sheet-pin handling,
parent/child net matching, and the cross-sheet ERC story.

Connectivity — including cross-sheet stitching — comes from one shared
netlist derivation (the `signex-net` contract added in v0.14), so ERC, the
exporter, and the rest of the app all agree on what is connected to what.

## What's next

- **[Placement Tools](Placement-Tools)** — wire, bus, label, component
  placement + the drawing tools (line, rect, circle, arc, polygon).
- **[Selection and Filter](Selection-and-Filter)** — selection modes and
  the filter, in depth.
- **[ERC and Validation](ERC-and-Validation)** — checking your design.
