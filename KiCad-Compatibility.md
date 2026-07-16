# Migrating from KiCad

**Signex does not open, save, or round-trip KiCad files.** It edits its
own native formats — `.snxprj`, `.snxsch`, `.snxpcb`, and friends. See
[File Formats](File-Formats).

If you have existing KiCad projects, you convert them **once**, in one
direction, using an optional companion tool that you install separately:
[signex-kicad-import](https://github.com/alplabai/signex-kicad-import).
After conversion you work in the native `.snx*` files and Signex never
touches your KiCad files again.

> **This changed in v0.9.** Signex up to v0.8 did read and write KiCad
> format directly. That code was removed from the main repository in the
> v0.9 "Apache-clean cutover" and now lives only in the companion tool.
> If you are following older documentation, it no longer applies.

## The short version

| | |
|---|---|
| Can Signex open a `.kicad_sch` / `.kicad_pro`? | **No.** |
| Can Signex save to KiCad format? | **No.** |
| Is there a round-trip (Signex ⇄ KiCad)? | **No.** Conversion is one-way. |
| Can I migrate an existing KiCad project? | **Yes** — once, via the companion tool. |
| Does the converter modify my KiCad files? | **No.** Originals are left intact. |
| Do I need the companion if I have no KiCad files? | **No.** Just install Signex. |

## Why the split

Signex Community is Apache-2.0 and the main repository contains no
GPL-derived code. A converter that implements KiCad's file format
inherits enough structure from KiCad's GPL-3.0 source to count as
derivative work, so it cannot live in an Apache-2.0 codebase.

The converter is therefore its own repository under **GPL-3.0-or-later**,
distributed independently and never linked into Signex. The practical
consequences:

- **Users** install one or two things, depending on whether they have
  KiCad files to migrate.
- **Redistributors and embedders** get a clean Apache-2.0 Signex with no
  GPL aggregation in their build closure.

The full rationale and audit trail are in
[docs/LICENSING.md](https://github.com/alplabai/signex/blob/dev/docs/LICENSING.md)
and [issue #62](https://github.com/alplabai/signex/issues/62). A CI
"License Guard" job blocks any change that reintroduces KiCad-derived
code into the main repository, so this boundary is enforced, not merely
documented.

## What the converter accepts

One-way conversion into Signex's native formats:

| Input | Output |
|---|---|
| `.kicad_pro` (project) | `.snxprj` |
| `.kicad_sch` (schematic) | `.snxsch` |
| `.kicad_pcb` (PCB) | `.snxpcb` |
| `.kicad_sym` (symbol library) | native symbol/library data — see the companion's README for the exact output |

Your original KiCad files are not modified. Nothing is written back to
them, ever.

## Migrating a project

1. **Install Signex** — see [Installation](Installation).
2. **Install the companion** separately, from
   [github.com/alplabai/signex-kicad-import](https://github.com/alplabai/signex-kicad-import).
   It is a command-line tool named `signex-kicad-import`; follow the
   install and invocation instructions in that repository's own README —
   it versions independently of Signex, so its usage is documented there
   rather than duplicated (and left to rot) here.
3. **Run it once against your `.kicad_pro`.** It converts `.kicad_pro` /
   `.kicad_sch` / `.kicad_pcb` into native `.snxprj` / `.snxsch` /
   `.snxpcb`; your originals are left intact.
4. **Open the resulting `.snxprj` in Signex** and work in that from then
   on. Signex's File → Open dialog ("Open Project or Schematic") offers
   Signex Project (`.snxprj`), Signex Schematic (`.snxsch`), All
   Supported, and All files — there is no KiCad filter. If you select a
   KiCad file anyway, nothing opens: Signex logs an `unsupported file
   type` error rather than importing it.

Treat the conversion as a **port, not a sync**. There is no mechanism to
push later Signex edits back to KiCad. Convert once, then commit the
`.snx*` files and leave the KiCad originals behind (or archive them
read-only). Check the companion's own documentation before re-running it
against a project you have already edited in Signex.

## After you convert: review the result

Conversion between two independently-designed formats is a translation,
not a copy. Signex's domain types were deliberately reshaped away from
KiCad's during the v0.9 cutover — pin electrical types, layer identity,
text markup, and auto-generated net names all use Signex-native models
with different semantics rather than KiCad-shaped equivalents. Some
concepts therefore do not map one-to-one.

Budget time to open each sheet and check it, and run
[ERC](ERC-and-Validation) on the converted project before trusting it.
If the converter mistranslates something, that is a bug in the companion
tool — report it on the
[companion's issue tracker](https://github.com/alplabai/signex-kicad-import),
not the main Signex tracker.

## Working alongside KiCad

You can't, beyond the one-way conversion. Signex writes only `.snx*`
files; a KiCad-only collaborator cannot open them, and Signex cannot open
what they send you without another conversion pass. If your team needs to
share a live design with KiCad users, migrate the whole team together or
stay on KiCad until you can.

Signex's netlist export (`.net`) is a plain, Signex-native net listing —
it is **not** a KiCad-format netlist and is not an interchange path back
into KiCad.

## Migrating from Altium, OrCAD, or EAGLE

Not supported today, and the old advice to route through KiCad no longer
works — Signex cannot read what KiCad writes.

The [roadmap](Roadmap) plans separate one-way importer companions
following the same pattern as the KiCad one: `signex-altium-import`
(`.SchDoc`, `.PcbDoc`, `.SchLib`, `.PcbLib`, `.PrjPcb`) and
`signex-eagle-import` (`.sch`, `.brd`), each its own repository, licensed
for its source format, converting one-way to native `.snx*`. These are
scheduled well beyond the current release — plan around their absence
rather than waiting for them.

## Issues

**Signex won't open my `.kicad_pro` / `.kicad_sch`** — working as
intended. Convert it first with the companion tool, then open the
`.snxprj`.

**I converted and something looks wrong** — file it against
[signex-kicad-import](https://github.com/alplabai/signex-kicad-import),
with the source file attached if you can share it. The converter owns
every KiCad-side behaviour; the main Signex repository has no KiCad code
to fix.

**I want my KiCad files back from Signex** — Signex cannot produce them.
Keep your originals; that is why the converter leaves them intact.

## See also

- [File Formats](File-Formats) — what the native `.snx*` family is
- [Installation](Installation) — getting Signex running
- [Quick Start](Quick-Start) — opening your first project
- [Roadmap](Roadmap) — what's coming
