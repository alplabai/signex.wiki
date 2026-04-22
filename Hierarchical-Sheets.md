# Hierarchical Sheets

Hierarchical sheets let you split a big schematic into a tree of smaller
ones. The **root sheet** sits at the top; it contains **hierarchical
sheet blocks**, each of which opens into a **child sheet**. Signals
cross the boundary through **sheet pins** on the parent paired with
**hierarchical labels** on the child.

Signex follows KiCad's hierarchical model exactly — any KiCad project
with hierarchy opens and round-trips losslessly.

## Creating a sheet block

1. Open the [Active Bar](Active-Bar) → **Place** group → **Hierarchical
   Sheet**.
2. Click-drag to define the block rectangle on the parent sheet.
3. Double-click the block to name it and point it at the child file.
4. If the child file doesn't exist yet, Signex creates it as an empty
   `.kicad_sch`.

## Placing sheet pins

Sheet pins are the ports through which signals enter/leave the child
schematic.

1. Right-click inside the sheet block on the parent → **Place Sheet Pin**.
2. Type the pin name (must match — or will create — a matching
   hierarchical label on the child).
3. Click on one of the four edges of the block. The pin snaps to the
   edge, oriented outward.
4. Drag a placed pin around the edge to reposition; it stays snapped
   to the border.

Sheet pins accept the usual directional attributes — **Input**,
**Output**, **Bidirectional**, **Tri-state**, **Passive**. Matches
KiCad's hierarchical label types.

## Entering a child sheet

**Double-click the sheet block.** Signex opens the child schematic as
a new tab. The tab's title matches the sheet block's name.

From inside the child:

- All the usual editing works — it's just a schematic.
- Hierarchical labels that match parent sheet pins propagate the net
  upward on save.
- A net called `VCC_3V3` inside a child isn't automatically the same as
  one in the parent — they only connect if the child has a hierarchical
  label `VCC_3V3` **and** the parent has a sheet pin `VCC_3V3` on the
  same block.

To return to the parent, switch tabs (`Ctrl+Tab` or click the parent
tab in the bar). The parent sheet is always just a regular tab — the
hierarchy is logical, not spatial.

## Placing hierarchical labels on a child

Inside the child:

1. Press `L` → switch the Properties label type to **Hierarchical**
   (or use the Active Bar → Place → Hierarchical Label).
2. Drop the label on a net that should exit the child.
3. The label name must exactly match a sheet pin on the parent's
   sheet block.

If the child has a hierarchical label with no matching parent sheet
pin, ERC flags it as **BadHierSheetPin**. Same the other way — a
sheet pin with no matching label. See
[ERC and Validation](ERC-and-Validation#the-11-rule-kinds) for
details.

## Label-style option

Altium-style **hierarchical label** rendering is supported per-project
in **Preferences → Schematic → Label Style**:

- **KiCad default** — angled arrow inward/outward matching signal
  direction.
- **Altium hierarchical** — rectangular outline with directional
  chevron.

Round-trips either way in the KiCad file (Signex uses the standard
`(hierarchical_label … (shape …))` attribute).

## Multi-level hierarchy

Sheets can nest as deep as you like. A child sheet can itself contain
sheet blocks pointing at grandchildren, etc. Signex's project-wide ERC
walks the whole tree — validation is transitive.

Practical limit: KiCad itself allows arbitrary depth, but tooling and
readers tend to get unhappy past 5-6 levels. For most designs, 2-3
levels of hierarchy is plenty.

## Re-using a child sheet (multiple instances)

If two sheet blocks on the same parent point at the same child `.kicad_sch`,
that's **sheet re-use** — one schematic, multiple physical instances in
the BOM. Signex preserves KiCad's instance paths so each instance gets
its own annotation (`U1.U3`, `U2.U3` — "the U3 inside instance U1" vs
"the U3 inside instance U2").

This works for annotation and ERC. Future PCB work (v2.0+) will extend
to per-instance placement.

## Editing child sheets in multiple windows

Undock a parent tab to one window and a child tab to another
(see [Multi-window Editing](Multi-window-Editing)) — edit both in
parallel. Saving either triggers ERC re-validation across the whole
project.

## Double-click precedence

When you double-click a sheet block:

- If a matching child tab is **already open**, Signex switches to it
  rather than opening a second view.
- If not open, it opens the child file as a new tab.
- In an undocked window, the child opens as a tab within that window.

To force-open in a new window, right-click the sheet block →
**Open in new window**.

## Limitations

- **No "flatten hierarchy"** command yet — converting a multi-sheet
  design to a single-sheet design is planned for v0.9's BOM work.
- **No cross-project hierarchy.** Sheets must live in the same project
  as the parent. A sheet block can't point at `../other_project/foo.kicad_sch`.
- **Sheet variables** (`=SheetName`, `=SheetNumber`) render in labels
  but not in arbitrary text yet. Text string substitution is a v0.8
  item.

## See also

- [ERC and Validation](ERC-and-Validation) — catches mismatched sheet
  pins and labels
- [Annotation](Annotation) — sheet order for multi-sheet annotation
- [Multi-window Editing](Multi-window-Editing) — editing parent and
  child in parallel
