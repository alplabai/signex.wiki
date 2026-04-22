# Properties Panel

The Properties panel is the context-aware editor for whatever you've
selected. It lives in the right dock by default. What it shows depends
on the selection.

## Empty selection — Document Properties

Click on empty canvas. The Properties panel shows **document-level**
settings for the current schematic:

- **Sheet name** and description
- **Sheet size** — A4, A3, US-Letter, custom
- **Page orientation** — landscape / portrait
- **Title block** fields (title, author, date, revision, comment 1–4)
- **Grid size** — 50 mil / 25 mil / 10 mil / custom
- **Notes** (freeform, saved in the KiCad file)

## Single symbol selected

The panel shows symbol-level fields:

- **Reference** (`R7`, `U3`, …) — locked if you've locked the
  designator
- **Value** (`10k`, `LM358`, …)
- **Footprint** — KiCad library reference (`Resistor_SMD:R_0603_1608Metric`)
- **Library ID** — which `.kicad_sym` library this symbol came from
- **Unit** — for multi-unit symbols (e.g. a dual op-amp)
- **Rotation / Mirror** — X/Y position, rotation, mirror flags
- **Properties table** — any custom fields (manufacturer, part number,
  price, datasheet URL, …). Add new rows to create new fields.
- **Pin visibility** — per-pin visibility toggles
- **Hidden pins** — toggle visibility for the symbol as a whole

### Erasable numeric input

Numeric fields (X, Y, rotation angle, etc.) use an Iced text_input
bound to a `String` buffer internally, not a raw `f64`. This is
deliberate — it lets you **erase the field completely** while typing
a new value. A raw-float-bound input forces the field to always have
a valid number, which fights with typing.

Type freely, leave the field blank mid-edit, paste text — it all
works. The value commits on `Enter` or when focus moves elsewhere.
Invalid input (text that doesn't parse as a number) is highlighted
red and rejected on commit.

## Multi-select

Selecting multiple objects shows only the fields **all of them share**.
Fields with a common value show that value; fields with mixed values
show `<multiple>`.

Editing a field applies the new value to **every** selected object at
once. Very efficient for bulk edits: select 50 resistors →
Properties → set Value to `4k7` → every one updates.

## Wire selected

Minimal property set:

- **Start / End coordinates**
- **Stroke width** — per-segment (a wire segment, not a whole net)
- **Net name** — read-only; inferred from labels, not directly
  editable here. Edit the connected label to rename the net.

## Label selected

- **Text** — the label string
- **Style** — Local / Hierarchical / Global
- **Font size**
- **Rotation** (0° / 90° / 180° / 270°)
- **Shape** *(hierarchical only)* — Input / Output / Bidirectional /
  Tri-state / Passive

## Sheet block selected

- **Name** — hierarchical sheet name
- **File path** — which `.kicad_sch` this block points at
- **Size** — block rectangle dimensions
- **Sheet pins** — list of pins on this block, click to edit each

## Drawing selected (line, rect, circle, arc, polygon)

Drawing-specific fields plus a live preview:

- **Type** — read-only label (Line / Rectangle / Circle / Arc / Polygon)
- **Start / End / Centre / Radius / Mid** — varies by shape:
  - **Line**: Start (X,Y), End (X,Y)
  - **Rectangle**: Corner 1 (X,Y), Corner 2 (X,Y)
  - **Circle**: Centre (X,Y), Radius
  - **Arc**: Start (X,Y), Mid (X,Y), End (X,Y), plus *derived* Centre,
    Radius, Start angle, End angle (read-only — computed from the
    three points via the circumcircle)
  - **Polygon**: list of vertices — each row editable
- **Stroke** — Width, Colour, Style (solid / dash / dot)
- **Fill** — None / Filled / Hatched, plus fill colour

### Live DrawingPreview

At the top of the panel when a drawing is selected, a small
`DrawingPreview` canvas renders just this object, updating live as
you type into the fields. Good for dialing in a precise arc angle
or circle radius.

### Stroke colour per drawing

Each drawing owns its stroke colour (round-trips in the KiCad file
via `(stroke (color R G B A))`). Default is the theme foreground
colour. Click the colour swatch → opens a colour picker.

## Power port selected

- **Net name** — `+5V`, `VCC_3V3`, `GND`, etc.
- **Style** — Altium / KiCad / IEC / … symbol style
- **Rotation** — the label stays upright regardless of port rotation
  (Altium parity)

## Field drag

Symbol fields (reference text, value text, footprint string) can be
dragged independently of their parent symbol. Select a field, drag —
Signex draws a blue ghost line from the symbol's anchor to the field's
new position, so you can see which symbol it belongs to.

Drag with **Symbol** selected → moves the symbol and its fields
together. Drag with just the **Field** selected → moves the field,
leaving the symbol in place.

## Design Notes section

**Design Notes** is a freeform `String` field at the bottom of every
properties view (single-select only). Useful for jotting a note
about why a component was chosen, known-issues with a net, etc.

In v1.4 (Design Notebook), this field will become bidirectional with
the notebook — notes written in the Properties panel will appear as
annotations on the corresponding notebook section.

## Parameter Manager

**Design → Parameter Manager** opens a project-wide table of every
property on every symbol — one row per symbol, columns for each
defined field. Edit in bulk, export to CSV, import to apply bulk
changes.

## Saving

Property changes commit on field blur (clicking away) or pressing
`Enter`. Each commit is a separate undo step, so you can `Ctrl+Z`
individual field edits without rolling back unrelated changes.

## Limitations

- **No custom-field pinning.** All fields appear in the same order —
  reordering or starring-favourite fields is planned for v0.9.
- **No property templates.** Creating a new symbol instance doesn't
  inherit custom properties from a project-level template. Planned
  for v1.1 (Advanced Schematic).

## See also

- [Schematic Editing](Schematic-Editing) — general editing flow
- [Placement Tools](Placement-Tools) — properties set during
  placement via `Tab`
- [Selection and Filter](Selection-and-Filter) — multi-select basics
