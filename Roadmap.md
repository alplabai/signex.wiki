# Roadmap

Signex ships in public in small, focused version bumps. Each `v0.X`
adds one cohesive subsystem. The big milestones are the **Community
Preview** (v1.0, schematic-only), **Community Release** (v2.2, full
PCB), and **Pro Release** (v3.0, Signal AI + collaboration).

For the current changelog, see
[CHANGELOG.md](https://github.com/alplabai/signex/blob/main/CHANGELOG.md).
This page is the forward-looking view.

## Schematic phase — shipped

| Version | Theme | Status |
|---|---|---|
| v0.1.0 | Scaffold — panels, themes, dock system, status bar | ✅ |
| v0.2.0 | Parser — KiCad format read/write, domain types | ✅ |
| v0.3.0 | Canvas — wgpu pan/zoom/grid, Altium-style camera | ✅ |
| v0.4.0 | Schematic Viewer — render all elements, multi-sheet nav | ✅ |
| v0.5.0 | Schematic Editor — selection, wire, undo/redo, save | ✅ |
| v0.6.0 | Full Editor — drag-move, properties, placement tools, Active Bar | ✅ |
| v0.7.0 | Validation + Multi-Window — ERC, annotation, pin matrix, undockable tabs | ✅ |
| v0.7.1 | macOS Apple-Silicon ad-hoc codesign hotfix (#49) | ✅ |
| v0.8.0 | Output — PDF, BOM, netlist, multi-project workspaces, dirty tracking, hierarchical-sheet polish, TabPill chrome | ✅ |

## Schematic phase — next

| Version | Theme | Status |
|---|---|---|
| **v0.9.0** | **Library & Polish** — symbol/footprint editor, installers, shortcut customisation | **In Progress** |
| **v1.0.0** | **Community Preview** — schematic-only early access | |

## Schematic polish (post-1.0)

| Version | Theme |
|---|---|
| v1.1.0 | Advanced Schematic — variants, multi-channel, harness, parameter manager |
| v1.2.0 | SCH Tables & Docs — schematic tables, ToC, drawing tools (bezier, dimension) |
| v1.3.0 | Enhanced Output — smart PDF, BOM studio, watermark, output jobs |
| v1.4.0 | Design Notebook — Typst editor, component-linked annotations, measurement log, Python compute cells |
| v1.5.0 | Block Diagram — system-level blocks, signal flow, top-down design |

## PCB phase

| Version | Theme |
|---|---|
| v2.0.0 | PCB Viewer — Shader widget, layer stack, ratsnest, cross-probe |
| v2.1.0 | Router Stage 1 — Greedy single-trace |
| v2.1.1 | Router Stage 2 — Walkaround (A* + obstacle graph) |
| v2.1.2 | Router Stage 3 — Push-and-shove |
| v2.1.3 | Router Stage 4 — Differential pair + length tuning |
| v2.1.4 | Copper Pour — zone fill, thermal relief, island removal |
| **v2.2.0** | **Community Release** — full schematic + PCB editor |
| v2.3.0 | 3D Viewer — 3D PCB, PBR materials, STEP model loading |
| v2.4.0 | Advanced PCB — layer stack editor, impedance calc, constraints, keepout |
| v2.5.0 | High-Speed — xSignals, DDR SI, PDN analysis |

## Pro phase

| Version | Theme |
|---|---|
| **v3.0.0** | **Pro Release** — AI + plugins + collaboration |
| v3.1.0 | Signal AI Core — Claude API gateway, chat panel, design context injection |
| v3.2.0 | Signal AI Tools — tool use (edit/sim/review), circuit templates |
| v3.3.0 | Plugin System — Extism WASM, host functions, permission gateway |
| v3.4.0 | Collaboration — Supabase real-time co-editing, presence, locking |

## Simulation & import

| Version | Theme |
|---|---|
| v4.0.0 | Simulation — SPICE, EM, thermal, unified sim view |
| v4.1.0 | Advanced simulation — wizards, variant sweeps, Monte Carlo |
| v4.2.0 | Enhanced output — output jobs, SmartPDF, watermarking |
| v4.3.0 | Import — Altium, OrCAD, EAGLE, Fusion 360 ECAD direct importers |

## Signex 365 (cloud)

| Version | Theme |
|---|---|
| **v5.0.0** | **Signex 365** — cloud PLM, BOM Studio, ERP bridge |

---

## How decisions get made

- **Release cadence:** no fixed schedule. Each `v0.X` ships when its
  scope is done and tested.
- **Community input:** open issues and discussions shape priority.
  If something is on the roadmap far out and you have a genuine
  blocker, say so — the plan is a guide, not a contract.

## Current focus

As of v0.8.0, attention is on **v0.9 Library & Polish** — Altium DBLib-style
component libraries with TSV-row components, standalone `.snxsym` /
`.snxfpt` primitive editor tabs, and matching installer / shortcut
polish. That's the last deliverable before the **v1.0 Community
Preview** release.

See [the active issues](https://github.com/alplabai/signex/issues) for
what's in flight right now.
