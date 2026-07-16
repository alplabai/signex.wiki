# Building from Source

For contributors, or anyone wanting the absolute latest from `trunk`.

## Prerequisites

- **Rust 1.85+** — install via [rustup](https://rustup.rs/). The workspace is
  on **edition 2024**, which requires 1.85 or newer. Signex tracks stable
  Rust; nightly isn't required.
- **Git.**
- **A GPU supporting Vulkan, Metal, or DX12** — Signex uses `wgpu` for
  rendering. In practice, a GPU from 2014 or later.
- **Platform-specific:**
  - **Windows:** Visual Studio 2022 C++ Build Tools (for the MSVC linker).
  - **macOS:** Xcode Command Line Tools (`xcode-select --install`).
  - **Linux:** the same set CI installs on Ubuntu:
    ```bash
    sudo apt install libxkbcommon-dev libwayland-dev libvulkan-dev \
                     libx11-dev libxrandr-dev libxinerama-dev \
                     libxcursor-dev libxi-dev
    ```

## Clone

```bash
git clone https://github.com/alplabai/signex.git
cd signex
```

The `docs/internal/` submodule is **private**. Contributors without access can
ignore it — everything needed for development lives in the public repo, and CI
builds with submodules off.

## Build

```bash
# Debug build — faster to compile, slower to run
cargo build --workspace

# Release build — recommended for actually using the editor
cargo build --workspace --release

# Run the editor
cargo run -p signex-app --release
```

A bare `cargo build` at the root builds the daily-driver crates only. The
library server and the chrome-catalog dev sandbox are excluded from the
default set and are built explicitly with `-p signex-library-server` /
`-p chrome-catalog`. `--workspace` builds everything.

**Debug vs release matters.** When you're using the editor rather than
debugging Rust, use `--release`.

## Test

```bash
cargo test --workspace
```

`signex-gfx`'s GPU smoke tests ask `wgpu` for a real adapter. On a headless
machine with no GPU they need a software Vulkan ICD — CI installs
`mesa-vulkan-drivers` (lavapipe) for exactly this reason.

## Lint

```bash
cargo fmt --all
cargo clippy --workspace
```

Both are surfaced in CI but **neither blocks a merge**. The blocking gates
are `check · ubuntu-latest`, `test · workspace`, `deny · licenses + deps`,
the PR-description self-declaration, and the License Guard's "No
KiCad-shaped names anywhere in crates/" job — see
[Contributing](Contributing) for the full merge policy.

## Project layout

```
signex/
├── crates/
│   ├── signex-app/        # Main binary — iced 0.14 app, panels, dock,
│   │                      #   menus, canvas, Active Bar, and the
│   │                      #   footprint / symbol / library editors
│   ├── signex-types/      # Domain types + the native .snx* codec — NO rendering deps
│   ├── signex-engine/     # Edit engine + multi-window history
│   ├── signex-net/        # The authoritative Netlist derivation
│   ├── signex-erc/        # Electrical Rules Check (11 rule kinds)
│   ├── signex-erc-dsl/    # ERC rule DSL compiler
│   ├── signex-sketch/     # 2D geometry, constraints, sketch solver
│   ├── signex-bake/       # Pad baking, arrays, pad/via numbering
│   ├── signex-library/    # Component library model
│   ├── signex-library-server/  # Library server (not in the default set)
│   ├── signex-bom/        # Bill-of-materials generation
│   ├── signex-output/     # PDF / netlist exporters
│   ├── signex-renderer/   # Canvas draw routines
│   ├── signex-gfx/        # GPU rendering
│   ├── signex-widgets/    # Reusable iced widgets
│   ├── signex-3d-model-importer/  # 3D model (glTF / STEP) import
│   └── chrome-catalog/    # Widget dev sandbox (not in the default set)
├── assets/                # Screenshots + the stock footprint library
├── docs/                  # Public documentation
│   └── internal/          # Private submodule
├── installer/             # Windows / macOS / Linux packaging
└── .github/workflows/     # CI + release
```

Design principles:

- **Types crate has zero rendering deps.** `signex-types` defines the
  schematic, PCB, net, layer, and theme types plus the native format codec;
  anything graphical goes through `signex-renderer` / `signex-gfx`.
- **Elm architecture.** iced's `Message → update → view` cycle. No interior
  mutability, no `Arc<Mutex<State>>`.
- **One netlist derivation.** Connectivity is derived once in `signex-net`
  and consumed by ERC, net colouring, and export — subsystems don't roll
  their own.
- **Nanometer coordinates.** `i64` nanometers internally; exact in both
  metric and imperial.

## Development workflow

```
main       # Stable releases only (protected)
└─ trunk   # Default integration branch — all PRs target here
   ├─ feature/...   New features
   └─ fix/...       Bug fixes
```

- **Branch from `trunk`, PR to `trunk`.** Not `main`.
- Branch naming: `feature/<description>` or `fix/<description>`.

## Common build issues

### Windows: "link.exe not found"

You don't have the MSVC build tools. Install Visual Studio 2022 Community
with the "Desktop development with C++" workload. The published Windows
builds target `x86_64-pc-windows-msvc` / `aarch64-pc-windows-msvc`, and MSVC
is what CI and the release workflow use.

### macOS: "ld: library not found"

Xcode Command Line Tools missing. Run:

```bash
xcode-select --install
```

### Linux: "failed to find libwayland-client.so"

Wayland dev headers not installed. See the prerequisites list above.

### "error: linker `rust-lld` not found"

Rust toolchain incomplete. Re-install:

```bash
rustup toolchain install stable
rustup default stable
```

### "failed to find a supported graphics adapter"

Your GPU's Vulkan / Metal / DX12 driver isn't present. On Linux,
`vulkaninfo` should list at least one physical device. On Windows, update
your GPU driver. On macOS, Metal works out of the box; if it doesn't, the OS
is too old (macOS 11+ required).

## Logging

Signex reads **`SIGNEX_LOG`** first, then falls back to `RUST_LOG`. Both take
a plain level — `off`, `error`, `warn`, `info`, `debug`, `trace` — and the
default is `info`:

```bash
SIGNEX_LOG=debug cargo run -p signex-app
```

A `signex=<level>` or `signex_app=<level>` directive also works. Note this is
**not** `env_logger` / `tracing-subscriber` filtering: directives for any
other target are ignored, so `RUST_LOG=signex_renderer=debug` will not do
what you expect. Recent entries are also surfaced in-app in the **Messages**
panel (**View → Messages**).

## Releasing

Only maintainers release. The flow:

1. Update `CHANGELOG.md` with the `## [X.Y.Z]` section **before** tagging —
   `release.yml` extracts that section verbatim as the GitHub Release body.
2. Merge to `main`.
3. Tag `vX.Y.Z` and push the tag.

Pushing a strict-semver tag (`v[0-9]+.[0-9]+.[0-9]+`, plus a `-suffix`
pre-release form such as `v1.0.0-rc.1`) triggers `release.yml`, which
builds Windows (x86_64 +
aarch64), macOS (aarch64), and Linux (x86_64), packages the installers,
generates `SHA256SUMS.txt`, and publishes the release. Snapshot tags that
don't match that pattern deliberately don't fire it.

**Nothing enforces the changelog step.** A tag cut without a matching section
still ships — the workflow silently falls back to auto-generated notes. The
artifacts are **not code-signed**: Windows is unsigned, macOS is ad-hoc
signed and not notarized.

## Contributing

See [Contributing](Contributing) and
[CONTRIBUTING.md](https://github.com/alplabai/signex/blob/trunk/CONTRIBUTING.md)
in the main repo. Short version:

- Open an issue first for anything non-trivial, to coordinate.
- One logical change per PR.
- Conventional-ish commit messages (`feat:`, `fix:`, `docs:`, `chore:`,
  `refactor:`, `test:`).
- No AI co-authors in commit messages.
- **KiCad-related work belongs in the
  [signex-kicad-import](https://github.com/alplabai/signex-kicad-import)
  companion repo**, not here — this repo is Apache-2.0 clean, and the License
  Guard workflow fails any PR that puts the substring `kicad` (any case) into
  a `.rs` or `.toml` file under `crates/`, comments included.
