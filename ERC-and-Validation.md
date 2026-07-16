# ERC and Validation

Signex ships an Altium-style **Electrical Rules Check** that validates your
schematic against 11 built-in rule kinds. Shipped in **v0.7.0**; since
**v0.14** ERC reads its connectivity from the shared
[`signex-net`](#the-shared-netlist-contract) derivation rather than its own
private union-find.

## Running ERC

Press **`F8`** (Altium profile) to run ERC immediately.

**Design → Electrical Rules Check** opens the **ERC dialog** instead — the
per-rule severity grid and the pin-connection matrix, with a **Run ERC**
button in its footer.

> The menu entry displays `F8` beside it, but the two are not the same
> action: the key runs the check, the menu entry opens the dialog. The ERC
> panel's own **Run ERC (F8)** button does run the check.

Signex walks the whole project — the active tab, every other open schematic
tab, and every sheet listed in the project that isn't open at all (parsed
from disk). Results appear in the **ERC** panel, which is docked to the
**bottom** and surfaced automatically after a run.

> The **ERC** panel and the **Messages** panel are two different panels.
> ERC results go to the ERC panel.

Each result row carries a severity letter, coloured by the theme:

- **E** — Error. Default for duplicate designators, bus bit-width
  mismatches, bad hierarchical sheet pins, and power-port shorts.
- **W** — Warning. The default for most rules.
- **I** — Info. Default for "symbol outside sheet boundary".
- **Off** — the rule is disabled: its violations are dropped from the
  results entirely.

Sorting is **per sheet**: each sheet's results come out Errors first, then
Warnings, then Info, and by rule name within a bucket. The panel then lists
the sheets in path order, so a project-wide run reads as one severity-sorted
block per sheet — not one global ordering. An Error on the last sheet still
appears below the first sheet's Info rows.

Each row shows:

- **Click-to-zoom** — clicking the row opens and activates the offending
  sheet, centres the canvas on the violation, and selects the object.
- **Sheet context** — the sheet name, the world coordinates, and the
  sheet's full path.
