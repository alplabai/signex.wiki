# Signex Wiki

Signex is an open-source, AI-first electronics design automation tool built
in Rust. This wiki is the user guide — if you're looking for API docs or
contributor onboarding, see [CONTRIBUTING](https://github.com/alplabai/signex/blob/main/CONTRIBUTING.md)
in the main repo.

**Current version:** v0.8.0 (released 2026-04-27) — adds the full PDF / BOM /
netlist output pipeline, multi-project workspaces, Altium-style dirty
tracking, the new `TabPill` chrome, hierarchical-sheet rendering parity, and
KiCad-parity field autoplace on top of the v0.7.0 schematic editor. See
[Roadmap](Roadmap) for what's coming next.

---

## New here? Start with these

1. **[Installation](Installation)** — Windows / macOS / Linux installers, or build from source
2. **[Quick Start](Quick-Start)** — open a KiCad project and make your first edit in 5 minutes
3. **[Keyboard Shortcuts](Keyboard-Shortcuts)** — Altium-compatible defaults (`W`=Wire, `P`=Component, `Space`=Rotate, …)

## What works today

Signex is a **KiCad-compatible** schematic editor. It opens `.kicad_sch`,
`.kicad_sym`, and `.kicad_pro` files, edits them through an Altium-quality
UI, and saves them back in lossless KiCad format.

| Area | Guide |
|---|---|
| Opening & saving KiCad files | [KiCad Compatibility](KiCad-Compatibility) |
| Selecting, moving, wiring | [Schematic Editing](Schematic-Editing) |
| Wire / Bus / Label / Component placement | [Placement Tools](Placement-Tools) |
| Line / Rectangle / Circle / Arc / Polygon drawing | [Placement Tools](Placement-Tools#drawing-tools) |
| Hierarchical sheets | [Hierarchical Sheets](Hierarchical-Sheets) |
| Net highlighting with colour | [Net Color Pen](Net-Color-Pen) |
| ERC validation (11 rule kinds) | [ERC and Validation](ERC-and-Validation) |
| Automatic component designation | [Annotation](Annotation) |
| Editing two schematics at once | [Multi-window Editing](Multi-window-Editing) |
| 14-button floating toolbar | [Active Bar](Active-Bar) |
| Property editing | [Properties Panel](Properties-Panel) |
| 6 built-in themes | [Themes](Themes) |
| Docking, panels, tab undock | [Docking and Panels](Docking-and-Panels) |
| Selection modes & filter | [Selection and Filter](Selection-and-Filter) |

## Stuck?

- **[FAQ / Troubleshooting](FAQ)** — common questions and workarounds
- **[Issues](https://github.com/alplabai/signex/issues)** — file a bug or feature request
- **[Discussions](https://github.com/alplabai/signex/discussions)** — ask a question or share a design

## About Signex

- Apache-2.0 licensed, free forever (Community edition)
- Built on [Iced 0.14](https://iced.rs/) (Rust GUI) + `wgpu` (GPU rendering)
- Lossless round-trip with KiCad 8 / 9 format
- Pro edition planned for v3.0 with Signal AI (Claude-powered design copilot) and real-time collaboration

See [the README](https://github.com/alplabai/signex) for the big-picture
overview and screenshots.
