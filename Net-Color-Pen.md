# Net Color Pen

The **Net Color Pen** is a quick way to highlight a net across your
schematic by painting it with a custom colour. Useful for debugging
signal flow, reviewing a specific bus, or making a diagram readable in
a design review.

Opened via **`F5`**.

## How to use it

1. Press `F5`. The cursor becomes a paint-pen icon.
2. **Click** on any wire or pin. Signex flood-fills the entire net
   (through junctions, labels, and sheet pins) with the currently
   selected pen colour.
3. Click on another net to paint that one a different colour.
4. Press `Esc` to put the pen down.

## Picking the pen colour

While the pen is armed, a floating colour strip sits near the cursor
with ~8 preset colours (high-contrast against both dark and light
themes). Click a swatch to switch. Alternatively, press `F5` again
while the pen is active to open a full colour picker.

## How the flood works

Signex's pen uses a **union-find net trace**:

1. Starting from the clicked wire/pin, walk every connected segment.
2. Cross junctions — they join wire segments into a single net.
3. Honour labels — any two wires with the same label are the same net,
   even if they're not physically connected on the page.
4. Cross sheet boundaries — a hierarchical label `VCC_3V3` on a child
   matches a parent sheet pin `VCC_3V3` and both get painted.
5. Global labels — painted everywhere they appear, on every sheet.

The snap radius for "which wire did I click?" is 0.05 mm — strict by
design, so you don't accidentally paint a neighbouring net when two
wires run close together.

## Removing a colour

- **Click an already-painted net again** — toggles the colour off,
  reverting to the theme's default wire colour.
- **Design → Net Colours → Clear All** — remove every pen colour at
  once.

## Render-only — zero schema drift

Pen colours are **not saved into the KiCad file**. They live in the
project's Signex-specific sidecar (`.signex.json`) so they persist
across sessions, but the `.kicad_sch` file stays byte-identical to
KiCad's output. This means:

- Opening a Signex-painted project in KiCad shows the default colours
  — nothing weird carries over.
- Git diffs on the `.kicad_sch` are clean — no colour noise.
- Colours survive round-tripping through KiCad: paint in Signex, save,
  open in KiCad, close, re-open in Signex — your colours are back.

## Undo / redo

Every pen stroke is a single undo step. `Ctrl+Z` after painting a net
reverts it; `Ctrl+Shift+Z` redoes. Undo is smart — repainting the
same net twice in a row is de-duplicated (one undo step, not two).

## Interaction with AutoFocus

`F9` ([AutoFocus](ERC-and-Validation#autofocus--f9)) dims unrelated
objects. Painted nets **stay at full opacity** in AutoFocus mode as
if they were selected — pen colours act as persistent selections for
the purposes of focus.

## Altium parity

This feature matches Altium's "Highlight Net" tool one-for-one. If
you're coming from Altium, the muscle memory transfers.

## Limitations

- **Per-net colours only.** You can't paint only *part* of a net —
  a net is coloured as a whole.
- **No colour for unconnected pins.** The pen needs a wire or pin
  that belongs to a named or connected net.
- **No colour in the PCB view** (yet). When PCB lands in v2.x, the
  same colour will cross-probe between the schematic and the board.

## See also

- [ERC and Validation](ERC-and-Validation) — AutoFocus is the sibling
  feature for design review
- [Selection and Filter](Selection-and-Filter) — selection basics
