# Properties Panel

The Properties panel is the context-aware editor for whatever you've
selected. It lives in the right dock by default. What it shows depends on
the selection — and on **which editor you're in**: the schematic, the
symbol editor, and the footprint editor each get their own Properties
body.

Most sections are **collapsible** — click a section header to fold it
away. Collapsed state is kept for the session; it resets when you restart
Signex.

---

## Schematic — nothing selected

Click empty canvas. The panel header reads **Document Options** and shows
document-level settings for the current schematic, across two tabs:

- **General** — sheet/page setup, grid, and canvas font (with bold and
  italic toggles).
- **Parameters** — the Altium-style document parameter table:
  `CurrentTime`, `CurrentDate`, `Time`, `Date`,
  `DocumentFullPathAndName`, `DocumentName`, `ModifiedDate`,
  `ApprovedBy`, `CheckedBy`, `Author`, `CompanyName`, `DrawnBy`,
  `Engineer`, `Organization`, `Title`, `Address1`–`Address4`.

## Schematic — single symbol selected

Element properties are shown for a **single** selection. Sections:

**General**

- **Designator** (`R7`, `U3`, …) — editable
- **Value** (`10k`, `LM358`, …) — editable
- **Description** — read-only; shown only when the symbol carries one
- **Footprint** — editable
- **Datasheet** — read-only; shown only when the symbol carries one
- **Library ID** — read-only; which library the symbol came from

**Location** — Position and Rotation. **Read-only** in this panel; move
and rotate on the canvas instead.

**Graphical** — Mirror X, Mirror Y, Locked, DNP (do-not-populate)
checkboxes.

**Parameters** — the custom fields carried on the symbol instance. The
header shows the count. **Read-only** — you can see custom parameters
here but not add or edit them from this panel.

## Schematic — multi-select

Selecting more than one object shows a **read-only summary**: a
"Multi-Selection" header, an *"N objects selected"* line, and the shared
selection info rows.

**There is no bulk field editing.** You cannot select 50 resistors and
set Value once. Property editing requires a single selected object.

## Schematic — other selections

**Purpose-built forms** exist for symbols, power ports, labels, text
notes, drawings, child sheets, and the two symbol field types (reference
and value).

Everything else the canvas can select — wires, buses, bus entries,
junctions, no-connects, sheet pins — falls back to a generic
**read-only** key/value list of that object's info rows.

## Schematic — placing something (TAB)

Press **TAB** while a placement tool is armed and the panel switches to a
pre-placement form: it edits the properties the *next* click will commit
with, not a live object. Which fields appear depends on the tool — net
labels, ports and text notes get a text field plus font, size and a
9-point justification grid; components add a Designator; the shape tools
(Line, Rectangle, Circle, Arc, Polygon) get Width (mm) and, where the
shape supports it, Fill. An **OK** button in the header confirms.

## Schematic — drawing selected

Drawing property forms exist for **Line, Rectangle, Circle, Arc, and
Polygon**, each with the numeric fields that shape makes sense of — e.g.
a Line gets Start X, Start Y, End X, End Y, and Width (mm).

**Fill** — three tiles, **None** / **Outline** / **Background**. Shown
only for Rectangle, Circle, and Polygon; Line and Arc have no fill.

### Live shape preview

When a drawing is selected, a small preview canvas above the fields
renders just that object, scaled to fit, and re-renders as you type —
good for dialing in a precise arc or circle.

### Erasable numeric input

Numeric drawing fields are bound to a **string buffer**, not a raw
`f64`. This is deliberate: it lets you **erase the field completely**
while typing a new value. A float-bound input forces the field to always
hold a valid number, which fights with typing.

Type freely, leave the field blank mid-edit, paste text — it all works.
The value is parsed best-effort **as you type** and applied as soon as it
reads as a valid number; partial or empty input simply sits in the buffer
without touching the document.

---

## Symbol editor Properties

The `.snxsym` editor gets its own Properties body, mirroring Altium
SchLib's right dock. The header names the current selection, and the form
follows it:

| Selection | Shows |
|---|---|
| **Nothing** | A **Symbol** section — Design Item ID (editable), UUID, pin count, graphic count, and the active part; a **Graphical** section with a Mirrored checkbox; and **Local Colors** overrides for Fills / Lines / Pins (each defaults to "Inherit") |
| **Pin** | Designator, Name, Electrical, X, Y, Orientation, Length, Part Number, Description, Function — all **editable**; visibility toggles (Designator visible, Name visible, Hidden, Locked); and four IEEE **Symbols** pickers — Inside, Inside Edge, Outside Edge, Outside |
| **Graphic** | Per-shape numeric fields — Rectangle, Line, Circle, Arc, or Text — plus a fill picker on Rectangle and Circle |
| **Field** | A read-only note naming the field (Reference or Value) — both are bound to the host component at place-time, so there is nothing to edit here |

## Footprint editor Properties

The `.snxfpt` editor's Properties body switches on the editor mode —
**Pads**, **Sketch**, or **3D View**. The header names the footprint and
the current mode; with more than one pad selected it also tags
*"(N pads selected)"*, a reminder that the form below edits only the
primary pad.

| Context | Shows |
|---|---|
| **Pads mode + pad selected** | A **Properties** section — Designator, Layer, Electrical Type, Net, Rotation (°), Locked, Template, Library — then a read-only Position, then the **Pad Stack** (copper shape and X/Y size, hole, paste, solder mask) and **Pad Features** sections, and an **Edit in Sketch ▸** button |
| **Sketch mode + entity selected** | A **Sketch entity** section — Kind, Position (Points only), Construction, Attached constraints, and the solver's DOF state — plus a **Role** picker with sub-forms for Pour, Keepout, Cutout, sketch-pad, and Pattern |
| **No selection** (any mode) | A **Footprint** section — Name, Description, Default Designator, Type, Height (mm) (editable), plus read-only Version, Mode, and Pads count; sketch entity and constraint counts appear once a sketch exists |

**Snap Options** stays available in every state. **Grid Manager** and
**Other** render only when nothing is selected. In Sketch mode you also
get **Parameters**, **DOF / Last solve**, and **Solve warnings**
sections, so you can watch solver state while you author.

Arm a pad placement tool and the same panel becomes the next-pad-defaults
form, with **TAB** to pause placement and edit them.

## Library Browser row

When a row is selected in a Library Browser tab, its detail surfaces in
the Properties panel — including the **Pick Symbol…** and **Pick
Footprint…** buttons that bind primitives to that component. Binding
lives next to every other "what am I selected?" affordance rather than
inside the browser tab.

## See also

- [Schematic Editing](Schematic-Editing) — general editing flow
- [Placement Tools](Placement-Tools) — properties set during placement
- [Selection and Filter](Selection-and-Filter) — multi-select basics
- [Library](Library) — the component / symbol / footprint browser
