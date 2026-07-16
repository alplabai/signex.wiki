# Sketch Mode

**Sketch Mode** is a Fusion-style parametric 2D sketcher inside the
[Footprint Editor](Footprint-Editor). You draw geometry, apply
*constraints* that describe how it must behave, and a solver moves the
geometry to satisfy them. Then you **bake** the sketch into pads, silk,
and courtyard.

Shipped in **v0.14.0**.

The point: a footprint drawn parametrically is a *family*, not a part.
Change `pin_count` and the pad array follows.

## Why bother

Pads mode is faster for a one-off. Sketch mode earns its keep when:

- A dimension is derived, not typed — a courtyard that's always 0.25 mm
  outside the pad extents.
- One drawing covers many parts — SOIC-8 and SOIC-16 differ by a
  parameter.
- You want the drawing to *stay* correct when someone edits it in six
  months.

## Entering sketch mode

Click **Sketch** on the footprint editor's mode strip (**Sketch ·
Pads · 3D**). The sketch active bar replaces the Pads one, and the
Properties panel grows a set of sketch-only sections.

## Entities

Four entity kinds. Everything else is built from them.

| Entity | Definition |
|---|---|
| **Point** | `x`, `y` in plane-local mm. The only thing the solver actually moves. |
| **Line** | Two endpoints, each referencing a Point by ID |
| **Arc** | A centre Point, a start Point, an end Point, and a `sweep_ccw` flag |
| **Circle** | A centre Point and a radius |

Points are the state. Lines, arcs, and circles reference Points — which
is why the solver's degree-of-freedom colouring is per-Point, and why
lines/arcs/circles inherit their endpoints' colours at render time.

## Linetypes

Every entity carries a linetype. The active bar has a single cycling
**Linetype** button (Normal → Construction → Centerline → Normal).

| Linetype | Renders as | Bakes? |
|---|---|---|
| **Normal** | Solid | Yes |
| **Construction** | Dashed | **No** — skipped silently |
| **Centerline** | Long-dash dotted gold line, the Altium / Fusion convention | **No** — skipped silently |

Construction and centerline geometry is solver scaffolding. Both are
excluded from the bake by the same rule, but they're stored as distinct
flags so downstream tooling can tell a centerline (a mirror axis, a
revolve axis, a dimension that prefers diameter over radius) from
ordinary construction geometry.

## Drawing tools

| Tool | Gesture |
|---|---|
| **Select** | Default |
| **Line** | 2 clicks |
| **Rectangle** | Corner + opposite corner |
| **Rounded Rectangle** | Corner + opposite corner; radius from the dimension input |
| **Circle** | Centre + radius |
| **Arc** | Centre + start + end |
| **Tangent Arc** | Chains tangent to the previous Line |
| **Fillet** | Click two adjacent Lines. Splices a constant-radius tangent arc across the corner and shortens the lines. |
| **Trim** | Click a segment to remove it up to its nearest intersections with other entities |

There is no free-standing Point tool in the palette. The Line /
Rectangle / Circle / Arc tools auto-create their own endpoint Points,
and intersections snap automatically, so a manual point-placement tool
would be clutter. Points still exist as entities — constraints and pads
reference them internally.

Fillet and Trim exist because rounding a silk corner or cleaning up an
overlapping outline shouldn't mean delete-and-redraw. Neither needs a
pre-selection.

### Modify tools

These are selection-gated — the group only appears once something is
selected.

| Tool | How |
|---|---|
| **Mirror** | Pre-select a Line (the axis), then click a Point / Line / Arc / Circle to mirror |
| **Offset** | Pre-select a Line / Arc / Circle, then click the side to offset toward. Distance comes from the dimension input. |
| **Rectangular Pattern** | Click an entity to mint a 2×2 grid array (5 mm × 5 mm) |
| **Circular Pattern** | Click an entity to mint a 4-instance polar array (360°) |

Offset doesn't just copy geometry — it links the new curve to the source
with constraints (Parallel + a point-to-line distance for Lines; a
point-to-circle distance for Circles and Arcs), so you can edit the
offset distance from the Properties panel later instead of re-running
the tool.

### The dimension input

A numeric field in the active bar. Tools that need a length or angle
(Rounded Rectangle radius, Offset distance, the dimensional constraints)
read it from here.

