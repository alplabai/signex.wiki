# Hierarchical Sheets

Hierarchical sheets split a big schematic into a tree of smaller ones. The
**root sheet** sits at the top; it contains **sheet symbols**, each
referencing a **child sheet** file. Signals cross the boundary through
**sheet pins** on the parent, paired with **hierarchical labels** on the
child.

Signex reads, renders, navigates, validates, and netlists hierarchy in its
native `.snxsch` / `.snxprj` formats.

## What is and isn't wired up

Signex today is a strong **consumer** of hierarchy and a weak **author** of
it. Be aware of the split before you plan a multi-sheet design:

**Works:**

- Rendering sheet symbols, their pins, and per-sheet styling
- Double-click (or context-menu) navigation into a child sheet
- Project-wide ERC, including cross-sheet pin ↔ label checks
- Cross-sheet netlist stitching (v0.14)
- Project-wide annotation across every sheet
- Editing a sheet symbol's border colour, fill colour, and line width via
  the Properties panel

**Not wired up:**

- **Creating a sheet symbol.** There is no hierarchical-sheet placement
  tool. The Active Bar *does* have a **Sheet Symbol** button, with a
  **Sheet Symbol** entry in its dropdown — but it arms the plain
  **Rectangle** tool, so what you draw is a graphic rectangle, not a sheet
  symbol. A `draw_hierarchical_sheet` command id exists in the shortcut
  catalogue, and the **Classic** profile binds it to `S`, but it has no
  dispatch arm, so triggering it does nothing. The Place menu has no
  hierarchical-sheet entry.
- **Placing or editing sheet pins by hand.** There is no "Place Sheet Pin"
  action.