- **Rule name** — the human-readable rule label.
- **A Quick Fix chip** — see [Quick Fix](#quick-fix).

The panel header shows error / warning / info counts and `<` / `>` buttons
that step through findings one at a time.

## The 11 rule kinds

| # | Rule | Default | Catches |
|---|---|---|---|
| 1 | **Unused pin** | Warning | A pin on a non-power symbol with no wire, bus, no-connect, or label at its tip. |
| 2 | **Duplicate reference designator** | Error | Two or more symbols share the same reference (`R7`, `R7`). References still ending in `?` are skipped. |
| 3 | **Hierarchical port disconnected** | Warning | A Hierarchical or Global label that isn't sitting on a wire or bus endpoint. |
| 4 | **Dangling wire endpoint** | Warning | A wire endpoint with no other wire, pin, junction, label, no-connect, or bus entry on it. |
| 5 | **Net label conflict** | Warning | Two local Net labels with different text on the same net. |
| 6 | **Orphan label** | Warning | A label (other than Hierarchical/Global) sitting in free space — not on a wire, bus, or pin. |
| 7 | **Bus bit-width mismatch** | Error | Two bus labels on the same bus declaring different ranges (`D[0..7]` vs `D[0..15]`). |
| 8 | **Bad hierarchical sheet pin** | Error | Several structural sheet problems — see [Hierarchical Sheets](Hierarchical-Sheets). |
| 9 | **Missing power flag** | Warning | A power port whose net carries no same-net label of the same name. Emitted at Info severity. |
| 10 | **Power port short** | Error | Two power ports with different net names at the same point. |
| 11 | **Symbol outside sheet boundary** | Info | A symbol positioned outside the sheet's paper rectangle. |

Two of these emit at a severity different from their rule default:
**Missing power flag** always emits Info, and two of **Bad hierarchical
sheet pin**'s cases — "sheet has no pins" and "child label not exposed as a
sheet pin" — emit Warning rather than the rule's Error default. See
[Cross-sheet checks](#cross-sheet-checks) for the per-case breakdown.

## Per-rule severity

**Preferences → Electrical Rules** ("Electrical Rules Severity", under the
Validation group) lists all 11 rules with a four-way picker: **Error /
Warning / Info / Off**. The same grid appears in the ERC dialog.

Setting a rule to **Off** drops its violations from the results.

Overrides are stored in Signex's **application preferences file** under the
`erc_severity` key — they are application-wide, not per-project, and they
are not written into your `.snxprj`. **Reset to defaults** clears every
override back to the rule defaults.

## Pin Connection Matrix

The ERC dialog's right-hand pane shows a **6×6 Pin Connection Matrix** —
one row and column per pin type: **Input, Output, Bidir, PowerIn,
PowerOut, NC**. Clicking a cell cycles its severity, and the overrides
persist in the preferences file under `pin_matrix`.

> **The matrix does not currently affect ERC results.** No shipping rule
> reads it — there is no pin-type-conflict rule for it to drive. The grid
> stores and restores your choices, and nothing else consumes them. The
> full 12-type Altium matrix is gated on the same missing rule work.

## Quick Fix

Each result row carries a chip:

- **Add No-Connect** — on an *Unused pin* finding. Places a no-connect at
  the violation's coordinates, re-runs ERC so the row disappears, and
  focuses the cleared point. This is the only mutating quick fix.
- **Show on Canvas** — every other rule. A one-click alias for the row
  click: zoom to the violation and select it.

## Custom rules — the ERC DSL

Signex compiles user-defined rules from a DSL file. Put **`erc.dsl`** or
**`signex.erc.dsl`** in your project root (next to the `.snxprj`); ERC
loads, validates, compiles, and runs it alongside the built-in rules on
every run.

```
rule net_rule
on net
when has_driver() and net.name matches "^I2C_"
then warning "Driver net"
```

A rule declares a target (`net`, `pin`, `component`, `sheet`), a `when`
condition, and a `then` severity (`error` / `warning` / `info`) with a
message. Available helpers include `has_driver()`, `has_pullup()`,
`has_pin_kind()`, `name_matches()`, `class_is()`, and `is_driven()`;
readable fields include `net.name`, `net.class`, `pin.kind`,
`pin.required`, `pin.connected`, `component.ref_des`, `component.value`,
and `component.attr("field")`.

> `sheet.tagged("...")` parses and validates, but sheet tags aren't
> projected into the ERC context yet, so it always evaluates false. Don't
> build a rule on it.

If the file fails to parse or validate, the errors are logged and the run
falls back to the built-in rules only.

## AutoFocus — `F9`

Press **`F9`** (Altium profile) to toggle **AutoFocus**, which fades the
sheet down to whatever you have selected. It works in two layers:

- **Per-object opacity.** Every element that isn't in the current selection
  is drawn at 26 % of its normal alpha — wires, symbols, labels, sheet
  symbols, no-connects, text notes, and drawings alike.
- **A dim frame.** When a selection exists, the canvas *outside* the
  selection's bounding box (plus a 30 px margin) is additionally covered by
  a translucent dark overlay. Unselected items that happen to fall inside
  that box are still faded by the first layer.

Notes:

- With **nothing** selected, `F9` still dims — the focus set is empty, so
  the whole sheet drops to the faded alpha. No frame is drawn, because
  there is no bounding box to frame.
- Clicking an ERC row selects the offending object, so the focus follows it.
- `F9` again to un-dim.

AutoFocus works for any selection, not just ERC findings. It does **not**
compute net-mates — only the selected objects define the focus set.

## Cross-sheet checks

ERC runs project-wide. Every sheet is projected into a context, and the
sheet-symbol → child-schematic map is shared with the netlist stitcher, so
the *Bad hierarchical sheet pin* rule can cross-check each parent sheet
symbol against the real child schematic:

- A sheet pin on the parent with no matching Hierarchical/Global label in
  the child → **Bad hierarchical sheet pin** (Error)
- A Hierarchical label in the child not exposed as a sheet pin on the
  parent → same rule (Warning)
- A duplicate sheet-pin name on one sheet symbol → same rule (Error)
- A sheet symbol that references a child file but exposes no pins → same
  rule (Warning)

## The shared netlist contract

v0.14 introduced the **`signex-net`** crate: one authoritative derivation of
connectivity, consumed by ERC, the net-colour flood, and netlist export
instead of each subsystem rolling its own union-find.

For ERC this means the rules that need a notion of "same net" — *Net label
conflict*, *Bus bit-width mismatch*, *Missing power flag* — resolve net
membership through the same code the netlist does: union-find over wire
endpoints in a 1 µm bucket space, plus a junction merge that correctly
joins a wire ending on another wire's interior (a T-junction). The previous
per-rule union-find missed that T-merge.

Cross-sheet netlist **stitching** also landed with `signex-net`, joining
per-sheet nets by same-name Global/Power labels, power-port carriers, and
sheet-pin ↔ child-label binding.

## ERC markers on canvas

Each finding leaves a **marker** on the canvas — concentric coloured
circles (a soft halo plus a solid dot) at the violation's coordinates,
coloured red / amber / blue by severity.

Markers are render-only: they are never written to your `.snxsch`. They are
rebuilt from the cached results when you run ERC or switch tabs, and the
panel's **Clear** button removes them. They do **not** vanish on their own
when you fix the underlying problem — re-run ERC.

## Limitations

- **No DRC** — Design Rule Check for PCB layout is a v2.x feature.
- **No SPICE-level checks** — Signex doesn't simulate; if your feedback
  network is unstable, ERC won't catch it. Static connection-level issues
  only.
- **The pin connection matrix doesn't affect results** — see above.

## Troubleshooting

**"Too many errors, can't see the real problem"** — set the noisy rules to
Info or Off in Preferences → Electrical Rules, fix the Errors, then
re-enable and re-run.

**"ERC says a pin is unconnected but it's clearly wired"** — the rule
compares the wire endpoint against the pin's tip exactly. Zoom in and check
the wire actually terminates on the pin, not merely near it.

**"I disabled a rule but it still shows up"** — rules are applied when you
**Run ERC**; old results and markers stick until you re-run or press
**Clear**.

## See also

- [Annotation](Annotation) — duplicate designator errors go away after a
  proper annotation pass.
- [Hierarchical Sheets](Hierarchical-Sheets) — understanding the bad
  hierarchical sheet pin rule.
- [Multi-window Editing](Multi-window-Editing) — ERC results are
  project-wide and cached per sheet.
- [Keyboard Shortcuts](Keyboard-Shortcuts) — `F8` / `F9` are the Altium
  profile's defaults and are rebindable.
