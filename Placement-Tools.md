# Placement Tools

Every "add something to the schematic" flow lives here: wires, buses,
labels, components, junctions, text, and the drawing tools (line,
rectangle, circle, arc, polygon).

All placement tools share three common behaviours:

1. **A gray X cursor appears** as soon as the tool is armed, so you know
   Signex is waiting for a click.
2. **`Tab` during placement** opens a properties dialog for the object
   before you drop it — pre-configure the width, fill, stroke colour,
   etc. without placing + re-editing.
3. **`Esc` cancels** the current placement and leaves the tool armed so
   you can click again for a fresh object. Pressing `Esc` a second time
   disarms the tool entirely.

## Wire — `W`

The most-used tool. Press `W`, click where the wire starts, click each
corner point, double-click (or press `Enter`) to finish.

- Wires snap to grid by default (50 mil = 1.27 mm).
- Wires auto-snap to nearby pins and existing wire endpoints within
  ~0.05 mm of the cursor. A green dot indicates an accepted snap.
- When two wires cross without a junction, Signex does **not** connect
  them — press `J` or click the crossing while Wire is armed to insert
  a junction.
- Wires are rendered as polylines with rounded corners: consecutive
  connected segments form a single visual stroke.

## Bus — `B`

Same interaction as Wire, but draws a thick bus line. Buses carry
multi-net bundles using KiCad's `{BUS_NAME[N:M]}` syntax — label the
bus with an `L` label like `CLK[0..7]` to define the bundle.

## Label — `L`

Places a **net label** — a name that uniquely identifies a net.

1. Press `L`, start typing the net name.
2. Click on a wire to drop the label there. It attaches to the wire
   endpoint or anywhere along the wire (Altium-style, not KiCad's
   "drop on wire" requirement).
3. `Esc` to finish; the tool stays armed so you can place multiple
   labels quickly.

Label types:

- **Local label** — default. Valid within the current sheet only.
- **Hierarchical label** — propagates into a parent sheet via a
  matching sheet pin.
- **Global label** — valid project-wide, for power rails and cross-sheet
  signals. Pick the type in the Properties panel while placing.

## Component — `P`

Opens the **Place Component** dialog.

1. Search by partial name (`LM358`, `R`, `C_0603`, …).
2. Scroll the symbol list; the preview pane shows the schematic symbol
   with its pins.
3. Click a symbol, then click on the canvas to drop it. `Space` rotates
   before placing. `Tab` during placement opens the symbol's pre-placement
   property editor (reference prefix, unit, value).
4. `Esc` to stop placing.

Signex reads KiCad's `.kicad_sym` libraries — anything KiCad sees, Signex
sees too. The library tree in the left panel shows what's available.

## Junction — `J`

Places a connection dot at the cursor. Use when two wires cross and you
want them electrically connected. Most of the time Signex places
junctions for you automatically when you end a wire on another wire.

## Text — `T`

Places a freeform text annotation (not connected to any net). Useful for
labelling sections ("Power Supply", "Analog Front-End"), putting notes
near a part of the design, or adding revision markers.

Text supports:

- Size, rotation, alignment (via Properties panel or `Tab`-during-place)
- Inline math-style overbar via KiCad's `~{…}` escape (e.g. `~{RESET}`
  renders with an overbar)
- Unicode fully (Signex uses Iosevka as the canvas font)

---

## Drawing tools

Open the **Draw** dropdown on the [Active Bar](Active-Bar) to access the
five drawing primitives. These draw *graphical* decoration — they don't
participate in the netlist or ERC.

### Line

Click start, click end. For multi-segment lines, keep clicking — they
join into a polyline. Double-click to finish.

### Rectangle

Click one corner, click the opposite corner. Drag-while-placing gives
you a live preview.

### Circle

Click the centre, click any point on the edge to set the radius.

### Arc — 3-click

Altium-style 3-click arc:

1. **First click** — start point.
2. **Second click** — end point. The arc now exists as a straight line.
3. **Third click** — the "bulge" point. Signex computes the arc passing
   through all three.

Internally the arc is stored as KiCad's `(start, mid, end)` triple;
Altium-style `(centre, radius, start_angle, end_angle)` is derived from
the circumcircle at edit time so editing feels familiar regardless of
which tool you came from.

### Polygon — click-by-click

Click each vertex in turn; double-click or `Enter` to close the
polygon. Holding `Shift` constrains the next edge to 45° angles.

### Live preview

While placing or editing a drawing, the Properties panel shows a live
`DrawingPreview` canvas — a small render of just the object, updating
as you type new values into the field editors. Good for dialing in a
specific radius or arc angle.

### Stroke colour

Each drawing carries its own stroke colour (round-trips in KiCad format
via `(stroke (color R G B A))`). Edit it in Properties → Stroke →
Colour. Default is the theme's foreground colour.

---

## Hierarchical Sheet Block

Placed via **Active Bar → Hierarchical Sheet**. Click-drag to define the
sheet block's rectangle. Then:

- Right-click inside the block → **Place Sheet Pin** to add a pin that
  connects into the child sheet.
- Double-click the block to **enter** the child schematic.
- Sheet pins snap to any of the four edges; drag to reposition.

See [Hierarchical Sheets](Hierarchical-Sheets) for the multi-sheet
workflow end-to-end.

---

## Common placement controls

These apply to every tool on this page:

| Control | Effect |
|---|---|
| `Esc` | Cancel current object, tool stays armed |
| `Esc` twice | Disarm tool |
| `Space` | Rotate 90° during placement |
| `X` / `Y` | Mirror during placement |
| `Tab` | Pause placement and open pre-placement properties |
| After `Tab`: click again or press `Enter` | Resume with new properties |
| Scroll wheel | Zoom while placing (doesn't cancel the tool) |
| Middle-drag | Pan while placing |