## Constraints

**19 constraint kinds.** Selection-first: a constraint's button only
appears in the active bar once your selection satisfies it, so the
Constrain section reads as a live list of what you can apply right now
rather than a wall of greyed-out buttons. Each button's tooltip names
the selection it needs.

### Geometric

| Constraint | Needs |
|---|---|
| **Fixed** | 1 Point — pins it in place |
| **Coincident** | 2 Points |
| **Horizontal** | 1 Line |
| **Vertical** | 1 Line |
| **Parallel** | 2 Lines |
| **Perpendicular** | 2 Lines |
| **Equal length** | 2 Lines |
| **Equal radius** | 2 Circles / Arcs |
| **Point on line** | 1 Point + 1 Line |
| **Point on arc** | 1 Point + 1 Arc |
| **Midpoint** | 1 Point + 1 Line |
| **Tangent (line ↔ arc)** | 1 Line + 1 Arc |
| **Tangent (arc ↔ arc)** | 2 Arcs — internal or external |
| **Symmetric about line** | 2 Points + 1 Line |
| **Symmetric about point** | 3 Points — 2 plus a centre |

### Dimensional

These take a value from the dimension input.

| Constraint | Needs |
|---|---|
| **Distance between Points** | 2 Points + dim input |
| **Distance Point ↔ Line** | 1 Point + 1 Line + dim input |
| **Distance Point ↔ Circle** | 1 Point + 1 Circle/Arc + dim input |
| **Angle between Lines** | 2 Lines + dim input, in degrees |

**Distance Point ↔ Circle** measures to the *boundary*, not the centre:
a target of `0` puts the point on the curve, positive offsets outward,
negative inward. It's what the Offset tool's circle and arc paths use to
keep the offset curve linked to its source.

Dimensional targets are either a literal or an **expression string**
evaluated at solve time — so a constraint can read a parameter.

## Parameters and expressions

The sketch carries a parameter table — `name → source string`. Source
strings take an optional Altium-style `=` prefix.

```
pad_pitch  = 1.27mm
pin_count  = 8
body_w     = = pad_pitch * (pin_count - 1) + 2mm
```

Parameters can reference each other. Resolution parses each source into
an AST, walks it to find references, topologically sorts the dependency
graph, and evaluates in order. **Cycles are rejected** rather than
looping forever.

Values are unit-aware quantities, not bare floats.

Edit parameters in place in the Properties panel's **Parameters**
section — each row is a live expression field.

## The solver

Signex uses a **roll-our-own Newton–Levenberg–Marquardt solver**. No
third-party constraint-solver source was consulted — the crate is a
clean-room implementation, with the algorithm sourced from standard
published references and composed entirely from in-house numerical
primitives (a dense LU and QR written for the purpose).

That matters for licensing: it's why the sketcher can ship under
Apache-2.0.

### How it works

Solve the least-squares problem `minimise ½‖r(x)‖²` by iterating the
damped Newton update:

```
(JᵀJ + λI) Δx = −Jᵀr
x ← x + Δx        (if the step reduces |r|²)
λ ← λ / 10        (good step — be more Gauss–Newton next time)
λ ← λ · 10        (bad step — be more steepest-descent next time)
```

The Jacobian is computed numerically. Each constraint contributes a
known number of scalar residuals — 2 for Coincident, Symmetric, and
Midpoint; 1 for most others; **0 for Fixed**, which removes variables
from the state vector rather than adding equations.

### Defaults

| Setting | Default |
|---|---|
| Timeout per solve | **50 ms** wall-clock |
| Max iterations | **100** |
| Convergence tolerance | **`1e-12`** on the residual norm `|r|` |

Damping starts at `1e-3` and is capped at `1e16` — past that, `(JᵀJ + λI)`
would overflow to infinity, the LU pivot check would still pass, and the
solve would silently poison the state vector with NaN. The cap makes it
report failure instead.

### When it fails

| Error | Meaning |
|---|---|
| **DidNotConverge** | Iteration cap hit without reaching tolerance |
| **Timeout** | Wall-clock budget exceeded |
| **OverConstrained** | Singular normal-equation matrix — surfaced so you get a useful error instead of an infinite retry |

