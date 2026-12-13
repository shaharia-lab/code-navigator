# AGENTS.md

**Code Navigator** (`codenav`) is a Rust CLI that parses codebases with tree-sitter into a compact, queryable graph so AI agents and developers can navigate symbols, call relationships, and dependencies without scanning raw files.

## Directory Layout

- `src/main.rs`, `src/cli.rs` — CLI entrypoint and argument parsing (`clap`)
- `src/lib.rs` — library root and integration tests
- `src/core/` — graph data structures (`graph.rs`, `node.rs`, `edge.rs`)
- `src/parser/` — tree-sitter language parsers (`go.rs`, `python.rs`, `typescript.rs`)
- `src/serializer/` — graph serialization and compression formats (JSON, JSONL, DOT, GraphML, CSV, binary, zstd/gzip/lz4, index cache)
- `src/benchmark.rs` — built-in indexing/query benchmarks
- `tests/fixtures/` — sample projects for Go, JS, TS, and Python tests
- `architecture.md` — detailed design and storage format notes

## Toolchain & Setup

- Rust toolchain is pinned in `rust-toolchain.toml` (`1.100.1`, Edition 2024, components `rustfmt` and `clippy`).
- Install matching toolchain:
  ```bash
  rustup toolchain install
  ```

## Build, Test & Lint Commands

These match `.github/workflows/ci.yml`:

```bash
# Run tests (locked to Cargo.lock)
cargo test --locked --verbose

# Check formatting
cargo fmt --all -- --check

# Run Clippy with warnings denied
cargo clippy --locked -- -D warnings

# Build release binary
cargo build --release --locked --verbose
```

## Git Hooks

Pre-commit hooks are defined in `.pre-commit-config.yaml` (`cargo fmt`, `cargo clippy -- -D warnings`, `cargo test`). Install them locally with:

```bash
pre-commit install --install-hooks
```

Keep `.pre-commit-config.yaml` in sync with `.github/workflows/ci.yml` whenever CI checks change.

## Conventions & Gotchas

- `Cargo.lock` is committed and CI runs with `--locked`. After changing dependencies in `Cargo.toml`, update and commit `Cargo.lock`.
- GitHub Actions in `.github/workflows/` are pinned to full 40-character commit SHAs with version comments. Keep new or updated actions SHA-pinned.
- Releases are triggered by pushing `v*` tags (`.github/workflows/release.yml`), which builds cross-platform archives, generates build provenance attestations, uploads release assets, and updates the Homebrew tap formulas.
