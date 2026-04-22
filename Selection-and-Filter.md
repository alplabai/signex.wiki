# Selection and Filter

Selection is the gateway to every editing action. Signex ships with
three selection modes (Altium-style), a freehand lasso, and a
Selection Filter panel that lets you disable whole classes of
objects.

## The basics

| Gesture | Result |
|---|---|
| **Click** | Select one object (replace current selection) |
| **Ctrl+click** | Toggle an object's membership in the selection |
| **Click empty space** | Clear selection |
| **Left-drag from empty space** | Box selection |
| **`S` then drag** | Lasso (freehand) selection |
| **`Ctrl+A`** | Select all objects on the active sheet |
| **`Esc`** | Clear selection + cancel any armed tool |

## Selection modes

Press `Shift+S` to cycle between three modes. The current mode is
shown in the status bar.

| Mode | What gets selected with a box / lasso |
|---|---|
| **Inside** *(default)* | Only objects **fully inside** the shape |
| **Outside** | Only objects **entirely outside** the shape (inverse) |
| **Touching** | Objects that overlap **or touch** the shape's edge |

**Inside** is the safe default — you rarely select something you
didn't mean to. **Touching** is useful for grabbing everything in a
dense net region. **Outside** is handy for "select everything except
this area" — draw a lasso around the area you want to keep, then
press Delete.

## Lasso (freehand)

Press **`S`** to arm the lasso, then click-drag in any shape — Signex
records your path as a polygon. Release to close the polygon and
commit the selection. The lasso respects the current selection mode
(Inside / Outside / Touching).

Lasso selection is useful when the objects you want aren't aligned
to a bounding box — e.g. selecting the analog section of a schematic
without grabbing the digital section adjacent to it.

## Selection Filter

The **Selection Filter** panel (right-side dock by default) shows
every selectable object class with a tick. **Untick a class** to
prevent Signex from selecting objects of that type — useful for dense
schematics.

Object classes:

- Symbols (components)
- Wires
- Buses
- Junctions
- Labels (local, hierarchical, global)
- Sheet blocks
- Sheet pins
- Power ports
- Text annotations
- Drawings (line, rectangle, circle, arc, polygon)
- Pins (pin-level selection within a symbol)

**Example use case:** you want to box-select all labels in a region
without grabbing the wires they're attached to. Untick everything
except **Labels** in the filter → box-select → only labels are in
the resulting selection.

### Filter gates every selection path

The filter applies uniformly to:

- Single-click selection
- Box selection
- Lasso selection
- `Ctrl+click` toggle
- Hit-testing for hover highlights
- Selection mode cycling

If you untick **all** classes, nothing is selectable — click
anything and the selection stays empty. The status bar reminds you:
"Selection Filter has 0 classes enabled."

### Shortcuts to toggle filter classes

Planned for v0.9 — keyboard shortcuts like `Ctrl+1` to toggle Wires,
`Ctrl+2` Symbols, etc.

### Reset

**Reset Filter** button in the panel — re-ticks every class so
everything is selectable again. A common reset after a dense
editing session.

## Select-similar

Right-click a selection → **Select Similar** submenu:

- **Same value** — adds every symbol with the same Value field
- **Same footprint** — adds every symbol with the same Footprint
- **Same library ID** — adds every symbol referencing the same library
  symbol
- **Same net** — adds every wire/label/pin electrically connected to
  the current selection

Useful for bulk property edits: select one resistor, Select Similar
→ Same Value, change the value → updates all of them.

## Multi-select edits

When multiple objects are selected:

- Properties panel shows shared fields (fields present in every
  selected object); mixed-value fields show `<multiple>`.
- Editing a field applies to every selected object at once.
- Move / rotate / mirror apply to the entire selection as a group.

## Hit priority

When multiple objects overlap at the cursor, Signex uses hit priority
to decide which one a single click selects:

1. Junctions (smallest visible target)
2. Pins (usually on top of everything)
3. Labels
4. Wires / Buses
5. Sheet pins
6. Drawings (line / rect / circle / arc / polygon)
7. Symbols (largest, lowest priority)

Hold `Alt` while clicking to **cycle** through overlapping objects —
each Alt+click selects the next one down the stack.

## Selection overlay

Selected objects are rendered with:

- A coloured bounding-box overlay (theme accent colour)
- Handles at corners / midpoints (for dragged resize — v0.8+ for
  schematic, already present for PCB drawings)
- A cross-hair at the anchor point

In **AutoFocus** mode (`F9`), unselected objects dim to ~25%
opacity — this is visually how the selection gets emphasized for
design review.

## Performance

Box and lasso selection are `O(N)` over visible objects for Inside
mode; `O(N log N)` for Touching (requires edge-intersection tests).
On 500+ component schematics, selection is still frame-perfect.

The Selection Filter applies as a gate before hit-testing, so
unticking expensive classes (wires on a dense schematic) actually
speeds up selection.

## See also

- [Schematic Editing](Schematic-Editing) — what to do with a
  selection
- [Properties Panel](Properties-Panel) — editing properties of a
  multi-selection
- [Keyboard Shortcuts](Keyboard-Shortcuts) — full cheat-sheet