- **Automatic sheet-pin reconciliation.** The engine implements it
  (`ReconcileChildSheetPins`, described [below](#how-sheet-pins-are-meant-to-reconcile)),
  but nothing in the app calls it — it is exercised only by the engine's
  own unit tests.

In practice a hierarchical project is authored elsewhere — for example
migrated with the [signex-kicad-import](https://github.com/alplabai/signex-kicad-import)
companion — and Signex opens, navigates, validates, and edits the contents
of its sheets.

## Entering a child sheet

**Double-click a sheet symbol** with the Select tool. Or select it and pick
**Open Child Sheet** from the right-click context menu — on the default
**Altium** profile that is also bound to `Enter`.

Signex resolves the child's filename against the project file's directory
(an absolute filename is used as-is) and:

- If the child is **already open** as a tab, it switches to that tab.
- If not, it parses the file and opens it as a new tab, titled from the
  file stem.
- If the file **doesn't exist**, nothing opens — a "Child-sheet file not
  found" line is logged. Signex does **not** create a missing child file
  for you.

To return to the parent, switch tabs. The parent is a regular tab — the
hierarchy is logical, not spatial.

## Sheet pins and hierarchical labels

A sheet symbol carries **sheet pins**: a name, a direction, a position on
the symbol's border, and a rotation. Each pin also records whether it was
`auto_generated` and whether the user has moved it (`user_moved`).

Nets cross the boundary when a sheet pin's name matches a **Hierarchical
label** inside the child. ERC's *Bad hierarchical sheet pin* rule checks
both directions:

- Sheet pin on the parent with no matching Hierarchical/Global label in the
  child → **Error**
- Hierarchical label in the child not exposed as a sheet pin on the parent
  → **Warning**
- Duplicate sheet-pin names on one sheet symbol → **Error**
- A sheet symbol that names a child file but exposes no pins → **Warning**

See [ERC and Validation](ERC-and-Validation#the-11-rule-kinds).

## How sheet pins are meant to reconcile

The engine models sheet pins as **derived from the child**, not hand-placed.
`ReconcileChildSheetPins` takes the child's exposed ports and, for every
sheet symbol pointing at that file:

- Adds a pin for each port that has no pin yet
- Updates each existing pin's direction to match its port
- Re-anchors pins to the symbol's border — **outputs to the right edge,
  everything else to the left** — unless the pin is `user_moved`, in which
  case its position is preserved
- Drops stale `auto_generated` pins whose port no longer exists, while
  keeping any pin that isn't auto-generated

This is the design intent for child-sheet handling, and it is implemented
and unit-tested in `signex-engine`. **It has no caller in the
application**, so it does not run while you edit. Documented here so the
behaviour of `auto_generated` / `user_moved` in your files makes sense.

## Cross-sheet netlist stitching

v0.14's **`signex-net`** crate derives one netlist for the whole project.
It is a two-level union-find:

- **Level 1** — the per-sheet derivation: wires, junctions, and on-sheet
  same-name label merging, plus sheet-pin anchoring.
- **Level 2** — joins the resulting per-sheet net roots across the project
  by three rules: same-name **Global** and **Power** labels, **power-port
  symbols** acting as global name carriers, and **sheet-pin ↔ child-label**
  binding.

Hierarchical labels join to a parent sheet's pins rather than to same-name
peers, so they are resolved at the cross-sheet level, not within a sheet.

Structural problems are reported **in-band** as stitch issues rather than
failing the derivation — the netlist is always produced, deterministically:

| Issue | Meaning |
|---|---|
| **MissingChild** | A sheet symbol names a file with no entry in the children map. |
| **SheetCycle** | A child reference closes a cycle; the edge is not stitched. |
| **DuplicateSheetUuid** | Two files carry the same schematic UUID (copy-as-template). |
| **SharedReferenceAcrossInstances** | One child file instantiated N times: topology expands per occurrence, but reference designators collide. |
| **NameCollision** | Two distinct nets resolved to the same name; a deterministic suffix was applied. |

## Multi-level hierarchy

Sheets nest arbitrarily — a child can itself reference grandchildren. The
stitcher walks the tree depth-first and expands each *occurrence*
separately, so a file instantiated twice yields two occurrences. Cycles are
detected and reported as **SheetCycle** rather than hanging.

## Re-using a child sheet (multiple instances)

Two sheet symbols pointing at the same child file are two instances of one
schematic. The netlist stitcher expands the **topology** per occurrence
correctly.

> **Reference designators do not yet distinguish instances.** The stitcher
> emits **SharedReferenceAcrossInstances** for exactly this: per-instance
> annotation doesn't exist, so `U3` inside instance A and `U3` inside
> instance B collide rather than resolving to distinct parts. Sheet re-use
> is not usable for a real BOM yet.

## Sheet symbol styling

Select a sheet symbol and use the Properties panel to set its **Border
Colour**, **Fill Colour**, and **Line Width (mm)**. A **Reset to Default**
button appears once an override is active; it clears all three back to the
renderer's default for the active style. These are real document edits and
are undoable.

## Label and multi-sheet render style

Two application-wide render preferences under **Preferences → Appearance**,
both **Standard** or **Altium**:

- **Global/Hier Label Style** — controls multi-sheet and global label
  appearance.
- **Multisheet Style** — controls hierarchical sheet body fill defaults.
  Per-sheet colours from the source file always win.

Both are stored in Signex's preferences file and apply to every project —
they are **not** per-project, and they are not stored in the schematic.

## Editing child sheets in multiple windows

Undock the parent tab into one window and the child into another (see
[Multi-window Editing](Multi-window-Editing)) and edit both in parallel.
Each open sheet has exactly one engine, so an edit is consistent everywhere
that sheet is shown.

## Limitations

- **No sheet creation or sheet-pin editing** — see [What is and isn't wired
  up](#what-is-and-isnt-wired-up).
- **No "flatten hierarchy"** command.
- **No per-instance annotation** — re-used sheets collide on reference
  designators.
- **Missing child files aren't created** — navigation just logs and does
  nothing.

## See also

- [ERC and Validation](ERC-and-Validation) — the bad hierarchical sheet pin
  rule and the shared netlist contract
- [Annotation](Annotation) — how annotation orders sheets
- [Multi-window Editing](Multi-window-Editing) — editing parent and child in
  parallel
