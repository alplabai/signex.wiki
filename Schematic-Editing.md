# Schematic Editing

This is the bread-and-butter guide: selecting things, moving them, editing
their properties, and saving your work. If you've used Altium Designer,
most of this will already feel right.

## Selection

**Click to select.** Clicking a component, wire, label, or any other
object selects just that one thing. Clicking empty space clears the
selection.

**Ctrl+click to add/remove.** Build up a multi-object selection by
holding `Ctrl` while clicking.

**Box select.** Click and drag from an empty area — Signex draws a
selection rectangle. Everything inside (by default) gets selected when
you release.

**Lasso select.** Press `S` to enter lasso mode, then draw a freehand
shape around the objects you want. Release to commit.

**Selection mode.** Press `Shift+S` to cycle between three modes:

| Mode | What gets selected |
|---|---|
| Inside | Only objects fully inside the box/lasso |
| Outside | Only objects entirely outside (inverse) |
| Touching | Objects that overlap with or touch the edge |

The active mode is shown in the status bar and on the selection overlay.

**Selection Filter.** The Selection Filter panel lets you disable whole
classes of objects — untick "Wires" and you can box-select inside a dense
net area without accidentally grabbing the wiring. See
[Selection and Filter](Selection-and-Filter).

## Moving and Transforming

**Drag** any selection with the mouse. Connected wires rubber-band — they
follow the symbol's pins even while you're mid-drag. Drop by releasing
the mouse button; press `Esc` during drag to cancel.

**Keyboard transforms** (while something is selected):

| Key | Action |
|---|---|
| `Space` | Rotate 90° counter-clockwise |
| `X` | Mirror horizontally |
| `Y` | Mirror vertically |

Rotation applies around the object's anchor point. For groups, it's the
group's bounding-box centre.

**Precision move.** For nudging at grid resolution without a mouse, use
the Properties panel's X/Y fields — type absolute coordinates, press
Enter.

## Copy / Paste / Duplicate

- `Ctrl+C` → copy selection to clipboard (including cross-document).
- `Ctrl+V` → paste. Pasted objects enter drag mode — click to drop at
  the cursor, or `Esc` to cancel.
- `Ctrl+X` → cut (copy + delete).
- `Ctrl+D` → duplicate in place (same as copy+paste at the same offset).

Cross-project paste works: copy symbols on Project A, switch tabs to
Project B, paste. Signex copies the symbol definition (not just the
reference) so the paste is complete even if Project B doesn't have the
library.

## Undo / Redo

`Ctrl+Z` / `Ctrl+Shift+Z` (or `Ctrl+Y`). Signex keeps **100 levels per
document**. The undo stack includes:

- Move, rotate, mirror
- Place, delete, copy/paste
- Wire draw/trim
- Property edits
- Annotation changes
- Net-colour pen strokes
- Z-order operations

Cross-document operations — like deleting a sheet block that contains a
child schematic — undo as a single step from the parent.

## Editing Properties

**Double-click** any object to open it in the Properties panel. For
symbols, Ctrl+D was a convention in some tools, but in Signex
double-click is the consistent one-action way.

**In-place text editing.** Select a text object (label, reference,
value) and press `F2`. The text becomes directly editable on the
canvas — type your new value, press `Enter` to commit or `Esc` to
cancel.

**Field drag.** Symbol fields (reference, value, footprint) can be
dragged independently of the symbol itself. Select the field, drag —
Signex draws a blue ghost line from the symbol's anchor to the field's
new position, so you can see which symbol it belongs to.

**Properties panel.** Shows every editable field for the selected
object. Changes apply live as you type (numeric text inputs support
erasing — type over the value without fighting backspace). Multi-select
works: if all selected objects share a field, edit it once to apply to
all; mixed values show as `<multiple>`.

See [Properties Panel](Properties-Panel) for the full per-object
reference.

## Delete

`Del` removes the selection. Connected wires are trimmed, not broken —
Signex retopologises the net so the remaining wires stay connected
correctly. If you delete a component, its local label annotations stay
unless you explicitly selected them too.

## Saving

`Ctrl+S` writes back to KiCad format. Signex uses an AST-based
S-expression pipeline (`kicad-parser` → `kicad-writer`) so unchanged
areas of the file byte-diff identically — the only lines that change
are the ones you actually edited. This means:

- Git diffs of Signex edits are clean and reviewable
- Round-tripping a file through KiCad and back is lossless
- Features Signex doesn't yet understand (e.g. some KiCad 9 extensions)
  are preserved on save, not discarded

## Sheet Navigation

Multi-sheet projects open with the root sheet as the first tab. To enter
a child sheet, **double-click** the hierarchical sheet block on the
canvas. The child opens as a new tab.

See [Hierarchical Sheets](Hierarchical-Sheets) for sheet-pin handling,
parent/child net matching, and the cross-sheet ERC story.

## What's next

- **[Placement Tools](Placement-Tools)** — wire, bus, label, component
  placement + the drawing tools (line, rect, circle, arc, polygon).
- **[Selection and Filter](Selection-and-Filter)** — selection modes and
  the filter panel, in depth.
- **[ERC and Validation](ERC-and-Validation)** — checking your design.
