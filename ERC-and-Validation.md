# ERC and Validation

Signex ships an Altium-style **Electrical Rules Check** that validates your
schematic against 11 configurable rule kinds. Shipped in **v0.7.0**.

## Running ERC

Press **`F8`** or **Design → Run ERC**.

Signex walks the whole project — every sheet, whether open or not, even
if only a single tab is active. Results appear in the **Messages** panel
(dockable, bottom-left by default) with severity pips:

- 🔴 **Error** — almost certainly a bug. Example: a power input pin left
  unconnected.
- 🟡 **Warning** — worth investigating. Example: two pins of
  incompatible types driving the same net.
- 🔵 **Info** — stylistic or informational. Example: a net with only
  one connection (might be intentional, worth a look).
- ⚪ **Off** — rule is disabled (doesn't run at all).

Each message has:

- **Click-to-zoom** — clicking the message jumps the canvas to the
  offending object and highlights it.
- **Sheet context** — cross-sheet findings show which sheet's pin or
  label is the problem.
- **Rule name** — hover for the full rule description.

## The 11 rule kinds

| # | Rule | Catches |
|---|---|---|
| 1 | **FloatingPin** | A pin with no wire, no explicit NC marker, and the pin isn't a passive input. |
| 2 | **MultipleDrivers** | Two or more active drivers on the same net (e.g. two output pins without a tri-state). |
| 3 | **NoDriver** | A net with only input pins — nothing is driving the signal. |
| 4 | **PinTypeConflict** | Pin types that shouldn't be connected (e.g. power-in to power-in, open-collector without pull-up). |
| 5 | **UnconnectedPower** | A power-input pin left floating — common after a part swap. |
| 6 | **DuplicateDesignator** | Two symbols share the same reference (`R7`, `R7`). |
| 7 | **MissingDesignator** | A symbol with `?` in its reference (hasn't been annotated). |
| 8 | **LabelNetConflict** | Two different labels on what's electrically the same net. |
| 9 | **BadHierSheetPin** | A sheet pin on the parent doesn't match any hierarchical label in the child (or vice versa). |
| 10 | **ShortedNets** | A wire accidentally connects two named power rails (`VCC` shorted to `GND`). |
| 11 | **BusLabelMismatch** | A label on a bus doesn't syntactically declare a bundle (`CLK` on a bus should be `CLK[0..7]`). |

## Pin Connection Matrix

The **Pin Connection Matrix** is a 12×12 grid — one row and one column
per pin type — that controls the pairwise severity of `PinTypeConflict`
and related rules.

Open it via **Preferences → ERC → Pin Connection Matrix**.

Each cell shows the severity when a pin of type `row` connects to a pin
of type `column`:

|          | Input | Output | Power-In | Power-Out | Passive | Unspec'd | … |
|----------|-------|--------|----------|-----------|---------|----------|---|
| **Input**     | 🟡  | ⚪ | 🟡 | ⚪ | ⚪ | 🔵 | … |
| **Output**    | ⚪  | 🔴 | 🔴 | 🔴 | ⚪ | 🔵 | … |
| **Power-In**  | 🟡  | 🔴 | ⚪ | ⚪ | 🟡 | 🔴 | … |
| …             | …   | …  | …  | …  | …  | …  | … |

**Click a cell to cycle** Error → Warning → Info → Off → Error. The
matrix round-trips in project preferences and is preserved across
sessions.

Defaults match Altium's default matrix — standard electronic engineering
sanity for hobbyist and professional use.

## Preferences — per-rule severity grid

**Preferences → ERC → Rules** shows all 11 rule kinds with a
four-way severity picker:

```
┌───────────────────────────────────────────────────────────────┐
│ Rule                          Severity                         │
├───────────────────────────────────────────────────────────────┤
│ Floating pin              ● Error  ○ Warning  ○ Info  ○ Off   │
│ Multiple drivers          ● Error  ○ Warning  ○ Info  ○ Off   │
│ No driver                 ○ Error  ● Warning  ○ Info  ○ Off   │
│ Pin type conflict         ○ Error  ● Warning  ○ Info  ○ Off   │
│ Unconnected power         ● Error  ○ Warning  ○ Info  ○ Off   │
│ Duplicate designator      ● Error  ○ Warning  ○ Info  ○ Off   │
│ Missing designator        ○ Error  ● Warning  ○ Info  ○ Off   │
│ Label/net conflict        ○ Error  ● Warning  ○ Info  ○ Off   │
│ Bad hier sheet pin        ● Error  ○ Warning  ○ Info  ○ Off   │
│ Shorted nets              ● Error  ○ Warning  ○ Info  ○ Off   │
│ Bus label mismatch        ○ Error  ● Warning  ○ Info  ○ Off   │
└───────────────────────────────────────────────────────────────┘
```

Choices persist per-project in the KiCad project file (`.kicad_pro`)
under `signex.erc`.

## AutoFocus — `F9`

Running ERC on a large design with 50 messages and still seeing every
other wire is visually overwhelming. Press **`F9`** to toggle
**AutoFocus**:

- Objects referenced by the currently selected ERC message are
  rendered at full opacity.
- Everything else is dimmed to ~25% opacity.
- Click a different message → focus shifts.
- `F9` again to un-dim.

AutoFocus works for any selection, not just ERC messages — select a
component, press `F9`, and Signex highlights only that component and
its immediate net-mates. Useful for tracing a signal through a dense
schematic.

## Cross-sheet checks

Signex's ERC is **project-wide** — it walks every sheet once, builds a
unified net graph, and validates across sheet boundaries:

- A hierarchical label on a child sheet that doesn't match any parent
  sheet pin → `BadHierSheetPin`
- A parent sheet pin with no corresponding child label → same rule, in
  reverse
- A global label on sheet A connected to a different-named label on
  sheet B → `LabelNetConflict` (they're electrically the same net but
  named differently)

The Messages panel displays the sheet path for cross-sheet findings:
`(Sheet: Analog / PowerSupply) — Pin U3.VCC floating`.

## ERC markers on canvas

Each unresolved ERC finding leaves a **marker** on the canvas — a small
coloured triangle at the exact location of the problem. Markers are
render-only (they don't modify the KiCad file — zero schema drift) and
disappear as soon as the underlying issue is fixed.

## Design → ERC menu

Full controls also live under **Design → ERC**:

- **Run ERC** (`F8`)
- **Clear markers** — wipe all markers without re-running
- **Show / hide markers** — toggle visibility without dropping results
- **Show Messages panel** — dock the panel if it was closed
- **Pin Connection Matrix** — jump to Preferences
- **Rule severities** — jump to Preferences

## Limitations

- **No DRC** — that's Design Rule Check for PCB layout, a v2.x feature.
- **No SPICE-level checks** — Signex doesn't (yet) simulate; if your
  feedback network is unstable, ERC won't catch it. Static
  connection-level issues only.
- **No custom rules** — the 11 shipping kinds are the set. User-defined
  rules are planned for v3.x (via the plugin system) or Signal AI (via
  natural-language rule prompts).

## Troubleshooting

**"Too many errors, can't see the real problem"** — use the Messages
panel's severity filter to hide Info and Warning first; fix the Errors,
then re-run.

**"ERC says UnconnectedPower but the pin is clearly wired"** —
double-check that the wire *actually* touches the pin (zoom in; a
green snap-dot should have appeared when you placed it). Pixel-close
isn't electrically connected.

**"I disabled a rule but it still shows up"** — rules turn off on the
next **Run ERC**; old markers stick until cleared.

## See also

- [Annotation](Annotation) — Missing/Duplicate designator errors go
  away after a proper annotation pass.
- [Hierarchical Sheets](Hierarchical-Sheets) — understanding BadHierSheetPin.
- [Multi-window Editing](Multi-window-Editing) — ERC results are per
  project, visible from any window showing a tab in that project.
