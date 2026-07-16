# Contributing

Signex is open source and welcomes contributions — whether you're an EDA
professional, a Rust developer, or someone who wants to help build a better
design tool.

## Getting started

1. **Read the [README](https://github.com/alplabai/signex)** for the big picture.
2. **Read [CONTRIBUTING.md](https://github.com/alplabai/signex/blob/trunk/CONTRIBUTING.md)** in the main repo — that's the canonical contributor guide, covering code style, commit conventions, branching, labels, the merge policy, and license compliance.
3. **Get the build working** — see [Building from Source](Building-from-Source).

## Ways to contribute

| Type | Where to start |
|---|---|
| **Report bugs** | [Open an issue](https://github.com/alplabai/signex/issues/new) with steps to reproduce and a minimal `.snxsch` / `.snxpcb` if applicable |
| **Rendering fidelity** | Side-by-side screenshots against the reference. Altium Designer is the canonical reference for visual fidelity |
| **Test fixtures** | Native `.snxsch` / `.snxpcb` files from diverse designs — see CONTRIBUTING.md for where they live |
| **Implement a roadmap feature** | Check [milestones](https://github.com/alplabai/signex/milestones) or [issues tagged `help wanted`](https://github.com/alplabai/signex/labels/help%20wanted) |
| **Fix an open issue** | Anything tagged [`good first issue`](https://github.com/alplabai/signex/labels/good%20first%20issue) is a good start |
| **Improve documentation** | This wiki is editable — see below |
| **Propose a feature** | [Start a discussion](https://github.com/alplabai/signex/discussions) before opening a PR for anything non-trivial |

**KiCad work goes to the companion repo.** KiCad import lives in
[signex-kicad-import](https://github.com/alplabai/signex-kicad-import)
(GPL-3.0-or-later). PRs improving KiCad parsing fidelity, fixing migration
issues, or expanding converter coverage belong **there**, not in the main
repo — see "License compliance" below.

## Rules of engagement

The short version of CONTRIBUTING.md:

- **Branch from `trunk`, PR to `trunk`.** `trunk` is the default integration
  branch; `main` carries stable releases only. Never PR straight to `main`.
- **Branch naming:** `feature/<description>` or `fix/<description>`.
- **Conventional-ish commits.** `feat:`, `fix:`, `docs:`, `chore:`,
  `refactor:`, `test:` prefixes.
- **No AI co-authors in commit messages.** Human-authored commits only, even
  when AI assistance was used.
- **One logical change per PR.** Easier to review, easier to revert.
- **`cargo test --workspace` and `cargo check --workspace` must pass** —
  those are the hard gates. `fmt` and `clippy` are surfaced in CI but don't
  block a merge; keep them clean anyway.
- **Altium Designer UX is the reference** for all user-facing interactions.
- **Colours come from theme tokens, never hardcoded hex.** Every rendered
  element resolves its colour through the active theme's token set. The
  default theme is Signex.

## Merge policy

`trunk` is protected. In short — the full policy is in
[docs/branching-and-merge-policy.md](https://github.com/alplabai/signex/blob/trunk/docs/branching-and-merge-policy.md):

- Changes land via **pull request**. No direct pushes, no force-push, no
  branch deletion — admins included.
- **1 Code-Owner approving review** required; you can't approve your own PR.
  Conversations resolved, branch up to date with `trunk`.
- CI hard gates: `check · ubuntu-latest`, `test · workspace`,
  `deny · licenses + deps`, the PR-description self-declaration, and the
  License Guard's "No GPL-tool-shaped names anywhere in `crates/`" —
  a `git grep` that fails on the substring `kicad` (any case) in any `.rs`
  or `.toml` file under `crates/`, comments included.
- Merge with a **merge commit** or a **squash**.

## Labels

Labels are managed as code and synced on merge to `trunk`. Four families:

| Family | Meaning | Who sets it |
|---|---|---|
| `type:` | Kind of change — `feature`, `bug`, `refactor`, `docs`, `ci`, `chore`, `test`, `performance` | Author / triager |
| `area:` | Subsystem touched — `sketch`, `footprint-editor`, `library`, … | **Auto** (path labeler) |
| `priority:` | `critical` / `high` / `medium` / `low` | Triager |
| `status:` | `needs-triage`, `in-progress`, `blocked`, `needs-review`, `on-hold` | Whoever moves it |

Plus signal labels: `data-loss`, `regression`, `security`,
`breaking-change`, `license-review`, `good first issue`, `help wanted`. On a
PR the `area:` labels are applied for you; add a `type:` and, if warranted, a
`priority:`.

Issues also carry a `tier:` label (`p0`–`p3`) — that's a scope gate for which
release the work can land in, not urgency. See the [Roadmap](Roadmap).

## License compliance

The main repo is **Apache-2.0 clean** and contains no KiCad-derived code by
design. Patches must not introduce code, data, or dependencies under any
licence incompatible with Apache-2.0 — a wider net than just GPL. Opening a
PR includes a self-declaration that no license-gated sources were used, and
CI checks for it.

Two points that catch people out, both spelled out in full in
[CONTRIBUTING.md](https://github.com/alplabai/signex/blob/trunk/CONTRIBUTING.md#license-compliance-for-contributions):

- **A port is a derivative work.** Rewriting a project's C++ or JavaScript in
  Rust does not reset its copyright — renaming identifiers, restructuring
  modules, or having an LLM do the translation doesn't either. Implementing a
  *published algorithm* independently is a different thing and is fine.
- **Incompatible licence classes** include GPL / LGPL / AGPL, **every**
  Creative Commons licence (CC BY included — it is not a software licence),
  anything non-commercial or no-resale, source-available licences (BUSL,
  SSPL, Elastic, Commons Clause, PolyForm), and the text/tables/figures of
  paywalled standards (IPC, IEC, JEDEC, ISO — the *formulas* are facts and
  are fine).

MIT, BSD, ISC, Zlib, Unlicense, CC0, and Apache-2.0 are fine. Anything on
neither list: **ask before you write the code.**
[Open an issue](https://github.com/alplabai/signex/issues/new), name the
source and its licence. A wrong guess found at review costs you the weekend
you spent on it.

If your LLM assistant has been exposed to KiCad source, route the
contribution to the GPL companion repo, where derivation is fine, rather than
the Apache main repo.

## Editing the wiki

This wiki is a public GitHub Wiki, stored in its own repo:
`https://github.com/alplabai/signex.wiki.git`. To edit:

- **Small typo / clarification** — click the page's "Edit" button on GitHub.
- **New page or significant rewrite** — clone the wiki repo, edit locally,
  commit, push. Open a discussion in the main repo if you want review.

The wiki lives outside the main repo's PR gates, so it can lag a release. If
a page describes behaviour that doesn't match the version you're running,
correcting it is a genuinely useful contribution.

## Contributor License Agreement

By submitting a pull request, you agree that your contribution is licensed
under the same [Apache-2.0 license](https://github.com/alplabai/signex/blob/trunk/LICENSE)
as the rest of the project. This keeps the license consistent and lets Signex
Pro ship as a separate commercial edition from the same tree without
re-negotiating with every contributor.

## Code of conduct

Be kind, be specific, assume good faith. We don't have a formal CoC document
yet — if something goes wrong, email alpcaner92@gmail.com.

## See also

- [Building from Source](Building-from-Source) — developer setup
- [Roadmap](Roadmap) — what's planned, what's in progress
- [CONTRIBUTING.md in the main repo](https://github.com/alplabai/signex/blob/trunk/CONTRIBUTING.md) — the authoritative contributor guide
