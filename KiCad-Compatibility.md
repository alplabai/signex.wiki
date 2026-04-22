# KiCad Compatibility

Signex is a **KiCad-compatible** schematic editor. It opens existing
KiCad projects, edits them, and saves them back — losslessly. KiCad
stays the source of truth for the file format; Signex is a better
editor on top.

## Supported file types

| Extension | Format | Support |
|---|---|---|
| `.kicad_sch` | KiCad schematic | Full read/write, lossless round-trip |
| `.kicad_pro` | KiCad project | Full read/write (board-settings, net classes, ERC settings, title block) |
| `.kicad_sym` | KiCad symbol library | Read (place components), write (v0.9 library editor) |
| `.kicad_pcb` | KiCad PCB | Coming in v2.0 (viewer) |
| `.kicad_mod` | KiCad footprint library | Coming in v2.0 |
| `.net` | KiCad netlist | Coming in v0.8 (Output) |
| `.csv` / `.tsv` / `.xlsx` | BOM | Coming in v0.8 |

## KiCad version support

Signex is tested against:

- **KiCad 8.x** — full support, primary target
- **KiCad 9.x** — full support, modern format features (embedded fonts, new hierarchical label shapes, etc.)
- **KiCad 7.x and earlier** — opens, saves as KiCad 8. If you save a KiCad 7 project in Signex, you've upgraded it to KiCad 8.

## The AST pipeline

Signex doesn't treat KiCad files as text. It parses them into a proper AST (abstract syntax tree) via `kicad-parser`, edits that tree, and writes it back via `kicad-writer`. Implications:

- **Unchanged areas of a file are byte-identical.** Save without edits → no diff. Save after editing one property → only that property's S-expression node changes.
- **Unknown KiCad extensions are preserved.** If KiCad 9 adds a new field Signex doesn't yet understand, the parser stores it as a raw node and the writer emits it unchanged. Nothing gets silently dropped.
- **Comments survive** where KiCad's format allows them.
- **Formatting** — Signex matches KiCad's own output formatting (indent size, atom ordering, line breaks). Running your file through Signex → KiCad → Signex produces no drift.

## What's lossless

Every one of these round-trips cleanly through Signex:

- Symbol positions, rotations, mirror flags
- Symbol fields (reference, value, footprint, custom)
- Wires, buses, junctions (exact endpoints)
- Labels (local / hierarchical / global), text, font sizes
- Hierarchical sheets and sheet pins
- Power ports
- Drawings (line, rect, circle, arc, polygon) with stroke and fill
- Title block metadata
- ERC rule severities (stored under `signex.erc` in `.kicad_pro`)
- Pin connection matrix

## What's Signex-only (sidecar)

A few features that KiCad doesn't have a format slot for are stored in a `.signex.json` sidecar next to the project:

- **Net-colour pen overrides** — colours you've painted with `F5`
- **UI layout preferences** — which panels were open, tab order
- **Preview cache** — DrawingPreview render data

The sidecar is automatically loaded when you re-open the project. If it's missing, everything still works — you just lose the colour overrides. Opening a Signex project in KiCad ignores the sidecar entirely (so no weirdness for KiCad-only collaborators).

## KiCad feature coverage

**Fully supported:**

- Hierarchical design (any depth)
- Multi-unit symbols
- Bus bundles (`[BUS_NAME[N:M]]`)
- Global / hierarchical / local labels
- Sheet instances (re-used child sheets with per-instance annotation)
- Custom symbol fields (unlimited properties per symbol)
- ERC with project-level rule customisation
- Embedded fonts (KiCad 9)

**Partial:**

- **Text string substitutions** (`${TITLE}`, `${SHEETNAME}`, etc.) — render correctly in most places, not yet fully supported in arbitrary text objects. Full support lands in v0.8.
- **Variant management** — KiCad 9 component variants open and preserve, but Signex doesn't yet let you edit the variant set. Variant editing ships in v1.1.

**Not yet supported:**

- PCB files (v2.0)
- Embedded 3D models (v2.3)
- Simulation data (v4.0)

## What's different from KiCad

Signex's UI is modelled on Altium Designer, not KiCad's. Same files, different editor. Differences:

- **Altium-style shortcuts** (`W`=Wire, `P`=Component, `Space`=Rotate). KiCad users will need to learn these (both sets work where they don't conflict — e.g. `Ctrl+S` saves in both).
- **Active Bar** — Signex's floating 14-button toolbar. KiCad doesn't have an equivalent; everything lives in the left toolbar.
- **Properties panel on the right** — KiCad uses modal dialogs for property editing. Signex uses a persistent panel (the Altium approach), so you can see properties update as you select different objects.
- **Multi-window by default** (v0.7+) — undock any tab into its own OS window. KiCad works single-window.

## Round-trip test

If you want to verify compatibility on your own project:

1. Open the project in KiCad, save it with no changes, close.
2. Open it in Signex, save it with no changes, close.
3. Open it in KiCad again.
4. `git diff` should show no changes across all three saves.

If there's drift, file an issue with the project attached — we take round-trip regressions seriously.

## Migrating from KiCad

Nothing to migrate. Point Signex at your existing KiCad directory, open the `.kicad_pro`, and keep working. You can go back to KiCad at any time by just opening the file there.

If you'd like to keep both tools in play (Signex for editing, KiCad for some specific workflow), there's nothing preventing that — Signex saves pure KiCad files and KiCad saves pure KiCad files.

## Migrating from Altium

Not directly supported yet. Altium `.SchDoc` and `.PcbDoc` formats are proprietary. Export from Altium to KiCad via one of the community converters, open the result in Signex. A direct Altium importer is on the longer-term roadmap (v4.3).

## Migrating from OrCAD / EAGLE / Fusion 360 ECAD

Go through KiCad — it has importers for all three. Then open the KiCad files in Signex.

## Library compatibility

Signex reads any KiCad symbol library (`.kicad_sym`). This includes:

- KiCad's official libraries (bundled with KiCad, installed in the default library paths)
- SnapEDA, Ultra Librarian, and other third-party KiCad library exports
- Custom libraries you've built

The **Libraries** panel (left dock) walks KiCad's library search paths and shows every available library. Signex doesn't maintain a separate library format.

## Issues

**Opening a project works but some symbols render wrong** — usually a library path issue. Check **Preferences → Libraries** and make sure the symbol's source library is in the search path.

**Save silently corrupts the file** — shouldn't happen, ever. If it does, open an issue with both the before and after files. We treat this as a critical regression.

## See also

- [Installation](Installation) — getting Signex running
- [Quick Start](Quick-Start) — opening your first project
- [Roadmap](Roadmap) — what's coming in PCB support