## Degree-of-freedom colouring

After each solve, the Jacobian's QR factorisation gives a numerical
rank. Free degrees of freedom = variables − rank. Each Point is then
coloured:

| Colour | Meaning |
|---|---|
| **Blue** | **Under**-constrained — the sketch still has free DoF |
| **Black** | **Fully** constrained |
| **Red** | **Over**-constrained — a redundant or conflicting constraint touches this Point |

Blue-vs-black is currently a whole-sketch verdict, not a per-Point one:
if the rank equals the state-vector length every free Point goes black,
otherwise they all go blue. So blue means "this sketch isn't fully
constrained yet", not "this particular Point is the loose one". Fixed
Points are always black — they carry no state columns. Red *is*
per-Point.

A constraint is flagged over-constrained when its residual is still
above tolerance after the solve — the solver couldn't satisfy it, which
means it's redundant or conflicting. Every Point that constraint touches
is upgraded to red.

Lines, arcs, and circles aren't coloured directly; they inherit from
their endpoints.

### Free-DoF arrows

Every under-constrained (blue) Point also gets a short cyan arrow
pointing along its **free** degree of freedom — the direction in which
moving the Point disturbs the constraints least. It answers the "if I
drag this blue Point, which way will it go?" question without you
having to guess.

## The Properties panel in sketch mode

Sketch mode adds three collapsible sections to the Properties panel.
They're always visible while sketch mode is active, selection or not,
so you can watch solve state while you draw.

1. **Parameters** — the file-local parameter table, each row an
   editable expression field.
2. **DOF / Last solve** — sketch entity count, constraint count, and —
   once a solve has run — iterations, elapsed ms, final residual norm,
   the over-constrained count, and a *Conflicts (worst first)* list of
   the offending constraints with their residual magnitudes.
3. **Solve warnings** — bake warnings from the most recent solve.

Selecting an entity adds a **Role** picker (which bake attribute the
entity carries) and a DOF-state row for the selection.

## Planes

| Plane | Meaning |
|---|---|
| **BoardTop** | Z = 0 in footprint-local coordinates. Geometry here bakes into 2D footprint primitives — pads, silkscreen, courtyard. |
| **BodyTop** | At Z = an offset expression, in mm. Used for 3D extrude profiles. |

## Make Pad from Profile

The bridge from sketch geometry to a real pad.

1. Draw a closed loop of Lines.
2. Select a Line that's part of it.
3. Click **Make Pad from Profile**.

The tool walks the closed loop containing the selected Line and converts
it into a **Custom-shape pad**. It mints only a centre Point at the
loop's area-weighted centroid — the pad sits at the geometric middle of
its own copper outline, and it does not take ownership of the loop's
geometry, so the sketch stays editable and the pad follows.

The button lives in the selection-gated Modify group, so it appears once
something is selected. It accepts a Line directly, or a Point that's
incident to one; when the selection has neither, it stays disabled with
an explanatory tooltip.

### What it tells you when it can't

The failure messages are specific, not generic:

- *no Lines in the sketch — draw a closed shape first*
- *no solve has run yet — interact briefly to trigger a solve, then retry*
- *traced loop has fewer than 3 vertices*
- *loop walk failed — the loop must be closed and non-branching*

## Known limitations

Read out of the code, not guessed:

- **The profile walker rejects Circles.** A circle is already closed and
  has no start/end endpoints to traverse, so bake modules special-case
  it instead of routing it through the walker.
- **Branching topology fails.** A vertex with 3 or more incident
  non-construction edges is an ambiguous continuation; the trace errors
  and the bake skips with a warning.
- **Arcs are tessellated, not preserved.** The walker samples each arc
  into a fixed-density polyline (16 subdivisions) when building a baked
  polygon.
- **Custom pads from a sketch profile** fall back to `Rect` with a
  warning if the trace fails.
- The **Shapes** dropdown lists *Arc (Center)*, *Arc (Edge)*, and *Arc
  (Any Angle)* separately, but all three currently arm the same
  centre → start → end arc tool.

## See also

- [Footprint Editor](Footprint-Editor) — pads, the `.snxfpt` format, and the bake pipeline
- [Active Bar](Active-Bar)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
