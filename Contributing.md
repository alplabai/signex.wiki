# Contributing

Signex is open source and welcomes contributions — whether you're an EDA
professional, a Rust developer, a KiCad user, or someone who wants to
help build a better design tool.

## Getting started

1. **Read the [README](https://github.com/alplabai/signex)** for the big picture.
2. **Read [CONTRIBUTING.md](https://github.com/alplabai/signex/blob/main/CONTRIBUTING.md)** in the main repo — that's the canonical contributor guide, covering code style, commit conventions, branching, and PR etiquette.
3. **Get the build working** — see [Building from Source](Building-from-Source).

## Ways to contribute

| Type | Where to start |
|---|---|
| **Report bugs** | [Open an issue](https://github.com/alplabai/signex/issues/new) with steps to reproduce |
| **Rendering discrepancies vs KiCad** | Attach your project and a screenshot comparison |
| **KiCad test fixtures** | Add real projects under `tests/fixtures/` via PR |
| **Implement a roadmap feature** | Check [milestones](https://github.com/alplabai/signex/milestones) or [issues tagged `help wanted`](https://github.com/alplabai/signex/labels/help%20wanted) |
| **Fix an open issue** | Anything tagged [`good first issue`](https://github.com/alplabai/signex/labels/good%20first%20issue) is a good start |
| **Improve documentation** | This wiki is editable — propose additions via PR against the wiki repo, or open an issue |
| **Propose a feature** | [Start a discussion](https://github.com/alplabai/signex/discussions) before opening a PR for anything non-trivial |

## Rules of engagement

From `.claude/CLAUDE.md` and CONTRIBUTING.md — the short version:

- **No AI co-authors in commit messages.** No `Co-Authored-By: Claude` or similar. Human-authored commits only, even when AI assistance was used.
- **Never push directly to `main`.** All changes go through PR to `dev`.
- **Conventional Commits.** `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:` prefixes. Helps the release changelog generator.
- **One logical change per PR.** Easier to review, easier to revert if something breaks.
- **Tests and lint must pass.** `cargo test --workspace` and `cargo clippy --workspace -- -D warnings` before opening a PR.
- **Only replicate what Altium Designer shows.** UI conventions follow Altium, not invented from scratch.
- **Altium Dark is the default theme.** New features render correctly in all 6 built-in themes.

## Editing the wiki

The wiki you're reading is a public GitHub Wiki, stored in a separate repo: `https://github.com/alplabai/signex.wiki.git`. To edit:

- **Small typo / clarification** — click the page's "Edit" button on GitHub, edit inline.
- **New page or significant rewrite** — clone the wiki repo, edit locally, commit, push. Open a discussion in the main repo if you want review.

Wiki updates for new features ship alongside the feature in the same release cycle — a v0.8 feature PR adds its corresponding wiki page(s).

## Code of conduct

Be kind, be specific, assume good faith. We don't have a formal CoC document yet — if something goes wrong, email alpcaner92@gmail.com.

## See also

- [Building from Source](Building-from-Source) — developer setup
- [Roadmap](Roadmap) — what's planned, what's in progress
- [CONTRIBUTING.md in the main repo](https://github.com/alplabai/signex/blob/main/CONTRIBUTING.md) — the authoritative contributor guide
