# File Formats

Signex edits its own native formats. There is no design-file import or
export layer in normal use — what you open is what Signex wrote, and
what Signex writes is what it opens. (Generated outputs like PDF and
BOM are a separate, one-way path — see [Netlists and exports](#netlists-and-exports).)
Coming from KiCad? See [Migrating from KiCad](KiCad-Compatibility) —
conversion is a one-way, one-time step done by a separate tool.

The TOML + TSV format family landed in v0.9 as part of the Apache-clean
cutover.

## The family

| Extension | What it is | On-disk shape |
|---|---|---|
| `.snxprj` | **Project** — the manifest: which schematic is the root, which PCB, which libraries are mounted, variant definitions | JSON |
| `.snxsch` | **Schematic** — one sheet per file | TOML + TSV |
| `.snxpcb` | **PCB** — one board per file | TOML + TSV |
| `.snxsym` | **Symbol** — a standalone symbol file; holds one or more schematic symbols | TOML + TSV |
| `.snxfpt` | **Footprint** — pads, silkscreen, courtyard, and the optional parametric sketch behind them; holds one or more footprints | TOML + TSV |
| `.snxlib` | **Component library** — the entry point of a library directory | TOML + TSV |
| `.snxsim` | **Simulation model** — a SPICE / Verilog-A model body | TOML |

Note that `.snxprj` is the odd one out: it is **JSON**, not TOML+TSV. It
predates the v0.9 format work and was left unchanged on its own
pre-existing format. Everything you actually draw lives in the TOML+TSV
files.

## Why TOML + TSV

Each design file opens with a short TOML manifest — a `format` token and
identity — followed by one TOML table per bulk entity type. Each of those
tables carries a `content` key whose value is a literal multi-line **TSV**
string: first row is the column header, subsequent rows are data.
Hierarchical or rare data that doesn't fit a flat row (zone polygons, the
board stackup, custom properties) stays in ordinary TOML sub-tables
alongside the TSV blocks.

A `.snxsch` emits `[sheets.components]`, `[sheets.wires]`,
`[sheets.junctions]`, and `[sheets.labels]`, plus an `[extras.*]` block.
A `.snxpcb` emits `[footprints]`, `[pads]`, `[tracks]`, and `[vias]`, plus
`[stackup]` and `[[zones]]`.

The design goals, per the v0.9 release notes:

- **Line-diffable in git.** One entity per line means a moved component
  is one changed line, not a reshuffled block. Rows are written in a
  deterministic order, so a save with no edits produces no diff.
- **~5× smaller than the equivalent JSON**, which the format replaced.
  (The comparison is against JSON — it is not a measurement against any
  other EDA tool's format.)
- **One file per design.** No scattered sidecars to keep in sync.
- **Editable by hand or by script** — TSV opens in any spreadsheet, and
  the TOML header is readable without tooling.

## Coordinates

On disk, schematic and PCB positions are integer **nanometres**, so the
wire format is precision-stable across hand edits and round-trips exactly.
In memory Signex works in `f64` millimetres; conversion happens at the
file boundary. This is why coordinates in a `.snxsch` look like large
integers rather than the millimetres shown in the UI.

## Libraries are a directory

`.snxlib` is a **file**, but it is the entry point of a directory that
holds the library's primitives:

```text
mylib/                ← the library directory (the git working tree)
├── mylib.snxlib      ← manifest header + component tables
├── symbols/          ← .snxsym
├── footprints/       ← .snxfpt
├── sims/             ← .snxsim
└── models/           ← 3D models, optionally LFS-tracked
```

The `.snxlib` file itself is a TOML envelope: a manifest header (library
name, library id, mode, workflow config, class registry) plus one
`[tables.<name>]` block per component category, each holding raw TSV.
Each table's columns are user-defined — the TSV header row *is* the
schema — which is what makes the Altium-style DBLib model work without a
fixed column set.

The multi-file layout is deliberate: keeping each primitive in its own
file is what makes a per-primitive `git log -- symbols/<name>.snxsym`
work line by line.

A project's `.snxprj` records which libraries it mounts, and Signex
mounts each one at project-open, listing them under the project tree's
Libraries node. Libraries can live inside the project directory or be
shared from elsewhere on your machine.

## A project on disk

A new project is flat: **File ▸ New Project** writes the `.snxprj` and a
blank root schematic of the same name side by side in one directory.

```text
my-project/
├── my-project.snxprj     ← manifest
└── my-project.snxsch     ← blank root schematic
```

Signex does not impose a subdirectory layout. **Add New Schematic** only
requires the destination to be inside the project directory, so you are
free to organise sheets into subfolders yourself.

## Version control

The formats are built for git, and Signex can drive git for you.
Right-click the project root in the project tree and choose **Enable
Version Control...** — this opens a modal listing each `.snxsch` /
`.snxpcb` / `.snxlib` in the project with a checkbox, so you can scope
what gets tracked (unchecked rows are written to a generated
`.gitignore`), plus a Git LFS opt-in. On confirm it runs `git init`,
writes a `.gitattributes` (LF line endings for the `.snx*` formats,
`binary` for `.step` / `.wrl` / `.png` / `.pdf` and friends), and makes an
initial commit. Subsequent saves auto-commit the file that changed. If a
commit fails, it surfaces as a status-bar warning: your data is on disk
either way.

It is **off by default** — a fresh project is plain files with no
`.git/` directory, and you are free to manage the repository yourself
instead. The menu entry only appears when the project directory has no
`.git/` yet.

Libraries have their own equivalent opt-in, with a Git LFS option for
`.step` / `.stp` / `.wrl` / `.iges` model files.

## Saves are atomic

Design files and the `.snxprj` are written atomically — temp file, fsync,
rename. A crash mid-write cannot truncate a file to a partial state. If a
`.snxprj` is found corrupt on open, Signex refuses to open it rather than
falling back to a guess, specifically so that a subsequent save cannot
overwrite data that is still recoverable in the file.

## Format versions and compatibility

Every design file carries a format token in its header — `snxsch/1`,
`snxpcb/1`, `snxfpt/1`, `snxlib/1`, `snxsym/v1`, `snxsim/v1`.

Be aware of what this does and does not buy you:

- **The token is a strict gate, not a compatibility layer.** A file whose
  token this build doesn't recognise is **refused**, with an error naming
  what was found and what was expected. Bumping a token is a deliberate
  wire-format break — older Signex versions will refuse the new file.
  There is no partial or best-effort read.
- **TSV schemas are strict too.** If a block's header columns don't match
  what the build expects, the file is rejected rather than partially
  parsed. A cell-count mismatch on any row is likewise an error.
- **Unknown data is not preserved.** Unrecognised TOML keys are ignored
  on read and are therefore *dropped on the next save*. Do not use
  `.snx*` files to carry your own extra fields — a Signex save will
  silently strip them.

In short: the format protects you against silent corruption by failing
loudly, but it makes no forward-compatibility promise. Do not expect an
older Signex to open a newer file, and keep the app version that wrote a
project available if the project matters.

The documented back-compat accommodations are on the `.snxprj` side: it
tolerates older files that are missing newer fields, and the pre-JSON
empty-marker `.snxprj` still loads via a directory probe that looks for a
`<project-name>.snxsch` / `<project-name>.snxpcb` beside it.

## Netlists and exports

The netlist export (`.net`) is a plain, deterministic Signex-native net
listing derived from the authoritative `signex-net` netlist. It is a dump
for inspection and downstream scripting — **not** a KiCad-format netlist,
and not an interchange path into another tool.

Other outputs — PDF, BOM (CSV / HTML / XLSX) — are generated artefacts,
not design sources. Each export opens a save dialog so you choose where
the file lands, and can be regenerated at any time.

## See also

- [Migrating from KiCad](KiCad-Compatibility) — the one-way conversion path
- [Quick Start](Quick-Start) — opening your first project
- [Roadmap](Roadmap) — what's coming
