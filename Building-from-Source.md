# Building from Source

For contributors or anyone wanting the absolute latest from `dev`.

## Prerequisites

- **Rust 1.80+** — install via [rustup](https://rustup.rs/). Signex tracks stable Rust; nightly isn't required.
- **Git** with submodule support.
- **A GPU supporting Vulkan, Metal, or DX12** — Signex uses `wgpu` for rendering. Almost any GPU from the last decade qualifies.
- **Platform-specific:**
  - **Windows:** Visual Studio 2022 C++ Build Tools (for the MSVC linker).
  - **macOS:** Xcode Command Line Tools (`xcode-select --install`).
  - **Linux:** `pkg-config`, `libxkbcommon-dev`, `libvulkan-dev`, `libwayland-dev` (or X11 equivalents). On Debian/Ubuntu:
    ```bash
    sudo apt install pkg-config libxkbcommon-dev libvulkan-dev \
                     libwayland-dev libx11-dev libxi-dev libgl1-mesa-dev
    ```

## Clone

```bash
git clone https://github.com/alplabai/signex.git
cd signex
```

The `docs/internal/` submodule is **private** (internal planning docs). Contributors without access can ignore it — everything needed for development lives in the public repo.

## Build

```bash
# Debug build — faster to compile, slower to run
cargo build --workspace

# Release build — recommended for actually using the editor
cargo build --workspace --release

# Run the editor
cargo run -p signex-app --release
```

**Debug vs release matters.** Signex's canvas rendering is CPU-bound during pan/zoom on large schematics; debug builds can feel laggy on lower-end laptops. When you're actually using the editor (not debugging Rust code), always use `--release`.

## Test

```bash
cargo test --workspace
```

Tests run fast — ~20 seconds on a recent laptop. If tests fail on `main` branch, file an issue. If they fail on `dev`, check the PR discussion first.

## Lint

```bash
cargo clippy --workspace -- -D warnings
cargo fmt --check
```

CI runs both on every PR. We're lenient with clippy during active development on feature branches but strict at PR-merge time.

## Project layout

```
signex/
├── crates/
│   ├── signex-app/       # Main binary — Iced 0.14 application
│   ├── signex-types/     # Domain types — NO rendering deps
│   ├── signex-render/    # wgpu rendering (types → Canvas draw calls)
│   ├── signex-widgets/   # Reusable Iced widgets (tree view, icon button)
│   ├── signex-engine/    # Command/undo system, Schematic mutation API
│   ├── signex-erc/       # Electrical Rules Check (11 rule kinds)
│   ├── kicad-parser/     # S-expression parser (.kicad_sch/.kicad_pcb/.kicad_sym)
│   └── kicad-writer/     # S-expression serializer
├── assets/               # Icons, fonts, screenshots
├── docs/                 # Public documentation
│   └── internal/         # Private submodule — planning docs
├── tools/                # Build scripts (icons, prune, installer prep)
└── .github/workflows/    # CI + release
```

Design principles:

- **Types crate has zero rendering deps.** `signex-types` defines the Schematic, PCB, net, layer, and theme structs; anything graphical goes through `signex-render`.
- **Elm architecture.** Iced's `Message → update → view` cycle. No interior mutability, no `Arc<Mutex<State>>`.
- **Nanometer coordinates.** `i64` nanometers internally; KiCad uses mm floats — conversion happens at the parse/write boundary.
- **Canvas for schematic, Shader for PCB.** CPU tessellation for schematics (with a 3-layer cache: bg/content/overlay), GPU instanced rendering for PCBs (100K+ elements).

## Development workflow

```
main                    # Protected, release tags only
└── dev                 # Default branch, all feature branches PR here
    ├── feature/...     # New features
    ├── fix/...         # Bug fixes
    └── hotfix/...      # Urgent fixes (branch from main, merge to both)
```

- **Never push directly to `main`.** Everything goes through PR to `dev`.
- **Feature branches** off `dev`, PR back to `dev`.
- **Each version** gets its own branch as work starts (`feature/v0.8-output`).

## Common build issues

### Windows: "link.exe not found"

You don't have the MSVC build tools. Install Visual Studio 2022 Community with the "Desktop development with C++" workload.

Alternative: switch to the GNU toolchain:

```bash
rustup default stable-x86_64-pc-windows-gnu
```

GNU works but isn't our primary test target.

### macOS: "ld: library not found"

Xcode Command Line Tools missing. Run:

```bash
xcode-select --install
```

### Linux: "failed to find libwayland-client.so"

Wayland dev headers not installed. See the prerequisites list above for the `apt install` line.

### "error: linker `rust-lld` not found"

Rust toolchain incomplete. Re-install:

```bash
rustup toolchain install stable
rustup default stable
```

### "failed to find a supported graphics adapter"

Your GPU's Vulkan / Metal / DX12 driver isn't present. On Linux, `vulkaninfo` should list at least one physical device. On Windows, update your GPU driver. On macOS, Metal works out of the box; if it doesn't, the OS is probably too old (macOS 11+ required).

## Running in debug mode with tracing

```bash
RUST_LOG=signex_app=debug,kicad_parser=info cargo run -p signex-app
```

Useful filter prefixes:

- `signex_app` — UI events, message dispatch
- `signex_engine` — schematic mutation, undo/redo
- `signex_render` — canvas rendering, cache invalidation
- `kicad_parser` / `kicad_writer` — file I/O, round-trip issues
- `signex_erc` — ERC rule evaluation

## Releasing

Only maintainers release. The full flow:

1. Create `chore/release-prep-vX.Y.Z` off `dev`.
2. Update `CHANGELOG.md`, `README.md` version badge, `docs/ROADMAP.md`, `.claude/CLAUDE.md` Versioning section, and `docs/internal` submodule progress markers.
3. PR to `dev`, merge.
4. PR `dev` → `main`, merge.
5. Tag `vX.Y.Z`, push the tag — triggers `release.yml` which builds all three platforms and attaches signed installers to the release.

The `.claude/hooks/pre-release-guard.sh` hook blocks step 5 if step 2 is incomplete — docs are never stale at release time.

## Contributing

See [Contributing](Contributing) and [CONTRIBUTING.md](https://github.com/alplabai/signex/blob/main/CONTRIBUTING.md) in the main repo. Short version:

- Open an issue first for anything non-trivial, to coordinate.
- One logical change per PR.
- Commit messages follow Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
- No AI co-authors in commit messages.
